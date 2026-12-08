# What is a hard fork?

A **hard fork** changes the protocol rules in a way that old software cannot follow. Node operators must upgrade before the activation point, or their nodes end up on a different chain.

A **soft fork** only tightens the rules, so old nodes still accept new blocks.

## Planned upgrade vs. chain split

Most Ethereum hard forks are planned upgrades: everyone moves together and no new coin appears. The exception is the [DAO Fork](../forks/02-crisis-and-defense.md), where part of the community stayed on the old chain, now Ethereum Classic.

## Two layers, two names

| Layer | Does | Naming | Example |
|-------|------|--------|---------|
| Execution (EL) | Transactions, EVM, state | Devcon host cities | Cancun |
| Consensus (CL) | Proof of Stake | Stars | Deneb |

Combined names join both: Cancun + Deneb = **Dencun**.

As a contract developer, you mostly care about the execution layer.

## How a change gets in

1. Someone writes an **EIP** (Ethereum Improvement Proposal).
2. It is **Proposed**, then **Considered**, then **Scheduled for Inclusion** in a fork.
3. Client teams test it on development networks.
4. It activates on public testnets (for example Sepolia, Hoodi).
5. It activates on mainnet.

Until step 5, details and dates can change.

## Activation triggers

- Before The Merge: a **block number**.
- The Merge itself: **total difficulty**.
- After The Merge: a **timestamp** on the execution layer.

## Why it matters to you

Deployed bytecode does not change, but the rules that run it can. A fork can change gas costs, opcode behavior, or assumptions your code relies on.

## Sources

- [ethereum.org: history of forks](https://ethereum.org/history)
- [EIP-6953: Network upgrade activation triggers](https://eips.ethereum.org/EIPS/eip-6953)
