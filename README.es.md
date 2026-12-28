
# BFS9000 — Proyecto paraguas (hardware + firmware + software)

> 🇬🇧 **Prefer to read this in English?** → [README.md](README.md)

Repositorio principal que engloba varios subproyectos alrededor del teclado **BFS9000** (hardware) y su ecosistema de **firmware QMK/Vial** y **software en PC** para controlar iluminación desde la red (Home Assistant vía MQTT, con un agente local que habla por USB con el teclado).

<p align="center">
  <img src="media/kbpic/001_BFS9000_full.jpg" alt="BFS9000 full keyboard" width="100%">
</p>

<p align="center">
  <img src="media/kbpic/001_BFS9000_full_tps65_magnet_a.jpg" alt="BFS9000 TPS65 magnet view A" width="49%">
  <img src="media/kbpic/001_BFS9000_full_tps65_magnet_b.jpg" alt="BFS9000 TPS65 magnet view B" width="49%">
</p>

## Estructura del repositorio

- [`hardware/`](./hardware/) — diseño del teclado/PCB (BFS9000) y documentación asociada.
- [`firmware/`](./firmware/) — firmware basado en QMK/Vial, incluyendo configuración, keymaps y archivos relacionados, además de un build VIA experimental.
- [`software/`](./software/) — agente/CLI en PC para la integración con USB, MQTT y Home Assistant.
- [`media/`](./media/) — recursos multimedia generales usados en el proyecto, como imágenes, vídeos y otros archivos compartidos.
- [`hodgepodge/`](./hodgepodge/) — material histórico y experimental (no se mantiene).
- [Wiki](https://github.com/jguillen-lab/BFS9000/wiki) — documentación ampliada del proyecto, guías y material de referencia adicional.

> Las carpetas `hardware/`, `firmware/`, `software/` y `hodgepodge/` tienen su propio README con instrucciones específicas.

## Galería de la comunidad

¿Te has montado tu propio BFS9000? ¡Enséñalo aquí! Instrucciones y plantilla lista para usar: [`media/kbpic/README.es.md`](media/kbpic/README.es.md). Mira la galería completa: [`media/GALLERY.es.md`](media/GALLERY.es.md).

<p align="center">
  <img src="media/kbpic/isabel_love/BFS9000_07.jpg" width="99%">
</p>

<p align="center"><i>Isabel Love — <a href="media/kbpic/isabel_love/README.md">más fotos</a></i></p>

<p align="center">
  <img src="media/kbpic/ocellaris-black/01-overview.jpg" alt="BFS9000 de ocellaris-black" width="99%">
</p>

<p align="center"><i>ocellaris-black — <a href="media/kbpic/ocellaris-black/README.md">más fotos</a></i></p>

## Motivación

Los teclados “estándar” nunca me encajaron: acababa colocándolos en diagonal y el escalonado clásico me terminó pasando factura (incomodidad y cierta deformación en los dedos). Hace unos ~10 años me metí en el mundillo de los teclados custom y empecé a buscar opciones divididas y más ergonómicas: primero miré diseños comerciales tipo ErgoDox, luego pasé por el Corne, hasta que por fin encontré el **[Sofle](https://github.com/josefadamcik/SofleKeyboard)**, diseñado y mantenido originalmente por **Josef Adamčík**. 

Mi primer teclado lo compré en **[Mechboards (UK)](https://mechboards.co.uk/)**. El primer intento de montaje fue un desastre, pero en mi caso se portaron muy bien con el soporte. (Ojo: la política actual de devoluciones/garantía puede diferir y, según indican, normalmente no cubre productos modificados/soldados; mejor revisarla antes de comprar.)
- Política actual (referencia): https://mechboardsuk.reamaze.com/kb/shipping-and-returns/returns-policy

El segundo Sofle fue un **Sofle RGB** de **[KeyHive](https://keyhive.xyz/shop/sofle)**. En el ecosistema Sofle, la variante **Sofle RGB** (RGB por tecla + underglow) se atribuye como contribución de **Dane Evans** al proyecto del Sofle.

Con el tiempo he tenido otros teclados con ligeras modificaciones basados en Sofle e incluso he llegado a mandar fabricar PCBs propias. El cambio se notó de verdad: mis dedos mejoraron e incluso mi velocidad aumentó; de hecho, ahora cuando vuelvo a un teclado escalonado me siento torpísimo.

Aun así, aunque configuré capas y aprendí a usarlas con soltura, no soy de “vivir” en capas, y tras unos ~8 años usando Sofle decidí probar un **[BFO9000](https://docs.keeb.io/bfo-9000-build-guide)** (de **Keebio**) en su configuración completa. En ergonomía me gusta bastante menos, pero para el día a día me resolvía mejor.

![Sofle y BFO9000](media/sofle_n_bfo9000.png)

Con el tiempo pensé que esa sensación de “echar de menos” el Sofle se me pasaría… pero no fue así. Por eso creé el **BFS9000**, basado en la última iteración de JellyTitan llamada **[Sofle-Pico](https://github.com/JellyTitan/Sofle-Pico)**: la ergonomía del Sofle con las teclas extra de una distribución completa.

## Variantes y combinaciones

Uno de los objetivos principales de BFS9000 es la flexibilidad.

La misma PCB puede usarse para montar múltiples configuraciones físicas, permitiendo distintas combinaciones de carcasas, placas y piezas relacionadas con el trackpad.

En total, el diseño actual permite **16 combinaciones diferentes** a partir de la misma PCB base.

<p align="center">
  <img src="media/layouts/BFS9000_options_es.webp" alt="Animación 3D con las opciones de BFS9000: tamaños, teclas, carcasas, trackpad y versión inalámbrica" width="100%">
</p>

<p align="center">
  <img src="media/layouts/combinations_colour.png" alt="Resumen de combinaciones BFS9000" width="100%">
</p>

## Referencias

### Diseños
- Sofle (Josef Adamčík): https://github.com/josefadamcik/SofleKeyboard
- Sofle-Pico (JellyTitan): https://github.com/JellyTitan/Sofle-Pico
- Proyecto / docs Sofle-Pico: https://www.soflepico.com/
- BFO-9000 (Keebio): https://docs.keeb.io/bfo-9000-build-guide

### Tiendas
- Mechboards: https://mechboards.co.uk/
- KeyHive (Sofle RGB): https://keyhive.xyz/shop/sofle

### Firmware / HA
- Vial (manual): https://get.vial.today/manual/
- VIA: https://usevia.app/
- Home Assistant MQTT: https://www.home-assistant.io/integrations/mqtt/
- Home Assistant MQTT Light: https://www.home-assistant.io/integrations/light.mqtt/

## Licencia

Este repositorio usa **varias licencias**: MIT para el hardware y MARCOntroller, GPL-2.0-or-later para el firmware y CC BY 4.0 para las fotos y la documentación. Consulta [LICENSES.es.md](LICENSES.es.md) para ver la tabla completa y el fichero `LICENSE` de cada directorio.
