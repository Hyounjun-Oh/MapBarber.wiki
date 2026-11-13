# Installation

## Requirements
- Python 3.10 or newer
- A desktop session: X11, or Wayland through XWayland (the start script chooses it)
- About 500 MB for NumPy, SciPy, VTK and PySide6

## Run from source (recommended)
```bash
git clone https://github.com/Hyounjun-Oh/MapBarber.git
cd MapBarber
./mapbarber.sh                                   # empty window — drop maps onto it
./mapbarber.sh demo/office_octomap.bt            # or open files, one tab each
```
The first run creates a private virtual environment in `.venv/` and installs the dependencies; later runs start at once.

## Install with pip
```bash
pip install .                 # installs the `mapbarber` command
pip install ".[las]"          # also LAS / LAZ support (laspy + lazrs)
```

## Optional
| Feature | Needs |
|---|---|
| LAS / LAZ files | `pip install "laspy[lazrs]"` (otherwise these two formats are refused with a hint) |
| Other Qt bindings | `MAPBARBER_QT=PySide2` or `MAPBARBER_QT=PyQt5` (PyQt5 is GPL-3.0) |

## Updating
`git pull`, then restart MapBarber. A running window keeps the code it started with, so close it before testing a new version.
