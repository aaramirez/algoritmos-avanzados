---
titulo: "Complejidad parametrizada y algoritmos exactos"
curso: "Algoritmos avanzados"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Complejidad parametrizada y algoritmos exactos

*Colocar servidores de la biblioteca en los barrios de Ciudad Ejemplo, de modo que cada avenida tenga uno en alguno de sus dos extremos, es **NP-difícil** (*NP-hard*: al menos tan difícil como cualquier problema de la clase **NP**, *nondeterministic polynomial time*, tiempo polinomial no determinista): nadie sabe resolverlo rápido en general. Pero la pregunta real nunca es «con cualquier cantidad de servidores», sino «con a lo más k», y k es pequeño. Este capítulo mide la dificultad con ese parámetro: un árbol de búsqueda que cuesta 2^k·n, la reducción a un núcleo de k² aristas, la programación dinámica sobre el ancho de árbol, la codificación por colores y la jerarquía que explica por qué otros problemas, como el clique, no tienen esa suerte.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html.

El material de Computación está en proceso de curado: puede tener errores.

## Más allá de P y NP: medir la dificultad con un parámetro

La [cobertura de vértices](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html) (*vertex cover*) pide, en un grafo, un conjunto de vértices que toque todas las aristas. En Ciudad Ejemplo, los vértices son los ocho barrios y las aristas, las 14 avenidas: un barrio «cubre» las avenidas que salen de él, y se quiere que cada avenida quede cubierta con **a lo más $k$ servidores locales de la biblioteca**. Es uno de los 21 problemas **NP-completos** de Karp (*NP-complete*: están en NP y son tan difíciles como cualquiera de ellos; la [NP-completitud](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html) está en Teoría de la computación), y el [capítulo 8](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html) lo atacó con una 2-aproximación, mientras que el [capítulo 7](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html) lo relajó a un programa lineal. Aquí se lo ataca por otro lado: **exacto**, aprovechando que $k$ es pequeño. (La clase **P**, *polynomial time*, reúne los problemas que se resuelven en tiempo polinomial en el tamaño de la entrada.)

> **Imagínalo así.** Una máquina enorme con miles de piezas se avería, pero el mecánico sabe que fallan a lo sumo cinco. Revisar «todas las combinaciones de cinco piezas» es imposible; pero seguir una regla sencilla («esta señal de alarma implica que falla la pieza A o la B») reduce el trabajo a una cantidad que depende de cuántas piezas pueden fallar, no de cuántas tiene la máquina. La dificultad no está en el tamaño, sino en cuántas fallas hay que explicar.

La teoría clásica solo distingue «tarda un polinomio en $n$» de «probablemente no». El análisis fino se hace con un **parámetro** $k$ (*parameter*): un número que acompaña a la instancia y cuantifica lo que la hace difícil (el tamaño de la cobertura que se busca, la longitud del camino, qué tan enredado está el grafo). Una instancia es un par $(x, k)$.

- **Probar todos los subconjuntos** de $k$ vértices cuesta del orden de $n^k$: es un polinomio para cada $k$ fijo, pero el exponente crece con $k$. Eso es la clase **XP** (*slice-wise polynomial*, tiempo $n^{f(k)}$).
- Un problema es **FPT** (*fixed-parameter tractable*, tratable con parámetro fijo) si se resuelve en tiempo $f(k) \cdot n^{c}$, con $f$ cualquier función (puede ser exponencial) y $c$ una **constante que no depende de $k$**. Toda la explosión está en $f(k)$; el factor que depende de $n$ sigue siendo un polinomio fijo.

*Diagrama: **Dos maneras de escalar.** Con $n$ = 1.000 vértices, probar todos los subconjuntos cuesta $n^k$ (naranja): pasa de mil millones de operaciones desde $k$ = 3. El árbol de búsqueda acotado cuesta $2^k \cdot n$ (azul): llega a mil millones recién con $k$ cerca de 20. Con $k$ = 5, 10^15 operaciones contra 32.000. La escala del eje vertical es logarítmica.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#11-diagrama-1))

La diferencia se ve con números: con $n$ = 1.000 y $k$ = 5, $n^k = 10^{15}$ (días de cálculo) y $2^k n = 32.000$ (un instante). Los dos son «polinomiales para $k$ fijo»; solo el segundo es FPT. Y es la diferencia entre dos problemas parecidos: la **cobertura de vértices** es FPT, el **clique** (¿hay $k$ vértices todos conectados entre sí?) probablemente no, aunque los dos sean NP-completos.

## Tratable con parámetro fijo (FPT) y árboles de búsqueda acotados (*bounded search trees*): cobertura de vértices en O(2ᵏ n)

La idea es una observación de una línea. Toma **cualquier avenida** $(u, v)$ que siga sin cubrir. Una cobertura tiene que incluir a $u$ o a $v$ (si no, esa avenida quedaría libre). Así que se **ramifica** (se arma un **árbol de búsqueda acotado**, *bounded search tree*) en dos casos, y en cada uno se consume un servidor del presupuesto $k$.

```
cobertura(G, k):
  si G no tiene aristas: devuelve «sí» (el conjunto vacío cubre)
  si k = 0: devuelve «no»
  toma una arista (u, v)
  devuelve cobertura(G − u, k − 1)  o  cobertura(G − v, k − 1)
```

(`G − u` es el grafo sin $u$ ni sus aristas, porque al poner un servidor en $u$ quedan cubiertas todas las avenidas que salen de $u$.)

**Teorema 11.1** (la cobertura de vértices es FPT). El algoritmo decide si un grafo con $n$ vértices y $m$ aristas tiene una cobertura de a lo más $k$ vértices en tiempo $O(2^k (n + m))$.

**Demostración · [Teorema 11.1](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#vc-fpt).** *Corrección.* Si el grafo no tiene aristas, el conjunto vacío es una cobertura. Si tiene una arista $(u, v)$, toda cobertura $S$ contiene a $u$ o a $v$. Si $u \in S$, entonces $S \setminus \{u\}$ cubre $G - u$ y tiene un vértice menos; recíprocamente, una cobertura $S'$ de $G - u$ da la cobertura $S' \cup \{u\}$ de $G$. Lo mismo con $v$. Por tanto $G$ tiene cobertura de tamaño $\le k$ si y solo si $G - u$ o $G - v$ tiene una de tamaño $\le k - 1$.

*Tiempo.* El árbol de llamadas es binario y cada nivel baja $k$ en 1, así que tiene profundidad a lo más $k$ y a lo más $2^{k+1} - 1$ nodos. Cada nodo hace trabajo $O(n + m)$ (buscar una arista y construir el grafo reducido). Total: $O(2^{k+1}(n+m)) = O(2^k (n + m))$. $\blacksquare$

∎

El tiempo es de la forma $f(k) \cdot n^c$ con $f(k) = 2^k$ y $c = 1$ (en grafos con $m = O(n)$): FPT. El número de nodos **no depende de $n$**.

*Diagrama: **El árbol de búsqueda en la ciudad, con $k$ = 5.** Cada nodo toma la primera avenida sin cubrir y ramifica en sus dos extremos; la letra de cada arista es el barrio que entra a la cobertura y el número dentro del nodo es el $k$ que queda. La búsqueda en profundidad visita 16 nodos y encuentra la cobertura {C, E, P, R, V}. Las ramas naranjas se quedaron con $k$ = 0 y avenidas sin cubrir.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#11-diagrama-2))

Los números de la ciudad: con $k$ = 5 el árbol visita **16 nodos** hasta la primera cobertura, {Centro, Los Cedros, Puerto, San Rafael, La Vega}, que cubre las 14 avenidas. Con $k$ = 4 el árbol completo tiene 31 nodos y ninguna rama llega a cubrir: **no hay** cobertura de 4 barrios, y el algoritmo lo demostró mirando 31 nodos. (Con $n$ = 8 la fuerza bruta mira $\binom{8}{5}$ = 56 subconjuntos: la ventaja no se nota.) Con un grafo de 60 vértices y una cobertura de 6 escondida, el árbol encuentra la respuesta en 7 nodos y para decir que con $k$ = 5 no hay solución recorre a lo más 63, mientras que probar todos los subconjuntos de 6 miraría $\binom{60}{6}$ = 50.063.860.

Se puede ramificar mejor. Si hay un vértice $v$ de grado al menos 3, hay dos casos: $v$ está en la cobertura (se gasta 1), o **no** está, y entonces **todos sus vecinos** lo están (se gastan al menos 3). La recurrencia $T(k) = T(k-1) + T(k-3)$ da $T(k) = O(1{,}4656^k)$ (cuando todos los vértices tienen grado a lo más 2, el grafo son caminos y ciclos y la cobertura se resuelve en tiempo polinomial), y con casos más finos, **Chen, Kanj y Xia (2010)** llegaron a $O(1{,}2738^k + kn)$. La forma del algoritmo es la misma; solo mejora la base.

> **Laboratorio interactivo: Cobertura de vértices con parámetro k: el árbol de búsqueda que se ramifica y se poda, y su tamaño frente a 2^k**
>
> Elige $k$ de 1 a 8 y mira el árbol de la ciudad: con $k$ = 5 son 16 nodos hasta la cobertura {C, E, P, R, V}; con $k$ = 4 son los 31 del árbol completo y no hay solución (la cobertura mínima de la ciudad tiene 5). «Paso» recorre el árbol en profundidad; el mapa muestra los barrios elegidos y la avenida que se está considerando. Quita «parar en la primera cobertura» para ver el árbol completo, y activa la poda («quedan más de $k$·grado máximo avenidas, no se puede cubrir»): con $k$ = 4 baja de 31 a 11 nodos. La tabla compara los nodos con $2^{k+1} - 1$ y con $\binom{8}{k}$.
>
> Azul: nodo que ramifica. Verde: la cobertura (ninguna avenida sin cubrir). Naranja: fracaso (se acabó k y quedan avenidas) o poda. La primera avenida sin cubrir se toma en el orden de la tabla de avenidas del curso (C–P, C–M, C–V, …); la rama izquierda elige su primer extremo. El árbol completo con parámetro *k* tiene a lo más 2^*k*+1 − 1 nodos, no importa el tamaño de la ciudad; probar todos los subconjuntos de tamaño *k* mira C(8, *k*).
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#11-lab-1

## Kernelización: reducir la instancia a un núcleo

Otra manera de aprovechar $k$ pequeño: antes de buscar, **encoger** la instancia. Una **kernelización** (*kernelization*) es un algoritmo de tiempo polinomial que convierte $(x, k)$ en una instancia equivalente $(x', k')$ con $|x'|$ y $k'$ acotados **solo por una función de $k$**: el **núcleo** (*kernel*). Se resuelve el núcleo (por fuerza bruta o con el árbol) y se tiene la respuesta de la instancia original. Es el preprocesamiento con garantía.

**Las reglas de Buss** (**Buss y Goldsmith, 1993**) para la cobertura de vértices:

1. **Si un vértice tiene grado mayor que $k$**, tiene que estar en la cobertura: si no estuviera, harían falta todos sus más de $k$ vecinos. Se agrega a la cobertura, se lo borra con sus aristas y $k$ baja en 1.
2. **Se borran los vértices aislados.** No ayudan a cubrir nada.
3. Con $k'$ el parámetro que queda, si el grafo tiene **más de $k'^2$ aristas**, la respuesta es **no**.

**Teorema 11.2** (el núcleo de Buss). Aplicadas las reglas hasta que ninguna se pueda aplicar, o la instancia es un «no» seguro, o queda un grafo con $k' \le k$ y a lo más $k'^2$ aristas y $k'^2 + k'$ vértices. El proceso toma tiempo polinomial.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#buss).** *La regla 1 es segura.* Si $\deg(v) > k$, toda cobertura de tamaño $\le k$ contiene a $v$: si no, tendría que contener a los más de $k$ vecinos de $v$ para cubrir sus aristas, y ya excedería el presupuesto. Entonces $(G, k)$ es «sí» si y solo si $(G - v,\, k - 1)$ lo es. La regla 2 es evidentemente segura.

*La cuenta.* Al terminar, todos los vértices tienen grado $\le k'$. Una cobertura de tamaño $\le k'$ cubre a lo más $k' \cdot k' = k'^2$ aristas (cada vértice, a lo más $k'$). Si el grafo tuviera más de $k'^2$ aristas, no podría ser «sí»: la regla 3 responde correctamente. Si no, quedan $\le k'^2$ aristas; los vértices que quedan no son aislados, y en un «sí» cada uno está en la cobertura (a lo más $k'$) o es vecino de uno de ellos (a lo más $k' \cdot k'$), así que son a lo más $k'^2 + k'$. Cada aplicación de una regla es polinomial y hay a lo más $k$ aplicaciones de la regla 1. $\blacksquare$

∎

*Diagrama: **Buss con $k$ = 4.** El vértice H tiene grado 6, más que $k$: tiene que ir a la cobertura (si no, harían falta sus seis vecinos). Se lo borra con sus hojas, $k$ baja a 3 y se descarta el vértice aislado W. Queda el camino X–Y–Z con 2 aristas, muy por debajo de $k'^2$ = 9: el núcleo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#11-diagrama-3))

En la ciudad, el grado máximo es 4, así que para $k$ = 4 y $k$ = 5 las reglas no cambian nada (14 aristas $\le$ 16 y 25). Pero con **$k$ = 3** la ciudad se rechaza **sin ramificar nada**: Centro, Mirador, La Vega y San Rafael tienen grado 4 > 3, así que los cuatro tendrían que entrar y ya se pasó del presupuesto. Pregunta natural: ¿todo problema FPT tiene un núcleo? **Sí**, y recíprocamente:

**Teorema 11.3** (FPT equivale a tener un núcleo). Un problema decidible es FPT si y solo si admite una kernelización (con un núcleo de tamaño $g(k)$ para alguna función $g$).

*Por qué.* Si hay un núcleo de tamaño $g(k)$, se aplica la kernelización y se resuelve el núcleo por fuerza bruta en tiempo $h(g(k))$: es FPT. Al revés, sea $A$ un algoritmo de tiempo $f(k) \cdot n^c$. Dada $(x, k)$ con $|x| = n$: si $n \ge f(k)$, correr $A$ cuesta $f(k) n^c \le n^{c+1}$ (polinomial), y se devuelve una instancia trivial de «sí» o «no» según su respuesta; si $n \lt f(k)$, la instancia misma ya es un núcleo de tamaño $f(k)$. $\blacksquare$

El teorema dice que el núcleo existe, no que sea **pequeño**: la gracia de Buss es que es polinomial en $k$ (un núcleo polinomial). Con la relajación lineal del [capítulo 7](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html) se obtiene uno todavía más pequeño: el teorema de Nemhauser y Trotter (1975) deja a lo más $2k$ vértices. Y no todo problema FPT tiene un núcleo polinomial: **Bodlaender, Downey, Fellows y Hermelin (2009)** demostraron que algunos no lo tienen salvo que se derrumbe la **jerarquía polinomial** (*polynomial hierarchy*: una escalera de clases por encima de NP que se cree infinita).

## Ancho de árbol y programación dinámica sobre la descomposición

Otro parámetro, muy distinto: **qué tan lejos está el grafo de ser un árbol**. En un árbol, casi todo es fácil por programación dinámica: se resuelve en las hojas y se sube. El **ancho de árbol** (*treewidth*, **Robertson y Seymour**) mide esa «distancia». Una **descomposición en árbol** (*tree decomposition*) de un grafo $G$ es un árbol cuyos nodos son **bolsas** (*bags*) de vértices tales que:

1. cada vértice de $G$ está en alguna bolsa;
2. cada arista de $G$ tiene sus dos extremos juntos en alguna bolsa;
3. las bolsas que contienen un mismo vértice forman un **subárbol conexo** del árbol.

El **ancho** de la descomposición es el tamaño de la mayor bolsa menos 1, y el ancho de árbol del grafo es el menor ancho entre todas sus descomposiciones. Un árbol tiene ancho 1, un ciclo, 2, una cuadrícula de $k \times k$, $k$, y el grafo completo de $n$ vértices, $n - 1$.

Una descomposición sale de un **orden de eliminación** (*elimination ordering*): se quitan los vértices uno a uno, y al quitar $v$ se **unen entre sí todos sus vecinos de ese momento** (para no perder los caminos que pasaban por $v$); la bolsa de $v$ es $v$ más esos vecinos. El mejor orden da el ancho de árbol. Para la ciudad el mejor orden da **ancho 4**: de los 40.320 órdenes posibles, ninguno baja de 4, 32.880 llegan a 4 y 7.440 dan 5.

*Diagrama: **Una descomposición en árbol de la ciudad.** Eliminando los barrios de menor grado primero (P, D, C, M, V, R, E, B) salen las bolsas de la figura: forman una cadena que termina en B, con P y D colgando de C. Las dos bolsas de cinco barrios (naranja) dan el ancho 4. Cada avenida está entera en alguna bolsa, y un barrio aparece solo en bolsas contiguas.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#11-diagrama-4))

¿Para qué sirve? Porque muchos problemas de grafos (cobertura de vértices, conjunto independiente y otros) se resuelven por **programación dinámica sobre la descomposición** en tiempo $2^{O(w)} \cdot n$, donde $w$ es el ancho. No todos: el conjunto dominante necesita tablas de $3^w$ filas por bolsa, el coloreo $w^{O(w)}$, y algunos, como la coloración por listas, son W[1]-difíciles con el ancho de parámetro. Para la cobertura de vértices, cada bolsa lleva una **tabla** con una fila por cada manera de decidir qué vértices de la bolsa están dentro o fuera de la cobertura ($2^{|\text{bolsa}|}$ filas), con el mejor costo que se logra en lo ya eliminado; la tabla de una bolsa se calcula a partir de las de sus hijos. Un ejemplo de ancho 1: en el camino $v_1 - v_2 - v_3 - v_4$, la tabla de $v_i$ tiene dos filas, «dentro» y «fuera», con $d(i)$ = mejor costo con $v_i$ dentro y $f(i)$ con $v_i$ fuera:

$$
d(i) = 1 + \min(d(i-1),\, f(i-1)), \qquad f(i) = d(i-1) \quad(\text{el vecino tiene que estar dentro}).
$$

Con $d(1) = 1$, $f(1) = 0$ salen $(1,1)$, $(2,1)$, $(2,2)$ y el mínimo del último, 2, que es la cobertura $\{v_2, v_3\}$. En la ciudad con ancho 4, las bolsas tienen a lo más $2^5 = 32$ combinaciones, y el mínimo final es 5. La lección es que el costo lo manda el **ancho**, no el número de vértices: un camino de mil millones de vértices sigue costando tablas de 2 filas.

Encontrar el ancho de árbol es NP-difícil en general (**Arnborg, Corneil y Proskurowski, 1987**), pero es FPT en $w$: **Bodlaender (1996)** lo calcula en tiempo $2^{O(w^3)} n$, y las heurísticas como la del grado mínimo funcionan bien en la práctica. Hay un resultado más general todavía: el **teorema de Courcelle (1990)** dice que toda propiedad de grafos expresable en **lógica monádica de segundo orden** (*monadic second-order logic*, MSO) se decide en tiempo lineal si el ancho está acotado. Muchas redes reales (de carreteras, de circuitos) tienen un ancho de árbol pequeño frente a su tamaño, y por eso estos algoritmos corren sobre ellas.

> **Laboratorio interactivo: Una descomposición en árbol de un grafo: elige el orden de eliminación y mira el ancho y la tabla de programación dinámica**
>
> Pulsa los barrios en el orden que quieras eliminarlos, o usa «Orden de menor grado» (ancho 4). Cada barrio eliminado deja una bolsa con sus vecinos de ese momento, y esos vecinos quedan unidos entre sí por líneas naranjas punteadas. A la derecha, las bolsas con su número de combinaciones (2 elevado al tamaño de la bolsa) y la tabla que sale de la última bolsa: para cada combinación de vecinos dentro o fuera de la cobertura, el mejor costo. Con los ocho barrios eliminados, la suma de las constantes da la cobertura mínima, 5, por cualquier orden. Prueba el orden «C P M V D R E B»: sigue en 4. Un orden al azar a veces da 5.
>
> Al eliminar un barrio *v* se forma una **bolsa**: *v* y sus vecinos actuales. El **ancho** del orden es el tamaño de la mayor bolsa menos 1. La tabla es la de programación dinámica para la cobertura de vértices mínima: para cada combinación de los vecinos dentro (1) o fuera (0) de la cobertura, guarda lo mejor que se logra con *v* y lo ya eliminado (∞ si alguna avenida queda sin cubrir). Cada bolsa tiene 2^tamaño combinaciones (cada barrio dentro o fuera); al decidir *v* se queda con la mejor y la tabla que pasa a la bolsa siguiente tiene 2^tamaño − 1 filas, la que se muestra. Así que el costo total lo manda el ancho, no el número de barrios.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#11-lab-2

## Codificación por colores (Alon, Yuster y Zwick, 1995)

¿Hay en el grafo un **camino simple de $k$ vértices** (sin repetir ninguno)? Con $k = n$ es el **camino hamiltoniano** (*Hamiltonian path*: pasa por todos los vértices una sola vez), NP-completo; con $k$ pequeño es FPT, por una técnica que combina azar y programación dinámica: la **codificación por colores** (*color-coding*) de **Alon, Yuster y Zwick (1995)**.

La dificultad de buscar un camino simple es evitar repetir vértices. Truco: **colorea cada vértice al azar con uno de $k$ colores**. Un camino es **colorido** (*colorful*) si sus $k$ vértices tienen $k$ colores distintos. Un camino colorido es automáticamente simple (si repitiera un vértice, repetiría su color), y encontrar uno ya no necesita recordar qué vértices se visitaron, solo qué **colores** se usaron: es una programación dinámica sobre subconjuntos de colores. Sea $A[S][v]$ = «¿hay un camino colorido que termina en $v$ y usa exactamente los colores de $S$?». Se llena con $A[\{c(v)\}][v] = \text{verdadero}$ y

$$
A[S][v] = \bigvee_{(u, v) \in E} A[S \setminus \{c(v)\}][u] \quad \text{si } c(v) \in S,
$$

en tiempo $O(2^k m)$: hay un camino colorido de $k$ vértices si algún $A[\text{todos}][v]$ es verdadero.

*Diagrama: **Codificación por colores con $k$ = 4.** A cada barrio se le asigna al azar un color del 1 al 4. El camino Centro–Mirador–La Vega–El Prado usa los colores 1, 2, 3 y 4: es colorido, así que es un camino simple de 4 barrios, y el algoritmo lo encuentra con la tabla sobre subconjuntos de colores.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#11-diagrama-5))

Falta que el camino que se busca salga colorido.

**Teorema 11.4** (probabilidad de un camino colorido). Si hay un camino simple de $k$ vértices, una coloración uniforme al azar con $k$ colores lo vuelve colorido con probabilidad $k!/k^k \ge e^{-k}$.

**Demostración · [Teorema 11.4](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#colores).** Los $k$ vértices del camino reciben colores independientes y uniformes entre $k$ posibilidades: hay $k^k$ asignaciones igualmente probables, y $k!$ de ellas usan los $k$ colores distintos (una permutación). Entonces la probabilidad es $k!/k^k$. Para la cota, el desarrollo en serie de $e^k$ tiene todos sus términos positivos y uno de ellos es $k^k/k!$, de modo que $e^k = \sum_{j \ge 0} k^j/j! \ge k^k/k!$, es decir, $k!/k^k \ge e^{-k}$. $\blacksquare$

∎

Con $k$ = 4 la probabilidad es $24/256 \approx 0{,}094$ (y $e^{-4} \approx 0{,}018$ es la cota). Repitiendo con coloraciones nuevas $e^k \ln(1/\delta)$ veces, la probabilidad de no haber acertado nunca baja de $\delta$: tiempo total $O((2e)^k \cdot m \cdot \ln(1/\delta))$, es decir, $2^{O(k)}$ por polinomio: FPT, con error de un solo lado (si dice «sí», hay camino). Una **familia perfecta de funciones hash** (*perfect hash family*; Naor, Schulman y Srinivasan, 1995) reemplaza el azar por una lista fija de coloraciones y lo vuelve determinista.

## La jerarquía W y por qué el clique probablemente no es FPT

Para el **clique** de tamaño $k$, el **conjunto independiente** (*independent set*) de tamaño $k$ y el **conjunto dominante** (*dominating set*) de tamaño $k$, nadie encuentra algoritmos FPT. En vez de NP-completitud, la complejidad parametrizada ofrece otra regla: la **reducción parametrizada** (*parameterized reduction*), que lleva $(x, k)$ a $(x', k')$ en tiempo FPT, con $k'$ acotado por una función de $k$. Estas reducciones definen la **jerarquía W** (*W hierarchy*, de **Downey y Fellows**):

$$
\mathrm{FPT} \subseteq \mathrm{W[1]} \subseteq \mathrm{W[2]} \subseteq \cdots \subseteq \mathrm{XP}.
$$

El **clique** y el **conjunto independiente** son **W[1]-completos**; el **conjunto dominante**, **W[2]-completo**. Ser W[1]-difícil juega el papel de ser NP-difícil: **si algún problema W[1]-completo fuera FPT, lo serían todos los de W[1]**, que incluyen cientos de problemas que llevan décadas sin resolverse. Por eso se conjetura $\mathrm{FPT} \ne \mathrm{W[1]}$, el análogo de $\mathrm{P} \ne \mathrm{NP}$, y por eso «probablemente» no es FPT.

*Diagrama: **La jerarquía W.** FPT dentro de W[1], dentro de W[2], dentro de XP. En FPT: la cobertura de vértices, el camino de $k$ vértices y todo lo que se expresa en lógica monádica con el ancho de árbol de parámetro. En W[1]: clique y conjunto independiente. En W[2]: conjunto dominante.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html#11-diagrama-6))

Hay una sutileza que enseña mucho. Una cobertura de $k$ vértices es lo mismo que un conjunto independiente de $n - k$: son **complementarios**. Pero la cobertura es FPT en $k$, y el independiente de tamaño $s$ es W[1]-completo con parámetro $s$. Que un independiente sea el complemento de una cobertura de tamaño $k$ no lo vuelve FPT, porque su parámetro natural es $s = n - k$, que puede ser grande. **El parámetro es parte de la pregunta**: el mismo grafo, medido con otro parámetro, cae en otra clase.

## Algoritmos exponenciales exactos y la hipótesis del tiempo exponencial

Hay problemas sin parámetro útil, para los que solo queda ser **menos exponencial**. Probar todos los recorridos del viajero cuesta $n!$; **Held y Karp (1962)**, y **Bellman** por su lado, lo bajaron a $O(2^n n^2)$ con programación dinámica sobre subconjuntos (en los ocho barrios, de 5.040 recorridos que salen de Centro a 448 estados: un subconjunto visitado y el último barrio). Para **3-SAT** (*3-satisfiability*, caso del problema **SAT**, *satisfiability*: dada una fórmula lógica con cláusulas de tres literales, decidir si algún reparto de verdadero y falso las cumple todas), el algoritmo aleatorizado de **Schöning (1999)** llega a $O((4/3)^n)$. Son algoritmos **exactos**: devuelven el óptimo, pero tardan exponencialmente; la pregunta es **cuánto** se puede bajar la base.

¿Hasta dónde? La **hipótesis del tiempo exponencial** (*Exponential Time Hypothesis*, ETH), de **Impagliazzo y Paturi (2001)**, dice que **3-SAT no se resuelve en tiempo $2^{o(n)}$**: no hay algoritmo subexponencial. No está demostrada, pero está respaldada por décadas de intentos, y a través de reducciones que no inflan el tamaño del parámetro, permite demostrar **cotas inferiores finas**:

- La cobertura de vértices **no tiene un algoritmo de tiempo $2^{o(k)} n^{O(1)}$** si ETH es cierta: el árbol de $2^k$ nodos es, en el tipo de exponente, óptimo. (Se puede mejorar la base de 2 a 1,27, pero no volverlo subexponencial en $k$.)
- El clique **no se resuelve en $f(k) \cdot n^{o(k)}$** (**Chen, Huang, Kanj y Xia, 2006**): la fuerza bruta $n^k$ es casi lo mejor posible, lo que refuerza que el clique no sea FPT.

Las dos hipótesis, $\mathrm{FPT} \ne \mathrm{W[1]}$ y ETH, son los cimientos de lo que se sabe que **no** se puede mejorar, igual que las cotas inferiores del capítulo 9 y del 10 decían cuándo dejar de buscar un mejor algoritmo en línea o de flujo.

### Práctica (en la terminal): Corre el árbol de búsqueda acotado en la ciudad, el núcleo de Buss y el ancho de árbol, y compáralos con la fuerza bruta

Usa la carpeta `avanzados` y `biblioteca.py` del capítulo 1. El último bloque usa `networkx` (la instalaste en el capítulo 6; si no, `pip install networkx` dentro del entorno virtual, o ignora el mensaje que el programa imprime). Guarda este programa como `cobertura_fpt.py`.

```
"""cobertura_fpt.py: cobertura de vértices con parámetro k en la ciudad (capítulo 11).

Uso: python cobertura_fpt.py      (importa biblioteca.py; el último bloque usa networkx, de la práctica del capítulo 6)
"""
from itertools import combinations, permutations
from math import comb

from biblioteca import AVENIDAS, BARRIOS, azar

ARISTAS = [(a, b) for a, b, _ in AVENIDAS]  # las 14 avenidas, sin los largos

# --- 1. El árbol de búsqueda acotado: O(2^k · n) -----------------------------------------------------------

def buscar(aristas, k, cuenta):
    """Devuelve una cobertura de a lo más k vértices, o None. cuenta[0] cuenta los nodos del árbol."""
    cuenta[0] += 1
    if not aristas:
        return set()  # nada que cubrir: éxito
    if k == 0:
        return None  # quedan aristas y no quedan elecciones: fracaso
    u, v = aristas[0]  # una arista sin cubrir: u o v tienen que estar en la cobertura
    for x in (u, v):
        resto = [e for e in aristas if x not in e]  # al elegir x se cubren todas sus aristas
        sub = buscar(resto, k - 1, cuenta)
        if sub is not None:
            return sub | {x}
    return None

print("k  nodos visitados  2^(k+1)-1  C(8,k) subconjuntos  resultado")
for k in range(1, 7):
    cuenta = [0]
    sol = buscar(ARISTAS, k, cuenta)
    print(f"{k}  {cuenta[0]:15d}  {2 ** (k + 1) - 1:9d}  {comb(8, k):18d}  {sorted(sol) if sol else 'no hay'}")

# --- 2. El núcleo de Buss: reducir antes de ramificar ---------------------------------------------------------

def nucleo_buss(aristas, k):
    """Aplica la regla de Buss. Devuelve (aristas del núcleo, k', vértices forzados) o None si es un NO seguro."""
    forzados = set()
    while True:
        grado = {}
        for a, b in aristas:
            grado[a] = grado.get(a, 0) + 1
            grado[b] = grado.get(b, 0) + 1
        grandes = [v for v, g in grado.items() if g > k - len(forzados)]
        if not grandes:
            break
        forzados.add(grandes[0])  # grado > k': si no está en la cobertura, entran sus > k' vecinos
        aristas = [e for e in aristas if grandes[0] not in e]
    kp = k - len(forzados)
    if kp < 0 or len(aristas) > kp * kp:
        return None  # con grado <= k', k' vértices cubren a lo más k'^2 aristas
    return aristas, kp, forzados

for k in (3, 4, 5):
    r = nucleo_buss(ARISTAS, k)
    if r is None:
        print(f"Núcleo de Buss con k = {k}: NO, sin ramificar")
    else:
        print(f"Núcleo de Buss con k = {k}: {len(r[0])} aristas, k' = {r[1]}, forzados {sorted(r[2])} (tope k'^2 = {r[1] ** 2})")

# --- 3. Un grafo grande: 60 vértices y una cobertura plantada de 6 ---------------------------------------------
r = azar(42)
n, K = 60, 6
duros = list(range(K))
grande = [(a, b) for a, b in combinations(duros, 2) if r() < 0.5]
for v in range(K, n):  # cada vértice fuera de la cobertura se conecta a 1 a 3 vértices de ella
    for h in duros:
        if r() < 0.3:
            grande.append((h, v))
cuenta = [0]
sol = buscar(grande, K, cuenta)
print(f"\nGrafo de {n} vértices y {len(grande)} aristas, k = {K}: cobertura {sorted(sol)} con {cuenta[0]} nodos del árbol")
print(f"  fuerza bruta habría mirado hasta C({n},{K}) = {comb(n, K):,} subconjuntos; el árbol, a lo más 2^{K + 1}-1 = {2 ** (K + 1) - 1}")
cuenta = [0]
print(f"  con k = {K - 1} no hay cobertura: {buscar(grande, K - 1, cuenta)}, y para decirlo el árbol recorrió {cuenta[0]} nodos (tope {2 ** K - 1})")

# --- 4. El ancho de árbol de la ciudad -------------------------------------------------------------------------

def ancho_de_orden(orden):
    ady = {v: set() for v in BARRIOS}
    for a, b in ARISTAS:
        ady[a].add(b)
        ady[b].add(a)
    ancho = 0
    for v in orden:  # eliminar v: sus vecinos pasan a ser vecinos entre sí; la bolsa es v más sus vecinos
        vecinos = ady.pop(v)
        ancho = max(ancho, len(vecinos))
        for x in vecinos:
            ady[x].discard(v)
            ady[x] |= vecinos - {x}
    return ancho

mejor = min(ancho_de_orden(o) for o in permutations(BARRIOS))
print(f"\nAncho de árbol de la ciudad, probando los {len(list(permutations(BARRIOS))):,} órdenes de eliminación: {mejor}")
try:
    from networkx import Graph
    from networkx.algorithms.approximation import treewidth_min_degree
    ancho, _ = treewidth_min_degree(Graph(ARISTAS))
    print(f"networkx, heurística del grado mínimo: ancho {ancho}")
except ImportError:
    print("(instala networkx para ver la heurística del grado mínimo: pip install networkx)")
```

Y córrelo:

```
# Windows
cd $HOME\avanzados
.venv\Scripts\activate
py cobertura_fpt.py

# macOS y Linux
cd ~/avanzados
source .venv/bin/activate
python3 cobertura_fpt.py
```

**Qué observar:** en la ciudad, la tabla da **16 nodos** para $k$ = 5, con la cobertura `['C', 'E', 'P', 'R', 'V']`, y **31 nodos** (el árbol completo, $2^5 - 1$) para $k$ = 4 con «no hay»: la cobertura mínima tiene 5 barrios. Con $n$ = 8 la fuerza bruta (56 y 70 subconjuntos) es comparable. El núcleo de Buss rechaza $k$ = 3 sin ramificar y deja intacta la ciudad con $k$ = 4 y 5 (el grado máximo es 4). En el grafo de 60 vértices, la diferencia es la que cuenta: el árbol halla la cobertura de 6 en 7 nodos y para negar $k$ = 5 recorre 63, contra los **50.063.860** subconjuntos de la fuerza bruta. Al final, probar los 40.320 órdenes de eliminación da el ancho de árbol 4, y la heurística del grado mínimo de `networkx` también.

> **En la práctica.** Los algoritmos parametrizados no se quedan en la teoría. Los **resolutores de SAT** y las herramientas de **verificación de modelos** aprovechan que las instancias industriales tienen estructura (ancho de árbol pequeño, pocas variables que realmente importan). En **bioinformática**, la codificación por colores (Alon, Yuster y Zwick) se aplicó después a la detección de rutas de señalización en redes de interacción de proteínas (Scott, Ideker, Karp y Sharan, 2006, *Journal of Computational Biology*). La **evaluación de consultas** de las bases de datos tiene un parámetro estructural parecido, el ancho de la consulta: las consultas acíclicas (de ancho de hiperárbol 1, *hypertree width*) se evalúan con el algoritmo de Yannakakis (1981) en tiempo lineal en la entrada más la salida. El flujo es siempre el mismo: **preprocesar** con reglas tipo Buss para encoger la instancia, **ramificar** con poda inteligente y **medir** un parámetro estructural (ancho de árbol, número de variables dependientes) para saber si el problema es tratable antes de intentar. Hay una competencia anual abierta, **PACE** (*Parameterized Algorithms and Computational Experiments*), donde los equipos comparan programas de cobertura de vértices, ancho de árbol y problemas similares.

## La idea clave

La dificultad de un problema NP-difícil puede estar concentrada en un **parámetro**: si es pequeño, el problema es tratable. La cobertura de vértices ramifica en $2^k$ casos, se reduce a un núcleo de $k^2$ aristas y, con ancho de árbol $w$, se resuelve con tablas de $2^w$ filas; el camino de $k$ vértices se encuentra por colores; y el clique, W[1]-completo, probablemente nunca será FPT, mientras que ETH dice que ni siquiera la cobertura se puede resolver de forma subexponencial en $k$. **La dificultad de un problema puede estar concentrada en un parámetro: si ese parámetro es pequeño, el problema es tratable.** Con este capítulo termina el curso: del costo de una secuencia (capítulo 1) a la dificultad de un parámetro (capítulo 11), siempre con una garantía que se puede comprobar.

## Pruébate

### Pruébate

- **La búsqueda acotada de cobertura con $k$ = 20 en un grafo de $n$ = 1.000.000 vértices, ¿cuántos nodos tiene el árbol a lo más? ¿Cuántos subconjuntos probaría la fuerza bruta?**
  Respuesta: A lo más $2^{21} - 1 \approx 2$ millones de nodos, sin importar $n$ (cada uno cuesta $O(n + m)$). La fuerza bruta probaría $\binom{10^6}{20} \approx 10^{120}/20! \approx 4 \cdot 10^{101}$ subconjuntos: imposible.
- **¿Por qué un vértice de grado mayor que $k$ debe estar en toda cobertura de tamaño $\le k$?**
  Respuesta: Si no estuviera, para cubrir sus aristas tendrían que estar todos sus vecinos, que son más de $k$, y la cobertura excedería el presupuesto.
- **Un grafo tiene 40 aristas y se busca una cobertura de $k$ = 6, y ningún vértice tiene grado mayor que 6. ¿Qué responde el núcleo de Buss?**
  Respuesta: No: con grado $\le 6$, seis vértices cubren a lo más $6 \cdot 6 = 36$ aristas, y 40 > 36.
- **¿Cuál es el ancho de árbol de un ciclo de 10 vértices y por qué las tablas de la programación dinámica son pequeñas?**
  Respuesta: 2. Cada bolsa tiene 3 vértices, y la tabla de una bolsa tiene $2^3$ = 8 filas, aunque el ciclo tenga 10 o 10.000 vértices.
- **Con $k$ = 5, ¿qué probabilidad tiene un camino fijo de 5 vértices de salir colorido, y cuántas coloraciones se esperan hasta acertar?**
  Respuesta: $5!/5^5 = 120/3125 = 0{,}0384$; unas $1/0{,}0384 \approx 26$ coloraciones (siempre por debajo de $e^5 \approx 148$).
- **¿Por qué la cobertura de vértices es FPT y el conjunto independiente es W[1]-completo si son problemas complementarios?**
  Respuesta: Una cobertura de tamaño $k$ equivale a un independiente de tamaño $n - k$, pero el independiente de tamaño $s$ es W[1]-completo con parámetro $s$. Que sea el complemento de una cobertura de tamaño $k$ no lo vuelve FPT, porque su parámetro natural es $n - k$, que puede ser grande.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. La **cobertura de vértices por encima del emparejamiento máximo** y la **compresión iterativa** (*iterative compression*) son técnicas FPT. ¿Cómo funciona la compresión iterativa para el **transversal de ciclos** (*feedback vertex set*)?
   Pista: busca «iterative compression feedback vertex set Cygan Parameterized Algorithms».
2. El **algoritmo de Bodlaender** calcula el ancho de árbol en tiempo lineal para $w$ fijo, pero con una constante astronómica. ¿Cómo funcionan los resolutores del concurso **PACE** de ancho de árbol (separadores, programación dinámica)?
   Pista: busca «PACE challenge treewidth solvers» y «positive-instance driven dynamic programming treewidth».
3. **SETH** (*Strong Exponential Time Hypothesis*) es la versión fuerte de ETH. ¿Qué cotas inferiores finas de tiempo polinomial permite (como la distancia de edición, que no baja de $n^{2-\varepsilon}$)?
   Pista: busca «SETH fine-grained complexity edit distance» y «Backurs Indyk».
4. El coloreo con $c$ colores sí es FPT por ancho de árbol (el número cromático es a lo más $w + 1$ y la programación dinámica cuesta $w^{O(w)}$), pero la **coloración por listas** (*list coloring*) es W[1]-difícil con ese parámetro. ¿Dónde falla el **teorema de Courcelle** en la práctica (la **torre de exponenciales** de su constante)?
   Pista: busca «Courcelle theorem tower of exponentials», «list coloring W[1]-hard treewidth».
5. El problema de **conjunto dominante** es W[2]-completo, pero en **grafos planos** es FPT con tiempo subexponencial $2^{O(\sqrt{k})}$. ¿Qué es la **bidimensionalidad** y por qué ayuda?
   Pista: busca «bidimensionality planar graphs subexponential parameterized» y «Demaine Hajiaghayi».

## Para saber más

### Para saber más

- [Cygan y otros, «Parameterized Algorithms» (2015)](https://www.mimuw.edu.pl/~malcin/book/parameterized-algorithms.pdf) · el libro de referencia, gratuito, con el árbol acotado, los núcleos, el ancho de árbol, la codificación por colores y la jerarquía W, en inglés
- [Codificación por colores (Wikipedia), con la referencia a Alon, Yuster y Zwick (1995)](https://en.wikipedia.org/wiki/Color-coding) · el artículo de la codificación por colores, en inglés
- [Impagliazzo y Paturi, «On the Complexity of k-SAT» (2001)](https://cseweb.ucsd.edu/~paturi/myPapers/pubs/ImpagliazzoPaturi_2001_jcss.pdf) · donde nace la hipótesis del tiempo exponencial, en inglés
- [Complejidad parametrizada (Wikipedia)](https://en.wikipedia.org/wiki/Parameterized_complexity) · definiciones y ejemplos, en inglés
- [Ancho de árbol (Wikipedia)](https://en.wikipedia.org/wiki/Treewidth) · descomposiciones, ejemplos y algoritmos, en inglés
- [Concurso PACE](https://pacechallenge.org/) · el concurso anual de algoritmos parametrizados con sus instancias y programas, en inglés
