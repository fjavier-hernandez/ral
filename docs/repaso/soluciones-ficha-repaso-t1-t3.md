# Soluciones de la ficha de repaso de los temas 1 a 3

Estas son las soluciones de la [ficha de repaso](ficha-t1-t3.md). Corrige tu cuaderno con ellas y fíjate sobre todo en la justificación, porque en el examen cuenta tanto como el resultado. En los ejercicios de diseño (13 y 15) se aplican las mismas premisas que en la PR304: dos tomas de datos por puesto, toma propia para cada punto de acceso (AP, *Access Point*), enlace permanente de 90 m como máximo, latiguillo de usuario de 5 m como máximo, un 25 % de margen sobre los metros medidos y armario en un local con ventilación.

## Tema 1. Arquitectura de red

**1.**

- a) Red de área personal (PAN): los auriculares Bluetooth cubren unos pocos metros alrededor de una persona.
- b) Red de área local (LAN): un aula o un edificio.
- c) Red de área metropolitana (MAN): cubre una ciudad.
- d) Red de área amplia (WAN): une sedes de ciudades distintas a través de redes de operador o de Internet.

Otros ejemplos: una LAN puede ser la red de una oficina con su switch; una WAN, la red de un banco que une todas sus sucursales, o la propia Internet.

**2.** En la topología en estrella todos los equipos se conectan a un nodo central, que hoy es un switch. La ventaja es que, si falla el cable de un equipo, solo se queda sin red ese equipo, y añadir uno nuevo es sencillo. La desventaja es que, si falla el nodo central, se cae toda la red, y además se necesita más cable que en un bus. En un aula, son equipos terminales de datos (DTE) los PC y la impresora de red; son equipos de comunicación de datos (DCE) el switch y el router, o el módem del proveedor.

**3.**

- a) Las capas del modelo OSI, de abajo arriba, son física, enlace de datos, red, transporte, sesión, presentación y aplicación. El modelo TCP/IP tiene cuatro: acceso a la red (equivale a física y enlace), Internet (equivale a red), transporte (equivale a transporte) y aplicación (agrupa sesión, presentación y aplicación).
- b) De arriba abajo: datos de aplicación, segmento, paquete, trama y bits. En la capa de transporte se añade la cabecera TCP (o UDP) con los puertos de origen y destino, y así se forma el segmento. En la capa de red se añade la cabecera IP con las direcciones IP de origen y destino, y se forma el paquete. En la capa de enlace se añade la cabecera Ethernet con las direcciones MAC y una cola con el campo de comprobación (FCS, *Frame Check Sequence*), y se forma la trama. La capa física convierte la trama en bits y la transmite como señal por el medio.

**4.** Hay **5 dominios de colisión** y **1 dominio de difusión**. Cada puerto del switch es un dominio de colisión: el enlace R1–S1, los enlaces de PC1, PC2 y PC3, y el enlace del hub H1, que forma un único dominio de colisión junto con PC4, PC5 y PC6, porque el hub repite todo lo que recibe por todos sus puertos. El hub no separa colisiones ni difusiones. El switch separa las colisiones (una por puerto) pero reenvía las difusiones por todos los puertos. El router separa los dominios de difusión, y como solo se representa uno de sus lados, queda un único dominio de difusión.

## Tema 2. Medios de transmisión y capa física

**5.**

| Categoría | Ancho de banda (aprox.) | Velocidad y distancia típicas | Uso habitual |
| --- | --- | --- | --- |
| Cat. 5e | 100 MHz | 1 Gbit/s a 100 m | Instalaciones antiguas, oficinas pequeñas |
| Cat. 6 | 250 MHz | 1 Gbit/s a 100 m (10 Gbit/s hasta unos 55 m) | Horizontal de oficinas y aulas |
| Cat. 6a | 500 MHz | 10 Gbit/s a 100 m | Obra nueva, puestos y AP con PoE |
| Cat. 8 | 2000 MHz | 25 o 40 Gbit/s hasta 30 m | Centros de datos, entre armarios cercanos |

En un aula de obra nueva elegiría Cat. 6a, porque da 10 Gbit/s en los 100 m del canal y la instalación dura muchos años. La categoría indica las prestaciones del cable (frecuencia y velocidad); el blindaje indica si lleva pantalla contra interferencias. Un U/UTP no lleva ninguna pantalla; un F/UTP lleva una lámina que envuelve los cuatro pares.

**6.**

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Color T568B | Blanco-naranja | Naranja | Blanco-verde | Azul | Blanco-azul | Verde | Blanco-marrón | Marrón |

Respecto a la T568A se intercambian el par naranja y el par verde (pines 1-2 con 3-6). Un latiguillo directo lleva la misma norma en los dos extremos; uno cruzado lleva la T568A en un extremo y la T568B en el otro. Entre un PC y un switch se usa un latiguillo directo. Hoy casi todos los equipos tienen Auto-MDI/X y se adaptan solos, pero la norma sigue siendo esa.

**7.** El ancho de banda es la capacidad nominal del enlace: 1 Gbit/s. El rendimiento es lo que se transfiere de verdad: 850 Mbit/s. No coinciden porque parte de la capacidad se va en cabeceras y control de los protocolos, en retransmisiones y en los límites de los propios equipos (tarjeta de red, disco o procesador).

**8.** La fibra multimodo tiene un núcleo de 50 o 62,5 µm y se usa en distancias de cientos de metros (clases OM3 y OM4, unos 300 a 400 m a 10 Gbit/s). La monomodo tiene un núcleo de unos 9 µm y llega a kilómetros (clase OS2). En un armario actual se usa el conector LC; en instalaciones antiguas aparecen el SC o el ST. Dos precauciones de manipulación: no doblar la fibra por debajo de su radio mínimo de curvatura y no mirar nunca el extremo de una fibra activa, porque la luz del láser es invisible y daña el ojo. También conviene limpiar los conectores y poner los tapones. La atenuación es la pérdida de potencia de la señal con la distancia; se reduce con un medio de mejor clase, con tramos más cortos y con menos empalmes y conectores. La interferencia electromagnética (EMI) es el ruido que inducen en el cable los equipos y las líneas eléctricas cercanas; se reduce con el trenzado de los pares, con cable apantallado, separando el cableado de datos del eléctrico o usando fibra, que no le afecta.

## Tema 3. Cableado estructurado

**9.** Un sistema de cableado estructurado es la instalación fija y normalizada del edificio que lleva la red a cada puesto. Lo forman las tomas de telecomunicaciones (TO), el tendido horizontal desde cada toma hasta el armario, el panel de parcheo, el armario de comunicaciones (*rack*) y el tendido troncal (*backbone*) que une los armarios. La flexibilidad significa que cualquier toma puede servir para cualquier equipo: si en el aula se cambia un PC de sitio, basta con mover un latiguillo en el panel. La evolución significa que el cableado se dimensiona para varios años, con categoría suficiente y puertos de reserva. La centralización significa que todo llega al armario, donde se gestiona y se etiqueta. Un latiguillo de un PC a un switch de mesa no es cableado estructurado porque no hay toma, ni enlace permanente certificado, ni panel, ni etiquetado: es una conexión suelta.

**10.**

- a) 2 + 1 + 2 + 1 = **6 U**.
- b) Elegiría un armario de entre 12 y 25 U, por ejemplo de 12 U, que deja 6 U libres. Las U libres sirven para añadir otro switch, un sistema de alimentación ininterrumpida (SAI) o un pasahilos más sin cambiar de armario. Uno de menos de 12 U quedaría casi lleno el primer día.
- c) El estándar de 19 pulgadas fija la anchura de los bastidores (unos 48 cm), de modo que cualquier equipo *rackeable* encaja. La altura se mide en unidades U de unos 4,45 cm. El equipo se fija con tuercas enjauladas y tornillos a los bastidores; no se apoya sin atornillar.

**11.** Hay que comprobar cada tramo por separado: latiguillos de 5 m como máximo en cada extremo y enlace permanente de 90 m como máximo.

| Enlace | Latiguillo equipo ↔ TO | Enlace permanente | Latiguillo panel ↔ switch | ¿Cumple? |
| --- | --- | --- | --- | --- |
| A | 4 m (≤ 5) | 86 m (≤ 90) | 3 m (≤ 5) | Sí, todos los tramos cumplen (93 m de canal) |
| B | 3 m | 91 m (> 90) | 2 m | No, el permanente supera 90 m aunque el total sea 96 m |
| C | 8 m (> 5) | 82 m | 2 m | No, el latiguillo de usuario supera 5 m aunque el total sea 92 m |

**12.**

- a)

| Concepto | Cálculo | Pérdida |
| --- | --- | --- |
| Fibra | 10 km × 0,35 dB/km | 3,5 dB |
| Fusiones | 4 × 0,1 dB | 0,4 dB |
| Conectores | 4 × 0,5 dB | 2,0 dB |
| Total | 3,5 + 0,4 + 2,0 | **5,9 dB** |

- b) Cumple, porque 5,9 dB no supera 7,0 dB. Queda un margen de 7,0 − 5,9 = **1,1 dB**.
- c) Las fusiones pasan a 2 × 1 + 2 × 0,1 = 2,2 dB. El nuevo total es 3,5 + 2,2 + 2,0 = **7,7 dB**, que supera los 7,0 dB, así que el enlace ya no cumple. El técnico debe rehacer las dos fusiones defectuosas (volver a limpiar, cortar con el cleaver y fusionar) y medir de nuevo hasta que cada una quede en torno a 0,1 dB.

**13.**

- a) Puestos: 16 + 1 + 2 = 19. Tomas de puestos: 19 × 2 = 38. Con las 2 tomas de los AP, el total es **40 tomas**. Hacen falta **2 paneles** de 24 puertos (48 puertos), y quedan **8 puertos de reserva**.
- b) Local P: 74 × 1,25 = 92,5 m, que supera los 90 m del enlace permanente, y además no tiene ventilación. Se descarta por las dos razones. Local Q: 52 × 1,25 = 65 m, que está por debajo de 90 m, y tiene rejilla de ventilación. Se elige el **local Q**.
- c) En el horizontal, cobre de par trenzado Cat. 6a (U/UTP, o F/UTP si hay fuentes de interferencias cerca), porque los tramos no pasan de 90 m. En el enlace de campus de 800 m, fibra monomodo OS2: el cobre no llega a esa distancia y la multimodo se queda en unos 300 a 400 m a 10 Gbit/s.

**14.**

| Dispositivo | Capa OSI | Idea clave |
| --- | --- | --- |
| Repetidor | 1, física | Regenera la señal para alargar el tramo |
| Hub | 1, física | Repite todo por todos los puertos; un solo dominio de colisión |
| Switch | 2, enlace | Reenvía las tramas según la MAC de destino; un dominio de colisión por puerto |
| Router | 3, red | Une redes distintas según la IP de destino; separa dominios de difusión |
| AP | 2, enlace | Une los clientes Wi‑Fi con la red cableada |

El switch aprende su tabla MAC mirando la dirección MAC de **origen** de cada trama que entra y anotando el puerto por el que ha llegado. Si la MAC de destino todavía no está en la tabla, inunda la trama por todos los puertos menos por el de entrada. No separa el dominio de difusión porque las tramas de difusión (destino `FF:FF:FF:FF:FF:FF`) las reenvía siempre por todos los puertos; eso solo lo corta un router o, más adelante, las VLAN.

**15.**

<figure markdown="span">
  ![Edificio B con 73 tomas y armario FD-B unido por fibra monomodo de 220 metros al distribuidor de campus del edificio A, con cortafuegos y router](../img/t3-ex15-campus-dos-edificios.svg){ width="820" }
  <figcaption>Esquema de la instalación del ejercicio 15: horizontal en cobre en el edificio B y enlace de campus en fibra OS2 hasta la sala de servidores del edificio A.</figcaption>
</figure>

- a) Puestos: 20 + 1 + 10 + 4 = 35. Tomas de puestos: 35 × 2 = 70. Con las 3 tomas de los AP, el total es **73 tomas**. Con paneles de 24 puertos, 73 / 24 = 3,04, así que hacen falta **4 paneles** (96 puertos) y quedan **23 puertos de reserva**. Con 3 paneles (72 puertos) faltaría uno.
- b) Local R1: 80 × 1,25 = 100 m, que supera los 90 m, y además no tiene ventilación. Se descarta. Local R2: 60 × 1,25 = 75 m, que no pasa de 90 m, y tiene rejilla de ventilación. El armario va en el **local R2**. Al estar en el centro del edificio, además, los recorridos quedan más equilibrados.
- c) El horizontal va en cobre Cat. 6a, que da 10 Gbit/s en 100 m y soporta bien PoE para los AP. Como es un taller con maquinaria, conviene F/UTP para protegerse de las interferencias. El enlace de campus de 220 m va en fibra monomodo OS2, como se hace en el tema con los enlaces entre edificios: una multimodo OM4 también llegaría a 220 m, pero la OS2 deja margen para crecer en velocidad y distancia. Pérdida del enlace:

| Concepto | Cálculo | Pérdida |
| --- | --- | --- |
| Fibra | 0,22 km × 0,35 dB/km | 0,077 dB |
| Fusiones | 2 × 0,1 dB | 0,2 dB |
| Conectores | 2 × 0,5 dB | 1,0 dB |
| Total | 0,077 + 0,2 + 1,0 | **1,28 dB** (aprox.) |

  Cumple con mucho margen: 7,0 − 1,28 = **5,72 dB**. En un enlace corto pesan más los conectores que la propia fibra.

- d) En el armario del edificio B, **dos switches de 48 puertos** (96 puertos para 73 tomas, con reserva). Uno de ellos, el SW1, con **PoE+** para alimentar los 3 AP por el mismo cable de datos. Los dos llevan puertos **SFP+**: uno para unirse entre sí y otro para el enlace de subida (*uplink*) con un módulo monomodo de 10 Gbit/s (10GBASE-LR) hacia el edificio A. En la sala de servidores del edificio A, un **switch de núcleo** con puertos SFP+ donde termina la fibra de los edificios, un **cortafuegos** que hace de *gateway* de la red del centro y el **router** de salida al proveedor. En el taller y en el laboratorio, AP de interior en el techo; en el patio, un AP de exterior preparado para la intemperie, fijado en la fachada. Todos con alimentación PoE y seguridad WPA2 o WPA3, y en canales distintos para que no se interfieran.
- e) Ocupación: 4 paneles (4 U), 2 switches (2 U), 3 pasahilos (3 U), el repartidor óptico (ODF) (1 U) y la regleta de alimentación (PDU) (1 U): 4 + 2 + 3 + 1 + 1 = **11 U**. Un armario de **24 U** deja **13 U libres** para otro switch, un SAI de rack o una ampliación.

<figure markdown="span">
  ![Frontal del armario de 24 U con ODF, cuatro paneles, dos switches, tres pasahilos, regleta y 13 U libres](../img/t3-ex15-rack-fd-b.svg){ width="820" }
  <figcaption>Frontal del armario FD-B. Cada switch queda entre dos paneles para usar latiguillos cortos.</figcaption>
</figure>

- f) En el armario, **73 latiguillos** de cobre Cat. 6a de unos 0,5 m entre el panel y el switch, uno por toma en uso. En los puestos, **73 latiguillos** de la misma categoría: 70 para los equipos, de 2 a 3 m (nunca más de 5 m), y 3 para los AP, de 1 a 2 m. En total, **146 latiguillos de cobre**. Además, un latiguillo de fibra LC dúplex OS2 en cada edificio, del ODF al módulo SFP+.
- g) Criterio: **edificio, panel y puerto**, con el mismo código en la toma y en el puerto del panel, y una tabla en la documentación que relaciona cada código con su sala. Por ejemplo, la toma **B-P1-07** del taller se conecta al puerto 7 del panel P1 del edificio B, y la toma **B-P3-23** es la del AP del taller, en el puerto 23 del panel P3. El reparto queda así: taller de B-P1-01 a B-P2-18, laboratorio de B-P2-19 a B-P3-14, sala de profesorado de B-P3-15 a B-P3-22 y AP en B-P3-23, B-P3-24 y B-P4-01. El resto del panel P4 es reserva.
- h) El esquema es el primer diagrama de este ejercicio: tomas y AP, horizontal en cobre hasta el FD-B, enlace de campus en fibra OS2 y CD del edificio A con el cortafuegos y el router.
