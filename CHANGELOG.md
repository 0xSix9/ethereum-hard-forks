# Changelog

## 2026-12-08
- Refined London’s keeper example to distinguish a read-only base-fee check from the state-changing transaction a keeper submits.
- Added canonical BPO1/BPO2 metadata EIPs and blob target/max values to the Fusaka page.
- Clarified Istanbul's compatibility wording and the Frontier gas takeaway.
- Clarified that an EOA transaction nonce prevents duplicate acceptance on the same chain, while chain ID provides network binding.
- Corrected the Solidity compiler documentation comparison: 0.9.0-develop is the current `latest` docs, with four legacy EVM targets dropped and the next four deprecated.
- Made fork pages beginner friendly: plain-language introductions, code walkthroughs and a glossary.
- Historical EVM target status now compared across the Solidity 0.8.37-develop and 0.9.0-develop compiler documentation.
- Secured the Fusaka pagination example with an admin gate and a bounded batch size.
- Added EIP-7951 gas cost and low-s signature-malleability guidance.
- Corrected the Istanbul EXTCODEHASH repricing and London EIP-1559 effective gas-price formula.
- Clarified EIP-8038 write-cost components and EIP-8037 state-gas refill versus frame rollback behavior.
- Clarified the Frontier mainnet genesis block number and EIP-155's chain-ID replay-protection scope.
- Added direct EIP links for grouped consensus and networking changes in Dencun, Pectra and Fusaka.
- Updated README and topic index wording for the unresolved FOCIL/Hegotá status.
- Previous: clarified Hegotá's FOCIL status after ACDE #250, distinguished the official Glamsterdam testnet schedule from the provisional mainnet target, hardened the Fusaka pagination example, and corrected the P-256 compatibility notes.

---
