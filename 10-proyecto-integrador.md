---
titulo: "Proyecto integrador: del pedido al tablero"
curso: "Ciencia de datos"
posicion: "Capítulo 10 de 10"
url: https://aaramirez.github.io/ciencia-de-datos/10-proyecto-integrador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
