# Week01 实验笔记与作业

## 环境

- 安装 Foundry v1.10.1（forge / anvil / cast），项目目录 `D:\StateBox`
- 启动 Anvil 本地链：`127.0.0.1:8545`，Chain ID `31337`
- 账户 A（Anvil 默认账户 0）：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`
- StateBox：`0x5FbDB2315678afecb367f032d93F642f64180aa3`
- Caller：`0xCf7Ed3AccA5a467e9e704C703E8D87F634fB0Fc9`

---

## 实验一：模拟执行 vs 真实交易

**做了什么**：先用 `cast call` 模拟 `write(7)`，随后读 `value` / `lastcaller`；再用 `cast send` 真实发送 `write(7)`，再读一次并查看回执。

**观察到**：

| 操作 | value | lastcaller | 其他 |
| --- | --- | --- | --- |
| 模拟 `write(7)` | `0`（未变） | 零地址 | `cast call` 返回 `0x` |
| 真实 `write(7)` | `7` | 账户 A 地址 | 回执 `status=1`、`gasUsed=67825`，`logs` 有 `ValueChanged(caller=账户A, old=0, new=7)` |

**理解了**：`eth_call` 只是在节点的临时 EVM 环境里跑一遍，不签名、不广播、不上链，所以状态变化被丢弃、不花 gas；真实交易经签名、广播、打包进区块后才把状态持久化到链上。

---

## 实验二：合约调用合约

**做了什么**：编写 `Caller` 合约，`forward(uint256)` 内部调用 `StateBox.write`；部署时用构造参数传入 StateBox 地址；用账户 A 调用 `forward(9)`，核对 `from` / `to` / `lastcaller` 和事件日志。

**观察到**：

- 交易哈希 `0xd9a38879...4bd8a`，`status=1`、`gasUsed=39125`
- `from = 账户A`，`to = Caller 合约`
- StateBox 的 `lastcaller = Caller 合约地址`（不是账户 A）
- 事件 `logs[0].address = StateBox 地址`，`topics[1] = Caller 地址`，`data` 旧值 `7`、新值 `9`

**理解了**：一笔交易可以有多层调用。`from/to` 描述交易最外层；而合约调用合约时，被调用方看到的 `msg.sender` 是上层合约，所以 `write` 里记录的 `lastcaller` 是 Caller 而不是原始签名者账户 A。这是后面理解 ERC-20 授权、DEX 中"用户 → Router → 其他合约"调用链的基础。

---

## 实验三：失败交易与回滚

**做了什么**：调用 `Caller.forward(13)` 故意触发 `require(next != 13)`。先直接发，被 gas 估算拦下；再加 `--gas-limit 200000` 强制发出，观察交易被区块收录后的结果。

**观察到**：

- 直接发报错：`Failed to estimate gas ... execution reverted: StateBox: next must not be 13`，交易未发出
- 加 gas limit 后交易哈希 `0x9945a0e8...56dd86`，被收录在区块 6，但执行失败：
  - `status = 0 (failed)`
  - `logs = []`（没有事件）
  - `revertReason = StateBox: next must not be 13`
  - `gasUsed = 27394`，`effectiveGasPrice = 516829265`
- 再读状态：`value` 仍是 `9`，`lastcaller` 仍是 Caller 地址（都没变）

**理解了**：`revert` 让状态树回滚到执行前，所以状态没变、事件也没留下；但节点已经执行了计算直到 `require` 才回滚，这部分 gas 是真实消耗的，所以仍要付费。费用 = `gasUsed × effectiveGasPrice` = `27394 × 516829265` = `14158020885410 wei` ≈ `0.000014158 ETH`。失败也收费是为了防止有人无限提交会回滚的交易来消耗全网算力。

---

## 作业题回答

### 1. 模拟执行和实际发交易时，value 的变化有什么不同？为什么？

模拟执行时 `value` 不变（仍是 `0`），实际发交易后 `value` 变成 `7`。因为 `eth_call` 只在临时环境模拟，不签名、不广播、不进区块，状态变化被丢弃；真实交易签名上链并被区块收录后，状态变更才写入链上世界状态而持久化。

### 2. 实验二里，交易的 from、to 和 StateBox 记录的 lastCaller 分别是什么？为什么？

`from = 账户A`（交易签名发起者），`to = Caller 合约`（交易直接目标），`lastCaller = Caller 合约地址`。原因是交易由账户 A 发给 Caller，所以 from/to 是这两个；但 Caller 内部再调用 StateBox 时，对 StateBox 来说 `msg.sender` 是 Caller 合约，`write` 中 `lastcaller = msg.sender`，因此记录的是 Caller 而不是账户 A。交易的最外层关系与合约内部的调用者属于不同层次。

### 3. 实验三里，看到合约状态变了吗？交易成功了吗？实际付了多少？为什么交易失败了还要付费？

- 合约状态**没变**：`value` 仍为 `9`，`lastcaller` 仍为 Caller 地址。
- 交易**没成功**：`status = 0 (failed)`，`logs = []`，`revertReason` 是 `StateBox: next must not 13`。
- 实际付费：`gasUsed × effectiveGasPrice = 27394 × 516829265 = 14158020885410 wei ≈ 0.000014158 ETH`。
- 失败仍付费的原因：交易被区块收录后节点已实际执行了计算（直到 `require` 才回滚），`gasUsed` 是对这部分工作的计量。`revert` 只撤销状态与事件，不撤销 gas 消耗；否则攻击者可无限提交会回滚的交易消耗全网算力而不付出代价。

---

## 总结

三个实验分别验证了：模拟不改变链上状态、真实交易才持久化；多层调用中 `msg.sender` 随层次变化；`revert` 回滚状态与事件但 gas 照付。
