Ruggedized Hardware Log Project 01 Protected 3.3V LDO and RC Filtered Tap Rev 1.0

Author: Sai Siddhartha Myneni
Series: Ruggedized Hardware Log Building defense grade PCB fundamentals from first principles

Overview
A compact 2 layer 1 oz copper 3.3V linear regulator module named 3.3V LDO Rev 1.0 built in KiCad 10. It takes a noisy DC barrel jack input and delivers a protected stable and filtered 3.3V rail with dedicated probe pads and an RC filtered analog tap. Rather than jumping straight to complex multi layer boards, this first build enforces core reliability habits including input protection first, solid ground plane continuity, thermal via stitching, 45 degree routing discipline, and clean silkscreen labeling.

Key Features
Input Protection: 500 mA PTC resettable fuse F1, SMAJ12A TVS diode D1 for transients, and 1N5819 reverse polarity Schottky diode D2 placed directly at the DC barrel jack J1.
Regulation and Decoupling: AMS1117-3.3 LDO U1 with 10 uF input bulk C1, 22 uF output bulk C2, and 100 nF high frequency bypass C3 ceramic capacitors.
Signal Conditioning: RC low pass filter tap with R1 1 kOhm and C4 100 nF, cutoff around 1.59 kHz, routed to OUT on header J2.
Status and Testability: Dedicated VIN TEST, 3V3 TEST, and GND TEST probe pads plus a 3.3V power indicator LED D3 and R2 1 kOhm.
PCB Discipline: Uninterrupted bottom ground plane, perimeter ground via stitching, thermal vias around U1 tab, 45 degree routing, and rounded board edges.

Bill of Materials
J1: DC barrel jack horizontal, power input, Connector BarrelJack BarrelJack Horizontal
F1: PTC resettable fuse 500 mA, overcurrent trip, Fuse Fuse 1206 3216Metric
D1: SMAJ12A TVS diode unidirectional, voltage spike clamp, Diode SMD D SMA
D2: 1N5819 Schottky diode, reverse polarity protection, Diode SMD D SMA
U1: AMS1117-3.3 3.3V LDO, linear voltage regulator, Package TO SOT SMD SOT-223-3 TabPin2
C1: 10 uF 25V ceramic, input bulk capacitor, Capacitor SMD C 0805 2012Metric
C2: 22 uF 10V ceramic, LDO output stability, Capacitor SMD C 0805 2012Metric
C3: 100 nF 50V ceramic, high frequency bypass, Capacitor SMD C 0805 2012Metric
R1: 1 kOhm 0805, RC filter resistor, Resistor SMD R 0805 2012Metric
C4: 100 nF 50V ceramic, RC filter capacitor, Capacitor SMD C 0805 2012Metric
R2: 1 kOhm 0805, LED current limiting resistor, Resistor SMD R 0805 2012Metric
D3: Green LED 0805, 3.3V rail indicator, LED SMD LED 0805 2012Metric
J2: 1x3 pin header 2.54 mm, 3V3 GND OUT, Connector PinHeader 2.54mm PinHeader 1x03 P2.54mm Vertical
TP1 to TP3: Test points VIN 3V3 GND, bench probing, TestPoint TestPoint Pad D1.5mm
H1 to H4: 4x M3 mounting holes, mechanical mounting, MountingHole MountingHole 3.2mm M3

Key Design Calculations
RC Low Pass Filter Cutoff: fc equals 1 divided by 2 pi R C, which is about 1.59 kHz for 1000 Ohm and 100 nF.
LDO Thermal Dissipation: P equals Vin minus Vout times Iload. At 5 V in and 200 mA load, power is about 0.34 W, which is safe on 2 layer 1 oz copper with stitching vias around U1 tab. Keep sustained loads low when testing at higher input voltages such as 12 V.

Layout and Verification Checklist
Left to right power flow from J1 to F1 to D1 and D2 to C1 to U1 to C2 and C3 to J2.
Solid bottom ground copper pour with perimeter and U1 thermal via stitching.
Cleared unrouted ratsnest on U1 tab with 3V3 connected directly to C2 and J2.
Silkscreen labels cleared off component bodies D2, U1, and J2 plus 3.3V LDO Rev 1.0 board ID.
Passed ERC and DRC with 0 unrouted nets.

Repository Structure
01 Protected 3V3 LDO folder containing kicad, gerbers, images, and README.md.
kicad folder: project, schematic, and pcb files.
gerbers folder: zipped Gerbers and drill files.
images folder: 3d render, pcb layout, schematic, and ssm logo files.

Renders
3D Render: images 3d render.png
PCB Layout: images pcb layout.png
Schematic: images schematic.png