# landmark · `size56-c1200`

NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `size56`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **0.356 ms** (rounds: 0.362, 0.356, 0.355 ms, 50 inferences per round) |
| Equivalent rate | **2811.52 FPS** |
| Probe latency | 0.367 ms |
| NPU memory | 2.8 MiB (weights 2.8 MiB, internal 0.0 MiB, I/O 0.0 MiB) |
| Stability | 14119 inferences in 5.00 s, 0 failures |
| Model UID | `0xd8cd457d` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 56 × 56 × 3 × 1 | UINT8 | WHD |
| out 0 | 136 × 1 × 1 × 1 | UINT8 | DWH |

## Package

Directory `model/c1200/size56-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `landmark.ModelGraph.bin` | 40 | `ecf7a9d46ae202a3c0bf9348d6d9ff06ff2a4f7f856bcb307cdc8760ad85ef0d` |
| `landmark.ModelGraph.bin.txt` | 492 | `abcee167302ef10b552c2a6acd4b7eeba333941cdafae7c505a61c614d972545` |
| `landmark.meta` | 1,546 | `5a37de09d73d466b164c8e6ba11d229529bcbbd9c47af90e86c65f27cc9748d6` |
| `landmark.sdag.bin` | 5,120 | `4d680a949e3ad13129de72e09c8e462803635df5fec3f6318bddb1f8e493e37e` |
| `weights.bin` | 2,949,632 | `a0aa0d329dfefe6bae836714f6f79b71e97ac9eddd1851ae6b6ecaece8f33bcc` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/size56-c1200
```
