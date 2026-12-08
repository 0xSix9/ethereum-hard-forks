# EVM target versions

The Solidity compiler's `evmVersion` setting selects the EVM rules and features to target when generating bytecode. It affects type checking and code generation.

It is **not** the Solidity compiler version and it does not upgrade the destination network. The compiler version is selected separately (for example, `solc 0.8.30`); the EVM target controls which EVM-era features the compiler may use.

## Compiler target status depends on the compiler release

This status comparison was checked on 2026-12-08 against two versioned documentation sets:

- The Solidity **0.8.37-develop** compiler guide marks the older targets through `berlin` as **support deprecated**.
- The current `latest` compiler guide identifies itself as **0.9.0-develop**. In that guide, `homestead`, `tangerineWhistle`, `spuriousDragon` and `byzantium` are **support dropped**; `constantinople` through `berlin` remain listed but are **support deprecated**.

These are development documentation branches, not a promise that every released compiler has the same behavior. Always check the documentation for the exact `solc` version pinned by your project.

| `evmVersion` | Solidity 0.8.37-develop docs | Solidity 0.9.0-develop docs |
|---|---|---|
| `homestead` | Support deprecated | Support dropped; compiler rejects it |
| `tangerineWhistle` | Support deprecated | Support dropped; compiler rejects it |
| `spuriousDragon` | Support deprecated | Support dropped; compiler rejects it |
| `byzantium` | Support deprecated | Support dropped; compiler rejects it |
| `constantinople` | Support deprecated | Support deprecated |
| `petersburg` | Support deprecated | Support deprecated |
| `istanbul` | Support deprecated | Support deprecated |
| `berlin` | Support deprecated | Support deprecated |
| `london` | Listed as a target | Listed as a target |
| `paris` | Listed as a target | Listed as a target |
| `shanghai` | Listed as a target | Listed as a target |
| `cancun` | Listed as a target | Listed as a target |
| `prague` | Listed as a target | Listed as a target |
| `osaka` | Default | Default |
| `amsterdam` | Experimental | Experimental |

### What "support dropped" means

For Solidity 0.9.0-develop, the four oldest targets are no longer accepted by the compiler's command-line or JSON interfaces. This differs from a deprecated target, which remains listed by that compiler documentation but is no longer recommended for new projects.

### Experimental targets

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

- [Solidity 0.8.37-develop: Setting the EVM Version to Target](https://docs.soliditylang.org/en/v0.8.37/using-the-compiler.html#setting-the-evm-version-to-target)
- [Solidity latest (0.9.0-develop): Setting the EVM Version to Target](https://docs.soliditylang.org/en/latest/using-the-compiler.html#setting-the-evm-version-to-target)
- [Solidity 0.9.0 Breaking Changes](https://docs.soliditylang.org/en/latest/090-breaking-changes.html)
- [Ethereum fork timeline](https://ethereum.org/ethereum-forks/)
- [EIP-3855: PUSH0 instruction](https://eips.ethereum.org/EIPS/eip-3855)
- [EIP-7939: Count leading zeros (CLZ) opcode](https://eips.ethereum.org/EIPS/eip-7939)
- [EIP-7843: SLOTNUM opcode](https://eips.ethereum.org/EIPS/eip-7843)
