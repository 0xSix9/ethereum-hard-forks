# Era 1: Genesis (2015–2016)

## Frontier
**2015-07-30 · block 1**

The first live Ethereum network: Proof of Work, the EVM, and contract deployment.

## Frontier Thawing
**2015-09-07 · block 200,000**

Lifted the early 5,000 gas per block limit and introduced the difficulty bomb. No EIPs.

## Homestead
**2016-03-14 · block 1,150,000**

| EIP | Change |
|-----|--------|
| [2](https://eips.ethereum.org/EIPS/eip-2) | Creating a contract by transaction costs more; deployment fails if it cannot pay for code storage |
| [7](https://eips.ethereum.org/EIPS/eip-7) | New opcode `DELEGATECALL` |
| [8](https://eips.ethereum.org/EIPS/eip-8) | Networking forward compatibility |

**For developers:** `DELEGATECALL` runs another contract's code with your storage, `msg.sender` and `msg.value`. Proxies and external libraries depend on it. Storage layout mistakes here are still a common source of bugs.

---
[← Overview](../README.md) · [Next era →](02-crisis-and-defense.md)
