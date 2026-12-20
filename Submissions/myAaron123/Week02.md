# 第 2 周｜同样转出 100 AAR，哪一笔能自己取回？

我在 Ethereum Sepolia 上发行了 **Aaron Token（AAR）**。合约地址是 [`0xC626958CB268FE1d4C4051308479c7d23a871220`](https://sepolia.etherscan.io/address/0xC626958CB268FE1d4C4051308479c7d23a871220)。

转给 B 的 100 AAR 已经归 B。存进金库的 100 AAR，我取回了 50 枚，还能再取 50 枚。即使我把金库能从钱包划走的额度降到 0，这笔存款也仍然属于我。

## 六笔交易的记录

每行都是交易所在区块的查询结果，单位为 AAR。A 是我的测试账户，B 是指定接收地址，T 是代币合约，V 是 PKUBA Treasury。点击操作可以查看对应的交易回执。

| 操作 | A 余额 | B 余额 | V 余额 | 剩余授权 `allowance(A,V)` | 可取存款 `credit(T,A)` |
| --- | ---: | ---: | ---: | ---: | ---: |
| [1. 部署并发行](https://sepolia.etherscan.io/tx/0x72a121aaf6f52b2fc12e99988e0d782c5c43998d984df67a52dee5010814d608) | 1,000 | 0 | 0 | 0 | 0 |
| [2. 转给 B 100 枚](https://sepolia.etherscan.io/tx/0x0ea93561f6035f85e951fd1c2a2b7937fa54b2dcc8615a1419fe49786e2102d0) | 900 | 100 | 0 | 0 | 0 |
| [3. 授权 V 使用 150 枚](https://sepolia.etherscan.io/tx/0x5d9bef5f3554a19e3528079411aa6de28b27a042d0faf88af645fc2bb668a670) | 900 | 100 | 0 | 150 | 0 |
| [4. 存入 100 枚](https://sepolia.etherscan.io/tx/0x501b6e680e6539af89ef82c64c9262e482f0c5e771730de4d80b88b8d5cb6b7a) | 800 | 100 | 100 | 50 | 100 |
| [5. 取出 50 枚](https://sepolia.etherscan.io/tx/0x492f5f960b51883f27a0a2e159548b75dd47456c48f1d38a5e44817418985a61) | 850 | 100 | 50 | 50 | 50 |
| [6. 撤销授权](https://sepolia.etherscan.io/tx/0x6c0a7529c21990e4273221ec26521c900ff6dd6e79081ec147d4dc2cd8e4ecb5) | 850 | 100 | 50 | 0 | 50 |

## 从回执里看代币去了哪里

**发行时已经有一条转账事件。** 我用 OpenZeppelin ERC-20 的默认 18 位小数，在构造函数里一次性给 A 铸造了 1,000 枚，合约里记录的总量是 `1000 × 10^18`。部署回执里第一条 `Transfer` 的来源是零地址，表示铸造。

**转账时要看事件里的收款人。** 第 2 笔交易的 `value` 是 0 ETH。实际看到的外层 `to` 是 MetaMask 的 [DelegationManager](https://github.com/MetaMask/delegation-framework/blob/main/documents/Deployments.md)，这次钱包使用了智能账户。解码后，里面调用的是代币合约 T 的 `transfer(B, 100 × 10^18)`。T 发出的 `Transfer` 记录了 A 转给 B 100 枚，B 的余额也从 0 变成了 100。

**钱包有余额，金库也要获得授权。** 第 2 笔之后，我用 A 的身份通过 `eth_call` 模拟存入 100 枚，得到了 `ERC20InsufficientAllowance`。当时 A 有 900 枚，但调用 T 的 `transferFrom` 的是 V，V 能划走的额度为 0。模拟没有发出交易。

第 3 笔授权后，钱包余额仍是 900。第 4 笔调用 V 的 `deposit` 时，T 发出 `Transfer`，V 还发出 `Deposit`，把这 100 枚记到我名下。第 5 笔提款减少了存款，没有消耗授权额度。

此时授权和存款恰好都剩 50 枚。为验证它们能独立变化，我在第 6 笔把授权清零后，又用 `eth_call` 模拟取出剩余的 50 枚。模拟成功了。重新查询，授权仍为 0，存款仍为 50，和第一周看到的模拟调用一样，链上状态没有改变。
