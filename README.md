# Dual syringe pump controller

[![Rev 1.0 controller designed by Nguyen: KiCad 3D view of the assembled board](docs/controller.png)](docs/controller.png)

This **ESP32-S3** board controls two bipolar stepper motors independently. Each motor has its own TMC2209 driver and STEP, DIR and enable signals. Both drivers share a UART for configuration. The board accepts a 12 V adapter or a protected 2S Li-ion battery pack.

[PCB layout](#pcb-layout) · [Schematics](#schematics) · [Connector pinouts](#connector-pinouts) · [Build notes](#build-notes)

**Rev 1.0 · Prototype hardware.** This design has not been validated for clinical use or medication delivery.

## PCB layout

[KiCad project](dual_syringe_pump.kicad_pro) · [PCB source](dual_syringe_pump.kicad_pcb) · [Gerbers and drills](dual_syringe_pump_Rev1.0_JLCPCB_Gerbers.zip)

Both copper layers are shown from the component side so you can follow a via between views. The motor connectors sit along the top edge, the power circuitry is on the left, and the ESP32 antenna extends past the bottom edge.

[![Rev 1.0 routing: front copper in red and back copper in blue, both viewed from above](docs/layout.png)](docs/layout.png)

## Schematics

Select any image to view it at full resolution. The source links open the corresponding KiCad sheets.

### 1. Main controller and interfaces

[Main sheet](dual_syringe_pump.kicad_sch) · The ESP32-S3-WROOM-1 (U1) connects to the USB-C port through a CH340C USB-to-serial bridge (U2). This sheet also shows the boot and reset circuit, the AMS1117-3.3 regulator, the display socket, the two encoder headers and the test points.

[![ESP32-S3, USB-C programming, 3.3 V regulation, encoder headers, display and test points](docs/control.png)](docs/control.png)

### 2. Stepper motor drivers

[Driver sheet](stepper.kicad_sch) · U4 and U5 are TMC2209-LA ICs mounted directly on the PCB. Both draw motor power from VSYS. RS1–RS4 are the motor current-sense resistors.

[![Two TMC2209-LA channels with separate motor outputs and shared UART](docs/drivers.png)](docs/drivers.png)

### 3. Battery charger and power paths

[Power sheet](battery_charger.kicad_sch) · The TP5100 (U7) charges the 2S pack. Q4 and Q5 select the adapter or battery path, and J5 connects an external power switch. The MP1584 (U9) steps VSYS down to the 5 V buck rail.

[![12 V input, TP5100 charger, battery sensing, source selection and MP1584 converter](docs/power.png)](docs/power.png)

### 4. Button inputs

[I/O expander sheet](IO_expander.kicad_sch) · The PCF8574T (U8) connects five button inputs to the shared I²C bus. Its interrupt output runs to the ESP32.

[![PCF8574T, interrupt line and J6 button header](docs/io.png)](docs/io.png)

## Connector pinouts

Read each row **from pad 1**, not necessarily from left to right. On J6, pad 1 is on the right when viewed as shown above.

| Connector | Function | Pins in numerical order |
| --- | --- | --- |
| BAT1 | Protected 2S battery | BAT+ (Vbat), BAT− (GND) |
| J5 | External power switch | VSYS, switched-source input from Q4/Q5 |
| Steper_1, Steper_2 | Bipolar motors | OA2, OA1, OB1, OB2 |
| J2, J3 | MT6701 encoder headers | 3V3, GND, NC, SCL, SDA |
| J6 | Buttons | 3V3, GND, P0, P1, P2, P3, P4 |
| screen1 | SPI display | MISO, 3V3, SCK, MOSI, DC, SPI_EN, CS, GND, 3V3 |

J2 and J3 share SCL and SDA. Pin 3 is unconnected on both headers. Check for I²C address conflicts before connecting two encoders.

## Build notes

- **Open the design:** Use KiCad 10 with the [project footprints](dual_syringe_pump.pretty/) and [3D models](3dmodels/) in their original locations. Open the main sheet to navigate the hierarchy.
- **Board:** 70 × 100 mm, two copper layers, 1.6 mm FR-4, 1 oz copper and four M3 mounting holes. The linked ZIP is for bare boards, not assembly.
- **Connector fit:** J2, J3 and J6 use 2.54 mm hole spacing. The XH-style models are scaled illustrations, not proof that 2.50 mm JST XH parts fit. J5 and BAT1 use 3.96 mm spacing.
- **Hand assembly:** For HASL without a stencil, dispense small amounts of paste between exposed thermal vias. Check for solder bridges and test the supply rails before connecting the battery or motors.
- **Bring-up:** Confirm the battery polarity, pack charge-current rating and motor phase-current limits before applying power. A NEMA 17 frame size alone does not specify the winding current.
