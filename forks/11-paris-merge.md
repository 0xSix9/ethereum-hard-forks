# Paris (The Merge)

| Date | Block | EIPs |
|------|-------|------|
| 2022-09-15 | 15,537,394 | [3675](https://eips.ethereum.org/EIPS/eip-3675), [4399](https://eips.ethereum.org/EIPS/eip-4399) |

## In plain words

Ethereum changed how it agrees on new blocks. Instead of miners competing with computing power (**Proof of Work**), validators lock up ETH as a deposit (**Proof of Stake**). For most contracts nothing broke.

## Why it happened
Replace energy-hungry Proof of Work with Proof of Stake.

## The road there (consensus layer)
| Step | Date | Purpose |
|------|------|---------|
| Beacon Chain launch | 2020-12-01 | PoS chain running in parallel |
| Altair | 2021-10-27 | Sync committees for light clients |
| Bellatrix | 2022-09-06 | Prepared for the transition |

## Changes for contracts
- `DIFFICULTY` became `PREVRANDAO` (same opcode `0x44`).
- Slots are 12 seconds. A slot can be missed, so block count is not an exact clock.
- Transaction format and existing contracts kept working.

## Randomness

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Dice {
    // Fine for games with nothing at stake. NOT safe for valuable outcomes:
    // the proposer can influence it, and a calling contract can revert on a bad roll.
    function roll() external view returns (uint256) {
        return (uint256(keccak256(abi.encode(block.prevrandao, msg.sender))) % 6) + 1;
    }
}
```

**Reading the code:**

- `block.prevrandao` is a random-looking value supplied by the beacon chain.
- `keccak256` mixes it with the caller's address into a large number.
- `% 6 + 1` turns that number into 1 to 6.
- It looks random, but it is not safe when money depends on the result.

For real value, use a VRF or a commit-reveal scheme designed for the application's threat model.

## Key takeaways

- Do not use `prevrandao` alone where money is at stake.
- Use `block.timestamp` for time-based conditions rather than assuming a fixed number of blocks equals a duration. Account for missed slots and avoid relying on exact timing.

## Sources

- [EIP-3675: Proof of Stake](https://eips.ethereum.org/EIPS/eip-3675)
- [EIP-4399: PREVRANDAO](https://eips.ethereum.org/EIPS/eip-4399)

---
[← London](10-london.md) · [Overview](../README.md) · [Next →](12-shanghai.md)
