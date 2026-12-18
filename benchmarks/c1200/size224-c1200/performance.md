# landmark · `size224-c1200`

NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `size224`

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
| Latency (median) | **0.562 ms** (rounds: 0.566, 0.562, 0.561 ms, 50 inferences per round) |
| Equivalent rate | **1779.93 FPS** |
| Probe latency | 0.586 ms |
| NPU memory | 4.0 MiB (weights 3.8 MiB, internal 0.0 MiB, I/O 0.2 MiB) |
| Stability | 8468 inferences in 5.00 s, 0 failures |
| Model UID | `0x8bbd6141` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 224 × 224 × 3 × 1 | UINT8 | WHD |
| out 0 | 136 × 1 × 1 × 1 | UINT8 | DWH |

## Package

Directory `model/c1200/size224-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `landmark.ModelGraph.bin` | 40 | `ecf7a9d46ae202a3c0bf9348d6d9ff06ff2a4f7f856bcb307cdc8760ad85ef0d` |
| `landmark.ModelGraph.bin.txt` | 492 | `abcee167302ef10b552c2a6acd4b7eeba333941cdafae7c505a61c614d972545` |
| `landmark.meta` | 1,551 | `1df6d4dcb9f0c580ff001af0de5c469326755e76536e9d760ca3807036b321b3` |
| `landmark.sdag.bin` | 5,120 | `49a766cc59c5d18bebdc1467cac5a9763a310454f3a7a1f323679070800e80cd` |
| `weights.bin` | 3,964,352 | `b6a575b6dab5171a84951b7c0ee98329a13e9bbfc06b11e8eb4d20f782e6b6c0` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/size224-c1200
```
