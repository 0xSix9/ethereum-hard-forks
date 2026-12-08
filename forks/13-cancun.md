# Dencun (Cancun + Deneb)

| Date | Block | Meta |
|------|-------|------|
| 2024-03-13 | 19,426,587 | [EIP-7569](https://eips.ethereum.org/EIPS/eip-7569) |

## Why it happened
Make rollups much cheaper by giving them a separate data space (blobs).

## Changes
| EIP | Change |
|-----|--------|
| [4844](https://eips.ethereum.org/EIPS/eip-4844) | Blob transactions, `BLOBHASH`, point evaluation precompile. The EVM cannot read blob contents |
| [7516](https://eips.ethereum.org/EIPS/eip-7516) | `BLOBBASEFEE` |
| [1153](https://eips.ethereum.org/EIPS/eip-1153) | `TSTORE` / `TLOAD`, 100 gas each |
| [5656](https://eips.ethereum.org/EIPS/eip-5656) | `MCOPY` memory copy |
| [4788](https://eips.ethereum.org/EIPS/eip-4788) | Beacon block roots readable on-chain |
| [6780](https://eips.ethereum.org/EIPS/eip-6780) | `SELFDESTRUCT` only deletes a contract created in the same transaction |
| 7044, 7045, 7514 | Consensus layer |

## Transient reentrancy guard

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

abstract contract TransientGuard {
    // any fixed, collision-free slot
    bytes32 private constant SLOT = keccak256("transient.reentrancy.guard");

    error Reentrancy();

    modifier nonReentrant() {
        bytes32 slot = SLOT;
        uint256 locked;
        assembly { locked := tload(slot) }
        if (locked != 0) revert Reentrancy();
        assembly { tstore(slot, 1) }
        _;
        assembly { tstore(slot, 0) }   // clear: it lasts the whole transaction
    }
}
```

## Security
- Not clearing transient storage can break a second call in the same transaction (batching, account abstraction).
- `TSTORE` is cheap enough to fit inside 2,300 gas, so old "`transfer` prevents reentrancy" reasoning is unsafe.
- `SELFDESTRUCT`-based redeploy patterns no longer work.

---
[← Shapella](12-shanghai.md) · [Overview](../README.md) · [Next →](14-prague.md)
