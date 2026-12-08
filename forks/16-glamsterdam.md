# Glamsterdam (Amsterdam + Gloas)

> **Status on 2026-12-08: not on mainnet yet.** Scope, numbers and dates can still change.

| Network | Date | State |
|---------|------|-------|
| Sepolia | 2026-10-06 | Active |
| Hoodi | 2026-12-15 | Scheduled (postponed from 2026-10-26) |
| Mainnet | 2027-01-26 | Provisional target, depends on Hoodi |

## Headline features
- [EIP-7732](https://eips.ethereum.org/EIPS/eip-7732): proposer-builder separation built into the protocol
- [EIP-7928](https://eips.ethereum.org/EIPS/eip-7928): block-level access lists, enabling parallel work

## What affects your contracts

### Gas repricing (test this first)
[EIP-8037](https://eips.ethereum.org/EIPS/eip-8037) and [EIP-8038](https://eips.ethereum.org/EIPS/eip-8038):

| Operation | Before | After |
|-----------|--------|-------|
| New storage slot (state part) | 20,000 | 97,920 |
| Deployed code, per byte | 200 | 1,530 |
| First account access | 2,600 | 3,000 |

- State creation is metered with a separate **state gas reservoir**. `gasleft()` reports execution gas only.
- At risk: hardcoded gas amounts, fixed gas reserves, and logic that measures cost with two `gasleft()` calls.

### Other changes

| EIP | Change |
|-----|--------|
| [2780](https://eips.ethereum.org/EIPS/eip-2780) | New transaction base costs. Sending ETH to a **new** account costs far more than 21,000: always estimate gas |
| [7708](https://eips.ethereum.org/EIPS/eip-7708) | ETH transfers emit `Transfer` logs from `0xfffffffffffffffffffffffffffffffffffffffe`. Indexers must check the log address |
| [7954](https://eips.ethereum.org/EIPS/eip-7954) | Code limit 64 KiB, initcode limit 128 KiB |
| [8024](https://eips.ethereum.org/EIPS/eip-8024) | `DUPN`, `SWAPN`, `EXCHANGE` (deeper stack access) |
| [7843](https://eips.ethereum.org/EIPS/eip-7843) | `SLOTNUM` opcode |
| [7976](https://eips.ethereum.org/EIPS/eip-7976), [7981](https://eips.ethereum.org/EIPS/eip-7981) | Higher calldata floor and access list costs |
| [7778](https://eips.ethereum.org/EIPS/eip-7778) | Block gas accounting no longer subtracts refunds |
| [7997](https://eips.ethereum.org/EIPS/eip-7997) | Deterministic deployment factory becomes part of the protocol |
| [8246](https://eips.ethereum.org/EIPS/eip-8246) | `SELFDESTRUCT` no longer burns ETH |

## How to prepare
1. Search your code for fixed gas values: `{gas:`, `gasleft()`, `.transfer(`, `.send(`.
2. Run your tests and deployment scripts on Sepolia, where the upgrade is active.
3. Re-estimate gas in your frontend and bots instead of using constants.
4. In indexers, filter `Transfer` logs by token address.

```solidity
// Risky after repricing: a constant that was "enough" before
(bool ok, ) = target.call{gas: 50_000}(data);
```

## Sources
- [EF blog: Hoodi reschedule](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)
- [Chainstack: Glamsterdam notes](https://docs.chainstack.com/docs/ethereum-glamsterdam-upgrade)
- [ChainSecurity: gas changes](https://www.chainsecurity.com/blog/glamsterdam-gas/)
- [EIP-7773: Glamsterdam meta](https://eips.ethereum.org/EIPS/eip-7773)

---
[← Fusaka](15-osaka.md) · [Overview](../README.md) · [Next →](17-hegota.md)
