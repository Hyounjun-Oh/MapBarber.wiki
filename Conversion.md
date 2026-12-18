# Conversion

![Point cloud to voxel map to 2D grid, and back to the original points](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/conversion.gif)

The **Convert** menu turns the current map into another kind in a new tab; the original stays untouched.

| From \ To | Voxel map | Point cloud | 2D grid |
|---|---|---|---|
| Voxel map | — | voxel centres | project a height band |
| Point cloud | voxelize at a chosen size | — | voxelize, then project |
| 2D grid | extrude walls to a height | — | — |

## Lossless round trips
- A voxel map made from a cloud returns that cloud's own points at their exact positions, with all fields (minus the voxels you erased).
- A cloud made from voxels returns to the same voxels.
- Labels travel too: voxels take the majority class of their points; turning back gives every point its own label, and only relabeled voxels pass their class on.

## 3D to 2D
A voxel map or cloud records obstacles only, so cells without one become *unknown*. Tick the option in the dialog (or `--empty-free`) to mark them free when the whole area was observed. Labels with the role *free surface* become free cells.
