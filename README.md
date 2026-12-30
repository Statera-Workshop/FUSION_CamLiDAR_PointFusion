# FUSION_CamLiDAR_PointFusion

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.detection` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI objects, labelled 2D box given |
| Verdict | **pass** - converged, above the median of the frustum points |
| Metric | val objects with centre error < 0.5 m (class mean, given 2D boxes) = **0.8562** (reference: chance / trivial baseline = 0.3888) |
| Training loss, first 10 % → last 10 % | 0.83511 → 0.1987 |
| Compute | 0.03 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

PointFusion (Xu et al. 2018): image features of the crop (ResNet-18) joined to global and point features, every point predicts its offset to the box and a confidence, best point wins; class values [0.778, 0.884, 0.907], reference [0.064, 0.625, 0.477]; median heading error 2.5 deg (modulo 180); 12885 train / 3593 val objects, 12000 steps, batch 64; peak VRAM 1.6 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/frustum4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/frustum4.py --model pointfusion
python - <<'EOF'
import json; print(json.load(open("runs/fru4_pointfusion/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
