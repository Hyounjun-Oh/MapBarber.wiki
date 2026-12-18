# Point Cloud Editor

![Selecting outliers, erasing a streak, colouring by intensity and thinning out](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/cloud.gif)

Opens `.pcd` (ascii, binary, organized), `.ply`, `.xyz` / `.txt` / `.csv`, `.npy`, `.npz`, `.las` / `.laz` and LiDAR `.bin` scans.

## Tools
| Tool | Key | Use |
|---|---|---|
| Navigate | `H` | rotate, pan, zoom |
| Select | `V` | spherical brush; `Shift`+drag rectangle; right click deselects |
| Erase | `E` | spherical brush erase |
| Measure | `I` | distance between two picked points |

`[` / `]` change the brush radius; `Ctrl`+drag paints with the view fixed.

## Panel
| Section | Buttons |
|---|---|
| Display | point size, *Colour by* height, stored colour or any numeric field (`intensity`, `ring`, …) |
| Noise filters | *Select outliers* (mean neighbour distance far above the norm), *Select sparse points* (too few neighbours within a radius) |
| Downsample | *Thin out (one point per cell)* |
| Ground filter | *Select ground*, *Select everything above ground* |
| Box / Slice | as in the [voxel editor](Voxel-Editor); *Erase outside the box (crop)* as well |
| Visible range | limit x, y, z; *Show the whole map* |

## Fidelity
Points are only ever removed, so saving to PCD keeps every field of every surviving point (and `VIEWPOINT`), and PLY every scalar field. See [Files and Formats](Files-and-Formats).

## Large clouds
The cloud is split into spatial chunks; distant chunks are thinned on screen and edits redraw only the chunks they touch, so 30 million points stay interactive.

## Labeling
`Ctrl+L` turns this editor into the labeling tool — see [Labeling](Labeling).
