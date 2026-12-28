# Pi Zero 2 W VESA mount

A single-screw holder for a Raspberry Pi Zero 2 W in a Flirc Zero case. The holder hangs from one unused VESA insert on the back of a TV, with the ports facing down.

![Flirc case seated in the holder](images/assembly.png)

[3MF](print/Pi%20VESA.3mf) · [STL](print/Pi%20VESA.stl) · [Editable Blender model](source/Pi%20VESA.blend) · [Empty bracket](images/bracket.png)

## Fit and printing

The rails reuse the **72.6 mm** opening physically tested on the [outlet mount](https://github.com/feenx/blink-pi-zero-outlet-mount). A [small test piece](tests/flirc-72.6mm.stl) is included. The assembled TV installation has not been physically tested.

Print either model file at 100%, flat back on the bed. The PETG slicing setup used a 0.4 mm nozzle, 0.20 mm layers, three walls, 15% gyroid infill and no supports. The bracket measures approximately 81.5 × 75.4 × 20.3 mm.

The first Blender scene shows the reference case. Use the second scene to export the bracket alone.

## Installation

1. Check the TV manual for the thread size, permitted insertion depth and any required spacers. The tab is 3.6 mm thick with a 6.8 mm clearance hole. Account for the tab, washer and spacers when choosing screw length.
2. With the bracket off the TV, depress the release catch and slide the case down to the three stops. Confirm that the catch returns above the case.
3. Fasten the tab at an unused insert with a suitable flat washer. Keep vents clear and leave slack in the cables. The bracket carries only the Pi and case. Keep it separate from hardware supporting the TV.
