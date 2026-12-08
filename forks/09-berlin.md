# Berlin

| Date | Block | EIPs |
|------|-------|------|
| 2021-04-15 | 12,244,000 | [2565](https://eips.ethereum.org/EIPS/eip-2565), [2718](https://eips.ethereum.org/EIPS/eip-2718), [2929](https://eips.ethereum.org/EIPS/eip-2929), [2930](https://eips.ethereum.org/EIPS/eip-2930) |

## In plain words

The first time a transaction reads a piece of data is expensive (**cold**). Reading it again in the same transaction is cheap (**warm**). It is like fetching a file from the archive: afterwards it is already on your desk.

## Why it happened
State access was still underpriced, which left room for denial-of-service attacks.

## Changes
- **EIP-2929**: cold vs warm access.

| Access | Cold (first time in tx) | Warm |
|--------|------------------------|------|
| Storage slot read | 2,100 | 100 |
| Account (`CALL`, `BALANCE`, `EXTCODE*`) | 2,600 | 100 |

- **EIP-2718**: typed transactions, so new formats can be added.
- **EIP-2930**: transactions can declare an access list up front.
- **EIP-2565**: cheaper `modexp`.

## Writing for cold and warm

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Rewards {
    uint256 public rate = 3;
    mapping(address => uint256) public points;

    function distribute(address[] calldata users) external {
        uint256 r = rate;                      // read storage once
        uint256 n = users.length;
        for (uint256 i; i < n; ++i) {
            points[users[i]] += r;
        }
    }
}
```

**Reading the code:**

- `uint256 r = rate;` copies the saved number into a temporary variable once.
- The loop uses `r`, so it does not read `rate` from storage every time.
- The longer the `users` list, the more gas it costs. Very long lists can fail.

(Access control is omitted to keep the example short.)

## Key takeaways

- Cache repeated storage reads.
- Gas for the same function can differ depending on what was accessed earlier.

## Sources

- [EIP-2929: State access gas costs](https://eips.ethereum.org/EIPS/eip-2929)
- [EIP-2718: Typed transaction envelope](https://eips.ethereum.org/EIPS/eip-2718)
- [EIP-2930: Access lists](https://eips.ethereum.org/EIPS/eip-2930)

---
[← Istanbul](08-istanbul.md) · [Overview](../README.md) · [Next →](10-london.md)
