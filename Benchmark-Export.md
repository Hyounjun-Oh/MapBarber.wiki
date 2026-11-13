# Benchmark Export

*Export in standard formats…* (labeling panel, **Labels** group) writes the labels and boxes where benchmarks and training code expect them. Pick any mix of formats in the dialog, then a folder.

| Option | Writes |
|---|---|
| Points + labels: SemanticKITTI sequence | `velodyne/*.bin`, `labels/*.label`, `poses.txt`, `calib.txt`, `semantic-kitti.yaml` |
| 3D boxes: KITTI object | `label_2/*.txt` and `calib/*.txt` for every frame, `velodyne/*.bin`, `ImageSets/train.txt` |
| 3D boxes: OpenPCDet custom dataset | `openpcdet/points/*.npy`, `openpcdet/labels/*.txt`, `openpcdet/ImageSets/train.txt` |
| 3D boxes with object numbers: KITTI tracking | `tracking/label_02/0000.txt`, `tracking/calib/0000.txt` (frame sequences only) |
| Also export suggestions not yet accepted (`?`) | off by default — see *What is left out* |

```
export/
├── velodyne/000000.bin …        float32 x y z intensity
├── labels/000000.label …        SemanticKITTI
├── poses.txt  calib.txt  semantic-kitti.yaml
├── label_2/000000.txt …         KITTI object
├── calib/000000.txt …
├── ImageSets/train.txt
├── openpcdet/
│   ├── points/000000.npy …
│   ├── labels/000000.txt …
│   └── ImageSets/train.txt
└── tracking/
    ├── label_02/0000.txt
    └── calib/0000.txt
```

File names are the frame names of the sequence (`000000` for a single cloud).

## SemanticKITTI
- `.label`: one `uint32` per point — lower 16 bits the class number, upper 16 bits the object number.
- `semantic-kitti.yaml`: `labels`, `color_map` (BGR), `content` (share of points per class), `learning_map` / `learning_map_inv` / `learning_ignore`. Raw class numbers stay in the label files; `learning_map` squeezes them into 0..N, with unlabeled points and classes marked *ignore* mapped to 0.
- `poses.txt` holds the frame poses (3 × 4 rows), `calib.txt` the `P0`–`P3` and `Tr` lines.

## KITTI object
One line per box: `type truncated occluded alpha x1 y1 x2 y2 h w l x y z rotation_y`.

| Field | Value |
|---|---|
| `type` | the class name (spaces become `_`) |
| `h w l` | box height, width, length [m] |
| `x y z` | bottom centre of the box in the rectified camera frame |
| `rotation_y` | turn about the camera y axis |
| `truncated occluded alpha x1 y1 x2 y2` | `0 0 -10` and an empty image box: they need a camera image |

A frame without boxes still gets an (empty) `label_2` file, so every frame in `ImageSets/train.txt` has one.

**Calibration.** The camera frame is `R0_rect · Tr_velo_to_cam`. For a KITTI raw drive it comes from `calib_velo_to_cam.txt`, `calib_cam_to_cam.txt` and `calib_imu_to_velo.txt` one folder up; for KITTI odometry from `calib.txt`. Each `calib/*.txt` holds `P0`–`P3`, `R0_rect`, `Tr_velo_to_cam` (and `Tr_imu_to_velo` when known). Without calibration files the usual axis convention is used (camera x = −LiDAR y, y = −z, z = x) with identity projections.

## OpenPCDet custom dataset
- `points/<frame>.npy`: `float32` N × 4, x y z intensity (0 when the scan has no intensity).
- `labels/<frame>.txt`: `x y z dx dy dz heading class` in the LiDAR frame — box centre, size, yaw.
- `ImageSets/train.txt` lists every frame; split train / val yourself. `CLASS_NAMES` in the dataset config must use the same class names.

## KITTI tracking
One file per sequence: `frame track_id type truncated occluded alpha x1 y1 x2 y2 h w l x y z rotation_y`. `frame` counts from 0 in sequence order and `track_id` is the object number, so an object keeps its id through every frame it was labeled in (−1 for boxes without an object number).

## What is left out
Suggestions not yet accepted are not ground truth, so by default:
- pale suggested points are written as unlabeled (class 0, object 0);
- boxes marked `?` (auto labeling score below the accept score) are not written.

Boxes made or corrected by hand and boxes at or above the accept score are always written. The status bar says how many points and boxes were left out. Accept them first (*Accept all suggestions* in Review, or correct the box), or tick the last option to export them anyway.

## Class names for KITTI evaluation
`type` is your class name as it is. The KITTI devkit and the KITTI dataset of OpenPCDet expect `Car`, `Pedestrian`, `Cyclist`; name your classes that way in the class list if you want to use them unchanged.

## Checked
On the KITTI raw drive 2011_09_26_0005 (frame 0 labeled by hand, the rest auto-labeled):
- SemanticKITTI: all 154 frames written; label counts per class read back equal the counts in the app.
- KITTI object: boxes read back through `calib` contain their object's points (median 100 %, lowest 94 %).
- OpenPCDet and KITTI boxes agree within 2 cm; tracking ids equal the object numbers.
- 774 suggested points and 5 `?` boxes were left out by default.

## Not included
nuScenes, Waymo and Argoverse need their own databases (scene / sample tokens, protobuf records) and are not written. The SemanticKITTI and OpenPCDet layouts can be converted with those projects' own tools.
