# Istanbul (and Muir Glacier)

| Date | Block | Meta |
|------|-------|------|
| 2019-12-08 | 9,069,000 | [EIP-1679](https://eips.ethereum.org/EIPS/eip-1679) |

## Why it happened
Align gas prices with real node costs and make privacy and scaling tools cheaper.

## Changes
| EIP | Change |
|-----|--------|
| [152](https://eips.ethereum.org/EIPS/eip-152) | BLAKE2 `F` precompile |
| [1108](https://eips.ethereum.org/EIPS/eip-1108) | Cheaper `alt_bn128` operations |
| [1344](https://eips.ethereum.org/EIPS/eip-1344) | `CHAINID` |
| [1884](https://eips.ethereum.org/EIPS/eip-1884) | `SLOAD` 200 → 800, `BALANCE` 400 → 700, `SELFBALANCE` |
| [2028](https://eips.ethereum.org/EIPS/eip-2028) | Non-zero calldata byte 68 → 16 gas |
| [2200](https://eips.ethereum.org/EIPS/eip-2200) | Net metering for `SSTORE` |

## What broke
`transfer` and `send` forward only 2,300 gas. After `SLOAD` got more expensive, some receiving fallbacks ran out of gas.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Payer {
    // Fragile: fails if the receiver needs more than 2,300 gas
    function payOld(address payable to) external payable {
        to.transfer(msg.value);
    }

    // Preferred: forward gas, check the result, guard against reentrancy
    function pay(address payable to) external payable {
        (bool ok, ) = to.call{value: msg.value}("");
        require(ok, "payment failed");
    }
}
```

## Muir Glacier (2020-01-02, block 9,200,000)
[EIP-2384](https://eips.ethereum.org/EIPS/eip-2384): difficulty bomb delay only.

---
[← Constantinople](07-constantinople.md) · [Overview](../README.md) · [Next →](09-berlin.md)
