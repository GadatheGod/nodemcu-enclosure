# NodeMCU ESP8266 Enclosure (LoLin V3)

A fully parametric, 3D-print-ready enclosure for the LoLin NodeMCU (ESP-12,
ESP8266), designed in [SolidCraft](https://getartcraft.com/apps/solidcraft)
and driven end-to-end by a local LLM over MCP (see
[Designed by a local LLM](#designed-by-a-local-llm)).


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2374555e-c337-4ab7-b3a5-dd8b4da61d8d" />


![drawing](docs/drawing.png)

## Parts

| File | Description |
|---|---|
| `nodemcu_enclosure.sc` | Parametric SolidCraft design (base + lid + PCB reference + screw models) |
| `nodemcu_base.stl` | Base — print as modeled, no supports |
| `nodemcu_lid.stl` | Lid with countersunk screw holes and engraved "NODEMCU" |

## Specifications

Designed against web-sourced board dimensions (LoLin NodeMCU V3 / ESP-12):

| Property | Value |
|---|---|
| PCB | 58 × 32 mm, 1.6 mm thick |
| Outer size | 73.24 × 37.08 × 11.18 mm |
| Wall / floor / lid | 2.03 mm |
| Corner radius | 1.52 mm on base and lid |
| Standoffs | 2 × Ø5.08 mm × 3.05 mm tall, tops radiused 0.4 mm |
| Screw posts | 4 × Ø4.06 mm at the cavity corners (±32.05, ±13.97), 0.5 mm gap to walls, radiused rims |
| Pilot holes | Ø1.6 mm × 6.35 mm deep — self-tap for M2 |
| Retention ribs | 2 end ribs (1.5 mm × 20 mm, board-top height) + 4 side pads (0.4 mm proud) |
| USB opening | 10.67 × 4.57 mm, top edge aligned with the micro-USB port |
| Vents | 2.03 × 5.08 mm slots — 4 through both long walls + 3 in the antenna-end wall |
| Lid screws | 4 × M2×6 countersunk (Ø2.29 mm through, Ø4.06 mm × 90° c'sink) |
| Lid text | "NODEMCU" engraved 0.51 mm deep, centered |

### Clearances (verified in-model)

| Check | Value |
|---|---|
| PCB ↔ cavity wall (long / short side) | 0.51 mm / 0.51 mm |
| PCB corner ↔ screw post | ~1.0 mm |
| Board X travel between end ribs | ±0.51 mm |
| Board Y travel in side pads | ~0.22 mm (0.108 mm per side) |
| USB connector ↔ cutout | 0.33 mm sides, top aligned |
| Screw engagement into pilot | ~3.97 mm of 6.35 mm (no bottom-out) |
| Lid seat | flat on wall rim + post tops |

## Bill of materials

- 4 × M2×6 countersunk screws (self-tapping into the PLA/PETG pilots, or
  use heat-set M2 inserts if you prefer — increase `pilotD` accordingly)

## Print settings

- **FDM**, 0.2 mm layers, ≥3 perimeters
- **No supports** — the only sub-45° faces are the vent-slot bridges,
  which bridge cleanly
- Both parts are watertight single bodies; print as modeled (base floor-down,
  lid engraved side up)
- The side pads are a sliding fit: if your printer runs tight, raise `ribP`
  to 0.3 mm for more play
- Board is assumed bare (no tall female headers); with headers, increase `intH`

## Assembly

1. Drop the NodeMCU onto the two standoffs, slides between the side pads and
   between the end ribs.
2. Route the USB cable into the −X opening — the ribs react plug push/pull so
   the board can't walk.
3. Seat the lid on the rim and secure with the four M2×6 countersunk screws.

## Parametric

Every dimension is a named parameter (SolidCraft evaluates `"1 in"` as 25.4 mm
in any length field). Key parameters:

`boardL`, `boardW`, `clr`, `wall`, `baseT`, `lidT`, `intH`, `standX` (10 mm),
`standH`, `standD`, `postX`, `postY`, `postD`, `pilotD`, `pilotDepth`,
`usbW`, `usbH`, `usbBot`, `ventW`, `ventH`, `cornerR`, `lidHoleD`, `csD`,
`txtH`, `engraveD`, `ribT`, `ribP`

Change a parameter and the whole model rebuilds — standoffs, posts, holes,
vents, ribs and cutouts all follow. Verified: `boardL` 58→60→58 rebuilds
cleanly and restores the exact volume (19,868.72 mm³, 11 closed bodies).

## Materials & colors

| Body | Material | Color |
|---|---|---|
| Base / Lid | PLA | graphite / teal |
| PCB board | FR-4 (custom, ρ = 1.9 g/cm³) | green |
| ESP can / USB | — | silver / blue-grey |
| Pin rows | — | gold |
| Screws | Steel | steel grey |

## 2D drawing

An A3 third-angle part drawing (front, top, right projected views + iso
pictorial, exact dimensions, title block) is included in the design file —
see `docs/drawing.png`.

## Designed by a local LLM

This enclosure was designed entirely by **Qwen4-35B-A3B** (a 35B-parameter
MoE model with 3B active parameters, UD-Q4_K_XL quantization) running
**locally via llama.cpp** — no cloud inference involved.

### Capabilities on display

- **MCP tool-calling**: the model drove SolidCraft's parametric CAD kernel
  live over MCP (`batch`, `timeline.roll_to`, `timeline.delete`,
  `solid.fillet`, `sketch.text`, `material.assign`, `appearance.assign`,
  `drawing.*`, `render.*`, …), watching geometry appear in the app window in
  real time.
- **Iterative design from conversation**: 2-screw → 4-corner mounting
  (timeline rolled back and rebuilt in one all-or-nothing batch), then
  retention ribs added on request — each revision volume-verified against
  hand-computed analytic numbers.
- **Self-verification loop**: after every build step the model re-measured
  volumes/bboxes and body counts, inspected topology to confirm rib/pad
  face positions, exported STLs and matplotlib-rendered views for visual
  checks — catching real issues (a coincident-face fuse that swallowed a
  mock body) before sign-off.
- **Full workflow coverage**: research (board dimensions from the web) →
  parametric CAD over MCP → clearance checks → materials & colors →
  progressive render → 2D drawing export → documentation → this repo.
- **Fully local & private**: model weights, inference (llama.cpp), CAD engine
  and analysis all run on one desktop machine. Design data never leaves it.

Agent harness: [OpenCode](https://opencode.ai) (opencode-skills, opencode-tui).
