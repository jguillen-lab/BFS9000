# BFS-ProMicro-BLE — BLE controller carrier

> 🇪🇸 **¿Prefieres leer esto en español?** → [README.es.md](README.es.md)

KiCad project for the small carrier board that turns the **BFS9000** into the wireless **BFS9000 Air** (ᛒFS9000).

It plugs into the Raspberry Pi Pico socket of the main PCB, so the keyboard PCB does not change. On top of it sits a
**nice!nano v2** or any **Pro Micro nRF52840** clone, running ZMK. The module has fewer pins than the Pico, so a
**TCA9555** I2C expander drives the 11 matrix columns.

![Carrier, top side](doc/carrier-top.png)

## Status

- Current revision: `0.1`: manufactured and bench tested (Bluetooth between the halves, encoder and 115 of the 116
  matrix positions; the missing one is the left encoder push button, not soldered yet).
- Next revision: `0.2`, with more room between the module rows and the Pico rows and a cleaner layout.
- The ZMK firmware is not published yet.

Design decisions, test results and the list of pending work are in the
[BLE controller design log](../BLE-DESIGN-LOG.md).

## What is on the board

| Block | Parts |
|---|---|
| Module | nice!nano v2 / Pro Micro nRF52840 (U1), only the two 13-pin edge rows |
| Keyboard connection | Raspberry Pi Pico 2x20 header (J1) |
| Column expander | TCA9555 (U5) on its own I2C bus, 4.7 kΩ pull-ups |
| Always-on 3.3 V | XC6206 (U6), powers the expander so a key can wake the keyboard |
| Per-key LED power | slide switch (SW1) and TPS22917 load switch (U3) |
| Per-key LED data | SN74LVC1G125 buffer (U4) |
| Indicator | white 0603 LED (D2): Caps Lock on the left half, Num Lock on the right |
| Display | 5-pin header for a nice!view-style display (J3) |
| Battery | two holes for the battery wires (J2) |

## Files

| Path | Contents |
|---|---|
| `BFS-ProMicro-BLE.kicad_pro`, `.kicad_sch`, `.kicad_pcb` | KiCad 10 project |
| `BFS-ProMicro-BLE.kicad_sym`, `BFS-ProMicro-BLE.pretty/` | Custom symbols and footprints |
| `doc/schematic.pdf` | Schematic |
| `doc/carrier-top.png`, `doc/carrier-bottom.png` | Board renders |
| [`../production/BFS-ProMicro-BLE-v0.1/`](../production/BFS-ProMicro-BLE-v0.1/) | Gerbers, BOM and CPL sent to JLCPCB |

## Manufacturing

Two-layer board, 1.6 mm. JLCPCB assembles the top-side SMD parts and the slide switch; the Pico header, the module
sockets, the display header and the battery wires are soldered by hand.

The BOM and CPL are ready for JLCPCB. The CPL already includes the fixes checked in the JLCPCB viewer: the SOT-23 and
TSSOP parts are rotated, and the slide switch is moved 2 mm so that the centre of the part is placed instead of pin 1.
If you export the CPL again from KiCad, apply the same fixes.

## License

MIT, like the rest of the BFS9000 hardware. See [LICENSE](../LICENSE) and [NOTICE.md](../NOTICE.md).
