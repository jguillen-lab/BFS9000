# BFS9000 Air (ᛒFS9000): BLE controller design log

> 🇪🇸 **¿Prefieres leer esto en español?** → [BLE-DESIGN-LOG.es.md](BLE-DESIGN-LOG.es.md)

This document records the process of turning the BFS9000 into a wireless keyboard (Bluetooth, ZMK firmware): the
options studied, the ones dropped and why, and the current status. It will be extended as the project moves on.

The wireless version is called **BFS9000 Air**, nicknamed **ᛒFS9000**. The first letter is the Berkanan rune (ᛒ), which
is both the B of BFS and half of the Bluetooth logo. That logo joins two runes, and Unicode has no character of its own
for it. In the firmware, the Bluetooth name is `BFS9000 Air`.

**Status (2027-01-01):** `BFS-ProMicro-BLE` v0.1 boards manufactured and bench tested. The ZMK firmware works on the
right-half PCB over Bluetooth, and also with an optional USB dongle with a round display (section 8). The firmware is not
published yet.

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

**JLCPCB quote (2026-11-29):** 5 black HASL 2-layer boards with Economic assembly of the top side (16 SMD
parts and the slide switch) = **$39.65 before shipping**:
- PCB: $4.00.
- Assembly: $35.65, of which $11.12 is components and $9.27 is the extended-parts fee.

Add the module on top of that (~$4–8 for a SuperMini clone, ~$21–25 for an original nice!nano).

## 7) Manufacturing and first bench tests (December 2026)

**Order:** 10 black HASL boards with Economic assembly of the top side, **€45.61 before shipping** (PCB €4.61, assembly
€41.00). Before ordering, the JLCPCB viewer showed the slide switch 2 mm off: KiCad exports the footprint origin (pin 1)
and JLCPCB expects the centre of the part. It was fixed in the placement file.

**Assembly:** the module sits on two 13-pin female sockets with a ~5 mm body and clears the expander. The module rows
and the Pico rows are only 1.27 mm apart, so the plastic of one strip covers part of the pads of the other. It can be
soldered, but the order has to be planned.

**Setup:** one board with a SuperMini nRF52840 module, powered over USB, without a battery or the keyboard. The module
runs a small CircuitPython test program that drives the expander and reads the rows.

| Test | Result |
|---|---|
| Shorts on the supply lines | None |
| Module over USB | Identified as nice!nano, UF2 bootloader 0.6.0, SoftDevice S140 6.1.1 |
| Module VCC | 3.29 V |
| Battery line (B+) with USB and no battery, before the jumper below | 4.15 V: the RAW pin of this clone does not carry the 5 V from USB |
| Expander | Answers at 0x20 on its own I2C bus |
| Matrix (bridging pins with a wire) | All 11 columns and 6 rows detected, no extra key presses |
| Encoder A / B | Both lines detected |
| Indicator LED | Works |
| Slide switch (VSYS) | 4.16 V on, 0.66 V off with nothing connected |

**About the SuperMini module:** the LED colours are swapped compared with the nice!nano. Red is the user LED and blue is
the charger. With no battery, the blue LED blinks because the charger restarts every time the board drains its output
capacitor: once per second when idle, and so fast that it looks steady under more load. With the slide switch on, leaving
the LED buffer input (P0.06) floating increases that load, so the firmware must keep it at a fixed level.

**Charge current jumper:** the module has two empty pads on its underside, next to RST and VCC. On this unit they measure
2 kΩ and 10 kΩ to GND, which matches the published SuperMini schematic. Bridging them leaves 1.67 kΩ and raises the charge
current above the default ~100 mA. Sources do not agree on the new value (300 to 600 mA), so it has to be measured. This is
only suitable for large cells such as an 18650, not for a small LiPo.

With USB and no battery, B+ read 4.15 V before bridging the pads and reads 4.33–4.44 V DC after it, with 0.29 V AC (VCC
reads 0.00 V AC). This is probably normal without a battery: the datasheet of this type of charger warns about output ripple
with no battery, and [another guide to these clones](https://www.beachyuk.com/blog/connecting-and-testing-promicro-nrf52840-clones)
expects 4.3–4.8 V on B+, dropping to 4.2 V or less once a battery is connected. No reports were found that link the increase
to the jumper, so its effect is not ruled out. With a protected cell, the charger stops below 4.2 V (see "First charge
with a battery" below).

**ZMK test:** the same module, again over USB and without a battery, running the ZMK firmware for the left half (ZMK on
Zephyr 4.1). That firmware is not published yet.

| Test | Result |
|---|---|
| Matrix (bridging pins with a wire) | All 11 columns and 6 rows give exactly one key each time, with no extra keys or overlapping presses |
| Indicator LED | Follows Caps Lock |

ZMK cannot switch off the expander columns from the key-press interrupt: the driver rejects the request (`-EWOULDBLOCK`)
because the I2C bus cannot be used there. So the first scan after a press runs with every column active and may see extra
keys in the same row. That scan switches the columns off as it goes, so the next one is correct. Debouncing drops the
first scan because a key must be seen in more than one scan (a scan every 5 ms, 5 ms to press and 10 ms to release). The
press time must never be set to 0. This comes from the firmware, not the board: the same error shows up with
[the 74HC595 shift register](https://github.com/zmkfirmware/zmk/issues/2945), the part ZMK recommends for extra pins.

With ZMK, the bootloader is entered with a double tap between RST and GND, or with the bootloader key on the Fn layer.

**First test on the keyboard (27/12/2026):** the carrier fitted to the right-half PCB, over USB and without a battery,
with only the switches of the F7 column and the encoder. This half has no per-key LEDs, so the 62 SK6803, C1–C4, D31 and
J5/J6 are not fitted. As the halves talk over Bluetooth, the TRRS jack (J2), Q1, JP1 and the side-detection resistors are
not needed either. The firmware for this test was built without the per-key LEDs and keeps P0.06 low. A separate
SuperMini module over USB, running the left firmware, stood in for the left half.

| Test | Result |
|---|---|
| Pairing between halves over Bluetooth | Automatic at start-up, after clearing the settings on both modules |
| F7 column (F7, 6, Y, H, N, Backspace) | Each key arrives exactly once through the left half, with no extra keys |
| Several keys at once (up to 4 in the column) | All of them arrive, with no extra keys |
| Encoder | Page Down / Page Up through the left half. It gave two steps per detent because this EC11 gives four signal changes per detent: `steps` goes from 40 to 80 |
| Indicator LED (Num Lock) | Works. The firmware switched it off while the half was idle, but this half's idle state only counts its own keys; now it only goes off when the half sleeps or disconnects. After reconnecting, ZMK does not resend Num Lock until it changes |

![BFS-ProMicro-BLE carrier on the right half, with the F7 column](../media/ble/ble-right-half-first-test.jpg)

Over USB, Windows lists the right half as "BFS9000" with an error. This is expected: that half is not a USB keyboard and
only takes power from the cable.

**Full matrix (27/12/2026):** a test build of the left firmware logged every key press over USB, and a small script ticked
off the 116 positions of the keymap. Pressing each switch position with tweezers, 115 of the 116 arrived. The missing one
is the left encoder push button, which was not soldered yet. The few repeated presses came from the tweezers, not from the
matrix.

**I2C bug in the ZMK matrix driver (31/12/2026):** found by chance while trying to enter the bootloader by bridging RST and
GND on the wrong side of the module: SDA and GND sit in the same position on the other side. With a key held, shorting SDA
to GND left the half unresponsive, with the key repeating endlessly until a reset. The cause is in `kscan_gpio_matrix.c`:
when a write to the expander fails, the scan ends without being rescheduled and without re-enabling the interrupts. The
fix, sent to ZMK as [zmkfirmware/zmk#3605](https://github.com/zmkfirmware/zmk/pull/3605) and awaiting review, retries the scan after an error and no longer touches
the columns from the interrupt. Tested on the right half: with SDA shorted to GND there were 26 failed writes in about 8 s,
the key was released on its own once the short was removed and the next keys arrived correctly. Full log:
[zmk-kscan-i2c-error-recovery.log](test-logs/zmk-kscan-i2c-error-recovery.log).

**First charge with a battery (01/01/2027):** a Panasonic NCR18650B (MH12383, 3200 mAh) with its protection board,
connected to B+/B- of the module with the charge jumper bridged. The cell had been charged the day before with a LiitoKala
charger, so this test checks the end of charge, not the current.

| Test | Result |
|---|---|
| Resting voltage before charging | 4.16 V (an identical unprotected cell, charged at the same time: 4.15 V) |
| Voltage while charging | 4.19 V |
| End of charge | The blue LED turns off after ~30 minutes, leaving the cell at 4.17 V. The charger never goes above 4.2 V |
| Battery level on the dongle | 89 % while charging (4.19 V on the multimeter) and 93 % once finished. ZMK maps voltage to percentage with a straight line from 3.45 V (0 %) to 4.2 V (100 %): 4.19 V would be 99 %, so the internal reading seems about 50–80 mV low. Still to be confirmed by measuring with the multimeter at the same time, and with a lower battery |
| USB power | Charges from the PC's USB port, from a powered hub and from another charger. It does not charge from the original Google Pixel 9 Pro XL charger |

Why it does not charge from the Pixel charger has not been checked. A USB-C charger only supplies 5 V when the other end has
resistors on the CC lines; if this clone lacks them, it would not charge from any C-to-C charger and cable. That charger
should be tried with another cable, and another C-to-C cable with another charger.

**Current draw of the right half on battery (01/01/2027):** the same cell, the multimeter in series with the battery
(20 mA range, 0.01 mA resolution) and a test firmware that sleeps after one minute without activity. The half is
connected to the dongle.

| State | VCC cut while asleep (ZMK default) | VCC left on |
|---|---|---|
| Awake and connected, idle | 0.16–0.23 mA | ~0.23 mA |
| With a key held | 4.9–5.0 mA | not measured |
| Asleep | **0.76 mA** | **0.16 mA** |

- **Key held:** while a key is held, the firmware scans the matrix every 5 ms over I2C. When it is released it goes back
  to idle. This could be reduced with a longer scan period or by writing the expander only once per column (not tried).
- **Encoder:** turning it while the half is asleep raises the current to ~1 mA. Each line left closed draws ~0.25 mA
  through its internal pull-up (~13 kΩ). It only matters if the encoder rests closed. Disconnecting those pins while
  asleep would avoid it (not done).
- **Wake-up:** the half goes to sleep, disconnects from the dongle and wakes up with a key.

Asleep it should draw a few tens of µA at most. With the half asleep, the voltages were as expected: VCC at 0 V,
SDA/SCL at 3.29 V, the rows at 0 V, the encoder at 3.3 V and P0.09/P0.06 at 0 V. So neither the carrier nor the
keyboard had a leakage path. The cause is in the module, a SuperMini nRF52840 from the EC Buying store, with no
schematic from the seller. The external VCC comes from a 5-pin regulator below the USB connector, on the left. Between
its input (the battery voltage) and its enable pin (CE, tied to P0.13) there is a pull-up resistor that measures
**5.5 kΩ** (5.50 and 5.52 kΩ across the two pins, unpowered). The design these clones come from uses 10 MΩ; 5.6 kΩ is a
known fault of some batches ([nrfmicro wiki](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-issue-fixes), [done.land](https://done.land/components/microcontroller/families/nordic/nrf52840/developmentboards/promicroclone/low-poweroperation/), [KiCad reconstruction](https://github.com/sasodoma/nrf52840-promicro)). When VCC is cut, ZMK
drives P0.13 to 0 V and 4.15 V / 5.5 kΩ ≈ 0.75 mA flows through the resistor. With P0.13 at 3.3 V,
(4.15 − 3.3) V / 5.5 kΩ ≈ 0.15 mA still flows. Without this fault, the sleeping half would draw about 10–20 µA
(estimate).

There are two fixes:
- **Hardware:** replace the resistor (0201) with a 1–10 MΩ one, or remove it. VCC can then still be cut. Removed on
  the right module (see below).
- **Firmware:** do not cut VCC while asleep (`CONFIG_ZMK_EXT_POWER=n` and P0.13 held high with a gpio-hog). This leaves
  0.16 mA. It only works on a half without per-key LEDs: through the slide switch, VCC turns on the LED load switch, so
  with VCC on the 62 SK6803 would stay powered while the half sleeps.
  P0.13 must not be left floating: the resistor would pull it up to the battery voltage, above the nRF52840 maximum
  (VDD + 0.3 V).

**Resistor removed (01/01/2027):** the resistor is an 0201 right above the regulator's CE pin, towards the USB connector,
as in the [KiCad reconstruction](https://github.com/sasodoma/nrf52840-promicro). The resistor next to it, beside the green LED, measures 1 kΩ and is not the faulty
one. It was removed with the soldering iron, with nothing fitted in its place: while ZMK runs, P0.13 is always driven,
and it is only left undriven while the module boots.

| Asleep | With the resistor | Without the resistor |
|---|---|---|
| VCC left on | 0.16 mA | 0.09 mA |
| VCC cut (normal firmware) | 0.76 mA | **0.047 mA** (2 mA range) |

With VCC cut, the sleep current drops about 16 times. The normal ZMK firmware works as is again, also on a half with
per-key LEDs. With a 3200 mAh cell, 47 µA would mean years of standby in theory; in practice the battery's
self-discharge dominates. What is left is still somewhat above the 4–20 µA of a fault-free clone. It could come from the
module's W5 diode, which leaks about 60 µA in some batches according to the same reconstruction, plus the expander and
its regulator. It has not been investigated.

![EC Buying SuperMini nRF52840 modules: on the left, an unmounted one with the pull-up resistor (circled); on the right, the right-half one with it removed](../media/ble/ble-supermini-pullup-removed.jpg)

**The modules:** the EC Buying SuperMini boards cost 6 € for two (3 € each), against ~21–25 $ for a genuine nice!nano.
There are two units with the same PCB and every part in the same place, but with parts from different batches:

| Part | Right-half module | Unmounted module |
|---|---|---|
| nRF52840 (year and week of manufacture) | 2027LD | 2109XI |
| VCC regulator | no visible marking | 12UL |
| Large part on the left | 3Y245 | DA330C |

The makers of these clones fit whatever they have in each run. So two identical-looking modules can draw different
currents, and every unit has to be checked. The second unit, still without header pins, has not been measured; being
the same design, it probably has the same fault.

The everyday keyboard will use genuine nice!nano boards. These clones will go on a keyboard with the version 0.2 PCB.

## 8) USB dongle with a round display (December 2026)

ZMK can use a third device as the central: a USB dongle that stays connected to the computer, while both halves become
Bluetooth peripherals. This saves battery on the left half, which no longer has to keep the link to the computer, and
leaves room for a display that does not depend on the battery.

**Hardware:** another SuperMini nRF52840 module (13 pins per side) and a 1.28" GC9A01 round display (240 × 240, SPI, 7
pins: VCC, GND, SCL, SDA, DC, CS and RST; the backlight is always on). The display is soldered with wires to the module,
with no carrier board. The dongle is always powered over USB.

| Display pin | nRF52840 pin |
|---|---|
| SCL / SDA | P0.20 / P0.17 |
| CS / DC / RST | P0.22 / P0.24 / P1.00 |
| VCC | Module VCC (3.3 V switched by P0.13) |

**Firmware:**
- New `bfs9000_dongle` shield (central with two peripherals and ZMK Studio over USB). The left half gets a snippet that
  turns it into a peripheral; the right half runs the same firmware in both modes. To switch modes, the settings of the
  halves have to be cleared.
- Display: battery rings for each half, active layer, Bluetooth profiles and Caps/Num Lock. It also shows the on-screen
  help of the Vial firmware, in English and Spanish, with an extra font for Ñ, Ç, ¡, ¿ and €. The dongle learns which
  half is which from the key positions it receives and remembers it.
- The display thread needs about 3.7 KB of stack and ZMK gives it 3 KB by default. With the default it locked up and the
  halves did not connect; with 6 KB it works.

**Smooth animation:** at first the rings moved at about 5 frames per second. A demo build that moves the rings by itself
and shows frame rate and CPU load on screen showed that the bottleneck was the CPU, not the SPI bus (the bus wait was
0 ms).
- The cause is in LVGL 9.3.0-dev, the version ZMK uses: `lv_obj_area_is_visible` widens every redraw request to the
  whole object. The rings cover almost the whole screen, so every animation step redrew about 90 % of it.
- The firmware works around it without changing LVGL: it updates a ring with redraw requests switched off, and then asks
  for a redraw of just the piece of arc that changed. A desktop benchmark confirms that no stale pixels are left.
- The display moved from SPIM2 at 8 MHz to SPIM3 at 32 MHz, with no change to the wiring. On the nRF52840, SPIM3 is the
  only SPI peripheral that goes above 8 MHz.
- The image has to stay below 0xAD000: the UF2 bootloader 0.6.0 does not write past that address, which leaves about
  552 KB for the application. A larger image loses its tail without any error, and the board stays in the bootloader.
  Building everything for speed (about 600 KB) does not fit, so only the LVGL sources that draw the rings are built with
  `-O2`. The current image ends at 0xAC100, about 4 KB below the limit.

| Build | Frames per second | Draw time per frame | CPU | Longest frame |
|---|---|---|---|---|
| 32 MHz, before the fix | 4.6 | 212 ms | 99 % | 229 ms |
| 32 MHz, with the fix (current) | 24.1 | 37 ms | 85 % | 177 ms |

The longest frames come from a colour change on a whole ring. In normal use that only happens when a battery crosses a
threshold.

**Bench test (30/12/2026):** both halves connect to the dongle and the display shows their state. Typing through the
dongle, layers, the help key and ZMK Studio are still to be tested.

![Round display of the USB dongle on the bench, with the halves not connected yet](../media/ble/ble-dongle-round-display.jpg)

A two-part 3D-printed stand holds the display at about 65° with the USB-C at the back and the antenna at the front, away
from metal. Its fit has not been checked yet.

## 9) To do

- [ ] ZMK firmware (tested on the bench, not published yet):
  - done: board based on `nice_nano_v2`, TCA9555 as GPIO controller for the columns, P0.09/P0.10 as GPIOs
    (`nfct-pins-as-gpios`) and indicator LED per half;
  - to do: nice!view-style display on the halves and trackpad driver without an RDY line;
  - also done: Bluetooth between the halves, encoder, several keys at once, full matrix and USB dongle with round display
    (section 8);
  - to test: Bluetooth to the computer, the Fn layer and, with the dongle, typing, layers, help and ZMK Studio;
  - sent to ZMK: fix for the matrix driver I2C bug ([zmkfirmware/zmk#3605](https://github.com/zmkfirmware/zmk/pull/3605), section 7).
- [x] Bench tests without a battery or the keyboard (section 7).
- [ ] Tests on the keyboard (done: F7 column and encoder of the right half over Bluetooth, and 115 of the 116 positions
  of the matrix): left encoder push button, per-key LEDs, trackpad and display.
- [ ] Battery (done: charging stops below 4.2 V, section 7): real charge current with the cell below ~3.9 V, module
  temperature, accuracy of the level shown on the dongle and charging from the Pixel charger.
- [ ] Sleep current (done on the right half: from 0.76 to 0.047 mA by removing the 5.5 kΩ resistor, section 7): check
  and fix the other modules the same way and, if needed, disconnect the encoder while asleep.
- [ ] Remaining bench tests:
  - row high-level margin at minimum battery (expander output minus the diode drop);
  - indicator brightness under the cover;
  - per-key LEDs below 3.7 V (the SK6803 is specified from 3.7 to 5.5 V);
  - Bluetooth range in the final case, with and without the display.
- [x] Check with real parts that the module clears the expander (with ~5 mm female sockets).
- [ ] Next revision: leave more room between the module rows and the Pico rows, or document the soldering order.
- [ ] Dongle: check the fit of the printed stand.

## 10) Lessons

- Before designing around a module, confirm it can be bought reliably. More pins are not worth it if the part is gone
  tomorrow.
- Sleep current decides battery life: check it for every part, including the ones that only "wait", such as the
  expander or the indicator LED.
- When part of the circuit is switched off, check what happens to the signals it shares with what stays on: I2C buses,
  LED data, display pins.
- Autorouters do not always follow every rule, such as board-edge clearance. Check every routing pass with DRC.
- Check the position of every part in the manufacturer's viewer, not only its rotation: the footprint origin is not
  always the centre of the part.
- Clones do not always match the original. Measure the battery line with USB connected before plugging in a battery.
- An expander on a bus (I2C or SPI) cannot be driven from an interrupt. With ZMK, debouncing must require more than one
  scan so that no extra keys get through.
- Measure before optimising. The demo with on-screen statistics showed that the slow display was a CPU problem (a library
  redrawing far more than needed), not the SPI speed.
- The UF2 bootloader of these modules has a size limit and gives no error when it is exceeded. Check the size of every
  image before flashing it.
- Measure every clone asleep and on battery: it never sleeps on USB, and a module fault can multiply the current by 40.
  On these SuperMini boards it is enough to measure the resistance between the input and the CE pin of the VCC
  regulator: it must read 1 MΩ or more.
