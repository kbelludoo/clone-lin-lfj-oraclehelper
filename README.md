# clone-lin-lfj-oraclehelper

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `OracleHelper`
(uint64-scale leftover of circular 1-based sample wrap, checked add-mod,
`getActiveSampleAndSize`, `MAX_SAMPLE_LIFETIME=120` roll, `LookUpTimestampTooOld`,
surrounding interpolation weights, and `increaseLength`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_oraclehelper/`, `make lfj-oraclehelper-proof`).

## What this is

Original LIN (`src/lin_lfj_oraclehelper.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Ids, timestamps and ring length are function arguments.

## What this is not

- Not mainnet bytes32 / uint256 / uint64 / uint40 / uint16 / uint24 / unchecked / Yul addmod / `block.timestamp` parity
- Host packed-word encoding, wrapping add-mod and `block.timestamp` are **not executed**
- SampleMath leftover, PairParameterHelper leftover, FeeHelper leftover, BinHelper leftover, TreeMath leftover, Encoded leftover and PackedUint128Math leftover are cloned separately
- uint16 ids, ring length > 8, uint8 lifetime overflow, WAD-scale length and negatives fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `slot(1) = 0`; `next_id(4, 4) = 1` wrap; `next_id(1, 4) = 2`
- `addmod(1, 0, 4) = 1`; `addmod(1, 3, 4) = 0`; `mid(0, 3) = 1`
- `active_size(3, 3, 8) = 3`; `(3, 8, 4) = 4`; `(5, 8, 4) = 5`
- `last_update(1000, 30) = 1030`; age 120 keeps, age 121 rolls
- too-old `100 > 99`; fresh at `last == lookup`; weights 50/50 of a 100s window
- grow `4 -> 8` ok, same length fail-closes; fill id 5 over last 4 writes 5
- roll `update_id(..., 4, 4) = 1`; reconstruction identity holds
- uint16 / ring>8 / lifetime 256 / WAD length / negatives fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/OracleHelper.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `2eec046a39f55eca8bc5d3f5fbe70eb774564ded` SHA-256 `edb9aaf8ff2095855d3bac76aab2c1a8c576baa7b40e5b9f1feaee775a6a5700`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
