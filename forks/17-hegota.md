# Hegotá (Bogotá + Heze)

> **Status reviewed on 2026-12-08: in planning.** Ethereum.org lists Q2 2027 as an expected mainnet window, but no activation date is confirmed and the wider scope is still evolving.

The two headliner changes currently scheduled for the upgrade are below. Their EIP documents may still be marked Draft; upgrade-inclusion status and the general EIP status are separate things.

| EIP | Upgrade status | Proposal | Why it matters |
|-----|----------------|----------|----------------|
| [7805](https://eips.ethereum.org/EIPS/eip-7805) | Scheduled for Hegotá; EIP is Draft | FOCIL: fork-choice enforced inclusion lists | Strengthens censorship resistance by allowing a validator committee to require timely inclusion of valid transactions. |
| [8141](https://eips.ethereum.org/EIPS/eip-8141) | Scheduled for Hegotá; EIP is Draft | Frame transactions | Adds a transaction model in which account code can define validation, execution and fee payment. |

## Developer relevance

- **Wallets and smart accounts:** frame transactions are intended to make account abstraction capabilities such as batching, recovery policies and custom validation more native to the protocol.
- **Paymasters and fee payment:** frame transactions introduce more flexible transaction-level validation and fee-payment flows.
- **Signature design:** EIP-8141 includes a path for alternative authentication schemes, including the post-quantum leanSPHINCS scheme. This is a proposal, not a reason to change production signature handling before the upgrade is finalized and activated.
- **Application contracts:** FOCIL primarily changes transaction inclusion and consensus behavior; it does not itself add a new application-level Solidity opcode.

Do not build production assumptions around draft details. Re-check the EIPs and the upgrade meta as the scope and specifications evolve.

## Sources

- [Ethereum.org: Hegotá roadmap and status](https://ethereum.org/roadmap/hegota/)
- [EIP-8081: Hegotá upgrade meta](https://eips.ethereum.org/EIPS/eip-8081)
- [EIP-7805: Fork-choice enforced Inclusion Lists](https://eips.ethereum.org/EIPS/eip-7805)
- [EIP-8141: Frame Transaction](https://eips.ethereum.org/EIPS/eip-8141)

---
[← Glamsterdam](16-glamsterdam.md) · [Overview](../README.md)
