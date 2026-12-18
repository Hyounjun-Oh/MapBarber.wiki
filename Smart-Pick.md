# Smart Pick

![Smart pick on a KITTI frame: a car, a pedestrian, a pole and the road, each with one click](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/smart_pick.gif)

<sub>LiDAR data: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), drive 2011_09_26_0005 (Geiger et al.), CC BY-NC-SA 3.0; frame 0 labeled by hand.</sub>

Press `W` (labeling mode) and click a point: smart pick selects what that point belongs to. With *Label right away* the result is labeled at once; otherwise it is added to the selection (`Ctrl`+click removes) and `Enter` labels it.

## Modes (*Finds*)
| Mode | Finds | Stops at |
|---|---|---|
| **Connected object** | everything joined to the clicked point | the ground (*Ground clearance*), wide surfaces facing another way (*Stop at sharp bends*) |
| **Flat surface** | the plane through the clicked point | points further than *Flatness* from the plane |
| **Smooth surface** | a surface that bends gently | creases sharper than *Max. bend* |

## Settings
| Setting | Effect |
|---|---|
| Search within [m] | how far from the click the pick may reach |
| Point gap [m] | largest step between joined points (sparse LiDAR needs more) |
| Ground clearance [m] | points this close to the ground stay apart from an object standing on it |
| Stop at sharp bends | on dense data, stop where a wide surface turns away |
| Flatness [m] / Max. bend [°] | tolerance of the flat / smooth surface modes |
| Label right away | label instead of select |

`[` / `]` loosen or tighten the last pick and redo it. Protected or locked points are never picked, but still count as scenery, so the ground under an object is found even when already labeled.

## Ground filter
*Select ground* / *Select everything above ground* estimate the lowest surface per cell (*Cell size*, *Max. slope*, *Height above ground*); in a sequence every frame is judged on its own.

## In the voxel editor
The same three modes work on voxels; the connected object mode follows voxel neighbours.
