# Getting Started

![Opening three kinds of map in tabs, converting and switching language](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/overview.gif)

## Opening maps
- **Start screen:** one card per map type — *Voxel map*, *Point cloud* (also *Open frames folder or dataset…*), *2D occupancy grid*.
- **Open** (`Ctrl+O`) or drop files on the window; several at once is fine. Each file opens in its own tab with the matching editor; a file that is already open is brought to the front.
- **Frames folder or dataset** (`Ctrl+Shift+O`): a folder of LiDAR scans with poses opens as one sequence in the point cloud editor, in labeling mode — see [Frame Sequences](Frame-Sequences); a KITTI, nuScenes or Argoverse 2 folder opens with its own labels and boxes — see [Benchmark Datasets](Benchmark-Datasets).
- Detection looks at the extension first and the file signature second, so `map.bt.bak_20240101` still opens as an octree. Damaged or unrelated files are refused with a short reason.

## Working with tabs
| Keys | Action |
|---|---|
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | next / previous tab |
| `Ctrl+W` | close the tab (asks first when there are unsaved changes) |
| `F1` | controls of the current editor |

## Editing and labeling
- Every editor has tools in the toolbar and settings in the panel on the right. Panel sections carry an icon and a colour stripe; buttons are tinted by purpose (red erases, green adds, pink selects).
- **Labeling mode** (`Ctrl+L`, toolbar) turns the point cloud or voxel editor into a labeling tool and back; see [Labeling](Labeling).
- Work that takes longer than a moment shows a busy dialog with progress.

## Saving
- `Ctrl+S` saves, `Ctrl+Shift+S` saves as another file or format.
- Overwriting keeps the old file as `name.bak_YYYYmmdd_HHMMSS` (File menu → backups).
- Files are written to a temporary name and moved into place only when complete.
- When a format cannot hold something (colours, free space, fields), a dialog lists exactly what would be left out before anything is written.

## Try it
[`demo/`](https://github.com/Hyounjun-Oh/MapBarber/tree/python-legacy/demo) (in the branch `python-legacy`; the files open the same in version 2) holds maps made from simulated sensors with known defects and true dimensions, and a step-by-step checklist.

## Language
**Language** menu: English, 한국어, 日本語, 简体中文, Deutsch, Español. The choice is remembered.
