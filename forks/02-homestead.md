# Homestead

| Date | Block | EIPs |
|------|-------|------|
| 2016-03-14 | 1,150,000 | [2](https://eips.ethereum.org/EIPS/eip-2), [7](https://eips.ethereum.org/EIPS/eip-7), [8](https://eips.ethereum.org/EIPS/eip-8) |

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
