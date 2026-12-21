# Week 02 · ERC-20 授权与链上资产流动

## 0. 环境与地址

- 网络：Ethereum Sepolia（chainId `11155111`）
- 工具版本：Foundry v1.10.1（`forge` / `cast`）、OpenZeppelin Contracts `v5.4.0`
- 测试账户 A（专用测试 keystore）：[`0xe74412a78b347342503ac392E261eAD50C87C48E`](https://sepolia.etherscan.io/address/0xe74412a78b347342503ac392E261eAD50C87C48E)（通过 Google Cloud Sepolia Faucet 领取 `0.05 Sepolia ETH`）
- 指定接收地址 B：[`0x22C20845Cc25612d6daBDDd6274627f9749006c6`](https://sepolia.etherscan.io/address/0x22C20845Cc25612d6daBDDd6274627f9749006c6)
- 我发行的 ERC-20 合约 T：[`0x09f25392a57977c4b402543c0582560e591023c7`](https://sepolia.etherscan.io/address/0x09f25392a57977c4b402543c0582560e591023c7)
- PKUBA Treasury 合约 V：[`0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B`](https://sepolia.etherscan.io/address/0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B)
- 代币参数：`name = "Holly Token"`，`symbol = "HOLLY"`，`decimals = 2`，发行量 `S = 100000`（即 `1,000.00 HOLLY`，可被 20 整除：10% = `10000`，15% = `15000`，5% = `5000`）

## 1. 合约代码与上链前测试

### MyToken.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;

import {ERC20} from "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyToken is ERC20 {
    uint8 private constant TOKEN_DECIMALS = 2;
    uint256 private constant INITIAL_SUPPLY = 1_000 * (10 ** TOKEN_DECIMALS);

    constructor() ERC20("Holly Token", "HOLLY") {
        _mint(msg.sender, INITIAL_SUPPLY);
    }

    function decimals() public pure override returns (uint8) {
        return TOKEN_DECIMALS;
    }
}
```

构造函数中通过 `_mint(msg.sender, INITIAL_SUPPLY)` 把全部 `S = 100000` 一次性铸造给部署者 A，合约没有暴露其他增发入口，也未修改转账逻辑（无手续费）。

正式向 Sepolia 发交易前，我先写了单元测试和针对真实 Treasury 合约 V 的 Sepolia fork 测试（`forge test`），4 项测试全部通过，提前确认了 `deposit` / `withdraw` / `credit` 接口、未授权时的回滚原因以及 `Deposit` / `Withdraw` 事件格式。

## 2. Lab 1｜发行代币与向 B 转账

### 第 1 笔 · 部署并发行代币

- **交易哈希**：[`0x4c09066ebbcb4882f3dde0c9bec258f3c3d17776dd51ecd461158dc6b71af8b3`](https://sepolia.etherscan.io/tx/0x4c09066ebbcb4882f3dde0c9bec258f3c3d17776dd51ecd461158dc6b71af8b3)（区块 `12381403`，`status = 1`，`gasUsed = 6182040`）
- **交易 `to`**：`null`（合约创建交易），新合约地址 `T = 0x09f25392a57977c4b402543c0582560e591023c7`
- **链上状态**：`totalSupply() = 100000`，`balanceOf(A) = 100000`，`balanceOf(B) = 0`，`balanceOf(V) = 0`
- **回执中的第一条 `Transfer` 事件**：
  - 发出者：`T`
  - `from`：`0x0000000000000000000000000000000000000000`（零地址）
  - `to`：`0xe74412a78b347342503ac392E261eAD50C87C48E`（A）
  - `value`：`100000`（`0x186a0`）
- **为什么还没给任何人转账就有 `Transfer`？**  
  构造函数执行了 `_mint(A, S)`。OpenZeppelin 的 ERC-20 在铸造时直接把 `totalSupply` 和 A 的余额加上 `S`，并按 ERC-20 标准发出一条 `Transfer(address(0), A, S)` 事件——“从零地址转出”就代表新代币被凭空铸造出来，方便浏览器和索引器追踪发行源头。

### 第 2 笔 · 向指定地址 B 转账 10%（`S / 10 = 10000`）

- **调用**：`T.transfer(B, 10000)`
- **交易哈希**：[`0xa4d0e8ca8424ae9b2bb05bd84a39bfda049186997f930d3c76b361a3eb4d4612`](https://sepolia.etherscan.io/tx/0xa4d0e8ca8424ae9b2bb05bd84a39bfda049186997f930d3c76b361a3eb4d4612)（区块 `12381404`，`status = 1`，`gasUsed = 141349`）
- **动手前猜想**：ERC-20 转账不是原生 ETH 转账，交易外层的 `to` 应该是代币合约 `T` 而不是接收人 `B`，真正的接收方写在 calldata 和事件日志里。
- **实际回执核对**（与猜想一致）：
  - 交易外层 `to`：`0x09f25392a57977c4b402543c0582560e591023c7`（即 `T`）
  - 交易 `value`：`0 ETH`，calldata 函数选择器：`0xa9059cbb`（`transfer(address,uint256)`）
  - `logs` 中只有 1 条由 `T` 发出的 `Transfer(A, B, 10000)`（data `0x...2710`）
  - 余额变化：`balanceOf(A)` 从 `100000 → 90000`，`balanceOf(B)` 从 `0 → 10000`，`balanceOf(V)` 仍为 `0`
- **结论**：即使外层 `value` 是 `0 ETH`、`to` 也不是 `B`，只要看代币合约 `T` 发出的 `Transfer` 事件里的 `to` 和 `value`，再对照 `balanceOf(B)` 的变化，就能确认这 100 HOLLY 转给了 `B`。

## 3. Lab 2｜模拟存款、授权、存入、取出与撤销授权

### 授权前：用 `eth_call` 模拟 `V.deposit(T, 10000)`

在第 3 笔授权之前，先用 A 的身份通过 `eth_call` 模拟存款（不签名、不发交易）：

```bash
cast call "$V" "deposit(address,uint256)" "$T" 10000 --from "$A" --rpc-url "$RPC_URL"
```

- **实际报错**：
  ```text
  Error: execution reverted: ERC20InsufficientAllowance(0x89a4A2E316139b67C7C458A1eF5B924a948c6E0B, 0, 10000)
  data: 0xfb8f41b200000000000000000000000089a4a2e316139b67c7c458a1ef5b924a948c6e0b...2710
  ```
- **为什么 A 明明有 90000（900 HOLLY），却存不进去？**  
  这次存款不是 A 直接调用 `T.transfer`，而是跨合约调用 `A → V → T`：A 调用 `V.deposit(T, 10000)`，V 再去调用 `T.transferFrom(A, V, 10000)`。站在代币合约 `T` 的视角，这一层的 `msg.sender` 是 **V** 而不是 A。`transferFrom` 会检查 `allowance(A, V)`，此时额度是 `0 < 10000`，因此直接以 `ERC20InsufficientAllowance(spender=V, allowance=0, needed=10000)` 回滚。模拟执行不上链，A 的 nonce 和所有余额、授权、`credit` 均保持不变。

### 六笔交易与链上状态总表

下表数值均为最小单位（`decimals = 2`，`10000 = 100.00 HOLLY`），每一行对应该笔交易确认后的链上查询结果：

| 序号 | 操作 | 区块 | `balanceOf(A)` | `balanceOf(B)` | `balanceOf(V)` | `allowance(A, V)` | `credit(T, A)` | `gasUsed` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | [部署 `MyToken` 并 `_mint` 给 A](https://sepolia.etherscan.io/tx/0x4c09066ebbcb4882f3dde0c9bec258f3c3d17776dd51ecd461158dc6b71af8b3) | 12381403 | 100000 | 0 | 0 | 0 | 0 | 6182040 |
| 2 | [`T.transfer(B, 10000)`（转 B 10%）](https://sepolia.etherscan.io/tx/0xa4d0e8ca8424ae9b2bb05bd84a39bfda049186997f930d3c76b361a3eb4d4612) | 12381404 | 90000 | 10000 | 0 | 0 | 0 | 141349 |
| 模拟 | `eth_call V.deposit(T, 10000)`（未上链，回滚 `ERC20InsufficientAllowance`） | — | 90000 | 10000 | 0 | 0 | 0 | — |
| 3 | [`T.approve(V, 15000)`（授权 15%）](https://sepolia.etherscan.io/tx/0x7d738ad10163e7158a401e8284b5e6e560422c65f367f4fb3dcd2038423a2d4a) | 12381416 | 90000 | 10000 | 0 | 15000 | 0 | 128800 |
| 4 | [`V.deposit(T, 10000)`（存入 10%）](https://sepolia.etherscan.io/tx/0xc5dfd077b57f27860f68c1ae1864bf72a2b18a961e853207d645475ceaf0c429) | 12381417 | 80000 | 10000 | 10000 | 5000 | 10000 | 277009 |
| 5 | [`V.withdraw(T, 5000)`（取出 5%）](https://sepolia.etherscan.io/tx/0x875b5c12929071748a667d7897be93449ba3ef9300c0e4d0da500a44c56d979f) | 12381418 | 85000 | 10000 | 5000 | 5000 | 5000 | 64884 |
| 6 | [`T.approve(V, 0)`（撤销授权）](https://sepolia.etherscan.io/tx/0x951a508cbb39fce475e5d44ba0b7f8757b5c0bb31b0e6a3f466cfd79a1eb34fb) | 12381420 | 85000 | 10000 | 5000 | 0 | 5000 | 24685 |

### 逐步观察

1. **第 3 笔 · 授权 15%（[`0x7d738ad1...23a2d4a`](https://sepolia.etherscan.io/tx/0x7d738ad10163e7158a401e8284b5e6e560422c65f367f4fb3dcd2038423a2d4a)）**  
   - 外层 `to = T`，选择器 `0x095ea7b3`（`approve(address,uint256)`），发出 `Approval(A, V, 15000)` 事件。
   - **A 的余额变了吗？** 没有。`balanceOf(A)` 依然是 `90000`，`balanceOf(V)` 依然是 `0`。`approve` 只是在 `T` 的授权表里记下“允许 V 最多从 A 划走 15000”，并不发生实际代币转移，`credit(T, A)` 也仍为 `0`。

2. **第 4 笔 · 存入 10%（[`0xc5dfd077...af0c429`](https://sepolia.etherscan.io/tx/0xc5dfd077b57f27860f68c1ae1864bf72a2b18a961e853207d645475ceaf0c429)）**  
   - 外层 `to = V`，选择器 `0x47e7ef24`（`deposit(address,uint256)`）。
   - 回执里有 **2 条事件**：
     1. `T` 发出的 `Transfer(A, V, 10000)`（`V` 通过 `transferFrom` 把代币从 A 划到自己名下）；
     2. `V` 发出的 `Deposit(T, A, 10000)`（`topics` 里同时索引了代币地址 `T` 和存款人 `A`）。
   - **还剩多少授权额度？** `allowance(A, V)` 从 `15000` 扣减为 `5000`（OpenZeppelin ERC-20 在 `transferFrom` 时，只要授权额不是 `type(uint256).max`，就会按实际划转数量扣减额度）。同时 `V` 内部账本记下 `credit(T, A) = 10000`，`balanceOf(A) = 80000`，`balanceOf(V) = 10000`。

3. **第 5 笔 · 取出 5%（[`0x875b5c12...6d979f`](https://sepolia.etherscan.io/tx/0x875b5c12929071748a667d7897be93449ba3ef9300c0e4d0da500a44c56d979f)）**  
   - 外层 `to = V`，选择器 `0xf3fef3a3`（`withdraw(address,uint256)`）。
   - 回执里同样有 **2 条事件**：`T` 发出的 `Transfer(V, A, 5000)`，以及 `V` 发出的 `Withdraw(T, A, 5000)`。
   - **变的是授权额度，还是可提取存款？** 变的是可提取存款 `credit(T, A)`（`10000 → 5000`），而 `allowance(A, V)` 保持 `5000` 不变。原因是提款时代币本来就已经在 `V` 的地址上，由 `V` 调用 `T.transfer(A, 5000)` 转回给 A，不需要再消耗 A 给 V 的代扣授权。

4. **第 6 笔 · 撤销授权（[`0x951a508c...eb34fb`](https://sepolia.etherscan.io/tx/0x951a508cbb39fce475e5d44ba0b7f8757b5c0bb31b0e6a3f466cfd79a1eb34fb)）**  
   - 调用 `T.approve(V, 0)`，发出 `Approval(A, V, 0)`，`allowance(A, V)` 从 `5000` 变为 `0`。
   - **现在还能取回多少？** `credit(T, A)` 仍然是 `5000`（50 HOLLY），不受撤权影响。
   - 为了验证这一点且严格保持 6 笔交易，我在撤权后又用 A 做了一次只读模拟：
     ```bash
     cast call "$V" "withdraw(address,uint256)" "$T" 5000 --from "$A" --rpc-url "$RPC_URL"
     # 返回 0x（模拟成功），链上 allowance 仍为 0，credit 仍为 5000
     ```
     说明即使把授权额度清零，V 也无法再从我的钱包里划走新的代币，但我已经存进金库的剩余 5% 依然可以全部取回。

## 4. 核心问题对比与本周收获

### 开篇问题：两笔各 100 枚（10%）的代币，哪一笔能自己取回来？

**存进 PKUBA Treasury（V）的那 100 HOLLY 能自己取回来，直接转给 B 的 100 HOLLY 不能。**

- **转给 B 的 100 HOLLY（第 2 笔）**：调用 `T.transfer(B, 10000)` 只修改了代币合约 `T` 内部的余额表（`balances[A] -= 10000`，`balances[B] += 10000`），并留下一条 `Transfer(A, B, 10000)` 事件。B 是独立的外部地址，没有任何合约为 A 记录可提取债权，A 没有 B 的私钥就无法单方面转回。
- **存入 V 的 100 HOLLY（第 4 笔）**：通过 `A → V → T` 完成 `approve` + `transferFrom`，代币虽然同样转到了 `V` 的地址余额里（`Transfer(A, V, 10000)`），但 `V` 同时在自己的状态变量 `credit(T, A)` 中为 A 记下了 10000 的存款凭证，并额外发出 `Deposit(T, A, 10000)` 事件。因此 A 可以随时凭 `credit` 调用 `V.withdraw` 取回（本次已取回 50 HOLLY，剩余 50 HOLLY 在撤权后仍可取出）。这也解释了任务说明里的提醒：如果直接用 `transfer` 把代币转到 `V` 而不走 `deposit`，`V` 不会增加 `credit(T, A)`，那部分代币同样取不出来。

### 对比第 2 笔与第 4 笔回执

| 对比项 | 第 2 笔：直接转给 B | 第 4 笔：存入 Treasury |
| --- | --- | --- |
| 外层交易 `to` | 代币合约 `T` | 金库合约 `V` |
| 调用路径 | `A → T.transfer` | `A → V.deposit → T.transferFrom` |
| `T` 看到的 `msg.sender` | `A` | `V` |
| 是否消耗 `allowance(A, V)` | 否 | 是（`15000 → 5000`） |
| `Transfer` 事件 | `Transfer(A, B, 10000)`（由 `T` 发出） | `Transfer(A, V, 10000)`（由 `T` 发出） |
| `Deposit` 事件 | **无** | **有**：`Deposit(T, A, 10000)`（由 `V` 发出） |
| 是否形成可取回存款 `credit` | 否 | 是（`credit(T, A) = 10000`） |

### 本周收获

1. **ERC-20 代币本质上是一份运行在合约里的账本**：钱包并不“装着”代币，余额、授权都记在代币合约 `T` 的存储里；看一笔 ERC-20 交易不能只看外层 `to` 和 `value`，必须结合 calldata、事件日志和调用前后的状态读数一起核对。
2. **`approve` + `transferFrom` 是合约代管资产的标准入口**：跨合约调用时每一层的 `msg.sender` 都是直接调用者，所以用户必须先授权给中间合约（如 Treasury、DEX Router、借贷池），中间合约才能通过 `transferFrom` 划走用户代币；未授权时哪怕余额充足也会因 `ERC20InsufficientAllowance` 回滚。
3. **授权额度（`allowance`）与协议内存款（`credit`）是两套独立账本**：授权管的是“外部合约还能从我钱包扣多少”，存款管的是“我已经存进协议、还能取回多少”。存款同时消耗 `allowance` 并增加 `credit`，提款只扣 `credit` 不动 `allowance`，撤销授权只把 `allowance` 清零而不会清空 `credit`。

## 5. Gas 消耗小结

- 账户 A 起始余额：`0.05000000 Sepolia ETH`
- 6 笔交易后余额：`0.04931812 Sepolia ETH`（最终 nonce = `6`）
- 6 笔交易总 gas 费用：`0.00068188 Sepolia ETH`（其中部署合约占 `6182040` gas，约 `0.00061820 ETH`；后续 5 笔合计约 `0.00006368 ETH`）
