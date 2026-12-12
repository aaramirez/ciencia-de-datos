---
titulo: "Datos tabulares con pandas y Polars"
curso: "Ciencia de datos"
posicion: "Capítulo 02 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/02-datos-tabulares.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
