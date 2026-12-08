# Tangerine Whistle

| Date | Block | EIPs |
|------|-------|------|
| 2016-10-18 | 2,463,000 | [150](https://eips.ethereum.org/EIPS/eip-150) |

## Why it happened
Attackers spammed the network with operations that were cheap in gas but slow for nodes.

## Changes
| Operation | Before | After |
|-----------|--------|-------|
| `SLOAD` | 50 | 200 |
| `CALL` | 40 | 700 |
| `BALANCE` | 20 | 400 |
| `EXTCODESIZE` | 20 | 700 |

It also added the **63/64 rule**: a call can forward at most 63/64 of the remaining gas.

## What this means in code

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Relayer {
    // A relayer controls how much gas it sends. Without this check it can
    // make the inner call fail while the outer transaction still succeeds.
    function relay(address target, bytes calldata data, uint256 minGas) external {
        require(gasleft() >= (minGas * 64) / 63 + 40_000, "not enough gas");
        (bool ok, ) = target.call{gas: minGas}(data);
        ok; // record the result; do not revert if replay protection depends on it
    }
}
```

The `40_000` margin is illustrative. Gas repricing (see [Glamsterdam](16-glamsterdam.md)) can make fixed margins wrong.

## Security
**Gas griefing**: always think about what happens if a subcall runs out of gas but the caller continues.

---
[← DAO Fork](03-dao-fork.md) · [Overview](../README.md) · [Next →](05-spurious-dragon.md)
