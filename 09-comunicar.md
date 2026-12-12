---
titulo: "Comunicar: tableros, reportes e historias con datos"
curso: "Ciencia de datos"
posicion: "Capítulo 09 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/09-comunicar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
