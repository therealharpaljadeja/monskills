## 区块状态

Monad 区块经历四个状态。每个状态映射到一个常见的以太坊 JSON-RPC 标签：

| 状态 | 描述 | JSON-RPC 标签 |
|-------|-------------|--------------|
| **Proposed** | 领导者提议了区块，尚无投票。已推测性执行。 | `"latest"` |
| **Voted** | 超过三分之二的验证者投了赞成票（法定人数证书）。 | `"safe"` |
| **Finalized** | 存在 QC-squared — 不经硬分叉则不可逆。 | `"finalized"` |
| **Verified** | 延迟的 Merkle 根已最终确认 — 执行输出由超多数验证者达成一致。 | — |

**这对开发者意味着什么：**

- 自 v0.13.0 起，`"latest"` 返回 **Proposed**（推测性）区块。从以太坊移植过来、把 `latest` 当作已结算的代码在 Monad 上是错误的。`"pending"` 受支持，但行为与 `"latest"` 相同。
- 使用 `"latest"` 进行快速读取。对未最终确认区块的相同调用，返回结果可能会变化。
- 使用 `"safe"` 获取有验证者支持但理论上仍可能回退的数据。
- 使用 `"finalized"` 进行价值结算：跨链桥、充值、付款入账、确认提款。
- 按交易哈希查询时，先将收据的 `blockNumber` 与 `"finalized"` 区块高度（在客户端跟踪）比较，再据此执行操作。
- 当共识领先于执行时，区块可能跳过 `Voted`，直接从 `Proposed` 变为 `Finalized`。不要要求看到每个状态。
- `Verified` 没有对应的 JSON-RPC 标签。最新已验证区块为 `latest_finalized_block - execution_delay`。
- 提议区块会进行推测性执行。在极少数情况下，消费实时数据的应用可能会看到来自未成为规范链的区块的数据。
- 由于 300 毫秒的出块时间和 600 毫秒的最终确认时间，这些状态之间的转换非常快。

参考：https://docs.monad.xyz/monad-arch/consensus/block-states
