# Era 6: Scaling (2024–2026)

## Dencun (Cancun + Deneb)
**2024-03-13 · block 19,426,587**

| EIP | Change |
|-----|--------|
| [1153](https://eips.ethereum.org/EIPS/eip-1153) | **Transient storage**: `TSTORE`, `TLOAD` |
| [4844](https://eips.ethereum.org/EIPS/eip-4844) | Blob transactions (cheap L2 data), `BLOBHASH` |
| [4788](https://eips.ethereum.org/EIPS/eip-4788) | Beacon block root available in the EVM |
| [5656](https://eips.ethereum.org/EIPS/eip-5656) | `MCOPY` |
| [6780](https://eips.ethereum.org/EIPS/eip-6780) | `SELFDESTRUCT` deletes code only if created in the same transaction |
| [7516](https://eips.ethereum.org/EIPS/eip-7516) | `BLOBBASEFEE` |
| 7044, 7045, 7514 | Consensus layer changes |

**For developers:**
- Transient storage lasts for the **whole transaction**, not one call. Clear your locks.
- Metamorphic contracts and `SELFDESTRUCT`-based upgrades no longer work.

## Pectra (Prague + Electra)
**2025-05-07 · block 22,431,084**

| EIP | Change |
|-----|--------|
| [7702](https://eips.ethereum.org/EIPS/eip-7702) | **An EOA can delegate to contract code** |
| [2537](https://eips.ethereum.org/EIPS/eip-2537) | BLS12-381 precompiles |
| [2935](https://eips.ethereum.org/EIPS/eip-2935) | Recent block hashes stored in a system contract |
| [7623](https://eips.ethereum.org/EIPS/eip-7623) | Higher floor cost for data-heavy transactions |
| [7691](https://eips.ethereum.org/EIPS/eip-7691) | More blobs |
| 6110, 7002, 7251, 7549, 7685 | Validator and request handling |

**For developers:**
- `tx.origin == msg.sender` no longer proves the caller has no code or cannot reenter.
- An address with code may be a delegated EOA. Check how your token receiver hooks behave.

## Fusaka (Osaka + Fulu)
**2025-12-03 · block 23,935,694**

| EIP | Change |
|-----|--------|
| [7825](https://eips.ethereum.org/EIPS/eip-7825) | One transaction can use at most 16,777,216 (2^24) gas |
| [7939](https://eips.ethereum.org/EIPS/eip-7939) | `CLZ` opcode (count leading zeros) |
| [7951](https://eips.ethereum.org/EIPS/eip-7951) | `secp256r1` precompile (passkeys) |
| [7823](https://eips.ethereum.org/EIPS/eip-7823), [7883](https://eips.ethereum.org/EIPS/eip-7883) | `modexp` input bounds and higher cost |
| [7594](https://eips.ethereum.org/EIPS/eip-7594) | PeerDAS (data sampling for blobs) |
| [7892](https://eips.ethereum.org/EIPS/eip-7892) | Blob-Parameter-Only forks |
| 7642, 7910, 7917, 7918, 7934, 7935 | Networking, RPC, consensus, blob fee, block size, 60M default gas limit |

**For developers:** batch jobs, migrations and deployment scripts must fit under the transaction gas cap.

## BPO forks
Small forks that only change blob parameters. No contract code impact.

| Fork | Date |
|------|------|
| BPO1 | 2025-12-09 |
| BPO2 | 2026-01-07 |

## Sources
- [EELS protocol history](https://steel.ethereum.foundation/docs/execution-specs/specs/protocol_history/)
- [EIP-7569: Dencun](https://eips.ethereum.org/EIPS/eip-7569) · [EIP-7600: Pectra](https://eips.ethereum.org/EIPS/eip-7600) · [EIP-7607: Fusaka](https://eips.ethereum.org/EIPS/eip-7607)

---
[← Previous](05-proof-of-stake.md) · [Overview](../README.md) · [Next →](07-glamsterdam.md)
