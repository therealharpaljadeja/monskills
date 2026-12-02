## 实时数据源

Monad 的高吞吐量（约 10,000 tps）使传统的 JSON-RPC 轮询变得不切实际。有三种实时数据源可用：

### 1. Geth 兼容 WebSocket 事件
- 标准的 `eth_subscribe`，支持 `newHeads` 和 `logs`。
- 数据在 **Proposed** 状态时发布。
- 通过第三方 RPC 提供商（Alchemy、QuickNode 等）提供。
- 最适合：从以太坊迁移且需要最小改动的应用。

### 2. Monad 扩展 WebSocket 事件
- `monadNewHeads` 和 `monadLogs` 订阅。
- 数据在 **Proposed** 状态时发布，与来源 1 时间相同（自 v0.14.0 起两者都在区块 Proposed 时触发）。
- 每个事件额外包含 `blockId`（每个提议唯一，不同于区块号）和 `commitState`（`Proposed`、`Voted`、`Finalized` 或 `Verified`），同一区块会随 `commitState` 推进而再次推送。
- 放弃是隐式的：区块未能最终确认时不会发布任何事件。请按 `blockId` 记录状态，并丢弃从未达到 `Finalized` 的提议。
- 最适合：希望无需轮询即可跟踪每个区块确认状态的应用。

### 3. 执行事件 SDK（C/C++/Rust）
- 交易级别的粒度，包含日志、调用帧和状态读写。
- 最快的选项 — 在内部驱动其他两种来源。
- 需要在与 Monad 节点相同的主机上运行自定义程序。
- 最适合：索引器、分析、MEV 和高性能基础设施。

**WebSocket 说明：**
- 订阅仅支持 WebSocket。不支持 `syncing` 和 `newPendingTransactions`。
- 公共端点：主网 `wss://rpc.monad.xyz`、`wss://rpc1.monad.xyz`、`wss://rpc3.monad.xyz`、`wss://rpc-mainnet.monadinfra.com`（`rpc2.monad.xyz` 仅支持 HTTPS）；测试网 `wss://testnet-rpc.monad.xyz`、`wss://rpc-testnet.monadinfra.com`。公共端点有速率限制，不适用于生产环境；请使用服务商端点。

**如何选择**（文档将其描述为延迟与复杂度之间的权衡，并未给出单一推荐）：
- 通过 RPC 提供商使用**来源 1**（Geth 兼容）最简单。其事件是推测性的（Proposed），不要据此入账。
- 需要知道每个区块何时变为 `Voted` / `Finalized` 时使用**来源 2**。只有来源 1 和 2 可以从第三方提供商获得。
- 仅当运行自己的节点且需要最低延迟时使用**来源 3**。
- 任何涉及资金的操作（存款入账、付款），只在区块 `Finalized` 后执行（来源 2 的 `commitState`，或与 `"finalized"` 区块号比较）。

参考：https://docs.monad.xyz/monad-arch/realtime-data/data-sources
