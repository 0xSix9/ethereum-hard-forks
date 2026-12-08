# Era 3: Metropolis and Istanbul (2017–2020)

## Byzantium
**2017-10-16 · block 4,370,000**

| EIP | Change |
|-----|--------|
| [140](https://eips.ethereum.org/EIPS/eip-140) | `REVERT`: undo state, return data, keep unused gas |
| [211](https://eips.ethereum.org/EIPS/eip-211) | `RETURNDATASIZE`, `RETURNDATACOPY` |
| [214](https://eips.ethereum.org/EIPS/eip-214) | `STATICCALL` (read-only calls) |
| [196](https://eips.ethereum.org/EIPS/eip-196), [197](https://eips.ethereum.org/EIPS/eip-197), [198](https://eips.ethereum.org/EIPS/eip-198) | Precompiles for elliptic curve math and `modexp` (zk proofs, RSA) |
| [658](https://eips.ethereum.org/EIPS/eip-658) | Success/failure status in receipts |
| [100](https://eips.ethereum.org/EIPS/eip-100), [649](https://eips.ethereum.org/EIPS/eip-649) | Difficulty adjustment, bomb delay, lower block reward |

## Constantinople and Petersburg
**2019-02-28 · block 7,280,000**

| EIP | Change |
|-----|--------|
| [145](https://eips.ethereum.org/EIPS/eip-145) | `SHL`, `SHR`, `SAR` |
| [1014](https://eips.ethereum.org/EIPS/eip-1014) | `CREATE2` |
| [1052](https://eips.ethereum.org/EIPS/eip-1052) | `EXTCODEHASH` |
| [1234](https://eips.ethereum.org/EIPS/eip-1234) | Bomb delay, lower block reward |
| [1283](https://eips.ethereum.org/EIPS/eip-1283) | Cheaper `SSTORE`, **removed by Petersburg** |

EIP-1283 would have made reentrancy possible within the 2,300 gas stipend. Petersburg disabled it at the same block.

**For developers:** `CREATE2` makes addresses predictable before deployment (factories, counterfactual wallets).

## Istanbul
**2019-12-08 · block 9,069,000**

| EIP | Change |
|-----|--------|
| [152](https://eips.ethereum.org/EIPS/eip-152) | BLAKE2 compression precompile |
| [1108](https://eips.ethereum.org/EIPS/eip-1108) | Cheaper `alt_bn128` precompiles |
| [1344](https://eips.ethereum.org/EIPS/eip-1344) | `CHAINID` opcode |
| [1884](https://eips.ethereum.org/EIPS/eip-1884) | `SLOAD` 200 → 800, `BALANCE` 400 → 700, new `SELFBALANCE` |
| [2028](https://eips.ethereum.org/EIPS/eip-2028) | Non-zero calldata byte 68 → 16 gas |
| [2200](https://eips.ethereum.org/EIPS/eip-2200) | Net gas metering for `SSTORE` |

**For developers:** EIP-1884 broke some fallback functions that relied on the 2,300 gas from `transfer`/`send`. Never design around a fixed gas cost.

## Muir Glacier
**2020-01-02 · block 9,200,000**

[EIP-2384](https://eips.ethereum.org/EIPS/eip-2384): difficulty bomb delay only. No contract impact.

---
[← Previous](02-crisis-and-defense.md) · [Overview](../README.md) · [Next →](04-fee-market.md)
