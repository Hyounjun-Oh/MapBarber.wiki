# Frame Sequences

A folder of LiDAR scans with poses opens as one sequence (`Ctrl+Shift+O`, or *Open frames folder or dataset…* on the start screen). Benchmark datasets with their own labels and boxes (KITTI object / tracking / raw, nuScenes, Argoverse 2) are described in [Benchmark Datasets](Benchmark-Datasets).

## Supported folders
| Layout | Recognised by |
|---|---|
| KITTI odometry | `velodyne/*.bin` + `poses.txt` (+ `calib.txt` `Tr`) |
| KITTI raw | `velodyne_points/data` + `oxts/data` (+ `calib_imu_to_velo.txt` one folder up) |
| Any folder | `.pcd`, `.ply`, `.las`, `.bin` scans + a pose file: 3×4 or 4×4 matrices, TUM, or CSV with a header; time-matched when file names carry timestamps |

*Load pose file…* chooses another pose file; *Show without poses* drops them.

## The timeline
![Merging frames with the timeline, sliding the range and stepping scan by scan](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/frames.gif)

| Action | How |
|---|---|
| Choose the frames on screen | drag the two handles; drag the band to slide the range |
| Handles on top of each other | the drag direction picks one (right: last frame, left: first) |
| Previous / next frame | `,` / `.` or the arrow buttons |
| Slide the range by its width | click the strip, then `←` / `→` (`Shift`: one frame) |
| View fixed to | *world*, *LiDAR*, or the *box* chosen in the box list |

Frames on screen are merged by their poses; every label stays with its own frame. A large range asks before loading very many points.

## Carrying labels between frames
- *Label only frame* restricts labeling to one frame of those on screen.
- *Suggest labels in other frames* carries labels of static classes to every other frame as suggestions (within *Match distance*).
- *Select labels that differ between frames* finds points whose label disagrees with a nearby point of another frame.
- Moving objects are labeled with [Auto 3D Box Labeling](Auto-3D-Box-Labeling).

## Files
Labels are saved per frame in `labels/<frame>.label` (SemanticKITTI layout), boxes in `boxes/<frame>.json`, classes in `labels.yaml`.
