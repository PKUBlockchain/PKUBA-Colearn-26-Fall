# 第 1 周｜智能合约调用与状态变化

只看 `value`，很难分清一次写入是模拟执行了，还是发了交易又回滚了。在 Anvil 本地链上，模拟写入 7 和尝试写入 13 都没改变合约状态。再查账户 A，只有写入 13 的那笔交易扣了手续费，账户的交易计数（nonce）也从 4 增到了 5。

| 操作 | 区块 | 执行后的 `value` | 执行后的 `lastCaller` | 回执与事件 |
| --- | ---: | ---: | --- | --- |
| 部署 StateBox | 1 | 0 | 零地址 | 部署成功 |
| A 模拟 `write(7)` | 仍为 1 | 0 | 零地址 | 无交易回执 |
| A 发送 `write(7)` | 2 | 7 | A | 成功，`ValueChanged(A, 0, 7)` |
| A 调用 `Caller.forward(9)` | 4 | 9 | Caller | 成功，`ValueChanged(Caller, 7, 9)` |
| A 调用 `Caller.forward(13)` | 5 | 9 | Caller | 失败，0 条日志 |
| A 调用 `CallerV2.forwardTwice(11, 13)` | 7 | 9 | Caller | 失败，0 条日志 |

第 3 和第 6 个区块分别部署了 Caller 和 CallerV2。

## 1. 同样写入 7，为什么只有一次生效？

先用 `cast call` 模拟执行。函数没有返回值，所以看到的 `0x` 只能说明返回数据为空。再读一次 `value`，它仍然是 0，`lastCaller` 也仍为零地址。原因是 `eth_call` 只在临时状态上执行，结束后就丢弃这次改动。

再用 `cast send` 发交易。第 2 个区块的回执显示 `status = 1`，事件记录了旧值 0 和新值 7。重新查询合约也读到了 7，最近一次写入者变成了 A。

## 2. 谁发起交易，谁调用了 StateBox？

调用路径是 `A → Caller.forward(9) → StateBox.write(9)`。

- 交易的 `from` 是 A，`to` 是 Caller。A 把交易发给了 Caller。
- StateBox 的 `lastCaller` 是 Caller。进入 `write` 时，`msg.sender` 取的是这一层的直接调用者。
- 日志的 `address` 是 StateBox，因为执行 `emit` 的是它。事件参数里的 `caller` 则是 Caller，和 `lastCaller` 一致。

## 3. 写入 13 失败，实际花了多少？

手动设置 `--gas-limit 200000` 后，交易被第 5 个区块收录。StateBox 抛出 `ForbiddenValue(13)`，Caller 没有捕获这个错误，整笔交易回滚。回执中 `status = 0`、`logs = []`。再次读取合约，得到的仍是 9 和 Caller。

200,000 是 gas 上限，实际用了 25,180 gas。费用按回执里的 `gasUsed × effectiveGasPrice` 计算。

```text
25,180 gas × 589,041,360 wei/gas = 14,832,061,444,800 wei
                                 = 0.0000148320614448 ETH（本地测试币）
```

用 A 交易前后的余额相减，差额正好也是 14,832,061,444,800 wei。回滚撤销了合约改动和事件，但节点已经执行了交易，执行到报错为止消耗的 gas 仍要支付。

## 选做｜先写 11，再写 13

只重新部署调用合约 CallerV2，仍指向原来的 StateBox。执行轨迹里，第一次 `write(11)` 已经执行了两次 `SSTORE` 和一次 `LOG2`，分别对应更新两个状态变量和发出事件。第二次 `write(13)` 回滚，错误一直传到外层。

最终读到的是 9 和原来的 Caller，回执里连写入 11 的事件也没有。两次写入属于同一笔交易，外层回滚时，第一次已经执行成功的写入也被撤销了。

### 本次实验地址

| 角色 | Anvil 本地地址（链 ID 31337） |
| --- | --- |
| A | `0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266` |
| StateBox | `0x5fbdb2315678afecb367f032d93f642f64180aa3` |
| Caller | `0x9fe46736679d2d9a65f0992f2272de9f3c7fa6e0` |
| CallerV2 | `0x5fc8d32690cc91d4c39d9d3abcbd16989f875707` |
