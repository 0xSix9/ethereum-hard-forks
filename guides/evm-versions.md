# EVM target versions

The Solidity compiler's `evmVersion` setting selects the EVM rules and features to target when generating bytecode. It affects type checking and code generation.

It is **not** the Solidity compiler version and it does not upgrade the destination network. The compiler version is selected separately (for example, `solc 0.8.30`); the EVM target controls which EVM-era features the compiler may use.

## Compiler target status depends on the compiler release

The status of an old EVM target is version-specific. These references were checked on 2026-12-08:

- The Solidity `latest` compiler guide identifies itself as **0.8.37-develop** and marks the older targets below as **support deprecated**.
- The Solidity **0.9.0-develop** breaking-changes page says `homestead`, `tangerineWhistle`, `spuriousDragon` and `byzantium` are no longer supported; the CLI and Standard JSON interfaces reject them.
- The 0.9.0-develop compiler target list still includes `constantinople` through `berlin`.

So do not describe these statuses as universal across compiler versions. Always check the documentation for the exact `solc` release pinned by your project.

| `evmVersion` | Solidity 0.8.37-develop guide | Solidity 0.9.0-develop |
|---|---|---|
| `homestead` | Support deprecated | Removed; compiler rejects it |
| `tangerineWhistle` | Support deprecated | Removed; compiler rejects it |
| `spuriousDragon` | Support deprecated | Removed; compiler rejects it |
| `byzantium` | Support deprecated | Removed; compiler rejects it |
| `constantinople` | Support deprecated | Still listed as a target |
| `petersburg` | Support deprecated | Still listed as a target |
| `istanbul` | Support deprecated | Still listed as a target |
| `berlin` | Support deprecated | Still listed as a target |
| `london` | Listed | Listed |
| `paris` | Listed | Listed |
| `shanghai` | Listed | Listed |
| `cancun` | Listed | Listed |
| `prague` | Listed | Listed |
| `osaka` | Default | Default |
| `amsterdam` | Experimental | Experimental |

### What "support deprecated" means

In the 0.8.37-develop guide, a deprecated target is still listed by that compiler documentation, but is no longer recommended for new projects. This label does **not** mean the target has already been removed from that compiler.

That differs from the 0.9.0-develop breaking change for the four oldest targets: they are removed from the compiler interfaces and rejected. For older projects, check the exact compiler version before changing or upgrading the toolchain.

## Experimental targets

- `amsterdam` is experimental. Solidity exposes the beacon-chain slot number through `block.slotnum` or `slotnum()` in inline assembly.
- Experimental targets and features are not stable production targets. Their behavior can change between compiler releases.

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
- [Solidity 0.9.0 breaking changes](https://docs.soliditylang.org/en/latest/090-breaking-changes.html)
- [Ethereum fork timeline](https://ethereum.org/ethereum-forks/)
- [EIP-3855: PUSH0 instruction](https://eips.ethereum.org/EIPS/eip-3855)
- [EIP-7939: Count leading zeros (CLZ) opcode](https://eips.ethereum.org/EIPS/eip-7939)
- [EIP-7843: SLOTNUM opcode](https://eips.ethereum.org/EIPS/eip-7843)
