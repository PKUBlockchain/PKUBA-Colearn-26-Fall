# Week02 学习笔记｜ERC-20 授权与链上资产流动

- **GitHub ID:** hyg20080124-svg
- **Sepolia 代币合约地址 T:** `0x9567601543450AB320C6D4f4B740bDBa1cF5a818`
- **测试账户 A:** `0xD7Ed5AC1011fa678F1f5163eC759D642821a74Ad`
- **链 ID:** 11155111
- **发行量 S:** 100000（decimals=2，即 1000.00 枚）

## 本周收获

本周最大的收获是理解了 ERC-20 里「直接转账」和「授权 + 第三方代转」的本质区别。

1. **transfer 和 transferFrom 不一样。** `transfer` 是我自己把代币转给别人，交易发给代币合约，链上只留下一条 Transfer 事件，没有统一记账，所以转给 B 的 100 枚取不回来。而 `approve` + `transferFrom` 是授权一个第三方（这里是 Treasury）替我转账，它会在代币合约里留下 allowance 记录，并在 Treasury 里留下 credit 账本。

2. **msg.sender 会「变身」。** 调用路径是 A → Treasury(V) → 代币合约(T)。当 V 在 deposit 里调用 T 的 transferFrom 时，T 看到的 msg.sender 是 V 而不是 A。这就是为什么必须先 approve 给 V：否则 transferFrom 检查 allowance(A,V) 为 0，会直接 revert（我实测过，报 ERC20InsufficientAllowance）。

3. **两个账本互相独立。** `allowance(A,V)` 是「V 还能从 A 转走多少」，`credit(T,A)` 是「A 还能从 V 取回多少」。存款时 allowance 减少、credit 增加；取款时 credit 减少但 allowance 不变；撤销授权后 allowance 归零，但 credit 仍然保留——所以撤销授权后我依然能取回剩下的 5%。这正是开篇问题的答案：存进 Treasury 的代币能自己取回，转给 B 的不能。

4. **看回执要比对事件。** 第 2 笔转账的 `to` 是代币合约 T 而不是 B，但 Transfer 事件里的接收方是 B；第 4 笔存款的回执里同时有 Transfer 事件和 Treasury 发出的 Deposit 事件，这就是为什么存款可追溯、可取回。

## 关键问题回答

1. **开篇问题：转给 B 的 100 枚和存进 Treasury 的 100 枚，哪一笔能自己取回来？为什么？**

   答：存进 Treasury 的能取回。转给 B 的只留下代币合约里的 Transfer 事件，B 是别人控制的地址，我没有 B 的私钥，无法动用；而存入 Treasury 时 Treasury 用 credit(T,A) 给我记了账，我随时可以调用 withdraw 取回。

2. **部署回执里第一条 Transfer 事件是从谁转给谁？为什么还没转账就有这条记录？**

   答：从 `0x0000...0000`（零地址）转给我 A，金额 100000。因为构造函数里用 `_mint(A, S)` 一次性发行，而 `_mint` 内部会触发 `Transfer(address(0), to, amount)`，从零地址转入就代表「铸造」。

3. **第 2 笔转账的 `To` 是 B 还是 T？即使 `value` 是 0 ETH，如何看出代币转给了谁？**

   答：`To` 是 T（代币合约地址），不是 B。看回执里的 Transfer 事件，from=A、to=B、value=10000，就能知道代币真正转给了 B，即使交易的 value 是 0 ETH。

4. **没有 `approve` 时，`eth_call` 模拟存款为什么会失败？**

   答：deposit 内部是 V 调用 T 的 transferFrom(A, V, N)，T 检查 allowance(A,V)=0，因此回滚并报 `ERC20InsufficientAllowance(V, 0, 10000)`。光有代币余额不够，必须先给 V 授权。

5. **第 4 笔（存款）和第 5 笔（取款）分别改变了哪个数：授权额度还是可提取存款？**

   答：第 4 笔存款让 allowance 从 15000 减到 5000，credit 从 0 增到 10000；第 5 笔取款让 credit 从 10000 减到 5000，而 allowance 保持 5000 不变（取款是 V 把自己的代币转回给 A，不消耗 A 的授权）。

6. **对比第 2 笔和第 4 笔回执，哪一笔留下了 `Deposit` 事件？这说明了什么？**

   答：第 4 笔存款留下了 Deposit 事件（由 Treasury 发出），第 2 笔转账没有。这说明 Treasury 在转移代币的同时还在内部记了账（credit），所以这笔资产可追溯、可取回；而单纯 transfer 没有这层记账，转出去就收不回。

## 附：交易记录

| 交易 | 操作 | TX Hash |
| --- | --- | --- |
| 1 | 发行 / 部署 | `0x36b2ab60decf8ab123dd408cbb716b995d6e449ab7036b44776ac03f267ba8eb` |
| 2 | 转 B 10% | `0xa3b5562e17c154cafe3505ccdc67a6ee82322d44120a58fdfe824340fe49aff5` |
| 3 | 授权 15% | `0x60d80845a1d9e0d71f84c0c22cdb4114ed132a1497d3de43e74722dbbcaa8ee4` |
| 4 | 存 10% | `0xa6cb0cca85db7cc67f92cf4369bc6b4141be1a8108db991054ad0ebfbe10daf5` |
| 5 | 取 5% | `0x4fcfa0963580da7773ac6ba034530e79486742d136afd979875fd918ab53944b` |
| 6 | 撤销授权 | `0x613fa95e79f5ea243a57be8f41d85877311852c7bc9183a08545140fd83ecf78` |
