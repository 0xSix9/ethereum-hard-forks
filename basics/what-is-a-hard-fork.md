# What is a hard fork?

A **hard fork** changes the protocol rules in a way that older client software does not follow. Node operators need compatible client versions before activation. A node that stays on the old rules may continue on a different chain rather than following the upgraded network.

A **soft fork** tightens the rules. Blocks that follow the new, stricter rules can still be accepted by older nodes, although those nodes do not enforce the new restrictions themselves.

## Planned upgrade vs. chain split

Most Ethereum hard forks are coordinated network upgrades: client teams implement the agreed rules and node operators update their software. A planned upgrade does not automatically create a new coin.

The [DAO Fork](../forks/03-dao-fork.md) was an exceptional and contentious case. The chain that accepted the state change continued as Ethereum; the community that rejected it continued the original chain, now known as Ethereum Classic.

## Two protocol layers, two naming systems

| Layer | Main responsibility | Naming convention | Example |
|---|---|---|---|
| Execution Layer (EL) | Transactions, EVM execution and state | Devcon / Devconnect host cities | Amsterdam |
| Consensus Layer (CL) | Proof of Stake and validator consensus | Stars | Gloas |

A combined upgrade name joins the EL and CL names. For example, Cancun + Deneb = **Dencun**, and Amsterdam + Gloas = **Glamsterdam**.

Smart-contract developers usually focus on execution-layer changes, but consensus-layer upgrades can still affect the data and interfaces exposed to contracts.

## How an EIP becomes part of a network upgrade

An EIP's general status (such as Draft or Final) is different from its inclusion status in a particular network upgrade.

The network-upgrade planning process defined by [EIP-7723](https://eips.ethereum.org/EIPS/eip-7723) uses these stages:

1. **Proposed for Inclusion** — someone proposes the EIP for a specific upgrade.
2. **Considered for Inclusion** — client developers are evaluating whether to include it; this is not a commitment to ship it.
3. **Scheduled for Inclusion** — client teams have a strong intent to include it, and the specification and implementation are considered mature enough. It can still be removed if problems arise.
4. **Declined for Inclusion** — the EIP will not be part of that particular upgrade.
5. **Included** — the upgrade has activated and the EIP was included.

Client teams test changes on upgrade devnets and public testnets before mainnet activation. A testnet activation is not the same as mainnet activation.

## Activation triggers

- Before The Merge, execution-layer upgrades generally activated at a specified **block number**.
- The Merge transition was triggered by **Terminal Total Difficulty (TTD)**.
- After The Merge, execution-layer upgrades generally use a **timestamp**.

Always check the specific upgrade's activation announcement; the trigger and schedule are part of that upgrade's configuration.

## Why it matters to contract developers

Deployed bytecode does not change just because the network upgrades. However, the protocol rules that execute it can change. A fork may alter gas costs, add or change opcodes and precompiles, change transaction or receipt behavior, or invalidate assumptions made by existing code.

When targeting multiple chains, check each chain's actual fork schedule rather than assuming that every EVM-compatible network has the same rules.

## Sources

- [Ethereum fork timeline](https://ethereum.org/ethereum-forks/)
- [EIP-7723: Network Upgrade Inclusion Stages](https://eips.ethereum.org/EIPS/eip-7723)
- [EIP-3675: Upgrade consensus to Proof-of-Stake](https://eips.ethereum.org/EIPS/eip-3675)
