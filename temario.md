---
titulo: "Tabla de contenido"
curso: "Algoritmos avanzados"
url: https://aaramirez.github.io/algoritmos-avanzados/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
