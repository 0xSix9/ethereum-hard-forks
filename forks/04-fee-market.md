# Era 4: Fee market (2021–2022)

## Berlin
**2021-04-15 · block 12,244,000**

| EIP | Change |
|-----|--------|
| [2929](https://eips.ethereum.org/EIPS/eip-2929) | **Cold/warm access**: first read costs more (slot 2,100, account 2,600), later reads 100 |
| [2718](https://eips.ethereum.org/EIPS/eip-2718) | Typed transaction envelope |
| [2930](https://eips.ethereum.org/EIPS/eip-2930) | Access list transactions |
| [2565](https://eips.ethereum.org/EIPS/eip-2565) | `modexp` repricing |

**For developers:** the gas cost of a read now depends on what the transaction already touched. Cache storage values in memory.

## London
**2021-08-05 · block 12,965,000**

| EIP | Change |
|-----|--------|
| [1559](https://eips.ethereum.org/EIPS/eip-1559) | Base fee (burned) plus priority fee |
| [3198](https://eips.ethereum.org/EIPS/eip-3198) | `BASEFEE` opcode |
| [3529](https://eips.ethereum.org/EIPS/eip-3529) | Smaller gas refunds, no `SELFDESTRUCT` refund |
| [3541](https://eips.ethereum.org/EIPS/eip-3541) | New code cannot start with byte `0xEF` |
| [3554](https://eips.ethereum.org/EIPS/eip-3554) | Bomb delay |

**For developers:** gas token and refund-farming designs stopped being worthwhile.

## Arrow Glacier and Gray Glacier

| Fork | Date | Block | EIP |
|------|------|-------|-----|
| Arrow Glacier | 2021-12-09 | 13,773,000 | [4345](https://eips.ethereum.org/EIPS/eip-4345) |
| Gray Glacier | 2022-06-30 | 15,050,000 | [5133](https://eips.ethereum.org/EIPS/eip-5133) |

Difficulty bomb delays only. No contract impact.

---
[← Previous](03-metropolis-and-istanbul.md) · [Overview](../README.md) · [Next →](05-proof-of-stake.md)
