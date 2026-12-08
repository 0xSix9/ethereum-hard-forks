# Era 5: Proof of Stake (2020–2023)

## Consensus layer groundwork

| Event | Date | What happened |
|-------|------|---------------|
| Beacon Chain launch | 2020-12-01 | A separate PoS chain started running |
| Altair | 2021-10-27 | Sync committees, penalty changes |
| Bellatrix | 2022-09-06 | Prepared the consensus layer for The Merge |

## Paris (The Merge)
**2022-09-15 · block 15,537,394**

| EIP | Change |
|-----|--------|
| [3675](https://eips.ethereum.org/EIPS/eip-3675) | Proof of Work replaced by Proof of Stake |
| [4399](https://eips.ethereum.org/EIPS/eip-4399) | `DIFFICULTY` now returns `PREVRANDAO` |

**For developers:**
- Use `block.prevrandao`. Validators can still influence it, so use a VRF for anything valuable.
- Slots are 12 seconds, but a slot can be missed. Do not treat block numbers as a precise clock.

## Shapella (Shanghai + Capella)
**2023-04-12 · block 17,034,870**

| EIP | Change |
|-----|--------|
| [3651](https://eips.ethereum.org/EIPS/eip-3651) | `COINBASE` address starts warm |
| [3855](https://eips.ethereum.org/EIPS/eip-3855) | `PUSH0` opcode |
| [3860](https://eips.ethereum.org/EIPS/eip-3860) | Initcode limit of 49,152 bytes, metered |
| [4895](https://eips.ethereum.org/EIPS/eip-4895) | Staking withdrawals |

**For developers:**
- Compiling for Shanghai or later emits `PUSH0`. On a chain without it, deployment fails: set `evmVersion` accordingly.
- Withdrawals add ETH to an address **without running its code**. Do not assume your balance only changes through your functions.

---
[← Previous](04-fee-market.md) · [Overview](../README.md) · [Next →](06-scaling.md)
