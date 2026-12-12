# Algoritmos avanzados

> Las técnicas que siguen después de un primer curso de algoritmos: análisis amortizado, algoritmos aleatorizados, hashing avanzado, estructuras de datos avanzadas, arreglos de sufijos, flujo en redes, programación lineal como herramienta, aproximación, algoritmos en línea, bosquejos para datos masivos y complejidad parametrizada.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/algoritmos-avanzados/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Analizar de otra manera

Tres herramientas que cambian la pregunta: el costo promedio de una secuencia, el costo esperado con azar y el hashing con garantías probabilísticas.

### 01. Análisis amortizado

El costo de una secuencia de operaciones: método agregado, contable y del potencial, hasta la unión-búsqueda de Tarjan.

- Por qué el peor caso de una operación engaña: el arreglo dinámico que se duplica
- El método agregado
- El método contable: pagar por adelantado
- El método del potencial
- El contador binario y la pila con vaciado múltiple
- Unión-búsqueda con compresión de caminos y unión por rango: la cota de la inversa de Ackermann (Tarjan, 1975)
- Amortizado no es promedio: la diferencia con el análisis de caso medio

**Laboratorios**

- El arreglo dinámico: mueve el factor de crecimiento y mira el costo de cada inserción y el costo amortizado acumulado
- Unión-búsqueda en vivo: une conjuntos y mira cómo la compresión de caminos aplana los árboles

**La idea clave:** Algunas operaciones caras pagan por muchas baratas: lo que importa es el costo total de la secuencia.

### 02. Algoritmos aleatorizados

Las Vegas y Monte Carlo, el corte mínimo de Karger, las cotas de Chernoff y la prueba de primalidad de Miller-Rabin.

- Por qué tirar una moneda: contra el adversario y por simplicidad
- Las Vegas y Monte Carlo
- Quicksort aleatorizado y selección rápida: el análisis del valor esperado con variables indicadoras
- El corte mínimo de Karger y la amplificación por repetición
- Concentración: las desigualdades de Markov y Chebyshev y las cotas de Chernoff
- Miller-Rabin: primalidad con error tan pequeño como se quiera (la teoría de números está en Matemáticas discretas)
- Desaleatorizar: el método de las esperanzas condicionales

**Laboratorios**

- El algoritmo de Karger: contrae aristas al azar, repite cientos de veces y compara la frecuencia de éxito con la cota 2/n²
- Chernoff a la vista: lanza *n* monedas muchas veces y compara el histograma con la cota

**La idea clave:** El azar en el algoritmo, no en los datos: la garantía vale para cualquier entrada.

### 03. Hashing avanzado

Hashing universal, perfecto y cuckoo, filtros de Bloom, hashing consistente y MinHash para detectar copias.

- Hashing universal (Carter y Wegman, 1979) y la independencia de *k* vías
- Hashing perfecto de dos niveles (FKS)
- Hashing cuckoo: dos lugares posibles y búsqueda en tiempo constante
- Filtros de Bloom: pertenencia con falsos positivos controlados
- Hashing consistente: repartir llaves entre servidores que entran y salen (su uso está en Sistemas distribuidos)
- Similitud de Jaccard, MinHash y LSH: los libros casi idénticos de la biblioteca

**Laboratorios**

- Un filtro de Bloom: mueve el tamaño y el número de funciones hash y mira la tasa de falsos positivos contra la fórmula
- Hashing cuckoo: inserta llaves y mira los desalojos en cadena hasta que hace falta rehacer la tabla
- MinHash: dos textos, sus firmas y la similitud estimada frente a la real al aumentar el número de funciones

**La idea clave:** Elegir la función hash al azar de una familia convierte el peor caso en un caso improbable.

## Parte 2 · Estructuras y cadenas

Estructuras de datos con garantías que no da un árbol balanceado común, y los índices de texto que hacen posible buscar en millones de libros.

### 04. Estructuras de datos avanzadas

Montículos de Fibonacci, árboles biselados, listas de saltos, van Emde Boas, estructuras persistentes y estructuras pensadas para la caché.

- Montículos de Fibonacci y por qué mejoran Dijkstra en teoría
- Árboles biselados (*splay*): reorganizarse con cada acceso
- Listas de saltos: un árbol balanceado hecho con monedas
- Árboles de van Emde Boas: operaciones en O(log log u)
- Estructuras persistentes: copiar el camino y compartir el resto
- El modelo de memoria externa: árboles B y algoritmos ajenos a la caché (la caché por dentro está en Arquitectura del computador)

**Laboratorios**

- Un árbol biselado: busca una llave y mira las rotaciones que la suben a la raíz, con el potencial antes y después
- Lista de saltos: inserta llaves, mira los niveles que salen al azar y la búsqueda que baja por ellos
- Persistencia: modifica un árbol y navega entre sus versiones, con los nodos compartidos marcados

**La idea clave:** Una estructura se diseña para la secuencia de operaciones que va a recibir, no para una operación aislada.

### 05. Algoritmos de cadenas: arreglos de sufijos e índices de texto

Árboles y arreglos de sufijos, el arreglo LCP, Aho-Corasick, la transformada de Burrows-Wheeler y el índice FM.

- Más allá de KMP: buscar muchos patrones en un texto enorme
- Aho-Corasick: un autómata para muchos patrones a la vez
- Árboles de sufijos y el algoritmo de Ukkonen en una sección
- Arreglos de sufijos: construcción por duplicación de prefijos y SA-IS en tiempo lineal
- El arreglo LCP de Kasai y sus usos: la subcadena repetida más larga
- La transformada de Burrows-Wheeler y el índice FM: buscar dentro del texto comprimido (la compresión está en Teoría de la información)

**Laboratorios**

- Construye el arreglo de sufijos de una frase y mira la búsqueda binaria de un patrón sobre él
- La transformada de Burrows-Wheeler: rota, ordena, toma la última columna y deshaz la transformación paso a paso

**La idea clave:** Ordenar todos los sufijos una vez convierte cualquier búsqueda posterior en una búsqueda binaria.

## Parte 3 · Optimización combinatoria

Problemas de asignar, cubrir y recorrer: unos se resuelven exactos con flujo y dualidad, otros solo se aproximan con garantía.

### 06. Flujo en redes

Ford-Fulkerson, Edmonds-Karp y Dinic, el teorema de flujo máximo y corte mínimo, emparejamientos y flujo de costo mínimo.

- Redes, capacidades y flujos (el modelado de problemas de transporte está en Investigación de operaciones)
- La red residual y los caminos de aumento: Ford-Fulkerson
- El teorema de flujo máximo y corte mínimo, con la demostración
- Edmonds-Karp y Dinic: cotas polinomiales
- Emparejamiento bipartito y Hopcroft-Karp
- Reducciones a flujo: asignar réplicas de libros a servidores con capacidad
- Flujo de costo mínimo

**Laboratorios**

- Ford-Fulkerson paso a paso: elige el camino de aumento, mira la red residual y el corte mínimo al final
- Asigna réplicas a servidores como un problema de flujo y mira qué restricción forma el cuello de botella

**La idea clave:** Muchos problemas de asignación son un flujo máximo disfrazado, y el corte mínimo certifica que no se puede más.

### 07. La programación lineal como herramienta de diseño

Formular, dualizar y relajar: la dualidad como técnica de demostración y la relajación lineal de problemas enteros.

- Formular un problema combinatorio como programa lineal (el método símplex está en Investigación de operaciones)
- El teorema de dualidad fuerte y la holgura complementaria
- Flujo máximo y corte mínimo como un par de programas duales
- Relajación lineal y la brecha de integralidad
- Matrices totalmente unimodulares: cuándo la relajación da soluciones enteras
- Tiempo polinomial: el elipsoide (Khachiyan, 1979) y los puntos interiores (Karmarkar, 1984)

**Laboratorios**

- Un programa lineal en dos variables: mueve las restricciones y mira el óptimo del primal y el del dual coincidir
- La relajación de la cobertura de vértices en un grafo pequeño: compara el óptimo fraccionario con el entero

**La idea clave:** El dual de un programa lineal es una cota que certifica la optimalidad: resolver uno es demostrar el otro.

### 08. Algoritmos de aproximación

Garantías para problemas NP-difíciles: cobertura de vértices, cobertura de conjuntos, el viajero métrico, la mochila y el redondeo.

- El factor de aproximación: una garantía, no una heurística (la NP-completitud está en Teoría de la computación)
- Cobertura de vértices: la 2-aproximación por emparejamiento maximal
- Cobertura de conjuntos: el voraz y su factor ln n
- El viajero métrico: el árbol de expansión duplicado y Christofides
- La mochila: un esquema de aproximación totalmente polinomial (FPTAS)
- Redondeo de programas lineales y el método primal-dual
- Inaproximabilidad: el teorema PCP en una sección

**Laboratorios**

- Cobertura de conjuntos: el voraz contra el óptimo en instancias al azar y el peor caso armado a mano
- El viajero métrico: el recorrido de Christofides, el óptimo y la razón entre ambos en ciudades que tú colocas
- La mochila con FPTAS: mueve ε y mira el tiempo de cálculo y la calidad de la solución

**La idea clave:** Cuando el óptimo es inalcanzable, una cota inferior calculable permite garantizar qué tan cerca se está.

## Parte 4 · Sin todos los datos

Decidir sin conocer el futuro, resumir datos que no caben en memoria y aprovechar la estructura que hace manejables a los problemas difíciles.

### 09. Algoritmos en línea y análisis competitivo

Decidir sin saber qué viene: el alquiler de esquís, la paginación, LRU y los algoritmos aleatorizados contra el adversario.

- El modelo en línea y el factor competitivo
- El problema del alquiler de esquís: comprar o seguir alquilando
- Paginación: LRU y FIFO son *k*-competitivos (Sleator y Tarjan, 1985) y el óptimo fuera de línea de Bélády
- La cota inferior determinista y el adversario
- Marcado aleatorizado: el factor O(log k)
- Actualización de listas con mover al frente
- Algoritmos con predicciones: cuando un modelo sugiere el futuro

**Laboratorios**

- La caché de la biblioteca: una secuencia de consultas contra LRU, FIFO, marcado aleatorizado y Bélády, con los fallos de cada uno
- Sé el adversario: arma la secuencia de consultas que más castiga a LRU y compárala con la cota k

**Prácticas**

- Con Python instalado, usa `functools.lru_cache(maxsize=4)` sobre una función y llámala con una secuencia de argumentos que tú eliges; imprime `cache_info()` al final. Qué observar: el número de fallos (*misses*) coincide con el que da el laboratorio para LRU con *k* = 4 sobre la misma secuencia.

**La idea clave:** Sin conocer el futuro, se compara contra quien sí lo conoce: el factor competitivo mide el precio de no saber.

### 10. Algoritmos para datos masivos: *streaming* y bosquejos

Muestreo de reservorio, Misra-Gries, Count-Min, HyperLogLog y las cotas inferiores por complejidad de comunicación.

- El modelo de flujo de datos: una pasada y memoria sublineal
- Muestreo de reservorio
- Elementos frecuentes: Misra-Gries
- Count-Min y Count-Sketch: frecuencias aproximadas con error acotado
- Contar distintos: Flajolet-Martin y HyperLogLog
- El segundo momento con AMS (Alon, Matias y Szegedy, 1996)
- Cotas inferiores por complejidad de comunicación

**Laboratorios**

- Las consultas de la biblioteca como flujo: Count-Min estima cuántas veces se buscó cada título; mueve el ancho y la profundidad y mira el error
- HyperLogLog: cuenta visitantes distintos con unos cientos de bytes y compara el error con la fórmula

**La idea clave:** Un bosquejo responde con error acotado usando memoria mucho menor que los datos: se cambia exactitud por espacio.

### 11. Complejidad parametrizada y algoritmos exactos

Problemas NP-difíciles que se vuelven tratables cuando un parámetro es pequeño: FPT, núcleos, ancho de árbol y codificación por colores.

- Más allá de P y NP: medir la dificultad con un parámetro
- Tratable con parámetro fijo (FPT) y árboles de búsqueda acotados: cobertura de vértices en O(2ᵏ n)
- Kernelización: reducir la instancia a un núcleo
- Ancho de árbol y programación dinámica sobre la descomposición
- Codificación por colores (Alon, Yuster y Zwick, 1995)
- La jerarquía W y por qué el clique probablemente no es FPT
- Algoritmos exponenciales exactos y la hipótesis del tiempo exponencial (ETH)

**Laboratorios**

- Cobertura de vértices con parámetro *k*: el árbol de búsqueda que se ramifica y se poda, y su tamaño frente a 2ᵏ
- Una descomposición en árbol de un grafo: mueve las bolsas y mira el ancho y la tabla de programación dinámica

**La idea clave:** La dificultad de un problema puede estar concentrada en un parámetro: si ese parámetro es pequeño, el problema es tratable.

---

# Análisis amortizado

*Biblioteca Ejemplo guarda sus listas en arreglos que crecen y agrupa las ediciones de un mismo libro con un bosque de conjuntos. En ambos casos hay operaciones que, sueltas, parecen carísimas, y sin embargo el sistema anda de prisa. Este capítulo enseña a medir el costo de una secuencia de operaciones en lugar del de una sola: tres métodos (agregado, contable y del potencial), su aplicación al arreglo dinámico, al contador binario y a la pila, y la demostración de que la unión-búsqueda con dos heurísticas cuesta casi una constante por operación. Aquí también se prepara la carpeta de prácticas de todo el curso y se publica `biblioteca.py`, la base de los scripts.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué el peor caso de una operación engaña: el arreglo dinámico que se duplica

El equipo de búsqueda de Biblioteca Ejemplo guarda en un **arreglo dinámico** (*dynamic array*, uno que crece cuando se llena) los títulos que cada lector va consultando durante su sesión. Nadie sabe de antemano cuántos serán, así que el arreglo crece: empieza con capacidad 1 y, cada vez que se llena, se pide uno del doble de tamaño y se copian los elementos. Mirada una por una, la peor inserción copia todo el arreglo: cuesta $O(n)$. Si el análisis se quedara ahí, un millón de inserciones costaría, «en el peor caso», un millón por un millón. Es una cota correcta y completamente engañosa: la inserción cara casi nunca ocurre, y cuando ocurre ha dejado espacio libre para muchas baratas.

> **Imagínalo así.** La revisión anual de un auto cuesta mucho de golpe. Quien la paga cuando llega el día ve un mes carísimo entre once baratos. Quien aparta una cuota cada mes en una alcancía ve un gasto parejo, y la revisión sale de lo ahorrado. El costo **amortizado** es esa cuota: lo que se cobra por operación, de modo que lo ahorrado en las baratas pague las caras. Lo que importa es el total de la secuencia, no el peor mes.

El **análisis amortizado** (*amortized analysis*) formaliza la alcancía. Dada una secuencia de $n$ operaciones sobre una estructura que parte vacía, si en el peor caso (sobre todas las secuencias posibles de ese largo) el costo total es $T(n)$, el **costo amortizado** (*amortized cost*) por operación es $T(n)/n$. No hay probabilidad en la definición: la garantía vale para **cada** secuencia, no en promedio sobre algunas. Fue Robert Tarjan quien la sistematizó en «Amortized computational complexity» (1985, *SIAM Journal on Algebraic and Discrete Methods*), con las técnicas que siguen.

Con el arreglo que se duplica, el costo de cada inserción es 1 (escribir) más el tamaño del arreglo si estaba lleno (copiar). Las primeras 16 inserciones (n.º es el número de la inserción) cuestan

| n.º | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| costo | 1 | 2 | 3 | 1 | 5 | 1 | 1 | 1 |
| n.º | **9** | **10** | **11** | **12** | **13** | **14** | **15** | **16** |
| costo | 9 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

para un total de 31, menos que $3 \cdot 16 = 48$. El capítulo 4 de [Algoritmos y estructuras de datos](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html) ya mostró que el costo es menor que 3 por inserción; aquí se formaliza ese «menos de 3» con tres métodos distintos y se aplica a otras estructuras.

### Práctica (en la terminal): Prepara la carpeta `avanzados` y comprueba la base común del curso

Todos los scripts de las prácticas viven en una carpeta `avanzados`, con un entorno virtual de Python y un archivo `biblioteca.py` que da los mismos números que los laboratorios del navegador: el generador de azar `mulberry32`, la función hash del curso y los datos de Biblioteca Ejemplo. Necesitas Python 3.9 o más reciente. En los demás capítulos se agregan los scripts de cada tema y, desde el capítulo 6, una biblioteca más (`networkx`, después `scipy`).

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force $HOME\avanzados | Out-Null
Set-Location $HOME\avanzados
py -m venv .venv
.venv\Scripts\activate

# macOS y Linux
mkdir -p ~/avanzados
cd ~/avanzados
python3 -m venv .venv
source .venv/bin/activate
```

Guarda este programa como `biblioteca.py` dentro de esa carpeta (con cualquier editor de texto):

```
"""biblioteca.py: los datos comunes del curso «Algoritmos avanzados» (Biblioteca Ejemplo).

Es la base de los scripts de las prácticas (carpeta `avanzados`). Da los mismos números que los
laboratorios del navegador: el mismo azar (mulberry32), el mismo hash y los mismos datos, de modo
que un resultado del script se puede comparar con el del laboratorio. Solo usa la biblioteca
estándar. `python biblioteca.py` imprime unas cifras de comprobación.

Contenido:
  azar(semilla)        generador mulberry32: función que da floats en [0, 1)
  fmix32, fnv1a        el mezclador final de MurmurHash3 y FNV-1a de 32 bits (sobre UTF-8)
  hash32(x, i)         la función i de la familia de hash del curso, para un entero x
  FRASE, PALABRA       los textos de los capítulos de cadenas
  CONSULTAS            la secuencia de 20 consultas sobre los títulos A a G (cachés)
  BARRIOS, AVENIDAS    la ciudad del curso (8 barrios, 14 avenidas con su largo en km)
  consultas_zipf(...)  un flujo de consultas con distribución de Zipf (s = 1)
"""
from bisect import bisect_left
from functools import lru_cache

M32 = 0xFFFFFFFF  # máscara de 32 bits: Python no desborda, así que se recorta a mano

def azar(semilla=42):
    """Generador mulberry32: devuelve una función que da floats en [0, 1).

    Es un generador pequeño y rápido, con semilla de 32 bits. El curso lo usa en todas partes
    (también en JavaScript) para que una misma semilla dé la misma secuencia en el navegador
    y en Python.
    """
    estado = [semilla & M32]

    def imul(a, b):
        return (a * b) & M32

    def siguiente():
        estado[0] = (estado[0] + 0x6D2B79F5) & M32
        t = estado[0]
        t = imul(t ^ (t >> 15), t | 1)
        t ^= (t + imul(t ^ (t >> 7), t | 61)) & M32
        return ((t ^ (t >> 14)) & M32) / 4294967296

    return siguiente

def fmix32(h):
    """Mezclador final de MurmurHash3 (32 bits): cada bit de la entrada cambia a todos los de la salida."""
    h &= M32
    h ^= h >> 16
    h = (h * 0x85EBCA6B) & M32
    h ^= h >> 13
    h = (h * 0xC2B2AE35) & M32
    h ^= h >> 16
    return h

def fnv1a(texto):
    """FNV-1a de 32 bits sobre los bytes UTF-8 del texto."""
    h = 0x811C9DC5
    for b in texto.encode("utf-8"):
        h ^= b
        h = (h * 0x01000193) & M32
    return h

def hash32(x, i):
    """La función i de la familia del curso, para un entero x de 32 bits.

    hash32(x, 1), hash32(x, 2), … son las funciones que usan el filtro de Bloom, MinHash,
    Count-Min, HyperLogLog y el hashing cuckoo. Es una familia práctica, no una familia
    universal demostrada (la teoría de Carter y Wegman está en el capítulo 3).
    """
    return fmix32((x + i * 0x9E3779B9) & M32)

FRASE = "tres tristes tigres tragaban trigo en un trigal"   # 47 caracteres
PALABRA = "banana"                                          # se le agrega el centinela «$» donde haga falta
CONSULTAS = list("ABCDABEABCDEFAGABCDE")  # siete títulos A-G, 20 consultas

# La ciudad del curso: barrios y avenidas (origen, destino, kilómetros).
BARRIOS = ["C", "P", "M", "V", "D", "R", "E", "B"]
AVENIDAS = [("C", "P", 3), ("C", "M", 2), ("C", "V", 4), ("C", "D", 5), ("P", "M", 4), ("P", "B", 6),
            ("M", "V", 3), ("V", "D", 2), ("V", "R", 4), ("D", "E", 3), ("R", "E", 5), ("R", "B", 2),
            ("E", "B", 6), ("M", "R", 7)]

def consultas_zipf(n=100_000, titulos=1000, semilla=42):
    """Flujo de n consultas Zipf (s = 1) sobre los títulos 1..titulos: el título 1 es el más pedido."""
    acum, s = [], 0.0
    for i in range(1, titulos + 1):
        s += 1 / i
        acum.append(s)
    r = azar(semilla)
    return [bisect_left(acum, r() * s) + 1 for _ in range(n)]

if __name__ == "__main__":
    flujo = consultas_zipf()
    print("Zipf: título 1", flujo.count(1), "título 2", flujo.count(2), "título 10", flujo.count(10),
          "título 1000", flujo.count(1000))
    print("hash32(fnv1a('banana'), 1) =", hash32(fnv1a("banana"), 1))

    @lru_cache(maxsize=4)
    def pedir(titulo):
        return titulo

    for t in CONSULTAS:
        pedir(t)
    print("lru_cache(maxsize=4) sobre CONSULTAS:", pedir.cache_info())
```

Y ejecútalo:

```
# Windows
py biblioteca.py

# macOS y Linux
python3 biblioteca.py
```

**Qué observar:** tres líneas. La primera cuenta un flujo de 100.000 consultas con distribución de Zipf sobre los títulos 1 a 1.000: el título 1 aparece 13.190 veces, el 2 aparece 6.718, el 10 aparece 1.332 y el 1.000 aparece solo 15 (unos pocos títulos reciben casi todo el tráfico, como en cualquier biblioteca real). La segunda es el hash de `banana`: **265979990**, un número que se repite en cualquier máquina porque la función es determinista. La tercera es la caché de Python con capacidad 4 sobre la secuencia de 20 consultas de los títulos A a G: `CacheInfo(hits=5, misses=15, maxsize=4, currsize=4)`. Esa cifra reaparece en el capítulo 9.

## El método agregado

El **método agregado** (*aggregate method*) es el más directo: se acota el costo total $T(n)$ de cualquier secuencia de $n$ operaciones y se divide entre $n$. Todas las operaciones reciben el mismo costo amortizado, sea cual sea su costo real.

Para el arreglo que se duplica, las copias ocurren cuando el tamaño es $1, 2, 4, \dots, 2^k$, con $2^k < n$, y cada una copia tantos elementos como el tamaño. Las copias suman una serie geométrica:

$$
1 + 2 + 4 + \dots + 2^k = 2^{k+1} - 1 < 2n,
$$

porque $2^k \le n - 1$. Las $n$ escrituras cuestan $n$ en total, así que $T(n) < n + 2n = 3n$ y el costo amortizado es menor que 3, para toda secuencia de inserciones.

El mismo argumento sirve para cualquier factor de crecimiento $g > 1$. Si el arreglo se multiplica por $g$ al llenarse, los tamaños copiados crecen al menos por el factor $g$ en cada vuelta, y el último no pasa de $n$; la suma de todos es a lo más $n(1 + 1/g + 1/g^2 + \cdots) = n\,g/(g-1)$. El costo amortizado queda acotado por

$$
1 + \frac{g}{g-1} = \frac{2g-1}{g-1}.
$$

Con $g = 2$ es 3; con $g = 1{,}5$, 4; con $g = 4$, $2{,}33$. Cuanto más cerca de 1 está $g$, más seguido se copia y más sube la cota (con $g \to 1$ crece sin límite). Cuanto mayor es $g$, menos copias, pero más memoria vacía: con $g = 4$ el arreglo puede estar vacío en tres cuartos de su capacidad. Es una disyuntiva de ingeniería entre tiempo y espacio que cada lenguaje resuelve a su manera (ver el recuadro del final).

¿Y si, en vez de multiplicar, el arreglo sumara una constante $k$ a su capacidad? Los tamaños copiados serían $1, 1 + k, 1 + 2k, \dots$, y su suma ronda $n^2/(2k)$: el costo amortizado crece con $n$. Crecer en proporción, no en cantidad fija, es lo que hace que la serie sea geométrica y la suma, lineal. El laboratorio deja moverse entre las dos formas de crecer.

> **Laboratorio interactivo: El arreglo dinámico: mueve el factor de crecimiento y mira el costo de cada inserción y el costo amortizado acumulado**
>
> Arriba, una barra por inserción: azules las baratas (costo 1) y naranjas las que copian. Abajo, el costo total acumulado frente a la cota $(2g-1)/(g-1)$ por inserción, en verde. Con factor 2 y 16 inserciones sale el total 31 del capítulo (la cota da 48); con factor 1,5 sale 54. Sube $n$ a 300 y mira cómo el promedio se estabiliza por debajo de la cota. Cambia a «Se le suma una constante»: el promedio ya no se estabiliza y crece con $n$. Pulsa «Iniciar» para verlo inserción por inserción.
>
> Escribir un elemento cuesta 1 y copiar un elemento al arreglo nuevo cuesta 1. La capacidad inicial es 1; al llenarse pasa a max(c + 1, ⌊c·g⌋) o a c + k. Con g = 2 y 16 inserciones el total es 31, menos que 3·16 = 48. La cota (2g − 1)/(g − 1) es asintótica: con el redondeo a enteros el promedio puede rebasarla por unas centésimas con n pequeño.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html#01-lab-1

El método agregado es simple, pero tiene un límite: asigna el mismo costo a todas las operaciones. Cuando una estructura tiene varias operaciones con costos distintos (apilar, desapilar y vaciar de golpe, por ejemplo), conviene cobrar un precio diferente a cada una. De eso se encargan los otros dos métodos.

## El método contable: pagar por adelantado

El **método contable** (*accounting method*) es la alcancía de la analogía. A cada operación se le **cobra** un costo amortizado $\hat{c}$ que puede ser mayor o menor que su costo real $c$. Si cobra de más, la diferencia se deposita como **crédito** (monedas) sobre elementos de la estructura; si cobra de menos, la operación gasta crédito ya depositado. La regla de oro: el **banco** (la suma de los créditos) nunca queda negativo. Si se cumple, el costo real total no pasa del cobrado,

$$
\sum c_i \;\le\; \sum \hat{c}_i,
$$

porque en todo momento lo gastado es lo cobrado menos lo que queda en el banco.

Para el arreglo dinámico se cobran **3 monedas** por inserción: 1 paga escribir el elemento y las otras 2 se depositan. La figura sigue las 16 inserciones: las barras son el costo real y la línea azul, el saldo del banco, que termina en 17.

*Diagrama: **Método contable en el arreglo dinámico.** Cada inserción paga 3 monedas (línea verde punteada). Las barras naranjas son el costo real: las inserciones 2, 3, 5 y 9 son las que copian, y la 9 es la más cara, con 9. La línea azul es el saldo del banco después de cada inserción. Baja cuando una inserción cara gasta el ahorro (de 9 a 3 en la inserción 9) pero nunca pasa de cero. Al final sobran 17 monedas: $3 \cdot 16 - 31$.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html#01-diagrama-1))

Hay que demostrar que el banco no se vacía. Se prueba que **justo antes de una inserción que copia $c$ elementos, el banco tiene exactamente $c + 1$ monedas**. Para $c = 1$ es cierto: la primera inserción cobró 3 y gastó 1, y quedan 2. Si es cierto para una copia de $c$, esa inserción cobra 3, gasta $c + 1$ (copiar $c$ y escribir 1) y el banco queda en $(c + 1) + 3 - (c + 1) = 3$. El arreglo pasa a capacidad $2c$ con $c + 1$ elementos y faltan $c - 1$ inserciones sin copia para llenarlo; cada una gasta 1 y deposita 2. Cuando se llena otra vez con $2c$ elementos, el banco vale $3 + 2(c - 1) = 2c + 1$, que es justo $c' + 1$ para $c' = 2c$. El banco nunca queda en rojo y el costo amortizado es 3 por inserción, como en el método agregado.

Dónde conviene este método: cuando es natural imaginar a **dónde** va cada moneda («una moneda en cada elemento de la segunda mitad del arreglo»). Es muy intuitivo, pero con estructuras complicadas llevar la cuenta de qué moneda está en qué objeto se vuelve un problema de contabilidad. El método del potencial resuelve eso con una sola fórmula.

## El método del potencial

El **método del potencial** (*potential method*) pone todo el banco en una sola función del **estado** de la estructura. Sea $D_i$ el estado después de la operación $i$. Una **función potencial** $\Phi$ le asigna a cada estado un número real tal que $\Phi(D_0) = 0$ y $\Phi(D_i) \ge 0$ para todo $i$. El costo amortizado de la operación $i$ es

$$
\hat{c}_i = c_i + \Phi(D_i) - \Phi(D_{i-1}).
$$

Una operación cara que **baja** el potencial paga con él; una barata que lo **sube** guarda para después. Es exactamente el banco de la sección anterior, ahora escrito como una función del estado.

**Teorema 1.1** (costo real y costo amortizado). Si $\Phi(D_0) = 0$ y $\Phi(D_n) \ge 0$, entonces $\sum_{i=1}^{n} c_i \le \sum_{i=1}^{n} \hat{c}_i$.

**Demostración · [Teorema 1.1](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html#c1-potencial).** Sumando la definición de $\hat{c}_i$ sobre $i = 1, \dots, n$, los potenciales se anulan de a pares (suma telescópica):

$$
\sum_{i=1}^{n} \hat{c}_i = \sum_{i=1}^{n} c_i + \sum_{i=1}^{n} \bigl(\Phi(D_i) - \Phi(D_{i-1})\bigr) = \sum_{i=1}^{n} c_i + \Phi(D_n) - \Phi(D_0) = \sum_{i=1}^{n} c_i + \Phi(D_n).
$$

Como $\Phi(D_n) \ge 0$, el costo real no supera la suma de los amortizados. $\blacksquare$

∎

**El potencial del arreglo dinámico.** Sean $t$ el número de elementos y $c$ la capacidad. Se elige

$$
\Phi = 2t - c + 1.
$$

Para ver que sirve hay que comprobar dos cosas.

*El potencial es no negativo y vale 0 al principio.* Al inicio $t = 0$, $c = 1$ y $\Phi = 0$. Después de la primera copia, el arreglo siempre tiene más de la mitad llena: una copia deja $t = c/2 + 1$ y $t$ solo crece hasta llenar $c$. Entonces $t \ge c/2$ y $\Phi = 2t - c + 1 \ge 1$ (cuando $c = 1$, $\Phi = 2t \ge 0$).

*El costo amortizado es 3.* Hay dos casos.

- **Inserción sin copia** ($t < c$): $c_i = 1$, el tamaño sube en 1 y la capacidad no cambia, así que $\Delta\Phi = +2$ y $\hat{c}_i = 1 + 2 = 3$.
- **Inserción con copia** ($t = c$): se copian $t$ elementos y se escribe 1, así que $c_i = t + 1$. Antes, $\Phi = 2t - t + 1 = t + 1$. Después, el tamaño es $t + 1$ y la capacidad $2t$, y $\Phi = 2(t+1) - 2t + 1 = 3$. Entonces $\Delta\Phi = 3 - (t + 1) = 2 - t$ y $\hat{c}_i = (t + 1) + (2 - t) = 3$.

En los dos casos $\hat{c}_i = 3$, y por el teorema $\sum c_i \le 3n$. Es el mismo 3 de los otros dos métodos y la misma cuenta de la figura: con $n = 16$, $\sum \hat{c}_i = 48 = 31 + \Phi(D_{16})$ y $\Phi(D_{16}) = 2 \cdot 16 - 16 + 1 = 17$. El saldo del banco de la figura 1 es, inserción por inserción, el potencial.

*Diagrama: **La inserción 9 vista con el potencial.** Arriba, el arreglo de capacidad 8, lleno: $\Phi = 2 \cdot 8 - 8 + 1 = 9$. La inserción copia los 8 elementos y escribe el noveno (costo real 9), y deja un arreglo de capacidad 16 con 9 elementos: $\Phi = 2 \cdot 9 - 16 + 1 = 3$. El potencial bajó 6 y el costo amortizado es $9 - 6 = 3$. La caja inferior resume las dos cuentas y el total.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html#01-diagrama-2))

La ventaja del potencial es que la prueba se reduce a **dos cálculos locales** por operación (cuánto cuesta y cuánto cambia $\Phi$), sin mirar la historia. La dificultad es la otra: encontrar la función. No hay receta; la regla práctica es que $\Phi$ mida el **trabajo adelantado** (los unos de un contador, los elementos de una pila, los elementos de la segunda mitad de un arreglo) y que baje justo cuando una operación lo gasta.

## El contador binario y la pila con vaciado múltiple

Dos clásicos para practicar con los tres métodos.

**El contador binario.** Un contador de $k$ bits parte de cero y se incrementa $n$ veces; el costo de un incremento es el número de bits que voltea. Pasar de 7 a 8 (`0111` a `1000`) voltea 4; pasar de 8 a 9, 1. En el peor caso un incremento cuesta $k$, y el análisis ingenuo da $O(nk)$. Con el método agregado: el bit $i$ (contando desde 0) cambia cada $2^i$ incrementos, o sea $\lfloor n/2^i \rfloor$ veces, y la suma sobre todos los bits es menor que $n \sum_{i \ge 0} 2^{-i} = 2n$.

Con el potencial, sea $\Phi$ el **número de unos** del contador. Un incremento que voltea $t$ unos a cero y un cero a uno cuesta $c = t + 1$; el potencial cambia en $\Delta\Phi = 1 - t$. Entonces

$$
\hat{c} = (t + 1) + (1 - t) = 2,
$$

para todo incremento. Como $\Phi \ge 0$ y $\Phi$ inicial es 0, los $n$ incrementos cuestan a lo más $2n$ (en la figura, 15 volteos en 8 incrementos, menos que 16). La versión contable es la más corta: cada incremento cobra 2, una moneda paga el cero que pasa a uno y la otra se queda sobre ese uno, para pagar después el volteo de vuelta a cero. Todo uno del contador lleva una moneda.

*Diagrama: **Contador binario de 4 bits, de 0 a 8.** Cada fila es un incremento: en naranja, los bits que se voltean. El costo real $c$ va de 1 a 4. El potencial $\Phi$ es el número de unos y el costo amortizado $\hat{c} = c + \Delta\Phi$ vale 2 en todas las filas. En el paso de 7 a 8 se voltean 4 bits y $\Phi$ baja en 2: la inserción cara se paga con los unos acumulados.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html#01-diagrama-3))

**La pila con vaciado múltiple.** Una pila ofrece `apilar(x)` (costo 1), `desapilar()` (costo 1) y `vaciar(k)`, que desapila hasta $k$ elementos (costo igual al número que saca, a lo más el tamaño $s$ de la pila). Una sola `vaciar` puede costar $O(n)$. El potencial natural es $\Phi = s$, el tamaño de la pila, que mide cuánto trabajo queda por hacer. `apilar` cuesta 1 y sube $\Phi$ en 1: $\hat{c} = 2$. `desapilar` cuesta 1 y baja $\Phi$ en 1: $\hat{c} = 0$. `vaciar(k)` cuesta $m = \min(k, s)$ y baja $\Phi$ en $m$: $\hat{c} = 0$. Cualquier secuencia de $n$ operaciones cuesta a lo más $2n$, aunque alguna cueste $n$: para vaciar algo, antes hubo que apilarlo.

Un aviso: las cotas amortizadas dependen del **conjunto de operaciones permitidas**. Si el contador también pudiera decrementar, alternar entre 8 y 7 (`1000` y `0111`) cuesta 4 volteos en cada paso, para siempre: $\Theta(nk)$ en total. El potencial «número de unos» ya no sirve (bajar de 8 a 7 sube los unos de 1 a 3), y el análisis tendría que rehacerse con otra función.

## Unión-búsqueda con compresión de caminos y unión por rango: la cota de la inversa de Ackermann (Tarjan, 1975)

La **estructura de unión-búsqueda** (*union-find*, también conjuntos disjuntos, *disjoint sets*) mantiene una partición de $n$ elementos con tres operaciones: `crear(x)`, `buscar(x)`, que devuelve el representante del conjunto de $x$, y `unir(a, b)`, que junta los conjuntos de $a$ y de $b$. En Biblioteca Ejemplo sirve para agrupar ediciones: cada vez que alguien declara que dos ediciones son del mismo libro, se unen sus conjuntos, y el sistema pregunta constantemente «¿estas dos ediciones son la misma obra?» con dos búsquedas. Kruskal la usa para detectar ciclos al armar un árbol generador, como se vio en [Árboles generadores](https://aaramirez.github.io/algoritmos/10-arboles-generadores.html). Se implementa con un **bosque**: cada conjunto es un árbol, cada nodo apunta a su padre y la raíz es el representante. `buscar` sube hasta la raíz; `unir` busca las dos raíces y cuelga una de la otra.

Sin cuidado, un árbol puede degenerar en una cadena y `buscar` cuesta $O(n)$. Dos heurísticas lo arreglan:

- **Unión por rango** (*union by rank*): cada raíz guarda un **rango**, una cota de su altura que empieza en 0. Al unir se cuelga la raíz de menor rango de la de mayor rango; si empatan, una cuelga de la otra y el rango de la nueva raíz sube en 1.
- **Compresión de caminos** (*path compression*): al buscar $x$, todos los nodos del camino de $x$ a la raíz pasan a apuntar directamente a la raíz.

*Diagrama: **Las dos heurísticas.** A la izquierda, `unir(4, 6)`: el árbol de raíz 1 (rango 2) y el de raíz 5 (rango 1); la raíz de menor rango, 5, cuelga de la de mayor, 1, y la altura sigue en 2. A la derecha, `buscar(8)` sobre una cadena: la búsqueda recorre 4 aristas y, al terminar, 5, 6, 7 y 8 apuntan directamente a la raíz, de modo que la próxima búsqueda de cualquiera de ellos cuesta 1.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html#01-diagrama-4))

> **Laboratorio interactivo: Unión-búsqueda en vivo: une conjuntos y mira cómo la compresión de caminos aplana los árboles**
>
> Diez ediciones, numeradas de 1 a 10. Pulsa «Secuencia mixta: paso a paso» para ver las 12 operaciones una por una, o arma las tuyas con los selectores a y b. Activa y desactiva el rango y la compresión: la tabla de la derecha muestra, con las mismas operaciones, cuántas aristas recorren las búsquedas en las cuatro configuraciones (en la secuencia mixta, 14, 13, 8 y 6). Prueba también «Cadena unir(1, k)»: sin rango se arma una cadena de altura 9 y las 13 operaciones recorren 71 aristas en total; con rango, 1. La lectura compara la altura con $\lfloor \log_2 n \rfloor$.
>
> Cada operación hace una o dos búsquedas (unir busca las dos raíces); el costo de una búsqueda es el número de aristas que recorre hasta la raíz. Sin rango, unir(a, b) cuelga la raíz de a de la raíz de b; con rango, cuelga la de menor rango de la de mayor (en empate, la de b de la de a, y el rango de la raíz sube en 1). Con unión por rango la altura nunca pasa de ⌊log₂ n⌋.
>
> Se usa en la página: https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html#01-lab-2

**Lema 1.** El rango de un nodo no cambia cuando deja de ser raíz, y el rango de un nodo es estrictamente menor que el de su padre. (Unir solo cambia el rango de una raíz; la compresión reasigna el padre a un ancestro, que tiene rango aun mayor.)

**Lema 2.** A lo más $n/2^r$ nodos tienen rango $r$; en particular todo rango es a lo más $\log_2 n$.

*Demostración.* Mirando el bosque **sin** comprimir (la compresión no toca los rangos), un nodo de rango $r$ tiene al menos $2^r$ descendientes, contado él mismo: la raíz sube de $r - 1$ a $r$ solo al unir dos raíces de rango $r - 1$, cada una con al menos $2^{r-1}$ nodos, y el rango es estrictamente creciente hacia la raíz. Dos nodos distintos del mismo rango no comparten descendientes, porque un descendiente común tendría a los dos en su camino a la raíz, con rangos estrictamente crecientes. Los conjuntos de descendientes de los nodos de rango $r$ son disjuntos y cada uno tiene al menos $2^r$ elementos, así que hay a lo más $n/2^r$ de ellos. $\blacksquare$

Con solo la unión por rango, los árboles tienen altura a lo más $\log_2 n$ y toda operación cuesta $O(\log n)$. Con las dos heurísticas, la cota baja casi hasta una constante. Se define la torre de potencias $B(0) = 1$, $B(g) = 2^{B(g-1)}$ (1, 2, 4, 16, 65.536, …) y el **logaritmo iterado** $\log^* n$ (*iterated logarithm*), el número de veces que hay que aplicar $\log_2$ a $n$ para llegar a 1 o menos: $\log^* 16 = 3$ y $\log^* 65.536 = 4$. Para cualquier $n$ que quepa en el universo, $\log^* n \le 5$.

**Teorema 1.2** (unión-búsqueda con las dos heurísticas, cota con log*). Con unión por rango y compresión de caminos, una secuencia de $m$ operaciones `buscar` y `unir` sobre $n$ elementos cuesta $O((m + n)\log^* n)$ en total.

*Diagrama: **Los rangos en grupos y a quién se cobra cada arista.** Los rangos de 0 a 65.536 en cinco grupos, cada uno la torre $B(g)$ anterior más uno hasta $B(g)$. En el grupo $g$ hay a lo más $n/B(g)$ nodos y cada uno se cobra a lo más $B(g)$ veces, es decir, a lo más $n$ cobros por grupo. Una arista que cambia de grupo se cobra a la búsqueda; una que se queda en su grupo se cobra al nodo.* ([ver el diagrama](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html#01-diagrama-5))

**Demostración · [Teorema 1.2](https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html#c1-logestrella).** Una `unir` es dos `buscar` más $O(1)$, así que basta contar el costo de las búsquedas, que es el número de aristas que recorren. Se reparten los rangos en **grupos**: el grupo $g$ contiene los rangos mayores que $B(g-1)$ y menores o iguales que $B(g)$ (el grupo 0 tiene los rangos 0 y 1). Como todo rango es a lo más $\log_2 n$, hay a lo más $\log^* n$ grupos (figura 5).

*Cuántos nodos hay en un grupo.* Por el lema 2, el grupo $g$ tiene a lo más $\sum_{r > B(g-1)} n/2^r = n/2^{B(g-1)} = n/B(g)$ nodos.

*A quién se cobra cada arista.* Sea una búsqueda con camino $x_0, x_1, \dots, x_\ell$ (con $x_\ell$ la raíz). Los rangos crecen estrictamente a lo largo del camino, así que los grupos no decrecen. La última arista, $x_{\ell-1} \to x_\ell$, se cobra a la búsqueda. Cada otra arista $x_i \to x_{i+1}$ ($i \le \ell - 2$) se cobra así:

- si $x_i$ y $x_{i+1}$ están en **grupos distintos**, a la búsqueda: como los grupos son a lo más $\log^* n$ y no decrecen, hay a lo más $\log^* n$ de estas aristas por camino;
- si están en el **mismo grupo**, al nodo $x_i$.

Las búsquedas reciben entonces a lo más $\log^* n + 1$ cobros cada una: en total $O(m \log^* n)$.

*Cuántas veces se cobra a un nodo.* Cuando se cobra a $x_i$ del grupo $g$, la compresión le da como nuevo padre a la raíz $x_\ell$, cuyo rango es **mayor** que el de su antiguo padre $x_{i+1}$ (porque $x_{i+1}$ no era la raíz). Por el lema 1 el rango del padre de $x_i$ solo puede crecer, y estrictamente en cada cobro. Los rangos del grupo $g$ están entre $B(g-1) + 1$ y $B(g)$, así que tras a lo más $B(g)$ cobros el padre de $x_i$ queda en un grupo mayor, y desde entonces nunca más se le cobra a $x_i$ por este motivo.

*Total de cobros a los nodos.* El grupo $g$ aporta a lo más $\dfrac{n}{B(g)} \cdot B(g) = n$ cobros. Con a lo más $\log^* n$ grupos, los cobros a los nodos suman $O(n \log^* n)$. Sumando ambos cobros, el costo total es $O((m + n)\log^* n)$. $\blacksquare$

∎

La cota de $\log^* n$ ya es casi lineal, pero no es la mejor. **Tarjan (1975)** demostró, en «Efficiency of a good but not linear set union algorithm» (*Journal of the ACM*), que las mismas dos heurísticas dan $O(m\,\alpha(m, n))$, donde $\alpha$ es una **inversa de la función de Ackermann**. La función de Ackermann crece más rápido que cualquier función recursiva primitiva (una torre de torres), y su inversa crece tan despacio que $\alpha(n) \le 4$ para todo $n$ menor que $A_4(1)$, un número mayor que la cantidad de átomos del universo observable ($A_3(1) = 2.047$, y $A_4(1)$ es una torre de potencias que no cabe escribir). Por eso en la práctica se dice «constante».

*La idea de la demostración* (se enuncia, no se repite): en lugar de los $\log^* n$ grupos de rangos se usa una jerarquía de niveles $A_0, A_1, A_2, \dots$ de la función de Ackermann, y a cada nodo se le asigna el nivel más alto $k$ tal que el rango de su padre es al menos $A_k$ de su propio rango. Con un potencial que cuenta cuántas veces falta para que el padre suba de nivel, cada búsqueda gasta a lo más $\alpha$ de potencial por camino más lo que cuesta recorrerlo, y la compresión lo devuelve al mismo precio. Es la misma idea del teorema anterior (agrupar y cobrar según el progreso del padre) con una malla mucho más fina. La cota es **óptima**: el mismo Tarjan (1979) mostró que ningún algoritmo de este estilo en el modelo de punteros puede hacerlo mejor que $\Omega(m\,\alpha(m, n))$, y Fredman y Saks (1989) probaron la misma cota inferior para todo algoritmo en el modelo de sondas de celdas.

## Amortizado no es promedio: la diferencia con el análisis de caso medio

Se confunden fácilmente, y no son lo mismo.

- El **análisis de caso medio** (*average-case analysis*) promedia el costo de **una** operación sobre una distribución de las **entradas**. Su garantía es probabilística y depende de un supuesto: que las entradas se parecen a la distribución. Un adversario que elige las entradas puede romperla.
- El **análisis amortizado** promedia el costo de **una secuencia** en el **peor caso**. No supone ninguna distribución ni usa probabilidad: es una cota determinista que vale para cada secuencia posible, incluida la peor.
- Las dos se mezclan en el **costo amortizado esperado** de un algoritmo aleatorizado (el hashing cuckoo del [capítulo 3](https://aaramirez.github.io/algoritmos-avanzados/03-hashing-avanzado.html)): promedia sobre secuencias y, además, sobre las monedas del algoritmo.

Una consecuencia práctica: amortizado $O(1)$ no es $O(1)$ por operación. Con el arreglo dinámico, la inserción 9 sigue costando 9: un sistema que necesite responder siempre en el mismo plazo (un controlador en tiempo real, un servidor con latencias de cola exigentes) no puede aceptar la pausa. Se resuelve **desamortizando**, es decir, repartiendo el trabajo caro entre las operaciones siguientes. Redis lo hace con su tabla hash: al agrandarla no copia todo de golpe, sino que va moviendo unos cuantos cubos en cada operación mientras convive con la tabla vieja (*incremental rehashing*). El costo total no cambia, pero ya no hay una operación que bloquee a todas las demás.

Otra advertencia: la cota amortizada supone que la estructura **se usa en secuencia**. Si se pudiera volver varias veces a un estado ya caro (una estructura persistente, que conserva las versiones anteriores), el adversario repetiría la operación cara desde ese mismo estado y el ahorro que el análisis suponía no se acumula. Por eso las estructuras persistentes del [capítulo 4](https://aaramirez.github.io/algoritmos-avanzados/04-estructuras-de-datos-avanzadas.html) necesitan otros argumentos.

> **En la práctica.** Cada lenguaje resolvió la disyuntiva del factor de crecimiento a su manera. La lista de **CPython** crece solo un 12,5 % más un colchón (la capacidad que pide es $(n + n/8 + 6)$ redondeada hacia abajo a un múltiplo de 4), de modo que en la versión 3.12 la capacidad pasa por 0, 4, 8, 16, 24, 32, 40, 52, 64, 76…: prefiere gastar menos memoria, a costa de copiar más seguido y de una cota amortizada mayor (alrededor de 10 por `append`). `ArrayList` de **Java** crece un 50 % ($g = 1{,}5$, cota 4) y `std::vector` de C++ crece según la implementación de la biblioteca estándar: las bibliotecas de GCC (*GNU Compiler Collection*) y de LLVM (*Low Level Virtual Machine*) duplican; la de Visual C++ multiplica por 1,5. Los *slices* de **Go** duplicaban en capacidades pequeñas y crecían cerca de un 25 % en las grandes, con un salto brusco en medio; desde la versión 1.18 las notas de versión dicen que la fórmula cambió para evitar esas transiciones bruscas, y el factor baja de forma gradual de 2 hacia 1,25 a partir de unos 256 elementos. La unión-búsqueda con compresión de caminos y unión por tamaño (una variante de la de rango, con el tamaño del árbol en lugar de su rango) es la que trae, por ejemplo, la clase `UnionFind` de NetworkX.

### Práctica (en la terminal): Mide el costo de una secuencia: arreglo dinámico, contador binario y unión-búsqueda

Vas a correr los experimentos del capítulo: el costo de las 16 primeras inserciones, el promedio con distintos factores de crecimiento, el contador, las cuatro combinaciones de heurísticas de la unión-búsqueda y la capacidad real de una lista de Python. Usa la carpeta `avanzados` y el `biblioteca.py` de la primera práctica, con el entorno virtual activado. Solo usa la biblioteca estándar.

Guarda este programa como `amortizado.py`:

```
"""amortizado.py: el costo de una secuencia de operaciones (capítulo 1).

Cuatro experimentos: el arreglo dinámico con distintos factores de crecimiento, el contador
binario, unión-búsqueda con y sin las dos heurísticas, y la lista de Python (cuándo pide memoria).
Uso: python amortizado.py
"""
import struct
import sys

from biblioteca import azar

def arreglo_dinamico(n, factor=2.0, inicial=1):
    """Costo de cada una de las n inserciones: escribir cuesta 1 y copiar cada elemento, 1."""
    cap, tam, costos = inicial, 0, []
    for _ in range(n):
        costo = 1
        if tam == cap:                       # lleno: pedir más espacio y copiar
            costo += tam
            cap = max(cap + 1, int(cap * factor))
        tam += 1
        costos.append(costo)
    return costos

def contador_binario(n):
    """Bits que se voltean en cada incremento de un contador binario que parte de 0."""
    x, volteos = 0, []
    for _ in range(n):
        v, y = 1, x
        while y & 1:                         # los unos del final pasan a cero
            y >>= 1
            v += 1
        x += 1
        volteos.append(v)
    return volteos

class UnionBusqueda:
    """Bosque de conjuntos disjuntos con unión por rango y compresión de caminos opcionales."""

    def __init__(self, n, rango=True, compresion=True):
        self.padre = list(range(n + 1))      # los elementos son 1..n
        self.rango = [0] * (n + 1)
        self.usa_rango, self.usa_compresion = rango, compresion
        self.pasos = 0                       # aristas recorridas en todas las búsquedas

    def buscar(self, x):
        camino = [x]
        while self.padre[camino[-1]] != camino[-1]:
            camino.append(self.padre[camino[-1]])
            self.pasos += 1
        raiz = camino[-1]
        if self.usa_compresion:
            for y in camino:
                self.padre[y] = raiz
        return raiz

    def unir(self, a, b):
        ra, rb = self.buscar(a), self.buscar(b)
        if ra == rb:
            return
        if self.usa_rango:
            if self.rango[ra] < self.rango[rb]:
                ra, rb = rb, ra
            self.padre[rb] = ra
            if self.rango[ra] == self.rango[rb]:
                self.rango[ra] += 1
        else:
            self.padre[ra] = rb              # sin rango: la raíz de a cuelga de la de b

def capacidades_de_lista(n=70):
    """Capacidad de una lista de Python tras cada append (se deduce de sys.getsizeof)."""
    ptr = struct.calcsize("P")
    base = sys.getsizeof([])
    lista, caps = [], []
    for i in range(n):
        lista.append(i)
        cap = (sys.getsizeof(lista) - base) // ptr
        if not caps or cap != caps[-1][1]:
            caps.append((len(lista), cap))
    return caps

if __name__ == "__main__":
    print("== Arreglo dinámico: 16 inserciones con factor 2 ==")
    costos = arreglo_dinamico(16, 2)
    print("costos:", *costos, "| total", sum(costos), "| 3n =", 3 * 16)

    print("\n== Costo total por inserción, según el factor de crecimiento ==")
    for factor in (1.25, 1.5, 2, 4):
        n = 10_000
        total = sum(arreglo_dinamico(n, factor))
        cota = (2 * factor - 1) / (factor - 1)
        print(f"factor {factor:<4}: {total / n:5.2f} por inserción (cota {cota:.2f})")
    for n in (100, 1000, 10_000):
        costos = arreglo_dinamico(n, 1)      # factor 1: crece de a 1 (el mínimo del algoritmo)
        print(f"crecer de a 1 (n = {n}): {sum(costos) / n:.1f} por inserción: crece con n")

    print("\n== Contador binario: 16 incrementos ==")
    v = contador_binario(16)
    print("bits volteados:", *v, "| total", sum(v), "| cota 2n =", 2 * 16)

    print("\n== Unión-búsqueda: diez ediciones, secuencia en cadena unir(1, k) y cuatro búsquedas ==")
    for rango in (False, True):
        for compresion in (False, True):
            uf = UnionBusqueda(10, rango, compresion)
            for k in range(2, 11):
                uf.unir(1, k)
            for x in (1, 1, 1, 2):
                uf.buscar(x)
            print(f"rango={rango!s:<5} compresión={compresion!s:<5}: {uf.pasos} aristas recorridas")

    print("\n== Unión-búsqueda con 100.000 operaciones al azar sobre 10.000 elementos ==")
    for rango in (False, True):
        for compresion in (False, True):
            r = azar(42)
            uf = UnionBusqueda(10_000, rango, compresion)
            for _ in range(100_000):
                a, b = 1 + int(r() * 10_000), 1 + int(r() * 10_000)
                uf.unir(a, b) if r() < 0.5 else uf.buscar(a)
            print(f"rango={rango!s:<5} compresión={compresion!s:<5}: {uf.pasos / 100_000:.2f} aristas por operación")

    print("\n== Capacidad de una lista de Python (cambia al hacer append) ==")
    print("(largo, capacidad):", capacidades_de_lista())
```

Y ejecútalo (tarda unos segundos):

```
# Windows
py amortizado.py

# macOS y Linux
python3 amortizado.py
```

**Qué observar:** las 16 inserciones cuestan `1 2 3 1 5 1 1 1 9 1 1 1 1 1 1 1`, total **31** (menos que 48). Con 10.000 inserciones los promedios son 2,64 (factor 2), 3,43 (1,5), 5,15 (1,25) y 1,55 (4): todos bajo su cota $(2g-1)/(g-1)$, que son 3, 4, 6 y 2,33; con crecimiento de a 1 el promedio es $n/2$ y no se acota (50,5 con 100 inserciones; 5.000,5 con 10.000). El contador voltea 31 bits en 16 incrementos (menos que $2n = 32$). En la cadena, las aristas recorridas son **71, 27, 1 y 1** (sin nada, solo compresión, solo rango, las dos); con operaciones al azar, la unión sin heurísticas pasa de 1.400 aristas por operación y las dos juntas bajan a 1,39. La lista de Python pide memoria en los largos 1, 5, 9, 17, 25, 33, 41, 53 y 65 (capacidades 4, 8, 16, 24, 32, 40, 52, 64, 76 en una instalación de 64 bits con Python 3.12; otra versión puede mostrar otros números). El tamaño de sus saltos, cercano a 1,125, es la disyuntiva de CPython.

## La idea clave

**Algunas operaciones caras pagan por muchas baratas: lo que importa es el costo total de la secuencia.** El análisis amortizado acota ese total con el método agregado (se suma todo y se divide), el contable (cada operación cobra una cuota y guarda crédito) o el del potencial (el crédito es una función del estado, con $\hat{c} = c + \Delta\Phi$). Con esas herramientas el arreglo que se duplica cuesta 3 por inserción, el contador y la pila 2 por operación, y la unión-búsqueda con las dos heurísticas $O(\log^* n)$ por operación (Tarjan afina esa cota a $\alpha(n)$). No es un promedio probabilístico: es una garantía determinista para cada secuencia.

## Pruébate

### Pruébate

- **Un arreglo dinámico que triplica su capacidad al llenarse, ¿qué costo amortizado por inserción garantiza el método agregado?**
  Respuesta: Con $g = 3$ la cota es $(2g - 1)/(g - 1) = 5/2 = 2{,}5$: las copias suman a lo más $n \cdot 3/2 = 1{,}5n$ y las escrituras $n$. El análisis es el mismo que con $g = 2$.
- **Con el potencial $\Phi = 2t - c + 1$, ¿cuánto vale $\Phi$ justo antes y justo después de la inserción 17 (el arreglo tiene capacidad 16 y está lleno)? ¿Cuál es el costo amortizado?**
  Respuesta: Antes $\Phi = 2 \cdot 16 - 16 + 1 = 17$; después $t = 17$, $c = 32$ y $\Phi = 2 \cdot 17 - 32 + 1 = 3$. El costo real es 17 y $\hat{c} = 17 + (3 - 17) = 3$.
- **Un contador binario de 8 bits se incrementa 100 veces desde cero. ¿Cuántos volteos hay a lo más? ¿Y exactamente?**
  Respuesta: A lo más $2 \cdot 100 = 200$. Exactamente, el bit $i$ se voltea $\lfloor 100/2^i \rfloor$ veces: $100 + 50 + 25 + 12 + 6 + 3 + 1 + 0 = 197$.
- **La pila con `vaciar(k)` tiene un costo real de 1.000 en una operación. ¿Contradice el costo amortizado de 2?**
  Respuesta: No. El costo amortizado promedia sobre la secuencia: para vaciar 1.000 elementos hubo antes 1.000 `apilar`, que ya cobraron 2 cada una y dejaron esa cantidad de crédito en el potencial. El total de $n$ operaciones sigue sin pasar de $2n$.
- **¿Por qué la unión por rango sola da $O(\log n)$ por operación y no mejor?**
  Respuesta: Porque la altura puede llegar a $\lfloor \log_2 n \rfloor$ (con árboles que se unen siempre de rango igual) y una búsqueda del nodo más profundo recorre toda esa altura una y otra vez si no hay compresión.
- **Alternar `incrementar` y `decrementar` en un contador de $k$ bits en el borde $2^{k-1}$, ¿rompe la cota de 2 por operación? ¿Por qué?**
  Respuesta: Sí: cada paso voltea $k$ bits y el costo total es $nk$. El potencial «número de unos» no cubre el decremento, que puede pasar los unos de 1 a $k-1$ (de $2^{k-1}$ a $2^{k-1}-1$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Al crecer, `realloc` a veces no copia nada. ¿Cuándo puede una biblioteca ampliar un bloque de memoria sin mover los datos, y cómo cambia eso el análisis del arreglo dinámico?
   Pista: busca «realloc in-place expansion mremap».
2. El **arreglo redimensionable** de Brodnik, Carlsson, Demaine, Munro y Sedgewick (1999) usa solo $O(\sqrt{n})$ de memoria desperdiciada. ¿Cómo la logra y qué sacrifica?
   Pista: busca «resizable arrays in optimal time and space Brodnik».
3. La **función de Ackermann** crece más que cualquier función recursiva primitiva. ¿Cómo se define $A_k(j)$ y por qué su inversa $\alpha(n)$ es la correcta para describir la unión-búsqueda?
   Pista: busca «Ackermann function inverse alpha union-find».
4. Una tabla que crece al llenarse y también se encoge al vaciarse, ¿por qué rompe la cota amortizada si se reduce a la mitad apenas queda a la mitad de su capacidad, y qué umbral de reducción la salva?
   Pista: busca «dynamic array shrinking threshold amortized table expansion contraction».
5. Overmars y van Leeuwen (1981) propusieron la **reconstrucción global** para convertir cotas amortizadas en cotas de peor caso. ¿Cómo funciona y qué estructuras dejan de ser amortizadas con ella?
   Pista: busca «Overmars global rebuilding worst-case dynamic data structures».

## Para saber más

### Para saber más

- [Stanford CS166 (Computer Science 166), «Data Structures»](https://web.stanford.edu/class/cs166/lectures/) · notas de clase sobre análisis amortizado, uniones y estructuras avanzadas, en inglés
- [Amortized analysis (Wikipedia)](https://en.wikipedia.org/wiki/Amortized_analysis) · los tres métodos con más ejemplos, en inglés
- [Disjoint-set data structure (Wikipedia)](https://en.wikipedia.org/wiki/Disjoint-set_data_structure) · historia, código y el análisis con la inversa de Ackermann, en inglés
- [Python: la implementación de las listas (listobject.c)](https://github.com/python/cpython/blob/main/Objects/listobject.c) · el código fuente real, con el comentario sobre el patrón de crecimiento, en inglés
- [MIT OpenCourseWare 6.046J, «Design and Analysis of Algorithms»](https://ocw.mit.edu/courses/6-046j-design-and-analysis-of-algorithms-spring-2015/) · las clases de análisis amortizado y de unión-búsqueda, del programa de cursos abiertos (OpenCourseWare) del MIT, gratuitas y en inglés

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
