---
titulo: "Estructuras de datos avanzadas"
curso: "Algoritmos avanzados"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Estructuras de datos avanzadas

*El índice de títulos de Biblioteca Ejemplo recibe un millón de consultas al día y no todas pesan igual: unos pocos libros se piden miles de veces y la mayoría casi nunca. Un árbol balanceado trata a todos por igual; las estructuras de este capítulo se diseñan para la secuencia de operaciones que van a recibir. Seis ideas: el montículo que pospone el trabajo, el árbol que se reorganiza con cada consulta, la lista que se equilibra con monedas, el árbol que busca en tiempo doble logarítmico, la estructura que conserva todas sus versiones y la que se dibuja pensando en el disco.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html.

El material de Computación está en proceso de curado: puede tener errores.

En Biblioteca Ejemplo, el equipo de búsqueda guarda los 75.000 títulos en un índice ordenado y lo consulta cerca de un millón de veces al día. Un primer curso de algoritmos ya dio las estructuras estándar para eso: tablas hash en [Tablas hash](https://aaramirez.github.io/algoritmos/05-tablas-hash.html), árboles AVL (de Adelson-Velsky y Landis), rojinegros y B en [Árboles de búsqueda](https://aaramirez.github.io/algoritmos/06-arboles-de-busqueda.html) y el montículo binario en [Montículos](https://aaramirez.github.io/algoritmos/07-monticulos.html). Todas prometen lo mismo: el peor caso de **cada** operación. Este capítulo cambia la pregunta, como el [capítulo 1](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html): ¿cuánto cuesta una **secuencia** de operaciones, y qué estructura se diseña para ella? Casi todas las demostraciones usan el método del potencial que ese capítulo formaliza.

## Montículos de Fibonacci y por qué mejoran Dijkstra en teoría

> **Imagínalo así.** Una bandeja de pendientes. El montículo binario es una secretaria que ordena cada papel en el momento en que llega: la bandeja siempre está en orden, pero cada papel cuesta un esfuerzo. El **montículo de Fibonacci** (*Fibonacci heap*) tira los papeles a la bandeja sin ordenarlos y solo ordena un poco cuando alguien pide «el más urgente», y entonces aprovecha para dejar la bandeja ordenada para los siguientes pedidos. El trabajo se paga cuando hace falta, no por adelantado.

Una **cola de prioridad** (*priority queue*) guarda llaves y entrega la menor: `insertar`, `extraer-mín` y, en los algoritmos de grafos, `disminuir-llave` (*decrease-key*: rebajar la llave de un elemento que ya está). El algoritmo de Dijkstra ([Caminos mínimos](https://aaramirez.github.io/algoritmos/09-caminos-minimos.html)) hace $V$ extracciones y hasta $E$ disminuciones. Con un montículo binario cada una cuesta $O(\log V)$ y el total es $O(E \log V)$. Fredman y Tarjan (1984; versión de revista, 1987) inventaron una estructura donde `disminuir-llave` cuesta $O(1)$ **amortizado** y `extraer-mín`, $O(\log n)$ amortizado, y con ella Dijkstra baja a $O(E + V \log V)$.

La estructura es un conjunto de árboles ordenados como montículo (cada padre es menor que sus hijos), con las **raíces** (*roots*) en una lista circular doblemente enlazada, un puntero a la raíz mínima y, en cada nodo, su grado (número de hijos), su padre, sus hijos y un bit de **marca** (*mark*): «este nodo ya perdió un hijo». Las operaciones son perezosas:

- **Insertar**: el elemento nuevo es un árbol de un solo nodo que se agrega a la lista de raíces. $O(1)$.
- **Unir** dos montículos: se concatenan las listas de raíces. $O(1)$.
- **Extraer-mín**: se quita la raíz mínima, sus hijos pasan a la lista de raíces y se **consolida** (*consolidate*): mientras haya dos raíces con el mismo grado, la mayor se cuelga de la menor. Al terminar, cada grado aparece una sola vez entre las raíces.
- **Disminuir-llave** de $x$: se rebaja. Si $x$ sigue siendo mayor que su padre, no hay nada más que hacer. Si no, se **corta** (*cut*) de su padre y pasa a la lista de raíces. El padre pierde un hijo: si no estaba marcado, se marca; si ya estaba marcado, también se corta, y así hacia arriba. Esa serie de cortes es el **corte en cascada** (*cascading cut*) y la regla «un nodo puede perder un hijo, pero no dos» es lo que mantiene los árboles anchos.

*Diagrama: **Disminuir una llave con corte en cascada.** A la izquierda, un montículo con dos árboles y dos nodos marcados (borde punteado). Al rebajar 35 a 2 se corta el 35; su padre 26 estaba marcado y se corta; su abuelo 24 también; el 7 es raíz y la cascada se detiene. A la derecha, el resultado: cinco raíces sin marcas. Abajo, el costo amortizado de cada operación.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#04-diagrama-1))

### El análisis con potencial

Sea $t$ el número de raíces y $m$ el de nodos marcados, y $\Phi = t + 2m$ el potencial. El potencial cuenta el trabajo pospuesto: cada raíz extra es una consolidación futura y cada marca paga por adelantado un corte en cascada.

- *Insertar*: el costo real es 1 y $t$ sube en 1, así que el costo amortizado es $O(1)$.
- *Disminuir-llave* con $c$ cortes (el primero y $c-1$ en cascada): el costo real es $O(c)$. Cada corte agrega una raíz, así que $t$ sube en $c$. Cada corte en cascada desmarca un nodo ($m$ baja en $c - 1$) y a lo sumo se marca un nodo nuevo, el último padre. Entonces $\Delta\Phi \le c + 2(-(c-1) + 1) = 4 - c$. Escalando las unidades del potencial para que dominen la constante oculta del costo real, el costo amortizado es $O(c) + 4 - c = O(1)$. En el ejemplo de la figura: 3 cortes, $\Phi$ pasa de 6 a 5 y el costo amortizado es $3 + (5 - 6) = 2$.
- *Extraer-mín*: sea $D(n)$ una cota del grado máximo de un nodo en un montículo de $n$ elementos. La raíz tenía a lo sumo $D(n)$ hijos, que ahora son raíces, así que la consolidación recorre $t + D(n) - 1$ raíces, con costo real $O(t + D(n))$. Después de consolidar quedan a lo sumo $D(n) + 1$ raíces (una por grado) y ninguna marca nueva, de modo que $\Delta\Phi \le D(n) + 1 - t$. El costo amortizado es $O(t + D(n)) + D(n) + 1 - t = O(D(n))$.

Falta la cota para $D(n)$, y es aquí donde entra Fibonacci.

**Teorema 4.1** (grado máximo en un montículo de Fibonacci). Si $x$ es un nodo de grado $k$, su subárbol tiene al menos $F_{k+2} \ge \varphi^k$ nodos, donde $F_j$ es el $j$-ésimo número de Fibonacci y $\varphi = (1+\sqrt5)/2 \approx 1{,}618$. Por lo tanto $D(n) \le \log_\varphi n$.

**Demostración · [Teorema 4.1](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#c4-grado-fibonacci).** Sean $y_1, \dots, y_k$ los hijos de $x$ en el orden en que se colgaron de él. Cuando se colgó $y_i$, el nodo $x$ ya tenía los hijos $y_1,\dots,y_{i-1}$, es decir, grado al menos $i-1$; y como solo se cuelgan raíces del mismo grado, $y_i$ tenía también grado al menos $i-1$. Desde entonces $y_i$ perdió a lo sumo un hijo (si hubiera perdido dos, la regla del corte en cascada lo habría cortado de $x$). Por eso $\text{grado}(y_i) \ge i - 2$.

Sea $s_k$ el menor tamaño posible de un subárbol cuya raíz tiene grado $k$. Con $s_0 = 1$ y $s_1 = 2$, contando a $x$, a $y_1$ (al menos 1 nodo) y a los demás hijos,

$$
s_k \;\ge\; 2 + \sum_{i=2}^{k} s_{i-2}.
$$

Por inducción $s_k \ge F_{k+2}$: es cierto para $k = 0, 1$ y, como $F_{k+2} = 1 + \sum_{j=0}^{k} F_j$, el paso inductivo da $s_k \ge 2 + \sum_{i=2}^{k} F_i = 1 + \sum_{j=0}^{k} F_j = F_{k+2}$. Finalmente $F_{k+2} \ge \varphi^k$ (se verifica con $k = 0, 1$ y la misma recurrencia, pues $\varphi^2 = \varphi + 1$). Entonces $n \ge \varphi^{D(n)}$. $\blacksquare$

∎

Con $n = 75.000$ elementos, $D(n) \le 23$.

### Por qué «en teoría»

Con $V = 10^6$ vértices y $E = 10^7$ aristas, $E \log_2 V \approx 2 \cdot 10^8$ y $E + V \log_2 V \approx 3 \cdot 10^7$: unas siete veces menos en el conteo abstracto. En la práctica casi nadie lo nota: el montículo de Fibonacci tiene constantes altas y mala localidad de memoria, y un montículo binario sobre un arreglo suele ganarle en grafos reales. El valor del montículo de Fibonacci es otro: demostró que la cota $O(E + V \log V)$ es alcanzable y es el ejemplo de manual del análisis amortizado con potencial.

## Árboles biselados (*splay*): reorganizarse con cada acceso

> **Imagínalo así.** El escritorio de un bibliotecario. Los libros que acaba de usar quedan arriba de la pila y los que no ha tocado en meses se hunden solos. Nadie anota cuántas veces se pidió cada libro: la propia pila se reorganiza. Si pasa una semana en que todos piden *Don Quijote*, el Quijote queda a un paso.

Un **árbol biselado** (*splay tree*, Sleator y Tarjan, 1985) es un árbol binario de búsqueda sin información de balance: ni alturas, ni colores. Su única regla es que **después de cada acceso, el nodo tocado se sube a la raíz** con una serie de rotaciones. Si un acceso es caro, deja el árbol en mejor forma para los siguientes. La subida se hace por pasos, según dónde estén el nodo $x$, su padre $p$ y su abuelo $g$:

- **zig**: $p$ es la raíz. Una rotación de $x$ sobre $p$.
- **zig-zig**: $x$ y $p$ son hijos del mismo lado. Primero se rota $p$ sobre $g$ y **después** $x$ sobre $p$.
- **zig-zag**: $x$ y $p$ son hijos de lados opuestos. Se rota $x$ sobre $p$ y luego $x$ sobre $g$.

*Diagrama: **Los tres pasos del biselado.** El nodo accedido $x$ (en naranja) sube siempre; $A$, $B$, $C$ y $D$ son subárboles que se conservan intactos. En el zig-zig la cadena $g, p, x$ se invierte; en el zig-zag $x$ queda con $p$ y $g$ como hijos.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#04-diagrama-2))

El orden del zig-zig importa: si se rotara siempre $x$ sobre su padre (sin tocar primero a $p$), una cadena de $n$ nodos accedida desde la hoja quedaría casi igual de larga, y el acceso siguiente volvería a costar $n$. El zig-zig, en cambio, **corta a la mitad** la profundidad de todos los nodos del camino.

Una operación aislada puede costar $\Theta(n)$; lo que se demuestra es el costo de la secuencia. Sea $s(v)$ el número de nodos del subárbol de $v$, su **rango** (*rank*) $r(v) = \log_2 s(v)$ y el potencial $\Phi = \sum_v r(v)$ del árbol. Para una cadena de $n$ nodos, $\Phi = \log_2 n!\approx n\log_2 n$; para un árbol perfecto, $\Phi = O(n)$: el potencial mide cuán desbalanceado está el árbol.

**Teorema 4.2** (lema del acceso (Sleator y Tarjan, 1985)). El costo amortizado de biselar un nodo $x$ en un árbol de raíz $t$, contando una unidad por rotación, es a lo sumo $3\,(r(t) - r(x)) + 1$, donde $r$ es el rango antes del biselado.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#c4-lema-acceso).** Sea $r'$ el rango después de un paso. Se demuestra que cada paso tiene costo amortizado (rotaciones más $\Delta\Phi$) de a lo sumo $3(r'(x) - r(x))$, más 1 si es un zig.

*Zig.* Cuesta 1 rotación. Solo cambian $x$ y $p$, con $r'(x) = r(p)$ y $r'(p) \le r'(x)$. Entonces $\Delta\Phi = r'(p) - r(x) \le r'(x) - r(x)$ y el costo amortizado es $\le 1 + r'(x) - r(x) \le 1 + 3(r'(x) - r(x))$.

*Zig-zig.* Cuesta 2 rotaciones. Como $r'(x) = r(g)$,

$$
\text{amortizado} = 2 + r'(p) + r'(g) - r(x) - r(p) \;\le\; 2 + r'(x) + r'(g) - 2r(x),
$$

porque $r'(p) \le r'(x)$ y $r(p) \ge r(x)$. El subárbol nuevo de $x$ contiene al subárbol viejo de $x$, al nuevo de $g$ y a $p$, y los dos primeros son disjuntos: $s(x) + s'(g) \le s'(x) - 1$. Por la desigualdad entre la media aritmética y la geométrica, $\log_2 s(x) + \log_2 s'(g) \le 2\log_2\frac{s(x) + s'(g)}{2} \le 2\log_2 s'(x) - 2$, es decir

$$
r(x) + r'(g) \le 2r'(x) - 2.
$$

Sustituyendo $r'(g) \le 2r'(x) - 2 - r(x)$ queda $\text{amortizado} \le 2 + r'(x) + 2r'(x) - 2 - r(x) - 2r(x) = 3(r'(x) - r(x))$.

*Zig-zag.* Cuesta 2 rotaciones. Ahora $r'(x) = r(g)$ y $r(x) \le r(p)$, luego $\text{amortizado} \le 2 + r'(p) + r'(g) - 2r(x)$. Los subárboles nuevos de $p$ y de $g$ son disjuntos y están dentro del de $x$: $s'(p) + s'(g) \le s'(x) - 1$, y como antes $r'(p) + r'(g) \le 2r'(x) - 2$. Entonces $\text{amortizado} \le 2(r'(x) - r(x)) \le 3(r'(x) - r(x))$.

Al sumar sobre todos los pasos del biselado la suma $\sum 3(r'(x) - r(x))$ se **telescopa** (los rangos intermedios se cancelan) en $3(r(t) - r(x))$, porque al final $x$ es la raíz. El «+1» sale una sola vez, del posible zig del último paso. $\blacksquare$

∎

**Consecuencia.** Con $m$ accesos a un árbol de $n$ nodos, el potencial inicial es a lo sumo $n \log_2 n$ y el final no es negativo, así que el costo total real es a lo sumo $m(3\log_2 n + 1) + n\log_2 n$: $O(\log n)$ amortizado por acceso, sin guardar un solo dato de balance. Y el lema dice más: acceder a una llave muy pesada cuesta casi nada, de modo que un biselado es tan bueno como el mejor árbol fijo para la frecuencia de accesos (**optimalidad estática**, *static optimality*). La **conjetura de optimalidad dinámica** (*dynamic optimality*: es, salvo una constante, tan bueno como cualquier árbol que pueda reorganizarse) sigue abierta desde 1985; la idea de reorganizarse con el uso reaparece en el [capítulo 9](https://aaramirez.github.io/algoritmos-avanzados/09-algoritmos-en-linea.html).

> **Laboratorio interactivo: Un árbol biselado: busca una llave y mira las rotaciones que la suben a la raíz, con el potencial antes y después**
>
> Parte de una cadena de 15 llaves (la peor entrada para un árbol sin balancear: se insertaron en orden decreciente, así que la 15 es la raíz y la 1 está en el fondo). Pulsa «Paso» para ver un paso del biselado a la vez, o «Iniciar» para animarlos todos. Buscar la llave 1 cuesta 14 rotaciones, siete zig-zig, pero el potencial baja de 40,25 a 23,21: el costo amortizado es $14 + (23{,}21 - 40{,}25) = -3{,}04$, muy por debajo de la cota $3(\log_2 15 - \log_2 1) + 1 = 12{,}72$. Cambia la secuencia a «1, 2, …, 15 en orden», que en total cuesta 48 rotaciones, o a «20 llaves al azar», o prueba el árbol inicial equilibrado. En el histograma, cada barra es el costo real de un acceso, el punto es el amortizado y la raya verde es la cota.
>
> Cada paso del biselado es un *zig* (una rotación, solo al final), un *zig-zig* (dos rotaciones del mismo lado: primero el padre y luego el nodo) o un *zig-zag* (dos rotaciones opuestas). El potencial es Φ = Σ log₂ *s*(*x*), con *s*(*x*) el número de nodos del subárbol de *x*. «Otra semilla» cambia las llaves al azar de la secuencia.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#04-lab-1

Los biselados tienen un costo oculto: **cada lectura escribe** en el árbol, lo que complica la concurrencia y no sirve cuando se necesita un peor caso garantizado por operación.

## Listas de saltos: un árbol balanceado hecho con monedas

> **Imagínalo así.** Un metro con trenes expresos. La línea local para en todas las estaciones; una línea expresa para en una de cada dos; una súper expresa, en una de cada cuatro. Para ir lejos se toma la más rápida y se baja a una línea más lenta cuando el siguiente tramo se pasaría del destino.

Una **lista de saltos** (*skip list*, Pugh, 1990) es una lista enlazada ordenada con carriles. Todas las llaves están en el nivel 1. Cada llave **sube** un nivel más mientras una moneda justa salga cara, así que la mitad de las llaves llegan al nivel 2, la cuarta parte al 3, y así. En cada nivel las llaves que llegaron están enlazadas entre sí.

- **Buscar** una llave $k$: se empieza en el nivel más alto, a la izquierda. Se avanza mientras la siguiente llave del nivel sea menor que $k$; cuando no, se baja un nivel. En el nivel 1 se mira si la siguiente es $k$.
- **Insertar**: se hace la misma búsqueda guardando, en cada nivel, el último nodo visitado; se tira la moneda para decidir cuántos niveles tendrá el nodo nuevo y se enlaza en cada uno de ellos, como en una lista enlazada.
- **Borrar**: se desenlaza de cada nivel.

No hay rotaciones, ni colores, ni balance. El equilibrio lo da el azar, con la misma moneda del [capítulo 2](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html): la estructura depende solo de las monedas y no del orden de las llaves. Insertar 1, 2, 3, …, 1.000 en orden, la peor entrada para un árbol binario común, no le hace nada.

*Diagrama: **Los títulos 1 a 16 en una lista de saltos.** Las alturas salen del generador del curso con semilla 42. En naranja, el camino de la búsqueda del 13: avanza por el nivel 3 (7, 9, 12), baja al ver el 14 y llega en 9 comparaciones. Los niveles 4 y 5 solo los alcanza el 14.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#04-diagrama-3))

### Qué se demuestra

**Espacio.** El nodo $i$-ésimo tiene altura $h$ con probabilidad $2^{-h}$, así que la altura esperada de un nodo es $\sum_{h \ge 1} h\,2^{-h} = 2$ y el número esperado de punteros es $2n$: el doble que una lista simple.

**Altura.** El número de nodos que alcanzan el nivel $i$ es $n/2^{i-1}$ en promedio. Sea $H$ el nivel más alto de la lista. Una llave pasa del nivel $h$ con probabilidad $2^{-h}$, así que por la cota de la unión $\Pr[H > h] \le n\,2^{-h}$. Entonces, con $L = \lceil \log_2 n \rceil$ y $x = L - \log_2 n \in [0, 1)$,

$$
E[H] = \sum_{h \ge 0} \Pr[H > h] \;\le\; L + \sum_{h \ge L} n\,2^{-h} \;\le\; L + 2n\,2^{-L} \;=\; \log_2 n + x + 2\cdot 2^{-x} \;\le\; \log_2 n + 2,
$$

porque la función $x + 2\cdot 2^{-x}$ es convexa y vale 2 en los dos extremos del intervalo. Más aún, $\Pr[H > c\log_2 n] \le n^{1-c}$: con probabilidad alta la altura es $O(\log n)$ (el mismo argumento de cota de la unión del [capítulo 2](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html)).

**Costo de buscar.** Pugh lo analiza **recorriendo la búsqueda al revés**: desde la llave encontrada, en el nivel 1, hacia arriba y a la izquierda. En cada nodo del camino inverso, o el nodo tiene un nivel más (lo que ocurre con probabilidad $1/2$ y obliga a **subir**) o no lo tiene (probabilidad $1/2$ y se **retrocede** a la izquierda). Sea $C(k)$ el número esperado de pasos para subir $k$ niveles. En el primer paso se sube con probabilidad $1/2$ y se retrocede con probabilidad $1/2$:

$$
C(k) = 1 + \tfrac12 C(k-1) + \tfrac12 C(k) \;\Longrightarrow\; C(k) = 2 + C(k-1) \;\Longrightarrow\; C(k) = 2k.
$$

Subir hasta el nivel $L(n) = \log_2 n$ cuesta entonces $2\log_2 n$ pasos esperados. Por encima de $L(n)$ hay, en promedio, $n \cdot 2^{-L(n)} = 1$ nodo en el nivel siguiente, y a lo sumo $1/(1 - 1/2) = 2$ en todos los niveles superiores juntos, lo que agrega a lo sumo 2 pasos esperados. Resultado, de Pugh:

$$
E[\text{pasos de una búsqueda}] \;\le\; 2\log_2 n + 2 \qquad\text{(con }p = \tfrac12\text{)}.
$$

Con $n = 1.000$ la cota es 21,93. En el experimento de la práctica, con la semilla 42, la media da 20,01 (máxima de 35).

Una advertencia: la cota vale contra un **adversario ciego** (*oblivious adversary*), que no ve las monedas; quien las ve puede armar consultas lentas, como con el hashing universal del [capítulo 3](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html).

> **Laboratorio interactivo: Lista de saltos: inserta llaves, mira los niveles que salen al azar y la búsqueda que baja por ellos**
>
> La lista empieza con los títulos 1 a 16, con las alturas de la figura (1, 2, 1, 2, 2, 1, 3, 1, 3, 1, 1, 3, 2, 5, 1, 3). Escribe una llave y pulsa «Insertar»: la lectura dice qué monedas salieron. Pulsa «Buscar» (o «Paso de la búsqueda») para ver el camino naranja, con cada comparación explicada. La segunda gráfica compara las llaves de cada nivel con lo esperado, $n/2^{i-1}$. Pulsa «Experimento: 1.000 títulos» para insertar 1.000 llaves en orden y medir la búsqueda en promedio contra la cota $2\log_2 n + 2$; con la semilla 42 salen 13 niveles y 20,01 comparaciones en promedio. «Otra semilla» cambia las monedas.
>
> Cada llave nueva sube un nivel mientras una moneda justa (el generador mulberry32 del curso, semilla 42) saque cara. La búsqueda empieza arriba a la izquierda: avanza mientras la siguiente llave del nivel sea menor y baja un nivel cuando no. El dibujo admite hasta 24 llaves; el experimento de 1.000 usa otra lista, sin dibujo.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#04-lab-2

La lista de saltos sirve cuando se necesita un índice ordenado en memoria con muchos hilos: sus actualizaciones tocan pocos punteros vecinos y son más fáciles de hacer concurrentes que las rotaciones de un árbol. La usan el tipo de conjuntos ordenados de Redis, la `ConcurrentSkipListMap` de Java y la memoria de escritura (*memtable*) de LevelDB.

### Práctica (en la terminal): Construye una lista de saltos con las monedas del curso y mide la búsqueda contra la cota

Usa la carpeta `avanzados` del capítulo 1, con su entorno virtual y el archivo `biblioteca.py`. Activa el entorno (si ya está activo, sáltate este paso):

```
# Windows
cd $HOME\avanzados
.venv\Scripts\activate

# macOS y Linux
cd ~/avanzados
source .venv/bin/activate
```

Guarda este programa como `saltos.py` en esa carpeta:

```
"""saltos.py: una lista de saltos (Pugh, 1990) para el índice de títulos de la biblioteca.

Cada llave sube de nivel mientras una moneda justa (el mulberry32 del curso) saque cara.
Uso: python saltos.py
"""
import math

from biblioteca import azar

P = 0.5          # probabilidad de subir un nivel más
MAX_NIVEL = 32   # tope de niveles (de sobra para 2^32 llaves)

class Nodo:
    __slots__ = ("llave", "sig")

    def __init__(self, llave, nivel):
        self.llave = llave
        self.sig = [None] * nivel   # sig[i] = siguiente nodo en el nivel i

class ListaDeSaltos:
    def __init__(self, r=None):
        self.r = r or azar(42)
        self.cabeza = Nodo(None, MAX_NIVEL)
        self.niveles = 1
        self.n = 0

    def nivel_al_azar(self):
        h = 1
        while h < MAX_NIVEL and self.r() < P:
            h += 1
        return h

    def _predecesores(self, llave):
        """Baja desde el nivel más alto; devuelve el último nodo con llave menor en cada nivel
        y el número de comparaciones con llaves."""
        previo = [self.cabeza] * MAX_NIVEL
        x, pasos = self.cabeza, 0
        for i in range(self.niveles - 1, -1, -1):
            while x.sig[i] is not None:
                pasos += 1
                if x.sig[i].llave < llave:
                    x = x.sig[i]
                else:
                    break
            previo[i] = x
        return previo, pasos

    def buscar(self, llave):
        previo, pasos = self._predecesores(llave)
        x = previo[0].sig[0]
        return (x is not None and x.llave == llave), pasos + 1   # +1: la comparación de igualdad

    def insertar(self, llave):
        previo, _ = self._predecesores(llave)
        x = previo[0].sig[0]
        if x is not None and x.llave == llave:
            return x
        h = self.nivel_al_azar()
        self.niveles = max(self.niveles, h)
        nuevo = Nodo(llave, h)
        for i in range(h):
            nuevo.sig[i] = previo[i].sig[i]
            previo[i].sig[i] = nuevo
        self.n += 1
        return nuevo

    def alturas(self):
        """Altura de cada nodo, en el orden de las llaves."""
        out, x = [], self.cabeza.sig[0]
        while x is not None:
            out.append((x.llave, len([s for s in x.sig])))
            x = x.sig[0]
        return out

    def nodos_por_nivel(self):
        cuenta = [0] * self.niveles
        for _, h in self.alturas():
            for i in range(h):
                cuenta[i] += 1
        return cuenta

if __name__ == "__main__":
    # 1) Dieciséis títulos, del 1 al 16, insertados en orden
    chica = ListaDeSaltos(azar(42))
    for t in range(1, 17):
        chica.insertar(t)
    print("Títulos 1..16, alturas:", " ".join(f"{k}:{h}" for k, h in chica.alturas()))
    print("Nodos por nivel:", chica.nodos_por_nivel())
    print("Buscar el 13:", chica.buscar(13))

    # 2) Mil títulos, también en orden creciente (el peor caso de un árbol sin balancear)
    N = 1000
    L = ListaDeSaltos(azar(42))
    for t in range(1, N + 1):
        L.insertar(t)
    print(f"\n{N} títulos en orden creciente")
    print("Niveles:", L.niveles, " cota esperada log2(n) + 2 =", round(math.log2(N) + 2, 2))
    print("Nodos por nivel:", L.nodos_por_nivel())
    pasos = [L.buscar(t)[1] for t in range(1, N + 1)]
    print("Comparaciones por búsqueda: media", round(sum(pasos) / N, 2), " máxima", max(pasos),
          " cota esperada 2 log2(n) + 2 =", round(2 * math.log2(N) + 2, 2))
    print("Un árbol binario sin balancear, con esa misma entrada, tendría altura", N)
```

Y ejecútalo:

```
# Windows
py saltos.py

# macOS y Linux
python3 saltos.py
```

**Qué observar:** con los títulos 1 a 16 las alturas son `1:1 2:2 3:1 4:2 5:2 6:1 7:3 8:1 9:3 10:1 11:1 12:3 13:2 14:5 15:1 16:3` (las de la figura), con 16, 9, 5, 1 y 1 nodos por nivel, y buscar el 13 cuesta 9 comparaciones. Con 1.000 títulos en orden creciente salen 13 niveles (la cota esperada es 11,97: el máximo de las alturas es una variable aleatoria y puede quedar un poco encima) y 1.000, 483, 253, 126, 68, 28, 14, 9, 2, 2, 1, 1 y 1 nodos por nivel, muy cerca de $1.000/2^{i-1}$. La búsqueda cuesta 20,01 comparaciones en promedio y 35 en el peor caso, contra una cota esperada de 21,93: el árbol sin balancear de la misma entrada tendría altura 1.000. Cambia la semilla en `ListaDeSaltos(azar(42))` y verás que las cifras se mueven poco: la garantía es de la esperanza, no de una semilla.

## Árboles de van Emde Boas: operaciones en O(log log u)

> **Imagínalo así.** Buscar un nombre en una agenda partida en secciones. Si el número de teléfono tiene 8 cifras, las 4 primeras eligen la hoja y las 4 últimas el renglón dentro de ella. Cada hoja es otra agenda más chica, que se parte igual. En vez de preguntar «¿mayor o menor?» treinta veces (una búsqueda binaria sobre $2^{32}$ identificadores), se parte el número por la mitad de sus **bits** cinco veces.

Los árboles binarios de búsqueda comparan llaves y no pueden bajar de $\Omega(\log n)$ comparaciones. Pero las llaves de la biblioteca son enteros: los identificadores de título caben en $u$ valores posibles, por ejemplo $u = 2^{32}$. Con enteros se puede **indexar** en vez de comparar. El **árbol de van Emde Boas** (*van Emde Boas tree*, 1975) guarda un subconjunto de $\{0, 1, \dots, u-1\}$ y responde `miembro`, `insertar`, `borrar`, `mínimo`, `máximo`, **predecesor** y **sucesor** (el elemento anterior y el siguiente del conjunto) en $O(\log\log u)$. Para $u = 2^{32}$, $\log_2\log_2 u = 5$.

La estructura para el universo $u$ guarda:

- `min` y `max` como campos propios. Es el truco central: el `min` queda **fuera** de la parte recursiva y no se vuelve a guardar en los grupos; el `max` se guarda además como campo, pero sigue dentro de su grupo.
- $\sqrt{u}$ **grupos** (*clusters*), cada uno una estructura de van Emde Boas de universo $\sqrt{u}$. Un valor $x$ vive en el grupo $\text{alto}(x) = \lfloor x/\sqrt u\rfloor$, en la posición $\text{bajo}(x) = x \bmod \sqrt u$. Con bits, es partir los $\log_2 u$ bits de $x$ en una mitad alta y una baja.
- un **resumen** (*summary*), otra estructura de universo $\sqrt{u}$ que dice cuáles grupos no están vacíos.

*Diagrama: **Van Emde Boas con $u = 16$ y $S = \{2, 3, 4, 5, 7, 14, 15\}$.** El 2 (el mínimo) vive solo arriba y el 15 (el máximo) está arriba y también en su grupo; los grupos cubren de a 4 valores y el resumen anota los grupos no vacíos: $\{0, 1, 3\}$. Cada grupo y el resumen son estructuras de universo 4 que se parten igual.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#04-diagrama-4))

Las operaciones hacen **a lo sumo una llamada recursiva que no sea trivial**, y por eso el costo es doble logarítmico:

- `miembro(x)`: si $x$ es el `min` o el `max`, sí; si no, se pregunta al grupo `alto(x)` por `bajo(x)`. Una llamada.
- `insertar(x)`: si la estructura está vacía, se anota como `min` y `max` en tiempo constante. Si no, si $x$ es menor que `min`, se intercambian (el viejo mínimo es el que baja a los grupos). Si el grupo de $x$ estaba vacío hay que avisarle al **resumen** (una llamada recursiva) pero entonces la inserción en el grupo vacío es de tiempo constante, porque solo anota su `min` y `max`. Si el grupo ya tenía elementos, solo se llama al grupo (una llamada). Nunca se llaman las dos.
- `sucesor(x)`: si $x <$ `min`, es el `min`. Si no, se mira el `max` del grupo de $x$: si `bajo(x)` es menor, el sucesor está en el mismo grupo (una llamada al grupo); si no, se le pide al resumen el siguiente grupo no vacío (una llamada al resumen) y su `min` es la respuesta, en tiempo constante. En el ejemplo de la figura, el sucesor de 5 es 7 (se queda en el grupo 1) y el sucesor de 7 es 14 (salta, por el resumen, al grupo 3).
- `borrar` usa el mismo truco: al borrar el `min` se baja a buscar el siguiente en el grupo mínimo y se vuelve a poner arriba.

**El costo.** Sea $T(u)$ el costo en el peor caso. Con una sola llamada sobre un universo de raíz cuadrada y trabajo constante,

$$
T(u) \le T(\sqrt u) + O(1).
$$

Con $m = \log_2 u$ y $S(m) = T(2^m)$, la recurrencia es $S(m) \le S(m/2) + c$. Cada vez el exponente se parte por la mitad: después de $j$ pasos queda un universo de $2^{m/2^j}$ valores y el caso base ($u = 2$) llega cuando $m/2^j = 1$, es decir $j = \log_2 m$. Entonces $S(m) \le c\log_2 m + O(1)$ y

$$
T(u) = O(\log\log u).
$$

**El precio es el espacio.** Con arreglos para los $\sqrt u$ grupos, la estructura ocupa $\Theta(u)$ palabras: $2^{32}$ posiciones para 75.000 títulos. Guardando solo los grupos que existen en una tabla hash ([capítulo 3](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html)) el espacio baja a $O(n \log\log u)$, a costa de un tiempo esperado. Para llegar a $O(n)$ esperado, los *y-fast tries* de Willard (1983) agrupan las llaves en cubos de tamaño cercano a $\log u$ y guardan en la estructura solo un representante por cubo. Casi no se usan tal cual: las constantes son grandes y un árbol B gana para $n$ moderado. Su valor es la idea de **partir un problema de tamaño $u$ en subproblemas de tamaño $\sqrt u$**, que reaparece en la última sección.

## Estructuras persistentes: copiar el camino y compartir el resto

> **Imagínalo así.** El historial de un documento compartido. Cada vez que alguien guarda un cambio no se copia el libro entero: se escribe solo la página nueva y las demás se señalan. Con una sola cadena de «página 1 del 12 de enero, página 2 del 3 de marzo…» se reconstruye cualquier fecha del pasado. Git hace exactamente eso con las carpetas.

Una estructura de datos **efímera** (*ephemeral*) olvida su pasado: después de una actualización, la versión anterior se perdió. Una estructura **persistente** (*persistent data structure*) conserva todas sus versiones. Hay grados: en la **persistencia parcial** se consulta cualquier versión pero se actualiza solo la última; en la **persistencia total** (*full persistence*) se puede actualizar cualquier versión y las versiones forman un árbol; en la **confluente** (*confluent persistence*) hay además una operación que combina versiones. En Biblioteca Ejemplo sirve para que un lector con una consulta abierta siga viendo el catálogo tal como estaba cuando empezó, mientras entran los libros nuevos.

La técnica más simple es la **copia del camino** (*path copying*), la de los lenguajes funcionales. Un árbol de búsqueda se actualiza sin tocar ningún nodo existente: se **copian** los nodos del camino desde la raíz hasta el punto del cambio y se **comparten** todos los demás. La raíz nueva es la nueva versión, y la raíz vieja sigue apuntando a un árbol intacto.

*Diagrama: **Insertar el 5 en la versión 7.** Se copian la raíz 8, el 4 y el 6 (los nodos naranja con un apóstrofo) y se crea el 5: cuatro nodos nuevos. Los nodos 2, 12, 10 y 14 (azul) los comparten las dos versiones. El camino viejo (a la derecha) queda intacto, con la raíz de la versión 7.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#04-diagrama-5))

El costo de cada actualización es el largo del camino, $O(h)$ en tiempo **y en espacio**; en un árbol balanceado, $O(\log n)$. Con $m$ actualizaciones sobre un árbol que empezó con $n$ nodos se guardan $O(n + m\log n)$ nodos, y no $O(mn)$ como si se copiara el árbol cada vez. Acceder a la versión $v$ es $O(1)$ para encontrar su raíz y luego una búsqueda normal.

Para estructuras que no son árboles hay métodos generales. Con **nodos gordos** (*fat nodes*) cada campo guarda su historia como pares (versión, valor). Driscoll, Sarnak, Sleator y Tarjan (1986; versión de revista, 1989) dieron la **copia de nodos** (*node copying*): cada nodo guarda unas pocas casillas de modificación con la versión de cada cambio de puntero, y al llenarse se copia el nodo. Con un argumento de potencial (el [capítulo 1](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html)) demostraron que toda estructura de punteros con grado de entrada acotado se vuelve persistente con $O(1)$ de tiempo y espacio amortizados por actualización; la demostración completa está en el artículo. Aquí basta con la copia del camino.

> **Laboratorio interactivo: Persistencia: modifica un árbol y navega entre sus versiones, con los nodos compartidos marcados**
>
> El laboratorio empieza con las siete versiones que salen de insertar 8, 4, 12, 2, 6, 10 y 14. Escribe una llave y pulsa «Insertar» o «Borrar»: se crea una versión nueva a partir de la que estás mirando. Mueve el deslizador para recorrer las versiones. En el árbol, los nodos naranja son los que creó esa versión y los azul son compartidos con versiones anteriores; la leyenda de abajo dice cuál versión creó cada uno. En el almacén están todos los nodos guardados. Prueba insertar el 5 (4 nodos nuevos, 21 en total contra 36 copiando todo), borrar el 8 (2 nodos nuevos) y abrir una rama: vuelve a la versión 3 y haz otra inserción.
>
> Cada operación copia solo el camino de la raíz al nodo que cambia y comparte todo lo demás; los nodos viejos nunca se modifican. Las operaciones parten de la versión que estás mirando, así que se pueden abrir ramas (persistencia total). El árbol de este laboratorio no se equilibra: con llaves en orden creciente el camino, y la copia, crece.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#04-lab-3

## El modelo de memoria externa: árboles B y algoritmos ajenos a la caché (la caché por dentro está en Arquitectura del computador)

> **Imagínalo así.** Una bodega y un mostrador. Ir a la bodega cuesta un viaje, así que no se trae una sola caja de cada cosa: se trae el carro entero, con lo que probablemente se necesite junto. Contar cuántas veces se lleva algo a la bodega importa más que contar cuántas veces se mira algo en el mostrador.

El modelo de costo de los capítulos anteriores, contar operaciones, deja de ser fiel cuando los datos no caben en la memoria rápida. La jerarquía de memoria ([Jerarquía de memoria](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html) y [La caché](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html), en Arquitectura del computador) transfiere datos de a **bloques**, y una lectura de disco cuesta como cientos de miles de accesos a memoria. El **modelo de memoria externa** o de entrada/salida (E/S, *external memory model*, Aggarwal y Vitter, 1988) cuenta solo esas transferencias: una memoria rápida de $M$ palabras, un disco enorme, bloques de $B$ palabras, y cada lectura o escritura de un bloque cuesta 1.

*Diagrama: **Memoria externa.** Izquierda: el modelo, con costos de recorrer, ordenar y buscar. Centro: un árbol B con $B \approx 100$ para 75.000 títulos tiene tres niveles. Derecha: dos maneras de guardar 15 nodos en bloques de 3; la disposición de van Emde Boas hace que la búsqueda de la raíz a la hoja 14 toque 2 bloques y no 3.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#04-diagrama-6))

Tres costos fundamentales, con $N$ elementos: **recorrer** todo, $N/B$ transferencias; **ordenar**, $\frac{N}{B}\log_{M/B}\frac{N}{B}$ (se prueba con una mezcla de $M/B$ vías); y **buscar** una llave en un conjunto ordenado, $\log_B N$. Esta última se alcanza con el **árbol B** (*B-tree*, Bayer y McCreight, 1972): cada nodo ocupa un bloque, guarda entre $B/2$ y $B$ llaves y tiene un hijo por intervalo, así que el árbol tiene altura $O(\log_B N)$. Es la estructura de casi todos los índices de bases de datos (los B+ están en [Almacenamiento e índices](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html)). Con los 75.000 títulos y $B = 100$ llaves por nodo, $\lceil\log_{100} 75.000\rceil = 3$ lecturas, contra $\lceil\log_2 75.000\rceil = 17$ de un árbol binario, y la raíz y el nivel siguiente suelen vivir en memoria.

### Algoritmos ajenos a la caché

El árbol B tiene un defecto: hay que conocer $B$ para elegir el tamaño de un nodo, y en una máquina real hay varios $B$ a la vez (líneas de caché de 64 bytes, páginas de 4 KiB, bloques de disco). Frigo, Leiserson, Prokop y Ramachandran (1999) propusieron los **algoritmos ajenos a la caché** (*cache-oblivious algorithms*): el algoritmo **no conoce** $M$ ni $B$ y se analiza con una caché ideal (de reemplazo óptimo y plena asociatividad). Si en ese modelo hace pocas transferencias, las hace en **todos** los niveles de la jerarquía a la vez. El ejemplo de las estructuras es la **disposición de van Emde Boas** de un árbol binario.

La idea es la misma de la sección anterior, aplicada a la **altura**. Se parte el árbol por la mitad de su altura: queda un árbol de arriba y $\sqrt N$ árboles de abajo, cada uno de altura mitad. Se guarda en memoria el de arriba, seguido de cada uno de los de abajo, todos contiguos, y se repite el corte dentro de cada trozo. Para 15 nodos, el árbol de arriba son los nodos 1, 2 y 3 (numerados por niveles) y cada uno de los cuatro de abajo es una raíz con sus dos hijos: la memoria queda `1 2 3 | 4 8 9 | 5 10 11 | 6 12 13 | 7 14 15`.

**Teorema 4.3** (búsqueda en la disposición de van Emde Boas). En un árbol binario completo con $N$ nodos guardado en disposición de van Emde Boas, una búsqueda de la raíz a una hoja toca $O(\log_B N)$ bloques, para **cualquier** tamaño de bloque $B$.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html#c4-veb-layout).** Corta la recursión en el primer nivel en que los trozos tienen a lo sumo $B$ nodos. Cada uno de esos trozos es un árbol completo contiguo en memoria, así que ocupa a lo sumo dos bloques (si cruza el borde entre dos). Su altura $h'$ cumple $2^{h'} - 1 \le B$; el trozo del nivel anterior tenía más de $B$ nodos y su altura era a lo sumo $2h'+1$, así que $2^{2h'+1} > B$, luego $h' \ge \tfrac12\log_2 B - \tfrac12$. El camino de la raíz a la hoja mide $\log_2 N$ aristas y pasa por trozos de $h'$ niveles cada uno, es decir, por a lo sumo $\log_2 N / h' = O(\log_2 N / \log_2 B) = O(\log_B N)$ trozos, y cada uno toca a lo sumo 2 bloques. $\blacksquare$

∎

En la figura, con bloques de 3 nodos, la búsqueda 1, 3, 7, 14 toca 2 bloques con esta disposición y 3 con la de por niveles.

> **En la práctica.** **Listas de saltos**: los conjuntos ordenados de Redis, la `ConcurrentSkipListMap` de Java y la memoria de escritura de LevelDB. **Árboles B y B+**: los índices de PostgreSQL, MySQL y SQLite. **Persistencia**: Git (cada objeto es inmutable y se comparte entre versiones), los sistemas de archivos de copia al escribir (ZFS, *Zettabyte File System*; Btrfs; y APFS, *Apple File System*) y las estructuras de Clojure, Scala y Haskell.

## La idea clave

Una estructura no se diseña para una operación aislada sino para la **secuencia** que va a recibir: el montículo de Fibonacci pospone el orden hasta que alguien pregunta; el árbol biselado ajusta su forma a lo que se pide, y su potencial $\sum \log s(x)$ demuestra por qué sale barato; la lista de saltos usa monedas en lugar de rotaciones; van Emde Boas reduce $u$ a $\sqrt u$ en cada paso; la copia del camino comparte lo que no cambia; y la disposición de van Emde Boas pone juntos los datos que se leen juntos. **Una estructura se diseña para la secuencia de operaciones que va a recibir, no para una operación aislada.** El siguiente capítulo ordena **todos los sufijos** de un texto una sola vez, y esa estructura responde cualquier búsqueda posterior.

## Pruébate

### Pruébate

- **En un montículo de Fibonacci, ¿por qué `disminuir-llave` cuesta $O(1)$ amortizado aunque un corte en cascada recorra muchos nodos?**
  Respuesta: Cada nodo cortado en cascada estaba marcado, y esa marca ya había pagado una unidad extra de potencial (el 2 de $\Phi = t + 2m$), que cubre el costo del corte.
- **Si el grado de un nodo es $k$, ¿cuántos nodos tiene su subárbol como mínimo?**
  Respuesta: $F_{k+2}$, con $F_j$ el número de Fibonacci: el hijo $i$-ésimo tiene grado al menos $i-2$, lo que da la recurrencia de Fibonacci.
- **En un árbol biselado accedes a la llave 1 de una cadena de 15 nodos. El potencial pasa de 40,25 a 23,21 y hubo 14 rotaciones. ¿Cuál es el costo amortizado y por qué es negativo?**
  Respuesta: $14 + (23{,}21 - 40{,}25) = -3{,}04$. El acceso gastó potencial guardado por la mala forma del árbol y lo dejó más balanceado.
- **Un árbol persistente de 1.000 nodos y altura 10 sufre 100 inserciones. ¿Cuántos nodos se guardan como máximo y cuántos copiando todo?**
  Respuesta: A lo sumo $1.000 + 100 \cdot 11 = 2.100$; copiando todo, unos 105.000.
- **¿Cuántos bloques toca una búsqueda en un árbol B con $10^6$ llaves y 100 por nodo?**
  Respuesta: $\lceil\log_{100} 10^6\rceil = 3$, contra unos 14 de un árbol binario guardado por niveles con bloques de 100 nodos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Los **montículos de emparejamiento** no tienen una cota de $O(1)$ amortizado para `disminuir-llave`, pero en la práctica son tan rápidos como los de Fibonacci o más. ¿Qué se sabe hoy de su costo exacto?
   Pista: busca «pairing heap decrease-key lower bound» y «Pettie».
2. Los **montículos de Brodal** dan $O(1)$ en el **peor caso** para `disminuir-llave`. ¿Qué sacrifican para lograrlo?
   Pista: busca «Brodal queue worst-case Fibonacci heap».
3. ¿Qué es un árbol **LSM** (*log-structured merge-tree*) y por qué usa una lista de saltos en memoria y archivos ordenados en disco?
   Pista: busca «log-structured merge-tree O'Neil» y «LevelDB memtable».
4. En el modelo ajeno a la caché se supone una **caché alta**, $M = \Omega(B^2)$. ¿Por qué hace falta para ordenar y no para buscar?
   Pista: busca «tall cache assumption funnelsort».

## Para saber más

### Para saber más

- [Sleator y Tarjan, «Self-adjusting binary search trees» (1985)](https://www.cs.cmu.edu/~sleator/papers/self-adjusting.pdf) · el artículo original, con el lema del acceso y la optimalidad estática, en inglés
- [Pugh, «Skip lists: a probabilistic alternative to balanced trees» (1990)](https://15721.courses.cs.cmu.edu/spring2018/papers/08-oltpindexes1/pugh-skiplists-cacm1990.pdf) · el artículo de Communications of the ACM (revista de la Association for Computing Machinery), en inglés
- [Okasaki, Purely Functional Data Structures (tesis, 1996)](https://www.cs.cmu.edu/~rwh/students/okasaki.pdf) · estructuras persistentes y análisis amortizado con laziness, en inglés
- [MIT 6.851: Advanced Data Structures](https://courses.csail.mit.edu/6.851/spring21/) · notas y videos de Erik Demaine: persistencia, van Emde Boas, memoria externa, en inglés
- [Montículo de Fibonacci (Wikipedia)](https://en.wikipedia.org/wiki/Fibonacci_heap) · operaciones, análisis y variantes, en inglés
- [Árbol de van Emde Boas (Wikipedia)](https://en.wikipedia.org/wiki/Van_Emde_Boas_tree) · la estructura con su implementación, en inglés
- [Algoritmos ajenos a la caché (Wikipedia)](https://en.wikipedia.org/wiki/Cache-oblivious_algorithm) · el modelo y sus ejemplos, en inglés
- [Conjuntos ordenados en Redis](https://redis.io/docs/latest/develop/data-types/sorted-sets/) · una lista de saltos en producción
- [LevelDB: skiplist.h](https://github.com/google/leveldb/blob/main/db/skiplist.h) · una lista de saltos concurrente de unas pocas docenas de líneas, en C++
