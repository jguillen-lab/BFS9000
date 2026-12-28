
# BFS9000 — Umbrella repository (hardware + firmware + software)

> 🇪🇸 **¿Prefieres leer esto en español?** → [README.es.md](README.es.md)

Main repository that groups several subprojects around the **BFS9000** keyboard (hardware) and its ecosystem of **QMK/Vial firmware** and **PC software** to control lighting over the network (Home Assistant via MQTT, with a local agent that talks to the keyboard over USB).

<p align="center">
  <img src="media/kbpic/001_BFS9000_full.jpg" alt="BFS9000 full keyboard" width="100%">
</p>

<p align="center">
  <img src="media/kbpic/001_BFS9000_full_tps65_magnet_a.jpg" alt="BFS9000 TPS65 magnet view A" width="49%">
  <img src="media/kbpic/001_BFS9000_full_tps65_magnet_b.jpg" alt="BFS9000 TPS65 magnet view B" width="49%">
</p>

## Repository structure

- [`hardware/`](./hardware/) — keyboard/PCB design (BFS9000) and related documentation.
- [`firmware/`](./firmware/) — firmware based on QMK/Vial, including configuration, keymaps, and related files, plus an experimental VIA build.
- [`software/`](./software/) — PC agent/CLI for USB, MQTT, and Home Assistant integration.
- [`media/`](./media/) — general multimedia assets used throughout the project, such as images, videos, and other shared resources.
- [`hodgepodge/`](./hodgepodge/) — historical and experimental material (not maintained).
- [Wiki](https://github.com/jguillen-lab/BFS9000/wiki) — extended project documentation, guides, and additional reference material.

> The `hardware/`, `firmware/`, `software/` and `hodgepodge/` folders have their own README with specific instructions.

## Community builds

Built your own BFS9000? Show it off here! Instructions and a ready-to-use template: [`media/kbpic/README.md`](media/kbpic/README.md). See the full gallery: [`media/GALLERY.md`](media/GALLERY.md).

<p align="center">
  <img src="media/kbpic/isabel_love/BFS9000_07.jpg" width="99%">
</p>

<p align="center"><i>Isabel Love — <a href="media/kbpic/isabel_love/README.md">more photos</a></i></p>

<p align="center">
  <img src="media/kbpic/ocellaris-black/01-overview.jpg" alt="ocellaris-black’s BFS9000" width="99%">
</p>

<p align="center"><i>ocellaris-black — <a href="media/kbpic/ocellaris-black/README.md">more photos</a></i></p>

## Motivation

Standard keyboards never worked for me: I’d always end up placing them diagonally, and the classic staggered layout eventually took its toll (discomfort and some finger deformation). About ~10 years ago I got into the custom keyboard world and started looking for split, more ergonomic options: first I looked at commercial designs like the ErgoDox, then I tried the Corne, until I finally found the **[Sofle](https://github.com/josefadamcik/SofleKeyboard)**, originally designed and maintained by **Josef Adamčík**.

My first keyboard purchase was from **[Mechboards (UK)](https://mechboards.co.uk/)**. My first build attempt was a disaster, but in my case they were really helpful with support. (Note: their returns/warranty policy may differ today and, as they indicate, it usually doesn’t cover modified/soldered products; check it before buying.)
- Current policy (reference): https://mechboardsuk.reamaze.com/kb/shipping-and-returns/returns-policy

My second Sofle was a **Sofle RGB** from **[KeyHive](https://keyhive.xyz/shop/sofle)**. Within the Sofle ecosystem, the **Sofle RGB** variant (per-key RGB + underglow) is commonly attributed as a contribution by **Dane Evans** to the Sofle project.

Over time I’ve had other keyboards based on Sofle with small modifications and even had custom PCBs manufactured. The change was real: my fingers improved and my speed went up; in fact, when I go back to a staggered keyboard now I feel incredibly clumsy.

Even so, although I set up layers and learned to use them comfortably, I’m not the kind of person who “lives” in layers. After ~8 years using the Sofle I decided to try a **[BFO9000](https://docs.keeb.io/bfo-9000-build-guide)** (by **Keebio**) in its full configuration. Ergonomically I like it much less, but it solved my day-to-day better.

![Sofle and BFO9000](media/sofle_n_bfo9000.png)

I thought that missing the Sofle would fade with time… but it didn’t. That’s why I created the **BFS9000**, based on JellyTitan’s latest iteration called **[Sofle-Pico](https://github.com/JellyTitan/Sofle-Pico)**: the Sofle ergonomics with the extra keys of a full layout.

## Variants and combinations

One of the main goals of BFS9000 is flexibility.

The same PCB can be used to build multiple physical configurations, allowing different combinations of enclosures, plates and trackpad-related parts.

In total, the current design supports **16 different combinations** from the same PCB base.

<p align="center">
  <img src="media/layouts/BFS9000_options_en.webp" alt="3D animation of the BFS9000 options: sizes, keys, cases, trackpad and wireless version" width="100%">
</p>

<p align="center">
  <img src="media/layouts/combinations_colour.png" alt="BFS9000 combinations overview" width="100%">
</p>

## References

### Designs
- Sofle (Josef Adamčík): https://github.com/josefadamcik/SofleKeyboard
- Sofle-Pico (JellyTitan): https://github.com/JellyTitan/Sofle-Pico
- Sofle-Pico docs/site: https://www.soflepico.com/
- BFO-9000 (Keebio): https://docs.keeb.io/bfo-9000-build-guide

### Stores
- Mechboards: https://mechboards.co.uk/
- KeyHive (Sofle RGB): https://keyhive.xyz/shop/sofle

### Firmware / HA
- Vial (manual): https://get.vial.today/manual/
- VIA: https://usevia.app/
- Home Assistant MQTT: https://www.home-assistant.io/integrations/mqtt/
- Home Assistant MQTT Light: https://www.home-assistant.io/integrations/light.mqtt/

## License

This repository uses **multiple licences**: MIT for the hardware and MARCOntroller, GPL-2.0-or-later for the firmware and CC BY 4.0 for photos and documentation. See [LICENSES.md](LICENSES.md) for the full table and the `LICENSE` file in each directory.
