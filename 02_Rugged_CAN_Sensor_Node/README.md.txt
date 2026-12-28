# D2D-02: Rugged CAN-Bus Telemetry & Analog Front-End Node

Part of the **Dream to Defend Log (D2D)** series—a manually reasoned, first-principles hardware portfolio targeting defense-grade PCB engineering standards.

## Overview
- **Board ID:** `D2D-02` (`REV 1.0`)
- **Stackup:** 2-layer, `1 oz` (`35 µm`) copper, `1.6 mm` FR-4
- **Status:** Schematic ERC-clean, PCB layout DRC-clean (0 errors, 0 warnings), 3D & Gerber exports ready (design/verification only; fabrication not performed)

## Key Architecture & Design Choices
- **CAN Transceiver Stage (`U1` — `SN65HVD230`):** `3V3` rail with local `100 nF` decoupling (`C1`), `10 kΩ` slope/control resistor (`R4`), and `120 Ω` termination (`R1`) selectable via `J4` jumper.
- **Bus Protection (`D1` — `SMBJ15A`):** Surge clamping across `CANH`/`CANL` at the `J2` screw terminal edge.
- **Analog Front-End (`U2` — `MCP6002`):** Unity/conditioning buffer on `U2A` with series/filter network (`R2`, `R3`, `C3`, `C4`), `BAT54S` clamp (`D2`) at `FILT_NODE`, and clean `F.Cu` keep-out/rule area around sensitive nodes.
- **Power & Grounding:** `3V3` rail (`0.70 mm` main routing), `B.Cu` `GND` reference plane with 4-spoke thermal relief (`0.35 mm` spokes, `0.25 mm` gap), perimeter/IC stitching vias (`0.60 mm` pad / `0.30 mm` drill), and `0.25 mm` minimum clearance.
- **Mechanical & Silkscreen:** Four `M3` (`3.2 mm`) mounting holes, `TP` test points (`3V3`, `GND`, `CANH`, `AOUT`), clear pin-1 indicators, and `D2D-02 REV 1.0` back-side traceability.

## Verification & Debug Log
- Resolved `U2` DRC clearance violations (`0.20 mm` vs `0.25 mm` rule) by moving to a clean `SOIC-8` footprint/pinout check.
- Reassigned/verified `D1` footprint library mapping and confirmed `CANH`/`CANL` alignment with `J2`.
- Cleared silkscreen overlaps around `J2` terminal housing and deduplicated `AOUT` labels.

## Repository Contents
- `kicad/` — KiCad 10 project, schematic, and board files
- `gerbers/` — Fabrication Gerbers, drill files, and job file
- `images/` — Schematic, layout, and 3D top/bottom renders
- `BOM.csv` — Component bill of materials
- `DESIGN_NOTES.md` — Layout trade-offs and review notes