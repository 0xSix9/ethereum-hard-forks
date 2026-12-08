# Shapella (Shanghai + Capella)

| Date | Block | EIPs |
|------|-------|------|
| 2023-04-12 | 17,034,870 | [3651](https://eips.ethereum.org/EIPS/eip-3651), [3855](https://eips.ethereum.org/EIPS/eip-3855), [3860](https://eips.ethereum.org/EIPS/eip-3860), [4895](https://eips.ethereum.org/EIPS/eip-4895) |

## In plain words

People who had locked ETH to secure the network could finally take it out. That ETH simply appears in the receiving address, without running any code there. A small new instruction, `PUSH0`, also made contracts slightly cheaper.

## Why it happened

Stakers needed a way to withdraw validator balances, alongside several EVM improvements.

## Changes

- **EIP-4895:** validator withdrawals are pushed from the Beacon Chain to execution-layer addresses as system-level balance increases; they are not ordinary EVM calls.
- **EIP-3855:** `PUSH0` pushes zero onto the stack for 2 gas.
- **EIP-3860:** initcode is limited to 49,152 bytes and charged per 32-byte word.
- **EIP-3651:** `COINBASE` starts warm.
- **EIP-6049:** deprecated `SELFDESTRUCT` and warned developers against relying on its behavior.

## Two traps

### 1. Targeting chains without PUSH0

A compiler target of `shanghai` or later may emit `PUSH0`. A chain that has not activated Shanghai does not recognize that opcode. If the unsupported opcode is executed in deployment initcode, deployment fails; if it is only in the deployed runtime bytecode, deployment may succeed but calls that execute it will fail.

For a chain that has not activated Shanghai, compile for an older target such as `paris`, then test the resulting bytecode on that chain.

### 2. ETH can arrive without your code running

EIP-4895 can credit a contract address without invoking its receive or fallback function. Forced ETH transfers are another reason not to assume that the contract's balance always equals the amount recorded in application storage.

Track liabilities separately from the raw ETH balance. This simplified example keeps an aggregate liability amount and reduces it before making the external payment:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract CreditLedger {
    mapping(address => uint256) public credit;
    uint256 public totalLiabilities;

    function deposit() external payable {
        credit[msg.sender] += msg.value;
        totalLiabilities += msg.value;
    }

    function withdraw(uint256 amount) external {
        require(credit[msg.sender] >= amount, "insufficient credit");

        credit[msg.sender] -= amount;
        totalLiabilities -= amount;

        (bool ok, ) = payable(msg.sender).call{value: amount}("");
        require(ok, "withdrawal failed");
    }

    function balanceCoversLiabilities() external view returns (bool) {
        // Surplus ETH may exist; liabilities should not exceed the actual balance.
        return address(this).balance >= totalLiabilities;
    }
}
```

**Reading the code:**

- `credit` records how much each user deposited.
- `totalLiabilities` is everything the contract owes.
- `withdraw` lowers the records first, then sends the ETH.
- The contract may hold more ETH than it owes, so the check uses `>=`.

The example is intentionally small. Production accounting must also define how donations, forced ETH, fees and other liabilities are handled.

## Key takeaways

- Pin `evmVersion` for every target chain.
- Never require the ETH balance to equal internal accounting.

## Sources

- [EIP-4895: Beacon chain push withdrawals as operations](https://eips.ethereum.org/EIPS/eip-4895)
- [EIP-3855: PUSH0 instruction](https://eips.ethereum.org/EIPS/eip-3855)
- [EIP-6049: Deprecate SELFDESTRUCT](https://eips.ethereum.org/EIPS/eip-6049)

---
[← The Merge](11-paris-merge.md) · [Overview](../README.md) · [Next →](13-cancun.md)
