English | [简体中文](./README_cn.md)

# Face Landmark Detection Model Conversion

Three steps: export ONNX -> generate calibration data -> quantized compile with
bstnnx_run. Training-side code is not part of this repository.

## Published models

| Model | Input | Format |
|---|---|---|
| `size56` | 1x3x56x56 RGB888P (published package) | `.bin` model package |
| `size224` | 1x3x224x224 RGB888P (published package) | `.bin` model package |

## Step 1: Export ONNX

Upstream implementation: [pytorch_face_landmark](https://github.com/cunjian/pytorch_face_landmark)
(68-point models; the deployed variants use coordinate-regression heads).

Check the exported ONNX shape and dtype. The archived compiler config reads BGR calibration images and converts them to RGB using its mean/scale.

Check `model_path` in the target YAML against the files under [assets/](./assets/). See the [conversion file checksums](./ASSETS.md).

## Step 2: Calibration data

Place representative calibration images in the folder named in the YAML. `Quant.inputs` defines the image color conversion, mean and scale used at calibration time.

## Step 3: Quantized compile (bstnnx_run)

The [BSTNNX 8.3.1 example](./configs/c1200/landmark_size56_c1200_56x56_rgb.yaml) reads the included ONNX from `assets/size56/`. Put representative images in `calibration_images/size56/` (create the folder) and run from the repository root:

```bash
cd conversion
bstnnx_run --config configs/c1200/landmark_size56_c1200_56x56_rgb.yaml
```

## Variant examples

- `size56` (NX-5000-D016-M): [configs/c1200/landmark_size56_c1200_56x56_rgb.yaml](./configs/c1200/landmark_size56_c1200_56x56_rgb.yaml)
- `size224` (NX-5000-D016-M): [configs/c1200/landmark_size224_c1200_224x224_rgb.yaml](./configs/c1200/landmark_size224_c1200_224x224_rgb.yaml)
- `size56` (NX-3000-D008-M): [configs/a1000/landmark_size56_a1000_56x56_rgb.yaml](./configs/a1000/landmark_size56_a1000_56x56_rgb.yaml)
- `size224` (NX-3000-D008-M): [configs/a1000/landmark_size224_a1000_224x224_rgb.yaml](./configs/a1000/landmark_size224_a1000_224x224_rgb.yaml)

## Output protocol

Normalized coordinates for 68 facial landmarks flattened as a 136-element vector `[x0, y0, x1, y1, ...]` in `[0, 1]` (`UINT8`, `dequant_scale = 0.00390625` on NX-5000-D016-M / `0.0078125` on NX-3000-D008-M).
See `runtime/cpp` (`landmark_postprocess`) and `runtime/python/pybsnn_demo.py` (`postprocess`) for the authoritative parsing.
