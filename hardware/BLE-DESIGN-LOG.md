# Wireless BFS9000: BLE controller design log

> 🇪🇸 **¿Prefieres leer esto en español?** → [BLE-DESIGN-LOG.es.md](BLE-DESIGN-LOG.es.md)

This document records the process of turning the BFS9000 into a wireless keyboard (Bluetooth, ZMK firmware): the
options studied, the ones dropped and why, and the current status. It will be extended as the project moves on.

**Status (2026-11-29):** `BFS-ProMicro-BLE` v0.1 design finished and quoted. No boards have been ordered or
manufactured yet. The ZMK firmware is still to be written.

## 1) Goal and constraints

- Make the BFS9000 Bluetooth **without redesigning the keyboard PCB**: a custom board that fits the controller slot
  (Raspberry Pi Pico 2×20 footprint, currently used by a YD-RP2040).
- **ZMK** firmware (QMK has no Bluetooth). The two halves talk over Bluetooth, with no TRRS cable.
- Low sleep current (LiPo battery) and easy-to-source parts.

**Starting point (BFS9000 PCB rev 0.4):**
- 6 × 11 COL2ROW matrix with diodes, EC11 encoder and an optional Azoteq TPS65 trackpad over I2C (4-pin connector, no
  RDY), plus 62 SK6803 MINI-E LEDs per half powered from VSYS with no switch.
- The slot uses 25 GPIOs. With ZMK and a Bluetooth split, TX/RX (wired split) and the handedness pin are no longer
  needed, so **22** are required: 11 columns, 6 rows, 2 encoder, 2 I2C and 1 LED data.
- VBUS (pin 40) reaches VSYS through a diode on the base board. The carriers therefore leave it unconnected;
  otherwise USB would power the LEDs, bypassing the switch.
- There is copper on both sides under the controller slot. The module antenna always sits over base-board copper, so
  range has to be measured.

## 2) Search for existing boards (2026-11-27/28)

No commercial nRF52840 board is pin-compatible with the Pico:
- **Pico W / Pico 2 W:** pin-compatible, but ZMK has no Bluetooth support for their radio chip.
- **nice!nano and clones (Pro Micro format):** ~21 GPIOs; at least one short for this keyboard without extra pins.
- **Other boards:** some Pico-format nRF52840 projects are unfinished, and some commercial boards of similar size have
  a different pinout.

That led to the four paths below, in chronological order.

## 3) Path A: custom Pico clone with an nRF52840 (`BFS-Pico-BLE`), dropped

A custom board the size of a YD-RP2040, usable in any keyboard with a Pico socket.
- **Module:** Raytac MDBT50Q-1MV2 (nRF52840, 48 GPIOs, certified).
- **Power:**
  - TI BQ25185 charger with power path;
  - low-power 3.3 V regulator;
  - current-limited load switch for VSYS;
  - switched battery-voltage divider.
- **Other:** USB-C with ESD protection, on-board RGB LED and UF2 bootloader.
- **Board:** 4 layers, 22.86 × 53.34 mm.

The schematic (v1 → v1.3, several technical review rounds), footprints, placement and full routing were done.

**Why it was dropped:** the JLCPCB quote (2026-11-28) was **~$290 for 5 assembled boards**, about $58 per board:
module, 4 layers, 0.2 mm vias and many parts. Too much for the goal.

**What was learned and kept:**
- Leave VBUS unconnected in the slot.
- Switch the per-key LED supply with a load switch.
- The nRF52840 pins that only take slow signals (Nordic: "low frequency only").
- Prepare ZMK to use P0.09/P0.10 (NFC) as GPIOs.

## 4) Path B: carrier for an Arduino Nano 33 BLE clone (`BFS-Nano-BLE`), dropped

A passive 2-layer carrier for a Nano 33 BLE clone with a charger:
- 22 GPIOs on standard holes, exactly the number needed.
- PCB: $4.10 for 5 boards, plus ~$23 shipping.

**Why it was dropped:**
1. It could not be bought reliably.
2. The Nano 33 BLE design has a high sleep current (0.3–0.9 mA according to published measurements of the original,
   against tens of µA for a nice!nano). With a 500 mAh battery, that alone would drain it in weeks.

On 2026-11-29 a listing for that same clone (with charger and 30 GPIOs) turned up, but it stayed dropped because of
sleep current, firmware (Arduino bootloader, no ZMK board definition) and price.

## 5) Path C: carrier for the 25-GPIO "52840nano" module (`BFS-52840nano`), dropped

An AliExpress module derived from the nice!nano v2: same charger and 3.3 V VCC switchable through P0.13, plus two
inner pin rows (25 GPIOs). It gave the 22 pins without an expander.

**Design:**
- 2-layer carrier with the module staggered against the Pico header (offset 1.27 mm), so the holes don't collide.
- Footprint drawn from a render. It was later checked against the manufacturer's official footprint, with less than
  0.1 mm difference.
- **Slide switch:** it does not carry the LED current. It enables a TPS22917 load switch (2 A) that feeds VSYS from
  the battery, and its signal is the module's switched VCC, so the LEDs also turn off when the keyboard sleeps.
- **Caps/Num Lock indicator:** an SK6803 MINI-E (the same LED as the keyboard), with its own load switch.
- **SN74LVC1G125 buffer:** powered from VSYS, so it does not inject data into unpowered LEDs (power-off isolation,
  Ioff).
- **Physical measurements:** on a female socket, a LiPo of up to ~6–8 × 14 × 40 mm fits under the carrier. The
  controller cover needs ~21 mm standoffs.
- **Quote:** $33.75 for 5 assembled boards, plus shipping.

**Why it was dropped:** supply risk.
- There are few sellers and the 25-GPIO variants were sold out.
- Versions (V2 and V5) change without notice; V5 lacks one of the inner rows.
- Designing around a module that may disappear is not worth it.

## 6) Path D (current): standard Pro Micro module + expander (`BFS-ProMicro-BLE`)

**Idea:** use the most standard module in the wireless-keyboard world and make up the missing pins with an expander.
- **Module:** nice!nano v2 or any Pro Micro nRF52840 clone (SuperMini, the 52840nano itself…). Only the two 13-pin
  edge rows are used, with the official nice!nano v2 pinout. There are many manufacturers, ZMK supports it out of the
  box (`nice_nano_v2`) and it is flashed with UF2.
- **Alternative studied:** the Seeed XIAO nRF52840 Plus. It was dropped because it has a single manufacturer, its
  extra pins are SMD pads on the underside and its 3.3 V output cannot be switched off.
- **TCA9555 I2C expander for the 11 columns.** The matrix is COL2ROW, so columns are outputs: ZMK accepts expander
  outputs as long as the rows stay on native pins, and the keyboard still wakes by interrupt on a key press. Scanning
  only uses the bus while keys are held.
- **Native pins:** 11 left instead of 22.

| Function | nRF52840 pin |
|---|---|
| Per-key LED data | P0.06 |
| Trackpad I2C SDA / SCL | P0.17 / P0.20 |
| Expander, dedicated I2C bus, SDA / SCL | P0.08 / P0.11 |
| Rows 0–5 | P0.31, P0.29, P0.02, P1.15, P1.13, P1.11 |
| Encoder A / B | P1.04 / P1.06 |
| Indicator LED | P0.09 |
| nice!view-style display: MOSI / SCK / CS | P0.24 / P0.22 / P0.10 |
| Free | P1.00 |

**Decisions and fixes along the way:**
1. **Always-on expander.** When sleeping, ZMK switches off the module VCC, but the expander must keep the columns
   active so a key can wake the keyboard. It is therefore powered from the battery through an XC6206 regulator
   (~1 µA quiescent).
2. **Dedicated I2C bus for the expander.** With the trackpad bus switched off (lines at 0 V), the TCA9555 would go from
   ~1 µA to 0.7–1.3 mA in standby. With its own bus and 4.7 kΩ pull-ups to the always-on 3.3 V, the expander and
   regulator add about 2 µA.
3. **Indicator.** The SK6803 was replaced by a single white 0603 LED with 1 kΩ (~0.7 mA, only while lit). The same
   board is used in both halves: on the left it shows Caps Lock and on the right Num Lock. If needed, brightness can
   be lowered with PWM. Dropping the SK6803 also removes its load switch and its standby current.
4. **Display header** for a nice!view-style Sharp memory LCD (5 pins: MOSI, SCK, VCC, GND, CS). Powered from the
   switched VCC.
5. **Kept:** the slide switch with the TPS22917 for the per-key LEDs, the SN74LVC1G125 buffer and the copper-free band
   under the antenna.

**Checks:**
- ERC with no errors. DRC with no copper errors or unconnected items.
- 0.3 mm board-edge clearance respected.
- Rotations and polarities checked in the JLCPCB assembly viewer.
- Two technical review rounds with no blocking issues.

**JLCPCB quote (2026-11-29, not ordered):** 5 black HASL 2-layer boards with Economic assembly of the top side (16 SMD
parts and the slide switch) = **$39.65 before shipping**:
- PCB: $4.00.
- Assembly: $35.65, of which $11.12 is components and $9.27 is the extended-parts fee.

Add the module on top of that (~$4–8 for a SuperMini clone, ~$21–25 for an original nice!nano).

## 7) To do

- [ ] ZMK firmware:
  - board based on `nice_nano_v2`;
  - TCA9555 as GPIO controller for the columns;
  - P0.09/P0.10 as GPIOs (`nfct-pins-as-gpios`);
  - indicator LED per half;
  - display;
  - trackpad driver without an RDY line.
- [ ] Bench tests:
  - wake-up with the module VCC switched off;
  - row high-level margin at minimum battery (expander output minus the diode drop);
  - sleep current;
  - indicator brightness under the cover;
  - per-key LEDs below 3.7 V (the SK6803 is specified from 3.7 to 5.5 V);
  - Bluetooth range in the final case, with and without the display.
- [ ] Check with real parts that the module, on its pin headers, clears the expander (~1 mm expected).

## 8) Lessons

- Before designing around a module, confirm it can be bought reliably. More pins are not worth it if the part is gone
  tomorrow.
- Sleep current decides battery life: check it for every part, including the ones that only "wait", such as the
  expander or the indicator LED.
- When part of the circuit is switched off, check what happens to the signals it shares with what stays on: I2C buses,
  LED data, display pins.
- Autorouters do not always follow every rule, such as board-edge clearance. Check every routing pass with DRC.
