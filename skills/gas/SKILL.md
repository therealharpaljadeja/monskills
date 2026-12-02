---
name: gas
description: How gas pricing works on Monad and how it differs from Ethereum. Monad charges gas based on gas_limit (not gas used), has a different base fee controller, different block gas limits, page-based storage pricing (MIP-8), linear memory capped at 8 MB, and repriced opcodes and precompiles. Fetch this skill whenever writing smart contracts, setting gas limits, estimating gas, or building any transaction-related UI on Monad incorrect gas handling can cost users real money.
---

Monad's gas pricing is EIP-1559 compatible but differs from Ethereum in critical ways. If you're building apps that submit transactions, estimate gas, or display gas costs, you need to understand these differences.

## Key Difference: Monad Charges on Gas Limit, Not Gas Used

On Ethereum, users pay for the gas actually consumed by their transaction. On Monad, users pay based on the **gas limit** they set:

```
gas_paid = gas_limit * price_per_gas
```

This exists because Monad uses asynchronous execution — block leaders build blocks before executing them, so actual gas consumption isn't known at inclusion time. This prevents DOS attacks where transactions claim cheap gas but consume expensive computation.

**What this means for developers:**

- Setting an unnecessarily high gas limit directly costs users more MON.
- Always set tight, accurate gas limits especially for transactions with known fixed costs.
- For native MON transfers, the gas cost is always 21,000. Hardcode this instead of relying on `eth_estimateGas`.

## EIP-1559 Transaction Pricing

Monad uses type 2 (EIP-1559) transactions:

```
price_per_gas = min(base_price_per_gas + priority_price_per_gas, max_price_per_gas)
```

Users specify two values when signing:
- `priority_price_per_gas` — tip for transaction prioritization within a block
- `max_price_per_gas` — safety cap on total gas price

The network controls `base_price_per_gas`, which is the same for all transactions in a block.

## Block and Transaction Limits

| Parameter | Value |
|-----------|-------|
| Block gas limit | 150M gas |
| Transaction gas limit | 30M gas |
| Minimum base fee | 100 MON-gwei (100 x 10^-9 MON) |

The 30M per-transaction limit is about 1.8x Ethereum's EIP-7825 per-transaction cap of 2^24 (~16.78M gas).

## Base Fee Controller

Monad's base fee controller is different from Ethereum's. It **increases more slowly and decreases more quickly** to prevent blockspace underutilization from overpricing.

**Controller parameters:**
- max_step_size = 1/28
- target = 120M gas (80% of block capacity)
- beta = 0.96
- epsilon = 120M

The base fee updates each block using an exponential adjustment based on how full the block was relative to the target. The formula uses exponential smoothing (beta = 0.96) to track historical variance in block fullness, producing smoother fee transitions than Ethereum's simpler mechanism.

In practice, this means gas prices on Monad are more stable and recover faster after spikes.

## Transaction Ordering

The default Monad client orders transactions using a **Priority Gas Auction**, transactions are sorted by descending total gas price (base fee + priority fee).

## Developer Guidelines

### Always Set Explicit Gas Limits for Known Costs

For operations with fixed gas costs, set the gas limit explicitly before submitting to wallets:

```typescript
// Good: explicit gas limit for a native transfer
const tx = {
  to: recipient,
  value: parseEther("1.0"),
  gasLimit: 21000n,
};
```

This is important because some wallets (like MetaMask) use `eth_estimateGas` to determine the gas limit. If that call reverts (e.g., the contract call would fail), the wallet may fall back to a very high gas limit. On Monad, the user would then pay for that entire inflated limit since **gas is charged on the limit, not on actual usage**.

### Gas Estimation in Frontend Code

When using viem or wagmi to estimate gas, remember that the estimate is what users will actually pay not a lower bound. Add only a small buffer if needed:

```typescript
// If you must estimate, keep the buffer small
const estimate = await publicClient.estimateGas({ ... });
const gasLimit = estimate + (estimate / 10n); // 10% buffer at most
```

### Displaying Gas Costs to Users

When showing gas costs in your UI, calculate from the gas limit (not "gas used" from receipts on other chains):

```typescript
const gasCost = gasLimit * gasPrice;
```

### Smart Contract Considerations

- Monad's 30M transaction gas limit is about 1.8x Ethereum's per-transaction cap, so individual transactions can be very large.
- **Never use `transfer` / `send` to pay MON.** Their 2,300-gas stipend can't cover a cold `SLOAD` (8,100 gas), so paying a contract whose `receive` or `fallback` reads storage reverts on Monad even though it succeeds on Ethereum. Use `(bool ok, ) = to.call{value: amount}(""); require(ok);` with checks-effects-interactions or a reentrancy guard.
- Re-measure any hardcoded gas values ported from Ethereum (`call{gas: N}`, ERC-4337 `verificationGasLimit` / `callGasLimit`, keeper or relayer gas limits). Cold storage and account access cost more on Monad, so these can run out of gas.
- Optimize your contracts to use less gas on Monad this directly saves users money since they pay for the limit, and tighter estimates mean tighter limits.
- If your contract has functions with predictable gas costs, document them so frontends can set explicit limits.

## Opcode Pricing Differences

Monad adjusts a few opcode prices **upward** rather than discounting everything. This achieves the same relative effect with minimal disruption. The changes reflect different resource scarcity in Monad's high-performance architecture, particularly for disk-based state operations.

### Cold Account Access is Much More Expensive

| Operation | Ethereum | Monad |
|-----------|----------|-------|
| Account access (cold) | 2,600 gas | 10,100 gas |
| Account access (warm) | 100 gas | 100 gas |

**Affected opcodes:** `BALANCE`, `EXTCODESIZE`, `EXTCODECOPY`, `EXTCODEHASH`, `CALL`, `CALLCODE`, `DELEGATECALL`, `STATICCALL`, `SELFDESTRUCT`

Contracts that call many different external contracts in one transaction cost significantly more on Monad.

### Storage is Priced per 128-Slot Page (MIP-8, `MONAD_TEN`)

Storage is no longer priced per slot. Slots are grouped into **pages of 128 consecutive slots** (`page_index = slot >> 7`), and warmth is tracked per (account, page) for the whole transaction. Touching any slot in a page warms every slot in that page. Warmth carries into child calls and back to the caller, and is undone when a frame reverts.

**SLOAD**

| Case | Gas |
|------|-----|
| First access to the page | 8,100 |
| Page already accessed | 100 |

**SSTORE** is the sum of these components:

| Component | Gas | Charged when |
|-----------|-----|--------------|
| Base | 100 | Every `SSTORE` |
| Page load | 8,000 | First access to the page (read or write) |
| Page write | 2,800 | First `SSTORE` to the page that changes a value |
| State growth | 17,000 | Each time the page's net slot count reaches a new high |

Ethereum's 20,000 (fresh slot) and 2,900 (overwrite) SSTORE costs **do not apply** on Monad. Don't port Ethereum gas math.

| Example | Gas |
|---------|-----|
| `SSTORE` a fresh slot, first access to its page | 27,900 |
| `SSTORE` a fresh slot in a page already written | 17,100 |
| `SSTORE` over a non-zero slot, first access to its page | 10,900 |
| `SSTORE` over a non-zero slot in a page already written | 100 |
| `SLOAD` another slot in a page already accessed | 100 |

An EIP-2930 access-list entry warms the whole page containing the listed key, and `eth_createAccessList` deduplicates storage keys by page.

**What this means for developers:**
- **Storage layout now affects gas.** Sequential state variables, struct fields and fixed-size array elements share pages, so reading or writing several of them costs one 8,100 page load plus 100 each.
- Mapping keys and dynamic-array data live at keccak-hashed slots, so each key usually lands on its own page and pays a full page load. Mapping-heavy or scattered layouts cost much more than packed ones.
- Pack fields that are read or written together into a struct or sequential slots.
- Gas estimates copied from Ethereum will be wrong in both directions. Always estimate against Monad (Foundry ≥ 1.8 with `network = "monad"`, or a Monad RPC).

### Memory is Linear and Capped at 8 MB (MIP-3, `MONAD_NINE`)

| | Ethereum | Monad |
|-|----------|-------|
| Memory expansion cost (w = 32-byte words) | `3w + w²/512` | `w / 2` |
| Cap | none (quadratic cost limits it) | 8 MB (8,388,608 bytes) per transaction |

- The 8 MB cap is counted **cumulatively across call frames**; memory goes back to the pool when a call returns. Expanding all the way to the cap costs 131,072 gas.
- Going over the cap halts the frame exceptionally, so it looks like an ordinary out-of-gas. Large in-memory buffers (big ABI encodings, proof data, nested calls that each allocate a lot) can fail on Monad while succeeding on Ethereum. Use a trace to tell a cap hit from a real out-of-gas.
- Below the cap, large buffers are much cheaper than on Ethereum.

### Precompile Repricing

Cryptographic precompiles cost 2-5x more on Monad:

| Precompile | Address | Ethereum | Monad | Multiplier |
|------------|---------|----------|-------|------------|
| ecRecover | 0x01 | 3,000 | 6,000 | 2x |
| ecAdd | 0x06 | 150 | 300 | 2x |
| ecMul | 0x07 | 6,000 | 30,000 | 5x |
| ecPairing | 0x08 | 45,000 + 34,000/point | 225,000 + 170,000/point | 5x |
| blake2f | 0x09 | rounds x 1 | rounds x 2 | 2x |
| point evaluation | 0x0a | 50,000 | 200,000 | 4x |

**What this means for developers:**
- Contracts relying heavily on signature verification (`ecRecover`) will use 2x the gas for those operations.
- ZK-related operations (`ecMul`, `ecPairing`, point evaluation) are 4-5x more expensive. If your contract does on-chain ZK proof verification, gas estimates from Ethereum will be significantly off.
- Factor these higher precompile costs into gas limit calculations if your contract uses them.