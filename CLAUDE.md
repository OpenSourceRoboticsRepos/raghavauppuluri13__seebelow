# CLAUDE.md

SeeBelow (IROS 2024, arXiv 2408.13699): a Franka arm with a 3-axis force sensor presses on a
tissue phantom, chooses the next point with Bayesian optimisation (BO) or at random, follows the
contour of a hidden tumour, and reconstructs its surface. Python 3.9, no ROS, no networks.

## What needs hardware

`scripts/exploration_policy_curved_with_force.py` (experiment), `scripts/generate_ground_truth.py`
(camera scan of the open phantom), `scripts/camera_calibration.py` and most of `scripts/test/`
need the robot (deoxys), the RealSense camera or the force sensor. No recorded trial or
ground-truth scan is published (`data/`, `meshes/` are in `.gitignore`).

## What runs without it

- `seebelow/algorithms/`: `grid.py` (grid on the surface), `search.py` (`RandomSearch`,
  `ActiveSearchWithRandomInit`), `bayesian_optimization.py` (expected improvement), `gp.py`.
  `active_area_search.py` is unfinished (`ActiveSearch` raises `NotImplementedError` for it);
  `lse.py` is a copy of `bayesian_optimization.py`; `gmm.py`, `voxel.py` are stubs.
- `scripts/eval_dataset.py`: F-score (r = 3 mm) of the reconstructions, given trial folders in
  `data/` (`timeseries.npy`, `reconstruction.ply/.txt`, `roi.ply`, `grid.ply`, `config.yml`) and
  the scan `constants.GT_PATH`. It opens blocking 3D windows. Always pass both
  `--use_cached_bbox True` and `--use_cached_bbox_gt True`, or it asks for clicks.
- `seebelow/utils/constants.py`: all parameters (`PALP_CONST`), regions, paths.

## Docker (replication, CPU only)

```
docker build -t seebelow-demo .
docker run --rm seebelow-demo                                   # about 40 minutes
docker run --rm seebelow-demo python docker/demo/run_demo.py --controls   # about 2 minutes
docker run --rm -e SEEBELOW_SEEDS=5 seebelow-demo   # shorter; with fewer than 5 the test cannot pass
```

- `docker/demo/phantom.py`: simulated phantom, probe and camera. **Our stand-in**, not the
  authors' data; stiffness, noise and the sliding law are our choices.
- `docker/demo/experiment.py`: runs the authors' grid, searches and evaluation script on it.
- `docker/demo/run_demo.py`: launcher; ties the process to 1 core (`SEEBELOW_CPUS`), because
  Open3D's Poisson solver hangs under `docker run --cpus`.
- `docker/demo/check_release.py`: regions in `constants.py` and `--use_glob` of the evaluation.
- The tumour models come from commit `c99547b` of this repository (`rpal/meshes`).
- `SEEBELOW_OUT=<dir>` keeps the trials, the meshes and `scores.csv`.
