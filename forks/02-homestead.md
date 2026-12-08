# Homestead

| Date | Block | EIPs |
|------|-------|------|
| 2016-03-14 | 1,150,000 | [2](https://eips.ethereum.org/EIPS/eip-2), [7](https://eips.ethereum.org/EIPS/eip-7), [8](https://eips.ethereum.org/EIPS/eip-8) |

## In plain words

Imagine a notebook and an instruction book. `delegatecall` lets your contract borrow another contract's instructions but write in **its own** notebook.

This is how upgradeable apps work: the notebook (**proxy**) stays at one address, and you swap the instruction book (**logic**). The example below shows the borrowing part only; its logic address cannot be swapped.

## Why it happened
First planned upgrade: fix rough edges found after launch.

## Changes
- **EIP-2**: creating a contract through a transaction costs 32,000 extra gas. If a deployment cannot pay for storing its code, it now fails instead of leaving an empty contract. Also rejects high-`s` signatures in transactions.
- **EIP-7**: `DELEGATECALL`.
- **EIP-8**: makes the networking protocol tolerant of future changes.

## DELEGATECALL
It runs the target's code **in the caller's context**: same storage, same `msg.sender`, same `msg.value`.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Logic {
    uint256 public value;                      // slot 0
    function set(uint256 v) external { value = v; }
}

contract Proxy {
    uint256 public value;                      // slot 0, must match Logic
    address public immutable logic;

    constructor(address _logic) { logic = _logic; }

    function set(uint256 v) external {
        (bool ok, ) = logic.delegatecall(abi.encodeCall(Logic.set, (v)));
        require(ok, "delegatecall failed");    // writes Proxy.value
    }
}
```

**Reading the code:**

- `Logic` holds the instructions: `set` writes to `value`.
- `Proxy` stores the address of `Logic` when it is deployed.
- `logic.delegatecall(...)` runs `set` using the storage of `Proxy`.
- Result: `Proxy.value` changes, and `Logic.value` stays the same.
- Both declare `value` first, because the EVM finds data by position (slot), not by name.

## Security
- Different storage layouts between proxy and logic overwrite each other. Use standard slots (ERC-1967) in real proxies.
- `ecrecover` still accepts high-`s` signatures, so signatures can be malleable. Use a vetted ECDSA library.
- Never `delegatecall` an address the user controls.

## Key takeaways

- Proxy and implementation must share a compatible storage layout.
- Only `delegatecall` into code you trust.
- Constructors of the implementation do not initialize proxy storage.

## Sources

- [EIP-606: Homestead meta](https://eips.ethereum.org/EIPS/eip-606)
- [EIP-2: Homestead changes](https://eips.ethereum.org/EIPS/eip-2)
- [EIP-7: DELEGATECALL](https://eips.ethereum.org/EIPS/eip-7)

---
[← Frontier](01-frontier.md) · [Overview](../README.md) · [Next →](03-dao-fork.md)
