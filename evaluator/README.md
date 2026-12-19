English | [简体中文](./README_cn.md)

# Face Landmark Detection Evaluation

Performance & accuracy reference for face landmark detection on NX-5000-D016-M / NX-3000-D008-M.

## 1. Prerequisites

Use libbsnnrt 0.13.0 on NX-3000-D008-M or NX-5000-D016-M. The Python example requires Python 3, PyBSNN, NumPy and OpenCV.

## 2. Dataset

Obtain 300W from the dataset publisher. Keep the original layout (`300W/Test/`). Full datasets and batch accuracy pipelines are not included.

## 3. Board example

Run from the repository root. The example uses `crop_bgr_56.png` under `test_data/` and produces 68 facial landmarks. This command checks the example only.

```bash
(cd runtime/python && python3 pybsnn_demo.py)
```

## 4. NPU inference benchmark

2026-12-18 · libbsnnrt 0.13.0 · firmware master-v8.0.0 · automatic engine selection.

| Board | System | Kernel | bstnpu driver |
|---|---|---|---|
| NX-3000-D008-M | 2.1.0_20261117-001338_371859 | 5.10.59+2.0.0-rt52 | 0.1.5 |
| NX-5000-D016-M | V2.1.1_20261210-224245_391612 | 6.1.64-rt17 | 0.2.3 |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds.

An independent two-call probe sets N to 50 below 15 ms, 20 from 15 to under 80 ms, 8 from 80 to under 300 ms, or 3 at 300 ms and above. Single-package rates use unrounded latency. Split estimates add the reported millisecond values. A separate stability test runs for at least five seconds and counts calls by completion status. Numbered links lead to the reports. Timing does not verify accuracy.

| Model | Packages | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `size224` | 1 | 0.840 / 1191.10 ([1](../benchmarks/a1000/size224-a1000/performance.md)) | 0.562 / 1779.93 ([1](../benchmarks/c1200/size224-c1200/performance.md)) |
| `size56` | 1 | 0.514 / 1946.13 ([1](../benchmarks/a1000/size56-a1000/performance.md)) | 0.356 / 2811.52 ([1](../benchmarks/c1200/size56-c1200/performance.md)) |

### Reproduce on the board

Install g++ with C++17 support and the libbsnnrt and libbsrpc development files on the board. Start Bash at the repository root and select the target platform.

```bash
CHIP=c1200  # NX-5000-D016-M: c1200, NX-3000-D008-M: a1000
sh tools/bench/build.sh
for pkg in model/"$CHIP"/*/; do
    [ -f "$pkg/weights.bin" ] || continue
    printf "%s\n" "$pkg"
    sh tools/benchmark.sh "$pkg" || break
done
```

## 5. Accuracy Benchmark

Evaluated on the **300W Test** set (`N = 600` images, 68-point inter-ocular normalized mean error NME, square crop `1.15x` around landmarks resized to `56x56` / `224x224`, calibrated on 100 images from `300W/Train` with `accuracy_level = 1`):

| Model | Float ONNX NME | Quant ONNX (NX-3000-D008-M) NME | ΔNME | Float / Quant FR@8% | Float / Quant FR@10% | Cosine Similarity |
|---|---:|---:|---:|---:|---:|---:|
| `size56` | 6.44% | 6.66% | +0.21% | 15.83% / 18.67% | 7.00% / 7.50% | 0.99993 |
| `size224` | 5.70% | 6.49% | +0.80% | 10.33% / 16.17% | 4.17% / 7.67% | 0.99971 |

## 6. Performance notes

Use the standalone package benchmark on this page for comparable results. The task demos, pipelined throughput and earlier measurements use separate protocols.

## 7. Accuracy notes

- Metric: NME (inter-ocular normalized mean error) over 68 points, plus failure rate at 8% and 10% NME (`FR@8%`, `FR@10%`)
- Fixed-shape quantized models differ from official dynamic-shape numbers by
  design; compare float vs quantized under the same protocol
- Calibration data: 100 representative face crops from `300W/Train` (strictly isolated from `300W/Test`)

## 8. Previous validation results

2/2 variants verified on both NX-5000-D016-M and NX-3000-D008-M boards (68 keypoints output, `UINT8`; NX-5000-D016-M `dequant_scale = 0.00390625`: `size56` `[0.121, 0.898]`, `size224` `[0.121, 0.910]`; NX-3000-D008-M `dequant_scale = 0.0078125`: `size56` `[0.125, 0.891]`, `size224` `[0.117, 0.875]`; C++ and PyBSNN produced identical outputs on both platforms).
