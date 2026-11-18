# Benchmark Export

*Export in standard formats…* (labeling panel, **Labels** group) writes the labels and boxes where benchmarks and training code expect them. Pick any mix of formats in the dialog, then a folder.

| Option | Writes |
|---|---|
| Points + labels: SemanticKITTI sequence | `velodyne/*.bin`, `labels/*.label`, `poses.txt`, `calib.txt`, `semantic-kitti.yaml` |
| 3D boxes: KITTI object | `label_2/*.txt` and `calib/*.txt` for every frame, `velodyne/*.bin`, `ImageSets/train.txt` |
| 3D boxes: OpenPCDet custom dataset | `openpcdet/points/*.npy`, `openpcdet/labels/*.txt`, `openpcdet/ImageSets/train.txt` |
| 3D boxes with object numbers: KITTI tracking | `tracking/label_02/0000.txt`, `tracking/calib/0000.txt` (frame sequences only) |
| 3D boxes with object numbers: KITTI raw tracklets | `tracklet_labels.xml` (frame sequences only; CVAT reads it) |
| Points, labels and boxes: nuScenes | `nuscenes/<version>/*.json`, `nuscenes/samples/LIDAR_TOP/`, `nuscenes/lidarseg/`, `nuscenes/panoptic/` |
| Also export suggestions not yet accepted (`?`) | off by default — see *What is left out* |

Data opened from a benchmark ([Benchmark Datasets](Benchmark-Datasets)) comes back as the benchmark had it: a box you did not touch is written exactly as it was read.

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
├── tracking/
│   ├── label_02/0000.txt
│   └── calib/0000.txt
├── tracklet_labels.xml
└── nuscenes/
    ├── v1.0-mapbarber/*.json        (the source's version name for nuScenes data)
    ├── samples/LIDAR_TOP/*.pcd.bin
    ├── lidarseg/v1.0-mapbarber/*_lidarseg.bin
    └── panoptic/v1.0-mapbarber/*_panoptic.npz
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
| `type` | KITTI's name for the class (`car` → `Car`, `person` → `Pedestrian`, `bicyclist` → `Cyclist`); a class KITTI has no type for keeps its own name, spaces become `_` |
| `truncated occluded` | as the dataset had them for a box read from KITTI, else `0 0` |
| `alpha` | observation angle, `rotation_y − atan2(x, z)` |
| `x1 y1 x2 y2` | the box's corners projected with `P2` (clipped to the image when `image_2/` is there); zeros without a camera calibration |
| `h w l` | box height, width, length [m] |
| `x y z` | bottom centre of the box in the rectified camera frame |
| `rotation_y` | turn about the camera y axis |

A frame without boxes still gets an (empty) `label_2` file, so every frame in `ImageSets/train.txt` has one. `DontCare` rows of a KITTI source are written back after the boxes.

**Calibration.** The camera frame is `R0_rect · Tr_velo_to_cam`. For a KITTI raw drive it comes from `calib_velo_to_cam.txt`, `calib_cam_to_cam.txt` and `calib_imu_to_velo.txt` one folder up; for KITTI odometry from `calib.txt`. Each `calib/*.txt` holds `P0`–`P3`, `R0_rect`, `Tr_velo_to_cam` (and `Tr_imu_to_velo` when known). Without calibration files the usual axis convention is used (camera x = −LiDAR y, y = −z, z = x) with identity projections.

## OpenPCDet custom dataset
- `points/<frame>.npy`: `float32` N × 4, x y z intensity (0 when the scan has no intensity).
- `labels/<frame>.txt`: `x y z dx dy dz heading class` in the LiDAR frame — box centre, size, yaw.
- `ImageSets/train.txt` lists every frame; split train / val yourself. `CLASS_NAMES` in the dataset config must use the same class names.

## KITTI tracking
One file per sequence: `frame track_id type truncated occluded alpha x1 y1 x2 y2 h w l x y z rotation_y`. `frame` counts from 0 in sequence order and `track_id` is the object number − 1 (KITTI counts from 0), so an object keeps its id through every frame it was labeled in (−1 for boxes without an object number and for `DontCare`).

## KITTI raw tracklets
`tracklet_labels.xml` as the KITTI raw devkit and CVAT read it: one tracklet per object and run of consecutive frames, with one size (the size of its first box) and a pose per frame (`tx ty tz` bottom centre in the LiDAR frame, `rz` heading). Untouched tracklet boxes keep their occlusion and truncation fields.

## nuScenes
The LiDAR keyframes of the open sequence as one scene of a nuScenes dataset that the official nuscenes-devkit loads:
- tables `scene`, `sample`, `sample_data`, `ego_pose`, `calibrated_sensor`, `sensor`, `log`, `map`, `category`, `attribute`, `visibility`, `instance`, `sample_annotation`, plus `lidarseg` and `panoptic`;
- points as `float32` x y z intensity ring; boxes in the global frame (centre, size w l h, rotation quaternion); `num_lidar_pts` counted again;
- lidarseg: the category index per point (`uint8`); panoptic: index × 1000 + object number (`uint16`, frames with object numbers below 1000).

Classes become the official category of the same kind (`car` → `vehicle.car`, `road` → `flat.driveable_surface`, `person` → `human.pedestrian.adult`). The devkit knows only the 32 official categories, so a class without one is written as `static.other` and the status bar names it.

From nuScenes data the scene keeps its version name, tokens, ego poses, timestamps, attributes and visibility, and its map images are copied. Other data gets new tokens, its own poses as `ego_pose`, the LiDAR at the ego origin and 10 Hz timestamps. Training frameworks pick nuScenes scenes by the official split lists, so a scene with a new name needs a split of your own.

## What is left out
Suggestions not yet accepted are not ground truth, so by default:
- pale suggested points are written as unlabeled (class 0, object 0);
- boxes marked `?` (auto labeling score below the accept score) are not written.

Boxes made or corrected by hand and boxes at or above the accept score are always written. The status bar says how many points and boxes were left out. Accept them first (*Accept all suggestions* in Review, or correct the box), or tick the last option to export them anyway.

## Checked
On the KITTI raw drive 2011_09_26_0005 (frame 0 labeled by hand, the rest auto-labeled):
- SemanticKITTI: all 154 frames written; label counts per class read back equal the counts in the app.
- KITTI object: boxes read back through `calib` contain their object's points (median 100 %, lowest 94 %).
- OpenPCDet and KITTI boxes agree within 2 cm; tracking ids follow the object numbers (object number − 1).
- 774 suggested points and 5 `?` boxes were left out by default.

Other checks — devkit loading, round trips, Argoverse 2 point counts — are listed on [Benchmark Datasets](Benchmark-Datasets#checked).

## Not included
Waymo (protobuf records), Argoverse 2 (read only) and PandaSet are not written. The SemanticKITTI and OpenPCDet layouts can be converted with those projects' own tools.
