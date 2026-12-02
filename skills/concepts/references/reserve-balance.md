## Reserve Balance

Reserve balance is a safety mechanism that prevents transactions from failing due to insufficient gas in the asynchronous execution model. It sets a **10 MON reserve** (`user_reserve_balance`) per EOA. `k` = 3 blocks (~0.9 seconds); `D` denotes the same parameter elsewhere in the docs.

**What this means for developers:**

- **Most apps won't be affected.** This only matters for accounts with low MON balances.
- **Consensus (inclusion) rule, for senders:** all of an account's inflight transactions (included less than `k` blocks ago) share a gas budget of `min(10 MON, balance in the lagged execution state)`. Several transactions from the same account can land in the same block as long as their combined gas spend fits that budget. There is no "one transaction per 3 blocks" limit on inclusion.
- **Execution rule:** a transaction reverts for value spend if the account's ending balance (before refunds) dips below `min(starting_balance, 10 MON)`. For the sender, the ending balance may be lower by at most the transaction's gas spend.
- **Violating transactions are still included and still pay gas.** They revert, and the only effect is gas being deducted from the sender. Treat a `reverted` receipt as a failure.
- **Emptying transaction exception:** an account can dip below the reserve (e.g. withdraw its full balance) **once every `k` blocks**, only if all of these hold:
  1. the sender is undelegated;
  2. the sender has not sent any other transaction within the past `k` blocks;
  3. nobody has sent a delegation or undelegation request for the sender within the past `k` blocks, including in this transaction.
  If that first inflight transaction used the exception, the consensus budget above is further reduced by its value spend. A second below-reserve transaction inside the window is included but reverts.
- **EIP-7702 delegated accounts cannot use the emptying exception.** They are always held to the 10 MON floor when their balance decreases.
- **Detecting it onchain:** the reserve balance precompile at `0x1001` (MIP-4) exposes `dippedIntoReserve()` (selector `0x3a61584e`, 100 gas), which returns a `bool`. It must be invoked via `CALL`; `STATICCALL`, `DELEGATECALL` and `CALLCODE` revert, so don't declare it `view` in your interface.
- **Detecting it offchain:** `eth_call` returns a `reserve balance violation` error (v0.14.2+), and `eth_fillTransaction` returns `reserve balance violation` instead of `insufficient balance` (v0.14.1+). Don't match on the old `insufficient balance` string.
- Inflated gas limits count against the budget (consensus budgets `gas_limit * max_fee`), so tight gas limits matter more for low-balance accounts.

Reference: https://docs.monad.xyz/developer-essentials/reserve-balance
