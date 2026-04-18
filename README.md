# YuniPik Keyboard

YuniPik is a unibody ergonomic keyboard inspired by the Ferris Sweep layout.  
The project focuses on keeping the compact, efficient typing geometry of split designs while improving portability and connection stability with a single-piece frame.

## Highlights

- 34-key and 40-key variants
- Unibody ergonomic layout
- Kailh Choc v1 hotswap support
- Pro Micro-compatible footprint (tested with n!n v2 form factor)
- Optional OLED display
- Optional power switch for wireless builds

## Repository Layout

- `34 keys/`: 34-key version assets (KiCad, Ergogen, and case files)
- `40 keys/`: 40-key version assets (KiCad, Ergogen, and case/media files)
- `*/Kicad/`: PCB projects and manufacturing exports
- `*/Ergogen/`: Ergogen source definitions
- `*/Stl/`: printable enclosure files (where available)

## Getting Started

1. Choose the layout variant (`34 keys` or `40 keys`).
2. Open the corresponding KiCad project in `Kicad/` to review PCB and schematic files.
3. Use the included Gerber archives for fabrication, or regenerate manufacturing files from KiCad.
4. Use the `Ergogen` YAML if you want to modify the plate/geometry workflow.

## Photos

![Unicorny 40-key](40%20keys/40keys.jpg)
![Unicorny 34-key](34%20keys/IMG_0946.jpg)
