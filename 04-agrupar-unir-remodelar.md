---
titulo: "Agrupar, unir y remodelar datos"
curso: "Ciencia de datos"
posicion: "Capítulo 04 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/04-agrupar-unir-remodelar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
