# Byzantium

| Date | Block | Meta |
|------|-------|------|
| 2017-10-16 | 4,370,000 | [EIP-609](https://eips.ethereum.org/EIPS/eip-609) |

## In plain words

Before this upgrade, a failure that halted exceptionally (for example, through an invalid opcode) consumed the remaining gas available to that call frame. `REVERT` added a controlled failure path: it rolls back the frame's state changes, returns the unused gas and can return error data.

`REVERT` does not invent an explanation by itself; the contract must provide the return data. `STATICCALL` adds a "look but don't touch" way to call another contract.

## Why it happened
First half of the "Metropolis" upgrade: better developer tools and cryptography.

## Changes
| EIP | Change |
|-----|--------|
| [140](https://eips.ethereum.org/EIPS/eip-140) | `REVERT`: roll back, return data, keep unused gas |
| [211](https://eips.ethereum.org/EIPS/eip-211) | `RETURNDATASIZE`, `RETURNDATACOPY`: dynamic return values |
| [214](https://eips.ethereum.org/EIPS/eip-214) | `STATICCALL`: calls that cannot modify state |
| [198](https://eips.ethereum.org/EIPS/eip-198) | `modexp` precompile |
| [196](https://eips.ethereum.org/EIPS/eip-196), [197](https://eips.ethereum.org/EIPS/eip-197) | Curve add, multiply and pairing (zk-SNARK verification) |
| [658](https://eips.ethereum.org/EIPS/eip-658) | Receipts include success or failure |
| [100](https://eips.ethereum.org/EIPS/eip-100), [649](https://eips.ethereum.org/EIPS/eip-649) | Difficulty, bomb delay, reward 5 → 3 ETH |

## Revert data in practice

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Errors {
    error Insufficient(uint256 available, uint256 required);

    function spend(uint256 available, uint256 required) external pure {
        if (available < required) revert Insufficient(available, required);
    }

    function trySpend() external view returns (bytes memory reason) {
        try this.spend(1, 2) {} catch (bytes memory data) {
            reason = data;      // selector + arguments
        }
    }
}
```

**Reading the code:**

- `error Insufficient(...)` defines a named error with two numbers.
- `spend` cancels with that error when there is not enough.
- `trySpend` calls `spend(1, 2)`, which must fail, and catches the error data instead of failing too.

Custom errors are a later Solidity feature (0.8.4) built on `REVERT` data.

## Security
Solidity uses `STATICCALL` for external calls to functions declared `view` or `pure` when targeting a compatible EVM. It prevents state changes in that call tree, but it does not guarantee that values observed during a reentrant flow are **consistent**.

## Key takeaways

- Return useful revert data and handle it in callers.
- `STATICCALL` blocks state changes, not stale or inconsistent reads.

## Sources

- [EIP-609: Byzantium meta](https://eips.ethereum.org/EIPS/eip-609)
- [EIP-140: REVERT](https://eips.ethereum.org/EIPS/eip-140)
- [EIP-214: STATICCALL](https://eips.ethereum.org/EIPS/eip-214)

---
[← Spurious Dragon](05-spurious-dragon.md) · [Overview](../README.md) · [Next →](07-constantinople.md)
