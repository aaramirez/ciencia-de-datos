---
titulo: "Hacer buenas preguntas y el ciclo de un análisis"
curso: "Ciencia de datos"
posicion: "Capítulo 01 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/01-buenas-preguntas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Hacer buenas preguntas y el ciclo de un análisis

*Un análisis no empieza abriendo un archivo, sino preguntando qué decisión depende de la respuesta. Este capítulo convierte un pedido vago en una pregunta medible, presenta los cinco tipos de pregunta y el ciclo completo de un análisis, y crea la cadena de tiendas que acompaña todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/01-buenas-preguntas.html.

## Del pedido a la pregunta: qué decisión depende de la respuesta

Es lunes en la oficina central de Almacenes Ejemplo, una cadena de doce supermercados de barrio. Mariana Solís empezó la semana pasada como analista de datos. Lorena Quintero, la gerente comercial, se acerca a su escritorio con el celular en la mano: «Las ventas del Sur están mal. ¿Qué hacemos?».

Mariana tiene acceso a los archivos de las cajas, a los clientes del programa de puntos y a las reseñas. Lo primero que se le ocurre es abrir todo y empezar a graficar. Es el error más común del oficio: buscar en los datos sin saber qué se busca. Con 22 meses de tickets se pueden hacer cientos de gráficos, y casi todos mostrarán algo «interesante» que no sirve para nada.

> **Imagínalo así.** Llegas al médico y le dices «me siento mal». Un buen médico no te manda a hacer todos los exámenes del laboratorio: te pregunta desde cuándo, dónde te duele, qué cambió. Cada pregunta descarta caminos. Recién cuando sabe qué quiere averiguar, pide el examen que lo responde. Un pedido como «las ventas están mal» es el «me siento mal» de una empresa.

Mariana hace la pregunta que ordena todo lo demás: «¿Qué vas a decidir con la respuesta?». Lorena lo piensa. Si el Sur cae por algo propio de la región, quiere saber qué es para actuar allí: una promoción, un cambio de personal, una inversión. Si cae igual que toda la cadena, el problema es otro y la conversación es con el directorio. Esa es la **decisión** que depende del análisis, y define cuánta precisión hace falta, cuánto tiempo vale la pena invertir y qué comparación importa.

Con la decisión clara, el pedido se convierte en una **pregunta medible** (*measurable question*): una que dice qué se cuenta, de quién, en qué período y contra qué se compara. Le faltan cuatro piezas al «las ventas están mal»:

1. **La métrica**: ¿ventas en dinero, cantidad de tickets, ticket promedio?
2. **El ámbito**: ¿toda la región Sur, una tienda, un tipo de producto?
3. **El período**: ¿el último mes, el último trimestre, el año?
4. **La comparación**: ¿contra el mes anterior, contra el mismo período del año pasado, contra las otras regiones?

Después de diez minutos de conversación, la pregunta queda así: «¿Cuánto cambiaron las ventas de la región Sur de agosto a octubre de 2026 frente al mismo período de 2025, y cuánto cambiaron las otras regiones?». Ahora Mariana sabe qué columnas necesita, qué filas filtra y qué número tiene que entregar. Y sabe cuándo terminó.

*Diagrama: **Del pedido vago a la pregunta medible.** Se lee de izquierda a derecha. A la izquierda está el pedido de Lorena, tal como llega. La primera caja rosa es la pregunta que destraba todo: qué decisión depende de la respuesta. Las cuatro cajas siguientes son las piezas que convierten el pedido en pregunta (métrica, ámbito, período, comparación), cada una con la opción elegida para Almacenes Ejemplo. A la derecha, la pregunta final y, debajo, los datos que hacen falta para responderla.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/01-buenas-preguntas.html#01-diagrama-1))

> **Laboratorio interactivo: Convierte un pedido en una pregunta medible**
>
> Elige la métrica, el período y la comparación para el pedido de Lorena. La pregunta se arma sola, las barras muestran las cifras reales de la cadena y la lectura te avisa cuándo la comparación engaña. Prueba «ventas» contra «el período anterior» y después contra «el mismo período de 2025».
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/01-buenas-preguntas.html#01-lab-1

Una buena pregunta, además, se puede responder con un «no sé» honesto. Si los datos no alcanzan, es mejor descubrirlo ahora que después de dos semanas de trabajo.

## Preguntas descriptivas, exploratorias, inferenciales, predictivas y causales

No todas las preguntas piden lo mismo. En 2015, los estadísticos Jeffrey Leek y Roger Peng propusieron, en un artículo breve de la revista *Science*, clasificarlas en seis tipos según lo que se quiere saber. Aquí se usan cinco, porque el sexto (la pregunta «mecanicista», que pide el mecanismo exacto de una causa) casi nunca aparece en un negocio.

> **Imagínalo así.** Piensa en el pronóstico del clima. «¿Cuánto llovió ayer?» se responde mirando el pluviómetro. «¿En qué meses llueve más?» se responde revisando años de registros. «Si llovió más en esta ciudad que en la vecina, ¿es casualidad?» pide comparar con cuidado. «¿Lloverá mañana?» pide un modelo. «¿La deforestación hizo que llueva menos?» pide probar una causa, y es la más difícil de todas. Las cinco hablan de lluvia, pero piden herramientas muy distintas.

| Tipo | Qué pregunta | Ejemplo en Almacenes Ejemplo | Con qué se responde |
|---|---|---|---|
| **Descriptiva** (*descriptive*) | Qué pasó, en números | ¿Cuánto vendió cada región en octubre? | Sumas, conteos, promedios |
| **Exploratoria** (*exploratory*) | Qué patrones hay que no buscábamos | ¿Qué productos se compran juntos? | Gráficos, agrupaciones, minería de datos |
| **Inferencial** (*inferential*) | Si lo que veo en estos datos vale más allá de ellos | ¿La diferencia de ticket entre el Norte y el Sur puede ser azar? | Pruebas estadísticas, intervalos de confianza |
| **Predictiva** (*predictive*) | Qué va a pasar, caso por caso | ¿Cuánto venderá T07 en diciembre? ¿Qué socio dejará de venir? | Modelos de pronóstico y de aprendizaje automático |
| **Causal** (*causal*) | Qué pasa si cambio algo | Si bajamos el precio de la leche, ¿vendrá más gente? | Experimentos, o métodos causales con supuestos fuertes |

Los tipos forman una escalera: cada escalón pide más que el anterior, y casi siempre hay que subir los primeros para llegar a los últimos. El pedido de Lorena empieza siendo descriptivo (cuánto cayó), se vuelve exploratorio (dónde y en qué se concentra la caída) y termina rozando lo causal (por qué cayó). El curso recorre los primeros dos escalones a fondo; la inferencia está en el curso de [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html) y la predicción, en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html).

*Diagrama: **Los cinco tipos de pregunta, como una escalera.** Se sube de abajo a la izquierda (descriptiva) hacia arriba a la derecha (causal). En cada escalón, la pregunta de ejemplo de la cadena y la herramienta que la responde. La franja de abajo indica cuánto hay que suponer para responder: casi nada en lo descriptivo, mucho en lo causal. El pedido de Lorena, marcado con su nombre, pasa por los dos primeros escalones y se acerca al quinto.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/01-buenas-preguntas.html#01-diagrama-2))

Confundir el tipo de pregunta es la fuente de los peores errores. El más famoso es responder una pregunta causal con un análisis descriptivo: «las tiendas que hicieron la promoción vendieron más, así que la promoción funciona». Quizá la promoción se hizo justo en las tiendas que ya venían creciendo.

> **Laboratorio interactivo: Clasifica diez preguntas y descubre cuáles no se pueden responder**
>
> Para cada pregunta, elige su tipo y si los datos de la cadena (ventas, clientes, reseñas) alcanzan para responderla. Pulsa «Revisar» y lee por qué. Fíjate en las que no se pueden responder: ¿qué dato faltaría?
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/01-buenas-preguntas.html#01-lab-2

## El ciclo de un análisis: preguntar, obtener, limpiar, explorar, modelar, comunicar

Con la pregunta escrita, Mariana sigue un recorrido que casi todos los análisis comparten. Tiene seis pasos y se dibuja como un ciclo, porque el último casi siempre termina en una pregunta nueva.

> **Imagínalo así.** Cocinar una receta para invitados sigue el mismo orden. Decides qué vas a servir y para quién (preguntar). Compras los ingredientes (obtener). Los lavas, los pelas y botas lo que está malo (limpiar). Pruebas, hueles y ajustas la sazón (explorar). Cocinas con una técnica (modelar). Y sirves el plato de forma que den ganas de comerlo (comunicar). Si los invitados piden otro plato, vuelves a empezar.

1. **Preguntar** (*ask*). Convertir el pedido en una pregunta medible, como en la primera sección. Es el paso más corto y el que más se salta.
2. **Obtener** (*get*, *acquire*). Conseguir los datos: archivos de las cajas, una base de datos, una API, una encuesta. Saber qué representa cada columna y quién la llena.
3. **Limpiar** (*clean*, *wrangle*). Dejar los datos en forma: tipos correctos, sin duplicados, con los faltantes tratados y las tablas unidas. Suele llevarse más de la mitad del tiempo.
4. **Explorar** (*explore*). Mirar distribuciones, comparar grupos, graficar. Aquí aparecen las sorpresas, y muchas veces la pregunta se ajusta.
5. **Modelar** (*model*). Aplicar una técnica que resume o descubre algo que a simple vista no se ve: reglas de asociación, segmentos de clientes, análisis de texto, un modelo estadístico.
6. **Comunicar** (*communicate*). Convertir el hallazgo en algo que la persona que decide entiende y usa: un gráfico, un informe, un tablero.

No es un invento de este curso. La industria lo formalizó en 1999 con **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*, proceso estándar intersectorial para la minería de datos), un método de seis fases que empieza por «entender el negocio» y termina en «desplegar». Hadley Wickham, autor de muchas herramientas de análisis en R, lo resume en su libro *R for Data Science* como importar, ordenar, transformar, visualizar, modelar y comunicar. Los nombres cambian; la idea de que la pregunta va primero y la comunicación al final, no.

*Diagrama: **El ciclo del análisis en Almacenes Ejemplo.** Es la figura guía del curso. Los seis pasos van en el sentido de las agujas del reloj, cada uno con su color: preguntar (rosa), obtener (ámbar), limpiar (verde), explorar (azul), modelar (morado) y comunicar (verde azulado). Junto a cada paso, los capítulos que lo tratan y algunas herramientas. En el centro, la pregunta de Lorena, que el capítulo 10 responde recorriendo el ciclo completo. La flecha punteada que vuelve de comunicar a preguntar recuerda que una respuesta suele abrir otra pregunta.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/01-buenas-preguntas.html#01-diagrama-3))

Cada paso tiene su tecnología. En este curso todo se hace con **Python** y sus bibliotecas: **pandas** y **Polars** para leer, limpiar y transformar tablas; **DuckDB** para consultar con SQL sin instalar un servidor; Matplotlib, seaborn y Plotly para graficar; mlxtend y scikit-learn para minar datos y texto; Jupyter y Quarto para los informes. Los laboratorios ejecutan Python dentro de la página con **Pyodide**, una versión de Python que corre en el navegador. Las herramientas del mercado para tableros, como Power BI, Looker Studio o Metabase, aparecen en el capítulo 09 como ejemplos públicos.

> **En la práctica.** **El cuaderno de Mariana.** Antes de abrir un solo archivo, Mariana escribió una página con cuatro líneas: la decisión de Lorena, la pregunta medible, la definición de cada métrica y la fecha de entrega. Le mandó la página a Lorena para que la confirmara. Esa página es el primer artefacto del análisis, y la que va a releer cada vez que un gráfico interesante la tiente a desviarse.

## Métricas: definir bien lo que se cuenta

«Ventas» parece una palabra clara hasta que tres personas la calculan. ¿Con impuestos o sin ellos? ¿Se restan las devoluciones? ¿Cuenta la fecha en que se cobró o la del ticket? ¿Se incluyen los tickets anulados? Una **métrica** (*metric*) es una cifra con una definición escrita: qué se suma o se cuenta, sobre qué filas, en qué unidad y en qué período.

> **Imagínalo así.** Dos amigos dicen que corrieron «diez». Uno habla de kilómetros y el otro de minutos. Ninguno miente, pero comparar sus números no tiene sentido. Con las métricas de una empresa pasa lo mismo, solo que las unidades no siempre están a la vista.

Para Almacenes Ejemplo, Mariana y Lorena dejan escritas cuatro métricas:

- **Ventas**: suma de cantidad por precio unitario de cada línea de los tickets, en US$, sin impuestos. En los datos de la cadena no hay devoluciones.
- **Tickets**: número de compras distintas (cada ticket de caja cuenta una vez, aunque tenga diez productos).
- **Ticket promedio**: ventas divididas por tickets. Es un **cociente** (*ratio*): tiene numerador y denominador, y cualquiera de los dos puede mover el resultado.
- **Variación interanual** (*year over year*, YoY): cuánto cambió una métrica frente al mismo período del año anterior, en porcentaje.

La última no es un capricho. Las ventas de un supermercado suben en diciembre y bajan en febrero todos los años: eso se llama **estacionalidad** (*seasonality*). Si comparas octubre con septiembre, mezclas el cambio real con el ritmo normal del calendario. Si comparas octubre con el octubre anterior, el calendario se cancela. En los datos de la cadena, el Sur vendió US$ 22.867,27 en septiembre de 2026 y US$ 24.688,91 en octubre: contra el mes anterior parece que mejora un 8 %. Contra octubre de 2025 (US$ 32.276,35) cayó un 23,5 %.

Hay otras trampas frecuentes al definir una métrica:

- **Totales que miden tamaño.** El Norte vende el doble que el Sur, pero tiene dos tiendas grandes y el Sur una. Para comparar regiones distintas hacen falta métricas relativas: ventas por metro cuadrado, ticket promedio o la variación de cada región contra sí misma.
- **Promedios que esconden.** Un ticket promedio estable puede esconder que vienen menos clientes que compran más. Una métrica casi nunca va sola.
- **Métricas que se vuelven metas.** Si a los cajeros se les premia por «tickets por hora», aparecerán tickets partidos en dos. Cuando una medida se convierte en objetivo, deja de medir bien.

> **Un caso real.** **Un error de unidades de 125 millones de dólares.** En septiembre de 1999, la sonda Mars Climate Orbiter de la NASA se perdió al llegar a Marte. La investigación encontró que un programa de un contratista entregaba la fuerza de los impulsores en libras-fuerza por segundo, mientras el software de navegación esperaba newtons por segundo. Durante meses, cada corrección de rumbo se calculó con un número 4,45 veces menor de lo debido, y la sonda bajó demasiado. Nadie había sumado mal: dos equipos usaban la misma cifra con definiciones distintas. Es la misma razón por la que una métrica de negocio necesita su definición escrita.

## Correlación no es causa: el límite de cada tipo de pregunta

Mariana encuentra un dato curioso: las tiendas con más reseñas en internet son las que más venden. Hernán Ibáñez, el gerente regional del Sur, se entusiasma: «Entonces pidamos a los clientes que escriban reseñas y venderemos más». Mariana lo frena.

> **Imagínalo así.** En las ciudades costeras, los meses en que se venden más helados son también los meses con más ahogados. Nadie cree que el helado ahogue a la gente: hay una tercera cosa, el calor del verano, que hace que la gente compre helados y también que vaya a nadar. Si prohibieras los helados, los ahogados no bajarían.

Dos variables tienen **correlación** (*correlation*) cuando tienden a moverse juntas. Eso no dice que una cause la otra. Puede haber una **variable de confusión** (*confounder*), una tercera que mueve a las dos, como el calor. En la cadena, la variable escondida es el tamaño: una tienda grande recibe más clientes, y más clientes significa más ventas y también más reseñas. Las reseñas no hacen vender; las dos cosas crecen con la tienda.

Hay otras explicaciones posibles para una correlación: la causa puede ir al revés (vender más produce más reseñas, no al revés), puede ser casualidad (con suficientes variables, siempre aparecen pares que se mueven juntos) o los datos pueden estar filtrados (solo vemos las tiendas que siguen abiertas).

*Diagrama: **Una correlación con una causa escondida.** Arriba, lo que ve Hernán: una flecha punteada de «reseñas» a «ventas», con un signo de pregunta. Abajo, lo que pasa de verdad: el tamaño de la tienda (en azul) empuja a las dos variables, y las flechas sólidas salen de él. A la derecha, las otras tres explicaciones de una correlación: causa al revés, casualidad y datos filtrados.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/01-buenas-preguntas.html#01-diagrama-4))

Por eso cada tipo de pregunta tiene un límite. Una pregunta descriptiva o exploratoria puede mostrar que dos cosas van juntas; no puede decir que una causa la otra. Para afirmar una causa hace falta un **experimento** (*experiment*): cambiar una cosa en un grupo elegido al azar y compararlo con otro donde no se cambió, como en un ensayo clínico. Cuando un experimento no es posible, existen métodos para datos observacionales, pero todos descansan en supuestos que hay que escribir y defender. Las pruebas formales están en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html).

En el capítulo 10, Mariana va a encontrar una causa muy probable de la caída del Sur. La va a llamar así, «probable», y va a explicar por qué no puede llamarla de otra forma.

## La cadena de tiendas: el ejemplo que se analiza en todo el curso

Para que cada técnica tenga un caso concreto, el curso analiza una sola empresa: **Almacenes Ejemplo**, una cadena ficticia de doce supermercados de barrio que venden alimentos, artículos de aseo y algo de hogar. Todos los datos son inventados.

Las tiendas están en cuatro regiones y tienen dos formatos: **grande** (más de 1.500 m², compras para la semana) y **express** (unos 300 m², compras rápidas).

| Región | Tiendas grandes | Tiendas express |
|---|---|---|
| Norte | T01 Norte Mirador, T02 Norte Estación | T03 Norte Los Pinos |
| Centro | T04 Centro Plaza Mayor | T05 Centro Alameda, T06 Centro Universidad |
| Sur | T07 Sur Puerto | T08 Sur Las Colinas, T09 Sur Mercado Viejo |
| Oriente | T10 Oriente Río Claro | T11 Oriente La Loma, T12 Oriente Nuevo Sol |

Cada mes, las cajas de cada tienda mandan sus archivos a la oficina central. Hay ocho, todos en formato **CSV** (*comma-separated values*, valores separados por comas), un archivo de texto donde cada línea es una fila:

| Archivo | Qué guarda | Filas |
|---|---|---|
| `ventas.csv` | Un ticket por fila: fecha y hora, tienda, socio, medio de pago y total (tiendas T01 a T09) | 158.690 |
| `ventas_oriente.csv` | Lo mismo para T10 a T12, que usan un sistema de caja viejo | 38.809 |
| `ventas_T09_reenvio.csv` | Unos tickets de T09 que llegaron tarde | 123 |
| `detalle.csv` | Una línea por producto de cada ticket: cantidad y precio | 736.371 |
| `clientes.csv` | Los socios del programa de puntos Club Ejemplo | 6.040 |
| `productos.csv` | Los 48 productos y su categoría | 48 |
| `tiendas.csv` | Las 12 tiendas: región, formato y metros cuadrados | 12 |
| `resenas.csv` | Reseñas de los clientes, con estrellas y texto | 1.130 |

Los datos cubren del 1 de enero de 2025 al 31 de octubre de 2026, y vienen **sucios a propósito**, como los de cualquier empresa: archivos con formatos distintos, filas repetidas, valores vacíos, categorías escritas de varias formas y algunos números imposibles. Los capítulos 02 a 04 aprenden a leerlos, limpiarlos y unirlos. Además, los datos esconden varias historias que el curso irá descubriendo, y una de ellas responde la pregunta de Lorena.

Las personas que aparecen en el curso:

- **Mariana Solís**, analista de datos: hace el análisis, de la pregunta al tablero.
- **Lorena Quintero**, gerente comercial: pide, decide y es la dueña de las métricas.
- **Hernán Ibáñez**, gerente regional del Sur: tiene sus propias teorías sobre su región.
- **Beatriz Lugo**, responsable de los sistemas de caja: sabe de dónde sale cada archivo.
- **Verónica Peña**, jefa de mercadeo: quiere saber qué se compra junto y qué dicen los clientes.
- **Octavio Ruiz**, encargado de la tienda T07 Sur Puerto.
- Y una clienta que se sigue: **Gloria Méndez**, socia número 2077 del Club, que compra en T07 desde 2022.

*Diagrama: **Los archivos de la cadena y cómo se relacionan.** Cada caja es un archivo, con sus columnas principales. Las líneas unen las columnas que se repiten entre archivos, que son las llaves para unirlos: `ticket_id` une cada ticket con sus líneas de detalle, `cliente_id` con el socio, `tienda_id` con la tienda y `producto_id` con el producto. Los tres archivos de ventas (en ámbar) tienen las mismas columnas en dos formatos distintos. La tabla de reseñas se une por tienda y, a veces, por socio.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/01-buenas-preguntas.html#01-diagrama-5))

Los archivos salen de un **generador de datos sintéticos** (*synthetic data generator*): un programa que fabrica datos realistas pero inventados a partir de una **semilla** (*random seed*), un número que fija la secuencia de azar. La misma semilla produce siempre los mismos datos, así que tus cifras serán idénticas a las del curso.

### Práctica (en la terminal): Crea los datos de Almacenes Ejemplo

Vas a guardar el generador del curso y crear los ocho archivos de la cadena. Solo necesitas Python 3.10 o más reciente: no hay que instalar nada más. Crea primero la carpeta de trabajo del curso:

```
# Windows
mkdir $HOME\datos-cadena
cd $HOME\datos-cadena

# macOS y Linux
mkdir -p ~/datos-cadena
cd ~/datos-cadena
```

1. Guarda este script como `generar_cadena.py` en la carpeta `datos-cadena`. Es el generador de todo el curso. No hace falta entenderlo ahora; si lo lees, vas a encontrar pistas de las historias que esconden los datos.

```
"""Datos sintéticos de Almacenes Ejemplo para el curso «Ciencia de datos».

Crea los archivos que las 12 tiendas de la cadena mandan cada mes a la oficina
central: ventas (un ticket por fila), detalle (una línea por producto), clientes
del programa de puntos, productos, tiendas y reseñas, del 1 de enero de 2025 al
31 de octubre de 2026. Todo es inventado y sale de una semilla: la misma semilla
da siempre los mismos datos. Los archivos vienen sucios a propósito, como los de
verdad: el curso aprende a limpiarlos.

Uso:
  python generar_cadena.py                 crea los archivos en ~/datos-cadena/crudo
  python generar_cadena.py --semilla 7     otros datos, la misma historia
  python generar_cadena.py --carpeta RUTA  otra carpeta
Solo usa la biblioteca estándar de Python 3.10 o más reciente.
"""
import argparse
import bisect
import csv
import datetime as dt
import random
from itertools import accumulate
from pathlib import Path

INICIO, FIN = dt.date(2025, 1, 1), dt.date(2026, 10, 31)
OBRAS = dt.date(2026, 8, 3)                               # cierran el estacionamiento de T07
SIN_ARCHIVO = (dt.date(2026, 9, 8), dt.date(2026, 9, 16))  # T09 no cargó sus ventas
REENVIOS = [("T05", dt.date(2026, 3, 2)), ("T02", dt.date(2025, 11, 17))]  # lotes repetidos

#         id     nombre               región     formato   m²   tickets por día
TIENDAS = [("T01", "Norte Mirador",      "Norte",   "grande", 1800, 37),
           ("T02", "Norte Estación",     "Norte",   "grande", 1500, 32),
           ("T03", "Norte Los Pinos",    "Norte",   "express", 300, 14),
           ("T04", "Centro Plaza Mayor", "Centro",  "grande", 2000, 40),
           ("T05", "Centro Alameda",     "Centro",  "express", 350, 15),
           ("T06", "Centro Universidad", "Centro",  "express", 280, 17),
           ("T07", "Sur Puerto",         "Sur",     "grande", 1700, 35),
           ("T08", "Sur Las Colinas",    "Sur",     "express", 320, 14),
           ("T09", "Sur Mercado Viejo",  "Sur",     "express", 300, 13),
           ("T10", "Oriente Río Claro",  "Oriente", "grande", 1600, 30),
           ("T11", "Oriente La Loma",    "Oriente", "express", 300, 12),
           ("T12", "Oriente Nuevo Sol",  "Oriente", "express", 260, 11)]

#             id  nombre                  categoría             precio 2025
PRODUCTOS = [(1, "Pan de molde", "Panadería", 2.40), (2, "Pan francés (bolsa)", "Panadería", 1.80),
             (3, "Galletas de avena", "Panadería", 2.10), (4, "Leche entera 1 L", "Lácteos", 1.25),
             (5, "Mantequilla 250 g", "Lácteos", 2.90), (6, "Queso fresco 500 g", "Lácteos", 4.60),
             (7, "Yogur natural 1 L", "Lácteos", 2.70), (8, "Queso rallado 100 g", "Lácteos", 2.20),
             (9, "Huevos (docena)", "Despensa", 3.10), (10, "Café molido 250 g", "Despensa", 4.80),
             (11, "Arroz 1 kg", "Despensa", 1.60), (12, "Pasta larga 500 g", "Despensa", 1.30),
             (13, "Salsa de tomate", "Despensa", 1.90), (14, "Aceite 1 L", "Despensa", 3.80),
             (15, "Azúcar 1 kg", "Despensa", 1.40), (16, "Atún en lata", "Despensa", 1.70),
             (17, "Agua 2 L", "Bebidas", 0.90), (18, "Gaseosa 2 L", "Bebidas", 2.10),
             (19, "Jugo de naranja 1 L", "Bebidas", 2.30), (20, "Cerveza (six pack)", "Bebidas", 6.90),
             (21, "Vino tinto", "Bebidas", 8.50), (22, "Papas fritas 150 g", "Snacks", 1.90),
             (23, "Chocolate en barra", "Snacks", 1.50), (24, "Maní salado", "Snacks", 1.60),
             (25, "Carne para asar 1 kg", "Carnes", 9.80), (26, "Pollo entero", "Carnes", 6.40),
             (27, "Chorizo (paquete)", "Carnes", 4.30), (28, "Carbón 3 kg", "Hogar", 4.20),
             (29, "Detergente 1 kg", "Limpieza", 4.50), (30, "Cloro 1 L", "Limpieza", 1.30),
             (31, "Esponjas (pack)", "Limpieza", 1.60), (32, "Papel higiénico (4)", "Limpieza", 3.20),
             (33, "Lavaplatos", "Limpieza", 2.10), (34, "Pañales (paquete)", "Bebé", 12.90),
             (35, "Toallitas húmedas", "Bebé", 3.40), (36, "Shampoo", "Cuidado personal", 4.10),
             (37, "Jabón de baño (3)", "Cuidado personal", 2.60), (38, "Pasta dental", "Cuidado personal", 2.30),
             (39, "Manzanas 1 kg", "Frutas y verduras", 2.20), (40, "Bananos 1 kg", "Frutas y verduras", 1.10),
             (41, "Tomates 1 kg", "Frutas y verduras", 1.70), (42, "Cebollas 1 kg", "Frutas y verduras", 1.30),
             (43, "Papas 2 kg", "Frutas y verduras", 2.40), (44, "Limones 1 kg", "Frutas y verduras", 1.50),
             (45, "Lechuga", "Frutas y verduras", 0.95), (46, "Helado 1 L", "Congelados", 4.90),
             (47, "Pizza congelada", "Congelados", 5.60), (48, "Comida para perro 2 kg", "Mascotas", 7.80)]

# Misiones de compra: (peso, [(producto, probabilidad de llevarlo)]). Dan las reglas de asociación.
MISIONES = [(30, [(1, .40), (2, .35), (4, .70), (10, .30), (5, .30), (9, .25), (6, .15), (7, .12)]),
            (12, [(12, .95), (13, .75), (8, .45), (21, .12), (41, .15)]),
            (10, [(25, .85), (27, .35), (28, .60), (20, .70), (22, .40), (18, .30), (2, .20), (44, .25)]),
            (12, [(29, .60), (30, .40), (31, .30), (32, .45), (33, .35)]),
            (16, [(18, .50), (22, .50), (23, .35), (24, .15), (3, .20), (46, .10)]),
            (4,  [(34, .95), (35, .70), (4, .30)]),
            (14, [(39, .35), (40, .45), (41, .40), (42, .35), (43, .30), (44, .15), (45, .20)]),
            (8,  [(11, .50), (14, .35), (15, .35), (16, .30), (9, .15), (17, .30)]),
            (4,  [(36, .45), (37, .45), (38, .50)]),
            (3,  [(47, .70), (46, .45), (18, .40)]),
            (3,  [(48, .95), (17, .20)])]
CUM_MISION = list(accumulate(m[0] for m in MISIONES))
CUM_GRANDE, CUM_EXPRESS = (40, 82, 100), (92, 100, 100)
HORAS = range(8, 22)
CUM_HORA = list(accumulate([3, 5, 7, 8, 9, 8, 6, 6, 7, 9, 10, 9, 7, 4]))
CANON = ["tarjeta", "efectivo", "transferencia"]
MEDIO_TIENDA = {"T04": str.capitalize, "T08": str.upper}  # cajas que escriben distinto
NOMBRES = ["Gloria", "Ernesto", "Rosa", "Fabián", "Marisol", "Héctor", "Liliana", "Óscar", "Pilar",
           "Ricardo", "Yolanda", "Germán", "Teresa", "Alfredo", "Beatriz", "Mauricio", "Adriana",
           "Rafael", "Susana", "Jorge", "Verónica", "Arturo", "Claudia", "Wilson", "Norma",
           "Fernando", "Silvia", "Javier", "Miriam", "César", "Lucero", "Ignacio"]
APELLIDOS = ["Méndez", "Castillo", "Romero", "Suárez", "Acosta", "Benítez", "Cabrera", "Delgado",
             "Escobar", "Figueroa", "Guzmán", "Herrera", "Jiménez", "Lara", "Molina", "Núñez",
             "Ortega", "Pineda", "Quiroga", "Ramos", "Sandoval", "Toledo", "Valencia", "Zapata"]
# Reseñas: fragmentos que se combinan
BIEN = ["la atención fue muy amable", "los precios están bien", "las frutas estaban frescas",
        "la tienda está limpia y ordenada", "encontré todo lo que buscaba", "las cajas fueron rápidas",
        "buena variedad de productos", "el personal ayuda a buscar", "las ofertas valen la pena"]
MAL = ["la fila de la caja era eterna", "los precios subieron mucho", "las frutas estaban golpeadas",
       "faltaban productos básicos", "solo había una caja abierta", "el pan no estaba fresco",
       "el personal no sabía dónde estaba nada", "la tienda estaba desordenada"]
OBRA = ["no hay dónde estacionar por las obras", "cerraron el estacionamiento por las obras de la avenida",
        "con las obras es imposible llegar en carro", "las obras de la avenida tapan la entrada",
        "ya no vengo en carro: sin estacionamiento no se puede"]
IRONIA = ["Excelente servicio: solo 40 minutos en la fila. Volveré cuando tenga el día libre.",
          "Me encanta que las frutas vengan ya golpeadas, así no tengo que hacerlo yo.",
          "Genial, otra vez sin leche. Muy buena estrategia para que uno camine más.",
          "Qué maravilla pagar más por lo mismo. Gracias por la sorpresa de cada semana.",
          "Felicito al cajero por su paciencia infinita para no abrir otra caja.",
          "Buenísimo que el pan de ayer lo vendan como de hoy. Ahorro de tiempo."]

def ts(m):
    return m.strftime("%Y-%m-%d %H:%M")

def dia_factor(d):
    semana = [0.92, 0.90, 0.93, 0.97, 1.10, 1.35, 1.15][d.weekday()]
    mes = [0.90, 0.88, 0.95, 0.97, 1.03, 0.98, 1.00, 1.00, 0.97, 1.00, 1.05, 1.38][d.month - 1]
    quincena = 1.10 if d.day in (15, 16, 30, 31, 1) else 1.0
    crecimiento = 1 + 0.05 * (d - INICIO).days / 365
    return semana * mes * quincena * crecimiento

def armar_canasta(rng, formato, region, precio):
    """Devuelve una lista de (producto_id, cantidad, precio_unitario)."""
    n_mis = rng.choices([1, 2, 3], cum_weights=CUM_GRANDE if formato == "grande" else CUM_EXPRESS)[0]
    elegidos = {}
    for _ in range(n_mis):
        items = rng.choices(MISIONES, cum_weights=CUM_MISION)[0][1]
        for pid, p in items:
            if rng.random() < p:
                elegidos[pid] = elegidos.get(pid, 0) + 1
    for _ in range(rng.choices([0, 1, 2], cum_weights=(70, 95, 100))[0]):  # compras sueltas
        pid = rng.randint(1, len(PRODUCTOS))
        elegidos[pid] = elegidos.get(pid, 0) + 1
    if not elegidos:
        elegidos[rng.choice([2, 4, 17, 18, 22])] = 1
    extra = 0.28 if region == "Sur" else 0.22  # en el Sur llevan un poco más de cada cosa
    lineas = []
    for pid in sorted(elegidos):
        cant = elegidos[pid] + (1 if rng.random() < extra else 0) + (1 if rng.random() < extra / 3 else 0)
        lineas.append((pid, cant, precio[pid]))
    return lineas

def generar(carpeta, semilla):
    rng = random.Random(semilla)
    crudo = carpeta / "crudo"
    crudo.mkdir(parents=True, exist_ok=True)
    precio25 = {p[0]: p[3] for p in PRODUCTOS}
    precio26 = {k: round(v * 1.06, 2) for k, v in precio25.items()}  # lista de precios de 2026
    info = {t[0]: t for t in TIENDAS}

    # Clientes del programa de puntos «Club Ejemplo»
    clientes, pool = [], {t[0]: ([], []) for t in TIENDAS}
    tid_peso = [t[5] for t in TIENDAS]
    for cid in range(1001, 7001):
        nombre = f"{rng.choice(NOMBRES)} {rng.choice(APELLIDOS)}"
        tienda = rng.choices(TIENDAS, weights=tid_peso)[0][0]
        if rng.random() < 0.7:
            alta = dt.date(2021, 1, 1) + dt.timedelta(days=rng.randrange(1461))
        else:
            alta = INICIO + dt.timedelta(days=rng.randrange((FIN - INICIO).days))
        if cid == 2077:  # Gloria Méndez: la clienta que se sigue en el curso
            nombre, tienda, alta = "Gloria Méndez", "T07", dt.date(2022, 5, 9)
        nac = dt.date(1950, 1, 1) + dt.timedelta(days=rng.randrange(365 * 55))
        falta = 0.20 if info[tienda][3] == "express" else 0.09  # faltan más en las express
        nac_txt = "" if rng.random() < falta and cid != 2077 else nac.isoformat()
        usuario = nombre.lower().replace(" ", ".").translate(str.maketrans("áéíóúñ", "aeioun"))
        email = "" if rng.random() < 0.03 and cid != 2077 else f"{usuario}{cid}@ejemplo.com"
        peso = min(8.0, 0.05 + rng.paretovariate(1.6))  # unos pocos compran mucho
        if cid == 2077:
            peso = 14.0
        clientes.append([cid, nombre, email, nac_txt, tienda, alta.isoformat()])
        pool[tienda][0].append((cid, alta))
        pool[tienda][1].append(peso)
    acum = {t: list(accumulate(p[1])) for t, p in pool.items()}

    # Ventas día por día; cada ticket guarda su canasta (las líneas del detalle)
    ventas = []
    dia = INICIO
    while dia <= FIN:
        precio = precio25 if dia.year == 2025 else precio26
        f = dia_factor(dia)
        del_dia = []
        for tid, _, region, formato, _, base in TIENDAS:
            n = max(1, round(base * f * rng.uniform(0.85, 1.15)))
            for _ in range(n):
                h = rng.choices(HORAS, cum_weights=CUM_HORA)[0]
                momento = dt.datetime.combine(dia, dt.time(h, rng.randrange(60)))
                canasta = armar_canasta(rng, formato, region, precio)
                cliente = ""
                if rng.random() < 0.62:
                    gente, cum = pool[tid][0], acum[tid]
                    for _ in range(4):
                        cid, alta = gente[bisect.bisect_left(cum, rng.random() * cum[-1])]
                        if alta <= dia and not (cid == 2077 and dia >= dt.date(2026, 8, 1)):
                            cliente = cid
                            break
                if tid == "T07" and dia >= OBRAS:  # sin estacionamiento: se van las compras grandes
                    unidades = sum(c for _, c, _ in canasta)
                    if rng.random() < (0.62 if unidades >= 7 else 0.22):
                        continue
                medio = rng.choices(CANON, cum_weights=(52, 90, 100))[0]
                del_dia.append([momento, tid, cliente, medio, canasta])
        del_dia.sort(key=lambda v: (v[0], v[1]))
        for momento, tid, cliente, medio, canasta in del_dia:
            ventas.append([100001 + len(ventas), momento, tid, cliente, medio, None, canasta])
        dia += dt.timedelta(days=1)

    # Compras grandes de verdad (eventos y empresas): atípicas pero correctas
    grandes = rng.sample([v for v in ventas if v[2] in ("T01", "T04", "T07", "T10")
                          and v[1].date() < OBRAS], 6)
    pedido_evento = [(18, 40), (22, 36), (17, 60), (20, 12), (24, 30), (23, 40)]
    for v in grandes:
        precio = precio25 if v[1].year == 2025 else precio26
        ya = {pid for pid, _, _ in v[6]}
        v[6] += [(pid, c, precio[pid]) for pid, c in pedido_evento[:rng.randint(3, 6)] if pid not in ya]
    for v in ventas:
        v[5] = round(sum(c * p for _, c, p in v[6]), 2)
    detalle = [[v[0], i, pid, c, p] for v in ventas for i, (pid, c, p) in enumerate(v[6], 1)]

    # ---- Suciedad a propósito ----
    ids_grandes = {g[0] for g in grandes}
    validos = [v for v in ventas if v[0] not in ids_grandes]
    # 1. Total multiplicado por 100 (se perdió el punto decimal al digitar)
    errores = rng.sample([v for v in validos if v[2] not in ("T10", "T11", "T12")], 12)
    for v in errores:
        v[5] = round(v[5] * 100, 2)
    # 2. Totales y medios de pago vacíos
    for v in ventas:
        if rng.random() < 0.004:
            v[5] = None
        if rng.random() < 0.002:
            v[4] = None
    # 3. Clientes que no existen (se digitó un número de más)
    malos = rng.sample([v for v in ventas if v[3] != ""], 20)
    for v in malos:
        v[3] = int(f"{v[3]}{rng.randrange(10)}")
    # 4. Cada caja escribe el medio de pago a su manera; a veces con espacio al final
    for v in ventas:
        if v[4] is None:
            continue
        if v[2] in MEDIO_TIENDA:
            v[4] = MEDIO_TIENDA[v[2]](v[4])
        if v[2] == "T06" and v[4] == "transferencia":
            v[4] = "transf."
        if rng.random() < 0.005:
            v[4] = v[4] + " "

    # Archivos de ventas: T01-T09 con el sistema nuevo, T10-T12 (Oriente) con el viejo
    def fila_nueva(v):
        return [v[0], ts(v[1]), v[2], v[3], v[4] or "", "" if v[5] is None else f"{v[5]:.2f}"]

    def fila_vieja(v):
        total = "" if v[5] is None else f"{v[5]:.2f}".replace(".", ",")
        return [v[0], v[1].strftime("%d/%m/%Y %H:%M"), v[2], v[3], v[4] or "", total]

    cab = ["ticket_id", "fecha_hora", "tienda_id", "cliente_id", "medio_pago", "total"]
    nuevas, viejas, reenvio = [], [], []
    for v in ventas:
        if v[2] == "T09" and SIN_ARCHIVO[0] <= v[1].date() <= SIN_ARCHIVO[1]:
            reenvio.append(fila_nueva(v))       # llega después, en otro archivo
        elif v[2] in ("T10", "T11", "T12"):
            viejas.append(fila_vieja(v))
        else:
            nuevas.append(fila_nueva(v))
            if (v[2], v[1].date()) in REENVIOS:  # la caja mandó el lote dos veces
                nuevas.append(fila_nueva(v))
    escribir(crudo / "ventas.csv", cab, nuevas)
    escribir(crudo / "ventas_oriente.csv", cab, viejas, sep=";")
    escribir(crudo / "ventas_T09_reenvio.csv", cab, reenvio)
    escribir(crudo / "detalle.csv", ["ticket_id", "linea", "producto_id", "cantidad", "precio_unitario"],
             [[d[0], d[1], d[2], d[3], f"{d[4]:.2f}"] for d in detalle])

    # Clientes: duplicados exactos, duplicados aproximados y fechas centinela
    for c in rng.sample([c for c in clientes if c[3] and c[0] != 2077], 30):
        c[3] = "1900-01-01"
    salida = list(clientes)
    for c in rng.sample(clientes, 25):            # la fila se exportó dos veces
        salida.append(list(c))
    sig = 7001
    for c in rng.sample([c for c in clientes if c[2] and c[0] != 2077], 15):  # se inscribió dos veces
        variante = rng.choice([c[1].upper(), c[1].translate(str.maketrans("áéíóú", "aeiou")),
                               c[1].replace(" ", "  ")])
        salida.append([sig, variante, c[2], c[3], c[4], c[5]])
        sig += 1
    salida.sort(key=lambda c: c[0])
    escribir(crudo / "clientes.csv", ["cliente_id", "nombre", "email", "fecha_nacimiento", "tienda_id",
                                      "fecha_alta"], salida)

    cat_sucia = {5: "Lacteos", 8: "Lacteos", 19: "bebidas"}
    escribir(crudo / "productos.csv", ["producto_id", "nombre", "categoria", "precio_lista_2025"],
             [[p[0], p[1], cat_sucia.get(p[0], p[2]), f"{p[3]:.2f}"] for p in PRODUCTOS])
    escribir(crudo / "tiendas.csv", ["tienda_id", "nombre", "region", "formato", "m2"],
             [list(t[:5]) for t in TIENDAS])

    # Reseñas
    resenas, rid = [], 1
    dia = INICIO
    while dia <= FIN:
        for tid, _, region, formato, _, base in TIENDAS:
            obra = tid == "T07" and dia >= OBRAS
            dia_gloria = tid == "T07" and dia == dt.date(2026, 8, 20)
            if rng.random() > base / (55 if obra else 160) and not dia_gloria:  # con obras, más quejas
                continue
            if obra and rng.random() < 0.75:
                estrellas, texto = rng.choice([1, 1, 2, 2, 3]), rng.choice(OBRA).capitalize() + "."
                if rng.random() < 0.5:
                    texto += " " + rng.choice(BIEN + MAL).capitalize() + "."
            elif rng.random() < 0.035:
                estrellas, texto = rng.choice([1, 1, 2]), rng.choice(IRONIA)
            else:
                estrellas = rng.choices([1, 2, 3, 4, 5], [6, 8, 16, 34, 36])[0]
                buenas = rng.sample(BIEN, 2) if estrellas >= 4 else rng.sample(BIEN, 1)
                malas = rng.sample(MAL, 2) if estrellas <= 2 else rng.sample(MAL, 1)
                partes = buenas if estrellas >= 4 else malas if estrellas <= 2 else [buenas[0], malas[0]]
                texto = ". ".join(p.capitalize() for p in partes) + "."
                if estrellas == 3:
                    texto = f"{partes[0].capitalize()}, pero {partes[1]}."
            cliente = ""
            if rng.random() < 0.5:
                cliente = rng.choice(pool[tid][0])[0]
            if dia_gloria:  # la reseña de Gloria Méndez
                cliente, estrellas = 2077, 1
                texto = "Compro aquí hace años, pero cerraron el estacionamiento por las obras y ya no puedo venir."
            elif cliente == 2077:
                cliente = ""
            hora = dt.datetime.combine(dia, dt.time(rng.randrange(8, 23), rng.randrange(60)))
            resenas.append([rid, ts(hora), tid, cliente, estrellas, texto])
            rid += 1
        dia += dt.timedelta(days=1)
    for r in rng.sample(resenas, 10):
        r[4] = ""
    salida = list(resenas)
    for r in rng.sample(resenas, 18):                 # publicada dos veces
        salida.append(list(r))
    salida.sort(key=lambda r: r[0])
    escribir(crudo / "resenas.csv", ["resena_id", "fecha_hora", "tienda_id", "cliente_id", "estrellas",
                                     "texto"], salida)

    print(f"Archivos en {crudo} (semilla {semilla})")
    for nombre in ("ventas.csv", "ventas_oriente.csv", "ventas_T09_reenvio.csv", "detalle.csv",
                   "clientes.csv", "productos.csv", "tiendas.csv", "resenas.csv"):
        n = sum(1 for _ in open(crudo / nombre, encoding="utf-8")) - 1
        print(f"  {nombre:<26}{n:>9,}".replace(",", "."))

def escribir(ruta, cabecera, filas, sep=","):
    with open(ruta, "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f, delimiter=sep)
        w.writerow(cabecera)
        w.writerows(filas)

if __name__ == "__main__":
    p = argparse.ArgumentParser(description="Datos sintéticos de Almacenes Ejemplo")
    p.add_argument("--semilla", type=int, default=42)
    p.add_argument("--carpeta", default=str(Path.home() / "datos-cadena"))
    a = p.parse_args()
    generar(Path(a.carpeta).expanduser(), a.semilla)
```

2. Crea los datos:

```
# Windows
python generar_cadena.py

# macOS y Linux
python3 generar_cadena.py
```

3. Abre la carpeta `crudo` y mira las primeras líneas de `ventas.csv` y de `ventas_oriente.csv` con cualquier editor de texto (el Bloc de notas sirve). Compara cómo se escriben las fechas, los totales y los separadores.
4. Vuelve a correr el generador y comprueba que el número de filas es el mismo. Después prueba con `--semilla 7` y compara. Para terminar, corre otra vez el generador sin opciones, para volver a los datos del curso.

**Qué observar:** el programa tarda menos de un minuto y escribe ocho archivos en `datos-cadena/crudo`, con 158.690 filas en `ventas.csv` y 736.371 en `detalle.csv`. En `ventas.csv` la primera fila es `100003,2025-01-01 08:15,T01,,tarjeta,5.20`: fecha año-mes-día y punto decimal. En `ventas_oriente.csv` es `100001;01/01/2025 08:06;T11;;efectivo;3,20`: punto y coma entre columnas, fecha día/mes/año y coma decimal. Las dos comas seguidas son un socio vacío: una compra sin tarjeta del Club. Es el primer problema que resuelve el capítulo 02. Con la misma semilla todo se repite exacto; con la semilla 7 cambian las filas, pero no las historias que esconden.

> **En la práctica.** **La pregunta queda firmada.** Lorena confirmó la página de Mariana con un cambio: además de la caída del Sur, quiere saber si se concentra en alguna tienda. Mariana agregó esa línea y anotó qué datos va a necesitar: los tres archivos de ventas, las tiendas y, si la caída se concentra en una tienda, las reseñas. El próximo paso es abrir esos archivos sin romperlos, y eso empieza en el capítulo 02.

## La idea clave

Un análisis empieza por la decisión que depende de él y por una pregunta medible: qué métrica, de quién, en qué período y contra qué comparación. El tipo de pregunta (descriptiva, exploratoria, inferencial, predictiva o causal) dice qué herramientas hacen falta y hasta dónde se puede concluir: una correlación nunca prueba una causa por sí sola. Con la pregunta clara, el análisis recorre un ciclo de seis pasos (preguntar, obtener, limpiar, explorar, modelar y comunicar) que el curso sigue capítulo a capítulo con los datos de Almacenes Ejemplo.

## Pruébate

### Pruébate

- **¿Qué pregunta conviene hacer antes de abrir los datos ante un pedido como «las ventas están mal»?**
  Respuesta: Qué decisión depende de la respuesta. Define qué métrica, qué comparación y cuánta precisión hacen falta, y cuándo termina el análisis.
- **¿Por qué comparar las ventas de octubre con las de septiembre puede engañar en un supermercado?**
  Respuesta: Porque las ventas tienen estacionalidad: cada mes tiene su ritmo. La comparación interanual (octubre contra octubre del año anterior) cancela el efecto del calendario.
- **«¿Qué productos se compran juntos?» y «¿Cuánto venderá T07 en diciembre?»: ¿de qué tipo es cada pregunta?**
  Respuesta: La primera es exploratoria (busca patrones que nadie planteó); la segunda es predictiva (pide un valor futuro).
- **Las tiendas con más reseñas venden más. ¿Por qué no basta para pedir más reseñas?**
  Respuesta: Porque es una correlación: el tamaño de la tienda aumenta a la vez las reseñas y las ventas. Para afirmar una causa haría falta un experimento.
- **¿Qué diferencia hay entre «ventas» y «ticket promedio» como métricas?**
  Respuesta: Ventas es un total (suma de cantidad por precio); el ticket promedio es un cociente (ventas divididas por tickets) y puede subir aunque vengan menos clientes.
- **¿En qué paso del ciclo se suele ir más de la mitad del tiempo de un análisis?**
  Respuesta: En limpiar: dejar los datos con tipos correctos, sin duplicados, con los faltantes tratados y las tablas unidas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «efecto cobra» y qué otros casos famosos hay de metas que empeoraron justo lo que querían mejorar?
   Pista: busca también «Goodhart's law».
2. ¿Qué es un ensayo aleatorizado controlado y por qué el azar en la asignación es lo que permite hablar de causa?
3. ¿Qué son las pruebas A/B que hacen las tiendas en línea y en qué se parecen a un ensayo clínico?
   Pista: busca «A/B testing» y «grupo de control».
4. ¿Qué es el sesgo de supervivencia y qué tiene que ver con los aviones de la Segunda Guerra Mundial?
   Pista: busca «Abraham Wald».
5. ¿Cuáles son las seis fases de CRISP-DM y qué metodologías la reemplazaron o la extendieron después?
   Pista: busca «TDSP» y «ASUM-DM».

## Para saber más

### Para saber más

- [The Art of Data Science](https://bookdown.org/rdpeng/artofdatascience/) · libro gratuito de Roger Peng y Elizabeth Matsui: plantear y refinar la pregunta, en inglés
- [R for Data Science: Introduction](https://r4ds.hadley.nz/intro.html) · el ciclo del análisis de Wickham, en inglés
- [Mars Climate Orbiter](https://science.nasa.gov/mission/mars-climate-orbiter/) · la página de la misión en la NASA, en inglés
- [Spurious Correlations](https://www.tylervigen.com/spurious-correlations) · correlaciones absurdas reales, de Tyler Vigen, en inglés
