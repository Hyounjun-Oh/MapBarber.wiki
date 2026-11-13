# FAQ

## The window does not open
- You need a desktop session. On Wayland the start script uses XWayland.
- Delete `.venv/` to let the first run reinstall the dependencies.

## The panel looks different after `git pull`
Restart MapBarber: a running window keeps the code and translations it started with.

## A KITTI raw drive does not show poses
The drive folder needs `oxts/data`, and `calib_imu_to_velo.txt` must sit one folder up (as in the KITTI download).

## Auto labelling loses an object or takes too much
See [[Auto 3D Box Labelling|Auto-3D-Box-Labelling]]: raise *Search around the box* for fast objects, check the `?` frames, correct a box and use *Auto-label again from the corrected box*. Frames below the accept score never teach the next frame.

## How it works
MapBarber is an independent implementation written from published file layouts; it does not use or derive from OctoMap, PCL or map_server code. Octrees are read and written as a linear octree (sorted Morton codes); edits are set operations on sorted cell keys; connected components and neighbour queries use SciPy; rendering uses VTK in a Qt window.

## Languages
English, 한국어, 日本語, 简体中文, Deutsch, Español. To add one, copy `mapbarber/locales/en.json`, translate the values, add the code to `LANGUAGES` in `mapbarber/i18n.py` and run the tests.

## Licence and data
MapBarber is MIT-licensed. The labelling animations show KITTI data: LiDAR data: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), drive 2011_09_26_0005 (Geiger et al.), CC BY-NC-SA 3.0; frame 0 labelled by hand.
