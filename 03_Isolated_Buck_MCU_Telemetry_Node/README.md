# Isolated Buck/MCU Telemetry Node (Rev 1.0)

**Dream to Defense Log — Project 03**  
A compact, manually engineered `80 × 60 mm` 2-layer telemetry controller built in **KiCad 10** featuring surge-protected buck power conversion, an isolated low-noise analog rail, an `STM32H750VBTx` core, and a protected CAN bus interface.

## Overview
Boards built for defense and safety telemetry cannot rely on shortcuts, generic reference designs, or auto-generated layouts. Every power rail, transient clamp, and return path on this board was reasoned through and laid out by hand in KiCad 10.

## Key Specifications
- **Form Factor:** `80.0 × 60.0 mm`, 2-layer `1.6 mm` FR-4, `1 oz` copper, `5.0 mm` corner fillets, 4× M3 mounting holes
- **Power Stage:** `12V`/`VIN` input with `SMBJ15A` TVS (`D2`) → `TPS54302` synchronous buck (`U2`) → `3V3` rail
- **Analog Rail:** `TPS7A0533PDBV` low-noise LDO (`U3`) generating isolated `VDDA` + `BAT54S` clamp (`D1`) on `PA0`
- **MCU Core:** `STM32H750VBTx` (`LQFP-100`, rotated `45°` for direct fan-out), `MAX7375AXR805` clock source (`Y1`), `2×5` SWD header (`J3`)
- **CAN Interface:** `SN65HVD230` transceiver (`U4`), `SMBJ15A` surge clamp (`D3`), jumper-selectable `120 Ω` termination (`R6` / `J4`)

## Repository Structure
- `BOM.md` — Complete bill of materials with KiCad 10 footprints and engineering notes
- `DESIGN_NOTES.md` — Power calculations, net-class rules, layout floorplan, and via-stitching notes
- `*.kicad_sch` / `*.kicad_pcb` — KiCad 10 schematic and PCB layout source files (place your project files here)
- `renders/` — 2D layout screenshots and ray-traced 3D renders

## Verification Notes
- Schematic checked with KiCad ERC (`PWR_FLAG`s assigned, local library footprint warnings resolved to built-in KiCad footprints).
- PCB routed manually with net-class rules (`0.25 mm` baseline clearance, `1.10 mm` `VIN`, `F.Cu`-only `SW` node, `0.75 mm` `3V3`, `0.40 mm` `VDDA`, `0.28 mm` `CANH`/`CANL`).
- Remember to verify TVS standoff voltage (`D2`) against your exact maximum input supply before fabrication.

---
*Part of the Dream to Defense engineering portfolio.*