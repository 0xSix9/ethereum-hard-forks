# Era 2: Crisis and defense (2016)

## DAO Fork
**2016-07-20 · block 1,920,000**

An attacker drained The DAO using a **reentrancy** bug. The fork moved the funds to a recovery contract by editing state directly. Those who rejected this continued as Ethereum Classic.

**For developers:** update state before making external calls (checks-effects-interactions), or use a reentrancy guard.

## Tangerine Whistle
**2016-10-18 · block 2,463,000**

| EIP | Change |
|-----|--------|
| [150](https://eips.ethereum.org/EIPS/eip-150) | Higher cost for IO-heavy opcodes (response to DoS attacks); **63/64 rule** |

**For developers:** a call can forward at most 63/64 of the remaining gas. The caller keeps the rest, even if the callee uses everything.

## Spurious Dragon
**2016-11-22 · block 2,675,000**

| EIP | Change |
|-----|--------|
| [155](https://eips.ethereum.org/EIPS/eip-155) | Chain ID in transaction signatures (replay protection) |
| [160](https://eips.ethereum.org/EIPS/eip-160) | Higher `EXP` cost |
| [161](https://eips.ethereum.org/EIPS/eip-161) | Removal of empty accounts created by attacks |
| [170](https://eips.ethereum.org/EIPS/eip-170) | Contract code limit of **24,576 bytes** |

**For developers:** the code size limit is why large projects split logic into libraries, proxies or facets.

---
[← Previous](01-genesis.md) · [Overview](../README.md) · [Next →](03-metropolis-and-istanbul.md)
