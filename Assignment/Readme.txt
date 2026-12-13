# Custom ESP32-S3 + MPU-6050 Board

Assignment: Electronics Engineering Intern (Fettle)
Author: Manideep Kolluri
Tool: KiCad 10 (project file: `Assignment.kicad_pro`)

## 1. Overview

A minimal custom board built around the ESP32-S3-MINI-1 module and the MPU-6050 motion sensor.
It meets the four objectives in the brief:

| Objective | How the board does it |
|---|---|
| Upload code over the Type-C port | The ESP32-S3 has built-in USB, so the Type-C port is wired directly to its USB pins. No USB-to-UART chip is needed. |
| Power from Type-C or an external battery | A diode and a P-MOSFET pick the source automatically. An AP2112K-3.3 regulator makes the 3.3 V supply. |
| MPU-6050 integration | Connected over I2C, with pull-ups and the supply capacitors its datasheet asks for. |
| Essential parts only | 24 components. No USB-UART chip, no battery charger and no extra LEDs. |

## 2. Circuit blocks

1. **USB Type-C connector (P1, R1, R2).** Brings in 5 V and the USB data lines. R1 and R2 (5.1 kOhm) on the CC pins tell the USB host to supply 5 V.
2. **Power source selection (D1, Q1, R3, J1).**
   - USB present: D1 passes VBUS to the supply line. Q1's gate sees VBUS, so Q1 is off and the battery is isolated.
   - USB absent: R3 pulls Q1's gate low, so Q1 turns on and the battery on J1 powers the board.
   - D1 stops battery current flowing back into the USB port.
3. **3.3 V regulator (U1 AP2112K-3.3, C1, C2).** Produces the 3.3 V rail from either source.
4. **ESP32-S3 microcontroller (U2, C4, C5).** Main controller with its decoupling capacitors.
5. **Reset and boot (R6, C3, SW1, SW2).** SW1 resets the chip. SW2 pulls IO0 low for upload mode. R6 and C3 on the EN pin give a clean power-up reset.
6. **MPU-6050 motion sensor (U3, R4, R5, C6, C7, C8, C9).** I2C sensor with pull-ups (R4, R5) and decoupling (C6, C7, C8, C9).

## 3. Pin connections

| Signal | ESP32-S3 pin | Connected to |
|---|---|---|
| USB D- | USB_D- (native USB) | P1 D- |
| USB D+ | USB_D+ (native USB) | P1 D+ |
| BOOT | IO0 | SW2 to GND |
| Reset | EN | SW1 to GND, R6 pull-up, C3 |
| I2C SDA | IO8 | MPU-6050 SDA (24), R4 pull-up |
| I2C SCL | IO9 | MPU-6050 SCL (23), R5 pull-up |
| Interrupt | IO10 | MPU-6050 INT (12) |

MPU-6050 I2C address: 0x68 (AD0 tied to GND). All other ESP32 pins are unused and marked no-connect.

## 4. Power

- **USB:** 5 V from the Type-C port, through D1 (SS14), to the regulator input.
- **Battery:** connect an external battery to J1. Pin 1 is positive (+), pin 2 is ground (-). Use roughly 3.6 V to 5.5 V (for example a single Li-ion cell).
- **Regulator:** AP2112K-3.3, 3.3 V output.
- **Note:** this board does not charge the battery. Use a protected cell or charge it externally.

## 5. How to upload code

1. Connect the Type-C cable to the computer.
2. Hold **BOOT**, tap **RESET**, then release **BOOT**. The ESP32-S3 appears as a USB device.
3. Upload from the Arduino IDE, ESP-IDF or `esptool`.

## 6. PCB

- Size: **[37.70] mm x [31.40] mm** (from Board Statistics)
- Layers: 2, 1.6 mm thick
- Components: 24 (23 SMD, 1 through-hole), placed on both sides
- Minimum track width and clearance: 0.2 mm, minimum drill 0.3 mm
- Ground copper pour on both layers
- The ESP32 antenna area has no copper and no parts, following the module datasheet
- Design rules check: 0 errors. Electrical rules check: 0 errors.

## 7. Files

| File or folder | Contents |
|---|---|
| `Assignment.kicad_sch` / PDF | Schematic |
| `Assignment.kicad_pcb` | PCB layout |
| `gerbers/` (zip) | Gerber and drill files |
| `BOM.csv` | Bill of materials |
| `images/` | PCB top, bottom and 3D screenshots |

## 8. Bill of materials (summary)

| Qty | Reference | Value |
|---|---|---|
| 1 | U2 | ESP32-S3-MINI-1 |
| 1 | U3 | MPU-6050 |
| 1 | U1 | AP2112K-3.3 |
| 1 | Q1 | P-channel MOSFET (SOT-23) |
| 1 | D1 | SS14 Schottky diode |
| 1 | P1 | USB Type-C receptacle |
| 1 | J1 | 2-pin battery connector |
| 2 | SW1, SW2 | SMD tactile switch |
| 2 | R1, R2 | 5.1 kOhm |
| 1 | R3 | 100 kOhm |
| 2 | R4, R5 | 4.7 kOhm |
| 1 | R6 | 10 kOhm |
| 3 | C1, C2, C4 | 10 uF |
| 3 | C5, C6, C8 | 0.1 uF |
| 1 | C3 | 1 uF |
| 1 | C7 | 10 nF |
| 1 | C9 | 2.2 nF |

## 9. Notes and limitations

- The board is designed and checked in KiCad only. It has not been fabricated or tested.
- The schematic and layout follow the datasheets of the chosen parts. Check footprints against the exact parts you buy.
- No battery charging circuit is included, as the brief asks for essential parts only.