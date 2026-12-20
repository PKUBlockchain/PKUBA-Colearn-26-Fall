# Week 1 实验报告｜智能合约调用与状态变化

## 实验环境

本次实验在 Windows 上运行，使用 Foundry 1.8.5 和 Solidity 0.8.30。用 Forge 离线编译合约，启动 Anvil 本地链（Chain ID 为 `31337`，EVM 版本为 Cancun），再用 Cast 模拟调用和发送交易。Python 3.12.8 脚本通过 JSON-RPC 部署合约、读取状态，并保存交易回执和执行轨迹。

我选用 Anvil 的第一个测试账户作为账户 A。所有实验共用同一个 `StateBox`，两个转发合约都在部署时传入它的地址。

| 账户或合约 | 地址 | 部署区块 |
| --- | --- | ---: |
| 账户 A | `0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266` | — |
| `StateBox` | `0x5fbdb2315678afecb367f032d93f642f64180aa3` | 1 |
| `Caller` | `0x9fe46736679d2d9a65f0992f2272de9f3c7fa6e0` | 3 |
| `CallerTwice`（选做） | `0x5fc8d32690cc91d4c39d9d3abcbd16989f875707` | 6 |

## 合约代码

### `src/StateBox.sol`

`value` 和 `lastCaller` 都声明为 `public`，可以直接调用 `value()` 和 `lastCaller()` 读取。写入时先检查输入，再用局部变量保存旧值，这样事件里就能同时记录修改前后的数字。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.30;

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

### `src/Caller.sol`

`Caller` 把一次写入转发给 `StateBox`。选做用的 `CallerTwice` 继承 `Caller`，在同一笔交易里连续调用两次 `write`，让任一次调用的错误直接向上传播。

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.30;

import {StateBox} from "./StateBox.sol";

contract Caller {
    StateBox internal immutable box;

    constructor(StateBox target) {
        box = target;
    }

    function forward(uint256 next) external {
        box.write(next);
    }
}

contract CallerTwice is Caller {
    constructor(StateBox target) Caller(target) {}

    function forwardTwice(uint256 a, uint256 b) external {
        box.write(a);
        box.write(b);
    }
}
```

## 实验一｜模拟写入 7 与实际发送交易

部署 `StateBox` 后，我先读取初始状态，再用账户 A 执行两次 `write(7)`。第一次用 `cast call` 发起 `eth_call` 模拟，第二次用 `cast send` 发送交易。每次操作后，我都重新读取合约状态。

| 操作 | 读取时的区块高度 | `value` | `lastCaller` | 写入回执 |
| --- | ---: | ---: | --- | --- |
| 读取初始状态 | 1 | 0 | 零地址 | — |
| 模拟 `write(7)` | 1 | 0 | 零地址 | 无 |
| 发送 `write(7)` 交易 | 2 | 7 | 账户 A | `status = 0x1`，消耗 67,846 gas |

模拟调用返回 `0x`，因为 `write` 没有返回值。模拟前后，A 的余额和区块高度都没变。实际交易的回执里有一条由 `StateBox` 发出的 `ValueChanged(A, 0, 7)`，事件里的旧值和新值与两次读数一致。

## 实验二｜通过 Caller 写入 9

我把原来的 `StateBox` 地址传给 `Caller` 的构造函数，部署后用 A 调用 `Caller.forward(9)`。这笔交易在区块 4 执行成功，`status = 0x1`，消耗 37,014 gas。

| 核对项 | 实测结果 |
| --- | --- |
| 交易的 `from` 和 `to` | 账户 A → `Caller` |
| `StateBox.value` | 7 → 9 |
| `StateBox.lastCaller` | 账户 A → `Caller` |
| 事件发出地址 `logs[0].address` | `StateBox` |
| 解码后的事件 | `ValueChanged(Caller, 7, 9)` |

这笔交易里，日志的发出地址和事件参数里的调用者地址不同。`logs[0].address` 指向执行 `emit` 的 `StateBox`。我从 `logs[0].topics[1]` 的末 20 字节读出了 `Caller` 的地址，正好与 `lastCaller` 相同。

## 实验三｜写入 13 触发回滚

为了让这笔预期会失败的交易实际进入区块，我在 `cast send` 中指定 `--gas-limit 200000`，用 A 调用 `Caller.forward(13)`。区块 5 收录了这笔交易，执行轨迹中的回滚原因为 `StateBox: 13 is not allowed`。

| 核对项 | 实测结果 |
| --- | --- |
| 交易前后的 `(value, lastCaller)` | 均为 `(9, Caller)` |
| 回执状态 | `status = 0x0` |
| 事件日志 | `logs = []` |
| 实际用量 `gasUsed` | 25,283 gas |
| 实际单价 `effectiveGasPrice` | 1,588,913,802 wei/gas |

我按 `gasUsed × effectiveGasPrice` 计算费用，再用 A 在区块 4 和区块 5 的余额差核对。

```text
交易费用 = 25,283 × 1,588,913,802
         = 40,172,507,655,966 wei
         = 0.000040172507655966 ETH

余额减少 = 9,999,999,076,685,384,885,950 − 9,999,999,036,512,877,229,984
         = 40,172,507,655,966 wei
```

两种算法的结果一致。200,000 是我设置的 gas 上限，实际扣费按已消耗的 25,283 gas 计算。

## 作业题

### 1. 模拟执行和实际发交易时，`value` 的变化有什么不同？为什么？

模拟结束后读到的 `value` 仍为 0，实际交易成功后读到的是 7。`eth_call` 可以执行会修改状态的函数，但节点在模拟结束时会丢弃这些改动。实际交易被区块收录并执行成功后，写入的 7 才保存在链上。

### 2. 实验二的 `from`、`to` 和 `lastCaller` 分别是谁？为什么？

`from` 是账户 A，`to` 是 `Caller`，`lastCaller` 也是 `Caller`。沿着 `A → Caller.forward(9) → StateBox.write(9)` 看，`forward` 里的 `msg.sender` 是 A，到了 `write` 里就变成了直接调用它的 `Caller`。因此 `StateBox` 记录的是 `Caller` 的地址。

### 3. 实验三的合约状态变了吗？交易成功了吗？实际付了多少？为什么失败还要付费？

交易失败，`value` 仍为 9，`lastCaller` 仍为 `Caller`。A 支付了 **40,172,507,655,966 wei**。写入 13 触发回滚，错误一路传到外层，整笔交易对合约状态和日志的改动都被撤销。节点执行交易时已经消耗了计算资源，所以 A 仍要按实际消耗的 gas 支付费用。

## 选做｜同一笔交易先写 11，再写 13

我只重新部署了转发合约，用 A 调用 `CallerTwice.forwardTwice(11, 13)`。为了确认第一次写入有没有执行，我把区块 7 的交易执行轨迹和最终回执放在一起看。

| 执行阶段 | 观察结果 |
| --- | --- |
| 第一次调用 `write(11)` | 两次 `SSTORE` 分别更新数值和调用者，随后 `LOG2` 记录写入事件 |
| 第二次调用 `write(13)` | 输入检查失败，`StateBox` 执行 `REVERT`，随后 `CallerTwice` 也执行 `REVERT` |
| 交易结束 | `status = 0x0`，`logs = []`，消耗 38,535 gas |

再读 `StateBox`，`value` 仍为 9，`lastCaller` 仍指向实验二部署的 `Caller`。第一次写入确实执行过，但第二次调用的错误传到了外层，整笔交易一起回滚。写入的 11、新的调用者地址和第一次产生的事件都没有保留下来，这就是这笔交易体现的原子性。
