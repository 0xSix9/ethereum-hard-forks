# Fusaka (Osaka + Fulu)

| Date | Block | EIPs |
|------|-------|------|
| 2025-12-03 | 23,935,694 | [EIP-7607](https://eips.ethereum.org/EIPS/eip-7607) |

## In plain words

Three things to take away. Nodes now only need to check samples of blob data. A single transaction has a maximum gas size, so huge jobs must be split into steps. And contracts can cheaply verify the kind of signature used by phone and laptop **passkeys**.

## Why it happened

Scale blob data safely and set limits needed for a higher gas limit.

## Changes

| EIP | Change |
|-----|--------|
| [7594](https://eips.ethereum.org/EIPS/eip-7594) | PeerDAS: nodes sample blob data instead of downloading all of it |
| [7825](https://eips.ethereum.org/EIPS/eip-7825) | Per-transaction gas-limit cap of 16,777,216 (2^24) |
| [7939](https://eips.ethereum.org/EIPS/eip-7939) | `CLZ` opcode |
| [7951](https://eips.ethereum.org/EIPS/eip-7951) | `P256VERIFY` precompile at `0x100`, for secp256r1 (P-256) verification; 6,900 gas |
| [7823](https://eips.ethereum.org/EIPS/eip-7823), [7883](https://eips.ethereum.org/EIPS/eip-7883) | `modexp` limits and repricing |
| [7918](https://eips.ethereum.org/EIPS/eip-7918) | Blob base fee floor tied to execution cost |
| [7934](https://eips.ethereum.org/EIPS/eip-7934) | Block size limit |
| [7892](https://eips.ethereum.org/EIPS/eip-7892), [7642](https://eips.ethereum.org/EIPS/eip-7642), [7910](https://eips.ethereum.org/EIPS/eip-7910), [7917](https://eips.ethereum.org/EIPS/eip-7917), [7935](https://eips.ethereum.org/EIPS/eip-7935) | BPO mechanism, networking, RPC, proposer lookahead, 60M gas limit |

## Passkey-related signature verification

EIP-7951 adds a P-256 signature-verification primitive that can be used as part of passkey/WebAuthn flows. The precompile does not implement the complete WebAuthn protocol.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract P256 {
    function verify(bytes32 hash, bytes32 r, bytes32 s, bytes32 x, bytes32 y)
        public view returns (bool)
    {
        (bool ok, bytes memory out) =
            address(0x100).staticcall(abi.encode(hash, r, s, x, y));

        // EIP-7951 returns 32 bytes containing 1 for a valid signature.
        // Invalid signatures and malformed inputs return empty data.
        return ok && out.length == 32 && abi.decode(out, (uint256)) == 1;
    }
}
```

**Reading the code:**

- `hash` is the fingerprint of the signed message.
- `r` and `s` are the signature, `x` and `y` are the public key.
- `address(0x100)` is a **precompile**: a function built into Ethereum.
- The result is `true` only if the precompile answers with the number 1.

An empty return value also occurs when the destination chain has not activated or implemented the precompile. This wrapper fails closed in either case, but it cannot distinguish an invalid signature from an unavailable precompile. Check target-chain support separately.

The precompile accepts high-`s` ECDSA signatures. Applications that require a unique signature encoding must enforce low-`s` normalization or rejection themselves. EIP-8141's proposed P-256 frame verifier adds this canonical low-`s` check, but that is separate from the EIP-7951 precompile.

WebAuthn needs more checks than the ECDSA operation itself, including client data, challenge, origin/RP ID and authenticator flags. Use an audited implementation, enforce replay protection, and validate the relying-party context.

## Fit under the gas cap

This toy example bounds the number of items processed per call and avoids arithmetic overflow when calculating the batch end. It also restricts who can advance the migration cursor. It only marks work as complete; it is not a complete migration implementation.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract PagedMigration {
    address public immutable admin;
    uint256 public immutable totalItems;
    uint256 public cursor;
    uint256 public constant MAX_BATCH = 100;
    mapping(uint256 => bool) public migrated;

    error Unauthorized();
    error InvalidBatchSize();

    constructor(uint256 totalItems_) {
        admin = msg.sender;
        totalItems = totalItems_;
    }

    function migrate(uint256 maxItems) external {
        if (msg.sender != admin) revert Unauthorized();
        if (maxItems == 0 || maxItems > MAX_BATCH) revert InvalidBatchSize();

        uint256 start = cursor;
        if (start >= totalItems) return;

        uint256 remaining = totalItems - start;
        uint256 count = maxItems < remaining ? maxItems : remaining;
        uint256 end = start + count; // Safe: count <= totalItems - start.

        for (uint256 i = start; i < end; ++i) {
            migrated[i] = true;
        }

        cursor = end;
    }
}
```

A production migration must define the real state changes, authorization, failure recovery and whether each item can be processed more than once. Batch size should be tested against realistic state and transaction costs.

## BPO forks

Blob Parameter Only (BPO) forks change blob parameters without introducing a broader set of protocol changes.

| Fork | Mainnet date (UTC) | Blob target / max | Meta EIP |
|------|-------------------|------------------|----------|
| BPO1 | 2025-12-09 | 10 / 15 | [EIP-8134](https://eips.ethereum.org/EIPS/eip-8134) |
| BPO2 | 2026-01-07 | 14 / 21 | [EIP-8135](https://eips.ethereum.org/EIPS/eip-8135) |

## Key takeaways

- Paginate any job that grows with data.
- Check that a target chain has the P-256 precompile before relying on it.
- Treat the transaction gas cap as a per-transaction limit, separate from the block gas limit.

## Sources

- [EIP-7607: Fusaka meta and activation schedule](https://eips.ethereum.org/EIPS/eip-7607)
- [EIP-7825: Transaction gas limit cap](https://eips.ethereum.org/EIPS/eip-7825)
- [EIP-7951: secp256r1 precompile](https://eips.ethereum.org/EIPS/eip-7951)
- [EIP-7892: Blob Parameter Only hardforks](https://eips.ethereum.org/EIPS/eip-7892)
- [EIP-8134: BPO1 meta and activation](https://eips.ethereum.org/EIPS/eip-8134)
- [EIP-8135: BPO2 meta and activation](https://eips.ethereum.org/EIPS/eip-8135)
- [EIP-7642](https://eips.ethereum.org/EIPS/eip-7642)
- [EIP-7910](https://eips.ethereum.org/EIPS/eip-7910)
- [EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)
- [EIP-7935](https://eips.ethereum.org/EIPS/eip-7935)
- [EIP-8141: Frame Transactions and canonical P-256 verification](https://eips.ethereum.org/EIPS/eip-8141)

---
[← Pectra](14-prague.md) · [Overview](../README.md) · [Next →](16-glamsterdam.md)
