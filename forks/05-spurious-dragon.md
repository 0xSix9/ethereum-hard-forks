# Spurious Dragon

| Date | Block | EIPs |
|------|-------|------|
| 2016-11-22 | 2,675,000 | [155](https://eips.ethereum.org/EIPS/eip-155), [160](https://eips.ethereum.org/EIPS/eip-160), [161](https://eips.ethereum.org/EIPS/eip-161), [170](https://eips.ethereum.org/EIPS/eip-170) |

## In plain words

After the DAO split there were two chains, and a payment signed for one could be copied to the other. Adding a **chain ID** to the signature fixed this, like writing the bank's name on a cheque.

This upgrade also limited how big a contract can be.

## Why it happened

Second response to the spam attacks, plus replay problems between Ethereum and Ethereum Classic.

## Changes

- **EIP-155**: legacy transactions include the chain ID in their signature data, preventing replay across networks that use different chain IDs.
- **EIP-160**: `EXP` costs more.
- **EIP-161**: cleanup of empty accounts. Newly created contracts start with nonce 1.
- **EIP-170**: runtime code is limited to **24,576 bytes**.

## Developer impact

EIP-155 protects **transactions**, not arbitrary off-chain signed messages. For off-chain messages, bind the signature to a domain that includes the chain ID and verifying contract (for example, EIP-712), and use a nonce to prevent replay within that domain.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Domain {
    function domainSeparator() public view returns (bytes32) {
        return keccak256(abi.encode(
            keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
            keccak256("MyApp"),
            keccak256("1"),
            block.chainid,        // opcode added later, in Istanbul
            address(this)
        ));
    }
}
```

**Reading the code:**

- A **domain separator** is a fingerprint of where a signature is meant to be used.
- It mixes the app name, version, chain ID and this contract's address.
- This is only one part of EIP-712. A real app also signs the message itself, with a nonce, and verifies the signature.

## Hitting the size limit?

Move logic into external libraries, split contracts, use custom errors, or use proxies. Check with `forge build --sizes`.

## Key takeaways

- Bind off-chain signatures to chain ID and verifying contract, and add a nonce.
- Watch contract size early in development.

## Sources

- [EIP-155: Replay protection](https://eips.ethereum.org/EIPS/eip-155)
- [EIP-170: Contract code size limit](https://eips.ethereum.org/EIPS/eip-170)
- [EIP-607: Spurious Dragon meta](https://eips.ethereum.org/EIPS/eip-607)

---
[← Tangerine Whistle](04-tangerine-whistle.md) · [Overview](../README.md) · [Next →](06-byzantium.md)
