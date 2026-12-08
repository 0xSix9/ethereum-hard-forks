<p align="center">
  <img src="assets/ethereum-hard-forks-header.svg" alt="Animated Ethereum Hard Forks banner" width="100%" />
</p>

# Major Ethereum Mainnet Upgrades for Smart Contract Developers

Ethereum mainnet upgrades, explained through one question: **what changes for the contracts and applications you build?**

_Last reviewed: 2026-12-08_

## Start here

1. New to the topic? Read [What is a hard fork?](basics/what-is-a-hard-fork.md) and keep the [glossary](basics/glossary.md) open. Every fork page starts with an **In plain words** section.
2. Want the history? Follow the mainnet upgrades below in chronological order.
3. Looking for one subject? Use the [topic index](guides/by-topic.md).
4. Choosing a compiler target? Read the [EVM versions guide](guides/evm-versions.md).

## Timeline

```mermaid
timeline
    2015 : Frontier
    2016 : Homestead : DAO Fork : Tangerine Whistle : Spurious Dragon
    2017 : Byzantium
    2019 : Constantinople and Petersburg : Istanbul
    2021 : Berlin : London
    2022 : Paris (The Merge)
    2023 : Shapella
    2024 : Dencun
    2025 : Pectra : Fusaka
```

## Mainnet upgrades

These pages cover the major Ethereum mainnet upgrade packages. Smaller follow-up upgrades and parameter-only forks are noted on the relevant pages.

| Year | Upgrade | Developer angle |
|---|---|---|
| 2015 | [Frontier](forks/01-frontier.md) | EVM, accounts and gas |
| 2016 | [Homestead](forks/02-homestead.md) | `DELEGATECALL` |
| 2016 | [DAO Fork](forks/03-dao-fork.md) | Exceptional state change; reentrancy lesson |
| 2016 | [Tangerine Whistle](forks/04-tangerine-whistle.md) | Gas repricing and the 63/64 rule |
| 2016 | [Spurious Dragon](forks/05-spurious-dragon.md) | EIP-155 replay protection across different chain IDs; 24 KiB code limit |
| 2017 | [Byzantium](forks/06-byzantium.md) | `REVERT`, `STATICCALL`, return data |
| 2019 | [Constantinople / Petersburg](forks/07-constantinople.md) | `CREATE2`, shifts |
| 2019 | [Istanbul](forks/08-istanbul.md) | Gas repricing and `CHAINID` |
| 2021 | [Berlin](forks/09-berlin.md) | Cold and warm state access |
| 2021 | [London](forks/10-london.md) | EIP-1559 fee market |
| 2022 | [Paris (The Merge)](forks/11-paris-merge.md) | Proof of Stake and `PREVRANDAO` |
| 2023 | [Shapella](forks/12-shanghai.md) | Withdrawals and `PUSH0` |
| 2024 | [Dencun](forks/13-cancun.md) | Blobs and transient storage |
| 2025 | [Pectra](forks/14-prague.md) | EIP-7702 delegated EOA code |
| 2025 | [Fusaka](forks/15-osaka.md) | PeerDAS, transaction gas cap, P-256 precompile |

## Upcoming upgrades

| Upgrade | Status on 2026-12-08 | Developer angle |
|---|---|---|
| [Glamsterdam](forks/16-glamsterdam.md) | Hoodi testnet scheduled for Dec 15; Jan 26, 2027 is a pencilled-in, unofficial mainnet target | State-gas pricing, block-level access lists, ePBS |
| [Hegotá](forks/17-hegota.md) | In planning; Q2 2027 is unconfirmed. FOCIL's listing on the roadmap conflicts with the later ACDE #250 client discussion; formal DFI status is pending | Frame transactions and account abstraction; FOCIL status is unsettled |

Upgrade scope and activation dates can change. Distinguish an official activation schedule from a target discussed in a developer meeting, and check the latest upgrade meta before relying on future behavior.

## Important changes for contract developers

| Upgrade | Change | Why it matters |
|---|---|---|
| Homestead | `DELEGATECALL` | Foundation of proxy and library patterns |
| DAO Fork | Irregular state change | Demonstrates the governance and social consequences of a contentious fork |
| Tangerine Whistle | 63/64 gas rule | A child call cannot receive more than the protocol cap |
| Spurious Dragon | Chain ID in transaction signatures; 24 KiB code limit | Transaction replay protection across different chain IDs and deploy-size constraints |
| Byzantium | `REVERT`, `STATICCALL`, return-data opcodes | Error propagation and read-only external calls |
| Constantinople | `CREATE2`, shift opcodes | Deterministic deployment addresses and cheaper bit operations |
| Istanbul | `CHAINID`, `SELFBALANCE`, gas repricing | Chain-aware contracts and changed assumptions about fixed gas stipends |
| Berlin | Cold/warm access costs | Gas depends on prior accesses in the same transaction |
| London | EIP-1559 and refund changes | Fee-market and gas-refund assumptions changed |
| Paris | `PREVRANDAO` | Randomness semantics changed after The Merge |
| Shanghai | `PUSH0`, validator withdrawals | Compiler targets and contract balance accounting |
| Cancun | `TLOAD`, `TSTORE`, `MCOPY`, changed `SELFDESTRUCT` behavior | Transient state and changed redeployment assumptions |
| Pectra | EIP-7702 | An EOA can delegate code execution |
| Fusaka | Transaction gas cap and P-256 verification | Large operations and passkey-style signature verification |

## Scope

This repository focuses on Ethereum mainnet protocol upgrades and their impact on smart-contract developers. L2s and other EVM chains may activate the same EIPs on different schedules or with different configurations; do not assume mainnet compatibility without checking the target chain.

Code examples are for learning. They are not audited and should not be copied into production as-is.

## Sources

- [Ethereum fork timeline](https://ethereum.org/ethereum-forks/)
- [Ethereum roadmap](https://ethereum.org/roadmap/)
- [Ethereum Improvement Proposals](https://eips.ethereum.org/)
- [Solidity compiler documentation](https://docs.soliditylang.org/en/latest/using-the-compiler.html)

See [CHANGELOG.md](CHANGELOG.md) for repository updates.
