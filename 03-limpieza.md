---
titulo: "Limpieza: faltantes, duplicados, tipos y atípicos"
curso: "Ciencia de datos"
posicion: "Capítulo 03 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/03-limpieza.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
