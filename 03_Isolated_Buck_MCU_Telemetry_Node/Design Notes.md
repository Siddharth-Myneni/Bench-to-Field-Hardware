# Design Notes — Isolated Buck/MCU Telemetry Node (Rev 1.0)

## 1. Architecture Summary
This board is a compact (`80.0 × 60.0 mm`) telemetry core designed manually in KiCad 10 around a `STM32H750VBTx` microcontroller, a synchronous buck converter (`TPS54302`), an isolated low-noise analog LDO (`TPS7A0533PDBV`), and a ruggedized CAN transceiver (`SN65HVD230`).

## 2. Power Stage Calculations
### Buck Converter (`U2` — `TPS54302`)
- **Output Voltage Feedback:** Using the internal reference $V_{\text{ref}} = 0.596\,\text{V}$, `RFB1` $= 47\,\text{k}\Omega$, and `RFB2` $= 10\,\text{k}\Omega$:
  $$V_{\text{out}} = 0.596 \times \left(1 + \frac{47\,\text{k}\Omega}{10\,\text{k}\Omega}\right) = 3.397\,\text{V}$$
- **Enable Divider (`R4 = 100 kΩ`, `R5 = 13 kΩ`):** Sets the `EN` pin turn-on threshold and keeps `EN` safely within its operating range across the nominal input bus.
- **Switching Loop:** `C1`/`C2` (`22 µF` each), `U2`, `C6` (`100 nF` bootstrap), and `L1` (`10 µH`) are grouped tightly on `F.Cu`. The `SW` copper node is kept compact with no `B.Cu` ground pour directly beneath it to minimize capacitive coupling.

### Analog Supply (`U3` — `TPS7A0533PDBV`)
- Conditions a quiet `VDDA` rail from `3V3` with `C5` (`22 µF`) bulk output capacitance plus local `C7` (`100 nF`) and `C16` (`1 µF`) decoupling directly at `U1` pin 21 (`VDDA`).
- `D1` (`BAT54S`) clamps the `PA0` analog sense node against rail excursions between `GND` and `VDDA`.

## 3. Microcontroller & Clock Core
- **MCU (`U1` — `STM32H750VBTx`):** Rotated `45°` to shorten diagonal fan-out paths to the bottom `J3` SWD header and right-edge `U4` CAN transceiver.
- **Decoupling & VCAP:** Five `100 nF` caps (`C9–C13`) sit beside the `VDD`/`VBAT` quadrants; `C14` and `C15` (`2.2 µF` each) bypass the internal `VCAP` pins (48, 73).
- **Clock (`Y1` — `MAX7375AXR805`):** Placed adjacent to `PH0`/`OSC_IN` with `C8` (`100 nF`) local decoupling and `GND` guard vias.
- **Boot & Debug:** `R3` (`10 kΩ`) pulls `BOOT0` to `GND` for normal flash execution. `J3` provides standard `2×5` SWD (`VTref`, `SWDIO`, `SWCLK`, `SWO`, `NRST`, `GND`).

## 4. CAN Bus Interface
- **Transceiver (`U4` — `SN65HVD230`):** Powered from `3V3` with `C17` (`100 nF`) bypass and `R2` (`10 kΩ`) on `Rs` for controlled edge slew.
- **Protection & Termination:** `D3` (`SMBJ15A`) clamps transients at the `J2` bus entry. `R6` (`120 Ω`) is bridged across `CANH`/`CANL` via the `J4` jumper header so end-of-line termination is user-selectable.

## 5. PCB Layout & Net-Class Rules
- **Outline & Mechanics:** `80.0 × 60.0 mm`, `5.0 mm` corner fillets, four M3 mounting holes (`H1–H4`) with `5.5 mm` copper/courtyard keep-outs.
- **Clearance:** `0.25 mm` global minimum clearance; `0.60 mm` edge-to-copper pullback on `Edge.Cuts`.

| Net Class / Net | Trace Width | Clearance | Via (Pad / Hole) |
| :--- | :---: | :---: | :---: |
| `VIN` | `1.10 mm` | `0.30 mm` | `0.60 / 0.30 mm` |
| `SW` (`F.Cu` polygon) | `1.20 mm` | `0.30 mm` | None |
| `3V3` | `0.75 mm` | `0.25 mm` | `0.60 / 0.30 mm` |
| `VDDA` / `VCAP` | `0.40 mm` / `0.35 mm` | `0.30 mm` / `0.25 mm` | `0.60 / 0.30 mm` |
| `CANH` / `CANL` | `0.28 mm` (`0.22 mm` pair gap) | `0.25 mm` | `0.60 / 0.30 mm` |
| `Default` signals | `0.25 mm` | `0.25 mm` | `0.60 / 0.30 mm` |

- **Ground Plane & Stitching:** Solid `B.Cu` `GND` return plane with 4-spoke thermal relief (`0.35 mm` spokes, `0.25 mm` gap), perimeter `GND` via stitching every `5–6 mm`, and local return vias at decoupling caps, `U2`, `D2`, and `D3`.