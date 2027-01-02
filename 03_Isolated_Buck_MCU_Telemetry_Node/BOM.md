# Bill of Materials — Isolated Buck/MCU Telemetry Node (Rev 1.0)

**Board Size:** `80.0 × 60.0 mm` | **Stackup:** 2-layer, `1.6 mm` FR-4, `1 oz` copper | **CAD:** KiCad 10

| Ref Des | Qty | Value / Part Number | Footprint (KiCad 10) | Functional Role |
| :--- | :---: | :--- | :--- | :--- |
| `C1, C2` | 2 | `22 µF` | `Capacitor_SMD:C_1210_3225Metric` | Buck converter (`U2`) input bulk/bypass caps |
| `C3, C4` | 2 | `22 µF` | `Capacitor_SMD:C_1206_3216Metric` | Buck converter (`U2`) `3V3` output filter caps |
| `C5` | 1 | `22 µF` | `Capacitor_SMD:C_1206_3216Metric` | Analog LDO (`U3`) `VDDA` output cap |
| `C6` | 1 | `100 nF` | `Capacitor_SMD:C_0805_2012Metric` | Buck converter (`U2`) `BOOT` strap cap |
| `C7` | 1 | `100 nF` | `Capacitor_SMD:C_0805_2012Metric` | `VDDA` high-frequency decoupling cap |
| `C8` | 1 | `100 nF` | `Capacitor_SMD:C_0805_2012Metric` | Clock oscillator (`Y1`) bypass cap |
| `C9–C13` | 5 | `100 nF` | `Capacitor_SMD:C_0805_2012Metric` | `STM32H750VBTx` `VDD`/`VBAT` per-pin decoupling |
| `C14, C15` | 2 | `2.2 µF` | `Capacitor_SMD:C_0805_2012Metric` | `STM32H750VBTx` `VCAP` core regulator caps |
| `C16` | 1 | `1 µF` | `Capacitor_SMD:C_0805_2012Metric` | `VDDA` bulk local decoupling cap |
| `C17` | 1 | `100 nF` | `Capacitor_SMD:C_0805_2012Metric` | CAN transceiver (`U4`) `VCC` bypass cap |
| `D1` | 1 | `BAT54S` | `Package_TO_SOT_SMD:SOT-23` | Dual Schottky clamp on `PA0` analog sense node |
| `D2` | 1 | `SMBJ15A` | `Diode_SMD:D_SMB` | Input `12V`/`VIN` transient voltage suppressor (TVS) |
| `D3` | 1 | `SMBJ15A` | `Diode_SMD:D_SMB` | CAN bus (`CANH`/`CANL`) surge clamp TVS |
| `H1–H4` | 4 | `MountingHole` | `MountingHole:MountingHole_3.2mm_M3_Pad` | M3 corner mounting pads (`5.5 mm` keep-out) |
| `J1` | 1 | `Screw_Terminal_01x02` | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-2-5.08_1x02_P5.08mm_Horizontal` | `12V`/`VIN` and `GND` power input terminal |
| `J2` | 1 | `Screw_Terminal_01x03` | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-3-5.08_1x03_P5.08mm_Horizontal` | `CANH`, `CANL`, `GND` bus interface terminal |
| `J3` | 1 | `Conn_02x05_Counter_Clockwise` | `Connector_IDC:IDC-Header_2x05_P2.54mm_Vertical` | `2×5` SWD debug & programming header |
| `J4` | 1 | `Conn_01x02` | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | Selectable CAN termination jumper |
| `L1` | 1 | `10 µH` | `Inductor_SMD:L_Bourns_SRN8040TA` | Buck converter (`U2`) power inductor |
| `R2` | 1 | `10 kΩ` | `Resistor_SMD:R_0805_2012Metric` | CAN transceiver (`U4`) slope control resistor (`Rs`) |
| `R3` | 1 | `10 kΩ` | `Resistor_SMD:R_0805_2012Metric` | `STM32H750VBTx` `BOOT0` pull-down resistor |
| `R4` | 1 | `100 kΩ` | `Resistor_SMD:R_0805_2012Metric` | Buck (`U2`) `EN` divider top resistor |
| `R5` | 1 | `13 kΩ` | `Resistor_SMD:R_0805_2012Metric` | Buck (`U2`) `EN` divider bottom resistor |
| `R6` | 1 | `120 Ω` | `Resistor_SMD:R_0805_2012Metric` | CAN bus differential termination resistor |
| `RFB1` | 1 | `47 kΩ` | `Resistor_SMD:R_0805_2012Metric` | Buck (`U2`) feedback divider top resistor |
| `RFB2` | 1 | `10 kΩ` | `Resistor_SMD:R_0805_2012Metric` | Buck (`U2`) feedback divider bottom resistor |
| `U1` | 1 | `STM32H750VBTx` | `Package_QFP:LQFP-100_14x14mm_P0.5mm` | Main telemetry MCU core |
| `U2` | 1 | `TPS54302` | `Package_TO_SOT_SMD:SOT-23-6` | Synchronous buck regulator (`12V` → `3V3`) |
| `U3` | 1 | `TPS7A0533PDBV` | `Package_TO_SOT_SMD:SOT-23-5` | Low-noise LDO for isolated `VDDA` rail |
| `U4` | 1 | `SN65HVD230` | `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm` | 3.3V CAN bus transceiver |
| `Y1` | 1 | `MAX7375AXR805` | `Package_TO_SOT_SMD:SOT-323_SC-70` | Silicon oscillator clock source (`OSC_IN`) |

## Engineering Notes
- **TVS Sizing (`D2`):** `SMBJ15A` is sized for a nominal `12 V` DC bus. If operating up to `24 V` DC, substitute an `SMBJ24A` (or higher standoff TVS) to prevent premature clamping.
- **Capacitor Voltage Ratings:** Select `C1, C2` (`22 µF`, `1210`) with voltage rating ≥ `25 V`–`35 V` for `12 V` input (or ≥ `50 V` for `24 V` input) to account for DC-bias derating.