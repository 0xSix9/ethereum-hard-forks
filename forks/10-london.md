# London (and the Glaciers)

| Date | Block | EIPs |
|------|-------|------|
| 2021-08-05 | 12,965,000 | [1559](https://eips.ethereum.org/EIPS/eip-1559), [3198](https://eips.ethereum.org/EIPS/eip-3198), [3529](https://eips.ethereum.org/EIPS/eip-3529), [3541](https://eips.ethereum.org/EIPS/eip-3541), [3554](https://eips.ethereum.org/EIPS/eip-3554) |

## Why it happened
The first-price gas auction made fees hard to predict.

## EIP-1559
`fee paid per gas = base fee + priority fee`, capped by `maxFeePerGas`.
- The **base fee** moves with demand and is burned.
- The **priority fee** goes to the block producer.

## Other changes
- **3198**: `BASEFEE` opcode (`block.basefee`).
- **3529**: refunds capped at one fifth of gas used; no refund for `SELFDESTRUCT`. Gas tokens stopped making sense.
- **3541**: new code cannot start with `0xEF` (reserved).
- **3554**: bomb delay.

## Example

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract KeeperGate {
    uint256 public constant MAX_BASE_FEE = 30 gwei;

    function harvest() external view returns (bool) {
        require(block.basefee <= MAX_BASE_FEE, "too expensive now");
        return true;
    }
}
```

## Frontend and backend
Send `maxFeePerGas` and `maxPriorityFeePerGas` instead of a single `gasPrice`.

## Glacier forks (bomb delay only)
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
