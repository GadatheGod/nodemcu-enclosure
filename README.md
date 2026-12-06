# NodeMCU ESP8266 Enclosure (LoLin V3)

A two-part, screw-fastened 3D-printable enclosure for the **LoLin NodeMCU ESP8266** development board (58 × 32 mm), designed as a parametric SolidCraft model with 4-corner mounting, board retention ribs, vent slots, a USB cutout and an engraved lid.

![Isometric render](docs/render_iso.png)

## Design summary

| Feature | Details |
|---|---|
| Base | 73.24 × 37.08 × 11.18 mm outer, 2.03 mm walls/floor, cavity 69.18 × 33.02 × 9.14 mm, rounded corners R1.52 |
| Corner posts | 4 × ⌀4.06 posts at the cavity corners, full interior height, ⌀1.6 × 6.35 pilot holes for M2 self-tapping screws, filleted rims |
| Board standoffs | 2 × ⌀5.08 × 3.05 mm lifting the PCB 3 mm off the floor, filleted tops |
| Retention ribs | 2 end ribs (1.5 mm thick, 20 mm wide) react USB plug push/pull in X; 4 side pads (0.4 mm proud) kill Y rattle with ~0.11 mm sliding clearance |
| USB cutout | 10.67 × 4.57 mm in the −X wall, top edge aligned with the micro-USB port |
| Vents | 4 vertical slots (2.03 × 5.08 mm) through both long walls + 3 slots in the antenna-end wall |
| Lid | 73.24 × 37.08 × 2.03 mm, rounded corners, 4 countersunk holes (⌀2.29 thru, ⌀4.06 × 90° c'sink), "NODEMCU" engraved 0.51 mm deep, centered |
| Mock bodies | 4 screws (countersunk head + ⌀2 shank), PCB board, ESP-12 can, micro-USB, both 15-pin rows — for fit visualization only |

## Board reference

- LoLin NodeMCU (ESP-12): **58 × 32 × 1.6 mm** (some specs list 31 mm width; the 32 mm value adds ~1 mm of slop)
- Pin pitch 2.54 mm, rows spaced 27.94 mm, 15 pins per row
- Micro-USB on one short edge, ESP-12 module/antenna at the opposite end

## Hardware

- 4 × M2 self-tapping screws, ~6 mm long, into the ⌀1.6 mm pilot holes
- Printed in PLA; screws are the only non-printed parts

## Print notes

- Base prints floor-down, lid prints top-face-down as modeled (engraving faces up) — both are laid out side by side, no supports needed
- The side-pad clearance is a sliding fit: if your printer runs tight, raise the `ribP` parameter to 0.3 mm for more play
- Board is assumed to be bare (no tall female headers); with headers, increase `intH`

## Parametric model

The design is fully parametric (32 named parameters drive all geometry). Key parameters:

| Parameter | Value | Meaning |
|---|---|---|
| `boardL` / `boardW` | 58 / 32 mm | PCB footprint |
| `clr` | 0.508 mm | clearance per side |
| `wall` = `baseT` = `lidT` | 2.032 mm | wall / floor / lid thickness |
| `intH` | 9.144 mm | interior cavity height |
| `standH` | 3.048 mm | standoff height |
| `postX` / `postY` | 32.048 / 13.968 mm | corner post positions |
| `pilotD` / `pilotDepth` | 1.60 / 6.35 mm | screw pilot holes |
| `usbW` / `usbH` | 10.668 / 4.572 mm | USB cutout |
| `ribT` / `ribP` | 1.5 / 0.4 mm | retention rib thickness / pad protrusion |
| `txtH` / `engraveD` | 3.81 / 0.508 mm | lid text height / engraving depth |

Final verified geometry: 19,868.72 mm³, 11 closed bodies, all build stages checked against hand-computed analytic volumes.

## Materials & colors

| Body | Material | Color |
|---|---|---|
| Base | PLA | Graphite `#263238` |
| Lid | PLA | Teal `#00897b` |
| PCB board | FR-4 (custom, ρ = 1.9 g/cm³) | Green `#0b6e3a` |
| ESP can / USB | — | Silver / blue-grey |
| Pin rows | — | Gold `#c9a227` |
| Screws | Steel | Steel grey `#9e9e9e` |

## 2D drawing

An A3 third-angle part drawing (front, top, right projected views + iso pictorial, exact dimensions, title block) is included in the design. See `docs/drawing.png`.

## Files

- `nodemcu_enclosure.sc` — SolidCraft parametric design (solid model, materials, colors, drawing)
- `docs/render_iso.png` — isometric render
- `docs/drawing.png` — 2D drawing sheet export

## Credits

Designed in [SolidCraft](https://github.com/storytold/solidcraft). Feature set originally derived from a D1 mini enclosure design, re-planned for the larger NodeMCU board with 4-corner mounting.