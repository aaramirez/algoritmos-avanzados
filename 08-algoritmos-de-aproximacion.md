---
titulo: "Algoritmos de aproximación"
curso: "Algoritmos avanzados"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Algoritmos de aproximación

*Biblioteca Ejemplo necesita decidir qué colecciones guardar en un servidor de caché con poco espacio, qué barrios cubrir con puntos de retiro y en qué orden visitar sus sedes. Son problemas NP-difíciles: no se conoce un algoritmo rápido que dé siempre el óptimo. Este capítulo muestra la alternativa con garantía: respuestas que se calculan en tiempo polinomial y de las que se demuestra que nunca quedan a más de un factor conocido del óptimo, aunque el óptimo no se conozca.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## El factor de aproximación: una garantía, no una heurística

Muchos problemas de la biblioteca son de la clase **NP** (*nondeterministic polynomial time*, tiempo polinomial no determinista: sus soluciones se verifican rápido) y **NP-difíciles** (*NP-hard*, al menos tan difíciles como todos los de esa clase): elegir el menor conjunto de servidores que cubra todos los libros, recorrer las sedes por el camino más corto, llenar el servidor de caché con lo más consultado. Su definición formal (y por qué se cree que no tienen algoritmo rápido y exacto) está en [Teoría de la computación, capítulos 11 y 12](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html). Quedan tres caminos: resolver exacto instancias chicas (ramificación y poda, [capítulo 14 de Algoritmos](https://aaramirez.github.io/algoritmos/14-problemas-dificiles.html)), usar una **heurística** (un método que suele andar bien y no promete nada; las metaheurísticas están en [Investigación de operaciones, capítulo 13](https://aaramirez.github.io/investigacion-de-operaciones/13-heuristicas-y-metaheuristicas.html), y allá remiten aquí para las garantías), o un **algoritmo de aproximación** (*approximation algorithm*): tiempo polinomial y una promesa demostrada.

Para un problema de minimización, un algoritmo es una **$\alpha$-aproximación** (*$\alpha$-approximation*) si en toda instancia devuelve una solución de costo $A \le \alpha \cdot \text{OPT}$, con $\alpha \ge 1$ el **factor de aproximación** (*approximation ratio*). Para maximización, $A \ge \text{OPT}/\alpha$. «Toda instancia» es lo que separa la garantía de la heurística: no es un promedio ni una observación, es el peor caso.

¿Cómo se demuestra algo sobre el óptimo si no se sabe calcularlo? Con una **cota inferior** $L$ que sí se calcula: se prueba $L \le \text{OPT}$ y $A \le \alpha L$, y entonces $A \le \alpha\,\text{OPT}$. Casi todos los algoritmos de este capítulo son una instancia de ese esquema, y las cotas vienen de la misma familia: el tamaño de un emparejamiento, el costo de un árbol generador, el valor de una relajación lineal o de su dual (el [capítulo 7](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html) las dejó listas).

*Diagrama: **Una garantía sin conocer el óptimo.** La cota inferior $L$ y la cota $\alpha L$ se calculan; el óptimo queda atrapado entre $L$ y lo que devuelve el algoritmo. Si se demuestra $L \le \text{OPT} \le A \le \alpha L$, entonces $A \le \alpha\,\text{OPT}$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#08-diagrama-1))

Hay familias de menor a mayor aproximabilidad. Un **PTAS** (*polynomial-time approximation scheme*, esquema de aproximación de tiempo polinomial) da, para cada $\varepsilon > 0$ fijo, una $(1+\varepsilon)$-aproximación en tiempo polinomial en el tamaño de la entrada (el exponente puede depender de $\varepsilon$). Un **FPTAS** (*fully polynomial-time approximation scheme*) exige además que el tiempo sea polinomial también en $1/\varepsilon$. Entre un extremo y el otro está lo que se verá: factores constantes (2, $3/2$), factores que crecen como $\ln n$, y problemas sin ninguna garantía constante.

## Cobertura de vértices: la 2-aproximación por emparejamiento maximal

El problema de la cobertura de vértices (un conjunto de barrios tal que cada avenida tenga un extremo en él) es NP-difícil y aparece en el capítulo 7, donde se vio su programa entero. Un algoritmo de una línea da una 2-aproximación: tomar un **emparejamiento maximal** (*maximal matching*: un conjunto de avenidas sin barrios repetidos al que no se le puede agregar ninguna más, que se obtiene recorriendo las avenidas y tomando las que no tocan una ya tomada) y declarar en la cobertura **los dos extremos de cada avenida del emparejamiento**.

**Teorema 8.1** (la cobertura por emparejamiento maximal es una 2-aproximación). Si $M$ es un emparejamiento maximal, el conjunto $A$ de los extremos de sus aristas es una cobertura de vértices y $|A| \le 2\,\text{OPT}$.

**Demostración · [Teorema 8.1](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#a8-vc).** *Es una cobertura.* Si una arista $\{u,v\}$ no tuviera ningún extremo en $A$, ni $u$ ni $v$ estarían en una arista de $M$, y $M \cup \{\{u,v\}\}$ sería un emparejamiento mayor: contradice que $M$ sea maximal. *Factor 2.* Las aristas de $M$ no comparten extremos, así que cualquier cobertura necesita un vértice distinto por cada una: $\text{OPT} \ge |M|$. Y $|A| = 2|M|$. Entonces $|A| = 2|M| \le 2\,\text{OPT}$.

∎

En la ciudad de Biblioteca Ejemplo, recorriendo las avenidas en el orden de `AVENIDAS` en `biblioteca.py` (`C–P`, `C–M`, `C–V`, `C–D`, `P–M`, `P–B`, `M–V`, …), el emparejamiento maximal toma `C–P`, `M–V`, `D–E` y `R–B`, que cubren los ocho barrios: $|A| = 8$. La cobertura mínima, `{C, P, V, R, E}`, tiene 5. La razón es $8/5 = 1{,}6 \le 2$. La cota inferior $|M| = 4$ se calculó sin saber el óptimo, y por eso se sabe que se está a lo más al doble.

*Diagrama: **El emparejamiento maximal en la ciudad.** Las cuatro avenidas en naranja no comparten barrios; sus ocho extremos son la cobertura que se devuelve. El óptimo (anillos verdes) tiene 5. Cualquier cobertura necesita al menos 4, uno por avenida del emparejamiento.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#08-diagrama-2))

¿Se puede mejorar el 2? Es un factor ajustado para este algoritmo: en el grafo bipartito completo $K_{n,n}$ el emparejamiento maximal es perfecto (toma los $2n$ vértices) y el óptimo es $n$. Y nadie sabe hacerlo mejor en general: la última sección cuenta por qué se sospecha que 2 es lo mejor posible. El [capítulo 11](https://aaramirez.github.io/algoritmos-avanzados/11-complejidad-parametrizada.html) ataca el mismo problema de otra manera, con un parámetro $k$ pequeño y tiempo exacto.

## Cobertura de conjuntos: el voraz y su factor ln n

En la **cobertura de conjuntos** (*set cover*) hay un universo de $n$ elementos y una colección de subconjuntos; se pide la menor cantidad de subconjuntos cuya unión sea el universo. La cobertura de vértices es el caso en que cada elemento (avenida) está en exactamente dos conjuntos (los de sus extremos). El algoritmo natural es **voraz** (*greedy*): mientras queden elementos sin cubrir, tomar el conjunto que cubre **más elementos nuevos**. ([Algoritmos voraces](https://aaramirez.github.io/algoritmos/11-algoritmos-voraces.html) explica la técnica.)

**Teorema 8.2** (el voraz da $H_d \le 1 + \ln n$ veces el óptimo). Sea $d$ el tamaño del mayor conjunto y $H_d = 1 + \tfrac12 + \dots + \tfrac1d$. El voraz usa a lo más $H_d \cdot \text{OPT}$ conjuntos, y $H_d \le 1 + \ln n$.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#a8-sc).** **Argumento de precios.** Cuando el voraz elige un conjunto que cubre $k$ elementos nuevos, le cobra a cada uno de ellos $1/k$. El costo total (la cantidad de conjuntos elegidos) es la suma de los precios de todos los elementos.

Sea $S^*$ un conjunto de un óptimo con $m \le d$ elementos, y ordénalos según el momento en que el voraz los cubre (en caso de empate, como sea). Considera el elemento $e$ que ocupa el lugar $j$ desde el final (el último es $j = 1$). Cuando el voraz lo cubre, ya sobreviven sin cubrir al menos $j$ elementos de $S^*$ (el propio $e$ y los que se cubren después), así que $S^*$ habría cubierto al menos $j$ elementos nuevos. Como el voraz elige el que cubre más, su elección cubre al menos $j$, y $e$ paga a lo más $1/j$. Sumando sobre $S^*$:

$$
\sum_{e \in S^*} \text{precio}(e) \le \tfrac1m + \tfrac1{m-1} + \dots + \tfrac11 = H_m \le H_d.
$$

Todo elemento está en al menos un conjunto del óptimo, así que

$$
\text{conjuntos del voraz} = \sum_{e} \text{precio}(e) \le \sum_{S^* \in \text{OPT}} \sum_{e \in S^*} \text{precio}(e) \le |\text{OPT}| \cdot H_d.
$$

Por último, $H_d \le 1 + \ln d \le 1 + \ln n$.

∎

¿Es ajustado? Sí, y el peor caso se arma a mano. Se toman dos filas de elementos, divididas en bloques de $2, 4, 8, \dots, 2^k$ columnas. Los conjuntos $S_1$ y $S_2$ son las dos filas completas: el óptimo usa 2. Pero se agregan conjuntos $T_i$ que cubren el bloque $i$ en las dos filas, de tamaño $2 \cdot 2^i$. El voraz prefiere $T_k$ (el más grande), luego $T_{k-1}$, y así hasta $T_1$: usa $k$ conjuntos. Con $n = 2(2^{k+1} - 2)$ elementos, la razón es $k/2 \approx \tfrac12 \log_2 n$: crece con $n$, como promete $H_n$.

*Diagrama: **El peor caso del voraz.** Las dos filas son el óptimo (azul, 2 conjuntos). Las columnas dobles (naranja) son más grandes que cada fila, así que el voraz las toma primero: $T_3$, $T_2$, $T_1$. Con $k$ bloques, $k$ conjuntos contra 2.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#08-diagrama-3))

> **Laboratorio interactivo: Cobertura de conjuntos: el voraz contra el óptimo en instancias al azar y el peor caso armado a mano**
>
> Primero el peor caso: con el deslizador de bloques $k$, mira cómo el voraz (colores) cubre las dos filas con $k$ conjuntos en vez de 2, y compara la razón con la cota $H_d$. Luego pasa a «Una instancia al azar»: ajusta elementos, conjuntos y densidad, deja correr el voraz paso a paso y mira cuántos conjuntos usa contra el óptimo exacto (calculado por fuerza bruta). «Probar 300 instancias» repite el experimento y reporta la razón media y la peor: casi siempre queda en 1 o poco más, muy lejos de la cota.
>
> El voraz elige en cada paso el conjunto que cubre más elementos nuevos. Su garantía es H_d ≈ ln d veces el óptimo, con d el tamaño del mayor conjunto. En el peor caso armado a mano el óptimo son dos filas, pero el voraz se deja seducir por las columnas grandes y usa k. En instancias al azar casi nunca se acerca a la cota: la cota es para el peor caso, no para el caso típico.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#08-lab-1

Lo mejor que se puede esperar es esto: más adelante se verá que, salvo que $\text{P} = \text{NP}$, ningún algoritmo polinomial hace mucho mejor que $\ln n$ en el peor caso. El voraz, tan simple, es esencialmente óptimo.

## El viajero métrico: el árbol de expansión duplicado y Christofides

En el **problema del viajero** (*traveling salesman problem*, TSP) hay $n$ ciudades con distancias entre cada par y se pide el recorrido cerrado más corto que pasa por todas una vez. Sin supuestos, no se puede aproximar con ningún factor: **si P ≠ NP, no existe una $\rho$-aproximación polinomial para ningún $\rho$ constante.** La razón es una reducción. Dado un grafo $G$ de $n$ vértices, se arma un TSP donde las aristas de $G$ cuestan 1 y las que no están en $G$ cuestan $\rho n + 1$. Si $G$ tiene un ciclo hamiltoniano, el óptimo es $n$. Si no, cualquier recorrido usa alguna arista falsa y cuesta más de $\rho n$. Una $\rho$-aproximación distinguiría los dos casos, y decidir si hay ciclo hamiltoniano es NP-completo.

Esa reducción usa distancias absurdas: ir de $a$ a $c$ directo cuesta más que pasar por $b$. En la vida real, y en un mapa, rige la **desigualdad triangular** (*triangle inequality*): $d(a,c) \le d(a,b) + d(b,c)$. Un TSP con esa propiedad es **métrico** (*metric TSP*), y la ciudad de Biblioteca Ejemplo lo es si se toma como distancia entre dos barrios el camino más corto por avenidas (el **cierre métrico**, *metric closure*, con Floyd-Warshall). Allí sí hay garantías.

**Árbol duplicado** (el «árbol de expansión duplicado» del título de la sección). Se calcula un árbol generador mínimo (*minimum spanning tree*, también llamado árbol de expansión mínimo, AGM) $T$ y se recorre en profundidad *duplicando* cada arista, lo que da un circuito que visita todo; se recorren los barrios en el orden de **preorden** (la primera vez que aparece cada uno), tomando **atajos** que saltan los repetidos. La desigualdad triangular garantiza que cada atajo no es más largo que lo que salta.

**Teorema 8.3** (el árbol duplicado es una 2-aproximación del viajero métrico). El recorrido en preorden del AGM, con atajos, cuesta a lo más $2\,\text{OPT}$.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#a8-doble).** Si a un recorrido óptimo se le quita una arista, queda un camino que es un árbol generador, así que $c(T) \le \text{OPT}$. El circuito de dar la vuelta al árbol por ambos lados de cada arista cuesta $2c(T)$, y los atajos, por la desigualdad triangular, no lo aumentan: el recorrido cuesta a lo más $2c(T) \le 2\,\text{OPT}$.

∎

**Christofides** (1976; Serdyukov llegó al mismo resultado de forma independiente en 1978) baja el factor a $3/2$ con una idea: en vez de duplicar todas las aristas del árbol, duplicar solo las necesarias. Un **circuito euleriano** (*Eulerian circuit*, que recorre cada arista exactamente una vez) exige que cada vértice tenga grado par; en el AGM los vértices de grado impar son siempre un número par. Se les agrega un **emparejamiento perfecto de costo mínimo** (*minimum-cost perfect matching*) entre ellos, que les da un grado más a cada uno. El multigrafo resultante (árbol más emparejamiento) tiene todos los grados pares, así que tiene un circuito euleriano, y con atajos se vuelve un recorrido.

**Teorema 8.4** (Christofides es una 3/2-aproximación del viajero métrico). El recorrido que devuelve Christofides cuesta a lo más $\tfrac32\,\text{OPT}$.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#a8-chr).** Ya se vio que $c(T) \le \text{OPT}$. Sea $I$ el conjunto de vértices de grado impar de $T$, con $|I|$ par. Toma un recorrido óptimo y salta con atajos todos los vértices que no estén en $I$: queda un ciclo sobre $I$ de costo a lo más $\text{OPT}$ (por la desigualdad triangular). Un ciclo sobre un número par de vértices se parte en dos emparejamientos perfectos (alternando aristas), y el más barato de los dos cuesta a lo más $\text{OPT}/2$. El emparejamiento mínimo $M$ cuesta entonces $c(M) \le \text{OPT}/2$. El multigrafo $T \cup M$ cuesta $c(T) + c(M) \le \tfrac32\,\text{OPT}$, tiene un circuito euleriano de ese costo, y los atajos no lo aumentan.

∎

En la ciudad, el AGM, que se obtiene con Prim desde `C`, mide 19 km (las avenidas `C–M`, `C–P`, `M–V`, `V–D`, `D–E`, `V–R`, `R–B`) y los barrios de grado impar son `P`, `V`, `E` y `B`. El emparejamiento mínimo une `P–B` (6) y `V–E` (5, pasando por `D`), con costo 11, menor que $\text{OPT}/2 = 13$. El multigrafo (árbol más emparejamiento) mide 30 km; el recorrido final depende del orden euleriano y de los atajos: aquí 26 km con el orden dibujado y 30 km con el de `networkx`, ambos $\le 39$. El recorrido óptimo es `C–P–B–R–E–D–V–M–C`, de 26 km, y el árbol duplicado con atajos también da 26 km: en esta ciudad, con el orden dibujado, los dos encuentran el óptimo.

*Diagrama: **El viajero métrico en la ciudad.** (1) El AGM de 19 km, con los barrios impares marcados. (2) El árbol duplicado, recorrido en preorden con atajos: 26 km. (3) Christofides: el AGM más el emparejamiento mínimo `P–B` y `V–E` (11 km); el multigrafo mide 30 km y el circuito euleriano, con atajos, da 26 km con el orden dibujado (30 km con el que usa `networkx`, ambos $\le 39$).* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#08-diagrama-4))

> **Laboratorio interactivo: El viajero métrico: el recorrido de Christofides, el óptimo y la razón entre ambos en ciudades que tú colocas**
>
> Primero, la ciudad de la biblioteca: el laboratorio dibuja el AGM, el árbol duplicado, Christofides y el óptimo, y la tabla compara sus longitudes con las garantías (2 y 1,5). Luego pasa a «Las que tú colocas»: pulsa el plano para agregar ciudades (hasta 12) y mira cómo cambian las razones. Con «Buscar una mala» el laboratorio prueba 300 conjuntos al azar de 9 ciudades y deja el peor para Christofides: la razón sube sobre 1, pero nunca pasa de 1,5.
>
> Las distancias del plano son euclidianas (cumplen la desigualdad triangular); las de la ciudad son el cierre métrico de las avenidas. El árbol generador mínimo es una cota inferior del óptimo. Christofides promete a lo más 1,5 veces el óptimo; el árbol duplicado, a lo más 2. Con pocas ciudades, ambos suelen dar casi el óptimo: «Buscar una mala» prueba 300 conjuntos al azar y se queda con el peor para Christofides.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#08-lab-2

Lo que se sabe hoy: el $3/2$ resistió casi medio siglo como el mejor factor para el viajero métrico general. En 2021 Karlin, Klein y Oveis Gharan bajaron el factor de 1,5 a $1{,}5 - 10^{-36}$ (una mejora minúscula), y el problema abierto de si se puede llegar a $4/3$ sigue sin respuesta. En el sentido contrario, existe alguna constante mayor que 1 por debajo de la cual el viajero métrico es NP-difícil de aproximar.

## La mochila: un esquema de aproximación totalmente polinomial (FPTAS)

El servidor de caché tiene 40 GB y ocho colecciones, cada una con un tamaño en GB y las consultas por hora que atiende si se la guarda. En la **mochila 0-1** (*knapsack*) se elige un subconjunto que quepa en la capacidad y maximice el valor total. La programación dinámica clásica ([Algoritmos, capítulo 12](https://aaramirez.github.io/algoritmos/12-programacion-dinamica.html)) resuelve en $O(nW)$, pseudopolinomial en la capacidad $W$. Aquí conviene otra tabla: $P[i][s]$ = el menor peso con que se puede lograr valor **exactamente $s$** usando los primeros $i$ objetos. Tiene $n \cdot \sum_i v_i$ celdas, polinomial si los valores son pequeños y enorme si son grandes (consultas por hora en los cientos de miles).

La idea del FPTAS (Ibarra y Kim, 1975) es **redondear los valores hacia abajo** para que la tabla sea chica, a costa de un error controlado. Sea $V = \max_i v_i$ y $K = \varepsilon V / n$. Se define $v_i' = \lfloor v_i / K \rfloor$, se resuelve exactamente la mochila con los valores $v_i'$ (enteros pequeños) y se devuelve ese conjunto.

**Teorema 8.5** (el redondeo de valores da una $(1-\varepsilon)$-aproximación en tiempo $O(n^3/\varepsilon)$). Sea $S$ el conjunto que devuelve el esquema (supón que cada objeto cabe solo en la mochila). Entonces $v(S) \ge (1-\varepsilon)\,\text{OPT}$, y el tiempo es $O(n^3/\varepsilon)$.

**Demostración · [Teorema 8.5](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#a8-fptas).** Sea $O$ un conjunto óptimo para los valores originales. Como $S$ es óptimo para los valores $v'$ y $O$ es factible,

$$
v(S) \ \ge\ K\,v'(S) \ \ge\ K\,v'(O) \ \ge\ \sum_{i \in O} (v_i - K) \ \ge\ v(O) - nK \ =\ \text{OPT} - \varepsilon V.
$$

La primera desigualdad es porque $K\,v_i' \le v_i$; la tercera, porque $K\lfloor v_i/K \rfloor > v_i - K$. Como cada objeto cabe solo, $\text{OPT} \ge V$, y entonces $\varepsilon V \le \varepsilon\,\text{OPT}$: $v(S) \ge (1-\varepsilon)\,\text{OPT}$. *Tiempo:* cada $v_i' \le n/\varepsilon$, luego $\sum v_i' \le n^2/\varepsilon$ y la tabla tiene $O(n \cdot n^2/\varepsilon) = O(n^3/\varepsilon)$ celdas.

∎

Con las ocho colecciones y $\varepsilon = 0{,}5$, $K = 0{,}5 \cdot 260 / 8 = 16{,}25$: los valores 240, 130, 200, 160, 170, 110, 260 y 90 pasan a 14, 8, 12, 9, 10, 6, 16 y 5 unidades de $K$. La tabla tiene $8 \times 81 = 648$ celdas, en vez de $8 \times 1.360$ sin redondear. El óptimo es 770 consultas por hora (hay dos soluciones: las colecciones 1, 3, 4, 5 o 1, 4, 6, 7), y el esquema llega a 770 con $\varepsilon = 0{,}5$, $0{,}25$ y $0{,}1$: la garantía promete mucho menos de lo que en la práctica se logra.

*Diagrama: **Redondear los valores.** Cada barra azul es el valor real; la naranja, el valor redondeado hacia abajo a un múltiplo de $K = 16{,}25$. Se pierde menos de $K$ por objeto, así que menos de $nK = \varepsilon V$ en total. Los números redondeados son enteros chicos y la tabla se achica.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#08-diagrama-5))

> **Laboratorio interactivo: La mochila con FPTAS: mueve ε y mira el tiempo de cálculo y la calidad de la solución**
>
> Con la instancia de la caché (8 colecciones) o con una al azar de 25 colecciones con valores de decenas de miles, mueve $\varepsilon$ de 1 a 0,05. Las dos curvas muestran lo que promete el esquema: la calidad (valor sobre óptimo) nunca baja de $1 - \varepsilon$, y el tamaño de la tabla crece como $1/\varepsilon$. La tabla de abajo marca las colecciones elegidas y su valor redondeado, y el texto compara con las celdas que tendría la programación dinámica exacta por valores.
>
> El esquema redondea cada valor hacia abajo a un múltiplo de K = ε · vmax / n y resuelve la mochila exactamente con los valores redondeados, que son enteros pequeños. La tabla tiene n · (Σ v′ + 1) celdas, que crece como 1 / ε. En la instancia de la caché, 8 colecciones, los tres valores de ε del capítulo dan el óptimo; con valores grandes se ve la diferencia de tamaño con la programación dinámica exacta por valores (n · Σ v celdas).
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#08-lab-3

### Práctica (en la terminal): Ejecuta las aproximaciones sobre la ciudad con `networkx` y compáralas con el óptimo

Vas a correr las garantías del capítulo sobre la ciudad de Biblioteca Ejemplo: la cobertura de vértices, el viajero métrico, el peor caso del voraz y el FPTAS de la mochila, y a ver la razón de cada uno contra el óptimo. Usa la carpeta `avanzados`, con `biblioteca.py` y su entorno virtual, que ya tiene `networkx` del capítulo 6.

```
# Windows
cd $HOME\avanzados
.venv\Scripts\activate
pip install networkx

# macOS y Linux
cd ~/avanzados
source .venv/bin/activate
pip install networkx
```

Guarda este programa como `aproximar.py`:

```
"""aproximar.py: algoritmos de aproximación sobre la ciudad de Biblioteca Ejemplo (capítulo 8).

Cobertura de vértices (2-aproximación), viajero métrico (Christofides), cobertura de conjuntos (voraz) y
mochila (FPTAS). La ciudad y sus 14 avenidas vienen de biblioteca.py.

Uso: python aproximar.py      (necesita networkx y biblioteca.py en la misma carpeta)
"""
import itertools
import math

import networkx as nx
from networkx.algorithms import approximation as aprox

from biblioteca import AVENIDAS, BARRIOS

ciudad = nx.Graph()
ciudad.add_nodes_from(BARRIOS)
ciudad.add_weighted_edges_from(AVENIDAS)

# --- Cobertura de vértices ------------------------------------------------------------------
cobertura = aprox.min_weighted_vertex_cover(ciudad)
optima = min((set(s) for k in range(len(BARRIOS) + 1) for s in itertools.combinations(BARRIOS, k)
              if all(u in s or v in s for u, v, _ in AVENIDAS)), key=len)
print("Cobertura de vértices (networkx):", sorted(cobertura), "tamaño", len(cobertura))
print("Cobertura mínima (fuerza bruta): ", sorted(optima), "tamaño", len(optima),
      " razón =", len(cobertura) / len(optima), "(garantía: <= 2)")
emparejamiento = nx.maximal_matching(ciudad)
print("Emparejamiento maximal:", sorted(tuple(sorted(e)) for e in emparejamiento),
      "-> cubre", 2 * len(emparejamiento), "barrios")

# --- Viajero métrico -------------------------------------------------------------------------
# Christofides pide el grafo completo con distancias que cumplan la desigualdad triangular:
# el cierre métrico (caminos más cortos) de la ciudad.
d = dict(nx.all_pairs_dijkstra_path_length(ciudad))
completo = nx.Graph()
for u, v in itertools.combinations(BARRIOS, 2):
    completo.add_edge(u, v, weight=d[u][v])

def largo(ciclo):
    return sum(d[ciclo[i]][ciclo[(i + 1) % len(ciclo)]] for i in range(len(ciclo)))

ciclo = aprox.christofides(completo)[:-1]
optimo = min((["C", *p] for p in itertools.permutations(BARRIOS[1:])), key=largo)
print("Christofides (networkx):", "-".join(ciclo), largo(ciclo), "km")
print("Óptimo (fuerza bruta):  ", "-".join(optimo), largo(optimo), "km  razón =", largo(ciclo) / largo(optimo),
      "(garantía: <= 1,5)")
arbol = nx.minimum_spanning_tree(completo)
print("Árbol generador mínimo:", arbol.size(weight="weight"), "km (cota inferior: el óptimo es al menos esto)")

# --- Cobertura de conjuntos: el peor caso del voraz -------------------------------------------
# Dos filas de 2 + 4 + 8 = 14 elementos. S1 y S2 son las filas (el óptimo usa 2 conjuntos);
# T1, T2, T3 son columnas dobles de 2, 4 y 8 elementos de cada fila.
bloques = [range(0, 2), range(2, 6), range(6, 14)]
universo = {(f, j) for f in (0, 1) for j in range(14)}
conjuntos = {"S1": {(0, j) for j in range(14)}, "S2": {(1, j) for j in range(14)}}
for i, bl in enumerate(bloques, 1):
    conjuntos[f"T{i}"] = {(f, j) for f in (0, 1) for j in bl}
sin_cubrir, elegidos = set(universo), []
while sin_cubrir:
    mejor = max(conjuntos, key=lambda k: len(conjuntos[k] & sin_cubrir))
    elegidos.append(mejor)
    sin_cubrir -= conjuntos[mejor]
print("Voraz de conjuntos:", elegidos, "-> usa", len(elegidos), "conjuntos; el óptimo usa 2 (S1 y S2)")
print("Garantía H_n con n = 28:", round(sum(1 / i for i in range(1, 29)), 3), "veces el óptimo")

# --- Mochila: el FPTAS ----------------------------------------------------------------------
tam = [12, 7, 11, 8, 9, 6, 14, 5]
valor = [240, 130, 200, 160, 170, 110, 260, 90]
capacidad = 40

def mochila_fptas(eps):
    n = len(tam)
    K = eps * max(valor) / n                      # escala: se pierde a lo sumo K por objeto
    v = [math.floor(x / K) for x in valor]
    V = sum(v)
    peso = [0] + [math.inf] * V                   # peso[s]: el menor peso que da valor escalado s
    elige = [[] for _ in range(V + 1)]
    for i in range(n):
        for s in range(V, v[i] - 1, -1):
            if peso[s - v[i]] + tam[i] < peso[s]:
                peso[s] = peso[s - v[i]] + tam[i]
                elige[s] = elige[s - v[i]] + [i]
    mejor = max(s for s in range(V + 1) if peso[s] <= capacidad)
    return sum(valor[i] for i in elige[mejor]), [i + 1 for i in elige[mejor]], n * (V + 1)

for eps in (0.5, 0.25, 0.1):
    total, sel, celdas = mochila_fptas(eps)
    print(f"FPTAS eps = {eps}: valor {total} con las colecciones {sel}; tabla de {celdas} celdas; "
          f"garantía >= {(1 - eps) * 770:.0f}")
```

```
# Windows
python aproximar.py

# macOS y Linux
python3 aproximar.py
```

**Qué observar:** la cobertura de `networkx` (un algoritmo de «razón local», variante de la 2-aproximación) devuelve 7 barrios contra los 5 del óptimo, razón 1,4; el emparejamiento maximal cubre 8, razón 1,6: los dos dentro de la garantía de 2. Christofides devuelve en `networkx` un recorrido de **30 km** (`C-P-B-R-V-E-D-M`), contra el óptimo de 26: razón 1,154, muy por debajo de 1,5 (el tope es 39 km). El laboratorio, que recorre el circuito euleriano en otro orden, encuentra 26; las dos respuestas cumplen la garantía, y la diferencia muestra que el factor es un tope, no lo que se obtiene. El AGM mide 19 km, la cota inferior del óptimo. El voraz usa 3 conjuntos donde el óptimo usa 2, con $H_{28} = 3{,}927$ de tope. Y el FPTAS encuentra 770, el óptimo, con $\varepsilon$ = 0,5, 0,25 y 0,1, con tablas de 648, 1.320 y 3.328 celdas: cuanto más pequeño el $\varepsilon$, más grande la tabla, pero la promesa (385, 578, 693) queda lejos de lo logrado.

## Redondeo de programas lineales y el método primal-dual

El [capítulo 7](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html) dejó una receta: formular el problema como programa entero, relajarlo a un **LP** (*linear program*, programa lineal) y usar su óptimo como cota inferior. Falta convertir la solución fraccionaria en una entera sin perder demasiado. Dos técnicas.

**Redondeo determinista.** En la cobertura de vértices, el LP tiene $x_u + x_v \ge 1$ en cada avenida, así que al menos uno de los dos vale $\ge \tfrac12$. Se toma $C = \{v : x_v \ge \tfrac12\}$. Es una cobertura, y $|C| \le 2\sum_v x_v = 2\,\text{LP} \le 2\,\text{OPT}$, porque cada vértice elegido aporta al menos $\tfrac12$ a la suma. Otra 2-aproximación, que además funciona con **pesos** en los vértices, donde el emparejamiento deja de servir. Con la cobertura de conjuntos en que cada elemento está en a lo más $f$ conjuntos, el mismo argumento con umbral $1/f$ da una $f$-aproximación. Y la brecha de integralidad del capítulo 7 (el grafo completo, con razón 2) dice que, con esta cota, no se puede esperar mejor.

**Redondeo aleatorizado.** Se toma cada conjunto con probabilidad proporcional a su valor fraccionario (con un factor $\ln n$) y se repara lo que quedó sin cubrir. Con alta probabilidad cubre todo y cuesta $O(\log n)$ veces el LP (Raghavan y Thompson, 1987). La técnica del umbral aleatorio que probó el teorema flujo-corte en el capítulo 7 es de la misma familia.

**Método primal-dual.** Se puede evitar resolver el LP: se **construye a la vez** una solución entera y una dual factible, y se compara con la dual en vez de con el LP. Para la cobertura de vértices con pesos $w_v$, el dual del LP es: maximizar $\sum_e y_e$ sujeto a $\sum_{e \ni v} y_e \le w_v$ para cada vértice $v$, con $y \ge 0$. El algoritmo: para cada arista $e = \{u,v\}$ no cubierta, subir $y_e$ hasta que la restricción de $u$ o la de $v$ quede **ajustada** (igualdad), y declarar en la cobertura todo vértice ajustado. El costo es

$$
\sum_{v \in C} w_v \;=\; \sum_{v \in C} \sum_{e \ni v} y_e \;\le\; 2 \sum_{e} y_e \;\le\; 2\,\text{OPT},
$$

porque cada arista se cuenta a lo más dos veces (una por extremo) y, por la dualidad débil del capítulo 7, toda solución dual factible acota el óptimo. Es la 2-aproximación con pesos en tiempo lineal, y es esencialmente lo que hace `min_weighted_vertex_cover` de `networkx` con el nombre de «razón local» (*local ratio*, Bar-Yehuda y Even). La lección general: el dual es la cota inferior que se necesitaba, y aquí se construye sin resolver ningún LP.

## Inaproximabilidad: el teorema PCP en una sección

¿Hasta dónde se puede mejorar? A veces hay un **muro**: un factor por debajo del cual aproximar es tan difícil como resolver el problema exacto. El caso del viajero sin desigualdad triangular ya lo mostró con una reducción. Para los demás, el muro lo levanta un resultado de 1992 que cambió el área.

El **teorema PCP** (*probabilistically checkable proofs*, pruebas verificables probabilísticamente; Arora y Safra, y Arora, Lund, Motwani, Sudan y Szegedy, 1992, versiones completas en 1998) dice que toda demostración de que una fórmula es satisfacible puede reescribirse de modo que un verificador la compruebe leyendo solo **un número constante de bits** elegidos al azar con $O(\log n)$ bits aleatorios: si la fórmula es satisfacible, acepta siempre; si no, rechaza con probabilidad al menos $\tfrac12$ sea cual sea la «prueba». Formalmente, $\text{NP} = \text{PCP}[O(\log n),\, O(1)]$.

¿Qué tiene que ver con aproximar? Cada lectura del verificador es una restricción. La construcción convierte una fórmula $\varphi$ en una instancia $\psi$ de **MAX-3SAT** (*maximum 3-satisfiability*: satisfacer la mayor cantidad posible de cláusulas de tres literales) tal que: si $\varphi$ es satisfacible, $\psi$ se satisface **entera**; si no lo es, **toda** asignación deja sin satisfacer al menos una fracción $\varepsilon$ de las cláusulas. Un algoritmo que aproximara MAX-3SAT mejor que $1 - \varepsilon$ distinguiría los dos casos, y decidiría la satisfacibilidad: sería un algoritmo polinomial para un problema NP-completo. Se llama **brecha** (*gap*): una pared entre «todo» y «una fracción menos que todo».

A partir de ahí se encadenan reducciones, y el mapa de lo que se sabe es:

- **MAX-3SAT:** una asignación al azar satisface 7/8 de las cláusulas; Håstad (2001) demostró que no se puede ganar $7/8 + \varepsilon$: el algoritmo trivial es óptimo.
- **Cobertura de vértices:** factor 2 conocido. Es NP-difícil aproximarla mejor que $\sqrt2 - \varepsilon \approx 1{,}41$ (Khot, Minzer y Safra, 2018, tras demostrar la conjetura de los juegos 2 a 2; antes se sabía $10\sqrt5 - 21 \approx 1{,}36$, de Dinur y Safra, 2005), y mejor que $2 - \varepsilon$ si se cumple la *conjetura de los juegos únicos* (*unique games conjecture*; Khot y Regev, 2008). Entre $\sqrt2$ y 2 la brecha sigue abierta.
- **Cobertura de conjuntos:** es NP-difícil aproximarla a $(1 - \varepsilon)\ln n$ (Dinur y Steurer, 2014; Feige, 1998, lo había probado bajo una hipótesis más fuerte que $\text{P} \ne \text{NP}$): el voraz de la tercera sección es esencialmente óptimo.
- **Viajero:** sin triángulo, ningún factor constante; métrico, $3/2$ casi sin mover y un umbral de dificultad apenas por encima de 1.
- **Mochila:** no hay muro: tiene FPTAS. Es la excepción de un problema NP-difícil «tan aproximable como se quiera».

Dinur (2007) dio una demostración combinatoria del teorema PCP por **amplificación de brecha**, mucho más corta que la original, y es la que hoy se enseña.

*Diagrama: **Mapa de la aproximabilidad.** En cada fila, el factor del mejor algoritmo conocido (círculo azul) y el umbral de dificultad (punto naranja); la zona sombreada es la brecha abierta. La mochila no tiene muro; la cobertura de conjuntos y el viajero general se miden en otra escala.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html#08-diagrama-6))

> **Un caso real.** Un equipo que reparte servidores entre sedes, o decide qué colecciones guardar en la caché, no suele resolver el problema exacto: usa un solucionador de programación entera con un límite de tiempo, o un algoritmo de aproximación como el voraz. La garantía importa en dos momentos. Al elegir el método: saber que el voraz queda a lo más $1 + \ln n$ veces del óptimo, y que ningún método rápido lo mejora en el peor caso, evita invertir en una heurística que prometa lo imposible. Y al operar: la cota inferior de la relajación lineal dice cuánto margen queda, y se puede reportar («la solución actual está a lo más un 4 % por encima del mejor posible»).

## La idea clave

Cuando el óptimo es inalcanzable, una cota inferior calculable permite garantizar qué tan cerca se está. El emparejamiento acota la cobertura de vértices, el árbol generador mínimo acota el viajero, la relajación lineal y su dual acotan casi todo. Con la cota se demuestra el factor ($2$, $\ln n$, $3/2$), y con una escala de los valores se llega al esquema de aproximación de la mochila, donde la garantía se puede hacer tan fina como se quiera. Y el teorema PCP traza el límite: para algunos problemas hay un muro, y una buena aproximación se acaba cuando se llega a él.

## Pruébate

### Pruébate

- **¿Por qué un emparejamiento maximal da una cota inferior del tamaño de la cobertura mínima?**
  Respuesta: Porque sus aristas no comparten extremos, y una cobertura necesita al menos un vértice distinto por cada una de ellas: $\text{OPT} \ge |M|$.
- **En la ciudad, el emparejamiento maximal da 8 barrios y el óptimo es 5. ¿Contradice esto la garantía de 2?**
  Respuesta: No: $8 \le 2 \cdot 5 = 10$. Además la razón se midió contra el óptimo real; la garantía se demuestra contra la cota inferior $|M| = 4$, y $8 = 2 \cdot 4$.
- **Un conjunto del óptimo tiene 5 elementos. ¿Cuánto paga como máximo el elemento que el voraz cubre en antepenúltimo lugar de ese conjunto?**
  Respuesta: Cuando se cubre, quedan sin cubrir al menos 3 elementos del conjunto óptimo (él y los dos siguientes), así que el voraz cubre al menos 3 elementos nuevos y paga a lo más $1/3$.
- **¿Por qué la desigualdad triangular es indispensable para el árbol duplicado y para Christofides?**
  Respuesta: Porque los atajos que quitan visitas repetidas solo no aumentan el costo si ir directo nunca es más largo que dar el rodeo. Sin ella no hay ninguna garantía: el viajero general no se puede aproximar a ningún factor constante.
- **En el FPTAS de la mochila con $\varepsilon = 0{,}25$ y valor máximo 260, ¿cuánto vale $K$ para $n = 8$ y cuánto se pierde a lo más?**
  Respuesta: $K = 0{,}25 \cdot 260 / 8 = 8{,}125$; se pierde a lo más $nK = \varepsilon V = 65$, que es a lo más un cuarto del óptimo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **conjetura de los juegos únicos** (*unique games conjecture*) de Khot y por qué si es cierta el factor 2 de la cobertura de vértices es el mejor posible?
   Pista: busca «unique games conjecture vertex cover Khot Regev».
2. ¿Qué es la **programación semidefinida** y cómo logran Goemans y Williamson una aproximación de 0,878 para el corte máximo (*maximum cut*, MAX-CUT)?
   Pista: busca «Goemans Williamson max cut semidefinite».
3. ¿Qué es un **PTAS euclidiano** y cómo lo logra Arora (1998) para el viajero en el plano?
   Pista: busca «Arora Euclidean TSP PTAS quadtree».
4. ¿Qué es el problema del **árbol de Steiner** (*Steiner tree*) y cuál es su mejor factor de aproximación conocido?
   Pista: busca «Steiner tree approximation 1.39 Byrka».
5. ¿Cómo se define la **clase APX** (*approximable*) y qué significa que un problema sea «APX-difícil»?
   Pista: busca «APX-hard L-reduction».

## Para saber más

### Para saber más

- [Williamson y Shmoys, The Design of Approximation Algorithms](https://www.designofapproxalgs.com/) · libro gratuito con todo lo de este capítulo, en inglés
- [Teoría de la computación: NP-completitud](https://aaramirez.github.io/teoria-de-la-computacion/12-np-completitud.html) · la dificultad de los problemas que aquí se aproximan
- [Documentación de networkx.algorithms.approximation](https://networkx.org/documentation/stable/reference/algorithms/approximation.html) · las funciones de la práctica, en inglés
- [PCP theorem (Wikipedia)](https://en.wikipedia.org/wiki/PCP_theorem) · enunciado y consecuencias para la aproximación, en inglés
