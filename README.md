# pcb_maker — Desktop CNC Machine (MitCAD)

Parametric 3D CAD design files for a desktop PCB/engraving CNC machine built in **MitCAD**, using 2020/2040/2060 V-slot aluminium extrusions, MGN12H linear rails, 6 mm aluminium plates, and NEMA 17 stepper motors.

## Part Files

| File | Description | Key Dimensions / Variables |
| :--- | :--- | :--- |
| `2020.mitcad` | 2020 V-slot aluminium extrusion | `20 × 20 mm`, `ø4.2 mm` center bore, `length` variable (`100 mm`) |
| `2040.mitcad` | 2040 V-slot aluminium extrusion | `40 × 20 mm`, `2 × ø4.2 mm` bores, `length` variable (`100 mm`) |
| `2060.mitcad` | 2060 V-slot aluminium extrusion | `60 × 20 mm`, `3 × ø4.2 mm` bores, `length` variable (`100 mm`) |
| `MGN12H.mitcad` | MGN12 linear rail & MGN12H carriage | `12 × 8 mm` rail (`25 mm` pitch, `length = 200 mm`), `45.4 × 27 mm` carriage (`20 × 20 mm` M3 grid) |
| `nema_17_stepper.mitcad` | NEMA 17 stepper motor | `42.3 × 42.3 mm`, `ø22 mm` pilot, `ø5 mm` shaft, `31 × 31 mm` M3 holes, `length = 40 mm` |
| `608ZZ.mitcad` | 608ZZ ball bearing | `22 mm` OD × `8 mm` ID × `7 mm` width (`width` variable) |
| `Front_Panels.mitcad` | Front base plate (`6 mm` aluminium) | `340 × 40 × 6 mm`, `608ZZ` bearing bore (`ø22 mm`), `2040` & `2020` Y-rail mounts |
| `RearPanel_Motor.mitcad` | Rear base plate (`6 mm` aluminium) | `340 × 40 × 6 mm`, NEMA 17 mount, `2040` & `2020` Y-rail mounts |
| `Side_Left_Plate.mitcad` | Left gantry side plate (`6 mm` aluminium) | `100 × 220 × 6 mm`, `4 × M5` (`2040`), `3 × M5` (`2060`), `608ZZ` bearing bore |
| `Side_Right_Panel.mitcad` | Right gantry side plate (`6 mm` aluminium) | `100 × 220 × 6 mm`, `4 × M5` (`2040`), `3 × M5` (`2060`), NEMA 17 mount |

## Core Architecture

- **Base Frame:** Two `2040` outer rails (`300 mm`) + two `2020` inner Y-rails (`300 mm`) with `MGN12H` linear rails on top, joined by `6 mm` front and rear plates (`340 mm` wide).
- **Gantry:** Left (bearing) and right (NEMA 17) `6 mm` side plates bolted to the `2040` base rails, carrying a `2060` X-axis beam with an `MGN12H` linear rail.
- **Coordinate Convention:** Sketches are oriented upright on the `xz` front plane (`+Z` up) with `dof = 0` (fully constrained).
