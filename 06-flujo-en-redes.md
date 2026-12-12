---
titulo: "Flujo en redes"
curso: "Algoritmos avanzados"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Flujo en redes

*Biblioteca Ejemplo guarda cada libro en dos servidores, pero no todos los servidores pueden guardar todos los libros: hay licencias, hay capacidad. ¿Caben todas las réplicas? Este capítulo convierte esa pregunta en un flujo que corre por una red, demuestra que el mayor flujo posible es igual al menor corte de la red, construye los algoritmos que lo calculan (Ford-Fulkerson, Edmonds-Karp, Dinic) y los usa para emparejar, asignar y abaratar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html.

El material de Computación está en proceso de curado: puede tener errores.

## Redes, capacidades y flujos

Biblioteca Ejemplo guarda cada libro en dos servidores para que una falla no lo deje inaccesible. Cinco libros (`L1` a `L5`) piden dos réplicas cada uno, cuatro servidores (`s1` a `s4`) tienen espacio para 3, 1, 3 y 4 réplicas, y las licencias limitan dónde puede vivir cada libro. ¿Caben las diez réplicas? Es una pregunta de ingeniería y a la vez un problema de tuberías: algo (réplicas) sale de un origen, pasa por canales con capacidad limitada y llega a un destino. Ese modelo se llama flujo en redes, y es uno de los más reusables de todo el curso.

Una **red de flujo** (*flow network*) es un grafo dirigido $G = (V, E)$ con una función de **capacidad** (*capacity*) $c : E \to \mathbb{R}_{\ge 0}$ y dos nodos especiales: la **fuente** (*source*) $s$, de donde sale todo, y el **sumidero** (*sink*) $t$, adonde todo llega. Un **flujo** (*flow*) es una función $f : E \to \mathbb{R}_{\ge 0}$ que cumple dos reglas:

1. **Capacidad:** $0 \le f(u,v) \le c(u,v)$ en cada arista: por un canal no pasa más de lo que cabe.
2. **Conservación** (*flow conservation*): en cada nodo $v$ distinto de $s$ y de $t$, lo que entra es igual a lo que sale, $\sum_{u} f(u,v) = \sum_{w} f(v,w)$: los nodos intermedios no almacenan ni inventan nada.

El **valor** del flujo, $|f|$, es lo neto que sale de la fuente: $|f| = \sum_{v} f(s,v) - \sum_{u} f(u,s)$. El problema del **flujo máximo** (*maximum flow*) pide el flujo de mayor valor.

> **Imagínalo así.** Una red de tuberías de agua. La fuente es el depósito, el sumidero es la ciudad, y cada tubo tiene un diámetro máximo (su capacidad). En cada empalme, el agua que entra es la que sale: no se acumula ni se pierde. Para saber cuánta agua llega a la ciudad como máximo no basta mirar los tubos más angostos uno por uno: hay que ver cuáles forman, juntos, la garganta de toda la red.

La figura muestra una red de seis nodos con un flujo de valor 19. Mira el nodo `d`: entran 6 (desde `a`) y 9 (desde `b`), salen 10 (hacia `t`) y 5 (hacia `c`). Seis más nueve son quince; diez más cinco son quince.

*Diagrama: **Una red con su flujo.** Cada arista lleva escrito flujo / capacidad. Las aristas llenas (flujo igual a capacidad) van en naranja. La conservación se cumple en cada nodo intermedio: en `d` entran 15 y salen 15. El valor del flujo es lo que sale de `s`: 10 + 9 = 19.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#06-diagrama-1))

Dos detalles de modelado. Si hay varias fuentes o varios sumideros, se agrega una **superfuente** (*super-source*) conectada a todas las fuentes con capacidad infinita (y lo mismo con un supersumidero, *super-sink*): sigue siendo una red con una fuente y un sumidero. Y si dos nodos tienen aristas en ambos sentidos, se acepta, pero al escribir la red residual conviene tratarlas como aristas distintas. Cómo se modelan problemas de transporte con costos y demandas (el uso empresarial del flujo) está en [Investigación de operaciones, capítulo 8](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html); aquí interesa el algoritmo y su análisis.

Un hecho se usará varias veces. Un **corte** (*cut*) es una partición $V = S \cup T$ de los nodos con $s \in S$ y $t \in T$; su **capacidad** es la de las aristas que van de $S$ a $T$, $c(S,T) = \sum_{u \in S,\, v \in T} c(u,v)$. Todo lo que sale de la fuente tiene que cruzar el corte, así que el valor de cualquier flujo es el flujo neto que cruza cualquier corte:

**Teorema 6.1** (el flujo neto a través de un corte es el valor del flujo). Para todo flujo $f$ y todo corte $(S,T)$: $|f| = f(S,T) - f(T,S)$, donde $f(S,T) = \sum_{u \in S,\, v \in T} f(u,v)$.

**Demostración · [Teorema 6.1](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#a6-neto).** Suma la conservación sobre todos los nodos $v \in S \setminus \{s\}$: para cada uno, (salida) $-$ (entrada) $= 0$. La suma de (salida $-$ entrada) sobre todos los nodos de $S$ es $|f|$, porque el único nodo que no vale 0 es $s$. Por otro lado, esa misma suma se puede reorganizar por aristas: una arista con los dos extremos en $S$ suma $+f$ en el nodo de donde sale y $-f$ en el nodo adonde llega, y se cancela. Solo sobreviven las aristas que cruzan el corte: las que salen de $S$ suman $+f$ y las que entran, $-f$. Entonces $|f| = f(S,T) - f(T,S)$.

∎

Como $0 \le f \le c$, de ahí sale la **dualidad débil** del flujo: $|f| = f(S,T) - f(T,S) \le f(S,T) \le c(S,T)$. Ningún flujo puede superar la capacidad de ningún corte. Si se encuentra un flujo y un corte del mismo valor, los dos son óptimos. La tercera sección demuestra que siempre existen.

## La red residual y los caminos de aumento: Ford-Fulkerson

¿Cómo se construye un flujo grande? La idea ingenua es voraz: buscar un camino de $s$ a $t$ con capacidad libre y empujar por él todo lo que quepa, y repetir. Falla: puede quedar atascado en un flujo que no es máximo, porque una decisión anterior bloqueó un camino mejor. En la red del capítulo, empujar primero por $s \to a \to b \to d \to c \to t$ gasta capacidad que luego haría falta en otras partes.

La corrección es dejar que el algoritmo **deshaga** decisiones. La **red residual** (*residual network*) $G_f$ de un flujo $f$ dice dónde todavía se puede mover algo. Para cada arista $(u,v)$ con capacidad $c$ y flujo $f$:

- una arista **hacia adelante** $(u,v)$ con capacidad residual $c - f$: lo que aún cabe;
- una arista **de vuelta** $(v,u)$ con capacidad residual $f$: lo que se puede devolver. Empujar por ella es deshacer flujo.

Un **camino de aumento** (*augmenting path*) es un camino de $s$ a $t$ en $G_f$. Su **cuello de botella** (*bottleneck*) es la menor capacidad residual del camino, y se empuja esa cantidad: se suma en las aristas hacia adelante y se resta en las de vuelta. El algoritmo de **Ford-Fulkerson** (Ford y Fulkerson, 1956) es:

```
flujo f = 0 en todas las aristas
mientras exista un camino P de s a t en la red residual G_f:
    b = menor capacidad residual de P          (el cuello de botella)
    para cada arista de P:  si es de ida, f += b;  si es de vuelta, f -= b
devolver f
```

La figura muestra el mecanismo en una red mínima de cuatro nodos. A la izquierda, un primer camino $s \to a \to b \to t$ empuja una unidad por la arista central. En la red residual (centro) aparece la arista de vuelta $b \to a$ de capacidad 1, y el camino $s \to b \to a \to t$ la usa: la unidad de la arista central se devuelve y se reparte mejor. A la derecha está el flujo final, de valor 6, con la arista central en cero.

*Diagrama: **La red residual y las aristas de vuelta.** Primero un flujo de valor 1 por `s–a–b–t`. Segundo, su red residual: las aristas naranja son el camino de aumento `s–b–a–t`, que usa la vuelta `b→a` para deshacer la unidad de la arista central. Tercero, el flujo final de valor 6. Lo que se empujó mal se corrige sin empezar de nuevo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#06-diagrama-2))

> **Laboratorio interactivo: Ford-Fulkerson paso a paso: elige el camino de aumento, mira la red residual y el corte mínimo al final**
>
> El laboratorio muestra la red del capítulo con su flujo a la izquierda y su red residual a la derecha (las aristas de vuelta, punteadas). Con «Paso» el algoritmo empuja un camino; con «Yo elijo» escoges tú, de la lista de todos los caminos de aumento, y con las otras estrategias lo elige el programa. Al terminar, los nodos que aún se alcanzan desde `s` (naranja) son el lado de la fuente del corte mínimo, y su capacidad es igual al flujo. Cambia a «El caso malo» y a la estrategia de cuello más estrecho, y sube M: el número de pasos crece con M, no con el tamaño de la red.
>
> Naranja continuo en la red residual: el camino que el siguiente paso usaría. Una arista punteada es la «vuelta» de una arista con flujo: usarla deshace flujo. Al final, los nodos que todavía se alcanzan desde la fuente forman el lado S del corte mínimo (en naranja).
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#06-lab-1

¿Cuánto cuesta? Si las capacidades son enteras, cada camino de aumento sube el flujo al menos en 1 y el flujo máximo $|f^*|$ es finito, así que hay a lo más $|f^*|$ aumentos. Cada uno cuesta $O(E)$ (una búsqueda en el grafo residual), de modo que el total es $O(E \cdot |f^*|)$. Es **pseudopolinomial** (*pseudo-polynomial*): depende del *valor* de las capacidades, no solo de cuántos números hay. Con capacidades irracionales es peor: Ford y Fulkerson mostraron un ejemplo en que, con una mala elección de caminos, el algoritmo ni siquiera converge al flujo máximo. De la integridad sale algo útil: **si todas las capacidades son enteras, hay un flujo máximo con valores enteros** (cada aumento suma o resta un entero). Esa propiedad es la que hace que el flujo resuelva problemas de asignación, donde no se puede enviar «media réplica».

## El teorema de flujo máximo y corte mínimo, con la demostración

El algoritmo se detiene cuando no queda camino de aumento. ¿Por qué ese flujo es el máximo? Porque el momento en que se detiene produce un corte que lo certifica.

**Teorema 6.2** (flujo máximo = corte mínimo (Ford y Fulkerson, 1956)). Para una red de flujo, estas tres afirmaciones son equivalentes: (1) $f$ es un flujo máximo; (2) la red residual $G_f$ no tiene camino de aumento; (3) $|f| = c(S,T)$ para algún corte $(S,T)$. En particular, el valor del flujo máximo es igual a la capacidad del corte mínimo.

**Demostración · [Teorema 6.2](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#a6-maxflow).** **(1) ⇒ (2).** Si hubiera un camino de aumento, empujar su cuello de botella daría un flujo de mayor valor; entonces $f$ no sería máximo.

**(2) ⇒ (3).** Sea $S$ el conjunto de nodos alcanzables desde $s$ en $G_f$ y $T = V \setminus S$. Como no hay camino de aumento, $t \in T$ y $(S,T)$ es un corte. Toda arista $(u,v)$ con $u \in S$ y $v \in T$ está llena, $f(u,v) = c(u,v)$: si no, $v$ sería alcanzable por la arista hacia adelante. Toda arista $(v,u)$ con $v \in T$ y $u \in S$ está vacía, $f(v,u) = 0$: si no, $v$ sería alcanzable por su arista de vuelta. Por el teorema del flujo neto, $|f| = f(S,T) - f(T,S) = c(S,T) - 0$.

**(3) ⇒ (1).** Por la dualidad débil, todo flujo $f'$ cumple $|f'| \le c(S,T) = |f|$. Entonces $f$ es máximo.

∎

La demostración no solo prueba un teorema: es un algoritmo para encontrar el corte. Al terminar Ford-Fulkerson, los nodos alcanzables desde $s$ en la red residual son el lado $S$ de un corte mínimo. La figura lo muestra sobre la red del capítulo: $S = \{s, b\}$; las dos aristas que lo cruzan, $s \to a$ (10) y $b \to d$ (9), están llenas, y la única arista que va de $T$ a $S$, $a \to b$, lleva flujo 0. La capacidad del corte, 19, es igual al valor del flujo.

*Diagrama: **El corte que certifica.** El lado $S = \{s, b\}$ (naranja) es lo que se alcanza desde la fuente en la red residual final. Sus aristas salientes están llenas y la entrante está vacía, así que el flujo 19 es igual a la capacidad del corte, y ningún flujo puede ser mayor.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#06-diagrama-3))

Dos consecuencias. La primera: el algoritmo entrega, junto con el flujo, un **certificado** de que no se puede más, que cualquiera verifica sin repetir el cálculo. La segunda: el teorema es el modelo de todo lo que sigue en el curso, una cota inferior calculable que coincide con el óptimo. Cuando la cota y el valor coinciden, termina la discusión. El [capítulo 7](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html) lo reescribe como un par de programas lineales duales; el [capítulo 8](https://aaramirez.github.io/algoritmos-avanzados/08-algoritmos-de-aproximacion.html) lo usa cuando no coinciden.

## Edmonds-Karp y Dinic: cotas polinomiales

El tiempo de Ford-Fulkerson depende de qué camino se elija. La figura muestra el peor caso: una red de cuatro nodos con capacidades de 1.000 y una arista central de 1. Si cada camino de aumento pasa por la arista central, alternando $s \to a \to b \to t$ y $s \to b \to a \to t$, cada uno empuja una sola unidad y hacen falta 2.000 pasos para un flujo de 2.000. Con los caminos $s \to a \to t$ y $s \to b \to t$ bastan dos.

*Diagrama: **El costo de elegir mal.** Con mala suerte, cada camino pasa por la arista central y empuja una unidad: 2.000 pasos. Con el camino más corto en número de aristas, solo dos pasos de 1.000. El primer número depende de la capacidad; el segundo, no.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#06-diagrama-4))

**Edmonds-Karp** (Edmonds y Karp, 1972) agrega una sola regla: en cada paso se elige el camino de aumento **con menos aristas**, que se encuentra con una **BFS** (*breadth-first search*, búsqueda en anchura). Con esa regla el número de aumentos ya no depende de las capacidades.

**Teorema 6.3** (Edmonds-Karp hace $O(VE)$ aumentos y corre en $O(VE^2)$). Si cada camino de aumento es uno de menor número de aristas, el algoritmo hace a lo más $VE$ aumentos, y como cada uno cuesta $O(E)$, el tiempo total es $O(VE^2)$, con cualquier capacidad real.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#a6-ek).** Sea $\delta_f(s,v)$ la distancia (en número de aristas) de $s$ a $v$ en $G_f$.

**Lema: las distancias nunca bajan.** Si se hace un aumento por un camino más corto de $f$ a $f'$, entonces $\delta_{f'}(s,v) \ge \delta_f(s,v)$ para todo $v$. Supón que no y toma el nodo $v$ de menor $\delta_{f'}(s,v)$ que viola el lema, y sea $(u,v)$ la última arista de un camino más corto de $s$ a $v$ en $G_{f'}$. Como $u$ está una unidad más cerca de $s$ y no viola el lema, $\delta_f(s,u) \le \delta_{f'}(s,u)$. Si $(u,v)$ estuviera en $G_f$, tendríamos $\delta_f(s,v) \le \delta_f(s,u) + 1 \le \delta_{f'}(s,u) + 1 = \delta_{f'}(s,v)$, una contradicción con la violación. Entonces $(u,v)$ no estaba en $G_f$ y apareció en $G_{f'}$: el aumento empujó flujo por $(v,u)$, que está en el camino más corto de $f$. Por tanto $\delta_f(s,v) = \delta_f(s,u) - 1 \le \delta_{f'}(s,u) - 1 = \delta_{f'}(s,v) - 2$, otra contradicción.

**Cada arista es crítica pocas veces.** En un aumento, una arista es **crítica** si es la de menor capacidad residual del camino: desaparece de la red residual. Sea $(u,v)$ crítica en $G_f$: $\delta_f(s,v) = \delta_f(s,u) + 1$. Para que vuelva a ser crítica, primero debe reaparecer, y eso ocurre solo si un aumento posterior empuja por $(v,u)$; en ese momento, $\delta_{f'}(s,u) = \delta_{f'}(s,v) + 1$. Por el lema, $\delta_{f'}(s,v) \ge \delta_f(s,v)$, así que $\delta_{f'}(s,u) = \delta_{f'}(s,v) + 1 \ge \delta_f(s,v) + 1 = \delta_f(s,u) + 2$. Cada vez que la arista es crítica, la distancia de $s$ a $u$ sube al menos 2, y no puede pasar de $V - 2$. Luego la arista es crítica a lo más $V/2$ veces.

**Total.** La red residual tiene a lo más $2E$ aristas (cada arista original y su vuelta), cada una crítica a lo más $V/2$ veces, y cada aumento tiene al menos una arista crítica: a lo más $VE$ aumentos. Cada aumento cuesta $O(E)$: el total es $O(VE^2)$.

∎

**Dinic** (Dinic, 1970) hace más trabajo por búsqueda. En cada **fase**, una BFS desde $s$ asigna a cada nodo su nivel (la distancia) y se queda con el **grafo de niveles** (*level graph*): solo las aristas residuales que suben exactamente un nivel. Dentro de él se busca un **flujo bloqueante** (*blocking flow*): uno al que no se le puede agregar ningún camino de $s$ a $t$ del grafo de niveles, y se hace con una **DFS** (*depth-first search*, búsqueda en profundidad) que descarta las aristas ya agotadas, en $O(VE)$. Después de cada fase, la distancia de $s$ a $t$ en la red residual crece al menos en uno, así que hay a lo más $V - 1$ fases. El total es $O(V^2 E)$. Es mejor en el peor caso y mucho más rápido en la práctica, porque cada fase empuja muchos caminos a la vez. En redes con capacidades unitarias baja a $O(E \cdot \min(V^{2/3}, E^{1/2}))$. La figura lo muestra sobre la red del capítulo: partiendo de flujo cero, la primera fase mide 3 niveles y empuja 14 de golpe; la segunda mide 4 y empuja los 5 que faltan.

*Diagrama: **Dinic en dos fases.** Arriba, la red del capítulo con flujo 0: la BFS da los niveles, el grafo de niveles descarta las aristas entre nodos del mismo nivel (grises, punteadas) y el flujo bloqueante empuja 4 + 6 + 4 = 14 (cada arista, flujo/capacidad; naranja si queda llena). Abajo, la red residual: la distancia sube a 4, el grafo de niveles es una cadena y el flujo bloqueante empuja 5, hasta 19. Una tercera BFS ya no llega a `t`.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#06-diagrama-7))

Hoy el problema está casi cerrado en teoría: en 2022, Chen, Kyng, Liu, Peng, Probst Gutenberg y Sachdeva dieron un algoritmo de tiempo casi lineal, $E^{1+o(1)}$, para el flujo máximo y el de costo mínimo, con métodos de optimización continua. En la práctica se usa Dinic o variantes de empuje y reetiquetado (*push-relabel*), que nacen de una idea distinta.

## Emparejamiento bipartito y Hopcroft-Karp

Un grafo es **bipartito** (*bipartite*) si sus nodos se dividen en dos grupos y todas las aristas van de un grupo al otro. Un **emparejamiento** (*matching*) es un conjunto de aristas sin nodos en común. Cuatro libros y cuatro servidores, donde cada libro admite ciertos servidores y cada servidor guarda una réplica: el emparejamiento máximo dice cuántos libros se pueden ubicar.

La reducción a flujo es inmediata. Se agrega una fuente conectada a todos los libros y un sumidero al que llegan todos los servidores, con capacidad 1 en todas las aristas. Un flujo entero es un emparejamiento, porque cada libro tiene a lo más una unidad de entrada y cada servidor, a lo más una de salida; y el flujo máximo es el emparejamiento máximo. La integridad del flujo da la garantía de que no aparecen «medios libros».

En términos del grafo original, un camino de aumento tiene forma conocida. Un **camino alternante** (*alternating path*) alterna aristas fuera y dentro del emparejamiento; si empieza y termina en nodos libres, es un **camino de aumento**, y al invertirlo el emparejamiento crece en uno. En la figura, el emparejamiento voraz deja libres a `L2` y `s4`, y el camino $L_2, s_1, L_1, s_2, L_3, s_3, L_4, s_4$ lo aumenta de 3 a 4.

*Diagrama: **Emparejamiento como flujo.** A la izquierda, el emparejamiento (azul grueso) y un camino de aumento (naranja punteado) que alterna fuera y dentro, de `L2` a `s4`. A la derecha, la red de flujo equivalente con todas las capacidades en 1.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#06-diagrama-5))

Aplicar Ford-Fulkerson con capacidades unitarias da $O(VE)$: a lo más $V$ aumentos de costo $O(E)$. **Hopcroft-Karp** (Hopcroft y Karp, 1973) baja a $O(E\sqrt{V})$ con la idea de Dinic: en cada fase, una BFS desde todos los nodos libres de la izquierda arma niveles, y una DFS encuentra un conjunto maximal de caminos de aumento **más cortos y disjuntos**, que se aplican todos juntos. La cota sale de dos hechos:

1. La longitud del camino de aumento más corto crece al menos en 1 en cada fase (igual que la distancia en Dinic).
2. Si el emparejamiento actual $M$ tiene $k$ aristas menos que el máximo $M^*$, la diferencia simétrica $M \oplus M^*$ contiene $k$ caminos de aumento disjuntos en nodos; como entre todos tienen a lo más $V$ nodos, alguno tiene longitud a lo más $V/k$.

Después de $\sqrt{V}$ fases, el camino más corto mide más de $\sqrt{V}$, así que $k < \sqrt{V}$ y faltan a lo más $\sqrt{V}$ aumentos, uno por fase. Son $O(\sqrt{V})$ fases de $O(E)$ cada una. Así se asignan, en miles, usuarios a servidores, tareas a trabajadores o páginas a bloques de memoria.

## Reducciones a flujo: asignar réplicas de libros a servidores con capacidad

Ahora el problema de la biblioteca. Cinco libros piden 2 réplicas cada uno (10 en total); los servidores `s1` a `s4` tienen capacidad 3, 1, 3 y 4 (11 en total); las licencias dicen que `L1` y `L2` solo pueden ir en `s1` o `s2`, `L3` en `s1`, `s2` o `s3`, y `L4` y `L5` en `s3` o `s4`; y un libro no puede tener dos réplicas en el mismo servidor. La red tiene cuatro capas:

- fuente → cada libro, con capacidad igual a las réplicas que pide (2);
- libro → servidor, con capacidad 1 si la licencia lo permite (una réplica por servidor);
- servidor → sumidero, con la capacidad del servidor.

Un flujo entero de valor 10 es una asignación completa. La capacidad total de los servidores es 11, mayor que 10, así que cualquiera esperaría que cupieran. El algoritmo dice otra cosa: el flujo máximo es **9**.

*Diagrama: **La red de réplicas.** Los números de la izquierda son las réplicas que pide cada libro; los de la derecha, la capacidad de cada servidor. El corte mínimo (naranja) deja del lado de la fuente a $F$, `L1`, `L2` y `s2`, y cuesta 9. Ahí está el cuello de botella.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#06-diagrama-6))

¿Por qué 9? El corte mínimo lo explica, y en un lenguaje que se puede decir a un ingeniero. `L1` y `L2` solo pueden ir en `s1` y `s2`, y cada uno pone a lo más una réplica en cada servidor; así que entre los dos, `s1` recibe a lo más 2 y `s2` recibe a lo más 1 (su capacidad es 1). Cuatro réplicas piden esos dos libros, y solo caben 3. Las otras 6 de `L3`, `L4` y `L5` caben. Total: 9.

Por eso licenciar a `L3` en `s4` **no** ayuda: no toca el cuello de botella. Lo que arregla es una de dos cosas, ambas del lado del corte: dar capacidad 2 a `s2`, o dar licencia a `L1` en `s4`. En ambos casos el flujo máximo pasa a 10.

> **Laboratorio interactivo: Asigna réplicas a servidores como un problema de flujo y mira qué restricción forma el cuello de botella**
>
> La red de réplicas con los valores del capítulo: flujo máximo 9 de 10. Cambia las capacidades con los deslizadores y las licencias pulsando las celdas, y mira el flujo y el corte (naranja) recalcularse. El botón de sugerencias prueba uno por uno los cambios mínimos (una capacidad más, una licencia más) y dice cuáles suben el flujo: solo los que atraviesan el corte mínimo.
>
> Cada libro pide 2 réplicas y cada servidor recibe a lo más una réplica por libro. El flujo máximo es el mayor número de réplicas que se pueden colocar; el lado de la fuente del corte mínimo (naranja) señala la restricción que forma el cuello de botella. El botón de sugerencias prueba, uno por uno, subir en 1 la capacidad de un servidor o conceder una licencia nueva.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html#06-lab-2

### Práctica (en la terminal): Resuelve la asignación de réplicas con `networkx` y comprueba el corte mínimo

Vas a calcular el flujo máximo de la red de réplicas y el corte mínimo, y a probar tres arreglos. Necesitas Python 3 y la carpeta `avanzados` con `biblioteca.py` del capítulo 1; si todavía no la tienes, créala primero y copia ahí `biblioteca.py`. Después crea el entorno virtual e instala `networkx`:

```
# Windows
mkdir $HOME\avanzados
cd $HOME\avanzados
py -m venv .venv
.venv\Scripts\activate
pip install networkx

# macOS y Linux
mkdir -p ~/avanzados
cd ~/avanzados
python3 -m venv .venv
source .venv/bin/activate
pip install networkx
```

Guarda este programa como `replicas.py` junto a `biblioteca.py`:

```
"""replicas.py: asignar réplicas de libros a servidores como un problema de flujo máximo (capítulo 6).

Biblioteca Ejemplo: cinco libros L1-L5 piden 2 réplicas cada uno (10 en total) y cuatro servidores
s1-s4 tienen capacidad 3, 1, 3 y 4 (11 en total). Cada libro solo puede ir a los servidores que su
licencia permite, y a lo más una réplica por servidor.

Uso: python replicas.py        (necesita networkx y biblioteca.py en la misma carpeta)
"""
import networkx as nx

from biblioteca import azar

PIDE = {"L1": 2, "L2": 2, "L3": 2, "L4": 2, "L5": 2}
CAPACIDAD = {"s1": 3, "s2": 1, "s3": 3, "s4": 4}
LICENCIA = {"L1": ["s1", "s2"], "L2": ["s1", "s2"], "L3": ["s1", "s2", "s3"],
            "L4": ["s3", "s4"], "L5": ["s3", "s4"]}

def construir_red(pide, capacidad, licencia):
    """fuente -> libro (réplicas pedidas) -> servidor (1: a lo más una réplica) -> sumidero (capacidad)."""
    red = nx.DiGraph()
    for libro, k in pide.items():
        red.add_edge("fuente", libro, capacity=k)
    for libro, servidores in licencia.items():
        for s in servidores:
            red.add_edge(libro, s, capacity=1)
    for s, c in capacidad.items():
        red.add_edge(s, "sumidero", capacity=c)
    return red

def resolver(red):
    """Devuelve (valor, flujo, lado de la fuente del corte mínimo más cercano a la fuente)."""
    valor, flujo = nx.maximum_flow(red, "fuente", "sumidero")
    # Red residual: se avanza por las aristas con capacidad libre y se retrocede por las que llevan flujo.
    alcanzado, pila = {"fuente"}, ["fuente"]
    while pila:
        u = pila.pop()
        for v, datos in red[u].items():
            if v not in alcanzado and datos["capacity"] - flujo[u][v] > 0:
                alcanzado.add(v)
                pila.append(v)
        for w in red.predecessors(u):
            if w not in alcanzado and flujo[w][u] > 0:
                alcanzado.add(w)
                pila.append(w)
    return valor, flujo, alcanzado

def informe(titulo, pide, capacidad, licencia):
    red = construir_red(pide, capacidad, licencia)
    valor, flujo, lado = resolver(red)
    print(f"{titulo}: flujo máximo {valor} de {sum(pide.values())}")
    for libro in pide:
        print(f"  {libro} -> {[s for s in licencia[libro] if flujo[libro][s]]}")
    cortadas = [(u, v, red[u][v]["capacity"]) for u in lado for v in red[u] if v not in lado]
    print("  lado de la fuente del corte mínimo:", sorted(lado))
    print("  aristas cortadas:", cortadas, "suma =", sum(c for _, _, c in cortadas))
    return valor

def voraz(pide, capacidad, licencia, orden):
    """Asigna réplica por réplica al primer servidor con lugar y sin repetir libro; no deshace nada."""
    libre = dict(capacidad)
    puesto = 0
    for libro in orden:
        usados = set()
        for _ in range(pide[libro]):
            for s in licencia[libro]:
                if libre[s] > 0 and s not in usados:
                    libre[s] -= 1
                    usados.add(s)
                    puesto += 1
                    break
    return puesto

if __name__ == "__main__":
    informe("Red de la biblioteca", PIDE, CAPACIDAD, LICENCIA)
    informe("Ampliando s2 a capacidad 2", PIDE, {**CAPACIDAD, "s2": 2}, LICENCIA)
    informe("Licenciando L3 también en s4 (no basta)", PIDE, CAPACIDAD, {**LICENCIA, "L3": ["s1", "s2", "s3", "s4"]})
    informe("Licenciando L1 también en s4", PIDE, CAPACIDAD, {**LICENCIA, "L1": ["s1", "s2", "s4"]})

    # El voraz contra el flujo en 1.000 instancias al azar (semilla 42): cada libro pide 1 o 2 réplicas,
    # cada servidor tiene capacidad 1 a 3 y cada licencia cubre a cada servidor con probabilidad 1/2.
    r = azar(42)
    perdidas = 0
    for _ in range(1000):
        pide = {f"L{i}": 1 + int(r() * 2) for i in range(1, 7)}
        cap = {f"s{j}": 1 + int(r() * 3) for j in range(1, 5)}
        lic = {l: [s for s in cap if r() < 0.5] or ["s1"] for l in pide}
        pide = {l: min(k, len(lic[l])) for l, k in pide.items()}
        optimo = resolver(construir_red(pide, cap, lic))[0]
        if voraz(pide, cap, lic, list(pide)) < optimo:
            perdidas += 1
    print(f"El voraz quedó por debajo del flujo máximo en {perdidas} de 1000 instancias")
```

Y ejecútalo:

```
# Windows
python replicas.py

# macOS y Linux
python3 replicas.py
```

**Qué observar:** la primera línea dice «flujo máximo 9 de 10», y el lado de la fuente del corte mínimo es `['L1', 'L2', 'fuente', 's2']`: las aristas cortadas (`L1→s1`, `L2→s1`, `s2→sumidero` y las tres de la fuente a `L3`, `L4` y `L5`) suman 9, igual que el flujo. Al ampliar `s2` a 2 el flujo sube a 10 y el corte queda reducido a la fuente; al licenciar a `L1` en `s4` también sube a 10, pero licenciar a `L3` en `s4` **no cambia nada** (sigue en 9 y con el mismo corte): ese cambio no toca el cuello de botella. La última línea compara el flujo con un algoritmo voraz que coloca réplica por réplica sin deshacer nada: en 1.000 instancias al azar con semilla 42, el voraz queda por debajo del óptimo en 396. Esa es la diferencia que hace la red residual.

El mismo patrón sirve para muchos problemas que no parecen de redes. **Caminos disjuntos** (*edge-disjoint paths*): cuántos recorridos independientes hay entre dos sedes es el flujo máximo con capacidades 1, y el teorema de Menger es el flujo-corte en ese caso. **Asignación con restricciones**: turnos, aulas, tareas con capacidad. **Segmentación de imágenes**: cada píxel es un nodo, el corte mínimo separa primer plano y fondo. Cada vez, el trabajo es el mismo: ver qué es la fuente, qué es el sumidero y qué es la capacidad.

## Flujo de costo mínimo

Hasta aquí interesaba cuánto flujo cabe, no cuánto cuesta. En el **flujo de costo mínimo** (*minimum-cost flow*) cada arista tiene además un costo por unidad, $a(u,v)$, y se pide enviar un valor dado $d$ con el menor costo total $\sum a(e) f(e)$. Es el problema de las réplicas si, además de que quepan, interesa ubicarlas en los servidores más cercanos a los lectores.

La red residual se extiende con costos: una arista hacia adelante cuesta $a$, y la de vuelta (que deshace flujo) cuesta $-a$. Un flujo de valor $d$ es de costo mínimo si y solo si su red residual **no tiene ciclos de costo negativo** (*negative cycle*): un ciclo así, empujado, mantiene el valor y baja el costo. Eso da dos algoritmos: cancelar ciclos negativos hasta que no queden, o el de **caminos mínimos sucesivos** (*successive shortest paths*): aumentar siempre por el camino de menor costo en la red residual, que mantiene la propiedad de que no hay ciclos negativos.

Un ejemplo mínimo. Dos libros y dos servidores, cada servidor con espacio para una réplica, con la latencia en milisegundos de cada par: `L1→s1` 4, `L1→s2` 6, `L2→s1` 5, `L2→s2` 9. Primer camino más barato: `L1→s1`, costo 4. En el segundo paso, `L2→s2` directo cuesta 9, pero hay otro camino en la red residual: `L2→s1` (5), la vuelta `s1→L1` (−4, deshace lo anterior) y `L1→s2` (6), con costo total $5 - 4 + 6 = 7$. Gana el de 7. El resultado es `L1→s2` y `L2→s1`, de costo $6 + 5 = 11$, mejor que el $4 + 9 = 13$ de dejar el primer paso intacto. La arista de vuelta con costo negativo es lo que permite arrepentirse sin perder lo ganado. Con costos no negativos y un potencial por nodo, cada camino se encuentra con Dijkstra; el tiempo es $O(d \cdot E \log V)$ para $d$ unidades de flujo.

> **Un caso real.** Una plataforma de contenidos con miles de archivos que replicar en decenas de centros de datos, con límites de espacio, de licencia y de ancho de banda entre sedes, puede modelar cada decisión como un flujo de costo mínimo: las aristas son los enlaces con su capacidad, el costo es la distancia o la latencia, y se recalcula cada vez que un centro cambia. Bibliotecas de uso común, como las herramientas de optimización de Google (*Operations Research Tools*, OR-Tools), NetworkX o la *Boost Graph Library*, traen el flujo máximo y el de costo mínimo. Los mismos algoritmos, con cortes mínimos, segmentan imágenes en visión por computador (Boykov y Kolmogorov, 2004).

## La idea clave

Muchos problemas de asignación son un flujo máximo disfrazado, y el corte mínimo certifica que no se puede más. Un camino de aumento mejora un flujo parcial, y la red residual permite deshacer lo que ya no conviene; cuando no queda ninguno, los nodos alcanzables desde la fuente forman un corte que cuesta exactamente lo que vale el flujo. Si las capacidades son enteras, el flujo es entero. Elegir el camino de aumento por su número de aristas (Edmonds-Karp) o por niveles (Dinic) convierte un método que dependía de las capacidades en uno polinomial.

## Pruébate

### Pruébate

- **¿Por qué el valor de un flujo no puede superar la capacidad de ningún corte?**
  Respuesta: Porque el valor es el flujo neto que cruza el corte, $f(S,T) - f(T,S)$, que es a lo más $f(S,T) \le c(S,T)$: lo que sale de la fuente tiene que cruzar.
- **¿Qué representa una arista de vuelta en la red residual y qué pasa cuando un camino de aumento la usa?**
  Respuesta: Representa flujo ya enviado, con capacidad igual a ese flujo. Empujar por ella resta flujo de la arista original: deshace una decisión anterior.
- **Un camino de aumento tiene aristas residuales de capacidades 4, 7 y 2. ¿Cuánto sube el flujo y qué arista desaparece de la red residual?**
  Respuesta: Sube 2, el cuello de botella. La arista de capacidad residual 2 queda llena y desaparece de la red residual (aparece o crece su vuelta).
- **En la red de réplicas, ¿por qué dar capacidad 2 a `s2` sube el flujo y licenciar a `L3` en `s4` no?**
  Respuesta: Porque la primera cruza el corte mínimo (`s2→sumidero` está cortada) y sube su capacidad; la segunda agrega una arista que no atraviesa el corte, así que el corte sigue costando 9.
- **Explica por qué Edmonds-Karp no depende del tamaño de las capacidades.**
  Respuesta: Porque su cota cuenta aumentos por aristas críticas: cada arista es crítica a lo más $V/2$ veces porque su distancia a la fuente sube al menos 2 cada vez, y la distancia está acotada por $V$, sin importar cuánto valgan las capacidades.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo de **empuje y reetiquetado** (*push-relabel*) de Goldberg y Tarjan y en qué se diferencia de buscar caminos de aumento?
   Pista: busca «Goldberg Tarjan preflow push-relabel».
2. ¿Qué dice el **teorema de Hall** sobre cuándo un grafo bipartito tiene un emparejamiento que cubre un lado completo?
   Pista: busca «Hall's marriage theorem» y «condición de Hall».
3. ¿En qué consiste el **algoritmo húngaro** para el problema de asignación con costos y cuándo conviene sobre un flujo de costo mínimo general?
   Pista: busca «Kuhn Munkres Hungarian algorithm».
4. ¿Qué es un **flujo multiproducto** (*multicommodity flow*) y por qué ya no es tan fácil como el flujo de un solo producto?
   Pista: busca «multicommodity flow integer complexity».
5. ¿Cómo se maneja un flujo con **cotas inferiores** de capacidad (una arista que debe llevar al menos cierta cantidad)?
   Pista: busca «flow with lower bounds circulation».

## Para saber más

### Para saber más

- [Investigación de operaciones: flujos y rutas](https://aaramirez.github.io/investigacion-de-operaciones/08-flujos-y-rutas.html) · el modelado de redes de transporte y el flujo máximo básico
- [Jeff Erickson, Algorithms (capítulos de flujo máximo)](https://jeffe.cs.illinois.edu/teaching/algorithms/) · libro gratuito, con la demostración de Edmonds-Karp, en inglés
- [Max-flow min-cut theorem (Wikipedia)](https://en.wikipedia.org/wiki/Max-flow_min-cut_theorem) · enunciado y variantes del teorema, en inglés
- [Flow algorithms en NetworkX](https://networkx.org/documentation/stable/reference/algorithms/flow.html) · la documentación de las funciones de flujo usadas en la práctica, en inglés
- [Network flows con OR-Tools](https://developers.google.com/optimization/flow) · flujo máximo y de costo mínimo en una biblioteca de uso industrial, en inglés
