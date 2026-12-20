---
titulo: "Espacios probabilizados finitos e infinitos"
curso: "Probabilidad"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Espacios probabilizados finitos e infinitos

*De las 200 pólizas de la cartera, 30 tuvieron siniestro el año pasado. Un auditor saca diez al azar: ¿qué tan probable es que encuentre al menos dos con siniestro? Si las saca sin devolverlas, la respuesta es 0,4590; si las devuelve, 0,4557. Las dos cuentas salen de contar casos igualmente probables. Este capítulo arma los espacios de probabilidad que se usan todos los días: los **finitos equiprobables**, donde calcular es contar; los **numerables**, como el de esperar el primer éxito, donde la probabilidad se reparte en infinitos puntos, y los **no numerables**, donde calcular es medir longitudes y áreas, como en la aguja de Buffon. Al final, la paradoja de Bertrand muestra que «al azar» no basta: el modelo hay que elegirlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html), un espacio de probabilidad $(\Omega,\mathcal F,P)$ quedó definido por tres axiomas, y de ellos salieron todas las reglas de cálculo. Pero los axiomas no dicen **cuánto** vale $P$ en cada suceso: dicen solo qué propiedades debe tener. Este capítulo construye las probabilidades concretas. Hay tres tipos de espacio, según el tamaño de $\Omega$, y en cada uno la probabilidad se define de una manera distinta: con pesos en los puntos cuando $\Omega$ es finito o numerable, y con longitudes, áreas o volúmenes cuando no lo es.

## Espacios finitos y espacios con puntos equiprobables

> **Imagínalo así.** Una tómbola de rifa tiene bolas numeradas del mismo tamaño y del mismo peso. Nadie discute que cada bola tiene la misma oportunidad de salir: la simetría física de la tómbola es el argumento. Si además le pegas a una bola un poco de plomo, la simetría se rompe y cada bola tiene su propio peso. Los espacios finitos son eso: una tómbola con un peso en cada bola; los equiprobables, una tómbola sin plomo.

**Definición 3.1** (espacio de probabilidad discreto). Un espacio de probabilidad $(\Omega,\mathcal F,P)$ es **discreto** (*discrete*) si $\Omega$ es finito o numerable y $\mathcal F=\mathcal P(\Omega)$, la familia de todos los subconjuntos. Si $\Omega$ es finito, se dice **espacio finito** (*finite probability space*). Los números $p_\omega=P(\{\omega\})$ son los **pesos** (*weights*) de los puntos.

**Proposición 3.2** (una probabilidad discreta es una lista de pesos). Sea $\Omega$ finito o numerable. Si $P$ es una probabilidad sobre $\mathcal P(\Omega)$, sus pesos cumplen $p_\omega\ge0$, $\sum_{\omega\in\Omega}p_\omega=1$ y

$$
P(A)=\sum_{\omega\in A}p_\omega\qquad\text{para todo }A\subseteq\Omega.\tag{3.1}
$$

Al revés, cualquier familia de números $p_\omega\ge0$ con suma $1$ define, por [(3.1)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-pesos), una probabilidad sobre $\mathcal P(\Omega)$.

La idea: un suceso de un espacio numerable es la unión disjunta y numerable de sus puntos, así que la aditividad numerable lo descompone en pesos; y al revés, una suma de términos no negativos se puede reagrupar como se quiera.

**Demostración · [Proposición 3.2](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-pesos).** Sea $P$ una probabilidad. Cada $p_\omega=P(\{\omega\})$ es no negativo por el primer axioma. Un suceso $A$ es finito o numerable, y es la unión disjunta de los conjuntos $\{\omega\}$ con $\omega\in A$; la aditividad numerable da [(3.1)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-pesos). Con $A=\Omega$, la suma de todos los pesos es $P(\Omega)=1$.

Al revés, sean $p_\omega\ge0$ con suma $1$ y defina $P$ por [(3.1)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-pesos). Entonces $P(A)\ge0$ y $P(\Omega)=1$. Si $A_1,A_2,\dots$ son disjuntos y $A=\bigcup_iA_i$, cada punto de $A$ está en exactamente un $A_i$, y como los términos son no negativos la serie se puede reordenar y agrupar por bloques sin cambiar su suma ([Sucesiones y series, cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)):

$$
P(A)=\sum_{\omega\in A}p_\omega=\sum_{i}\sum_{\omega\in A_i}p_\omega=\sum_iP(A_i).
$$

Los tres axiomas se cumplen. $\blacksquare$

∎

Cuando todos los pesos son iguales, la fórmula [(3.1)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-pesos) se vuelve un conteo.

**Definición 3.3** (espacio equiprobable). Un espacio finito con $|\Omega|=m$ es **equiprobable** (*equally likely*, o de puntos equiprobables) si $p_\omega=1/m$ para todo $\omega$. En él,

$$
P(A)=\frac{|A|}{|\Omega|}=\frac{\text{casos favorables}}{\text{casos posibles}}.\tag{3.2}
$$

La fórmula [(3.2)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-laplace) es la **regla de Laplace** (*Laplace's rule*), y era la definición de probabilidad antes de Kolmogorov, como se vio en el [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html). Aquí ya no es una definición sino un caso particular de la proposición anterior, con una hipótesis que hay que justificar: que los puntos sean simétricos.

**Ejemplo 3.4** (dos dados). Se lanzan dos dados distinguibles, uno rojo y uno azul. El espacio $\Omega=\{1,\dots,6\}^2$ tiene $36$ pares $(i,j)$, y la simetría de cada dado y la falta de influencia de uno sobre otro justifican la equiprobabilidad. La suma vale $7$ en los seis pares $(1,6),(2,5),\dots,(6,1)$, así que $P(\text{suma}=7)=6/36=1/6$. La suma vale $2$ solo en $(1,1)$: $P(\text{suma}=2)=1/36$. El máximo de los dos vale $4$ en los $16-9=7$ pares de $\{1,\dots,4\}^2$ que no están en $\{1,2,3\}^2$: probabilidad $7/36$.

*Diagrama: **Dos dados como cuadrícula de 36 puntos.** El dado rojo en el eje horizontal y el azul en el vertical; cada punto es un resultado $(i,j)$. Las diagonales que bajan de izquierda a derecha agrupan los pares con la misma suma: la de suma $7$, resaltada, tiene seis puntos, la más larga. A la derecha, la cuenta: $6$ casos favorables entre $36$ posibles, $P=1/6$. Contar puntos de la cuadrícula es calcular probabilidades.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-1))

El error clásico es tomar como equiprobables resultados que no lo son.

**Ejemplo 3.5** (el error de D'Alembert). Se lanzan dos monedas. Si se describe el resultado por el **número de caras**, $\Omega'=\{0,1,2\}$, y se le pone peso $1/3$ a cada punto, sale $P(\text{al menos una cara})=2/3$. Es el razonamiento que se le atribuye a D'Alembert en su artículo «Croix ou pile» de la *Encyclopédie* (1754). Pero con monedas distinguibles el espacio simétrico es $\Omega=\{CC,CS,SC,SS\}$, con cuatro puntos equiprobables, y «una cara» ocupa dos de ellos. Los pesos correctos de $\Omega'$ son $1/4$, $1/2$ y $1/4$, y $P(\text{al menos una cara})=3/4$. Los dos espacios describen el mismo experimento; solo en el segundo la simetría justifica pesos iguales.

*Diagrama: **Dos espacios para dos monedas.** A la izquierda, $\Omega=\{CC,CS,SC,SS\}$ con cuatro casillas del mismo tamaño. A la derecha, $\Omega'=\{0,1,2\}$, el número de caras, con barras de alto $1/4$, $1/2$ y $1/4$: las flechas muestran que $CS$ y $SC$ van a parar al mismo punto $1$. Abajo, en gris, las barras iguales de $1/3$ del error de D'Alembert, tachadas.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-2))

## Contar para calcular: permutaciones, combinaciones, pares, extracciones con y sin reemplazo

En un espacio equiprobable todo se reduce a contar $|A|$ y $|\Omega|$. Las técnicas de conteo están en [Matemáticas discretas, cap. 2](https://aaramirez.github.io/matematicas-discretas/02-conteo.html); aquí se usan, y lo que importa es elegir el espacio en el que los puntos son de verdad equiprobables.

La herramienta de base es la **regla del producto** (*rule of product*): si un resultado se arma en dos etapas, con $a$ opciones en la primera y $b$ en la segunda sin importar qué se eligió antes, hay $ab$ **pares** posibles. Repetida $k$ veces da los cuatro modelos de extracción de $k$ objetos de una urna con $n$.

**Proposición 3.6** (los cuatro modelos de extracción). El número de maneras de extraer $k$ objetos de un conjunto de $n$ es:

(a) con orden y con reemplazo (listas de largo $k$): $n^k$;

(b) con orden y sin reemplazo (**variaciones** o **permutaciones parciales**, *k-permutations*), si $k\le n$: $(n)_k=n(n-1)\cdots(n-k+1)=\dfrac{n!}{(n-k)!}$, y con $k=n$, las $n!$ **permutaciones** (*permutations*);

(c) sin orden y sin reemplazo (**combinaciones**, *combinations*): $\dbinom nk=\dfrac{n!}{k!\,(n-k)!}$;

(d) sin orden y con reemplazo (**combinaciones con repetición**, *multisets*): $\dbinom{n+k-1}{k}$.

**Demostración · [Proposición 3.6](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-extracciones).** (a) y (b) son la regla del producto: $n$ opciones en cada etapa, o $n,n-1,\dots,n-k+1$ si los objetos no vuelven. (c) Cada subconjunto de $k$ objetos se puede ordenar de $k!$ maneras, y cada lista sin repeticiones sale de exactamente un subconjunto; luego $(n)_k=k!\binom nk$. (d) Un multiconjunto de tamaño $k$ queda determinado por cuántas veces se elige cada objeto, y eso se codifica como una fila de $k$ estrellas y $n-1$ barras que separan los objetos: elegir las posiciones de las $k$ estrellas entre $n+k-1$ lugares da $\binom{n+k-1}k$. $\blacksquare$

∎

*Diagrama: **Los cuatro modelos de extracción en una tabla de dos por dos.** Las filas dicen si importa el orden y las columnas si hay reemplazo. Cada casilla lleva la fórmula y el valor para $n=5$ objetos y $k=3$ extracciones: $5^3=125$, $(5)_3=60$, $\binom53=10$ y $\binom73=35$. La casilla de las combinaciones con repetición lleva un aviso: sus resultados no son equiprobables cuando se extrae al azar.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-3))

Ese aviso es la lección del ejemplo de D'Alembert en otra forma. Si se sacan dos bolas con reemplazo de una urna con las bolas $1$ y $2$, las listas $(1,1),(1,2),(2,1),(2,2)$ son equiprobables, y los multiconjuntos $\{1,1\},\{1,2\},\{2,2\}$ no: tienen probabilidades $1/4$, $1/2$ y $1/4$. Las combinaciones con repetición sirven para **contar** los resultados, pero para calcular probabilidades hay que pasar por las listas.

> **Laboratorio interactivo: Calculadora de conteo: describe una extracción (con o sin orden, con o sin reemplazo) y mira la fórmula, los pasos y la lista de casos cuando son pocos**
>
> Elige $n$ y $k$ y marca si importa el orden y si hay reemplazo. La calculadora escribe la fórmula, el número de casos y, cuando son pocos, la lista completa. En el modelo sin orden y con reemplazo, cada multiconjunto aparece con su probabilidad real cuando se extrae al azar, que no es la misma para todos. La lectura compara el número de listas con el de resultados sin orden.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-3

Sin reemplazo, da lo mismo contar con orden o sin orden, siempre que se cuente igual arriba y abajo.

**Proposición 3.7** (el orden no cambia la probabilidad). Sea $A$ un suceso de una extracción de $k$ objetos sin reemplazo que solo depende de **qué** objetos salieron. Su probabilidad es la misma en el espacio de las $(n)_k$ listas equiprobables que en el de los $\binom nk$ subconjuntos equiprobables.

**Demostración · [Proposición 3.7](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-orden).** Cada subconjunto corresponde a exactamente $k!$ listas, y si el subconjunto está en $A$ también lo están sus $k!$ listas. Así, $|A_{\text{listas}}|=k!\,|A_{\text{subconj}}|$ y $(n)_k=k!\binom nk$, y los cocientes de [(3.2)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-laplace) coinciden. $\blacksquare$

∎

*Diagrama: **Elegir el espacio de una extracción.** Un diagrama de flujo con dos preguntas: «¿los objetos vuelven a la urna?» y «¿importa el orden?». Las cuatro salidas llevan a $n^k$, $(n)_k$, $\binom nk$ y $\binom{n+k-1}k$. Una tercera pregunta, «¿son equiprobables los resultados?», devuelve la rama de los multiconjuntos a las listas con reemplazo. Al pie, la regla: cuenta en el espacio donde la simetría justifica pesos iguales.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-4))

## Las probabilidades multinomial e hipergeométrica

**Observación 3.8** (La cartera). La cartera del curso tiene $N=200$ pólizas de auto. El año pasado, $K=30$ de ellas tuvieron al menos un siniestro, el $15\,\%$. Un auditor revisa una muestra de $n=10$ pólizas elegidas al azar. Sea $X$ el número de pólizas con siniestro en la muestra. ¿Cuánto vale $P(X\ge2)$?

**Teorema 3.9** (probabilidad hipergeométrica). De una población de $N$ objetos, $K$ de ellos marcados, se extraen $n$ sin reemplazo y al azar (los $\binom Nn$ subconjuntos de tamaño $n$ son equiprobables). La probabilidad de obtener exactamente $j$ marcados es

$$
P(X=j)=\frac{\dbinom Kj\dbinom{N-K}{n-j}}{\dbinom Nn},\qquad \max(0,\,n-N+K)\le j\le\min(n,K).\tag{3.3}
$$

Estas probabilidades suman $1$.

**Demostración · [Teorema 3.9](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-hiper).** Por la regla del producto, un subconjunto con exactamente $j$ marcados se arma eligiendo $j$ de los $K$ marcados y $n-j$ de los $N-K$ sin marcar: hay $\binom Kj\binom{N-K}{n-j}$. La regla de Laplace da [(3.3)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-hiper). Los sucesos $\{X=j\}$ son disjuntos y cubren $\Omega$, porque cada muestra tiene algún número de marcados; por la aditividad, sus probabilidades suman $P(\Omega)=1$. Leído al revés, esto demuestra la **identidad de Vandermonde** (*Vandermonde's identity*) $\sum_j\binom Kj\binom{N-K}{n-j}=\binom Nn$. $\blacksquare$

∎

Con la cartera, $\binom{200}{10}=22\,451\,004\,309\,013\,280$ muestras equiprobables. Las que tienen exactamente dos pólizas con siniestro son $\binom{30}2\binom{170}8$, y restando del total los casos de cero y de una:

$$
P(X=0)=0{,}1889,\qquad P(X=1)=0{,}3521,\qquad P(X\ge2)=0{,}4590.
$$

El modelo es la **distribución hipergeométrica** $\text{Hiper}(N,K,n)$; aquí es un espacio de probabilidad construido contando, y el [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) la retoma como variable aleatoria. Con reemplazo, el auditor podría ver dos veces la misma póliza, y la cuenta cambia.

**Teorema 3.10** (extracciones con reemplazo). Si los $n$ objetos se extraen **con** reemplazo y las $N^n$ listas son equiprobables, la probabilidad de obtener exactamente $j$ marcados es

$$
P(X=j)=\binom nj p^j(1-p)^{n-j},\qquad p=\frac{K}{N},\quad j=0,1,\dots,n.\tag{3.4}
$$

**Demostración · [Teorema 3.10](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-binom).** Una lista con exactamente $j$ marcados se arma eligiendo las $j$ posiciones de los marcados, de $\binom nj$ maneras, después un objeto marcado para cada una de esas posiciones, de $K^j$ maneras, y uno sin marcar para cada una de las otras, de $(N-K)^{n-j}$ maneras. Al dividir entre $N^n$ queda $\binom nj(K/N)^j\bigl((N-K)/N\bigr)^{n-j}$. $\blacksquare$

∎

Con $p=0{,}15$, $P(X\ge2)=1-0{,}1969-0{,}3474=0{,}4557$: un poco menos que sin reemplazo. Las dos distribuciones casi coinciden porque la muestra es chica frente a la población: sacar una póliza con siniestro apenas cambia la proporción de las que quedan.

*Diagrama: **Sin reemplazo y con reemplazo en la cartera.** Barras pareadas para $j=0,1,\dots,5$ pólizas con siniestro en la muestra de diez: la hipergeométrica $(200,30,10)$ y la binomial $(10;\,0{,}15)$. Las alturas casi coinciden ($0{,}1889$ frente a $0{,}1969$ en $j=0$; $0{,}3521$ frente a $0{,}3474$ en $j=1$; $0{,}2836$ frente a $0{,}2759$ en $j=2$). A la derecha, las dos colas $P(X\ge2)$: $0{,}4590$ y $0{,}4557$. La hipergeométrica está un poco más concentrada en el centro.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-5))

**Teorema 3.11** (de la hipergeométrica a la binomial). Si $N\to\infty$ y $K=K_N$ con $K_N/N\to p\in(0,1)$, entonces, para $n$ y $j$ fijos,

$$
\frac{\dbinom{K_N}j\dbinom{N-K_N}{n-j}}{\dbinom Nn}\longrightarrow\binom nj p^j(1-p)^{n-j}.
$$

La idea: con la población enorme, cada extracción deja la proporción de marcados casi igual, y extraer sin reemplazo se parece a extraer con reemplazo.

**Demostración · [Teorema 3.11](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-hiper-binom).** Escribe cada combinatorio como cociente de factoriales descendentes: $\binom Kj=(K)_j/j!$, y lo mismo con los otros dos. Entonces

$$
\frac{\binom Kj\binom{N-K}{n-j}}{\binom Nn}=\frac{n!}{j!\,(n-j)!}\cdot\frac{(K)_j\,(N-K)_{n-j}}{(N)_n}
=\binom nj\prod_{i=0}^{j-1}\frac{K-i}{N-i}\cdot\prod_{i=0}^{n-j-1}\frac{N-K-i}{N-j-i},
$$

donde el denominador $(N)_n=N(N-1)\cdots(N-n+1)$ se repartió entre los dos productos. Para $i$ fijo, $\frac{K_N-i}{N-i}=\frac{K_N/N-i/N}{1-i/N}\to p$ y $\frac{N-K_N-i}{N-j-i}\to1-p$. Hay $j$ factores del primer tipo y $n-j$ del segundo, un número fijo, así que el producto converge a $p^j(1-p)^{n-j}$. $\blacksquare$

∎

### Práctica (en la terminal): Al menos dos pólizas con siniestro en una muestra de diez

Vas a calcular $P(X\ge2)$ con `scipy.stats.hypergeom` y a compararla con mil muestras simuladas sin reemplazo, y lo mismo con reemplazo. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `hipergeometrica_cartera.py` dentro de `probabilidad`.

```
"""Al menos dos pólizas con siniestro en una muestra de diez: fórmula y simulación.

La cartera tiene 200 pólizas y 30 tuvieron siniestro el año pasado.
Uso: python hipergeometrica_cartera.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

N, K, n = 200, 30, 10                      # población, con siniestro, muestra
sin_reemplazo = stats.hypergeom(N, K, n)   # SciPy: hypergeom(M=N, n=K, N=n)
con_reemplazo = stats.binom(n, K / N)

print("P(X >= 2) sin reemplazo, fórmula:", round(sin_reemplazo.sf(1), 4))
print("P(X >= 2) con reemplazo, fórmula:", round(con_reemplazo.sf(1), 4))

rng = np.random.default_rng(2026)
cartera = np.array([1] * K + [0] * (N - K))   # 1 = tuvo siniestro
repeticiones = 1000
sin = np.array([rng.choice(cartera, n, replace=False).sum() for _ in range(repeticiones)])
con = np.array([rng.choice(cartera, n, replace=True).sum() for _ in range(repeticiones)])
print("P(X >= 2) sin reemplazo, simulada:", (sin >= 2).mean())
print("P(X >= 2) con reemplazo, simulada:", (con >= 2).mean())

k = np.arange(0, 7)
frec = np.array([(sin == j).mean() for j in k])
fig, eje = plt.subplots(figsize=(8, 4.5))
eje.bar(k - 0.2, frec, width=0.4, label="1000 muestras simuladas (sin reemplazo)")
eje.bar(k + 0.2, sin_reemplazo.pmf(k), width=0.4, label="hipergeométrica (200, 30, 10)")
eje.plot(k, con_reemplazo.pmf(k), "o--", color="black", label="binomial (10; 0,15)")
eje.set_xlabel("pólizas con siniestro en la muestra")
eje.set_ylabel("probabilidad")
eje.legend()
plt.tight_layout()
plt.savefig("hipergeometrica_cartera.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python hipergeometrica_cartera.py
```

3. Compara las cuatro líneas de la terminal y mira la figura `hipergeometrica_cartera.png`.

**Qué observar:** la fórmula sin reemplazo da $0{,}459$ y la simulación con semilla 2026, $0{,}477$; con reemplazo, $0{,}4557$ y $0{,}426$. Con mil repeticiones, la simulación se aparta de la fórmula en un par de centésimas, más que la diferencia entre los dos modelos ($0{,}003$): para distinguir el muestreo con y sin reemplazo en una muestra de diez de 200 harían falta muchísimas más repeticiones. El [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) dice cuántas.

La hipergeométrica cuenta dos clases de objetos sin reemplazo. Cuando cada repetición tiene más de dos resultados posibles y las repeticiones no se influyen, aparece la multinomial.

**Teorema 3.12** (probabilidad multinomial). Un experimento con $r$ resultados posibles, de probabilidades $p_1,\dots,p_r$ (con $p_i\ge0$ y $\sum p_i=1$), se repite $n$ veces. El espacio es $\Omega=\{1,\dots,r\}^n$, con peso $p_{\omega_1}p_{\omega_2}\cdots p_{\omega_n}$ en cada lista $\omega$. Si $N_i$ es el número de repeticiones con resultado $i$, para $n_1+\dots+n_r=n$,

$$
P(N_1=n_1,\dots,N_r=n_r)=\frac{n!}{n_1!\,n_2!\cdots n_r!}\,p_1^{n_1}p_2^{n_2}\cdots p_r^{n_r}.\tag{3.5}
$$

**Demostración · [Teorema 3.12](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-multinomial).** Los pesos son no negativos y suman $\sum_\omega\prod_ip_{\omega_i}=(p_1+\dots+p_r)^n=1$, al desarrollar el producto de $n$ factores iguales; por la [Proposición 3.2](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-pesos), definen una probabilidad. Todas las listas con $n_i$ resultados $i$ para cada $i$ tienen el mismo peso, $\prod_ip_i^{n_i}$, porque el producto no depende del orden. Cuántas son: hay que elegir las $n_1$ posiciones del resultado $1$, de $\binom n{n_1}$ maneras, después las $n_2$ del resultado $2$ entre las $n-n_1$ que quedan, y así sucesivamente; el producto de los combinatorios se simplifica en el **coeficiente multinomial** (*multinomial coefficient*) $\frac{n!}{n_1!\cdots n_r!}$. La aditividad suma los pesos iguales. $\blacksquare$

∎

Ese peso en producto es lo que quiere decir que las repeticiones «no se influyen»; en el [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html) se llama independencia. Con $r=2$, la [(3.5)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-multinomial) es la binomial [(3.4)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-binom).

**Ejemplo 3.13** (seis caras en seis lanzamientos). Al lanzar un dado seis veces, la probabilidad de ver cada cara exactamente una vez es $\frac{6!}{1!\cdots1!}(1/6)^6=720/46\,656=0{,}0154$. Con tres resultados de probabilidades $0{,}5$, $0{,}3$ y $0{,}2$ y $n=10$, el reparto más probable es $(5,3,2)$, el proporcional, y aun así tiene probabilidad $\frac{10!}{5!\,3!\,2!}0{,}5^5\,0{,}3^3\,0{,}2^2=2520\cdot0{,}00003375=0{,}0850$.

*Diagrama: **De dónde sale la fórmula multinomial.** Tres pasos de izquierda a derecha. Primero, una lista de diez resultados con cinco $1$, tres $2$ y dos $3$, cada casilla con su color. Segundo, su peso: $0{,}5^5\cdot0{,}3^3\cdot0{,}2^2$, el mismo para todas las listas con esos conteos, en cualquier orden. Tercero, cuántas listas hay: elegir las posiciones de los $1$, después las de los $2$, y los $3$ quedan en el resto, $\binom{10}5\binom53=2520=\frac{10!}{5!\,3!\,2!}$. El resultado, $0{,}0850$, es el número de listas por el peso común.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-6))

> **Laboratorio interactivo: La multinomial en un triángulo: reparte n lanzamientos entre tres caras y mira la probabilidad de cada reparto como un mapa de calor sobre el triángulo**
>
> Cada punto del triángulo es un reparto $(n_1,n_2,n_3)$ con $n_1+n_2+n_3=n$, y su color es la probabilidad multinomial. Mueve $n$ y las probabilidades $p_1$ y $p_2$ ($p_3$ es lo que falta para $1$); toca un punto para ver su probabilidad y su coeficiente. La lectura marca el reparto más probable, la suma de todas las probabilidades, que siempre da $1$, y cuánto se concentra la masa cerca de $(np_1,np_2,np_3)$ cuando $n$ crece. «Simular» lanza 2000 experimentos con semilla y compara la frecuencia del reparto elegido con su probabilidad.
>
> Toca un punto del triángulo para elegir un reparto. Vértice de abajo a la izquierda: todo en la cara 1; abajo a la derecha: todo en la 2; arriba: todo en la 3.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-4

Cuando la población tiene $r$ clases y se extrae sin reemplazo, el mismo argumento de la [Teorema 3.9](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-hiper) da la **hipergeométrica multivariante** (*multivariate hypergeometric*): $\prod_i\binom{K_i}{n_i}\big/\binom Nn$.

## Espacios numerables: esperar el primer éxito

> **Imagínalo así.** Un vendedor de rifas toca puertas hasta vender la primera. Puede venderla en la primera puerta, en la segunda o en la número cien. No hay un número máximo de puertas, pero cada vez es menos probable seguir sin vender. La probabilidad se reparte entre infinitos resultados, cada uno con menos peso que el anterior, y la suma total sigue siendo uno.

La [Proposición 3.2](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-pesos) vale también si $\Omega$ es numerable: basta una sucesión de pesos con suma $1$. Lo que ya no existe es la equiprobabilidad.

**Proposición 3.14** (no hay probabilidad uniforme en los naturales). Si $\Omega$ es infinito numerable, ninguna probabilidad sobre $\mathcal P(\Omega)$ da el mismo peso a todos los puntos.

**Demostración · [Proposición 3.14](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-no-uniforme).** Si $p_\omega=c$ para todo $\omega$, la [Proposición 3.2](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-pesos) da $1=\sum_{\omega\in\Omega}c$. Si $c=0$, la suma vale $0$; si $c>0$, la serie de infinitos términos iguales a $c$ diverge. Ninguno de los dos casos da $1$. $\blacksquare$

∎

Por eso «elige un número natural al azar» no tiene sentido sin decir con qué pesos. El ejemplo más importante de un espacio numerable es el de la espera.

**Ejemplo 3.15** (esperar el primer éxito). Se repite un ensayo que sale bien con probabilidad $p\in(0,1)$, y las repeticiones no se influyen, como en la [Teorema 3.12](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-multinomial) con $r=2$. Sea $T$ el número del ensayo en que sale el primer éxito. El suceso $\{T=k\}$ dice que los $k-1$ primeros ensayos fallan y el $k$-ésimo sale bien; en el modelo de $n\ge k$ repeticiones su probabilidad es $(1-p)^{k-1}p$, sea cual sea $n$. Así que el espacio natural es $\Omega=\{1,2,3,\dots\}$, con pesos

$$
p_k=(1-p)^{k-1}p,\qquad \sum_{k=1}^\infty(1-p)^{k-1}p=\frac{p}{1-(1-p)}=1.\tag{3.6}
$$

La suma es una serie geométrica. ¿Y el resultado «el éxito no llega nunca»? Está contenido en cada suceso «no hay éxito en los primeros $n$ ensayos», de probabilidad $(1-p)^n$. Esos sucesos decrecen, y por la continuidad de la probabilidad ([cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html)) su intersección tiene probabilidad $\lim(1-p)^n=0$. Se puede dejar fuera de $\Omega$ sin perder nada.

Este modelo es la distribución geométrica $\text{Geo}(p)$, que cuenta ensayos desde uno; el [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) la estudia como variable aleatoria, con sus momentos y su falta de memoria.

**Ejemplo 3.16** (La cartera: buscar una póliza con siniestro). El auditor saca pólizas de la cartera **con** reemplazo hasta dar con una que tuvo siniestro: $p=0{,}15$. La probabilidad de encontrarla en la primera es $0{,}15$; en la segunda, $0{,}85\cdot0{,}15=0{,}1275$. La de necesitar a lo sumo cinco es $1-0{,}85^5=0{,}5563$, y la de necesitar más de diez, $0{,}85^{10}=0{,}1969$. Otra espera: si una póliza tiene siniestro en un mes con probabilidad $0{,}02$, independientemente de un mes a otro, la probabilidad de que pase un año entero sin siniestro es $0{,}98^{12}=0{,}7847$.

*Diagrama: **La masa de la espera repartida en infinitos puntos.** Arriba, barras de alto $(0{,}85)^{k-1}\cdot0{,}15$ para $k=1,\dots,20$, que bajan geométricamente sin llegar a cero; una flecha a la derecha dice «sigue para siempre». Abajo, la suma parcial $1-0{,}85^k$ como una escalera que sube hacia la recta punteada en $1$ sin tocarla: $0{,}15$; $0{,}2775$; $0{,}3859$; … ; $0{,}5563$ en $k=5$; $0{,}8031$ en $k=10$; $0{,}9612$ en $k=20$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-7))

> **Laboratorio interactivo: Esperar el primer éxito: mueve p y mira la masa repartida sobre infinitos puntos y la suma parcial acercarse a 1**
>
> Mueve $p$ y el número de puntos $k$ que se suman. La gráfica muestra las barras $(1-p)^{j-1}p$ y, encima, la suma parcial $1-(1-p)^k$ que se acerca a $1$. «Simular» repite la espera 10 000 veces con semilla y pone las frecuencias al lado de las barras. La lectura da la masa que falta, $(1-p)^k$, y cuántos puntos hacen falta para que quede menos de un $1\,\%$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-5

## Espacios no numerables: probabilidad geométrica y la aguja de Buffon

Elegir un punto al azar de $[0,1]$ no se puede describir con pesos. Si todos los puntos tuvieran el mismo peso positivo, cualquier conjunto infinito numerable de ellos ya tendría probabilidad infinita; así que cada punto tiene probabilidad $0$, y la suma de los pesos no reconstruye nada. La probabilidad ahora se reparte como se reparte la longitud: un intervalo de largo $\ell$ tiene probabilidad $\ell$, sin que ningún punto en particular pese algo.

**Definición 3.17** (probabilidad geométrica). Sea $\Omega\subseteq\mathbb R^d$ un boreliano con medida de Lebesgue $0<\lambda(\Omega)<\infty$ (longitud si $d=1$, área si $d=2$, volumen si $d=3$). La **probabilidad geométrica** (*geometric probability*) o uniforme en $\Omega$ es

$$
P(A)=\frac{\lambda(A)}{\lambda(\Omega)},\qquad A\in\mathcal B(\mathbb R^d),\ A\subseteq\Omega.\tag{3.7}
$$

Es una probabilidad porque $\lambda$ es una medida: no negativa, numerablemente aditiva, y se divide por $\lambda(\Omega)$ para que el total sea $1$. La construcción de $\lambda$ y la razón por la que la σ-álgebra son los borelianos y no todos los subconjuntos están en [Teoría de la medida, cap. 4](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html). En la práctica, las áreas se calculan con integrales dobles, como en [Cálculo en varias variables, cap. 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html).

**Observación 3.18** (probabilidad cero no es imposible). En la probabilidad geométrica, cada punto $\{x\}$ y cada conjunto numerable, como $\mathbb Q\cap[0,1]$, tienen probabilidad $0$, y sin embargo el punto elegido es alguno. Un suceso de probabilidad $0$ puede ocurrir; uno vacío, no. Lo mismo pasó con «el éxito no llega nunca» en el ejemplo de la espera.

**Ejemplo 3.19** (el encuentro). Dos personas quedan en verse entre las 12:00 y la 13:00. Cada una llega en un instante al azar, sin ponerse de acuerdo, y espera $15$ minutos a la otra antes de irse. Midiendo en horas, el par de llegadas $(x,y)$ es un punto uniforme del cuadrado $[0,1]^2$, y se encuentran si $|x-y|\le1/4$. El complemento son dos triángulos rectángulos de catetos $3/4$, de área total $2\cdot\frac12(3/4)^2=9/16$. Así,

$$
P(\text{se encuentran})=1-\frac9{16}=\frac7{16}=0{,}4375.
$$

Con una espera de $w$ horas, la misma cuenta da $1-(1-w)^2$.

*Diagrama: **El encuentro como un área.** El cuadrado unitario con la llegada de una persona en el eje horizontal y la de la otra en el vertical. La franja alrededor de la diagonal, $|x-y|\le1/4$, está sombreada: son los pares de llegadas en que se encuentran. Las dos esquinas sin sombra son triángulos de catetos $3/4$, de área $9/32$ cada uno. Al costado: área de la franja $=7/16=0{,}4375$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-8))

> **Laboratorio interactivo: El encuentro: dos personas llegan al azar en una hora y esperan un rato; mueve la espera y mira el área del cuadrado donde se encuentran**
>
> Mueve la espera $w$, de $0$ a $60$ minutos. La franja $|x-y|\le w$ se sombrea en el cuadrado, y su área exacta, $1-(1-w)^2$, aparece en la lectura. «Simular» lanza 2000 pares de llegadas con semilla: los puntos verdes son encuentros y los grises no. La lectura compara la proporción de encuentros con el área y da la espera que hace falta para que la probabilidad llegue a $1/2$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-6

La probabilidad geométrica más famosa es la de Buffon, que planteó el problema en 1733 y lo publicó en su *Essai d'arithmétique morale* de 1777.

**Teorema 3.20** (la aguja de Buffon). Un piso está hecho de tablas paralelas de ancho $d$. Se deja caer al azar una aguja de largo $\ell\le d$. La probabilidad de que la aguja cruce una de las rayas entre tablas es

$$
P(\text{cruza})=\frac{2\ell}{\pi d}.\tag{3.8}
$$

Con $\ell=d$, vale $2/\pi=0{,}6366$.

Hay que decir qué quiere decir «al azar». La posición de la aguja queda fija con dos números: la distancia $x$ de su centro a la raya más cercana, entre $0$ y $d/2$, y el ángulo agudo $\theta$ que forma con las rayas, entre $0$ y $\pi/2$. El modelo es que $(x,\theta)$ es uniforme en el rectángulo $[0,d/2]\times[0,\pi/2]$.

**Demostración · [Teorema 3.20](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-buffon).** La mitad de la aguja que apunta hacia la raya más cercana se aleja del centro una distancia vertical $\frac\ell2\operatorname{sen}\theta$. La aguja cruza esa raya si y solo si $x\le\frac\ell2\operatorname{sen}\theta$. No puede cruzar otra: la siguiente está a distancia $d-x\ge d/2\ge\ell/2$ del centro, y solo la toca, en un caso de probabilidad $0$, si $x=d/2$ y $\ell=d$. El suceso «cruza» es la región bajo la curva $x=\frac\ell2\operatorname{sen}\theta$ dentro del rectángulo, que la contiene entera porque $\frac\ell2\operatorname{sen}\theta\le\frac d2$. Su área es

$$
\int_0^{\pi/2}\frac\ell2\operatorname{sen}\theta\,d\theta=\frac\ell2\Bigl[-\cos\theta\Bigr]_0^{\pi/2}=\frac\ell2,
$$

y el área del rectángulo es $\frac d2\cdot\frac\pi2=\frac{\pi d}4$. Por [(3.7)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-geom), $P(\text{cruza})=\frac{\ell/2}{\pi d/4}=\frac{2\ell}{\pi d}$. $\blacksquare$

∎

*Diagrama: **La aguja de Buffon en dos dibujos.** A la izquierda, tres tablas de ancho $d$ y una aguja con su centro a distancia $x$ de la raya más cercana y ángulo $\theta$; la proyección vertical de media aguja, $\frac\ell2\operatorname{sen}\theta$, se compara con $x$. A la derecha, el rectángulo de los pares $(\theta,x)$, de $0$ a $\pi/2$ y de $0$ a $d/2$, con la región bajo la curva $x=\frac\ell2\operatorname{sen}\theta$ sombreada: es el suceso «cruza», de área $\ell/2$ sobre un total de $\pi d/4$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-9))

La fórmula se puede leer al revés: si se lanzan $n$ agujas y $H$ de ellas cruzan, la proporción $H/n$ se acerca a $2\ell/(\pi d)$, y despejando, $\hat\pi=\dfrac{2\ell n}{dH}$ estima $\pi$. Es uno de los primeros ejemplos de un **método de Monte Carlo** (*Monte Carlo method*), mucho antes de que tuviera nombre: calcular un número con un experimento aleatorio. Es lento: con miles de agujas se acierta en el segundo decimal, y el [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) explica por qué el error baja como $1/\sqrt n$.

> **Laboratorio interactivo: La aguja de Buffon: lanza agujas sobre las tablas del piso y mira la estimación de π acercarse**
>
> Elige el largo de la aguja como fracción del ancho de las tablas y lanza agujas de a 10, de a 100 o de a 1000, con semilla 2026 al empezar; «Otra semilla» la cambia. Las agujas que cruzan una raya se dibujan en color y las demás en gris. Abajo, la estimación $\hat\pi=2\ell n/(dH)$ contra el número de agujas, con la recta de $\pi$ como referencia. La lectura da $H$, $n$, la proporción frente a $2\ell/(\pi d)$ y el error de la estimación.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-1

## La paradoja de Bertrand: el modelo hay que elegirlo

En su *Calcul des probabilités* de 1889, Joseph Bertrand propuso un problema de apariencia inocente: en un círculo de radio $r$ se traza una **cuerda al azar**; ¿cuál es la probabilidad de que sea más larga que el lado del triángulo equilátero inscrito, que mide $r\sqrt3$? Tres maneras razonables de elegir la cuerda dan tres respuestas distintas.

**Proposición 3.21** (tres cuerdas al azar, tres respuestas). Una cuerda de un círculo de radio $r$ es más larga que $r\sqrt3$ si y solo si su punto medio está a distancia menor que $r/2$ del centro. Según el modelo:

(a) **extremos al azar**: se fija un extremo y el otro es uniforme en la circunferencia; la probabilidad es $1/3$;

(b) **radio al azar**: se elige un radio y un punto uniforme sobre él, y la cuerda es la perpendicular al radio por ese punto; la probabilidad es $1/2$;

(c) **punto medio al azar**: el punto medio es uniforme en el disco; la probabilidad es $1/4$.

**Demostración · [Proposición 3.21](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-bertrand).** Una cuerda cuyo punto medio está a distancia $\rho$ del centro mide $2\sqrt{r^2-\rho^2}$, por Pitágoras en el triángulo que forman el centro, el punto medio y un extremo. Es mayor que $r\sqrt3$ si y solo si $4(r^2-\rho^2)>3r^2$, es decir, $\rho<r/2$.

(a) Con un extremo fijo en $A$, la cuerda $AB$ subtiende un ángulo central $\alpha\in[0,2\pi)$, uniforme, y su punto medio está a distancia $\rho=r\cos(\alpha/2)$ en valor absoluto. La condición $|\cos(\alpha/2)|<1/2$ equivale a $\alpha\in(2\pi/3,\,4\pi/3)$: un arco de largo $2\pi/3$ entre $2\pi$, probabilidad $1/3$. Son los puntos $B$ del arco opuesto a $A$ entre los otros dos vértices del triángulo inscrito con vértice en $A$.

(b) La distancia $\rho$ es uniforme en $[0,r]$, y $\rho<r/2$ tiene probabilidad $1/2$.

(c) El punto medio cae en el disco de radio $r/2$, de área $\pi r^2/4$, con probabilidad $\frac{\pi r^2/4}{\pi r^2}=1/4$. $\blacksquare$

∎

*Diagrama: **Tres maneras de trazar una cuerda al azar.** Tres círculos iguales con el triángulo equilátero inscrito. En el primero, un extremo fijo y el arco de $120°$ donde debe caer el otro para que la cuerda sea larga: $1/3$. En el segundo, un radio con su mitad interior resaltada, donde debe caer el punto: $1/2$. En el tercero, el disco interior de radio $r/2$ sombreado, donde debe caer el punto medio: $1/4$. Debajo de cada uno, su modelo y su resultado.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-10))

> **Laboratorio interactivo: La paradoja de Bertrand: elige uno de tres métodos para trazar una cuerda al azar y mira cómo cambia la probabilidad**
>
> Elige el método (extremos al azar, radio al azar o punto medio al azar) y lanza cuerdas de a 100 o de a 1000, con semilla. Las cuerdas largas se dibujan en color y las cortas en gris; los puntos medios aparecen en un segundo círculo, y se ve que cada método los reparte distinto. La lectura da la proporción de cuerdas largas, el valor exacto del método y la diferencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-2

No hay contradicción: hay tres experimentos distintos, cada uno con su espacio de probabilidad. La palabra «al azar» no define una probabilidad cuando $\Omega$ es infinito: hace falta decir **qué** es uniforme. En un espacio finito, la simetría suele imponer la respuesta; en uno continuo, una misma figura admite varias parametrizaciones, y la uniforme en una no es la uniforme en otra. El físico Edwin Jaynes propuso en 1973 elegir el modelo que no cambia al mover, girar o agrandar el círculo, y ese criterio deja solo el del radio al azar, con $1/2$. Es una buena razón para preferir un modelo, pero sigue siendo una elección, que se contrasta, como pide el [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con la frecuencia de un experimento real.

> **En la práctica.** **Contar, simular y muestrear.** La hipergeométrica es la base del **muestreo de aceptación** (*acceptance sampling*) en control de calidad: un comprador revisa $n$ piezas de un lote de $N$ y lo acepta si encuentra a lo sumo $c$ defectuosas; las tablas de la norma ISO (Organización Internacional de Normalización, *International Organization for Standardization*) 2859-1 se calculan con ella o con sus aproximaciones binomial y de Poisson. En Python está en `scipy.stats.hypergeom` y `scipy.stats.multinomial`, con `pmf`, `cdf` y `rvs`; en R, en `dhyper` y `dmultinom`. Las simulaciones de este capítulo usan `numpy.random.default_rng(2026)`, un generador PCG64 (generador congruencial permutado, *permuted congruential generator*): con la misma semilla produce la misma sucesión de números, y por eso un resultado simulado se puede reproducir y revisar. Monte Carlo, que empezó con la aguja de Buffon, es hoy la herramienta con que se valúan opciones financieras exóticas, se calcula el transporte de neutrones en un reactor y se estiman integrales en muchas dimensiones; el curso de [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html) lo estudia a fondo. Para explorar sin programar, la calculadora de probabilidad de GeoGebra tiene la hipergeométrica y la binomial con sus gráficas.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Se lanzan dos dados. Calcula la probabilidad de que el máximo sea $4$, de que la suma sea a lo sumo $4$ y de que los dos dados muestren números distintos.

**Pista.** Cuenta puntos en la cuadrícula de $6\times6$. Para el máximo, $\{\max\le4\}$ menos $\{\max\le3\}$.

**Solución.** $P(\max=4)=(16-9)/36=7/36$. La suma es a lo sumo $4$ en $(1,1),(1,2),(2,1),(1,3),(2,2),(3,1)$: $6/36=1/6$. Los dos dados coinciden en $6$ pares, así que son distintos en $30$: $30/36=5/6$.

**Ejercicio 3.2** ★☆☆. En la cartera, el auditor saca diez pólizas. Calcula la probabilidad de que ninguna haya tenido siniestro, sin reemplazo y con reemplazo, y explica por qué la primera es menor.

**Pista.** Sin reemplazo, $\binom{170}{10}/\binom{200}{10}=\prod_{i=0}^{9}\frac{170-i}{200-i}$.

**Solución.** Sin reemplazo, $\prod_{i=0}^9\frac{170-i}{200-i}=0{,}1889$; con reemplazo, $0{,}85^{10}=0{,}1969$. Cada póliza sin siniestro que sale sin volver baja la proporción de las sin siniestro que quedan ($169/199<170/200$), así que cada factor del producto es menor que $0{,}85$, salvo el primero.

**Ejercicio 3.3** ★★☆. Demuestra que la hipergeométrica es simétrica en el tamaño de la muestra y el número de marcados: la probabilidad de $j$ marcados en $\text{Hiper}(N,K,n)$ es la misma que en $\text{Hiper}(N,n,K)$.

**Pista.** Escribe los combinatorios con factoriales y compara.

**Solución.** $\binom Kj\binom{N-K}{n-j}\big/\binom Nn=\dfrac{K!\,(N-K)!\,n!\,(N-n)!}{j!\,(K-j)!\,(n-j)!\,(N-K-n+j)!\,N!}$, una expresión que no cambia al intercambiar $K$ y $n$. Contado de otra manera: marcar $K$ objetos y extraer $n$, o extraer primero $n$ y después marcar $K$, da los mismos pares (muestra, marcados) con $j$ en común.

**Ejercicio 3.4** ★★☆. En la espera del primer éxito con probabilidad $p$, calcula la probabilidad de que el primer éxito llegue en un ensayo par. Evalúala con $p=0{,}15$.

**Pista.** Suma los pesos $p_2,p_4,p_6,\dots$: es una serie geométrica de razón $(1-p)^2$.

**Solución.** $\sum_{m\ge1}(1-p)^{2m-1}p=\dfrac{(1-p)p}{1-(1-p)^2}=\dfrac{1-p}{2-p}$. Con $p=0{,}15$, $0{,}85/1{,}85=0{,}4595$: menos de la mitad, porque el ensayo $1$, impar, es el más probable.

**Ejercicio 3.5** ★★☆. En el encuentro, ¿cuánto tiene que esperar cada persona para que la probabilidad de encontrarse sea $1/2$?

**Pista.** Resuelve $1-(1-w)^2=1/2$.

**Solución.** $(1-w)^2=1/2$ da $w=1-1/\sqrt2=0{,}2929$ horas, unos $17{,}6$ minutos. Pasar de $15$ a $17{,}6$ minutos sube la probabilidad de $0{,}4375$ a $0{,}5$.

**Ejercicio 3.6** ★★☆. En los tres modelos de Bertrand, calcula la probabilidad de que la cuerda sea más larga que el radio $r$.

**Pista.** La cuerda mide más que $r$ si y solo si $\rho<\frac{\sqrt3}2r$.

**Solución.** $2\sqrt{r^2-\rho^2}>r$ equivale a $\rho<\frac{\sqrt3}2r$. (a) El ángulo central debe estar en $(\pi/3,5\pi/3)$: probabilidad $2/3$. (b) $\sqrt3/2=0{,}8660$. (c) El área del disco de radio $\frac{\sqrt3}2r$ entre la total: $3/4$. Otra vez tres respuestas.

**Ejercicio 3.7** ★★★. Demuestra que en el modelo multinomial la probabilidad de que el resultado $1$ salga exactamente $n_1$ veces es $\binom n{n_1}p_1^{n_1}(1-p_1)^{n-n_1}$: agrupar resultados de una multinomial da otra.

**Pista.** Suma la [(3.5)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-multinomial) sobre todos los $(n_2,\dots,n_r)$ con suma $n-n_1$ y usa el teorema multinomial en $(p_2+\dots+p_r)^{n-n_1}$.

**Solución.** $\sum\frac{n!}{n_1!\,n_2!\cdots n_r!}p_1^{n_1}\prod_{i\ge2}p_i^{n_i}=\frac{n!}{n_1!\,(n-n_1)!}p_1^{n_1}\sum\frac{(n-n_1)!}{n_2!\cdots n_r!}\prod_{i\ge2}p_i^{n_i}=\binom n{n_1}p_1^{n_1}(p_2+\dots+p_r)^{n-n_1}$, y $p_2+\dots+p_r=1-p_1$. Sin cuentas: llamar «fracaso» a todo lo que no es $1$ da el modelo con dos resultados.

**Ejercicio 3.8** ★★★. Se eligen tres puntos al azar, independientes y uniformes, sobre una circunferencia. Demuestra que la probabilidad de que el triángulo que forman contenga al centro es $1/4$.

**Pista.** Fija el primer punto. El triángulo contiene al centro si y solo si ninguno de los tres arcos entre puntos consecutivos mide más de media vuelta. Parametriza los otros dos puntos por sus ángulos $(u,v)\in[0,1]^2$, en vueltas.

**Solución.** El triángulo no contiene al centro si y solo si los tres puntos caen en una semicircunferencia. Con el primer punto en el ángulo $0$ y los otros en $u,v\in[0,1)$ (en vueltas), el par $(u,v)$ es uniforme en el cuadrado. Si $u<v$, los arcos miden $u$, $v-u$ y $1-v$, y todos son menores que $1/2$ cuando $v>1/2$, $u<1/2$ y $v-u<1/2$: un triángulo de área $1/8$ dentro del triángulo $u<v$. Por simetría, otro $1/8$ con $v<u$. Total, $1/4$.

**Ejercicio 3.9** ★★★. Demuestra que no existe ninguna probabilidad $P$ sobre $\mathcal P(\mathbb N)$ tal que $P(\{n,n+1,n+2,\dots\})=1$ para todo $n$.

**Pista.** Usa la continuidad de la probabilidad en la sucesión decreciente $A_n=\{n,n+1,\dots\}$.

**Solución.** Los $A_n$ decrecen y su intersección es vacía, porque cada natural $m$ queda fuera de $A_{m+1}$. Por la continuidad, $P(A_n)\to P(\varnothing)=0$, en contra de $P(A_n)=1$ para todo $n$. Es otra forma de ver que la probabilidad no puede «escaparse al infinito» en un espacio numerable: la masa de la espera, por ejemplo, se queda en los primeros puntos.

## Con la IA

### Prompt para la IA: ¿Con o sin orden?

```
Dame seis problemas de probabilidad con dados, cartas, urnas o comités, sin resolverlos. Para cada uno diré qué espacio equiprobable uso (listas con o sin reemplazo, subconjuntos o multiconjuntos), cuántos casos tiene y la probabilidad. Corrígeme si cuento en un espacio cuyos puntos no son equiprobables y muéstrame dónde se rompe la simetría.
```

### Prompt para la IA: Otra paradoja de Bertrand

```
Plantéame un problema de probabilidad geométrica en el que «al azar» admita al menos dos modelos razonables con respuestas distintas (en un segmento, un triángulo o una esfera). No me des las respuestas: yo propondré los modelos y las calcularé, y tú revisa si cada modelo está bien definido como probabilidad uniforme en algún espacio.
```

## La idea clave

En un espacio discreto, la probabilidad es una lista de pesos que suma uno; cuando los pesos son iguales, calcular es contar, y lo difícil es elegir un espacio cuyos puntos sean de verdad simétricos: listas en lugar de multiconjuntos, monedas distinguibles en lugar de número de caras. Así salen la hipergeométrica, la binomial y la multinomial. En un espacio numerable los pesos no pueden ser iguales, y la espera del primer éxito reparte su masa en infinitos puntos con suma uno. En un continuo los puntos no pesan nada y la probabilidad es una longitud o un área: la aguja de Buffon y el encuentro se resuelven midiendo, y la paradoja de Bertrand recuerda que antes de medir hay que decidir qué es uniforme. **En un espacio finito equiprobable, calcular una probabilidad es contar; en uno continuo, es medir.**

## Pruébate

### Pruébate

- **¿Qué hay que dar para definir una probabilidad en un espacio numerable?**
  Respuesta: Un peso no negativo para cada punto, con suma 1; la probabilidad de un suceso es la suma de los pesos de sus puntos.
- **¿Por qué la probabilidad de al menos una cara con dos monedas es 3/4 y no 2/3?**
  Respuesta: Porque el espacio simétrico tiene cuatro resultados equiprobables, $CC$, $CS$, $SC$ y $SS$; en el número de caras, el 1 pesa el doble.
- **¿Cuándo da lo mismo contar con orden o sin orden?**
  Respuesta: Sin reemplazo y para sucesos que solo dependen de qué objetos salieron: cada subconjunto corresponde a k! listas, arriba y abajo.
- **¿Por qué la hipergeométrica (200, 30, 10) y la binomial (10; 0,15) casi coinciden?**
  Respuesta: Porque diez pólizas son pocas frente a 200: cada extracción apenas cambia la proporción de las que quedan.
- **¿Por qué no se puede elegir un natural al azar con todos igual de probables?**
  Respuesta: Porque una serie de términos iguales vale 0 o diverge; nunca suma 1.
- **¿Qué tiene de raro un suceso de probabilidad cero en un espacio continuo?**
  Respuesta: Que puede ocurrir: cada punto de [0, 1] tiene probabilidad 0 y siempre sale alguno.
- **¿Qué enseña la paradoja de Bertrand?**
  Respuesta: Que «al azar» no define una probabilidad en un espacio infinito: hay que decir qué es uniforme, y cada elección es otro modelo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las estadísticas de Maxwell-Boltzmann, de Bose-Einstein y de Fermi-Dirac, y por qué los fotones se comportan como si los multiconjuntos fueran equiprobables?
   Pista: busca «Bose-Einstein statistics indistinguishable particles counting».
2. ¿Por qué no se le puede asignar longitud a todo subconjunto de $[0,1]$ de manera numerablemente aditiva e invariante por traslaciones?
   Pista: busca «conjunto de Vitali» o «Vitali set non-measurable».
3. ¿Qué es el principio de máxima entropía de Jaynes y cómo elige una distribución cuando solo se conocen algunos promedios?
   Pista: busca «principle of maximum entropy Jaynes».
4. ¿Cómo se diseña un plan de muestreo de aceptación con la curva característica de operación (*OC curve*)?
   Pista: busca «acceptance sampling operating characteristic curve hypergeometric».
5. ¿Qué pasa en la aguja de Buffon si la aguja es más larga que el ancho de las tablas?
   Pista: busca «Buffon's needle long needle case».

## Para saber más

### Para saber más

- [Buffon's needle problem](https://en.wikipedia.org/wiki/Buffon%27s_needle_problem) · el problema, sus variantes y la historia de las estimaciones de π, en inglés
- [Bertrand paradox](https://en.wikipedia.org/wiki/Bertrand_paradox_%28probability%29) · los tres métodos y la solución de Jaynes, en inglés
- [scipy.stats.hypergeom](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.hypergeom.html) · la hipergeométrica en SciPy, con la convención de sus parámetros, en inglés
- [Generadores aleatorios de NumPy](https://numpy.org/doc/stable/reference/random/generator.html) · default_rng, PCG64 y la semilla, en inglés
- [Introduction to Probability, de Grinstead y Snell](https://math.dartmouth.edu/~prob/prob/prob.pdf) · libro libre; los capítulos 2 y 3 tratan la probabilidad continua y el conteo, en inglés
