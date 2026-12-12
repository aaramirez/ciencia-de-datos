---
titulo: "Minería de texto clásica"
curso: "Ciencia de datos"
posicion: "Capítulo 08 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/08-mineria-de-texto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
