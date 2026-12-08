# EVM target versions

The Solidity compiler's `evmVersion` setting selects the EVM rules and features to target when generating bytecode. It affects type checking and code generation.

It is **not** the Solidity compiler version and it does not upgrade the destination network. The compiler version is selected separately (for example, `solc 0.8.30`); the EVM target controls which EVM-era features the compiler may use.

## Current Solidity compiler targets

This table follows the online Solidity compiler documentation (0.8.38-develop) as reviewed on 2026-12-08. A project's actual support depends on its pinned `solc` release, so check that release's documentation before changing the target.

| `evmVersion` | Support status in current docs | Compiler-relevant change |
|---|---|---|
| `homestead` | Support deprecated | Oldest EVM target |
| `tangerineWhistle` | Support deprecated | Higher account-access costs and the 63/64 call-gas rule |
| `spuriousDragon` | Support deprecated | Higher `EXP` gas cost |
| `byzantium` | Support deprecated | `REVERT`, `STATICCALL`, and return-data opcodes |
| `constantinople` | Support deprecated | `CREATE2`, `EXTCODEHASH`, `SHL`, `SHR`, `SAR` |
| `petersburg` | Support deprecated | Same compiler behavior as Constantinople |
| `istanbul` | Support deprecated | `CHAINID` and `SELFBALANCE` |
| `berlin` | Support deprecated | Cold/warm access gas schedule affects gas estimates and optimization |
| `london` | Supported | `block.basefee` / `BASEFEE` |
| `paris` | Supported | `block.prevrandao`; changes the semantics of the old `DIFFICULTY` value |
| `shanghai` | Supported | `PUSH0` |
| `cancun` | Supported | `blobhash`, `block.blobbasefee`, `MCOPY`, `TLOAD`, `TSTORE` |
| `prague` | Supported | No additional compiler-specific built-in is listed in the current compiler docs |
| `osaka` | Default in current docs | `clz` built-in for inline assembly |
| `amsterdam` | Experimental | `block.slotnum` / `slotnum()` |

### What "support deprecated" means

The current compiler documentation still lists the older targets, but marks their support as deprecated. It does **not** describe `homestead`, `tangerineWhistle`, `spuriousDragon` or `byzantium` as already removed. Deprecated targets are for legacy compatibility, not a sensible default for new contracts.

### Experimental targets

- `amsterdam` is experimental. Solidity exposes the beacon-chain slot number through `block.slotnum` or `slotnum()` in inline assembly.
- `@future` is an experimental forward-looking target, not a named network fork.

Experimental targets and features are not stable production targets. Their behavior can change between compiler releases.

## EVM target vs. network upgrade

An EVM target tells the compiler which EVM-era behavior and instruction set it may generate for. It does not prove that a particular network has activated those features. Backward compatibility between EVM targets is not guaranteed.

For example, compiling for `shanghai` or later may emit `PUSH0`. A chain that has not activated Shanghai does not recognize that opcode. If the unsupported opcode is executed in deployment initcode, deployment fails; if it is only in the deployed runtime bytecode, deployment may succeed but calls that execute it will fail.

Also distinguish opcodes from other protocol features:

- EIP-7702 changes how delegated EOA code is executed; it is not itself a new Solidity opcode.
- Prague's BLS precompiles are protocol-provided contracts at fixed addresses, not compiler-generated opcodes.
- A compiler target and a network's precompile or system-contract availability are related but separate compatibility checks.

## Choosing a target for multiple chains

1. List every destination chain and the EVM features it has actually activated.
2. Choose a target no newer than the oldest feature set you need to support.
3. Check required precompiles, system contracts and transaction features separately; `evmVersion` does not validate all of them.
4. Compile and test against the intended chains or fork configurations.

Do not assume that an L2 or another EVM-compatible chain follows Ethereum mainnet's upgrade schedule.

## Set it explicitly

### Foundry

In `foundry.toml`:

```toml
[profile.default]
evm_version = "cancun"
```

### Hardhat 2 (JavaScript configuration)

In `hardhat.config.js`:

```js
module.exports = {
  solidity: {
    version: "0.8.30",
    settings: {
      evmVersion: "cancun",
    },
  },
};
```

Pin the exact Solidity compiler release as well as the EVM target. The compiler version above is illustrative; select a maintained compiler release that fits your project and the features you need. The Cancun target is also an example, not a universal recommendation.

## Sources

- [Solidity: Setting the EVM Version to Target](https://docs.soliditylang.org/en/latest/using-the-compiler.html#setting-the-evm-version-to-target)
- [Ethereum fork timeline](https://ethereum.org/ethereum-forks/)
- [EIP-3855: PUSH0 instruction](https://eips.ethereum.org/EIPS/eip-3855)
- [EIP-7939: Count leading zeros (CLZ) opcode](https://eips.ethereum.org/EIPS/eip-7939)
- [EIP-7843: SLOTNUM opcode](https://eips.ethereum.org/EIPS/eip-7843)
