# clone-lin-uniswap-v4-slippage

Experimental **LIN** clone of Uniswap v4-periphery `SlippageCheck` leftover
(uint64-scale min-out / max-in capital gate).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-periphery](https://github.com/Uniswap/v4-periphery) `b7cab4b22d5df30ba2ab947aa1fcc9e878ad0fef`
  - `src/libraries/SlippageCheck.sol` sha256 `2f106f2f4773b8d7ef8c2364a95074ceb07ec2c80d38a7751e80fdfc9996ec02` blob `e4c7e960e1c8469a13cee86ab5333bf51858e7c1` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_slippage.lin`](src/lin_uniswap_v4_slippage.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_slippage_c11.c`](test/oracles/uniswap_v4_slippage_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_slippage_kernel.c`](test/oracles/uniswap_v4_slippage_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_slippage/` and `make uniswap-v4-slippage-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint128/int128/int256/SafeCast. Not a production Uniswap v4 PositionManager.

Named goldens (uint64-scale leftover of min-out/max-in):

| id | inputs | result |
|---|---|---|
| min_out(1000,500,1000,500) | leftover of exact min | **1** |
| min_out(1000,500,999,500) | leftover of extra | **1** |
| min_out(1000,500,1001,500) | leftover of MinimumAmountInsufficient | **0** |
| min_out(-1,500,0,0) | leftover of SafeCast negative | **0** |
| max_in(-1000,-400,1000,400) | leftover of exact max | **1** |
| max_in(-1000,-400,999,400) | leftover of MaximumAmountExceeded | **0** |
| max_in(100,-400,0,400) | leftover of hook credit skip | **1** |
| I64MIN paid | leftover of uint256(-amount) | **ok=0** |

Amounts and mins/maxes are function arguments (Solidity uses packed BalanceDelta + SafeCast).
Distinct from BalanceDelta leftover pack/add/sub and BipsLibrary leftover.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-slippage-proof
```

## Not claimed

uint128 / int128 / int256 / uint256 / SafeCast / BalanceDelta packing / Yul wrapping.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
BalanceDelta leftover (cloned separately).
