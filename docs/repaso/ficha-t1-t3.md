---
title: Repaso de los temas 1 a 3
description: Quince ejercicios para repasar en el cuaderno la arquitectura de redes, los medios de transmisión y el cableado estructurado.
---

# Repaso de los temas 1 a 3

Los ejercicios de esta página repasan los tres primeros temas: la arquitectura de la red, los medios de transmisión y la capa física, y el cableado estructurado. Sirven para comprobar que sabes clasificar un caso, explicar un concepto y calcular con los datos del enunciado. Lo que necesitas ya está en el [Tema 1](../01-introduccion-arquitectura/tema1.md), el [Tema 2](../02-medios-capa-fisica/tema2.md) y el [Tema 3](../03-cableado-estructurado/tema3.md). Cada bloque enlaza con su tema por si quieres releerlo antes de empezar. Las respuestas se escriben en el cuaderno.

!!! tip "Cómo trabajar este repaso"
    Hazlo en el cuaderno, en silencio y sin el ordenador. Lee el enunciado, cierra estas páginas y responde con lo que recuerdas.

    En cada cálculo escribe la operación completa, con las unidades, y explica qué representa cada cifra. Si un enlace cumple la norma o no la cumple, justifica cada tramo con su propio límite. Si terminas antes, revisa esas justificaciones. El contraste con los temas se hace en clase, cuando el repaso ya está escrito.

## Tema 1. Arquitectura de red

Los cuatro primeros ejercicios trabajan la extensión de la red, la topología en estrella, los modelos de capas y los dominios de colisión y de difusión. El desarrollo está en el [Tema 1](../01-introduccion-arquitectura/tema1.md).

### Ejercicio 1. Extensión geográfica

Clasifica cada caso según su extensión geográfica: red de área personal (PAN, *Personal Area Network*), red de área local (LAN, *Local Area Network*), red de área metropolitana (MAN, *Metropolitan Area Network*) o red de área amplia (WAN, *Wide Area Network*). Añade un ejemplo real, distinto del enunciado, para una LAN y para una WAN.

- a) Los auriculares Bluetooth de un teléfono.
- b) Los equipos de un aula unidos a un switch.
- c) La red de un ayuntamiento que cubre toda la ciudad.
- d) La conexión de una sede en Elche con otra en Alicante a través de Internet.

### Ejercicio 2. Topología en estrella, DTE y DCE

Explica qué es la topología en estrella y cita una ventaja y una desventaja. En un aula con un switch y varios equipos, indica dos ejemplos de equipo terminal de datos (DTE, *Data Terminal Equipment*) y dos de equipo de terminación del circuito de datos (DCE, *Data Circuit-terminating Equipment*).

### Ejercicio 3. Modelos y encapsulación

**a)** Nombra las siete capas del modelo de interconexión de sistemas abiertos (OSI, *Open Systems Interconnection*) y las cuatro del modelo TCP/IP (protocolo de control de transmisión / protocolo de Internet, *Transmission Control Protocol / Internet Protocol*). Indica la equivalencia entre ambos.

**b)** Un ordenador personal (PC, *Personal Computer*) del aula solicita una página web. Ordena estas unidades de datos de protocolo (PDU, *Protocol Data Unit*) de la capa superior a la inferior: bits, trama, datos de aplicación, paquete y segmento. Explica qué cabecera se añade en cada paso de la encapsulación.

### Ejercicio 4. Dominios de colisión y de difusión

Dibuja esta red en el cuaderno y responde a partir del dibujo. El router R1 tiene, en el único lado que se representa, un switch S1. De S1 cuelgan PC1, PC2 y PC3, y también un concentrador (*hub*) H1, del que cuelgan PC4, PC5 y PC6. ¿Cuántos dominios de colisión hay y cuántos de difusión? Justifica qué hace cada dispositivo (el concentrador, el switch y el router) con las colisiones y con las difusiones.

## Tema 2. Medios de transmisión y capa física

Los ejercicios 5 a 8 piden la tabla de categorías del par trenzado, el orden de colores del conector, la diferencia entre ancho de banda y rendimiento, y la comparación entre fibras. El desarrollo está en el [Tema 2](../02-medios-capa-fisica/tema2.md).

### Ejercicio 5. Categorías del par trenzado

Completa la tabla de categorías (Cat.) del par trenzado no apantallado (UTP, *Unshielded Twisted Pair*).

| Categoría | Ancho de banda aproximado | Velocidad y distancia típicas | Uso habitual |
| --- | --- | --- | --- |
| Cat. 5e | | | |
| Cat. 6 | | | |
| Cat. 6a | | | |
| Cat. 8 | | | |

¿Qué categoría elegirías en un aula de obra nueva y por qué? Distingue la categoría del blindaje. Por ejemplo, un cable U/UTP (*Unshielded/Unshielded Twisted Pair*, sin pantalla ni en el conjunto ni en cada par) no es lo mismo que uno F/UTP (*Foiled/Unshielded Twisted Pair*, con pantalla de lámina en el conjunto y sin pantalla en cada par).

### Ejercicio 6. Colores T568B y tipo de latiguillo

Escribe el orden de colores de la norma T568B en los ocho pines del conector RJ-45 (*Registered Jack* 45, conector registrado). ¿Qué pares se intercambian respecto a la T568A? Explica la diferencia entre un latiguillo directo y uno cruzado, y di cuál usarías entre un PC y un switch.

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Color T568B | | | | | | | | |

### Ejercicio 7. Ancho de banda y rendimiento

Explica la diferencia entre ancho de banda y rendimiento (*throughput*). Un enlace de 1 Gbit/s (gigabit por segundo) transfiere, en la práctica, 850 Mbit/s (megabit por segundo). ¿Cuál de las dos magnitudes es cada valor y por qué no coinciden?

### Ejercicio 8. Fibra multimodo y monomodo

Compara la fibra multimodo (MM, *Multi-Mode*) y la monomodo (SM, *Single-Mode*). Para cada una indica el diámetro aproximado del núcleo, la distancia habitual y la clase: OM3 u OM4 (*optical multimode*, multimodo óptico) u OS2 (*optical singlemode*, monomodo óptico).

Indica el conector habitual en un armario actual, el LC (*Lucent Connector*, conector Lucent), y uno que aparece en instalaciones antiguas, el SC (*Subscriber Connector*, conector de abonado) o el ST (*Straight Tip*, punta recta). Cita dos precauciones de manipulación.

Explica qué es la atenuación y qué es una interferencia electromagnética (EMI, *Electromagnetic Interference*), y cómo se reduce cada una.

## Tema 3. Cableado estructurado

Los ejercicios 9 a 14 aplican el sistema de cableado a un armario, a un canal de cobre, a un troncal de fibra y a la electrónica que va dentro del armario. El desarrollo está en el [Tema 3](../03-cableado-estructurado/tema3.md).

### Ejercicio 9. Qué es el cableado estructurado

Explica qué es un sistema de cableado estructurado y qué elementos lo forman: la toma de telecomunicaciones, el tendido horizontal, el panel de parcheo, el armario de comunicaciones (*rack*) y el tendido troncal (*backbone*). Explica las tres ideas de su diseño, que son la flexibilidad, la evolución y la centralización, con un ejemplo de aula. ¿Por qué el latiguillo que une un PC a un switch de mesa no es, por sí solo, cableado estructurado?

### Ejercicio 10. Ocupación del armario

En el armario de una planta hay que montar 2 paneles de parcheo de 24 puertos de 1 U (unidad de altura del rack), 1 switch de 48 puertos de 1 U, 2 pasahilos de 1 U y un distribuidor óptico (ODF, *Optical Distribution Frame*) de 1 U.

**a)** ¿Cuántas U ocupan estos elementos? Escribe la suma.

**b)** ¿Qué tamaño de armario elegirías (menos de 12 U, entre 12 y 25 U, o de suelo de más de 24 U) y por qué conviene dejar U libres?

**c)** ¿Qué es el estándar de 19 pulgadas y cómo se fija un equipo *rackeable*?

### Ejercicio 11. El canal de cobre de 100 m

El canal Ethernet de cobre mide 100 m (metros): 90 m de enlace permanente, desde la toma de usuario o toma de telecomunicaciones (TO, *Telecommunications Outlet*) hasta el panel, y unos 10 m de latiguillos, como máximo 5 m en cada extremo. Indica si cada enlace cumple la norma y justifícalo. No basta con comprobar que la suma sea menor de 100 m.

| Enlace | Latiguillo equipo–TO | Enlace permanente TO–panel | Latiguillo panel–switch |
| --- | --- | --- | --- |
| A | 4 m | 86 m | 3 m |
| B | 3 m | 91 m | 2 m |
| C | 8 m | 82 m | 2 m |

### Ejercicio 12. Pérdidas de un troncal de fibra

Dos edificios se unen con un troncal monomodo de 10 km (kilómetros) a 1310 nm (nanómetros). Usa estos valores orientativos: la fibra atenúa 0,35 dB/km (decibelios por kilómetro), cada fusión atenúa 0,1 dB y cada conector atenúa 0,5 dB. Entre los dos armarios hay 4 fusiones y 4 conectores. El máximo que admite el equipo es 7,0 dB.

**a)** Calcula la pérdida total del enlace en una tabla, con el concepto, el cálculo y la pérdida.

**b)** ¿Cumple el enlace? ¿Qué margen queda?

**c)** En la comprobación, dos de las fusiones salen a 1 dB cada una en lugar de 0,1 dB. Calcula el nuevo total y explica qué debería hacer el técnico.

| Concepto | Cálculo | Pérdida |
| --- | --- | --- |
| Fibra | | |
| Fusiones | | |
| Conectores | | |
| Total | | |

### Ejercicio 13. Tomas de la planta y local del armario

En una planta hay un aula con 16 puestos de alumnado y 1 mesa de profesor, un despacho con 2 puestos y un pasillo. Cada puesto lleva 2 tomas de datos. El aula lleva 1 punto de acceso (AP, *Access Point*) y el pasillo lleva otro. Cada punto de acceso tiene su propia toma.

Para el armario de planta hay dos locales. El local P, al fondo, no tiene ventilación, y la toma más lejana queda a 74 m de recorrido medido. El local Q, en el centro, tiene rejilla de ventilación, y la toma más lejana queda a 52 m. Esas distancias todavía no incluyen el margen del 25 %. El enlace permanente no debe superar 90 m.

**a)** Calcula el número total de tomas y el número de paneles de 24 puertos que necesitas. Indica cuántos puertos quedan de reserva.

**b)** Elige el local del armario. Aplica el 25 % de margen a los metros medidos y justifica la elección con los 90 m del enlace permanente y con la ventilación.

**c)** ¿Qué medio y qué clase usarías en el horizontal de esta planta y en un enlace de campus de 800 m hasta otro edificio? Justifícalo.

### Ejercicio 14. Dispositivos y su capa

Indica en qué capa del modelo OSI trabajan el repetidor, el concentrador (*hub*), el switch, el router y el AP, y cuál es la idea clave de cada uno. Explica cómo aprende el switch su tabla de direcciones de control de acceso al medio (MAC, *Media Access Control*) y qué hace con una trama cuyo destino todavía no conoce. ¿Por qué el switch no separa el dominio de difusión?

### Ejercicio 15. Diseño de cableado estructurado en dos edificios

Este ejercicio es un diseño completo, como la **[AC305](../03-cableado-estructurado/tema3.md#ac305-propuesta-electronica-centro-educativo)** y la **[PR304](../03-cableado-estructurado/tema3.md#pr304-diseno-cableado-estructurado)**. Un centro tiene dos edificios. En el **edificio A** (principal) está la sala de servidores, que hace de distribuidor de campus (CD, *Campus Distributor*) y de edificio (BD, *Building Distributor*), con la salida a Internet. Se construye un **edificio B** de una sola planta para los talleres, a **220 m** del edificio A por la canalización enterrada. El edificio B tiene:

- un taller con 20 puestos de alumnado y 1 mesa de profesor;
- un laboratorio con 10 puestos;
- una sala de profesorado con 4 puestos;
- un pasillo y un patio cubierto delante de la fachada.

Aplica estas premisas, que son las de la PR304: cada puesto lleva **2 tomas de datos**; el taller y el laboratorio llevan **1 AP interior** cada uno y el patio **1 AP exterior**, cada AP con su propia toma; el enlace permanente no supera **90 m**; el latiguillo de usuario no supera **5 m**; a los metros medidos se les suma un **25 %** de margen; y el armario va en un local con ventilación. Para el armario de planta, que será el distribuidor de planta (FD, *Floor Distributor*), hay dos locales. El **local R1**, junto a la entrada, no tiene ventilación y la toma más lejana queda a **80 m** de recorrido medido. El **local R2**, en el centro del edificio, tiene rejilla de ventilación y la toma más lejana queda a **60 m**.

**a)** Calcula el número total de tomas, los paneles de parcheo de 24 puertos que necesitas y los puertos que quedan de reserva.

**b)** Elige el local del armario. Aplica el 25 % y justifica la elección con los 90 m y con la ventilación.

**c)** Indica el medio y la clase del horizontal y del enlace de campus entre los dos edificios. Calcula la pérdida del enlace de campus con 0,35 dB/km de fibra, 2 fusiones de 0,1 dB y 2 conectores de 0,5 dB, y di si cumple con un máximo de 7,0 dB.

**d)** Propón la electrónica, como en la AC305: switches del armario del edificio B (número de puertos, alimentación por Ethernet o PoE, *Power over Ethernet*, y puertos de fibra), qué hay en la sala de servidores del edificio A (router de salida, cortafuegos o *gateway* y switch de núcleo) y qué AP pones en interior y en exterior.

**e)** Dibuja el frontal del armario del edificio B con los paneles, los switches, los pasahilos, el repartidor óptico y la regleta. Suma las U, elige el tamaño del armario y deja U libres.

**f)** Cuenta los latiguillos de cobre que hacen falta en el armario y en los puestos, e indica su categoría y su longitud orientativa.

**g)** Propón un criterio de etiquetado para las tomas y los puertos del panel, y pon dos ejemplos.

**h)** Dibuja el esquema de la instalación con el horizontal, el FD del edificio B, el enlace de campus y el CD del edificio A.
