# BFS9000 Air (ᛒFS9000): diario de diseño del controlador BLE

> 🇬🇧 **Prefer to read this in English?** → [BLE-DESIGN-LOG.md](BLE-DESIGN-LOG.md)

Este documento recoge el proceso para convertir el BFS9000 en un teclado inalámbrico (Bluetooth, firmware ZMK): las
opciones que se han estudiado, las que se han descartado y por qué, y el estado actual. Se irá ampliando a medida que
avance el proyecto.

La versión inalámbrica se llama **BFS9000 Air**, con el apodo **ᛒFS9000**. La primera letra es la runa Berkanan (ᛒ),
que es la B de BFS y la mitad del logo de Bluetooth. Ese logo une dos runas, y Unicode no tiene un carácter propio para
él. En el firmware, el nombre Bluetooth es `BFS9000 Air`.

**Estado (01/01/2027):** placas `BFS-ProMicro-BLE` v0.1 fabricadas y probadas en el banco. El firmware ZMK funciona en
la PCB de la mitad derecha por Bluetooth y también con un dongle USB opcional con pantalla redonda (apartado 8). El
firmware todavía no está publicado.

## 1) Objetivo y restricciones

- Pasar el BFS9000 a Bluetooth **sin rediseñar la PCB del teclado**: una placa propia que encaje en el hueco del
  controlador (huella Raspberry Pi Pico 2×20, hoy ocupada por una YD-RP2040).
- Firmware **ZMK** (QMK no tiene Bluetooth). Las dos mitades se comunican por Bluetooth, sin cable TRRS.
- Consumo en reposo bajo (batería LiPo) y piezas fáciles de conseguir.

**Punto de partida (PCB del BFS9000 rev 0.4):**
- Matriz 6 × 11 COL2ROW con diodos, encoder EC11 y trackpad Azoteq TPS65 opcional por I2C (conector de 4 pines, sin
  RDY), además de 62 LED SK6803 MINI-E por mitad alimentados desde VSYS sin interruptor.
- El hueco usa 25 GPIO. Con ZMK y split por Bluetooth sobran TX/RX (split por cable) y el pin de mano, así que hacen
  falta **22**: 11 columnas, 6 filas, 2 encoder, 2 I2C y 1 de datos de LED.
- VBUS (pin 40) llega a VSYS a través de un diodo de la placa base. Por eso las portadoras lo dejan sin conectar:
  si no, el USB alimentaría los LED saltándose el interruptor.
- Bajo el hueco del controlador hay cobre por las dos caras. La antena del módulo siempre queda sobre cobre de la
  placa base, así que habrá que medir el alcance.

## 2) Búsqueda de placas existentes (27–28/11/2026)

No existe ninguna placa nRF52840 comercial pin a pin con la Pico:
- **Pico W / Pico 2 W:** encajan pin a pin, pero ZMK no tiene Bluetooth para su chip de radio.
- **nice!nano y clones (formato Pro Micro):** ~21 GPIO; les falta al menos uno para el teclado sin ampliar pines.
- **Otras placas:** algún proyecto de nRF52840 en formato Pico está sin terminar, y alguna placa comercial de tamaño
  similar tiene otro pinout.

De ahí salen las cuatro vías que se describen abajo, en orden cronológico.

## 3) Vía A: clon de la Pico con nRF52840 propio (`BFS-Pico-BLE`), descartada

Placa propia del tamaño de la YD-RP2040 que sirviera para cualquier teclado con zócalo Pico.
- **Módulo:** Raytac MDBT50Q-1MV2 (nRF52840, 48 GPIO, certificado).
- **Alimentación:**
  - cargador TI BQ25185 con ruta de alimentación;
  - regulador de 3,3 V de bajo consumo;
  - interruptor de carga con límite de corriente para VSYS;
  - medida de batería con divisor conmutado.
- **Otros:** USB-C con protección ESD, LED RGB en la placa y bootloader UF2.
- **Placa:** 4 capas, 22,86 × 53,34 mm.

Se hicieron el esquemático (v1 → v1.3, varias rondas de revisión técnica), las huellas, la colocación y el rutado
completo.

**Por qué se descartó:** presupuesto de JLCPCB (28/11/2026) de **~290 $ por 5 placas montadas**, unos 58 $ por
placa: módulo, 4 capas, vías de 0,2 mm y muchas piezas. Demasiado para el objetivo.

**Lo que se aprendió y se mantuvo:**
- No conectar VBUS en el hueco.
- Cortar la alimentación de los LED de las teclas con un interruptor de carga.
- Los pines del nRF52840 que solo admiten señales lentas (Nordic: "low frequency only").
- Preparar ZMK para usar P0.09/P0.10 (NFC) como GPIO.

## 4) Vía B: portadora para un clon del Arduino Nano 33 BLE (`BFS-Nano-BLE`), descartada

Portadora pasiva de 2 capas para un clon del Nano 33 BLE con cargador:
- 22 GPIO en agujeros normales, justo los necesarios.
- PCB: 4,10 $ las 5 placas, más ~23 $ de envío.

**Por qué se descartó:**
1. No se encontraba a la venta de forma fiable.
2. El diseño Nano 33 BLE consume mucho en reposo (0,3–0,9 mA según medidas publicadas del original, frente a decenas
   de µA de un nice!nano). Con una batería de 500 mAh, solo eso la vaciaría en semanas.

El 29/11/2026 apareció un anuncio de ese mismo clon (con cargador y 30 GPIO), pero por consumo, firmware (bootloader
de Arduino, sin definición en ZMK) y precio se mantuvo descartado.

## 5) Vía C: portadora para el módulo "52840nano" de 25 GPIO (`BFS-52840nano`), descartada

Módulo de AliExpress derivado del nice!nano v2: mismo cargador y VCC de 3,3 V conmutable por P0.13, y además dos
filas interiores de pines (25 GPIO). Ese modelo daba los 22 pines sin expansor.

**Diseño:**
- Portadora de 2 capas con el módulo al tresbolillo respecto al cabezal Pico (desplazado 1,27 mm), para que los
  agujeros no se toquen.
- Huella dibujada a partir de un render. Después se confirmó contra la huella oficial del fabricante, con menos de
  0,1 mm de diferencia.
- **Interruptor deslizante:** no lleva la corriente de los LED. Habilita un interruptor de carga TPS22917 (2 A) que
  alimenta VSYS desde la batería, y su señal es el VCC conmutable del módulo, así que los LED se apagan también cuando
  el teclado duerme.
- **Indicador Bloq Mayús/Num:** un SK6803 MINI-E (el mismo LED del teclado), con su propio interruptor de carga.
- **Búfer SN74LVC1G125:** alimentado desde VSYS, para no inyectar datos en los LED apagados (aislamiento sin
  alimentación, Ioff).
- **Medidas físicas:** con zócalo hembra cabe una LiPo de hasta ~6–8 × 14 × 40 mm bajo la portadora. La tapa del
  controlador necesita separadores de unos 21 mm.
- **Presupuesto:** 33,75 $ por 5 placas montadas, más envío.

**Por qué se descartó:** riesgo de suministro.
- Hay pocos vendedores y las variantes de 25 GPIO estaban agotadas.
- Existen versiones (V2 y V5) que cambian sin aviso; la V5 no tiene una de las filas interiores.
- Diseñar sobre un módulo que puede desaparecer no compensa.

## 6) Vía D (actual): módulo estándar Pro Micro + expansor (`BFS-ProMicro-BLE`)

**Idea:** usar el módulo más estándar del mundo de los teclados inalámbricos y suplir los pines que faltan con un
expansor.
- **Módulo:** nice!nano v2 o cualquier clon Pro Micro nRF52840 (SuperMini, el propio 52840nano…). Solo se usan las
  dos filas de 13 pines de los bordes, con el pinout oficial del nice!nano v2. Hay muchos fabricantes, ZMK lo soporta
  de serie (`nice_nano_v2`) y se graba con UF2.
- **Alternativa estudiada:** el Seeed XIAO nRF52840 Plus. Se descartó porque tiene un único fabricante, sus pines de más
  son pads SMD en la cara de abajo y sus 3,3 V no se pueden apagar.
- **Expansor TCA9555 (I2C) para las 11 columnas.** La matriz es COL2ROW, así que las columnas son salidas: ZMK acepta
  salidas de un expansor si las filas siguen en pines nativos, y el teclado sigue despertando por interrupción al
  pulsar una tecla. El escaneo solo usa el bus mientras hay teclas pulsadas.
- **Pines nativos:** quedan 11 en vez de 22.

| Función | Pin del nRF52840 |
|---|---|
| Datos de los LED de las teclas | P0.06 |
| Trackpad (I2C) SDA / SCL | P0.17 / P0.20 |
| Expansor, bus I2C propio, SDA / SCL | P0.08 / P0.11 |
| Filas 0–5 | P0.31, P0.29, P0.02, P1.15, P1.13, P1.11 |
| Encoder A / B | P1.04 / P1.06 |
| LED indicador | P0.09 |
| Pantalla tipo nice!view: MOSI / SCK / CS | P0.24 / P0.22 / P0.10 |
| Libre | P1.00 |

**Decisiones y correcciones en el camino:**
1. **Expansor siempre alimentado.** Al dormir, ZMK corta el VCC del módulo, pero el expansor tiene que mantener las
   columnas activas para que una tecla pueda despertar el teclado. Por eso se alimenta desde la batería con un
   regulador XC6206 de ~1 µA de consumo propio.
2. **Bus I2C propio para el expansor.** Con el bus del trackpad apagado (líneas a 0 V), el TCA9555 pasaría de ~1 µA a
   0,7–1,3 mA en reposo. Con su propio bus y resistencias de pull-up de 4,7 kΩ al 3,3 V permanente, el expansor y el
   regulador añaden unos 2 µA.
3. **Indicador.** El SK6803 se sustituyó por un único LED blanco 0603 con 1 kΩ (~0,7 mA, solo mientras está encendido).
   La misma placa va en las dos mitades: en la izquierda indica Bloq Mayús y en la derecha Bloq Num. Si hace falta, el
   brillo se puede bajar por PWM. Sin el SK6803 desaparecen su interruptor de carga y su consumo en reposo.
4. **Cabecera para pantalla** Sharp memory LCD tipo nice!view (5 pines: MOSI, SCK, VCC, GND, CS). Se alimenta del VCC
   conmutable.
5. **Se mantienen:** el interruptor deslizante con el TPS22917 para los LED de las teclas, el búfer SN74LVC1G125 y la
   franja sin cobre bajo la antena.

**Comprobaciones:**
- ERC sin errores. DRC sin errores de cobre ni conexiones pendientes.
- Margen de 0,3 mm al borde de la placa respetado.
- Giros y polaridades comprobados en el visor de montaje de JLCPCB.
- Dos rondas de revisión técnica sin problemas bloqueantes.

**Presupuesto de JLCPCB (29/11/2026):** 5 placas negras HASL de 2 capas con montaje Economic de la cara
superior (16 piezas SMD y el deslizante) = **39,65 $ sin envío**:
- PCB: 4,00 $.
- Montaje: 35,65 $, de ellos 11,12 $ en componentes y 9,27 $ de recargo por piezas extendidas.

A eso hay que sumar el módulo (~4–8 $ un clon SuperMini, ~21–25 $ un nice!nano original).

## 7) Fabricación y primeras pruebas de banco (diciembre de 2026)

**Pedido:** 10 placas negras HASL con montaje Economic de la cara superior, **45,61 € sin envío** (PCB 4,61 €, montaje
41,00 €). Antes de pedir, el visor de JLCPCB mostró el interruptor deslizante desplazado 2 mm: KiCad exporta el origen de
la huella (el pin 1) y JLCPCB espera el centro de la pieza. Se corrigió en el fichero de colocación.

**Montaje:** el módulo va sobre dos zócalos hembra de 13 pines con cuerpo de ~5 mm y no toca el expansor. Las filas del
módulo y las de la Pico están a solo 1,27 mm, así que el plástico de una tira tapa parte de los pads de la otra. Se puede
soldar, pero hay que planificar el orden.

**Montaje de prueba:** una placa con un módulo SuperMini nRF52840, alimentada por USB, sin batería ni teclado. El módulo
ejecuta un pequeño programa de prueba en CircuitPython que maneja el expansor y lee las filas.

| Prueba | Resultado |
|---|---|
| Cortos en las alimentaciones | Ninguno |
| Módulo por USB | Se identifica como nice!nano, bootloader UF2 0.6.0, SoftDevice S140 6.1.1 |
| VCC del módulo | 3,29 V |
| Línea de batería (B+) con USB y sin batería, antes del puente de abajo | 4,15 V: el pin RAW de este clon no lleva los 5 V del USB |
| Expansor | Responde en 0x20 en su propio bus I2C |
| Matriz (uniendo pines con un cable) | Detectadas las 11 columnas y las 6 filas, sin pulsaciones de más |
| Encoder A / B | Detectadas las dos líneas |
| LED indicador | Funciona |
| Interruptor deslizante (VSYS) | 4,16 V encendido, 0,66 V apagado sin nada conectado |

**Sobre el módulo SuperMini:** los colores de los LED están cambiados respecto al nice!nano. El rojo es el del usuario y
el azul el del cargador. Sin batería, el azul parpadea porque el cargador se reinicia cada vez que el consumo de la placa
descarga su condensador de salida: una vez por segundo en reposo, y tan rápido que parece fijo con más consumo. Con el
interruptor encendido, dejar al aire la entrada del búfer de los LED (P0.06) aumenta ese consumo, así que el firmware debe
mantenerla en un nivel fijo.

**Puente de corriente de carga:** el módulo tiene dos pads vacíos en la cara de abajo, junto a RST y VCC. En esta unidad
miden 2 kΩ y 10 kΩ respecto a GND, igual que en el esquema publicado del SuperMini. Al unirlos quedan 1,67 kΩ y la corriente
de carga sube por encima de los ~100 mA de serie. Las fuentes no coinciden en el nuevo valor (de 300 a 600 mA), así que hay
que medirlo. Solo es adecuado para celdas grandes, como una 18650, y no para una LiPo pequeña.

Con USB y sin batería, B+ marcaba 4,15 V antes de unir los pads y después marca 4,33–4,44 V en continua, con 0,29 V en
alterna (VCC marca 0,00 V en alterna). Probablemente es normal sin batería: la hoja de datos de este tipo de cargador avisa
del rizado a la salida sin batería, y
[otra guía sobre estos clones](https://www.beachyuk.com/blog/connecting-and-testing-promicro-nrf52840-clones) espera
4,3–4,8 V en B+, que bajan a 4,2 V o menos al conectar una batería. No se han encontrado casos que relacionen la subida con
el puente, así que no se descarta su efecto. Con una celda protegida, el cargador para por debajo de 4,2 V (ver «Primera
carga con batería», más abajo).

**Prueba con ZMK:** el mismo módulo, también por USB y sin batería, con el firmware ZMK de la mitad izquierda (ZMK sobre
Zephyr 4.1). Ese firmware todavía no está publicado.

| Prueba | Resultado |
|---|---|
| Matriz (uniendo pines con un cable) | Las 11 columnas y las 6 filas dan una sola tecla cada vez, sin teclas de más ni pulsaciones superpuestas |
| LED indicador | Sigue a Bloq Mayús |

ZMK no puede apagar las columnas del expansor desde la interrupción de una pulsación: el controlador rechaza la orden
(`-EWOULDBLOCK`) porque el bus I2C no se puede usar ahí. Por eso la primera lectura tras una pulsación se hace con todas
las columnas activas y puede ver teclas de más en la misma fila. Esa misma lectura va apagando las columnas, así que la
siguiente ya es correcta. El filtro de rebotes descarta la primera porque una tecla tiene que verse en más de una lectura
(lectura cada 5 ms, 5 ms para pulsar y 10 ms para soltar). No hay que bajar a 0 el tiempo de pulsación. Es un efecto del
firmware, no de la placa: el mismo error aparece con
[el registro de desplazamiento 74HC595](https://github.com/zmkfirmware/zmk/issues/2945), el que recomienda ZMK para
ampliar pines.

Con ZMK, el modo de carga se activa con un doble toque entre RST y GND, o con la tecla de bootloader de la capa Fn.

**Primera prueba en el teclado (27/12/2026):** la portadora montada en la PCB de la mitad derecha, por USB y sin batería,
con solo los switches de la columna del F7 y el encoder. Esta mitad va sin LED en las teclas, así que no se sueldan los
62 SK6803, C1–C4, D31 ni J5/J6. Como las mitades se comunican por Bluetooth, tampoco hacen falta el jack TRRS (J2), Q1,
JP1 ni las resistencias de lado. El firmware de esta prueba se compiló sin los LED de las teclas y mantiene P0.06 a nivel
bajo. Como mitad izquierda se usó otro módulo SuperMini suelto, por USB, con el firmware izquierdo.

| Prueba | Resultado |
|---|---|
| Emparejamiento entre mitades por Bluetooth | Automático al arrancar, después de borrar los ajustes de los dos módulos |
| Columna del F7 (F7, 6, Y, H, N, Retroceso) | Cada tecla llega una sola vez a través de la mitad izquierda, sin teclas de más |
| Varias teclas a la vez (hasta 4 de la columna) | Llegan todas, sin teclas de más |
| Encoder | Av Pág / Re Pág a través de la mitad izquierda. Daba dos pasos por clic porque este EC11 da cuatro cambios de señal por clic: `steps` pasa de 40 a 80 |
| LED indicador (Bloq Num) | Funciona. El firmware lo apagaba con la mitad en reposo, pero el reposo de esta mitad solo cuenta sus propias teclas; ahora solo se apaga cuando duerme o se desconecta. Tras reconectar, ZMK no reenvía Bloq Num hasta que cambia |

![Portadora BFS-ProMicro-BLE en la mitad derecha, con la columna del F7](../media/ble/ble-right-half-first-test.jpg)

Con USB, Windows muestra la mitad derecha como «BFS9000» con un error. Es normal: esa mitad no hace de teclado USB y solo
toma la alimentación.

**Matriz completa (27/12/2026):** una versión de prueba del firmware izquierdo registraba por USB cada pulsación, y un
pequeño script iba tachando las 116 posiciones del keymap. Pulsando cada posición con unas pinzas llegaron 115 de las 116.
La que falta es el pulsador del encoder izquierdo, que todavía no estaba soldado. Las pocas pulsaciones repetidas eran de
las pinzas, no de la matriz.

**Fallo de I2C en el driver de matriz de ZMK (31/12/2026):** apareció por casualidad, al intentar entrar en el bootloader
uniendo RST y GND por el lado equivocado del módulo: en el otro lado, en la misma posición, están SDA y GND. Con una tecla
pulsada, al unir SDA a GND la mitad dejaba de responder y la tecla se repetía sin parar hasta reiniciar. La causa está en
`kscan_gpio_matrix.c`: cuando falla una escritura en el expansor, el escaneo termina sin volver a programarse y sin
reactivar las interrupciones. El arreglo, enviado a ZMK en [zmkfirmware/zmk#3605](https://github.com/zmkfirmware/zmk/pull/3605) y pendiente de revisión,
reintenta el escaneo tras un error y ya no toca las columnas desde la interrupción. Probado en la mitad derecha: con SDA
unido a GND hubo 26 escrituras fallidas en unos 8 s, la tecla se soltó sola al quitar el cortocircuito y las siguientes llegaron bien.
Registro completo: [zmk-kscan-i2c-error-recovery.log](test-logs/zmk-kscan-i2c-error-recovery.log).

**Primera carga con batería (01/01/2027):** una Panasonic NCR18650B (MH12383, 3200 mAh) con su placa de protección,
conectada a B+/B- del módulo con el puente de carga hecho. La celda venía cargada del día anterior con un cargador
LiitoKala, así que esta prueba comprueba el final de la carga, no la corriente.

| Prueba | Resultado |
|---|---|
| Tensión en reposo antes de cargar | 4,16 V (otra celda igual sin protección, cargada a la vez: 4,15 V) |
| Tensión durante la carga | 4,19 V |
| Fin de carga | El LED azul se apaga a los ~30 minutos y la celda queda en 4,17 V. El cargador no pasa de 4,2 V |
| Nivel de batería en el dongle | 89 % durante la carga (con 4,19 V en el multímetro) y 93 % al terminar. ZMK calcula el porcentaje con una recta entre 3,45 V (0 %) y 4,2 V (100 %): 4,19 V serían un 99 %, así que la medida interna parece ir unos 50–80 mV corta. Falta confirmarlo midiendo a la vez con el multímetro y con la batería más baja |
| Alimentación por USB | Carga con el USB del PC, con un hub alimentado y con otro cargador. Con el cargador original de un Google Pixel 9 Pro XL no carga |

No se ha comprobado por qué no carga con el cargador del Pixel. Un cargador USB-C solo da 5 V cuando el otro extremo lleva
resistencias en las líneas CC; si a este clon le faltan, no cargaría con ningún cargador ni cable C a C. Hay que probar ese
cargador con otro cable y otro cable C a C con otro cargador.

**Consumo de la mitad derecha con batería (01/01/2027):** la misma celda, el multímetro en serie con la batería (escala
de 20 mA, resolución de 0,01 mA) y un firmware de prueba que se duerme al minuto sin actividad. La mitad va conectada al
dongle.

| Estado | VCC cortado al dormir (lo normal en ZMK) | VCC sin cortar |
|---|---|---|
| Despierta y conectada, sin tocar nada | 0,16–0,23 mA | ~0,23 mA |
| Con una tecla pulsada | 4,9–5,0 mA | sin medir |
| Dormida | **0,76 mA** | **0,16 mA** |

- **Tecla pulsada:** mientras hay una tecla pulsada, el firmware escanea la matriz cada 5 ms por I2C. Al soltarla vuelve
  al reposo. Se podría bajar alargando el periodo de escaneo o escribiendo el expansor una sola vez por columna (sin
  probar).
- **Encoder:** si se gira con la mitad dormida, el consumo sube a ~1 mA. Cada línea que queda cerrada gasta ~0,25 mA
  por su pull-up interno (~13 kΩ). Solo importa si el encoder se queda cerrado en reposo. Se evitaría desconectando esos
  pines al dormir (sin hacer).
- **Despertar:** la mitad se duerme, se desconecta del dongle y despierta con una tecla.

Dormida tendría que gastar decenas de µA como mucho. Con la mitad dormida, las tensiones eran las esperadas: VCC a 0 V,
SDA/SCL a 3,29 V, las filas a 0 V, el encoder a 3,3 V y P0.09/P0.06 a 0 V. Por tanto, ni la portadora ni el teclado
tenían un camino de fuga. La causa está en el módulo, un SuperMini nRF52840 de la tienda EC Buying del que no hay
esquema del vendedor. El VCC externo sale de un regulador de 5 patas situado bajo el USB, a la izquierda. Entre su
entrada (la tensión de batería) y su patilla de encendido (CE, unida a P0.13) hay una resistencia de pull-up que
mide **5,5 kΩ** (5,50 y 5,52 kΩ entre las dos patas, sin alimentación). En el diseño del que salen estos clones es de
10 MΩ; el valor de 5,6 kΩ es un defecto conocido de algunos lotes
([wiki de nrfmicro](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-issue-fixes), [done.land](https://done.land/components/microcontroller/families/nordic/nrf52840/developmentboards/promicroclone/low-poweroperation/), [reconstrucción en KiCad](https://github.com/sasodoma/nrf52840-promicro)). Al cortar el VCC, ZMK pone P0.13 a 0 V, y por
la resistencia pasan 4,15 V / 5,5 kΩ ≈ 0,75 mA. Con P0.13 a 3,3 V siguen pasando (4,15 − 3,3) V / 5,5 kΩ ≈ 0,15 mA. Sin
ese defecto, la mitad dormida gastaría unos 10–20 µA (estimación).

Hay dos arreglos:
- **Hardware:** cambiar la resistencia (0201) por una de 1–10 MΩ, o quitarla. Así el VCC se puede seguir cortando.
  Se quitó en el módulo derecho (ver más abajo).
- **Firmware:** no cortar el VCC al dormir (`CONFIG_ZMK_EXT_POWER=n` y P0.13 fijo a nivel alto con un gpio-hog). Así
  se queda en 0,16 mA. Solo vale en una mitad sin LED: el VCC enciende, a través del deslizante, el interruptor de carga
  de los LED, y con el VCC encendido los 62 SK6803 seguirían alimentados con la mitad dormida.
  No hay que dejar P0.13 en alta impedancia: la resistencia lo subiría a la tensión de la batería, por encima del
  máximo del nRF52840 (VDD + 0,3 V).

**Resistencia quitada (01/01/2027):** la resistencia es una 0201 situada justo encima de la patilla CE del regulador,
hacia el USB, como en la [reconstrucción en KiCad](https://github.com/sasodoma/nrf52840-promicro). La resistencia de al lado, junto al LED verde, mide 1 kΩ y no es
la del defecto. Se quitó con el soldador, sin poner otra en su lugar: con ZMK en marcha, P0.13 siempre tiene un nivel
fijo, y solo queda sin fijar mientras el módulo arranca.

| Dormida | Con la resistencia | Sin la resistencia |
|---|---|---|
| VCC sin cortar | 0,16 mA | 0,09 mA |
| VCC cortado (firmware normal) | 0,76 mA | **0,047 mA** (escala de 2 mA) |

Con el VCC cortado, el consumo dormida baja unas 16 veces. El firmware normal de ZMK vuelve a servir tal cual, también
en una mitad con LED. Con una celda de 3200 mAh, 47 µA serían años de reposo en teoría; en la práctica manda la
autodescarga de la batería. Lo que queda está algo por encima de los 4–20 µA de un clon sin defectos. Podría venir del
diodo W5 del módulo, que en algunos lotes fuga unos 60 µA según la misma reconstrucción, más el expansor y su
regulador. No se ha investigado.

![Módulos SuperMini nRF52840 de EC Buying: a la izquierda, uno sin montar con la resistencia de pull-up (en el círculo); a la derecha, el de la mitad derecha ya sin ella](../media/ble/ble-supermini-pullup-removed.es.jpg)

**Los módulos:** los SuperMini de EC Buying costaron 6 € los dos (3 € cada uno), frente a los ~21–25 $ de un
nice!nano original. Hay dos unidades con la misma PCB y cada pieza en el mismo sitio, pero con piezas de lotes
distintos:

| Pieza | Módulo de la mitad derecha | Módulo sin montar |
|---|---|---|
| nRF52840 (año y semana de fabricación) | 2027LD | 2109XI |
| Regulador del VCC | sin marca visible | 12UL |
| Componente grande de la izquierda | 3Y245 | DA330C |

Los fabricantes de estos clones montan lo que tienen en cada remesa. Por eso dos módulos iguales pueden consumir
distinto, y hay que comprobar cada unidad. La segunda unidad, todavía sin pines, no se ha medido; por ser el mismo diseño
es probable que tenga el mismo defecto.

Para el teclado de uso diario se usarán nice!nano originales. Estos clones irán montados en un teclado con la PCB
versión 0.2.

## 8) Dongle USB con pantalla redonda (diciembre de 2026)

ZMK puede usar un tercer dispositivo como central: un dongle USB que se queda conectado al ordenador, mientras las dos
mitades pasan a ser periféricos Bluetooth. Así la mitad izquierda gasta menos batería, porque ya no mantiene el enlace con
el ordenador, y queda sitio para una pantalla que no depende de la batería.

**Hardware:** otro módulo SuperMini nRF52840 (13 pines por lado) y una pantalla redonda GC9A01 de 1,28" (240 × 240, SPI,
7 pines: VCC, GND, SCL, SDA, DC, CS y RST; la retroiluminación va siempre encendida). La pantalla va soldada con cables al
módulo, sin placa portadora. El dongle siempre se alimenta por USB.

| Pin de la pantalla | Pin del nRF52840 |
|---|---|
| SCL / SDA | P0.20 / P0.17 |
| CS / DC / RST | P0.22 / P0.24 / P1.00 |
| VCC | VCC del módulo (3,3 V conmutados por P0.13) |

**Firmware:**
- Nuevo shield `bfs9000_dongle` (central con dos periféricos y ZMK Studio por USB). La mitad izquierda lleva un snippet que
  la convierte en periférico; la derecha usa el mismo firmware en los dos modos. Para cambiar de modo hay que borrar los
  ajustes de las mitades.
- Pantalla: anillos de batería de cada mitad, capa activa, perfiles Bluetooth y Bloq Mayús/Num. También muestra la ayuda en
  pantalla del firmware de Vial, en inglés y en español, con una fuente adicional para Ñ, Ç, ¡, ¿ y €. El dongle aprende
  qué mitad es cada una por las posiciones de las teclas que recibe y lo recuerda.
- El hilo de la pantalla necesita unos 3,7 KB de pila y ZMK le da 3 KB por defecto. Con el valor por defecto se bloqueaba y
  las mitades no conectaban; con 6 KB funciona.

**Animación fluida:** al principio los anillos se movían a unos 5 fotogramas por segundo. Una versión de demostración, que
mueve los anillos sola y muestra en pantalla los fotogramas por segundo y la carga de CPU, mostró que el cuello de botella
era la CPU y no el bus SPI (la espera del bus era de 0 ms).
- La causa está en LVGL 9.3.0-dev, la versión que usa ZMK: `lv_obj_area_is_visible` amplía cada petición de redibujado al
  objeto entero. Los anillos ocupan casi toda la pantalla, así que cada paso de la animación redibujaba alrededor del 90 %.
- El firmware lo esquiva sin tocar LVGL: actualiza el anillo con las peticiones de redibujado desactivadas y después pide
  redibujar solo el trozo de arco que ha cambiado. Una prueba de rendimiento en el PC confirma que no quedan píxeles sin
  actualizar.
- La pantalla pasó de SPIM2 a 8 MHz a SPIM3 a 32 MHz, sin cambiar el cableado. En el nRF52840, SPIM3 es el único periférico
  SPI que pasa de 8 MHz.
- La imagen tiene que quedar por debajo de 0xAD000: el bootloader UF2 0.6.0 no escribe más allá de esa dirección, lo que
  deja unos 552 KB para la aplicación. Una imagen más grande pierde el final sin dar ningún error, y la placa se queda en
  el bootloader. Compilar todo para velocidad (unos 600 KB) no cabe, así que solo se compilan con `-O2` las fuentes de LVGL
  que dibujan los anillos. La imagen actual acaba en 0xAC100, unos 4 KB por debajo del límite.

| Versión | Fotogramas por segundo | Dibujo por fotograma | CPU | Fotograma más largo |
|---|---|---|---|---|
| 32 MHz, antes del arreglo | 4,6 | 212 ms | 99 % | 229 ms |
| 32 MHz, con el arreglo (actual) | 24,1 | 37 ms | 85 % | 177 ms |

Los fotogramas más largos vienen de un cambio de color de un anillo entero. En uso normal solo pasa cuando una batería
cruza un umbral.

**Prueba de banco (30/12/2026):** las dos mitades conectan con el dongle y la pantalla muestra su estado. Quedan por probar
la escritura a través del dongle, las capas, la tecla de ayuda y ZMK Studio.

![Pantalla redonda del dongle USB en el banco, todavía sin las mitades conectadas](../media/ble/ble-dongle-round-display.jpg)

Una peana de dos piezas impresa en 3D sostiene la pantalla a unos 65°, con el USB-C detrás y la antena delante, lejos del
metal. Todavía no se ha comprobado cómo encaja.

## 9) Pendiente

- [ ] Firmware ZMK (probado en el banco, todavía sin publicar):
  - hecho: placa basada en `nice_nano_v2`, TCA9555 como controlador GPIO de las columnas, P0.09/P0.10 como GPIO
    (`nfct-pins-as-gpios`) y LED indicador según la mitad;
  - pendiente: pantalla tipo nice!view en las mitades y driver del trackpad sin línea RDY;
  - hecho también: Bluetooth entre las mitades, encoder, varias teclas a la vez, matriz completa y dongle USB con pantalla
    redonda (apartado 8);
  - por probar: Bluetooth al ordenador, capa Fn y, con el dongle, escritura, capas, ayuda y ZMK Studio;
  - enviado a ZMK: arreglo del fallo de I2C del driver de matriz ([zmkfirmware/zmk#3605](https://github.com/zmkfirmware/zmk/pull/3605), apartado 7).
- [x] Pruebas de banco sin batería ni teclado (apartado 7).
- [ ] Pruebas en el teclado (hecho: columna del F7 y encoder de la mitad derecha por Bluetooth, y 115 de las 116
  posiciones de la matriz): pulsador del encoder izquierdo, LED de las teclas, trackpad y pantalla.
- [ ] Batería (hecho: la carga para por debajo de 4,2 V, apartado 7): corriente de carga real con la celda por debajo de
  ~3,9 V, temperatura del módulo, exactitud del nivel en el dongle y carga con el cargador del Pixel.
- [ ] Consumo dormida (hecho en la mitad derecha: de 0,76 a 0,047 mA quitando la resistencia de 5,5 kΩ, apartado 7):
  medir y arreglar igual los demás módulos y, si hace falta, desconectar el encoder al dormir.
- [ ] Resto de pruebas de banco:
  - margen de nivel alto de las filas con la batería al mínimo (salida del expansor menos la caída del diodo);
  - brillo del LED bajo la tapa;
  - LED de las teclas por debajo de 3,7 V (el SK6803 está especificado de 3,7 a 5,5 V);
  - alcance Bluetooth con la caja definitiva, con y sin pantalla.
- [x] Comprobar con piezas reales que el módulo no toca el expansor (con zócalos hembra de ~5 mm).
- [ ] Próxima revisión: separar más las filas del módulo y las de la Pico, o documentar el orden de soldadura.
- [ ] Dongle: comprobar cómo encaja la peana impresa.

## 10) Lecciones

- Antes de diseñar alrededor de un módulo, conviene confirmar que se puede comprar de forma estable. Que tenga más
  pines no compensa si mañana no existe.
- El consumo en reposo decide la autonomía: hay que mirarlo en cada pieza, incluidas las que solo "esperan", como el
  expansor o el LED indicador.
- Cuando una parte del circuito se apaga, hay que revisar qué pasa con las señales que comparte con lo que sigue
  encendido: buses I2C, datos de los LED, pines de la pantalla.
- Los autorrutadores no respetan siempre todas las reglas, como la distancia al borde. Hay que comprobar cada rutado
  con el DRC.
- Hay que comprobar en el visor del fabricante la posición de cada pieza, no solo su giro: el origen de la huella no
  siempre es el centro de la pieza.
- Los clones no siempre coinciden con el original. Antes de conectar una batería, conviene medir la línea de batería con
  el USB conectado.
- Un expansor en un bus (I2C o SPI) no se puede manejar desde una interrupción. Con ZMK, el filtro de rebotes tiene que
  pedir más de una lectura para que no pasen teclas de más.
- Hay que medir antes de optimizar. La demostración con estadísticas en pantalla mostró que la lentitud era de CPU (una
  librería que redibujaba mucho más de lo necesario), no de velocidad del SPI.
- El bootloader UF2 de estos módulos tiene un límite de tamaño y no avisa cuando se pasa. Hay que comprobar el tamaño de
  cada imagen antes de grabarla.
- Cada clon hay que medirlo dormido y con batería: con USB no se duerme, y un defecto del módulo puede multiplicar el
  consumo por 40. En estos SuperMini basta medir la resistencia entre la entrada y la patilla CE del regulador del VCC:
  tiene que dar 1 MΩ o más.
