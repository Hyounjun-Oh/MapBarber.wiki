# Auto 3D Box Labeling

![Auto 3D box labeling from the hand-labeled frame 0 through all 154 scans of a KITTI drive](https://raw.githubusercontent.com/Hyounjun-Oh/MapBarber/python-legacy/docs/media/auto_labeling.webp)

<sub>LiDAR data: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), drive 2011_09_26_0005 (Geiger et al.), CC BY-NC-SA 3.0; frame 0 labeled by hand. Labeled automatically from frame 0 to 153 in one run, then played back scan by scan with the view fixed to the LiDAR.</sub>

## Workflow
1. Label the objects of one frame and make their boxes (**Auto 3D boxes: *class***).
2. Set the frame range on the timeline (drag the handles, or `,` / `.` and the arrow keys).
3. Press **Auto 3D box labeling ▶ forwards in time** or **◀ backwards in time**.
4. Check the box list: a `?` marks frames below the accept score; their labels arrive as suggestions.
5. Where a run went wrong, correct the box in that frame (move, turn, resize or refit) and press **Auto-label again from the corrected box**.

## Starting points
- Every box made or corrected by hand (marked *corrected* in the list) is a starting point.
- Forwards, each object's box and point labels are carried from its starting box to later frames; backwards, to earlier frames. An object labeled in a middle frame can therefore be labeled both ways.
- A run stops at the range end, when the object is lost, or at the next hand-made box of the same object, which stays as it is.

## How a frame is found
1. **Overlap:** points near where the object is expected are grouped; the group whose box overlaps the expected box most (IoU) is the candidate, together with pieces lying mostly inside the box.
2. **Alignment:** the candidate is fitted onto the object's points of the **previous one or two frames only** (ICP, turn about z and shift). Movement the surfaces cannot tell — sliding along a wall, turning a pole — is held at the prediction, so static objects stay put.
3. **Membership:** the object takes points on its surface inside its box; a believed frame may add the rest of its group next to the box (a new side coming into view) when those points moved with the object.
4. **Box:** fitted to this frame and the one or two before it; the heading is decided once per object and run.

## Score
`score = 0.5 × IoU + 0.5 × ICP fitness`
| Score | Result |
|---|---|
| ≥ *Accept score* (0.6) | labels applied; the frame becomes a reference for the next |
| below | only points the alignment explains are taken, as suggestions marked `?`; the frame is not used to judge the next |
| < 0.25 | auto labeling stops for that object |

## Safeguards
- The starting frame is the reference: what stood beside the object there without belonging to it is never taken later.
- A class marked *changes shape while it moves* (people) uses the previous frame only and never grows beyond its labeled size (+15 cm per side).
- Objects labeled earlier keep their points: later runs only take unlabeled points or suggestions.

## Settings
| Setting | Where | Effect |
|---|---|---|
| Search around the box [m] | 3D boxes | how far an object may move between frames beyond its own speed |
| Accept score | 3D boxes | threshold above |
| Gap between objects [m] | Objects | how close points must be to belong together |
| Smallest object [pts] | Objects | smaller groups are not objects |

## Reviewing
- **View fixed to** (timeline strip): *world*, *LiDAR*, or *box chosen in the list* — what stays put while frames change.
- Step frame by frame with `.` / `,`, or slide the range by its width with `←` / `→`.

## Limits
- A side never seen leaves the box short of it.
- Long occlusions end the run for that object; make a new box after it.
- Long vehicles seen only partly in the last frames get boxes that cover what was seen.
