# Hegotá (Bogotá + Heze)

> **Status reviewed on 2026-12-08: in planning.** Ethereum.org lists Q2 2027 as the expected mainnet window, but no activation date is confirmed and the upgrade scope is being reconsidered.

## In plain words

This upgrade is still being discussed. The main idea to watch is making smart-wallet features part of Ethereum itself. Nothing here is something you can use today.

## Scope status

The Ethereum.org Hegotá page (last updated 2026-10-16) still lists FOCIL and frame transactions as scheduled. However, the later ACDE #250 discussion on 2026-12-03 records that client representatives present agreed to remove FOCIL from the candidate scope. The same meeting did not reach a final scope decision and set further review over the following two weeks.

Therefore, as of this review date, FOCIL should be described as **under reconsideration**, not as definitely included or as formally removed. EIP status and upgrade-inclusion status are separate.

| EIP | Proposal | Status and developer relevance |
|-----|----------|--------------------------------|
| [7805](https://eips.ethereum.org/EIPS/eip-7805) | FOCIL: fork-choice enforced inclusion lists | Still listed as scheduled on the 2026-10-16 roadmap page; removal was supported in the 2026-12-03 client discussion, with final scope/DFI status pending. Relevant to censorship resistance and transaction inclusion. |
| [8141](https://eips.ethereum.org/EIPS/eip-8141) | Frame transactions | Listed as scheduled on the 2026-10-16 roadmap page; the 2026-12-03 discussion says frame-bundle scope is still being reviewed. The EIP remains Draft. Relevant to native account abstraction and flexible transaction validation and fee payment. |

## Frame transactions: why developers should care

EIP-8141 proposes decomposing a transaction into frames for validation, execution and gas payment. It is designed to support capabilities such as:

- Account-defined validation and alternative authentication schemes.
- Batch execution without requiring the same extra infrastructure as today's smart-account patterns.
- Flexible fee payment, including sponsored transactions and payment through tokens.
- A path to post-quantum authentication, including the draft's leanSPHINCS verifier.

These are proposed protocol capabilities, not features that developers can assume are available on mainnet today.

## FOCIL: why its status matters

FOCIL proposes fork-choice enforced inclusion lists to strengthen censorship resistance. It is primarily a consensus and transaction-inclusion change, not a new Solidity opcode. Because its Hegotá inclusion is being reconsidered, do not build production dependencies around it.

## What to watch

- The next ACDC/ACDE decisions and the Hegotá upgrade meta for formal inclusion or DFI status changes.
- The EIP-8141 specification and its test/devnet implementation; it is still Draft.
- The Ethereum.org roadmap page, noting its published last-update date, and live upgrade tracking before treating any proposal as final.

## Sources

- [Ethereum.org: Hegotá roadmap and status (page last updated 2026-10-16)](https://ethereum.org/roadmap/hegota/)
- [ACDE #250 meeting notes (2026-12-03)](https://ethereum-magicians.org/t/all-core-devs-execution-acde-250-december-3-2026/30463)
- [EIP-8081: Hegotá upgrade meta](https://eips.ethereum.org/EIPS/eip-8081)
- [EIP-7805: Fork-choice enforced Inclusion Lists](https://eips.ethereum.org/EIPS/eip-7805)
- [EIP-8141: Frame Transaction](https://eips.ethereum.org/EIPS/eip-8141)

---
[← Glamsterdam](16-glamsterdam.md) · [Overview](../README.md)
