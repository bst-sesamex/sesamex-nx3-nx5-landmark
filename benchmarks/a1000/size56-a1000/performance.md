# landmark · `size56-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `size56`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **0.514 ms** (rounds: 0.515, 0.514, 0.514 ms, 50 inferences per round) |
| Equivalent rate | **1946.13 FPS** |
| Probe latency | 0.526 ms |
| NPU memory | 2.8 MiB (weights 2.8 MiB, internal 0.0 MiB, I/O 0.0 MiB) |
| Stability | 9621 inferences in 5.00 s, 0 failures |
| Model UID | `0x6d0a3bb2` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 56 × 56 × 3 × 1 | UINT8 | WHD |
| out 0 | 136 × 1 × 1 × 1 | UINT8 | DWH |

## Package

Directory `model/a1000/size56-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `landmark.ModelGraph.bin` | 40 | `ecf7a9d46ae202a3c0bf9348d6d9ff06ff2a4f7f856bcb307cdc8760ad85ef0d` |
| `landmark.ModelGraph.bin.txt` | 492 | `abcee167302ef10b552c2a6acd4b7eeba333941cdafae7c505a61c614d972545` |
| `landmark.meta` | 1,547 | `1d094334dd930d92eb61456fea97aa5f4fe6d3adce80ca57d9ae813bcdf83699` |
| `landmark.sdag.bin` | 5,120 | `51c48c7d757ba4fd2fad707d500b36e0343465dda44c7e819c10351ee7d39b61` |
| `weights.bin` | 2,949,632 | `bed65ebb4bb32a59517defff524ab7ade16521b4d7e9393a9af4c74298ae9aa8` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/size56-a1000
```
