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
```

When the output format cannot hold something, the losses are printed on stderr.
