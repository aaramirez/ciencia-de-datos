---
titulo: "Análisis exploratorio"
curso: "Ciencia de datos"
posicion: "Capítulo 05 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/05-analisis-exploratorio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
