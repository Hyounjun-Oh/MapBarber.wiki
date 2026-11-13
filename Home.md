<p align="center"><img src="https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/logo-light.svg" alt="MapBarber" width="420"></p>

**MapBarber** is a desktop editor for robot maps — OctoMap voxel maps, point clouds and ROS 2D occupancy grids — and, since version 1.1, a labelling tool for LiDAR point clouds and scan sequences.

**[한국어 위키 →](Home-ko)**

![Auto 3D box tracking through a whole KITTI drive](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/tracking.webp)

## Start here
1. [[Installation]] — run from source or install with pip
2. [[Getting Started|Getting-Started]] — open maps, tabs, saving, the demo folder

## Editing maps
| Page | What it covers |
|---|---|
| [[Voxel Editor|Voxel-Editor]] | OctoMap `.bt` / `.ot`: erase, add, islands, box, slice, ruler |
| [[Point Cloud Editor|Point-Cloud-Editor]] | PCD, PLY, LAS/LAZ, text, `.bin`: noise filters, thinning, colour by field |
| [[2D Grid Editor|Grid-Editor]] | ROS map_server maps: pen, line, rectangle, fill, speckles, trim |
| [[Conversion]] | voxel ↔ cloud ↔ 2D grid, lossless round trips |

## Labelling (new in 1.1)
| Page | What it covers |
|---|---|
| [[Labelling]] | labelling mode, classes, label tools, protection, review, objects, label files |
| [[Smart Pick|Smart-Pick]] | one click per object, surface or plane; ground filter |
| [[3D Boxes|3D-Boxes]] | automatic upright boxes from labels, editing, stray points |
| [[Auto 3D Box Tracking|Auto-3D-Box-Tracking]] | follow boxes forwards or backwards through a sequence |
| [[Frame Sequences|Frame-Sequences]] | scan folders, poses, the timeline, carrying labels between frames |

## Reference
- [[Keyboard Shortcuts|Keyboard-Shortcuts]] — every key, grouped by task
- [[Files and Formats|Files-and-Formats]] — what each format keeps, where labels and boxes are stored
- [[Command Line|Command-Line]] — batch cleaning and conversion without a window
- [[FAQ]] — troubleshooting, how it works, languages, licence
