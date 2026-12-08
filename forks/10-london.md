# London (and the Glaciers)

| Date | Block | EIPs |
|------|-------|------|
| 2021-08-05 | 12,965,000 | [1559](https://eips.ethereum.org/EIPS/eip-1559), [3198](https://eips.ethereum.org/EIPS/eip-3198), [3529](https://eips.ethereum.org/EIPS/eip-3529), [3541](https://eips.ethereum.org/EIPS/eip-3541), [3554](https://eips.ethereum.org/EIPS/eip-3554) |

## In plain words

Before, users guessed a fee and often overpaid. London introduced a **base fee** set by the protocol from how busy the network is, plus an optional **tip**. The base fee is destroyed (burned) and the tip goes to the block producer.

## Why it happened

The first-price gas auction made fees hard to predict.

## EIP-1559

For a valid transaction, the effective gas price is:

`baseFeePerGas + min(maxPriorityFeePerGas, maxFeePerGas - baseFeePerGas)`

The transaction must set `maxFeePerGas` at least as high as the block's base fee.

- The **base fee** moves with demand and is burned.
- The **effective priority fee** goes to the block producer.

## Other changes

- **3198**: `BASEFEE` opcode (`block.basefee`).
- **3529**: refunds capped at one fifth of gas used; the `SELFDESTRUCT` refund was removed. Gas tokens stopped making sense.
- **3541**: new code cannot start with `0xEF` (reserved).
- **3554**: difficulty bomb delay.

## Example

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract KeeperGate {
    uint256 public constant MAX_BASE_FEE = 30 gwei;

    function canHarvest() external view returns (bool) {
        require(block.basefee <= MAX_BASE_FEE, "too expensive now");
        return true;
    }
}
```

**Reading the code:**

- `block.basefee` is the current block's base fee, not the transaction's full effective gas price (which can also include a tip).
- `canHarvest` is a read-only condition check. A keeper can query it off-chain, then submit a separate state-changing transaction when the condition is satisfied.
- A **keeper** is an automation bot or service that submits transactions when specified on-chain conditions are met.

## Frontend and backend

Wallets and transaction builders should set `maxFeePerGas` and `maxPriorityFeePerGas` based on current network conditions rather than assuming a single fixed `gasPrice`.

## Glacier forks (difficulty bomb delays)

| Fork | Date | Block | EIP |
|------|------|-------|-----|
| Arrow Glacier | 2021-12-09 | 13,773,000 | [4345](https://eips.ethereum.org/EIPS/eip-4345) |
| Gray Glacier | 2022-06-30 | 15,050,000 | [5133](https://eips.ethereum.org/EIPS/eip-5133) |

## Key takeaways

- Do not design economics around gas refunds.
- `block.basefee` is the current block's value, not a forecast.

## Sources

- [EIP-1559: Fee market](https://eips.ethereum.org/EIPS/eip-1559)
- [EIP-3529: Reduction in refunds](https://eips.ethereum.org/EIPS/eip-3529)
- [EIP-3198: BASEFEE](https://eips.ethereum.org/EIPS/eip-3198)

---
[← Berlin](09-berlin.md) · [Overview](../README.md) · [Next →](11-paris-merge.md)
