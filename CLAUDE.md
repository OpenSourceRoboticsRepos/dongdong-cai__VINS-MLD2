# CLAUDE.md

Guidance for working in this repository.

## What it is

VINS-MLD2 (IROS 2025, doi 10.1109/IROS60139.2025.11246936): monocular visual-inertial SLAM. The C++ optical-flow
front end of VINS-Mono is replaced by a Python ROS node that runs the MLD2 network (key points + 128-D descriptors)
and fuses descriptor matches with Lucas-Kanade tracks. ROS 1; the estimator and the pose graph are VINS-Mono's.

## Layout

- `MLD2/feature_tracker.py`: ROS node; uses every second image (20 Hz -> 10 Hz), publishes `/feature_tracker/feature`.
- `MLD2/visualTracker.py`: `readImg` (matching fusion on every frame) and `readImgAdaptive` (`adaptive_call: true`:
  network only for wide baselines, plain LK otherwise).
- `MLD2/nets/mld2.py`, `MLD2/utils/tools.py`: network, non-maximum suppression, mutual matching.
  `MLD2/weights/mld2_v1.pt`: released weights. `MLD2/config/*.yaml`: EuRoC, TUM VI, VIODE, D435i.
- `VINS-Mono/`: `camera_model`, `vins_estimator`, `pose_graph`, `ar_demo`, `benchmark_publisher` (EuRoC ground truth
  in `config/<sequence>/data.csv`). The original `feature_tracker` package is not included.

## Build and run (upstream)

`catkin build`, then `roslaunch vins_estimator euroc.launch`, `python feature_tracker.py --mld2 ./config/EuRoc.yaml`
from `MLD2/` (relative weight path), and `rosbag play MH_01_easy.bag`. Results are written to `output_path` of
`VINS-Mono/config/euroc/euroc_config.yaml` (an author's home path: change it). `numpy < 1.24` is needed (`np.float`).
`show_img: true` in `EuRoc.yaml` needs a display.

## Docker (replication)

- `docker/Dockerfile.demo`: Noetic, PyTorch 2.0.1 cu118, OpenCV Python 4.9; usage in its header.
- `docker/fetch_data.py`: complete EuRoC bags and HPatches by HTTP ranges.
- `docker/demo/match_check.py`, `docker/suggested_fix.patch`: test of the match check in `visualTracker.py` (signed mean of x and y); no clear effect on V1_03. The patch is not applied.
- `docker/demo/run_demo.sh`: everything; `run_euroc.sh` one bag, `eval_ate.py` ATE and dropped-image check,
  `hpatches_eval.py` the HPatches table of the readme.
- `TRACKERS=vins` runs the original VINS-Mono tracker (fetched at a fixed commit) as the baseline.
