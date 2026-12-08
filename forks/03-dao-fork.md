# DAO Fork

| Date | Block | Meta |
|------|-------|------|
| 2016-07-20 | 1,920,000 | [EIP-779](https://eips.ethereum.org/EIPS/eip-779) |

## In plain words

Picture a shared money box with a notebook of who owns what. When you ask for your money, the box **pays first and updates the notebook afterwards**.

An attacker built a contract that asked again the moment it received money. The notebook was not updated yet, so the box paid again, and again. This is called **reentrancy**.

The rule to remember: **update the notebook first, then pay.**

## Why it happened
The DAO was a large on-chain investment fund. An attacker exploited **reentrancy**: the contract sent ETH before updating the balance, so the receiver could call `withdraw` again and again.

## What changed
No new opcode. The fork moved funds from the affected contracts into a withdrawal contract by editing state directly.

The community split: the forked chain is Ethereum, the original continued as **Ethereum Classic**.

## The bug and the fix

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Vulnerable {
    mapping(address => uint256) public balances;

    function deposit() external payable { balances[msg.sender] += msg.value; }

    function withdraw() external {
        uint256 amount = balances[msg.sender];
        (bool ok, ) = msg.sender.call{value: amount}("");  // external call first
        require(ok);
        balances[msg.sender] = 0;                          // too late
    }
}

contract Safe {
    mapping(address => uint256) public balances;

    function deposit() external payable { balances[msg.sender] += msg.value; }

    function withdraw() external {
        uint256 amount = balances[msg.sender];  // checks
        balances[msg.sender] = 0;               // effects
        (bool ok, ) = msg.sender.call{value: amount}("");  // interactions
        require(ok);
    }
}
```

**Reading the code:**

- In `Vulnerable.withdraw`, the contract reads your balance, sends the ETH, and only then sets the balance to 0.
- Sending ETH to a contract runs that contract's code. That code can call `withdraw` again while your balance is still unchanged.
- In `Safe.withdraw`, the balance is set to 0 **before** sending. A second call finds 0 and gets nothing.

## Key takeaways

- Follow **checks-effects-interactions** (update state before external calls), or use a reentrancy guard.
- Reentrancy can cross functions and contracts, and can be read-only.
- Review every path that shares the same state, not only the function making the call.
- An irregular state change is an exception, not a recovery plan.

## Sources

- [EIP-779: DAO Fork](https://eips.ethereum.org/EIPS/eip-779)
- [EELS protocol history](https://steel.ethereum.foundation/docs/execution-specs/specs/protocol_history/)

---
[← Homestead](02-homestead.md) · [Overview](../README.md) · [Next →](04-tangerine-whistle.md)
