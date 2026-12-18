<p align="center"><img src="https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/media/logo-light.svg" alt="MapBarber" width="420"></p>

**MapBarber** is a desktop editor for robot maps — OctoMap voxel maps, point clouds and ROS 2D occupancy grids — and a labeling tool for single clouds, LiDAR scan sequences and voxel maps. **MapBarber 2** is written in C++20 with Qt 6 for Linux, and lets a language model label your scans through **MCP** while you watch and correct.

**[한국어 위키 →](Home-ko)**

> [!NOTE]
> This wiki describes **MapBarber 2** (C++, Linux). The tools, keys and texts are the same as in version 1, so the animations, recorded with version 1, still apply. Version 1 (Python, also for Windows and macOS) is in the branch [`python-legacy`](https://github.com/Hyounjun-Oh/MapBarber/tree/python-legacy).

| [![MapBarber 2 — video](https://img.youtube.com/vi/LkjfswmHn80/hqdefault.jpg)](https://youtu.be/LkjfswmHn80) | [![Auto-labeling with MCP — video](https://img.youtube.com/vi/CkgapMGQ6hI/hqdefault.jpg)](https://youtu.be/CkgapMGQ6hI) |
|:---:|:---:|
| **MapBarber 2** at a glance | **Auto-labeling with MCP** — a language model labels a scan |

![Voxel editor, point cloud editor, 2D grid editor, point cloud labeling, 3D object labeling and auto 3D box labeling](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/media/home.webp)

<sub>LiDAR data: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), drive 2011_09_26_0005 (Geiger et al.), CC BY-NC-SA 3.0; frame 0 labeled by hand.</sub>

## Start here
1. [Installation](Installation) — one script installs, builds and starts MapBarber on any Linux PC
2. [Getting Started](Getting-Started) — open maps, tabs, saving, the demo folder

## Editing maps
| Page | What it covers |
|---|---|
| [Voxel Editor](Voxel-Editor) | OctoMap `.bt` / `.ot`: erase, add, islands, box, slice, ruler |
| [Point Cloud Editor](Point-Cloud-Editor) | PCD, PLY, LAS/LAZ, text, `.bin`, `.npy`, `.npz`: noise filters, thinning, colour by field |
| [2D Grid Editor](Grid-Editor) | ROS map_server maps: pen, line, rectangle, fill, speckles, trim |
| [Conversion](Conversion) | voxel ↔ cloud ↔ 2D grid, lossless round trips |

## Labeling
| Page | What it covers |
|---|---|
| [Labeling](Labeling) | labeling mode, classes, label tools, protection, review, objects, label files |
| [Smart Pick](Smart-Pick) | one click per object, surface or plane; ground filter |
| [3D Boxes](3D-Boxes) | automatic upright boxes from labels, editing, stray points |
| [Auto 3D Box Labeling](Auto-3D-Box-Labeling) | carry boxes and point labels forwards or backwards through a sequence |
| [Auto-Labeling with MCP](Auto-Labeling-with-MCP) | **new in 2:** Claude, ChatGPT (Codex) or Gemini labels the scan in your window — setup, permissions, a session, troubleshooting |
| [Benchmark Datasets](Benchmark-Datasets) | open KITTI, SemanticKITTI, nuScenes, Argoverse 2 with their labels and boxes; where edits go |
| [Benchmark Export](Benchmark-Export) | SemanticKITTI, KITTI object, tracking and tracklets, nuScenes, OpenPCDet: layouts, class names, what is left out |
| [Frame Sequences](Frame-Sequences) | scan folders, poses, the timeline, carrying labels between frames |

## Reference
- [Keyboard Shortcuts](Keyboard-Shortcuts) — every key, grouped by task
- [Files and Formats](Files-and-Formats) — what each format keeps, where labels and boxes are stored
- [Command Line](Command-Line) — batch cleaning and conversion without a window, window options
- [FAQ](FAQ) — troubleshooting, how it works, languages, license and citation
