# UNSUP_Density_RealNVP

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `content_generation.image_generation` |
| Learning paradigm (method) | unsupervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 (16 px / 64 px) |
| Verdict | **pass** - converged, below the independent-pixel reference |
| Metric | test NLL (nats / dim, 16 x 16 dequantised) = **-1.838** (reference: chance / trivial baseline = 0.0891) |
| Training loss, first 10 % → last 10 % | -0.93699 → -1.9073 |
| Compute | 0.004 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

RealNVP (Dinh et al. 2017) on flattened pixels: 6 affine coupling layers (alternating checkerboard masks, MLP 512 x 2, tanh-bounded scales), standard Gaussian prior; inputs standardised with the train mean / std (the Jacobian is added back); 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/unsup_b.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/unsup_b.py --model realnvp
python - <<'EOF'
import json; print(json.load(open("runs/unsb_realnvp/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
