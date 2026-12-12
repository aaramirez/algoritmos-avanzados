---
titulo: "Hashing avanzado"
curso: "Algoritmos avanzados"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Hashing avanzado

*Biblioteca Ejemplo guarda millones de títulos y quiere buscar sin leer disco, repartirlos entre servidores que entran y salen, y encontrar las ediciones casi idénticas de un mismo libro. Todo eso lo resuelve una idea: elegir la función hash al azar de una familia con propiedades demostrables. Este capítulo presenta el hashing universal de Carter y Wegman con su prueba, la tabla perfecta de dos niveles, el hashing cuckoo con búsqueda en dos lecturas, el filtro de Bloom con su fórmula, el hashing consistente y la combinación de MinHash y LSH que detecta copias sin comparar todos los pares.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html.

El material de Computación está en proceso de curado: puede tener errores.

## Hashing universal (Carter y Wegman, 1979) y la independencia de *k* vías

Una tabla hash promete tiempo constante **en promedio**, pero el promedio es sobre las llaves: si un adversario conoce la función hash, elige $n$ llaves que caigan en la misma casilla y la tabla tarda $\Theta(n)$ por búsqueda. El remedio es el del capítulo 2: tirar la moneda **dentro** del algoritmo. Se fija una **familia** $\mathcal{H}$ de funciones de un universo $U$ a $\{0, \dots, m-1\}$ y, al crear la tabla, se **sortea** una $h \in \mathcal{H}$ que el adversario no ve.

> **Imagínalo así.** El reparto de un mazo de cartas. Si el crupier siempre reparte igual, un tramposo que lo sabe coloca las cartas a su favor. Si el crupier **baraja** antes de cada mano con un procedimiento que ninguna colocación del mazo puede anticipar, ya no hay un mazo «malo». La función hash sorteada es esa barajada: el peor caso deja de ser una entrada concreta y pasa a ser mala suerte con probabilidad pequeña.

Una familia $\mathcal{H}$ es **universal** (de ahí el **hashing universal**, *universal hashing*) si, para cualesquiera dos llaves distintas $x \ne y$ de $U$, $\Pr_{h \in \mathcal{H}}[h(x) = h(y)] \le 1/m$. Es la probabilidad de colisión de una función perfectamente aleatoria, y eso basta para el análisis: por linealidad de la esperanza, una llave $x$ comparte casilla con en promedio $\le (n-1)/m$ de las otras $n - 1$ llaves guardadas, y la lista de su casilla tiene longitud esperada $\le 1 + n/m$, **para cualquier conjunto de llaves**.

Carter y Wegman (1979) dieron una familia concreta. Se toma un primo $p \ge |U|$ y se define

$$
h_{a,b}(x) = \bigl((a x + b) \bmod p\bigr) \bmod m, \qquad a \in \{1, \dots, p-1\},\; b \in \{0, \dots, p-1\}.
$$

Sortear $h$ es sortear los dos números $a$ y $b$. Con $p = 101$, $m = 8$, $a = 3$ y $b = 7$, la llave 12 cae en $((36 + 7) \bmod 101) \bmod 8 = 43 \bmod 8 = 3$.

**Teorema 3.1** (la familia de Carter y Wegman es universal). Si $p$ es primo, $x \ne y$ son enteros de $\{0, \dots, p-1\}$ y $(a, b)$ se elige uniformemente, entonces $\Pr[h_{a,b}(x) = h_{a,b}(y)] \le 1/m$.

**Demostración · [Teorema 3.1](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#c3-universal).** Sea $r = (a x + b) \bmod p$ y $s = (a y + b) \bmod p$. Como $x \ne y$ y $p$ es primo, $r \ne s$: restando, $r - s \equiv a(x - y)$, que no es 0 porque $a \ne 0$ y $x - y$ es invertible módulo $p$.

La correspondencia $(a, b) \mapsto (r, s)$ es una **biyección** entre los $p(p-1)$ pares con $a \ne 0$ y los $p(p-1)$ pares ordenados con $r \ne s$: dados $r \ne s$ se recuperan $a = (r - s)(x - y)^{-1} \bmod p$ y $b = (r - a x) \bmod p$. Entonces elegir $(a, b)$ uniforme equivale a elegir $(r, s)$ uniforme entre los pares distintos.

Hay colisión cuando $r \equiv s \pmod m$. Para un $r$ fijo, los valores $s \in \{0, \dots, p-1\}$ con $s \ne r$ y $s \equiv r \pmod m$ son a lo más $\lceil p/m \rceil - 1 \le (p-1)/m$. Así,

$$
\Pr[\text{colisión}] \le \frac{p \cdot (p-1)/m}{p(p-1)} = \frac{1}{m}. \qquad \blacksquare
$$

∎

**Independencia de $k$ vías** (*$k$-wise independence*). Universal es una condición sobre pares y solo sobre las colisiones. Una familia es **$k$-independiente** si, para $k$ llaves distintas cualesquiera, sus valores hash son independientes y uniformes. Con $h(x) = (a x + b) \bmod p$, **sin** el último módulo $m$ y con $a \in \{0, \dots, p-1\}$ (también $a = 0$: con $a \ne 0$ los pares solo cubren los $p(p-1)$ pares distintos y no serían uniformes sobre los $p^2$), los pares $(h(x), h(y))$ son uniformes en todos los $p^2$ pares: es la misma biyección, ahora con $a$ libre, y por eso es **2-independiente**. En general, un polinomio aleatorio $c_{k-1}x^{k-1} + \dots + c_1 x + c_0 \bmod p$ es $k$-independiente (la matriz de Vandermonde de $k$ puntos distintos es invertible). Cuanto mayor $k$, más semilla (los $k$ coeficientes) y más costo por evaluación, pero también más garantías:

- 2 vías bastan para Chebyshev y para el análisis de listas encadenadas; MinHash, en cambio, pide familias **min-independientes** (*min-wise independent*) o una función tratada como aleatoria, que es lo que supone el laboratorio;
- el **sondeo lineal** (*linear probing*) necesita 5 vías para tiempo esperado constante (Pagh, Pagh y Ružić, 2007); con solo 4 puede degradarse a $\Theta(\log n)$ (Pătraşcu y Thorup, 2010);
- los bosquejos del capítulo 10 (Count-Min, Count Sketch) usan 2 y 4 vías.

Las funciones `hash32(x, i)` que usa este curso en los laboratorios y prácticas son una familia **práctica**: mezclan bien en la práctica, pero no está demostrado que sean universales. La teoría de este capítulo se cumple para $h_{a,b}$; los números medidos, para la familia práctica, quedan cerca. Esa brecha entre lo demostrado y lo usado es normal en el área.

> **En la práctica.** Los lenguajes no sortean $a$ y $b$ en cada tabla, pero sí protegen la función hash de los textos con una clave secreta aleatoria por proceso (SipHash, mencionado en el capítulo 2), y varios mapas de lenguajes modernos pasan de listas a árboles cuando una casilla se llena demasiado. La idea es la de esta sección: que el adversario no conozca la función.

## Hashing perfecto de dos niveles (Fredman, Komlós y Szemerédi)

Un diccionario **estático** (el conjunto de llaves no cambia: el índice de un libro impreso, las palabras reservadas de un lenguaje) puede responder en **tiempo constante en el peor caso**, no solo en promedio: es el **hashing perfecto** (*perfect hashing*). Fredman, Komlós y Szemerédi (1984, de ahí las siglas **FKS**) lo lograron con **dos niveles** y $O(n)$ espacio.

El primer nivel usa una $h$ universal con $m = n$ casillas; cada casilla $i$ recibe $b_i$ llaves. En lugar de una lista, cada casilla con $b_i \ge 1$ lleva su **propia tabla** de $b_i^2$ casillas y su propia $h_i$ universal, repetida hasta que **no haya colisiones** dentro de la casilla. Buscar es leer $h(x)$, ir a esa tabla y leer $h_i(x)$: dos lecturas.

*Diagrama: **Ocho llaves en dos niveles.** El primer nivel, con $h(x) = ((3x + 7) \bmod 101) \bmod 8$, reparte las llaves 12, 25, 37, 58, 63, 71, 84 y 96 en ocho cubetas. Las cubetas con una llave llevan una tabla de 1 casilla; las dos con dos llaves (37 y 84, 25 y 71) llevan una de 4 casillas, donde una función propia las separa. En total, $8 + 12 = 20$ casillas para 8 llaves.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#03-diagrama-1))

**Teorema 3.2** (el espacio de FKS es lineal). Si $h$ es universal con $m = n$ casillas, el primer nivel cumple $E\bigl[\sum_i b_i^2\bigr] < 2n$. Por tanto, con probabilidad al menos $1/2$ se tiene $\sum_i b_i^2 < 4n$, y entonces el espacio total, $n + \sum b_i^2$, es menor que $5n$.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#c3-fks).** Se cuentan los pares ordenados de llaves que caen juntas: $b_i^2 = b_i + 2\binom{b_i}{2}$, así que $\sum_i b_i^2 = n + 2C$, donde $C$ es el número de **pares** $\{x, y\}$ que colisionan. Por universalidad y linealidad, $E[C] \le \binom{n}{2}\cdot\frac{1}{n} = \frac{n-1}{2}$. Entonces

$$
E\Bigl[\sum_i b_i^2\Bigr] \le n + 2 \cdot \frac{n-1}{2} = 2n - 1 < 2n.
$$

Como $\sum b_i^2 \ge 0$, la desigualdad de Markov da $\Pr[\sum b_i^2 \ge 4n] \le 2n/4n = 1/2$. $\blacksquare$

∎

Falta el segundo nivel. En una casilla con $b$ llaves y una tabla de $b^2$ casillas, el número esperado de pares que colisionan es a lo más $\binom{b}{2}/b^2 < 1/2$. Por Markov, la probabilidad de **alguna** colisión es menor que $1/2$: en promedio se necesitan menos de 2 intentos por casilla. Se repite todo el primer nivel si la suma de cuadrados es grande y cada tabla pequeña si colisiona; el costo total esperado de la construcción es $O(n)$.

En el ejemplo, la suma $1 + 4 + 4 + 1 + 1 + 1 = 12$ es menor que $2n = 16$ (otros sorteos son peores: con $a = 5$ y $b = 11$ la suma es 34). El hashing perfecto no admite inserciones; para un conjunto que cambia, el cuckoo de la sección siguiente da la misma búsqueda en dos lecturas con inserción rápida.

## Hashing cuckoo: dos lugares posibles y búsqueda en tiempo constante

El **hashing cuckoo** (Pagh y Rodler, 2001) debe su nombre al cuco, que pone su huevo en nido ajeno y empuja a los que encuentra. Hay **dos tablas** $T_1$ y $T_2$ de $m$ casillas y dos funciones $h_1$, $h_2$. Cada llave $x$ vive **siempre** en $T_1[h_1(x)]$ o en $T_2[h_2(x)]$. Buscar son dos lecturas, en el peor caso; borrar es vaciar la casilla.

**Insertar** $x$: se pone en $T_1[h_1(x)]$. Si la casilla estaba ocupada por $y$, $y$ se desaloja y se manda a su **otra** casilla, $T_2[h_2(y)]$, desalojando a quien esté, y así alternando. Si la cadena termina en una casilla vacía, listo. Si pasa de unos $4\lceil\log_2 2m\rceil$ pasos, se supone un ciclo, se **sortean** dos funciones nuevas y se reinsertan todas las llaves.

*Diagrama: **Insertar la llave 8 con tres desalojos.** El 8 entra en $T_1[1]$ y desaloja al 7, que va a $T_2[2]$ y desaloja al 5, que vuelve a $T_1[1]$ y desaloja al 8, que ahora cae en $T_2[7]$ (vacía). A la derecha, las casillas que cambiaron (en naranja).* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#03-diagrama-2))

**Por qué funciona (y por qué hasta la mitad).** Se dibuja un grafo cuyos **nodos** son las $2m$ casillas y cuyas **aristas** son las llaves, cada una uniendo $T_1[h_1(x)]$ con $T_2[h_2(x)]$. Colocar todas las llaves equivale a **orientar** cada arista hacia la casilla donde vive, con una llave por casilla. Eso es posible si y solo si cada componente conexa tiene a lo más **un ciclo** (si tiene dos, hay más aristas que nodos). Con funciones aleatorias, el grafo es un grafo aleatorio bipartito, y es conocido que con $n$ aristas sobre $2m$ nodos las componentes son pequeñas y casi todas son árboles mientras $n < m$, o sea mientras la carga $n/(2m)$ sea menor que $1/2$; al pasar de $1/2$ aparece una componente gigante con muchos ciclos y las inserciones fallan. De ahí el teorema de Pagh y Rodler: con $m \ge (1 + \varepsilon)n$, la inserción tarda $O(1)$ esperado (amortizado) y la probabilidad de tener que rehacer es $O(1/n)$.

> **Laboratorio interactivo: Hashing cuckoo: inserta llaves y mira los desalojos en cadena hasta que hace falta rehacer la tabla**
>
> Inserta los títulos 1, 2, 3… con «Insertar una llave» y mira, en naranja, las casillas que movió la última inserción. Con 16 casillas por tabla y semilla 42 caben 16 llaves (carga 1/2) con 9 desalojos en total y ninguna rehecha; con 64 casillas, las 64 llaves fuerzan una rehecha. Pulsa «Pasar de la mitad» y mira cómo las rehechas se multiplican: más allá de la carga 1/2 la tabla casi nunca logra colocar todo. «Otra semilla» cambia el par de funciones.
>
> Las llaves son los títulos 1, 2, 3… Cada una tiene dos casillas posibles, hash(x, 2r+1) y hash(x, 2r+2) módulo m, donde r cuenta las veces que se rehízo la tabla. Si la casilla elegida está ocupada, la llave que estaba se desaloja y va a su otra casilla, y así en cadena; si la cadena pasa de 4·⌈log₂ 2m⌉ pasos, se elige otro par de funciones (r + 1) y se reinsertan todas. Con la semilla 42 y m = 64, las 64 llaves (carga 1/2) fuerzan una rehecha; con m = 16 y hasta 16 llaves no hace falta ninguna. Con m = 64 las casillas son tan angostas que no caben los números: se ven solo los colores.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#03-lab-2

Hay variantes con $d$ funciones y casillas que guardan varias llaves, que llenan la tabla al 90 % o más con la misma búsqueda de pocas lecturas, y por eso aparecen en tablas de enrutamiento de equipos de red y en cachés. Una desventaja: la tabla hay que **rehacerla** de vez en cuando, y esa operación cuesta $O(n)$.

## Filtros de Bloom: pertenencia con falsos positivos controlados

Biblioteca Ejemplo guarda sus índices en disco. Antes de pagar una lectura de disco para saber si el título 7.123.456 existe, quiere una respuesta rápida desde memoria: «seguro no está» o «quizá está». Un **filtro de Bloom** (*Bloom filter*, Burton Bloom, 1970) es un arreglo de $m$ bits, todos en 0, y $k$ funciones hash. **Agregar** $x$: poner en 1 los bits $h_1(x), \dots, h_k(x)$. **Preguntar** por $x$: si **algún** bit está en 0, **seguro no está**; si todos están en 1, **quizá está**.

*Diagrama: **Un filtro de 20 bits con 3 funciones.** Se agregan los títulos 1, 2 y 3. El título 4 tiene un bit en 0 (el 17): seguro no está. El título 41, que nunca se agregó, cae justo en tres bits que otros títulos ya marcaron: el filtro dice «quizá está» y se equivoca. Los falsos negativos no existen: un título agregado marcó todos sus bits y nunca se borran.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#03-diagrama-3))

**La tasa de falsos positivos.** Tras agregar $n$ títulos, cada bit se puso en 1 por cada uno de los $kn$ intentos con probabilidad $1/m$, así que sigue en 0 con probabilidad $(1 - 1/m)^{kn} \approx e^{-kn/m}$. Un título que no está pasa la prueba si sus $k$ bits caen en unos, con lo que

$$
\varepsilon \approx \bigl(1 - e^{-kn/m}\bigr)^k.
$$

Es una aproximación (los bits no son independientes); Bose et al. (2008) mostraron que subestima ligeramente la tasa real. Con $n = 1.000$ títulos, $m = 10.000$ bits y $k = 7$, la fórmula da **0,00819**, y el filtro con el código del curso mide 0,0091.

**El mejor $k$.** Sea $p = e^{-kn/m}$ la fracción de bits en 0. Entonces $k = -(m/n)\ln p$ y $\varepsilon = \exp\bigl(-(m/n)\ln p\,\ln(1-p)\bigr)$. El producto $\ln p \cdot \ln(1-p)$ es simétrico en $p \leftrightarrow 1-p$ y se maximiza en $p = 1/2$. Por tanto, el mejor $k$ es

$$
k^\ast = \frac{m}{n}\ln 2,
$$

con la **mitad de los bits en 1**, y entonces $\varepsilon = 2^{-k^\ast} = (0{,}6185)^{m/n}$. Despejando, para una tasa $\varepsilon$ hacen falta

$$
\frac{m}{n} = \frac{\log_2(1/\varepsilon)}{\ln 2} \approx 1{,}44\,\log_2\frac{1}{\varepsilon}\ \text{bits por título}.
$$

Un 1 % de falsos positivos cuesta 9,6 bits por título, $k = 7$; un 0,1 %, 14,4 bits, $k = 10$. El número **no depende** de qué tan largos sean los títulos. Cualquier estructura con esa tasa necesita al menos $\log_2(1/\varepsilon)$ bits por elemento, así que Bloom paga un 44 % de más.

> **Laboratorio interactivo: Un filtro de Bloom: mueve el tamaño y el número de funciones hash y mira la tasa de falsos positivos contra la fórmula**
>
> Mueve $n$, $m$ y $k$ y mira cómo se llena el filtro. La curva muestra la fórmula contra $k$ y el punto naranja lo medido con 20.000 preguntas. Con $k$ muy pequeño el filtro queda medio vacío y con $k$ muy grande se llena y vuelve a fallar: el mínimo está en $(m/n)\ln 2$, con la mitad de los bits en 1. El botón «Un filtro pequeño» (5 bits por título) da 9 % de falsos positivos; el del capítulo (10 bits, $k = 7$) da 0,8 % y mide 0,9 %.
>
> Se guardan los títulos 1 a n con las funciones hash(x, 1) … hash(x, k) del curso (módulo m) y se pregunta por 20.000 títulos que no están (n + 1 a n + 20.000): cada «quizá está» es un falso positivo. Los guardados nunca fallan (no hay falsos negativos). Con n = 1.000, m = 10.000 y k = 7 la fórmula da 0,00819 y el filtro mide 0,0091. La fórmula supone bits independientes, lo que no es exacto: con filtros muy llenos queda un poco por debajo de lo medido.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#03-lab-1

### Práctica (en la terminal): Mide los falsos positivos de un filtro de Bloom y compara con la fórmula

Usa la carpeta `avanzados` de la práctica del capítulo 1, con el entorno virtual activado y `biblioteca.py` dentro. Solo usa la biblioteca estándar. Guarda este programa como `bloom.py`:

```
"""bloom.py: un filtro de Bloom para los títulos de la biblioteca (capítulo 3).

Inserta los títulos 1 a n, pregunta por 20.000 títulos que NO están y mide cuántas veces el filtro
dice «quizá está» (un falso positivo). Compara con la fórmula (1 - e^(-kn/m))^k.
Uso: python bloom.py
"""
import math

from biblioteca import hash32

class Bloom:
    def __init__(self, m, k):
        self.m, self.k = m, k
        self.bits = bytearray(m)            # un byte por bit: más simple que empaquetar

    def _posiciones(self, x):
        return [hash32(x, i) % self.m for i in range(1, self.k + 1)]

    def agregar(self, x):
        for p in self._posiciones(x):
            self.bits[p] = 1

    def quiza_esta(self, x):
        return all(self.bits[p] for p in self._posiciones(x))

def falsos_positivos_teoricos(n, m, k):
    return (1 - math.exp(-k * n / m)) ** k

def medir(n, m, k, pruebas=20_000):
    f = Bloom(m, k)
    for titulo in range(1, n + 1):
        f.agregar(titulo)
    assert all(f.quiza_esta(t) for t in range(1, n + 1))        # nunca hay falsos negativos
    falsos = sum(f.quiza_esta(t) for t in range(n + 1, n + 1 + pruebas))
    return falsos / pruebas, sum(f.bits) / m

if __name__ == "__main__":
    n, m = 1000, 10_000
    print(f"n = {n} títulos, m = {m} bits ({m // n} por título). k óptimo = (m/n) ln 2 = {m / n * math.log(2):.2f}")
    print(f"{'k':>3} {'bits en 1':>10} {'medido':>9} {'fórmula':>9}")
    for k in (1, 2, 3, 5, 7, 10, 14):
        medido, llenos = medir(n, m, k)
        print(f"{k:>3} {llenos:>10.3f} {medido:>9.5f} {falsos_positivos_teoricos(n, m, k):>9.5f}")

    print("\nCuántos bits por título para una tasa objetivo (con el k óptimo):")
    for eps in (0.1, 0.01, 0.001):
        bits = math.log2(1 / eps) / math.log(2)                  # 1,44 log2(1/eps)
        print(f"  tasa {eps}: {bits:.1f} bits por título y k = {round(bits * math.log(2))}")
```

Y ejecútalo:

```
# Windows
py bloom.py

# macOS y Linux
python3 bloom.py
```

**Qué observar:** con $n = 1.000$ y $m = 10.000$, el $k$ óptimo teórico es 6,93, y el mínimo medido está entre 5 y 7 (0,0098 con $k = 5$ y 0,0091 con $k = 7$). La fórmula acierta con $k$ pequeño ($k = 3$: 0,0174 contra 0,0171) pero **subestima** cuando el filtro se llena ($k = 10$: 0,0102 contra 0,0120; $k = 14$: 0,0190 contra 0,0196). Con $k = 7$, la mitad de los bits (0,507) está en 1. La tabla final da los bits por título para una tasa: 4,8 para 10 %, 9,6 para 1 %, 14,4 para 0,1 %.

> **En la práctica.** **Bigtable** (Google, 2006), **Cassandra** y **HBase** guardan un filtro de Bloom por cada archivo ordenado en disco: antes de leer el archivo para buscar una fila, preguntan al filtro, y la inmensa mayoría de las lecturas de filas inexistentes se evita con un par de lecturas en memoria. El filtro de Bloom no permite borrar ni listar; las variantes con contadores (*counting Bloom filter*) o con huellas (*cuckoo filter*, Fan et al., 2014) permiten borrar.

## Hashing consistente: repartir llaves entre servidores que entran y salen (su uso está en Sistemas distribuidos)

Biblioteca Ejemplo reparte sus títulos entre servidores `s1`, `s2`, `s3` y `s4` con la regla $\text{servidor} = h(\text{título}) \bmod N$. Funciona, hasta que entra un quinto servidor: ahora $N = 5$ y casi todos los títulos cambian de servidor. Con los 1.000 títulos del curso, al pasar de 4 a 5 servidores **cambian 795** (cerca de $4/5$). Cada cambio es un título que hay que copiar y una caché que queda fría.

El **hashing consistente** (*consistent hashing*, Karger, Lehman, Leighton, Panigrahy, Levine y Lewin, 1997) coloca tanto las llaves como los servidores sobre un **anillo** (los enteros de $0$ a $2^{32}-1$, con el último pegado al primero). Un servidor ocupa uno o más **puntos** del anillo (el hash de su nombre); una llave pertenece al **primer punto de servidor que encuentra** yendo en sentido horario desde su posición.

*Diagrama: **El anillo con 4 servidores y con 5.** Los 40 puntos sobre el anillo son títulos, pintados con el color del servidor dueño; los círculos son puntos de servidor. Al entrar $s_5$ solo cambian de dueño (y van todos a $s_5$) los títulos que caen justo antes de sus puntos: 11 de 40, contra 32 de 40 con la regla «hash módulo $N$».* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#03-diagrama-4))

Al entrar un servidor se mueven **solo** las llaves de los tramos que él ocupa: en promedio $1/(N+1)$ de todas, y todas hacia el nuevo; si sale, solo se mueven las suyas, que pasan a sus sucesores. Un servidor con un solo punto tiene un tramo de tamaño muy variable, de modo que se le dan $v$ **nodos virtuales** (*virtual nodes*): $v$ puntos, cada uno el hash de «nombre#$j$». Con $v = \Theta(\log N)$ la carga de cada servidor queda dentro de un factor constante del promedio con alta probabilidad (resultado de Karger et al.; aquí se enuncia sin demostrar).

### Práctica (en la terminal): Mide cuántos títulos se mueven al entrar un servidor, con y sin nodos virtuales

Usa la carpeta `avanzados`, con `biblioteca.py` y el entorno virtual activado. Solo usa la biblioteca estándar. Guarda este programa como `anillo.py`:

```
"""anillo.py: hashing consistente para repartir títulos entre servidores (capítulo 3).

Reparte los títulos 1 a 1000 entre s1 a s4 y mira cuántos cambian de servidor cuando entra s5:
con el anillo y con la regla «hash módulo número de servidores».
Uso: python anillo.py
"""
from bisect import bisect_left

from biblioteca import fnv1a, hash32

class Anillo:
    def __init__(self, servidores, nodos_virtuales=100):
        # cada servidor ocupa varios puntos del anillo (de 0 a 2^32 - 1)
        self.puntos = sorted((fnv1a(f"{s}#{j}"), s) for s in servidores for j in range(nodos_virtuales))
        self.posiciones = [p for p, _ in self.puntos]

    def duenio(self, titulo):
        """El primer servidor que se encuentra yendo en sentido horario desde el título."""
        i = bisect_left(self.posiciones, hash32(titulo, 0))
        return self.puntos[i % len(self.puntos)][1]

if __name__ == "__main__":
    titulos = range(1, 1001)
    s4 = ["s1", "s2", "s3", "s4"]
    s5 = s4 + ["s5"]
    print("Al entrar s5 (de 4 a 5 servidores) se esperan 1000/5 = 200 títulos movidos.\n")
    print(f"{'nodos virtuales':>16} {'títulos movidos':>16} {'cargas con 5 servidores (s1..s5)':>34}")
    for v in (1, 10, 100, 1000):
        antes, despues = Anillo(s4, v), Anillo(s5, v)
        movidos = sum(antes.duenio(t) != despues.duenio(t) for t in titulos)
        cargas = [sum(despues.duenio(t) == s for t in titulos) for s in s5]
        print(f"{v:>16} {movidos:>16} {str(cargas):>34}")
    modulo = sum(hash32(t, 0) % 4 != hash32(t, 0) % 5 for t in titulos)
    print(f"\nCon «hash módulo N» cambian de servidor {modulo} de 1000 títulos.")
```

Y ejecútalo:

```
# Windows
py anillo.py

# macOS y Linux
python3 anillo.py
```

**Qué observar:** al entrar `s5` se esperan 200 títulos movidos, un quinto del total. Con **un** punto por servidor se mueven 105 y las cargas con 5 servidores son 311, 137, 357, 90 y 105: muy desparejas. Con 10, 100 y 1.000 puntos virtuales se mueven 139, 147 y 221, y con 1.000 las cargas son 194, 203, 184, 198 y 221, casi parejas. Con «hash módulo $N$» se mueven **795**. El costo es memoria: 5.000 puntos que hay que mantener ordenados para buscar el sucesor con búsqueda binaria.

> **En la práctica.** **Amazon Dynamo** (2007), **Apache Cassandra** y las bibliotecas de clientes de **memcached** con distribución «ketama» usan hashing consistente con nodos virtuales para ubicar datos o cachés. La partición por rangos y por hash, y qué hacer cuando un nodo se cae, se estudian en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/06-particionado.html).

## Similitud de Jaccard, MinHash y LSH: los libros casi idénticos de la biblioteca

La biblioteca tiene muchas ediciones de un mismo libro, con diferencias pequeñas: una palabra modernizada, una coma, una nota. Para encontrarlas hay que comparar millones de textos, y comparar todos los pares es cuadrático. Se necesita una **medida de parecido** y una forma de **resumir cada texto** en pocos números.

**Tejas y Jaccard.** Cada texto se parte en **tejas** (*shingles*): los grupos de 3 palabras consecutivas (en minúsculas y sin puntuación). Un texto pasa a ser un conjunto de tejas. La **similitud de Jaccard** de dos conjuntos es

$$
J(A, B) = \frac{|A \cap B|}{|A \cup B|} \in [0, 1].
$$

Con las dos ediciones del comienzo del Quijote del curso (una dice «de la Mancha… no ha mucho tiempo», la otra «de La Mancha… no hace mucho tiempo»), cada una tiene 31 tejas; comparten 28 y la unión tiene 34, así que $J = 28/34 = 0{,}824$. Solo difieren 3 tejas por cada lado, las que tocan «ha» o «hace».

**MinHash** (Broder, 1997) resume un conjunto en una **firma** de $K$ números: para cada una de $K$ funciones hash $h_1, \dots, h_K$, el **mínimo** de $h_j$ sobre las tejas del conjunto.

**Teorema 3.3** (MinHash estima Jaccard). Para una función hash aleatoria $h$ sin empates, $\Pr[\min h(A) = \min h(B)] = J(A, B)$.

**Demostración · [Teorema 3.3](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#c3-minhash).** Se mira la unión $A \cup B$. Como $h$ es aleatoria, el elemento de $A \cup B$ con el menor valor de $h$ es **uniforme** sobre los $|A \cup B|$ elementos. Llamémoslo $z$. Si $z \in A \cap B$, entonces $\min h(A) = h(z) = \min h(B)$. Si $z$ está solo en $A$, $\min h(A) = h(z)$ pero $\min h(B) > h(z)$ (no hay empates), y los mínimos difieren; lo mismo si está solo en $B$. Así, los mínimos coinciden **exactamente** cuando $z \in A \cap B$:

$$
\Pr[\min h(A) = \min h(B)] = \frac{|A \cap B|}{|A \cup B|} = J(A, B). \qquad \blacksquare
$$

∎

La fracción de posiciones $j$ en que las firmas coinciden es entonces un **estimador insesgado** (*unbiased estimator*) de $J$, con varianza $J(1-J)/K$. Por la cota de Hoeffding (el resultado conocido que generaliza la técnica de Chernoff del [capítulo 2](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html), que allí se demuestra para monedas justas), con $K = \ln(2/\delta)/(2\varepsilon^2)$ posiciones el error es menor que $\varepsilon$ con probabilidad $1 - \delta$. Cada texto, no importa cuán largo, queda en $K$ números.

*Diagrama: **Las dos ediciones y sus firmas.** Los dos conjuntos de tejas comparten 28 de las 34 de la unión. El mínimo de cada función cae con igual probabilidad en cualquiera de esas 34 tejas, y coincide cuando cae en una de las 28 comunes. La tabla muestra 8 posiciones de las firmas (6 coinciden) y cómo mejora la estimación con $K$: 0,688 con 16, 0,813 con 64, 0,805 con 128 y 0,824 con 256.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#03-diagrama-5))

> **Laboratorio interactivo: MinHash: dos textos, sus firmas y la similitud estimada frente a la real al aumentar el número de funciones**
>
> Mueve $K$ de 1 a 256 y mira la estimación contra la similitud real 0,824 y la banda de un error típico, que se cierra como $1/\sqrt{K}$. Con $K = 16$ la estimación es 0,6875 (un error típico es 0,095), con $K = 64$ es 0,8125, con 128 es 0,8047 y con 256 es 0,8242. «Otra semilla» usa otras $K$ funciones de la misma familia y el resultado cambia dentro de la banda.
>
> Cada texto se parte en tejas de 3 palabras (minúsculas, sin puntuación). La firma guarda, para cada función hash(·, j), el mínimo sobre las tejas. Dos firmas coinciden en la posición j con probabilidad exactamente igual a la similitud de Jaccard, así que la fracción de posiciones iguales estima J. Con semilla 42: J = 28/34 = 0,824 y las estimaciones con K = 16, 64, 128 y 256 son 0,688, 0,813, 0,805 y 0,824. «Otra semilla» usa otras K funciones de la misma familia y la estimación se mueve dentro de la banda.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#03-lab-3

**LSH por bandas**: el **hashing sensible a la localidad** (*locality-sensitive hashing*, LSH; Indyk y Motwani, 1998). Aun con firmas pequeñas, comparar todos los pares es cuadrático. La idea: dividir la firma de $K = b \cdot r$ posiciones en $b$ **bandas** (*bands*) de $r$ filas, y dar a cada banda una tabla hash: dos textos son **candidatos** si coinciden **por completo** en alguna banda. Un par con similitud $s$ coincide en una banda con probabilidad $s^r$ y en alguna con probabilidad

$$
P(s) = 1 - (1 - s^r)^b,
$$

una curva en **S** con el salto cerca del **umbral** $(1/b)^{1/r}$. Solo se revisan los candidatos, con la similitud real. Con $K = 128$, $b = 16$ y $r = 8$ el umbral es 0,71: un par con $s = 0{,}3$ es candidato con probabilidad 0,001, con 0,5 con probabilidad 0,061, con 0,7 con 0,613 y las dos ediciones del Quijote ($s = 0{,}824$) con **0,978**.

*Diagrama: **La curva en S de LSH.** Con 128 funciones, tres maneras de partir la firma. Más filas por banda (8 bandas de 16) mueve el umbral a la derecha y exige textos casi idénticos; más bandas con menos filas (32 de 4) lo mueve a la izquierda y deja pasar más candidatos falsos. El punto marca a las dos ediciones del Quijote.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html#03-diagrama-6))

### Práctica (en la terminal): Compara la similitud de Jaccard con su estimación MinHash y calcula la curva de LSH

Usa la carpeta `avanzados`, con `biblioteca.py` y el entorno virtual activado. Solo usa la biblioteca estándar. Guarda este programa como `minhash.py`:

```
"""minhash.py: detectar dos ediciones casi iguales del comienzo del Quijote (capítulo 3).

Parte cada texto en tejas (grupos de 3 palabras), calcula la similitud de Jaccard exacta y la
estima con firmas de MinHash de K funciones. Al final, la curva en S de LSH por bandas.
Uso: python minhash.py
"""
import math
import re

from biblioteca import fnv1a, hash32

EDICION_A = ("En un lugar de la Mancha, de cuyo nombre no quiero acordarme, no ha mucho tiempo que vivía "
             "un hidalgo de los de lanza en astillero, adarga antigua, rocín flaco y galgo corredor.")
EDICION_B = ("En un lugar de La Mancha, de cuyo nombre no quiero acordarme, no hace mucho tiempo que vivía "
             "un hidalgo de los de lanza en astillero, adarga antigua, rocín flaco y galgo corredor.")

def tejas(texto, k=3):
    """Tejas (shingles) de k palabras: minúsculas y sin puntuación."""
    palabras = re.sub(r"[.,;:]", "", texto.lower()).split()
    return {" ".join(palabras[i:i + k]) for i in range(len(palabras) - k + 1)}

def jaccard(a, b):
    return len(a & b) / len(a | b)

def firma(conjunto, K):
    """La firma: el mínimo de cada una de las K funciones hash sobre las tejas."""
    return [min(hash32(fnv1a(t), j) for t in conjunto) for j in range(1, K + 1)]

def estimar(fa, fb):
    """Fracción de posiciones en que las dos firmas coinciden: estima J."""
    return sum(x == y for x, y in zip(fa, fb)) / len(fa)

def prob_candidato(s, b, r):
    """LSH por bandas: probabilidad de que un par con similitud s comparta alguna banda."""
    return 1 - (1 - s ** r) ** b

if __name__ == "__main__":
    A, B = tejas(EDICION_A), tejas(EDICION_B)
    J = jaccard(A, B)
    print(f"Tejas: {len(A)} y {len(B)}; en común {len(A & B)}, en la unión {len(A | B)}")
    print(f"Jaccard real = {J:.3f}")
    print(f"Solo en A: {sorted(A - B)}")
    print(f"Solo en B: {sorted(B - A)}")
    print(f"\n{'K':>4} {'estimación':>11} {'error típico':>13}")
    for K in (16, 64, 128, 256):
        est = estimar(firma(A, K), firma(B, K))
        print(f"{K:>4} {est:>11.4f} {math.sqrt(J * (1 - J) / K):>13.3f}")

    b, r = 16, 8                                  # K = 128 = 16 bandas de 8 filas
    print(f"\nLSH con {b} bandas de {r} filas: umbral ≈ (1/b)^(1/r) = {(1 / b) ** (1 / r):.3f}")
    for s in (0.3, 0.5, 0.7, round(J, 3), 0.9):
        print(f"  similitud {s}: se vuelven candidatos con probabilidad {prob_candidato(s, b, r):.4f}")
```

Y ejecútalo:

```
# Windows
py minhash.py

# macOS y Linux
python3 minhash.py
```

**Qué observar:** cada texto tiene 31 tejas, comparten 28 y la unión es 34: $J = 0{,}824$. Las tejas solo de A son «acordarme no ha», «ha mucho tiempo» y «no ha mucho»; las de B, «acordarme no hace», «hace mucho tiempo» y «no hace mucho». Las estimaciones con 16, 64, 128 y 256 funciones son 0,6875, 0,8125, 0,8047 y 0,8242, con errores típicos de 0,095, 0,048, 0,034 y 0,024 (la de 16 queda a 1,4 errores típicos). Para $b = 16$, $r = 8$, la probabilidad de ser candidato es 0,001, 0,061, 0,613, 0,978 y 0,9999 para similitudes 0,3, 0,5, 0,7, 0,824 y 0,9.

## La idea clave

**Elegir la función hash al azar de una familia con propiedades demostrables convierte el peor caso en un caso improbable.** Universal: la colisión tiene probabilidad $\le 1/m$ para cualquier par de llaves, y de ahí salen FKS (dos lecturas en el peor caso, espacio lineal, por Markov) y el análisis de las tablas encadenadas. Cuckoo da dos lecturas con inserciones rápidas mientras la carga no pase de $1/2$. El filtro de Bloom cambia exactitud por espacio, con $\approx 1{,}44\log_2(1/\varepsilon)$ bits por elemento. El hashing consistente mueve solo $\approx 1/(N+1)$ de las llaves al cambiar el número de servidores, y MinHash más LSH resumen cada texto en pocos números cuya coincidencia estima exactamente la similitud de Jaccard.

## Pruébate

### Pruébate

- **Con $p = 101$ y $m = 8$, calcula $h_{3,7}(25)$ y $h_{3,7}(71)$. ¿Colisionan?**
  Respuesta: $(3 \cdot 25 + 7) = 82$, $82 \bmod 8 = 2$; $(3 \cdot 71 + 7) = 220$, $220 \bmod 101 = 18$, $18 \bmod 8 = 2$. Sí colisionan, en la casilla 2: por eso la cubeta 2 del ejemplo de FKS tiene dos llaves.
- **En FKS con $n = 1.000$ llaves, ¿cuántas casillas del segundo nivel se esperan, como máximo, y por qué una cubeta con 5 llaves lleva una tabla de 25 casillas?**
  Respuesta: $E[\sum b_i^2] < 2n = 2.000$ casillas (más las 1.000 del primer nivel). Con $b = 5$ llaves hay $\binom{5}{2} = 10$ pares y la probabilidad de colisión de cada uno es $\le 1/25$: se esperan $\le 0{,}4$ colisiones y, por Markov, la probabilidad de alguna es menor que $1/2$.
- **¿Por qué el hashing cuckoo no soporta más de la mitad de carga, aunque cada llave tenga dos lugares?**
  Respuesta: En el grafo de las casillas, cada componente debe tener a lo más un ciclo; con $n \ge m$ aristas sobre $2m$ nodos aparece una componente gigante con muchos ciclos y las llaves no caben.
- **Un filtro de Bloom con $n = 10^6$ y $\varepsilon = 10^{-3}$: ¿cuántos bits en total y cuántas funciones?**
  Respuesta: $\approx 14{,}4$ bits por título, o sea $14{,}4 \times 10^6$ bits (1,8 MB), con $k = 10$.
- **Con $n = 1.000$, $m = 10.000$ y $k = 7$, ¿qué fracción de los bits queda en 1?**
  Respuesta: $1 - e^{-7000/10000} = 1 - e^{-0{,}7} \approx 0{,}503$ (medido, 0,507).
- **Si hay 5 servidores en un anillo y entra el sexto, ¿qué fracción de las llaves se mueve en promedio, y con «hash módulo $N$»?**
  Respuesta: En promedio $1/6$ en el anillo; con módulo, $1 - 1/6$ en el mejor caso (cerca de $5/6$).
- **Dos textos con $J = 0{,}5$ y firmas de 128 posiciones. ¿Cuántas posiciones coinciden en promedio y con qué desviación?**
  Respuesta: $128 \cdot 0{,}5 = 64$, con desviación $\sqrt{128 \cdot 0{,}5 \cdot 0{,}5} \approx 5{,}7$.
- **Con 16 bandas de 8 filas, ¿qué pasa con un par de similitud 0,5? ¿Y con 32 bandas de 4?**
  Respuesta: Con $16 \times 8$: $1 - (1 - 0{,}5^8)^{16} \approx 0{,}061$, casi nunca es candidato. Con $32 \times 4$: $1 - (1 - 0{,}5^4)^{32} \approx 0{,}873$, casi siempre.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Pătraşcu y Thorup mostraron que el hashing por **tabulación** (tablas de números aleatorios, una por byte de la llave) tiene garantías mucho mejores de lo que su independencia de 3 vías sugiere. ¿Qué garantías, y por qué es tan rápido?
   Pista: busca «simple tabulation hashing Patrascu Thorup power of simple tabulation».
2. El filtro de **cuco** (*cuckoo filter*, Fan et al., 2014) permite borrar y usa menos espacio que Bloom para tasas bajas. ¿Qué guarda en lugar de la llave y cómo se las arregla para desalojar?
   Pista: busca «cuckoo filter practically better than Bloom partial-key cuckoo hashing».
3. El **hashing por encuentro** (*rendezvous hashing*, o HRW) resuelve el mismo problema que el anillo sin anillo. ¿Cómo asigna una llave y qué costo tiene?
   Pista: busca «rendezvous hashing highest random weight Thaler Ravishankar».
4. El **filtro xor** (Graf y Lemire, 2020) es estático, como el hashing perfecto. ¿Cómo se construye y por qué gasta menos espacio que un filtro de Bloom para la misma tasa de falsos positivos?
   Pista: busca «xor filters faster and smaller than Bloom and cuckoo filters».
5. ¿Qué es el **hashing sensible a la localidad** para distancias distintas de Jaccard (coseno, euclidiana)?
   Pista: busca «locality sensitive hashing random hyperplane cosine similarity SimHash».

## Para saber más

### Para saber más

- [Leskovec, Rajaraman y Ullman, Mining of Massive Datasets, capítulo 3](http://www.mmds.org/) · tejas, MinHash y LSH con ejemplos, gratis, en inglés
- [Stanford CS166 (Computer Science 166), notas de clase](https://web.stanford.edu/class/cs166/lectures/) · hashing perfecto, cuckoo, filtros de Bloom y hashing universal, en inglés
- [Cuckoo hashing (Wikipedia)](https://en.wikipedia.org/wiki/Cuckoo_hashing) · el algoritmo, el análisis y las variantes, en inglés
- [Karger et al., «Consistent hashing and random trees» (1997)](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf) · el artículo original sobre el anillo, en inglés
- [Bloom filter (Wikipedia)](https://en.wikipedia.org/wiki/Bloom_filter) · variantes, fórmulas y aplicaciones, en inglés
- [MinHash (Wikipedia)](https://en.wikipedia.org/wiki/MinHash) · el algoritmo y su historia, en inglés
