---
titulo: "Algoritmos para datos masivos: *streaming* y bosquejos"
curso: "Algoritmos avanzados"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Algoritmos para datos masivos: *streaming* y bosquejos

*La biblioteca recibe alrededor de un millón de consultas al día, y el equipo de búsqueda quiere saber cuáles son los títulos más pedidos, cuántas veces se pidió cada uno y cuántos lectores distintos entraron, sin guardar cada consulta. Este capítulo muestra cómo responder con una sola pasada y una memoria diminuta: una muestra uniforme, los elementos frecuentes de Misra-Gries, las frecuencias aproximadas de Count-Min, el conteo de distintos de HyperLogLog (HLL) y el segundo momento (estimador **AMS**, por las iniciales de Alon, Matias y Szegedy). Cada uno cambia un poco de exactitud por mucho espacio, y el final demuestra por qué ese cambio no se puede evitar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El modelo de flujo de datos: una pasada y memoria sublineal

Hay preguntas que se hacen sobre datos que no caben donde se necesita, o que no se quieren guardar. La biblioteca recibe alrededor de un millón de consultas al día. El equipo de búsqueda quiere un tablero con tres cifras: qué títulos se piden más, cuántas veces se buscó cada título y cuántos lectores distintos hubo. Guardar el registro completo de cada consulta, solo para contar, es caro; y si la plataforma crece, el registro de un mes ya no cabe en memoria.

> **Imagínalo así.** El portero de un estadio ve pasar a cada hincha una sola vez, y solo tiene una libreta pequeña. No puede apuntar a todos. Si quiere saber cuántos entraron con camiseta roja, le basta un contador; si quiere saber cuántos hinchas distintos entraron, o cuál es la camiseta más frecuente, necesita ingenio: decidir en el momento qué anotar y qué olvidar, de modo que la libreta pequeña responda con un error que se puede acotar.

El **modelo de flujo de datos** (*data stream model*) formaliza el portero. Llega una secuencia $a_1, a_2, \dots, a_n$ de elementos de un universo de $m$ valores (aquí, títulos o lectores). El algoritmo:

- ve cada elemento **una sola vez**, en el orden en que llega (una pasada);
- procesa cada elemento en tiempo muy pequeño (casi constante);
- guarda un **estado** de **memoria sublineal** (*sublinear memory*): mucho menor que $n$ y que $m$, idealmente $O(\log^{c} n)$ o una constante que no crece con el flujo;
- al final, o en cualquier momento, responde una pregunta sobre el flujo.

Las preguntas se expresan con el **vector de frecuencias** (*frequency vector*) $f$, donde $f(x)$ es cuántas veces apareció $x$. Los **momentos de frecuencia** (*frequency moments*) $F_p = \sum_x f(x)^p$ resumen su forma: $F_0$ es el número de elementos distintos, $F_1 = n$ es la longitud y $F_2 = \sum_x f(x)^2$ mide qué tan desigual es la distribución. Las preguntas de la biblioteca son: $f(x)$ para un título (Count-Min), los $x$ con $f(x)$ grande (Misra-Gries) y $F_0$ (HyperLogLog).

*Diagrama: **El modelo de flujo.** A la izquierda, las consultas pasan una vez. En el centro, la memoria pequeña con un resumen de cada tipo (el tamaño de cada uno es el de los laboratorios). A la derecha, las respuestas aproximadas con error acotado. No se puede volver a mirar los datos.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#10-diagrama-1))

Un matiz honesto: contar exacto los 1.000 títulos de los ejemplos del curso cabe en unos 4 kB, y no hace falta ningún bosquejo. La ventaja aparece a escala: con 75.000 títulos todavía es poco, pero con miles de millones de identificadores distintos (lectores, direcciones, sesiones) la tabla exacta ya no cabe, y el bosquejo sigue ocupando lo mismo. Los laboratorios usan 1.000 títulos para que se pueda comparar cada estimación con la verdad.

Casi todos los algoritmos del capítulo son **aleatorizados** (usan funciones hash escogidas al azar; el [capítulo 3](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html) dio la teoría) y devuelven una respuesta cuyo error se garantiza con alta probabilidad. Esa es la forma del patrón: un **bosquejo** (*sketch*) es un resumen de tamaño fijo del que se puede leer una respuesta aproximada.

## Muestreo de reservorio

La pregunta más simple: guardar una **muestra uniforme** de $k$ elementos del flujo sin saber de antemano cuántos van a llegar. Sirve para inspeccionar consultas reales, calcular un promedio o medir la distribución. Si se supiera $n$, bastaría elegir $k$ posiciones al azar; sin saberlo, el **muestreo de reservorio** (*reservoir sampling*) de **Vitter (1985)**, que es el «algoritmo R» que Knuth atribuye a Alan Waterman, lo resuelve así:

1. Los primeros $k$ elementos entran al reservorio.
2. Al llegar el elemento número $i > k$, se sortea un entero $j$ entre $0$ y $i - 1$. Si $j < k$, el elemento nuevo **reemplaza** al que ocupa el lugar $j$; si no, se descarta.

Es decir, el elemento $i$ entra con probabilidad $k/i$, y entra al lugar de uno de los $k$ con igual probabilidad.

**Teorema 10.1** (el reservorio es uniforme). Después de procesar $n \ge k$ elementos, cada uno de ellos está en el reservorio con probabilidad exactamente $k/n$.

**Demostración · [Teorema 10.1](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#reservorio).** Por inducción sobre el número de elementos procesados $i \ge k$. Con $i = k$ todos están, probabilidad $1 = k/k$. Supón que tras $i - 1$ elementos cada uno de ellos está con probabilidad $k/(i-1)$ y procesa el elemento $i$.

- El elemento $i$ entra con probabilidad $k/i$ por construcción.
- Un elemento $x$ anterior sobrevive si estaba y no lo desplazan. Lo desplaza el elemento $i$ solo si entra ($k/i$) y además cae justo en el lugar de $x$ ($1/k$): probabilidad $1/i$. Entonces

$$
\Pr[x \text{ está tras } i] = \frac{k}{i-1}\left(1 - \frac1i\right) = \frac{k}{i-1}\cdot\frac{i-1}{i} = \frac{k}{i}. \qquad \blacksquare
$$

∎

*Diagrama: **Muestreo de reservorio con $k$ = 3.** Un flujo de diez consultas A a J con la semilla 42. Las tres primeras entran; de la D en adelante se sortea $j$ y, si es menor que 3, ocupa ese lugar (naranja). Al final quedan A, H y J. Como cada consulta tenía $k/i$ de entrar y luego sobrevivía por los factores $i/(i+1) \cdots (n-1)/n$, las diez tenían la misma probabilidad, $3/10$, de terminar ahí.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#10-diagrama-2))

El reservorio tiene memoria $k$ sin importar $n$. Una muestra uniforme estima fracciones: si en un reservorio de 1.000 consultas el título 1 aparece 130 veces, el 13 % de todas las consultas son suyas, con un error que baja como $1/\sqrt{k}$ (por las cotas de Chernoff del [capítulo 2](https://aaramirez.github.io/algoritmos-avanzados/02-algoritmos-aleatorizados.html)). Lo que no puede hacer una muestra es encontrar elementos raros ni contar distintos, y para eso están los siguientes bosquejos.

## Elementos frecuentes: Misra-Gries

Un **elemento frecuente** (*heavy hitter*) es uno que aparece muchas veces, digamos más de una fracción $1/(k+1)$ del flujo. Encontrarlos exactamente exigiría un contador por elemento. **Misra y Gries (1982)** hallaron una forma con solo $k$ contadores. El algoritmo mantiene un diccionario de a lo más $k$ pares (elemento, contador):

1. Si llega $x$ y ya tiene contador, se suma 1.
2. Si no lo tiene y hay lugar, se crea con 1.
3. Si no lo tiene y no hay lugar, **se resta 1 a todos los contadores**, se eliminan los que llegan a 0 y **se descarta** $x$.

La estimación de $f(x)$ es su contador (0 si no está).

**Teorema 10.2** (error de Misra-Gries). Con $k$ contadores, la estimación $\hat f(x)$ cumple, para todo elemento $x$ de un flujo de longitud $n$:

$$
f(x) - \frac{n}{k+1} \;\le\; \hat f(x) \;\le\; f(x).
$$

Por tanto todo elemento con $f(x) > n/(k+1)$ tiene un contador positivo al final.

**Demostración · [Teorema 10.2](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#misra-gries).** Nunca sobra: un contador solo sube cuando $x$ aparece, así que $\hat f(x) \le f(x)$.

Sea $D$ el número de veces que ocurrió el paso 3 (la resta). En cada una de esas veces desaparecen $k + 1$ ocurrencias de elementos **distintos**: una de cada uno de los $k$ elementos de los contadores (todos bajan 1) y la del elemento nuevo, que se descarta. Como cada ocurrencia del flujo se descarta a lo más una vez, $(k+1)\,D \le n$, es decir, $D \le n/(k+1)$.

Ahora cuenta lo que pierde un elemento $x$ concreto. Una ocurrencia de $x$ no llega al contador solo en un paso 3 en que $x$ es el nuevo, y un contador de $x$ baja solo en un paso 3 en que $x$ ya estaba. Esos dos casos son excluyentes en cada paso 3, así que $x$ pierde a lo más 1 por cada paso 3: $f(x) - \hat f(x) \le D \le n/(k+1)$. $\blacksquare$

∎

*Diagrama: **Misra-Gries con $k$ = 2.** En el flujo A B A C A D A B A E, la C y la segunda B llegan con los dos contadores ocupados: se resta 1 a todos y se descartan (columnas naranja). Hubo $D$ = 2 restas, así que a cada título le faltan a lo más 2 en su cuenta (a la A, que apareció 5 veces, le quedan 3). El límite $n/(k+1)$ = 3,3.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#10-diagrama-3))

Con las 100.000 consultas de la biblioteca y $k$ = 10 contadores, la garantía dice que todo título con más de $100.000/11 \approx 9.091$ consultas está entre los contadores: solo el título 1 (13.190 consultas) pasa ese umbral, y efectivamente aparece. El algoritmo es honesto con lo que promete: su estimación del título 1 queda en 4.511, a 8.679 de la realidad, **dentro** del margen de 9.091. La garantía es de peor caso y con pocos contadores es burda; sirve para encontrar candidatos, que una segunda pasada (o un Count-Min) puede afinar. Para detectar los elementos con más del 1 % hacen falta $k = 99$ contadores, sin importar cuántos millones de consultas lleguen.

## Count-Min y Count-Sketch: frecuencias aproximadas con error acotado

Misra-Gries responde quiénes son los frecuentes; **Count-Min** (*Count-Min sketch*, **Cormode y Muthukrishnan, 2005**) responde **cuántas veces apareció cualquier elemento**, también los raros. Es una tabla de $d$ filas y $w$ columnas de contadores, con una función hash por fila:

- **Actualizar** $x$: para cada fila $i$, sumar 1 en la celda $C[i][h_i(x)]$.
- **Consultar** $x$: devolver el **mínimo** de las celdas $C[i][h_i(x)]$.

**Teorema 10.3** (garantía de Count-Min (Cormode y Muthukrishnan, 2005)). Sea $N$ la longitud del flujo, y sean $w = \lceil e/\varepsilon \rceil$ columnas y $d = \lceil \ln(1/\delta) \rceil$ filas, con funciones $h_i$ escogidas de una familia universal e independientes entre filas. Entonces la estimación cumple siempre $\hat f(x) \ge f(x)$ y, con probabilidad al menos $1 - \delta$,

$$
\hat f(x) \le f(x) + \varepsilon N.
$$

Usa $O\!\left(\tfrac1\varepsilon \ln\tfrac1\delta\right)$ contadores.

**Demostración · [Teorema 10.3](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#count-min).** **Nunca subestima.** Cada ocurrencia de $x$ suma 1 en la celda $C[i][h_i(x)]$ de cada fila, así que cada celda vale al menos $f(x)$ y el mínimo también.

**Sobreestima poco.** Fija una fila $i$ y escribe la celda como $f(x) + Y_i$, con $Y_i = \sum_{y \ne x} f(y)\,\mathbf{1}[h_i(y) = h_i(x)]$ el exceso por choques. Por universalidad, $\Pr[h_i(y) = h_i(x)] \le 1/w$ para $y \ne x$, y por linealidad de la esperanza

$$
\mathbb{E}[Y_i] \le \frac1w \sum_{y \ne x} f(y) \le \frac Nw \le \frac{\varepsilon N}{e}.
$$

Como $Y_i \ge 0$, la desigualdad de Markov (capítulo 2) da $\Pr[Y_i > \varepsilon N] \le \tfrac{1}{e}$. El mínimo de las $d$ filas pasa de $\varepsilon N$ solo si **todas** las filas pasan, y las filas son independientes:

$$
\Pr[\hat f(x) > f(x) + \varepsilon N] \le \left(\tfrac1e\right)^{d} = e^{-d} \le \delta. \qquad \blacksquare
$$

∎

*Diagrama: **Count-Min con $w$ = 8 y $d$ = 3.** Después de los pedidos 1 2 1 3 1 2 4 1, cada fila guarda sumas. El título 1 lee 7, 5 y 4 y responde el mínimo, 4. El título 3 lee 7, 1 y 1: la celda de la fila 1 está inflada por los choques con 1 y 2, pero el mínimo da 1. Un choque solo puede sumar, nunca restar.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#10-diagrama-4))

En la biblioteca, con $w$ = 272 ($\varepsilon = e/272 \approx 0{,}01$) y $d$ = 5 ($\delta = e^{-5} \approx 0{,}0067$), son 1.360 contadores. Sobre las 100.000 consultas: el título 1 se pidió 13.190 veces y el bosquejo dice 13.270; el 10, 1.332 y dice 1.363. El error máximo sobre los 1.000 títulos es 299, bien por debajo de la cota $\varepsilon N \approx 1.000$ (999 exacto), y ninguno la pasa. (La cota es de peor caso en $N$, no en la frecuencia del título: un título raro con 15 consultas puede salir con error de 200 sobre 15, relativo enorme; Count-Min promete bien los frecuentes, no los raros.) Además, el teorema supone funciones hash de una familia universal (capítulo 3); el código usa `hash32`, una función práctica que no es universal demostrada, y por eso se comprueba contra la cuenta exacta.

**Count-Sketch** (*Count-Sketch*, **Charikar, Chen y Farach-Colton, 2002**) cambia una idea: cada fila usa además un signo aleatorio $g_i(x) \in \{+1, -1\}$, suma $g_i(x)$ en vez de 1 y la estimación es la **mediana** de $g_i(x) \cdot C[i][h_i(x)]$. Los choques ahora se cancelan en promedio (la estimación no tiene sesgo) y el error queda acotado por $\varepsilon \lVert f \rVert_2$ en vez de $\varepsilon N = \varepsilon \lVert f \rVert_1$. Como $\lVert f \rVert_2 \ll \lVert f \rVert_1$ cuando hay pocos frecuentes, es mejor en distribuciones sesgadas, a costa de $O(1/\varepsilon^2)$ contadores por fila y de poder subestimar. Pide independencia de a 2 para las funciones $h_i$ y de a 4 para los signos $g_i$, las «2 y 4 vías» del capítulo 3.

> **Laboratorio interactivo: Las consultas de la biblioteca como flujo: Count-Min estima cuántas veces se buscó cada título; mueve el ancho y la profundidad y mira el error**
>
> El flujo son 100.000 consultas con distribución de **Zipf** (*Zipf distribution*: pocos títulos concentran casi todo el tráfico) sobre 1.000 títulos. Con los valores del curso ($w$ = 272, $d$ = 5) el título 1 estima 13.270 contra 13.190 reales y el error máximo es 299. La gráfica pone el error de cada título contra la cota $\varepsilon N$ (línea verde). Baja $w$ y la cota sube y los errores crecen; baja $d$ a 1 y empiezan a aparecer títulos (naranja) que pasan la cota, siempre menos de los $\delta \cdot 1.000$ que permite la teoría (la desigualdad de Markov es holgada). Escribe un número de título para ver su real y su estimado.
>
> El flujo son 100.000 consultas con distribución de Zipf (*Zipf distribution*, *s* = 1: pocos títulos concentran casi todo el tráfico) sobre 1.000 títulos: el título 1 se pide unas 13.190 veces y el 1.000, unas 15. La fila *i* usa `hash32(x, i)` del curso, módulo *w* (una familia práctica, no universal demostrada). Con ε = e/*w* y δ = e^−*d*, la teoría promete que cada título tiene error ≤ ε·N con probabilidad ≥ 1 − δ, y que el error nunca es negativo. Cada contador se cuenta de 4 bytes.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#10-lab-1

## Contar distintos: Flajolet-Martin y HyperLogLog

¿Cuántos lectores distintos entraron hoy? Contarlos exacto exige recordar a cada uno, para no contarlo dos veces. La idea de **Flajolet y Martin (1985)** es increíblemente simple: si los identificadores pasan por una función hash que los vuelve **bits uniformes**, entonces el número de ceros seguidos al inicio del hash cuenta algo sobre cuántos hay. Una moneda que cae cara en cada tirada tiene probabilidad $2^{-r}$ de $r$ caras seguidas; si se ve una racha de 20, probablemente se tiraron del orden de un millón de veces.

Llama $\rho(h)$ a la **posición del primer 1** en el hash $h$ (1 si empieza con 1, 2 si empieza con 01, etc.). Para un elemento, $\Pr[\rho \ge r] = 2^{-(r-1)}$. Con $n$ elementos distintos, el número esperado de ellos con $\rho \ge r$ es $n/2^{r-1}$, que baja de 1 justo cuando $r \approx \log_2 n$. Entonces el **máximo $\rho$ visto** es un estimador de $\log_2 n$, y basta **un entero de 5 bits** como estado. Los repetidos no cambian nada: el mismo elemento da el mismo hash.

Un solo máximo es muy ruidoso (puede errar por un factor de 2 o más). **HyperLogLog** (**HLL**), de **Flajolet, Fusy, Gandouet y Meunier (2007)**, lo arregla con **promedio estocástico** (*stochastic averaging*): los primeros $b$ bits del hash eligen uno de $m = 2^b$ **registros**, cada registro guarda el mayor $\rho$ de los hashes que le tocaron (de los bits restantes), y la estimación combina los registros con una **media armónica** (*harmonic mean*, que amortigua los registros afortunados):

$$
\hat n = \alpha_m\, m^2 \Big/ \sum_{j=1}^{m} 2^{-M[j]}, \qquad \alpha_m \approx \frac{0{,}7213}{1 + 1{,}079/m}.
$$

La aproximación de $\alpha_m$ vale para $m \ge 128$; para registros más pequeños el artículo da valores exactos ($\alpha_{16} = 0{,}673$, $\alpha_{32} = 0{,}697$, $\alpha_{64} = 0{,}709$).

El resultado central del artículo es el error: el **error estándar relativo** es aproximadamente

$$
\frac{1{,}04}{\sqrt{m}},
$$

con memoria $m$ registros de unos 5 bits (el nombre viene de que el estado crece como $\log\log n$). Para pocos distintos hay una corrección de **rango pequeño**: si la estimación es a lo más $2{,}5\,m$ y hay registros en cero, se usa en su lugar el conteo lineal $m \ln(m/V)$, con $V$ los registros vacíos.

*Diagrama: **HyperLogLog con 16 registros.** Arriba, el hash de un identificador: sus primeros 4 bits dicen el registro 3 y el primer 1 de los bits restantes está en la posición 5. Abajo, los 16 registros tras 40 identificadores distintos; el estimador da 43,6 contra 40 reales (con la aproximación de $\alpha_m$, que a rigor vale desde $m = 128$). Con $m$ = 16 el error típico es 26 %; con 1.024 registros, 3,25 %.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#10-diagrama-5))

En la biblioteca, con $b$ = 10 (1.024 registros de 5 bits, **640 bytes**), el error típico es $1{,}04/32 = 3{,}25\ \%$. Con 20.000 distintos estima 19.040 (−4,80 %), dentro de dos desviaciones típicas; con 1.000.000, estima 1.014.924 (+1,49 %). Con solo $b$ = 4 (16 registros) el error típico sube a 26 % y la estimación de 20.000 sale 23.472 (+17,36 %; con 16 registros el código usa la aproximación de $\alpha_m$, no el valor exacto 0,673, y el error es del orden de lo que predice la fórmula). Como en Count-Min, la garantía de HLL supone hashes bien repartidos; `hash32` es una función práctica y por eso cada estimación se compara con la cuenta exacta. Un millón de lectores distintos cabe en 640 bytes, y dos bosquejos se **funden** tomando el máximo de cada registro: el de cada día se une con el de los demás para dar el del mes, sin volver a ver los datos.

> **Laboratorio interactivo: HyperLogLog: cuenta visitantes distintos con unos cientos de bytes y compara el error con la fórmula**
>
> Elige cuántos visitantes distintos hay (200 a 200.000) y cuántos bits $b$ de registro. La rejilla muestra los registros; la banda verde, el error típico $1{,}04/\sqrt{m}$, y la raya azul, el error de este conjunto. Con los valores del curso estima 19.040 (−4,80 %). «Otro conjunto de visitantes» cambia los identificadores; «Repetir 30 veces» los cambia treinta veces y marca cada error: unos dos tercios caen dentro de una desviación típica. Baja $b$ a 4 y mira la banda abrirse; sube a 12 y se cierra.
>
> Cada visitante es un entero; `hash32(x, 0)` da 32 bits: los primeros *b* eligen el registro y la posición del primer 1 en los demás, ρ, se guarda si es el mayor visto. La estimación es la media armónica de los 2^ρ con la constante α y, para pocos distintos, la corrección de rango pequeño (conteo lineal de los registros en cero). «Otro conjunto» cambia los identificadores (otro desplazamiento) y «Repetir 30 veces» los cambia 30 veces y grafica cada error. Cada registro necesita 5 bits.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#10-lab-2

### Práctica (en la terminal): Corre Count-Min y HyperLogLog sobre las 100.000 consultas y compara cada estimación con la cuenta exacta

Usa la carpeta `avanzados` y `biblioteca.py` del capítulo 1. Guarda este programa como `bosquejos.py`. Solo usa la biblioteca estándar y tarda unos segundos: el flujo es el `consultas_zipf` del curso, el mismo de los laboratorios.

```
"""bosquejos.py: Count-Min y HyperLogLog sobre el flujo de consultas de la biblioteca (capítulo 10).

Uso: python bosquejos.py        (importa biblioteca.py, que está en la misma carpeta; tarda unos segundos)
"""
import math
from collections import Counter

from biblioteca import azar, consultas_zipf, hash32

flujo = consultas_zipf(100_000, 1000, 42)  # 100.000 consultas sobre los títulos 1 a 1.000
real = Counter(flujo)  # la respuesta exacta, solo para comparar: un bosquejo no la guarda
N = len(flujo)
print(f"El flujo: {N:,} consultas, {len(real)} títulos distintos. Título 1: {real[1]}, título 10: {real[10]}")

# --- 1. Muestreo de reservorio: 5 consultas escogidas con la misma probabilidad ---------------------------
r = azar(42)
reservorio = []
for i, x in enumerate(flujo):  # i = cuántas consultas había antes de esta
    if i < 5:
        reservorio.append(x)
    else:
        j = int(r() * (i + 1))  # un entero al azar entre 0 e i
        if j < 5:
            reservorio[j] = x  # la consulta nueva entra con probabilidad 5/(i+1)
print("\nReservorio de 5 consultas:", reservorio)

# --- 2. Misra-Gries: los títulos frecuentes con k contadores -----------------------------------------------
K = 10
cont = {}
for x in flujo:
    if x in cont:
        cont[x] += 1
    elif len(cont) < K:
        cont[x] = 1
    else:  # no hay lugar: se resta 1 a todos y se descartan los que llegan a 0
        cont = {y: c - 1 for y, c in cont.items() if c > 1}
print(f"\nMisra-Gries con {K} contadores (error máximo n/(k+1) = {N / (K + 1):.0f}):")
for x, c in sorted(cont.items(), key=lambda p: -p[1])[:4]:
    print(f"  título {x}: estima {c}, real {real[x]}, falta {real[x] - c} (nunca sobra)")
frecuentes = [x for x in real if real[x] > N / (K + 1)]
print(f"  títulos con más de n/(k+1) consultas: {frecuentes}; todos están en los contadores: "
      f"{all(x in cont for x in frecuentes)}")

# --- 3. Count-Min: w columnas y d filas ----------------------------------------------------------------------

def count_min(flujo, w, d):
    tabla = [[0] * w for _ in range(d)]
    for x in flujo:
        for i in range(d):
            tabla[i][hash32(x, i + 1) % w] += 1  # la fila i usa la función i + 1 de la familia

    def estimar(x):
        return min(tabla[i][hash32(x, i + 1) % w] for i in range(d))  # el mínimo de las d filas

    return estimar

w, d = 272, 5  # epsilon = e/w ≈ 0,01 y delta = e^-d ≈ 0,0067
estimar = count_min(flujo, w, d)
eps, delta = math.e / w, math.exp(-d)
errores = {x: estimar(x) - real[x] for x in real}
print(f"\nCount-Min con w = {w}, d = {d} ({w * d} contadores): epsilon = {eps:.4f}, delta = {delta:.4f}")
print(f"  título 1: estima {estimar(1)}, real {real[1]};  título 10: estima {estimar(10)}, real {real[10]}")
print(f"  error máximo {max(errores.values())} (la cota eps*N es {eps * N:.0f}); "
      f"mínimo {min(errores.values())} (nunca subestima); títulos con error > eps*N: "
      f"{sum(e > eps * N for e in errores.values())} de {len(real)}")

# --- 4. HyperLogLog: contar distintos con 2**b registros -----------------------------------------------------

def hyperloglog(ids, b):
    m = 1 << b
    reg = [0] * m
    for x in ids:
        h = hash32(x, 0)
        j = h >> (32 - b)  # los primeros b bits dicen qué registro
        resto = (h << b) & 0xFFFFFFFF  # los bits que quedan
        rho = (32 - b + 1) if resto == 0 else 33 - resto.bit_length()  # posición del primer 1
        reg[j] = max(reg[j], rho)
    alfa = 0.7213 / (1 + 1.079 / m)
    e = alfa * m * m / sum(2.0 ** -v for v in reg)
    ceros = reg.count(0)
    if e <= 2.5 * m and ceros:
        e = m * math.log(m / ceros)  # corrección para pocos distintos
    return e

print("\nHyperLogLog:")
for n, b in ((20_000, 10), (1_000_000, 10), (20_000, 4)):
    est = hyperloglog(range(1, n + 1), b)
    print(f"  {n:>9,} distintos, b = {b:2d} ({1 << b} registros): estima {est:,.0f} "
          f"({100 * (est - n) / n:+.2f} %); error típico 1,04/raíz(m) = {104 / math.sqrt(1 << b):.2f} %")
```

Y córrelo:

```
# Windows
cd $HOME\avanzados
.venv\Scripts\activate
py bosquejos.py

# macOS y Linux
cd ~/avanzados
source .venv/bin/activate
python3 bosquejos.py
```

**Qué observar:** el flujo tiene 100.000 consultas y 1.000 títulos distintos (título 1: 13.190). Misra-Gries con 10 contadores deja al título 1 en 4.511, a 8.679 del real pero dentro del margen de 9.091, y confirma que el único título por encima del umbral está en los contadores. Count-Min con 272 × 5 contadores da 13.270 para el título 1 y 1.363 para el 10, un error máximo de 299 (la cota es ≈ 1.000: 999 exacto), mínimo 0 (nunca subestima) y **0 títulos** que pasen la cota. HyperLogLog con 1.024 registros estima 19.040 para 20.000 (−4,80 %) y 1.014.924 para un millón (+1,49 %), ambos dentro de dos veces el error típico de 3,25 %; con 16 registros el error sube a +17,36 %. Cambia `w` a 40 o `d` a 1 y mira cómo crece el error.

## El segundo momento con AMS (Alon, Matias y Szegedy, 1996)

$F_2 = \sum_x f(x)^2$ mide qué tan desigual es la distribución: vale $N$ si todos aparecen una vez y $N^2$ si hay un solo elemento. También es el tamaño de una **autounión** (*self-join*) en una base de datos, y el optimizador necesita estimarlo antes de ejecutar. El estimador **AMS** (por las iniciales de **Alon, Matias y Szegedy, 1996**) abrió el área con este problema (sus autores ganaron el premio Gödel de 2005): estimarlo con una cantidad pequeña de contadores.

La idea es un solo contador y signos al azar. Sea $s : \text{universo} \to \{+1, -1\}$ una función de signos. Mantén

$$
Z = \sum_{i=1}^{N} s(a_i) = \sum_x s(x)\, f(x),
$$

que se actualiza sumando $s(a_i)$ por cada elemento: un entero de $O(\log N)$ bits. Entonces:

**Teorema 10.4** (el estimador AMS). Si los signos $s(x)$ son independientes de a pares y de media 0, entonces $\mathbb{E}[Z^2] = F_2$. Si son independientes de a cuatro, $\mathrm{Var}[Z^2] \le 2\,F_2^2$.

**Demostración · [Teorema 10.4](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#ams).** Desarrolla el cuadrado:

$$
Z^2 = \sum_x s(x)^2 f(x)^2 + \sum_{x \ne y} s(x)s(y)\, f(x)f(y) = F_2 + \sum_{x \ne y} s(x)s(y)\, f(x)f(y),
$$

porque $s(x)^2 = 1$. Con independencia de a pares y media 0, $\mathbb{E}[s(x)s(y)] = \mathbb{E}[s(x)]\,\mathbb{E}[s(y)] = 0$ para $x \ne y$: los términos cruzados desaparecen y $\mathbb{E}[Z^2] = F_2$. Para la varianza hay que calcular $\mathbb{E}[Z^4]$, que involucra productos de cuatro signos; con independencia de a cuatro solo sobreviven los términos donde los índices se aparean, y la cuenta da $\mathrm{Var}[Z^2] = 2\bigl(F_2^2 - F_4\bigr) \le 2F_2^2$. $\blacksquare$

∎

Una sola copia es ruidosa (la desviación típica es de orden $F_2$). Con $O(1/\varepsilon^2)$ copias independientes y el promedio, Chebyshev (capítulo 2) baja la varianza a $\varepsilon^2 F_2^2$ y la estimación queda a $\pm \varepsilon F_2$ con probabilidad 3/4. Con la **mediana** de $O(\log (1/\delta))$ de esos promedios, la probabilidad sube a $1 - \delta$ por Chernoff. Esa estructura, **media de muchas copias y mediana de las medias**, es el truco estándar para pasar de «con probabilidad 3/4» a «con probabilidad tan alta como se quiera». El espacio total es $O\!\left(\tfrac{1}{\varepsilon^2}\log\tfrac1\delta\,(\log N + \log m)\right)$ bits. Los signos con independencia de a cuatro salen de un polinomio de grado 3 sobre un cuerpo finito, así que se guardan con $O(\log m)$ bits.

## Cotas inferiores por complejidad de comunicación

Todos los bosquejos cambian exactitud por espacio. ¿Podría ser que con más ingenio se contara **exacto** en poco espacio? No, y la demostración es de las más elegantes de la teoría de datos masivos: una reducción desde un problema de **comunicación**.

En la **complejidad de comunicación** (*communication complexity*) dos partes, A y B, tienen cada una un dato (A tiene $x$, B tiene $y$) y quieren calcular una función de ambos mandándose la menor cantidad de bits. El problema clásico es la **disjunción** (*set disjointness*): $x, y \subseteq \{1, \dots, n\}$, y hay que decidir si $x \cap y = \emptyset$.

**Teorema 10.5** (la disjunción es difícil (Kalyanasundaram y Schnitger; Razborov, 1992)). Todo protocolo que decide la disjunción de subconjuntos de $\{1, \dots, n\}$ con probabilidad de error acotada (por ejemplo 1/3), incluso aleatorizado, comunica $\Omega(n)$ bits.

**Teorema 10.6** (contar distintos exacto cuesta Ω(n) bits). Todo algoritmo de flujo (también aleatorizado, con probabilidad de error 1/3) que calcule exactamente el número $F_0$ de elementos distintos usa $\Omega(n)$ bits de memoria en el peor caso.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#f0-exacto).** Supón un algoritmo de flujo con $S$ bits de memoria que calcula $F_0$ exacto. Con él, la parte A y la parte B deciden la disjunción así: A corre el algoritmo sobre los elementos de $x$ y le **manda a B el estado de la memoria**, $S$ bits; B continúa el algoritmo desde ese estado con los elementos de $y$ y lee $F_0 = |x \cup y|$. Como

$$
|x \cap y| = |x| + |y| - |x \cup y|,
$$

los conjuntos son disjuntos si y solo si $F_0 = |x| + |y|$ (A manda además $|x|$, otros $\log n$ bits). Es un protocolo de $S + \log n$ bits para la disjunción, y por el teorema anterior debe ser $\Omega(n)$. Luego $S = \Omega(n)$. $\blacksquare$

∎

*Diagrama: **De un algoritmo de flujo a un protocolo.** La parte A corre el algoritmo con su conjunto y manda solo el estado de memoria (S bits); la parte B sigue desde ahí. Si el algoritmo contara distintos exacto, el protocolo decidiría la disjunción con S bits de comunicación, que la teoría prohíbe por debajo de $n$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/10-streaming-y-bosquejos.html#10-diagrama-6))

La moraleja es la del patrón: **la exactitud no cabe en poco espacio, el error sí**. Para pasar de un resultado a otro hay que aceptar $\pm \varepsilon$, y entonces aparecen las cotas más finas: aproximar $F_0$ a $1 \pm \varepsilon$ necesita del orden de $1/\varepsilon^2$ bits, y HyperLogLog con $m$ registros logra $\varepsilon \approx 1/\sqrt{m}$, es decir, casi exactamente eso. Lo mismo vale para los momentos de orden alto: $F_p$ con $p > 2$ exige espacio polinomial en $n$, y los bosquejos de arriba no pueden extenderse a ellos. Las cotas inferiores no son un detalle: dicen cuándo dejar de buscar un mejor algoritmo.

> **En la práctica.** Los bosquejos viven dentro de las bases de datos y de los sistemas de monitoreo. **Redis** guarda un HyperLogLog por llave en a lo más 12 kB con error estándar de 0,81 % (`PFADD`, `PFCOUNT`, `PFMERGE`); **BigQuery** calcula `APPROX_COUNT_DISTINCT` con HyperLogLog++, la variante de Google con correcciones de sesgo y representación dispersa para pocos distintos; **Apache DataSketches** ofrece Count-Min, HyperLogLog y muestreo de reservorio como biblioteca abierta, y **Redis Stack** trae Count-Min y *top-k* listos. Los enrutadores y los sistemas de detección de ataques los usan para encontrar «los $k$ flujos más pesados» sin guardar una entrada por conexión. Todos comparten la misma disciplina: se dice el error y la probabilidad de antemano, y los bosquejos se **funden** (se suman las tablas, se toma el máximo de los registros), de modo que cada servidor puede resumir su parte y un coordinador junta los resúmenes.

## La idea clave

Un flujo se ve una vez y no cabe en memoria; un **bosquejo** es un estado de tamaño fijo, escogido con funciones hash al azar, que responde con un error acotado: Misra-Gries encuentra los frecuentes con error $n/(k+1)$, Count-Min estima cada frecuencia con error $\varepsilon N$ y probabilidad $1-\delta$ con $O(\tfrac1\varepsilon\ln\tfrac1\delta)$ contadores, HyperLogLog cuenta distintos con error $1{,}04/\sqrt m$ en $m$ registros pequeños, y el reservorio da una muestra uniforme. La cota de comunicación demuestra que ese cambio es inevitable. **Un bosquejo responde con error acotado usando memoria mucho menor que los datos: se cambia exactitud por espacio.** El capítulo 11 cambia otra vez de pregunta: los datos caben, pero el problema es exponencial, y se busca el parámetro que concentre la dificultad.

## Pruébate

### Pruébate

- **Con el muestreo de reservorio de $k$ = 3, ¿con qué probabilidad entra a la muestra la consulta número 12? ¿Con cuál está en la muestra al final de un flujo de 100 consultas?**
  Respuesta: Entra con $3/12 = 1/4$. Al final, 100 consultas después, esa y cualquier otra está con $3/100$: es uniforme.
- **Misra-Gries con $k$ = 4 contadores sobre un flujo de 10.000 elementos. ¿Qué título está garantizado en los contadores y cuánto puede faltarle a un contador?**
  Respuesta: Todo título con más de $10.000/5 = 2.000$ apariciones. A cualquier título le falta a lo más 2.000 en su contador, y nunca le sobra.
- **En Count-Min, ¿por qué la estimación nunca es menor que la frecuencia real, y cómo se elige el número de filas para una probabilidad de fallo $\delta$ = 1 %?**
  Respuesta: Cada celda recibe todas las ocurrencias del título más los choques, y los choques solo suman; el mínimo sigue siendo $\ge f(x)$. Con $d = \lceil \ln(1/0{,}01) \rceil = 5$ filas, $e^{-5} \approx 0{,}0067 \le 0{,}01$.
- **Un HyperLogLog con 4.096 registros, ¿cuál es su error típico y cuántos bytes ocupa a 5 bits por registro?**
  Respuesta: $1{,}04/\sqrt{4096} = 1{,}04/64 \approx 1{,}6\ \%$, y $4.096 \cdot 5/8 = 2.560$ bytes.
- **¿Por qué se toma la mediana de promedios en AMS y no solo el promedio?**
  Respuesta: El promedio, por Chebyshev, da error acotado con probabilidad constante (3/4). La mediana de varios promedios independientes eleva esa probabilidad a $1-\delta$ con solo $O(\log 1/\delta)$ repeticiones, porque basta que más de la mitad de los promedios acierte (Chernoff).
- **¿Qué muestra la reducción desde la disjunción?**
  Respuesta: Que un algoritmo de flujo con $S$ bits para $F_0$ exacto da un protocolo de comunicación de $S$ bits (el estado de memoria) para decidir si dos conjuntos se cruzan, y la disjunción necesita $\Omega(n)$ bits: luego $S = \Omega(n)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Los **filtros de Bloom** del [capítulo 3](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html) también son bosquejos (de un conjunto). ¿Qué tienen en común con Count-Min y en qué se diferencia el **filtro de Bloom con conteo** (*counting Bloom filter*)?
   Pista: busca «counting Bloom filter» y «Count-Min sketch as generalization of Bloom filter».
2. El **bosquejo de cuantiles** (*quantile sketch*) estima la mediana o el percentil 99 de un flujo, por ejemplo la latencia de las consultas. ¿Cómo funcionan **GK** (Greenwald y Khanna) y **t-digest**?
   Pista: busca «Greenwald Khanna quantile summary» y «t-digest Dunning».
3. **KMV** (*k minimum values*) y **MinHash** (capítulo 3) estiman distintos y similitud con la misma idea. ¿En qué se parece el bosquejo de los $k$ mínimos hashes a HyperLogLog y qué operaciones de conjuntos admite que HLL no?
   Pista: busca «k minimum values sketch cardinality» y «Theta sketch intersection».
4. ¿Qué es el modelo **turnstile** (con inserciones y borrados) y por qué Count-Sketch lo soporta y Misra-Gries no?
   Pista: busca «turnstile streaming model linear sketch».
5. En 2010, Kane, Nelson y Woodruff dieron un algoritmo de **espacio óptimo** para contar distintos. ¿Qué mejora sobre HyperLogLog en teoría y por qué casi nadie lo usa en la práctica?
   Pista: busca «optimal algorithm for the distinct elements problem Kane Nelson Woodruff».

## Para saber más

### Para saber más

- [Flajolet, Fusy, Gandouet y Meunier, «HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm» (2007)](https://algo.inria.fr/flajolet/Publications/FlFuGaMe07.pdf) · el artículo, con el análisis del error 1,04/√m, en inglés
- [Count-min sketch (Wikipedia)](https://en.wikipedia.org/wiki/Count%E2%80%93min_sketch) · la estructura, su análisis y las referencias a Cormode y Muthukrishnan (2005), en inglés
- [Alon, Matias y Szegedy, «The Space Complexity of Approximating the Frequency Moments»](https://www.tau.ac.il/~nogaa/PDFS/amsz4.pdf) · el artículo que abrió el área, en inglés
- [Heule, Nunkesser y Hall, «HyperLogLog in Practice» (2013)](https://research.google/pubs/hyperloglog-in-practice-algorithmic-engineering-of-a-state-of-the-art-cardinality-estimation-algorithm/) · HyperLogLog++ en Google, en inglés
- [Redis: HyperLogLog](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/) · el HyperLogLog de producción, con sus 12 kB y su error de 0,81 %, en inglés
- [Apache DataSketches](https://datasketches.apache.org/) · biblioteca abierta de bosquejos, con documentación, en inglés
- [Algoritmo de Misra-Gries (Wikipedia)](https://en.wikipedia.org/wiki/Misra%E2%80%93Gries_heavy_hitters_algorithm) · variantes y referencias, en inglés
