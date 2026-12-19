[English](./README.md) | 简体中文

# Face Landmark Detection 模型文件

本版 [统一测速结果](../README_cn.md) 与 [分包计时方法](../evaluator/README_cn.md) 使用同一测试流程。以下运行示例和历史测量仅作单独参考。精度数据沿用此前的评测结果，本轮仅测试性能。

NX-5000-D016-M 与 NX-3000-D008-M 量化模型包分别位于 `model/c1200/<variant>-c1200/` 与 `model/a1000/<variant>-a1000/`，随仓库分发。

## 默认模型

- `size56`（`c1200`）

## 支持模型

| 模型 | 芯片型号 | 文件构成 |
|---|---|---|
| `size56` | `c1200` | `landmark.meta`、`landmark.ModelGraph.bin`、`landmark.ModelGraph.bin.txt`、`landmark.sdag.bin`、`weights.bin` |
| `size224` | `c1200` | `landmark.meta`、`landmark.ModelGraph.bin`、`landmark.ModelGraph.bin.txt`、`landmark.sdag.bin`、`weights.bin` |
| `size56` | `a1000` | `landmark.meta`、`landmark.ModelGraph.bin`、`landmark.ModelGraph.bin.txt`、`landmark.sdag.bin`、`weights.bin` |
| `size224` | `a1000` | `landmark.meta`、`landmark.ModelGraph.bin`、`landmark.ModelGraph.bin.txt`、`landmark.sdag.bin`、`weights.bin` |

目录结构：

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

## 许可说明

模型包由 BSTNNX 8.3.1 量化工具链产出，随本仓库许可分发；训练侧代码不随本仓库发布（见 `../conversion/`）。
