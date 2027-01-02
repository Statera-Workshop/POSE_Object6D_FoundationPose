# POSE_Object6D_FoundationPose

**PAI-SG Phase 11 `FoundationPose` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| FoundationPose | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 1.000 | 5 / 5 |

## Method

64 start rotations are refined three times by a render-and-compare network (RGB + points relative to the current pose, separate transformer heads for rotation and translation); a ranking network with attention over all hypotheses picks the best one. Reference: the best constant pose; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Wen et al., FoundationPose: Unified 6D pose estimation and tracking of novel objects, CVPR 2024

## Results

Data: random synthetic objects (six textured ellipsoids, diameter 1), a NEW object for every image, any rotation; the test objects are never seen in training; RGB-D crops of 64x64 with the object mask given, object model known; 512 fixed test images.

Value: share of images with ADD below 10 % of the object diameter.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `p6_foundationpose` | 1.000 | 0.002 | 0.202 | 0.139 -> 0.022 | pass |
| 778 | `p6_foundationpose_s778` | 1.000 | 0.000 | 0.200 | 0.143 -> 0.025 | pass |
| 779 | `p6_foundationpose_s779` | 1.000 | 0.002 | 0.202 | 0.145 -> 0.025 | pass |
| 780 | `p6_foundationpose_s780` | 1.000 | 0.002 | 0.202 | 0.145 -> 0.022 | pass |
| 781 | `p6_foundationpose_s781` | 1.000 | 0.002 | 0.202 | 0.146 -> 0.022 | pass |

All 5 finished seeds: mean 1.000, range 1.000 - 1.000 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 4782439 |
| bs | 48 |
| test_images | 512 |
| steps | 40000 |
| simple_reference | 0.002 |
| median_add | 0.0055 |
| median_rotation_error_deg | 0.8673 |
| train_min | 39.6 |
| peak_vram_gb | 0.99 |

</details>

Synthetic data only: this says nothing about accuracy on BOP or real images. Light version: the object model is an exact analytic shape, not a CAD file or a neural field; the model-free setup, tracking and the large synthetic training set are left out.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `p6_foundationpose_model.pth` (19.2 MB), SHA-256 `56821f02aafed385bbd8ed6dc94d13465bd3736fa50b867ef9108c6127d6b2b5`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_obj6d.py --model foundationpose --name p6_foundationpose
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
