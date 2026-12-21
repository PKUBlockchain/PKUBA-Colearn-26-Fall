# Week02｜ERC-20 授权与链上资产流动

提交者：Xlen（`zfginucas`）

## 一、实验目的

发行自己的 ERC-20 代币，在 Sepolia 上用测试账户 A 完成六笔交易，观察代币合约账本（`balanceOf`、`allowance`）与共学 Treasury 账本（`credit`）的区别，理解 `approve` / `transferFrom` 授权机制，以及存款、提款、撤销授权各自改变了什么。

## 二、实验环境与地址

- 网络：Ethereum Sepolia（chain ID `11155111`），gas 只用水龙头领取的 Sepolia ETH。流程先用 Anvil 验证，再用专用测试账户在 Sepolia 执行。
- 代币：Lab Notes Token（`LNOTES`），基于 OpenZeppelin Contracts 5.4.0，`decimals = 2`，构造时一次性发行 1,000 枚，`totalSupply()` 返回 `100000`（记 S = 100000，可被 20 整除；10% = 10000，15% = 15000，5% = 5000）。之后不再增发，转账无手续费。

| 符号 | 含义 | 地址 |
| --- | --- | --- |
| **T** | **我在 Sepolia 上发行的 ERC-20 代币合约** | **[`0x91E3516c74D582ABa7D05038769d7C59A35e7B89`](https://sepolia.etherscan.io/address/0x91E3516c74D582ABa7D05038769d7C59A35e7B89)** |
| A | 本周使用的测试账户（部署者） | `0x3f16CE0C14f57214C6c571fA7e6A98500C69295A` |
| B | 本次共学指定的代币接收地址 | `0x22C20845Cc25612d6daBDDd6274627f9749006c6` |
| V | 大家共用的 PKUBA Treasury 合约 | `0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B` |

## 三、实验记录

下表均为按两位小数精度换算后的代币数量，不是链上整数。六笔交易的回执状态均为成功（`status = 1`）。

| 操作 | A 余额 | B 余额 | Treasury 余额 | 剩余授权 allowance(A,V) | A 可提取额 credit(T,A) | Sepolia 回执（区块） |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 1 · 部署并发行 1,000 枚 | 1000 | 0 | 0 | 0 | 0 | 区块 12346875 |
| 2 · 向 B 转 100 枚 | 900 | 100 | 0 | 0 | 0 | 区块 12346881 |
| 3 · 授权 V 使用 150 枚 | 900 | 100 | 0 | 150 | 0 | 区块 12346886 |
| 4 · 通过 V 存入 100 枚 | 800 | 100 | 100 | 50 | 100 | 区块 12346890 |
| 5 · 从 V 取出 50 枚 | 850 | 100 | 50 | 50 | 50 | 区块 12346895 |
| 6 · 撤销授权 | 850 | 100 | 50 | 0 | 50 | 区块 12346900 |

各笔交易的回执核对（最小单位：100 枚 = `10000`，150 枚 = `15000`，50 枚 = `5000`）：

| 交易 | 调用 | 交易哈希 | 回执中的日志 |
| --- | --- | --- | --- |
| 1 | 从 A 部署 T（CREATE） | [`0x1186967a…211dad`](https://sepolia.etherscan.io/tx/0x1186967acce802606e38839ba97364fd754ba93cbbd1b7f12644bbfcb8211dad) | T：`Transfer(0x0 → A, 100000)` |
| 2 | `T.transfer(B, 10000)` | [`0x15db475e…db51bb`](https://sepolia.etherscan.io/tx/0x15db475e3a9b86bf1fae5cb388745c1741231742ff7ccaea58b970c570db51bb) | T：`Transfer(A → B, 10000)` |
| 3 | `T.approve(V, 15000)` | [`0x52b36bed…3fecca`](https://sepolia.etherscan.io/tx/0x52b36bedb4d0a4ac2fccc05fa2f75b00c24c8fe90bf23e917d0acd673e3fecca) | T：`Approval(A, V, 15000)` |
| 4 | `V.deposit(T, 10000)` | [`0x0311ddb2…a5b9c8`](https://sepolia.etherscan.io/tx/0x0311ddb2d2b1734c04f3dfe73546c2be7e835dd2428ecde9abfcbe36d3a5b9c8) | T：`Transfer(A → V, 10000)`；V：`Deposit(T, A, 10000)` |
| 5 | `V.withdraw(T, 5000)` | [`0x32a4a3ee…c9c09e`](https://sepolia.etherscan.io/tx/0x32a4a3ee6074523d47f4980684d0093f2aa99d970b1840ac6e92b9f981c9c09e) | T：`Transfer(V → A, 5000)`；V：`Withdraw(T, A, 5000)` |
| 6 | `T.approve(V, 0)` | [`0x12760002…cfb8a0e`](https://sepolia.etherscan.io/tx/0x12760002bb65c3e1fc02bcf97c6eb1c97aa1d0abd7d92f9ae008037decfb8a0e) | T：`Approval(A, V, 0)` |

授权前先用 `eth_call` 模拟存款（不在六笔交易里，也未上链）：

```bash
cast call "$V" "deposit(address,uint256)" "$T" "$N" --from "$A" --rpc-url "$RPC_URL"
```

返回 `ERC20InsufficientAllowance(spender=V, allowance=0, needed=10000)`，revert data 为 `0xfb8f41b2` + V 的地址 + `0` + `10000`。

全部完成后用 `cast call` 回读最终状态：`balanceOf(A) = 85000`、`balanceOf(B) = 10000`、`balanceOf(V) = 5000`、`allowance(A, V) = 0`、`credit(T, A) = 5000`，与表格一致。

## 四、实验回答

1. **部署回执里为什么已经有 `Transfer` 事件？** 构造函数的 `_mint(msg.sender, 100000)` 一次性把代币发给部署者 A。按 ERC-20 规范，铸造会发出一条从零地址出发的 `Transfer`：`from = 0x000…000`、`to = A`、`value = 100000`（`0x186a0`）。这是铸币记录，不是给谁转过账。
2. **向 B 转账时，交易的 `to` 是 B 还是 T？** `to` 是代币合约 T，交易的 `value` 是 0 ETH。B 出现在 T 发出的 `Transfer` 日志的收款方里，`balanceOf(B)` 增加 100 枚；代币余额是 T 内部账本，所以调用对象是 T，而不是 B。
3. **授权前模拟存款为什么失败？** 调用路径是 `A → V.deposit → T.transferFrom(A, V, 10000)`，在 T 看来 `msg.sender` 是 V 而不是 A。此时 `allowance(A, V) = 0`，虽然 A 还有 900 枚余额，T 依然拒绝代扣，报 `ERC20InsufficientAllowance`。`eth_call` 只是模拟，没有上链，不花 gas。
4. **授权 150 枚后 A 的余额变了吗？** 没变。`approve(V, 15000)` 只发出 `Approval(A, V, 15000)`，把授权额度设为 150，并没有转移代币。
5. **存入 100 枚后变了什么？** `transferFrom` 用掉了 100 的授权额度，剩余授权 150 → 50；A 余额 900 → 800，V 余额 0 → 100；V 给 A 记了一笔可提取余额 `credit(T, A)`：0 → 100。回执同时有 T 的 `Transfer(A → V, 10000)` 和 V 的 `Deposit(T, A, 10000)`。
6. **取出 50 枚改变的是授权额度还是可提取存款？** 改变的是 V 的记账 `credit(T, A)`：100 → 50；授权额度保持 50 不变。V 把 50 枚转回 A（`Transfer(V → A, 5000)` + `Withdraw(T, A, 5000)`）。
7. **撤销授权后还能取回吗？** 能。`approve(V, 0)` 只把剩余授权设为 0（`Approval(A, V, 0)`），不动已经记在 V 里的存款；`credit(T, A)` 仍为 50，A 之后还能通过 `V.withdraw` 取回这 50 枚。
8. **直接 `transfer` 给 V 行不行？** 不行。直接转账只改动 T 的账本，V 不会给 A 记账，没有 `credit`，无法通过 `withdraw` 取回。存款必须调用 `V.deposit`。
9. **回到开头的问题：给 B 的 100 枚和存进 Treasury 的 100 枚，哪一笔能自己取回？** 给 B 的 100 枚所有权已经归 B，A 不能单方面取回；存进 Treasury 的 100 枚在 V 里有 A 名下的可提取余额，A 可以自己取回（取 50 后还剩 50）。

## 五、本周收获

- 这周看清了两本账：`balanceOf` 和 `allowance` 记在代币合约 T 里，`credit` 记在 Treasury V 里。`approve` 给的是“允许 V 代扣多少”的额度，不是转钱；`transferFrom` 才会真正花掉额度。
- 上周 `A → Caller → StateBox` 里 `msg.sender` 变成中间合约的观察，这周在真实代币上得到了验证：T 看到的调用者是 V，所以授权必须发给 V。
- 读回执要同时看 `status`、日志的 `address` 和 `topics`：`Transfer` 由 T 发出，`Deposit`/`Withdraw` 由 V 发出；两笔都有 `Transfer`，只有存款那笔多出 `Deposit`，这条差别正好说明了“直接转账”和“存款记账”的不同。
- 以后在 DEX、借贷协议里还会反复遇到同一套 `approve` + `transferFrom` + 协议内部账本的模式，撤销授权只是收回未来的扣款权限，不影响已经记账的资产。

## 附录：合约源码（课程实验实现）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import {ERC20} from "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract LNotes is ERC20 {
    constructor() ERC20("Lab Notes Token", "LNOTES") {
        _mint(msg.sender, 1000 * 10 ** decimals());
    }

    function decimals() public pure override returns (uint8) {
        return 2;
    }
}
```
