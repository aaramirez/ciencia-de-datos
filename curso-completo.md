# Ciencia de datos

> Del dato crudo a la decisión: hacer buenas preguntas, limpiar, explorar, visualizar, minar datos y texto y comunicar resultados con pandas y Polars, con código que corre en la página.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/ciencia-de-datos/

---

# Tabla de contenido

*Los 10 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/temario.html.

## Parte 1 · La pregunta y los datos

Todo análisis empieza por una pregunta medible y por datos en forma: cargarlos, limpiarlos y combinarlos.

### 01. Hacer buenas preguntas y el ciclo de un análisis

Convertir un pedido vago en una pregunta medible y recorrer el ciclo de un análisis.

- Del pedido a la pregunta: qué decisión depende de la respuesta
- Preguntas descriptivas, exploratorias, inferenciales, predictivas y causales
- El ciclo de un análisis: preguntar, obtener, limpiar, explorar, modelar, comunicar
- Métricas: definir bien lo que se cuenta
- Correlación no es causa: el límite de cada tipo de pregunta (la inferencia está en Inferencia)
- La cadena de tiendas: el ejemplo que se analiza en todo el curso

**Laboratorios**

- Convierte un pedido en una pregunta medible: elige la métrica, el periodo y la comparación, y mira qué datos hacen falta
- Clasifica diez preguntas reales por su tipo y descubre cuáles no se pueden responder con los datos disponibles

**Lo que te llevas:** Empezar por la decisión y la pregunta, no por los datos.

### 02. Datos tabulares con pandas y Polars

Cargar, seleccionar, filtrar y transformar tablas, y por qué Polars es más rápido.

- La tabla como estructura: filas, columnas, tipos e índice
- Leer CSV, Excel, Parquet y bases de datos
- Seleccionar, filtrar, ordenar y crear columnas
- Operaciones vectorizadas frente a bucles
- Polars: expresiones, evaluación perezosa y paralelismo
- La misma consulta en pandas, Polars y SQL

**Laboratorios**

- Operaciones sobre las ventas de la cadena, con el código y la tabla resultante lado a lado
- Un bucle frente a una operación vectorizada: el tiempo medido en la página

**Lo que te llevas:** Pensar en columnas y expresiones, no en filas y bucles.

### 03. Limpieza: faltantes, duplicados, tipos y atípicos

Los datos reales llegan sucios: cómo detectarlo, corregirlo y dejar registro de cada decisión.

- Datos ordenados (*tidy data*): una variable por columna, una observación por fila
- Tipos equivocados: fechas como texto, números con comas, categorías mal escritas
- Valores faltantes: por qué faltan y qué hacer con ellos
- Duplicados exactos y aproximados
- Valores atípicos: error o hallazgo
- Un registro de limpieza reproducible

**Laboratorios**

- Limpia el archivo de ventas paso a paso y mira cómo cambia el total con cada decisión
- Imputar faltantes con la media, la mediana o un grupo: el efecto sobre la distribución

**Lo que te llevas:** Limpieza como código reproducible, con cada decisión documentada.

### 04. Agrupar, unir y remodelar datos

Dividir, aplicar y combinar; los *joins* y pasar de tablas anchas a largas.

- Agrupar: dividir, aplicar y combinar
- Agregaciones y funciones de ventana
- *Joins*: interno, izquierdo, completo y anti
- Las trampas de unir: claves repetidas y filas que se multiplican
- Remodelar: de ancho a largo y de largo a ancho
- Tablas dinámicas sin hoja de cálculo

**Laboratorios**

- *Joins* animados: une ventas con clientes y mira qué filas sobreviven en cada tipo
- Una clave repetida que duplica las ventas: encuentra el error

**Lo que te llevas:** Dividir, aplicar y combinar, y verificar el número de filas después de cada unión.

## Parte 2 · Explorar y mostrar

Mirar los datos antes de concluir y elegir el gráfico que responde la pregunta sin engañar.

### 05. Análisis exploratorio

Distribuciones, relaciones y sorpresas: conocer los datos antes de concluir.

- Una variable: centro, dispersión y forma (la teoría está en Probabilidad y estadística)
- Dos variables: numéricas, categóricas y mixtas
- Correlación y sus límites: el cuarteto de Anscombe
- La paradoja de Simpson
- Series en el tiempo: tendencia y estacionalidad a simple vista (el modelado está en Series de tiempo)
- Una lista de chequeo para explorar un dataset nuevo

**Laboratorios**

- Un explorador de variables: elige una o dos y mira sus gráficos y resúmenes
- La paradoja de Simpson en las ventas por tienda: agrupa y desagrupa

**Lo que te llevas:** Explorar antes de concluir: mirar la distribución antes que el promedio.

### 06. Visualización: qué gráfico para qué pregunta

Percepción, elección del gráfico y gráficos que engañan, con Matplotlib, seaborn y Plotly.

- Cómo vemos: posición, longitud, ángulo, área y color
- Qué gráfico para qué pregunta: comparar, distribuir, relacionar, componer, evolucionar
- La gramática de los gráficos
- Color, accesibilidad y paletas
- Gráficos que engañan: ejes cortados, áreas, doble eje y escalas
- Matplotlib, seaborn y Plotly en la práctica

**Laboratorios**

- El mismo dato en gráficos honestos y engañosos: cambia el eje y mira cómo cambia la historia
- Elige el gráfico: una pregunta, cinco opciones y por qué una gana

**Lo que te llevas:** El gráfico se elige por la pregunta y se juzga por lo que el lector entiende.

## Parte 3 · Encontrar patrones y contarlos

Minería de datos y de texto para descubrir lo que no se buscaba, y la comunicación que convierte el hallazgo en decisión.

### 07. Minería de datos: asociación y segmentación

Qué productos se compran juntos y qué grupos de clientes hay, sin un modelo predictivo.

- Qué es minar datos y en qué se distingue de predecir
- Reglas de asociación: soporte, confianza y *lift*
- El algoritmo Apriori
- Segmentación descriptiva: RFM (recencia, frecuencia y monto)
- Leer y validar un segmento con el negocio (el agrupamiento con k-means está en Aprendizaje automático)

**Laboratorios**

- La canasta de compras: mueve el soporte y la confianza mínimos y mira qué reglas aparecen
- Segmenta a los clientes con RFM y mira el tamaño y el valor de cada grupo

**Lo que te llevas:** Reglas de asociación y segmentación RFM como primeras herramientas de descubrimiento.

### 08. Minería de texto clásica

Limpiar texto, bolsa de palabras, TF-IDF, nubes y sentimiento con diccionario.

- El texto como dato: documentos, corpus y tokens
- Limpieza: minúsculas, acentos, palabras vacías y raíces
- Bolsa de palabras y matriz de términos
- TF-IDF: palabras frecuentes aquí y raras en el resto
- Nubes de palabras y n-gramas
- Sentimiento con diccionarios y sus límites
- Hasta dónde llega lo clásico (los embeddings y el PLN moderno están en Modelos de IA)

**Laboratorios**

- TF-IDF de las reseñas de la cadena: elige un documento y mira qué palabras lo distinguen
- Sentimiento con diccionario: escribe una reseña con ironía y mira cómo se equivoca

**Lo que te llevas:** Convertir texto en números con bolsa de palabras y TF-IDF.

### 09. Comunicar: tableros, reportes e historias con datos

Un hallazgo que nadie entiende no existe: estructura, tableros y reportes que se usan.

- La audiencia y la decisión que tiene que tomar
- Contar una historia con datos: contexto, conflicto y resolución
- Reportes reproducibles con cuadernos y Quarto
- Tableros: qué poner, en qué orden y qué dejar afuera
- Herramientas del mercado: Power BI, Looker Studio, Metabase y Streamlit
- Decir la incertidumbre sin perder al lector

**Laboratorios**

- Arma un tablero mínimo: elige tres indicadores y su gráfico, y mira el resultado
- El mismo hallazgo contado con una tabla, con un gráfico y con una historia

**Lo que te llevas:** Del hallazgo a la decisión: una idea por gráfico y una decisión por tablero.

### 10. Proyecto integrador: del pedido al tablero

Un análisis completo de la cadena de tiendas, con todos los pasos del ciclo.

- El pedido: por qué bajaron las ventas en una región
- Obtener, limpiar y unir los datos
- Explorar y encontrar la causa probable
- Segmentar clientes y leer las reseñas
- El reporte final y su tablero
- Prompts para un análisis reproducible y verificable: datos de origen fijos, cada paso en código, supuestos escritos y cifras que se pueden recalcular

**Laboratorios**

- El análisis completo en un cuaderno que corre en la página, con cada paso revisable

**Lo que te llevas:** El ciclo completo de un análisis, de la pregunta a la decisión.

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

---

# Datos tabulares con pandas y Polars

*Casi todo análisis termina en una tabla: filas que son casos y columnas que son variables. Este capítulo enseña a cargarla desde CSV, Excel, Parquet o una base de datos, a seleccionar, filtrar y transformar sus datos con pandas y con Polars, y explica por qué pensar en columnas es mucho más rápido que recorrer filas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/02-datos-tabulares.html.

## La tabla como estructura: filas, columnas, tipos e índice

Beatriz Lugo, la responsable de los sistemas de caja, le manda a Mariana los archivos de ventas con un aviso: «Los del Oriente salen del sistema viejo, así que vienen distintos. Ábrelos con cuidado». Mariana los ha mirado en el Bloc de notas. Ahora tiene que cargarlos en algo que le permita sumar, filtrar y comparar 197.622 tickets sin volverse loca.

Ese algo es una **tabla de datos** (*data frame*, marco de datos): una estructura con filas y columnas como una hoja de cálculo, pero con reglas más estrictas. En Python, las dos bibliotecas más usadas para trabajar con ellas son **pandas**, creada en 2008 y la más extendida, y **Polars**, creada en 2020 y pensada para ser rápida.

> **Imagínalo así.** Una hoja de cálculo es un cuaderno cuadriculado: en cada casilla puedes escribir lo que quieras, un número, una palabra o una nota al margen. Una tabla de datos es más parecida a un formulario impreso: cada columna tiene un título y solo acepta un tipo de respuesta («fecha», «número», «sí o no»), y cada fila es un formulario lleno. Pierdes libertad, pero ganas algo enorme: la computadora sabe qué hay en cada columna y puede trabajar con todas las filas a la vez.

Una tabla tiene cuatro piezas:

- **Filas** (*rows*): cada una es un caso, una **observación**. En `ventas.csv`, cada fila es un ticket.
- **Columnas** (*columns*): cada una es una **variable**, algo que se midió de cada caso: la fecha, la tienda, el total.
- **Tipos** (*dtypes*, *data types*): cada columna tiene uno solo. Los más comunes son entero (`int64`), decimal (`float64`), texto (`str` en pandas, `String` en Polars), fecha y hora (`datetime64`, `Datetime`) y lógico (`bool`, verdadero o falso). El tipo decide qué se puede hacer: se pueden sumar decimales, pero no textos.
- **Índice** (*index*): en pandas, cada fila tiene una etiqueta, que por omisión es su número (0, 1, 2…). Sirve para alinear tablas y buscar filas. Polars no tiene índice: las filas solo tienen posición, y para buscar se filtra por una columna.

En pandas, la tabla se llama `DataFrame` y cada columna, sola, es una `Series`. En Polars los nombres son los mismos: `DataFrame` y `Series`.

Por dentro, las dos guardan cada columna como un bloque continuo de memoria, todos los valores juntos y del mismo tipo. Polars usa el formato **Apache Arrow**, un estándar para guardar tablas por columnas en memoria que comparten muchas herramientas (DuckDB, Spark, R). Desde la versión 3, pandas también guarda los textos con Arrow. Esa organización por columnas es la razón de casi todo lo que sigue en este capítulo.

*Diagrama: **La misma tabla en pandas y en Polars.** A la izquierda, un `DataFrame` de pandas con cinco tickets: la columna gris del borde es el índice, y bajo cada nombre de columna está su tipo. A la derecha, la misma tabla en Polars, sin índice. Abajo, cómo se guarda en memoria: no fila por fila, sino una columna detrás de otra, cada una del mismo tipo. La columna `fecha_hora`, en ámbar, es texto en las dos: todavía no se convirtió en fecha.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/02-datos-tabulares.html#02-diagrama-1))

## Leer CSV, Excel, Parquet y bases de datos

Los datos llegan en muchos formatos. Las dos bibliotecas leen los mismos con funciones casi iguales: en pandas empiezan con `pd.read_`, y en Polars con `pl.read_` o `pl.scan_`.

> **Imagínalo así.** Leer un archivo es como recibir una carta en otro idioma. Si sabes de antemano que viene en portugués y que las fechas se escriben al revés, la entiendes a la primera. Si no, lees cualquier cosa. Las opciones de lectura son el aviso que le das a la biblioteca antes de abrir la carta.

- **CSV** (*comma-separated values*, valores separados por comas). Texto plano, el formato más común y el más traicionero: no dice qué tipo tiene cada columna, ni qué separador usa, ni cómo se escriben los decimales y las fechas. La biblioteca adivina, y a veces adivina mal. Las opciones clave son `sep` (el separador), `decimal` (el signo decimal), el tipo de cada columna y el formato de las fechas.
- **Excel** (`.xlsx`). Muy usado en las empresas. Se lee con `pd.read_excel` o `pl.read_excel`, que necesitan una biblioteca extra (openpyxl o fastexcel). Hay que decir qué hoja leer y desde qué fila empiezan los datos, porque muchos archivos tienen títulos y notas encima.
- **Parquet**. Un formato binario por columnas, comprimido y con los tipos guardados dentro: una fecha se lee como fecha, sin adivinar. Es el formato estándar de las plataformas de datos. Se lee con `pd.read_parquet` o `pl.read_parquet`. Los detalles de cómo está hecho por dentro están en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html).
- **Bases de datos**. Con una consulta SQL y una conexión: `pd.read_sql` con una conexión de SQLAlchemy o de `sqlite3`, o `pl.read_database`. Cómo funciona SQL por dentro está en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html).

El archivo del Oriente es el ejemplo perfecto de por qué importan las opciones. Leído sin ellas, pandas ve una sola columna llamada `ticket_id;fecha_hora;tienda_id;cliente_id;medio_pago;total`, porque busca comas y no las hay. Con `sep=";"` separa bien las columnas, pero el total `3,20` queda como texto. Con `sep=";"` y `decimal=","`, todo cae en su lugar. Falta la fecha: `01/01/2025` se lee igual en cualquier orden, pero `02/01/2025` es el 2 de enero para nosotros y el 1 de febrero para un programa que espera el orden de Estados Unidos (mes/día/año). Por eso se le da el formato exacto: `format="%d/%m/%Y %H:%M"`.

### Práctica (en la terminal): Lee los archivos de la cadena con pandas y guárdalos en Parquet

Vas a crear el entorno de Python del curso, leer los tres archivos de ventas con las opciones correctas y comparar un CSV con un Parquet. Necesitas los datos del capítulo 01 en `datos-cadena/crudo`. Crea el entorno virtual e instala las bibliotecas (son unos 150 MB; se hace una sola vez):

```
# Windows
cd $HOME\datos-cadena
python -m venv .venv
.venv\Scripts\activate
pip install pandas polars pyarrow duckdb openpyxl

# macOS y Linux
cd ~/datos-cadena
python3 -m venv .venv
source .venv/bin/activate
pip install pandas polars pyarrow duckdb openpyxl
```

1. Guarda este script como `leer.py` en la carpeta `datos-cadena`:

```
"""Lee los tres archivos de ventas de Almacenes Ejemplo, cada uno con sus opciones."""
import time
from pathlib import Path

import pandas as pd

CARPETA = Path.home() / "datos-cadena"
CRUDO = CARPETA / "crudo"

# 1. El archivo del sistema nuevo: basta con la ruta
ventas = pd.read_csv(CRUDO / "ventas.csv")
print("ventas.csv:", ventas.shape)
print(ventas.dtypes, "\n")

# 2. El del Oriente, leído sin opciones: todo cae en una sola columna
mal = pd.read_csv(CRUDO / "ventas_oriente.csv")
print("Oriente sin opciones:", mal.shape, list(mal.columns)[:1])

# 3. El del Oriente, bien leído: separador, coma decimal y fecha día/mes/año
oriente = pd.read_csv(CRUDO / "ventas_oriente.csv", sep=";", decimal=",")
oriente["fecha_hora"] = pd.to_datetime(oriente["fecha_hora"], format="%d/%m/%Y %H:%M")
print("Oriente bien leído:", oriente.shape, oriente["total"].dtype, "\n")

# 4. Juntar los tres archivos con las fechas como fecha de verdad
reenvio = pd.read_csv(CRUDO / "ventas_T09_reenvio.csv")
for df in (ventas, reenvio):
    df["fecha_hora"] = pd.to_datetime(df["fecha_hora"], format="%Y-%m-%d %H:%M")
todas = pd.concat([ventas, oriente, reenvio], ignore_index=True)
print("Todas las ventas:", todas.shape)
print(todas.dtypes, "\n")

# 5. Guardar en Parquet y comparar tamaño y tiempo de lectura con el CSV
todas.to_parquet(CARPETA / "ventas_todas.parquet")
todas.to_csv(CARPETA / "ventas_todas.csv", index=False)
for nombre in ("ventas_todas.csv", "ventas_todas.parquet"):
    ruta = CARPETA / nombre
    inicio = time.perf_counter()
    df = pd.read_parquet(ruta) if nombre.endswith(".parquet") else pd.read_csv(ruta)
    ms = (time.perf_counter() - inicio) * 1000
    print(f"{nombre:<22} {ruta.stat().st_size / 1e6:6.1f} MB  {ms:7.0f} ms  fecha_hora: {df['fecha_hora'].dtype}")
```

2. Córrelo con el entorno activado:

```
# Windows
python leer.py

# macOS y Linux
python3 leer.py
```

3. Mira los tipos de `ventas.csv` y luego los de la tabla juntada. ¿Qué columna cambió de tipo?
4. Compara las dos últimas líneas: tamaño en disco y tipo de `fecha_hora` al volver a leer.

**Qué observar:** `ventas.csv` tiene 158.690 filas y 6 columnas, y `fecha_hora` sale como texto (`str`): el CSV no guarda tipos. `cliente_id` sale como decimal (`float64`) porque tiene vacíos. El Oriente sin opciones queda en una sola columna; bien leído, `total` es `float64`. La tabla juntada tiene 197.622 filas y `fecha_hora` ya es `datetime64`. El CSV guardado pesa unos 10 MB y el Parquet unos 3 MB, y al releerlo el Parquet devuelve la fecha como fecha, mientras que el CSV la devuelve otra vez como texto. Los tiempos dependen de tu equipo; con este tamaño son parecidos, y la diferencia crece con archivos grandes.

## Seleccionar, filtrar, ordenar y crear columnas

Con la tabla cargada, el trabajo diario se reduce a cinco operaciones que se combinan: elegir columnas, elegir filas, ordenar, crear columnas nuevas y resumir. Las dos bibliotecas las hacen todas, con estilos distintos.

> **Imagínalo así.** Piensa en un fichero de tarjetas de clientes. Seleccionar es tapar con la mano todo menos dos datos de cada tarjeta. Filtrar es sacar solo las tarjetas que cumplen una condición. Ordenar es barajarlas por apellido. Crear una columna es escribir en cada tarjeta un dato calculado a partir de los otros, como la edad a partir de la fecha de nacimiento.

| Operación | pandas | Polars |
|---|---|---|
| Seleccionar columnas | `ventas[["tienda_id", "total"]]` | `ventas.select("tienda_id", "total")` |
| Filtrar filas | `ventas[ventas["total"] > 30]` | `ventas.filter(pl.col("total") > 30)` |
| Ordenar | `ventas.sort_values("total", ascending=False)` | `ventas.sort("total", descending=True)` |
| Crear columnas | `ventas.assign(con_iva=ventas["total"] * 1.12)` | `ventas.with_columns(con_iva=pl.col("total") * 1.12)` |
| Agrupar y resumir | `ventas.groupby("tienda_id")["total"].sum()` | `ventas.group_by("tienda_id").agg(pl.col("total").sum())` |

Para filtrar, las dos usan una **máscara booleana** (*boolean mask*): una columna de verdadero o falso, una por fila, que dice qué filas se quedan. `ventas["total"] > 30` no es una pregunta sobre un número; es una operación sobre toda la columna que devuelve 240 verdaderos o falsos de una vez. Varias condiciones se combinan con `&` (y), `|` (o) y `~` (no), cada una entre paréntesis. Usar `and` u `or` de Python da error, porque esas palabras esperan un solo verdadero o falso, no una columna entera.

En pandas, el índice añade dos formas de seleccionar: `.loc[]` busca por etiqueta (filas y columnas por nombre) y `.iloc[]` por posición (la fila número 3, la columna número 0). En Polars no existen: se filtra por columnas.

Hay una diferencia de estilo importante. En Polars, todo lo que va dentro de `select`, `filter` o `with_columns` es una **expresión** (*expression*): una descripción de un cálculo sobre columnas, como `pl.col("total") * 1.12`, que todavía no se ejecutó. Las expresiones se pueden guardar, combinar y reutilizar, y Polars decide cómo calcularlas de la forma más eficiente. pandas, en cambio, calcula cada paso en el momento.

> **Laboratorio interactivo: Operaciones sobre las ventas de la cadena, con el código y la tabla lado a lado**
>
> Elige una operación y una biblioteca: verás el código y la tabla que produce, con 240 tickets de octubre de 2026. Pulsa «Cargar Python» para ejecutar el código en tu navegador; después, cámbialo y vuelve a ejecutarlo. Prueba a filtrar los tickets de otra tienda o a ordenar por fecha. Si cambias a Polars después de cargar, se descargan unos 18 MB más.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/02-datos-tabulares.html#02-lab-1

> **En la práctica.** **Un cuaderno, no un archivo suelto.** Mariana trabaja estas operaciones en un **cuaderno de Jupyter** (*Jupyter notebook*): un documento donde se mezclan celdas de código, sus resultados y texto. Ve cada tabla apenas la produce y puede volver atrás. Pero cuando un paso queda firme, lo pasa a un script como `leer.py`, que corre de principio a fin sin depender del orden en que ejecutó las celdas. El cuaderno es para explorar; el script, para repetir.

## Operaciones vectorizadas frente a bucles

Quien viene de aprender Python con listas tiende a escribir así: «para cada fila, toma el total, multiplícalo por 1,12 y guárdalo». Funciona, pero con tablas grandes es muy lento. La forma de pandas y Polars es decir «multiplica la columna total por 1,12», y dejar que la biblioteca lo haga.

> **Imagínalo así.** En la caja del supermercado, imagina que la cajera pesa cada naranja por separado: la toma, la pone en la balanza, anota el peso y la deja en la bolsa. Con una bolsa de veinte naranjas tarda un minuto. Si pone la bolsa entera en la balanza, tarda un segundo. La vectorización es pesar la bolsa: una sola operación para todos los valores.

A una operación sobre la columna entera se le llama **vectorizada** (*vectorized*). Es más rápida por tres razones:

1. **Corre en código compilado.** El bucle de Python decide en cada vuelta qué tipo tiene el valor, busca la operación y guarda el resultado en un objeto nuevo. La operación vectorizada hace el bucle en C o en Rust, sobre un bloque de memoria donde todos los valores son del mismo tipo.
2. **Aprovecha el procesador.** Los procesadores modernos tienen instrucciones **SIMD** (*Single Instruction, Multiple Data*, una instrucción, muchos datos) que multiplican varios números a la vez.
3. **Evita traer cada valor a Python.** Leer `total.iloc[i]` en cada vuelta convierte un número de la tabla en un objeto de Python, y esa conversión cuesta más que la multiplicación misma.

La diferencia no es pequeña. Con 50.000 tickets, recorrer la columna fila por fila tarda alrededor de un segundo, y multiplicar la columna entera, menos de un milisegundo. Hay un caso intermedio: `apply`, que aplica una función de Python a cada valor. Parece vectorizado porque se escribe en una línea, pero por dentro es un bucle de Python.

> **Laboratorio interactivo: Un bucle frente a una operación vectorizada: el tiempo medido en la página**
>
> Elige cuántos tickets usar y compara cuatro formas de agregar un 12 % al total: un bucle fila por fila, un bucle sobre una lista, `apply` y la operación vectorizada. Antes de cargar Python ves tiempos de referencia; después, pulsa «Medir en mi navegador» y compara con tu equipo. Fíjate en cuánto crece cada barra al pasar de 50.000 a 200.000 tickets.
>
> Escala logarítmica: cada tramo igual de barra multiplica el tiempo por diez. Así caben en el mismo gráfico milisegundos y segundos.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/02-datos-tabulares.html#02-lab-2

La regla práctica: si estás escribiendo un `for` sobre las filas de una tabla, casi siempre hay una operación de pandas o de Polars que hace lo mismo en una línea. Las funciones de texto (`.str`), de fechas (`.dt`) y las condiciones (`np.where` en pandas, `pl.when` en Polars) cubren la mayoría de los casos.

## Polars: expresiones, evaluación perezosa y paralelismo

Polars nació en 2020, escrito en el lenguaje Rust por Ritchie Vink, con una idea: rehacer la tabla de datos aprovechando lo que se aprendió de las bases de datos analíticas. Tiene tres ideas que lo hacen rápido.

> **Imagínalo así.** Si le pides a alguien que vaya al supermercado por leche, después por pan y después por huevos, irá tres veces. Si le das la lista completa antes de salir, hará un solo viaje, ordenará el recorrido por pasillos y no cargará nada que no esté en la lista. La evaluación perezosa es darle a Polars la lista completa antes de que salga.

**Expresiones.** Ya las viste: `pl.col("total") * 1.12` describe un cálculo sin hacerlo. Como Polars recibe la descripción y no el resultado, puede decidir cómo ejecutarla.

**Evaluación perezosa** (*lazy evaluation*). En el modo inmediato (*eager*), cada línea se ejecuta al momento, como en pandas. En el modo perezoso, empiezas con `pl.scan_csv` o `pl.scan_parquet` (o con `.lazy()` sobre una tabla ya cargada), encadenas pasos y nada se ejecuta hasta llamar a `.collect()`. Entre medio, Polars arma un **plan de consulta** (*query plan*) y lo optimiza. Dos optimizaciones importantes:

- **Empujar el filtro hacia la lectura** (*predicate pushdown*): si al final solo quieres octubre, Polars filtra mientras lee el archivo, no después de cargarlo entero.
- **Leer solo las columnas necesarias** (*projection pushdown*): si la consulta usa tres columnas de seis, las otras tres no se leen.

Con `.explain()` ves el plan antes de ejecutarlo. Es una idea que viene de las bases de datos: SQL siempre funcionó así.

**Paralelismo** (*parallelism*). Polars reparte el trabajo entre todos los núcleos del procesador: un equipo con ocho núcleos agrupa ocho pedazos de la tabla a la vez. pandas usa casi siempre uno solo. En los laboratorios de esta página no se nota, porque Python en el navegador trabaja con un solo hilo; en tu computador, sí.

*Diagrama: **Lo que hace Polars con una consulta perezosa.** Arriba, la consulta tal como la escribiste: leer el archivo, unir con tiendas, filtrar octubre, quedarse con las columnas que usa y agrupar por región. En el centro, el plan que arma Polars antes de ejecutar: el filtro de fecha y la selección de columnas bajan hasta la lectura del archivo (flechas moradas). Abajo, lo que se lee del disco en cada caso: el archivo entero en la versión inmediata y solo las filas de octubre y cuatro columnas en la perezosa.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/02-datos-tabulares.html#02-diagrama-2))

¿Significa esto que pandas quedó viejo? No. pandas tiene quince años de bibliotecas construidas encima (de gráficos, de estadística, de aprendizaje automático), casi todos los ejemplos de internet lo usan y para tablas de miles o cientos de miles de filas es más que suficiente. Polars brilla con millones de filas y en procesos que se repiten. Muchos equipos usan los dos: Polars para preparar los datos pesados y pandas para el análisis final. Pasar de uno al otro es una línea: `df.to_pandas()` o `pl.from_pandas(df)`.

## La misma consulta en pandas, Polars y SQL

Para cerrar, Mariana responde la primera pregunta descriptiva del análisis, cuántos tickets y cuántas ventas tuvo cada región en octubre de 2026, de tres formas. La tercera usa **SQL** (*Structured Query Language*, lenguaje de consulta estructurado) con **DuckDB**, una base de datos analítica que se instala con `pip`, no necesita servidor y consulta directamente archivos Parquet, CSV o tablas de pandas y Polars.

*Diagrama: **Una pregunta, tres idiomas.** Cada columna es la misma consulta escrita en pandas, en Polars y en SQL con DuckDB. Las filas alinean los pasos equivalentes con el mismo color: leer (ámbar), filtrar octubre, unir con las tiendas, agrupar por región y ordenar. Abajo, el resultado, idéntico en los tres. Fíjate en el orden: en SQL el filtro va después de unir porque así se escribe, pero el motor decide el orden real, como en el plan de Polars.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/02-datos-tabulares.html#02-diagrama-3))

### Práctica (en la terminal): Escribe la misma consulta en pandas, Polars y DuckDB

Vas a calcular las ventas de octubre de 2026 por región de tres formas y comparar resultados y tiempos. Necesitas `ventas_todas.parquet`, que crea la práctica anterior, y el entorno activado.

1. Guarda este script como `consulta.py` en la carpeta `datos-cadena`:

```
"""La misma consulta en pandas, Polars y DuckDB: ventas por región en octubre de 2026."""
import time
from pathlib import Path

import duckdb
import pandas as pd
import polars as pl

CARPETA = Path.home() / "datos-cadena"
pl.Config.set_ascii_tables(True)  # tablas legibles en cualquier terminal
VENTAS, TIENDAS = CARPETA / "ventas_todas.parquet", CARPETA / "crudo" / "tiendas.csv"

def con_pandas():
    v = pd.read_parquet(VENTAS)
    t = pd.read_csv(TIENDAS)
    octubre = v[(v["fecha_hora"] >= "2026-10-01") & (v["fecha_hora"] < "2026-11-01")]
    return (octubre.merge(t, on="tienda_id")
                   .groupby("region", as_index=False)
                   .agg(tickets=("ticket_id", "count"), ventas=("total", "sum"))
                   .sort_values("ventas", ascending=False))

def con_polars():
    t = pl.read_csv(TIENDAS)
    return (pl.scan_parquet(VENTAS)
              .filter(pl.col("fecha_hora").is_between(pl.datetime(2026, 10, 1), pl.datetime(2026, 11, 1),
                                                      closed="left"))
              .join(t.lazy(), on="tienda_id")
              .group_by("region")
              .agg(tickets=pl.col("ticket_id").count(), ventas=pl.col("total").sum())
              .sort("ventas", descending=True)
              .collect())

def con_duckdb():
    return duckdb.sql(f"""
        SELECT t.region, COUNT(v.ticket_id) AS tickets, SUM(v.total) AS ventas
        FROM '{VENTAS.as_posix()}' AS v
        JOIN read_csv('{TIENDAS.as_posix()}') AS t USING (tienda_id)
        WHERE v.fecha_hora >= '2026-10-01' AND v.fecha_hora < '2026-11-01'
        GROUP BY t.region
        ORDER BY ventas DESC""").df()

for nombre, funcion in (("pandas", con_pandas), ("Polars", con_polars), ("DuckDB", con_duckdb)):
    inicio = time.perf_counter()
    resultado = funcion()
    ms = (time.perf_counter() - inicio) * 1000
    print(f"--- {nombre} ({ms:.0f} ms)")
    print(resultado, "\n")
```

2. Córrelo:

```
# Windows
python consulta.py

# macOS y Linux
python3 consulta.py
```

3. Compara las tres tablas fila por fila. Después cambia el mes a septiembre en las tres funciones y vuelve a correr.

**Qué observar:** las tres dan lo mismo: el Norte con 3.042 tickets y unos US$ 51.546, y el Sur al final con 1.759 tickets y unos US$ 24.636. Los tiempos son de decenas o cientos de milisegundos y cambian de una corrida a otra; la primera consulta de DuckDB suele tardar más porque arranca el motor. Estas cifras todavía no son las definitivas: los datos tienen duplicados, totales vacíos y errores de digitación que el capítulo 03 limpia, y entonces el Norte de octubre sube a US$ 51.800,30.

No hay una respuesta única sobre cuál usar. SQL es el idioma común con las bases de datos y con quien no programa en Python. pandas es el más conocido y el que más bibliotecas acepta. Polars es el más rápido con datos grandes y el que obliga a pensar en expresiones. Lo que vale la pena aprender es la forma de pensar que comparten: operaciones sobre columnas enteras, encadenadas, que describen qué resultado quieres y no cómo recorrer las filas para conseguirlo.

## La idea clave

Una tabla de datos tiene filas que son casos, columnas que son variables y un tipo por columna; pandas agrega un índice y Polars no. Los formatos se leen con funciones parecidas, pero un CSV hay que leerlo con sus opciones (separador, decimal, fechas), mientras que Parquet guarda los tipos. Seleccionar, filtrar, ordenar, crear columnas y resumir son operaciones sobre columnas enteras: vectorizadas, son cientos de veces más rápidas que un bucle. Polars agrega expresiones, un plan optimizado en modo perezoso y trabajo en paralelo. La misma consulta se puede escribir en pandas, en Polars o en SQL con DuckDB, y el resultado es el mismo.

## Pruébate

### Pruébate

- **¿Por qué `fecha_hora` aparece como texto al leer `ventas.csv` y como fecha al leer el Parquet?**
  Respuesta: Porque el CSV es texto plano y no guarda tipos: la biblioteca no convierte la fecha si no se le pide. El Parquet guarda el tipo de cada columna dentro del archivo.
- **¿Qué opciones hacen falta para leer bien `ventas_oriente.csv`?**
  Respuesta: El separador `sep=";"`, el signo decimal `decimal=","` y convertir la fecha con el formato día/mes/año (`format="%d/%m/%Y %H:%M"`).
- **¿Por qué `ventas[(ventas["total"] > 30) and (ventas["tienda_id"] == "T07")]` da error?**
  Respuesta: Porque `and` espera un solo verdadero o falso y las condiciones son columnas enteras. Se combinan con `&`, cada una entre paréntesis.
- **¿Por qué multiplicar una columna entera es mucho más rápido que un bucle sobre sus filas?**
  Respuesta: Porque la operación vectorizada corre en código compilado sobre un bloque de memoria del mismo tipo, aprovecha instrucciones del procesador y no convierte cada valor en un objeto de Python.
- **¿Qué gana Polars al leer con `scan_parquet` en lugar de `read_parquet` si la consulta filtra octubre y usa tres columnas?**
  Respuesta: Con la evaluación perezosa arma un plan y lo optimiza: filtra mientras lee y solo lee las columnas necesarias, en vez de cargar el archivo entero.
- **¿Qué es una expresión en Polars?**
  Respuesta: La descripción de un cálculo sobre columnas, como `pl.col("total") * 1.12`, que no se ejecuta en el momento: Polars la recibe y decide cómo calcularla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la codificación de caracteres UTF-8 y qué pasa cuando un CSV se guarda en otra, como Latin-1 o Windows-1252?
   Pista: busca «mojibake» y el parámetro `encoding` de `read_csv`.
2. ¿Qué es el *copy-on-write* de pandas 3 y por qué cambió la forma de modificar una tabla?
3. ¿Qué es Apache Arrow y cómo permite que pandas, Polars y DuckDB se pasen tablas sin copiarlas?
   Pista: busca «zero-copy» y «Arrow columnar format».
4. ¿Qué es la memoria caché del procesador y por qué recorrer un bloque continuo de memoria es más rápido que saltar de objeto en objeto?
5. ¿Cómo funciona Pyodide para ejecutar Python dentro del navegador?
   Pista: busca «WebAssembly» y «Emscripten».

## Para saber más

### Para saber más

- [pandas: 10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) · la introducción oficial, en inglés
- [Polars user guide](https://docs.pola.rs/user-guide/getting-started/) · la guía oficial, con expresiones y modo perezoso, en inglés
- [DuckDB: Python API](https://duckdb.org/docs/stable/clients/python/overview) · consultar tablas de pandas y Polars con SQL, en inglés
- [Pyodide](https://pyodide.org/en/stable/) · Python en el navegador, en inglés

---

# Limpieza: faltantes, duplicados, tipos y atípicos

*Los datos reales llegan sucios: archivos con formatos distintos, filas repetidas, valores vacíos, categorías escritas de mil formas y números imposibles. Este capítulo enseña a detectar cada problema, decidir qué hacer con él y dejar esa decisión escrita en código, para que cualquiera pueda repetir la limpieza y llegar a las mismas cifras.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/03-limpieza.html.

## Datos ordenados (*tidy data*): una variable por columna, una observación por fila

Hernán Ibáñez, el gerente regional del Sur, le manda a Mariana su propia planilla «para ahorrarle trabajo»: una fila por tienda y una columna por mes, con las ventas en cada casilla. Es cómoda para leer en una reunión. Para analizar, es un problema: para saber qué mes vendió más hay que comparar columnas, para agregar abril hay que agregar una columna, y la palabra «mes» no aparece en ningún lado, porque está escondida en los títulos.

> **Imagínalo así.** Una biblioteca puede ordenar los libros por color del lomo: queda preciosa, pero encontrar un libro es imposible. Ordenarlos por autor y título es menos lindo y mucho más útil, porque cualquier persona sabe dónde buscar. Los datos ordenados son la biblioteca por autor: una convención aburrida que hace que todo lo demás funcione.

En 2014, Hadley Wickham publicó un artículo que puso nombre a esa convención: **datos ordenados** (*tidy data*). Tiene tres reglas:

1. Cada **variable** es una columna.
2. Cada **observación** es una fila.
3. Cada tipo de unidad de observación es una tabla (los tickets en una, las tiendas en otra).

La planilla de Hernán rompe la primera regla: el mes es una variable, pero está repartido en los nombres de las columnas. Ordenada, tiene tres columnas (`tienda_id`, `mes`, `ventas`) y una fila por tienda y mes. Se ve más larga y menos elegante, pero ahora filtrar un mes es filtrar una columna, graficar es una línea de código y agregar abril es agregar filas. A la planilla de Hernán se le llama **formato ancho** (*wide format*) y a la ordenada, **formato largo** (*long format*). Pasar de una a otra se hace con `melt` y `pivot` en pandas, o `unpivot` y `pivot` en Polars, y es parte del capítulo 04.

Los archivos de las cajas ya vienen casi ordenados: una fila por ticket y una columna por variable. Su suciedad es de otro tipo, y ocupa el resto del capítulo.

*Diagrama: **La planilla de Hernán, desordenada y ordenada.** A la izquierda, en formato ancho: una fila por tienda y una columna por mes; la variable «mes» está escondida en los títulos (en rojo). A la derecha, la misma información en formato largo: tres columnas y una fila por tienda y mes. La flecha `melt` pasa de una forma a la otra. Abajo, las tres reglas de los datos ordenados.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/03-limpieza.html#03-diagrama-1))

## Tipos equivocados: fechas como texto, números con comas, categorías mal escritas

El primer síntoma de datos sucios aparece al mirar los tipos con `df.dtypes`. Una columna que debería ser número sale como texto, o una fecha sale como texto. La biblioteca no se equivocó: adivinó a partir de lo que había, y lo que había no era limpio.

> **Imagínalo así.** Si en un formulario de edad alguien escribe «treinta y dos», la persona que tabula no puede sumarlo con los «32» de los demás hasta traducirlo. Una sola casilla escrita distinto convierte toda la columna en texto, porque la computadora no puede guardar números y palabras mezclados en una columna de números.

Los tres casos más comunes, todos presentes en los archivos de la cadena:

- **Fechas como texto.** En un CSV, `2026-10-14 19:32` es una cadena de caracteres. Para restar fechas, agrupar por mes o filtrar un rango hay que convertirla: `pd.to_datetime(col, format="%Y-%m-%d %H:%M")` en pandas, `pl.col(...).str.to_datetime("%Y-%m-%d %H:%M")` en Polars. Dar el formato explícito es más rápido y evita que la biblioteca confunda día y mes. Si alguna fila no cumple el formato, la conversión falla y te avisa: mejor un error ahora que una fecha equivocada después.
- **Números con comas.** El Oriente escribe `3,20`. Leído sin `decimal=","`, la columna queda como texto. Si ya está leída, se arregla con `str.replace(",", ".")` y luego `pd.to_numeric(col, errors="coerce")`, que convierte lo que puede y deja vacío lo que no: conviene contar esos vacíos para no perder datos en silencio. Otras variantes del mismo problema son los símbolos de moneda (`US$ 3,20`), los puntos de miles y los espacios.
- **Categorías mal escritas.** El medio de pago aparece de 20 formas distintas para 3 valores reales: `tarjeta`, `Tarjeta`, `TARJETA`, `tarjeta ` (con un espacio al final, invisible), `transf.`… Para la computadora son 20 categorías. La receta: quitar espacios (`str.strip()`), pasar a minúsculas (`str.lower()`) y unificar las abreviaturas con un diccionario de reemplazos. En productos pasa lo mismo: `Lacteos` sin tilde y `bebidas` en minúscula.

Después de convertir, una categoría limpia conviene guardarla con el tipo **categórico** (*categorical*, `category` en pandas, `Categorical` o `Enum` en Polars): ocupa menos memoria y rechaza valores que no estén en la lista.

## Valores faltantes: por qué faltan y qué hacer con ellos

Un **valor faltante** (*missing value*) es una casilla sin dato. pandas lo muestra como `NaN` (*not a number*, no es un número) o `NA`, y Polars como `null`. Antes de decidir qué hacer con él, hay que preguntarse por qué falta, porque la respuesta cambia la decisión.

> **Imagínalo así.** En una encuesta de salud, algunas personas no contestan cuánto pesan. Si la pregunta se perdió porque se cayó el sistema, da igual quién no contestó. Si no contestaron más las personas de un barrio, porque allí la encuesta se hizo con prisa, el promedio queda torcido hacia los otros barrios. Y si no contestaron justo las que más pesan, por vergüenza, el promedio miente en la dirección exacta que importa.

El estadístico Donald Rubin clasificó los faltantes en tres tipos en 1976:

- **Faltante completamente al azar** (MCAR, *missing completely at random*): que falte no tiene relación con nada. Un ticket cuyo total se perdió por una falla de la caja.
- **Faltante al azar** (MAR, *missing at random*): que falte depende de otra variable que sí conoces. En la cadena, la fecha de nacimiento de los socios falta en el 19,6 % de los inscritos en tiendas express y solo en el 8,6 % de los inscritos en tiendas grandes, quizás porque en las express la inscripción se hace de pie en la caja.
- **Faltante no al azar** (MNAR, *missing not at random*): que falte depende del propio valor que falta. Las personas mayores que prefieren no dar su edad.

Además, hay faltantes que no son faltantes. El 38 % de los tickets no tiene `cliente_id`: no es un error, es una compra sin tarjeta del Club. Llenarlo con algo sería inventar socios. Y hay faltantes disfrazados de dato: 30 socios tienen como fecha de nacimiento el 1 de enero de 1900, un **valor centinela** (*sentinel value*) que el sistema pone cuando el campo es obligatorio y nadie sabe qué escribir. Si no se convierte en vacío, la cadena tiene 30 socios de 126 años.

Qué hacer depende del caso:

1. **Recuperar** el valor de otra fuente. Es lo mejor cuando se puede: los 835 totales vacíos se recalculan con el detalle de cada ticket, que viene de otro sistema.
2. **Dejarlo vacío** y excluirlo solo de los cálculos que lo necesitan. pandas y Polars ignoran los vacíos al sumar o promediar, pero hay que saber cuántos se ignoraron.
3. **Imputar** (*impute*): reemplazarlo por un valor estimado, como la media, la mediana, la media de su grupo o un valor sorteado de los datos que hay. Cada método tiene un costo en la distribución.
4. **Marcarlo**: agregar una columna que diga «este valor fue imputado», para que cualquier análisis posterior pueda separarlo.

*Diagrama: **Qué hacer con un valor faltante.** Se lee de arriba hacia abajo, como un árbol de decisiones. La primera pregunta es si de verdad falta (el ticket anónimo no falta: es un dato) o si es un centinela disfrazado. La segunda, si se puede recuperar de otra fuente. La tercera, si el análisis lo necesita. Solo al final aparece imputar, y siempre con una marca. En cada hoja, el ejemplo de Almacenes Ejemplo que cae ahí.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/03-limpieza.html#03-diagrama-2))

> **Laboratorio interactivo: Imputar faltantes con la media, la mediana o un grupo: el efecto sobre la distribución**
>
> El histograma muestra la edad de los 6.015 socios del Club. Elige qué hacer con las 755 fechas vacías y las 30 de 1900, y mira qué pasa con la forma de la distribución, la media y la desviación estándar. Las edades inventadas se pintan de rojo. Empieza por «No hacer nada» y fíjate en la barra de la derecha.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/03-limpieza.html#03-lab-2

## Duplicados exactos y aproximados

Un **duplicado** (*duplicate*) es una observación que aparece más de una vez. Inflan conteos y sumas sin que nada se vea raro a simple vista.

> **Imagínalo así.** Si en una fiesta cuentas a los invitados mirando la lista de confirmaciones, y alguien confirmó dos veces (una por correo y otra por mensaje), vas a comprar comida para una persona que no existe. Si confirmó como «Ma. José» y como «María José Pérez», ni siquiera vas a notar que es la misma.

Los **duplicados exactos** son filas idénticas en todas sus columnas. En la cadena hay 46: las cajas de T02 y T05 mandaron dos veces el lote de un día. Se detectan con `df.duplicated()` y se quitan con `df.drop_duplicates()` en pandas, o `df.is_duplicated()` y `df.unique()` en Polars. Antes de quitarlos, conviene mirarlos: si dos filas tienen el mismo `ticket_id` pero distinto total, no es un duplicado sino un conflicto, y hay que averiguar cuál es la buena. Por eso el script de limpieza comprueba, después de quitar los exactos, que cada `ticket_id` aparezca una sola vez.

Los **duplicados aproximados** (*near duplicates*) son la misma entidad escrita distinto. En `clientes.csv` hay 15 personas inscritas dos veces, con otro `cliente_id` y el nombre en mayúsculas, sin tildes o con doble espacio, pero con el mismo correo. Se buscan en tres pasos:

1. **Normalizar** las columnas que identifican a la persona: minúsculas, sin tildes, sin espacios dobles.
2. **Comparar** por una llave que debería ser única, como el correo, o por **similitud de texto** (*fuzzy matching*) cuando no hay llave: la distancia de Levenshtein cuenta cuántas letras hay que cambiar para pasar de un nombre al otro, y bibliotecas como `difflib` (incluida en Python) o RapidFuzz la calculan.
3. **Decidir** con criterio: dos «Rosa Méndez» de la misma tienda pueden ser la misma persona o dos vecinas. Por eso los duplicados aproximados se marcan para revisarlos, no se borran solos.

Los 25 socios que aparecen dos veces de forma exacta en `clientes.csv` tienen una consecuencia que se verá en el capítulo 04: al unir las ventas con los clientes, cada compra de esos socios se cuenta dos veces.

## Valores atípicos: error o hallazgo

Un **valor atípico** (*outlier*) es uno que se aleja mucho del resto. En las ventas de la cadena, el ticket típico vale entre US$ 6 y US$ 21, y en los archivos crudos hay 14 tickets de más de US$ 400. Algunos son errores y otros son las compras más interesantes del año. La limpieza consiste en distinguirlos, no en borrarlos.

> **Imagínalo así.** Un termómetro de una casa marca 85 grados una mañana. Puede ser que el sensor se rompió, o que hubo un incendio en la cocina. Borrar la lectura «porque es rara» es lo peor que se puede hacer en los dos casos: en el primero pierdes la pista de un sensor roto, y en el segundo, la de un incendio.

Para detectar candidatos hay reglas simples. La más usada es la del **rango intercuartílico** (IQR, *interquartile range*): se calcula la distancia entre el percentil 25 (US$ 6,42 en los datos limpios) y el percentil 75 (US$ 20,87), y se marca todo lo que queda a más de 1,5 veces esa distancia por encima del percentil 75, es decir, más de US$ 42,55. La regla marca 7.580 tickets. Casi todos son compras grandes normales de los sábados: la regla sirve para revisar, no para decidir. Con un umbral de 3 veces quedan 631.

Lo que decide es el contexto. En la cadena hay dos grupos en la cola:

- **12 errores de digitación**: totales como US$ 2.545,00 en un ticket cuyas líneas suman US$ 25,45. El total es exactamente cien veces la suma del detalle: se perdió el punto decimal. Se corrigen con el detalle.
- **6 compras grandes de verdad**, de US$ 228,80 a US$ 430,41: eventos y empresas que compraron gaseosas, papas fritas y agua por cajas. Su detalle cuadra con el total. Se quedan, y quizás merecen una conversación con Verónica Peña, la jefa de mercadeo: ¿hay un negocio de ventas a empresas que nadie está atendiendo?

> **Un caso real.** **El agujero de ozono que el software descartaba.** En 1985, científicos británicos publicaron mediciones desde la Antártida que mostraban una caída enorme del ozono en primavera. Los satélites de la NASA llevaban años midiendo lo mismo, pero el procesamiento automático marcaba como sospechosos los valores muy bajos, y nadie los había mirado con atención hasta entonces. Cuando se revisaron los datos, el agujero estaba ahí desde hacía años. Se suele contar como «el software los borró», y la historia real es más matizada; la lección es la misma: un atípico marcado es una pregunta, no un error para tirar.

## Un registro de limpieza reproducible

Mariana limpió los datos. Lorena le pregunta: «¿Por qué tu total de ventas es distinto del que me mandó Beatriz?». Si la limpieza se hizo a mano en una hoja de cálculo, borrando filas y corrigiendo casillas, no hay forma de responder. Si se hizo con un script que deja registro, la respuesta está en una tabla.

> **Imagínalo así.** Un buen cocinero de restaurante no improvisa el plato cada noche: tiene una receta escrita, con cantidades y pasos, que cualquier otro cocinero puede seguir y obtener el mismo resultado. Si un cliente se queja, se revisa la receta, no la memoria del cocinero.

Una limpieza **reproducible** (*reproducible*) cumple cuatro reglas:

1. **Los datos crudos no se tocan nunca.** Viven en `crudo/` y nadie los edita. Si mañana descubres un error en la limpieza, vuelves a empezar desde ellos.
2. **Cada paso es código.** Ninguna corrección a mano: si un valor se cambia, hay una línea que dice cuál, por qué y cómo se detectó.
3. **Cada paso deja registro**: cuántas filas había antes y después, y cuánto sumaba el total antes y después. Así se ve qué decisión movió cada cifra.
4. **El resultado se guarda aparte**, en `limpio/`, en un formato que conserve los tipos, como Parquet.

El script además verifica sus supuestos con `assert`: después de quitar duplicados, cada `ticket_id` debe ser único; después de corregir, cada total debe cuadrar con su detalle. Si algún día llega un archivo con un problema nuevo, el script se detiene y avisa, en lugar de producir cifras equivocadas en silencio.

*Diagrama: **El camino de los datos en la limpieza.** A la izquierda, la carpeta `crudo/` con los ocho archivos tal como llegan, de solo lectura (candado). En el centro, `limpieza.py` con sus seis pasos en verde, cada uno con lo que hace y cuánto cambia la suma de las ventas. A la derecha, la carpeta `limpio/` con los archivos Parquet que usan los capítulos siguientes y, debajo, el registro de limpieza. La flecha de vuelta indica que, si algo cambia, se corre todo de nuevo desde `crudo/`.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/03-limpieza.html#03-diagrama-3))

> **Laboratorio interactivo: Limpia el archivo de ventas paso a paso y mira cómo cambia el total**
>
> Elige hasta qué paso limpiar: el script se arma solo y el registro muestra filas y suma después de cada paso, con una muestra de 150 tickets. Debajo están las cifras de los archivos completos. Pulsa «Cargar Python» para ejecutar el script en tu navegador; después, comenta un paso con `#` o cambia una regla y mira cómo cambia el registro.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/03-limpieza.html#03-lab-1

### Práctica (en la terminal): Escribe el script de limpieza de la cadena y revisa su registro

Vas a limpiar los ocho archivos de una vez, guardar el resultado en `limpio/` y leer el registro. Necesitas los datos del capítulo 01 y el entorno del capítulo 02 activado. Los capítulos siguientes parten de `limpio/`.

1. Guarda este script como `limpieza.py` en la carpeta `datos-cadena`:

```
"""Limpia los archivos de Almacenes Ejemplo: lee crudo/, escribe limpio/ y deja un registro.

Nunca modifica crudo/. Cada paso anota cuántas filas y cuánto suma el total antes y
después, para que cualquiera pueda revisar qué decisión movió cada cifra.
"""
from pathlib import Path

import pandas as pd

CARPETA = Path.home() / "datos-cadena"
CRUDO, LIMPIO = CARPETA / "crudo", CARPETA / "limpio"
LIMPIO.mkdir(exist_ok=True)
registro = []

def anotar(paso, antes, despues, nota):
    registro.append({"paso": paso, "filas_antes": len(antes), "filas_despues": len(despues),
                     "suma_antes": round(antes["total"].sum(), 2), "suma_despues": round(despues["total"].sum(), 2),
                     "nota": nota})
    print(f"{paso:<34} {len(antes):>8,} -> {len(despues):>8,} filas   "
          f"suma {antes['total'].sum():>14,.2f} -> {despues['total'].sum():>14,.2f}")

# 1. Leer los tres archivos de ventas, cada uno con su formato
nuevo = pd.read_csv(CRUDO / "ventas.csv")
oriente = pd.read_csv(CRUDO / "ventas_oriente.csv", sep=";", decimal=",")
reenvio = pd.read_csv(CRUDO / "ventas_T09_reenvio.csv")
nuevo["fecha_hora"] = pd.to_datetime(nuevo["fecha_hora"], format="%Y-%m-%d %H:%M")
reenvio["fecha_hora"] = pd.to_datetime(reenvio["fecha_hora"], format="%Y-%m-%d %H:%M")
oriente["fecha_hora"] = pd.to_datetime(oriente["fecha_hora"], format="%d/%m/%Y %H:%M")
v = pd.concat([nuevo, oriente], ignore_index=True)
anotar("1. ventas.csv + Oriente", nuevo, v, "Oriente leído con sep=';', decimal=',' y fecha día/mes/año")
antes, v = v, pd.concat([v, reenvio], ignore_index=True)
anotar("2. + reenvío de T09", antes, v, "123 tickets de T09 del 8 al 16 de septiembre de 2026")

# 3. Duplicados exactos: la misma fila dos veces
antes, v = v, v.drop_duplicates()
anotar("3. quitar duplicados exactos", antes, v, "lotes reenviados por las cajas de T02 y T05")
assert v["ticket_id"].is_unique, "quedan tickets repetidos con datos distintos: revisar a mano"

# 4 y 5. El total se valida contra el detalle (que viene de otro sistema)
detalle = pd.read_csv(CRUDO / "detalle.csv")
suma_detalle = (detalle["cantidad"] * detalle["precio_unitario"]).groupby(detalle["ticket_id"]).sum().round(2)
v["total_detalle"] = v["ticket_id"].map(suma_detalle)
x100 = (v["total"] - v["total_detalle"] * 100).abs() < 0.05
antes = v.copy()
v.loc[x100, "total"] = v.loc[x100, "total_detalle"]
anotar("4. corregir totales ×100", antes, v, f"{x100.sum()} totales con el punto decimal perdido")
vacio = v["total"].isna()
antes = v.copy()
v.loc[vacio, "total"] = v.loc[vacio, "total_detalle"]
anotar("5. rellenar totales vacíos", antes, v, f"{vacio.sum()} totales vacíos, recuperados del detalle")
v["total_corregido"] = x100 | vacio
assert (v["total"] - v["total_detalle"]).abs().max() < 0.01, "hay totales que no cuadran con el detalle"

# 6. Medio de pago: una sola forma de escribir cada valor (el total no cambia)
antes = v.copy()
v["medio_pago"] = v["medio_pago"].str.strip().str.lower().replace({"transf.": "transferencia"})
anotar("6. normalizar medio de pago", antes, v,
       f"{antes['medio_pago'].nunique()} formas distintas -> {v['medio_pago'].nunique()} valores")

v = (v.drop(columns="total_detalle")
      .astype({"ticket_id": "Int64", "cliente_id": "Int64"})
      .sort_values("ticket_id"))
v.to_parquet(LIMPIO / "ventas.parquet", index=False)

# Clientes: duplicados exactos fuera; fecha centinela 1900-01-01 -> vacío; posibles duplicados marcados
c = pd.read_csv(CRUDO / "clientes.csv")
filas = len(c)
c = c.drop_duplicates()
c["fecha_nacimiento"] = pd.to_datetime(c["fecha_nacimiento"].replace("1900-01-01", None), format="%Y-%m-%d")
c["fecha_alta"] = pd.to_datetime(c["fecha_alta"], format="%Y-%m-%d")
c["posible_duplicado"] = c["email"].str.lower().duplicated() & c["email"].notna()
c.to_parquet(LIMPIO / "clientes.parquet", index=False)
print(f"clientes: {filas:,} -> {len(c):,} filas; {c['posible_duplicado'].sum()} posibles duplicados marcados")

# Productos, tiendas, detalle y reseñas
p = pd.read_csv(CRUDO / "productos.csv")
p["categoria"] = p["categoria"].str.strip().replace({"Lacteos": "Lácteos", "bebidas": "Bebidas"})
p.to_parquet(LIMPIO / "productos.parquet", index=False)
pd.read_csv(CRUDO / "tiendas.csv").to_parquet(LIMPIO / "tiendas.parquet", index=False)
detalle.to_parquet(LIMPIO / "detalle.parquet", index=False)
r = pd.read_csv(CRUDO / "resenas.csv")
r = r.drop_duplicates().astype({"cliente_id": "Int64", "estrellas": "Int64"})
r["fecha_hora"] = pd.to_datetime(r["fecha_hora"], format="%Y-%m-%d %H:%M")
r.to_parquet(LIMPIO / "resenas.parquet", index=False)

pd.DataFrame(registro).to_csv(LIMPIO / "registro_limpieza.csv", index=False)
print(f"\nListo: {len(v):,} tickets, ventas totales {v['total'].sum():,.2f}. Registro en {LIMPIO}")
```

2. Córrelo:

```
# Windows
python limpieza.py

# macOS y Linux
python3 limpieza.py
```

3. Abre `limpio/registro_limpieza.csv` con una hoja de cálculo o con `pd.read_csv` y lee la columna `nota`.
4. Haz una prueba: comenta con `#` las líneas del paso 3 (quitar duplicados) y vuelve a correr el script. ¿Qué pasa?

**Qué observar:** el script muestra seis pasos. La suma sube de US$ 2.462.025,03 a US$ 3.031.671,84 al sumar el Oriente, baja US$ 729,79 al quitar los 46 duplicados, baja US$ 18.137,79 al corregir los 12 totales ×100 y sube US$ 13.105,29 al recuperar los 835 vacíos, hasta US$ 3.027.430,10, la misma cifra que da el detalle. Clientes pasa de 6.040 a 6.015 filas con 15 posibles duplicados marcados. Si comentas el paso 3, el script se detiene en el `assert` con el mensaje «quedan tickets repetidos»: la verificación hizo su trabajo. Vuelve a dejar el paso como estaba y córrelo otra vez.

> **En la práctica.** **La respuesta a Lorena.** Mariana le mandó a Lorena el registro de limpieza en lugar de una explicación larga. La diferencia con la cifra de Beatriz estaba en tres renglones: el archivo del Oriente que no se había sumado, los dos lotes repetidos y los doce totales ×100. Lorena pidió una sola cosa más: que el registro se guarde junto con cada informe, para que la próxima vez la pregunta se responda sola.

## La idea clave

Los datos ordenados tienen una variable por columna y una observación por fila. Limpiar es detectar y decidir: convertir tipos (fechas, números con coma, categorías mal escritas), entender por qué falta un valor antes de tratarlo (recuperar, dejar vacío, imputar o marcar), quitar duplicados exactos y marcar los aproximados, y distinguir un atípico que es error de uno que es hallazgo. Cada decisión va en código, los datos crudos no se tocan y un registro dice cuánto movió cada paso las cifras.

## Pruébate

### Pruébate

- **¿Por qué la planilla de Hernán, con una columna por mes, no cumple las reglas de los datos ordenados?**
  Respuesta: Porque el mes es una variable y está repartido en los nombres de las columnas. Ordenada tendría una columna `mes` y una fila por tienda y mes.
- **¿Qué tienen en común `tarjeta`, `Tarjeta` y `tarjeta ` (con espacio), y cómo se unifican?**
  Respuesta: Son el mismo valor escrito distinto. Se unifican quitando espacios (`str.strip()`), pasando a minúsculas (`str.lower()`) y reemplazando abreviaturas con un diccionario.
- **El 38 % de los tickets no tiene `cliente_id`. ¿Hay que imputarlo?**
  Respuesta: No: no es un faltante sino una compra sin tarjeta del Club. Imputarlo sería inventar socios.
- **¿Por qué rellenar 785 edades con la media cambia el análisis aunque la media no se mueva?**
  Respuesta: Porque crea un pico artificial en ese valor y reduce la desviación estándar: los datos parecen más parejos de lo que son.
- **Un total es exactamente cien veces la suma de las líneas de su ticket. ¿Es un atípico que hay que conservar?**
  Respuesta: No: es un error de digitación (se perdió el punto decimal). Se corrige con la suma del detalle. Los atípicos cuyo detalle cuadra, en cambio, se conservan.
- **¿Para qué sirve el `assert` que comprueba que cada `ticket_id` sea único después de quitar duplicados?**
  Respuesta: Para que el script se detenga si llega un problema nuevo (dos filas con el mismo ticket y datos distintos) en lugar de producir cifras equivocadas en silencio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la imputación múltiple y por qué se considera mejor que rellenar una sola vez con la media?
   Pista: busca «multiple imputation by chained equations» (MICE).
2. ¿Qué otras medidas de similitud de texto existen además de la distancia de Levenshtein, como Jaro-Winkler, y cuándo conviene cada una?
   Pista: busca «string similarity metrics».
3. ¿Qué es la normalización Unicode (NFC y NFD) y por qué «José» puede escribirse de dos formas que se ven iguales?
4. ¿Qué es el bosque de aislamiento (*isolation forest*) y en qué se diferencia de la regla del rango intercuartílico para detectar atípicos?
5. ¿Qué herramientas existen para escribir reglas de calidad de datos como pruebas automáticas?
   Pista: busca «Great Expectations», «Pandera» y «Soda».

## Para saber más

### Para saber más

- [Tidy Data](https://www.jstatsoft.org/article/view/v059i10) · el artículo de Hadley Wickham, Journal of Statistical Software, 2014, en inglés
- [pandas: Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html) · faltantes en pandas, en inglés
- [Polars: Missing data](https://docs.pola.rs/user-guide/expressions/missing-data/) · faltantes en Polars, en inglés
- [R for Data Science: Data tidying](https://r4ds.hadley.nz/data-tidy.html) · datos ordenados con ejemplos, en inglés

---

# Agrupar, unir y remodelar datos

*Lorena quiere las ventas por región, Hernán manda su reporte con un mes por columna y los tickets no saben a qué socio pertenecen. Este capítulo enseña las tres operaciones que convierten tablas sueltas en respuestas: agrupar, unir y remodelar, y la costumbre que evita el error más caro de todos, contar las filas después de cada unión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html.

## Agrupar: dividir, aplicar y combinar

La limpieza del capítulo 03 dejó a Mariana Solís con seis archivos ordenados en `limpio/`: 197.576 tickets, sus 736.371 líneas de detalle, 6.015 socios del Club Ejemplo, 48 productos, 12 tiendas y las reseñas. El lunes llegan tres pedidos. Lorena Quintero quiere las ventas de octubre por región. Hernán Ibáñez, el gerente del Sur, vuelve con su planilla del capítulo 03, una tienda por fila y un mes por columna, y pregunta por qué no cuadra con el reporte de la oficina. Y Verónica Peña, de mercadeo, quiere saber cuánto compran los socios inscritos en cada tienda.

Ninguno de los tres pedidos se responde mirando una sola tabla tal como está. Hay que **resumir** (muchas filas en pocas), **combinar** (tickets con tiendas, tickets con socios) y **cambiar la forma** (meses en columnas o en filas). Son tres operaciones, y casi todo el trabajo diario de un analista es una mezcla de ellas.

La primera tiene nombre propio. En 2011, Hadley Wickham la llamó **dividir, aplicar y combinar** (*split-apply-combine*): se **divide** la tabla en grupos según el valor de una o más columnas, se **aplica** una función a cada grupo por separado y se **combinan** los resultados en una tabla nueva. En pandas es `groupby`; en Polars, `group_by`; en SQL, `GROUP BY`.

> **Imagínalo así.** Al final del día, el encargado de una tienda vacía la caja sobre la mesa. Primero separa los billetes en pilas por valor (dividir), después cuenta cada pila (aplicar) y al final anota en una hoja «tantos de 10, tantos de 20» (combinar). Nadie cuenta los billetes mezclados: separarlos primero es lo que hace la cuenta fácil.

Para Lorena, la columna que divide es la región. Pero la región no está en los tickets: está en `tiendas`. Por eso el primer paso es unir (lo veremos en detalle más abajo) y el segundo, agrupar:

```
import pandas as pd

ventas = pd.read_parquet("limpio/ventas.parquet")
tiendas = pd.read_parquet("limpio/tiendas.parquet")
v = ventas.merge(tiendas, on="tienda_id", how="left", validate="many_to_one")
octubre = v[(v["fecha_hora"] >= "2026-10-01") & (v["fecha_hora"] < "2026-11-01")]
octubre.groupby("region")["total"].sum()
```

*Diagrama: **Dividir, aplicar y combinar con los tickets de octubre.** A la izquierda, los 9.313 tickets de octubre de 2026, cada uno con su región (el color). Al centro, los cuatro grupos que arma `groupby("region")`, con cuántos tickets tiene cada uno, y la suma que se aplica a cada grupo por separado. A la derecha, la tabla combinada: cuatro filas, una por región. Son las cifras de octubre que Lorena firmó en el capítulo 01.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html#04-diagrama-1))

Es la misma consulta que el capítulo 02 escribió en pandas, Polars y SQL; ahora interesa qué hace por dentro y qué puede salir mal. El resultado tiene cuatro filas: Norte US$ 51.800,30, Centro 40.087,78, Oriente 28.430,46 y Sur 24.688,91, que suman los US$ 145.007,45 de la cadena. El índice de la tabla nueva es la región. Si prefieres que la región quede como columna normal (para unirla o graficarla después), pide `groupby("region", as_index=False)` o agrega `.reset_index()` al final.

Se puede agrupar por más de una columna a la vez: `groupby(["region", "formato"])` arma un grupo por cada combinación que existe en los datos (ocho, en este caso). Y conviene saber dos detalles que causan sorpresas. Los valores nulos en la columna que agrupa se descartan por omisión (`dropna=False` los conserva como un grupo más). Y si agrupas por una columna categórica, pandas puede mostrar combinaciones vacías; `observed=True` muestra solo las que existen.

## Agregaciones y funciones de ventana

Una **agregación** (*aggregation*) es una función que recibe muchos valores y devuelve uno: suma, conteo, promedio, mediana, mínimo, máximo, cantidad de valores distintos. Lorena no quiere solo la suma: quiere también cuántos tickets y el ticket promedio. Con la **agregación con nombre** (*named aggregation*) de pandas, cada columna del resultado dice de dónde sale y con qué función:

```
octubre.groupby("region").agg(
    ventas=("total", "sum"),
    tickets=("ticket_id", "count"),
    ticket_promedio=("total", "mean"),
    socios=("cliente_id", "nunique"),
).round(2)
```

El Norte tiene 3.042 tickets con un promedio de US$ 17,03 y el Sur 1.759 con 14,04. (Ese ticket más bajo del Sur es el que preocupa a Hernán; el capítulo 05 muestra que la comparación esconde una trampa.) En Polars, la misma idea se escribe con una expresión por columna:

```
import polars as pl

(pl.read_parquet("limpio/ventas.parquet")
   .join(pl.read_parquet("limpio/tiendas.parquet"), on="tienda_id", how="left")
   .filter(pl.col("fecha_hora").dt.strftime("%Y-%m") == "2026-10")
   .group_by("region")
   .agg(pl.col("total").sum().alias("ventas"),
        pl.len().alias("tickets"),
        pl.col("total").mean().alias("ticket_promedio")))
```

Ahora un pedido distinto: Hernán quiere saber qué parte de las ventas de su región hace cada tienda. Una agregación no sirve, porque colapsa las tiendas en una fila por región y se pierde el detalle. Lo que hace falta es calcular algo **por grupo** pero devolverlo **en cada fila**. Eso es una **función de ventana** (*window function*): mira un grupo de filas (la «ventana») para calcular un valor, pero no colapsa nada.

> **Imagínalo así.** En una carrera, la tabla de posiciones por categoría no borra a ningún corredor: cada uno conserva su fila y al lado aparece su puesto dentro de su categoría y cuánto le sacó el ganador. Para calcular el puesto hay que mirar a toda la categoría, pero el resultado se anota corredor por corredor.

En pandas, la herramienta es `transform`: aplica la función por grupo y devuelve una serie del mismo largo que la tabla original.

```
t = octubre.groupby(["region", "tienda_id"], as_index=False)["total"].sum()
t["total_region"] = t.groupby("region")["total"].transform("sum")
t["part_%"] = (t["total"] / t["total_region"] * 100).round(1)
t["puesto"] = t.groupby("region")["total"].rank(ascending=False)
```

*Diagrama: **Agregar colapsa; una ventana conserva las filas.** A la izquierda, las ventas de octubre de las seis tiendas del Norte y del Sur. Al centro, la agregación: la suma por región deja dos filas y la tienda desaparece. A la derecha, la ventana: cada tienda conserva su fila y recibe el total de su región y su participación. Abajo, otras funciones de ventana frecuentes.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html#04-diagrama-2))

En el Sur, T07 Sur Puerto hace el 52,0 % de las ventas de octubre; en el Norte, T01 y T02 se reparten casi en partes iguales el 88 %. Las ventanas más usadas son pocas: el **puesto** dentro del grupo (`rank`), el **acumulado** (`cumsum`), la **diferencia** con la fila anterior (`diff`, por ejemplo mes contra mes), el **desplazamiento** (`shift`, para traer el valor del año anterior al lado del actual) y el **promedio móvil** (`rolling`), que suaviza una serie diaria. En Polars, cualquier expresión se vuelve de ventana agregándole `.over("region")`, y en SQL existe la cláusula `OVER (PARTITION BY region)`.

## *Joins*: interno, izquierdo, completo y anti

Un **join** (unión) combina dos tablas por una **clave** (*key*): una o más columnas cuyo valor dice qué fila de una tabla corresponde a qué fila de la otra. Los tickets tienen `cliente_id`; los socios también. Unirlas pone el nombre y la fecha de alta del socio al lado de cada compra. La idea viene de las bases de datos relacionales (está a fondo en [Bases de datos](https://aaramirez.github.io/bases-de-datos/temario.html)), y pandas la hace con `merge`, Polars con `join`.

> **Imagínalo así.** Una profesora tiene la lista de asistencia de un taller y la lista de inscritos. Al cruzarlas aparecen cuatro preguntas distintas: ¿quiénes vinieron y estaban inscritos?, ¿quiénes vinieron, inscritos o no?, ¿todos, vinieran o no?, ¿quiénes vinieron sin estar inscritos? Las dos listas son las mismas; lo que cambia es qué pregunta haces al cruzarlas. Cada pregunta es un tipo de join.

Lo que cambia entre un tipo y otro es **qué pasa con las filas que no encuentran pareja**. Con los tickets a la izquierda y los socios a la derecha:

- **Interno** (*inner join*): solo quedan las filas que encuentran pareja en las dos tablas. Los tickets anónimos y los de un cliente que no existe desaparecen.
- **Izquierdo** (*left join*): quedan todas las filas de la izquierda; si no encuentran pareja, las columnas de la derecha quedan vacías (`NaN` en pandas, `null` en Polars). Es el join de todos los días en análisis: la tabla de hechos (los tickets) manda y el número de filas no cambia.
- **Derecho** (*right join*): lo mismo, pero manda la derecha. Casi siempre se escribe como un izquierdo con las tablas al revés.
- **Completo** (*full outer join*): quedan todas las filas de las dos tablas, con vacíos donde falta la pareja. Es el join de auditoría: muestra todo lo que no calza.
- **Anti** (*anti join*): quedan solo las filas de la izquierda que **no** encuentran pareja, sin columnas de la derecha. Es la lista de lo que hay que investigar.
- **Semi** (*semi join*): quedan las filas de la izquierda que **sí** encuentran pareja, sin agregar columnas. Filtra sin unir.

*Diagrama: **Cuatro joins entre ventas y clientes.** En cada recuadro, el círculo de la izquierda son los tickets y el de la derecha los socios; la intersección son los tickets cuyo socio existe. Lo sombreado es lo que llega al resultado. Debajo, cuántas filas da cada join con los datos limpios de la cadena: el interno pierde 75.301 tickets, el izquierdo conserva los 197.576, el completo suma los 127 socios que nunca compraron y el anti deja solo los tickets sin socio.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html#04-diagrama-3))

Con los datos de la cadena, la diferencia no es académica. Un join interno entre tickets y socios deja 122.275 filas y US$ 1.873.234,18: si alguien calcula «las ventas» después de ese join, pierde más de un tercio de la cadena sin ver ningún error, porque el 38,1 % de los tickets es anónimo (el cliente no pasó su tarjeta). Por eso, para enriquecer los hechos con datos de una dimensión, el join correcto es el izquierdo.

> **Laboratorio interactivo: *Joins* animados: une ventas con clientes y mira qué filas sobreviven**
>
> Cinco tickets reales de la cadena (cuatro de T07 el 31 de julio de 2026, uno con un cliente que no existe) y cuatro socios del Club Ejemplo. Elige el tipo de join y mira qué filas llegan al resultado, cuáles quedan con NaN y cuáles se pierden; pulsa «paso a paso» para ver cómo cada ticket busca a su socio.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html#04-lab-1

El anti join merece un lugar especial en tu caja de herramientas, porque responde la pregunta que nadie hace: ¿qué se perdió? En pandas no tiene un nombre propio; se arma con un join izquierdo y la columna que agrega `indicator=True`:

```
m = ventas.merge(clientes[["cliente_id"]], on="cliente_id", how="left", indicator=True)
inexistentes = m[(m["_merge"] == "left_only") & m["cliente_id"].notna()]
```

Con los datos limpios aparecen los 20 tickets cuyo `cliente_id` no existe en el Club, como el 29945 o el 66322: alguien digitó un número de más (el 2994 y el 6632 sí existen). En Polars es directo: `ventas.join(clientes, on="cliente_id", how="anti")`.

El mismo truco encuentra un hueco que no se ve sumando. Si Mariana une el detalle con los tickets de `ventas.csv` y `ventas_oriente.csv` **sin** el reenvío que mandó Beatriz Lugo, el anti join del detalle contra los tickets devuelve 342 líneas de 123 tickets, todas de T09 entre el 8 y el 16 de septiembre de 2026, que valen US$ 1.520,55. El detalle sabe que esas compras ocurrieron; el archivo de ventas no las tenía.

> **En la práctica.** **La regla de los dos números.** Desde ese día, Mariana anota dos números antes y después de cada join: cuántas filas y cuánto suma `total`. Si hizo un join izquierdo de tickets contra una dimensión y cualquiera de los dos cambió, algo está mal y no sigue hasta explicarlo. Y cada join que la deja con menos filas de las que esperaba va seguido de un anti join, para ver qué se perdió y por qué.

## Las trampas de unir: claves repetidas y filas que se multiplican

El error más caro de unir no hace ruido. Mariana une los tickets con `clientes.csv` tal como llegó, sin la limpieza del capítulo 03, para sumar las ventas por tienda de inscripción. El código corre, el resultado se ve razonable y nadie sospecha. Pero entraron 197.576 tickets y salieron 198.120 filas, y la suma pasó de US$ 3.027.430,10 a US$ 3.035.627,96: aparecieron US$ 8.197,86 que nadie vendió.

La causa son las 25 filas que el sistema exportó dos veces. Cuando un ticket de Fabián Castillo, el socio 1544, busca su `cliente_id` a la derecha, encuentra **dos** filas idénticas, y el join hace lo que debe hacer un join: produce una fila por cada pareja. Sus 70 tickets se vuelven 140 filas.

> **Imagínalo así.** Si en la lista de inscritos del taller alguien aparece dos veces por error, al cruzarla con la asistencia esa persona queda contada dos veces como presente. La lista de asistencia estaba bien y el cruce también: el problema era que la otra lista prometía una fila por persona y no la cumplía.

Lo que se rompió es la **cardinalidad** (*cardinality*) del join: cuántas filas de un lado pueden corresponder a cuántas del otro. Hay cuatro casos:

- **Uno a uno** (1:1): cada clave aparece una vez a cada lado. Por ejemplo, socios con una tabla de preferencias de cada socio.
- **Muchos a uno** (m:1): la clave se repite a la izquierda pero no a la derecha. Tickets contra socios, tickets contra tiendas, líneas contra productos. Es el caso normal de los hechos contra sus dimensiones, y **no cambia el número de filas** de la izquierda.
- **Uno a muchos** (1:m): al revés, por ejemplo tiendas contra tickets. El resultado tiene tantas filas como la derecha.
- **Muchos a muchos** (m:m): la clave se repite a los dos lados. Las filas se multiplican: cada fila de la izquierda se copia tantas veces como parejas tiene. Casi nunca es lo que se quiere.

*Diagrama: **Cardinalidad: cuántas parejas encuentra cada fila.** A la izquierda, uno a uno: tres socios con tres fichas, tres filas. Al centro, muchos a uno: cuatro tickets (dos de Gloria Méndez) contra tres socios, cuatro filas. A la derecha, la trampa: el socio 1544 está dos veces en `clientes.csv`, así que cada uno de sus tickets encuentra dos parejas (líneas rojas) y cuatro tickets se vuelven seis filas. Abajo, el `validate` que corresponde a cada caso; en el tercero, pandas se detiene con un error.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html#04-diagrama-4))

La defensa tiene tres capas, de la más barata a la más completa:

1. **Declarar la cardinalidad esperada.** `merge(..., validate="many_to_one")` revisa antes de unir que la clave sea única a la derecha y, si no lo es, se detiene con `MergeError: Merge keys are not unique in right dataset`. Polars tiene el mismo parámetro: `validate="m:1"`. Un error que avisa vale más que una cifra equivocada que nadie revisa.
2. **Contar filas antes y después.** Un join izquierdo m:1 no puede cambiar el número de filas. Un `assert len(m) == len(ventas)` en el script lo convierte en una prueba automática.
3. **Revisar la clave antes de unir.** `clientes["cliente_id"].is_unique` o `clientes["cliente_id"].duplicated().sum()` responden en una línea si la promesa se cumple.

> **Laboratorio interactivo: Una clave repetida que duplica las ventas: encuentra el error**
>
> Los tickets de cinco socios se unen con `clientes.csv` crudo. Mira cómo cambian las filas y el total, haz clic en las filas de clientes para encontrar la clave repetida y prueba los dos arreglos: validar la cardinalidad y quitar duplicados antes de unir.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html#04-lab-2

Hay otras trampas, menos frecuentes pero igual de silenciosas:

- **Tipos distintos en la clave.** Si `cliente_id` es entero a un lado y texto al otro (`2077` contra `"2077"`), pandas se niega a unir o no encuentra ninguna pareja. Si los nombres de tienda tienen un espacio al final o mayúsculas distintas, tampoco coinciden: limpia las claves antes.
- **Claves vacías.** Un `cliente_id` nulo no encuentra pareja, y eso es correcto: el ticket anónimo no es de nadie. Pero si la otra tabla también tiene claves nulas, conviene revisar cómo las trata cada herramienta antes de confiar.
- **Columnas con el mismo nombre.** Si las dos tablas tienen una columna `tienda_id` que no es la clave (en `clientes` es la tienda de inscripción, en `ventas` la tienda de la compra), el resultado trae `tienda_id_x` y `tienda_id_y`. Usa `suffixes=("_venta", "_alta")` para que el nombre diga qué es cada una.

### Práctica (en la terminal): Agrupar, unir y remodelar las ventas de la cadena

Vas a correr en tu computadora todo lo del capítulo sobre los datos limpios: ventas por región, una ventana, la trampa de la clave repetida, los anti joins y el reporte de Hernán en ancho y en largo. Necesitas la carpeta `datos-cadena` con `limpio/`, que dejó el script de limpieza del capítulo 03, y el entorno virtual del capítulo 02.

```
# Windows
cd $HOME\datos-cadena
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-cadena
source .venv/bin/activate
```

1. Guarda este script como `unir.py` en la carpeta `datos-cadena`.

```
"""Agrupar, unir y remodelar las ventas de Almacenes Ejemplo (capítulo 04)."""
from pathlib import Path

import pandas as pd
import polars as pl

CARPETA = Path.home() / "datos-cadena"
L, C = CARPETA / "limpio", CARPETA / "crudo"
ventas = pd.read_parquet(L / "ventas.parquet")
tiendas = pd.read_parquet(L / "tiendas.parquet")
clientes = pd.read_parquet(L / "clientes.parquet")

# 1. Agrupar: ventas de octubre de 2026 por región
v = ventas.merge(tiendas, on="tienda_id", how="left", validate="many_to_one")
octubre = v[(v["fecha_hora"] >= "2026-10-01") & (v["fecha_hora"] < "2026-11-01")]
print(octubre.groupby("region").agg(ventas=("total", "sum"), tickets=("ticket_id", "count"),
                                    ticket_promedio=("total", "mean")).round(2), "\n")

# 2. Ventana: participación de cada tienda dentro de su región
t = octubre.groupby(["region", "tienda_id"], as_index=False)["total"].sum()
t["part_%"] = (t["total"] / t.groupby("region")["total"].transform("sum") * 100).round(1)
print(t, "\n")

# 3. La trampa: unir con clientes.csv crudo (con 25 filas repetidas)
crudo = pd.read_csv(C / "clientes.csv")
m = ventas.merge(crudo, on="cliente_id", how="left")
print(f"filas: {len(ventas):,} -> {len(m):,} · total: {ventas['total'].sum():,.2f} -> {m['total'].sum():,.2f}")
try:
    ventas.merge(crudo, on="cliente_id", how="left", validate="many_to_one")
except pd.errors.MergeError as e:
    print("validate lo detiene:", str(e).splitlines()[0])
ok = ventas.merge(clientes, on="cliente_id", how="left", validate="many_to_one", indicator=True)
print("con clientes limpios:", len(ok), "filas\n", ok["_merge"].value_counts(), "\n")

# 4. Anti joins: lo que no calza
inexistentes = ok[(ok["_merge"] == "left_only") & ok["cliente_id"].notna()]
print("tickets con un cliente que no existe:", len(inexistentes), inexistentes["cliente_id"].head(5).tolist())
detalle = pd.read_parquet(L / "detalle.parquet")
sin_reenvio = pd.concat([pd.read_csv(C / "ventas.csv"), pd.read_csv(C / "ventas_oriente.csv", sep=";", decimal=",")])
huerfanas = detalle[~detalle["ticket_id"].isin(sin_reenvio["ticket_id"])]
print("líneas del detalle sin ticket (antes del reenvío):", len(huerfanas), "de", huerfanas["ticket_id"].nunique(), "tickets\n")

# 5. Remodelar: el reporte de Hernán, de largo a ancho y de vuelta
sur = v[(v["region"] == "Sur") & (v["fecha_hora"] >= "2026-08-01")].copy()
sur["mes"] = sur["fecha_hora"].dt.strftime("%Y-%m")
ancho = sur.pivot_table(index="tienda_id", columns="mes", values="total", aggfunc="sum").round(0)
print(ancho, "\n")
largo = ancho.reset_index().melt(id_vars="tienda_id", var_name="mes", value_name="ventas")
print(largo.shape, "\n")

# 6. Tabla dinámica con totales y la misma agregación en Polars
print(pd.crosstab(octubre["region"], octubre["medio_pago"], values=octubre["total"], aggfunc="sum",
                  margins=True, margins_name="Total").round(0), "\n")
print(pl.read_parquet(L / "ventas.parquet")
      .join(pl.read_parquet(L / "tiendas.parquet"), on="tienda_id", how="left", validate="m:1")
      .filter(pl.col("fecha_hora").dt.strftime("%Y-%m") == "2026-10")
      .group_by("region").agg(pl.col("total").sum().round(2).alias("ventas"))
      .sort("ventas", descending=True))
```

2. Con el entorno activado, córrelo:

```
# Windows
python unir.py

# macOS y Linux
python3 unir.py
```

3. Compara las cifras de la primera tabla con las de Lorena y las de la última (Polars) con las de pandas.
4. Cambia `how="left"` por `how="inner"` en la línea de `ok = …` y vuelve a correrlo: anota cuántas filas quedan.

**Qué observar:** las ventas por región de octubre son las del capítulo 01 (Norte US$ 51.800,30, Sur 24.688,91) en pandas y en Polars. Con `clientes.csv` crudo, 197.576 tickets se vuelven 198.120 filas y aparecen US$ 8.197,86 de más, y `validate` se detiene con el mensaje de claves repetidas. Con los clientes limpios, el join izquierdo conserva las 197.576 filas: 122.275 encuentran socio y 75.301 no (75.281 anónimos y los 20 inexistentes). Sin el reenvío de T09 hay 342 líneas huérfanas de 123 tickets. La tabla dinámica por medio de pago suma un poco menos que el total de octubre porque los tickets sin medio de pago quedan fuera de las columnas; es un buen ejemplo de por qué conviene comparar siempre con el total.

## Remodelar: de ancho a largo y de largo a ancho

La planilla de Hernán tiene una fila por tienda del Sur (T07, T08, T09) y una columna por mes (agosto, septiembre y octubre de 2026), con las ventas en cada celda. El capítulo 03 la llamó **formato ancho** (*wide format*): cómoda para leer, porque de un vistazo comparas los meses de una tienda, pero contraria a los **datos ordenados** (*tidy data*), que piden una variable por columna, y aquí hay una variable, el mes, escondida en los nombres de tres columnas. Para agrupar por mes, filtrar meses o darle un color a cada mes en un gráfico, hace falta el **formato largo** (*long format*): una fila por tienda y mes, con columnas `tienda`, `mes` y `ventas`.

> **Imagínalo así.** Una planilla de notas de colegio tiene un alumno por fila y una columna por materia: perfecta para la reunión de padres. Pero para calcular el promedio por materia de todo el curso, o ver qué materia tiene más notas rojas, es más cómodo una lista larga con tres columnas, «alumno, materia, nota». Es la misma información, dispuesta para otra pregunta.

Pasar de ancho a largo es **despivotar** (*melt* o *unpivot*): las columnas de meses se apilan en una sola columna `mes` y sus valores en una columna `ventas`. Pasar de largo a ancho es **pivotar** (*pivot*): los valores de una columna se vuelven nombres de columnas.

```
largo = ancho.melt(id_vars="tienda", var_name="mes", value_name="ventas")
ancho_otra_vez = largo.pivot(index="tienda", columns="mes", values="ventas")
```

*Diagrama: **El reporte de Hernán en ancho y en largo.** A la izquierda, el formato ancho: tres tiendas del Sur por tres meses de 2026, con las ventas ya conciliadas con la oficina y redondeadas a dólares (cada color es un mes). A la derecha, el mismo contenido en formato largo: nueve filas, una por tienda y mes, con el mes como columna. Las flechas son las dos operaciones que van y vuelven: `melt` y `pivot`, con su código abajo a la izquierda.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html#04-diagrama-5))

En Polars, las dos operaciones se llaman `unpivot` y `pivot` (`df.unpivot(index="tienda", variable_name="mes", value_name="ventas")`), y en DuckDB existen como sentencias SQL `UNPIVOT` y `PIVOT`. Dos cuidados. `pivot` exige que cada combinación de índice y columna aparezca una sola vez: si hay dos filas de T07 en agosto, falla con `ValueError: Index contains duplicate entries`, porque no sabe cuál poner en la celda. Y el formato ancho tiende a llenarse de vacíos: si una tienda no vendió un mes, la celda queda `NaN`, mientras que en largo esa fila simplemente no existe.

El reporte de Hernán, por cierto, no cuadraba con el de la oficina por una razón que ya conoces: su hoja de septiembre de T09 no tenía los nueve días del reenvío de Beatriz. Pasado a largo y unido con las cifras de la oficina por tienda y mes, la diferencia apareció sola en una fila.

## Tablas dinámicas sin hoja de cálculo

Quien trabaja con hojas de cálculo conoce la **tabla dinámica** (*pivot table*): se arrastra una columna a las filas, otra a las columnas, un valor al centro y se elige cómo resumirlo. Es una agrupación por dos variables y un pivote, todo junto. En pandas es una sola función:

```
pd.pivot_table(octubre, index="region", columns="medio_pago", values="total",
               aggfunc="sum", margins=True, margins_name="Total")
```

A diferencia de `pivot`, `pivot_table` sí admite filas repetidas, porque las agrega con `aggfunc` (suma, promedio, conteo o una lista de varias). `margins=True` agrega una fila y una columna de totales. Para contar en vez de sumar, `pd.crosstab(octubre["region"], octubre["medio_pago"])` arma la **tabla de contingencia** (*contingency table*) directamente, y con `normalize="index"` la convierte en porcentajes por fila: en octubre, la tarjeta ronda la mitad de las ventas en las cuatro regiones y la transferencia no llega al 11 %.

¿Por qué no hacerlo en la hoja de cálculo, si ya se sabe? Por las mismas razones del registro de limpieza del capítulo 03: el código queda escrito, se puede revisar, corre igual el mes que viene con datos nuevos y no depende de que alguien recuerde qué campos arrastró. Una tabla dinámica en Python es una línea que se versiona; en una planilla, es un estado de la pantalla.

> **Laboratorio interactivo: Agrupar, unir y remodelar con pandas y Polars en la página**
>
> Una muestra de 902 tickets de 2026 con sus tiendas y socios. Elige un ejemplo (agrupar, ventana, unir con verificación, remodelar, tabla dinámica o Polars), edita el código y ejecútalo: Python corre en tu navegador. Antes de cargarlo ves el resultado guardado de cada ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html#04-lab-3

> **Un caso real.** **El informe que contaba dos veces.** Un caso que se repite en muchas empresas, con distintos nombres: un equipo de ventas une los pedidos con una tabla de clientes que, después de una migración, tenía algunos clientes con dos filas (una por cada sistema de origen). Nadie validó la cardinalidad, el informe mostró un crecimiento que no existía y se pagaron comisiones sobre ventas duplicadas antes de que alguien notara que la suma no cuadraba con contabilidad. La corrección técnica fue una línea (`validate`); la lección fue organizacional: toda cifra que sale de un join se concilia contra una fuente independiente antes de usarse para pagar o decidir.

## La idea clave

Casi todo análisis es una combinación de tres operaciones. **Agrupar** divide la tabla por una o más columnas, aplica una función a cada grupo y combina los resultados; las **funciones de ventana** calculan por grupo sin colapsar las filas. **Unir** trae columnas de otra tabla por una clave, y el tipo de join decide qué pasa con lo que no encuentra pareja: el izquierdo es el de todos los días y el anti el que muestra lo que se perdió. **Remodelar** cambia la forma sin cambiar el contenido: largo para analizar, ancho para leer. Y una regla que no se negocia: después de cada unión, cuenta las filas y la suma, y explica cualquier diferencia antes de seguir.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `groupby("region")["total"].sum()` y `groupby("region")["total"].transform("sum")`?**
  Respuesta: La primera devuelve una fila por región (agrega y colapsa). La segunda devuelve el total de la región repetido en cada fila original (función de ventana): la tabla conserva su largo y puedes calcular participaciones.
- **Mariana une los tickets con los socios usando un join interno y suma `total`. ¿Por qué la cifra es mucho menor que la de la cadena?**
  Respuesta: Porque el join interno descarta los tickets sin pareja: los 75.281 anónimos (38,1 %) y los 20 con un cliente inexistente. Para enriquecer los tickets sin perderlos se usa un join izquierdo.
- **Un join izquierdo de 197.576 tickets contra una tabla de socios devuelve 198.120 filas. ¿Qué pasó y cómo lo habría evitado?**
  Respuesta: La clave está repetida en la tabla de socios (algunos aparecen dos veces), así que sus tickets se copiaron. Lo habría detenido `validate="many_to_one"` o una revisión de `duplicated()` en la clave antes de unir.
- **¿Para qué sirve un anti join? Da un ejemplo de la cadena.**
  Respuesta: Para encontrar las filas de una tabla que no tienen pareja en otra: lo que se perdería en un join interno. En la cadena encuentra los 20 tickets con un `cliente_id` inexistente y las 342 líneas de detalle de T09 que no tenían ticket antes del reenvío.
- **El reporte de Hernán tiene un mes por columna. ¿Qué operación lo deja listo para agrupar por mes y por qué?**
  Respuesta: `melt` (o `unpivot` en Polars): apila las columnas de meses en una columna `mes` y sus valores en `ventas`, y así el mes pasa a ser una variable con la que se puede agrupar, filtrar o colorear.
- **¿Por qué `pivot` puede fallar donde `pivot_table` funciona?**
  Respuesta: Porque `pivot` exige una sola fila por cada combinación de índice y columna; si hay repetidas no sabe qué valor poner. `pivot_table` las agrega con una función (suma, promedio).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *cross join* (producto cartesiano) y en qué casos se usa a propósito, por ejemplo para armar una grilla de todas las tiendas por todos los días?
   Pista: busca «cross join calendario relleno de días sin ventas».
2. ¿Qué son los *joins* por aproximación o «al más cercano» (`merge_asof` en pandas, `join_asof` en Polars) y para qué sirven con datos de fecha y hora?
3. ¿Qué es un *hash join* y por qué los motores de bases de datos y Polars lo prefieren para unir tablas grandes?
   Pista: compáralo con el *sort-merge join*.
4. ¿Cómo funciona `GROUPING SETS`, `ROLLUP` o `CUBE` en SQL para obtener subtotales por varios niveles en una sola consulta?
5. ¿Qué es una dimensión de cambio lento y por qué afecta un join si un socio cambia de tienda de inscripción?
   Pista: busca «slowly changing dimension tipo 2».

## Para saber más

### Para saber más

- [pandas: Merge, join, concatenate and compare](https://pandas.pydata.org/docs/user_guide/merging.html) · los tipos de join, indicator y validate, en inglés
- [pandas: Reshaping and pivot tables](https://pandas.pydata.org/docs/user_guide/reshaping.html) · melt, pivot, pivot_table y crosstab, en inglés
- [Polars: Joins](https://docs.pola.rs/user-guide/transformations/joins/) · todos los tipos de join en Polars, incluidos semi y anti, en inglés
- [The Split-Apply-Combine Strategy for Data Analysis](https://www.jstatsoft.org/article/view/v040i01) · el artículo de Hadley Wickham (2011), en inglés

---

# Análisis exploratorio

*Hernán Ibáñez está seguro: «en el Sur se compra menos por visita». Los números parecen darle la razón, y sin embargo está equivocado. Este capítulo enseña a mirar los datos antes de concluir: la distribución antes que el promedio, el gráfico antes que la correlación, los grupos antes que el total y la serie antes que el mes suelto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html.

## Una variable: centro, dispersión y forma

Hernán Ibáñez, el gerente regional del Sur, llega a la reunión con una cifra: en 2025, el ticket promedio del Norte fue de US$ 15,81 y el del Sur, de US$ 15,11. «En el Sur se compra menos por visita», dice, y propone una campaña para que los clientes llenen más el carro. Lorena Quintero le pide a Mariana Solís que lo revise antes de gastar un peso.

Mariana no empieza por la campaña ni por la diferencia de 70 centavos. Empieza por mirar. El **análisis exploratorio de datos** (*exploratory data analysis*, EDA) es la etapa del ciclo en la que se conoce el dataset antes de sacar conclusiones: cómo se reparte cada variable, cómo se relacionan entre sí, qué grupos esconden y cómo cambian en el tiempo. El estadístico John Tukey le dio nombre en 1977 y su consejo sigue vigente: mira los datos de muchas maneras antes de creerle a un solo número.

> **Imagínalo así.** Un médico no diagnostica con la temperatura promedio de la sala de espera. Mira a cada paciente: cuánta fiebre, desde cuándo, cómo varía durante el día. Un promedio de 37,5 °C puede ser una sala llena de gente con 37,5 o una mitad sana y otra mitad con 39. La exploración es mirar a los pacientes antes de recetar.

La primera variable que mira es la que Hernán resume: el `total` de cada ticket. Para describir una variable numérica hacen falta tres cosas. El **centro** (*central tendency*): dónde está el valor típico, con la **media** (*mean*, el promedio) o la **mediana** (*median*, el valor que deja la mitad de los datos a cada lado). La **dispersión** (*spread*): cuánto se alejan los valores del centro, con la **desviación estándar** (*standard deviation*) o el **rango intercuartílico** (*interquartile range*, IQR), la distancia entre el percentil 25 (Q1) y el 75 (Q3). Y la **forma** (*shape*): si la distribución es simétrica, si tiene una cola larga hacia un lado (**asimetría**, *skewness*) o si tiene más de un pico. La teoría detrás de cada medida está en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html); aquí interesa qué cuenta cada una.

```
v["total"].describe()      # conteo, media, desviación, mínimo, cuartiles y máximo
v["total"].skew()          # asimetría: 0 es simétrica, positiva es cola a la derecha
```

Con los 197.576 tickets de la cadena, la media es US$ 15,32 y la mediana US$ 12,05. Que la media quede por encima de la mediana ya avisa algo: hay una **cola a la derecha**, tickets mucho más grandes que el resto que arrastran el promedio hacia arriba. La asimetría es 2,04, y el máximo, US$ 430,41, es una de las compras de evento que la limpieza del capítulo 03 decidió conservar.

*Diagrama: **Tres formas y una caja.** Arriba, tres histogramas con su mediana (verde) y su media (rojo punteado). A la izquierda, una distribución simétrica de ejemplo, donde las dos coinciden. Al centro, los tickets reales de la cadena: sesgados a la derecha, con la media por encima de la mediana. A la derecha, la hora de compra: dos picos, al mediodía y a la salida del trabajo, con el promedio en el valle. Abajo, el diagrama de caja de los tickets con sus cuartiles reales: la caja es la mitad central, los bigotes llegan hasta 1,5 veces el rango intercuartílico y los puntos de la derecha son los atípicos.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html#05-diagrama-1))

Dos gráficos muestran la forma. El **histograma** (*histogram*) reparte los valores en tramos y dibuja una barra por tramo; cuidado con cuántos tramos eliges, porque con muy pocos la forma se borra y con demasiados aparece ruido. El **diagrama de caja** (*box plot*) resume la distribución en cinco números y marca los atípicos: en los tickets de la cadena, el 3,8 % queda por encima del bigote superior, en US$ 42,55. No son errores: son compras grandes, y el capítulo 03 ya enseñó a distinguir un error de un hallazgo.

La hora de compra cuenta otra historia. Tiene **dos picos** (es **bimodal**, *bimodal*): uno al mediodía y otro entre las 17 y las 19. Su promedio, alrededor de las 15:19, cae justo en el valle, a una hora en que se vende menos que en los picos. Cuando una distribución tiene dos jorobas, casi siempre hay dos situaciones mezcladas (aquí, quien compra en la pausa del almuerzo y quien compra al volver del trabajo) y ningún promedio describe a ninguna de las dos.

Para una variable **categórica** (*categorical*), como el medio de pago o la región, no hay media que calcular. Se cuenta cuántas veces aparece cada valor con `value_counts()`, de preferencia en proporciones (`normalize=True`): tarjeta 52,1 %, efectivo 37,8 %, transferencia 10,0 % y 0,2 % sin dato. La categoría más frecuente se llama **moda** (*mode*).

## Dos variables: numéricas, categóricas y mixtas

La pregunta de Hernán no es sobre una variable, sino sobre dos: el total del ticket **según** la región. El gráfico y el resumen dependen del tipo de cada variable:

- **Numérica con categórica**: un diagrama de caja por grupo, uno al lado del otro, compara centro, dispersión y atípicos de cada grupo de un vistazo. En tabla, `groupby("formato")["total"].describe()`. Es mucho más informativo que una barra con el promedio de cada grupo.
- **Numérica con numérica**: un **diagrama de dispersión** (*scatter plot*), un punto por fila. Muestra si las variables se mueven juntas, si la relación es recta o curva y si hay puntos aislados.
- **Categórica con categórica**: una **tabla de contingencia** (*contingency table*), con `pd.crosstab`, mejor en proporciones por fila, o barras apiladas al 100 %. Si todas las filas se parecen, las dos variables casi no se relacionan.

Mariana prueba las tres. El total según el formato de tienda muestra la diferencia más grande del dataset: en las tiendas grandes, la mediana del ticket es US$ 14,31; en las express, US$ 8,75. Tiene sentido: a la express se entra por dos cosas, a la grande se va a hacer la compra. Unidades contra total da una nube que sube con claridad. Y la región contra el medio de pago da cuatro filas casi idénticas: en las cuatro regiones, alrededor de 52 % tarjeta, 38 % efectivo y 10 % transferencia. No hay relación, y eso también es un hallazgo: una campaña de medios de pago no necesita ser regional.

> **Laboratorio interactivo: Un explorador de variables: elige una o dos y mira sus gráficos y resúmenes**
>
> Seiscientos tickets de 2026 de la cadena, elegidos al azar. Elige una variable para ver su histograma y su caja con todas las medidas, o dos para ver la dispersión con su correlación, las cajas por grupo o la tabla de contingencia, según el tipo de cada una.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html#05-lab-1

## Correlación y sus límites: el cuarteto de Anscombe

La **correlación de Pearson** (*Pearson correlation coefficient*), la *r* que devuelve `df.corr()`, mide qué tan bien una recta resume la relación entre dos variables numéricas. Va de −1 (cuando una sube, la otra baja, en línea recta) a +1 (suben juntas, en línea recta); 0 quiere decir que no hay relación **lineal**, que no es lo mismo que no haya relación. Entre unidades y total del ticket, *r* = 0,80: una relación fuerte. Entre la hora y el total, *r* = 0,00: comprar a las 9 o a las 20 no cambia cuánto se gasta.

> **Imagínalo así.** La correlación es como describir un camino solo por su inclinación promedio. «Sube un 8 %» puede ser una cuesta pareja, una escalera, una loma que sube y baja o un camino plano con un muro al final. Para saber cuál es, hay que mirar el camino.

En 1973, el estadístico Francis Anscombe publicó cuatro conjuntos de once puntos con la misma media, la misma varianza, la misma correlación (0,82) y la misma recta de regresión. Graficados, no se parecen en nada.

*Diagrama: **El cuarteto de Anscombe.** Cuatro nubes de once puntos (azul) con la misma recta de regresión (rojo). Abajo, los resúmenes que comparten. El conjunto I es lo que uno imagina al leer «r = 0,82»; el II es una curva que la recta no describe; en el III, un solo atípico baja la correlación de una recta perfecta; en el IV, todos los puntos tienen la misma *x* salvo uno, que fabrica la relación entera. Son los datos originales de Anscombe (1973).* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html#05-diagrama-2))

La lección no es que la correlación no sirva, sino que **un número no reemplaza al gráfico**. Tres advertencias más para usarla bien:

- **Pearson solo ve rectas.** Para relaciones que suben siempre pero no en línea recta, la **correlación de Spearman** (*Spearman rank correlation*) trabaja con los puestos de cada valor y es menos sensible a los atípicos: `df.corr(method="spearman")`. Entre unidades y total da 0,84, algo más que Pearson.
- **Un atípico la mueve mucho.** Una compra de evento de US$ 430 entre tickets de US$ 15 puede inventar o borrar una correlación en una muestra chica. Por eso la limpieza va antes y el gráfico, siempre.
- **Correlación no es causa**, como vio el capítulo 01. Dos variables pueden moverse juntas porque una tercera, una **variable de confusión** (*confounder*), mueve a las dos. La sección siguiente muestra una en acción.

## La paradoja de Simpson

Mariana vuelve a la pregunta de Hernán con lo que aprendió en la sección anterior: el formato de la tienda cambia mucho el ticket. Entonces repite la comparación del Norte y el Sur en 2025, pero separada por formato. Y aparece algo que parece imposible:

|  | Norte | Sur |
|---|---|---|
| Tiendas grandes | US$ 16,81 (27.804 tickets) | **US$ 17,86** (14.083) |
| Tiendas express | US$ 10,86 (5.611 tickets) | **US$ 11,52** (10.810) |
| Total de la región | **US$ 15,81** (33.415) | US$ 15,11 (24.893) |

El Sur gana en las tiendas grandes y gana en las express. Y pierde en el total. No hay ningún error de cálculo: es la **paradoja de Simpson** (*Simpson's paradox*), una tendencia que aparece en cada grupo por separado y se invierte al juntarlos. El estadístico Edward Simpson la describió en 1951, aunque se conocía de antes.

> **Imagínalo así.** Dos estudiantes rinden exámenes fáciles y difíciles. Clara saca mejor nota que Bruno en los fáciles y también en los difíciles. Pero Bruno tiene mejor promedio general, porque rindió casi solo exámenes fáciles y Clara casi solo difíciles. Comparar los promedios generales es comparar exámenes distintos, no estudiantes.

La explicación está en la **mezcla**. El 83 % de los tickets del Norte es de tiendas grandes, porque tiene dos grandes y una express. En el Sur, con una grande y dos express, solo el 57 %. Como los tickets de las grandes son más altos, el total del Norte se parece más al promedio de las grandes, y el del Sur queda tirado hacia el de las express. El formato es una variable de confusión: cambia el ticket y, a la vez, se reparte distinto entre las regiones.

*Diagrama: **La paradoja de Simpson en el ticket de 2025.** A la izquierda, la comparación agrupada: el Norte (azul) le gana al Sur (naranja), 15,81 contra 15,11. A la derecha, la misma comparación separada por formato, donde el ancho de cada barra es la cantidad de tickets: el Sur gana en los dos formatos, pero las barras anchas del Norte están en las tiendas grandes, que tiran su total hacia arriba. Abajo, la explicación en una frase.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html#05-diagrama-3))

¿Cuál de las dos comparaciones es la correcta? Depende de la pregunta. Si Hernán quiere saber si **los clientes del Sur** compran menos por visita que los del Norte **en una tienda parecida**, la desagregada: no, compran un poco más. Si Lorena quiere saber cuánto ingresa **la región** por ticket, la agregada: el Sur ingresa menos por ticket porque tiene más tiendas express. Una forma de responder la primera con un solo número es **estandarizar**: calcular el ticket del Sur como si tuviera la mezcla del Norte. Con 83 % de tickets en grandes, el Sur tendría un ticket de US$ 16,80, casi un dólar por encima del Norte.

> **Laboratorio interactivo: La paradoja de Simpson en las ventas por tienda: agrupa y desagrupa**
>
> El ticket promedio de 2025 de dos regiones, en total o separado por formato de tienda. Elige las regiones, cambia de vista y mueve la mezcla de la región B para ver cuánto del total explica la parte de tickets en tiendas grandes.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html#05-lab-2

> **Un caso real.** **Las admisiones de Berkeley (1973).** El caso público más citado de esta paradoja: en las admisiones de posgrado de la Universidad de California en Berkeley de ese año, los hombres eran admitidos en una proporción bastante mayor que las mujeres, y se habló de discriminación. Al separar por departamento, en la mayoría las mujeres tenían una tasa igual o mayor. La diferencia del total venía de que las mujeres postulaban más a los departamentos más competitivos, con tasas bajas para todos. El análisis, publicado en *Science* en 1975 por Bickel, Hammel y O'Connell, es todavía la referencia sobre por qué un total puede contar la historia contraria a la de sus partes.

La regla práctica que se lleva Mariana: **antes de comparar dos totales, pregunta qué variable cambia el resultado y se reparte distinto entre los grupos**. En una cadena de tiendas suelen ser el formato, el tamaño o la mezcla de productos; en salud, la edad o la gravedad; en educación, la dificultad. Desagrega por esa variable y mira si la conclusión sobrevive. Hernán no lanzó la campaña: el problema del Sur no era el tamaño del carro.

## Series en el tiempo: tendencia y estacionalidad a simple vista

Las ventas tienen una variable que se trata distinto de las demás: el tiempo. Una **serie de tiempo** (*time series*) es una sucesión de valores ordenados por fecha, y en ella el orden importa: lo que pasó ayer ayuda a entender lo de hoy. Mirarla bien evita los errores más comunes de un reporte de ventas.

> **Imagínalo así.** Un agricultor no se asusta porque en invierno sus manzanos no dan fruta: sabe que es la estación. Lo que lo preocuparía es una cosecha de otoño más chica que la del otoño pasado. Comparar con el mes anterior es comparar invierno con otoño; comparar con el mismo mes del año anterior es comparar otoño con otoño.

Al mirar una serie se buscan tres componentes. La **tendencia** (*trend*): hacia dónde va en el largo plazo. La **estacionalidad** (*seasonality*): patrones que se repiten con un calendario fijo, por día de la semana, por mes o por fecha especial. Y el **ruido** (*noise*): lo que sobra, la variación de un día a otro sin patrón. El modelado formal de cada componente está en [Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html); a simple vista, con pandas, alcanza para mucho:

```
diario = v.set_index("fecha_hora")["total"].resample("D").sum()   # ventas por día
diario.rolling(7).mean()                                         # promedio móvil de 7 días
diario.groupby(diario.index.day_of_week).mean()                  # perfil por día de la semana
mensual = diario.resample("MS").sum()                            # ventas por mes
mensual.pct_change(12)                                           # variación interanual
```

*Diagrama: **La serie de ventas de la cadena, a simple vista.** A la izquierda, las ventas por mes de enero de 2025 a octubre de 2026: una tendencia que sube, el pico de diciembre (37 % sobre noviembre) y el bajón de febrero. A la derecha, el promedio por día de la semana dividido por el del día medio: el sábado vende 29 % más y el martes 13 % menos. Abajo a la derecha, el efecto de los días de quincena. Son las cifras reales de los datos limpios.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html#05-diagrama-4))

En Almacenes Ejemplo aparecen los patrones que el negocio ya intuía, ahora medidos. El sábado vende 29 % más que un día promedio y el domingo 10 %; de lunes a miércoles se vende menos. Los días de quincena (1, 15, 16, 30 y 31) venden 11 % más que el resto, porque la gente cobra. Diciembre de 2025 vendió 37 % más que noviembre, y febrero es el mes más bajo de cada año. Y el **promedio móvil** (*moving average*) de siete días borra el vaivén semanal y deja ver la tendencia.

Esto explica por qué Lorena firmó en el capítulo 01 que las ventas se comparan con la **variación interanual** (*year over year*): contra el mismo período del año anterior, nunca contra el mes anterior. Comparar enero contra diciembre siempre da una caída del 30 % que no significa nada. Comparar cada mes de 2026 contra el mismo de 2025 deja una serie limpia: la cadena creció entre 8 % y 15 % interanual de enero a julio, y desde agosto crece solo entre 3,7 % y 5,2 %. Ningún mes suelto se ve raro, pero el crecimiento se frenó de golpe, y eso merece una pregunta. El capítulo 10 la responde.

## Una lista de chequeo para explorar un dataset nuevo

Mariana convierte lo que hizo en una lista que repite con cada dataset que llega. No es una receta rígida, sino un orden que evita saltarse lo importante:

*Diagrama: **Ocho pasos para conocer un dataset.** Arriba, lo que se revisa de la tabla entera: su forma (cuántas filas y columnas y qué es una fila), los tipos de cada columna, los faltantes y los duplicados. Abajo, lo que se mira de los datos: cada variable sola, los pares que importan para la pregunta, los grupos y el tiempo, y al final, anotar hallazgos y preguntas nuevas. En cada paso, la función de pandas que lo hace.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html#05-diagrama-5))

1. **Forma.** `df.shape` y, sobre todo, qué representa una fila: un ticket, una línea, un cliente, un día. Muchos errores de análisis vienen de no saberlo.
2. **Tipos.** `df.dtypes`: fechas guardadas como texto, números con coma decimal leídos como texto, códigos numéricos que en realidad son categorías.
3. **Faltantes.** `df.isna().sum()` por columna y la pregunta del capítulo 03: ¿faltan al azar o dependen de algo?
4. **Duplicados.** Exactos con `df.duplicated()` y por clave con `df["ticket_id"].duplicated()`.
5. **Una variable.** `describe()`, histogramas y cajas de las numéricas; `value_counts()` de las categóricas. La distribución antes que el promedio.
6. **Dos variables.** Solo los pares que importan para la pregunta, con el gráfico que corresponde a sus tipos, y la correlación siempre acompañada de su dispersión.
7. **Grupos y tiempo.** Desagregar por las variables que pueden confundir (Simpson) y mirar la serie con su estacionalidad.
8. **Anotar.** Lo que encontraste, lo que no entiendes y las preguntas nuevas, en el mismo cuaderno o archivo que el código.

Herramientas como ydata-profiling o Sweetviz arman en un minuto un informe automático con casi todos estos pasos. Son útiles para el primer vistazo, pero no reemplazan los pasos 6 y 7, que dependen de la pregunta y del negocio: ningún informe automático sabía que había que separar por formato.

> **Laboratorio interactivo: Explorar con pandas en la página**
>
> Una muestra de 1.800 tickets de 2025 y las ventas diarias de toda la cadena. Elige un ejemplo (una variable, categóricas, correlación, Simpson, serie de tiempo o la lista de chequeo), edítalo y ejecútalo: Python corre en tu navegador. Antes de cargarlo ves el resultado guardado.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html#05-lab-3

### Práctica (en la terminal): Explorar las ventas de la cadena en tu computadora

Vas a correr la lista de chequeo completa sobre los datos limpios y guardar tres gráficos: el total del ticket con su caja, la dispersión de unidades contra total y la serie diaria con su promedio móvil. Necesitas `limpio/` del capítulo 03 y el entorno del capítulo 02, al que se agregan matplotlib, seaborn y Plotly (los dos últimos los usa el capítulo 06).

```
# Windows
cd $HOME\datos-cadena
.venv\Scripts\activate
pip install matplotlib seaborn plotly

# macOS y Linux
cd ~/datos-cadena
source .venv/bin/activate
pip install matplotlib seaborn plotly
```

1. Guarda este script como `explorar.py` en la carpeta `datos-cadena`.

```
"""Análisis exploratorio de las ventas de Almacenes Ejemplo (capítulo 05)."""
from pathlib import Path

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import pandas as pd

CARPETA = Path.home() / "datos-cadena"
L, SALIDA = CARPETA / "limpio", CARPETA / "graficos"
SALIDA.mkdir(exist_ok=True)
v = pd.read_parquet(L / "ventas.parquet").merge(pd.read_parquet(L / "tiendas.parquet"), on="tienda_id")
detalle = pd.read_parquet(L / "detalle.parquet")
v["unidades"] = v["ticket_id"].map(detalle.groupby("ticket_id")["cantidad"].sum())
v["total"] = v["total"].astype(float)

# 1. Lista de chequeo: forma, tipos, nulos, distintos
print(v.shape, "\n", pd.DataFrame({"tipo": v.dtypes.astype(str), "nulos": v.isna().sum(), "distintos": v.nunique()}), "\n")

# 2. Una variable: el total del ticket
print(v["total"].describe().round(2), "\nasimetría:", round(v["total"].skew(), 2), "\n")
fig, (a1, a2) = plt.subplots(2, 1, figsize=(8, 5), sharex=True, height_ratios=[3, 1])
a1.hist(v["total"].clip(upper=60), bins=40, color="#2a4fd6")
a1.axvline(v["total"].median(), color="#16845a", lw=2, label="mediana")
a1.axvline(v["total"].mean(), color="#d4492f", lw=2, ls="--", label="media")
a1.set_title("Total del ticket (US$; los mayores a 60 se juntan al final)"); a1.legend()
a2.boxplot(v["total"].clip(upper=60), vert=False, widths=0.6)
fig.savefig(SALIDA / "05-total.png", dpi=120, bbox_inches="tight"); plt.close(fig)

# 3. Dos variables: categórica-numérica, numérica-numérica y categórica-categórica
print(v.groupby("formato")["total"].describe().round(2), "\n")
print(v[["total", "unidades"]].corr().round(3), "\n")
print(pd.crosstab(v["region"], v["formato"], normalize="index").round(3), "\n")
muestra = v.sample(3000, random_state=1)
fig, ax = plt.subplots(figsize=(6, 4))
ax.scatter(muestra["unidades"], muestra["total"], s=8, alpha=0.3)
ax.set_xlabel("unidades"); ax.set_ylabel("total (US$)"); ax.set_title("3.000 tickets al azar")
fig.savefig(SALIDA / "05-unidades-total.png", dpi=120, bbox_inches="tight"); plt.close(fig)

# 4. La paradoja de Simpson: ticket promedio de 2025, Norte frente a Sur
a25 = v[(v["fecha_hora"].dt.year == 2025) & v["region"].isin(["Norte", "Sur"])]
print(a25.groupby("region")["total"].mean().round(2), "\n")
print(a25.pivot_table(index="formato", columns="region", values="total", aggfunc="mean").round(2), "\n")

# 5. Serie en el tiempo: día de la semana, quincena y meses
diario = v.set_index("fecha_hora")["total"].resample("D").sum()
dias = ["lun", "mar", "mié", "jue", "vie", "sáb", "dom"]
print((diario.groupby(diario.index.day_of_week).mean() / diario.mean()).round(2).set_axis(dias), "\n")
quincena = diario.index.day.isin([1, 15, 16, 30, 31])
print("quincena / resto:", round(diario[quincena].mean() / diario[~quincena].mean(), 2))
mensual = diario.resample("MS").sum()
print((mensual.pct_change(12) * 100).round(1).dropna().set_axis(mensual.index[12:].strftime("%Y-%m")))
fig, ax = plt.subplots(figsize=(8, 3.5))
ax.plot(diario.index, diario, lw=0.6, alpha=0.4, label="diario")
ax.plot(diario.index, diario.rolling(7).mean(), lw=1.8, label="promedio móvil de 7 días")
ax.set_ylim(0, None); ax.legend(); ax.set_title("Ventas diarias de la cadena (US$)")
fig.savefig(SALIDA / "05-serie.png", dpi=120, bbox_inches="tight"); plt.close(fig)
print("\nGráficos en", SALIDA)
```

2. Con el entorno activado, córrelo:

```
# Windows
python explorar.py

# macOS y Linux
python3 explorar.py
```

3. Abre los tres archivos de la carpeta `graficos` y compáralos con las figuras del capítulo.
4. Cambia `bins=40` por `bins=8` y por `bins=200` en el histograma, vuelve a correrlo y mira cómo cambia la forma.

**Qué observar:** la media del ticket (US$ 15,32) queda por encima de la mediana (US$ 12,05), con asimetría 2,04 y un máximo de US$ 430,41. El formato separa los tickets más que cualquier otra variable (mediana 14,31 en las grandes, 8,75 en las express) y la tabla región por formato muestra que el Norte tiene el 83 % de sus tickets en grandes. La tabla de Simpson repite las cifras del capítulo: el Sur gana en cada formato y pierde en el total. El sábado da 1,29, la quincena 1,11, y la variación interanual baja de entre 8 % y 15 % a entre 3,7 % y 5,2 % desde agosto de 2026. En la serie diaria, el promedio móvil deja ver la tendencia y el pico de diciembre detrás del serrucho de cada semana.

> **En la práctica.** **El primer cuaderno de cada dataset.** Desde este análisis, Mariana abre un cuaderno nuevo por cada dataset que recibe y lo empieza siempre igual: los ocho pasos de la lista, en orden, con una celda de notas al final de cada uno. El cuaderno de las ventas termina con tres preguntas anotadas: ¿por qué crece menos la cadena desde agosto?, ¿qué pasa en el Sur aparte del ticket? y ¿qué productos llevan juntos los clientes de las tiendas grandes? Las tres reaparecen más adelante en el curso.

## La idea clave

Explorar es mirar antes de concluir. De una variable, la **distribución** antes que el promedio: centro, dispersión y forma, porque una cola o dos picos cambian qué número describe mejor los datos. De dos variables, el **gráfico** que corresponde a sus tipos, y la correlación siempre con su nube de puntos al lado, porque el cuarteto de Anscombe muestra que un número puede esconder cualquier forma. De los grupos, la **desagregación** por la variable que puede confundir, porque la paradoja de Simpson invierte conclusiones. Y del tiempo, la **comparación interanual**, porque la estacionalidad hace que cualquier mes parezca raro contra el anterior.

## Pruébate

### Pruébate

- **En los tickets de la cadena, la media es 15,32 y la mediana 12,05. ¿Qué dice esa diferencia sobre la forma de la distribución?**
  Respuesta: Que es asimétrica con una cola a la derecha: unos pocos tickets muy grandes suben la media. Para describir el ticket típico, la mediana es más representativa.
- **¿Por qué el promedio de la hora de compra (alrededor de las 15:19) describe mal cuándo compra la gente?**
  Respuesta: Porque la distribución es bimodal, con picos al mediodía y a la tarde; el promedio cae en el valle entre ambos, a una hora con menos compras que cualquiera de los picos.
- **Dos variables tienen correlación de Pearson cercana a 0. ¿Significa que no se relacionan?**
  Respuesta: No necesariamente: Pearson mide solo relaciones lineales. Puede haber una relación curva o en forma de U, o un grupo que se compensa con otro. Hay que mirar el diagrama de dispersión.
- **El Sur tiene mejor ticket promedio que el Norte en tiendas grandes y en express, pero peor en el total. ¿Cómo es posible?**
  Respuesta: Por la mezcla: el 83 % de los tickets del Norte es de tiendas grandes, que tienen tickets más altos, y en el Sur solo el 57 %. El formato es una variable de confusión que se reparte distinto entre regiones (paradoja de Simpson).
- **¿Por qué Lorena compara las ventas de cada mes con el mismo mes del año anterior y no con el mes anterior?**
  Respuesta: Por la estacionalidad: diciembre siempre vende mucho más y febrero menos, así que comparar meses seguidos mezcla el calendario con el negocio. La variación interanual compara períodos con la misma estacionalidad.
- **¿Qué pasos de la lista de chequeo no puede hacer bien un informe automático y por qué?**
  Respuesta: Elegir qué pares de variables importan y por qué variables desagregar, porque dependen de la pregunta y del conocimiento del negocio (como saber que el formato de tienda puede confundir).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la curtosis y qué agrega a la media, la desviación y la asimetría para describir una distribución?
   Pista: busca «curtosis colas pesadas».
2. ¿Qué es un gráfico de violín o una estimación de densidad por núcleo (KDE) y qué muestran que un histograma no?
3. ¿Qué es el «Datasaurus Dozen» y en qué se parece al cuarteto de Anscombe?
   Pista: busca el artículo de Matejka y Fitzmaurice (2017).
4. ¿Cómo se descompone una serie de tiempo en tendencia, estacionalidad y residuo con un método como STL?
   Pista: busca `statsmodels STL`.
5. ¿Qué son los grafos causales (DAG) y cómo ayudan a decidir por qué variable conviene desagregar y por cuál no?
   Pista: busca «paradoja de Simpson grafo causal Judea Pearl».

## Para saber más

### Para saber más

- [pandas: Descriptive statistics](https://pandas.pydata.org/docs/user_guide/basics.html#descriptive-statistics) · describe, value_counts, corr y sus parámetros, en inglés
- [Graphs in Statistical Analysis](https://www.jstor.org/stable/2682899) · el artículo de Francis Anscombe (1973) con el cuarteto, en inglés
- [Simpson's paradox](https://plato.stanford.edu/entries/paradox-simpson/) · la entrada de la Stanford Encyclopedia of Philosophy, con el caso de Berkeley, en inglés
- [pandas: Time series / date functionality](https://pandas.pydata.org/docs/user_guide/timeseries.html) · resample, rolling y fechas, en inglés

---

# Visualización: qué gráfico para qué pregunta

*En la lámina de Hernán, las ventas del Sur parecen haberse desplomado un 80 %. Cayeron un 31 %. Nadie mintió con los números: mintió el eje. Este capítulo enseña cómo lee el ojo, qué gráfico responde cada pregunta, cómo se arma un gráfico por capas, cómo usar el color sin dejar a nadie afuera y cómo reconocer los gráficos que engañan, con matplotlib, seaborn y Plotly.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html.

## Cómo vemos: posición, longitud, ángulo, área y color

Un jueves, Hernán Ibáñez le manda a Lorena Quintero la lámina que piensa mostrar en el comité: las ventas mensuales del Sur en 2026, en barras, hechas en una hoja de cálculo. La barra de octubre mide la quinta parte de la de julio. Lorena llama a Mariana Solís alarmada: ¿el Sur perdió el 80 % de sus ventas? Mariana abre los datos limpios: julio, US$ 35.743; octubre, US$ 24.689. Una caída fuerte, del 30,9 %, pero no un derrumbe. La hoja de cálculo había empezado el eje vertical en 22.000 sin que nadie se lo pidiera.

El dato estaba bien; lo que falló fue la traducción. Un gráfico convierte cada número en algo que el ojo puede medir: una altura, una posición, un ángulo, un tono. El lector hace la traducción inversa sin darse cuenta, y el gráfico es bueno si esa vuelta llega al mismo número. No todas las marcas se traducen igual de bien.

> **Imagínalo así.** Comparar la estatura de dos personas paradas contra la misma pared toma un segundo. Si una está sobre un escalón y la otra en el piso, ya dudas. Y si te muestran dos manchas de pintura y te preguntan cuál es 25 % más grande, adivinas. El dato es el mismo; lo que cambia es contra qué lo mides.

En 1984, William Cleveland y Robert McGill midieron con experimentos qué tan bien juzga la gente distintos **canales visuales** (*visual channels*), las propiedades de una marca que pueden llevar un número. El orden que encontraron, repetido muchas veces después, va de la **posición sobre una escala común**, lo más preciso, a la posición en escalas no alineadas, la longitud, el ángulo y la pendiente, el área, el volumen y, al final, la intensidad del color.

*Diagrama: **Seis canales para comparar 8 con 10.** Cada recuadro muestra los mismos dos valores con un canal distinto. De izquierda a derecha la comparación se vuelve más difícil: dos puntos contra la misma escala se comparan al instante; dos ángulos, dos círculos o dos tonos obligan a adivinar. La flecha resume el orden de precisión que midieron Cleveland y McGill.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html#06-diagrama-1))

La regla práctica sale sola: **lo que más importa comparar va en posición**, sobre un eje común. Por eso las barras y los puntos le ganan casi siempre a las tortas, y por eso un mapa coloreado sirve para ver dónde, pero no para ver cuánto. El color funciona mejor para separar grupos (el tono) o para marcar el valor que destaca que para leer cantidades.

Hay un segundo fenómeno que conviene conocer: la **atención previa** (*preattentive processing*). Algunas diferencias se ven antes de pensar: un punto rojo entre cien grises, una barra mucho más larga, una línea con otra inclinación. Un buen gráfico usa ese atajo para una sola cosa, la que el lector tiene que ver primero. Si todo está resaltado, nada lo está.

## Qué gráfico para qué pregunta: comparar, distribuir, relacionar, componer, evolucionar

El error más común no es un gráfico feo, sino un gráfico que responde otra pregunta. Antes de abrir cualquier herramienta, Mariana escribe en una línea la pregunta que el gráfico debe responder. Casi todas caen en una de cinco familias, y cada familia tiene sus gráficos:

- **Comparar** cantidades entre categorías («¿qué tienda vende más?»): **barras** ordenadas o puntos sobre un eje común.
- **Distribuir** una variable («¿cómo se reparten los tickets?»): **histograma**, **caja** o violín, como en el capítulo 05.
- **Relacionar** dos variables numéricas («¿más unidades, más gasto?»): **diagrama de dispersión** (*scatter plot*); con muchos puntos, un mapa de calor (*heatmap*) de densidad.
- **Componer** un total en sus partes («¿qué parte entra por tarjeta?»): **barras apiladas al 100 %**; la **torta** (*pie chart*) solo con dos o tres partes.
- **Evolucionar** en el tiempo («¿cómo cambian las ventas por mes?»): **línea**; para varias series, **pequeños múltiplos** (*small multiples*), un panel por serie con la misma escala.

*Diagrama: **Qué gráfico para qué pregunta.** A la izquierda, la pregunta que se hace antes de elegir. A la derecha, las cinco familias, cada una con una pregunta de ejemplo de la cadena, los gráficos que mejor la responden (con un esbozo) y el que conviene evitar. El color de cada familia es solo para separarlas.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html#06-diagrama-2))

> **Imagínalo así.** Las herramientas de una caja no son mejores ni peores: un destornillador es pésimo para clavar y un martillo, para atornillar. Elegir un gráfico es igual. Una torta no es un mal gráfico, es un gráfico para una sola tarea (mostrar qué parte de un todo es cada cosa, con pocas partes), y casi siempre se usa para otra.

Tres detalles separan un gráfico correcto de uno bueno. **Ordena** las barras por valor, salvo que las categorías tengan un orden propio (días de la semana, meses, tramos de edad). **Pon el texto donde se lee**: las etiquetas largas en barras horizontales, el nombre de cada serie al final de su línea en vez de una leyenda aparte. Y **escribe un título que diga la conclusión**, no la descripción: «El Sur cayó 31 % desde julio» le ahorra trabajo al lector; «Ventas del Sur 2026» se lo deja todo.

> **Laboratorio interactivo: Elige el gráfico: una pregunta, cinco opciones y por qué una gana**
>
> Cinco preguntas reales sobre la cadena, cada una con cinco gráficos dibujados con los mismos datos. Elige el que mejor la responde y lee por qué; después prueba los otros para ver qué esconde cada uno.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html#06-lab-2

## La gramática de los gráficos

En 1999, Leland Wilkinson publicó *The Grammar of Graphics*: la idea de que todo gráfico estadístico se arma con las mismas piezas, como una oración con sujeto, verbo y complemento. Hadley Wickham la llevó a R con ggplot2, y en Python la siguen plotnine, Altair y la interfaz `seaborn.objects`. Aunque uses otra herramienta, pensar en capas ordena la cabeza.

> **Imagínalo así.** Una receta no dice «haz un pastel de chocolate»: dice qué ingredientes, en qué molde, a qué temperatura y cómo se decora. Si cambias el molde, no rehaces los ingredientes. La gramática de los gráficos separa igual las decisiones: qué datos, qué columna va a cada propiedad, con qué marca se dibuja y cómo se presenta.

Las piezas son siete. Los **datos**, en forma ordenada. Las **estéticas** (*aesthetics*), que dicen qué columna va a cada canal: `x`, `y`, `color`, `size`. La **geometría** (*geometry*), la marca que se dibuja: punto, línea, barra, área. Las **escalas** (*scales*), que traducen un valor en posición o en color. Las **facetas** (*facets*), que repiten el gráfico en un panel por grupo. Las **coordenadas** (*coordinates*), cartesianas o polares, con sus límites. Y el **tema** (*theme*): fuentes, fondo y rejilla, todo lo que no es dato.

*Diagrama: **Un gráfico armado por capas.** A la izquierda, las siete piezas de la gramática, de los datos al tema. A la derecha, la línea de `seaborn.objects` que corresponde a cada una. Leída de arriba abajo, la columna derecha es un programa completo que dibuja las ventas por mes y por región, un panel por región, con eje desde cero. Cambiar una pieza, por ejemplo la geometría de línea a barra, no obliga a tocar las otras.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html#06-diagrama-3))

Dos consecuencias importan en la práctica. La primera: los datos tienen que estar en **formato largo**, una fila por observación, para que `color="region"` o `col="region"` funcionen; es lo que dejó listo el remodelado del capítulo 04. La segunda: una torta no es un gráfico distinto, es una barra apilada en coordenadas polares. Verlo así explica por qué cuesta leerla: pasó de longitud a ángulo, dos escalones más abajo en el orden de Cleveland y McGill.

## Color, accesibilidad y paletas

El color es el canal más tentador y el más fácil de usar mal. Hay tres tipos de paleta, y cada uno responde a un tipo de dato:

- **Cualitativa** (*qualitative*): tonos distintos sin orden, para categorías como región o canal. Funciona hasta siete u ocho grupos; con más, el ojo ya no los distingue y conviene agrupar o usar facetas.
- **Secuencial** (*sequential*): de claro a oscuro en un solo tono, para cantidades que van de poco a mucho, como las ventas por tienda y día en un mapa de calor.
- **Divergente** (*diverging*): dos tonos que se alejan de un centro neutro, para valores con un punto medio que significa algo: crecimiento contra caída, sobre o bajo la meta.

Alrededor de uno de cada doce hombres y una de cada doscientas mujeres tiene alguna forma de **daltonismo** (*color vision deficiency*), casi siempre dificultad para separar el rojo del verde. Un gráfico que distingue «bien» y «mal» solo con verde y rojo deja afuera a esa parte de la audiencia, que en un comité de diez personas puede ser una. Tres reglas lo evitan: usar paletas pensadas para eso (las de ColorBrewer, `viridis` o la paleta `colorblind` de seaborn), no codificar nada **solo** con color (agregar una etiqueta, una forma o una posición) y comprobar que el gráfico se entiende impreso en escala de grises.

*Diagrama: **Tres paletas y una regla.** A la izquierda, una paleta cualitativa (tonos sin orden, para categorías), una secuencial (un tono de claro a oscuro, para cantidades) y una divergente (dos tonos que se alejan de un centro neutro, para valores contra una meta). A la derecha, el mismo gráfico de dos líneas dos veces: con rojo y verde sin etiquetas, ilegible para quien no distingue esos colores; y con la etiqueta al final de cada línea, que dice quién es quién sin depender del color.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html#06-diagrama-4))

Una última regla de color, quizá la más útil: **gris para el contexto y un color para la historia**. Si el gráfico trata del Sur, el Sur va en color y las otras tres regiones en gris. El lector entiende en un segundo de qué se habla, y el resto queda como referencia.

## Gráficos que engañan: ejes cortados, áreas, doble eje y escalas

La lámina de Hernán no era malintencionada: la hoja de cálculo eligió el eje sola. Pero el efecto es el mismo que si lo hubiera hecho a propósito, y el comité habría discutido un derrumbe que no existía. Edward Tufte propuso en 1983 una medida para estos casos, el **factor de mentira** (*lie factor*): el tamaño del efecto que muestra el gráfico dividido por el tamaño del efecto en los datos. Un gráfico honesto da 1. La lámina de Hernán mostraba una caída de 80 % para una de 30,9 %: factor de mentira 2,6.

> **Imagínalo así.** Un espejo de feria no cambia a la persona que se mira: cambia cómo se ve. Una persona de 1,70 m aparece de 2,50 o de 1,20 según la curva del espejo. Los trucos de un gráfico son espejos de feria: los números de abajo no cambian, pero el ojo los lee estirados o aplastados.

Los trucos más comunes son cinco, y conviene reconocerlos en los gráficos de otros tanto como evitarlos en los propios:

- **El eje cortado en barras.** En una barra, la longitud **es** el dato: si el eje no empieza en cero, la proporción entre barras se rompe. En una línea es distinto: la línea codifica con la posición y la pendiente, y un eje que no empieza en cero es aceptable si el rango está bien rotulado y no exagera. Para barras, siempre desde cero.
- **Las áreas que crecen.** Si un ícono o un círculo crece en alto **y** en ancho según el valor, su área crece al cuadrado: un valor del doble se ve cuatro veces más grande. Las burbujas deben ser proporcionales en área, no en radio, y aun así se comparan mal.
- **El doble eje.** Dos series con dos ejes verticales independientes permiten que quien hace el gráfico elija dónde se cruzan, cuál «sube más» y cuál «alcanza» a la otra. Para comparar series de tamaños distintos es mejor un índice (todas valen 100 en el mismo mes) o dos paneles.
- **La escala.** Una escala logarítmica es correcta para datos que crecen multiplicándose, pero un lector que no la nota lee mal las diferencias. Rotúlala siempre. Y la proporción del gráfico (aplastado o estirado) cambia la impresión de una pendiente sin tocar el eje.
- **El recorte del período.** Mostrar solo los meses que convienen (empezar justo después de un pico o terminar justo antes de una recuperación) cuenta una historia distinta con datos verdaderos. Por eso Lorena pidió comparar siempre contra el mismo período del año anterior.

> **Laboratorio interactivo: El mismo dato en gráficos honestos y engañosos: cambia el eje y mira cómo cambia la historia**
>
> Las ventas mensuales del Sur en 2026, con cinco versiones: honesta, con el eje cortado, con círculos que crecen, con doble eje contra el Norte y aplastada o estirada. Mueve la perilla de cada truco y mira el cambio real de julio a octubre, el cambio que se ve y el factor de mentira.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html#06-lab-1

> **Un caso real.** **El eje invertido (2014).** Un caso público muy citado en cursos de visualización: un gráfico de una agencia de noticias sobre las muertes por armas de fuego en Florida antes y después de una ley de 2005 dibujó el eje vertical invertido, con el cero arriba, siguiendo un estilo de diseño. La línea que en realidad subía (más muertes) se leía como una caída, y el gráfico circuló con la interpretación contraria a los datos. No hubo ningún número falso: bastó una decisión de diseño que rompió una convención que todos los lectores dan por hecha. La lección para cualquier tablero es que las convenciones (el cero abajo, el tiempo a la derecha, el rojo para lo malo) son parte del mensaje, y romperlas exige avisarlo en grande.

Mariana rehízo la lámina para el comité: barras desde cero, el Sur en color, el mismo período de 2025 en gris al lado de cada mes y un título que decía la conclusión, «El Sur cae 23 % interanual desde agosto, las otras regiones crecen 12 %». La caída seguía ahí y era seria, pero ahora el comité discutió la caída real y no la del eje.

## Matplotlib, seaborn y Plotly en la práctica

En Python hay muchas bibliotecas de gráficos, pero tres cubren casi todo el trabajo de un analista, y cada una tiene su lugar:

- **matplotlib** es la base: dibuja cualquier cosa y controla cada detalle (cada eje, cada texto, cada color), a cambio de escribir más código. Las otras dos se apoyan en ella o la imitan. Úsala para gráficos de publicación y para ajustar lo que las demás no dejan.
- **seaborn** está construida sobre matplotlib y piensa en datos ordenados: le das la tabla larga y el nombre de las columnas (`x="mes", y="total", hue="region", col="region"`) y arma el gráfico estadístico completo, con paletas accesibles y facetas en una línea. Su interfaz `seaborn.objects` sigue la gramática de los gráficos.
- **Plotly** hace gráficos **interactivos**: el lector pasa el mouse para ver el valor, hace zoom o apaga una serie de la leyenda. Se guarda como un archivo HTML que se abre en cualquier navegador o se inserta en un tablero (Streamlit, Dash). Su módulo `plotly.express` también recibe tablas largas.

```
import matplotlib.pyplot as plt                          # control total
fig, ax = plt.subplots()
ax.bar(sur["mes"], sur["total"]); ax.set_ylim(0, None)

import seaborn as sns                                    # estadístico, datos largos
sns.relplot(data=mensual, x="mes", y="total", col="region", kind="line")

import plotly.express as px                              # interactivo, a HTML
px.line(mensual, x="mes", y="total", color="region").write_html("ventas.html")
```

Las herramientas de inteligencia de negocios del mercado, como Power BI, Tableau, Looker Studio o Metabase (ejemplos a noviembre de 2026), hacen los mismos gráficos sin código y con las mismas trampas: autoescalan ejes, ofrecen tortas 3D y doble eje con un clic. La gramática y las reglas de este capítulo valen igual; el capítulo 09 vuelve sobre ellas al armar el tablero de Lorena.

> **Laboratorio interactivo: Gráficos con matplotlib en la página**
>
> Las ventas mensuales por región, las tiendas de octubre y una muestra de tickets. Elige un ejemplo (barras, histograma, líneas, pequeños múltiplos o el eje honesto y el engañoso lado a lado), edita el código y ejecútalo: matplotlib dibuja en tu navegador. Antes de cargarlo ves la imagen guardada. seaborn y Plotly no vienen en esta versión de Python para el navegador: pruébalos en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html#06-lab-3

### Práctica (en la terminal): El mismo dato con matplotlib, seaborn y Plotly

Vas a dibujar las ventas de la cadena con las tres bibliotecas: el Sur con el eje honesto y el cortado (matplotlib), los pequeños múltiplos por región y las cajas por formato (seaborn) y un gráfico interactivo que se abre en el navegador (Plotly). Necesitas `limpio/` del capítulo 03 y el entorno con matplotlib, seaborn y plotly que instalaste en el capítulo 05.

```
# Windows
cd $HOME\datos-cadena
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-cadena
source .venv/bin/activate
```

1. Guarda este script como `graficos.py` en la carpeta `datos-cadena`.

```
"""El mismo dato con matplotlib, seaborn y Plotly (capítulo 06)."""
from pathlib import Path

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import pandas as pd
import plotly.express as px
import seaborn as sns

CARPETA = Path.home() / "datos-cadena"
L, SALIDA = CARPETA / "limpio", CARPETA / "graficos"
SALIDA.mkdir(exist_ok=True)
v = pd.read_parquet(L / "ventas.parquet").merge(pd.read_parquet(L / "tiendas.parquet"), on="tienda_id")
v["total"] = v["total"].astype(float)
v["mes"] = v["fecha_hora"].dt.to_period("M").dt.to_timestamp()
mensual = v.groupby(["mes", "region"], as_index=False)["total"].sum()   # formato largo
sur = mensual[(mensual["region"] == "Sur") & (mensual["mes"] >= "2026-01-01")]

# 1. matplotlib: control total. El mismo dato con el eje honesto y con el eje cortado
fig, (a1, a2) = plt.subplots(1, 2, figsize=(10, 3.5))
for ax, desde, titulo in [(a1, 0, "Eje desde 0 (honesto)"), (a2, 22000, "Eje desde 22.000 (engaña)")]:
    ax.bar(sur["mes"].dt.strftime("%m"), sur["total"], color="#d4492f")
    ax.set_ylim(desde, 37000)
    ax.set_title(titulo, loc="left")
    ax.spines[["top", "right"]].set_visible(False)
fig.suptitle("Ventas mensuales del Sur en 2026 (US$)")
fig.savefig(SALIDA / "06-eje.png", dpi=120, bbox_inches="tight"); plt.close(fig)

# 2. seaborn: una línea de código por gráfico estadístico, con paleta para daltonismo
sns.set_theme(style="whitegrid", palette="colorblind")
g = sns.relplot(data=mensual, x="mes", y="total", col="region", col_wrap=2, kind="line", height=2.6, aspect=1.6)
g.set(ylim=(0, None)); g.set_titles("{col_name}"); g.set_axis_labels("", "ventas (US$)")
g.tick_params(axis="x", labelrotation=45)
g.figure.savefig(SALIDA / "06-multiples.png", dpi=120, bbox_inches="tight"); plt.close(g.figure)
ax = sns.boxplot(data=v.sample(20000, random_state=1), x="region", y="total", hue="formato", showfliers=False)
ax.set_title("Total del ticket por región y formato (sin atípicos)")
ax.figure.savefig(SALIDA / "06-cajas.png", dpi=120, bbox_inches="tight"); plt.close(ax.figure)

# 3. Plotly: un gráfico interactivo en un archivo HTML (pasa el mouse por los puntos)
fig = px.line(mensual, x="mes", y="total", color="region", markers=True,
              title="Ventas mensuales por región", labels={"total": "ventas (US$)", "mes": ""},
              color_discrete_sequence=px.colors.qualitative.Safe)
fig.update_yaxes(rangemode="tozero")
fig.write_html(SALIDA / "06-interactivo.html", include_plotlyjs="cdn")
print("Listo:", sorted(p.name for p in SALIDA.glob("06-*")))
```

2. Con el entorno activado, córrelo:

```
# Windows
python graficos.py

# macOS y Linux
python3 graficos.py
```

3. Abre `graficos/06-eje.png` y mide con la vista cuánto parece caer octubre frente a julio en cada panel.
4. Abre `graficos/06-interactivo.html` en el navegador (necesita conexión, porque carga la biblioteca de Plotly desde internet), pasa el mouse por los puntos y haz clic en «Norte» en la leyenda para ocultarlo.
5. Opcional: en `06-multiples.png`, cambia `ylim=(0, None)` por nada (borra ese `g.set(...)`) y compara.

**Qué observar:** en `06-eje.png` los dos paneles tienen las mismas barras, pero en el de la derecha octubre parece la quinta parte de julio; la caída real es de 30,9 %. En los pequeños múltiplos, la misma escala permite ver de un vistazo que el Sur es la única región que cae desde agosto de 2026, y las cajas muestran que en las cuatro regiones las tiendas grandes tienen tickets más altos que las express. El HTML de Plotly da el valor exacto de cada mes al pasar el mouse. Sin el `ylim` desde cero, seaborn ajusta cada eje a los datos y las variaciones se ven más dramáticas.

> **En la práctica.** **La guía de estilo de una página.** Después del comité, Lorena le pidió a Mariana una guía para todos los que hacen gráficos en la oficina. Cabe en una página: escribir primero la pregunta; barras siempre desde cero; un color para la historia y gris para el resto, con la paleta `colorblind`; etiquetas al final de las líneas en vez de leyendas; título con la conclusión y fuente con la fecha de corte abajo; nada de 3D, tortas de más de tres partes ni doble eje. La guía se aplica igual en Python que en la herramienta de tableros.

## La idea clave

Un gráfico es una traducción de números a marcas, y el ojo lee unas marcas mejor que otras: **lo que importa comparar va en posición** sobre una escala común. El gráfico se elige por la pregunta (comparar, distribuir, relacionar, componer o evolucionar) y se arma por capas: datos ordenados, estéticas, geometría, escalas, facetas, coordenadas y tema. El color separa grupos o destaca una historia, nunca carga solo con el significado. Y un gráfico se juzga por lo que el lector entiende: si el eje cortado, el área que crece o el doble eje hacen que vea otro efecto que el de los datos, el factor de mentira se aleja de 1 y el gráfico engaña, aunque cada número sea verdadero.

## Pruébate

### Pruébate

- **¿Por qué un gráfico de barras debe empezar en cero y uno de líneas no siempre?**
  Respuesta: Porque en una barra la longitud es el dato: si el eje se corta, la proporción entre barras deja de corresponder a la de los valores. Una línea codifica con la posición y la pendiente, así que un eje que no empieza en cero es aceptable si está bien rotulado y no exagera.
- **Las ventas del Sur cayeron 30,9 % de julio a octubre, pero un gráfico muestra una caída de 80 %. ¿Cuál es su factor de mentira?**
  Respuesta: Unos 2,6: el efecto que muestra (80 %) dividido por el efecto real (30,9 %). Un gráfico honesto tiene factor 1.
- **Mariana quiere mostrar las ventas de octubre de las doce tiendas. ¿Barras o torta? ¿Por qué?**
  Respuesta: Barras ordenadas: comparar doce cantidades parecidas es una tarea de posición y longitud, que el ojo juzga bien; con doce porciones de torta, los ángulos se comparan mal.
- **¿Qué tipo de paleta usarías para el crecimiento interanual por tienda, con tiendas que crecen y otras que caen?**
  Respuesta: Una divergente: dos tonos que se alejan de un centro neutro en 0 %, uno para el crecimiento y otro para la caída.
- **¿Por qué no conviene distinguir dos series solo con rojo y verde?**
  Respuesta: Porque cerca de uno de cada doce hombres tiene dificultad para separar esos colores. Hay que usar una paleta accesible y agregar otra señal, como una etiqueta al final de cada línea.
- **¿Qué aporta seaborn sobre matplotlib y qué aporta Plotly?**
  Respuesta: seaborn arma gráficos estadísticos completos desde una tabla larga con pocas líneas (facetas, paletas accesibles, cajas por grupo); Plotly hace gráficos interactivos que se guardan como HTML, con valores al pasar el mouse y zoom.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la relación «datos-tinta» (*data-ink ratio*) de Edward Tufte y qué críticas ha recibido?
   Pista: busca «data-ink ratio chartjunk estudios de memoria».
2. ¿Cómo se calcula una escala logarítmica y en qué tipo de datos de negocio conviene usarla?
3. ¿Qué es un gráfico de pendiente (*slopegraph*) y cuándo es mejor que dos barras para comparar dos momentos?
4. ¿Qué es la percepción de luminosidad uniforme y por qué la paleta «jet» o arcoíris engaña en un mapa de calor?
   Pista: busca «perceptually uniform colormap viridis».
5. ¿Qué es Vega-Lite y cómo se relaciona Altair con la gramática de los gráficos?
   Pista: busca la documentación de Altair.

## Para saber más

### Para saber más

- [Fundamentals of Data Visualization](https://clauswilke.com/dataviz/) · el libro abierto de Claus Wilke, con un capítulo por tipo de pregunta, en inglés
- [seaborn: An introduction to seaborn](https://seaborn.pydata.org/tutorial/introduction.html) · datos ordenados, facetas y paletas, en inglés
- [ColorBrewer](https://colorbrewer2.org/) · paletas cualitativas, secuenciales y divergentes, con filtro para daltonismo
- [Plotly Express en Python](https://plotly.com/python/plotly-express/) · gráficos interactivos desde tablas largas, en inglés

---

# Minería de datos: asociación y segmentación

*Verónica Peña, jefa de mercadeo de Almacenes Ejemplo, quiere saber qué se compra junto y qué grupos de clientes tiene. Este capítulo responde con dos herramientas de descubrimiento que no predicen nada: las reglas de asociación con Apriori sobre 197.576 canastas y la segmentación RFM de 5.888 socios del Club Ejemplo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/07-mineria-de-datos.html.

## Qué es minar datos y en qué se distingue de predecir

Los datos de la cadena ya están limpios, unidos y explorados. Mariana Solís tiene en `limpio/` cada ticket de 22 meses, cada línea de producto y cada socio del Club Ejemplo. Un martes la llama Verónica Peña, la jefa de mercadeo, con dos preguntas que no traen hipótesis: «¿Qué cosas compra la gente junta? Quiero armar promociones que tengan sentido. Y ¿qué tipos de clientes tenemos? No puedo mandarle el mismo cupón a todos».

Ninguna de las dos pide adivinar un número. Verónica no pregunta cuánto se va a vender en diciembre ni si una clienta va a volver. Pregunta qué hay en los datos que todavía nadie vio. Ese es el terreno de la **minería de datos** (*data mining*): buscar patrones en datos grandes sin decir de antemano cuál es la respuesta correcta.

> **Imagínalo así.** Un geólogo que recorre un cerro con un martillo no sabe qué va a encontrar: golpea, mira las vetas y anota lo que se repite. Un ingeniero que diseña un puente, en cambio, sabe exactamente qué quiere calcular: cuánto peso aguanta. Minar datos se parece al geólogo; predecir, al ingeniero. Los dos trabajan con la misma roca, pero con preguntas distintas.

La diferencia técnica está en la **etiqueta** (*label*): la respuesta conocida que acompaña a cada fila. Para predecir si un cliente se irá, hace falta una tabla de clientes pasados donde ya se sabe quién se fue y quién no; el modelo aprende esa relación y la aplica a clientes nuevos. Eso es **aprendizaje supervisado** (*supervised learning*), y se juzga comparando sus predicciones con lo que de verdad pasó. La minería de este capítulo es **descriptiva** o **no supervisada** (*unsupervised*): no hay etiqueta. Los tickets no dicen «esta canasta es de asado»; el patrón aparece porque se repite.

Por eso cambian también la forma de juzgar el resultado. Un modelo predictivo tiene una nota: acertó el 87 % de las veces. Una regla de asociación o un segmento no tienen una respuesta correcta con qué compararse. Valen si son estables (aparecen otra vez con datos nuevos), si se entienden y si llevan a una decisión. Ese juicio lo hace una persona que conoce el negocio, y es parte del método, no un adorno.

*Diagrama: **Minar frente a predecir.** A la izquierda, en morado (el color de «modelar» en el ciclo del curso), la minería: datos sin respuesta, patrones que salen solos y una persona que decide si sirven. A la derecha, la predicción: datos con la respuesta ya conocida, un modelo que la aprende y una predicción que se compara con la realidad. Fíjate en la última línea de cada lado: la minería se juzga por su utilidad; la predicción, por su acierto.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/07-mineria-de-datos.html#07-diagrama-1))

En el ciclo del análisis, este capítulo y el siguiente son el paso de **modelar**. Aquí los modelos son modestos y transparentes a propósito: contar, dividir y ordenar. No necesitan entrenamiento y cualquiera puede revisar la cuenta. Los modelos predictivos (regresión, árboles, k-means como agrupamiento estadístico) están en el curso de Aprendizaje automático (https://aaramirez.github.io/aprendizaje-estadistico/temario.html).

## Reglas de asociación: soporte, confianza y *lift*

El **análisis de la canasta de mercado** (*market basket analysis*) mira cada ticket como un conjunto de productos y busca los que aparecen juntos más de lo esperable. El resultado se escribe como una **regla de asociación** (*association rule*): «si la canasta tiene pasta, entonces también tiene salsa de tomate», o en corto, pasta → salsa. Lo de la izquierda es el **antecedente** (*antecedent*) y lo de la derecha, el **consecuente** (*consequent*). Cada lado puede tener más de un producto: {carne para asar, carbón} → cerveza.

La regla no dice que la pasta cause la salsa, ni que el cliente piense en una antes que en la otra. Dice que en los datos aparecen juntas. Para saber si eso vale algo hacen falta tres números.

> **Imagínalo así.** Piensa en las personas que entran a una ferretería un sábado. Muchas compran tornillos: eso solo no es noticia. Lo interesante es que casi todos los que compran un taladro se llevan también tarugos, mucho más que el cliente promedio. El soporte dice cuántas veces pasa algo; la confianza, qué tan seguido se cumple la regla; y el *lift*, cuánto mejor es que adivinar al azar.

El **soporte** (*support*) de un conjunto de productos es la proporción de todas las canastas que lo contienen. En Almacenes Ejemplo, pasta y salsa van juntas en el 10,85 % de los 197.576 tickets. El soporte filtra lo raro: una pareja que aparece en diez canastas de doscientas mil puede ser casualidad y, aunque no lo sea, no justifica una campaña.

La **confianza** (*confidence*) de la regla A → B es la proporción de las canastas con A que también tienen B. De las canastas con pasta, el 72,7 % lleva salsa. Es una probabilidad condicional, P(B | A) (está en Probabilidad, https://aaramirez.github.io/mate-probabilidad/temario.html), y tiene dirección: salsa → pasta no es lo mismo que pasta → salsa, porque el denominador cambia.

El ***lift*** (elevación) compara la confianza con el soporte del consecuente solo: lift = confianza(A → B) / soporte(B). La salsa está en el 12,0 % de todas las canastas, pero en el 72,7 % de las que llevan pasta, así que el lift es 6,05. Si el lift vale 1, saber que la canasta tiene A no cambia nada: los productos son independientes. Si vale más que 1, se compran juntos más que por azar. Si vale menos que 1, se compran juntos *menos* que por azar.

*Diagrama: **Soporte, confianza y lift con cien canastas.** A la izquierda, cien tickets como una cuadrícula, con las proporciones reales de la cadena: 15 llevan pasta, 12 llevan salsa y 11 llevan las dos. A la derecha, las tres medidas calculadas con esos mismos cuadros. Para leerla, cuenta: el soporte usa los cien cuadros como denominador; la confianza, solo los 15 con pasta; el lift divide la confianza por la proporción de salsa en toda la cuadrícula.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/07-mineria-de-datos.html#07-diagrama-2))

El lift existe para desactivar una trampa. La leche está en el 28,0 % de todos los tickets de la cadena. Por eso cualquier regla que termine en leche parte con una confianza de alrededor de 28 % aunque no signifique nada. «Pollo entero → leche» tiene una confianza de 26,3 %: suena a «uno de cada cuatro», pero su lift es 0,94, lo mismo que cualquier canasta. «Gaseosa → leche» tiene lift 0,56: quien lleva gaseosa compra leche *menos* que el promedio, porque son compras de ocasiones distintas. En cambio, «café → leche» tiene confianza 71,4 % y lift 2,55: esa sí es una pareja del desayuno.

| Regla en Almacenes Ejemplo | Soporte | Confianza | Lift |
|---|---|---|---|
| pañales → toallitas húmedas | 3,48 % | 62,0 % | 14,18 |
| {carne para asar, carbón} → cerveza | 4,71 % | 70,8 % | 7,38 |
| carne para asar → carbón | 6,65 % | 57,9 % | 6,89 |
| pasta → salsa de tomate | 10,85 % | 72,7 % | 6,05 |
| pan de molde → mantequilla | 5,30 % | 33,7 % | 2,76 |
| papas fritas → gaseosa | 7,33 % | 45,2 % | 2,73 |
| leche → café | 8,70 % | 31,1 % | 2,55 |

Las reglas de la tabla cuentan **misiones de compra** (*shopping missions*): la canasta del bebé, la del asado, la de la cena rápida, la del desayuno. Para Verónica eso vale más que cada regla suelta, porque una promoción se piensa para una ocasión, no para un par de códigos de producto.

> **Laboratorio interactivo: La canasta de compras: mueve el soporte y la confianza mínimos y mira qué reglas aparecen**
>
> Una muestra de 2.000 canastas de la cadena. Mueve el soporte mínimo y mira cuántos conjuntos cuenta Apriori en cada nivel; mueve la confianza y mira qué reglas sobreviven. Ordénalas por lift o por confianza y toca una para ver de dónde sale cada número. Prueba un soporte de 8 % o más: ¿qué pasa con los pañales?
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/07-mineria-de-datos.html#07-lab-1

## El algoritmo Apriori

Encontrar las reglas parece fácil: contar todas las combinaciones de productos y quedarse con las frecuentes. El problema es cuántas son. Con 48 productos hay 1.128 pares, 17.296 tríos y 194.580 cuartetos posibles; todos los subconjuntos juntos superan los 280 billones. Una cadena real tiene miles de productos. Contarlo todo no es una opción.

El algoritmo **Apriori**, publicado por Rakesh Agrawal y Ramakrishnan Srikant en 1994, resuelve esto con una observación simple: **si un conjunto no es frecuente, ningún conjunto más grande que lo contenga puede serlo**. Si pasta y pañales aparecen juntos en el 0,56 % de las canastas, pasta, pañales y cualquier otra cosa aparecerán en el 0,56 % o menos. No hace falta contar esos tríos. Esta propiedad se llama **antimonotonía del soporte** (*downward closure*), y es la que da nombre al algoritmo: lo que se sabe *a priori* de los niveles chicos poda los niveles grandes.

> **Imagínalo así.** Para armar un equipo de tres personas que se lleven bien, no pruebas todos los tríos posibles. Primero miras qué parejas se llevan bien. Si Rosa y Pedro no se soportan, cualquier trío con los dos está condenado y lo descartas sin reunirlos. Solo sientas a la mesa los tríos en que cada pareja ya funcionó.

El algoritmo trabaja por niveles:

1. Cuenta cada producto suelto y se queda con los que superan el soporte mínimo.
2. Arma los pares candidatos solo con productos frecuentes, los cuenta y se queda con los frecuentes.
3. Arma los tríos candidatos uniendo pares frecuentes, y antes de contarlos **poda** los que contienen algún par que no fue frecuente.
4. Repite hasta que no quede ningún candidato.
5. Con los conjuntos frecuentes ya contados, genera las reglas: para cada conjunto prueba cada forma de partirlo en antecedente y consecuente, y se queda con las que superan la confianza mínima.

El paso 5 no necesita volver a leer los datos: la confianza de {carne, carbón} → cerveza es el soporte del trío dividido por el soporte del par, y los dos ya se contaron.

*Diagrama: **Apriori sobre cuatro productos, con soporte mínimo de 2 %.** Cada nivel tiene los conjuntos de un tamaño, con su soporte real en la cadena. Los morados son frecuentes; los naranjos punteados se contaron y no llegaron al 2 %; los grises ni siquiera se contaron. Sigue las líneas: pasta + pañales (0,56 %) y salsa + pañales (0,45 %) no son frecuentes, así que los tres tríos con pañales y el cuarteto se descartan sin mirar los datos. Leche + pasta + salsa sí se cuenta, porque sus tres pares son frecuentes, y queda en 1,75 %.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/07-mineria-de-datos.html#07-diagrama-3))

Elegir los mínimos es una decisión, no un cálculo. Con un soporte de 5 % la cadena tiene 48 conjuntos frecuentes y casi ninguno de más de dos productos; con 2 %, 154; con 1 %, 325, entre ellos 20 cuartetos. Bajar el soporte encuentra las misiones de compra de productos menos frecuentes (pañales y toallitas están en menos del 6 % de las canastas), pero también llena la lista de combinaciones que aparecen por casualidad. Una práctica habitual es empezar alto, bajar de a poco y quedarse con las reglas que además tienen un lift claramente mayor que 1.

### Práctica (en la terminal): Reglas de asociación de toda la cadena con mlxtend

Vas a correr Apriori sobre las 197.576 canastas con la biblioteca **mlxtend**, que trae `apriori` y `association_rules` listas para usar con pandas. Necesitas la carpeta `datos-cadena` con `limpio/` (capítulo 03) y el entorno virtual del capítulo 02. mlxtend pesa poco.

```
# Windows
cd $HOME\datos-cadena
.venv\Scripts\activate
pip install mlxtend

# macOS y Linux
cd ~/datos-cadena
source .venv/bin/activate
pip install mlxtend
```

1. Guarda este script como `canastas.py` en la carpeta `datos-cadena`:

```
"""Reglas de asociación en las canastas de Almacenes Ejemplo, con Apriori (mlxtend)."""
from pathlib import Path

import pandas as pd
from mlxtend.frequent_patterns import apriori, association_rules

LIMPIO = Path.home() / "datos-cadena" / "limpio"
detalle = pd.read_parquet(LIMPIO / "detalle.parquet", columns=["ticket_id", "producto_id"])
productos = pd.read_parquet(LIMPIO / "productos.parquet", columns=["producto_id", "nombre"])

# Una fila por canasta (ticket), una columna por producto: ¿lo llevó?
lineas = detalle.merge(productos, on="producto_id")
canastas = pd.crosstab(lineas["ticket_id"], lineas["nombre"]) > 0
print(f"{canastas.shape[0]:,} canastas × {canastas.shape[1]} productos".replace(",", "."))

# Paso 1: conjuntos frecuentes (soporte mínimo 1 %)
frecuentes = apriori(canastas, min_support=0.01, use_colnames=True)
tamanos = frecuentes["itemsets"].map(len).value_counts().sort_index()
print("Conjuntos frecuentes por tamaño:", tamanos.to_dict())

# Paso 2: reglas con confianza de al menos 50 % y lift mayor que 1,2
reglas = association_rules(frecuentes, metric="confidence", min_threshold=0.5)
reglas = reglas[reglas["lift"] > 1.2].sort_values("lift", ascending=False)
reglas["si_compra"] = reglas["antecedents"].map(lambda s: " + ".join(sorted(s)))
reglas["tambien"] = reglas["consequents"].map(lambda s: " + ".join(sorted(s)))
print(f"{len(reglas)} reglas. Las 12 con más lift:")
pd.set_option("display.width", 160)
print(reglas[["si_compra", "tambien", "support", "confidence", "lift"]].head(12).round(3).to_string(index=False))

# Confianza sin lift: lo que aporta saber el antecedente
leche = canastas["Leche entera 1 L"]
print(f"\nLa leche está en el {leche.mean():.1%} de todas las canastas.")
for p in ["Café molido 250 g", "Pollo entero", "Gaseosa 2 L"]:
    a = canastas[p]
    conf = (a & leche).sum() / a.sum()
    print(f"{p} → leche: confianza {conf:.1%}, lift {conf / leche.mean():.2f}")
```

2. Con el entorno activado, córrelo (tarda unos segundos):

```
# Windows
python canastas.py

# macOS y Linux
python3 canastas.py
```

3. Cambia `min_support=0.01` por `0.05` y vuelve a correrlo. Anota cuántos conjuntos y cuántas reglas quedan.

**Qué observar:** con soporte de 1 % salen 46 productos, 164 pares, 95 tríos y 20 cuartetos frecuentes, y 181 reglas. Arriba aparecen las misiones del bebé y del asado. Fíjate en las dos primeras: «leche + toallitas → pañales» tiene más lift que «toallitas → pañales», pero solo porque agrega un producto que está en todas partes; es la misma regla, partida en un grupo más chico. Al final, la leche muestra la trampa de la confianza: el pollo y la gaseosa tienen lift menor que 1. Con soporte de 5 % la lista se reduce a pares de productos de todos los días y desaparecen los pañales.

> **Un caso real.** **La leyenda de los pañales y la cerveza.** La historia más repetida de la minería de datos dice que un supermercado de Estados Unidos descubrió que los hombres que compraban pañales al atardecer también llevaban cerveza, puso las dos cosas juntas y sus ventas se dispararon. Quienes participaron del análisis original, a comienzos de los años noventa para una cadena de farmacias, contaron después otra versión: la correlación apareció en los datos, pero la cadena nunca movió las cervezas ni midió ningún efecto. El resto lo agregaron las presentaciones comerciales. La lección sirve igual: una regla con buen lift es una hipótesis para probar, no un resultado de negocio.

## Segmentación descriptiva: RFM (recencia, frecuencia y monto)

La segunda pregunta de Verónica es sobre personas: ¿qué tipos de clientes hay? El Club Ejemplo identifica al 61,9 % de los tickets, así que para 5.888 socios con compras se puede reconstruir su historia. Hay muchas formas de agruparlos; la más usada en el comercio desde hace décadas, porque se explica en una frase y se calcula con una agrupación, es **RFM**.

RFM describe a cada cliente con tres números:

- **Recencia** (*recency*): cuántos días pasaron desde su última compra hasta la fecha de referencia. Menos es mejor.
- **Frecuencia** (*frequency*): cuántas compras hizo en el período.
- **Monto** (*monetary*): cuánto gastó en total.

> **Imagínalo así.** El dueño de un almacén de barrio no necesita una base de datos para conocer a sus clientes: sabe quién vino ayer, quién viene todos los días y quién gasta mucho cuando viene. También nota cuando un cliente de todos los días deja de aparecer. RFM es escribir esa intuición con tres columnas, para 5.888 personas a la vez.

Con la tabla de tickets limpia, los tres números salen de una sola agrupación por cliente: la fecha máxima, la cuenta de tickets y la suma de los montos. Lo que sigue es convertirlos en **puntajes** (*scores*) comparables. Se ordena a los clientes por cada variable y se los parte en cinco grupos del mismo tamaño, los **quintiles** (*quintiles*), con puntajes de 1 a 5. En la recencia el orden se invierte: el quintil con menos días recibe 5. Al 1 de noviembre de 2026, R5 son los que compraron en los últimos 7 días y R1, los que llevan 68 días o más sin venir; F5 son los que compraron 27 veces o más.

Con dos puntajes, R y F, se arma una cuadrícula de cinco por cinco, y cada zona recibe un nombre que el negocio entiende. La tabla de reglas es una convención: hay muchas versiones y ninguna es «la correcta». En este curso se usa esta, con los datos al 1 de noviembre de 2026:

| Segmento | Regla | Clientes | % del monto | Qué significa |
|---|---|---|---|---|
| Campeones | R ≥ 4 y F ≥ 4 | 1.257 (21,3 %) | 41,8 % | compraron hace poco y vienen seguido |
| Leales | R ≥ 3 y F ≥ 3 | 1.165 (19,8 %) | 22,0 % | vienen con regularidad |
| Nuevos | R ≥ 4 y F ≤ 2 | 708 (12,0 %) | 4,8 % | compraron hace poco, pero pocas veces |
| Necesitan atención | R = 3 y F ≤ 2 | 403 (6,8 %) | 2,9 % | ni muy recientes ni muy frecuentes |
| En riesgo | R ≤ 2 y F ≥ 3 | 1.111 (18,9 %) | 19,7 % | compraban seguido y dejaron de venir |
| Dormidos | R ≤ 2 y F ≤ 2 | 1.244 (21,1 %) | 8,9 % | pocas compras y hace mucho |

El monto se calcula y se guarda (M), pero en esta versión no entra en la regla, porque en un supermercado de barrio sigue de cerca a la frecuencia: quien viene más gasta más. En negocios donde una sola compra grande importa, como muebles o viajes, M pesa tanto como F.

La distribución del valor es la primera noticia para Verónica: una quinta parte de los socios trae más del 40 % del monto. La segunda es el segmento «en riesgo»: 1.111 personas que eran buenas clientas y ya no vienen, con casi un 20 % de las compras históricas. Es el grupo al que conviene llamar primero.

*Diagrama: **RFM paso a paso, con Gloria Méndez.** De izquierda a derecha: sus 126 tickets en T07, la fila con sus tres números, los puntajes por quintiles, el segmento y la acción. Abajo, el mismo cálculo con fecha de referencia 1 de agosto: con la misma frecuencia y el mismo monto, la recencia de 0 días la pone entre los campeones. Lee la figura como una cadena de transformaciones; cada caja es una línea de código de la práctica.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/07-mineria-de-datos.html#07-diagrama-4))

Gloria Méndez es la clienta con más compras de la cadena: 126 tickets y US$ 2.368,64 entre enero de 2025 y julio de 2026, siempre en T07 Sur Puerto. Al 1 de agosto de 2026 es R5 F5 M5, una campeona. Su última compra es del 31 de julio a las 13:31. Al 1 de noviembre lleva 92 días sin venir: sigue siendo F5 y M5, pero es R1, y la regla la pone en «en riesgo». Su historia no cambió; cambió la fecha desde la que se mira. Por eso RFM es una foto, se recalcula cada mes, y lo más informativo no es en qué segmento está alguien, sino quién se movió de segmento.

> **Laboratorio interactivo: Segmenta a los clientes con RFM y mira el tamaño y el valor de cada grupo**
>
> Los 5.888 socios del Club Ejemplo con compras. Cambia la fecha de referencia entre el 1 de agosto y el 1 de noviembre de 2026 y sigue la «G» de Gloria en la cuadrícula. Pasa de quintiles a terciles y mira cómo engordan los segmentos. Filtra por región: ¿qué le pasa al Sur entre agosto y noviembre?
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/07-mineria-de-datos.html#07-lab-2

### Práctica (en la terminal): La segmentación RFM del Club Ejemplo con pandas

Vas a calcular RFM para todos los socios a una fecha de referencia que eliges, ver el tamaño y el valor de cada segmento y guardar el resultado. Usa el mismo entorno de la práctica anterior; no hace falta instalar nada más.

1. Guarda este script como `rfm.py` en la carpeta `datos-cadena`:

```
"""Segmentación RFM de los clientes del Club Ejemplo. Uso: python rfm.py [AAAA-MM-DD]"""
import sys
from pathlib import Path

import pandas as pd

CARPETA = Path.home() / "datos-cadena"
REF = pd.Timestamp(sys.argv[1] if len(sys.argv) > 1 else "2026-11-01")
ventas = pd.read_parquet(CARPETA / "limpio" / "ventas.parquet")
clientes = pd.read_parquet(CARPETA / "limpio" / "clientes.parquet", columns=["cliente_id"])

# Solo socios reales (sin tickets anónimos ni los 20 cliente_id que no existen) y antes de la fecha
club = ventas[ventas["cliente_id"].isin(clientes["cliente_id"]) & (ventas["fecha_hora"] < REF)]
rfm = club.groupby("cliente_id").agg(ultima=("fecha_hora", "max"),
                                     frecuencia=("ticket_id", "count"),
                                     monto=("total", "sum"),
                                     tienda=("tienda_id", lambda t: t.mode().iloc[0]))
rfm["recencia"] = (REF - rfm["ultima"]).dt.days

# Puntajes de 1 a 5 por quintiles (en la recencia, menos días es mejor)
rfm["R"] = pd.qcut(rfm["recencia"].rank(method="first"), 5, labels=[5, 4, 3, 2, 1]).astype(int)
rfm["F"] = pd.qcut(rfm["frecuencia"].rank(method="first"), 5, labels=[1, 2, 3, 4, 5]).astype(int)
rfm["M"] = pd.qcut(rfm["monto"].rank(method="first"), 5, labels=[1, 2, 3, 4, 5]).astype(int)

def segmento(r, f):
    if r >= 4 and f >= 4: return "Campeones"
    if r >= 3 and f >= 3: return "Leales"
    if r >= 4: return "Nuevos"
    if r <= 2 and f >= 3: return "En riesgo"
    if r <= 2: return "Dormidos"
    return "Necesitan atención"

rfm["segmento"] = [segmento(r, f) for r, f in zip(rfm["R"], rfm["F"])]
resumen = rfm.groupby("segmento").agg(clientes=("monto", "size"), monto=("monto", "sum"),
                                       recencia=("recencia", "median"), frecuencia=("frecuencia", "median"))
resumen["%_clientes"] = (100 * resumen["clientes"] / resumen["clientes"].sum()).round(1)
resumen["%_monto"] = (100 * resumen["monto"] / resumen["monto"].sum()).round(1)
print(f"RFM al {REF:%Y-%m-%d}: {len(rfm)} clientes")
print(resumen.sort_values("monto", ascending=False).round(1).to_string())
print("\nGloria Méndez:", rfm.loc[2077, ["recencia", "frecuencia", "monto", "R", "F", "M", "segmento"]].to_dict())
print("\nSegmentos de los clientes de T07 (en %):")
print((rfm[rfm["tienda"] == "T07"]["segmento"].value_counts(normalize=True) * 100).round(1).to_string())
rfm.to_csv(CARPETA / f"rfm_{REF:%Y-%m-%d}.csv")
```

2. Córrelo dos veces, con la fecha de hoy del curso y con la de agosto:

```
# Windows
python rfm.py
python rfm.py 2026-08-01

# macOS y Linux
python3 rfm.py
python3 rfm.py 2026-08-01
```

3. Compara las dos salidas: el tamaño de cada segmento, el segmento de Gloria y la mezcla de segmentos de T07.

**Qué observar:** al 1 de noviembre hay 5.888 clientes y los números coinciden con la tabla del texto (campeones 21,3 % de los clientes y 41,8 % del monto). Gloria pasa de «Campeones» (recencia 0) a «En riesgo» (recencia 92) con la misma frecuencia y el mismo monto. Entre los clientes de T07, «en riesgo» sube de 19,0 % a 25,5 % y «campeones» baja de 20,5 % a 15,1 %; en el resto de la cadena no pasa algo así. El script deja `rfm_2026-11-01.csv` y `rfm_2026-08-01.csv` para los capítulos siguientes.

## Leer y validar un segmento con el negocio

Un segmento no es un hallazgo hasta que alguien lo puede usar. Antes de mostrarle la tabla a Verónica, Mariana revisa cada grupo con cuatro preguntas que valen para cualquier segmentación, sea RFM, reglas de negocio o un algoritmo:

- **¿Tiene un tamaño útil?** Un segmento de 40 personas no justifica una campaña; uno con el 60 % de los clientes no distingue a nadie. Los seis de RFM van del 7 % al 21 %.
- **¿Es distinto de los demás en lo que importa?** La recencia mediana va de 6 días en los campeones a 80 en los dormidos, y el monto medio de unos US$ 620 en los campeones a unos US$ 130 en los nuevos y los dormidos. Si dos segmentos tuvieran los mismos números, sobraría uno.
- **¿Es estable?** Mariana compara agosto con noviembre. De los 1.246 campeones de agosto, 696 siguen siéndolo y 299 pasaron a «en riesgo». Un segmento que se rearmara entero cada mes no serviría para planificar.
- **¿Lleva a una acción y tiene dueño?** «Campeones»: cuidarlos, no regalarles descuentos que no necesitan. «Nuevos»: una segunda compra. «En riesgo»: averiguar por qué se fueron y recuperarlos. Si nadie sabe qué hacer con un grupo, el grupo no sirve, aunque la estadística esté bien.

La validación más importante es la última conversación: llevar el segmento a quien conoce el terreno y preguntar si tiene sentido. Los números dicen *qué* grupos hay; el negocio dice *por qué* existen y si una acción puede moverlos. Un segmento que contradice lo que saben los encargados de tienda no siempre está mal, pero obliga a revisar los datos antes de actuar.

> **En la práctica.** **El «en riesgo» que no era un problema de mercadeo.** Verónica quería mandar un cupón de regreso a los 1.111 clientes en riesgo. Antes, Mariana separó a los campeones de agosto por tienda habitual: en el resto de la cadena, el 22 % había pasado a «en riesgo»; entre los de T07 Sur Puerto, el 40 %. Gloria Méndez era una de ellos. Un cupón no explica por qué los mejores clientes de una sola tienda dejan de venir el mismo mes. Verónica decidió esperar: el cupón salió para el resto, y la pregunta de T07 pasó a la lista de Hernán Ibáñez, el gerente del Sur. Las reseñas del capítulo 08 dan la primera pista.

RFM es una segmentación por **reglas** (*rule-based*): los cortes los decide una persona y cualquiera puede revisarlos. La alternativa es dejar que un algoritmo de **agrupamiento** (*clustering*), como k-means, encuentre los grupos midiendo distancias entre clientes. Encuentra formas que nadie imaginó, pero sus grupos hay que nombrarlos y explicarlos después, y cambian si cambian las variables o su escala. Cómo funciona k-means, cómo se elige el número de grupos y cuándo falla están en el capítulo de aprendizaje no supervisado de Aprendizaje automático (https://aaramirez.github.io/aprendizaje-estadistico/temario.html). Las cuatro preguntas de esta sección valen igual para sus resultados.

> **Laboratorio interactivo: Apriori y RFM en pandas, en la página**
>
> El código de la minería con pandas corriendo en tu navegador, sobre la muestra de 2.000 canastas y los 5.888 socios. Elige un ejemplo: la tabla de canastas, el soporte de cada producto, una regla calculada a mano, todos los pares con una multiplicación de matrices o los puntajes RFM. Antes de cargar Python ves el resultado guardado; después puedes cambiar el código, por ejemplo el umbral de soporte o las reglas de los segmentos, y ejecutarlo.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/07-mineria-de-datos.html#07-lab-3

## La idea clave

Minar datos es buscar patrones sin una respuesta correcta de antemano, y por eso se juzga por su utilidad y su estabilidad, no por su acierto. Las reglas de asociación cuentan qué se compra junto con tres números: el soporte dice qué tan común es la combinación, la confianza qué tan seguido se cumple la regla y el lift cuánto mejor es que el azar; sin el lift, los productos que están en todas partes parecen asociados con todo. Apriori hace posible contar porque poda cualquier combinación que contenga una parte infrecuente. RFM resume a cada cliente en recencia, frecuencia y monto, los convierte en puntajes y les pone nombres que el negocio entiende. Un segmento vale cuando tiene un tamaño útil, se distingue de los demás, se mantiene en el tiempo y lleva a una acción que alguien valida.

## Pruébate

### Pruébate

- **Una regla tiene confianza de 30 % y su consecuente está en el 30 % de todas las canastas. ¿Qué lift tiene y qué significa?**
  Respuesta: Lift = 0,30 / 0,30 = 1: saber que la canasta tiene el antecedente no cambia la probabilidad del consecuente. Los productos son independientes y la regla no aporta nada, aunque «30 %» suene bien.
- **¿Por qué pasta → salsa y salsa → pasta tienen el mismo soporte y el mismo lift, pero distinta confianza?**
  Respuesta: El soporte cuenta las canastas con las dos cosas y el lift es simétrico (soporte del par dividido por el producto de los soportes). La confianza divide por las canastas del antecedente, que son distintas: 15 de cada 100 con pasta y 12 con salsa.
- **En un nivel de Apriori, el par {café, pañales} no alcanzó el soporte mínimo. ¿Hace falta contar el trío {café, pañales, leche}?**
  Respuesta: No. Si el par no es frecuente, cualquier conjunto que lo contenga aparece en igual o menos canastas, así que tampoco puede serlo. Apriori lo descarta sin leer los datos.
- **¿Por qué Gloria Méndez es «Campeones» al 1 de agosto y «En riesgo» al 1 de noviembre, si su frecuencia y su monto son los mismos?**
  Respuesta: Porque RFM depende de la fecha de referencia. Su recencia pasó de 0 a 92 días, su puntaje R bajó de 5 a 1 y la regla de segmentos la movió. Es lo esperado: dejó de comprar.
- **Un analista encuentra un segmento de 35 clientes con un comportamiento muy particular. ¿Por qué podría no servir aunque sea real?**
  Respuesta: Porque es demasiado chico para justificar una acción propia y puede cambiar por completo el mes siguiente. Un segmento tiene que tener un tamaño útil, ser estable y llevar a una decisión.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo FP-Growth y por qué suele ser más rápido que Apriori cuando hay muchos productos?
   Pista: busca «FP-tree» y la función `fpgrowth` de mlxtend.
2. La tabla de `association_rules` trae también las columnas `leverage` y `conviction`. ¿Qué miden y cuándo conviene usarlas en lugar del lift?
3. ¿Qué es el valor de vida del cliente (CLV, *customer lifetime value*) y cómo se relaciona con los tres números de RFM?
4. ¿En qué se diferencian las reglas de asociación de la minería de secuencias, que busca lo que se compra *después* y no *junto*?
   Pista: busca «sequential pattern mining» y el algoritmo GSP.
5. Si se prueban miles de reglas, algunas tendrán buen lift por pura casualidad. ¿Cómo se relaciona esto con el problema de las comparaciones múltiples?

## Para saber más

### Para saber más

- [mlxtend: Apriori](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/apriori/) · la función que usa la práctica, con ejemplos, en inglés
- [mlxtend: reglas de asociación](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/association_rules/) · todas las métricas de una regla, en inglés
- [Fast Algorithms for Mining Association Rules](https://www.vldb.org/conf/1994/P487.PDF) · el artículo original de Apriori, de Agrawal y Srikant (1994), en inglés
- [pandas: qcut](https://pandas.pydata.org/docs/reference/api/pandas.qcut.html) · cortar una variable en cuantiles, como en los puntajes RFM, en inglés

---

# Minería de texto clásica

*Las 1.112 reseñas de Almacenes Ejemplo dicen cosas que ninguna columna de ventas registra. Este capítulo las convierte en números con las técnicas clásicas: limpiar y cortar el texto, contar palabras en una bolsa, pesarlas con TF-IDF para ver qué distingue a cada tienda y medir el sentimiento con un diccionario, sabiendo dónde se equivoca.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/08-mineria-de-texto.html.

## El texto como dato: documentos, corpus y tokens

La tercera pregunta de Verónica Peña llegó con la segunda: «Y las reseñas, ¿qué dicen? Tenemos más de mil y nadie las lee». Almacenes Ejemplo junta las opiniones que los clientes dejan en la web y en el kiosco de cada tienda: un texto corto en español, la tienda, la fecha y, casi siempre, de una a cinco estrellas. Después de quitar los 18 duplicados del capítulo 03 quedan 1.112 reseñas.

Mariana Solís podría leerlas en una tarde. Pero en un año serán diez mil, y Verónica no quiere una impresión: quiere saber de qué se queja cada tienda, si eso cambia en el tiempo y si las estrellas cuentan toda la historia. Para eso el texto tiene que convertirse en una tabla. Ese es el trabajo de la **minería de texto** (*text mining*): sacar números de textos escritos por personas, para poder contarlos, compararlos y graficarlos como cualquier otra columna.

> **Imagínalo así.** Una encuestadora que recibe mil respuestas abiertas a «¿qué mejoraría de la tienda?» no las memoriza. Lee algunas, inventa casillas («precios», «filas», «limpieza») y pone una marca por cada respuesta que las menciona. Al final tiene una tabla de conteos. La minería de texto clásica hace lo mismo, con la diferencia de que las casillas son todas las palabras y las marcas las pone un programa.

Tres palabras ordenan el resto del capítulo:

- Un **documento** (*document*) es la unidad de texto que se analiza. Puede ser una reseña, todas las reseñas de una tienda juntas o todas las de un mes: la elección depende de la pregunta.
- El **corpus** (*corpus*, cuerpo de textos) es la colección completa de documentos. Aquí, las 1.112 reseñas.
- Un **token** (*token*, ficha) es cada pedazo en que se corta el texto, casi siempre una palabra. «Las cajas fueron rápidas» tiene cuatro tokens. Al conjunto de tokens distintos de todo el corpus se le llama **vocabulario** (*vocabulary*).

El camino es siempre el mismo: limpiar el texto, cortarlo en tokens, contar y, sobre los conteos, calcular lo que la pregunta pida. La figura lo muestra con la reseña de Gloria Méndez, la clienta del capítulo 07 que dejó de comprar en agosto.

*Diagrama: **Del texto a los números, con la reseña 964.** De arriba abajo: el texto crudo de Gloria, normalizado, cortado en 16 tokens, sin palabras vacías (quedan 7) y recortado a la raíz. Abajo, la fila que esa reseña aporta a la matriz de la bolsa de palabras y los dos caminos que salen de ella: TF-IDF, para saber qué distingue a un documento, y sentimiento, para saber si es positivo o negativo. Fíjate en el detalle de la caja de sentimiento: usa el «no» que el paso 3 había quitado.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/08-mineria-de-texto.html#08-diagrama-1))

## Limpieza: minúsculas, acentos, palabras vacías y raíces

Para un programa, «Obras», «obras» y «OBRAS» son tres palabras distintas, igual que «atención» y «atencion». Antes de contar hay que **normalizar** (*normalize*): llevar el texto a una forma común para que lo que significa lo mismo se cuente junto.

1. **Minúsculas** (*lowercasing*). El paso más simple y casi siempre correcto.
2. **Quitar tildes** (*accent stripping*). Las reseñas reales vienen con y sin tildes, según el teclado y el apuro. Quitarlas une «atención» con «atencion». En español hay que cuidar la eñe: «año» y «ano» no son la misma palabra. La técnica habitual descompone cada letra en su base y su marca (la norma Unicode NFD) y borra las marcas, salvo la virgulilla de la ñ.
3. **Tokenizar** (*tokenize*). Una expresión regular como `[a-zñ0-9]+` corta el texto en secuencias de letras y números, y descarta comas, puntos y signos.
4. **Quitar palabras vacías** (*stop words*). «De», «la», «el», «que», «y» son las palabras más frecuentes de cualquier texto en español y no dicen de qué trata. En las reseñas de la cadena, quitar una lista de 55 palabras vacías deja 5.469 de los 10.858 tokens: la mitad del texto era pegamento.
5. **Recortar a la raíz** (*stemming*) o **lematizar** (*lemmatization*). «Fresco», «frescas» y «frescos» hablan de lo mismo. Un recortador de raíces corta terminaciones con reglas fijas («frescas» → «fresc»); el más usado para el español es el de Snowball. Un lematizador lleva cada palabra a su forma de diccionario («fueron» → «ser»), lo que es más preciso y bastante más caro.

> **Imagínalo así.** Limpiar texto es como preparar papas para un puré: lavarlas, pelarlas y cortarlas parejo. Si te saltas un paso, el puré queda con grumos. Si te pasas pelando, tiras parte de la papa. Con el texto pasa igual: cada paso de limpieza une lo que es igual, pero también puede borrar algo que importaba.

Ese «algo que importaba» tiene nombre en este capítulo: la palabra «no». Está en todas las listas estándar de palabras vacías, y para contar temas sobra. Para medir sentimiento es esencial: «el pan no estaba fresco» sin el «no» dice lo contrario. **La limpieza depende de la pregunta**: no hay una limpieza correcta para todo, y conviene guardar el texto original junto al limpio.

Con cada paso el vocabulario se achica. Las reseñas de la cadena tienen 144 palabras distintas tal como vienen, 132 en minúsculas y sin tildes, 85 sin palabras vacías y 82 con la raíz recortada. Es un vocabulario chico porque las reseñas se repiten mucho; en textos reales, como correos o conversaciones de atención, el vocabulario llega a decenas de miles de palabras y la limpieza ahorra mucho más.

## Bolsa de palabras y matriz de términos

Con el texto limpio, la idea central de la minería clásica es casi brutal: olvidar el orden de las palabras y quedarse con cuántas veces aparece cada una. Es la **bolsa de palabras** (*bag of words*): como si cada documento se recortara en palabras sueltas, se metiera en una bolsa y se contara lo que hay adentro.

Si cada documento es una bolsa, el corpus es una tabla: una fila por documento, una columna por palabra del vocabulario y, en cada celda, cuántas veces aparece. Se llama **matriz documento-término** (*document-term matrix*, DTM). Con un documento por tienda, la de Almacenes Ejemplo tiene 12 filas y 85 columnas. Es una tabla como cualquiera del curso: se puede sumar, filtrar, agrupar y graficar con pandas.

La mayoría de sus celdas son cero, porque cada documento usa una parte chica del vocabulario: en la matriz por tienda, el 40 %; en una matriz con una fila por reseña, más del 90 %. Por eso las bibliotecas la guardan como **matriz dispersa** (*sparse matrix*), que anota solo las celdas distintas de cero.

*Diagrama: **La bolsa de palabras y el peso TF-IDF.** Arriba, seis columnas de la matriz por tienda, con conteos reales: «precios» y «amable» aparecen en todas las tiendas; «obras», «estacionamiento» y «carro», solo en T07 Sur Puerto. Al medio, en cuántas tiendas aparece cada palabra (df) y su idf con las dos fórmulas del texto. Abajo, la fila de TF-IDF de T07: «precios», que aparece 39 veces, vale cero; «obras», que aparece 57 veces y en ninguna otra tienda, es la que más pesa. Lee la figura de arriba abajo: conteo, rareza, peso.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/08-mineria-de-texto.html#08-diagrama-2))

Contar ya responde algo. Las palabras más frecuentes de las reseñas, sin palabras vacías, son «precios» (258), «personal» (242), «productos» (237) y «frutas» (227): de eso habla la gente en un supermercado. Pero si la pregunta es qué distingue a una tienda de las otras, la frecuencia sola no sirve, porque «precios» encabeza la lista de casi todas.

## TF-IDF: palabras frecuentes aquí y raras en el resto

**TF-IDF** (*term frequency–inverse document frequency*, frecuencia del término por frecuencia inversa en los documentos) le da a cada palabra de un documento un peso que combina dos ideas:

- **TF** (*term frequency*, frecuencia del término): cuántas veces aparece la palabra en este documento. Más veces, más peso.
- **IDF** (*inverse document frequency*, frecuencia inversa en los documentos): qué tan rara es la palabra en el corpus. Si aparece en todos los documentos, no distingue a ninguno y pesa poco; si aparece en pocos, pesa mucho.

> **Imagínalo así.** En una reunión de ex compañeros de colegio, que alguien diga «me acuerdo del colegio» no dice nada de esa persona: lo dicen todos. Que alguien diga tres veces «mi velero» sí dice mucho. TF es cuántas veces lo dijo; IDF, qué tan pocos más lo dijeron. Una palabra pesa cuando es frecuente aquí y rara en el resto.

La fórmula clásica multiplica las dos: tfidf(t, d) = tf(t, d) × log(N / df(t)), donde N es el número de documentos y df(t), en cuántos de ellos aparece la palabra t. Con 12 tiendas, una palabra que está en las 12 tiene idf = log(12/12) = 0 y desaparece; una que está en una sola tiene idf = log(12) ≈ 2,48. Después se **normaliza** cada fila para que tenga largo 1, de modo que una tienda con más reseñas no gane solo por tener más texto.

Las bibliotecas usan variantes. scikit-learn, por omisión, **suaviza** el idf: ln((1 + N) / (1 + df)) + 1. Así ninguna palabra vale cero: las comunes pesan 1 y las raras, hasta 2,87. El orden de las palabras más distintivas casi nunca cambia; lo que cambia es si las palabras comunes desaparecen o solo bajan.

En T07 Sur Puerto, con cualquiera de las dos fórmulas, las palabras con más peso son «obras», «avenida», «estacionamiento», «entrada» y «carro». Ninguna otra tienda tiene un tema propio: sus listas son las palabras comunes de la cadena, en distinto orden. TF-IDF no dice que algo ande mal en T07; dice que en T07 se habla de algo que en ningún otro lado aparece, y eso basta para ir a mirar.

> **Laboratorio interactivo: TF-IDF de las reseñas de la cadena: elige un documento y mira qué palabras lo distinguen**
>
> Las 1.112 reseñas, agrupadas en un documento por tienda o por número de estrellas. Elige un documento y compara tres pesos: la frecuencia sola, el TF-IDF clásico y el de scikit-learn. Activa y desactiva la limpieza para ver cómo cambia el vocabulario, pasa a bigramas y cambia a la vista de nube. Empieza por T07 y después prueba una tienda cualquiera del Norte.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/08-mineria-de-texto.html#08-lab-1

### Práctica (en la terminal): Bolsa de palabras, TF-IDF, bigramas y sentimiento de las reseñas

Vas a usar **scikit-learn**, la biblioteca de aprendizaje automático de Python, solo por sus herramientas de texto: `CountVectorizer` arma la bolsa de palabras y `TfidfVectorizer`, la matriz TF-IDF. Necesitas `limpio/resenas.parquet` del capítulo 03 y el entorno del capítulo 02. scikit-learn ocupa unos 40 MB con sus dependencias.

```
# Windows
cd $HOME\datos-cadena
.venv\Scripts\activate
pip install scikit-learn

# macOS y Linux
cd ~/datos-cadena
source .venv/bin/activate
pip install scikit-learn
```

1. Guarda este script como `resenas.py` en la carpeta `datos-cadena`:

```
"""Minería de texto clásica sobre las reseñas de Almacenes Ejemplo."""
import re
import unicodedata
from pathlib import Path

import pandas as pd
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer

resenas = pd.read_parquet(Path.home() / "datos-cadena" / "limpio" / "resenas.parquet")
VACIAS = set("de la el los las que y a en por para con su sus lo no se un una es esta estaba era fue muy "
             "pero me mi al del como mas ya hay habia otra otro uno todo aqui asi cuando cada solo nada "
             "donde le les yo tengo hace ser estan estaban fueron".split())

def normalizar(texto):
    """Minúsculas y sin tildes, conservando la ñ."""
    t = unicodedata.normalize("NFD", texto.lower())
    t = "".join(c for c in t if unicodedata.category(c) != "Mn" or c == "\u0303")
    return unicodedata.normalize("NFC", t)

# 1. Bolsa de palabras: cuántas palabras distintas quedan con cada paso de limpieza
for nombre, vec in [("en bruto", CountVectorizer(lowercase=False, token_pattern=r"\w+")),
                    ("normalizado", CountVectorizer(preprocessor=normalizar, token_pattern=r"[a-zñ0-9]+")),
                    ("sin palabras vacías", CountVectorizer(preprocessor=normalizar, token_pattern=r"[a-zñ0-9]+",
                                                            stop_words=sorted(VACIAS)))]:
    X = vec.fit_transform(resenas["texto"])
    print(f"{nombre:>20}: {X.shape[1]:>3} palabras distintas, {X.sum():>6} tokens")

# 2. TF-IDF con un documento por tienda: las tres palabras que distinguen a cada una
docs = resenas.groupby("tienda_id")["texto"].apply(" ".join)
tfidf = TfidfVectorizer(preprocessor=normalizar, token_pattern=r"[a-zñ0-9]+", stop_words=sorted(VACIAS))
pesos = pd.DataFrame(tfidf.fit_transform(docs).toarray(), index=docs.index,
                     columns=tfidf.get_feature_names_out())
print("\nLas tres palabras con más peso TF-IDF en cada tienda:")
for tienda, fila in pesos.iterrows():
    top = fila.nlargest(3)
    print(f"  {tienda}: " + ", ".join(f"{p} ({v:.2f})" for p, v in top.items()))

# 3. Bigramas de T07 antes y después del cierre del estacionamiento (3 de agosto de 2026)
t07 = resenas[resenas["tienda_id"] == "T07"]
for nombre, parte in [("antes", t07[t07["fecha_hora"] < "2026-08-03"]),
                      ("después", t07[t07["fecha_hora"] >= "2026-08-03"])]:
    bi = CountVectorizer(preprocessor=normalizar, token_pattern=r"[a-zñ0-9]+", ngram_range=(2, 2))
    X = bi.fit_transform(parte["texto"])
    conteo = pd.Series(X.sum(axis=0).A1, index=bi.get_feature_names_out()).nlargest(4)
    print(f"\nT07 {nombre} ({len(parte)} reseñas):", ", ".join(f"{b} ({n})" for b, n in conteo.items()))

# 4. Sentimiento con un diccionario mínimo, comparado con las estrellas
LEX = {"amable": 1, "bien": 1, "buena": 1, "frescas": 1, "fresco": 1, "limpia": 1, "rapidas": 1,
       "excelente": 2, "genial": 2, "maravilla": 2, "encanta": 2, "buenisimo": 2, "gracias": 1,
       "faltaban": -1, "golpeadas": -1, "eterna": -2, "desordenada": -1, "subieron": -1}

def puntaje(texto):
    ws = re.findall(r"[a-zñ0-9]+", normalizar(texto))
    total = 0
    for i, w in enumerate(ws):
        v = LEX.get(w, 0)
        if v and "no" in ws[max(0, i - 3):i]:
            v = -v
        total += v
    return total

r = resenas.dropna(subset=["estrellas"]).copy()
r["puntaje"] = r["texto"].map(puntaje)
r["segun_estrellas"] = pd.cut(r["estrellas"], [0, 2, 3, 5], labels=["negativa", "mixta", "positiva"])
r["segun_diccionario"] = pd.cut(r["puntaje"], [-99, -0.5, 0.5, 99], labels=["negativa", "neutra", "positiva"])
print("\n", pd.crosstab(r["segun_estrellas"], r["segun_diccionario"]), sep="")
print("\nLas que más engañan (1 estrella, puntaje más alto):")
for t in r[r["estrellas"] == 1].nlargest(3, "puntaje")["texto"]:
    print("  ·", t)
```

2. Córrelo:

```
# Windows
python resenas.py

# macOS y Linux
python3 resenas.py
```

3. Agrega `"obras": -1, "tapan": -1, "cerraron": -1` al diccionario `LEX`, vuelve a correrlo y compara la fila «negativa» de la tabla final.

**Qué observar:** el vocabulario baja de 144 a 132 y a 85 palabras, y los tokens de 10.858 a 5.469. En el TF-IDF, T07 tiene «obras (0,63)», «avenida (0,33)» y «entrada (0,19)»; las demás tiendas repiten «precios», «personal» y «frutas». Los bigramas de T07 cambian de tema el 3 de agosto: antes, «las frutas» y «el personal»; después, «las obras» y «la avenida». En la tabla de sentimiento, 38 reseñas negativas salen positivas (casi todas irónicas) y 37 salen neutras. Con las tres palabras nuevas, buena parte de esas neutras pasa a negativa: un diccionario mejora cuando se le enseña el vocabulario del negocio.

> **En la práctica.** **Lo que Mariana le mostró a Verónica.** No le llevó una nube de palabras de toda la cadena: «precios, personal, productos» no le decía nada nuevo. Le llevó una tabla con las tres palabras de mayor TF-IDF por tienda y una línea marcada: T07, «obras, avenida, estacionamiento». Después contó las reseñas de T07 que mencionan obras o estacionamiento: ninguna antes de agosto, 60 de 65 desde el 3 de agosto. Verónica pidió que ese conteo semanal quedara en el tablero de mercadeo, y le reenvió la tabla a Hernán Ibáñez junto con lo que el capítulo 07 había encontrado sobre los clientes de T07.

## Nubes de palabras y n-gramas

La **nube de palabras** (*word cloud*) es el gráfico más reconocible de la minería de texto: las palabras de un documento, con un tamaño proporcional a su frecuencia o a su peso. Sirve para una primera mirada y para una portada, pero tiene los problemas que el capítulo 06 contó de los gráficos de área: el ojo compara mal tamaños de letra, las palabras largas parecen más importantes que las cortas y la posición no significa nada. Para comparar, unas barras ordenadas dicen lo mismo con más precisión. El lab de este capítulo tiene las dos vistas: la nube dibujada con TF-IDF es bastante más informativa que la dibujada con conteos.

La bolsa de palabras pierde el orden, y con él frases enteras. Una forma barata de recuperar parte del orden es contar **n-gramas** (*n-grams*): secuencias de n palabras seguidas. Un **bigrama** (*bigram*) es un par: «no estaba», «muy amable», «las obras». Un trigrama, un trío: «valen la pena». Se agregan como columnas de la misma matriz, y la bolsa pasa a contar frases cortas además de palabras.

> **Imagínalo así.** Si recortas una carta en palabras sueltas, «no» y «volveré» quedan en la bolsa, pero nadie sabe si la carta decía «no volveré» o «volveré, no lo dudes». Si en cambio la recortas de a dos palabras, el trozo «no volveré» sobrevive. Los n-gramas son tijeras que cortan más ancho.

En las reseñas, los bigramas más frecuentes son artículos con su sustantivo («los precios», «el personal»), pero los que empiezan con «no» guardan algo que las palabras sueltas perdían: «no sabía» aparece 69 veces y «no estaba», 64. Por eso los n-gramas se calculan antes de quitar las palabras vacías. El costo es el tamaño: el vocabulario de bigramas es varias veces el de palabras y la matriz se vuelve todavía más dispersa.

## Sentimiento con diccionarios y sus límites

El **análisis de sentimiento** (*sentiment analysis*) busca decir si un texto es positivo, negativo o neutro. La forma clásica usa un **diccionario de sentimiento** (*sentiment lexicon*): una lista de palabras con un valor, como «excelente» +2, «amable» +1, «golpeadas» −1, «eterna» −2. El puntaje de un texto es la suma de los valores de sus palabras; si es mayor que cero, el texto es positivo.

Sumar palabras sueltas falla de formas previsibles, y cada falla tiene su regla:

- **Negación**: «no estaba fresco» suma «fresco». La regla: si «no», «sin» o «nunca» aparecen poco antes de una palabra con valor, el signo se invierte.
- **Intensificadores**: «muy amable» es más que «amable». La regla: «muy» o «mucho» multiplican el valor, por ejemplo por 1,5.
- **Expresiones**: «valen la pena» contiene «pena», que en el diccionario resta. La regla: buscar primero expresiones de varias palabras con su propio valor.

Diccionarios de este tipo existen para muchos idiomas, de uso libre, con miles de palabras; el de la práctica y el del lab son mínimos y están hechos para estas reseñas. Sobre las 930 reseñas de la cadena con 1, 2, 4 o 5 estrellas, el diccionario del lab acierta el signo en el 79,4 % con palabras sueltas, y en el 95,3 % con las tres reglas. Parece casi resuelto. Lo interesante son los errores que quedan.

*Diagrama: **Sentimiento con diccionario: sumar palabras.** A la izquierda, el recorrido de una reseña de 3 estrellas: buscar cada palabra, aplicar las reglas y sumar; aquí da cero y acierta. A la derecha, tres formas de equivocarse: la ironía, una palabra del negocio que ningún diccionario conoce y la negación sin su regla. Abajo, el acierto sobre las reseñas de la cadena con cada regla agregada. Lee las cajas naranjas como el límite del método, no como errores de programación.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/08-mineria-de-texto.html#08-diagrama-3))

El primer error que queda es la **ironía** (*irony*). «Excelente servicio: solo 40 minutos en la fila» suma +2 con una estrella. «Genial, otra vez sin leche» suma +1. Alrededor del 3,5 % de las reseñas de la cadena son irónicas, y casi todas engañan al diccionario: usan palabras positivas para quejarse. Detectarlas exige entender la intención, y eso está fuera del alcance de contar palabras.

El segundo es el **vocabulario del dominio** (*domain vocabulary*). «Las obras de la avenida tapan la entrada» es una queja, pero «obras», «avenida» y «entrada» no están en ningún diccionario general: no son buenas ni malas fuera de contexto. Varias reseñas sobre el estacionamiento de T07 salen neutras, justo las que más le importan a la cadena. Un problema nuevo trae palabras nuevas, y un diccionario fijo no las ve.

El tercero, más sutil, es que las estrellas tampoco son la verdad. Una reseña de 3 estrellas como «la atención fue muy amable, pero los precios subieron mucho» es mixta de verdad; el diccionario da cero y se cuenta como acierto, pero otro con «pero» que pese más la segunda parte daría negativa y también tendría razón. Medir sentimiento es medir algo que las personas tampoco ponen de acuerdo del todo.

> **Laboratorio interactivo: Sentimiento con diccionario: escribe una reseña con ironía y mira cómo se equivoca**
>
> Elige una reseña o escribe la tuya y mira cómo la lee el diccionario: cada palabra con su valor, las reglas que se aplican y la suma final. Activa y desactiva la negación, los intensificadores y las expresiones, y mira cómo cambia el acierto sobre todas las reseñas con estrellas. Después escribe una queja irónica que el diccionario lea como elogio.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/08-mineria-de-texto.html#08-lab-2

> **Un caso real.** **El spam y la bolsa de palabras.** A comienzos de los años 2000 el correo no deseado amenazaba con volver inútil el correo electrónico. Uno de los enfoques que mejor funcionó, popularizado por un ensayo de 2002 de Paul Graham, no entendía ningún mensaje: contaba palabras. Con miles de correos ya marcados como spam o como legítimos, calculaba qué tan probable era cada palabra en cada grupo y combinaba esas probabilidades para un correo nuevo. Era bolsa de palabras con un clasificador simple, y bajó el spam que llegaba a la bandeja a una fracción. Los filtros actuales usan modelos mucho más complejos, pero la idea de convertir el texto en conteos sigue debajo de muchos de ellos.

> **Laboratorio interactivo: Minería de texto con pandas y scikit-learn, en la página**
>
> Las mismas 1.112 reseñas con pandas en tu navegador: tokenizar y limpiar, armar la matriz tienda × palabra, calcular TF-IDF a mano y con scikit-learn, contar bigramas y comparar un diccionario de sentimiento con las estrellas. Antes de cargar Python ves el resultado guardado. El ejemplo de scikit-learn descarga unos 19 MB más la primera vez que lo ejecutas.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/08-mineria-de-texto.html#08-lab-3

## Hasta dónde llega lo clásico

Bolsa de palabras, TF-IDF y diccionarios tienen virtudes que no hay que despreciar: son rápidos, corren en cualquier computador, cada número se puede explicar y no necesitan datos etiquetados. Para buscar temas que distinguen a un grupo, contar menciones de algo en el tiempo o filtrar textos por palabras clave siguen siendo la primera herramienta, y muchas veces la última.

Sus límites también son claros, y todos vienen de la misma decisión: tratar cada palabra como una columna independiente.

*Diagrama: **Lo que la bolsa de palabras no ve.** A la izquierda, dos frases con sentido opuesto que producen exactamente la misma bolsa: el orden se perdió. A la derecha, «carro», «auto» y «coche», tres columnas sin ninguna relación en la matriz aunque signifiquen lo mismo. Abajo, lo que hacen los métodos modernos con esos dos problemas. Lee cada recuadro como una pregunta que lo clásico no puede responder.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/08-mineria-de-texto.html#08-diagrama-4))

- **El orden importa.** «No es malo, es bueno» y «no es bueno, es malo» tienen la misma bolsa. Los n-gramas recuperan un poco, a costa de un vocabulario enorme.
- **Los sinónimos no se tocan.** Para la matriz, «carro» se parece tanto a «auto» como a «leche». Un cliente que escribe «no hay dónde dejar el auto» no suma a la columna «estacionamiento».
- **El contexto cambia el sentido.** «Genial» en una ironía, «pena» en «valen la pena»: las reglas parchan casos, no entienden.

Los métodos modernos resuelven buena parte de esto con **embeddings** (vectores de significado), que ubican cada palabra o frase en un espacio donde las de sentido parecido quedan cerca, y con modelos de lenguaje que leen el texto completo con su orden. Detectan mejor la ironía, entienden sinónimos y se adaptan a temas nuevos, a cambio de más cómputo y de resultados más difíciles de explicar. Cómo funcionan por dentro está en Modelos de IA (https://aaramirez.github.io/modelos-de-ia/temario.html). Una regla práctica: empieza por lo clásico, mira dónde falla y usa esos errores para decidir si lo moderno vale el costo.

## La idea clave

La minería de texto clásica convierte palabras en números contando. Primero se limpia el texto (minúsculas, sin tildes, sin palabras vacías, a veces a la raíz), sabiendo que cada paso puede borrar algo que la pregunta necesita, como el «no». Después cada documento se vuelve una fila de la bolsa de palabras, y el corpus, una matriz documento-término que se analiza como cualquier tabla. TF-IDF pesa cada palabra por lo frecuente que es en un documento y lo rara que es en los demás, y así muestra qué distingue a cada uno: en Almacenes Ejemplo, las obras de T07. El sentimiento con diccionario suma valores de palabras y acierta mucho en los casos claros, pero no ve la ironía ni el vocabulario propio del negocio. Lo clásico es rápido y explicable; sus errores dicen cuándo hace falta algo más.

## Pruébate

### Pruébate

- **¿Por qué quitar las palabras vacías puede empeorar un análisis de sentimiento?**
  Respuesta: Porque las listas estándar incluyen «no», «sin» y «nunca», que invierten el sentido de lo que sigue. Sin ellas, «el pan no estaba fresco» se lee como un elogio.
- **Una palabra aparece en las 12 tiendas. ¿Cuánto vale su idf con la fórmula clásica y con la de scikit-learn?**
  Respuesta: Con la clásica, log(12/12) = 0: desaparece. Con la de scikit-learn, ln(13/13) + 1 = 1: pesa lo mínimo, pero no desaparece.
- **«Precios» aparece 39 veces en T07 y «obras» 57. ¿Por qué «obras» pesa mucho más en TF-IDF y no solo un poco más?**
  Respuesta: Porque «precios» está en todas las tiendas y su idf es mínimo (0 con la fórmula clásica), mientras que «obras» aparece solo en T07 y tiene el idf más alto posible. TF-IDF premia lo frecuente aquí y raro en el resto.
- **¿Qué recupera un bigrama que la bolsa de palabras sueltas pierde?**
  Respuesta: Parte del orden: frases cortas como «no estaba» o «valen la pena», donde el sentido depende de que las palabras vayan juntas.
- **Un diccionario de sentimiento acierta el 95 % de las reseñas claras de la cadena. ¿Por qué no basta para seguir el problema de T07?**
  Respuesta: Porque las quejas por las obras usan palabras que el diccionario no conoce y salen neutras, y las irónicas salen positivas. Justo las reseñas más importantes quedan mal clasificadas; hay que agregar el vocabulario del negocio o contar menciones directamente.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona un lematizador para el español, como el de spaCy, y por qué necesita saber si una palabra es verbo, sustantivo o adjetivo?
   Pista: busca «part-of-speech tagging» y «lematización spaCy español».
2. ¿Qué dice la ley de Zipf sobre la frecuencia de las palabras y qué consecuencias tiene para el tamaño de una matriz documento-término?
3. ¿Qué es BM25 y por qué los buscadores lo prefieren a TF-IDF?
   Pista: busca «Okapi BM25 saturación de la frecuencia».
4. ¿Qué es el modelado de temas con LDA (*Latent Dirichlet Allocation*) y en qué se diferencia de mirar las palabras con más TF-IDF?
5. ¿Cómo funciona VADER, un diccionario de sentimiento pensado para redes sociales, y qué hace con los signos de exclamación, las mayúsculas y los emojis?

## Para saber más

### Para saber más

- [scikit-learn: extracción de características de texto](https://scikit-learn.org/stable/modules/feature_extraction.html) · bolsa de palabras, n-gramas y TF-IDF con ejemplos, en inglés
- [scikit-learn: TfidfVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html) · todas las opciones, incluido el idf suavizado, en inglés
- [Snowball: el recortador de raíces para español](https://snowballstem.org/algorithms/spanish/stemmer.html) · las reglas paso a paso, en inglés
- [NLTK: recortadores de raíces](https://www.nltk.org/howto/stem.html) · cómo usar Snowball en Python, en inglés

---

# Comunicar: tableros, reportes e historias con datos

*Un hallazgo que nadie entiende no existe. Este capítulo convierte el análisis del Sur en algo que Lorena puede usar el lunes: una respuesta que va primero, una historia con contexto, conflicto y resolución, un reporte que se genera solo con código y un tablero de tres indicadores que dice la incertidumbre sin asustar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html.

## La audiencia y la decisión que tiene que tomar

Mariana Solís terminó el análisis un jueves a las once de la noche. Tenía todo: la caída del Sur, la tienda que la explicaba, la semana en que empezó, las reseñas, los clientes que dejaron de venir. Exportó su cuaderno a un PDF de 23 páginas con 31 gráficos y se lo mandó a Lorena Quintero con un correo de una línea: «Te adjunto el análisis del Sur».

El viernes a las nueve llegó la respuesta: «Gracias. ¿Entonces qué hago con el Sur?». La respuesta estaba en la página 17, en el gráfico número 24, debajo de un título que decía «Ventas semanales por tienda». Lorena no llegó hasta ahí, y no tenía por qué.

> **Imagínalo así.** Cuando llamas a un médico para saber el resultado de un examen, no quieres que te lea el informe del laboratorio línea por línea. Quieres que te diga primero si está todo bien o qué hay que hacer, y después, si preguntas, los valores. Un buen médico no oculta los números: los deja para quien los pide.

Comunicar empieza por la misma pregunta con que empezó el análisis en el capítulo 01: **qué decisión depende de la respuesta**. Pero ahora se agrega otra: **quién la toma**. La **audiencia** (*audience*) no es «la gerencia»: es una persona con una decisión, poco tiempo y su propio vocabulario. En Almacenes Ejemplo, el mismo hallazgo tiene al menos cuatro lectores:

| Quién | Qué decide | Qué necesita ver | Cuánto tiempo le dedica |
|---|---|---|---|
| Lorena Quintero, gerente comercial | Si invierte en el Sur y en qué | Dónde está la caída, cuánto cuesta, qué se propone | Dos minutos antes del comité |
| Hernán Ibáñez, gerente regional del Sur | Qué cambia en sus tres tiendas | Que el problema es una tienda, no la región | Diez minutos |
| Octavio Ruiz, encargado de T07 | Qué hace mañana en su tienda | Qué compras se perdieron y desde cuándo | Lo que haga falta, pero sin jerga |
| Verónica Peña, jefa de mercadeo | Si arma una campaña y para quién | Qué clientes dejaron de venir | Cinco minutos |

La consecuencia práctica es una regla que se repite en todo el capítulo: **la respuesta va primero**. Es el **principio de la pirámide** (*pyramid principle*), que Barbara Minto enseñó a los consultores en los años setenta: arriba la conclusión, debajo los argumentos que la sostienen y más abajo la evidencia. El lector decide hasta dónde baja.

*Diagrama: **La pirámide de la respuesta.** A la izquierda, de arriba abajo: la conclusión con la decisión propuesta (en verde azulado, el color de comunicar), los tres argumentos que la sostienen, la evidencia (un gráfico por argumento) y, con borde punteado, el anexo con el método, el código y los datos. A la derecha, hasta qué nivel lee cada persona: Lorena casi nunca pasa del segundo; Hernán y Octavio llegan a la evidencia; otra analista que quiera repetir el trabajo baja hasta el anexo.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html#09-diagrama-1))

El PDF de Mariana estaba escrito en el orden en que ella trabajó: cargar, limpiar, unir, explorar, y al final, la conclusión. Es el orden natural para quien hace el análisis y el peor para quien lo lee. La versión que Mariana mandó el lunes empezaba así:

> **T07 Sur Puerto vende 40 % menos desde que cerraron su estacionamiento por obras; el resto del Sur crece.** Propongo probar durante cuatro semanas un convenio con el estacionamiento de la otra cuadra y envío a domicilio para compras grandes, y medir si vuelven.

Dos frases. Si Lorena solo lee eso, ya sabe qué pasa, dónde y qué se le pide. Todo lo demás está debajo, para quien quiera verificarlo.

> **En la práctica.** **Tres preguntas antes de escribir una línea.** Mariana pegó en su monitor tres preguntas que se hace antes de preparar cualquier entrega: ¿quién lo va a leer y qué decide? ¿Qué es lo único que tiene que recordar si lee solo el título? ¿Qué espero que haga después de leerlo? Si no puede contestar la tercera, el análisis todavía no está listo para comunicarse: le falta la recomendación.

## Contar una historia con datos: contexto, conflicto y resolución

> **Imagínalo así.** Un chiste mal contado empieza por el final. Uno bien contado prepara la situación, introduce algo que no encaja y lo resuelve en la última frase. Las cifras de un reporte funcionan igual: una cifra sola es un dato; una cifra que contradice lo que el lector esperaba es una noticia.

Contar una **historia con datos** (*data storytelling*) no es adornar los números ni inventar personajes. Es ordenarlos para que el lector vea, en este orden, qué se esperaba, qué no cuadra y qué se propone. Esa estructura de tres actos es tan vieja como el teatro, y funciona porque imita cómo se presta atención: nadie se interesa por una respuesta si no sintió primero la pregunta.

- **Contexto** (*setup*): lo que el lector ya sabe o da por hecho. Una o dos frases. En el Sur: Norte, Centro y Oriente venden entre 11 % y 14 % más que hace un año, y 6 puntos de eso son el alza de precios de enero.
- **Conflicto** (*conflict*): lo que no encaja. El Sur cae 23,2 % en el mismo período, y toda la caída es de una tienda: T07 Sur Puerto, que desde la semana del 3 de agosto vende la mitad. T08 y T09 crecen.
- **Resolución** (*resolution*): la explicación probable y lo que se propone. El 3 de agosto cerraron el estacionamiento de T07 por las obras de la avenida; las compras grandes, las que se hacen en carro, son las que más se perdieron. Se propone una prueba y la métrica que dirá si funcionó.

*Diagrama: **El arco de una historia con datos.** La línea cálida es la tensión del lector: baja en el contexto («todo va bien»), sube hasta su punto máximo en el conflicto (el quiebre de T07) y baja en la resolución («esto es lo que hacemos»). Debajo, los tres recuadros con lo que va en cada acto para el caso del Sur. El gráfico más claro del análisis va en el conflicto, no en el contexto.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html#09-diagrama-2))

Dos herramientas convierten esa estructura en páginas concretas. La primera es el **título que afirma** (*action title*): cada gráfico lleva como título la conclusión que muestra, no la descripción de sus ejes. «Ventas semanales de T07, 2025 y 2026» obliga al lector a descubrir qué mirar; «T07 vende la mitad desde el cierre del estacionamiento» se lo dice, y el gráfico pasa a ser la prueba. La segunda es la **anotación** (*annotation*): una línea vertical el 3 de agosto con su rótulo, o una franja con el rango de una semana normal, hace más que un párrafo de explicación.

La historia, además, cambia según quién la lee. Los datos son los mismos, pero la resolución depende de la decisión de cada uno: a Lorena le toca aprobar una prueba; a Octavio, organizar su tienda; a Verónica, escribir a los clientes que se fueron. El laboratorio muestra las tres versiones.

> **Laboratorio interactivo: El mismo hallazgo contado con una tabla, con un gráfico y con una historia**
>
> El hallazgo es siempre el mismo: las ventas semanales de T07 de julio a octubre, en 2025 y en 2026. Cambia el formato y el título, y mira cuántas de cinco preguntas (¿cae?, ¿desde cuándo?, ¿cuánto?, ¿por qué?, ¿qué hago?) puede responder el lector en unos segundos. En «Historia», cambia quién lo lee y mira qué parte cambia.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html#09-lab-2

Una historia no es una licencia para elegir solo los datos que convienen. Si T08 y T09 crecen, se dice, aunque complique el titular: precisamente eso es lo que convierte «el Sur cae» en «T07 cae». Si hubiera una explicación alternativa que no se pudo descartar, también va en la historia, como verás en la última sección.

## Reportes reproducibles con cuadernos y Quarto

> **Imagínalo así.** Una receta escrita en un cuaderno de cocina se puede repetir: otro cocinero, otro día, con los mismos ingredientes, obtiene el mismo plato. Un plato que salió bien «a ojo» no se repite nunca igual. Un reporte armado copiando cifras de un análisis a una presentación es un plato a ojo.

El PDF de 23 páginas tenía otro problema, menos visible. Para armar la versión del lunes, Mariana copió a mano doce cifras del cuaderno a un documento. Al mes siguiente, Lorena pidió el mismo análisis con noviembre: había que rehacer las doce cifras a mano, y en la primera versión dos quedaron con el valor de octubre sin que nadie lo notara. Cualquier cifra copiada a mano es una cifra que puede quedar vieja.

Un **reporte reproducible** (*reproducible report*) resuelve eso juntando en un solo archivo el texto y el código que calcula cada cifra. Al generarlo, el código corre de arriba abajo y escribe los números en el texto. Si los datos cambian, se vuelve a generar y todo se actualiza, incluso el párrafo. Hay dos formas comunes en Python:

- Un **cuaderno** (*notebook*) de Jupyter (`.ipynb`): celdas de código y de texto, con sus resultados guardados. Es cómodo para explorar, pero mezcla el orden en que se ejecutaron las celdas con el orden en que se leen: una celda corrida dos veces o fuera de orden deja resultados que nadie puede repetir. Antes de entregarlo, se reinicia y se ejecuta todo desde cero.
- **Quarto**, un sistema de publicación de código abierto: un archivo `.qmd` es texto en Markdown con bloques de código. El comando `quarto render` ejecuta los bloques con Jupyter y produce HTML, PDF o Word. También convierte un `.ipynb` directamente.

La pieza que convierte un reporte en una herramienta mensual es el **parámetro** (*parameter*): una variable, como la región o el período, que se cambia al generar el reporte sin tocar el código. En Quarto se marca una celda con la etiqueta `parameters`:

```
---
title: "Ventas por región"
format: html
jupyter: python3
---

Reporte generado con los datos de limpio/.

#| tags: [parameters]
region = "Sur"
```

En el archivo real, la línea `#| tags: [parameters]` y la de `region` van dentro de un bloque de código de Python (abierto con tres acentos graves y `{python}`, y cerrado con otros tres). Al generar, el valor se cambia desde la terminal, sin abrir el archivo: `quarto render reporte.qmd -P region:Norte`. La documentación de Quarto explica los parámetros con detalle; el principio es que un mismo archivo produce el reporte de las cuatro regiones.

*Diagrama: **Un reporte reproducible.** A la izquierda, las tres entradas fijas: los datos limpios que deja `limpieza.py` (en verde, el color de limpiar), el documento con texto, código y parámetros (en verde azulado), y el entorno con las versiones fijadas. Al centro, un solo comando que ① ejecuta el código de arriba abajo, ② escribe las cifras y los gráficos en el texto y ③ corre los controles. A la derecha, las salidas: HTML, PDF o Word, o un aviso si un control falla. La flecha punteada de abajo es el mes siguiente: el mismo comando con datos nuevos.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html#09-diagrama-3))

El paso ③ es el que se olvida. Un reporte que se genera solo puede publicar sola una cifra equivocada, así que lleva **controles** (*checks*): la tabla por tienda suma lo mismo que el total de la región, están todos los meses del período, ninguna tienda quedó sin dato del año anterior. Si un control falla, el reporte no sale. Es mejor un reporte atrasado que uno que nadie puede defender.

> **Laboratorio interactivo: Un reporte parametrizado que corre en la página**
>
> Elige la región y el período: el código cambia sus parámetros, como `quarto render -P`, y el reporte se reescribe solo, con su tabla y su párrafo. Carga Python para ejecutarlo de verdad y cambiar lo que quieras (por ejemplo, la frase del final). En el paso 2, mira los controles que deciden si el reporte se puede publicar.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html#09-lab-3

### Práctica (en la terminal): Genera el reporte del Sur con un script y repítelo para otra región

Vas a escribir un reporte reproducible en Python puro: lee `limpio/`, calcula la tabla por tienda, se comprueba solo, dibuja las ventas semanales y escribe un HTML con un título que afirma. Trabaja en `~/datos-cadena`, con el entorno del capítulo 02 y la carpeta `limpio/` del capítulo 03. Instala matplotlib si no lo hiciste en el capítulo 06.

Guarda esto como `reporte.py`:

```
"""Reporte de ventas por región, reproducible: lee limpio/, se comprueba solo y escribe un HTML.

Uso: python reporte.py --region Sur   (o Norte, Centro, Oriente)
"""
import argparse
import base64
import hashlib
import io
from datetime import datetime
from pathlib import Path

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import pandas as pd

ACTUAL = ("2026-08-01", "2026-11-01")     # agosto a octubre de 2026
ANTERIOR = ("2025-08-01", "2025-11-01")   # el mismo período, un año antes

def es(x, d=0):
    return f"{x:,.{d}f}".replace(",", "X").replace(".", ",").replace("X", ".")

p = argparse.ArgumentParser()
p.add_argument("--region", default="Sur", choices=["Norte", "Centro", "Sur", "Oriente"])
REGION = p.parse_args().region

ventas = pd.read_parquet("limpio/ventas.parquet")
tiendas = pd.read_parquet("limpio/tiendas.parquet")
v = ventas.merge(tiendas, on="tienda_id", how="left", validate="many_to_one")
v = v[v["region"] == REGION]

def periodo(desde, hasta):
    return v[(v["fecha_hora"] >= desde) & (v["fecha_hora"] < hasta)]

a, b = periodo(*ANTERIOR), periodo(*ACTUAL)
tabla = pd.DataFrame({"anterior": a.groupby("nombre")["total"].sum(),
                      "actual": b.groupby("nombre")["total"].sum()})
tabla["diferencia"] = tabla["actual"] - tabla["anterior"]
tabla["variacion_%"] = (tabla["actual"] / tabla["anterior"] - 1) * 100
tabla = tabla.sort_values("diferencia").round(2)

# Controles: si uno falla, el reporte no se escribe
assert abs(tabla["actual"].sum() - b["total"].sum()) < 0.01, "la tabla no suma lo mismo que la región"
meses = len(pd.period_range(*ACTUAL, freq="M")) - 1
assert b["fecha_hora"].dt.to_period("M").nunique() == meses, "falta algún mes en el período"
assert tabla["anterior"].notna().all(), "una tienda no tiene dato del año anterior"

var = (tabla["actual"].sum() / tabla["anterior"].sum() - 1) * 100
clave = tabla["diferencia"].abs().idxmax()
titulo = (f"El {REGION} {'cae' if var < 0 else 'crece'} {es(abs(var), 1)} % y "
          f"{clave} explica la mayor parte del cambio")

# Gráfico: ventas semanales de la región, 2025 y 2026
fig, ax = plt.subplots(figsize=(7, 3))
for desde, hasta, anio, estilo in [(*ANTERIOR, 2025, "--"), (*ACTUAL, 2026, "-")]:
    s = periodo(desde, hasta).set_index("fecha_hora")["total"].resample("W-SUN").sum().iloc[1:-1]
    ax.plot(range(len(s)), s.values, estilo, label=str(anio))
ax.set_ylim(bottom=0)
ax.set_xlabel("semana del período")
ax.set_ylabel("US$")
ax.legend(frameon=False)
ax.spines[["top", "right"]].set_visible(False)
buf = io.BytesIO()
fig.savefig(buf, format="png", dpi=110, bbox_inches="tight")
png = base64.b64encode(buf.getvalue()).decode()

huella = hashlib.sha256(Path("limpio/ventas.parquet").read_bytes()).hexdigest()[:12]
filas = "".join(f"<tr><td>{n}</td><td>{es(r.anterior, 2)}</td><td>{es(r.actual, 2)}</td>"
                f"<td>{es(r.diferencia, 2)}</td><td>{es(r['variacion_%'], 1)} %</td></tr>"
                for n, r in tabla.iterrows())
html = f"""<!doctype html><html lang="es"><meta charset="utf-8"><title>{titulo}</title>
<body style="font-family:sans-serif;max-width:46rem;margin:2rem auto;padding:0 1rem">
<h1 style="font-size:1.4rem">{titulo}</h1>
<p>El {REGION} vendió <b>US$ {es(tabla['actual'].sum(), 2)}</b> de agosto a octubre de 2026,
un {es(abs(var), 1)} % {'menos' if var < 0 else 'más'} que en el mismo período de 2025.
La tienda que más pesa en el cambio es {clave}
({es(tabla.loc[clave, 'diferencia'], 2)} US$, {es(tabla.loc[clave, 'variacion_%'], 1)} %).</p>
<img alt="Ventas semanales de la región en 2025 y 2026" src="data:image/png;base64,{png}" style="max-width:100%">
<table border="1" cellpadding="4" style="border-collapse:collapse">
<tr><th>Tienda</th><th>ago-oct 2025</th><th>ago-oct 2026</th><th>Diferencia</th><th>Variación</th></tr>{filas}</table>
<p style="color:#666;font-size:.85rem">Ventas = suma de cantidad × precio del detalle, sin impuestos.
Datos: limpio/ventas.parquet (huella {huella}). Generado el {datetime.now():%Y-%m-%d %H:%M} con reporte.py.</p>
</body></html>"""
salida = Path(f"reporte-{REGION.lower()}.html")
salida.write_text(html, encoding="utf-8")
print(titulo)
print(f"Escrito {salida}, huella de los datos {huella}")
```

1. Activa el entorno, instala matplotlib si hace falta y genera el reporte del Sur:

```
# Windows
cd $HOME\datos-cadena
.venv\Scripts\activate
pip install matplotlib
python reporte.py --region Sur

# macOS y Linux
cd ~/datos-cadena
source .venv/bin/activate
pip install matplotlib
python3 reporte.py --region Sur
```

2. Abre `reporte-sur.html` en el navegador. Lee solo el título y la primera frase: ¿sabrías qué pasa sin mirar el gráfico?
3. Genera el del Norte con `--region Norte` y compara los dos títulos. Ninguna palabra del título está escrita a mano.
4. Rompe un control a propósito: cambia `ACTUAL` a `("2026-08-01", "2026-12-01")` y vuelve a correrlo. Después déjalo como estaba.
5. Opcional, con Quarto (se instala desde quarto.org, no con pip): pasa el mismo código a un `reporte.qmd` con una celda `parameters` y genera `quarto render reporte.qmd -P region:Norte`.

**Qué observar:** el Sur da «El Sur cae 23,2 % y Sur Puerto explica la mayor parte del cambio» y el Norte, «El Norte crece 14,2 % y Norte Mirador explica la mayor parte del cambio»: el mismo script escribe dos conclusiones distintas porque cada palabra sale de los datos. Con el período hasta diciembre, el script se detiene con `AssertionError: falta algún mes en el período` y no escribe nada: no hay datos de noviembre. La huella al pie identifica la versión exacta de los datos; si alguien vuelve a correr la limpieza y algo cambia, la huella cambia y se nota qué reporte es más nuevo.

## Tableros: qué poner, en qué orden y qué dejar afuera

> **Imagínalo así.** El tablero de un auto tiene pocas cosas: velocidad, combustible, temperatura y unas luces que solo se encienden si algo anda mal. No muestra la presión de cada inyector, aunque el auto la mida. Quien diseñó ese tablero decidió qué necesita saber un conductor mientras maneja, y dejó lo demás para el mecánico.

Un reporte cuenta una historia una vez. Un **tablero** (*dashboard*) responde la misma pregunta cada semana: es una página que se actualiza sola y que alguien mira para saber si tiene que actuar. Lorena quería uno para no tener que pedir otro análisis el mes siguiente.

La tentación es poner todo lo que se puede calcular. El primer borrador de Mariana tenía catorce gráficos: ventas por tienda, por medio de pago, por hora, por categoría, ventas acumuladas desde 2025, porcentaje de tickets anónimos. Cada uno era correcto y entre todos escondían lo único que importaba. Para decidir qué entra se pregunta por cada elemento: ¿cambia lo que Lorena va a hacer? Si no, se va.

Algunas reglas que funcionan:

- **Pocos indicadores, cada uno con su comparación.** Un **indicador clave** (*KPI, key performance indicator*) es una cifra que se sigue en el tiempo porque mide algo que importa para una decisión. Tres a cinco por tablero. Y cada uno con una referencia: «US$ 72.907,69» no dice nada; «US$ 72.907,69, −23,2 % interanual» dice que hay un problema. La comparación es interanual, como se acordó en el capítulo 01, por la estacionalidad.
- **Sin métricas de vanidad.** Una **métrica de vanidad** (*vanity metric*) es una cifra que siempre se ve bien y no lleva a ninguna decisión: las ventas acumuladas desde 2025 solo pueden crecer.
- **Una idea por gráfico**, con el gráfico que corresponde a la pregunta (capítulo 06): una línea para cuándo, barras para dónde.
- **Orden de lectura.** Se lee de arriba abajo y de izquierda a derecha. Lo más importante va arriba a la izquierda; el detalle, abajo y a pedido.
- **Fecha de los datos y definiciones a la vista.** «Datos al 31 de octubre de 2026» evita que alguien decida con cifras viejas sin saberlo. Y «ventas = suma del detalle, sin impuestos» evita que dos gerentes discutan con números distintos que miden cosas distintas.

*Diagrama: **Anatomía del tablero de Lorena.** El recuadro grande es la pantalla; los círculos numerados marcan el orden en que se lee. ① Arriba, el título que afirma, la fecha de los datos y los filtros de región y período. ② Una fila de tres indicadores, cada uno con su comparación interanual. ③ Dos gráficos, uno por idea: la tendencia mensual del Sur (¿cuándo?) y la variación por tienda (¿dónde?). ④ El detalle, que se abre a pedido. ⑤ Al pie, la definición de la métrica, la fuente y quién es la dueña de la cifra.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html#09-diagrama-4))

No todos los tableros son iguales. Uno **operativo** (*operational*) se mira cada día para actuar rápido: las cajas abiertas, las ventas de hoy. Uno **estratégico** (*strategic*) se mira cada mes para decidir hacia dónde ir: el de Lorena. Uno **analítico** (*analytical*) sirve para explorar, con muchos filtros y desgloses, y su usuario es otra analista. Mezclar los tres en una sola página es la causa más común de tableros que nadie abre.

> **Laboratorio interactivo: Arma un tablero mínimo: elige tres indicadores y su gráfico, y mira el resultado**
>
> Empiezas con un tablero que parece completo: ventas de la cadena, ventas acumuladas y una torta con las doce tiendas. Cambia los indicadores (hasta tres) y el gráfico de cada uno, y mira si el tablero responde las tres preguntas de Lorena: dónde está el problema, desde cuándo y en qué tienda, y si hay una pista del porqué. Prueba también una torta para una variación negativa.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html#09-lab-1

> **Un caso real.** **El tablero que nadie miraba.** Una cadena minorista de la región tenía un tablero corporativo con más de cuarenta indicadores, actualizado cada noche. El equipo de datos revisó los registros de uso del sistema y encontró que la mayoría de las visitas duraban menos de un minuto y que casi nadie usaba los filtros. Las preguntas reales seguían llegando por correo. Lo reemplazaron por tableros pequeños, uno por decisión, cada uno con un dueño que respondía por sus cifras. Medir cuánto se usa un tablero es parte de diseñarlo: un tablero sin visitas es un costo, no una herramienta.

## Herramientas del mercado: Power BI, Looker Studio, Metabase y Streamlit

> **Imagínalo así.** Para hacer una mesa puedes comprar una armada, comprar las piezas y armarla con un manual, o cortar la madera tú mismo. La armada es rápida y se parece a todas; la que cortas tú queda exactamente como la quieres, pero necesitas herramientas y tiempo. Ninguna es mejor: depende de quién la va a usar y por cuánto tiempo.

Las herramientas de **inteligencia de negocios** (*BI, business intelligence*) se conectan a los datos, guardan las definiciones de las métricas y publican tableros para que otros los usen sin programar. Cuatro ejemplos del mercado, muy distintos entre sí (descritos a noviembre de 2026; cambian rápido):

| Herramienta | Cómo se arma | Dónde corre | Lo que la distingue |
|---|---|---|---|
| **Power BI** (Microsoft) | Con clics en una aplicación de escritorio; las métricas, en el lenguaje DAX | Se publica en el servicio en la nube de Microsoft | Muy extendida en empresas que ya usan sus productos; modelo de datos y permisos detallados |
| **Looker Studio** (Google) | Con clics, en el navegador | En la nube de Google; se entra con una cuenta | Rápido para empezar y con muchos conectores; menos control sobre el modelo de datos |
| **Metabase** | Preguntas con clics o en SQL | De código abierto: en un servidor propio, o en su servicio en la nube | Pensada para que cualquier área haga sus propias preguntas sobre la base de datos |
| **Streamlit** | Un script de Python | De código abierto: en el equipo, en un servidor o en servicios en la nube | El tablero es código: se versiona en git, se prueba y puede usar cualquier biblioteca de Python |

Hay muchas más: Tableau, Apache Superset, Grafana (pensada para monitorear sistemas), Dash de Plotly o Evidence (tableros escritos en Markdown y SQL). La elección depende menos de la herramienta que de tres preguntas: quién va a mantener el tablero (un área de negocio con clics o un equipo con código), dónde están los datos y quién puede verlos, y dónde vive la definición de cada métrica.

La última pregunta es la más importante. Si «ventas» se define dentro de un tablero de Power BI, otra vez en una consulta de Metabase y otra en un script, tarde o temprano darán cifras distintas. Una **capa semántica** (*semantic layer*) guarda la definición una sola vez (ventas es la suma de cantidad por precio del detalle, sin impuestos; la dueña es Lorena) y todas las herramientas la usan. Cómo se construye esa capa en una plataforma de datos está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html). En Almacenes Ejemplo, la definición vive en `limpieza.py` y en un glosario de una página.

### Práctica (en la terminal): Levanta el tablero mínimo de Lorena con Streamlit

Vas a convertir el tablero de la sección anterior en una página que corre en tu equipo: tres indicadores con su comparación interanual, la tendencia mensual y la variación por tienda, con un selector de región. Trabaja en `~/datos-cadena`, con el entorno activo y la carpeta `limpio/`.

Guarda esto como `tablero.py`:

```
"""Tablero mínimo de ventas por región con Streamlit. Uso: streamlit run tablero.py"""
import pandas as pd
import streamlit as st

def es(x, d=0):
    return f"{x:,.{d}f}".replace(",", "X").replace(".", ",").replace("X", ".")

@st.cache_data
def cargar():
    v = pd.read_parquet("limpio/ventas.parquet")
    t = pd.read_parquet("limpio/tiendas.parquet")
    v = v.merge(t, on="tienda_id", how="left", validate="many_to_one")
    v["mes"] = v["fecha_hora"].dt.to_period("M").dt.to_timestamp()
    return v

v = cargar()
region = st.sidebar.selectbox("Región", ["Sur", "Norte", "Centro", "Oriente"])
r = v[v["region"] == region]
a = r[(r["fecha_hora"] >= "2025-08-01") & (r["fecha_hora"] < "2025-11-01")]
b = r[(r["fecha_hora"] >= "2026-08-01") & (r["fecha_hora"] < "2026-11-01")]
var = (b["total"].sum() / a["total"].sum() - 1) * 100

st.title(f"{region}: ventas {'−' if var < 0 else '+'}{es(abs(var), 1)} % interanual (ago-oct)")
st.caption("Datos al 31 de octubre de 2026 · ventas = suma del detalle · fuente: limpio/")

c1, c2, c3 = st.columns(3)
c1.metric("Ventas ago-oct 2026", f"US$ {es(b['total'].sum())}", f"{es(var, 1)} %")
c2.metric("Tickets", es(len(b)), f"{es((len(b) / len(a) - 1) * 100, 1)} %")
tp_a, tp_b = a["total"].mean(), b["total"].mean()
c3.metric("Ticket promedio", f"US$ {es(tp_b, 2)}", f"{es((tp_b / tp_a - 1) * 100, 1)} %")

st.subheader("Ventas mensuales")
st.line_chart(r.groupby("mes")["total"].sum())

st.subheader("Variación por tienda, ago-oct")
por_tienda = pd.DataFrame({"2025": a.groupby("nombre")["total"].sum(),
                           "2026": b.groupby("nombre")["total"].sum()})
por_tienda["variación %"] = ((por_tienda["2026"] / por_tienda["2025"] - 1) * 100).round(1)
st.bar_chart(por_tienda["variación %"], horizontal=True)
with st.expander("Ver el detalle"):
    st.dataframe(por_tienda.round(2))
```

1. Instala Streamlit y levanta el tablero. Se abre solo en el navegador, en `http://localhost:8501`:

```
# Windows
cd $HOME\datos-cadena
.venv\Scripts\activate
pip install streamlit
streamlit run tablero.py

# macOS y Linux
cd ~/datos-cadena
source .venv/bin/activate
pip install streamlit
streamlit run tablero.py
```

2. Cambia la región en el selector de la izquierda y mira cómo cambian el título y los tres indicadores.
3. Con el tablero abierto, edita `tablero.py`: cambia el título del gráfico mensual por uno que afirme algo. Guarda y pulsa «Rerun» en la página.
4. Cuando termines, vuelve a la terminal y detén el servidor con Ctrl+C.

**Qué observar:** en el Sur, el título dice «Sur: ventas −23,2 % interanual (ago-oct)» y los indicadores muestran US$ 72.908, 5.117 tickets (−17,9 %) y un ticket promedio de US$ 14,25 (−6,4 %): caen tanto las visitas como el tamaño de la compra, una pista que el capítulo 10 sigue. En el Norte todo sube. El gráfico mensual muestra el pico de diciembre y la caída de agosto de 2026 sin que nadie los marque: Streamlit no pone anotaciones solo, y por eso el paso 3 importa. El tablero es un archivo de 44 líneas que se puede guardar en git y revisar como cualquier código; el precio es que alguien que no programa no puede cambiarlo.

## Decir la incertidumbre sin perder al lector

> **Imagínalo así.** El pronóstico del tiempo no dice «mañana llueve». Dice «70 % de probabilidad de lluvia». Nadie se confunde, nadie deja de salir de su casa por eso, y todos llevan paraguas. Dar la incertidumbre de forma clara no paraliza a nadie: ayuda a decidir cuánto preparar.

Todo lo que Mariana sabe del Sur tiene distinto grado de certeza, y el error común es decirlo todo con el mismo tono. Hay cosas medidas: el Sur vendió US$ 72.907,69 de agosto a octubre, 23,2 % menos que un año antes. Eso no es una opinión ni una estimación; es una suma de tickets, y se dice sin rodeos. Hay cosas probables: que la causa sea el cierre del estacionamiento. Y hay cosas posibles: que un convenio con otro estacionamiento recupere las ventas.

*Diagrama: **Una escala de certeza.** La barra de arriba va de lo medido (verde azulado) a lo que hay que probar (cálido). Debajo, cuatro afirmaciones del caso del Sur, cada una con la palabra que le corresponde y lo que la respalda: la caída del Sur y su concentración en T07 están medidas; el cierre del estacionamiento es la causa probable, porque fecha, tienda, tipo de compra y reseñas coinciden pero no hubo experimento; el efecto del convenio es posible y se propone como una prueba con su métrica.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html#09-diagrama-5))

Tres técnicas que sirven en cualquier reporte:

1. **Palabras calibradas.** «Probable», «muy probable», «posible» y «no lo sabemos» no son debilidad: le dicen al lector cuánto puede apostar en cada frase. La regla es usar siempre la misma palabra para el mismo grado, y decir en qué se basa. «Causa probable» va con sus cuatro coincidencias al lado.
2. **Rangos en lugar de puntos.** En lugar de «T07 vendía 4.800 por semana», «una semana normal de 2025 vendía entre US$ 4.140 y US$ 5.082; desde el 3 de agosto, ninguna pasó de US$ 3.273». El rango muestra cuánto varía una semana cualquiera y deja ver que la caída no es una mala racha. En un gráfico, el rango es una franja sombreada, como la del laboratorio de la segunda sección. Cuando hace falta un **intervalo de confianza** (*confidence interval*) calculado con rigor, la teoría está en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html).
3. **Precisión que corresponde.** «−23,2 %» es razonable; «−23,1604 %» sugiere una exactitud que nadie necesita y que ningún dato tiene. En una proyección, lo honesto es redondear más: «unos US$ 25.000 por trimestre» si se habla de lo que T07 dejaría de vender.

Y una regla para lo que no se sabe: decirlo, con lo que haría falta para saberlo. Mariana escribió en su anexo: «No tenemos datos de la competencia en la zona de T07. Si abrió otro supermercado cerca en agosto, explicaría parte de la caída. Octavio dice que no; lo verificamos con una visita». Una explicación alternativa nombrada y descartada fortalece la conclusión mucho más que una omitida.

> **En la práctica.** **El reporte del lunes, en una página.** La versión final que Mariana llevó al comité tenía una sola página: el titular con la propuesta, tres argumentos con un gráfico cada uno (las regiones, la semana del quiebre en T07, las reseñas), un recuadro «Lo que no sabemos» con la competencia y el tiempo que durarán las obras, y un enlace al reporte reproducible y al tablero. Lorena aprobó la prueba de cuatro semanas en diez minutos. La pregunta que hizo fue sobre lo que no se sabía: cuándo terminan las obras. Nadie preguntó por los números, porque estaban donde tenían que estar.

## La idea clave

Un análisis termina cuando alguien decide con él, no cuando el código corre. Para eso, la respuesta va primero (la pirámide), los datos se ordenan como una historia con contexto, conflicto y resolución, cada gráfico lleva una sola idea y un título que la afirma, y cada tablero sirve a una decisión con pocos indicadores comparados. El reporte se genera con código, con sus parámetros y sus controles, para que ninguna cifra se copie a mano. Y la incertidumbre se dice con la palabra justa: lo medido sin rodeos, lo probable como probable y lo posible como una prueba.

## Pruébate

### Pruébate

- **¿Por qué el PDF de 23 páginas de Mariana no sirvió, si todo lo que tenía era correcto?**
  Respuesta: Porque estaba ordenado como ella trabajó (cargar, limpiar, explorar y al final la conclusión) y no como lee quien decide: la respuesta estaba en la página 17 y nadie llegó hasta ahí.
- **¿Qué diferencia hay entre «Ventas semanales de T07, 2025 y 2026» y «T07 vende la mitad desde el cierre del estacionamiento» como títulos de un gráfico?**
  Respuesta: El primero describe los ejes y obliga al lector a descubrir la conclusión; el segundo la afirma y convierte el gráfico en su prueba.
- **¿Qué gana un reporte parametrizado frente a uno escrito a mano con cifras copiadas?**
  Respuesta: Que un mismo archivo genera el reporte de cualquier región o período, y que si los datos cambian se vuelve a generar sin que ninguna cifra quede vieja.
- **¿Para qué sirven los controles de un reporte que se genera solo?**
  Respuesta: Para impedir que publique una cifra que no cuadra: si la tabla no suma lo mismo que la región o falta un mes, el reporte no sale.
- **¿Por qué «ventas acumuladas desde enero de 2025» no debería estar en el tablero de Lorena?**
  Respuesta: Porque es una métrica de vanidad: solo puede crecer y no lleva a ninguna decisión.
- **¿Por qué Mariana escribe «causa probable» y no «la causa» para el cierre del estacionamiento?**
  Respuesta: Porque los datos son observacionales: fecha, tienda, tipo de compra y reseñas coinciden, pero no hubo un experimento que descarte otras explicaciones.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las «palabras de probabilidad estimativa» que usan los servicios de inteligencia y qué porcentaje asocian a «probable» o «casi seguro»?
   Pista: busca «Sherman Kent words of estimative probability».
2. ¿Qué es el «data-ink ratio» que propuso Edward Tufte y qué críticas ha recibido?
3. ¿Cómo funcionan los parámetros de un cuaderno con papermill y en qué se diferencian de los de Quarto?
   Pista: busca la documentación de papermill, «parameterize».
4. ¿Qué es una capa semántica «sin interfaz» (*headless BI*) y qué herramientas de código abierto la ofrecen?
   Pista: busca «headless BI semantic layer open source».
5. ¿Qué recomiendan las pautas de accesibilidad web (WCAG) para que un tablero se pueda usar con un lector de pantalla?

## Para saber más

### Para saber más

- [Quarto: parámetros](https://quarto.org/docs/computations/parameters.html) · cómo se declara y se cambia un parámetro en un reporte de Python, en inglés
- [Streamlit: primeros pasos](https://docs.streamlit.io/get-started) · documentación oficial, en inglés
- [Metabase: documentación](https://www.metabase.com/docs/latest/) · la herramienta de código abierto de la sección de herramientas, en inglés
- [Storytelling with Data](https://www.storytellingwithdata.com/) · el sitio de Cole Nussbaumer Knaflic sobre gráficos y narrativa, con ejemplos antes y después, en inglés

---

# Proyecto integrador: del pedido al tablero

*Lorena lo preguntó en el capítulo 01: ¿por qué bajaron las ventas del Sur? Este capítulo responde con un análisis completo, de la pregunta al tablero, en un cuaderno de nueve pasos que corre en la página, y termina con lo que hay que pedirle a un asistente de IA para que un análisis así se pueda repetir y verificar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/ciencia-de-datos/10-proyecto-integrador.html.

## El pedido: por qué bajaron las ventas en una región

Es el primer lunes de noviembre de 2026. Lorena Quintero cierra la puerta de la sala y pone el celular boca abajo: «Necesito saber qué pasa en el Sur antes del comité del jueves. Hernán dice que es el ticket, mercadeo dice que son los precios y yo ya no sé a quién creerle». Mariana Solís tiene, en piezas sueltas, casi todo lo que hace falta: la limpieza del capítulo 03, las uniones del 04, la serie del 05, los segmentos del 07, las palabras del 08. Lo que no tiene es un análisis de punta a punta que alguien más pueda repetir.

> **Imagínalo así.** Un detective no resuelve un caso juntando pistas al azar. Escribe qué pasó, cuándo y dónde; arma la lista de sospechosos; descarta a los que tienen coartada; y solo entonces señala al que queda, diciendo qué tan seguro está. Y deja el expediente ordenado, para que un juez pueda revisar cada paso sin tener que creerle.

Este capítulo es ese expediente. Recorre el **ciclo del análisis** (*analysis cycle*) del capítulo 01 de una sola vez, con los datos de Almacenes Ejemplo, y cada paso usa una técnica que ya conoces. La diferencia es el orden y el rigor: cada paso deja un resultado que el siguiente comprueba antes de seguir.

*Diagrama: **El proyecto recorre el ciclo completo.** Seis pasos con sus colores del curso, en el sentido de las flechas: preguntar (rosa), obtener (ámbar), limpiar y unir (verde), explorar (azul), minar datos y texto (morado) y comunicar (verde azulado). Cada recuadro dice qué se hace con los datos del Sur, en qué pasos del cuaderno del laboratorio ocurre y en qué capítulo se aprendió. En el centro, el pedido de Lorena. La flecha punteada cierra el ciclo: la decisión abre otra pregunta.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/10-proyecto-integrador.html#10-diagrama-1))

Mariana empieza por escribir, en una página y antes de abrir un archivo, el **plan de análisis** (*analysis plan*). Tiene tres partes. La pregunta medible: «¿cuánto cambiaron las ventas del Sur de agosto a octubre de 2026 frente al mismo período de 2025, y por qué?», con la métrica que firmó Lorena (ventas = suma del detalle, sin impuestos) y la comparación interanual. Las **hipótesis** (*hypotheses*), es decir, las explicaciones posibles que se van a poner a prueba: que sea estacional, que sean los precios, que falte un archivo, que caiga toda la región, que se hayan ido los clientes, que haya un competidor nuevo o que algo haya cambiado en una tienda. Y el criterio de terminado: una respuesta con su grado de certeza, una propuesta y cifras que cualquiera pueda recalcular.

Escribir las hipótesis antes de mirar tiene un motivo: protege contra la tentación de quedarse con la primera explicación que aparece. Si la lista está escrita, hay que tachar las demás antes de afirmar una.

El laboratorio de este capítulo es el análisis entero. Puedes ejecutarlo ahora y volver a él en cada sección.

> **Laboratorio interactivo: El análisis completo en un cuaderno que corre en la página**
>
> Nueve pasos, del pedido al reporte. Cada uno muestra su código, su resultado guardado y qué significa. Carga Python y pulsa «Ejecutar todo»: el cuaderno calcula de nuevo cada cifra desde un extracto de `limpio/` que viaja dentro de la página. Después edita un paso (por ejemplo, quita el reenvío de T09 en el paso 3 cambiando `pd.read_csv("reenvio_t09.csv")` por `pd.read_csv("reenvio_t09.csv").head(0)`) y mira dónde se detiene.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/10-proyecto-integrador.html#10-lab-1

## Obtener, limpiar y unir los datos

> **Imagínalo así.** Un contador que cierra el mes no empieza sumando: primero confirma que tiene todos los extractos, que ninguno está repetido y que el saldo inicial es el saldo final del mes anterior. Recién entonces analiza los gastos. Una cuenta mal cerrada contamina todos los números que vienen después.

El análisis parte de `limpio/`, la carpeta que escribe `limpieza.py` en el capítulo 03, con su registro de limpieza. No se vuelve a limpiar lo que ya se limpió y quedó registrado: se reutiliza. Para el cuaderno de la página, Mariana prepara un **extracto** (*extract*) pequeño del Sur con un script: las ventas por día y tienda de julio a octubre de los dos años, las ventas mensuales por región, los socios del Club que compraron en T07 y las reseñas de T07. Lo que no cabe en una página se resume, pero siempre con código, nunca a mano.

El primer control es de completitud. Cada tienda debería tener 123 días entre julio y octubre de cada año. T07 y T08 los tienen; T09 tiene 114 en 2026. Faltan los 9 días del 8 al 16 de septiembre, los mismos que el *anti join* del capítulo 04 encontró en el detalle: 123 tickets que valen US$ 1.520,55 y que Beatriz Lugo reenvió en un archivo aparte. El segundo control es de **conciliación** (*reconciliation*): la suma del extracto debe ser igual a la de la tabla mensual que sale de la limpieza. Sin el reenvío, no cuadra: el diario suma US$ 71.387,14 y la tabla, US$ 72.907,69.

Ese descuadre importa más de lo que parece. Con el archivo incompleto, el Sur cae −24,8 % en lugar de −23,2 %, y T09 parece caer también en septiembre. Quien no cuenta los días termina explicando una caída que es, en parte, un archivo que no llegó. Con el reenvío agregado, Mariana aplica la regla de los dos números del capítulo 04: antes y después de cada unión, cuántas filas y cuánto suma. La unión con la tabla de tiendas lleva `validate="many_to_one"`, que detiene el código si una tienda aparece dos veces.

### Práctica (en la terminal): Corre el análisis completo en tu equipo y comprueba que da lo mismo

Vas a generar el extracto del Sur desde tu carpeta `limpio/` y a correr los nueve pasos del cuaderno como un script. Trabaja en `~/datos-cadena`, con el entorno activo y los datos de semilla 42 limpios con `limpieza.py` (capítulo 03).

Guarda esto como `extracto_sur.py`:

```
"""Prepara el extracto del Sur que usa el cuaderno del capítulo 10 (lee limpio/ y el reenvío de crudo/)."""
from pathlib import Path
import pandas as pd

OUT = Path("extracto"); OUT.mkdir(exist_ok=True)
v = pd.read_parquet("limpio/ventas.parquet"); d = pd.read_parquet("limpio/detalle.parquet")
t = pd.read_parquet("limpio/tiendas.parquet"); rs = pd.read_parquet("limpio/resenas.parquet")
reenvio = pd.read_csv("crudo/ventas_T09_reenvio.csv")["ticket_id"]
u = d.groupby("ticket_id")["cantidad"].sum().rename("unidades")
v = v.merge(u, left_on="ticket_id", right_index=True).merge(t[["tienda_id", "region"]], on="tienda_id")
v["fecha"] = v["fecha_hora"].dt.strftime("%Y-%m-%d")
v["grande"] = v["unidades"] >= 7
per = ((v.fecha >= "2025-07-01") & (v.fecha <= "2025-10-31")) | ((v.fecha >= "2026-07-01") & (v.fecha <= "2026-10-31"))
ago = per & (v.fecha.str[5:7] >= "08")

# 1. Ventas mensuales por región (22 meses), de la tabla limpia
reg = v.assign(mes=v.fecha.str[:7]).groupby(["region", "mes"]).agg(ventas=("total", "sum"), tickets=("total", "size")).round(2).reset_index()
reg.to_csv(OUT / "regiones.csv", index=False)

# 2. Ventas diarias de las tiendas del Sur, tal como llegaron (sin el reenvío de T09)
sur = v[per & (v.region == "Sur")]
def diario(df):
    return (df.groupby(["fecha", "tienda_id"])
              .agg(tickets=("total", "size"), ventas=("total", "sum"), tickets_7u=("grande", "sum"),
                   ventas_7u=("total", lambda s: s[df.loc[s.index, "grande"]].sum()))
              .round(2).reset_index())
diario(sur[~sur.ticket_id.isin(reenvio)]).to_csv(OUT / "diario_sur.csv", index=False)
diario(sur[sur.ticket_id.isin(reenvio)]).to_csv(OUT / "reenvio_t09.csv", index=False)

# 3. Socios del Club que compraron en T07 en alguno de los dos períodos
c = v[ago & (v.tienda_id == "T07") & v.cliente_id.notna()].copy()
c["anio"] = c.fecha.str[:4]
s = c.pivot_table(index="cliente_id", columns="anio", values="total", aggfunc=["size", "sum"], fill_value=0)
s.columns = ["tickets_2025", "tickets_2026", "monto_2025", "monto_2026"]
s = s.round(2).reset_index()
s.to_csv(OUT / "socios_t07.csv", index=False)

# 4. Reseñas de T07 desde agosto de 2025
r = rs[(rs.tienda_id == "T07") & (rs.fecha_hora >= "2025-08-01")].copy()
r["fecha"] = r.fecha_hora.dt.strftime("%Y-%m-%d")
r["estrellas"] = r["estrellas"].astype("Int64"); r["cliente_id"] = r["cliente_id"].astype("Int64")
r[["resena_id", "fecha", "cliente_id", "estrellas", "texto"]].to_csv(OUT / "resenas_t07.csv", index=False)

t.to_csv(OUT / "tiendas.csv", index=False)
for f in sorted(OUT.iterdir()):
    print(f.name, f.stat().st_size, sum(1 for _ in f.open(encoding="utf-8")) - 1)
```

1. Genera el extracto:

```
# Windows
cd $HOME\datos-cadena
.venv\Scripts\activate
python extracto_sur.py

# macOS y Linux
cd ~/datos-cadena
source .venv/bin/activate
python3 extracto_sur.py
```

2. En el laboratorio, copia el código de los nueve pasos, en orden, a un archivo `extracto/analisis_sur.py` (cada recuadro se selecciona con Ctrl+A dentro de él).
3. Entra a la carpeta y córrelo con `cd extracto` y después `python analisis_sur.py` (o `python3` en macOS y Linux).
4. Prueba con otros datos: genera la cadena con otra semilla en una carpeta aparte (`python generar_cadena.py --semilla 7 --carpeta prueba7`); en una copia de `limpieza.py`, cambia `CARPETA` a `Path.home() / "datos-cadena" / "prueba7"` y córrela; copia `extracto_sur.py` a `prueba7`, córrelo ahí y corre el mismo `analisis_sur.py` dentro de `prueba7/extracto`. ¿Qué pasa en el último paso?

**Qué observar:** el extracto tiene seis archivos y unas 1.700 filas en total; `diario_sur.csv` tiene 729 filas y `reenvio_t09.csv`, 9. El script imprime lo mismo que el cuaderno: el descuadre de US$ 71.387,14 contra 72.907,69, «Cuadra» después del reenvío, la semana 32 y el titular. Las tablas no aparecen: en un script, la última línea de cada paso se calcula pero no se muestra; envuélvela en `print()` si quieres verlas. Con la semilla 7, la historia es la misma pero las cifras son otras, y el último paso se detiene en `AssertionError: cambió la venta del Sur`: las comprobaciones fijan una versión de los datos, y avisan cuando los datos son otros.

## Explorar y encontrar la causa probable

> **Imagínalo así.** Cuando un auto hace un ruido raro, el mecánico no desarma el motor entero. Primero pregunta desde cuándo, a qué velocidad, en qué rueda. Cada respuesta achica el lugar donde buscar. Cuando llega a la pieza, la falla suele ser obvia.

Con los datos completos, la exploración baja por un **árbol de descomposición** (*decomposition tree*): cada nivel parte la cifra del anterior en piezas que suman o que se multiplican, hasta que una pieza concentra el cambio.

**¿Dónde?** Norte, Centro y Oriente venden entre 11 % y 14 % más que un año antes; 6 puntos de eso son la lista de precios de 2026. El Sur cae 23,2 %: de US$ 94.884,55 a 72.907,69. Dentro del Sur, T08 Las Colinas crece 10,3 % y T09 Mercado Viejo, 16,4 %. T07 Sur Puerto cae 40,8 %: pierde US$ 26.050, más que toda la caída de la región. El Sur no tiene un problema; tiene una tienda con un problema.

**¿Desde cuándo?** En ventas semanales, T07 vendía en 2026 más que en 2025 hasta la última semana de julio. La semana que empieza el lunes 3 de agosto vende US$ 2.769, y desde ahí ninguna semana llega a la peor de 2025 (US$ 4.140). El cambio no es gradual: es un escalón, con fecha.

**¿Qué se perdió?** Ventas es tickets por ticket promedio. En T07, los tickets caen 35,0 % (de 3.529 a 2.294) y el ticket promedio 8,9 % (de US$ 18,11 a 16,50): se perdieron sobre todo visitas. Y no cualquier visita: las compras de 7 o más unidades caen 57,3 % y las chicas, 20,1 %. Las compras grandes son las que se hacen en carro.

*Diagrama: **El árbol de la caída.** Se lee de izquierda a derecha. Las ventas del Sur (−23,2 %) se parten por tienda: T07 cae (cálido) y las otras dos crecen. Las ventas de T07 se parten en tickets por ticket promedio, y los tickets en compras de 7 o más unidades y compras chicas. Debajo, los socios del Club: casi los mismos siguen comprando, pero cada uno viene menos. El recuadro de texto resume lo que dice el árbol.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/10-proyecto-integrador.html#10-diagrama-2))

El árbol dice dónde, cuándo y qué. No dice por qué. Para eso vuelve la lista de hipótesis, y se prueban una por una con los datos. La estacionalidad se descarta: la comparación ya es interanual, y en 2025 agosto vendió más que julio. Los precios también: subieron 6 % en toda la cadena en enero, y el Sur siguió creciendo hasta julio (+16,8 % interanual). El archivo que faltaba explicaba 1,6 puntos, no la caída. La región entera no cae: dos de sus tres tiendas crecen. Queda una hipótesis que encaja con todo: algo cambió en T07 la semana del 3 de agosto y alejó a quienes compran en carro.

> **Laboratorio interactivo: Prueba las hipótesis una por una**
>
> La cascada de arriba muestra de dónde sale la caída del Sur, tienda por tienda. Debajo, siete hipótesis. Pruébalas con los datos, en el orden que quieras, y mira cuáles se descartan, cuál explicaba solo una parte, cuál no se puede probar con estos datos y cuál encaja. Fíjate en lo que pasa si encuentras la que encaja antes de probar las demás.
>
> Se usa en la página: https://aaramirez.github.io/ciencia-de-datos/10-proyecto-integrador.html#10-lab-2

Mariana llama a Octavio Ruiz, el encargado de T07. No le cuenta la hipótesis; le pregunta qué pasó en la tienda a principios de agosto. «El 3 de agosto empezaron las obras de la avenida y cerraron el estacionamiento. Los que venían en carro a hacer la compra grande dejaron de venir». La **fuente cualitativa** (*qualitative source*), una persona que estaba ahí, no reemplaza a los datos: los explica. Y los datos no reemplazan a Octavio: sin él, «algo cambió el 3 de agosto» se queda sin nombre.

Aun así, Mariana escribe **causa probable** (*probable cause*) y no «la causa». Los datos son **observacionales** (*observational*): nadie cerró el estacionamiento a propósito para medir el efecto, y otras cosas pudieron cambiar al mismo tiempo. Un competidor que abriera en la zona en agosto, por ejemplo, dejaría una huella parecida, y no hay datos para descartarlo; se verifica fuera de los datos, con una visita. La forma de pasar de «probable» a «medido» es un experimento, y la propuesta lo es: probar durante cuatro semanas un convenio de estacionamiento y comparar las compras grandes de T07 con las de T08 y T09, que no cambian nada. La inferencia que haría falta para decir si la diferencia es más grande que el azar está en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html).

## Segmentar clientes y leer las reseñas

> **Imagínalo así.** Si un restaurante vende menos, hay dos explicaciones muy distintas: que vengan menos clientes o que los mismos vengan menos seguido. La primera pide salir a buscar gente nueva; la segunda, preguntarles a los de siempre qué cambió. Mirar solo la caja no distingue una de otra.

Los tickets con tarjeta del Club Ejemplo permiten mirar a las personas detrás de la caída. En T07, los socios con al menos una compra de agosto a octubre casi no cambian: 591 en 2025, 579 en 2026. Lo que cambia es la frecuencia: de 3,67 compras por socio a 2,47. De los 116 socios frecuentes de 2025 (6 o más compras en el trimestre), 80 vienen la mitad o menos, y 9 no volvieron. Los clientes no se fueron a otra tienda de la cadena; vienen menos a esta.

La segmentación RFM del capítulo 07 cuenta lo mismo desde otro ángulo. Entre los clientes de T07, el segmento «en riesgo» sube de 19,0 % a 25,5 % entre el 1 de agosto y el 1 de noviembre, y el 40 % de los campeones de agosto de T07 pasó a «en riesgo», contra el 22 % en el resto de la cadena. Gloria Méndez, la clienta con más compras de todo el período, es el caso extremo: 126 tickets hasta el 31 de julio, siempre en T07, y ninguno después. Sus números dicen que dejó de venir. Su reseña dice por qué.

Las reseñas son la tercera fuente. El TF-IDF del capítulo 08 ya había señalado a T07 como la única tienda con un tema propio: «obras», «avenida», «estacionamiento», «carro». Para el reporte, Mariana prefiere un conteo simple que cualquiera entiende: desde el 3 de agosto, T07 recibió 65 reseñas, y 60 hablan de las obras o del estacionamiento; en el año anterior, ninguna. Las estrellas promedio bajan de 3,51 a 2,23. Y la reseña 964, del 20 de agosto, es de Gloria: «Compro aquí hace años, pero cerraron el estacionamiento por las obras y ya no puedo venir».

> **En la práctica.** **Por qué no usó el sentimiento.** Mariana tenía a mano el diccionario de sentimiento del capítulo 08 y decidió no usarlo en el reporte. «Las obras de la avenida tapan la entrada» sale neutra en un diccionario general, porque ninguna de sus palabras es buena ni mala fuera de contexto, y las reseñas irónicas salen positivas. Una búsqueda de dos raíces, «obra» y «estaciona», se explica en una línea y se puede revisar leyendo las 65 reseñas. Cuando una técnica simple responde la pregunta, la técnica compleja solo agrega cosas que explicar.

## El reporte final y su tablero

> **Imagínalo así.** Un piloto que aterriza no le cuenta a la torre cada instrumento que miró durante el vuelo. Dice dónde está, qué necesita y si hay algo raro. El registro completo del vuelo existe, y cualquiera puede pedirlo; pero la comunicación es corta porque el registro está completo.

El reporte sigue la pirámide del capítulo 09: la respuesta primero. Mariana lo arma en una página, generada con el `reporte.py` del capítulo 09 extendido, para que ninguna cifra se copie a mano:

> **T07 Sur Puerto vende 40,8 % menos desde que cerraron su estacionamiento; el resto del Sur crece.** Propongo probar durante cuatro semanas un convenio con el estacionamiento de la otra cuadra y envío a domicilio para compras grandes, y medir si vuelven.

Debajo, tres argumentos, cada uno con un gráfico y su título que afirma: solo el Sur cae y dentro del Sur solo T07; la caída empieza la semana del 3 de agosto y se concentra en las compras grandes; los socios vienen menos y las reseñas hablan de las obras. Después, un recuadro «Lo que no sabemos»: si abrió un competidor en la zona (Octavio dice que no; se verifica con una visita) y cuánto durarán las obras. Al pie, el anexo: el plan de análisis, el cuaderno, el registro de limpieza del capítulo 03 y la huella de los datos, como pidió Lorena.

El tablero cambia de propósito. Antes servía para encontrar el problema; ahora sirve para seguir la prueba. Mariana deja tres indicadores con su comparación y una regla de decisión escrita de antemano: compras de 7 o más unidades por semana en T07, frente a las mismas semanas de 2025 y frente a T08 y T09; ventas semanales de T07 contra el rango normal de 2025; y reseñas semanales que mencionan el estacionamiento. Si al cabo de cuatro semanas las compras grandes de T07 no se recuperan por encima de la mitad de lo perdido, la prueba no funcionó y se busca otra salida. Escribir antes qué resultado cuenta como éxito evita que, después, cualquier resultado parezca un éxito.

> **En la práctica.** **El jueves del comité.** Lorena presentó la página en cinco minutos. Hernán preguntó por el ticket del Sur, y la respuesta ya estaba en el capítulo 05: comparado por formato, el Sur compra más por visita que el Norte. Verónica Peña ofreció sumar a la prueba un mensaje a los socios de T07 que vienen menos, con el envío gratis. Lorena aprobó las dos cosas y pidió una sola: que el lunes siguiente el tablero muestre la primera semana de la prueba, generado con el mismo código.

## Prompts para un análisis reproducible y verificable

> **Imagínalo así.** Una receta de cocina profesional no dice «un poco de sal» ni «hornear hasta que esté listo». Dice gramos, grados y minutos, y cómo saber que está bien: «el centro debe llegar a 72 °C». Así cualquier cocinero, de cualquier turno, la repite. Un pedido a un asistente de IA se parece más a una receta de restaurante que a una conversación.

Un asistente de IA escribe en un minuto el análisis que a Mariana le tomó una semana. También puede escribir en un minuto un análisis que parece correcto y no lo es: que lee un archivo que no existe, que compara contra el mes anterior, que inventa una cifra plausible o que «explica» la caída con la primera hipótesis que encaja. Asistentes de chat como ChatGPT, Claude, Gemini o Copilot, y asistentes de código como Claude Code, Codex, Cursor o Gemini CLI (ejemplos a noviembre de 2026; cambian rápido), producen buen código de pandas cuando saben qué se espera. Lo que hay que darles es lo que hizo reproducible el análisis de este capítulo, en cuatro pilares:

1. **Datos de origen fijos.** Qué archivos, con qué versión, y la prohibición de inventar o «simular» datos.
2. **Cada paso en código.** Pasos con nombre, en orden, que corren de principio a fin con un solo comando; nada se calcula «en la cabeza» del asistente.
3. **Supuestos escritos.** Cada decisión que el pedido no fija (cómo se cortan las semanas, qué cuenta como una mención) queda en una lista.
4. **Cifras que se pueden recalcular.** El resultado sale en un archivo con claves fijas, y lo comprueba un programa que no escribió el asistente.

Antes del prompt va un **archivo de instrucciones** (*instructions file*) que el asistente lee al empezar a trabajar en la carpeta (`AGENTS.md`, `CLAUDE.md` u otro, según la herramienta). El método general para escribirlo está en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html); aquí va lo propio de un análisis de datos. Este es el de Mariana:

```
# Análisis de Almacenes Ejemplo: instrucciones para asistentes

## Datos
- Origen: ~/datos-cadena/limpio/*.parquet, que escribe limpieza.py desde crudo/.
  Solo lectura: nunca edites crudo/ ni limpio/. No descargues ni inventes datos.
- Datos de prueba: generar_cadena.py con semilla 42. Nunca datos reales de clientes.
- Ventas = suma de total (= cantidad × precio_unitario del detalle), sin impuestos.
  La definición es de Lorena Quintero; no se cambia sin ella.
- Comparaciones: interanual (mismo período del año anterior), nunca contra el mes anterior.

## Cómo se trabaja
- Todo cálculo en código que corre de principio a fin con un solo comando.
- pandas 3: sin inplace=True ni asignaciones encadenadas.
- En cada merge, validate= y las filas y la suma de total antes y después.
- Cada supuesto va en la lista "supuestos" de cifras.json.
- Se dice «causa probable» salvo que haya un experimento.

## Terminado significa
- python analisis_sur.py corre sin errores en una carpeta recién limpiada.
- python verificar.py analisis_sur.py da todo «ok».
- Ninguna cifra del resultado aparece escrita a mano en el código.
```

Y este es el prompt del análisis. Cada línea responde a una falla concreta que un asistente comete si no se le pide lo contrario:

```
Contexto: el archivo de instrucciones del proyecto. Python 3.12 o más, pandas 3.

Escribe analisis_sur.py. Se corre desde ~/datos-cadena y responde: ¿por qué bajaron
las ventas de la región Sur de agosto a octubre de 2026 frente al mismo período de 2025?

1. Datos: lee solo limpio/ventas.parquet, detalle.parquet, tiendas.parquet y
   resenas.parquet.
2. Pasos, cada uno en su función y en este orden:
   a. Ventas por región y por tienda del Sur en los dos períodos, con su variación.
   b. Ventas semanales de T07 (semanas de lunes a domingo) y el lunes de la primera
      semana de 2026 que vende menos que la peor semana de julio a octubre de 2025.
   c. Tickets de T07 con 7 o más unidades (suma de cantidad del detalle) en los dos
      períodos y su variación.
   d. Reseñas de T07 desde el 2026-08-03: cuántas hay y cuántas mencionan obras o
      estacionamiento.
3. Supuestos: toda decisión que este pedido no fije va en una lista.
4. Salida: imprime una tabla por paso y escribe cifras.json con las claves
   ventas_sur_2025, ventas_sur_2026, variacion_sur_pct, variacion_t07_pct,
   semana_quiebre_t07 (AAAA-MM-DD), variacion_compras_7u_t07_pct,
   resenas_t07_obras, resenas_t07_total y supuestos. Montos con 2 decimales y
   porcentajes con 1.
5. Ninguna cifra esperada escrita en el código: todas salen de los datos.

Para comprobar: python verificar.py analisis_sur.py debe dar todo «ok». No
modifiques verificar.py. Si algo no cuadra, muéstrame la salida y explica la
diferencia antes de cambiar el código.
```

*Diagrama: **Un análisis con un asistente, de punta a punta.** Participantes arriba: Mariana (cálido), el asistente (morado), los datos fijos de `limpio/` (verde) y el verificador, que no escribe el asistente. El tiempo corre hacia abajo. ① Mariana envía el prompt; ② recibe el script; ③ lo corre sobre los datos; ④ el script deja `cifras.json` con sus supuestos; ⑤ el verificador compara cada cifra con la esperada. Si ⑥ algo no cuadra, ⑦ la salida vuelve al asistente sin tocar el verificador; si ⑧ todo cuadra, las cifras pasan al reporte. A la derecha, las fases: generar, verificar y comunicar.* ([ver el diagrama](https://aaramirez.github.io/ciencia-de-datos/10-proyecto-integrador.html#10-diagrama-3))

El verificador es la pieza que convierte «parece que funciona» en una comprobación. Fija las cifras que ya se verificaron por otro camino (la limpieza del capítulo 03, las uniones del 04, el cuaderno de este capítulo) y las compara con las que calculó el asistente. También busca la trampa más sutil: una cifra esperada escrita a mano en el código, que daría «ok» sin calcular nada.

### Práctica (en la terminal): Pídele el análisis a un asistente y verifícalo sin leer su código

Vas a pedirle el análisis del Sur a un asistente de IA, primero con un pedido corto y después con el prompt de esta sección, y a comprobar cada versión con un programa que no sabe cómo está escrita. Sirve cualquier asistente, también los gratuitos en el navegador (copias el código a un archivo). Trabaja en `~/datos-cadena`, con el entorno activo y `limpio/` de semilla 42. No le pases al asistente datos reales de ninguna empresa.

Guarda este programa como `verificar.py`:

```
"""Verifica, sin mirar cómo se calcularon, las cifras del análisis del Sur que dejó un script en cifras.json.

Uso: python verificar.py analisis_sur.py
"""
import json
import re
import sys
from pathlib import Path

ESPERADAS = {  # cifras ya verificadas con los datos de semilla 42 (capítulos 03 a 09)
    "ventas_sur_2025": 94884.55,
    "ventas_sur_2026": 72907.69,
    "variacion_sur_pct": -23.2,
    "variacion_t07_pct": -40.8,
    "semana_quiebre_t07": "2026-08-03",
    "variacion_compras_7u_t07_pct": -57.3,
    "resenas_t07_obras": 60,
    "resenas_t07_total": 65,
}
script = Path(sys.argv[1] if len(sys.argv) > 1 else "analisis_sur.py")
cifras = json.loads(Path("cifras.json").read_text(encoding="utf-8"))
codigo = script.read_text(encoding="utf-8")
fallas = 0
for clave, esperada in ESPERADAS.items():
    valor = cifras.get(clave)
    if isinstance(esperada, str) or valor is None:
        ok = str(valor) == esperada
    else:
        ok = abs(float(valor) - esperada) <= (0.01 if abs(esperada) > 100 else 0.05)
    fallas += not ok
    print(f"[{' ok ' if ok else 'MAL '}] {clave:30} esperada {esperada!s:>11}   obtenida {valor!s:>11}")
# Una cifra copiada en el código no se recalcula: se busca escrita a mano
for clave in ("ventas_sur_2026", "ventas_sur_2025"):
    if re.search(str(ESPERADAS[clave]).replace(".", r"[.,]?"), codigo.replace("_", "")):
        fallas += 1
        print(f"[MAL ] {clave} aparece escrita en {script.name}: debe salir de los datos")
supuestos = cifras.get("supuestos") or []
print(f"[{' ok ' if supuestos else 'MAL '}] supuestos escritos: {len(supuestos)}")
fallas += not supuestos
print("\nTodo cuadra: las cifras se pueden publicar." if fallas == 0 else f"\n{fallas} problema(s): devuélvele esta salida al asistente.")
```

1. Pídele al asistente: «Con pandas, analiza por qué bajaron las ventas de la región Sur. Los datos están en limpio/ventas.parquet y limpio/tiendas.parquet». Guarda la respuesta como `analisis_corto.py`, córrelo y lee qué concluye.
2. En una conversación nueva, pega el archivo de instrucciones y el prompt de esta sección. Guarda la respuesta como `analisis_sur.py` y córrelo con el verificador:

```
# Windows
cd $HOME\datos-cadena
.venv\Scripts\activate
python analisis_sur.py
python verificar.py analisis_sur.py

# macOS y Linux
cd ~/datos-cadena
source .venv/bin/activate
python3 analisis_sur.py
python3 verificar.py analisis_sur.py
```

3. Si alguna línea dice `MAL`, devuélvele al asistente la salida del verificador, sin cambiar el verificador, y vuelve a correr los dos comandos.
4. Lee la lista de supuestos de `cifras.json`: ¿hay alguno con el que no estés de acuerdo?

**Qué observar:** el pedido corto casi siempre produce algo que corre y una conclusión convincente, pero no deja `cifras.json` (el verificador falla al abrirlo) y suele comparar meses seguidos, con lo que «descubre» la caída de cada febrero, o atribuir la caída a la región entera. Con el prompt completo, lo normal es que la mayoría de las líneas den «ok» en el primer intento y que, si una falla, sea la semana del quiebre: semanas que terminan en lunes en lugar de empezar, o la peor semana tomada de un mes incompleto. La lista de supuestos muestra cuál fue la decisión; corregirla toma una vuelta. El resultado puede variar con el asistente y el día; lo que no varía es el verificador, que sirve igual para cualquier versión del código.

Aun con todo «ok», lo generado se lee con una lista en la mano. El verificador comprueba cifras; la lista comprueba que el razonamiento sea el que se pidió:

| Qué revisar | Señal de alarma | Cómo se comprueba |
|---|---|---|
| Datos de origen | Lee archivos que no existen, descarga datos o genera números «de ejemplo» | Buscar `read_`, `random` y URLs en el código |
| Métrica | Ventas con otra columna o con impuestos | La cifra de control: US$ 72.907,69 |
| Comparación | Contra el mes anterior | Buscar `shift(1)` o meses seguidos en la tabla |
| Uniones | `merge` sin `validate`, filas que crecen | Filas y suma antes y después de cada unión |
| Supuestos | Lista vacía o genérica | Leerla: cada decisión del código debería estar ahí |
| Conclusión | «La causa es» sin experimento | El texto dice «causa probable» y nombra lo que no se sabe |

## La idea clave

Un análisis completo no es una colección de técnicas: es una cadena en la que cada eslabón comprueba al anterior. La pregunta y las hipótesis se escriben antes de mirar; los datos se cuentan y se concilian antes de explorar; la exploración baja de dónde a cuándo y a qué; las hipótesis se tachan antes de afirmar la que queda, que se dice «probable» y se propone como una prueba; y el reporte pone la respuesta primero, con cifras que salen del código. Con un asistente de IA, la cadena es la misma, escrita como pedido: datos de origen fijos, cada paso en código, supuestos escritos y un verificador que no depende del asistente.

## Pruébate

### Pruébate

- **¿Por qué Mariana escribe las hipótesis antes de abrir los datos?**
  Respuesta: Para no quedarse con la primera explicación que encaja: con la lista escrita, hay que descartar las demás antes de afirmar una.
- **Sin el reenvío de T09, el Sur cae −24,8 %. ¿Qué control lo detecta y por qué importa?**
  Respuesta: Contar los días por tienda (T09 tiene 114 en lugar de 123) y conciliar la suma con la tabla mensual. Importa porque, sin él, parte de la caída sería un archivo que no llegó, y T09 parecería caer también.
- **Si los socios con compras en T07 son casi los mismos, ¿por qué caen las ventas?**
  Respuesta: Porque cada socio viene menos: de 3,67 a 2,47 compras en el trimestre. Los clientes no se fueron; vienen menos seguido, sobre todo a hacer compras grandes.
- **¿Por qué el reporte dice «causa probable» si Octavio confirmó que cerraron el estacionamiento?**
  Respuesta: Porque los datos son observacionales: fecha, tienda, tipo de compra, socios y reseñas coinciden, pero no hubo experimento y una explicación alternativa (un competidor) no se puede descartar con estos datos.
- **¿Para qué sirve escribir antes de la prueba qué resultado cuenta como éxito?**
  Respuesta: Para que, después, cualquier resultado no parezca un éxito: la regla de decisión queda fijada antes de ver los números.
- **¿Qué trampa busca el verificador además de comparar cifras?**
  Respuesta: Que una cifra esperada esté escrita a mano en el código: daría «ok» sin calcular nada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método de «diferencias en diferencias» y cómo serviría para medir el efecto del convenio de estacionamiento en T07 comparándola con T08 y T09?
   Pista: busca «difference in differences» y «supuesto de tendencias paralelas».
2. ¿Qué es un preregistro (*preregistration*) en investigación y qué problema intenta evitar?
   Pista: busca «preregistration garden of forking paths».
3. ¿Qué herramientas de Python registran automáticamente la versión de los datos y del código con que se generó un resultado?
   Pista: busca «data versioning DVC» y «reproducible notebooks».
4. ¿Qué es un análisis de «causa raíz» con los «cinco porqués» y en qué se diferencia de probar hipótesis con datos?
5. ¿Cómo evalúan los equipos de IA si un asistente analiza datos correctamente, y qué conjuntos de prueba públicos existen para eso?
   Pista: busca «data science agent benchmark».

## Para saber más

### Para saber más

- [AGENTS.md](https://agents.md/) · el formato abierto de archivo de instrucciones para asistentes de código, en inglés
- [Quarto: parámetros](https://quarto.org/docs/computations/parameters.html) · para convertir el cuaderno en un reporte que se genera cada mes, en inglés
- [pandas: guía del usuario](https://pandas.pydata.org/docs/user_guide/index.html) · la referencia de todas las operaciones del cuaderno, en inglés
- [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html) · el método general del archivo de instrucciones y de programar con IA, curso del sitio
