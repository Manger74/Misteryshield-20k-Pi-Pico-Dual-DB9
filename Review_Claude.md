# Design-Review: MiSTeryShield20k RPiPico dual DB9

Geprüftes Design: [MiSTle-Dev/Boards – misteryshield20k_rpipico_dual_db9](https://github.com/MiSTle-Dev/Boards/tree/main/misteryshield20k_rpipico_dual_db9) (Rev. V1, KiCad 9.0.7, Stand 2026-01-25)

**Methode:** Manuelle Durchsicht beider Schaltplanblätter, Auswertung der IPC-Netzliste (`production/netlist.ipc`), der BOM, der Bestückungsliste und der PCB-Datei per Skript.
**Nicht durchgeführt:** Ein echter ERC/DRC-Lauf mit `kicad-cli`, weil KiCad 9 in der Review-Umgebung nicht installiert werden konnte.

---

## ✔️ Korrekt

- **Beide DB9-Ports** sind nach Atari-/Amiga-Standard belegt: 1 Up, 2 Down, 3 Left, 4 Right, 6 Fire, 7 +5 V, 8 GND, 9 Button 2. Port 2 liegt sauber auf den Spare-Pins P73 / P74 / P77 / P31 / P49 / P52.
- **Pegelwandler** mit 2N7002 sind richtig aufgebaut: Gate an 3,3 V, je 10k Pull-up nach 5 V und nach 3,3 V.
- **USB-C:** CC1 und CC2 haben je 5,1k nach GND, die TVS-Diode (SMF5.0A) ist richtig herum, die Sicherung sitzt vor dem Power-Schalter.
- **3,3-V-Versorgung:** Der 3V3-Ausgang des Pico ist nicht belegt, es arbeiten also nicht zwei Regler parallel. VBUS des Pico ist frei, die Einspeisung läuft über VSYS.
- **Netzliste:** Alle Netze mit nur einem Pin sind gewollt offene Pins (NC, Spare, LED3–5).
- **GND-Flächen** gibt es auf beiden Lagen (F.Cu / B.Cu) mit 0,25 mm Abstand. Der Punkt aus `Review_Notes.md` ist umgesetzt.

---

## ⚠️ Auffälligkeiten

### 1. Rückspeisung und Umgehung des Power-Schalters

Das +5-V-Netz ist direkt mit dem 5-V-Pin des Tang Nano (J7-1) und mit VSYS des Pico (J9-2) verbunden.

- Steckt nur das USB-Kabel am Tang oder am Pico, läuft das ganze Board, also auch USB-Hub und Joysticks. J5 (Schalter), F1 (Sicherung) und D1 (TVS) werden dabei umgangen.
- Steckt das Kabel am Tang **und** an der Board-Buchse, arbeiten zwei 5-V-Quellen parallel. Vermutlich hat der Tang keine Diode im 5-V-Pfad; das ist nicht nachgeprüft. Beim Pico ist das harmlos, er hat eine Schottky-Diode zwischen VBUS und VSYS.

**Vorschlag:** In der nächsten Revision eine Schottky- oder Ideal-Diode im Board-Pfad, oder zumindest ein Hinweis in der README: Tang-USB und Board-USB-C nicht gleichzeitig anstecken.

### 2. Power-LED zu hell (D6, grün, R32 = 430 Ω an 3,3 V)

Die Widerstandstabelle in `Review_Notes.md` geht von LEDs mit gleicher Flussspannung aus. Moderne grüne LEDs sind aber deutlich effizienter; ob das bei C2297 zutrifft, ist nicht nachgeprüft.

**Vorschlag:** R32 auf 2,2k–4,7k erhöhen und die Helligkeit mit FDD-LED (D7) und HDD-LED (D5) auf dem Board vergleichen.

### 3. CC-Widerstände R28 / R29 ohne LCSC-Nummer in der BOM

In `production/*_bom.csv` haben R28 und R29 (5,1k) keine LCSC-Nummer, in der Bestückungsliste stehen sie aber.
Fehlen sie auf dem Board, liefert ein Netzteil mit **USB-C-auf-USB-C-Kabel keine Spannung**. Mit einem USB-A-auf-USB-C-Kabel funktioniert es trotzdem.

**Vorschlag:** Bestückung prüfen und den Power-Test mit einem C-auf-C-Kabel wiederholen. In der BOM die LCSC-Nummer ergänzen (z. B. C27834 für 5,1k 0805).

### 4. Pufferkondensator hinter dem Schalter

C10 (22 µF) und C11 (100 nF) sitzen vor J5. Auf der geschalteten +5-V-Seite gibt es nur C1 (100 nF) und C7 (1 µF), und daran hängen die vier USB-A-Ports.

**Vorschlag:** Einen zusätzlichen Kondensator mit 10–22 µF nahe J11 / J12 vorsehen, gegen Spannungseinbrüche beim Einstecken von USB-Geräten.

### 5. MIDI / M5-Grove-Anschluss (noch ungetestet)

J6 ist so belegt: Pin 1 GND, Pin 2 +5 V, Pin 3 MIDI_TX, Pin 4 MIDI_RX.

**Vorschlag:** Vor dem Test im Pinout der M5-Unit (SAM2695 MIDI / SYNTH) prüfen, ob TX vom FPGA dort auf RX landet. Bei Grove-Steckern sind TX und RX leicht vertauscht.

### 6. Kleinigkeiten

- **DRC-Grenzen:** Die globalen Grenzen (minimale Leiterbahnbreite, minimaler Abstand) stehen auf 0. Es greifen nur die Netzklassen-Werte (0,2 mm Abstand, 0,25 mm Bahnbreite). Trägt man dort die JLC-Grenzen ein, warnt der DRC zuverlässig.
- **USB-A-Ports** haben keine eigene Strombegrenzung, nur die gemeinsame 2-A-Polyfuse. OVCUR# und PWREN# des CH334U sind nicht beschaltet. Das stammt so aus dem Originaldesign und ist akzeptabel.
- **USB-Datenleitungen** (0,3 mm) haben keine definierte Impedanz. Da der Pico nur Full-Speed (12 Mbit/s) kann, spielt das keine Rolle.
- **+5 V an DB9 Pin 7** ist nur über die gemeinsame Polyfuse abgesichert. Ein Kurzschluss im Joystick-Kabel schaltet also das ganze Board ab.

---

## Nächste Schritte

1. ERC und DRC lokal mit KiCad 9 ausführen:
   ```
   kicad-cli sch erc misteryshield20k_rpipico_dual_db9.kicad_sch
   kicad-cli pcb drc misteryshield20k_rpipico_dual_db9.kicad_pcb
   ```
2. USB-C-Power-Test mit einem C-auf-C-Kabel und einem PD-Netzteil.
3. R32 tauschen und die LED-Helligkeiten angleichen.
4. MIDI-Pinout gegen die M5-Unit prüfen und testen.
