English | [简体中文](./README_cn.md)

# Face Landmark Detection Model Files

See [current performance](../README.md) and [the per-package protocol](../evaluator/README.md). The following demo measurements are separate references. Accuracy results are from earlier evaluations. This benchmark measured performance only.

The quantized model packages for NX-5000-D016-M and NX-3000-D008-M are committed to this repository under `model/c1200/<variant>-c1200/` and `model/a1000/<variant>-a1000/`.

## Default model

- `size56` (`c1200`)

## Supported models

| Model | Platform | Files |
|---|---|---|
| `size56` | `c1200` | `landmark.meta`, `landmark.ModelGraph.bin`, `landmark.ModelGraph.bin.txt`, `landmark.sdag.bin`, `weights.bin` |
| `size224` | `c1200` | `landmark.meta`, `landmark.ModelGraph.bin`, `landmark.ModelGraph.bin.txt`, `landmark.sdag.bin`, `weights.bin` |
| `size56` | `a1000` | `landmark.meta`, `landmark.ModelGraph.bin`, `landmark.ModelGraph.bin.txt`, `landmark.sdag.bin`, `weights.bin` |
| `size224` | `a1000` | `landmark.meta`, `landmark.ModelGraph.bin`, `landmark.ModelGraph.bin.txt`, `landmark.sdag.bin`, `weights.bin` |

Layout:

```text
model/
├── c1200/
│   ├── size56-c1200/
│   │   ├── landmark.meta
│   │   ├── landmark.ModelGraph.bin
│   │   ├── landmark.ModelGraph.bin.txt
│   │   ├── landmark.sdag.bin
│   │   └── weights.bin
│   └── size224-c1200/
│       └── ...
└── a1000/
    ├── size56-a1000/
    └── size224-a1000/
```

## Licensing

Model packages are produced by the BST quantization toolchain (BSTNNX 8.3.1) and are distributed under this repository's license; training-side code is not part of this repository (see `../conversion/`).
