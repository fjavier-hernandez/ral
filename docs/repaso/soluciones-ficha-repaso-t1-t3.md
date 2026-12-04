# Soluciones de la ficha de repaso de los temas 1 a 3

Estas son las soluciones de la [ficha de repaso](ficha-t1-t3.md). Las preguntas no son las del examen, pero se parecen en el tipo y en la forma de razonar. Las respuestas son un modelo de cómo hay que contestar: primero se define, luego se explica y al final se pone un ejemplo o se justifica. En los cálculos, escribe siempre la operación y justifica la respuesta con la norma.

Corrige tu cuaderno con ellas sin copiar sin más: compara tu respuesta con la del modelo y fíjate en qué parte te falta, si la definición, la justificación o el ejemplo. En los ejercicios de diseño (13 y 15) se usan las mismas premisas que en la ficha de repaso del Tema 3: dos tomas de datos por puesto, una toma propia para cada punto de acceso (AP, *Access Point*), un 25 % de margen sobre los metros medidos, 90 m como máximo de enlace permanente, 5 m como máximo de latiguillo de usuario y el armario en un local ventilado.

## Tema 1. Arquitectura de red

### Ejercicio 1. Extensión geográfica

Las redes se clasifican por su extensión geográfica, es decir, por la zona que cubren, y eso también indica qué tecnologías y qué equipos predominan en cada una:

- **Red de área personal (PAN, *Personal Area Network*):** cubre el entorno de una persona, apenas unos metros. Une los dispositivos que lleva encima o tiene al lado, normalmente por Bluetooth o por comunicación de campo cercano (NFC, *Near Field Communication*).
- **Red de área local (LAN, *Local Area Network*):** cubre un aula, una vivienda o un edificio, y pertenece a quien la usa. Si el acceso es inalámbrico se habla de red local inalámbrica (WLAN, *Wireless LAN*).
- **Red de área metropolitana (MAN, *Metropolitan Area Network*):** une varias LAN dentro de una ciudad o de un campus grande, normalmente con fibra.
- **Red de área amplia (WAN, *Wide Area Network*):** conecta redes a gran distancia, entre ciudades o países, a través de las redes de los operadores. Internet es la WAN más conocida.

Con esas definiciones, cada caso queda así:

- **a) PAN**, porque los auriculares Bluetooth solo funcionan a pocos metros del teléfono y forman la red personal de quien los lleva.
- **b) LAN**, porque los equipos están en la misma aula, unidos por un switch del propio centro.
- **c) MAN**, porque la red cubre una ciudad entera y une las LAN de varios edificios municipales.
- **d) WAN**, porque Elche y Alicante son ciudades distintas y la conexión pasa por Internet, es decir, por redes de operador.

Otros ejemplos: una LAN es la red del taller de informática del instituto, con sus PC y su switch en el armario; una WAN es la red de un banco que une todas sus sucursales con la sede central.

### Ejercicio 2. Topología en estrella, DTE y DCE

La topología es la forma en que se conectan los equipos de una red. En la **topología en estrella** todos los equipos se conectan con su propio cable a un nodo central, que hoy es un switch, y todo el tráfico pasa por él. Es la topología de casi todas las LAN actuales, incluida el aula.

- **Ventaja:** si se rompe el cable de un equipo, solo se queda sin red ese equipo y el resto sigue funcionando. Además, añadir o quitar un puesto es sencillo, porque basta con un cable nuevo hasta el switch.
- **Desventaja:** si falla el nodo central, se cae toda la red, porque todos dependen de él. También necesita más cable que un bus, ya que cada equipo lleva su propio tendido hasta el centro.

El **equipo terminal de datos (DTE, *Data Terminal Equipment*)** es el equipo donde se originan o terminan los datos, el que usa la persona. El **equipo de terminación del circuito de datos (DCE, *Data Circuit-terminating Equipment*)** es el que termina el circuito y adapta la señal al medio. En el aula, son DTE los **PC** y la **impresora de red**. Son DCE el **módem o router del proveedor**, que termina la línea, y, en el sentido de equipo intermedio que usamos en clase y en la certificación CCNA de Cisco, el **switch** del armario.

### Ejercicio 3. Modelos y encapsulación

**a)** Un modelo de capas divide la comunicación en funciones, de modo que cada capa resuelve una parte y se apoya en la de abajo. El modelo de interconexión de sistemas abiertos (OSI) tiene siete capas y es el modelo de referencia para explicar y estudiar redes. El modelo TCP/IP (protocolo de control de transmisión / protocolo de Internet, *Transmission Control Protocol / Internet Protocol*) tiene cuatro y es el que se usa de verdad en Internet.

| Capa OSI | Qué hace | Capa TCP/IP |
| --- | --- | --- |
| 7. Aplicación | Servicios para el usuario, como la web o el correo | Aplicación |
| 6. Presentación | Formato, cifrado y compresión de los datos | Aplicación |
| 5. Sesión | Abre, mantiene y cierra el diálogo entre equipos | Aplicación |
| 4. Transporte | Entrega de extremo a extremo con puertos | Transporte |
| 3. Red | Direccionamiento IP y elección de la ruta | Internet |
| 2. Enlace de datos | Tramas y direcciones MAC dentro de la red local | Acceso a la red |
| 1. Física | Bits convertidos en señal sobre el medio | Acceso a la red |

La equivalencia se explica porque TCP/IP agrupa en su capa de aplicación las tres capas superiores de OSI, y en su capa de acceso a la red las dos inferiores. Transporte coincide en los dos modelos, y la capa de red de OSI se llama Internet en TCP/IP.

**b)** La encapsulación es el proceso por el que cada capa añade su propia cabecera a los datos que recibe de la capa superior antes de pasarlos a la inferior. El orden de las unidades de datos de protocolo (PDU), de arriba abajo, es **datos de aplicación, segmento, paquete, trama y bits**.

1. El navegador genera la petición web (datos de aplicación, con HTTPS, el protocolo seguro de la web).
2. La capa de transporte añade la cabecera TCP con los puertos de origen y de destino (por ejemplo, el 443). El resultado es el **segmento**.
3. La capa de red añade la cabecera IP con las direcciones IP de origen y de destino. El resultado es el **paquete**.
4. La capa de enlace añade la cabecera Ethernet con las direcciones de control de acceso al medio (MAC, *Media Access Control*) y una cola con la secuencia de comprobación de trama (FCS, *Frame Check Sequence*), que sirve para detectar errores. El resultado es la **trama**.
5. La capa física convierte la trama en **bits** y los envía como señal eléctrica, luminosa o de radio.

En el servidor se hace el camino inverso, la desencapsulación: cada capa lee y quita su cabecera y entrega el resto a la capa de arriba.

### Ejercicio 4. Dominios de colisión y de difusión

Un **dominio de colisión** es la parte de la red en la que, si dos equipos transmiten a la vez, sus señales chocan. Un **dominio de difusión** es el conjunto de equipos que reciben una trama de difusión (*broadcast*) enviada por cualquiera de ellos. Para contarlos hay que saber qué hace cada dispositivo:

- **El concentrador (*hub*)** trabaja en la capa 1 y repite todo lo que recibe por todos sus puertos. No separa ni colisiones ni difusiones, así que todo lo que cuelga de él forma un único dominio de colisión.
- **El switch** trabaja en la capa 2. Cada uno de sus puertos es un dominio de colisión distinto, pero reenvía las difusiones por todos los puertos, así que no separa el dominio de difusión.
- **El router** trabaja en la capa 3 y no reenvía las difusiones de una red a otra. Cada interfaz suya es un dominio de difusión distinto.

Contando sobre el dibujo, cada puerto de S1 en uso es un dominio de colisión:

1. El enlace entre R1 y S1.
2. El enlace de PC1.
3. El enlace de PC2.
4. El enlace de PC3.
5. El enlace de H1, que incluye a PC4, PC5 y PC6, porque el concentrador no separa colisiones.

Hay **5 dominios de colisión** y **1 dominio de difusión**, ya que solo se representa un lado del router y el switch y el concentrador dejan pasar las difusiones. Ojo con el error típico: contar seis dominios de colisión para PC4, PC5 y PC6 por separado. Detrás de un concentrador comparten el mismo dominio.

## Tema 2. Medios de transmisión y capa física

### Ejercicio 5. Categorías del par trenzado

La **categoría** de un cable de par trenzado no apantallado (UTP, *Unshielded Twisted Pair*) indica el rendimiento que garantiza el fabricante según la norma TIA‑568: el ancho de banda en MHz y, con él, la velocidad Ethernet que soporta a una distancia determinada.

| Categoría | Ancho de banda (aprox.) | Velocidad y distancia típicas | Uso habitual |
| --- | --- | --- | --- |
| Cat. 5e | 100 MHz | 1 Gbit/s a 100 m | Instalaciones antiguas o de bajo coste |
| Cat. 6 | 250 MHz | 1 Gbit/s a 100 m (10 Gbit/s solo hasta unos 55 m) | Lo habitual en aulas y oficinas con switches de 1 Gbit/s |
| Cat. 6a | 500 MHz | 10 Gbit/s a 100 m | Obra nueva con previsión de 10 Gbit/s y AP con PoE |
| Cat. 8 | 2000 MHz | 25 o 40 Gbit/s hasta 30 m | Centros de datos, entre armarios cercanos |

En un aula de obra nueva elegiría **Cat. 6a**. Lo habitual en un aula con switches de 1 Gbit/s es Cat. 6, que cumple de sobra. Pero el cableado de obra nueva se instala para muchos años y cambiarlo después supone abrir techos y canaletas, mientras que la electrónica sí se renueva. Con Cat. 6a el canal de 100 m queda preparado para 10 Gbit/s y aguanta mejor la alimentación por Ethernet (PoE, *Power over Ethernet*) de los AP.

La **categoría** y el **blindaje** son cosas distintas. La categoría dice las prestaciones; el blindaje dice si el cable lleva pantalla contra las interferencias. Un **U/UTP** no lleva ninguna pantalla, y un **F/UTP** lleva una lámina metálica que envuelve los cuatro pares. Puede haber un Cat. 6a U/UTP y un Cat. 6a F/UTP: tienen la misma categoría pero distinto blindaje.

### Ejercicio 6. T568B, latiguillo directo y cruzado

Las normas **T568A** y **T568B** fijan en qué pin del conector RJ‑45 (*Registered Jack 45*) va cada hilo, para que todos los instaladores crimpen igual y el cable funcione en cualquier equipo.

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Color T568B | Blanco‑naranja | Naranja | Blanco‑verde | Azul | Blanco‑azul | Verde | Blanco‑marrón | Marrón |

Respecto a la T568A se intercambian el **par naranja** y el **par verde**, es decir, los pines 1‑2 con los 3‑6. Los pares azul y marrón quedan en el mismo sitio en las dos normas. Si en el crimpado se cambia el orden, el latiguillo puede dar continuidad y aun así fallar, porque se rompe el trenzado de los pares que transmiten y reciben.

Un **latiguillo directo** lleva la misma norma en los dos extremos, por ejemplo T568B y T568B, y une equipos de distinto tipo, como un PC y un switch. Un **latiguillo cruzado** lleva T568A en un extremo y T568B en el otro, y se usaba para unir equipos del mismo tipo, como dos PC o dos switches. **Entre un PC y un switch se usa el directo.** Hoy casi todos los equipos tienen Auto‑MDI/X y detectan solos el tipo de cable, pero en el taller y en el examen se sigue aplicando la norma.

### Ejercicio 7. Ancho de banda y rendimiento

El **ancho de banda** es la capacidad nominal del enlace, la cantidad máxima de datos que puede transmitir por segundo según su tecnología. El **rendimiento** (*throughput*) es la cantidad de datos útiles que se transfieren de verdad en un momento concreto.

En el ejemplo, **1 Gbit/s es el ancho de banda** y **850 Mbit/s es el rendimiento**, que supone 850 / 1000 = 85 % de la capacidad. No coinciden porque parte de cada trama son cabeceras y control de los protocolos (Ethernet, IP y TCP) que no son datos del usuario, porque hay confirmaciones y retransmisiones, y porque los propios equipos ponen límites: la tarjeta de red, el disco o el procesador del servidor.

Por ejemplo, al copiar un archivo grande desde el servidor del aula con un switch de 1 Gbit/s, el explorador marca unos 100 MB/s y no 125 MB/s. Eso no es una avería: es la diferencia normal entre ancho de banda y rendimiento.

### Ejercicio 8. Fibra multimodo y monomodo

La fibra óptica transmite la información con luz por un núcleo de vidrio. Hay dos tipos, según cómo viaja esa luz:

- **Multimodo (MM, *Multi‑Mode*):** núcleo de **50 o 62,5 µm**. La luz viaja por varios caminos a la vez, así que la señal se ensancha y el alcance es menor, de unos **300 m (OM3)** o **400 m (OM4)** a 10 Gbit/s. Se usa en el vertical del edificio.
- **Monomodo (SM, *Single‑Mode*):** núcleo de unos **9 µm**. La luz va por un solo camino, así que llega a **kilómetros**. Su clase habitual es **OS2** y se usa en el campus entre edificios y en las redes de los operadores.

En un armario actual el conector habitual es el **LC** (*Lucent Connector*), porque es pequeño y dúplex. En instalaciones antiguas aparecen el **SC** (*Subscriber Connector*), cuadrado, y el **ST** (*Straight Tip*), de bayoneta. Al manipular la fibra hay que respetar el **radio mínimo de curvatura**, porque si se dobla demasiado se pierde luz o se rompe, y **no mirar nunca el extremo** de una fibra activa, porque la luz del láser es invisible y daña el ojo. También hay que limpiar los conectores, ponerles el tapón y recoger los restos de vidrio en un recipiente.

La **atenuación** es la pérdida de potencia de la señal a medida que recorre el medio. Se reduce con un medio de mejor clase, con tramos más cortos y con menos empalmes y conectores. La **interferencia electromagnética (EMI, *Electromagnetic Interference*)** es el ruido que inducen en el cable los motores, los fluorescentes o las líneas eléctricas cercanas. En el cobre se reduce con el trenzado de los pares, con cable apantallado y separando el cableado de datos del eléctrico. La fibra no sufre EMI, porque transporta luz y no corriente.

## Tema 3. Cableado estructurado

### Ejercicio 9. Qué es el cableado estructurado

El cableado estructurado es el sistema de telecomunicaciones de un edificio, diseñado según normas como la TIA‑568, la TIA‑569 o la ISO/IEC 11801. Por esa misma infraestructura viajan la voz, los datos y otros servicios. No es un cable concreto, sino un conjunto ordenado de elementos que se instala una vez y dura muchos años:

- **Toma de telecomunicaciones (TO):** el punto del puesto donde termina el cableado y se enchufa el equipo.
- **Tendido horizontal:** el cable fijo que va por canaleta o falso techo desde cada TO hasta el armario de la planta.
- **Panel de parcheo:** donde termina el horizontal en el armario; cada puerto corresponde a una TO y lleva su misma etiqueta.
- **Armario de comunicaciones (*rack*):** el armario normalizado donde se montan los paneles y la electrónica.
- **Tendido troncal (*backbone*):** une los armarios de las plantas y de los edificios, a menudo con fibra.

El diseño se apoya en tres ideas:

- **Flexibilidad:** si un alumno cambia de mesa, basta con mover un latiguillo en el panel del armario para que su puesto quede conectado al puerto que toca, sin tirar cable nuevo por el aula.
- **Evolución:** cuando el centro compra un switch más rápido, se cambia la electrónica del rack y el cableado pasivo (TO, horizontal y panel) se queda como está.
- **Centralización:** todas las líneas del aula acaban en el mismo armario, así que las averías y los cambios se hacen en un único punto.

El latiguillo que une un PC con un switch de mesa no es cableado estructurado porque es solo un tramo suelto: no hay TO, ni enlace permanente, ni panel, ni etiqueta, ni documentación. No se puede certificar y, cuando se mueva el puesto, habrá que tirarlo y poner otro. En el sistema, un latiguillo solo es el tramo corto que une el equipo con la TO o el panel con el switch.

### Ejercicio 10. Ocupación del armario

El rack es el armario normalizado donde se montan el panel, la electrónica y los accesorios. Para saber qué armario hace falta se suman las U de todo lo que va dentro.

**a)** 2 paneles + 1 switch + 2 pasahilos + 1 distribuidor óptico (ODF) = 2 + 1 + 2 + 1 = **6 U**.

**b)** Elegiría un armario de **12 U**, en el rango de 12 a 25 U. Uno de menos de 12 U, por ejemplo de 6 o de 9 U, quedaría lleno o casi lleno desde el primer día, y en cuanto hiciera falta otro switch o un panel más habría que cambiar el armario entero, que es justo lo que el cableado estructurado intenta evitar. Con 12 U quedan 12 − 6 = **6 U libres** para crecer: un segundo switch, un sistema de alimentación ininterrumpida (SAI) de rack o la ventilación, sin ir justos. Un armario de suelo de más de 24 U sería excesivo para una planta con 48 puertos.

**c)** El **estándar de 19 pulgadas** fija la anchura de los bastidores del armario, unos 48 cm, de modo que cualquier equipo *rackeable* encaja en cualquier armario, sea del fabricante que sea. La altura se mide en **unidades U**, de unos 4,45 cm cada una. El equipo se fija con **tuercas enjauladas y tornillos** a los bastidores delanteros; no se apoya sobre otro equipo, porque se desplazaría en cuanto se tensara un latiguillo.

### Ejercicio 11. El canal de cobre de 100 m

Según la norma, el canal de cobre mide como máximo 100 m. De ellos, 90 m son de enlace permanente, el cable fijo que va de la TO al panel, y unos 10 m son de latiguillos, con 5 m como máximo en cada extremo. Para que un enlace cumpla hay que comprobar las tres condiciones, no solo el total.

- **A:** 4 + 86 + 3 = 93 m. El permanente mide 86 m, por debajo de 90, y los dos latiguillos miden menos de 5 m, así que **cumple**.
- **B:** 3 + 91 + 2 = 96 m. El total está por debajo de 100 m, pero el permanente mide 91 m y supera los 90 m. Por tanto **no cumple**, y habría que acercar el armario o acortar el recorrido del horizontal.
- **C:** 8 + 82 + 2 = 92 m. El permanente es corto, pero el latiguillo del puesto mide 8 m y supera los 5 m. Por tanto **no cumple**, y la solución es acercar la TO a la mesa en lugar de alargar el latiguillo.

Ojo: «cumple porque suma menos de 100 m» no es una justificación válida. Los enlaces B y C suman menos de 100 m y aun así no se pueden certificar.

### Ejercicio 12. Pérdidas de un troncal de fibra

La pérdida total de un enlace de fibra es la suma de lo que pierde la propia fibra según su longitud, lo que pierde cada fusión y lo que pierde cada conector.

**a)**

| Concepto | Cálculo | Pérdida |
| --- | --- | --- |
| Fibra | 10 × 0,35 | 3,5 dB |
| Fusiones | 4 × 0,1 | 0,4 dB |
| Conectores | 4 × 0,5 | 2,0 dB |
| **Total** | 3,5 + 0,4 + 2,0 | **5,9 dB** |

**b)** Como 5,9 dB ≤ 7,0 dB, el enlace **cumple**, con un margen de 7,0 − 5,9 = **1,1 dB**. Fíjate en que los cuatro conectores pierden 2,0 dB, más de la mitad de lo que pierden los 10 km de fibra, por eso nunca hay que olvidarlos en el cálculo.

**c)** Si dos fusiones salen a 1 dB, las fusiones suman 2 × 1 + 2 × 0,1 = 2,2 dB. El total queda en 3,5 + 2,2 + 2,0 = **7,7 dB**, que supera los 7,0 dB, así que el enlace **no cumple** y se sale del presupuesto en 0,7 dB. El técnico tiene que repetir esas dos fusiones: cortar de nuevo con el cleaver, limpiar y volver a fundir, y después medir otra vez hasta que cada una quede en torno a 0,1 dB. No vale darlas por buenas solo porque la fusionadora haya terminado el ciclo.

### Ejercicio 13. Tomas de la planta y local del armario

**a)** Hay 16 + 1 + 2 = 19 puestos, que con 2 tomas cada uno dan 38 tomas. A eso se suma una toma por cada AP, 2 más, y en total son **40 tomas**. Con paneles de 24 puertos, 40 / 24 = 1,67, así que hacen falta **2 paneles** (48 puertos), y quedan 48 − 40 = **8 puertos de reserva** para crecer.

**b)** A la distancia medida se le añade un 25 % por los recorridos reales del cable (subidas, bajadas, curvas y la coca que se deja en cada extremo). El armario tiene que cumplir a la vez dos condiciones: que el enlace permanente no pase de 90 m y que el local esté ventilado.

- **Local P:** 74 × 1,25 = 92,5 m, que supera los 90 m del enlace permanente. Además no tiene ventilación, y la electrónica del armario se calentaría. Se descarta por las dos razones.
- **Local Q:** 52 × 1,25 = 65 m, que queda por debajo de 90 m con 25 m de margen, y tiene rejilla de ventilación. **Se elige Q.**

Que Q esté en el centro de la planta no es casualidad: desde el centro los recorridos hasta las tomas más alejadas quedan más cortos y equilibrados que desde un extremo.

**c)** El cobre se usa mientras alcanza y la fibra donde el cobre se queda corto por la distancia. En el **horizontal** de esta planta usaría cobre **U/UTP Cat. 6a**, porque ningún enlace permanente pasa de 90 m y, como se vio en el ejercicio 5, en obra nueva deja preparado el canal para 10 Gbit/s y para el PoE de los AP. Para el **enlace de campus de 800 m** usaría **fibra monomodo OS2**: el cobre no pasa de 100 m y la multimodo se queda en unos 300 m con OM3 o 400 m con OM4 a 10 Gbit/s, mientras que la monomodo llega a kilómetros.

### Ejercicio 14. Dispositivos y su capa

| Equipo | Capa OSI | Idea clave |
| --- | --- | --- |
| Repetidor | 1 | Regenera la señal para alargar el tramo; no divide el dominio de colisión |
| Concentrador (*hub*) | 1 | Replica lo que recibe por todos los puertos; un solo dominio de colisión |
| Switch | 2 | Reenvía las tramas por la MAC de destino; un dominio de colisión por puerto |
| Router | 3 | Une redes distintas según la IP de destino; separa los dominios de difusión |
| AP | 1 y 2 | Extiende la LAN por Wi‑Fi: emite la señal de radio y une los clientes con el switch |

El switch decide por dónde reenviar cada trama con la tabla MAC (o tabla CAM, *Content Addressable Memory*), que al encenderlo está vacía y se va llenando sola a medida que pasan tramas:

1. Llega una trama del PC1 por el puerto 3. El switch mira la **MAC de origen** y anota en la tabla que esa MAC está en el puerto 3. Así aprende.
2. Busca la MAC de destino, la del PC2. Como todavía no la tiene en la tabla, no sabe por qué puerto está, así que **inunda** la trama por todos los puertos menos el 3, por donde entró.
3. El PC2 recibe la trama y responde. Cuando su respuesta entra en el switch, este anota su MAC y su puerto.
4. A partir de ahí, las tramas entre el PC1 y el PC2 salen solo por el puerto de cada uno, sin molestar al resto.

Las difusiones son distintas. Una trama dirigida a `FF:FF:FF:FF:FF:FF` es para todos, así que el switch la envía siempre por todos sus puertos. Por eso todos los equipos conectados al mismo switch forman un único **dominio de difusión**, y para separarlo hace falta un router o configurar redes de área local virtuales (VLAN, *Virtual LAN*).

### Ejercicio 15. Diseño de cableado estructurado en dos edificios

<figure markdown="span">
  ![Edificio B con 73 tomas y armario FD-B unido por fibra monomodo de 220 metros al distribuidor de campus del edificio A, con cortafuegos y router](../img/t3-ex15-campus-dos-edificios.svg){ width="820" }
  <figcaption>Esquema de la instalación del ejercicio 15: horizontal en cobre en el edificio B y enlace de campus en fibra OS2 hasta la sala de servidores del edificio A.</figcaption>
</figure>

**a)** Hay 20 + 1 + 10 + 4 = 35 puestos, que con 2 tomas cada uno dan 70 tomas. A eso se suma una toma por cada AP, 3 más (taller, laboratorio y patio), y en total son **73 tomas**. Con paneles de 24 puertos, 73 / 24 = 3,04. Con 3 paneles (72 puertos) no entran todas las tomas por una, así que hacen falta **4 paneles** (96 puertos), y quedan 96 − 73 = **23 puertos de reserva** para crecer.

**b)** A los metros medidos se les añade el 25 % por los recorridos reales del cable, y el local tiene que cumplir a la vez los 90 m del enlace permanente y la ventilación.

- **Local R1:** 80 × 1,25 = 100 m, que supera los 90 m. Además no tiene ventilación. Se descarta por las dos razones.
- **Local R2:** 60 × 1,25 = 75 m, que queda por debajo de 90 m con 15 m de margen, y tiene rejilla de ventilación. **El armario va en R2.**

R2 será el distribuidor de planta del edificio B (FD, *Floor Distributor*). Desde allí, el horizontal sale por bandeja en el falso techo del pasillo y baja por canaleta a cada local, con las TO junto a las mesas para que ningún latiguillo de puesto pase de 5 m, y los AP en el techo del taller y del laboratorio y en la fachada del patio.

**c)** El cobre se usa mientras alcanza y la fibra donde el cobre se queda corto. En el **horizontal** del edificio B, cobre **U/UTP Cat. 6a**, porque los enlaces no pasan de 90 m y porque Cat. 6a soporta 10 Gbit/s en los 100 m del canal y el PoE de los tres AP. Si en el taller hubiera máquinas que generan muchas interferencias, habría que estudiar un cable apantallado F/UTP, pero el enunciado no lo plantea. El **enlace de campus** entre el edificio B y el A va en **fibra monomodo OS2**, que es la clase del subsistema de campus: une edificios, admite kilómetros y deja margen para subir de velocidad sin cambiar el cable.

| Concepto | Cálculo | Pérdida |
| --- | --- | --- |
| Fibra | 0,22 × 0,35 | 0,077 dB |
| Fusiones | 2 × 0,1 | 0,2 dB |
| Conectores | 2 × 0,5 | 1,0 dB |
| **Total** | 0,077 + 0,2 + 1,0 | **1,28 dB** (aprox.) |

Como 1,28 dB ≤ 7,0 dB, el enlace **cumple**, con un margen de 7,0 − 1,28 = **5,72 dB**. Fíjate en que los 220 m de fibra solo pierden 0,08 dB, mientras que los dos conectores pierden 1,0 dB: en un enlace corto pesan mucho más los conectores que la fibra.

**d)** La electrónica se elige según las tomas que hay que servir y los enlaces que hay que hacer:

- **Switches del armario del edificio B:** dos switches de **48 puertos**, que dan 96 puertos para 73 tomas y dejan reserva. Uno de ellos, el SW1, con **PoE+**, para alimentar los tres AP por el mismo cable de datos sin poner enchufes en el techo ni en la fachada. Los dos llevan puertos para módulos ópticos (SFP+, *Small Form-factor Pluggable*): uno para unirse entre sí y otro para el enlace de subida (*uplink*) hacia el edificio A con un módulo monomodo de 10 Gbit/s.
- **Sala de servidores del edificio A:** es el distribuidor de campus y de edificio (CD y BD, *Campus Distributor* y *Building Distributor*). Allí va un **switch de núcleo** con puertos SFP+, donde termina la fibra de los edificios; un **cortafuegos** que hace de *gateway* y filtra el tráfico entre la red del centro e Internet; y el **router** de salida al proveedor.
- **Puntos de acceso:** en el taller y en el laboratorio, AP **de interior** en el techo. En el patio, un AP **de exterior**, preparado para la lluvia y el polvo, fijado en la fachada. Todos en modo infraestructura, con seguridad **WPA2 o WPA3** y en canales distintos para que no se interfieran.

**e)** Se suman las U de todo lo que va en el armario:

4 paneles + 2 switches + 3 pasahilos + 1 distribuidor óptico (ODF) + 1 regleta de alimentación = 4 + 2 + 3 + 1 + 1 = **11 U**

Elegiría un armario de **24 U**. Uno de 12 o de 15 U quedaría casi lleno desde el primer día, y la reserva de 23 puertos no serviría de nada si luego no cabe el switch que les tiene que dar servicio. Con 24 U quedan 24 − 11 = **13 U libres** para otro switch, un SAI de rack o una ampliación. Cada switch va entre dos paneles para que los latiguillos sean cortos y no crucen el armario.

<figure markdown="span">
  ![Frontal del armario de 24 U con ODF, cuatro paneles, dos switches, tres pasahilos, regleta y 13 U libres](../img/t3-ex15-rack-fd-b.svg){ width="820" }
  <figcaption>Frontal del armario FD-B. Cada switch queda entre dos paneles para usar latiguillos cortos.</figcaption>
</figure>

**f)** Hacen falta latiguillos en los dos extremos de cada toma en uso, todos de la **misma categoría** que el horizontal, Cat. 6a, porque si uno es de categoría inferior el canal entero baja de prestaciones y no se puede certificar:

- **En el armario:** 73 latiguillos de unos 0,5 m, uno por toma, entre el panel y el switch.
- **En los puestos:** 70 latiguillos de 2 a 3 m para los equipos, nunca de más de 5 m, y 3 de 1 a 2 m para los AP.

En total son 73 + 73 = **146 latiguillos de cobre**. Además hace falta un latiguillo de fibra LC dúplex OS2 en cada edificio, del ODF al módulo SFP+ del switch.

**g)** El etiquetado sigue el código **edificio, planta, local y toma**, por ejemplo `B-0-01-T07` (edificio B, planta 0, local 01, toma 07). El mismo código va en la TO y en el puerto del panel, de modo que una avería o un cambio de puesto se resuelve mirando la documentación, sin tener que rastrear cables por el techo. Los locales se codifican así: 01 el taller, 02 el laboratorio, 03 la sala de profesorado y 04 el patio. La toma del AP de cada local es la última de su numeración.

| Panel y puertos | Tomas | Local |
| --- | --- | --- |
| P1, puertos 1 a 24 | `B-0-01-T01` a `B-0-01-T24` | Taller |
| P2, puertos 1 a 19 | `B-0-01-T25` a `B-0-01-T43` (la T43 es el AP) | Taller |
| P2, puertos 20 a 24 | `B-0-02-T01` a `B-0-02-T05` | Laboratorio |
| P3, puertos 1 a 16 | `B-0-02-T06` a `B-0-02-T21` (la T21 es el AP) | Laboratorio |
| P3, puertos 17 a 24 | `B-0-03-T01` a `B-0-03-T08` | Sala de profesorado |
| P4, puerto 1 | `B-0-04-T01` (AP exterior) | Patio |
| P4, puertos 2 a 24 | Reserva | |

Dos ejemplos: la toma `B-0-01-T07` del taller llega al puerto 7 del panel P1, y la toma `B-0-02-T21`, la del AP del laboratorio, llega al puerto 16 del panel P3. Comprueba que la tabla suma 73 tomas: 43 del taller, 21 del laboratorio, 8 de la sala de profesorado y 1 del patio.

**h)** El esquema es el primer diagrama de este ejercicio. En él tienen que verse las tomas y los AP del edificio B, el horizontal en cobre hasta el FD del local R2, el enlace de campus en fibra OS2 de 220 m con los dos ODF y la sala de servidores del edificio A, con el switch de núcleo, el cortafuegos y el router hacia Internet.
