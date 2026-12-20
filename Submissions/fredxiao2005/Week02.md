# Week 2 实验报告｜ERC-20 授权与链上资产流动

**Sepolia 代币合约 T**　[0x9761EA2635B96CB9c73c971b206DC79A43e6B963](https://sepolia.etherscan.io/address/0x9761EA2635B96CB9c73c971b206DC79A43e6B963)

## 两笔 100 枚的去向

把 100 FLT 转给 B 后，我不能单方面把它取回。通过 Treasury 的 `deposit` 存入另 100 FLT 时，Treasury 会给我记一笔可提取的存款。取出 50 FLT 再撤销授权，剩下的 50 FLT 仍然可以取回。

## 实验记录

我用 OpenZeppelin Contracts 5.4.0 编写了 Fred Learning Token（FLT）。构造函数一次性向部署者 A 铸造 1,000 枚，保留两位小数，因此总量 S 为 100,000 个最小单位。首次 `Transfer` 的来源是零地址，表示铸造。之后没有增发入口。

我用同一个[测试账户 A](https://sepolia.etherscan.io/address/0x57c4830B164b85A42f954F6eCC728Fd66aAe9f29) 在 Ethereum Sepolia 上完成了六笔交易。B 是[指定接收地址](https://sepolia.etherscan.io/address/0x22C20845Cc25612d6daBDDd6274627f9749006c6)，V 是[PKUBA Treasury](https://sepolia.etherscan.io/address/0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B)。六笔回执均显示成功。下表按每笔交易所在区块结束时的状态列出，单位为 FLT。点击操作可查看交易。

| 操作 | 区块 | A 余额 | B 余额 | V 余额 | 剩余授权 | 可提存款 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [部署 T](https://sepolia.etherscan.io/tx/0x3e76dd07bf5195cb7042af75a84ed8f06e7279e5630144e5dd3f82573c3432f8) | 12376677 | 1000 | 0 | 0 | 0 | 0 |
| [转给 B 100](https://sepolia.etherscan.io/tx/0xdcb2e615dc25eb325ff27be286c237da4d56b4e250f1ef10137bfa5fd4fb5098) | 12376682 | 900 | 100 | 0 | 0 | 0 |
| [授权 V 150](https://sepolia.etherscan.io/tx/0x45fd5dd8abb370665991a4effc1d0fe9b44d1cc618f27eae63bdf9b6e5adf981) | 12376684 | 900 | 100 | 0 | 150 | 0 |
| [存入 100](https://sepolia.etherscan.io/tx/0x8cfc2f8e4beb5ac80b9fe069211e94fdcc2aa7eca62edc3d80f5e33b2f15a8fc) | 12376691 | 800 | 100 | 100 | 50 | 100 |
| [取出 50](https://sepolia.etherscan.io/tx/0xccf19af7dd62a9a883fe0ab468558e869d597596f3d73994e373c950cfb2509d) | 12376693 | 850 | 100 | 50 | 50 | 50 |
| [撤销授权](https://sepolia.etherscan.io/tx/0x66343ec3605ba4a6834eb295f7ffb6cbc8bd6f78dbb59299391d46eea28a60db) | 12376696 | 850 | 100 | 50 | 0 | 50 |

## 我如何判断资产去了哪里

我原以为第二笔交易的 `to` 会是 T。查阅链上交易后发现，第 2、4、5 笔的外层 `to` 都是同一个[中间合约](https://sepolia.etherscan.io/address/0xdb9B1e94B5b69Df7e401DDbedE43491141047dB3)。三笔交易的 `value` 都是 0 ETH，单看这两个字段无法判断 FLT 的去向。

第二笔中，T 发出 `Transfer(A, B, 10000)`，B 的余额从 0 增至 100 FLT。第四笔中，T 发出 `Transfer(A, V, 10000)`，V 还发出 `Deposit(T, A, 10000)`，我的可提存款随之增至 100 FLT。第五笔中，`Transfer(V, A, 5000)` 和 `Withdraw(T, A, 5000)` 对应同一笔提款。

授权前，A 有 900 FLT，通过 `eth_call` 模拟存入 100 FLT 却触发了 `ERC20InsufficientAllowance(V, 0, 10000)`。沿着 A → V → T 的调用顺序看，T 执行 `transferFrom` 时看到的调用者是 V，当时 A 给 V 的额度为零。授权 150 后，存款消耗了 100 的额度。

提款时，V 从自己的余额中转出代币，同时扣减 `credit(T, A)`，无需再动用 `allowance(A, V)`。第六笔撤销授权后，A、B、V 分别持有 850、100、50 FLT，合计仍为 1,000 FLT。

## 本地对照实验

我用 Foundry 和简化版 Treasury 额外测试了两种情况，两项测试均通过。撤销授权后可以取清余下的 50 FLT。另起一组测试，直接向 V 转入 100 FLT，V 的余额虽然增加，但我的存款仍为零，连一个最小单位也无法提取。这让我理解了为什么要同时核对代币余额和协议内部账本。
