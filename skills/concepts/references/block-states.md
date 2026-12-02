## Block States

Monad blocks progress through four states. Each maps to a familiar Ethereum JSON-RPC tag:

| State | Description | JSON-RPC Tag |
|-------|-------------|--------------|
| **Proposed** | Leader proposed the block, no votes yet. Speculatively executed. | `"latest"` |
| **Voted** | Supermajority of validators voted affirmatively (Quorum Certificate). | `"safe"` |
| **Finalized** | QC-squared exists — irreversible without a hard fork. | `"finalized"` |
| **Verified** | Delayed merkle root finalized — execution outputs agreed upon by supermajority. | — |

**What this means for developers:**

- Since v0.13.0, `"latest"` returns the **Proposed** (speculative) block. Code ported from Ethereum that treats `latest` as settled is wrong on Monad. `"pending"` is supported but behaves the same as `"latest"`.
- Use `"latest"` for fast reads. Responses for unfinalized blocks can change between identical calls.
- Use `"safe"` for data that has validator backing but could theoretically revert.
- Use `"finalized"` for value settlement: bridges, deposits, payment crediting, confirming withdrawals.
- For transaction-hash lookups, compare the receipt's `blockNumber` against the `"finalized"` block height (tracked client-side) before acting on it.
- A block may skip `Voted` and go straight from `Proposed` to `Finalized` when consensus is ahead of execution. Don't require seeing every state.
- `Verified` has no JSON-RPC tag. The latest verified block is `latest_finalized_block - execution_delay`.
- Proposed blocks undergo speculative execution. In rare cases, apps consuming real-time data may see data from blocks that don't become canonical.
- With 300ms block time and 600ms finality, the progression through these states is very fast.

Reference: https://docs.monad.xyz/monad-arch/consensus/block-states
