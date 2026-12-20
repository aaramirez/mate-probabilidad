---
titulo: "Distribución de formas cuadráticas"
curso: "Probabilidad"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Distribución de formas cuadráticas

*Una suma de cuadrados de normales es chi-cuadrado, pero casi ninguna suma de cuadrados que aparece en la práctica es así de simple: la suma de los cuadrados de las desviaciones a la media, la suma de cuadrados entre grupos o la de los residuos de una regresión son formas cuadráticas XᵀAX en un vector normal. Este capítulo dice cuándo una de ellas es chi-cuadrado (cuando la matriz es una proyección), cuándo una forma lineal y una cuadrática son independientes, cuándo lo son dos formas cuadráticas (el teorema de Craig) y cuándo una suma de cuadrados se parte en pedazos chi-cuadrado independientes (el teorema de Cochran). Todo se reduce a una imagen: proyectar un vector normal sobre subespacios perpendiculares.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html) dedujo la chi-cuadrado como suma de cuadrados de normales estándar independientes, $Z^\top Z$. Aquí se reemplaza la identidad por una matriz cualquiera, $X^\top AX$, y el vector por uno normal con media y covarianza, $X\sim N_n(\mu,\Sigma)$, como en el [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html). Las herramientas de álgebra lineal son el teorema espectral, el rango y las proyecciones ortogonales; se usan sin demostrarlas y se enlazan a [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html).

## Formas cuadráticas en vectores normales

> **Imagínalo así.** Una linterna en el techo proyecta la sombra de una vara sobre el piso. La vara, su sombra y la línea vertical que las une forman un triángulo rectángulo: el largo de la vara al cuadrado es la sombra al cuadrado más la altura al cuadrado. Si la vara se lanza al azar con una ley normal, la sombra y la altura son dos números al azar que se reparten el largo al cuadrado. Este capítulo trata de esa repartición: cuánto se lleva cada pedazo, cuándo cada uno es chi-cuadrado y cuándo uno no le dice nada al otro.

**Definición 16.1** (forma cuadrática). Sea $A$ una matriz real de $n\times n$ y $X=(X_1,\dots,X_n)^\top$ un vector aleatorio. La variable $X^\top AX=\sum_{i,j}a_{ij}X_iX_j$ es una **forma cuadrática** (*quadratic form*) en $X$. Como $X^\top AX=X^\top\frac{A+A^\top}2X$, en adelante $A$ es **simétrica**. Una forma lineal es $BX$, con $B$ de $p\times n$.

La suma de cuadrados $\sum X_i^2$ es la forma de $A=I$. La suma de los cuadrados de las desviaciones, $\sum(X_i-\bar X)^2$, es la forma de $I-J/n$, donde $J$ es la matriz de unos: $(I-J/n)X$ es el vector de desviaciones $X_i-\bar X$ y la matriz es simétrica e idempotente. Y $X_1X_2$ es la forma de la matriz con $\frac12$ fuera de la diagonal y ceros en ella.

*Diagrama: **Tres formas, tres tipos de curvas de nivel.** Las curvas $x^\top Ax=c$ en el plano para una matriz definida positiva (elipses concéntricas), una semidefinida de rango uno (pares de rectas paralelas, porque la forma solo mira una dirección) y una indefinida (hipérbolas, azules donde la forma es positiva y naranjas donde es negativa). Debajo de cada una, sus valores propios: sus signos deciden la forma de las curvas.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-2))

**Teorema 16.2** (media de una forma cuadrática). Si $E(X)=\mu$ y $\operatorname{Cov}(X)=\Sigma$, entonces $E(X^\top AX)=\operatorname{tr}(A\Sigma)+\mu^\top A\mu$, sin importar la distribución de $X$.

La idea: un número es su propia traza, y la traza deja rotar los factores de un producto.

**Demostración · [Teorema 16.2](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-media).** Como $X^\top AX$ es un número, $X^\top AX=\operatorname{tr}(X^\top AX)=\operatorname{tr}(AXX^\top)$. La traza y la esperanza son lineales y conmutan, así que $E(X^\top AX)=\operatorname{tr}\big(A\,E(XX^\top)\big)$, y $E(XX^\top)=\Sigma+\mu\mu^\top$ ([cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html)). Queda $\operatorname{tr}(A\Sigma)+\operatorname{tr}(A\mu\mu^\top)=\operatorname{tr}(A\Sigma)+\mu^\top A\mu$. $\blacksquare$

∎

La media no pide normalidad; la distribución, sí. Para conocerla se diagonaliza $A$.

**Teorema 16.3** (la forma como suma ponderada de chi-cuadrado). Sea $X\sim N_n(0,I)$ y $A=Q\Lambda Q^\top$, con $Q$ ortogonal y $\Lambda=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$. Entonces

$$
X^\top AX\;\overset{d}{=}\;\lambda_1Y_1^2+\cdots+\lambda_nY_n^2,\tag{16.1}
$$

con $Y_1,\dots,Y_n$ normales estándar independientes. En consecuencia, $\operatorname{Var}(X^\top AX)=2\operatorname{tr}(A^2)$ y

$$
M_{X^\top AX}(t)=\prod_{i=1}^n(1-2t\lambda_i)^{-1/2}=\det(I-2tA)^{-1/2}\tag{16.2}
$$

para $|t|<1/(2\max_i|\lambda_i|)$.

**Demostración · [Teorema 16.3](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-diag).** El teorema espectral da $Q$ y $\Lambda$ ([Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html)). Sea $Y=Q^\top X$. Por las transformaciones lineales del [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html), $Y\sim N_n(0,Q^\top Q)=N_n(0,I)$, y $X^\top AX=X^\top Q\Lambda Q^\top X=Y^\top\Lambda Y=\sum\lambda_iY_i^2$. Los $\lambda_iY_i^2$ son independientes, con varianza $\lambda_i^2\cdot2$, y $\sum\lambda_i^2=\operatorname{tr}(\Lambda^2)=\operatorname{tr}(A^2)$. Por el [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html), $E(e^{t\lambda_iY_i^2})=(1-2t\lambda_i)^{-1/2}$ si $2t\lambda_i<1$; el producto de estos factores es [(16.2)](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#eq:prob16-mgf), porque $\det(I-2tA)=\det(Q(I-2t\Lambda)Q^\top)=\prod(1-2t\lambda_i)$. $\blacksquare$

∎

*Diagrama: **Diagonalizar es rotar.** Cuatro cajas en cadena: $X\sim N_n(0,I)$; $A=Q\Lambda Q^\top$ por el teorema espectral; $Y=Q^\top X$, que sigue siendo normal estándar porque rotar no la cambia; y $X^\top AX=\sum\lambda_iY_i^2$. Debajo, lo que sale gratis: la media $\operatorname{tr}(A)$, la varianza $2\operatorname{tr}(A^2)$, la generatriz $\det(I-2tA)^{-1/2}$ y, con media y covarianza, $E(X^\top AX)=\operatorname{tr}(A\Sigma)+\mu^\top A\mu$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-3))

Con media y covarianza generales se pasa al caso anterior con $W=\Sigma^{-1/2}(X-\mu)\sim N_n(0,I)$: la forma $(X-\mu)^\top A(X-\mu)=W^\top(\Sigma^{1/2}A\Sigma^{1/2})W$ es una suma ponderada de $\chi^2_1$ con los valores propios de $\Sigma^{1/2}A\Sigma^{1/2}$, que son los de $A\Sigma$. Y si $\mu\neq0$, escribiendo $X=\mu+V$, $X^\top AX=V^\top AV+2\mu^\top AV+\mu^\top A\mu$; el término cuadrático y el lineal no están correlacionados, porque los momentos de orden tres de $V$ son cero, así que $\operatorname{Var}(X^\top AX)=2\operatorname{tr}(A\Sigma A\Sigma)+4\mu^\top A\Sigma A\mu$.

**Ejemplo 16.4** (una forma que cambia de signo). Con $X\sim N_2(0,I)$ y $Q=X_1^2+4X_1X_2+X_2^2$, la matriz es $A=\begin{pmatrix}1&2\\2&1\end{pmatrix}$, con valores propios $3$ y $-1$. Entonces $Q\overset d=3Y_1^2-Y_2^2$: $E(Q)=\operatorname{tr}A=2$ y $\operatorname{Var}(Q)=2(9+1)=20$. No es chi-cuadrado ni de ninguna familia con nombre; es una **chi-cuadrado generalizada** (*generalized chi-squared distribution*).

> **Laboratorio interactivo: La media de una forma: elige Σ y A y mira la media tr(AΣ) frente a la media de XᵀAX simulada**
>
> Mueve las desviaciones $\sigma_1$, $\sigma_2$, la correlación $\rho$ y las tres entradas de $A$. Arriba, la nube de 2500 vectores $X\sim N_2(0,\Sigma)$ coloreada por el signo de $X^\top AX$; abajo, el histograma de 20 000 valores con la línea continua en $\operatorname{tr}(A\Sigma)$ y la punteada en la media simulada. La lectura da también la varianza $2\operatorname{tr}(A\Sigma A\Sigma)$ y los valores propios de $A\Sigma$, los pesos de la suma ponderada.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-3

## La forma es chi-cuadrado si y solo si la matriz es idempotente: condiciones necesarias y suficientes

Por [(16.1)](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#eq:prob16-diag), $X^\top AX$ es chi-cuadrado cuando los pesos $\lambda_i$ son ceros y unos. Una matriz simétrica con valores propios $0$ y $1$ es una **proyección ortogonal** (*orthogonal projection*): simétrica e **idempotente** (*idempotent*), $A^2=A$. El recíproco es el contenido del teorema.

**Teorema 16.5** (chi-cuadrado si y solo si idempotente). Sea $X\sim N_n(0,I)$ y $A$ simétrica. Entonces $X^\top AX\sim\chi^2_r$ para algún $r$ si y solo si $A^2=A$. En ese caso $r=\operatorname{rango}(A)=\operatorname{tr}(A)$.

La idea: las dos generatrices son potencias de polinomios en $t$; si coinciden cerca de cero, los polinomios son iguales, y sus raíces dicen cuáles son los valores propios.

**Demostración · [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem).** (⇐) Si $A^2=A$ y $Av=\lambda v$ con $v\neq0$, entonces $\lambda v=A^2v=\lambda^2v$, así que $\lambda\in\{0,1\}$. Si $r$ valores propios valen $1$, [(16.1)](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#eq:prob16-diag) da $X^\top AX\overset d=Y_1^2+\cdots+Y_r^2\sim\chi^2_r$, y $r$ es el número de valores propios no nulos, es decir, el rango, y también la suma de los valores propios, la traza.

(⇒) Si $X^\top AX\sim\chi^2_r$, las generatrices coinciden cerca de $0$: $\prod_i(1-2t\lambda_i)^{-1/2}=(1-2t)^{-r/2}$. Elevando a $-2$, $\prod_{i=1}^n(1-2t\lambda_i)=(1-2t)^r$ en un intervalo alrededor de $0$. Los dos lados son polinomios en $t$; si coinciden en infinitos puntos, son el mismo polinomio. Las raíces del lado derecho son $t=\frac12$ con multiplicidad $r$; las del izquierdo, los $\frac1{2\lambda_i}$ con $\lambda_i\neq0$. Así, exactamente $r$ de los $\lambda_i$ son no nulos, y todos valen $1$; los demás son $0$. Entonces $A=Q\Lambda Q^\top$ con $\Lambda^2=\Lambda$, y $A^2=Q\Lambda^2Q^\top=A$. $\blacksquare$

∎

*Diagrama: **Proyectar y aplicar Pitágoras.** El subespacio $V$, imagen de la proyección $P$, dibujado como un plano. Desde el origen salen $X$ y su proyección $PX$ sobre el plano; el residuo $(I-P)X$ va de la punta de $PX$ a la de $X$, en ángulo recto con el plano. Como $P$ es simétrica e idempotente, $X^\top P(I-P)X=0$, y $\|X\|^2=X^\top PX+X^\top(I-P)X$. Con $X$ normal estándar, una $\chi^2_n$ se parte en una $\chi^2_r$ y una $\chi^2_{n-r}$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-1))

Una proyección de rango $r$ se escribe $A=VV^\top$, con $V$ de $n\times r$ y columnas ortonormales; entonces $X^\top AX=\|V^\top X\|^2$, la longitud al cuadrado de las $r$ coordenadas de $X$ en una base de la imagen. Con media, el mismo cálculo da una no central.

**Corolario 16.6** (con media y con covarianza). (a) Si $X\sim N_n(\mu,I)$ y $A$ es simétrica e idempotente de rango $r$, entonces $X^\top AX\sim\chi^2_r(\delta)$ con $\delta=\mu^\top A\mu$. (b) Si $X\sim N_n(\mu,\Sigma)$ con $\Sigma$ definida positiva y $A\Sigma A=A$, entonces $X^\top AX\sim\chi^2_r(\mu^\top A\mu)$ con $r=\operatorname{rango}(A)$; si $\mu=0$, la condición $A\Sigma A=A$ también es necesaria.

**Demostración · [Corolario 16.6](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem-media).** (a) Con $A=VV^\top$, $V^\top X\sim N_r(V^\top\mu,V^\top V)=N_r(V^\top\mu,I)$, y $X^\top AX=\|V^\top X\|^2\sim\chi^2_r(\|V^\top\mu\|^2)$ por la definición del cap. 15, con $\|V^\top\mu\|^2=\mu^\top VV^\top\mu=\mu^\top A\mu$. (b) Sea $W=\Sigma^{-1/2}X\sim N_n(\Sigma^{-1/2}\mu,I)$ y $C=\Sigma^{1/2}A\Sigma^{1/2}$, simétrica, de modo que $X^\top AX=W^\top CW$. Como $\Sigma^{1/2}$ es invertible, $C^2=C$ equivale a $\Sigma^{1/2}A\Sigma A\Sigma^{1/2}=\Sigma^{1/2}A\Sigma^{1/2}$, es decir, a $A\Sigma A=A$, y $\operatorname{rango}(C)=\operatorname{rango}(A)$. Por (a), $W^\top CW\sim\chi^2_r(\delta)$ con $\delta=\mu^\top\Sigma^{-1/2}C\Sigma^{-1/2}\mu=\mu^\top A\mu$. Si $\mu=0$, el [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem) aplicado a $W^\top CW$ da la necesidad. $\blacksquare$

∎

Con $\mu\neq0$ la condición también es necesaria, pero la prueba compara generatrices con exponenciales y no se hace aquí. El caso más usado de (b) es $A=\Sigma^{-1}$: la **distancia de Mahalanobis** (*Mahalanobis distance*) al cuadrado, $(X-\mu)^\top\Sigma^{-1}(X-\mu)$, es $\chi^2_n$, porque $\Sigma^{-1}\Sigma\Sigma^{-1}=\Sigma^{-1}$. Por eso los detectores de anomalías con esa distancia usan cuantiles de la chi-cuadrado como umbral.

*Diagrama: **Lo que la media no ve.** Tres matrices de $6\times6$, dibujadas por las barras de sus valores propios. La proyección, con valores $1,1,1,0,0,0$, da $\chi^2_3$: media $3$, varianza $6$. La matriz con valores $1{,}5$, $0{,}5$ y $1$ tiene la misma media, $3$, pero varianza $7$, y no es chi-cuadrado. Y $2P$, con valores $2,2,2$, es $2\chi^2_3$: media $6$ y varianza $24$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-5))

> **Laboratorio interactivo: Proyecciones e idempotencia: elige una matriz de proyección y mira el histograma de la forma cuadrática ajustarse a una chi-cuadrado con tantos grados como su rango**
>
> Elige la matriz $A$ (una proyección sobre un subespacio de dimensión $k$ al azar, $J/n$, $I-J/n$, o dos que no son idempotentes) y mueve $n$ y $k$. La gráfica muestra el histograma de 10 000 valores de $X^\top AX$ con $X\sim N_n(0,I)$ y, encima, la densidad $\chi^2_r$ con $r$ el rango de $A$. La lectura dice si $A^2=A$, da los valores propios y compara con la chi-cuadrado mediante la distancia de **Kolmogorov-Smirnov** (*Kolmogorov-Smirnov statistic*), la mayor diferencia entre la función de distribución empírica y la teórica.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-1

### Práctica (en la terminal): Idempotente o no: la prueba de Kolmogorov-Smirnov

Vas a simular $x^\top Ax$ para cuatro matrices de $6\times6$, dos idempotentes y dos que no, y a medir con `scipy.stats.kstest` cuánto se alejan de la chi-cuadrado con grados igual al rango. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `formas_cuadraticas.py` y ejecútalo con `python formas_cuadraticas.py`.

```
"""La forma cuadrática x^T A x con x ~ N(0, I): chi-cuadrado cuando A es idempotente, y no cuando no lo es.

Uso: python formas_cuadraticas.py
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
n, k, N = 6, 3, 20000
Q, _ = np.linalg.qr(rng.standard_normal((n, n)))   # base ortonormal al azar de R^6
V = Q[:, :k]                                       # un subespacio de dimensión 3
casos = {
    "P = VV^T": V @ V.T,
    "I - J/n": np.eye(n) - np.ones((n, n)) / n,
    "V diag(1.5, 0.5, 1) V^T": V @ np.diag([1.5, 0.5, 1.0]) @ V.T,
    "2P": 2 * V @ V.T,
}
X = rng.standard_normal((N, n))                    # N vectores normales estándar, uno por fila

fig, ejes = plt.subplots(2, 2, figsize=(9, 6), sharex=True)
for (nombre, A), ax in zip(casos.items(), ejes.ravel()):
    idem = np.allclose(A @ A, A)
    r = np.linalg.matrix_rank(A)
    q = np.einsum("ij,jk,ik->i", X, A, X)          # x^T A x para cada fila
    ks = stats.kstest(q, stats.chi2(r).cdf)
    print(f"{nombre:24s} idempotente={str(idem):5s} rango={r} traza={np.trace(A):.2f} "
          f"media={q.mean():.3f} var={q.var(ddof=1):6.3f}  KS: D={ks.statistic:.4f} p={ks.pvalue:.3g}")
    x = np.linspace(0.01, 20, 400)
    ax.hist(q, bins=80, range=(0, 20), density=True, alpha=0.5)
    ax.plot(x, stats.chi2(r).pdf(x), lw=2)
    ax.set_title(f"{nombre}: frente a chi-cuadrado({r})", fontsize=10)
plt.tight_layout()
plt.savefig("formas_cuadraticas.png", dpi=120)
plt.show()
```

2. Mira la salida y la figura `formas_cuadraticas.png`. En esta máquina, la salida fue:

```
P = VV^T                 idempotente=True  rango=3 traza=3.00 media=2.970 var= 5.934  KS: D=0.0064 p=0.38
I - J/n                  idempotente=True  rango=5 traza=5.00 media=4.975 var= 9.852  KS: D=0.0052 p=0.642
V diag(1.5, 0.5, 1) V^T  idempotente=False rango=3 traza=3.00 media=2.961 var= 6.787  KS: D=0.0271 p=3.38e-13
2P                       idempotente=False rango=3 traza=6.00 media=5.940 var=23.738  KS: D=0.3083 p=0
```

**Qué observar:** las dos idempotentes tienen media y varianza cercanas a $r$ y $2r$, y una distancia $D$ de Kolmogorov-Smirnov del orden de $1/\sqrt N\approx0{,}007$, con un valor p grande. La tercera tiene la misma traza que la primera, y por eso la misma media, pero su varianza es cercana a $7$ y no a $6$, y con 20 000 datos la prueba la distingue sin dudar ($p\approx3\cdot10^{-13}$). La cuarta es el doble de una $\chi^2_3$ y no se parece en nada. Qué es un valor p y cómo se decide con él es de Inferencia estadística; aquí basta comparar las cuatro $D$.

## Independencia de una forma lineal y una cuadrática

¿Cuándo saber $BX$ no dice nada sobre $X^\top AX$? Si la forma cuadrática solo mira las coordenadas de $X$ en la imagen de $A$, y $BX$ solo mira direcciones perpendiculares a esa imagen, en la normal no hay nada que las conecte.

**Teorema 16.7** (forma lineal y forma cuadrática). Sea $X\sim N_n(\mu,\Sigma)$, $A$ simétrica de $n\times n$ y $B$ de $p\times n$. Si $B\Sigma A=0$, entonces $BX$ y $X^\top AX$ son independientes.

La idea: la forma cuadrática es una función de las coordenadas de $X$ en los vectores propios de valor no nulo de $A$; $BA=0$ dice que $BX$ no está correlacionada con esas coordenadas, y en la normal eso basta.

**Demostración · [Teorema 16.7](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-lineal).** Primero con $\Sigma=I$. Escribe $A=Q_r\Lambda_rQ_r^\top$, donde $Q_r$ ($n\times r$) tiene por columnas los vectores propios ortonormales de valor propio no nulo y $\Lambda_r$ es diagonal invertible. Si $BA=0$, multiplicando por la derecha por $Q_r\Lambda_r^{-1}$ y usando $Q_r^\top Q_r=I$, sale $BQ_r=0$. El vector $(BX,Q_r^\top X)$ es normal, porque es una transformación lineal de $X$, y $\operatorname{Cov}(BX,Q_r^\top X)=BQ_r=0$. Por el [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html), $BX$ y $Q_r^\top X$ son independientes, y $X^\top AX=(Q_r^\top X)^\top\Lambda_r(Q_r^\top X)$ es una función de $Q_r^\top X$: es independiente de $BX$.

Con $\Sigma$ general, $W=\Sigma^{-1/2}X\sim N_n(\Sigma^{-1/2}\mu,I)$, $BX=(B\Sigma^{1/2})W$ y $X^\top AX=W^\top(\Sigma^{1/2}A\Sigma^{1/2})W$. La condición del caso anterior es $(B\Sigma^{1/2})(\Sigma^{1/2}A\Sigma^{1/2})=B\Sigma A\Sigma^{1/2}=0$, que equivale a $B\Sigma A=0$. $\blacksquare$

∎

*Diagrama: **La geometría de la independencia.** En el plano, la dirección $u$ de $A=uu^\top$ y la dirección $b$ de la forma lineal $BX=b^\top X$, perpendicular a $u$. Un punto $X$ y sus proyecciones sobre las dos rectas: la forma cuadrática $(u^\top X)^2$ solo mira una, la lineal solo la otra. $BA=(b^\top u)u^\top$ es cero exactamente cuando $b\perp u$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-6))

**Corolario 16.8** (la media y las desviaciones). Si $X_1,\dots,X_n$ son independientes $N(\mu,\sigma^2)$, entonces $\bar X$ y $\sum(X_i-\bar X)^2$ son independientes.

**Demostración · [Corolario 16.8](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-media-varianza).** $X\sim N_n(\mu\mathbf 1,\sigma^2I)$, $\bar X=BX$ con $B=\frac1n\mathbf 1^\top$, y $\sum(X_i-\bar X)^2=X^\top AX$ con $A=I-\frac1nJ$. Como $\mathbf 1^\top J=n\mathbf 1^\top$, $B(\sigma^2I)A=\frac{\sigma^2}n(\mathbf 1^\top-\mathbf 1^\top)=0$, y se aplica el [Teorema 16.7](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-lineal). $\blacksquare$

∎

Es un resultado notable: la media y la dispersión de una muestra normal son independientes aunque se calculen con los mismos datos. Es la pieza que hace que el cociente de Student del cap. 15 sea una $t$. Y es una propiedad de la normal: para muestras de otras distribuciones con varianza finita, $\operatorname{Cov}\big(\bar X,S^2\big)=\mu_3/n$, con $\mu_3=E(X-\mu)^3$, que no es cero si la distribución es asimétrica (ejercicio 16.8).

> **Laboratorio interactivo: Lineal y cuadrática: mira la nube de (BX, XᵀAX) cuando BA = 0 y cuando BA ≠ 0, y su correlación de rangos**
>
> Mueve la dirección $u$ de $A=uu^\top$ y la dirección $b$ de $BX=b^\top X$, o usa los botones. La nube muestra 3000 pares $(BX,X^\top AX)$ con $X\sim N_2(0,I)$ y la curva naranja une las medias de $X^\top AX$ por franjas de $BX$. La correlación de Pearson entre $BX$ y $X^\top AX$ es cero en todos los casos por simetría, así que la lectura usa la **correlación de rangos de Spearman** (*Spearman's rank correlation*) entre $|BX|$ y $X^\top AX$: cero con $BA=0$, positiva en cuanto $b$ se inclina hacia $u$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-4

## Independencia de dos formas cuadráticas: el teorema de Craig

**Teorema 16.9** (Craig). Sea $X\sim N_n(\mu,\Sigma)$ y $A$, $B$ simétricas. Si $A\Sigma B=0$, entonces $X^\top AX$ y $X^\top BX$ son independientes. Si $\mu=0$, el recíproco también vale: si son independientes, $A\Sigma B=0$.

La suficiencia es la misma idea de la sección anterior; la necesidad es más delicada, y su historia lo muestra: la prueba que Allen Craig publicó en 1943 tenía un hueco, y las correcciones y las versiones con media no nula se discutieron durante décadas. La que sigue usa solo determinantes.

**Demostración · [Teorema 16.9](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-craig).** Como antes, con $W=\Sigma^{-1/2}X$, $\tilde A=\Sigma^{1/2}A\Sigma^{1/2}$ y $\tilde B=\Sigma^{1/2}B\Sigma^{1/2}$, las formas son $W^\top\tilde AW$ y $W^\top\tilde BW$, y $\tilde A\tilde B=\Sigma^{1/2}A\Sigma B\Sigma^{1/2}$ es cero si y solo si $A\Sigma B=0$. Basta el caso $\Sigma=I$.

*Suficiencia.* Escribe $A=Q_r\Lambda_rQ_r^\top$ y $B=P_sM_sP_s^\top$ con sus vectores propios de valor no nulo. De $AB=0$, multiplicando por la izquierda por $\Lambda_r^{-1}Q_r^\top$ y por la derecha por $P_sM_s^{-1}$, sale $Q_r^\top P_s=0$. Entonces $\operatorname{Cov}(Q_r^\top X,P_s^\top X)=Q_r^\top P_s=0$, el par es normal y, por el cap. 14, independiente. Las formas son funciones de $Q_r^\top X$ y de $P_s^\top X$: son independientes.

*Necesidad, con $\mu=0$.* Si $Q_1=X^\top AX$ y $Q_2=X^\top BX$ son independientes, $E(e^{sQ_1+tQ_2})=E(e^{sQ_1})E(e^{tQ_2})$ para $s$, $t$ cerca de $0$. Como $sQ_1+tQ_2=X^\top(sA+tB)X$, [(16.2)](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#eq:prob16-mgf) da, elevando a $-2$,

$$
\det(I-2sA-2tB)=\det(I-2sA)\,\det(I-2tB)
$$

en un entorno de $(0,0)$. Los dos lados son polinomios en $(s,t)$, así que la igualdad vale para todo $s$, $t$ reales (dos polinomios que coinciden en un abierto son iguales); se reescala para quitar los doses. Elige la base en la que $A=\operatorname{diag}(\Lambda_1,0)$, con $\Lambda_1$ invertible de $r\times r$, y escribe $B$ en bloques $B_{11}$, $B_{12}$, $B_{21}=B_{12}^\top$, $B_{22}$. Divide los dos lados por $s^r$ y haz $s\to\infty$. A la izquierda, dividir las $r$ primeras filas de $I-sA-tB$ por $s$ deja una matriz que tiende a $\begin{pmatrix}-\Lambda_1&0\\-tB_{21}&I-tB_{22}\end{pmatrix}$, con determinante $\det(-\Lambda_1)\det(I-tB_{22})$; a la derecha, $\det(I-sA)/s^r\to\det(-\Lambda_1)$. Queda $\det(I-tB_{22})=\det(I-tB)$ para todo $t$. Como $\det(I-tC)=\prod(1-t\gamma_i)$ sobre los valores propios $\gamma_i$ de $C$, la igualdad dice que $B_{22}$ y $B$ tienen los mismos valores propios no nulos, con su multiplicidad, y por lo tanto la misma suma de cuadrados de valores propios: $\operatorname{tr}(B^2)=\operatorname{tr}(B_{22}^2)$. Pero $\operatorname{tr}(B^2)=\|B_{11}\|^2+2\|B_{12}\|^2+\|B_{22}\|^2$, con $\|\cdot\|$ la norma de Frobenius (la raíz de la suma de los cuadrados de las entradas). Entonces $B_{11}=0$ y $B_{12}=0$, $B=\operatorname{diag}(0,B_{22})$ y $AB=\operatorname{diag}(\Lambda_1,0)\operatorname{diag}(0,B_{22})=0$. $\blacksquare$

∎

*Diagrama: **Las dos mitades de Craig.** A la izquierda, la suficiencia en cinco pasos: descomponer $A$ y $B$, deducir $Q_r^\top P_s=0$ de $AB=0$, covarianza cero entre las proyecciones, independencia por la normal y formas independientes por ser funciones de ellas. A la derecha, la necesidad: la generatriz conjunta se factoriza, eso da una identidad de determinantes, el límite $s\to\infty$ la reduce a $\det(I-tB_{22})=\det(I-tB)$, la igualdad de trazas de los cuadrados obliga a $B_{11}=B_{12}=0$ y queda $AB=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-7))

**Ejemplo 16.10** (dos productos que parecen distintos). Con $X\sim N_2(0,I)$, ¿son independientes $X_1X_2$ y $X_1^2-X_2^2$? Sus matrices son $A=\begin{pmatrix}0&1/2\\1/2&0\end{pmatrix}$ y $B=\operatorname{diag}(1,-1)$, y $AB=\begin{pmatrix}0&-1/2\\1/2&0\end{pmatrix}\neq0$: no lo son. En cambio, $(X_1+X_2)^2$ y $(X_1-X_2)^2$ tienen matrices $\begin{pmatrix}1&1\\1&1\end{pmatrix}$ y $\begin{pmatrix}1&-1\\-1&1\end{pmatrix}$, cuyo producto es cero: son independientes, y cada una es $2\chi^2_1$.

> **Laboratorio interactivo: Craig: elige dos matrices A y B, mira el producto AB y la nube de las dos formas cuadráticas, sin estructura solo cuando AB = 0**
>
> Mueve la dirección $u$ de $A=uu^\top$ y la dirección $v$, y elige $B$: la proyección sobre $v$, la proyección sobre la perpendicular a $v$, o una matriz que no es proyección. La nube muestra 3000 pares $(X^\top AX,X^\top BX)$ con $X\sim N_2(0,I)$. La lectura da $A$, $B$, el producto $AB$, la correlación de rangos y compara $P(X^\top AX>1,\,X^\top BX>1)$ con el producto de las dos probabilidades. Con la primera $B$ la independencia llega con $u\perp v$; con la segunda, con $u\parallel v$; con la tercera, nunca.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-5

## El teorema de Cochran

William Cochran publicó en 1934, todavía estudiante en Cambridge, el teorema que dice cuándo una suma de cuadrados se parte en pedazos independientes. Está pensado para la tabla del análisis de la varianza de Fisher.

**Teorema 16.11** (Cochran). Sea $X\sim N_n(0,I)$ y $A_1,\dots,A_k$ simétricas, de rangos $r_1,\dots,r_k$, con $A_1+\cdots+A_k=I$, es decir,

$$
X^\top X=X^\top A_1X+\cdots+X^\top A_kX.\tag{16.3}
$$

Son equivalentes: (a) $r_1+\cdots+r_k=n$; (b) cada $A_i$ es idempotente; (c) $A_iA_j=0$ para $i\neq j$; (d) las formas $X^\top A_iX$ son independientes y $X^\top A_iX\sim\chi^2_{r_i}$.

La idea: si los rangos suman $n$, los vectores propios de todas las $A_i$, juntos, forman una base ortonormal; en ella cada forma es la suma de los cuadrados de su propio bloque de coordenadas.

**Demostración · [Teorema 16.11](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-cochran).** (a)⇒(b), (c) y (d). Escribe cada $A_i=\sum_{j=1}^{r_i}\lambda_{ij}q_{ij}q_{ij}^\top$ con sus vectores propios unitarios de valor no nulo. Forma la matriz $Q$ de $n\times n$ cuyas columnas son todos los $q_{ij}$ (son $n$ por (a)) y $\Lambda$ diagonal con los $\lambda_{ij}$ en el mismo orden. Entonces $I=\sum_iA_i=Q\Lambda Q^\top$. Como $I$ es invertible, $Q$ y $\Lambda$ también, y $\Lambda^{-1}=Q^\top Q$. La diagonal de $Q^\top Q$ son los $\|q_{ij}\|^2=1$, así que $\Lambda=I$, y entonces $Q^\top Q=I$: $Q$ es ortogonal y todos los $\lambda_{ij}$ valen $1$. Cada $A_i=Q_iQ_i^\top$, con $Q_i$ su bloque de columnas, es idempotente, y $A_iA_j=Q_i(Q_i^\top Q_j)Q_j^\top=0$ porque columnas de bloques distintos son ortogonales. Con $Y=Q^\top X\sim N_n(0,I)$, $X^\top A_iX=\|Q_i^\top X\|^2$ es la suma de los cuadrados de las $r_i$ coordenadas de $Y$ de su bloque: los bloques son disjuntos, las formas son independientes y cada una es $\chi^2_{r_i}$.

(d)⇒(a). Por la aditividad de la chi-cuadrado del [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html), la suma de chi-cuadrado independientes es $\chi^2_{r_1+\cdots+r_k}$; pero la suma es $X^\top X\sim\chi^2_n$, y la media de una $\chi^2_m$ es $m$: $\sum r_i=n$.

(b)⇒(a). En una idempotente simétrica los valores propios son $0$ y $1$, y el rango es la traza. Entonces $\sum r_i=\sum\operatorname{tr}(A_i)=\operatorname{tr}(I)=n$.

(c)⇒(b). $A_i=A_iI=A_i(A_1+\cdots+A_k)=A_i^2$, porque los demás productos son cero. $\blacksquare$

∎

Con media, $X\sim N_n(\mu,I)$, la misma prueba da formas independientes $\chi^2_{r_i}(\mu^\top A_i\mu)$, porque $Y=Q^\top X\sim N_n(Q^\top\mu,I)$. La condición (a) es la más fácil de revisar: no hace falta multiplicar matrices, basta contar rangos, que en las aplicaciones suelen ser grados de libertad conocidos.

*Diagrama: **Cochran en una barra.** Una barra de longitud $n=10$ partida en bloques de longitudes $3$, $2$ y $5$: la suma de cuadrados se parte en tres formas de rangos $3$, $2$ y $5$, que son $\chi^2_3$, $\chi^2_2$ y $\chi^2_5$ independientes. Debajo, las tres condiciones equivalentes con las flechas de la demostración: rangos que suman $n$, matrices idempotentes y productos cruzados nulos.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-8))

**Ejemplo 16.12** (la media y la varianza muestrales). Con $X\sim N_n(0,I)$, $X^\top X=X^\top\frac Jn X+X^\top\big(I-\frac Jn\big)X=n\bar X^2+\sum(X_i-\bar X)^2$. Los rangos son $1$ y $n-1$ y suman $n$: por Cochran, $n\bar X^2\sim\chi^2_1$ y $\sum(X_i-\bar X)^2\sim\chi^2_{n-1}$, independientes. Con $X_i\sim N(\mu,\sigma^2)$, como $I-J/n$ anula a $\mu\mathbf 1$, la segunda forma no cambia al restar la media, y $\sum(X_i-\bar X)^2/\sigma^2\sim\chi^2_{n-1}$: es el $(n-1)S^2/\sigma^2\sim\chi^2_{n-1}$ que anunciaba el cap. 15. Se pierde un grado de libertad porque el vector de desviaciones vive en el hiperplano perpendicular a $\mathbf 1$, de dimensión $n-1$.

*Diagrama: **La media como una proyección en ℝ³.** Los tres ejes, la recta del vector de unos y el vector $X=(1{,}9;\,0{,}4;\,1{,}3)$. Su proyección sobre la recta es $\bar X\mathbf 1$ con $\bar X=1{,}2$, y el residuo es $(0{,}7;\,-0{,}8;\,0{,}1)$, perpendicular a la recta. Pitágoras: $5{,}46=4{,}32+1{,}14$, es decir, $\|X\|^2=n\bar X^2+\sum(X_i-\bar X)^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-9))

**Observación 16.13** (La cartera: media y dispersión de doce meses). Toma doce meses independientes de la cartera y estandariza cada total mensual con su media $6000$ y su desviación $3674{,}23$, como en el cap. 15: $Z_i=(S_i-6000)/3674{,}23$. La identidad $\sum Z_i^2=12\bar Z^2+\sum(Z_i-\bar Z)^2$ vale siempre, y las medias de las dos partes también son las de Cochran: en 100 000 años simulados con semilla 2026 salieron $0{,}999$ y $10{,}98$, frente a $1$ y $11$. Pero la independencia no: la correlación entre $\bar Z$ y la varianza muestral de los doce $Z_i$ fue $0{,}476$, y la de rangos $0{,}475$; con doce normales estándar, en el mismo experimento, fue $0{,}008$. La culpa es de la asimetría del total mensual, $0{,}8165$: un año con un mes de siniestros muy caros sube a la vez la media y la dispersión. La fórmula del ejercicio 16.8 predice $0{,}470$. Cochran, como la chi-cuadrado, es un teorema de la normal.

> **Laboratorio interactivo: Cochran en vivo: descompón la suma de cuadrados en dos proyecciones y mira la nube de las dos partes sin correlación**
>
> Elige la descomposición ($P$ y $I-P$, la de la media, o una que no es ortogonal) y mueve $n$ y la dimensión $k$ de $P$. La nube muestra 3000 pares $(X^\top A_1X,X^\top A_2X)$ de 20 000 simulados, con líneas en las medianas. La lectura suma los rangos, da el mayor elemento de $A_1A_2$, las correlaciones de Pearson y de Spearman, y compara la proporción de puntos con las dos partes sobre su mediana con el $0{,}25$ de la independencia. Con la descomposición no ortogonal los rangos suman más que $n$ y la nube se inclina.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-2

## Lo que viene: la media y la varianza muestrales en poblaciones normales están en Inferencia estadística; el modelo lineal, en Modelos lineales

Este capítulo dejó las piezas que usan los cursos siguientes. En [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html), el [Corolario 16.8](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-media-varianza) y el ejemplo de Cochran se juntan en el teorema que dice que, en una muestra normal, $\bar X$ y $S^2$ son independientes, $(n-1)S^2/\sigma^2\sim\chi^2_{n-1}$ y $\sqrt n(\bar X-\mu)/S\sim t_{n-1}$; de ahí salen los intervalos y los contrastes para la media y la varianza. En [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html), la regresión $y=X\beta+\varepsilon$ con $\varepsilon\sim N_n(0,\sigma^2I)$ proyecta $y$ sobre las columnas de $X$ con la matriz $H=X(X^\top X)^{-1}X^\top$, simétrica e idempotente de rango $p$; la suma de cuadrados de los residuos es $y^\top(I-H)y\sim\sigma^2\chi^2_{n-p}$, independiente de los coeficientes estimados, y las sumas de cuadrados del análisis de la varianza son formas en proyecciones perpendiculares que Cochran vuelve independientes. La versión con vectores de observaciones, donde la chi-cuadrado se vuelve una Wishart, es de [Análisis multivariante](https://aaramirez.github.io/mate-multivariante/temario.html).

*Diagrama: **La tabla del análisis de la varianza, escrita con formas cuadráticas.** Una tabla con columnas fuente, suma de cuadrados, matriz, rango y distribución. Entre grupos: $\sum_jn_j(\bar X_j-\bar X)^2$, matriz $P_G-J/n$, rango $g-1$. Dentro: $\sum_j\sum_i(X_{ij}-\bar X_j)^2$, matriz $I-P_G$, rango $n-g$. Total: matriz $I-J/n$, rango $n-1$. $P_G$ proyecta sobre los indicadores de los $g$ grupos; las dos primeras matrices son idempotentes, su producto es cero y sus rangos suman $n-1$: por Cochran son independientes y, con normales e igualdad de medias, su cociente por grados es una $F_{g-1,n-g}$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-10))

*Diagrama: **¿Qué distribución tiene mi forma cuadrática, y de qué es independiente?** Un diagrama de flujo para $X\sim N_n(\mu,\Sigma)$. ¿Es $A\Sigma$ idempotente? Entonces la forma es $\chi^2_r(\mu^\top A\mu)$ con $r$ el rango de $A$; si no, es una combinación de cuadrados con los valores propios de $A\Sigma$ como pesos. ¿Hay otra forma $X^\top BX$? Es independiente si $A\Sigma B=0$. ¿Hay una forma lineal $LX$? Es independiente si $L\Sigma A=0$. ¿Son varias formas que suman $X^\top\Sigma^{-1}X$? Son chi-cuadrado independientes si los rangos suman $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-4))

> **En la práctica.** **Proyecciones por todas partes.** Cada vez que `statsmodels` imprime una tabla de análisis de la varianza (`anova_lm`) o un resumen de mínimos cuadrados con sus pruebas $F$, está usando que las sumas de cuadrados son formas en proyecciones perpendiculares; la matriz $H$ se llama la matriz sombrero (*hat matrix*) y su diagonal mide la influencia de cada dato. `numpy.linalg.matrix_rank` y `numpy.linalg.eigh` dan el rango y los valores propios con que se revisan las condiciones de este capítulo. Cuando la matriz no es una proyección, la forma es una chi-cuadrado generalizada, y su función de distribución se calcula con algoritmos numéricos como los de Imhof y de Davies, que usan las pruebas de autocorrelación de los residuos y algunas pruebas de asociación en genética estadística. En los filtros de Kalman y en la detección de anomalías, la distancia de Mahalanobis es la forma con $A=\Sigma^{-1}$, que es chi-cuadrado por el [Corolario 16.6](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem-media). En Lean, mathlib tiene la normal real (`ProbabilityTheory.gaussianReal`) y las proyecciones ortogonales de los espacios con producto interno.

## Ejercicios

**Ejercicio 16.1** ★☆☆. Demuestra que $I-J/n$ es simétrica e idempotente, y calcula su rango.

**Pista.** $J^2=nJ$, y el rango de una idempotente es su traza.

**Solución.** Es simétrica porque $I$ y $J$ lo son. $(I-\frac Jn)^2=I-\frac{2J}n+\frac{J^2}{n^2}=I-\frac{2J}n+\frac Jn=I-\frac Jn$. Su rango es su traza, $n-1$.

**Ejercicio 16.2** ★☆☆. Con $X\sim N_3(0,I)$, calcula la media y la varianza de $Q=2X_1^2+X_2^2-X_3^2+2X_1X_2$ y escríbela como suma ponderada de $\chi^2_1$.

**Pista.** La matriz tiene un bloque de $2\times2$ y un $-1$ en la esquina.

**Solución.** $A=\begin{pmatrix}2&1&0\\1&1&0\\0&0&-1\end{pmatrix}$. $E(Q)=\operatorname{tr}A=2$ y $\operatorname{tr}(A^2)=4+1+1+1+1=8$, sumando los cuadrados de todas las entradas, así que $\operatorname{Var}(Q)=16$. Los valores propios del bloque son $\frac{3\pm\sqrt5}2$, y $Q\overset d=\frac{3+\sqrt5}2Y_1^2+\frac{3-\sqrt5}2Y_2^2-Y_3^2$.

**Ejercicio 16.3** ★★☆. Sea $X\sim N_n(\mu,\sigma^2I)$. Demuestra que $\sum(X_i-\bar X)^2/\sigma^2\sim\chi^2_{n-1}(\delta)$ con $\delta=\sum(\mu_i-\bar\mu)^2/\sigma^2$.

**Pista.** Aplica el [Corolario 16.6](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem-media) a $X/\sigma$ con $A=I-J/n$.

**Solución.** $X/\sigma\sim N_n(\mu/\sigma,I)$ y $A=I-\frac Jn$ es idempotente de rango $n-1$. Entonces $(X/\sigma)^\top A(X/\sigma)\sim\chi^2_{n-1}(\delta)$ con $\delta=\frac{\mu^\top A\mu}{\sigma^2}=\frac{\sum(\mu_i-\bar\mu)^2}{\sigma^2}$, que es cero cuando todas las medias son iguales.

**Ejercicio 16.4** ★★☆. Con $X\sim N_2(0,I)$, ¿son independientes $X_1+X_2$ y $(X_1-X_2)^2$? ¿Y $X_1$ y $X_1^2+X_2^2$?

**Pista.** Usa el [Teorema 16.7](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-lineal) con $B=(1,1)$ y con $B=(1,0)$.

**Solución.** $(1,1)\begin{pmatrix}1&-1\\-1&1\end{pmatrix}=(0,0)$: son independientes. En cambio, $(1,0)I=(1,0)\neq0$; y no son independientes, porque $X_1^2+X_2^2\ge X_1^2$: saber que $|X_1|$ es grande obliga a que la suma lo sea.

**Ejercicio 16.5** ★★☆. Sea $X\sim N_n(0,I)$ y $P_1$, $P_2$ proyecciones ortogonales con $P_1P_2=0$, de rangos $r_1$ y $r_2$. Demuestra que $\frac{X^\top P_1X/r_1}{X^\top P_2X/r_2}\sim F_{r_1,r_2}$.

**Pista.** Craig y el [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem).

**Solución.** Cada forma es $\chi^2_{r_i}$ por el [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem), y son independientes por el [Teorema 16.9](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-craig) porque $P_1P_2=0$. El cociente de chi-cuadrado independientes divididas por sus grados es $F_{r_1,r_2}$ por la definición del cap. 15. Es la estructura de la tabla del análisis de la varianza.

**Ejercicio 16.6** ★★★. Sea $A$ simétrica de rango $r$ con $\operatorname{tr}(A)=\operatorname{tr}(A^2)=r$. Demuestra que $A$ es idempotente. Deduce que si $X^\top AX$, con $X\sim N_n(0,I)$, tiene media $r$, varianza $2r$ y $A$ tiene rango $r$, entonces es $\chi^2_r$.

**Pista.** Calcula $\sum(\lambda_i-1)^2$ sobre los $r$ valores propios no nulos.

**Solución.** Sean $\lambda_1,\dots,\lambda_r$ los valores propios no nulos. $\sum_{i=1}^r(\lambda_i-1)^2=\sum\lambda_i^2-2\sum\lambda_i+r=r-2r+r=0$, así que todos valen $1$ y $A$ es idempotente. Si la media es $r$ y la varianza $2r$, el [Teorema 16.3](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-diag) da $\operatorname{tr}(A)=r$ y $\operatorname{tr}(A^2)=r$, y el [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem) concluye.

**Ejercicio 16.7** ★★★. Sea $X\sim N_4(0,I)$. Demuestra que $X^\top X=Q_1+Q_2+Q_3$ con $Q_1=4\bar X^2$, $Q_2=\frac12(X_1-X_2)^2$ y $Q_3=X^\top X-Q_1-Q_2$, y decide con Cochran si las tres son chi-cuadrado independientes.

**Pista.** Halla los rangos de las matrices de $Q_1$ y $Q_2$ y comprueba que la de $Q_3$ es idempotente.

**Solución.** $Q_1$ tiene matriz $J/4$, de rango $1$; $Q_2$ tiene matriz $\frac12vv^\top$ con $v=(1,-1,0,0)^\top$, una proyección de rango $1$; y $v\perp\mathbf 1$, así que $\frac J4\cdot\frac12vv^\top=0$. La matriz de $Q_3$ es $I-\frac J4-\frac12vv^\top$, la proyección sobre el complemento de $\{\mathbf 1,v\}$, de rango $2$. Los rangos suman $1+1+2=4$: por Cochran, $Q_1\sim\chi^2_1$, $Q_2\sim\chi^2_1$ y $Q_3\sim\chi^2_2$, independientes.

**Ejercicio 16.8** ★★★. Sean $X_1,\dots,X_n$ independientes con media $\mu$, varianza $\sigma^2$ y $\mu_3=E(X-\mu)^3$ finito. Demuestra que $\operatorname{Cov}(\bar X,S^2)=\mu_3/n$, con $S^2=\frac1{n-1}\sum(X_i-\bar X)^2$. Comprueba que con los datos de la cartera ($\sigma=1$, $\mu_3=0{,}8165$, curtosis $3{,}8333$, $n=12$) la correlación es cercana a $0{,}47$.

**Pista.** Supón $\mu=0$ (no cambia nada) y escribe $S^2=\frac1{n-1}\big(\sum X_i^2-n\bar X^2\big)$. Para la correlación, $\operatorname{Var}(S^2)=\frac{\mu_4}n-\frac{(n-3)\sigma^4}{n(n-1)}$.

**Solución.** Con $\mu=0$, $\operatorname{Cov}(\bar X,\sum X_i^2)=\frac1n\sum_{i,j}E(X_iX_j^2)=\frac1n\cdot n\mu_3=\mu_3$, porque solo sobreviven los términos con $i=j$. Y $\operatorname{Cov}(\bar X,n\bar X^2)=nE(\bar X^3)=n\cdot\frac{n\mu_3}{n^3}=\frac{\mu_3}n$. Entonces $\operatorname{Cov}(\bar X,S^2)=\frac1{n-1}\big(\mu_3-\frac{\mu_3}n\big)=\frac{\mu_3}n$. En la normal $\mu_3=0$. Con la cartera, $\operatorname{Cov}=0{,}8165/12=0{,}0680$, $\operatorname{Var}(\bar Z)=1/12$ y $\operatorname{Var}(S^2)=\frac{3{,}8333}{12}-\frac9{132}=0{,}2513$, así que la correlación es $0{,}0680/\sqrt{0{,}0833\cdot0{,}2513}=0{,}470$; la simulación dio $0{,}476$.

## Con la IA

### Prompt para la IA: Revisa mi descomposición

```
Te voy a dar una suma de cuadrados partida en varias formas cuadráticas (por ejemplo, la de un análisis de la varianza con dos factores). Pídeme las matrices y sus rangos, revisa si se cumplen las condiciones de Cochran y, si alguna falla, muéstrame con un ejemplo numérico de $3\times3$ por qué las formas no son independientes.
```

### Prompt para la IA: Explícame Craig con dibujos

```
Explícame con vectores en el plano y en el espacio por qué $AB=0$ hace independientes dos formas cuadráticas en un vector normal. Después dame un par de matrices con $AB\neq0$ cuyas formas tengan correlación cero, y pregúntame por qué no son independientes.
```

## La idea clave

Una forma cuadrática en un vector normal estándar es una suma de cuadrados de normales independientes pesados por los valores propios de su matriz; su media es la traza, en cualquier distribución. Es chi-cuadrado exactamente cuando los pesos son ceros y unos, es decir, cuando la matriz es una proyección, y los grados son el rango. Una forma lineal y una cuadrática son independientes si $B\Sigma A=0$; dos cuadráticas, si $A\Sigma B=0$, y con media cero solo entonces (Craig). Y una suma de cuadrados se parte en chi-cuadrado independientes cuando los rangos suman $n$ (Cochran), que es lo que hace independientes a la media y la varianza muestrales y lo que sostiene la tabla del análisis de la varianza. **Proyectar un vector normal sobre subespacios ortogonales da sumas de cuadrados independientes y chi-cuadrado.**

## Pruébate

### Pruébate

- **¿Cuál es la media de $X^\top AX$ si $X$ tiene media $\mu$ y covarianza $\Sigma$?**
  Respuesta: $\operatorname{tr}(A\Sigma)+\mu^\top A\mu$, sin importar la distribución.
- **¿Qué condición sobre $A$ hace que $X^\top AX$ sea $\chi^2$ con $X\sim N_n(0,I)$?**
  Respuesta: Que sea idempotente; los grados son su rango, que es su traza.
- **¿Por qué $2P$, con $P$ proyección, no da una chi-cuadrado?**
  Respuesta: Porque sus valores propios no nulos valen $2$: es el doble de una chi-cuadrado, con media $2r$ y varianza $8r$.
- **¿Qué condición da la independencia de $X^\top AX$ y $X^\top BX$ con $X\sim N_n(\mu,\Sigma)$?**
  Respuesta: $A\Sigma B=0$; con media cero también es necesaria (Craig).
- **¿Qué hay que contar para aplicar Cochran?**
  Respuesta: Los rangos de las matrices: si suman $n$, las formas son chi-cuadrado independientes.
- **¿Por qué $\sum(X_i-\bar X)^2/\sigma^2$ tiene $n-1$ grados y no $n$?**
  Respuesta: Porque $I-J/n$ proyecta sobre el hiperplano perpendicular a $\mathbf 1$, de dimensión $n-1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distribución de Wishart y cómo generaliza el teorema de Cochran a matrices de sumas de cuadrados?
   Pista: busca «Wishart distribution Cochran theorem multivariate».
2. ¿Cómo calcula el método de Imhof la función de distribución de una chi-cuadrado generalizada?
   Pista: busca «Imhof 1961 quadratic forms in normal variables».
3. ¿Qué es la inversa generalizada de Moore-Penrose y cómo aparece en $X^\top\Sigma^-X$ cuando $\Sigma$ es singular?
   Pista: busca «quadratic form generalized inverse chi-square singular covariance».
4. ¿Qué es la prueba de Durbin-Watson y por qué su estadístico es un cociente de formas cuadráticas?
   Pista: busca «Durbin-Watson statistic ratio of quadratic forms».
5. ¿Qué dice el teorema de Fisher-Cochran en el análisis de la varianza con dos factores?
   Pista: busca «two-way ANOVA sums of squares orthogonal decomposition».

## Para saber más

### Para saber más

- [Cochran's theorem](https://en.wikipedia.org/wiki/Cochran%27s_theorem) · el enunciado, su demostración y el ejemplo de la media y la varianza muestrales, en inglés
- [Quadratic form (statistics)](https://en.wikipedia.org/wiki/Quadratic_form_%28statistics%29) · la media y la varianza de una forma cuadrática y sus usos, en inglés
- [Idempotent matrix](https://en.wikipedia.org/wiki/Idempotent_matrix) · propiedades de las matrices idempotentes, rango y traza, en inglés
- [Generalized chi-squared distribution](https://en.wikipedia.org/wiki/Generalized_chi-squared_distribution) · la distribución de una forma cuadrática cualquiera en normales, en inglés
- [Formas cuadráticas en Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html) · clasificación de formas, signatura y diagonalización
- [Proyecciones en Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html) · Gram-Schmidt y proyecciones ortogonales
- [Análisis de la varianza en statsmodels](https://www.statsmodels.org/stable/anova.html) · las tablas de análisis de la varianza en Python, en inglés
- [William Cochran en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Cochran/) · biografía, con el resumen del artículo de 1934, en inglés
