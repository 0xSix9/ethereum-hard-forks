# Fusaka (Osaka + Fulu)

| Date | Block | Meta |
|------|-------|------|
| 2025-12-03 | 23,935,694 | [EIP-7607](https://eips.ethereum.org/EIPS/eip-7607) |

## Why it happened
Scale blob data safely and set limits needed for a higher gas limit.

## Changes
| EIP | Change |
|-----|--------|
| [7594](https://eips.ethereum.org/EIPS/eip-7594) | PeerDAS: nodes sample blob data instead of downloading all of it |
| [7825](https://eips.ethereum.org/EIPS/eip-7825) | Per-transaction cap of 16,777,216 gas |
| [7939](https://eips.ethereum.org/EIPS/eip-7939) | `CLZ` opcode |
| [7951](https://eips.ethereum.org/EIPS/eip-7951) | `P256VERIFY` precompile at `0x100` |
| [7823](https://eips.ethereum.org/EIPS/eip-7823), [7883](https://eips.ethereum.org/EIPS/eip-7883) | `modexp` limits and repricing |
| [7918](https://eips.ethereum.org/EIPS/eip-7918) | Blob base fee floor tied to execution cost |
| [7934](https://eips.ethereum.org/EIPS/eip-7934) | Block size limit |
| [7892](https://eips.ethereum.org/EIPS/eip-7892), 7642, 7910, 7917, 7935 | BPO mechanism, networking, RPC, proposer lookahead, 60M gas limit |

## Passkey signatures

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract P256 {
    function verify(bytes32 hash, bytes32 r, bytes32 s, bytes32 x, bytes32 y)
        public view returns (bool)
    {
        (bool ok, bytes memory out) =
            address(0x100).staticcall(abi.encode(hash, r, s, x, y));
        // invalid signatures return empty data, not false
        return ok && out.length == 32 && abi.decode(out, (uint256)) == 1;
    }
}
```

WebAuthn needs more checks than this (client data, challenge, flags). Use an audited library. Add replay protection and consider signature malleability.

## Fit under the gas cap

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract PagedMigration {
    uint256 public cursor;
    mapping(uint256 => bool) public migrated;

    function migrate(uint256 total, uint256 maxItems) external {
        uint256 i = cursor;
        uint256 end = i + maxItems;
        if (end > total) end = total;
        for (; i < end; ++i) migrated[i] = true;
        cursor = i;
    }
}
```

(Access control is omitted to keep the example short.)

## BPO forks
| Fork | Date | Change |
|------|------|--------|
| BPO1 | 2025-12-09 | Blob parameters only |
| BPO2 | 2026-01-07 | Blob parameters only |

## Key takeaways

- Paginate any job that grows with data.
- Check that a target chain has the P-256 precompile before relying on it.

## Sources

- [EIP-7607: Fusaka meta](https://eips.ethereum.org/EIPS/eip-7607)
- [EIP-7825: Transaction gas cap](https://eips.ethereum.org/EIPS/eip-7825)
- [EIP-7951: secp256r1 precompile](https://eips.ethereum.org/EIPS/eip-7951)

---
[← Pectra](14-prague.md) · [Overview](../README.md) · [Next →](16-glamsterdam.md)
