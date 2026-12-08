# Developer checklist

## Gas
- [ ] No hardcoded gas amounts in calls
- [ ] No reliance on `transfer`/`send` and the 2,300 gas stipend
- [ ] No logic that depends on exact `gasleft()` differences
- [ ] Large batches fit under the 16,777,216 transaction gas cap

## Assumptions
- [ ] `tx.origin == msg.sender` is not used as a security check
- [ ] "No code" is not treated as "is a human" or "cannot reenter"
- [ ] ETH balance may change without your code running
- [ ] `block.prevrandao` is not the only randomness for valuable outcomes
- [ ] No upgrade pattern depends on `SELFDESTRUCT`

## Deployment
- [ ] Compiler and `evmVersion` are pinned
- [ ] Target chain supports every opcode used

## Before the next fork
- [ ] Run tests against a testnet or fork where the upgrade is active
- [ ] Check indexers and backends for changed logs, receipts and gas estimates
- [ ] Review the [Glamsterdam](../forks/16-glamsterdam.md) changes
