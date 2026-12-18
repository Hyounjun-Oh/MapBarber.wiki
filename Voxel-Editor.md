# Voxel Editor

![Removing floating specks and a ghost blob, filling a hole and adding voxels](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/voxel.gif)

Opens OctoMap `.bt` (binary), `.ot` (`OcTree`, `OcTreeStamped`, `ColorOcTree`) and `.npz` voxel archives.

## Tools
| Tool | Key | Use |
|---|---|---|
| Navigate | `H` | rotate (left drag), pan (middle drag or `Space`+drag), zoom (wheel) |
| Select | `V` | brush select; `Shift`+drag rectangle; right click deselects |
| Erase | `E` | brush erase |
| Add | `B` | grow a layer from the clicked face, or place voxels on the work plane |
| Measure | `I` | ruler between two voxels |

- The brush is a cube of 1–31 cells; `[` / `]` change its size.
- `Ctrl`+drag keeps applying the brush while the view stays still; one stroke is one undo step. `Ctrl`+right drag takes back.
- `Backspace` undoes the last selection step.

## Panel
- **Islands (noise candidates)** — *Select small isolated clusters* finds groups that touch nothing else (the floating specks depth cameras leave). It only selects; press `Delete` after a look.
- **Box** — drag the coloured arrows to move it, the dots on its faces to resize it, or type the bounds. *Fit box to selection*, *Select inside the box*, *Erase inside the box*, *Fill the box*.
- **Slice** — cut the space with an x, y or z plane, tilt it with two angles, drag its arrow, flip sides; the hidden side is protected. *Restore view* when done.
- **Ruler** — distance, Δx/Δy/Δz and length in voxels; `Shift` locks to an axis, *Snap to voxel centres* measures centre to centre. A read-out in the corner keeps every measurement in a tab and sums them on the Σ tab.
- Voxels added since the last save are white; the selection is pink.

## Large maps
The map is stored in chunks: distant chunks are drawn coarser and edits redraw only what they touch, so a 35-million-voxel building stays interactive.

## Labeling voxels
`Ctrl+L` switches to voxel labeling: label brush, smart pick, class colours, *Select mixed voxels* — see [Labeling](Labeling).
