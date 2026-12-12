---
titulo: "Tabla de contenido"
curso: "Ciencia de datos"
url: https://aaramirez.github.io/ciencia-de-datos/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
