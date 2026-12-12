---
titulo: "Visualización: qué gráfico para qué pregunta"
curso: "Ciencia de datos"
posicion: "Capítulo 06 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/06-visualizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
