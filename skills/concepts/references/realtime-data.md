## Real-Time Data Sources

Monad's high throughput (~10,000 tps) makes traditional JSON-RPC polling impractical. Three real-time data sources are available:

### 1. Geth-Compatible WebSocket Events
- Standard `eth_subscribe` with `newHeads` and `logs`.
- Data publishes at **Proposed** state.
- Available via third-party RPC providers (Alchemy, QuickNode, etc.).
- Best for: apps migrating from Ethereum with minimal changes.

### 2. Monad Extended WebSocket Events
- `monadNewHeads` and `monadLogs` subscriptions.
- Data publishes at **Proposed** state, the same time as Source 1 (since v0.14.0 both fire on Proposed blocks).
- Each event adds `blockId` (unique per proposal, distinct from block number) and `commitState` (`Proposed`, `Voted`, `Finalized` or `Verified`), and the same block is re-emitted as its `commitState` advances.
- Abandonment is implicit: if a block fails to finalize, no event is published. Key state by `blockId` and drop proposals that never reach `Finalized`.
- Best for: apps that want to track each block's commitment state without polling.

### 3. Execution Events SDK (C/C++/Rust)
- Transaction-level granularity with logs, call frames, and state reads/writes.
- Fastest option — powers the other two sources internally.
- Requires running a custom program on the same host as a Monad node.
- Best for: indexers, analytics, MEV, and high-performance infrastructure.

**WebSocket notes:**
- Subscriptions are WebSocket only. `syncing` and `newPendingTransactions` are not supported.
- Public endpoints: mainnet `wss://rpc.monad.xyz`, `wss://rpc1.monad.xyz`, `wss://rpc3.monad.xyz`, `wss://rpc-mainnet.monadinfra.com` (`rpc2.monad.xyz` is HTTPS only); testnet `wss://testnet-rpc.monad.xyz`, `wss://rpc-testnet.monadinfra.com`. The public endpoints are rate-limited and not meant for production; use a provider endpoint.

**Which to choose** (the docs frame this as a latency vs. complexity trade-off, not a single recommendation):
- **Source 1** (Geth-compatible) via an RPC provider is the simplest. Its events are speculative (Proposed), so don't credit value from them.
- **Source 2** when you need to know when each block becomes `Voted` / `Finalized`. Only Sources 1 and 2 are available from third-party providers.
- **Source 3** only if you run your own node and need the lowest latency.
- For anything that moves value (crediting deposits, payouts), act only once the block is `Finalized` (Source 2 `commitState`, or compare against the `"finalized"` block number).

Reference: https://docs.monad.xyz/monad-arch/realtime-data/data-sources
