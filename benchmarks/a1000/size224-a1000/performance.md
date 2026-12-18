# landmark · `size224-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `size224`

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
| Latency (median) | **0.840 ms** (rounds: 0.840, 0.839, 0.842 ms, 50 inferences per round) |
| Equivalent rate | **1191.10 FPS** |
| Probe latency | 0.866 ms |
| NPU memory | 4.0 MiB (weights 3.8 MiB, internal 0.0 MiB, I/O 0.2 MiB) |
| Stability | 5637 inferences in 5.00 s, 0 failures |
| Model UID | `0xa13d3b96` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 224 × 224 × 3 × 1 | UINT8 | WHD |
| out 0 | 136 × 1 × 1 × 1 | UINT8 | DWH |

## Package

Directory `model/a1000/size224-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `landmark.ModelGraph.bin` | 40 | `ecf7a9d46ae202a3c0bf9348d6d9ff06ff2a4f7f856bcb307cdc8760ad85ef0d` |
| `landmark.ModelGraph.bin.txt` | 492 | `abcee167302ef10b552c2a6acd4b7eeba333941cdafae7c505a61c614d972545` |
| `landmark.meta` | 1,552 | `a21f925a4b36d117bfd63d2e7af03f86b58888ee745ce7d555a63651acf7a6b6` |
| `landmark.sdag.bin` | 5,120 | `bd15cc524826fb8497b39e43473eab9501fbcd5351a7556ab1a2f26f0c262fb0` |
| `weights.bin` | 3,964,352 | `6261e9f33fe28b54bc9ad8270caec96bc06bd68dba51bcbfdea5b15943e58ffb` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/size224-a1000
```
