# Week 01｜智能合约调用与状态变化

## 0. 实验环境与部署信息

* **工具链**：Foundry `v1.11.0`（`forge` / `anvil` / `cast`），Solidity `0.8.28`
* **本地开发链**：Anvil（`http://127.0.0.1:8545`，Chain ID `31337`）
* **测试账户 A**（Anvil 默认账户 #0）：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`
* **合约部署记录**：
  * `StateBox`：`0x5FbDB2315678afecb367f032d93F642f64180aa3`（Tx：`0xb573370125b66e18ec66291354d4f6b6a095d3a6b724cdf015bab100b412ba37`）
  * `Caller`（实验二、三）：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（Tx：`0xc76f82890817d3d02ce6f4844c9bb2a710412eb9b3bdcd04475e645cee9877eb`）
  * `Caller`（选做重部署，新增 `forwardTwice`）：`0x5FC8d32690cc91D4c39d9d3abcBD16989F875707`（Tx：`0x6a2865775a43701686512e55bfbfad12169d6187f1532a4dbc3b3c677bb230fd`）

`StateBox` 部署后读取初始状态：`value = 0`，`lastCaller = 0x0000000000000000000000000000000000000000`。

### 合约代码

```solidity
// src/StateBox.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

contract StateBox {
    uint256 public value;
    address public lastCaller;

    event ValueChanged(address indexed caller, uint256 oldValue, uint256 newValue);

    function write(uint256 next) external {
        require(next != 13, "StateBox: 13 is not allowed");
        uint256 oldValue = value;
        value = next;
        lastCaller = msg.sender;
        emit ValueChanged(msg.sender, oldValue, next);
    }
}
```

```solidity
// src/Caller.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {StateBox} from "./StateBox.sol";

contract Caller {
    StateBox public immutable target;

    constructor(address _target) {
        target = StateBox(_target);
    }

    function forward(uint256 next) external {
        target.write(next);
    }

    function forwardTwice(uint256 a, uint256 b) external {
        target.write(a);
        target.write(b);
    }
}
```

---

## 1. 实验一：`eth_call` 模拟执行 vs 真实交易

1. **模拟执行 `StateBox.write(7)`**：
   * `cast call $STATEBOX "write(uint256)" 7 --from $A --rpc-url $RPC` 返回 `0x`（未报错）。
   * 读取链上状态：`value = 0`，`lastCaller = 0x0000000000000000000000000000000000000000`，均无变化。
2. **发送真实交易 `StateBox.write(7)`**：
   * Tx Hash：`0xf7b973440b9743a73c973f9b20bbd3081dd0a1662e689d5e325e5f7dcabd43fe`（Block `2`）
   * 回执关键信息：
     * `status`：`1 (success)`
     * `from`：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（账户 A）
     * `to`：`0x5FbDB2315678afecb367f032d93F642f64180aa3`（`StateBox`）
     * `gasUsed`：`67846`，`effectiveGasPrice`：`876993935` wei
     * `logs`：1 条来自 `StateBox` 的 `ValueChanged` 事件（`caller = 账户 A`，`oldValue = 0`，`newValue = 7`）
   * 再次读取状态：`value = 7`，`lastCaller = 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`。

---

## 2. 实验二：通过 `Caller` 跨合约调用

保持原 `StateBox` 不变，部署 `Caller` 后由账户 A 发送 `Caller.forward(9)`：

* Tx Hash：`0x2dd1237c546c0aba60eb54cc476b9ff94ba9d6c335212214ac08985d2e32fb15`（Block `4`）
* 回执与状态核对：
  * `status`：`1 (success)`
  * `from`：`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`（账户 A）
  * `to`：`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（`Caller`）
  * `logs[0].address`（事件发出者）：`0x5FbDB2315678afecb367f032d93F642f64180aa3`（`StateBox`），事件记录 `caller = Caller 地址`、`oldValue = 7`、`newValue = 9`
  * `gasUsed`：`37014`，`effectiveGasPrice`：`673113684` wei
  * 读取 `StateBox`：`value = 9`，`lastCaller = 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（`Caller` 地址）

---

## 3. 实验三：触发回滚与 Gas 扣费

先不带 `--gas-limit` 直接 `cast send $CALLER "forward(uint256)" 13`，在本地估算 gas（`eth_estimateGas`）阶段即被拦截并报错 `execution reverted: StateBox: 13 is not allowed`。

接着显式指定 `--gas-limit 200000` 发送交易，观察上链后的回执与状态：

* 交易前账户 A 余额：`9999999528551707158850` wei
* Tx Hash：`0x5e50746e7a3c2451bfe60678e87bb5eca5f7b78523353ef5fa81e4e0f349a067`（Block `5`）
* 回执与状态核对：
  * `status`：`0 (failed)`，`revertReason`：`StateBox: 13 is not allowed`
  * `logs`：`[]`（无事件产生）
  * `gasUsed`：`25283`，`effectiveGasPrice`：`589182096` wei
  * 计算实际交易费：`25283 × 589182096 = 14,896,290,933,168 wei`（`0.000014896290933168 ETH`）
  * 交易后账户 A 余额：`9999999513655416225682` wei（余额减少量恰好为 `14,896,290,933,168 wei`，精确吻合）
  * 读取 `StateBox`：`value = 9`，`lastCaller = 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`（未发生变化）

---

## 4. 选做实验：`forwardTwice(11, 13)` 验证交易原子性

保持原 `StateBox` 不变，为 `Caller` 新增 `forwardTwice(uint256 a, uint256 b)` 并重新部署到 `0x5FC8d32690cc91D4c39d9d3abcBD16989F875707`，以 `--gas-limit 200000` 发送 `forwardTwice(11, 13)`：

* Tx Hash：`0xd8c36aa68e596d777fd53c06c95f12611828c30f657deae803688f09faf96d8c`（Block `7`）
* `status`：`0 (failed)`，`logs`：`[]`
* `gasUsed`：`38535`（比实验三的 `25283` 多消耗了 `13252` gas，说明第一步 `write(11)` 确实在 EVM 中执行了），`effectiveGasPrice`：`452372562` wei
* 读取 `StateBox`：`value` 仍为 `9`，`lastCaller` 仍为旧 `Caller`（`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`），未变为 `11` 或新 `Caller`。

这验证了以太坊交易的**原子性**：虽然第一步 `write(11)` 成功执行，但第二步 `write(13)` 触发的 `revert` 向上传播，导致整笔交易内的所有状态修改与事件日志被全部撤销。

---

## 5. 作业题回答

### 1. 我们模拟执行和实际发交易时，`value` 的变化有什么不同？为什么？

* **不同之处**：`eth_call`（`cast call`）模拟执行 `StateBox.write(7)` 后，`value` 仍为 `0`（`lastCaller` 也保持零地址）；而发送真实交易（`cast send`）后，`value` 更新为 `7`（`lastCaller` 变为账户 A）。
* **原因**：`eth_call` 不需要私钥签名，只是让节点在本地内存里临时跑一遍 EVM 字节码并返回结果，不广播、不打包进区块、不消耗 gas，执行完即丢弃临时状态改动；而真实交易经过私钥签名授权、广播并被打包进区块，执行成功后产生的状态变更和事件日志才会持久化写入区块链状态。

### 2. 实验二里，我们看到的交易 `from`、`to` 和 `StateBox` 记录的 `lastCaller` 分别是什么？为什么？

* **`from`**：账户 A（`0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`）—— 它是签名发起并支付整笔外部交易 gas 费的 EOA 账户。
* **`to`**：`Caller` 合约地址（`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`）—— 它是这笔外部交易的直接入口目标。
* **`StateBox` 的 `lastCaller`**：`Caller` 合约地址（`0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`）—— 而不是账户 A。
* **原因**：本笔交易存在两层调用 `账户 A → Caller.forward(9) → StateBox.write(9)`。Solidity 的 `msg.sender` 始终代表**当前这一层调用的直接调用者**：在 `Caller` 中 `msg.sender` 是账户 A，但在 `StateBox` 中直接调用它的是 `Caller` 合约，因此 `lastCaller` 记下的是 `Caller` 地址；同时由于 `emit ValueChanged` 发生在 `StateBox` 内部，回执里 `logs[0].address` 是 `StateBox` 的地址。

### 3. 实验三里，我们看到合约状态变了吗？交易成功了吗？实际付了多少？为什么交易失败了还要付费？

* **合约状态**：没有变化，`value` 仍为 `9`，`lastCaller` 仍为实验二的 `Caller` 地址，且回执 `logs` 为空（无写入事件）。
* **交易是否成功**：失败，回执 `status` 为 `0 (failed)`，回滚原因为 `StateBox: 13 is not allowed`。
* **实际费用**：`gasUsed = 25283`，`effectiveGasPrice = 589182096 wei`，实际手续费为 `25283 × 589182096 = 14,896,290,933,168 wei`（即 `0.000014896290933168 ETH`），与交易前后账户 A 的余额差值完全一致。
* **为什么失败了还要付费**：交易被打包进区块后，全网节点已经为验证签名、传输数据和在 EVM 中逐条执行指令（直至遇到 `revert`）付出了真实的计算与网络资源；Gas 费补偿的是节点执行消耗的资源而非“交易成功的结果”。同时，若失败交易免费，攻击者就能零成本发送大量必败的高耗能交易对网络发起 DoS 攻击。因此 `revert` 只撤销交易内的状态修改与事件日志，执行到回滚点前消耗的 gas 仍须照付。
