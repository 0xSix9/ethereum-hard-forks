# Dencun (Cancun + Deneb)

| Date | Block | Meta |
|------|-------|------|
| 2024-03-13 | 19,426,587 | [EIP-7569](https://eips.ethereum.org/EIPS/eip-7569) |

## In plain words

Two ideas matter most. **Blobs** are a cheaper place for layer 2 networks to publish their data. **Transient storage** is a sticky note that is thrown away when the transaction ends: cheaper than writing in the permanent notebook.

## Why it happened

Dencun introduced blob transactions to reduce data-availability costs for rollups, alongside EVM and consensus-layer changes.

## Changes

| EIP | Change |
|-----|--------|
| [4844](https://eips.ethereum.org/EIPS/eip-4844) | Blob transactions, `BLOBHASH` and the point-evaluation precompile. Contracts cannot read blob contents directly. |
| [7516](https://eips.ethereum.org/EIPS/eip-7516) | `BLOBBASEFEE` opcode |
| [1153](https://eips.ethereum.org/EIPS/eip-1153) | `TSTORE` / `TLOAD` transient-storage opcodes |
| [5656](https://eips.ethereum.org/EIPS/eip-5656) | `MCOPY` memory-copy opcode |
| [4788](https://eips.ethereum.org/EIPS/eip-4788) | Beacon block roots exposed through a system contract |
| [6780](https://eips.ethereum.org/EIPS/eip-6780) | Changes `SELFDESTRUCT`: older contracts are no longer deleted; same-transaction creations retain the old deletion behavior |
| [7044](https://eips.ethereum.org/EIPS/eip-7044), [7045](https://eips.ethereum.org/EIPS/eip-7045), [7514](https://eips.ethereum.org/EIPS/eip-7514) | Consensus-layer changes |

## Transient reentrancy guard

Transient storage lasts for the transaction and is cleared at the end of it. It can be useful for transaction-scoped locks without a persistent storage write.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

abstract contract TransientGuard {
    bytes32 private constant SLOT = keccak256("transient.reentrancy.guard");

    error Reentrancy();

    modifier nonReentrant() {
        bytes32 slot = SLOT;
        uint256 locked;
        assembly { locked := tload(slot) }
        if (locked != 0) revert Reentrancy();
        assembly { tstore(slot, 1) }
        _;
        assembly { tstore(slot, 0) }
    }
}
```

**Reading the code:**

- A **modifier** is a check wrapped around a function. `_;` is where the function body runs.
- `tload` reads the sticky note. If it is already set, someone is re-entering, so the call is cancelled.
- `tstore(slot, 1)` locks, and `tstore(slot, 0)` unlocks.

## Compiler target

The pragma `^0.8.24` sets the allowed Solidity compiler range; it does **not** select the EVM target. This example uses the Cancun `TLOAD` and `TSTORE` opcodes, so compile it with a compatible 0.8.x compiler (0.8.24 or newer) and set `evmVersion` to `cancun` or a later target on a network that supports these opcodes.

For Foundry, for example:

```toml
[profile.default]
evm_version = "cancun"
```

## Security and compatibility

- Transient storage is shared across calls to the same contract during one transaction. Leaving a lock set can block a later, otherwise valid call in the same transaction (for example, in a batch). Clear it when the guarded section completes.
- `TSTORE` is cheap enough to execute within the 2,300-gas stipend. Therefore, the old assumption that `transfer` prevents reentrancy is unsafe.
- After EIP-6780, `SELFDESTRUCT` does not delete code or storage for a contract that existed before the current transaction. The old cross-transaction `CREATE2` destroy-and-redeploy upgrade pattern no longer works. A contract created and self-destructed in the same transaction retains the earlier behavior.

## Key takeaways

- Clear transient locks when the guarded section ends.
- Do not plan upgrades around `SELFDESTRUCT`.

## Sources

- [EIP-1153: Transient storage opcodes](https://eips.ethereum.org/EIPS/eip-1153)
- [EIP-6780: SELFDESTRUCT only in same transaction](https://eips.ethereum.org/EIPS/eip-6780)
- [EIP-4844: Shard Blob Transactions](https://eips.ethereum.org/EIPS/eip-4844)
- [EIP-7044: Perpetually Valid Signed Voluntary Exits](https://eips.ethereum.org/EIPS/eip-7044)
- [EIP-7045: Increase max attestation inclusion slot](https://eips.ethereum.org/EIPS/eip-7045)
- [EIP-7514: Add max epoch churn limit](https://eips.ethereum.org/EIPS/eip-7514)

---
[← Shapella](12-shanghai.md) · [Overview](../README.md) · [Next →](14-prague.md)
