# Frontier

| Date | Activation | Followed by |
|------|------------|-------------|
| 2015-07-30 | Mainnet genesis (block 0) | [Homestead](02-homestead.md) |

## In plain words

Think of Ethereum as one shared computer that thousands of people run together. Frontier is the day it was switched on.

You can put a small program on it, called a **smart contract**. Its code is public, but the contract can still restrict who may call particular functions. The deployed code at an address cannot normally be edited in place; upgradeable designs such as proxies can route calls to different logic.

The EVM measures the work a transaction performs in **gas**. The sender pays a transaction fee based on the gas used and its effective gas price. A read-only query can be simulated without submitting an on-chain transaction.

## Why it happened

This was the launch of Ethereum mainnet: a deliberately bare release for developers and miners.

## What you got

- **The EVM**: a stack machine with 256-bit words and a 1,024-item stack.
- **Two account types**: externally owned accounts and contract accounts.
- **Gas**: operations consume gas, placing a bound on computation.
- **Proof of Work** (Ethash).

## Frontier Thawing (2015-09-07, block 200,000)

Frontier initially had a 5,000-gas block limit. Frontier Thawing lifted that limit, set a default gas price of 51 gwei and introduced the **difficulty bomb**, intended to encourage a future transition to Proof of Stake. Later Glacier upgrades repeatedly delayed the bomb.

## What still matters today

Deployed code is immutable by default. If you need upgrades, you must design them in.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Counter {
    uint256 public count;          // persistent storage

    function increment() external {
        count += 1;                // state change, costs gas
    }
}
```

**Reading the code:**

- `uint256 public count;` is a number saved on the blockchain. `public` lets anyone read it.
- `increment()` adds 1. `external` means it is called from outside the contract.
- Calling it changes saved data, so the caller sends a transaction and pays gas.

## Key takeaways

- Contract code is immutable unless you design upgradeability.
- Storage is persistent and expensive; keep on-chain state small.
- Execution consumes gas, so bound loops and avoid unbounded work.

## Sources

- [Ethereum fork timeline](https://ethereum.org/ethereum-forks/)
- [EELS protocol history](https://steel.ethereum.foundation/docs/execution-specs/specs/protocol_history/)

---
[Overview](../README.md) · [Next: Homestead →](02-homestead.md)
