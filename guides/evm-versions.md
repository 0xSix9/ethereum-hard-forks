# EVM versions

The compiler's `evmVersion` setting decides which opcodes your bytecode may use.

| `evmVersion` | Notable additions |
|--------------|-------------------|
| `byzantium` | `REVERT`, `STATICCALL`, return data |
| `constantinople` / `petersburg` | `CREATE2`, shifts, `EXTCODEHASH` |
| `istanbul` | `CHAINID`, `SELFBALANCE` |
| `berlin` | Cold/warm gas costs |
| `london` | `BASEFEE` |
| `paris` | `PREVRANDAO` |
| `shanghai` | `PUSH0` |
| `cancun` | `TLOAD`, `TSTORE`, `MCOPY`, `BLOBHASH`, `BLOBBASEFEE` |
| `prague` | BLS precompiles, EIP-7702 |
| `osaka` | `CLZ` |

## Set it explicitly

Foundry (`foundry.toml`):

```toml
[profile.default]
evm_version = "cancun"
```

Hardhat (`hardhat.config.js`):

```js
module.exports = {
  solidity: { version: "0.8.30", settings: { evmVersion: "cancun" } },
};
```

## Tips
- The compiler default changes between releases, so pin both compiler and EVM version.
- Before deploying to an L2 or another EVM chain, check which version it supports.

## Source
- [Solidity docs: targeting EVM versions](https://docs.soliditylang.org/en/latest/using-the-compiler.html)
