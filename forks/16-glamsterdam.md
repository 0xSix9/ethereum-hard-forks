# Glamsterdam (Amsterdam + Gloas)

> **Status reviewed on 2026-12-08: testnet upgrade; not activated on mainnet.** EIPs and dates can still change before mainnet activation.

| Network | Date (UTC) | State |
|---------|------------|-------|
| Sepolia | 2026-10-06 13:53:36 | Active |
| Hoodi | 2026-12-15 19:12:24 | Scheduled |
| Mainnet | 2027-01-26 (pencilled-in target) | Discussed by client developers; not an official activation schedule |

The Ethereum Foundation's December 1 announcement confirms the Sepolia and Hoodi schedules and explicitly leaves mainnet activation as TBD. The January 26, 2027 date was discussed as a conditional target at ACDE #250 on December 3; it depends on a successful Hoodi fork and must not be presented as a confirmed date.

## In plain words

This upgrade is **not on mainnet yet**. One major proposed change for application developers is a separate way to account for the cost of creating new state, alongside execution gas. That does not mean every operation simply gets a higher gas price, but it does mean gas-sensitive code, relayers and bots may need to revisit fixed gas assumptions and uses of `gasleft()`.

## Headline features

- [EIP-7732](https://eips.ethereum.org/EIPS/eip-7732): enshrined proposer-builder separation (ePBS).
- [EIP-7928](https://eips.ethereum.org/EIPS/eip-7928): block-level access lists (BALs), which expose block-wide account and storage access information and support parallel state work.

## Changes most relevant to application developers

The EIPs below are scheduled for Glamsterdam inclusion in the current upgrade meta. A scheduled EIP is not the same as an activated mainnet feature.

| EIP | Scheduled change | Developer impact |
|-----|------------------|------------------|
| [2780](https://eips.ethereum.org/EIPS/eip-2780) | Resource-based intrinsic transaction gas | Transaction gas requirements are more resource-sensitive; do not hardcode a universal transfer estimate. |
| [7708](https://eips.ethereum.org/EIPS/eip-7708) | ETH transfers emit a `Transfer` log from `0xfffffffffffffffffffffffffffffffffffffffe` | Indexers should recognize protocol-level ETH transfer logs and check the emitting address rather than treating every `Transfer` log as an ERC-20 event. |
| [7778](https://eips.ethereum.org/EIPS/eip-7778) | Block gas accounting no longer subtracts transaction refunds | Block-level gas accounting changes; applications should rely on current client/RPC estimates, not assumptions about block gas accounting. |
| [7843](https://eips.ethereum.org/EIPS/eip-7843) | `SLOTNUM` opcode | Contracts can read the consensus-layer slot number through the execution layer. |
| [7954](https://eips.ethereum.org/EIPS/eip-7954) | Maximum runtime code size 64 KiB; initcode size 128 KiB | Larger deployments become possible after activation; tooling and deployment assumptions may need updates. |
| [7976](https://eips.ethereum.org/EIPS/eip-7976), [7981](https://eips.ethereum.org/EIPS/eip-7981) | Calldata floor and access-list costs increase | Re-estimate transactions and review access-list assumptions. |
| [7997](https://eips.ethereum.org/EIPS/eip-7997) | Deterministic deployment factory becomes part of the protocol | Deployment tooling can use the protocol factory once supported by the target network. |
| [8024](https://eips.ethereum.org/EIPS/eip-8024) | `DUPN`, `SWAPN`, `EXCHANGE` stack instructions | Primarily relevant to compiler and low-level EVM tooling. |
| [8246](https://eips.ethereum.org/EIPS/eip-8246) | Removes remaining edge cases in which `SELFDESTRUCT` burns ETH | Does not restore the old deletion behavior; EIP-6780's restrictions on older contracts remain. |

Consensus-data and validator/client changes also form part of Glamsterdam. See [EIP-7773](https://eips.ethereum.org/EIPS/eip-7773) for the full scheduled EIP list.

## State-gas and execution-gas repricing

[EIP-8037](https://eips.ethereum.org/EIPS/eip-8037) introduces separate state-gas metering for state creation. [EIP-8038](https://eips.ethereum.org/EIPS/eip-8038) updates state-access and write costs.

These are two gas dimensions, so the new state-gas values should not be read as a simple replacement for the old execution-gas numbers.

| Operation | Existing cost | Proposed Glamsterdam accounting |
|-----------|---------------|---------------------------------|
| Set a previously empty storage slot | 20,000 execution gas | 97,920 state gas |
| Create a new account | 25,000 execution gas | 183,600 state gas |
| Deposit deployed code | 200 execution gas per byte | 1,530 state gas per byte |
| First access to an account | 2,600 execution gas | 3,000 execution gas |

EIP-8038 also introduces separate execution-gas write components: `STORAGE_WRITE` at 10,000 gas (net-metered when a slot is changed and later restored to its transaction-start value) and `ACCOUNT_WRITE` at 9,000 gas for relevant account writes. These are components of the overall operation cost, not flat total costs for every `SSTORE` or call. Cold storage access remains 2,100 gas and warm access remains 100 gas.

The values above describe the current EIP proposals and can change before activation.

### Important: `gasleft()` is no longer a complete gas meter

Under EIP-8037:

- The `GAS` opcode and Solidity's `gasleft()` expose execution gas, not the separate state-gas reservoir.
- State-gas charges draw from the reservoir first. Once the reservoir is exhausted, additional state-gas charges draw from execution gas.
- Undoing a state creation during a surviving execution frame can refill the gas pools in last-in, first-out order. In some cases, this can make `gasleft()` increase between two reads.
- If an entire call frame reverts or halts exceptionally, its state-gas accounting is restored to the frame's baseline. Do not model frame rollback as a simple credit to the caller.
- Code that assumes the difference between two `gasleft()` readings is always a non-negative measure of total work can break. Bundlers and other systems that meter subcalls need to account for state-gas explicitly.

This is especially relevant to relayers, smart-account infrastructure, paymasters and contracts that forward a fixed amount of gas.

## How to prepare

1. Search for fixed gas amounts in low-level calls, such as `{gas: ...}`.
2. Review code that uses `gasleft()` to meter work, reserve gas or calculate reimbursements.
3. Re-test gas-sensitive paths on Sepolia and, after its scheduled activation, Hoodi.
4. Re-estimate gas in frontends, scripts and bots rather than relying on constants.
5. Update indexers to recognize the protocol-level ETH transfer log and its special emitting address.

```solidity
// Fragile: a fixed forwarded-gas assumption may no longer be sufficient.
(bool ok, ) = target.call{gas: 50_000}(data);
```

The example is illustrative: the risk depends on the target call, its state accesses and the available gas dimensions.

## Sources

- [Ethereum Foundation: Glamsterdam Hoodi Testnet Reschedule (2026-12-01)](https://blog.ethereum.org/en/2026/12/01/glamsterdam-hoodi-reschedule)
- [ACDE #250 meeting notes (2026-12-03): provisional January 26 mainnet target](https://ethereum-magicians.org/t/all-core-devs-execution-acde-250-december-3-2026/30463)
- [EIP-7773: Glamsterdam upgrade meta](https://eips.ethereum.org/EIPS/eip-7773)
- [EIP-8037: State Creation Gas Cost Increase](https://eips.ethereum.org/EIPS/eip-8037)
- [EIP-8038: State-Access Gas Cost Update](https://eips.ethereum.org/EIPS/eip-8038)
- [EIP-7954: Increase Maximum Contract Size](https://eips.ethereum.org/EIPS/eip-7954)

---
[← Fusaka](15-osaka.md) · [Overview](../README.md) · [Next →](17-hegota.md)
