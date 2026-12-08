# Glossary

Short definitions of words used across this repository.

| Term | Meaning |
|---|---|
| **Address** | The identifier of a wallet or contract, such as `0xabc...`. |
| **Block** | A batch of transactions added to the chain. |
| **Bytecode** | The compiled form of a contract that the EVM runs. |
| **Calldata** | The input data sent with a call. |
| **Chain ID** | A number identifying a network, so signatures can be tied to it. |
| **Client** | The software a node runs. |
| **Consensus** | How nodes agree on which blocks are valid. |
| **Contract** | A program stored on the blockchain. |
| **EIP** | Ethereum Improvement Proposal: a written proposal for a change or standard. |
| **EOA** | Externally owned account: a wallet controlled by a private key. |
| **EVM** | Ethereum Virtual Machine: the engine that runs contracts. |
| **Gas** | A unit for measuring EVM execution and resource use; it is not ETH. Transaction fees are paid in ETH and depend on gas used and the effective gas price. Blob transactions also pay a separate blob-gas fee. |
| **Mainnet / testnet** | The real network / a practice network with no real value. |
| **Nonce** | A context-specific counter. An EOA transaction nonce orders a sender's transactions and prevents the same transaction from being accepted twice by that account on the same chain. Chain ID binds replay-protected transactions to a network. An app may use a separate nonce to prevent a signed message from being reused. |
| **Opcode** | A single instruction of the EVM, such as `SLOAD`. |
| **Precompile** | A built-in function available at a fixed address. |
| **Proxy** | A contract that keeps the data and borrows code from another contract. |
| **Reentrancy** | Calling back into a contract before it has finished updating. |
| **Storage** | A contract's permanent data. Writing it is expensive. |
| **Transaction** | A signed request that changes the blockchain. |
| **Validator** | A participant who locks ETH and helps agree on blocks. |

---
[Overview](../README.md)
