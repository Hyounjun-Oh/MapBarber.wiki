# Command Line

Without `--output` or `--info` the editor opens. With them, nothing is shown and the work is done in the terminal; the output extension decides the output type.

```bash
./mapbarber.sh room.bt --info
./mapbarber.sh room.bt --remove-islands 20 -o room_clean.bt
./mapbarber.sh room.bt --z-band 0.1 1.8 -o floor.yaml          # octree -> ROS map
./mapbarber.sh floor.yaml --clear-speckles 4 -o floor_clean.yaml
./mapbarber.sh floor.yaml --wall-height 2.0 -o walls.bt        # ROS map -> octree
./mapbarber.sh scan.pcd --remove-outliers 16 2.0 -o scan_clean.pcd
./mapbarber.sh scan.pcd -r 0.05 -o scan.bt                     # cloud -> octree
./mapbarber.sh path/to/drive --info                            # a frames folder: frames, poses, labels
./mapbarber.sh /data/nuscenes::v1.0-mini/scene-0061 --info     # one sequence of a dataset (folder::sequence)
```

When the output format cannot hold something, the losses are printed on stderr.

| Option | Meaning |
|---|---|
| `--info` | print a summary and exit |
| `-o`, `--output FILE` | write the cleaned or converted map and exit; the extension picks the type |
| `--remove-islands N` | voxel maps: drop groups of at most N voxels |
| `--clear-speckles N` | 2D grids: free occupied blobs of at most N cells |
| `--remove-outliers K RATIO` | point clouds: statistical outlier removal with K neighbours |
| `-r`, `--resolution M` | voxel size [m] when points become voxels |
| `--z-band LOW HIGH` | height band [m] projected when making a 2D grid |
| `--empty-free` | when making a 2D grid from 3D data, cells without obstacles are free instead of unknown |
| `--wall-height M` | wall height [m] when a 2D grid becomes 3D |
| `--version` | print the version |

`build/app/mapbarber-cli` takes the same options without Qt or a screen — for servers, containers and scripts.

## Window options
```bash
./mapbarber.sh drive/ --frames 0-49 --colour class --view top
./mapbarber.sh scan.pcd --screenshot scan.png --size 1600x900   # a picture of the window, without showing it
```

| Option | Meaning |
|---|---|
| `--frames FIRST-LAST` | frames to show, such as `0-49` |
| `--colour MODE` | `height`, `intensity`, `class`, `instance` or `rgb` |
| `--view NAME` | `iso`, `top`, `front` or `side` |
| `--zoom FACTOR` | zoom after fitting |
| `--size WxH` | window size |
| `--language CODE` | `en`, `ko`, `ja`, `zh`, `de` or `es` |
| `--screenshot FILE.png` | write a picture of the window and quit, without showing it |
| `--spin N` | turn the view N times and report how long the pictures take |

The `--mcp…` options let a language model work in the window: see [Auto-Labeling with MCP](Auto-Labeling-with-MCP).
