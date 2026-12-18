# 3D Boxes

![Auto 3D boxes for cars and pedestrians on a KITTI frame, then editing one](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/boxes.gif)

<sub>LiDAR data: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), drive 2011_09_26_0005 (Geiger et al.), CC BY-NC-SA 3.0; frame 0 labeled by hand.</sub>

## Making boxes
| Button | Result |
|---|---|
| **Auto 3D boxes: *class*** | the active class is split into objects (points without an object number yet) and every object gets an upright box; earlier automatic boxes of that class are replaced |
| *Auto 3D boxes for every object on screen* | a box for every object of any class |
| *3D box around the selection* | one box around the selected points of each frame |

Splitting uses *Gap between objects* and *Smallest object* from the Objects section.

## Robust fitting
- *Ignore stray points when fitting boxes* (on by default): small groups standing apart from the object's body and thin tails beyond an empty stretch do not shape the box, and the box is turned to the object's faces.
- The box list shows how many labeled points a box leaves out (*stray*); *Select labeled points outside their box* picks them to look at or clear.

## The box list
Columns: frame, class, object, L × W × H, then the auto labeling score (`?` below the accept score), points left beside the box, strays, and *corrected* for boxes made or edited by hand. Choosing a box focuses the view on it.

## Editing
- Centre x y z, length width height, yaw [°] fields.
- *Refit to its points* fits again to the object's points as labeled now.
- *Delete box*, *Select points in the box*, *Export boxes…*.
- *Select unlabeled points beside the boxes* / *Put those points into their boxes* collect points that hang on to an object and widen the box in that frame.

## Files
- Single cloud: `name.boxes.json`; sequence: `boxes/<frame>.json`, in the sensor frame.
- Each box: class, instance, center, size [L, W, H], yaw, points (+ score, outside points, corrected).
- *Export in standard formats…*: KITTI object `label_2/*.txt` (camera frame), KITTI tracking and OpenPCDet `x y z dx dy dz heading class` — see [Benchmark Export](Benchmark-Export).
