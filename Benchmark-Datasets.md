# Benchmark Datasets

Open a benchmark dataset with *Open frames folder or dataset…* (`Ctrl+Shift+O`) or by dropping its folder on the window. Its point labels and 3D boxes appear in the editor; correct them, then write any format with [Benchmark Export](Benchmark-Export).

| Dataset | Open this folder | What is read |
|---|---|---|
| KITTI 3D object | `training/` or `testing/` (`velodyne/`, `calib/`, `label_2/`) | boxes and `DontCare` rows, the calibration of every frame |
| KITTI tracking | `training/` (`velodyne/NNNN/`, `label_02/`, `calib/`, `oxts/`) or one `velodyne/NNNN/` | boxes with track ids, poses from `oxts`, calibration |
| KITTI raw | a drive `…_sync/` with `tracklet_labels.xml` | tracklet boxes, poses from `oxts`, calibration one folder up |
| SemanticKITTI, KITTI odometry | `sequences/NN/` | point labels (class and object), poses |
| nuScenes (v1.0-mini, trainval) | the dataroot holding `v1.0-*/` and `samples/` | `LIDAR_TOP` keyframes of one scene, boxes, lidarseg, panoptic, ego poses |
| Argoverse 2 Sensor | one log folder, or a split folder holding logs | sweeps, cuboids, city poses (read by MapBarber's own feather reader) |

A plain folder of scans still opens as before — see [Frame Sequences](Frame-Sequences).

## Choosing a sequence
A folder holding several sequences (KITTI tracking sequences, nuScenes scenes, Argoverse 2 logs) asks which one to open; the tab is named after it (*KITTI tracking 0003*, *nuScenes scene-0061*). On the command line write `folder::sequence`:

```bash
./mapbarber.sh /data/kitti/tracking/training::0003
./mapbarber.sh /data/nuscenes::v1.0-mini/scene-0061 --info
```

## Where your edits go
The dataset's own files are never written. What you change is saved in a work folder:

| Dataset | Work folder |
|---|---|
| KITTI object | `training/labels/`, `training/boxes/`, `training/labels.yaml` |
| KITTI tracking | `training/mapbarber/NNNN/` |
| nuScenes | `<dataroot>/mapbarber/<version>/<scene>/` |
| Argoverse 2 | `<log>/mapbarber/` |

Reopening shows the saved work; frames without saved boxes show the dataset's own.

**SemanticKITTI and KITTI raw work in place**, as before: their point labels are the sequence's own `labels/*.label` files, so saving rewrites them. Copy the sequence first if you want to keep the original labels.

## Classes
Each dataset opens with its own class list: KITTI's 8 types, nuScenes' 32 lidarseg categories numbered by their index, Argoverse 2's 30 categories. A `labels.yaml` in the work folder wins; a dataset name missing from it is matched by meaning (KITTI *Pedestrian* → SemanticKITTI *person*, *Van* → *car*) or added as a new class.

## What comes back unchanged
Boxes read from a dataset count as made by hand (auto labeling starts from them and never overwrites them) and remember what the dataset said:
- Exporting to the same format writes an untouched box back exactly: KITTI rows character for character (truncation, occlusion, 2D box), `DontCare` rows, nuScenes annotations with their tokens, attributes, visibility and radar counts.
- A corrected box gets its new geometry and keeps its other fields; KITTI's `alpha` and 2D box are computed again from the calibration (`P2`).

## Box conventions

| Source | Frame | Reference point | Size | Heading |
|---|---|---|---|---|
| KITTI object / tracking | rectified camera | bottom centre | h w l | `rotation_y` about camera y |
| KITTI raw tracklets | LiDAR | bottom centre | h w l per tracklet | `rz` |
| nuScenes | global | centre | w l h | quaternion |
| Argoverse 2 | ego (the points' frame) | centre | l w h | quaternion |
| MapBarber | LiDAR / sensor | centre | l w h | yaw about z |

## Checked
- **KITTI:** the camera ↔ LiDAR conversion agrees with OpenPCDet's (position exactly; heading within 1.5° with a tilted calibration). Untouched label files are written back identical; a corrected box read back lands where it was put.
- **nuScenes:** folders MapBarber reads and folders it writes were loaded with the official nuscenes-devkit; box positions in the LiDAR frame agree within 10⁻¹³ m, lidarseg names and instances match.
- **Argoverse 2:** on an official sweep, the points inside each of 81 cuboids equal the dataset's `num_interior_pts` exactly (9,399 points).

These checks used hand-made folders and official sample files, not full downloads of each dataset. They were made with version 1; version 2 is tested to write the same files.

## Limits
- nuScenes: `LIDAR_TOP` keyframes only (no sweeps, cameras or radar). The trainval tables are large: opening takes a while and a few GB of memory.
- KITTI object frames are unrelated scenes without poses: look at one frame at a time.
- Argoverse 2 is read only: there is no export in its format.
- Not supported: Waymo Open Dataset (needs TensorFlow / protobuf), PandaSet (pickled pandas tables).
