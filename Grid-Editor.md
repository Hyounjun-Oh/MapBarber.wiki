# 2D Grid Editor

![Clearing speckles, closing a doorway, drawing obstacles, filling a hole and trimming the border](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/grid.gif)

Opens ROS map_server maps: a `.yaml` with `.pgm` / `.png` / `.bmp`, or the bare image.

## Tools
| Tool | Key | Notes |
|---|---|---|
| Navigate | `H` | left drag pans, wheel zooms about the cursor |
| Pen | `B` | `Shift`+click draws a straight line from the last point |
| Line | `L` | `Shift` locks to 0°, 45°, 90° |
| Rectangle | `R` | `Shift` makes a square, `Alt` draws from the centre |
| Fill | `G` | flood fill |
| Measure | `I` | metres, pixels, Δx/Δy in the map frame |

Paint *occupied*, *free* or *unknown* with `O`, `F`, `U`; `[` / `]` change the pen width.

## Panel
- **Clear speckles** frees small isolated occupied blobs.
- **Map info** edits resolution and origin (x, y, yaw); the red and green arrows mark the origin. *Trim unknown border* crops the unexplored margin and moves the origin so nothing shifts.
- Zoomed out, thin walls stay visible: occupied wins over unknown, unknown over free.

## Saving
The image and a map_server YAML are written side by side (`trinary`, `scale`, `raw`, `negate`). Untouched cells keep their exact pixel value.
