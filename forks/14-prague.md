# Pectra (Prague + Electra)

| Date | Block | Meta |
|------|-------|------|
| 2025-05-07 | 22,431,084 | [EIP-7600](https://eips.ethereum.org/EIPS/eip-7600) |

## In plain words

A normal wallet (**EOA**) is controlled by a private key and had no code. With EIP-7702 its owner can point it to a contract's code. The wallet can then do things like several actions in one transaction, while keeping the same address.

The risk: pointing it to malicious code can cost you everything in it.

## Why it happened
Better wallet experience, better staking, and more room for rollups.

## Changes
| EIP | Change |
|-----|--------|
| [7702](https://eips.ethereum.org/EIPS/eip-7702) | An EOA can point to contract code |
| [2537](https://eips.ethereum.org/EIPS/eip-2537) | BLS12-381 precompiles |
| [2935](https://eips.ethereum.org/EIPS/eip-2935) | Last 8,191 block hashes in a system contract (`BLOCKHASH` still sees 256) |
| [7623](https://eips.ethereum.org/EIPS/eip-7623) | Calldata floor price |
| [7691](https://eips.ethereum.org/EIPS/eip-7691) | Blob target 3 → 6, max 6 → 9 |
| [7002](https://eips.ethereum.org/EIPS/eip-7002) | Withdrawals and exits triggered from the execution layer |
| [7251](https://eips.ethereum.org/EIPS/eip-7251) | Validator balance up to 2,048 ETH |
| [6110](https://eips.ethereum.org/EIPS/eip-6110), [7549](https://eips.ethereum.org/EIPS/eip-7549), [7685](https://eips.ethereum.org/EIPS/eip-7685) | Deposits, attestations, request framework |

## EIP-7702
The account's code becomes `0xef0100 || address`. Calls to the EOA run that contract's code with the EOA's storage and balance. It stays until changed.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract Delegation {
    function isDelegated(address account) external view returns (bool) {
        bytes memory code = account.code;
        return code.length == 23
            && code[0] == 0xef && code[1] == 0x01 && code[2] == 0x00;
    }
}
```

**Reading the code:**

- A delegated wallet's code is exactly 23 bytes: the marker `ef0100` and a 20-byte address.
- `account.code` reads the code at an address.
- The function checks the length and the three marker bytes.

## Security
- `require(tx.origin == msg.sender)` no longer means "no code involved".
- A delegated account receiving ERC-721 or ERC-1155 safe transfers must implement the receiver hooks.
- A delegate contract needs its own access control and replay protection.
- Signing a delegation to an unknown contract can hand over the whole account.

## Key takeaways

- Do not use code length or `tx.origin` as a security boundary.
- Show users clearly what they delegate to.

## Sources

- [EIP-7600: Pectra meta](https://eips.ethereum.org/EIPS/eip-7600)
- [EIP-7702: Set EOA account code](https://eips.ethereum.org/EIPS/eip-7702)
- [EIP-2935: Historical block hashes](https://eips.ethereum.org/EIPS/eip-2935)
- [EIP-6110: Supply validator deposits on the execution layer](https://eips.ethereum.org/EIPS/eip-6110)
- [EIP-7549: Move committee index outside Attestation](https://eips.ethereum.org/EIPS/eip-7549)
- [EIP-7685: General purpose execution layer requests](https://eips.ethereum.org/EIPS/eip-7685)

---
[← Dencun](13-cancun.md) · [Overview](../README.md) · [Next →](15-osaka.md)
