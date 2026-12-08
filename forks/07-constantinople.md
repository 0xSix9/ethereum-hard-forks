# Constantinople and Petersburg

| Date | Block | Meta |
|------|-------|------|
| 2019-02-28 | 7,280,000 | [EIP-1013](https://eips.ethereum.org/EIPS/eip-1013), [EIP-1716](https://eips.ethereum.org/EIPS/eip-1716) |

## In plain words

Normally you only learn a contract's address from the order in which things are deployed. `CREATE2` lets you **calculate the address in advance**, like reserving a house number before building the house.

## Why two names
Shortly before activation, researchers found that **EIP-1283** (cheaper `SSTORE`) would allow reentrancy within the 2,300 gas stipend. The fork was delayed, and Petersburg removed EIP-1283 at the same block.

## Changes
| EIP | Change |
|-----|--------|
| [145](https://eips.ethereum.org/EIPS/eip-145) | `SHL`, `SHR`, `SAR` shift opcodes |
| [1014](https://eips.ethereum.org/EIPS/eip-1014) | `CREATE2` |
| [1052](https://eips.ethereum.org/EIPS/eip-1052) | `EXTCODEHASH` |
| [1234](https://eips.ethereum.org/EIPS/eip-1234) | Bomb delay, reward 3 → 2 ETH |

## CREATE2
Address = `keccak256(0xff, deployer, salt, keccak256(initcode))[12:]`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Child {
    address public immutable owner;
    constructor(address _owner) { owner = _owner; }
}

contract Factory {
    function deploy(bytes32 salt, address owner) external returns (address) {
        return address(new Child{salt: salt}(owner));
    }

    function predict(bytes32 salt, address owner) external view returns (address) {
        bytes32 initHash = keccak256(
            abi.encodePacked(type(Child).creationCode, abi.encode(owner))
        );
        return address(uint160(uint256(keccak256(
            abi.encodePacked(bytes1(0xff), address(this), salt, initHash)
        ))));
    }
}
```

**Reading the code:**

- A **salt** is any 32-byte value you choose. A different salt gives a different address.
- `deploy` creates a `Child` using that salt.
- `predict` calculates the same address without deploying anything.
- The address depends on the factory, the salt and the child's creation code, including `owner`.

## Security
- Anyone may be able to deploy to a predicted address first if the salt does not bind to the user.
- Do not use code size or code hash alone as an identity check.

## Key takeaways

- Include the user or their parameters in the `CREATE2` salt or initcode.
- A predicted address can receive funds before any code exists there.

## Sources

- [EIP-1014: CREATE2](https://eips.ethereum.org/EIPS/eip-1014)
- [EIP-1716: Petersburg meta](https://eips.ethereum.org/EIPS/eip-1716)
- [EIP-1283: Net gas metering (removed)](https://eips.ethereum.org/EIPS/eip-1283)

---
[← Byzantium](06-byzantium.md) · [Overview](../README.md) · [Next →](08-istanbul.md)
