# Design Review: MiSTeryShield20k RPiPico dual DB9

Reviewed design: [MiSTle-Dev/Boards – misteryshield20k_rpipico_dual_db9](https://github.com/MiSTle-Dev/Boards/tree/main/misteryshield20k_rpipico_dual_db9) (Rev. V1, KiCad 9.0.7, dated 2026-01-25)

**Method:** Manual review of both schematic sheets, and a scripted analysis of the IPC netlist (`production/netlist.ipc`), the BOM, the placement file and the PCB file.
**Not done:** A real ERC/DRC run with `kicad-cli`, because KiCad 9 could not be installed in the review environment.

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

1. Run ERC and DRC locally with KiCad 9:
   ```
   kicad-cli sch erc misteryshield20k_rpipico_dual_db9.kicad_sch
   kicad-cli pcb drc misteryshield20k_rpipico_dual_db9.kicad_pcb
   ```
2. Test the USB-C power input with a C-to-C cable and a PD charger.
3. Replace R32 and even out the LED brightness.
4. Check the MIDI pinout against the M5 unit and test it.
