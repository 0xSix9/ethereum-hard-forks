# Istanbul (and Muir Glacier)

| Date | Block | Meta |
|------|-------|------|
| 2019-12-08 | 9,069,000 | [EIP-1679](https://eips.ethereum.org/EIPS/eip-1679) |

## In plain words

Prices of some EVM actions went up. Deployed bytecode generally cannot be edited in place, so a few contracts that had only just enough gas to work suddenly stopped working. Upgradeable proxy designs may be able to change their implementation, but that does not alter the gas rules of the network.

The lesson: **never assume gas prices stay the same.**

## Why it happened

The upgrade repriced operations to better reflect their cost to nodes, while also improving support for privacy and scaling tools.

## Changes

| EIP | Change |
|-----|--------|
| [152](https://eips.ethereum.org/EIPS/eip-152) | BLAKE2 `F` precompile |
| [1108](https://eips.ethereum.org/EIPS/eip-1108) | Cheaper `alt_bn128` operations |
| [1344](https://eips.ethereum.org/EIPS/eip-1344) | `CHAINID` opcode |
| [1884](https://eips.ethereum.org/EIPS/eip-1884) | `SLOAD` 200 → 800, `BALANCE` 400 → 700, `EXTCODEHASH` 400 → 700, and `SELFBALANCE` |
| [2028](https://eips.ethereum.org/EIPS/eip-2028) | Non-zero calldata byte: 68 → 16 gas |
| [2200](https://eips.ethereum.org/EIPS/eip-2200) | Net metering for `SSTORE` |

## What broke: fixed-gas assumptions

The repricing of `SLOAD` exposed contracts that assumed a receiving fallback could always finish within the 2,300-gas stipend forwarded by `transfer` and `send`. Some such fallbacks began running out of gas.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Payer {
    // Fragile: the recipient may need more than the 2,300-gas stipend.
    function payOld(address payable to) external payable {
        to.transfer(msg.value);
    }

    // Forwards gas and checks whether the payment succeeded.
    function pay(address payable to) external payable {
        (bool ok, ) = to.call{value: msg.value}("");
        require(ok, "payment failed");
    }
}
```

**Reading the code:**

- `payOld` uses `transfer`, which gives the receiver only 2,300 gas.
- `pay` uses `call`, which passes along far more gas.
- `require(ok, ...)` cancels the transaction if the payment failed.

Forwarding gas is not, by itself, reentrancy protection. If a payout function also updates contract state, apply checks-effects-interactions and/or an appropriate reentrancy guard before making the external call.

## Muir Glacier (2020-01-02, block 9,200,000)

[EIP-2384](https://eips.ethereum.org/EIPS/eip-2384) delayed the difficulty bomb; it did not introduce an EVM change for application contracts.

## Key takeaways

- Do not rely on the 2,300-gas stipend.
- Pair `call` with reentrancy protection.

## Sources

- [EIP-1679: Istanbul hardfork meta](https://eips.ethereum.org/EIPS/eip-1679)
- [EIP-1884: Repricing for trie-size-dependent opcodes](https://eips.ethereum.org/EIPS/eip-1884)

---
[← Constantinople](07-constantinople.md) · [Overview](../README.md) · [Next →](09-berlin.md)
