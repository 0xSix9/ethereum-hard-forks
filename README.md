# Ethereum Hard Forks for Smart Contract Developers

Every Ethereum mainnet upgrade from 2015 to today, explained through one question: **what does it change for the contracts you write?**

_Last updated: 2026-12-08_

## Start here

1. New to the topic? Read [What is a hard fork?](basics/what-is-a-hard-fork.md)
2. Want the history? Follow the fork pages below in order.
3. Shipping code? Use the [EVM version guide](guides/evm-versions.md) and the [developer checklist](guides/developer-checklist.md).

## All forks

Each page covers why it happened, what changed and what it means for your code.

| Year | Fork | Key topic |
|---|---|---|
| 2015 | [Frontier](forks/01-frontier.md) | EVM and gas |
| 2016 | [Homestead](forks/02-homestead.md) | `DELEGATECALL` |
| 2016 | [DAO Fork](forks/03-dao-fork.md) | Reentrancy |
| 2016 | [Tangerine Whistle](forks/04-tangerine-whistle.md) | 63/64 rule |
| 2016 | [Spurious Dragon](forks/05-spurious-dragon.md) | Chain ID, code size limit |
| 2017 | [Byzantium](forks/06-byzantium.md) | `REVERT`, `STATICCALL` |
| 2019 | [Constantinople / Petersburg](forks/07-constantinople.md) | `CREATE2` |
| 2019 | [Istanbul](forks/08-istanbul.md) | Gas repricing |
| 2021 | [Berlin](forks/09-berlin.md) | Cold and warm access |
| 2021 | [London](forks/10-london.md) | EIP-1559 |
| 2022 | [Paris (The Merge)](forks/11-paris-merge.md) | Proof of Stake |
| 2023 | [Shapella](forks/12-shanghai.md) | `PUSH0`, withdrawals |
| 2024 | [Dencun](forks/13-cancun.md) | Blobs, transient storage |
| 2025 | [Pectra](forks/14-prague.md) | EIP-7702 |
| 2025 | [Fusaka](forks/15-osaka.md) | Gas cap, passkeys |
| next | [Glamsterdam](forks/16-glamsterdam.md) | State gas repricing |
| later | [Hegotá](forks/17-hegota.md) | Account abstraction |

Code examples are for learning. They are not audited and should not be copied into production as they are.

## Most important changes for contract developers

| Fork | Change | Why you care |
|------|--------|--------------|
| Homestead | `DELEGATECALL` | Foundation of proxy and library patterns |
| Tangerine Whistle | 63/64 gas rule | You cannot forward all gas to a subcall |
| Spurious Dragon | Chain ID in signatures, 24 KiB code limit | Replay protection, contract size |
| Byzantium | `REVERT`, `STATICCALL` | Error data and read-only calls |
| Constantinople | `CREATE2`, shifts | Deterministic addresses |
| Istanbul | `CHAINID`, higher `SLOAD` | Hardcoded gas assumptions broke |
| Berlin | Cold and warm access costs | Gas depends on what was touched before |
| London | EIP-1559, fewer refunds | Fee model, end of gas tokens |
| Paris | `PREVRANDAO` | Randomness semantics changed |
| Shanghai | `PUSH0` | Bytecode may not run on every chain |
| Cancun | Transient storage, new `SELFDESTRUCT` | Cheap locks, old upgrade tricks stopped working |
| Prague | EIP-7702 | An EOA can have code |
| Osaka | Per-transaction gas cap | Very large transactions are invalid |

## Scope

Ethereum mainnet only. L2s and other EVM chains adopt these changes on their own schedules.

See [CHANGELOG.md](CHANGELOG.md) for updates.
