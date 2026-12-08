# Tangerine Whistle

| Date | Block | EIPs |
|------|-------|------|
| 2016-10-18 | 2,463,000 | [EIP-150](https://eips.ethereum.org/EIPS/eip-150) |

## In plain words

Some actions made the network's computers work hard but cost very little, so attackers repeated them to slow everything down. This upgrade raised their price.

It also added a safety rule: when one contract calls another, it always keeps a small part of the gas (1/64) for itself, so it can still react after the call.

## Why it happened

Attackers were stressing the network with operations that were cheap in gas but expensive for nodes to execute.

## Changes

| Operation | Before | After |
|-----------|--------|-------|
| `SLOAD` | 50 | 200 |
| `CALL` | 40 | 700 |
| `BALANCE` | 20 | 400 |
| `EXTCODESIZE` | 20 | 700 |

It also introduced the **63/64 rule**. After the call's upfront costs are accounted for, a call can receive at most all but one sixty-fourth of the caller's remaining gas. The caller therefore retains at least one sixty-fourth.

## What this means in code

A requested gas amount is not always the amount the child call receives. EIP-150 caps the forwarded amount, even when a caller explicitly supplies a gas value.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Relayer {
    event CallResult(address indexed target, bool success);

    function relay(address target, bytes calldata data, uint256 requestedGas)
        external
        returns (bool success, bytes memory returnData)
    {
        // EIP-150 may cap the forwarded gas below requestedGas.
        // A failed child call returns success = false; the parent can still continue.
        (success, returnData) = target.call{gas: requestedGas}(data);
        emit CallResult(target, success);
    }
}
```

**Reading the code:**

- `target` is the contract to call and `data` says which function to run.
- `{gas: requestedGas}` asks to give the call up to that much gas.
- `success` is `false` if the call failed. The transaction does not stop by itself.
- `emit CallResult` records what happened so apps can see it.

This is an illustration of call-gas behavior, not a production relayer. A real relayer also needs an explicit policy for failed calls, access control where appropriate, and replay protection for signed requests.

## Security

**Gas griefing:** decide what the parent contract should do if a subcall runs out of gas or returns failure. Do not silently treat an unsuccessful call as a successful operation.

## Key takeaways

- Check the result of every low-level call.
- A requested gas amount is a cap, not a guarantee.

## Sources

- [EIP-150: Gas cost changes for IO-heavy operations](https://eips.ethereum.org/EIPS/eip-150)

---
[← DAO Fork](03-dao-fork.md) · [Overview](../README.md) · [Next →](05-spurious-dragon.md)
