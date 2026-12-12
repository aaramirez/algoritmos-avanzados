---
titulo: "Algoritmos en línea y análisis competitivo"
curso: "Algoritmos avanzados"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Algoritmos en línea y análisis competitivo

*La biblioteca guarda en una memoria rápida solo unos pocos títulos, y cada vez que llega una consulta por uno que no está tiene que decidir cuál sacar, sin saber qué van a pedir los lectores después. Este capítulo mide ese «sin saber»: compara cada decisión con la que tomaría alguien que sí conociera el futuro, demuestra que LRU y FIFO nunca pierden por más de un factor k, que ninguna política determinista lo hace mejor, y que tirar una moneda baja el factor a O(log k).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html.

El material de Computación está en proceso de curado: puede tener errores.

## El modelo en línea y el factor competitivo

Hasta aquí el curso analizó algoritmos que reciben su entrada completa: un arreglo, un grafo, un texto. Pero hay decisiones que no esperan. La biblioteca tiene unos 75.000 títulos en disco y una caché que guarda solo unos pocos en memoria rápida; cuando llega una consulta por un título que no está, hay que traerlo, y si la caché está llena hay que sacar otro. Esa decisión se toma **ahora**, con lo que ya pasó, sin saber qué se pedirá después.

> **Imagínalo así.** Armar la mochila de una excursión de la que no conoces el itinerario. Cada vez que el guía anuncia un desvío tienes que decidir qué dejar en el refugio, y la decisión es definitiva: no puedes esperar al final del viaje para ver qué se necesitó. Después, con el viaje terminado, es fácil decir qué mochila habría sido la ideal. La pregunta de este capítulo es cuánto peor es tu mochila improvisada que esa mochila hecha con el diario completo en la mano.

Un **algoritmo en línea** (*online algorithm*) recibe su entrada pieza por pieza y debe responder a cada pieza antes de ver la siguiente, sin poder deshacer lo hecho. Su contrario, el **algoritmo fuera de línea** (*offline algorithm*), conoce toda la secuencia de antemano. El **óptimo fuera de línea** (*offline optimum*, escrito OPT) es el costo del mejor algoritmo que sabe todo el futuro; ningún algoritmo en línea puede ganarle.

Para medir qué tan caro sale no saber, Sleator y Tarjan propusieron en 1985 comparar el costo del algoritmo con el de OPT **sobre cada secuencia posible**, sin promediar:

**Teorema 9.1** (factor competitivo (definición)). Un algoritmo en línea $A$ es **$c$-competitivo** (*$c$-competitive*) si existe una constante $b$ tal que, para toda secuencia de pedidos $\sigma$,

$$
A(\sigma) \le c \cdot \mathrm{OPT}(\sigma) + b.
$$

El menor $c$ con esa propiedad es su **factor competitivo** (*competitive ratio*).

Tres cosas conviene leer en esa definición. Primero, la desigualdad vale para **todas** las secuencias, también para la peor: se puede imaginar que un **adversario** (*adversary*) conoce el algoritmo y arma la secuencia que más lo castiga. Segundo, no se compara con una cota abstracta sino con OPT sobre **la misma secuencia**: una secuencia difícil para todos no penaliza al algoritmo. Tercero, la constante aditiva $b$ evita que el arranque (la caché vacía) arruine el factor. Un algoritmo 1-competitivo no existe casi nunca; lo interesante es qué $c$ se puede lograr y si es el mejor posible.

Es la idea del [capítulo 1](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html) llevada a otra pregunta: allá se sumaba el costo de una secuencia que se conocía para repartirlo; aquí la secuencia la escoge alguien contra nosotros y se compara con el mejor reparto posible.

*Diagrama: **Alquilar o comprar un servidor.** Eje horizontal: cuántos días dura la necesidad, que no se sabe de antemano. En azul, el óptimo fuera de línea; en naranja, la regla «alquilar 29 días y comprar el día 30». Hasta el día 29 coinciden; si la necesidad dura justo 30 días, la regla paga 590 USD contra 300 del óptimo: la peor razón, 1,967. La recta punteada es alquilar siempre, que no tiene cota.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#09-diagrama-1))

## El problema del alquiler de esquís: comprar o seguir alquilando

El caso más simple del modelo da su nombre a todo el estilo. Alquilar esquís cuesta una cantidad por día; comprarlos, un precio fijo que equivale a $B$ días de alquiler. No sabes cuántos días vas a esquiar: puede que mañana te lesiones, puede que te guste y vuelvas veinte años. En la biblioteca es así: llega un pico de consultas (una campaña, la época de exámenes) y hace falta un servidor más. **Alquilarlo cuesta 10 USD al día; comprarlo, 300 USD**, así que $B$ = 30 días. ¿Cuándo comprar?

Si la necesidad dura $d$ días, OPT paga $\min(10d,\ 300)$: alquila si $d < 30$, compra el primer día si $d \ge 30$. Un algoritmo en línea no sabe $d$. Alquilar siempre no es competitivo (si $d$ crece, el costo no tiene tope contra los 300 de OPT); comprar el primer día tampoco (si la necesidad dura un día, paga 300 contra 10). Una regla de equilibrio es **alquilar hasta el día $B-1$ y comprar el día $B$**.

**Teorema 9.2** (alquiler de esquís determinista). Comprar el día $B$ es $(2 - 1/B)$-competitivo, y ningún algoritmo determinista logra un factor menor.

**Demostración · [Teorema 9.2](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#esquis-det).** Mide el costo en unidades de un día de alquiler, así que comprar cuesta $B$. Con la regla del día $B$:

- Si $d < B$, el algoritmo solo alquiló: paga $d = \mathrm{OPT}$, razón 1.
- Si $d \ge B$, alquiló $B-1$ días y compró: paga $(B-1) + B = 2B - 1$, mientras que $\mathrm{OPT} = B$. La razón es $(2B-1)/B = 2 - 1/B$.

Con los 10 y 300 de la biblioteca: $29 \cdot 10 + 300 = 590$ contra 300, es decir 1,967.

**Cota inferior.** Un algoritmo determinista queda descrito por el día $j$ en que compra. El adversario elige $d = j$: la necesidad se acaba justo el día en que compró. Si $j \le B$, el algoritmo paga $(j-1) + B$ y OPT paga $j$, razón $1 + (B-1)/j \ge 1 + (B-1)/B = 2 - 1/B$ (el mínimo está en $j = B$). Si $j > B$, paga $(j-1)+B \ge 2B$ y OPT paga $B$: razón al menos 2. En ambos casos, al menos $2 - 1/B$. $\blacksquare$

∎

¿Y si el algoritmo tira una moneda? Compra el día $i$ con una probabilidad $p_i$ que crece geométricamente: $p_i \propto (1 - 1/B)^{B-i}$ para $i = 1, \dots, B$. Esa distribución hace que **todas** las duraciones $d \le B$ le cuesten al adversario lo mismo en valor esperado, y la razón es

$$
\frac{1}{1 - (1 - 1/B)^B} \;\xrightarrow{B \to \infty}\; \frac{e}{e-1} \approx 1{,}582,
$$

que para $B = 30$ vale 1,567 (Karlin, Manasse, McGeoch y Owicki, publicado en 1994; el problema lo bautizaron Karlin, Manasse, Rudolph y Sleator en 1988). El azar baja el factor de 1,967 a 1,567. Es una primera muestra de lo que el [capítulo 2](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html) anunciaba: el adversario ve el algoritmo pero no las monedas.

## Paginación: LRU y FIFO son *k*-competitivos (Sleator y Tarjan, 1985) y el óptimo fuera de línea de Bélády

La caché de la biblioteca es el problema de **paginación** (*paging*). Hay una memoria lenta con todos los títulos y una caché con espacio para $k$. Llega una secuencia de pedidos; si el título está en la caché es un **acierto** (*hit*) y no cuesta nada; si no, es un **fallo** (*miss*): se trae a la caché y, si estaba llena, hay que **elegir una víctima** (*victim*) para sacar. El costo es el número de fallos. Todo el problema está en elegir la víctima.

La mecánica de las políticas (cómo se implementan en un sistema operativo, el bit de referencia, la anomalía de Bélády) está en [Paginación bajo demanda](https://aaramirez.github.io/sistemas-operativos/10-paginacion-bajo-demanda.html), de Sistemas operativos; la caché de hardware, en [La caché](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html). Aquí solo hace falta recordar las tres reglas:

- **LRU** (*least recently used*, el menos usado hace más tiempo): saca el título cuyo último pedido es el más antiguo.
- **FIFO** (*first in, first out*, el primero en entrar): saca el título que lleva más tiempo en la caché, aunque lo hayan pedido ayer.
- **Bélády** (OPT): saca el título cuyo **próximo pedido está más lejos**, o que no se pedirá más. Necesita el futuro.

Los siete títulos de los ejemplos son A a G, y la secuencia fija del curso tiene 20 consultas: `A B C D A B E A B C D E F A G A B C D E`. Con $k$ = 4 los fallos son 15 para LRU, 17 para FIFO y 10 para Bélády. La figura los muestra uno por uno.

*Diagrama: **La caché como línea de tiempo.** Cada columna es una consulta; cada fila, una política. Verde: acierto. Naranja claro con «+»: fallo en que todavía había espacio. Naranja con «−X»: fallo en que sale el título X. Bélády, que mira hacia adelante, evita salidas que los otros pagan después: 10 fallos contra 15, 17 y 14.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#09-diagrama-2))

La regla de Bélády (1966) es **óptima**, y la idea de la prueba es un intercambio: dado cualquier algoritmo fuera de línea $A$ que en un fallo saque un título $x$ cuyo próximo pedido no es el más lejano, se arma otro que saca el más lejano $y$ en ese momento, y en cada paso posterior imita a $A$ salvo para «arreglar» la diferencia, de modo que no tiene más fallos que $A$ (en el peor caso, el fallo que $A$ tendría por $y$ lo tiene el nuevo por $x$, que se pide antes). Repetir el cambio en cada fallo lleva a Bélády sin subir el costo.

El resultado central es que, sin ver el futuro, LRU y FIFO se quedan a un factor $k$.

**Teorema 9.3** (LRU y FIFO son k-competitivos (Sleator y Tarjan, 1985)). Con una caché de $k$ títulos, para toda secuencia $\sigma$, $\mathrm{LRU}(\sigma) \le k \cdot \mathrm{OPT}(\sigma) + k$, y lo mismo vale para FIFO.

**Demostración · [Teorema 9.3](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#lru-k).** **Fases.** Parte $\sigma$ en fases: la fase 1 empieza en el primer pedido y es lo más larga posible con **a lo más $k$ títulos distintos**; la fase 2 empieza en el pedido siguiente, y así. Con la secuencia del curso y $k = 3$ salen siete fases (figura). Sea $m$ el número de fases.

**LRU falla a lo más $k$ veces por fase.** En una fase hay a lo más $k$ títulos distintos. Una vez que LRU trae uno, ese título es más reciente que cualquiera que no se haya pedido en la fase; para sacarlo harían falta $k$ títulos distintos pedidos después de él, y en una fase solo hay $k$ en total, contando el mismo. Entonces dentro de la fase no se saca un título ya pedido en ella, y cada título distinto falla a lo más una vez. FIFO se comporta igual con el mismo argumento (un título que entró en la fase se queda mientras no entren $k$ más). Así $\mathrm{LRU}(\sigma) \le k \cdot m$.

**OPT falla al menos una vez por cada fase menos la última.** Mira la ventana que va **desde el segundo pedido de la fase $i$ hasta el primer pedido de la fase $i+1$**. Sea $p$ el título del primer pedido de la fase $i$: después de pedirlo, está en la caché de OPT. En la ventana se piden los otros $k-1$ títulos distintos de la fase $i$ más el primero de la fase $i+1$, que es distinto de todos ellos y de $p$: son $k$ títulos distintos de $p$. Junto con $p$ hay $k+1$ títulos distintos y la caché tiene solo $k$ lugares, así que OPT falla al menos una vez en la ventana. Las ventanas son disjuntas, luego $\mathrm{OPT}(\sigma) \ge m - 1$.

**Juntas.** $\mathrm{LRU}(\sigma) \le k \cdot m \le k(\mathrm{OPT}(\sigma) + 1) = k \cdot \mathrm{OPT}(\sigma) + k$. $\blacksquare$

∎

*Diagrama: **La demostración por fases.** Las 20 consultas partidas en fases lo más largas posible con a lo más $k = 3$ títulos distintos: A B C, D A B, E A B, C D E, F A G A, B C D y E (azul y verde alternados). Fila naranja: los fallos de LRU en cada fase (3, 3, 1, 3, 3, 3 y 1, en total 17), nunca más de 3. Fila verde: los fallos del óptimo en cada ventana «segundo pedido de la fase hasta el primero de la siguiente» (3, 1, 1, 2, 2 y 2); en cada una hay al menos uno.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#09-diagrama-3))

La cota es de peor caso. En la secuencia del curso LRU hizo 15 fallos contra 10 de OPT: razón 1,5, lejos de $k$ = 4. Para ver cómo se acerca a $k$ hace falta un adversario, y eso es lo que sigue. Antes, el laboratorio.

> **Laboratorio interactivo: La caché de la biblioteca: una secuencia de consultas contra LRU, FIFO, marcado aleatorizado y Bélády, con los fallos de cada uno**
>
> Empieza con la secuencia de 20 consultas del curso y $k$ = 4: LRU 15, FIFO 17, Bélády 10 y marcado 14 con semilla 42. Mueve $k$ de 2 a 6 y mira cómo bajan todos los fallos, escribe tu propia secuencia con los títulos A a G, o pulsa «Cíclica» para pedir $k$ + 1 títulos en rueda. La tabla pone cada resultado junto a la garantía de la teoría: $k \cdot \mathrm{OPT} + k$ para LRU y FIFO, y $2 H_k \cdot \mathrm{OPT}$ en valor esperado para el marcado. «Otra semilla del marcado» cambia las monedas; el promedio de 300 semillas está en la lectura.
>
> Todas las políticas empiezan con la caché vacía, así que los primeros fallos (+) los pagan todas por igual. Bélády saca el título cuyo próximo pedido está más lejos (en empate, la letra menor); necesita conocer el futuro, así que solo sirve de vara de medir. El marcado sortea con *mulberry32* y la semilla que ves en la lectura. La cota de LRU y FIFO es *k*·OPT + *k* (la demostración del capítulo); la del marcado es 2·*H_k*·OPT en valor esperado.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#09-lab-1

### Práctica (en la terminal): Mide con Python el LRU de verdad: `functools.lru_cache(maxsize=4)` sobre una secuencia que tú eliges

Vas a usar la caché LRU que trae la biblioteca estándar de Python. No hace falta instalar nada. Trabaja en la carpeta `avanzados`, que se creó en el capítulo 1 con un entorno virtual (si no la tienes, crea una carpeta nueva; este programa no importa nada del curso).

Guarda este programa como `lru.py`:

```
"""lru.py: cuenta los fallos de LRU con functools.lru_cache (capítulo 9)."""
import sys
from functools import lru_cache

secuencia = sys.argv[1] if len(sys.argv) > 1 else "ABCDABEABCDEFAGABCDE"
capacidad = int(sys.argv[2]) if len(sys.argv) > 2 else 4

@lru_cache(maxsize=capacidad)
def pedir(titulo):
    return titulo  # aquí iría la lectura lenta del libro

for titulo in secuencia:
    pedir(titulo)
print(pedir.cache_info())
```

Y córrelo con la secuencia del curso y con una tuya:

```
# Windows
cd $HOME\avanzados
.venv\Scripts\activate
py lru.py
py lru.py ABCDEABCDEABCDE 4

# macOS y Linux
cd ~/avanzados
source .venv/bin/activate
python3 lru.py
python3 lru.py ABCDEABCDEABCDE 4
```

**Qué observar:** con la secuencia del curso y $k$ = 4 imprime `CacheInfo(hits=5, misses=15, maxsize=4, currsize=4)`: los 15 fallos (*misses*) son exactamente los de LRU en el laboratorio y en la figura. Con la secuencia cíclica de cinco títulos y $k$ = 4 no hay un solo acierto (`hits=0, misses=15`): cada título se pide justo cuando LRU acaba de sacarlo. Es la secuencia que usa el adversario de la siguiente sección. Pega la tuya en el laboratorio 1 con $k$ = 4 y comprueba que los fallos coinciden.

## La cota inferior determinista y el adversario

¿Se puede hacer mejor que $k$ con una regla más lista que LRU? No, con ninguna política determinista.

**Teorema 9.4** (cota inferior determinista). Ningún algoritmo de paginación determinista es $c$-competitivo con $c < k$.

**Demostración · [Teorema 9.4](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#cota-k).** Sea $A$ determinista, con una caché de $k$ títulos, y sean $k+1$ títulos en total. El adversario arma la secuencia pedido a pedido: **en cada paso pide el único título de los $k+1$ que no está en la caché de $A$**. Como $A$ es determinista, el adversario puede simular su caché. Entonces $A$ falla **en los $n$ pedidos**.

Ahora cuenta lo que hace OPT sobre la misma secuencia. Cuando falla, saca el título cuyo próximo pedido está más lejos. Si el título sacado se vuelve a pedir, para entonces ya se pidió cada uno de los otros $k-1$ títulos viejos de la caché (la regla escoge al más lejano, así que todos los demás vuelven antes que él). Son $k-1$ pedidos distintos y todos son aciertos, de modo que el próximo fallo ocurre **al menos $k$ pedidos después**; y el único título que falta de los $k+1$ es justamente el sacado, así que antes no puede haber otro fallo. Así OPT falla a lo más una vez cada $k$ pedidos, más los $k$ del llenado inicial: $\mathrm{OPT}(\sigma) \le n/k + k$.

Si $A$ fuera $c$-competitivo, $n \le c(n/k + k) + b$ para todo $n$, es decir $n(1 - c/k) \le ck + b$. Con $c < k$ el lado izquierdo crece sin tope y la desigualdad falla para $n$ grande. $\blacksquare$

∎

Con la caché de $k = 3$ y los títulos A a D, el adversario pide `A B C D A B C D…` contra LRU: la víctima de cada fallo es justo el título que se pedirá después. En 16 pedidos LRU falla 16 veces y OPT, 8; con 200 pedidos y $k$ = 4, 200 contra 53: razón 3,77, que se acerca a 4 al alargar la secuencia.

*Diagrama: **El adversario.** Con $k = 3$ y cuatro títulos, siempre pide el que LRU no tiene. Arriba, el contenido de la caché de LRU después de cada pedido (todo ✗: 16 fallos). Abajo, el óptimo con el mismo flujo: hace un fallo y después gana al menos dos pedidos antes del siguiente. La razón es 16/8 y sube hacia $k$ = 3 al alargar.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#09-diagrama-4))

Esta secuencia no es exótica: pedir en rueda un conjunto de $k+1$ títulos es el **barrido** (*scan*) de un recorrido completo de un catálogo, y es el caso que más daña a LRU en los sistemas reales.

> **Laboratorio interactivo: Sé el adversario: arma la secuencia de consultas que más castiga a LRU y compárala con la cota k**
>
> Elige la política (LRU, FIFO o el marcado) y la capacidad $k$ de 2 a 5. Los títulos de abajo son botones: pide uno y mira la caché. «Pide el que falta» hace de adversario: pide un título que la política no tiene, así que falla siempre; «× 20» lo repite veinte veces. La gráfica traza la razón fallos÷óptimo después de cada pedido, junto a la línea verde de la cota $k$. Compara con pedir tú títulos al azar, o con «Ciclo A B C…» (la secuencia fija del párrafo anterior), y cambia a «Marcado aleatorizado»: «Pide el que falta» ve la caché y lo castiga igual, pero «Ciclo A B C…» no depende de sus monedas y deja al marcado con $k$ = 3 en una razón de 1,65 tras 200 pedidos.
>
> El adversario conoce la política y la caché: pide siempre un título que no está. Con *k* + 1 títulos distintos hay siempre uno que falta. El óptimo (Bélády) se recalcula con toda la secuencia, que ya conoce. Contra el marcado, «el que falta» es un adversario que ve la caché, es decir, que ve las monedas: el análisis 2·*H_k* vale contra uno que fija la secuencia de antemano (prueba «Ciclo A B C…»).
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#09-lab-2

## Marcado aleatorizado: el factor O(log k)

Si el adversario predice cada decisión, la solución es quitarle esa capacidad: que la víctima se escoja **al azar**. El adversario de esta sección es el **adversario ciego** (*oblivious adversary*), el que fija la secuencia entera sin ver las monedas del algoritmo (la distinción está en el [capítulo 2](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html)). Un adversario que viese las monedas simularía el algoritmo y repetiría la cota anterior.

El **algoritmo de marcado** (*marking algorithm*) divide el tiempo en fases, igual que la demostración de LRU. Cada título en la caché lleva una **marca** que dice «se pidió en esta fase»:

1. Al pedir un título (acierto o fallo), queda **marcado**.
2. Al fallar con la caché llena, la víctima es un título **sin marca**.
3. Si todos están marcados, empieza una **fase nueva**: se quitan todas las marcas.

LRU es un algoritmo de marcado (el menos reciente nunca está marcado si hay alguno sin marca) y la prueba de arriba vale para cualquier algoritmo de marcado: todos son $k$-competitivos. La versión de **Fiat, Karp, Luby, McGeoch, Sleator y Young (1991)** escoge la víctima **uniformemente al azar entre los sin marca**.

**Teorema 9.5** (el marcado aleatorizado es 2H_k-competitivo (Fiat y otros, 1991)). Contra un adversario que no ve las monedas, el número esperado de fallos del marcado aleatorizado cumple $\mathbb{E}[\mathrm{Marc}(\sigma)] \le 2 H_k \cdot \mathrm{OPT}(\sigma) + O(k)$, con $H_k = 1 + \tfrac12 + \dots + \tfrac1k \approx \ln k + 0{,}577$ el **número armónico** (*harmonic number*).

**Demostración · [Teorema 9.5](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#marcado-2hk).** Una fase $i$ pide $k$ títulos distintos. Llama **nuevos** a los que no se pidieron en la fase $i-1$ y sea $m_i$ cuántos son; los otros $k - m_i$ son **viejos**. Al empezar la fase $i$, la caché tiene exactamente los $k$ títulos de la fase anterior.

*Fallos esperados en una fase.* Cada título nuevo falla en su primer pedido: $m_i$ fallos (y queda marcado, así que ya no sale en la fase). Para los viejos, mira el **$j$-ésimo viejo** que se pide por primera vez en la fase ($j = 1, \dots, k - m_i$). En ese momento hay $k - j + 1$ viejos todavía sin pedir y, entre ellos, quienes no están en la caché son los que salieron como víctimas. Las víctimas de la fase salen siempre de los títulos sin marca, y esos son justamente los viejos aún no pedidos; los marcados no se tocan. Como cada víctima se escoge con la misma probabilidad entre los sin marca, **por simetría** el conjunto de viejos ausentes es un subconjunto uniforme del conjunto de los $k-j+1$ viejos pendientes, y hay ausentes tantos como títulos nuevos se han traído hasta ahora, a lo más $m_i$. La probabilidad de que el que se pide ahora falte es a lo más $m_i/(k-j+1)$. Sumando,

$$
\mathbb{E}[\text{fallos en la fase } i] \le m_i + \sum_{j=1}^{k-m_i} \frac{m_i}{k-j+1} = m_i\bigl(1 + H_k - H_{m_i}\bigr) \le m_i H_k,
$$

porque $H_{m_i} \ge 1$.

*Lo que paga OPT.* Entre las fases $i-1$ e $i$ se piden $k + m_i$ títulos distintos y la caché de OPT cabe $k$: debe fallar al menos $m_i$ veces. Así $\mathrm{OPT}_{i-1} + \mathrm{OPT}_i \ge m_i$. Sumando sobre todas las fases, cada fase aparece a lo más dos veces: $2\,\mathrm{OPT} \ge \sum_i m_i$.

*Juntas.* $\mathbb{E}[\mathrm{Marc}] \le H_k \sum_i m_i \le 2 H_k \cdot \mathrm{OPT}$, salvo el $O(k)$ de la primera fase. $\blacksquare$

∎

*Diagrama: **Marcado aleatorizado, $k = 4$.** Cada columna muestra la caché después del pedido. Verde: título marcado en la fase actual; blanco: sin marca, candidato a salir. En el pedido E todos los títulos de la caché estaban marcados: empieza una fase nueva y se borran las marcas. La víctima que se ve en cada fallo es un blanco escogido al azar (semilla 42).* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#09-diagrama-5))

Con $k = 4$, $2 H_4 \approx 4{,}17$, solo un poco menos que $k$. La ventaja es la forma: $k$ crece con la caché, $2H_k$ crece como $\ln k$. Con $k = 1.000$ la diferencia es 1.000 contra unos 15. Y es casi lo mejor posible: Fiat y otros demostraron que **ningún algoritmo aleatorizado** de paginación logra menos de $H_k$ contra un adversario ciego, así que $O(\log k)$ es el orden correcto. En la secuencia del curso con $k$ = 4 el marcado hizo 14 fallos con la semilla 42 y unos 14,3 en promedio sobre muchas semillas, contra 10 de OPT: una razón de 1,4, muy por debajo de 4,17. El peor caso de la teoría es raro en una secuencia natural.

## Actualización de listas con mover al frente

Otro problema de la misma familia: una **lista** de títulos sin orden, donde buscar uno cuesta su **posición** (cuántos hay que recorrer). Con pedidos que se repiten, conviene dejar adelante los populares. **Mover al frente** (*move-to-front*) hace lo más simple: al encontrar el título, se lo pasa a la cabeza.

*Diagrama: **Mover al frente.** La lista A B C D E; pedir E cuesta 5 y deja E A B C D; pedir C cuesta 4; volver a pedir E cuesta 2. El título pedido sube a la cabeza y los que no se piden se hunden solos.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html#09-diagrama-6))

**Teorema 9.6** (mover al frente es 2-competitivo (Sleator y Tarjan, 1985)). Para toda secuencia de pedidos, el costo de mover al frente es a lo más el doble del costo de cualquier algoritmo que mantenga la lista a su manera, incluso uno que conozca toda la secuencia.

La demostración es la del [capítulo 1](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html): un potencial. Sea $\Phi$ el número de **inversiones** (*inversions*) entre la lista de mover al frente y la lista del otro algoritmo $A$, es decir, parejas de títulos en orden distinto en ambas listas. Se pide el título $x$. Sea $a$ el número de títulos antes de $x$ en las **dos** listas y $b$ el de títulos antes de $x$ solo en la de mover al frente. Si $x$ está en la posición $a + b + 1$ de mover al frente y en la $\ge a + 1$ de $A$, entonces al moverlo al frente, los $a$ se vuelven inversiones nuevas ($+a$) y los $b$ dejan de serlo ($-b$). El costo amortizado es

$$
(a + b + 1) + (a - b) = 2a + 1 \le 2(\text{costo de } A) - 1.
$$

En el modelo con intercambios pagados (cada intercambio de dos vecinos cuesta 1), los reordenamientos que haga $A$ por su cuenta suben $\Phi$ a lo más lo que cuestan. Sumando sobre la secuencia queda el factor 2. Aquí también el algoritmo no ve el futuro y no necesita ver nada más que el pedido actual: el potencial es solo una herramienta de la demostración.

## Algoritmos con predicciones: cuando un modelo sugiere el futuro

Bélády necesita el futuro, y el futuro de una biblioteca no es completamente desconocido: hay patrones de consulta (los libros de una asignatura se piden en una semana) y un modelo de aprendizaje automático puede **predecir** cuándo se volverá a pedir cada título. Seguir ciegamente a la predicción es tentador: sacar el título que el modelo dice que tardará más en volver. Pero un modelo se equivoca, y una política que obedece a un predictor equivocado puede ser **arbitrariamente peor** que LRU, incluso con un error promedio bajo.

La idea de los **algoritmos con predicciones** (*learning-augmented algorithms*), que **Lykouris y Vassilvitskii** abrieron para la paginación en 2018, es juntar lo mejor de los dos mundos: usar la predicción **dentro del marcado**. Se respetan las fases y las marcas (así se hereda la garantía de peor caso, $O(\log k)$) y la predicción solo decide **cuál de los títulos sin marca** sale. Se buscan tres propiedades:

- **Consistencia** (*consistency*): con predicciones buenas, el factor baja a una constante pequeña, mucho menos que $2 H_k$.
- **Robustez** (*robustness*): con predicciones malas, nunca peor que $O(\log k)$, el del marcado sin ayuda.
- **Suavidad** (*smoothness*): entre un extremo y otro, el factor crece poco a poco con el error del modelo.

Es un enfoque reciente y activo (existe un portal con la bibliografía, citado abajo), y vale como regla de diseño: no confiar en el modelo sin una red de seguridad con garantía.

> **En la práctica.** Los sistemas reales casi nunca usan LRU exacta. **Redis** con `allkeys-lru` aproxima LRU muestreando unas pocas llaves (5 por omisión, parámetro `maxmemory-samples`) y sacando la menos reciente de la muestra; **Linux** mantiene listas «activa» e «inactiva» de páginas, una variante del reloj; los procesadores usan LRU en árbol (*pseudo-LRU*). El motivo es el costo de mantener el orden exacto en cada acierto. Y hay un matiz honesto: el factor competitivo es de **peor caso**, y las trazas reales tienen **localidad** (lo reciente suele volver), de modo que en la práctica LRU rinde mucho mejor que su cota $k$ y la crítica clásica al análisis competitivo es que no distingue políticas que en la realidad son muy distintas. La paginación con predicciones y el análisis con modelos de localidad son intentos de cerrar esa brecha.

### Práctica (en la terminal): Las políticas a mano: LRU, FIFO, Bélády y marcado sobre la secuencia del curso, y el adversario en acción

Usa la carpeta `avanzados` con `biblioteca.py` (la base del curso, publicada completa en el capítulo 1). Guarda este programa como `cache.py`. Primero repite `lru_cache` y después escribe las cuatro políticas con la misma convención del laboratorio (Bélády saca, en empate, la letra menor; el marcado usa `azar(42)`).

```
"""cache.py: la caché de la biblioteca con lru_cache y con las políticas escritas a mano (capítulo 9).

Uso: python cache.py        (importa biblioteca.py, que está en la misma carpeta)
"""
from collections import OrderedDict, deque
from functools import lru_cache
from math import inf

from biblioteca import CONSULTAS, azar

# --- 1. Lo que ya trae Python: lru_cache con capacidad 4 ---------------------------------------------

@lru_cache(maxsize=4)
def pedir(titulo):
    return titulo  # en la biblioteca real, aquí se iría a buscar el libro al disco

for t in CONSULTAS:
    pedir(t)
print("lru_cache(maxsize=4):", pedir.cache_info())

# --- 2. Las políticas a mano ---------------------------------------------------------------------------

def simular(secuencia, k, politica, semilla=42):
    """Devuelve el número de fallos. Política: LRU, FIFO, OPT (Bélády) o MARCADO."""
    r = azar(semilla)
    dentro = OrderedDict() if politica == "LRU" else deque()
    marcas, fallos = set(), 0
    for t, x in enumerate(secuencia):
        if x in dentro:
            if politica == "LRU":
                dentro.move_to_end(x)  # el que se acaba de usar pasa al final de la fila
            marcas.add(x)
            continue
        fallos += 1
        if len(dentro) == k:
            if politica in ("LRU", "FIFO"):
                fuera = next(iter(dentro))  # el primero de la fila: el menos reciente o el más antiguo
            elif politica == "OPT":
                futuro = {y: (secuencia.index(y, t + 1) if y in secuencia[t + 1:] else inf) for y in dentro}
                fuera = max(sorted(futuro), key=lambda y: futuro[y])  # el que tarda más en volver (empate: la letra menor)
            else:  # MARCADO
                if all(y in marcas for y in dentro):
                    marcas = set()  # fase nueva: se borran todas las marcas
                sin_marca = [y for y in dentro if y not in marcas]
                fuera = sin_marca[int(r() * len(sin_marca))]
            dentro.remove(fuera) if politica != "LRU" else dentro.pop(fuera)
        if politica == "LRU":
            dentro[x] = True
        else:
            dentro.append(x)
        marcas.add(x)
    return fallos

print("\nk    LRU  FIFO  OPT  MARCADO")
for k in range(2, 7):
    print(f"{k}  " + "".join(f"{simular(CONSULTAS, k, p):6d}" for p in ("LRU", "FIFO", "OPT", "MARCADO")))

# --- 3. El adversario: siempre pide el título que falta ----------------------------------------------------

def adversario_de_lru(k, n):
    titulos = [chr(65 + i) for i in range(k + 1)]  # k + 1 títulos distintos
    dentro, secuencia = [], []
    for _ in range(n):
        x = next(y for y in titulos if y not in dentro)  # uno que no está en la caché
        secuencia.append(x)
        if len(dentro) == k:
            dentro.pop(0)  # LRU: sale el menos reciente (aquí coincide con el primero)
        dentro.append(x)
    return secuencia

print("\nk  pedidos  LRU  OPT  razón")
for k in (2, 3, 4, 5):
    s = adversario_de_lru(k, 200)
    lru, opt = simular(s, k, "LRU"), simular(s, k, "OPT")
    print(f"{k}  {len(s):7d}  {lru:3d}  {opt:3d}  {lru / opt:5.2f}   (cota k = {k})")
```

Corre el programa:

```
# Windows
cd $HOME\avanzados
.venv\Scripts\activate
py cache.py

# macOS y Linux
cd ~/avanzados
source .venv/bin/activate
python3 cache.py
```

**Qué observar:** la primera línea repite `CacheInfo(hits=5, misses=15, ...)` y la fila de $k$ = 4 de la tabla da `15 17 10 14` (LRU, FIFO, OPT y marcado), los mismos números del laboratorio 1. Para $k$ = 2 a 6, ninguna política baja de la columna OPT, y el marcado nunca pasa de `2·H_k·OPT`. En la segunda tabla, el adversario hace que LRU falle los 200 pedidos y las razones son 1,98, 2,90, 3,77 y 4,55: **siempre por debajo de $k$** (2, 3, 4, 5) y subiendo hacia él al alargar la secuencia, justo la cota del teorema.

## La idea clave

Un algoritmo en línea decide sin ver el futuro, y el **factor competitivo** lo compara, secuencia por secuencia, con quien sí lo ve. En paginación el precio de no saber es exactamente $k$ para cualquier política determinista (LRU y FIFO lo logran; ningún otro lo mejora), y el azar lo baja a $O(\log k)$ con el marcado. **Sin conocer el futuro, se compara contra quien sí lo conoce: el factor competitivo mide el precio de no saber.** El capítulo 10 cambia la restricción: no es el futuro lo que falta sino la memoria, y los datos pasan una sola vez.

## Pruébate

### Pruébate

- **Si alquilar cuesta 10 USD al día y comprar 300 USD, ¿qué paga la regla «comprar el día 30» cuando la necesidad dura 20 días? ¿Y 100 días?**
  Respuesta: Con 20 días solo alquila: 200 USD, igual que OPT (razón 1). Con 100 días alquila 29 y compra: $290 + 300 = 590$ contra 300 de OPT: razón 1,967.
- **¿Por qué un algoritmo en línea tiene derecho a una constante aditiva $b$ en $A(\sigma) \le c \cdot \mathrm{OPT}(\sigma) + b$?**
  Respuesta: Porque empieza con la caché vacía y los primeros fallos son inevitables para todos; sin la constante, una secuencia de un solo pedido ya daría razones absurdas. Con ella, solo importa el comportamiento al crecer la secuencia.
- **La secuencia `A B C D A B C D…` con una caché de $k = 3$, ¿cuántos fallos tiene LRU en 12 pedidos y cuántos tiene Bélády?**
  Respuesta: LRU falla los 12. Bélády falla 6: los 3 del llenado y uno más cada tres pedidos, porque saca siempre el título más lejano y los otros dos de la caché se piden antes de que vuelva a hacer falta (razón 2 en 12 pedidos, camino a 3).
- **¿Por qué el marcado aleatorizado no puede ganarle a LRU contra un adversario que ve sus monedas?**
  Respuesta: Porque si el adversario ve qué título quedó en la caché después de cada fallo, simula el algoritmo y pide siempre el título que falta, igual que contra uno determinista: falla en cada pedido. El $2H_k$ vale solo contra adversarios que fijan la secuencia sin ver el azar.
- **En la demostración de $2H_k$, ¿de dónde sale el factor 2?**
  Respuesta: De que OPT paga al menos $m_i$ entre las fases $i-1$ e $i$ juntas, y al sumar sobre todas las fases cada una se cuenta dos veces: $\sum_i m_i \le 2\,\mathrm{OPT}$.
- **¿Por qué no basta confiar en un modelo que predice cuándo vuelve cada título?**
  Respuesta: Porque un modelo que acierta en promedio puede errar justo donde importa, y obedecerlo sin red de seguridad lleva a una razón arbitrariamente mala; las políticas con predicciones mantienen las fases del marcado para no pasar de $O(\log k)$ aunque el modelo falle.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Las políticas **ARC** (*Adaptive Replacement Cache*), **2Q** y **LIRS** mejoran a LRU en trazas reales (bases de datos, sistemas de archivos). ¿Qué problema de LRU resuelve cada una, y por qué el análisis competitivo no las distingue de LRU?
   Pista: busca «ARC cache Megiddo Modha», «2Q cache algorithm» y «scan resistance LRU».
2. El problema de los **$k$ servidores** (*k-server problem*) generaliza la paginación a un espacio métrico. ¿Qué dice la **conjetura de los $k$ servidores** y qué se sabe hoy (Koutsoupias y Papadimitriou, 1995)?
   Pista: busca «k-server conjecture work function algorithm» y «randomized k-server conjecture».
3. El **problema de la secretaria** (*secretary problem*) es otro clásico en línea: aceptar o rechazar candidatos que llegan de uno en uno. ¿Qué regla da probabilidad $1/e$ de escoger al mejor?
   Pista: busca «secretary problem 1/e stopping rule».
4. Los **anuncios en línea** (*online matching*, AdWords) se resuelven con un algoritmo $(1 - 1/e)$-competitivo. ¿Cómo se relaciona esa constante con la del alquiler de esquís aleatorizado?
   Pista: busca «online bipartite matching ranking algorithm Karp Vazirani Vazirani».
5. ¿Qué es el **análisis competitivo con aumento de recursos** (*resource augmentation*) y por qué LRU con una caché de $2k$ contra OPT con $k$ da una cota mucho mejor que $k$?
   Pista: busca «resource augmentation paging Sleator Tarjan k/(k-h+1)».

## Para saber más

### Para saber más

- [Algoritmo en línea (Wikipedia)](https://en.wikipedia.org/wiki/Online_algorithm) · el modelo, con referencias a Sleator y Tarjan (1985), que introdujeron el análisis competitivo con LRU y mover al frente, en inglés
- [Lykouris y Vassilvitskii, «Competitive Caching with Machine Learned Advice»](https://arxiv.org/abs/1802.05399) · la caché con predicciones, en inglés
- [Algorithms with Predictions](https://algorithms-with-predictions.github.io/) · portal con la bibliografía del área, en inglés
- [Problema del alquiler de esquís (Wikipedia)](https://en.wikipedia.org/wiki/Ski_rental_problem) · versiones y referencias, en inglés
- [Análisis competitivo (Wikipedia)](https://en.wikipedia.org/wiki/Competitive_analysis_%28online_algorithm%29) · definiciones y ejemplos, en inglés
- [functools.lru_cache, documentación de Python](https://docs.python.org/3/library/functools.html#functools.lru_cache) · la caché LRU de la biblioteca estándar
