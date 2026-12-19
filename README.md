English | [简体中文](./README_cn.md)

# Face Landmark Detection (68-point)

Supported platforms: **NX-3000-D008-M** and **NX-5000-D016-M**.

Deployment sample of face landmark detection:
model conversion notes, model packages, Python & C++ runtimes, and evaluation references.

## Overview

- **Task**: face landmark detection (68 points)
- **Upstream implementation**: https://github.com/cunjian/pytorch_face_landmark

Training-side code is NOT part of this repository (see `conversion/README.md`).

## NPU inference benchmark

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds.

| Model | Packages | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `size224` | 1 | 0.840 / 1191.10 ([1](benchmarks/a1000/size224-a1000/performance.md)) | 0.562 / 1779.93 ([1](benchmarks/c1200/size224-c1200/performance.md)) |
| `size56` | 1 | 0.514 / 1946.13 ([1](benchmarks/a1000/size56-a1000/performance.md)) | 0.356 / 2811.52 ([1](benchmarks/c1200/size56-c1200/performance.md)) |

Numbered links lead to individual reports. See [test conditions and reproduction commands](./evaluator/README.md).

The following demo measurements are separate references. Accuracy results are from earlier evaluations. This benchmark measured performance only.

## Supported models

| Model | Input | Task |
| --- | --- | --- |
| `size56` | 56x56 | face landmark (68 pts) |
| `size224` | 224x224 | face landmark (68 pts) |

## Layout

```text
.
├── conversion/                   # conversion notes (reference type)
├── evaluator/                    # accuracy / performance reference
├── model/                        # model packages & file list
├── runtime/python/               # PyBSNN Python runtime
├── runtime/cpp/                  # C++ runtime (source + build.sh)
└── test_data/                    # input crops + on-device output
```

## Quick start

Copy the repository to the target board with its directory structure and executable permissions intact. Use `a1000` for NX-3000-D008-M and `c1200` for NX-5000-D016-M. The board needs libbsnnrt 0.13.0. The Python examples also require PyBSNN for the installed image, NumPy and OpenCV. Run each example separately from the repository root on the board.

### Python

```bash
(cd runtime/python && python3 pybsnn_demo.py)
```

### C++

Skip compilation when using the supplied binaries. The launcher selects the package for the detected board.

```bash
(cd runtime/cpp && bash run_demo.sh)
```

To rebuild on the board, install CMake, g++, OpenCV and the BSNN development files. Run from the repository root.

```bash
(cd runtime/cpp && bash build.sh)
```

See [evaluator/README.md](./evaluator/README.md) for benchmark & accuracy notes.
