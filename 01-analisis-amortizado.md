---
titulo: "Análisis amortizado"
curso: "Algoritmos avanzados"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/algoritmos-avanzados/01-analisis-amortizado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
