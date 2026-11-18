# Files and Formats

| Map type | Files | Editor |
|---|---|---|
| Voxel map | OctoMap `.bt`, `.ot` (`OcTree`, `OcTreeStamped`, `ColorOcTree`), `.npz` | voxel |
| Point cloud | `.pcd` (ascii, binary, organized), `.ply`, `.xyz` / `.txt` / `.csv`, `.npy`, `.npz`, `.las` / `.laz`, `.bin` | point cloud |
| Frame sequence | a folder of scans with poses — see [Frame Sequences](Frame-Sequences) | point cloud (labeling) |
| Benchmark dataset | KITTI object / tracking / raw, SemanticKITTI, nuScenes, Argoverse 2 — see [Benchmark Datasets](Benchmark-Datasets) | point cloud (labeling) |
| 2D grid | map_server `.yaml` + `.pgm` / `.png` / `.bmp`, or the bare image | grid |

## What is kept
- **Octrees:** free space read from `.bt` / `.ot` is written back; `.ot` keeps each cell's value and `ColorOcTree` colours. Added voxels get log-odds 3.5 (p ≈ 0.97); erased voxels become *unknown*.
- **PCD:** every per-point field, `VIEWPOINT`, organized `WIDTH`/`HEIGHT` while no point was removed. Compressed binary PCD is not supported.
- **PLY:** every scalar field; vector fields, 64-bit integers and non-vertex elements are reported.
- **Text / NPY:** coordinates (six decimals) plus RGB when present / coordinates only.
- **Grids:** `trinary`, `scale`, `raw`, `negate` and thresholds; untouched cells keep their pixel value.
- Before writing, a dialog lists anything the chosen format cannot hold.

## Labels and boxes
| Data | Where |
|---|---|
| point labels | PCD / PLY `label`, `instance` fields · LAS `classification` · `.label` per frame · else `name.labels.npz` |
| voxel labels | `name.labels.npz` beside the voxel map |
| classes | `labels.yaml` (SemanticKITTI config sections are understood) |
| boxes | `name.boxes.json` or `boxes/<frame>.json` |
| export | SemanticKITTI, KITTI object (`label_2` + `calib`), KITTI tracking, KITTI raw tracklets, nuScenes, OpenPCDet — [Benchmark Export](Benchmark-Export) |

## Safety
- Backups `name.bak_YYYYmmdd_HHMMSS` when overwriting (File menu).
- Temporary file, then replace — a failed save never damages the old file.
- Truncated or malformed input ends in an error message; cell indices beyond ±32768 per axis are refused.
