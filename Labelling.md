# Labelling

![Browsing a frame labelled by hand: class list, one class only, select a class, colour by object, protection](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/main/docs/labelling.gif)

<sub>LiDAR data: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), drive 2011_09_26_0005 (Geiger et al.), CC BY-NC-SA 3.0; frame 0 labelled by hand.</sub>

Labelling works on single point clouds, on scan sequences ([[Frame Sequences|Frame-Sequences]]) and on voxel maps. Everything runs offline on the CPU; original points are never moved or dropped.

## Turning it on
- **Labelling mode** in the toolbar or `Ctrl+L`. The tools and the panel change; switching it off returns to editing exactly as it was.
- A frames folder always opens in labelling mode.
- The corner bar (top right of the view) shows the active class and the **Protect labelled points** switch.

## Classes
| Item | Meaning |
|---|---|
| Number, name, colour | as in the class list; the number is what files store |
| Role | *obstacle*, *free surface* or *ignore* — used when labels become maps |
| Wins any voxel it touches | the class takes a voxel even as a minority (thin poles, people) |
| Changes shape while it moves | people and animals: auto labelling keeps them to their labelled size |

- Presets: indoor robot, SemanticKITTI, LAS codes, blank; *Class list…* loads or saves `labels.yaml`.
- The eye hides a class, the lock freezes it; click the eye or lock in the header to switch every class.
- *Show only this class*, *Select all of this class*; *Colour by* class or object.
- Adding, editing and removing classes can be undone (`Ctrl+Z`).

## Labelling points
| How | Keys |
|---|---|
| Select with any tool, then *Label mapping* | `Enter` (active class), `Ctrl+1`…`Ctrl+9` (n-th class) |
| Label brush | `B`; `[` / `]` radius; `Ctrl`+drag paints with the view fixed, `Ctrl`+right drag takes back |
| [[Smart Pick|Smart-Pick]] | `W` — one click per object, plane or surface |
| Pick the class under the cursor | `Alt`+click |
| Clear labels | *Unlabel selection*, `Ctrl+0` or `Delete` (points are never deleted in labelling mode) |

## Protection
- **Protect labelled points** (corner switch or `P`): labelled points stay out of selections and keep their label, so a wide selection of a wall or floor skips the objects labelled before.
- *Write to* sets the rule: protect labelled points, every point, or only points of one class. Locked classes are never changed.

## Review
| Button | What it does |
|---|---|
| progress bar | share of points labelled, suggestions waiting |
| *Go to next unlabelled area* (`N`) | moves the view to the next unlabelled patch |
| *Select labels unlike their neighbours* | slips of the brush, ragged borders |
| *Select small stray label patches* | detached bits of a class |
| *Suggest labels for the gaps* | pale suggestions from the labels around |
| *Accept all suggestions* / *Discard all suggestions* | settle them |

## Objects (instances)
- *Each labelling is a new object* gives every labelling its own object number.
- *Split class into separate objects* (gap between objects, smallest object), *Merge selection into one object*, *Undo object split (keep class)*.
- The object list selects and focuses an object; `Delete` after clicking one dissolves it (its points keep their class).
- Boxes for objects: [[3D Boxes|3D-Boxes]]; labelling them through frames: [[Auto 3D Box Labelling|Auto-3D-Box-Labelling]].

## Voxel maps
- A cloud turned into voxels gives each voxel the class most of its points carry (classes that *win* take it even as a minority).
- Turning the map back gives every point its own label again; only voxels you relabelled pass their class on.
- Voxel labelling has the brush, smart pick and *Select mixed voxels*.

## Files and export
| Data | Stored as |
|---|---|
| PCD / PLY | `label` and `instance` fields in the file |
| LAS / LAZ | `classification` |
| `.bin` sequences | SemanticKITTI `.label` files (lower 16 bits class, upper 16 instance) in `labels/` |
| other formats | `name.labels.npz` beside the file |
| class list | `labels.yaml` beside the data |

*Load labels…* reads label files (as suggestions for unlabelled points in a sequence), *Save labels only* writes just the labels, *Export in standard formats…* writes a SemanticKITTI sequence, KITTI object labels and OpenPCDet boxes.

## Undo
`Ctrl+Z` / `Ctrl+Shift+Z` cover labels, classes, objects, boxes and auto labelling; one button press is one step.
