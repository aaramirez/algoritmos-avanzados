---
titulo: "Algoritmos aleatorizados"
curso: "Algoritmos avanzados"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Algoritmos aleatorizados

*Biblioteca Ejemplo ordena resultados, busca el punto más débil de la red entre sus sedes y genera los números primos de sus claves. En los tres casos el mejor algoritmo práctico tira una moneda. Este capítulo muestra por qué el azar dentro del algoritmo, y no en los datos, da garantías que ningún algoritmo determinista alcanza con tanta sencillez: quicksort con pivote aleatorio y su valor esperado, el corte mínimo de Karger y su probabilidad de acierto, las desigualdades de Markov, Chebyshev y Chernoff que dicen cuánto se aleja el azar de su promedio, y la prueba de primalidad de Miller-Rabin, con todas sus demostraciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué tirar una moneda: contra el adversario y por simplicidad

El equipo de búsqueda de Biblioteca Ejemplo ordena con quicksort los resultados de cada consulta. Con el pivote siempre en la primera posición, y resultados que llegan ya ordenados por fecha de publicación (lo más común), el algoritmo hace $n(n-1)/2$ comparaciones: 4.950 para solo 100 resultados, contra unas 650 cuando el pivote se elige al azar. Cualquier algoritmo determinista tiene entradas malas, y quien conozca su código puede fabricarlas. Un algoritmo **aleatorizado** (*randomized algorithm*) toma decisiones con monedas internas, de modo que **ninguna entrada es mala de antemano**.

> **Imagínalo así.** Piedra, papel o tijera. Quien juega siempre piedra tiene un defecto fatal: el rival que lo sabe gana siempre. Quien elige al azar con probabilidad un tercio cada una puede enfrentar a cualquier rival, incluso uno que conoce su estrategia, y ganar un tercio de las veces como mínimo. Un algoritmo aleatorizado es el segundo jugador: su garantía no depende de que el rival (los datos) sea benévolo, sino de que no puede predecir las monedas.

Hay dos razones para tirar la moneda, y las dos aparecen en este capítulo.

- **Contra el adversario.** El adversario (*adversary*) conoce el algoritmo y elige la peor entrada, pero no ve las monedas. Lo que se acota es el costo **esperado** en el peor caso: el máximo sobre las entradas del promedio sobre las monedas. Es una garantía para toda entrada, no un promedio sobre datos «típicos». El mismo principio protege a un sistema real: desde la versión 3.3 (2012) Python elige al arrancar una semilla aleatoria para el hash de los textos, de modo que nadie pueda armar de antemano claves que choquen todas en la misma casilla de un diccionario (el ataque de **inundación de colisiones**, *hash flooding*).
- **Por simplicidad.** Algunos algoritmos aleatorizados son más cortos y rápidos que el mejor determinista conocido. El de Karger para el corte mínimo cabe en diez líneas; la prueba de Miller-Rabin decide la primalidad de números de mil bits en milisegundos. El **principio minimax de Yao** (*Yao's minimax principle*, 1977) da la contraparte: para probar que ningún algoritmo aleatorizado mejora una cota se busca una distribución de entradas que haga difícil a todo algoritmo determinista.

El análisis usa la probabilidad discreta de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html): espacio muestral, esperanza y su linealidad. Se usará una sola herramienta técnica, la **variable indicadora** (*indicator variable*) $X_A$, que vale 1 si ocurre el evento $A$ y 0 si no: $E[X_A] = \Pr[A]$, y como la esperanza es lineal, la esperanza de una suma de indicadoras es la suma de las probabilidades, **aunque los eventos dependan entre sí**.

> **En la práctica.** Dos lugares donde el azar es defensa y no adorno. El diccionario de **Python** y el `HashMap` de **Rust** usan una función hash con clave aleatoria por proceso (SipHash, el de [Tablas hash](https://aaramirez.github.io/algoritmos/05-tablas-hash.html)) para que un atacante que ve el código no pueda fabricar entradas que degeneren la tabla; se puede fijar la semilla con la variable de entorno `PYTHONHASHSEED` para reproducir resultados. Y las bibliotecas criptográficas generan los primos de las claves del cifrado RSA (por Rivest, Shamir y Adleman) escogiendo números al azar y probándolos con Miller-Rabin (sección 6): un número de 1.024 bits es primo con probabilidad cercana a $1/\ln 2^{1024} \approx 1/710$, así que bastan unos 355 candidatos impares en promedio.

## Las Vegas y Monte Carlo

Los algoritmos aleatorizados se reparten en dos familias, según dónde viva el azar.

Un algoritmo **Las Vegas** (*Las Vegas algorithm*) **siempre** da la respuesta correcta; lo aleatorio es el **tiempo**. Se analiza con el tiempo esperado $E[T]$. El quicksort con pivote al azar es Las Vegas: ordena bien siempre, a veces tarda más que otras.

Un algoritmo **Monte Carlo** (*Monte Carlo algorithm*) corre en tiempo **fijo** y puede **equivocarse** con probabilidad acotada. Se dice de **error unilateral** (*one-sided error*) si solo se equivoca en una dirección. La prueba de Miller-Rabin lo es: si dice «compuesto», lo es sin duda; si dice «probablemente primo», puede estar equivocada. El corte de Karger también: siempre devuelve un corte válido, pero puede no ser el mínimo.

*Diagrama: **Las dos familias de algoritmos aleatorizados.** A la izquierda, un Las Vegas: ocho corridas con tiempos distintos y todas con la respuesta correcta; lo aleatorio es la duración. A la derecha, un Monte Carlo: ocho corridas de la misma duración, una con la respuesta equivocada; lo aleatorio es la respuesta. Abajo, el puente entre las dos familias.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#02-diagrama-1))

Se pasa de una a otra con una desigualdad que se demuestra en la sección 5, la de **Markov**. Si un Las Vegas tiene tiempo esperado $\tau$, cortarlo a las $2\tau$ unidades de tiempo (y responder «no sé» si no ha terminado) da un Monte Carlo que falla con probabilidad a lo más $1/2$. Al revés, si hay una forma rápida de **verificar** una respuesta, un Monte Carlo se vuelve Las Vegas: se repite hasta que la respuesta verifique; el número esperado de repeticiones es $1/(1-\varepsilon)$.

Lo que hace útil al Monte Carlo es la **amplificación** (*amplification*). Si un algoritmo con error unilateral $\varepsilon$ se repite $k$ veces con monedas independientes y se responde «error» solo si **todas** las corridas lo hacen, la probabilidad de equivocarse es $\varepsilon^k$: baja exponencialmente en $k$. Con error de dos lados se repite y se vota por mayoría, y la cota de Chernoff de la sección 5 hace el trabajo. Las clases de lenguajes que resultan son **ZPP** (*zero-error probabilistic polynomial time*, los Las Vegas de tiempo esperado polinomial), **RP** (*randomized polynomial time*, error unilateral) y **BPP** (*bounded-error probabilistic polynomial time*, error de dos lados); están en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/13-espacio-y-mas-alla.html).

## Quicksort aleatorizado y selección rápida: el análisis del valor esperado con variables indicadoras

El quicksort elige un pivote, reparte los demás elementos en menores y mayores, y ordena cada lado por recursión (su análisis determinista y el peor caso están en [Algoritmos y estructuras de datos](https://aaramirez.github.io/algoritmos/)). La variante **aleatorizada** elige el pivote **uniformemente** entre los elementos de la sublista.

**Teorema 2.1** (comparaciones esperadas del quicksort aleatorizado). Para cualquier entrada de $n$ elementos distintos, el número esperado de comparaciones del quicksort con pivote aleatorio es $2(n+1)H_n - 4n \le 2n \ln n$, donde $H_n = 1 + 1/2 + \dots + 1/n$ es el $n$-ésimo número armónico.

**Demostración · [Teorema 2.1](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#c2-quicksort).** Sean $z_1 < z_2 < \dots < z_n$ los elementos de la entrada ya ordenados (el algoritmo no lo sabe, pero el análisis sí puede). Para $i < j$ sea $X_{ij}$ la variable indicadora de que $z_i$ y $z_j$ se **comparan** alguna vez. El número total de comparaciones es $X = \sum_{i<j} X_{ij}$, y por linealidad

$$
E[X] = \sum_{i<j} \Pr[z_i \text{ y } z_j \text{ se comparan}].
$$

*Dos elementos se comparan a lo más una vez*: solo se comparan cuando uno de los dos es el pivote, y el pivote sale de las sublistas.

*Cuándo se comparan.* Sea $Z_{ij} = \{z_i, z_{i+1}, \dots, z_j\}$. Mientras ningún pivote caiga dentro de $Z_{ij}$, todos sus elementos caen del mismo lado de cada pivote y siguen juntos en la misma sublista. El **primer** pivote que cae en $Z_{ij}$ decide: si es $z_i$ o $z_j$, se comparan (el pivote se compara con todos los de su sublista); si es otro elemento $z_k$ con $i < k < j$, $z_i$ queda a la izquierda y $z_j$ a la derecha, y no se comparan nunca. Como los pivotes se eligen uniformemente, ese primer pivote es uniforme sobre los $j - i + 1$ elementos de $Z_{ij}$, y

$$
\Pr[z_i \text{ y } z_j \text{ se comparan}] = \frac{2}{j - i + 1}.
$$

*La suma.* Fijando $k = j - i + 1$,

$$
E[X] = \sum_{i=1}^{n-1} \sum_{j=i+1}^{n} \frac{2}{j-i+1} = \sum_{i=1}^{n-1} \sum_{k=2}^{n-i+1} \frac{2}{k} = \sum_{k=2}^{n} (n+1-k)\,\frac{2}{k} = 2(n+1)(H_n - 1) - 2(n-1) = 2(n+1)H_n - 4n.
$$

Como $H_n \le 1 + \ln n$, resulta $E[X] \le 2(n+1)(1 + \ln n) - 4n = 2n\ln n - 2(n - 1 - \ln n) \le 2n \ln n$, porque $\ln n \le n - 1$. $\blacksquare$

∎

*Diagrama: **Por qué $z_i$ y $z_j$ se comparan con probabilidad $2/(j-i+1)$.** Los elementos ya ordenados. Para $z_3$ y $z_7$, el rango tiene 5 elementos: el primer pivote que cae en él decide. Si es $z_3$ o $z_7$ (2 casos de 5), se comparan; si es $z_4$, $z_5$ o $z_6$, quedan separados para siempre. Sumando sobre todos los pares resultan $2(n+1)H_n - 4n$ comparaciones esperadas.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#02-diagrama-2))

Con $n = 100$ el valor esperado es 647,9 comparaciones (la simulación con semilla 42 da 648,2), contra las 4.950 del peor caso y las $2n\ln n = 921$ de la cota; $2n \ln n \approx 1{,}39\, n \log_2 n$, solo un 39 % más que el mínimo $n \log_2 n$ de cualquier algoritmo de ordenamiento por comparaciones. El azar está en los pivotes, no en los datos: la cuenta vale para **cada** entrada.

**Selección rápida** (*quickselect*): encontrar el $k$-ésimo menor sin ordenar todo. Se elige un pivote al azar, se reparte, y se sigue **solo** por el lado donde cae el elemento buscado.

**Teorema 2.2** (selección rápida en tiempo esperado lineal). El número esperado de comparaciones de la selección rápida con pivote aleatorio es a lo más $4n$, para cualquier $k$.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#c2-quickselect).** Sea $T(n)$ el máximo, sobre las entradas y sobre $k$, del número esperado de comparaciones. El reparto cuesta $n - 1 < n$ comparaciones y el pivote queda en la posición $r$ con probabilidad $1/n$ para cada $r$; en el peor caso el elemento buscado cae en el lado más grande, de tamaño $\max(r, n - 1 - r)$. Entonces

$$
T(n) \le n + \frac{1}{n}\sum_{r=0}^{n-1} T\bigl(\max(r, n-1-r)\bigr) \le n + \frac{2}{n}\sum_{m=\lfloor n/2 \rfloor}^{n-1} T(m),
$$

porque cada tamaño $m$ aparece a lo más dos veces y siempre $m \ge \lfloor n/2 \rfloor$. Se prueba $T(n) \le 4n$ por inducción: si vale para tamaños menores, como $\sum_{m=\lfloor n/2 \rfloor}^{n-1} m \le 3n^2/8$, se tiene $\frac{2}{n}\sum_{m} 4m \le \frac{8}{n}\cdot\frac{3n^2}{8} = 3n$, y entonces $T(n) \le n + 3n = 4n$. $\blacksquare$

∎

Es una mejora real: ordenar cuesta $\Theta(n \log n)$ y quedarse con el elemento $k$-ésimo cuesta $O(n)$ esperado. Un análisis más fino da $2(1 + \ln 2)\,n \approx 3{,}39\,n$ comparaciones para la mediana. Hay selección **determinista** en tiempo lineal (**mediana de medianas**, *median of medians*, Blum, Floyd, Pratt, Rivest y Tarjan, 1973), pero la constante es mucho mayor y casi nadie la usa; `numpy.partition` y `std::nth_element` usan variantes de la selección rápida.

## El corte mínimo de Karger y la amplificación por repetición

Biblioteca Ejemplo tiene servidores en ocho barrios de Ciudad Ejemplo, unidos por las 14 avenidas del mapa del curso (la red de enlaces sigue las avenidas). El equipo de infraestructura pregunta: ¿cuál es el menor número de avenidas que, al cortarse, **parten la red en dos pedazos**? Es el **corte mínimo global** (*global minimum cut*) de un grafo no dirigido: un conjunto de aristas de tamaño mínimo cuya eliminación desconecta el grafo. El corte mínimo global se obtiene con $n-1$ flujos $s$–$t$ como los del [capítulo 6](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html), o con el algoritmo de Stoer y Wagner (1997). Karger (1993) dio uno que parece de juguete.

**El algoritmo de contracción.** Mientras el grafo tenga más de dos nodos: elegir una arista **uniformemente al azar** y **contraerla**, es decir, fundir sus dos extremos en un nodo (las aristas que quedan entre ellos desaparecen, y las demás se conservan, también las repetidas: el grafo es un multigrafo). Al terminar quedan dos nodos; las aristas entre ellos son un corte.

*Diagrama: **Una corrida de Karger sobre la ciudad (semilla 42).** Se contraen en orden V–R, M–V, R–B, D–E, C–V y V–D; los números sobre las líneas son las avenidas que unen dos grupos. Termina con Puerto solo contra los otros siete barrios y un corte de 3 avenidas: el mínimo. Abajo, la cuenta de por qué un corte mínimo sobrevive con probabilidad al menos $2/(n(n-1))$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#02-diagrama-3))

**Teorema 2.3** (probabilidad de acierto de Karger). Para cualquier multigrafo de $n$ nodos, una corrida del algoritmo de contracción devuelve un corte mínimo fijo con probabilidad al menos $\dfrac{2}{n(n-1)}$.

**Demostración · [Teorema 2.3](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#c2-karger).** Sea $C$ un corte mínimo, de tamaño $k$. El algoritmo devuelve $C$ si y solo si **nunca contrae una arista de $C$** (una arista de $C$ contraída fundiría los dos lados; en cambio, si ninguna se contrae, los dos lados terminan siendo los dos nodos finales).

Sea $E_i$ el evento «la contracción $i$ no elige una arista de $C$», para $i = 1, \dots, n-2$. Antes de la contracción $i$ quedan $n - i + 1$ nodos. Todo nodo tiene grado al menos $k$: si uno tuviera grado menor, separarlo del resto sería un corte más pequeño que el mínimo (la contracción conserva los cortes). Con $n - i + 1$ nodos de grado al menos $k$, el número de aristas es al menos $(n-i+1)k/2$. Si ninguna de las contracciones anteriores tocó a $C$, sus $k$ aristas siguen presentes y

$$
\Pr[\overline{E_i} \mid E_1 \cap \dots \cap E_{i-1}] \le \frac{k}{(n-i+1)k/2} = \frac{2}{n-i+1}.
$$

Por tanto $\Pr[E_i \mid E_1 \cap \dots \cap E_{i-1}] \ge 1 - \frac{2}{n-i+1} = \frac{n-i-1}{n-i+1}$, y por la regla del producto

$$
\Pr[E_1 \cap \dots \cap E_{n-2}] \ge \prod_{i=1}^{n-2} \frac{n-i-1}{n-i+1} = \frac{n-2}{n}\cdot\frac{n-3}{n-1}\cdot\frac{n-4}{n-2}\cdots\frac{2}{4}\cdot\frac{1}{3} = \frac{2}{n(n-1)},
$$

porque el producto telescopa: quedan solo los dos factores de abajo del principio, $n(n-1)$, y los dos de arriba del final, $2 \cdot 1$. $\blacksquare$

∎

Una consecuencia curiosa: cada corte mínimo es la salida con probabilidad al menos $2/(n(n-1))$, y esos eventos son disjuntos, así que **un grafo de $n$ nodos tiene a lo más $n(n-1)/2$ cortes mínimos**. La ciudad tiene cuatro (aislar Puerto, El Prado, Los Cedros o Bellavista, los barrios de grado 3), lejos de los 28 permitidos.

**Amplificación.** La probabilidad $2/(n(n-1))$ es pequeña, pero las corridas son independientes y se queda el mejor corte. Si todas las $N$ corridas fallan, ningún corte mínimo apareció: esto ocurre con probabilidad a lo más $(1 - p)^N \le e^{-pN}$ con $p \ge 2/(n(n-1))$. Con $N = \frac{n(n-1)}{2}\ln n$ corridas, la probabilidad de fallar es a lo más $e^{-\ln n} = 1/n$. Es el patrón del Monte Carlo con error unilateral: cada corrida da un corte válido, y el mínimo de los obtenidos es un corte mínimo con probabilidad alta. Con una implementación sencilla cada corrida cuesta $O(n^2)$, y el total es $O(n^4 \log n)$; Karger y Stein (1996) lo redujeron a $O(n^2 \log^3 n)$ con una recursión que repite solo la parte final, donde las contracciones son más peligrosas.

> **Laboratorio interactivo: El algoritmo de Karger: contrae aristas al azar, repite cientos de veces y compara la frecuencia de éxito con la cota 2/n²**
>
> Parte de la ciudad: 8 barrios, 14 avenidas. Pulsa «Contraer una avenida» para ver una corrida paso a paso (la primera, con semilla 42, aísla Puerto con un corte de 3), o «Terminar la corrida». Con «Ejecutar las corridas» el laboratorio hace 10, 100, 1.000 o 10.000 corridas completas y dibuja cuántas dieron cortes de 3, 4, 5… avenidas. Con 1.000 corridas y semilla 42 acierta 404 veces (0,404), mucho más que la cota demostrada $2/(n(n-1)) = 0{,}0357$ (28 veces en mil): la cota es para el peor grafo. «Otra semilla» da otra tanda y la frecuencia se mueve unos puntos.
>
> Karger elige una avenida al azar entre las que todavía unen dos grupos distintos (las que quedaron dentro de un grupo se descartan), junta los dos grupos en uno y repite hasta que quedan dos. Las avenidas que unen esos dos grupos son un corte. La ciudad tiene 8 barrios y 14 avenidas; su corte mínimo es de 3 avenidas y hay 4 cortes mínimos (aislar P, D, E o B). La semilla inicial es 42; con ella, 1.000 corridas aciertan 404 veces. La cota 2/(n(n−1)) es la del peor grafo.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#02-lab-1

### Práctica (en la terminal): Corre Karger sobre la ciudad y compara con la cota

Vas a repetir el laboratorio con código propio. Usa la carpeta `avanzados` de la práctica del capítulo 1, con el entorno virtual activado y `biblioteca.py` dentro. Solo usa la biblioteca estándar. Guarda este programa como `karger.py`:

```
"""karger.py: el corte mínimo de la ciudad con el algoritmo de Karger (capítulo 2).

Contrae avenidas al azar hasta que quedan dos grupos de barrios; las avenidas que unen los dos
grupos son un corte. Repite muchas veces y compara la frecuencia de éxito con la cota 2/(n(n-1)).
Uso: python karger.py
"""
import math

from biblioteca import AVENIDAS, BARRIOS, azar

def karger(barrios, avenidas, r):
    """Una corrida: devuelve el tamaño del corte que encuentra (cada avenida cuenta 1)."""
    padre = {v: v for v in barrios}

    def raiz(x):
        while padre[x] != x:
            padre[x] = padre[padre[x]]
            x = padre[x]
        return x

    quedan = len(barrios)
    while quedan > 2:
        a, b = avenidas[int(r() * len(avenidas))]
        ra, rb = raiz(a), raiz(b)
        if ra == rb:                 # un lazo (la avenida quedó dentro de un grupo): se sortea otra
            continue
        padre[rb] = ra               # contraer: los dos grupos pasan a ser uno
        quedan -= 1
    return sum(1 for a, b in avenidas if raiz(a) != raiz(b))

def corte_minimo_por_fuerza_bruta(barrios, avenidas):
    """El óptimo verdadero: prueba los 2^(n-1) - 1 cortes posibles. Sirve para comprobar a Karger."""
    mejor, cuantos = math.inf, 0
    for mascara in range(1, 1 << (len(barrios) - 1)):
        lado = {v for i, v in enumerate(barrios) if mascara >> i & 1}
        c = sum(1 for a, b in avenidas if (a in lado) != (b in lado))
        if c < mejor:
            mejor, cuantos = c, 1
        elif c == mejor:
            cuantos += 1
    return mejor, cuantos

if __name__ == "__main__":
    aristas = [(a, b) for a, b, _ in AVENIDAS]          # sin pesos: cada avenida es una arista
    n = len(BARRIOS)
    optimo, cuantos = corte_minimo_por_fuerza_bruta(BARRIOS, aristas)
    print(f"Corte mínimo por fuerza bruta: {optimo} avenidas, y hay {cuantos} cortes mínimos")

    corridas = 1000
    r = azar(42)
    aciertos = sum(karger(BARRIOS, aristas, r) == optimo for _ in range(corridas))
    cota = 2 / (n * (n - 1))
    print(f"Karger, {corridas} corridas (semilla 42): acertó {aciertos} veces = {aciertos / corridas:.3f}")
    print(f"Cota demostrada 2/(n(n-1)) = {cota:.4f}  (vale para el peor grafo; la ciudad es mucho mejor)")

    p = aciertos / corridas
    for nombre, prob in (("con la cota", cota), ("con la frecuencia medida", p)):
        veces = math.ceil(math.log(100) / -math.log(1 - prob))
        print(f"Para fallar a lo más 1 de cada 100 veces hacen falta {veces} corridas ({nombre})")

    print("\nAmplificación: la mejor de N corridas, repetida 2000 veces")
    for N in (1, 3, 5, 10, 20):
        r = azar(7)
        ok = sum(min(karger(BARRIOS, aristas, r) for _ in range(N)) == optimo for _ in range(2000))
        print(f"N = {N:>2}: acierta {ok / 2000:.3f}   (teoría con p medida: {1 - (1 - p) ** N:.3f})")
```

Y ejecútalo:

```
# Windows
py karger.py

# macOS y Linux
python3 karger.py
```

**Qué observar:** la fuerza bruta confirma que el corte mínimo tiene **3 avenidas** y hay **4** cortes mínimos. Karger, con 1.000 corridas y semilla 42, acierta **404** veces (0,404, el mismo número del laboratorio): más de diez veces la cota 2/56 = 0,0357. Con la cota habría que repetir 127 veces para fallar a lo más una de cada cien; con la frecuencia real bastan 9. En la amplificación, la mejor de $N$ corridas acierta 0,40 con $N = 1$, 0,78 con 3, 0,92 con 5, 0,994 con 10 y 1,000 con 20, casi igual que $1 - (1-p)^N$ con $p = 0{,}404$.

## Concentración: las desigualdades de Markov y Chebyshev y las cotas de Chernoff

El valor esperado dice dónde está el centro, no cuánto se aleja el azar de él. Las **cotas de concentración** (*concentration bounds*) lo dicen. Se pueden ver como una escalera: cada peldaño usa más información sobre la variable y da una cota que cae más rápido.

La biblioteca reparte 100.000 consultas al azar entre sus cuatro servidores, `s1` a `s4`. Cada servidor recibe en promedio 25.000. ¿Con qué probabilidad un servidor recibe mucho más, digamos 5 % de más? Las tres herramientas siguientes dan tres respuestas cada vez mejores.

**Markov (el peldaño más bajo).** Si $X \ge 0$ y $a > 0$, entonces $\Pr[X \ge a] \le E[X]/a$.

*Demostración.* $E[X] = \sum_x x \Pr[X = x] \ge \sum_{x \ge a} x \Pr[X = x] \ge a \Pr[X \ge a]$. $\blacksquare$

Solo usa la media. Aplicada a las consultas de un servidor, $a = 26.250$ da $25.000/26.250 = 0{,}952$: una cota que casi no dice nada, y que es lo único que se puede decir sin más información (hay variables con esa cola).

**Chebyshev (usa la varianza).** Si $X$ tiene media $\mu$ y varianza $\sigma^2$, entonces $\Pr[|X - \mu| \ge t] \le \sigma^2/t^2$.

*Demostración.* Se aplica Markov a $(X - \mu)^2 \ge 0$: $\Pr[|X - \mu| \ge t] = \Pr[(X-\mu)^2 \ge t^2] \le E[(X-\mu)^2]/t^2 = \sigma^2/t^2$. $\blacksquare$

Las consultas de un servidor son una suma de $n = 100.000$ indicadoras independientes con $p = 1/4$: $\sigma^2 = np(1-p) = 18.750$, y con $t = 1.250$ (el 5 %) la cota es $18.750/1.250^2 = 0{,}012$. Mucho mejor, pero cae solo como $1/t^2$: una cola polinomial.

**Chernoff (usa la independencia).** Cuando $X$ es una suma de variables **independientes**, la cola cae **exponencialmente**. La demostración es una idea sola, repetida: aplicar Markov, no a $X$, sino a $e^{\lambda X}$, y elegir $\lambda$ de la mejor manera. Se hace con el caso más limpio, el de $n$ monedas justas, que es el del laboratorio.

**Teorema 2.4** (cota de Chernoff-Hoeffding para monedas). Sea $X$ el número de caras en $n$ lanzamientos independientes de una moneda justa. Para todo $t > 0$,

$$
\Pr\bigl[X \ge \tfrac{n}{2} + t\bigr] \le e^{-2t^2/n},
$$

y la misma cota vale para $\Pr[X \le n/2 - t]$.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#c2-chernoff).** Sea $Y_i = +1$ si el lanzamiento $i$ sale cara y $-1$ si sale cruz, y $S = \sum Y_i = 2X - n$. El evento $X \ge n/2 + t$ es $S \ge 2t$. Para cualquier $\lambda > 0$, la función $x \mapsto e^{\lambda x}$ es creciente, y por Markov

$$
\Pr[S \ge 2t] = \Pr\bigl[e^{\lambda S} \ge e^{2\lambda t}\bigr] \le e^{-2\lambda t}\,E\bigl[e^{\lambda S}\bigr].
$$

Por independencia, $E[e^{\lambda S}] = \prod_i E[e^{\lambda Y_i}] = \bigl(\cosh\lambda\bigr)^n$, con $E[e^{\lambda Y_i}] = \tfrac12 e^{\lambda} + \tfrac12 e^{-\lambda} = \cosh\lambda$. Se usa $\cosh\lambda \le e^{\lambda^2/2}$: comparando los desarrollos de Taylor, $\cosh\lambda = \sum_k \frac{\lambda^{2k}}{(2k)!} \le \sum_k \frac{(\lambda^2/2)^k}{k!} = e^{\lambda^2/2}$, porque $(2k)! \ge 2^k k!$. Entonces

$$
\Pr[S \ge 2t] \le e^{-2\lambda t + n\lambda^2/2}.
$$

El exponente mínimo se alcanza en $\lambda = 2t/n$ y vale $-4t^2/n + 2t^2/n = -2t^2/n$. La cola inferior es simétrica. $\blacksquare$

∎

Para las **sumas de variables de Bernoulli independientes con probabilidades distintas** y media $\mu$, la misma demostración (con $E[e^{\lambda X}] \le e^{\mu(e^\lambda - 1)}$ y $\lambda = \ln(1+\delta)$) da la forma multiplicativa de **Chernoff** (1952): para $0 < \delta \le 1$,

$$
\Pr[X \ge (1+\delta)\mu] \le e^{-\delta^2\mu/3}, \qquad \Pr[X \le (1-\delta)\mu] \le e^{-\delta^2\mu/2}.
$$

Las consultas de un servidor, con $\mu = 25.000$ y $\delta = 0{,}05$: la cota vale $e^{-0{,}0025 \cdot 25.000/3} = e^{-20{,}8} \approx 9 \cdot 10^{-10}$. Con probabilidad mayor que $1 - 4 \cdot 10^{-9}$ (cuatro servidores, sumando las cotas: la **cota de la unión**, *union bound*, dice que la probabilidad de que ocurra alguno de varios eventos es a lo más la suma de sus probabilidades) **ningún** servidor recibe más del 5 % por encima de su parte. Markov dijo 0,95, Chebyshev 0,012, Chernoff $10^{-9}$.

*Diagrama: **La escalera de las cotas para 100 monedas.** Probabilidad de sacar al menos $50 + t$ caras, en escala logarítmica. La de Markov ($50/(50+t)$) casi no baja; la de Chebyshev ($25/t^2$) baja como una potencia; la de Chernoff ($e^{-2t^2/n}$) baja exponencialmente y queda a poca distancia de la probabilidad exacta, la curva azul. Con $t = 10$ (60 caras o más): exacta 0,0284; Chernoff 0,135; Chebyshev 0,25; Markov 0,833.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#02-diagrama-4))

> **Laboratorio interactivo: Chernoff a la vista: lanza n monedas muchas veces y compara el histograma con la cota**
>
> El laboratorio lanza $n$ monedas hasta 20.000 veces (menos si $n$ es grande), dibuja cuántas caras salieron y la curva binomial exacta, y compara en escala logarítmica la frecuencia de «al menos $a$ caras» con las cotas de Markov, Chebyshev y Chernoff. Con $n = 100$ y $\delta = 0{,}2$ (60 caras) se mide 0,0288 con la semilla 42; el valor exacto es 0,0284 y las cotas son 0,833, 0,25 y 0,135. Sube $n$ a 1.000 con el mismo $\delta$: Chebyshev baja a 0,025 y Chernoff a $2 \cdot 10^{-9}$, mientras la frecuencia medida ya es 0: el sorteo no alcanza a ver sucesos tan raros. Eso es concentración.
>
> Se lanzan n monedas justas muchas veces y se cuenta el evento «al menos a = ⌈(n/2)(1 + δ)⌉ caras». Con μ = n/2 y t = a − n/2: Markov da μ/a; Chebyshev, (n/4)/t²; Chernoff (en su forma de Hoeffding para monedas), e^(−2t²/n). Todas son cotas superiores del valor verdadero (el exacto se suma con la binomial). Con n = 100 y δ = 0,2 la semilla 42 da 0,0288 contra un valor exacto de 0,0284.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#02-lab-2

### Práctica (en la terminal): Compara las cotas de Markov, Chebyshev y Chernoff con el azar real

Vas a lanzar monedas con el generador del curso y a medir la cola. Usa la carpeta `avanzados`, con `biblioteca.py` y el entorno virtual activado. Solo usa la biblioteca estándar. Guarda este programa como `chernoff.py`:

```
"""chernoff.py: cuatro cotas para la cola de n monedas (capítulo 2).

Lanza n monedas muchas veces y compara la frecuencia real de «al menos n/2 + t caras»
con las cotas de Markov, Chebyshev y Hoeffding-Chernoff y con el valor exacto.
Uso: python chernoff.py
"""
import math

from biblioteca import azar

def cola_exacta(n, t):
    """Pr[X >= n/2 + t] para X = número de caras en n monedas justas (suma de binomiales)."""
    return sum(math.comb(n, k) for k in range(math.ceil(n / 2 + t), n + 1)) / 2 ** n

def cotas(n, t):
    """Las tres cotas para Pr[X >= n/2 + t]; mu = n/2, sigma^2 = n/4, delta = t/mu."""
    mu, varianza = n / 2, n / 4
    return {
        "Markov": mu / (mu + t),
        "Chebyshev": varianza / t ** 2,
        "Chernoff": math.exp(-2 * t * t / n),
    }

if __name__ == "__main__":
    r = azar(42)
    for n, t, pruebas in ((100, 10, 20_000), (100, 15, 20_000), (1000, 30, 4_000)):
        umbral = n / 2 + t
        reales = sum(sum(r() < 0.5 for _ in range(n)) >= umbral for _ in range(pruebas))
        print(f"n = {n}, al menos {int(umbral)} caras ({pruebas} pruebas):")
        print(f"   frecuencia medida {reales / pruebas:.5f} | exacta {cola_exacta(n, t):.5f}")
        for nombre, valor in cotas(n, t).items():
            print(f"   cota de {nombre:<9} {valor:.5f}")
```

Y ejecútalo (tarda unos 15 segundos):

```
# Windows
py chernoff.py

# macOS y Linux
python3 chernoff.py
```

**Qué observar:** con $n = 100$ y 60 caras o más, la frecuencia medida es 0,0288 contra 0,02844 exacta, y las cotas son Markov 0,833, Chebyshev 0,25 y Chernoff 0,135: las tres se cumplen y ninguna es exacta. Con 65 caras la cola exacta es 0,00176 (medida 0,0020), Chebyshev dice 0,11 y Chernoff 0,011: la de Chernoff ya está a un factor de 6.

## Miller-Rabin: primalidad con error tan pequeño como se quiera (la teoría de números está en Matemáticas discretas)

¿Es primo un número de 1.024 bits? Dividir hasta la raíz es imposible. El **pequeño teorema de Fermat** (visto en [Teoría de números](https://aaramirez.github.io/matematicas-discretas/12-teoria-de-numeros.html) y [Congruencias](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html)) dice que si $n$ es primo, $a^{n-1} \equiv 1 \pmod n$ para todo $a$ no múltiplo de $n$. Probar muchas bases $a$ sería una prueba de primalidad, pero existen compuestos, los **números de Carmichael** (561 es el menor), que la pasan con toda base coprima a ellos.

**Miller-Rabin** endurece la prueba con una observación sobre raíces cuadradas: módulo un primo $p$, $x^2 \equiv 1$ implica que $p$ divide a $(x-1)(x+1)$, así que $x \equiv \pm 1$. Un número compuesto puede tener raíces cuadradas de 1 distintas de $\pm 1$ (**raíces no triviales**, *nontrivial square roots of 1*), y encontrar una lo delata. Se escribe $n - 1 = 2^s d$ con $d$ impar. Para una **base** $a$ se calcula la sucesión

$$
a^d,\; a^{2d},\; a^{4d},\; \dots,\; a^{2^{s}d} = a^{n-1} \pmod n,
$$

cada término el cuadrado del anterior. Se dice que $a$ es un **testigo** (*witness*) de que $n$ es compuesto si $a^d \not\equiv 1$ y ningún $a^{2^r d}$, con $0 \le r < s$, es $\equiv -1$. Si $n$ es primo, ninguna base es testigo: o $a^d \equiv 1$ y todos los siguientes valen 1, o en el primer término que vale 1 el anterior es una raíz de 1, así que vale $-1$.

*Diagrama: **La sucesión de cuadrados en dos números.** Con $n = 561$ y $a = 2$ la sucesión es $263 \to 166 \to 67 \to 1$: el 67 no es $\pm 1$ y sin embargo $67^2 \equiv 1 \pmod{561}$, una raíz cuadrada no trivial de 1, que no existe módulo un primo. Con $n = 13$ y $a = 2$ la sucesión llega a $-1$ ($8^2 = 64 \equiv 12$) y la prueba pasa. Abajo, la cota de error.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#02-diagrama-5))

**Teorema 2.5** (el error de Miller-Rabin (Rabin, 1980; Monier, 1980)). Si $n$ es impar y compuesto, al menos $3/4$ de las bases $a \in \{1, \dots, n-1\}$ son testigos. Por tanto, $k$ bases elegidas al azar e independientemente dejan pasar a un compuesto con probabilidad a lo más $4^{-k}$.

*La idea de la demostración* (se enuncia, no se desarrolla): se muestra que el conjunto de las bases que **no** son testigos está contenido en un subgrupo propio del grupo de las unidades módulo $n$ (si $n$ no es potencia de un primo, se usan las raíces no triviales que da el teorema chino del resto; si es potencia de un primo, se usa que $a^{n-1} \equiv 1$ solo para pocas bases). Un subgrupo propio tiene a lo más la mitad de los elementos, lo que da $1/2$; un conteo más fino por casos da el $1/4$. El número 9 es el caso extremo: de sus 8 bases, 2 (el 1 y el 8) no son testigos, justo $1/4$. Con $k = 20$ rondas el error es menor que $10^{-12}$, más pequeño que la probabilidad de que un rayo cósmico cambie un bit del cálculo.

Cada ronda cuesta $O(\log n)$ multiplicaciones modulares (exponenciación rápida). La prueba es un Monte Carlo de error unilateral: «compuesto» es siempre cierto, y «probablemente primo» se equivoca con probabilidad $\le 4^{-k}$. Hay versiones **deterministas**: Miller (1976) la dio bajo la hipótesis de Riemann generalizada (basta probar las bases hasta $2\ln^2 n$, según Bach, 1990), y Agrawal, Kayal y Saxena (2002, publicado en 2004) demostraron, sin hipótesis, que la primalidad está en P, aunque su algoritmo es mucho más lento en la práctica. Por eso las bibliotecas siguen usando Miller-Rabin: **rápido, simple y con un error que se elige** (los primos para RSA se ven en [RSA](https://aaramirez.github.io/criptografia/07-rsa.html)).

### Práctica (en la terminal): Prueba a Miller-Rabin contra un número que engaña a Fermat

Vas a programar la prueba y a probarla contra 561, el menor número de Carmichael. Usa la carpeta `avanzados`, con `biblioteca.py` y el entorno virtual activado. Solo usa la biblioteca estándar. Guarda este programa como `miller_rabin.py`:

```
"""miller_rabin.py: la prueba de Miller-Rabin contra los números que engañan a la de Fermat (capítulo 2).

Uso: python miller_rabin.py
"""
import math

from biblioteca import azar

def es_testigo(a, n, d, s):
    """True si a demuestra que n es compuesto (n - 1 = 2^s * d con d impar)."""
    x = pow(a, d, n)
    if x == 1 or x == n - 1:
        return False
    for _ in range(s - 1):
        x = x * x % n
        if x == n - 1:
            return False
    return True

def miller_rabin(n, rondas, r):
    """Devuelve False si n es compuesto (seguro) y True si «probablemente primo» (error <= 4^-rondas)."""
    if n < 2 or n % 2 == 0:
        return n == 2
    d, s = n - 1, 0
    while d % 2 == 0:
        d //= 2
        s += 1
    for _ in range(rondas):
        a = 2 + int(r() * (n - 3))          # una base al azar en [2, n-2]
        if es_testigo(a, n, d, s):
            return False
    return True

n = 561                                   # 3 * 11 * 17: el menor número de Carmichael
d, s = 35, 4                              # 560 = 2^4 * 35
fermat = sum(1 for a in range(1, n) if math.gcd(a, n) == 1 and pow(a, n - 1, n) == 1)
mentirosos = sum(1 for a in range(1, n) if not es_testigo(a, n, d, s))
print(f"561: {fermat} bases pasan la prueba de Fermat; solo {mentirosos} de 560 pasan Miller-Rabin")
print(f"     fracción de testigos: {1 - mentirosos / (n - 1):.3f} (el teorema promete al menos 0,75)")
r = azar(42)
for k in (1, 2, 5):
    errores = sum(miller_rabin(561, k, r) for _ in range(10_000))
    print(f"     con {k} ronda(s) se equivoca {errores / 10_000:.4f} de las veces (cota 4^-{k} = {4.0 ** -k:.4f})")
for n in (2 ** 61 - 1, 2 ** 61 + 1, 10 ** 18 + 9, 10 ** 18 + 7):
    print(f"{n}: {'probablemente primo' if miller_rabin(n, 20, r) else 'compuesto'}")
```

Y ejecútalo:

```
# Windows
py miller_rabin.py

# macOS y Linux
python3 miller_rabin.py
```

**Qué observar:** 561 es un número compuesto (3 · 11 · 17) que pasa la prueba de Fermat con **320** bases, pero solo **10 de sus 560 bases** pasan Miller-Rabin: el 98,2 % son testigos, lejos del 75 % que promete el teorema. Con una sola ronda se equivoca el 1,3 % de las veces (cota 25 %), con dos el 0,04 % (cota 6,25 %), con cinco ninguna vez en 10.000. Los primos grandes de 2⁶¹ − 1 y 10¹⁸ + 9 salen «probablemente primos»; los compuestos 2⁶¹ + 1 y 10¹⁸ + 7, «compuestos».

## Desaleatorizar: el método de las esperanzas condicionales

¿Se puede quitar el azar y conservar la garantía? A veces sí, con el **método de las esperanzas condicionales** (*method of conditional expectations*). Se explica con un problema donde el azar ya da una cota sin esfuerzo.

En el **corte máximo** (*max-cut*) se reparten los nodos de un grafo en dos lados para que **crucen** el mayor número de aristas posible (el contrario del corte mínimo; es NP-difícil, *NP-hard*). Si cada nodo se manda a un lado con una moneda justa, cada arista cruza con probabilidad $1/2$, y por linealidad $E[\text{corte}] = m/2$, con $m$ el número de aristas. Como un valor esperado es un promedio, **existe** una asignación con al menos $m/2$ aristas cruzadas. Para la ciudad, $m = 14$ y la cota es 7.

Para **construirla** sin tirar la moneda se fijan los nodos de uno en uno. Sea $E_k$ la esperanza del corte condicionada a lo ya decidido para los primeros $k$ nodos (los restantes siguen al azar). $E_0 = m/2$. Al decidir el nodo $k + 1$, $E_k$ es el promedio de dos números: la esperanza si va a un lado y la si va al otro. **Uno de los dos es al menos $E_k$**; se elige ese. Así $E_0 \le E_1 \le \dots \le E_n$, y $E_n$ es el valor del corte final. Calcular esas esperanzas es fácil: las aristas ya decididas valen 0 o 1 y las que tienen un extremo sin decidir valen $1/2$, de modo que la regla se reduce a «poner el nodo del lado donde cruzan **más** aristas hacia los ya colocados».

Con los barrios en el orden C, P, M, V, D, R, E, B, la regla (en empate, el lado 1) separa {C, M, D, R, B} de {P, V, E}, y el corte tiene **10** avenidas, más que los 7 garantizados (el óptimo, comprobado por fuerza bruta, también es 10). Es un algoritmo determinista y polinomial con garantía $\ge m/2$: el azar sirvió para **demostrar** que la cota existe y el método para construirla.

*Diagrama: **Los 8 pasos sobre la ciudad.** A la izquierda, el resultado: los barrios del lado A (C, M, D, R, B) y del lado B (P, V, E), con las 10 avenidas que cruzan en línea gruesa. A la derecha, cada paso: se cuentan los vecinos ya colocados en cada lado y el barrio va al lado contrario al de la mayoría (en empate, al A). Abajo, la esperanza del corte condicionada a lo decidido: parte en 7 ($m/2$), sube o se queda igual en cada paso y termina en 10, el valor del corte.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html#02-diagrama-6))

El método funciona cuando las esperanzas condicionales se calculan en tiempo polinomial. Otra ruta, para algoritmos que usan pocas monedas independientes, es reemplazar los bits aleatorios por un generador pseudoaleatorio con semilla corta y probar todas las semillas; así se desaleatoriza todo lo que solo exige independencia por pares (el hashing universal del [capítulo 3](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html) es el ejemplo). Si **todo** algoritmo aleatorizado eficiente se puede desaleatorizar ($\mathrm{P} = \mathrm{BPP}$) es una pregunta abierta, aunque Impagliazzo y Wigderson (1997) la reducen a una hipótesis de dureza para circuitos.

## La idea clave

**El azar en el algoritmo, no en los datos: la garantía vale para cualquier entrada.** Un algoritmo Las Vegas siempre acierta y su tiempo es una variable aleatoria (quicksort: $2(n+1)H_n - 4n$ comparaciones esperadas); un Monte Carlo corre en tiempo fijo y se equivoca con probabilidad acotada, que la repetición independiente lleva tan abajo como se quiera (Karger acierta con probabilidad al menos $2/(n(n-1))$ y $\frac{n(n-1)}{2}\ln n$ corridas bastan; Miller-Rabin falla a lo más $4^{-k}$). Markov, Chebyshev y Chernoff miden cuánto se aleja el azar de su promedio, con colas cada vez más delgadas, y el método de las esperanzas condicionales convierte una existencia probabilística en un algoritmo determinista.

## Pruébate

### Pruébate

- **En el quicksort aleatorizado, ¿con qué probabilidad se comparan el segundo y el tercer elemento más pequeños? ¿Y el más pequeño con el más grande de $n$?**
  Respuesta: El segundo y el tercero son consecutivos en el orden ($j - i + 1 = 2$): $2/2 = 1$, siempre se comparan (uno es el pivote o están juntos hasta que uno lo es). El menor y el mayor: $2/n$, solo si uno de los dos extremos es el primer pivote.
- **Con la cota $2/(n(n-1))$ y $n = 8$, ¿cuántas corridas de Karger bastan para fallar a lo más una vez de cada cien?**
  Respuesta: $p \ge 2/56$ y $(1 - p)^N \le 0{,}01$ exige $N \ge \ln 100/(-\ln(1 - 2/56)) \approx 127$. Con la frecuencia observada en la ciudad (0,404) bastan 9.
- **Lanzas 1.000 monedas justas. Acota $\Pr[X \ge 600]$ con Markov, Chebyshev y Chernoff.**
  Respuesta: Con $\mu = 500$: Markov $500/600 = 0{,}83$; Chebyshev, con $\sigma^2 = 250$ y $t = 100$, $250/10^4 = 0{,}025$; Chernoff $e^{-2 \cdot 100^2/1000} = e^{-20} \approx 2 \cdot 10^{-9}$. Las tres son correctas; la última es la que dice cuán raro es el suceso.
- **¿Cuántas rondas de Miller-Rabin hacen falta para que el error sea menor que $2^{-80}$?**
  Respuesta: $4^{-k} < 2^{-80}$ exige $2k > 80$, o sea $k = 41$ (con el peor caso de la cota; en la práctica, para un compuesto elegido al azar el error por ronda es mucho menor).
- **¿Cómo se convierte un algoritmo Monte Carlo con error unilateral $1/2$ en uno con error $10^{-6}$? ¿Y un Las Vegas en un Monte Carlo?**
  Respuesta: Se repite 20 veces con monedas independientes: $2^{-20} \approx 10^{-6}$. Un Las Vegas con tiempo esperado $\tau$ se corta a $2\tau$: por Markov falla (no termina) con probabilidad a lo más $1/2$.
- **En el corte máximo, ¿por qué la regla «poner el nodo del lado donde cruzan más aristas hacia los ya colocados» garantiza al menos $m/2$?**
  Respuesta: Porque equivale a elegir, en cada paso, el lado con la esperanza condicional mayor; como la esperanza es el promedio de las dos opciones, ninguna elección la baja, y empezó en $m/2$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. El principio minimax de Yao se aplica a un caso concreto: ¿cómo prueba que todo algoritmo aleatorizado que ordena por comparaciones necesita $\Omega(n \log n)$ comparaciones esperadas, y qué distribución de entradas usa?
   Pista: busca «Yao's minimax principle randomized lower bound».
2. El algoritmo de **Karger y Stein** mejora la probabilidad de $1/n^2$ a $1/\log n$ con una recursión. ¿Por qué se contrae justo hasta $n/\sqrt{2}$ nodos antes de bifurcar, y no hasta $n/2$ o $n/4$?
   Pista: busca «Karger Stein recursive contraction algorithm analysis».
3. La identidad de dos polinomios dados como circuitos se verifica en tiempo aleatorizado evaluándolos en un punto al azar (**lema de Schwartz-Zippel**). ¿Cómo se enuncia, cuánto vale el error, y por qué no se conoce un algoritmo determinista igual de rápido?
   Pista: busca «Schwartz-Zippel lemma polynomial identity testing».
4. En «Prime and Prejudice» (2018) se atacaron las pruebas de primalidad de varias bibliotecas con números compuestos fabricados. ¿Cómo engañaron a Miller-Rabin, y por qué el modelo «bases aleatorias» deja de valer?
   Pista: busca «Prime and Prejudice primality testing under adversarial conditions».
5. Chebyshev solo pide independencia **por pares**, mientras que Chernoff pide independencia total. ¿Qué cota se obtiene con independencia de $k$ vías y para qué sirve en hashing?
   Pista: busca «k-wise independence tail bounds Schmidt Siegel Srinivasan».

## Para saber más

### Para saber más

- [Michael Mitzenmacher, página personal](https://www.eecs.harvard.edu/~michaelm/) · autor de Probability and Computing (con Upfal), el texto de referencia: variables indicadoras, Chernoff, Karger y Miller-Rabin, en inglés
- [Randomized algorithm (Wikipedia)](https://en.wikipedia.org/wiki/Randomized_algorithm) · Las Vegas, Monte Carlo y la historia del libro clásico de Motwani y Raghavan (1995), en inglés
- [Karger's algorithm (Wikipedia)](https://en.wikipedia.org/wiki/Karger%27s_algorithm) · el algoritmo con su análisis, en inglés
- [Miller-Rabin primality test (Wikipedia)](https://en.wikipedia.org/wiki/Miller%E2%80%93Rabin_primality_test) · el algoritmo, los números fuertemente pseudoprimos y las bases deterministas, en inglés
- [Chernoff bound (Wikipedia)](https://en.wikipedia.org/wiki/Chernoff_bound) · las formas aditiva y multiplicativa, en inglés
- [Python: PYTHONHASHSEED](https://docs.python.org/3/using/cmdline.html#envvar-PYTHONHASHSEED) · la semilla aleatoria del hash de textos, en inglés
