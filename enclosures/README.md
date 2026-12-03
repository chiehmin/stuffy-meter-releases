# Stuffy Meter 3D-Printable Enclosures (USB 3.2.8 / Battery 4.1.10)

Each hardware variant has its own folder containing a snap-fit **base** and two **lid** options.

## Folders

| Folder | Hardware Edition | Files |
| --- | --- | --- |
| `usb/` | **USB edition** (board rev `3.2`) | `stuffy_meter_usb_{base,lid,lid_plain}.stl` |
| `battery/` | **Battery edition** (board rev `4.1`, stock upright display board) | `stuffy_meter_battery_{base,lid,lid_plain}.stl` |
| `battery-msp1141/` | **Battery edition** (board rev `4.1` + off-the-shelf **MSP1141** 8-pin 1.14" IPS module) | `stuffy_meter_battery_msp1141_{base,lid,lid_plain}.stl` |

## Which Lid Should I Print?

- **`*_lid.stl` (labeled):** includes the `MODE` button label and `↻` restart pinhole icon — best for SLA/resin, MJF/SLS, or smooth build plates.
- **`*_lid_plain.stl` (plain):** smooth, unlabeled exterior roof — recommended for home FDM printers on textured PEI build plates.

## Print Settings

- **Orientation:** Print `*_base.stl` upright (floor flat on bed) and `*_lid*.stl` inverted (exterior roof flat on bed).
- **Supports:** None required (all overhangs are <= 45° and bridges are short).
- **Layer height & material:** 0.20 mm layer height, 2–3 perimeters, PLA or PETG.

## Battery Edition (`battery-msp1141/`) Notes

- Fits an off-the-shelf **MSP1141** 1.14" 135×240 ST7789V 8-pin landscape IPS module (`30.4 × 28.0 mm`) plugged into main-board header `J2` pins 1–8 (`GND` to `BLK`), rotated 180° in-plane so the 8-pin header sits at the bottom.
- Enable **Display flip (180°)** in **Web Dashboard → Settings → Display** so the screen renders right-side up.

## Documentation

- [Quickstart (English)](https://github.com/chiehmin/stuffy-meter-releases/wiki/Quickstart)
- [快速入門指南 (繁體中文)](https://github.com/chiehmin/stuffy-meter-releases/wiki/快速入門指南)
