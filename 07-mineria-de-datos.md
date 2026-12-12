---
titulo: "Minería de datos: asociación y segmentación"
curso: "Ciencia de datos"
posicion: "Capítulo 07 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/07-mineria-de-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
