# Design Review: MiSTeryShield20k RPiPico dual DB9

Reviewed design: [MiSTle-Dev/Boards – misteryshield20k_rpipico_dual_db9](https://github.com/MiSTle-Dev/Boards/tree/main/misteryshield20k_rpipico_dual_db9) (Rev. V1, KiCad 9.0.7, dated 2026-01-25)

**Method:** Manual review of both schematic sheets, a scripted analysis of the IPC netlist (`production/netlist.ipc`), the BOM, the placement file and the PCB file, plus ERC and DRC with `kicad-cli` 9.0.9 (reports in [`reports/`](reports/)).

---

## 🔍 ERC / DRC (kicad-cli 9.0.9)

### DRC: clean ✔️

`kicad-cli pcb drc --schematic-parity --severity-all`

| Check | Result |
|---|---|
| Clearances, shorts, track widths | **0 errors** |
| Unconnected pads | **0** |
| Schematic parity | 1 warning: D1's value field in the layout differs from the schematic (`SMF5.0A (TVS DIODE 5V)`); cosmetic only |
| Silkscreen | 12× silk clipped by solder mask, 4× silk at the board edge (DB9 housings J1/J2 overhang the edge by design); cosmetic only |
| Footprint ≠ library | 60× `lib_footprint_mismatch`, meaning only that the board's footprints differ from the current library version; not an error |

### ERC: no real errors

`kicad-cli sch erc --severity-all` reports 98 errors and 279 warnings. On review, **all** of them are false positives or cosmetic:

| Message | Count | Assessment |
|---|---|---|
| `pin_not_connected` | 78 | All on **U3 (Tang Nano)** and **A1 (Pi Pico)**. These are the red crossed-out reference symbols; the real connections go through sockets J4/J7/J8/J9. False positive. |
| `power_pin_not_driven` | 18 | No `PWR_FLAG` on +5V / +3.3V / GND / 3V3. The supplies come from connectors, which ERC cannot know. False positive. |
| `pin_not_driven` | 2 | Pico RUN and 3V3_EN left open; both have internal pull-ups. False positive. |
| `endpoint_off_grid` | 160 | Pins/wire ends off the 1.27 mm grid. Cosmetic, but a common cause of connections that only look connected; checked here: the netlist is correct. |
| `multiple_net_names` | 10 | Two labels on the same net (e.g. `P73` + `SPARE_BTN1`, `LED0` + `Power LED`). Intentional, cosmetic. |
| `pin_to_pin` | 10 | USB-C symbol U1 has pins of type "Unspecified". Cosmetic. |
| `unconnected_wire_endpoint` | 6 | Wire stubs at labels (PI_UART_TX/RX, UP_D+/–, debug header). Netlist correct, cosmetic. |
| `global_label_dangling` | 3 | LED3 / LED4 / LED5 only at the Tang pin. Intentional. |
| `lib_symbol_*` | 89 | Symbols differ from the installed library or come from libraries that are not present (`Geralds_Library`, `PCM_*`, `wch_mcu_peripheral` …). Not an error. |
| `footprint_link_issues` | 1 | U1 (USB-C) has a footprint without a library name. Cosmetic. |

**Clean-up suggestion**, so that future ERC runs are actually meaningful:
- Mark U3 and A1 as "Do not populate" / "Exclude from board", or put no-connect flags on their pins.
- Add `PWR_FLAG` to +5V (after J5), +3.3V, 3V3 (CH334U) and GND.
- Clean up the schematic with "Align to grid".

---

## ✔️ Correct

- **Both DB9 ports** follow the Atari/Amiga standard pinout: 1 Up, 2 Down, 3 Left, 4 Right, 6 Fire, 7 +5 V, 8 GND, 9 Button 2. Port 2 maps cleanly onto the spare pins P73 / P74 / P77 / P31 / P49 / P52.
- **Level shifters** with 2N7002 are built correctly: gate to 3.3 V, one 10k pull-up each to 5 V and to 3.3 V.
- **USB-C:** CC1 and CC2 each have 5.1k to GND, the TVS diode (SMF5.0A) is oriented correctly, and the fuse sits before the power switch.
- **3.3 V supply:** The Pico's 3V3 output is left unconnected, so two regulators never run in parallel. The Pico's VBUS is unused and power enters through VSYS.
- **Netlist:** Every net with only one pin is an intentionally open pin (NC, spare, LED3–5).
- **GND pours** exist on both layers (F.Cu / B.Cu) with 0.25 mm clearance. The item from `Review_Notes.md` has been applied.

---

## ⚠️ Findings

### 1. Back-feeding and bypassing the power switch

The +5 V net connects directly to the Tang Nano's 5 V pin (J7-1) and to the Pico's VSYS (J9-2).

- With only a USB cable in the Tang or the Pico, the whole board runs, including the USB hub and joysticks. J5 (switch), F1 (fuse) and D1 (TVS) are bypassed.
- With cables in the Tang **and** the board's USB-C socket, two 5 V sources run in parallel. The Tang probably has no diode in its 5 V path; this has not been verified. On the Pico side this is harmless, because it has a Schottky diode between VBUS and VSYS.

**Suggestion:** In the next revision, add a Schottky or ideal diode in the board's power path, or at least a note in the README: do not plug in the Tang USB and the board USB-C at the same time.

### 2. Power LED too bright (D6, green, R32 = 430 Ω at 3.3 V)

The resistor table in `Review_Notes.md` assumes LEDs with similar forward voltages. Modern green LEDs, however, are much more efficient; whether that applies to C2297 has not been verified.

**Suggestion:** Raise R32 to 2.2k–4.7k and compare the brightness against the FDD LED (D7) and HDD LED (D5) on the board.

### 3. CC resistors R28 / R29 have no LCSC part number in the BOM

In `production/*_bom.csv`, R28 and R29 (5.1k) have no LCSC part number, although they are listed in the placement file.
If they are missing on the board, a charger with a **USB-C-to-USB-C cable will supply no voltage**. A USB-A-to-USB-C cable still works.

**Suggestion:** Check whether they are fitted and repeat the power test with a C-to-C cable. Add an LCSC part number to the BOM (e.g. C27834 for 5.1k 0805; verify before ordering).

### 4. Bulk capacitor after the switch

C10 (22 µF) and C11 (100 nF) sit before J5. The switched +5 V side has only C1 (100 nF) and C7 (1 µF), and the four USB-A ports hang off it.

**Suggestion:** Add another 10–22 µF capacitor near J11 / J12 to prevent voltage dips when USB devices are plugged in.

### 5. MIDI / M5 Grove connector (not yet tested)

J6 is wired as: pin 1 GND, pin 2 +5 V, pin 3 MIDI_TX, pin 4 MIDI_RX.

**Suggestion:** Before testing, check the M5 unit's pinout (SAM2695 MIDI / SYNTH) to confirm that the FPGA's TX lands on the unit's RX. TX and RX are easy to swap on Grove connectors.

### 6. Minor points

- **DRC limits:** The global limits (minimum track width, minimum clearance) are set to 0. Only the net class values apply (0.2 mm clearance, 0.25 mm track width). Entering the JLC limits there makes the DRC warn reliably.
- **USB-A ports** have no per-port current limiting, only the shared 2 A polyfuse. The CH334U's OVCUR# and PWREN# are not connected. This comes from the original design and is acceptable.
- **USB data lines** (0.3 mm) have no controlled impedance. Since the Pico only supports Full Speed (12 Mbit/s), this does not matter.
- **+5 V on DB9 pin 7** is protected only by the shared polyfuse. A short in a joystick cable therefore shuts down the whole board.

---

## Next steps

1. Clean up the ERC (see above) so future runs show only real errors.
2. Test the USB-C power input with a C-to-C cable and a PD charger.
3. Replace R32 and even out the LED brightness.
4. Check the MIDI pinout against the M5 unit and test it.
