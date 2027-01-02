# BFS-ProMicro-BLE — portadora del controlador BLE

> 🇬🇧 **Prefer to read this in English?** → [README.md](README.md)

Proyecto KiCad de la pequeña placa portadora que convierte el **BFS9000** en el inalámbrico **BFS9000 Air** (ᛒFS9000).

Se enchufa en el zócalo de la Raspberry Pi Pico de la PCB principal, así que la PCB del teclado no cambia. Encima va un
**nice!nano v2** o cualquier clon **Pro Micro nRF52840** con ZMK. El módulo tiene menos pines que la Pico, así que un
expansor I2C **TCA9555** se encarga de las 11 columnas de la matriz.

![Portadora, cara superior](doc/carrier-top.png)

## Estado

- Revisión actual: `0.1`: fabricada y probada en banco (Bluetooth entre las mitades, encoder y 115 de las 116
  posiciones de la matriz; la que falta es el pulsador del encoder izquierdo, aún sin soldar).
- Próxima revisión: `0.2`, con más espacio entre las filas del módulo y las de la Pico y un diseño más limpio.
- El firmware ZMK aún no está publicado.

Las decisiones de diseño, los resultados de las pruebas y la lista de pendientes están en el
[diario de diseño del controlador BLE](../BLE-DESIGN-LOG.es.md).

## Qué lleva la placa

| Bloque | Componentes |
|---|---|
| Módulo | nice!nano v2 / Pro Micro nRF52840 (U1), solo las dos filas exteriores de 13 pines |
| Conexión al teclado | cabezal 2x20 de la Raspberry Pi Pico (J1) |
| Expansor de columnas | TCA9555 (U5) en su propio bus I2C, pull-ups de 4,7 kΩ |
| 3,3 V permanente | XC6206 (U6), alimenta el expansor para que una tecla pueda despertar el teclado |
| Alimentación de los LED por tecla | interruptor deslizante (SW1) e interruptor de carga TPS22917 (U3) |
| Datos de los LED por tecla | búfer SN74LVC1G125 (U4) |
| Indicador | LED blanco 0603 (D2): Bloq Mayús en la mitad izquierda, Bloq Num en la derecha |
| Pantalla | cabecera de 5 pines para una pantalla tipo nice!view (J3) |
| Batería | dos agujeros para los cables de la batería (J2) |

## Ficheros

| Ruta | Contenido |
|---|---|
| `BFS-ProMicro-BLE.kicad_pro`, `.kicad_sch`, `.kicad_pcb` | Proyecto KiCad 10 |
| `BFS-ProMicro-BLE.kicad_sym`, `BFS-ProMicro-BLE.pretty/` | Símbolos y huellas propios |
| `doc/schematic.pdf` | Esquema |
| `doc/carrier-top.png`, `doc/carrier-bottom.png` | Vistas de la placa |
| [`../production/BFS-ProMicro-BLE-v0.1/`](../production/BFS-ProMicro-BLE-v0.1/) | Gerber, BOM y CPL enviados a JLCPCB |

## Fabricación

Placa de dos capas y 1,6 mm. JLCPCB monta las piezas SMD de la cara superior y el interruptor deslizante; el cabezal Pico, los
zócalos del módulo, la cabecera de la pantalla y los cables de la batería se sueldan a mano.

El BOM y el CPL están listos para JLCPCB. El CPL ya incluye las correcciones comprobadas en el visor de JLCPCB: las
piezas SOT-23 y TSSOP van giradas, y el interruptor deslizante se desplaza 2 mm para colocar el centro de la pieza en
lugar del pin 1. Si vuelves a exportar el CPL desde KiCad, aplica las mismas correcciones.

## Licencia

MIT, como el resto del hardware del BFS9000. Ver [LICENSE](../LICENSE) y [NOTICE.md](../NOTICE.md).
