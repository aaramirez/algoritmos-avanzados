---
titulo: "La programación lineal como herramienta de diseño"
curso: "Algoritmos avanzados"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La programación lineal como herramienta de diseño

*Biblioteca Ejemplo digitaliza libros antiguos y modernos con una cantidad fija de horas de escáner y de revisión. ¿Cuántos de cada tipo conviene digitalizar? Este capítulo no usa la programación lineal para calcular (el símplex está en Investigación de operaciones), sino para pensar: formular un problema, dualizarlo y relajarlo. El dual sirve como demostración (certifica que una solución es óptima) y la relajación, como herramienta de diseño: es la cota inferior que el capítulo 8 usa para aproximar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html.

El material de Computación está en proceso de curado: puede tener errores.

## Formular un problema combinatorio como programa lineal

Cada semana, Biblioteca Ejemplo decide cuántos libros digitalizar. Hay dos tipos: antiguos (`A`), que exigen más cuidado, y modernos (`M`). Se dispone de 120 horas de escáner y de 130 de revisión; un libro antiguo gasta 2 h de escáner y 3 de revisión, y uno moderno, 3 y 2. Por política, no se digitalizan más de 40 antiguos por semana (la cuota). Cada antiguo aporta 5 centenas de lecturas esperadas y cada moderno, 4. ¿Cuánto de cada uno?

$$
\begin{aligned}
\text{maximizar}\quad & 5A + 4M\\
\text{sujeto a}\quad & 2A + 3M \le 120 \quad\text{(escáner)}\\
& 3A + 2M \le 130 \quad\text{(revisión)}\\
& A \le 40 \quad\text{(cuota)}, \qquad A, M \ge 0.
\end{aligned}
$$

Eso es un **programa lineal** (*linear program*, LP): optimizar una función lineal de variables reales sujeta a desigualdades lineales. En forma compacta, $\max\; c^\top x$ sujeto a $Ax \le b,\; x \ge 0$. Aquí $c = (5,4)$, $b = (120, 130, 40)$ y las filas de $A$ son $(2,3)$, $(3,2)$ y $(1,0)$. Cómo se resuelve a mano con el método símplex está en [Investigación de operaciones, capítulo 3](https://aaramirez.github.io/investigacion-de-operaciones/03-metodo-simplex.html); aquí interesa la forma del problema, no el método.

La **región factible** (*feasible region*) es la intersección de semiplanos: un polígono convexo. Como el objetivo es lineal, el máximo se alcanza en un **vértice**; basta mirar las cinco esquinas del polígono, con valores 0, 200, 220, 230 y 160. El óptimo es $(A,M) = (30, 20)$ con valor 230. La figura lo dibuja.

*Diagrama: **El primal.** El pentágono es la región factible; la recta naranja de trazos, el objetivo $5A + 4M = 230$, apoya su borde en el vértice verde $(30,20)$. Moverla hacia arriba lo dejaría fuera de la región. La cuota $A \le 40$ pasa por el costado y no toca el óptimo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#07-diagrama-1))

La programación lineal sirve para diseñar algoritmos cuando el problema es **combinatorio**: elegir subconjuntos, recorridos, asignaciones. El truco es escribirlo con variables enteras y luego soltar el entero. Por ejemplo, la **cobertura de vértices** (*vertex cover*) de la ciudad del curso pide el menor conjunto de barrios tal que cada avenida tenga al menos un extremo en él. Con $x_v = 1$ si el barrio $v$ entra:

$$
\text{minimizar } \sum_{v} x_v \quad\text{sujeto a}\quad x_u + x_v \ge 1 \text{ para cada avenida } \{u,v\},\qquad x_v \in \{0,1\}.
$$

Con la condición $x_v \in \{0,1\}$ es un **programa entero** (*integer program*), un problema de la clase **NP** (*nondeterministic polynomial time*, tiempo polinomial no determinista: sus soluciones se verifican en tiempo polinomial) y **NP-difícil** (*NP-hard*: resolverlo rápido resolvería rápido todos los de esa clase). Si se cambia por $0 \le x_v \le 1$, es un LP, que se resuelve en tiempo polinomial. Esa relajación es el tema de la cuarta sección; antes, la herramienta que explica por qué un LP se puede certificar.

## El teorema de dualidad fuerte y la holgura complementaria

Hay una pregunta que se hace sin saber resolver el problema: ¿cómo se convence a alguien de que 230 es de verdad el máximo? Con una cota superior. Mira las dos restricciones activas: si se multiplica la de escáner por $y_1$ y la de revisión por $y_2$ (ambos no negativos) y se suman, queda $(2y_1 + 3y_2)A + (3y_1 + 2y_2)M \le 120y_1 + 130y_2$. Si los coeficientes de la izquierda son al menos $5$ y $4$, entonces $5A + 4M \le 120y_1 + 130y_2$ para todo punto factible: se acaba de acotar el objetivo desde arriba. Con $y_1 = 0{,}4$ y $y_2 = 1{,}4$ los coeficientes son exactamente 5 y 4, y la cota es $120 \cdot 0{,}4 + 130 \cdot 1{,}4 = 230$. Es el valor del óptimo: la cota es ajustada.

Buscar la mejor cota de este tipo es otro programa lineal, el **dual** (*dual*). Dado el **primal** $\max\{c^\top x : Ax \le b,\ x \ge 0\}$, su dual es $\min\{b^\top y : A^\top y \ge c,\ y \ge 0\}$: una variable $y_i$ por restricción del primal, una restricción por variable. El dual de la digitalización es

$$
\text{minimizar } 120y_1 + 130y_2 + 40y_3 \quad\text{con}\quad 2y_1 + 3y_2 + y_3 \ge 5,\quad 3y_1 + 2y_2 \ge 4,\quad y \ge 0.
$$

**Teorema 7.1** (dualidad débil (weak duality)). Si $x$ es factible para el primal y $y$ es factible para el dual, entonces $c^\top x \le b^\top y$.

**Demostración · [Teorema 7.1](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#a7-debil).** Como $y \ge 0$ y $Ax \le b$, se tiene $y^\top A x \le y^\top b$. Como $x \ge 0$ y $A^\top y \ge c$, se tiene $x^\top A^\top y \ge x^\top c$, es decir, $y^\top A x \ge c^\top x$. Juntando las dos desigualdades: $c^\top x \le y^\top A x \le b^\top y$.

∎

Es una demostración de una línea y tiene una consecuencia fuerte: si se encuentran $x$ e $y$ factibles con $c^\top x = b^\top y$, **ambos son óptimos**, y el dual es el certificado. La figura lo muestra como una recta numérica: todos los valores del primal quedan a la izquierda de todos los del dual.

*Diagrama: **Dualidad débil.** Cada punto azul es el valor de un plan factible (0, 160, 200, 220); cada punto naranja, el valor de una cota dual (250, 260, 300). Ninguno azul pasa de ninguno naranja. El verde, 230, es donde se tocan: primal $(30, 20)$ y dual $(0{,}4;\ 1{,}4;\ 0)$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#07-diagrama-3))

¿Siempre se tocan? Sí.

**Teorema 7.2** (dualidad fuerte (strong duality)). Si el primal tiene óptimo finito $v^*$, el dual también lo tiene y su valor es $v^*$.

La demostración usa el **lema de Farkas** (*Farkas' lemma*, en la versión de Gale): para una matriz $G$ y un vector $h$, o bien existe $y \ge 0$ con $Gy \ge h$, o bien existe $w \ge 0$ con $G^\top w \le 0$ y $h^\top w > 0$, y no ocurren ambas. (Que no ocurren ambas es una línea: $0 < h^\top w \le w^\top G y = (G^\top w)^\top y \le 0$. Que al menos una ocurre es un argumento geométrico de hiperplano separador, y se demuestra en [Investigación de operaciones, capítulo 4](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html).)

**Demostración · [Teorema 7.2](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#a7-fuerte).** Por la dualidad débil, todo $y$ dual factible cumple $b^\top y \ge v^*$. Se quiere ver que existe uno con $b^\top y \le v^*$. Supón que no: el sistema $A^\top y \ge c,\ -b^\top y \ge -v^*,\ y \ge 0$ no tiene solución. Es de la forma $Gy \ge h$ con $G = \begin{pmatrix} A^\top \\ -b^\top \end{pmatrix}$ y $h = \begin{pmatrix} c \\ -v^* \end{pmatrix}$. Por Farkas existe $w = (x, \lambda) \ge 0$ con $G^\top w \le 0$ y $h^\top w > 0$, es decir,

$$
Ax - \lambda b \le 0 \qquad\text{y}\qquad c^\top x - \lambda v^* > 0.
$$

*Caso $\lambda > 0$.* Entonces $x/\lambda$ es factible para el primal ($A(x/\lambda) \le b$ y $x/\lambda \ge 0$) y su valor es $c^\top x/\lambda > v^*$: contradice que $v^*$ sea el óptimo. *Caso $\lambda = 0$.* Entonces $Ax \le 0$, $x \ge 0$ y $c^\top x > 0$. Si $x_0$ es factible, $x_0 + tx$ es factible para todo $t \ge 0$ y su valor $c^\top x_0 + t\, c^\top x$ crece sin límite, lo que contradice que el óptimo sea finito. En los dos casos hay contradicción, así que existe un dual con $b^\top y \le v^*$, y por la dualidad débil, igual a $v^*$.

∎

Del teorema sale otra propiedad útil, la **holgura complementaria** (*complementary slackness*). Si $x^*$ e $y^*$ son óptimos, en la cadena de la dualidad débil todas las desigualdades son igualdades. De $y^{*\top}Ax^* = y^{*\top}b$ sale $y^*_i\,(b_i - A_i x^*) = 0$ para cada fila $i$: **si una restricción tiene holgura, su variable dual es cero; si su variable dual es positiva, la restricción está activa.** Y de $x^{*\top}A^\top y^* = x^{*\top}c$ sale lo simétrico para las variables.

En la digitalización, el óptimo $(30, 20)$ gasta todas las horas de escáner y de revisión (activas) pero solo 30 de las 40 plazas de cuota (holgura 10). Entonces $y_3 = 0$, y el dual es $y = (0{,}4;\ 1{,}4;\ 0)$: una hora más de escáner vale 0,4 centenas de lecturas, una de revisión, 1,4, y una plaza más de cuota, nada. Son los **precios sombra** (*shadow prices*) de la sensibilidad.

*Diagrama: **La geometría del dual.** El vector del objetivo $c = (5,4)$ es una mezcla con coeficientes no negativos de las normales de las restricciones activas: $c = 0{,}4\,(2,3) + 1{,}4\,(3,2)$. Los coeficientes son exactamente las variables duales. Si $c$ cayera fuera de ese cono, el vértice no sería óptimo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#07-diagrama-2))

> **Laboratorio interactivo: Un programa lineal en dos variables: mueve las restricciones y mira el óptimo del primal y el del dual coincidir**
>
> Los deslizadores cambian las horas de escáner, las de revisión, la cuota y el valor de cada tipo de libro. El pentágono se redibuja, el óptimo se desplaza (a veces salta a otro vértice) y el dual, resuelto aparte entre los vértices de su propia región, da siempre el mismo valor. La tabla muestra las variables duales, las holguras y su producto, que es 0 en las tres filas. Con «Sortear» se eligen un plan factible y una cota dual al azar para ver que el primero queda a la izquierda del óptimo y la segunda a la derecha.
>
> Mueve las horas disponibles o los valores de cada libro y mira el vértice óptimo cambiar. El dual se resuelve aparte, buscando entre los vértices de su propia región, y su valor coincide con el del primal: es la dualidad fuerte. La variable dual de una restricción con holgura es 0 (holgura complementaria); la de una activa es su precio sombra.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#07-lab-1

### Práctica (en la terminal): Resuelve el primal y el dual con `scipy` y comprueba la holgura complementaria

Vas a resolver los dos programas de la digitalización con `scipy.optimize.linprog` y la relajación de la cobertura de vértices de la ciudad. Usa la carpeta `avanzados` (con `biblioteca.py`) del capítulo 1, y su entorno virtual; instala `scipy`:

```
# Windows
cd $HOME\avanzados
.venv\Scripts\activate
pip install scipy

# macOS y Linux
cd ~/avanzados
source .venv/bin/activate
pip install scipy
```

Guarda este programa como `dual.py`:

```
"""dual.py: el primal y el dual de un programa lineal, y la relajación de la cobertura de vértices (capítulo 7).

Biblioteca Ejemplo digitaliza libros antiguos (A) y modernos (M) cada semana.
  maximizar   5 A + 4 M        (centenas de lecturas esperadas por semana)
  sujeto a    2 A + 3 M <= 120 (horas de escáner)
              3 A + 2 M <= 130 (horas de revisión)
                  A     <=  40 (cuota de libros antiguos)
              A, M >= 0

Uso: python dual.py       (necesita scipy y biblioteca.py en la misma carpeta)
"""
import numpy as np
from scipy.optimize import linprog, milp, LinearConstraint, Bounds

from biblioteca import AVENIDAS, BARRIOS

c = np.array([5, 4])
A = np.array([[2, 3], [3, 2], [1, 0]])
b = np.array([120, 130, 40])

# Primal: linprog minimiza, así que se cambia el signo de c.
primal = linprog(-c, A_ub=A, b_ub=b, bounds=(0, None), method="highs")
print("PRIMAL   (A, M) =", primal.x, " valor =", -primal.fun)

# Dual: minimizar b·y sujeto a Aᵀ y >= c, y >= 0  (se escribe -Aᵀ y <= -c).
dual = linprog(b, A_ub=-A.T, b_ub=-c, bounds=(0, None), method="highs")
print("DUAL     y =", np.round(dual.x, 4), " valor =", dual.fun)
print("Dualidad fuerte: primal == dual ->", np.isclose(-primal.fun, dual.fun))

# Holgura complementaria: y_i * (b_i - A_i x) = 0 para cada restricción.
holgura = b - A @ primal.x
print("holguras b - Ax =", holgura, "  y * holgura =", np.round(dual.x * holgura, 10))
print("El precio sombra de la cuota (y3) es 0 porque sobra cuota: A =", primal.x[0], "< 40")

# Sensibilidad: una hora más de escáner vale y1 centenas de lecturas.
mas = linprog(-c, A_ub=A, b_ub=b + np.array([1, 0, 0]), bounds=(0, None), method="highs")
print("Con 121 horas de escáner el valor sube de", -primal.fun, "a", round(-mas.fun, 4), "(y1 =", round(dual.x[0], 4), ")")

# Relajación lineal de la cobertura de vértices en la ciudad: min sum x_v, x_u + x_v >= 1, 0 <= x <= 1.
n = len(BARRIOS)
M = np.zeros((len(AVENIDAS), n))
for i, (u, v, _) in enumerate(AVENIDAS):
    M[i, BARRIOS.index(u)] = M[i, BARRIOS.index(v)] = 1
fraccionaria = linprog(np.ones(n), A_ub=-M, b_ub=-np.ones(len(AVENIDAS)), bounds=(0, 1), method="highs")
entera = milp(np.ones(n), constraints=LinearConstraint(M, lb=1), integrality=np.ones(n), bounds=Bounds(0, 1))
print("Cobertura de vértices en la ciudad: relajación =", fraccionaria.fun, " entera =", round(entera.fun),
      " brecha =", round(entera.fun / fraccionaria.fun, 3))
print("  x fraccionario:", {v: float(round(x, 2)) for v, x in zip(BARRIOS, fraccionaria.x)})
print("  cobertura entera:", [BARRIOS[i] for i in range(n) if entera.x[i] > 0.5])
```

```
# Windows
python dual.py

# macOS y Linux
python3 dual.py
```

**Qué observar:** el primal da $(A, M) = (30, 20)$ con valor 230 y el dual $y = (0{,}4;\ 1{,}4;\ 0)$ con el mismo valor 230: la dualidad fuerte. Las holguras son `[0, 0, 10]` y el producto con $y$ es cero en las tres filas, que es la holgura complementaria. Con 121 horas de escáner el valor sube de 230 a 230,4: exactamente $y_1 = 0{,}4$. Al final, la relajación de la cobertura de vértices cuesta 4 (con $x_v = \tfrac12$ en los ocho barrios) y la mejor cobertura entera, 5: una brecha de 1,25 que el cuarto apartado explica.

## Flujo máximo y corte mínimo como un par de programas duales

El [teorema de flujo máximo y corte mínimo del capítulo 6](https://aaramirez.github.io/algoritmos-avanzados/06-flujo-en-redes.html) es un caso de dualidad fuerte. El flujo máximo se escribe como programa lineal, agregando una arista de retorno de $t$ a $s$ y maximizando su flujo:

$$
\text{máx } f_{ts} \quad\text{con}\quad \sum_{e\ \text{entra a } v} f_e - \sum_{e\ \text{sale de } v} f_e = 0 \ \ (\forall v),\qquad f_e \le c_e,\qquad f \ge 0.
$$

Dualizando (una variable libre $d(v)$ por la conservación en cada nodo y una $z_e \ge 0$ por cada capacidad) queda:

$$
\text{mín } \sum_{e} c_e z_e \quad\text{con}\quad z_{(u,v)} \ge d(v) - d(u)\ \ \text{para cada arista},\qquad d(t) - d(s) \ge 1,\qquad z \ge 0.
$$

Se lee como un **corte fraccionario**: $d(v)$ es una distancia de $v$ a la fuente, y $z_e$ es cuánto «cruza» la arista $e$. Un corte de verdad es el caso en que $d$ vale 0 en $S$ y 1 en $T$, y entonces $z_e = 1$ exactamente en las aristas que van de $S$ a $T$, y $\sum c_e z_e = c(S,T)$. La figura lo dibuja con la red del capítulo 6.

*Diagrama: **El par primal-dual del flujo.** A la izquierda, la red con $d(v) = 0$ en $S = \{s, b\}$ y 1 en el resto, y $z = 1$ en las dos aristas que cruzan (naranja): el dual cuesta $10 + 9 = 19$. A la derecha, el diccionario: cada variable de flujo es una restricción del dual y cada restricción, una variable.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#07-diagrama-4))

La dualidad fuerte dice que el mínimo de este dual es igual al flujo máximo. Falta ver que ese mínimo se alcanza en un corte de verdad (con $d \in \{0,1\}$), y la demostración es corta y bonita: dada cualquier solución dual $(d, z)$ con $d(s) = 0$ y $d(t) \ge 1$, se elige un umbral $\theta$ al azar, uniforme en $[0,1)$, y se toma $S_\theta = \{v : d(v) \le \theta\}$. Una arista $(u,v)$ cruza de $S_\theta$ a su complemento cuando $d(u) \le \theta \lt d(v)$, y eso ocurre con probabilidad a lo más $\max(0,\, d(v) - d(u)) \le z_{(u,v)}$. Entonces el valor esperado de la capacidad del corte es a lo más $\sum c_e z_e$, y existe algún $\theta$ cuyo corte cuesta eso o menos. El mínimo fraccionario no es mejor que el mejor corte, y con la dualidad fuerte se recupera el teorema del capítulo 6. Es una segunda demostración, más general: la misma técnica (umbral aleatorio sobre una solución fraccionaria) aparece en el redondeo del capítulo 8.

## Relajación lineal y la brecha de integralidad

Para la cobertura de vértices, soltar la condición $x_v \in \{0,1\}$ da el LP

$$
\text{mín } \sum_v x_v\quad\text{con}\quad x_u + x_v \ge 1\ \ (\text{cada avenida}),\qquad 0 \le x_v \le 1.
$$

Es una **relajación lineal** (*linear relaxation*): se relajan las exigencias. Como todo programa entero factible lo es también para el relajado, el óptimo del LP es una **cota inferior** del óptimo entero: $\text{LP} \le \text{OPT}$. Es una cota que se calcula en tiempo polinomial, y eso es exactamente lo que hace falta para aproximar (capítulo 8).

¿Qué tan buena es la cota? La **brecha de integralidad** (*integrality gap*) es el peor cociente $\text{OPT}/\text{LP}$ sobre todas las instancias. En la ciudad, la relajación da 4 (poniendo $\tfrac12$ en los ocho barrios: cada avenida suma 1) y la mejor cobertura entera necesita 5: una razón de 1,25. En un triángulo, la relajación pone $\tfrac12$ en cada vértice y cuesta 1,5, mientras que cualquier cobertura entera necesita 2. En el grafo completo de $n$ vértices, el LP cuesta $n/2$ y el entero $n - 1$, así que la razón tiende a 2.

*Diagrama: **La brecha de integralidad.** A la izquierda, el triángulo con $x = \tfrac12$ en cada vértice: cuesta 1,5 y el mejor entero, 2. A la derecha, el grafo completo de $n$ vértices (azul, el entero $n - 1$; naranja, el fraccionario $n/2$): la razón sube a 1,33, 1,5, 1,67 y 1,75 con $n = 3, 4, 6, 8$, y tiende a 2.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#07-diagrama-5))

Esa brecha tiene dos lecturas. Una pesimista: ninguna técnica que compare con el LP puede prometer mejor que 2 para la cobertura de vértices. Una optimista: como en esta relajación las soluciones básicas óptimas solo usan 0, $\tfrac12$ y 1 (Nemhauser y Trotter, 1975), redondear «$x_v \ge \tfrac12$ pasa a 1» da una cobertura válida que cuesta a lo más el doble del LP; es la 2-aproximación del capítulo 8.

> **Laboratorio interactivo: La relajación de la cobertura de vértices en un grafo pequeño: compara el óptimo fraccionario con el entero**
>
> La ciudad de Biblioteca Ejemplo con un valor 0, ½ o 1 en cada barrio (pulsa un barrio para cambiarlo). El laboratorio calcula el óptimo fraccionario (4) y el entero (5) y marca en naranja las avenidas que tu asignación no cubre. Con «Poner el óptimo fraccionario» todos los barrios valen ½; con «Redondear» pasan a 1 los que valen ½ o más, y la cobertura resultante cuesta a lo más el doble. Pulsa «Grafo completo» o «Un triángulo» para ver cómo crece la brecha, y quita avenidas para armar grafos propios.
>
> El programa lineal es: minimizar la suma de los x(v) con x(u) + x(v) ≥ 1 en cada avenida y 0 ≤ x ≤ 1. Su óptimo siempre usa solo 0, ½ y 1 (resultado de Nemhauser y Trotter), así que el laboratorio lo encuentra revisando las 3⁸ combinaciones. El entero revisa las 2⁸. La razón entre ambos es la brecha de integralidad; con el grafo completo se acerca a 2.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#07-lab-2

## Matrices totalmente unimodulares: cuándo la relajación da soluciones enteras

A veces la brecha es cero: el LP siempre tiene un óptimo entero y no hace falta redondear. Pasa con el flujo (el capítulo 6 lo mostró con otro argumento) y con el emparejamiento bipartito. Una condición sobre la matriz lo explica.

Una matriz es **totalmente unimodular** (*totally unimodular*, TU) si todo menor cuadrado (el determinante de cualquier submatriz cuadrada) vale $0$, $1$ o $-1$.

**Teorema 7.3** (TU implica vértices enteros (Hoffman y Kruskal, 1956)). Si $A$ es totalmente unimodular y $b$ es entero, todo vértice del poliedro $\{x : Ax \le b,\ x \ge 0\}$ es entero.

**Demostración · [Teorema 7.3](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#a7-tu).** Un vértice $x^*$ del poliedro es la solución única de un sistema de $n$ ecuaciones linealmente independientes tomadas de las restricciones activas: $Bx^* = b'$, con $B$ una submatriz cuadrada invertible de las filas de $A$ y de las filas $-I$ (para las variables que valen 0), y $b'$ las partes derechas correspondientes, que son enteras. Si $B$ incluye filas de $-I$, el determinante de $B$ coincide, salvo el signo, con el de una submatriz cuadrada de $A$, así que vale $\pm 1$ (no es 0 porque $B$ es invertible); si no incluye filas de $-I$, es una submatriz de $A$ y vale $\pm 1$ por la misma razón. Por la regla de Cramer, $x^*_j = \det(B_j)/\det(B)$, donde $B_j$ es $B$ con la columna $j$ reemplazada por $b'$. El numerador es un determinante de enteros, entero, y el denominador es $\pm 1$. Entonces $x^*_j \in \mathbb{Z}$.

∎

Hace falta saber cuándo una matriz es TU, y hay una familia grande que lo es.

**Teorema 7.4** (la matriz de incidencia de un grafo bipartito es TU). Si $G$ es bipartito, su matriz de incidencia vértice-arista (una fila por vértice, una columna por arista, con un 1 donde el vértice es extremo de la arista) es totalmente unimodular.

**Demostración · [Teorema 7.4](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#a7-bip).** Por inducción en el tamaño $k$ de la submatriz cuadrada $N$. Para $k = 1$ todas las entradas son 0 o 1. Sea $k > 1$. Cada columna de $N$ tiene a lo más dos 1 (una arista tiene dos extremos). Tres casos. (1) Si alguna columna es toda ceros, $\det N = 0$. (2) Si alguna columna tiene exactamente un 1, se desarrolla el determinante por esa columna: $\det N = \pm \det N'$ con $N'$ de tamaño $k-1$, que es $0$ o $\pm 1$ por hipótesis. (3) Si todas las columnas tienen exactamente dos 1, como el grafo es bipartito, uno de los dos 1 está en una fila de un lado (libros) y el otro en una fila del otro lado (servidores). La suma de las filas del primer lado es el vector de unos, igual que la de las filas del segundo lado: las filas son linealmente dependientes y $\det N = 0$.

∎

Las consecuencias son directas. El LP de emparejamiento máximo, $\max \sum x_e$ con $\sum_{e \ni v} x_e \le 1$ en cada vértice, tiene matriz TU y partes derechas enteras: sus vértices son enteros, así que el LP **es** el emparejamiento. El dual (la cobertura de vértices de un grafo bipartito) también tiene vértices enteros, y por la dualidad fuerte, **el emparejamiento máximo es igual a la cobertura mínima** en un grafo bipartito (teorema de König). Y la matriz de incidencia de un grafo dirigido (la del flujo) es TU, que da la integridad del flujo sin hablar de caminos de aumento.

La condición de bipartito es necesaria: el triángulo no es bipartito, su matriz de incidencia tiene determinante 2, y por eso el LP de su cobertura tiene el vértice $(\tfrac12, \tfrac12, \tfrac12)$, el de la brecha.

*Diagrama: **Cuándo la relajación da enteros.** A la izquierda, el grafo bipartito (libros contra servidores) con su matriz de incidencia, totalmente unimodular: sus vértices son enteros. A la derecha, el triángulo, con determinante 2: el poliedro tiene un vértice fraccionario, el $(\tfrac12, \tfrac12, \tfrac12)$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/07-programacion-lineal-como-herramienta.html#07-diagrama-6))

## Tiempo polinomial: el elipsoide (Khachiyan, 1979) y los puntos interiores (Karmarkar, 1984)

La dualidad explica por qué un LP se puede certificar. Queda saber si se puede resolver rápido. El método símplex de Dantzig (1947) recorre vértices del poliedro mejorando el objetivo, y en la práctica es rapidísimo, pero en el peor caso toma tiempo exponencial: Klee y Minty (1972) construyeron poliedros donde visita todos los vértices. Spielman y Teng (2004) explicaron por qué casi nunca ocurre con su análisis suavizado, que perturba un poco los datos.

Que la programación lineal está en **P** (*polynomial time*, la clase de problemas que se resuelven en tiempo polinomial) lo demostró **Khachiyan** (1979) con el **método del elipsoide** (*ellipsoid method*): mantiene un elipsoide que contiene al poliedro, pregunta si su centro es factible y, si no lo es, usa la restricción violada para cortar a la mitad y encerrar lo que queda en otro elipsoide de menor volumen. Con un número polinomial de pasos, o el centro cae dentro, o el volumen baja de lo que puede tener un poliedro no vacío. Es teóricamente polinomial y en la práctica lento, pero tiene una virtud conceptual: solo necesita un **oráculo de separación** (*separation oracle*: dado un punto, decir una restricción que viola), de modo que sirve incluso si el LP tiene exponencialmente muchas restricciones, mientras se sepa separar en tiempo polinomial.

**Karmarkar** (1984) dio el primer método de **puntos interiores** (*interior point method*) polinomial que además es competitivo en la práctica: en lugar de caminar por el borde, avanza por el interior de la región factible siguiendo una trayectoria central hacia el óptimo. Las bibliotecas actuales combinan ambos mundos: HiGHS (el solucionador que usa SciPy, el de la práctica) trae símplex dual y puntos interiores, y los solucionadores comerciales y libres hacen lo mismo. Si existe un algoritmo de tiempo **fuertemente** polinomial para la programación lineal (que no dependa del tamaño de los números) es una pregunta abierta.

> **En la práctica.** Un solucionador de LP es una pieza de infraestructura: la usan planificadores de producción, empresas de energía para repartir carga, aerolíneas para asignar tripulaciones y compañías de telecomunicaciones para dimensionar redes. En código, el trabajo del ingeniero es formular: decidir las variables, escribir restricciones y objetivo, y pasar $A$, $b$ y $c$ al solucionador. Para los problemas enteros se usa un solucionador de programación entera mixta (por ejemplo, el que trae `scipy.optimize.milp`), que resuelve relajaciones lineales una y otra vez, dentro de un esquema de ramificación y corte.

## La idea clave

El dual de un programa lineal es una cota que certifica la optimalidad: resolver uno es demostrar el otro. La dualidad débil, de una línea, dice que toda solución del dual acota toda solución del primal; la fuerte, que existe un par que se toca. Con ella, el teorema de flujo máximo y corte mínimo es un caso particular. Si el problema es entero, su relajación lineal es una cota inferior calculable en tiempo polinomial, y la brecha de integralidad mide cuánto se aleja del entero; cuando la matriz es totalmente unimodular, la brecha es cero.

## Pruébate

### Pruébate

- **Con el primal $\max 5A + 4M$ del capítulo, ¿qué cota dual da $y = (1, 1, 0)$ y por qué es factible?**
  Respuesta: Es factible porque $2\cdot 1 + 3 \cdot 1 + 0 = 5 \ge 5$ y $3 \cdot 1 + 2 \cdot 1 = 5 \ge 4$. Da la cota $120 + 130 = 250$: ningún plan factible vale más de 250.
- **Si encuentras un plan que vale 230 y una cota dual de 230, ¿qué puedes afirmar sin resolver nada más?**
  Respuesta: Que ambos son óptimos. Por la dualidad débil, ningún plan supera 230 y el plan alcanza 230.
- **¿Qué indica una variable dual positiva sobre la restricción que le corresponde en el óptimo?**
  Respuesta: Que la restricción está activa (sin holgura) en todo óptimo primal, por la holgura complementaria, y que relajarla una unidad subiría el valor en esa variable dual, que es su precio sombra.
- **¿Por qué en un triángulo la relajación de la cobertura de vértices cuesta 1,5?**
  Respuesta: Porque poner $\tfrac12$ en cada vértice cumple $x_u + x_v = 1$ en las tres aristas y suma 1,5, y no hay solución factible más barata: sumando las tres restricciones sale $2\sum x \ge 3$.
- **¿Qué falla con el triángulo para que su matriz de incidencia no sea totalmente unimodular?**
  Respuesta: Su determinante vale 2, porque el grafo tiene un ciclo impar, y por eso el poliedro tiene el vértice fraccionario $(\tfrac12, \tfrac12, \tfrac12)$. En un grafo bipartito las filas de un lado suman lo mismo que las del otro y el determinante se anula.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. El **método símplex** recorre vértices; ¿qué es una **base** y qué es la **degeneración** y por qué puede hacer que el símplex dé vueltas sin avanzar?
   Pista: busca «simplex degeneracy cycling Bland's rule».
2. El poliedro de **Klee-Minty** es un cubo deformado. ¿Cuáles son sus inecuaciones en tres variables y qué reglas de pivote lo recorren entero y cuáles no?
   Pista: busca «Klee-Minty cube inequalities pivot rule».
3. ¿Qué es la **programación semidefinida** y en qué se parece y se diferencia de la programación lineal?
   Pista: busca «semidefinite programming Goemans Williamson max cut».
4. ¿Qué es el **método de ramificación y corte** (*branch and cut*) con que los solucionadores resuelven programas enteros?
   Pista: busca «branch and cut Gomory cuts integer programming».
5. ¿Qué es la **dualidad lagrangiana** y cómo generaliza el dual de un LP a problemas no lineales?
   Pista: busca «Lagrangian duality Karush Kuhn Tucker conditions».

## Para saber más

### Para saber más

- [Investigación de operaciones: dualidad y sensibilidad](https://aaramirez.github.io/investigacion-de-operaciones/04-dualidad-y-sensibilidad.html) · precios sombra, el lema de Farkas y la interpretación económica
- [Williamson y Shmoys, The Design of Approximation Algorithms](https://www.designofapproxalgs.com/) · libro gratuito; el capítulo 1 usa la relajación lineal y el dual como herramienta de diseño, en inglés
- [Documentación de scipy.optimize.linprog](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html) · el solucionador de la práctica, con HiGHS, en inglés
- [Programación lineal (Wikipedia)](https://es.wikipedia.org/wiki/Programaci%C3%B3n_lineal) · historia del símplex, el elipsoide y los puntos interiores
- [Matriz totalmente unimodular (Wikipedia)](https://en.wikipedia.org/wiki/Unimodular_matrix) · propiedades y ejemplos, en inglés
