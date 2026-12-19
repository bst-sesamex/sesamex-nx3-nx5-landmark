[English](./README.md) | 简体中文

# 人脸关键点检测（68 点）模型说明

适用平台为 **NX-3000-D008-M** 和 **NX-5000-D016-M**。

本目录给出人脸关键点检测示例的部署说明，包括模型转换、
模型包使用、运行时推理与评测说明。

## 算法概述

- **任务**：人脸关键点检测（68 点）
- **上游实现**：https://github.com/cunjian/pytorch_face_landmark

训练侧代码不随本仓库发布（许可与来源说明见 `conversion/README_cn.md`）。

## NPU 推理基准

每个模型包使用随机输入，batch 为 1。首次预热后，在板端用单调时钟仅测量 `bsnn_run` 和 `bsnn_wait`，不计输入复制、显式内存同步及 CPU 前后处理。每轮执行 N 次并计算平均时延，取 3 轮平均时延的中位数。折算 FPS 为 1000 除以时延（毫秒）。

| 模型 | 包数 | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `size224` | 1 | 0.840 / 1191.10 ([1](benchmarks/a1000/size224-a1000/performance.md)) | 0.562 / 1779.93 ([1](benchmarks/c1200/size224-c1200/performance.md)) |
| `size56` | 1 | 0.514 / 1946.13 ([1](benchmarks/a1000/size56-a1000/performance.md)) | 0.356 / 2811.52 ([1](benchmarks/c1200/size56-c1200/performance.md)) |

数字链接为逐包报告。详见 [测试环境和复测命令](./evaluator/README_cn.md)。

以下运行示例和历史测量仅作单独参考。精度数据沿用此前的评测结果，本轮仅测试性能。

## 支持的模型

| 模型 | 输入尺寸 | 任务 |
| --- | --- | --- |
| `size56` | 56x56 | 人脸关键点（68 点） |
| `size224` | 224x224 | 人脸关键点（68 点） |

## 目录结构

```text
.
├── conversion/                   # 模型转换说明（引用型）
├── evaluator/                    # 精度/性能评测说明
├── model/                        # NX-3000-D008-M 和 NX-5000-D016-M 预编译模型包及说明
├── runtime/python/               # PyBSNN Python 推理
├── runtime/cpp/                  # C++ 推理（源码 + build.sh）
└── test_data/                    # 测试图与板端输出结果图
```

## 快速开始

将完整仓库复制到目标板并保留目录结构和执行权限。NX-3000-D008-M 使用 `a1000`，NX-5000-D016-M 使用 `c1200`。板端需安装 libbsnnrt 0.13.0。Python 示例还需要与系统镜像匹配的 PyBSNN、NumPy 和 OpenCV。以下命令在板端仓库根目录分别执行，任选所需示例。

### Python

```bash
(cd runtime/python && python3 pybsnn_demo.py)
```

### C++

使用随附的预编译程序即可跳过编译。启动脚本根据板卡选择模型。

```bash
(cd runtime/cpp && bash run_demo.sh)
```

如需在板端重新编译，先安装 CMake、g++、OpenCV 和 BSNN 开发文件，再从仓库根目录执行以下命令。

```bash
(cd runtime/cpp && bash build.sh)
```

测试图与结果对照见 [test_data/](./test_data/)。

## 评测说明

性能与精度口径见 [evaluator/README_cn.md](./evaluator/README_cn.md)。
