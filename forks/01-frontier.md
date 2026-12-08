# Frontier

| Date | Block | Followed by |
|------|-------|-------------|
| 2015-07-30 | 1 | [Homestead](02-homestead.md) |

## Why it happened
This is the launch of Ethereum mainnet: a deliberately bare release for developers and miners.

## What you got
- **The EVM**: a stack machine with 256-bit words and a 1,024-item stack.
- **Two account types**: externally owned accounts (private key) and contract accounts (code).
- **Gas**: every operation has a price, so execution always ends.
- **Proof of Work** (Ethash).

## Frontier Thawing (2015-09-07, block 200,000)
Removed the early 5,000 gas per block limit and introduced the **difficulty bomb**, a mechanism meant to push the network toward Proof of Stake. Later "Glacier" forks keep postponing it.

## What still matters today
Deployed code is immutable by default. If you need upgrades, you must design them in.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Counter {
    uint256 public count;          // lives in storage (persistent, expensive)

    function increment() external {
        count += 1;                // state change, costs gas
    }
}
```

## Key takeaways

- Contract code is immutable unless you design upgradeability.
- Storage is persistent and expensive; keep on-chain state small.
- Every operation costs gas, so avoid unbounded loops.

## Sources

- [Ethereum fork timeline](https://ethereum.org/ethereum-forks/)
- [EELS protocol history](https://steel.ethereum.foundation/docs/execution-specs/specs/protocol_history/)

---
[Overview](../README.md) · [Next: Homestead →](02-homestead.md)
