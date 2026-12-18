# Installation

## Requirements
- Linux (tried on x86-64) with a graphics driver for OpenGL 3.3
- A desktop session: X11, or Wayland through XWayland (the start script chooses it)

Version 1 (Python), which also runs on Windows and macOS, is in the branch [`python-legacy`](https://github.com/Hyounjun-Oh/MapBarber/tree/python-legacy).

## Run from source
```bash
git clone https://github.com/Hyounjun-Oh/MapBarber.git
cd MapBarber
./mapbarber.sh                                  # empty window — drop maps onto it
./mapbarber.sh map.bt scan.pcd drive/           # or open files, folders of frames and datasets, one tab each
./mapbarber.sh scan.pcd -o map.bt -r 0.1        # or work without a window (see Command Line)
```
The first run installs what is missing from the system's packages (apt, dnf, pacman or zypper, asking for the administrator's password) and builds the program into `build/app` in one to four minutes; later runs start at once. Without administrator rights, or on a system whose packages are too old, compilers and Qt are downloaded into `build/tools` instead, and nothing else on the computer is changed. Tried from nothing on Ubuntu 20.04, 22.04 and 24.04, Debian 12, Fedora, Arch and openSUSE Tumbleweed.

| Setting | Effect |
|---|---|
| `MAPBARBER_TOOLS=private ./mapbarber.sh` | always use `build/tools`, never the system's packages |
| `MAPBARBER_TOOLS=system ./mapbarber.sh` | never download anything into `build/tools` |

What the script did is written to `build/mapbarber.log`. Deleting the folder `build` removes everything it made, system packages aside. When the MapBarber folder is not writable (installed for everybody), each user's build goes to `~/.cache/mapbarber-cpp`.

The build also makes `build/app/mapbarber-cli` (the command line without Qt) and `build/app/mapbarber-mcp` (the MCP server, see [Auto-Labeling with MCP](Auto-Labeling-with-MCP)).

## Optional
| Feature | Needs |
|---|---|
| LAZ files | LASzip (`liblaszip-dev`, `laszip-devel` or `laszip`); the script installs it when it can. Without it LAZ files are refused with a reason; LAS files and all else work |

## Build by hand
```bash
cmake --preset release && cmake --build --preset release
```
Needs g++ 11 or later (C++20), CMake 3.22 (3.25 for the presets), Eigen, nlohmann-json, zlib, LZ4 and zstd; Qt 6.2 and OpenGL 3.3 for the window; Catch2 3 and liboctomap for the tests.

## Updating
`git pull`, then start MapBarber with `./mapbarber.sh` again: it rebuilds when the sources changed. A running window keeps the program it started with, so close it first. When you use MCP, restart your assistant too, so that it reads the new tool list.
