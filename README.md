# Ethereum Hard Forks for Smart Contract Developers

Every Ethereum mainnet upgrade from 2015 to today, explained through one question: **what does it change for the contracts you write?**

_Last updated: 2026-12-08_

## Start here

1. New to the topic? Read [What is a hard fork?](basics/what-is-a-hard-fork.md)
2. Want the history? Follow the eras below in order.
3. Shipping code? Use the [EVM version guide](guides/evm-versions.md) and the [developer checklist](guides/developer-checklist.md).

## Eras

| # | Era | Years | Forks |
|---|-----|-------|-------|
| 1 | [Genesis](forks/01-genesis.md) | 2015–2016 | Frontier, Frontier Thawing, Homestead |
| 2 | [Crisis and defense](forks/02-crisis-and-defense.md) | 2016 | DAO Fork, Tangerine Whistle, Spurious Dragon |
| 3 | [Metropolis and Istanbul](forks/03-metropolis-and-istanbul.md) | 2017–2020 | Byzantium, Constantinople, Petersburg, Istanbul, Muir Glacier |
| 4 | [Fee market](forks/04-fee-market.md) | 2021–2022 | Berlin, London, Arrow Glacier, Gray Glacier |
| 5 | [Proof of Stake](forks/05-proof-of-stake.md) | 2020–2023 | Beacon Chain, Altair, Bellatrix, Paris (The Merge), Shapella |
| 6 | [Scaling](forks/06-scaling.md) | 2024–2026 | Dencun, Pectra, Fusaka, BPO1, BPO2 |
| 7 | [Glamsterdam](forks/07-glamsterdam.md) | next | On testnets |
| 8 | [Hegotá](forks/08-hegota.md) | later | In planning |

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
