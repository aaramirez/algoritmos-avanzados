---
titulo: "Algoritmos de cadenas: arreglos de sufijos e índices de texto"
curso: "Algoritmos avanzados"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Algoritmos de cadenas: arreglos de sufijos e índices de texto

*Un lector escribe una frase y Biblioteca Ejemplo debe decir en qué libros aparece, sin leer los 75.000 cada vez. Este capítulo parte de lo que ya se sabe (buscar un patrón en un texto, con KMP) y construye, paso a paso, las estructuras que lo hacen posible para textos enormes: el autómata de Aho-Corasick para muchos patrones, el árbol de sufijos y su construcción en línea, el arreglo de sufijos con su tabla de prefijos comunes y, por último, la transformada de Burrows-Wheeler con el índice FM, que busca dentro del texto comprimido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html.

El material de Computación está en proceso de curado: puede tener errores.

## Más allá de KMP: buscar muchos patrones en un texto enorme

Biblioteca Ejemplo tiene 75.000 libros. Si cada uno ronda los 500.000 caracteres (un supuesto, para fijar el orden de magnitud), el texto completo son unos $3{,}75 \cdot 10^{10}$ caracteres: decenas de gigabytes. Cuando un lector busca una frase, el equipo de búsqueda no puede leer todo eso: a un gigabyte por segundo, **cada consulta** tardaría 37 segundos. Hace falta preparar el texto una sola vez para que cada búsqueda cueste casi nada.

> **Imagínalo así.** Hay dos formas de encontrar una palabra en una biblioteca: pasear por los estantes leyendo cada lomo cada vez que alguien pregunta, o hacer una sola vez un índice alfabético y abrirlo por la letra. El primer camino no necesita preparación pero cuesta tiempo en cada consulta; el segundo cuesta preparación y casi nada por consulta. Este capítulo trata del segundo, y de cómo vigilar muchas palabras a la vez en una sola pasada.

La búsqueda de **un** patrón en un texto leído de principio a fin ya está resuelta: **KMP** (Knuth-Morris-Pratt), Rabin-Karp y Boyer-Moore, en [Búsqueda en cadenas](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html), con $O(n + m)$ para un texto de $n$ caracteres y un patrón de $m$. Aquí se usan las letras $n$ (texto), $m$ (patrón), $z$ (número de apariciones) y $\sigma$ (tamaño del alfabeto). Dos situaciones cambian el problema:

- **Muchos patrones, un texto que pasa una vez.** Vigilar un flujo (los libros que entran, el tráfico, los archivos de un servidor) contra una lista de miles de frases. Con KMP habría que pasar el texto una vez por patrón: $O(k(n + m))$ para $k$ patrones.
- **Un texto fijo, muchos patrones que llegan después.** Es el índice del buscador: el texto no cambia, las consultas sí. Conviene **preprocesar el texto**.

| Problema | Método | Preparación | Consulta |
|---|---|---|---|
| Un patrón, un texto que se lee una vez | KMP, Boyer-Moore | $O(m)$ | $O(n)$ |
| Muchos patrones, un texto que se lee una vez | Aho-Corasick | $O(\sum \lvert P \rvert)$ | $O(n + z)$ |
| Un texto fijo, muchos patrones | árbol de sufijos | $O(n)$ | $O(m + z)$ |
| Lo mismo, con 4 bytes por carácter en vez de 20 | arreglo de sufijos | $O(n)$ | $O(m \log n + z)$ |
| Lo mismo, dentro del texto comprimido | índice FM (*FM-index*, de *Full-text index in Minute space*: índice de texto completo en espacio mínimo) | $O(n)$ | $O(m)$ para contar |

Con el texto de la biblioteca ($\log_2 n \approx 35$) una frase de 20 caracteres cuesta del orden de $20 \cdot 35 = 700$ comparaciones con un arreglo de sufijos, contra las decenas de miles de millones de KMP. El capítulo construye cada fila de la tabla.

## Aho-Corasick: un autómata para muchos patrones a la vez

> **Imagínalo así.** Un guardia que busca varias frases a la vez y lleva una pista abierta. Si la letra siguiente la continúa, avanza; si no, no vuelve a empezar de cero: retrocede **justo hasta la pista más larga que sigue siendo válida** con lo último que leyó, quizás de otra frase. Esa regla de retroceso es la función de fallo de KMP, generalizada a un conjunto de patrones.

El **autómata de Aho-Corasick** (*Aho-Corasick automaton*, Aho y Corasick, 1975) tiene tres piezas:

1. Un **árbol de prefijos** (*trie*) con todos los patrones: cada estado es un prefijo de algún patrón; la raíz es el prefijo vacío.
2. Un **enlace de fallo** (*failure link*) por estado: $\text{fallo}(s)$ es el estado del sufijo propio más largo de $s$ que también es prefijo de algún patrón (o la raíz si no hay).
3. Un **enlace de salida** (*output link*): desde un estado, el fallo más cercano que es el final de un patrón, para anunciar de una vez los patrones que son sufijos de otros.

Se construye con un recorrido por niveles: para el estado hijo $s$ de $r$ por la letra $c$, se parte de $f = \text{fallo}(r)$ y se sube por los fallos hasta encontrar un estado con transición por $c$; $\text{fallo}(s)$ es el destino de esa transición, o la raíz. Para leer el texto, se avanza por el árbol; cuando no hay transición por la letra, se sigue el fallo, y en cada estado se anuncian el patrón que termina ahí y los de sus enlaces de salida.

*Diagrama: **Aho-Corasick para {tigres, gres, igo}.** Catorce estados: la raíz y tres ramas. Los estados con doble borde cierran un patrón. Las flechas naranja punteadas son los enlaces de fallo no triviales (los que no se dibujan van a la raíz): `ti`→`i`, `tig`→`ig`, `tigr`→`gr`, `tigre`→`gre`, `tigres`→`gres` e `ig`→`g`. Note que `tig` no falla a `g` sino a `ig`, el sufijo más largo que es prefijo de un patrón (el de `igo`). El enlace de `tigres`, en verde, es además una salida: al llegar a `tigres` se anuncian `tigres` y `gres`.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#05-diagrama-1))

Con la frase `tres tristes tigres tragaban trigo en un trigal`, el autómata, leyéndola una sola vez, anuncia `tigres` (posición 13), `gres` (posición 15, por el enlace verde, sin una segunda búsqueda) e `igo` (posición 31). El script de la práctica lo comprueba contra la búsqueda ingenua.

**Teorema 5.1** (costo de Aho-Corasick). Con alfabeto de tamaño constante, el autómata de $k$ patrones de largo total $m$ se construye en $O(m)$ y lee un texto de $n$ caracteres en $O(n + z)$, con $z$ el número de apariciones.

**Demostración · [Teorema 5.1](https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#c5-aho-corasick).** Se usa la **profundidad** del estado actual como potencial (el [capítulo 1](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html) formaliza la idea). Al leer un carácter, la profundidad sube a lo sumo 1 (una transición del árbol) y cada paso por un enlace de fallo la baja al menos en 1 (el fallo de $s$ es un sufijo propio de $s$, más corto). Como la profundidad nunca es negativa ni empieza en más de 0, el número total de pasos de fallo no puede superar el número de transiciones del árbol, que es a lo sumo $n$. La lectura cuesta $O(n)$ más $O(1)$ por aparición anunciada: $O(n + z)$.

La construcción es el mismo argumento sobre cada patrón: mientras se recorre un patrón de largo $\ell$, la profundidad del candidato a fallo sube a lo sumo 1 por letra y baja con cada retroceso, así que el costo de calcular los fallos de todos los estados de esa rama es $O(\ell)$, y en total $O(m)$. $\blacksquare$

∎

Con un alfabeto grande se tabula la transición de cada par (estado, letra) para que cada carácter cueste $O(1)$ en el peor caso, a cambio de $O(m\sigma)$ de preparación. La idea tiene medio siglo y sigue ahí: `fgrep`, los motores de firmas de antivirus y de detección de intrusos (Snort, Suricata) y `ripgrep` aplican variantes cuando buscan muchos literales a la vez. En la biblioteca serviría para marcar, en cada libro que entra, las apariciones de una lista de 3.000 nombres de autores y de obras.

## Árboles de sufijos y el algoritmo de Ukkonen en una sección

> **Imagínalo así.** Cada sufijo del texto es un lugar donde un lector podría empezar a leer en voz alta hasta el final. El **árbol de sufijos** agrupa a los lectores que empiezan diciendo lo mismo: las ramas se separan solo donde dos lecturas difieren. Para buscar una frase se la sigue desde la raíz: si el camino existe, todos los lectores que cuelgan de ahí la dijeron.

Un **árbol de sufijos** (*suffix tree*) de un texto $T$ de $n$ caracteres es el árbol de prefijos de **todos** sus sufijos con los tramos sin bifurcación comprimidos en una sola arista. Se le agrega al final un **centinela** (*sentinel*) `$`, menor que todos los caracteres y que aparece una sola vez, para que ningún sufijo sea prefijo de otro. Con el `$` hay $n + 1$ sufijos, y entonces:

- tiene exactamente $n + 1$ hojas (una por sufijo; con `banana$`, 7) y, como cada nodo interno tiene al menos dos hijos, a lo sumo $n$ nodos internos;
- cada arista se guarda como un par (inicio, fin) de posiciones en $T$ y no como texto, así que ocupa $O(1)$: el árbol entero cabe en $O(n)$ palabras.

*Diagrama: **Árbol de sufijos de `banana$`.** Siete hojas, una por sufijo (el número es la posición donde empieza), y tres nodos internos: `a`, `ana` y `na`. Leídas de arriba abajo, con los hijos en orden alfabético, las hojas dan 6 5 3 1 0 4 2, el arreglo de sufijos. Las flechas verdes son enlaces de sufijo, que usa Ukkonen.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#05-diagrama-2))

**Buscar** un patrón $P$ es caminar desde la raíz siguiendo las letras: $O(m)$ pasos (con alfabeto constante). Si se llega al final, las apariciones son las hojas del subárbol: $z$ de ellas. Con el mismo árbol se responden otras preguntas: la **subcadena repetida más larga** es el nodo interno más profundo (el de `banana` es `ana`), y con un árbol de dos textos pegados se halla la subcadena común más larga.

**Construcción.** Weiner (1973) dio el primer algoritmo lineal, McCreight (1976) uno que gastaba menos memoria, y Ukkonen (1995) uno **en línea** (*online*) que procesa el texto de izquierda a derecha, un carácter por vez, y en cada paso tiene un árbol correcto para el prefijo leído. Ukkonen es el más usado. En una sección se pueden dar sus cuatro ideas:

1. **Fases.** En la fase $i$ se agrega el carácter $T[i]$ a **todos** los sufijos del prefijo $T[1..i-1]$ (y se crea el sufijo vacío más $T[i]$). Hay tres reglas: (1) si el sufijo termina en una hoja, esa hoja crece con la nueva letra; (2) si termina en medio de una arista o en un nodo sin salida por $T[i]$, se parte la arista (si hace falta) y nace una hoja nueva; (3) si ya existe una salida por $T[i]$, no hay nada que hacer.
2. **Hojas abiertas.** La arista de una hoja termina en «el final actual del texto», un valor compartido por todas. Así la regla (1) no cuesta nada: todas las hojas crecen a la vez al avanzar $i$.
3. **Regla 3 corta la fase.** Si el sufijo $\alpha$ ya tenía una continuación por $T[i]$, también la tienen todos sus sufijos más cortos. La fase termina ahí y no se repite el trabajo: el algoritmo recuerda con un **contador** (`resto`) cuántos sufijos quedan por insertar y con un **punto activo** (nodo, arista, largo) dónde seguir.
4. **Enlaces de sufijo.** Cuando se crea un nodo interno que corresponde a una cadena $x\alpha$, se enlaza con el nodo (existente o por crear) de $\alpha$. La siguiente extensión de la misma fase se hace allí, en $O(1)$, en vez de volver a bajar desde la raíz.

*Diagrama: **Una fase de Ukkonen.** Flujo del bucle que procesa cada carácter: ① suma uno a `resto` (los sufijos pendientes), ② pregunta si el punto activo ya tiene salida por la letra. Si la tiene (verde), la regla 3 avanza el punto activo y la fase termina. Si no (naranja), la regla 2 parte la arista y crea la hoja, ⑤ enlaza el nodo nuevo con el anterior y baja `resto`, y ⑥ repite desde el punto activo movido por ⑦ mientras queden sufijos. A la derecha, qué pasa en la fase 7 de `banana$`.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#05-diagrama-6))

Con `banana$` las siete fases son estas:

| Fase | Letra | Qué ocurre |
|---|---|---|
| 1 | `b` | regla 2: hoja del sufijo 0 |
| 2 | `a` | las hojas crecen (regla 1); regla 2: hoja del sufijo 1 |
| 3 | `n` | regla 2: hoja del sufijo 2 |
| 4 | `a` | `a` ya sale de la raíz: regla 3, `resto` = 1 |
| 5 | `n` | `an` ya existe: regla 3, `resto` = 2 |
| 6 | `a` | `ana` ya existe: regla 3, `resto` = 3 |
| 7 | `$` | `resto` = 4: se parte tres veces (nodos `ana`, `na`, `a`, unidos por enlaces de sufijo) y nace la hoja de `$`: hojas de los sufijos 3, 4, 5 y 6 |

El costo total es $O(n)$ (con alfabeto constante; $O(n\log\sigma)$ en general): cada regla 2 crea una hoja y hay $n + 1$, la regla 3 corta cada fase y la regla 1 no cuesta nada. El descenso hasta el punto activo se amortiza con la profundidad del nodo activo, como en Aho-Corasick. Las situaciones borde, donde la mayoría de las implementaciones se equivocan, están en el artículo de Ukkonen y en el libro de Gusfield.

**El problema del árbol es la memoria.** Cada nodo guarda punteros, un enlace de sufijo y los límites de la arista: de 10 a 20 bytes por carácter. Para los $3{,}75 \cdot 10^{10}$ caracteres de la biblioteca serían entre 375 y 750 gigabytes. Hay una estructura mucho más compacta con casi las mismas respuestas.

## Arreglos de sufijos: construcción por duplicación de prefijos y SA-IS en tiempo lineal

> **Imagínalo así.** El índice alfabético al final de un libro: una lista de posiciones, ordenadas por la palabra que empieza ahí. Para buscar «tri» se abre el índice a la mitad, se ve si lo que sigue va antes o después, y se parte el índice como en una búsqueda binaria.

El **arreglo de sufijos** (*suffix array*, Manber y Myers, 1990) de $T$ es la lista $\text{SA}[0..n-1]$ de las posiciones iniciales de todos los sufijos, **en orden alfabético de sufijo**. Para `banana`, sus sufijos ordenados son `a`, `ana`, `anana`, `banana`, `na` y `nana`, y el arreglo es **5 3 1 0 4 2** (con `$` al final se agrega la posición 6, que va primero). Son las hojas del árbol de sufijos en orden: la misma información sin los punteros, en $n$ enteros de unos 4 o 5 bytes.

**Buscar** $P$ es una búsqueda binaria: se compara $P$ con el comienzo del sufijo $\text{SA}[\text{medio}]$ (hasta $m$ caracteres). Se hacen dos, para hallar la primera fila cuyo sufijo empieza con $P$ o más, y la primera que ya pasó de $P$; entre ambas, los $z$ sufijos que empiezan con $P$ ocupan filas **contiguas**. Costo: $O(m \log n + z)$. Es el laboratorio de esta sección: el texto es `FRASE`, de 47 caracteres, y cada búsqueda de «tri» hace 8 comparaciones de sufijos (la cota es $2\lceil\log_2(n+1)\rceil = 12$) en vez de 47.

**Construir.** Ordenar los sufijos con un ordenamiento común cuesta $O(n^2\log n)$ en el peor caso (cada comparación puede mirar $n$ caracteres, como en `aaaa…a`). Dos construcciones lo evitan.

**Duplicación de prefijos** (*prefix doubling*, Manber y Myers). Si ya se ordenaron los sufijos por sus primeros $k$ caracteres y se le da a cada uno un **rango** (los iguales comparten rango), los primeros $2k$ de $i$ son los $k$ de $i$ seguidos de los $k$ de $i + k$. El par $(\text{rango}[i], \text{rango}[i+k])$ ordena por $2k$ caracteres. Con $k = 1, 2, 4, \ldots$ bastan $\lceil\log_2 n\rceil$ rondas; ordenando los pares por residuos (*radix sort*) cada ronda cuesta $O(n)$ y el total es $O(n\log n)$. El script usa el `sort` de Python: $O(n\log^2 n)$.

**SA-IS** (*suffix array by induced sorting*, Nong, Zhang y Chan, 2009) logra $O(n)$; antes habían llegado los primeros algoritmos lineales sin árbol, de Kärkkäinen y Sanders (2003, el DC3) y de Ko y Aluru (2003). La idea es **ordenar poco y deducir el resto**:

1. Cada posición es de tipo **S** si su sufijo es menor que el siguiente y de tipo **L** si es mayor (se decide de derecha a izquierda; el `$` es S y, si $T[i] = T[i+1]$, $i$ hereda el tipo de $i+1$). Las posiciones **LMS** (*leftmost S*) son las S precedidas por una L; nunca son adyacentes, así que hay a lo sumo $n/2$.
2. Si se conoce el orden de los sufijos LMS, el de **todos los demás se induce** con dos barridos sobre el arreglo, dividido en **cubos** (*buckets*: el tramo de las posiciones que empiezan con cada letra). De izquierda a derecha, cada sufijo ya puesto en $j$ induce al sufijo $j - 1$ si es L, que va en el siguiente hueco libre de su cubo, desde el principio. De derecha a izquierda, llenando los cubos desde el final, se hace lo mismo con los S.
3. Para ordenar los LMS se induce una primera vez con ellos en cualquier orden, lo que ordena sus **subcadenas** (de un LMS al siguiente). Se nombran las distintas y queda una **cadena reducida** de a lo sumo $n/2$ símbolos: si los nombres son todos distintos, su orden es el de los LMS; si no, se resuelve la cadena reducida con SA-IS (recursión). Con los LMS ordenados se induce L y S otra vez.

Como la cadena reducida tiene a lo sumo la mitad del largo y los barridos son $O(n)$, $T(n) \le T(n/2) + O(n)$, que da $T(n) = O(n)$. Por qué la primera inducción ordena bien las subcadenas LMS es la parte técnica del artículo.

*Diagrama: **Dos construcciones para `banana$`.** Izquierda: los rangos tras ordenar por 1, 2 y 4 letras; a las 4 letras todos son distintos y el orden es el arreglo. Derecha: SA-IS. Los tipos son L S L S L L S, los LMS son las posiciones 1, 3 y 6 (naranja); se los pone al fondo de su cubo, se inducen las L y después las S, y las subcadenas LMS reciben los nombres 2, 1 y 0, todos distintos, así que no hay recursión.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#05-diagrama-3))

En la práctica se usan `libdivsufsort` (no es lineal en el peor caso, pero es muy rápida) o `libsais` (una implementación de SA-IS). Para los $3{,}75 \cdot 10^{10}$ caracteres de la biblioteca, un arreglo de sufijos con posiciones de 5 bytes ocuparía unos 190 gigabytes, **más** que el texto: de ahí viene la última sección.

> **Laboratorio interactivo: Construye el arreglo de sufijos de una frase y mira la búsqueda binaria de un patrón sobre él**
>
> El laboratorio abre con `FRASE` (47 caracteres) y el patrón «tri». El arreglo se ve completo, con el LCP (*longest common prefix*, prefijo común más largo) de cada fila (se explica en la sección siguiente). Pulsa «Paso» o «Iniciar»: las dos búsquedas binarias muestran el sufijo del medio que se compara, las filas descartadas en gris y, al final, las filas verdes con las apariciones (las posiciones 5, 29 y 41, en 8 comparaciones, contra 47 de recorrer todo). Prueba otros patrones («tigre», «gres», «a»), escribe tu propio texto o pulsa «banana» (arreglo 5 3 1 0 4 2).
>
> El arreglo de sufijos guarda las posiciones de todos los sufijos del texto en orden alfabético (el espacio va antes que las letras, y un sufijo que es prefijo de otro va antes). LCP (*longest common prefix*, prefijo común más largo) es el largo del prefijo que cada sufijo comparte con el de la fila de arriba. La búsqueda hace dos búsquedas binarias: la primera fila cuyo comienzo es ≥ patrón y la primera fila cuyo comienzo es > patrón; entre ambas están las apariciones. Los espacios se muestran como «·».
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#05-lab-1

## El arreglo LCP de Kasai y sus usos: la subcadena repetida más larga

El arreglo de sufijos agrupa los sufijos parecidos en filas vecinas. La tabla que mide cuánto se parecen es el **arreglo LCP**: $\text{LCP}[j]$ es el largo del prefijo común entre los sufijos de las filas $j-1$ y $j$ (con $\text{LCP}[0] = 0$). Para `banana`, $\text{LCP}$ = 0 1 3 0 0 2: `a` y `ana` comparten 1; `ana` y `anana`, 3 (`ana`); `na` y `nana`, 2. El prefijo común de dos filas cualesquiera es el **mínimo** del LCP entre ellas.

Calcularlo comparando filas vecinas sería $O(n^2)$ en el peor caso. **Kasai, Lee, Arimura, Arikawa y Park** (2001) lo hacen en $O(n)$ con una observación: se calcula en el orden **de las posiciones del texto** ($i = 0, 1, \ldots$) y no en el orden de los sufijos, y cada valor ayuda al siguiente.

**Teorema 5.2** (lema de Kasai). Si el sufijo $i$ comparte $h > 0$ caracteres con el sufijo anterior a él en el orden, entonces el sufijo $i + 1$ comparte al menos $h - 1$ caracteres con **su** anterior.

**Demostración · [Teorema 5.2](https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#c5-kasai).** Sea $j$ el sufijo que va justo antes de $i$ en el orden, con $T[j..] = c\alpha y\ldots$ y $T[i..] = c\alpha x\ldots$, $|c\alpha| = h$ y $y < x$ (o $T[j..]$ se agota antes), porque $T[j..] < T[i..]$. Quitando la primera letra $c$ a los dos, $T[j+1..] = \alpha y\ldots$ y $T[i+1..] = \alpha x\ldots$, y $T[j+1..] < T[i+1..]$. El sufijo anterior a $i + 1$ en el orden es igual o mayor que $T[j+1..]$ y menor que $T[i+1..]$: empieza con $\alpha$, que tiene $h - 1$ caracteres. $\blacksquare$

∎

El algoritmo guarda un contador $h$. Para $i = 0, \ldots, n-1$: busca el sufijo anterior en el orden ($j = \text{SA}[\text{rango}[i] - 1]$), **empieza a comparar desde $h$** (no desde 0), aumenta $h$ mientras coincidan los caracteres, anota $\text{LCP}[\text{rango}[i]] = h$ y baja $h$ en 1 para el siguiente.

**Costo.** $h$ nunca supera $n$, baja a lo sumo 1 por iteración (a lo sumo $n$ en total), y cada comparación exitosa lo sube en 1: hay a lo sumo $n + n$ subidas. El total es $O(n)$.

*Diagrama: **El LCP de Kasai.** Izquierda: por qué alcanza empezar en $h - 1$. Derecha: la traza sobre `banana`; las filas naranja ($i$ = 2 y 3) entran con $h$ = 2 y 1, así que se ahorran comparaciones. El LCP en orden de sufijo es 0 1 3 0 0 2.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#05-diagrama-4))

**Usos.** Con $\text{SA}$ y $\text{LCP}$ se obtiene casi todo lo del árbol de sufijos en menos memoria (Abouelhoda, Kurtz y Ohlebusch, 2004: el *arreglo de sufijos mejorado*):

- La **subcadena repetida más larga** es el máximo del LCP, y se lee del texto con la posición $\text{SA}[j]$ de esa fila. En `FRASE` el máximo es 6: `n trig`, de «traga**ban trig**o» y «u**n trig**al» (posiciones 27 y 39).
- El número de **subcadenas distintas** es $\frac{n(n+1)}{2} - \sum_j \text{LCP}[j]$, porque el sufijo de la fila $j$ aporta $n - \text{SA}[j]$ prefijos y $\text{LCP}[j]$ de ellos ya aparecieron en la fila anterior. Para `banana`, $21 - 6 = 15$; para `FRASE`, $1.128 - 80 = 1.048$.
- La **subcadena común más larga** de dos libros: se pegan con un separador, se ordenan los sufijos y se toma el mayor LCP entre filas vecinas que vienen de libros distintos. Es la forma exacta de lo que el [capítulo 3](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html) aproxima con MinHash.
- Con una estructura de **mínimos por rangos** (*range minimum query*, RMQ) se calcula el prefijo común de dos sufijos cualesquiera en $O(1)$, y la búsqueda baja a $O(m + \log n)$.

## La transformada de Burrows-Wheeler y el índice FM: buscar dentro del texto comprimido (la compresión está en Teoría de la información)

> **Imagínalo así.** Una caja de fichas, una por cada lugar del texto: a un lado, lo que viene **después**; al otro, lo que había **antes**. Se ordenan las fichas por lo que viene después y se lee solo la columna de lo que había antes. Las letras que se parecen terminan juntas, porque van seguidas de contextos parecidos: todas las «e» que anteceden a «th» quedan en el mismo tramo.

La **transformada de Burrows-Wheeler** (*Burrows-Wheeler transform*, BWT; Burrows y Wheeler, 1994) toma un texto $T$ con su `$` final, escribe todas sus **rotaciones**, las ordena y se queda con la **última columna** $L$. Como ordenar rotaciones es ordenar sufijos, sale directo del arreglo de sufijos: $L[j] = T[\text{SA}[j] - 1]$ (la letra anterior, y la última del texto cuando $\text{SA}[j] = 0$). Para `banana$` la BWT es `annb$aa`. Hace tres cosas útiles: es una permutación reversible del texto, pone juntas las letras que comparten contexto (por eso comprime bien, es el corazón de `bzip2` y se explica con `ABRACADABRA$` en [Diccionarios y contexto](https://aaramirez.github.io/teoria-de-la-informacion/07-diccionarios-y-contexto.html)) y, con unas tablas auxiliares, permite **buscar sin tener el texto**.

*Diagrama: **BWT, mapa LF (*last-to-first*, de la última columna a la primera) y búsqueda hacia atrás en `banana$`.** Izquierda: las rotaciones ordenadas, con la primera columna $F$ (azul) y la última $L$ (naranja, la BWT). Las flechas verdes unen cada letra de $L$ con la misma letra de $F$: la $k$-ésima «a» de $L$ con la $k$-ésima «a» de $F$. Derecha: buscar `ana` de derecha a izquierda reduce el rango de filas a $[1,4)$, $[5,7)$ y $[2,4)$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#05-diagrama-5))

**Es reversible.** El hecho clave es la propiedad primera-última: **la $k$-ésima aparición de una letra $c$ en $L$ es la $k$-ésima aparición de $c$ en $F$ (es la misma letra del texto)**. Las filas que empiezan con $c$ están ordenadas por lo que sigue a esa $c$. Si se toman las filas que **terminan** en $c$ y se rota cada una un lugar hacia la derecha, quedan filas $c\alpha$ que empiezan con $c$, y comparar $c\alpha$ con $c\beta$ es comparar $\alpha$ con $\beta$, que es como ya estaban ordenadas: el orden relativo se conserva. Con ese **mapa LF**, $\text{LF}(j) = C[L[j]] + \text{Occ}(L[j], j)$, donde $C[c]$ es cuántos caracteres de $T$ son menores que $c$ y $\text{Occ}(c, j)$ cuántas $c$ hay en $L[0..j-1]$, se recorre el texto **hacia atrás**: desde la fila 0 (la que empieza con `$`), $L[0]$ es la última letra del texto y $\text{LF}(0)$ es la fila de la letra anterior, y así hasta cerrar. En `banana$`: `a`, `n`, `a`, `n`, `a`, `b` y se lee `banana` al revés. Es el $O(n)$ de `bwt_inversa` en el script; el laboratorio muestra también la versión lenta (pegar la columna $L$ a la izquierda y reordenar, $n$ veces).

**Es un índice.** El **índice FM** (Ferragina y Manzini, 2000) guarda solo $L$ (comprimida), la tabla $C$ ($\sigma$ números) y una estructura para calcular $\text{Occ}(c, j)$ rápido (puntos de control cada cierto número de filas, o un *árbol de ondeletas* o *wavelet tree*). La **búsqueda hacia atrás** (*backward search*) de $P = p_1 \ldots p_m$ empieza con todas las filas, $[\text{lo}, \text{hi}) = [0, n)$, y para $i = m, m-1, \ldots, 1$:

$$
\text{lo} \leftarrow C[p_i] + \text{Occ}(p_i, \text{lo}), \qquad \text{hi} \leftarrow C[p_i] + \text{Occ}(p_i, \text{hi}).
$$

**Teorema 5.3** (la búsqueda hacia atrás). Después de procesar $p_i \ldots p_m$, las filas $[\text{lo}, \text{hi})$ son exactamente las de los sufijos que empiezan con $p_i \ldots p_m$.

**Demostración · [Teorema 5.3](https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#c5-fm-busqueda).** Por inducción sobre $i$. Al principio (cadena vacía) son todas las filas. Si $[\text{lo}, \text{hi})$ son las filas de los sufijos que empiezan con $X = p_{i+1}\ldots p_m$, los sufijos que empiezan con $cX$ ($c = p_i$) son los de la forma «una $c$ seguida de uno de esos sufijos». Cada fila $j$ de ese rango con $L[j] = c$ tiene, por la propiedad primera-última, su $c$ en la fila $\text{LF}(j)$ de $F$, y esa fila empieza con $cX$; las demás filas que empiezan con $cX$ no existen (toda ocurrencia de $cX$ tiene una $c$ delante de una $X$). Las $c$ de $L$ en $[\text{lo}, \text{hi})$ son consecutivas **entre las $c$ de $L$**: son la $(\text{Occ}(c,\text{lo})+1)$-ésima hasta la $\text{Occ}(c,\text{hi})$-ésima, y por la propiedad se transforman en las filas $C[c] + \text{Occ}(c,\text{lo})$ hasta $C[c] + \text{Occ}(c,\text{hi}) - 1$, contiguas porque en $F$ las $c$ ocupan un bloque que empieza en $C[c]$. $\blacksquare$

∎

Cada letra del patrón cuesta dos consultas de $\text{Occ}$: contar las apariciones de `ana` en `banana$` cuesta tres pasos sin mirar el texto (filas $[2, 4)$, es decir 2 apariciones). El número de apariciones es $\text{hi} - \text{lo}$ en tiempo $O(m)$ si $\text{Occ}$ es $O(1)$. Para saber **dónde** están se necesita $\text{SA}$, que ocupa mucho; en vez de guardarlo entero se guarda una de cada $s$ filas, y para una fila sin muestra se camina con $\text{LF}$ hacia atrás hasta caer en una fila muestreada: cada aparición cuesta $O(s)$ pasos. Con $L$ comprimida, el conjunto ocupa $nH_k(T) + o(n\log\sigma)$ bits (con $H_k$ la entropía de orden $k$, lo que mide cuánto se comprime el texto) más lo muestreado: **menos que el texto**, así que el índice puede reemplazarlo.

> **Laboratorio interactivo: La transformada de Burrows-Wheeler: rota, ordena, toma la última columna y deshaz la transformación paso a paso**
>
> Escribe una palabra (empieza con `banana`). El primer paso lista las rotaciones de la palabra con `$`; el segundo las ordena y colorea la primera columna ($F$) y la última ($L$, la BWT: `annb$aa`), con el arreglo de sufijos al lado. Los siguientes pasos deshacen la BWT: se pega la columna $L$ a la izquierda de lo que se tiene y se reordena, columna por columna, hasta recuperar la matriz y, en verde, la fila que termina en `$`: el texto. Con la matriz lista, escribe un patrón y mueve el deslizador de la derecha para ver la búsqueda hacia atrás, letra por letra, con los rangos de filas (`ana` da $[1, 4)$, $[5, 7)$, $[2
>
> Se le agrega «$», un símbolo menor que todos que marca el final. La BWT es la última columna (naranja) de la matriz de rotaciones ordenada; la primera columna (azul) es el texto ordenado. Para deshacerla solo se necesita esa última columna: se pega a la izquierda de lo que ya se tiene y se vuelve a ordenar, una vez por cada letra. La búsqueda hacia atrás usa solo las dos columnas (F y L): cada letra del patrón, leída de derecha a izquierda, reduce el rango de filas con la fórmula *C*[*c*] + Occ(*c*, fila).
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/05-algoritmos-de-cadenas.html#05-lab-2

### Práctica (en la terminal): Calcula el arreglo de sufijos, el LCP, la BWT y el índice FM de la frase, y búscala con Aho-Corasick

Usa la carpeta `avanzados` del capítulo 1 y su `biblioteca.py`. Activa el entorno si hace falta:

```
# Windows
cd $HOME\avanzados
.venv\Scripts\activate

# macOS y Linux
cd ~/avanzados
source .venv/bin/activate
```

Guarda este programa como `sufijos.py` en esa carpeta. Solo usa la biblioteca estándar de Python:

```
"""sufijos.py: Aho-Corasick, arreglo de sufijos, LCP de Kasai, transformada de Burrows-Wheeler e índice FM.

Uso: python sufijos.py
"""
from biblioteca import FRASE, PALABRA

class AhoCorasick:
    """Autómata de Aho-Corasick: un árbol de prefijos con enlaces de fallo y de salida."""

    def __init__(self, patrones):
        self.ir = [{}]          # ir[s][c] = estado siguiente (el árbol de prefijos)
        self.fallo = [0]        # fallo[s] = estado del sufijo propio más largo que es prefijo de algún patrón
        self.fin = [None]       # fin[s] = patrón que termina en s, si hay uno
        self.salida = [0]       # salida[s] = el fallo más cercano que cierra un patrón (enlace de salida), o 0
        for p in patrones:
            s = 0
            for c in p:
                if c not in self.ir[s]:
                    self.ir.append({})
                    self.fallo.append(0)
                    self.fin.append(None)
                    self.salida.append(0)
                    self.ir[s][c] = len(self.ir) - 1
                s = self.ir[s][c]
            self.fin[s] = p
        cola = list(self.ir[0].values())            # recorrido por niveles
        while cola:
            r = cola.pop(0)
            for c, s in self.ir[r].items():
                f = self.fallo[r]
                while f and c not in self.ir[f]:
                    f = self.fallo[f]
                self.fallo[s] = self.ir[f].get(c, 0) if self.ir[f].get(c, 0) != s else 0
                g = self.fallo[s]
                self.salida[s] = g if self.fin[g] else self.salida[g]
                cola.append(s)

    def buscar(self, texto):
        """Devuelve [(posición inicial, patrón)] de todas las apariciones, leyendo el texto una vez."""
        s, hallados = 0, []
        for i, c in enumerate(texto):
            while s and c not in self.ir[s]:
                s = self.fallo[s]                    # no se empieza de cero: se retrocede lo justo
            s = self.ir[s].get(c, 0)
            t = s if self.fin[s] else self.salida[s]
            while t:                                 # solo los estados que cierran un patrón: costo O(z)
                hallados.append((i - len(self.fin[t]) + 1, self.fin[t]))
                t = self.salida[t]
        return sorted(hallados)

def menor_primero(c):
    """Clave de orden de los caracteres: el centinela '$' es menor que todos."""
    return (c != "$", c)

def arreglo_sufijos(s):
    """Arreglo de sufijos por duplicación de prefijos (Manber y Myers): O(n log^2 n) con sort."""
    n = len(s)
    rango = [0 if c == "$" else ord(c) for c in s]      # '$' es el menor de todos
    sa = list(range(n))
    k = 1
    while True:
        clave = lambda i: (rango[i], rango[i + k] if i + k < n else -1)
        sa.sort(key=clave)
        nuevo = [0] * n
        for j in range(1, n):
            nuevo[sa[j]] = nuevo[sa[j - 1]] + (clave(sa[j]) != clave(sa[j - 1]))
        rango = nuevo
        if rango[sa[-1]] == n - 1:      # todos los rangos distintos: ya está ordenado
            return sa
        k *= 2

def lcp_kasai(s, sa):
    """lcp[j] = largo del prefijo común entre los sufijos sa[j-1] y sa[j] (lcp[0] = 0). O(n)."""
    n = len(s)
    rango = [0] * n
    for j, p in enumerate(sa):
        rango[p] = j
    lcp, h = [0] * n, 0
    for i in range(n):
        if rango[i] > 0:
            j = sa[rango[i] - 1]
            while i + h < n and j + h < n and s[i + h] == s[j + h]:
                h += 1
            lcp[rango[i]] = h
            if h > 0:
                h -= 1
        else:
            h = 0
    return lcp

def buscar(s, sa, patron):
    """Posiciones donde aparece el patrón: dos búsquedas binarias sobre el arreglo de sufijos."""
    m = len(patron)

    def prefijo(j):                       # los m primeros caracteres del sufijo de la fila j
        return s[sa[j]:sa[j] + m]

    lo, hi = 0, len(sa)                   # primera fila cuyo prefijo es >= patron
    while lo < hi:
        mid = (lo + hi) // 2
        if prefijo(mid) < patron:
            lo = mid + 1
        else:
            hi = mid
    primera, hi = lo, len(sa)             # primera fila cuyo prefijo es > patron
    while lo < hi:
        mid = (lo + hi) // 2
        if prefijo(mid) <= patron:
            lo = mid + 1
        else:
            hi = mid
    return sorted(sa[primera:lo])

def bwt(s):
    """Transformada de Burrows-Wheeler de s + '$' a partir del arreglo de sufijos."""
    t = s + "$"
    sa = arreglo_sufijos(t)
    return "".join(t[p - 1] for p in sa), sa      # t[-1] = '$' cuando p = 0

def bwt_inversa(L):
    """Deshace la BWT con el mapa LF: O(n)."""
    n = len(L)
    primeras = sorted(range(n), key=lambda i: (menor_primero(L[i]), i))   # fila de F -> fila de L del mismo carácter
    lf = [0] * n
    for fila_f, fila_l in enumerate(primeras):
        lf[fila_l] = fila_f
    fila, salida = 0, []                                      # la fila 0 empieza con '$'
    for _ in range(n):
        salida.append(L[fila])
        fila = lf[fila]
    return "".join(reversed(salida))[1:]                      # sin el '$' del principio

class IndiceFM:
    def __init__(self, s):
        self.L, self.sa = bwt(s)
        n = len(self.L)
        alfabeto = sorted(set(self.L), key=menor_primero)
        self.C = {}                                  # C[c] = cuántos caracteres de L son menores que c
        total = 0
        for c in alfabeto:
            self.C[c] = total
            total += self.L.count(c)
        self.occ = {c: [0] * (n + 1) for c in alfabeto}   # occ[c][i] = veces que c aparece en L[:i]
        for i, ch in enumerate(self.L):
            for c in alfabeto:
                self.occ[c][i + 1] = self.occ[c][i] + (ch == c)

    def contar(self, patron):
        """Búsqueda hacia atrás: devuelve las filas [lo, hi) del arreglo de sufijos que empiezan con el patrón."""
        lo, hi = 0, len(self.L)
        for c in reversed(patron):
            if c not in self.C:
                return 0, 0
            lo = self.C[c] + self.occ[c][lo]
            hi = self.C[c] + self.occ[c][hi]
            if lo >= hi:
                return 0, 0
        return lo, hi

    def posiciones(self, patron):
        lo, hi = self.contar(patron)
        return sorted(self.sa[lo:hi])

if __name__ == "__main__":
    ac = AhoCorasick(["tigres", "gres", "igo"])
    print("Aho-Corasick: estados", len(ac.ir), " apariciones en la frase:", ac.buscar(FRASE))
    for texto in (PALABRA, FRASE):
        t = texto
        sa = arreglo_sufijos(t)
        lcp = lcp_kasai(t, sa)
        print(f"\nTexto: {texto!r} ({len(texto)} caracteres)")
        print("Arreglo de sufijos:", " ".join(map(str, sa)))
        print("LCP:               ", " ".join(map(str, lcp)))
        j = max(range(len(lcp)), key=lambda x: lcp[x])
        print(f"Subcadena repetida más larga: {t[sa[j]:sa[j] + lcp[j]]!r} (largo {lcp[j]})")
        n = len(t)
        print("Subcadenas distintas:", n * (n + 1) // 2 - sum(lcp))
        L, _ = bwt(texto)
        print("BWT:", L, " inversa:", bwt_inversa(L) == texto)

    fm = IndiceFM(FRASE)
    for patron in ("tr", "tri", "tigre", "trigo", "gres", "xyz"):
        lo, hi = fm.contar(patron)
        print(f"{patron!r}: {hi - lo} veces, filas [{lo}, {hi}), posiciones {fm.posiciones(patron)}",
              "| arreglo de sufijos:", buscar(FRASE, arreglo_sufijos(FRASE), patron))
```

Y ejecútalo:

```
# Windows
py sufijos.py

# macOS y Linux
python3 sufijos.py
```

**Qué observar:** Aho-Corasick usa 14 estados y anuncia `[(13, 'tigres'), (15, 'gres'), (31, 'igo')]` leyendo la frase una vez. Para `banana` (sin `$`) el arreglo de sufijos es `5 3 1 0 4 2`, el LCP `0 1 3 0 0 2`, la subcadena repetida más larga `'ana'` (largo 3) y hay 15 subcadenas distintas; su BWT (con `$`) es `annb$aa` y la inversa recupera el texto. Para la frase el LCP máximo es 6 y la subcadena repetida más larga, `'n trig'`; hay 1.048 subcadenas distintas. El índice FM encuentra `'tr'` 5 veces (posiciones 0, 5, 20, 29 y 41), `'tri'` 3 veces, `'tigre'`, `'trigo'` y `'gres'` una vez cada una y `'xyz'` ninguna, y la búsqueda binaria sobre el arreglo de sufijos da **las mismas posiciones**: dos estructuras distintas, una respuesta.

> **En la práctica.** El FM-index es el motor de los **alineadores de genomas**: Bowtie (Langmead y otros, 2009) y BWA (Li y Durbin, 2009) buscan millones de fragmentos de ADN (*DNA*, ácido desoxirribonucleico) en un genoma de unos $3 \cdot 10^9$ letras con un índice de pocos gigabytes. Los arreglos de sufijos con LCP son la herramienta estándar para hallar repeticiones en colecciones de texto, de código o de secuencias, y Aho-Corasick sigue siendo la respuesta para una **lista** fija de patrones (antivirus, detección de intrusos, filtros). Para Biblioteca Ejemplo, una arquitectura realista sería un índice FM por colección para buscar frases sobre los 75.000 libros, una tabla de LCP para señalar las copias largas entre ediciones, Aho-Corasick para etiquetar nombres propios en los libros nuevos y MinHash ([capítulo 3](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html)) para decidir si dos libros son casi la misma obra.

## La idea clave

Un texto que se va a consultar muchas veces vale la pena **ordenarlo una vez**: ordenar todos los sufijos convierte cualquier búsqueda en dos búsquedas binarias. Todo lo demás son variantes: el árbol de sufijos es el mismo orden con punteros; el LCP mide cuánto se parecen los vecinos; SA-IS lo calcula en tiempo lineal ordenando solo la mitad; la BWT es el mismo orden leído por la letra de atrás, y con ella el índice FM cabe en menos memoria que el texto. El [capítulo 6](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html) cambia de tema, a asignar libros a servidores, pero conserva la técnica del capítulo: reducir un problema nuevo a una estructura que ya se sabe usar.

## Pruébate

### Pruébate

- **¿Por qué buscar $k$ patrones con KMP $k$ veces cuesta más que Aho-Corasick, y qué hace el enlace de fallo cuando la letra siguiente no continúa ningún patrón?**
  Respuesta: KMP lee el texto $k$ veces ($O(k(n+m))$); Aho-Corasick, una ($O(n + m + z)$). El enlace de fallo lleva al estado del sufijo más largo de lo leído que todavía es prefijo de algún patrón, sin volver a empezar y sin releer letras del texto.
- **¿Por qué el recorrido de Aho-Corasick es $O(n)$ aunque un solo carácter pueda disparar varios fallos seguidos?**
  Respuesta: La profundidad del estado sube a lo sumo 1 por carácter y cada fallo la baja al menos 1. Como no puede quedar negativa, los fallos no superan las subidas: $n$ en total.
- **El arreglo de sufijos de `mississippi` empieza por las posiciones del `i` final. ¿Cuántos sufijos hay, cuál es la primera fila y cuántas comparaciones de sufijos hace como máximo la búsqueda binaria de un patrón?**
  Respuesta: Hay 11 sufijos; el primero en orden alfabético es `i` (posición 10). Cada una de las dos búsquedas hace a lo sumo $\lceil\log_2 12\rceil = 4$ comparaciones de sufijo.
- **Para `banana`, ¿cuántas subcadenas distintas hay y cómo se saca el número del LCP?**
  Respuesta: 15. La fórmula es $\frac{n(n+1)}{2} - \sum \text{LCP} = 21 - (0+1+3+0+0+2) = 15$.
- **En el algoritmo de Kasai, $h$ baja a lo sumo 1 por iteración. ¿Por qué eso garantiza $O(n)$?**
  Respuesta: $h$ está entre 0 y $n$. Si baja a lo sumo $n$ veces en total y cada paso de comparación lo sube en 1, el número de pasos es a lo sumo (lo que sube) = (lo que baja) + $h_{final}$ − $h_{inicial}$ $\le 2n$.
- **Con la BWT `annb$aa`, ¿qué filas ocupan las `a` y cuál es la primera fila de la letra `n` en $F$?**
  Respuesta: $F$ = `$aaabnn`; las `a` ocupan las filas 1 a 3 y la primera `n` está en la fila 5: $C[\texttt{a}] = 1$ y $C[\texttt{n}] = 5$.
- **Con la BWT `annb$aa`, ¿qué rango de filas devuelve la búsqueda hacia atrás de `an`?**
  Respuesta: Empieza en $[0,7)$; la `n` da $[5,7)$; la `a` da $[1+\text{Occ}(a,5),\,1+\text{Occ}(a,7)) = [2,4)$, con $\text{Occ}(a,5)=1$ y $\text{Occ}(a,7)=3$: 2 apariciones, en las posiciones 3 y 1.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Un **árbol de ondeletas** (*wavelet tree*) permite calcular $\text{Occ}(c, j)$ sobre la BWT en $O(\log\sigma)$ con $n\log\sigma$ bits. ¿Cómo funciona?
   Pista: busca «wavelet tree rank select Grossi Gupta Vitter».
2. Para colecciones muy repetitivas (muchas versiones de un mismo libro), la BWT tiene pocas corridas de letras iguales. ¿Qué es el **r-index** y cómo explota eso?
   Pista: busca «r-index run-length BWT Gagie Navarro Prezza».
3. El algoritmo **DC3** de Kärkkäinen y Sanders construye el arreglo de sufijos en tiempo lineal con otra idea distinta de SA-IS. ¿Cuál?
   Pista: busca «DC3 skew algorithm suffix array difference cover».
4. `bzip2` aplica a la BWT un paso de **mover al frente** (*move-to-front*) antes de Huffman. ¿Para qué sirve, y por qué es útil que la BWT agrupe letras iguales?
   Pista: busca «bzip2 move-to-front Burrows-Wheeler».
5. La subcadena común más larga de **dos** libros sale del LCP entre filas vecinas de libros distintos. ¿Cómo se halla la subcadena más larga que aparece en al menos $k$ de $D$ libros?
   Pista: busca «longest substring common to k strings suffix array sliding window».

## Para saber más

### Para saber más

- [Ukkonen, «On-line construction of suffix trees» (1995)](https://www.cs.helsinki.fi/u/ukkonen/SuffixT1withFigs.pdf) · el artículo original de Algorithmica, con las reglas y los enlaces de sufijo, en inglés
- [Ferragina y Manzini, «Opportunistic data structures with applications» (2000)](https://people.unipmn.it/manzini/papers/focs00draft.pdf) · el índice FM, en inglés
- [Langmead y otros, «Ultrafast and memory-efficient alignment of short DNA sequences to the human genome» (2009)](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2009-10-3-r25) · Bowtie: el índice FM en bioinformática, en inglés
- [Arreglo de sufijos con C++ (cp-algorithms)](https://cp-algorithms.com/string/suffix-array.html) · duplicación de prefijos con orden por residuos, con código, en inglés
- [Algoritmo de Aho-Corasick (Wikipedia)](https://en.wikipedia.org/wiki/Aho%E2%80%93Corasick_algorithm) · construcción, enlaces de salida y usos, en inglés
- [Arreglo de sufijos (Wikipedia)](https://en.wikipedia.org/wiki/Suffix_array) · construcción, LCP y búsqueda, en inglés
- [Índice FM (Wikipedia)](https://en.wikipedia.org/wiki/FM-index) · la búsqueda hacia atrás y los índices comprimidos, en inglés
- [Búsqueda en cadenas (curso de Algoritmos)](https://aaramirez.github.io/algoritmos/13-busqueda-en-cadenas.html) · KMP, Rabin-Karp y Boyer-Moore
