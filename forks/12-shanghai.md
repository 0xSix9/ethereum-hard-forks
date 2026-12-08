# Shapella (Shanghai + Capella)

| Date | Block | EIPs |
|------|-------|------|
| 2023-04-12 | 17,034,870 | [3651](https://eips.ethereum.org/EIPS/eip-3651), [3855](https://eips.ethereum.org/EIPS/eip-3855), [3860](https://eips.ethereum.org/EIPS/eip-3860), [4895](https://eips.ethereum.org/EIPS/eip-4895) |

## Why it happened
Stakers needed a way to withdraw, plus a few EVM improvements.

## Changes
- **4895**: validator withdrawals are credited to execution addresses.
- **3855**: `PUSH0` pushes zero for 2 gas.
- **3860**: initcode limited to 49,152 bytes and charged per 32-byte word.
- **3651**: `block.coinbase` starts warm.
- (6049 also marked `SELFDESTRUCT` as deprecated.)

## Two traps

**1. PUSH0 on other chains.** Bytecode compiled for `shanghai` or later fails to deploy where `PUSH0` is missing. Set `evm_version = "paris"` for such chains.

**2. ETH can arrive without your code running.**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Accounting {
    uint256 public totalDeposited;

    function deposit() external payable { totalDeposited += msg.value; }

    function invariantHolds() external view returns (bool) {
        // Use >=, never ==. Withdrawals (and other paths) can add ETH silently.
        return address(this).balance >= totalDeposited;
    }
}
```

---
[← The Merge](11-paris-merge.md) · [Overview](../README.md) · [Next →](13-cancun.md)
