# Week 02｜ERC-20 授权与链上资产流动

## 1. 代币与地址信息（Ethereum Sepolia, Chain ID `11155111`）

* **代币名称 / 符号 / 精度 / 发行量**：`StarryToken`（`STRY`），`decimals = 18`，总发行量 $S = 1{,}000 \times 10^{18}$
* **代币合约地址 `T`**：[`0x68CC34d189c0AF287510Fe2e50D54336c43ABD0b`](https://sepolia.etherscan.io/address/0x68CC34d189c0AF287510Fe2e50D54336c43ABD0b)
* **测试账户 `A`**：[`0xC625B365b740e78997f9d9e8E91136fd5997Bda0`](https://sepolia.etherscan.io/address/0xC625B365b740e78997f9d9e8E91136fd5997Bda0)
* **指定接收地址 `B`**：`0x22C20845Cc25612d6daBDDd6274627f9749006c6`
* **PKUBA Treasury 合约 `V`**：`0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B`

---

## 2. 链上交易与状态变化记录

在执行 Lab 2 存款前，先通过 `cast call` 模拟 `V.deposit(T, 100 STRY)`，因尚未授权，触发 `ERC20InsufficientAllowance(0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B, 0, 100000000000000000000)` 回滚。

随后在 Sepolia 上依次完成 6 笔核心交易（并在撤销授权后额外发了 1 笔 `withdraw` 实测验证）：

| 步骤 | 操作 | 交易哈希（Sepolia） | `allowance(A, V)` | `credit(T, A)` | `bal(A)` | `bal(V)` |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 部署 `MyToken`（铸造 1,000 STRY 给 A） | `0xf809c0ab007553d2e580d6b194570d8388f30d8fd0689cfd540734cb85d6540f` | 0 | 0 | 1,000 | 0 |
| 2 | `T.transfer(B, 100)`（转出 10% 给 B） | `0x4a0b4591c201c89d5b659be030c67ae59e5554c882460e555c38f0159cab5fa3` | 0 | 0 | 900 | 0 |
| 3 | `T.approve(V, 150)`（授权 15%） | `0xe0780a4702251139787f6fd8c7c619535769d4f1c39e6b437f2e0fbab9352c3d` | 150 | 0 | 900 | 0 |
| 4 | `V.deposit(T, 100)`（存入 10%） | `0x11a133ab4133b194a96170c5abcfa467444563bc8c255ced80f11a9fc0f7433c` | 50 | 100 | 800 | 100 |
| 5 | `V.withdraw(T, 50)`（取出 5%） | `0xad8e2e199a0f36a75e8ddfab299bfa34986411a2ba86f803de38135f93feaa98` | 50 | 50 | 850 | 50 |
| 6 | `T.approve(V, 0)`（撤销剩余授权） | `0xc6f6409b2babeb4005b88ced326ed093805373939764a1227964001102cee700` | 0 | 50 | 850 | 50 |
| 额外验证 | 撤销授权后再 `V.withdraw(T, 50)` | `0x0af3c178d57b8a45fb31c5963a4cca205f6a4adb2457ecaf0cf164c1c2acd0c6` | 0 | 0 | 900 | 0 |

---

## 3. 本周收获与思考

1. **ERC-20 代币的本质是独立的账本合约**：
   * 钱包地址 `A` 与代币合约地址 `T` 是独立的多对多关系。合约部署完成后便按代码规则自主运行，即使 `A` 是部署者，也没有特权改写其他地址的余额。
   * 部署时 `_mint` 会发出一条 `from = 0x000...000` 到 `A` 的 `Transfer` 事件，表示凭空铸造。
   * 调用 `transfer` 给 `B` 转账时，交易的 `to` 是代币合约 `T`、`value = 0 ETH`，真正记录资产流向的是 calldata（`transfer(B, amount)`）与回执 `logs` 中的 `Transfer(A, B, amount)` 事件。

2. **两笔各 100 枚的去向差异（为什么存进 Treasury 的能取回，转给 B 的取不回）**：
   * 直接调用 `T.transfer(B, 100)` 时，只修改了代币合约 `T` 的余额表并产生 1 条 `Transfer` 日志，接收方没有为 `A` 记下可提取凭证，因此无法自行取回。
   * 调用 `V.deposit(T, 100)` 时，经历跨合约调用 `A → V → T`：`V` 先调用 `T.transferFrom(A, V, 100)` 将代币划入自己名下，同时在自己的状态里增加 `credit(T, A)`，回执里依次留下 `Transfer(A → V, 100)` 与 `Deposit(T, A, 100)` 两条日志。正因为 `V` 记录了 `credit(T, A)`，后续才能调用 `withdraw` 取回。

3. **授权额度 `allowance` 与金库存款 `credit` 的区别**：
   * `approve` 只修改 `T` 里的授权额度 `allowance(A, V)`，不会扣减 `A` 的余额；`deposit` 时 `T` 看到的 `msg.sender` 是 `V`，因此会检查并扣减 `allowance(A, V)`（从 150 降到 50），同时增加 `credit(T, A)`。
   * `withdraw` 扣减的是金库 `V` 里的 `credit(T, A)`，不影响 `allowance`。
   * 把授权撤销为 `0` 后，`allowance` 只限制 `V` **以后不能再从 `A` 账户拉取新代币**；而之前已存入 `V` 的代币本身就在 `V` 名下，取款时由 `V` 自己调用 `T.transfer(A, amount)` 退还，根本不需要 `A` 的授权。因此撤销授权后依然可以取回剩余 50 枚（已通过第 7 笔 `withdraw` 实测验证成功），这也是 DeFi 中用完协议后及时撤销多余授权仍不影响提取已存资产的原因。
