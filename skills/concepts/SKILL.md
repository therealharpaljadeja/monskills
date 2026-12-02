---
name: concepts
description: Monad architecture concepts that affect how developers build apps — async execution, parallel execution, block states, reserve balance, EIP-7702, real-time data sources, and execution events. Fetch this skill when the developer needs to understand Monad-specific behavior that differs from Ethereum.
---

Monad is Ethereum-compatible but its architecture introduces behaviors that developers must understand. Only fetch the references relevant to the task at hand.

## What to Fetch by Task

| I'm dealing with... | Fetch |
|----------------------|-------|
| Newly funded accounts can't send transactions, funding delays | [async-execution.md](./references/async-execution.md) |
| Whether existing Solidity contracts need changes for Monad | [parallel-execution.md](./references/parallel-execution.md) |
| Choosing between `latest`, `safe`, `finalized` block tags | [block-states.md](./references/block-states.md) |
| Transaction reverts due to low balance, 10 MON floor, emptying transactions | [reserve-balance.md](./references/reserve-balance.md) |
| Smart wallet delegation, EIP-7702, session keys, gas sponsorship | [eip-7702.md](./references/eip-7702.md) |
| Subscribing to events, WebSocket feeds, high-throughput data ingestion | [realtime-data.md](./references/realtime-data.md) |
| Block lifecycle events, speculative data, BLOCK_START/QC/FINALIZED | [execution-events.md](./references/execution-events.md) |

## Quick Summary

- **Async execution:** Consensus and execution are decoupled. 3-block delayed state view. Newly funded accounts need ~0.9s before sending txs.
- **Parallel execution:** Optimistic concurrency — identical results to Ethereum. No contract changes needed.
- **Block states:** Proposed → Voted → Finalized → Verified. Maps to `latest` / `safe` / `finalized`; `latest` is speculative (Proposed), so settle on `finalized`.
- **Reserve balance:** 10 MON floor per EOA. Inflight txs from the last 3 blocks share a gas budget of min(10 MON, balance); only one below-reserve (emptying) tx per 3 blocks. Violating txs are included, revert and still pay gas.
- **EIP-7702:** EOAs delegate to contracts for smart wallet features. 10 MON floor applies. No CREATE/CREATE2 in delegated context.
- **Real-time data:** 3 sources — Geth-compatible WS, Monad extended WS, Execution Events SDK. Most apps use source 1.
- **Execution events:** Consensus events track block state transitions. Execution events are speculative EVM traces.
