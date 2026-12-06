================================================================================
4-LAYER ARDUINO UNO-STYLE PCB DESIGN (ATmega328P-A)
Mastering KiCad - Non-Graded Optional Project
================================================================================

1. PROJECT OVERVIEW
--------------------------------------------------------------------------------
This project presents the complete design of a 4-layer Printed Circuit Board
(PCB) inspired by the Arduino Uno, built around the ATmega328P-A (TQFP-32)
microcontroller using KiCad 9.0.7.

The workflow covers all required stages:
- Modular hierarchical schematic capture
- Component annotation, value assignment, and footprint assignment
- Electrical Rules Check (ERC)
- 4-layer board stackup configuration, design constraints, and net classes
- Component placement, signal routing, internal ground/power planes, and DRC
- Generation of manufacturing outputs (Gerber, BoM, and Schematic PDF)


2. DESIGN DOCUMENTATION & SCREENSHOT DESCRIPTIONS
--------------------------------------------------------------------------------

[A] Hierarchical Schematic (arduinouno.pdf)
The schematic is organized into a root sheet linking three modular hierarchical
sub-sheets for clarity and maintainability:
- circuit_alim: Handles the power supply stage, taking a +9V DC input (J1)
  through a protection diode (D1) into an LM1117DT-5.0 linear regulator (U1)
  to generate the +5VD digital rail with filtering capacitors and a power LED
  (D2). A ferrite bead (FB1) isolates and filters the +5VA analog supply rail.
- Circuit_mcu: Contains the ATmega328P-A microcontroller (U2), decoupling
  capacitors, a 16 MHz crystal oscillator (Y1, C11, C12, R3), a manual reset
  circuit (SW1, R2, C20), and a 0-ohm resistor (R4) providing a single-point
  connection between digital ground (GNDD) and analog ground (GNDA).
- pins: Groups all external interfaces—including the 15-pin GPIO header (J8),
  the AVR-ISP-6 programming header (J2), the 4-pin USB-Serial header, and the
  dedicated ADC6/ADC7 analog header (J4)—along with four fiducial markers
  (FID1–FID4) and four mounting holes (H1–H4).

[B] Complete 4-Layer PCB View (arduino_all_layers.jpg)
This screenshot displays the fully routed 4-layer board with all layers active
(F.Cu, In1.Cu, In2.Cu, B.Cu, silkscreen, and Edge.Cuts). The layout features
four corner mounting holes tied to ground and fiducial markers for automated
assembly. Component placement is optimized for signal integrity: the
ATmega328P-A (U2) is centrally positioned to balance trace lengths, the power
regulation stage (J1, D1, U1) is grouped on the right away from sensitive
analog and clock lines, and all headers (USB-Serial, ISP, GPIO, ADC) are
clearly labeled and easily accessible.

[C] Outer Signal Layers - Top & Bottom (top_and_bottom_copper_signal.jpg)
This view isolates the two outer signal layers—Top Copper (F.Cu in red) and
Bottom Copper (B.Cu in blue)—with internal planes hidden to highlight routing
topology. Digital I/O, clock, UART, and ISP signals are routed cleanly using
45-degree bends and minimal vias. Power traces near the barrel jack and voltage
regulator use wider track widths for current handling, while decoupling
capacitors and the 16 MHz crystal are placed as close as possible to the MCU
pins to minimize parasitic inductance.

[D] Internal Ground Plane (ground_couche.jpg)
This screenshot illustrates the dedicated internal ground layer (In1.Cu),
designed as a continuous copper pour to provide a low-impedance return path
and electromagnetic shielding for outer-layer signals. A clean split isolates
the main digital ground plane (GNDD) from a dedicated analog ground island
(GNDA) servicing the ADC6/ADC7 pins and analog filtering components, preventing
digital switching noise from coupling into analog measurements.

[E] Internal Power Plane (vcc_couche.jpg)
This view shows the second internal layer (In2.Cu), dedicated to power rail
distribution via partitioned copper zones. The primary +5VD plane supplies
stable digital power across the board with minimal voltage drop. Two isolated
zones complete this layer: a +9VD input zone connecting the DC jack, protection
diode, and regulator input, and a filtered +5VA analog power zone directly
aligned with the analog section for optimal coupling with the underlying ground
plane.

[F] Design & Electrical Verification (DRC.jpg)
This screenshot confirms the electrical integrity of the project, showing
0 errors in the verification report. All nets are properly connected, power
flags are in place, and the board meets the configured design constraints,
confirming readiness for fabrication output generation.


3. PROJECT DIRECTORY STRUCTURE
--------------------------------------------------------------------------------
/fab
  ├── /gerber      -> Zipped Gerber and drill files ready for manufacturing
  ├── /BoM         -> Bill of Materials
  └── /schematics  -> Exported PDF of the complete hierarchical schematic
/ReadMe.txt        -> Project documentation and screenshot descriptions