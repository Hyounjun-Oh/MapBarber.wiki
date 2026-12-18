# FAQ

## The window does not open
- You need a desktop session and a graphics driver for OpenGL 3.3. On Wayland the start script uses XWayland.
- When the build fails, `build/mapbarber.log` says why. Deleting the folder `build` makes the next run start over.

## The panel looks different after `git pull`
Close MapBarber and start it with `./mapbarber.sh` again: it rebuilds when the sources changed, and a running window keeps the program and translations it started with.

## The language model cannot reach MapBarber
See [Auto-Labeling with MCP › When something does not work](Auto-Labeling-with-MCP#when-something-does-not-work).

## A KITTI raw drive does not show poses
The drive folder needs `oxts/data`, and `calib_imu_to_velo.txt` must sit one folder up (as in the KITTI download).

## Auto labeling loses an object or takes too much
See [Auto 3D Box Labeling](Auto-3D-Box-Labeling): raise *Search around the box* for fast objects, check the `?` frames, correct a box and use *Auto-label again from the corrected box*. Frames below the accept score never teach the next frame.

## How it works
MapBarber is an independent implementation written from published file layouts; it does not use or derive from OctoMap, PCL or map_server code. Version 2 is written in C++20: octrees are read and written in house and kept as sorted compressed keys; edits are set operations on them; neighbour queries use a KD-tree per frame (nanoflann) and connected components a union-find; the window is Qt 6 with its own OpenGL 3.3 view. The same steps give the same files as version 1: the tests compare them. More in [docs/DESIGN.md](https://github.com/Hyounjun-Oh/MapBarber/blob/main/docs/DESIGN.md).

## Languages
English, 한국어, 日本語, 简体中文, Deutsch, Español. To add one, copy `share/locales/en.json` and the `en` part of `share/locales/cpp.json`, translate the values, add the file to `src/app/resources.qrc` and the language to `Translator::languages()` in `src/app/i18n.cpp`, then run the tests. The texts about MCP stay in English in every language.

## License and citation
MapBarber is MIT-licensed, © 2026 Hyounjun Oh. Keep the copyright notice in copies, and cite MapBarber in work that uses it:

> H. Oh, *MapBarber*, v2.0.0, 2026. https://github.com/Hyounjun-Oh/MapBarber

BibTeX and the third-party licenses: [README › License and citation](https://github.com/Hyounjun-Oh/MapBarber#license-and-citation), [THIRD_PARTY_NOTICES.md](https://github.com/Hyounjun-Oh/MapBarber/blob/main/THIRD_PARTY_NOTICES.md).

The labeling animations show KITTI data: [KITTI raw dataset](https://www.cvlibs.net/datasets/kitti/raw_data.php), drives 2011_09_26_0005 and 2011_09_26_0057 (Geiger et al.), CC BY-NC-SA 3.0; frame 0 of drive 0005 labeled by hand.
