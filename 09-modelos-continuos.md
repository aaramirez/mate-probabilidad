---
titulo: "Modelos probabilísticos continuos"
curso: "Probabilidad"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelos probabilísticos continuos

*El capítulo 8 armó los modelos discretos a partir de un mecanismo: ensayos, extracciones, conteos. Aquí el mecanismo da magnitudes que varían de forma continua: un instante elegido al azar, el tiempo hasta un suceso que no envejece, la suma de varias esperas, una proporción, el error que suma muchas causas pequeñas. De ahí salen la uniforme, la exponencial, la gamma con la chi-cuadrado como caso particular, la beta, la normal y la Cauchy, que no tiene media. Cada una con su densidad, su función de distribución, sus momentos y, sobre todo, sus parentescos: la exponencial es la única sin memoria, las exponenciales suman gammas, el cociente de gammas da una beta y la integral de Gauss explica la constante de la campana normal. Al final, la cartera recibe el monto de cada reclamo, una gamma de forma 2 y media de 1500 dólares.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) definió la densidad $f_X$ y la función de distribución $F_X$; el [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html), cómo cambia una densidad al transformar la variable; el [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), la esperanza, los momentos y la generatriz de momentos $M_X(t)=E(e^{tX})$, con su teorema de unicidad. Aquí se usan las tres cosas para estudiar los modelos continuos que aparecen una y otra vez, y el mapa que los une. Los modelos discretos son del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html).

## Uniforme continua

> **Imagínalo así.** Una ruleta sin casillas: el puntero se detiene en cualquier ángulo y ningún tramo del borde tiene preferencia. La probabilidad de que caiga en un arco solo depende de lo largo que sea, no de dónde esté.

**Definición 9.1** (uniforme continua). Sean $a<b$. $X$ tiene **distribución uniforme** (*uniform distribution*) en $(a,b)$, $X\sim U(a,b)$, si su densidad es

$$
f_X(x)=\frac{1}{b-a}\,\mathbf 1_{(a,b)}(x),\qquad F_X(x)=\begin{cases}0,&x\le a,\\ \dfrac{x-a}{b-a},&a<x<b,\\ 1,&x\ge b.\end{cases}\tag{9.1}
$$

**Proposición 9.2** (momentos y condicionamiento de la uniforme). Si $X\sim U(a,b)$, entonces $E(X)=\frac{a+b}{2}$, $\operatorname{Var}(X)=\frac{(b-a)^2}{12}$ y $M_X(t)=\frac{e^{tb}-e^{ta}}{t(b-a)}$ para $t\ne0$. Si $a\le c<d\le b$, la ley de $X$ condicionada a $X\in(c,d)$ es $U(c,d)$.

**Demostración · [Proposición 9.2](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-unif-props).** $E(X)=\frac1{b-a}\int_a^bx\,dx=\frac{b^2-a^2}{2(b-a)}=\frac{a+b}2$ y $E(X^2)=\frac{b^3-a^3}{3(b-a)}=\frac{a^2+ab+b^2}3$, así que $\operatorname{Var}(X)=\frac{a^2+ab+b^2}3-\frac{(a+b)^2}4=\frac{(b-a)^2}{12}$. La generatriz es $\frac1{b-a}\int_a^be^{tx}dx$. Para $x\in(c,d)$, $P(X\le x\mid X\in(c,d))=\frac{P(c<X\le x)}{P(c<X<d)}=\frac{(x-c)/(b-a)}{(d-c)/(b-a)}=\frac{x-c}{d-c}$, la función de distribución de $U(c,d)$. $\blacksquare$

∎

*Diagrama: **La uniforme: un rectángulo y una rampa.** A la izquierda, la densidad de $U(a,b)$, un rectángulo de altura $1/(b-a)$, con el tramo $(c,d)$ sombreado: su área, $(d-c)/(b-a)$, es la probabilidad de caer allí, sin importar dónde esté el tramo. A la derecha, la función de distribución: cero hasta $a$, una rampa recta hasta $b$ y uno después.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-1))

La uniforme en $(0,1)$ es la pieza con que se fabrica todo lo demás: si $F$ es continua y estrictamente creciente, $F^{-1}(U)$ tiene distribución $F$, y si $X$ tiene $F$ continua, $F(X)\sim U(0,1)$ (la transformada integral del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html)). Cómo se usa eso para generar variables en la computadora es tema de [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html).

**Ejemplo 9.3** (la hora de un reclamo). Si la hora en que entra un reclamo al centro de atención es $U(0,24)$, la probabilidad de que entre de madrugada, entre las 0 y las 6, es $6/24=0{,}25$, y la de que entre entre las 18 y las 24, también. Sabiendo que entró de noche, después de las 18, la hora es $U(18,24)$, con media 21.

## Exponencial y la falta de memoria, demostrada como caracterización

> **Imagínalo así.** Un foco que no envejece: si lleva cien horas encendido, la probabilidad de que dure diez más es la misma que tenía recién estrenado. Nada en su historia le anuncia el final. Las llamadas que llegan a un centro de atención, las desintegraciones de un átomo y el tiempo hasta el próximo reclamo de una cartera grande se parecen a ese foco.

**Definición 9.4** (exponencial). Sea $\lambda>0$. $X$ tiene **distribución exponencial** (*exponential distribution*) de tasa $\lambda$, $X\sim\text{Exp}(\lambda)$, si

$$
f_X(x)=\lambda e^{-\lambda x}\,\mathbf 1_{[0,\infty)}(x),\qquad F_X(x)=1-e^{-\lambda x},\qquad P(X>x)=e^{-\lambda x}\quad(x\ge0).\tag{9.2}
$$

La tasa $\lambda$ es el número medio de sucesos por unidad de tiempo; su inverso es la espera media. En SciPy, `expon(scale=1/λ)`: la biblioteca pide la escala, no la tasa.

**Proposición 9.5** (momentos de la exponencial). Si $X\sim\text{Exp}(\lambda)$: $E(X^n)=\frac{n!}{\lambda^n}$ para $n\ge1$, $E(X)=\frac1\lambda$, $\operatorname{Var}(X)=\frac1{\lambda^2}$ y $M_X(t)=\frac{\lambda}{\lambda-t}$ para $t<\lambda$.

**Demostración · [Proposición 9.5](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-exp-mom).** $M_X(t)=\int_0^\infty\lambda e^{-(\lambda-t)x}dx=\frac{\lambda}{\lambda-t}$ si $t<\lambda$ (para $t\ge\lambda$ la integral diverge). Para $|t|<\lambda$, $\frac{\lambda}{\lambda-t}=\sum_{n\ge0}\frac{t^n}{\lambda^n}$, y comparando con $M_X(t)=\sum_nE(X^n)\frac{t^n}{n!}$ ([cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)) sale $E(X^n)=n!/\lambda^n$. Con $n=1,2$: $\operatorname{Var}(X)=\frac2{\lambda^2}-\frac1{\lambda^2}$. $\blacksquare$

∎

**Definición 9.6** (falta de memoria). Una variable $X\ge0$ con $P(X>t)>0$ para todo $t\ge 0$ tiene la **propiedad de falta de memoria** (*memoryless property*) si

$$
P(X>s+t\mid X>s)=P(X>t)\qquad\text{para todo } s,t\ge0.\tag{9.3}
$$

La exponencial la cumple: $\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}=e^{-\lambda t}$. Lo notable es que es la única.

**Teorema 9.7** (la exponencial es la única sin memoria). Sea $X\ge0$ una variable con $P(X>0)>0$ y con la propiedad de falta de memoria. Entonces existe $\lambda>0$ con $X\sim\text{Exp}(\lambda)$.

La idea: la falta de memoria dice que la cola $G(t)=P(X>t)$ convierte sumas en productos. Eso la fija en los racionales, y la continuidad por la derecha de $F_X$ la fija en todos los reales.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-caracterizacion).** Sea $G(t)=P(X>t)=1-F_X(t)$. Por el [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html), $G$ es no creciente, continua por la derecha y $G(t)\to0$ cuando $t\to\infty$. Como $\{X>s+t\}\subseteq\{X>s\}$, la propiedad dice

$$
G(s+t)=G(s)\,G(t)\qquad (s,t\ge0).\tag{9.4}
$$

*Paso 1: $G(0)=1$.* Con $s=t=0$, $G(0)=G(0)^2$, y $G(0)=P(X>0)>0$, así que $G(0)=1$.

*Paso 2: racionales.* Por inducción en [(9.4)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-ecuacion-funcional), $G(nt)=G(t)^n$ para todo $n\in\mathbb N$. Sea $c=G(1)$. Con $t=1/n$, $G(1/n)^n=c$, es decir, $G(1/n)=c^{1/n}$, y entonces $G(m/n)=G(1/n)^m=c^{m/n}$ para todo racional $m/n\ge0$.

*Paso 3: $0<c<1$.* Si $c=0$, $G(1/n)=0$ para todo $n$ y, por la continuidad por la derecha, $G(0)=\lim_nG(1/n)=0$, contra el paso 1. Si $c=1$, $G(n)=1$ para todo $n$, contra $G(t)\to0$. Sea $\lambda=-\ln c>0$, de modo que $G(q)=e^{-\lambda q}$ para todo racional $q\ge0$.

*Paso 4: reales.* Dado $t\ge0$, sea $q_k$ una sucesión de racionales que decrece a $t$. Por la continuidad por la derecha, $G(t)=\lim_kG(q_k)=\lim_ke^{-\lambda q_k}=e^{-\lambda t}$. Entonces $F_X(t)=1-e^{-\lambda t}$ para $t\ge0$ y, como $X\ge0$, $F_X(t)=0$ para $t<0$: es la función de distribución de $\text{Exp}(\lambda)$. $\blacksquare$

∎

*Diagrama: **El camino de la demostración.** Cinco cajas en cadena: «falta de memoria», «$G(s+t)=G(s)G(t)$», «$G(m/n)=c^{m/n}$ en los racionales», «$0<c<1$» y «$G(t)=e^{-\lambda t}$ en los reales». Bajo cada flecha, lo que se usa: la definición de probabilidad condicional, la inducción, la continuidad por la derecha con el límite de $G$ en infinito, y otra vez la continuidad por la derecha. Abajo, el caso discreto: en $\{1,2,\dots\}$ el mismo argumento solo llega a los enteros y deja la geométrica del cap. 8.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-3))

El argumento discreto es el mismo y se detiene en el paso 2: en $\{1,2,\dots\}$, $G(n)=c^n$, y la única sin memoria es la geométrica del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html). La exponencial es su versión continua (ejercicio 9.7).

*Diagrama: **La falta de memoria en la gráfica.** A la izquierda, la densidad $\lambda e^{-\lambda x}$ con la cola desde $s$ sombreada en azul claro y la cola desde $s+t$ en azul oscuro. A la derecha, la cola desde $s$ trasladada al origen y dividida entre su área $e^{-\lambda s}$: coincide punto a punto con la densidad original, dibujada punteada. La parte que ya se esperó no cambia la forma de lo que falta.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-2))

Otra forma de decirlo usa la **tasa de falla** (*hazard rate*) $h(t)=f_X(t)/P(X>t)$, la probabilidad instantánea de que el suceso ocurra justo después de $t$ sabiendo que no ha ocurrido. Para la exponencial, $h(t)=\lambda$ constante; una tasa creciente es desgaste, y una decreciente, rodaje (ejercicio 9.3).

**Ejemplo 9.8** (llamadas en un centro de atención). Si la duración de una llamada es exponencial con media de 4 minutos ($\lambda=1/4$), la probabilidad de que dure más de 4 minutos es $e^{-1}=0{,}3679$. Si ya lleva 10 minutos, la de que dure más de 14 es la misma, $0{,}3679$. Este supuesto, junto con llegadas de Poisson, es el que usan las fórmulas de Erlang para dimensionar centros de llamadas; el proceso de Poisson se estudia en [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/temario.html).

> **Laboratorio interactivo: La exponencial sin memoria: mueve el tiempo ya esperado y mira la cola condicional coincidir con la original; cambia a una gamma y mira que no**
>
> Mueve $s$, el tiempo ya esperado, y elige el modelo: $\text{Exp}(1)$, $\text{Gamma}(2,2)$ o $U(0,2)$, los tres con media 1. La gráfica dibuja la cola original $P(X>t)$ y la condicional $P(X>s+t\mid X>s)$, con 100 000 valores simulados con semilla. La lectura compara las dos en $t=1$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-3

## Gamma, la función Γ y la chi-cuadrado como caso particular

**Definición 9.9** (función gamma). Para $\alpha>0$, la **función gamma** (*gamma function*) es

$$
\Gamma(\alpha)=\int_0^\infty x^{\alpha-1}e^{-x}\,dx.\tag{9.5}
$$

La integral converge: cerca de $0$, $x^{\alpha-1}e^{-x}\le x^{\alpha-1}$, integrable si $\alpha>0$; lejos, $x^{\alpha-1}e^{-x}\le Ce^{-x/2}$. Las integrales impropias están en [Cálculo](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html).

**Proposición 9.10** (propiedades de Γ). $\Gamma(1)=1$, $\Gamma(\alpha+1)=\alpha\,\Gamma(\alpha)$ para $\alpha>0$, y por lo tanto $\Gamma(n)=(n-1)!$ para $n\in\mathbb N$.

**Demostración · [Proposición 9.10](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-props).** $\Gamma(1)=\int_0^\infty e^{-x}dx=1$. Integrando por partes en $[\varepsilon,M]$ con $u=x^\alpha$ y $dv=e^{-x}dx$: $\int_\varepsilon^Mx^\alpha e^{-x}dx=\big[-x^\alpha e^{-x}\big]_\varepsilon^M+\alpha\int_\varepsilon^Mx^{\alpha-1}e^{-x}dx$. El corchete tiende a $0$ cuando $\varepsilon\to0$ y $M\to\infty$, porque $\alpha>0$. Queda $\Gamma(\alpha+1)=\alpha\Gamma(\alpha)$, y la inducción da $\Gamma(n)=(n-1)!$. $\blacksquare$

∎

El valor en $\frac12$ necesita la integral de Gauss: $\Gamma(\frac12)=\sqrt\pi$ es el [Corolario 9.20](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-medio), más abajo.

**Definición 9.11** (distribución gamma). Sean $\alpha,\lambda>0$. $X$ tiene **distribución gamma** (*gamma distribution*) de forma $\alpha$ y tasa $\lambda$, $X\sim\text{Gamma}(\alpha,\lambda)$, si

$$
f_X(x)=\frac{\lambda^\alpha}{\Gamma(\alpha)}\,x^{\alpha-1}e^{-\lambda x}\,\mathbf 1_{(0,\infty)}(x).\tag{9.6}
$$

Con el cambio $y=\lambda x$, la integral de [(9.6)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-gamma) es $\Gamma(\alpha)/\Gamma(\alpha)=1$. Con $\alpha=1$ es la exponencial. En SciPy, `gamma(a=α, scale=1/λ)`; en R, `dgamma(x, shape = α, rate = λ)`.

*Diagrama: **La familia gamma con tasa 1.** Cuatro densidades: $\alpha=0{,}5$ (azul, que se dispara en el origen), $\alpha=1$ (naranja, la exponencial, que empieza en 1 y decrece), $\alpha=2$ (verde, que sube desde cero, tiene la moda en 1 y baja) y $\alpha=5$ (negra, más simétrica, con la moda en 4). Al crecer la forma, la densidad se corre a la derecha y se parece cada vez más a una campana: es la suma de más exponenciales.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-4))

**Proposición 9.12** (momentos de la gamma). Si $X\sim\text{Gamma}(\alpha,\lambda)$: $E(X^r)=\dfrac{\Gamma(\alpha+r)}{\Gamma(\alpha)\lambda^r}$ para $r>-\alpha$; $E(X)=\dfrac\alpha\lambda$, $\operatorname{Var}(X)=\dfrac{\alpha}{\lambda^2}$, y $M_X(t)=\Big(\dfrac{\lambda}{\lambda-t}\Big)^\alpha$ para $t<\lambda$. Si $\alpha>1$, la moda es $(\alpha-1)/\lambda$. Además, $cX\sim\text{Gamma}(\alpha,\lambda/c)$ para $c>0$.

**Demostración · [Proposición 9.12](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-mom).** $E(X^r)=\frac{\lambda^\alpha}{\Gamma(\alpha)}\int_0^\infty x^{\alpha+r-1}e^{-\lambda x}dx=\frac{\lambda^\alpha}{\Gamma(\alpha)}\cdot\frac{\Gamma(\alpha+r)}{\lambda^{\alpha+r}}$, con la integral de [(9.6)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-gamma) para la forma $\alpha+r$. Con $r=1$, $\frac{\alpha\Gamma(\alpha)}{\Gamma(\alpha)\lambda}=\frac\alpha\lambda$; con $r=2$, $E(X^2)=\frac{\alpha(\alpha+1)}{\lambda^2}$, y se resta $\frac{\alpha^2}{\lambda^2}$. La generatriz: $\frac{\lambda^\alpha}{\Gamma(\alpha)}\int_0^\infty x^{\alpha-1}e^{-(\lambda-t)x}dx=\frac{\lambda^\alpha}{(\lambda-t)^\alpha}$. Derivando $\ln f_X$, $\frac{\alpha-1}{x}-\lambda=0$ en $x=(\alpha-1)/\lambda$, un máximo. La escala sale del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html): $f_{cX}(y)=\frac1cf_X(y/c)$, que es la densidad gamma con tasa $\lambda/c$. $\blacksquare$

∎

**Teorema 9.13** (suma de gammas independientes). Si $X_1,\dots,X_k$ son independientes y $X_i\sim\text{Gamma}(\alpha_i,\lambda)$, con la misma tasa, entonces $X_1+\dots+X_k\sim\text{Gamma}(\alpha_1+\dots+\alpha_k,\lambda)$. En particular, la suma de $k$ exponenciales independientes de tasa $\lambda$ es $\text{Gamma}(k,\lambda)$.

**Demostración · [Teorema 9.13](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-suma-gammas).** Para variables independientes, la generatriz de la suma es el producto de las generatrices; ese hecho se demuestra en el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html), con la independencia de variables del [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html). Aquí da, para $t<\lambda$, $M_{X_1+\dots+X_k}(t)=\prod_i\big(\frac{\lambda}{\lambda-t}\big)^{\alpha_i}=\big(\frac{\lambda}{\lambda-t}\big)^{\sum\alpha_i}$, la generatriz de $\text{Gamma}(\sum\alpha_i,\lambda)$, finita en un intervalo alrededor de $0$. Por la unicidad de la generatriz de momentos ([cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)), las leyes coinciden. Con $\alpha_i=1$ se tiene la suma de exponenciales. $\blacksquare$

∎

La gamma de forma entera se llama **de Erlang** (*Erlang distribution*), por el ingeniero danés A. K. Erlang, que la usó para el tráfico telefónico: el tiempo hasta la $k$-ésima llamada cuando las esperas entre llamadas son exponenciales independientes.

**Definición 9.14** (chi-cuadrado). Para $k\in\mathbb N$, la **distribución chi-cuadrado** (*chi-squared distribution*) con $k$ grados de libertad es $\chi^2_k=\text{Gamma}(k/2,\,1/2)$:

$$
f(x)=\frac{1}{2^{k/2}\Gamma(k/2)}\,x^{k/2-1}e^{-x/2},\qquad x>0.\tag{9.7}
$$

Por el [Proposición 9.12](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-mom), $E=k$ y $\operatorname{Var}=2k$; por el [Teorema 9.13](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-suma-gammas), $\chi^2_m+\chi^2_n=\chi^2_{m+n}$ si son independientes. Con $k=2$ es $\text{Exp}(1/2)$. Por qué se llama así, como suma de cuadrados de normales, se deduce en el [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html).

### Práctica (en la terminal): Suma de exponenciales contra la gamma, en un gráfico Q-Q

Vas a simular sumas de $k$ exponenciales independientes y comparar sus cuantiles con los de la gamma. Un **gráfico Q-Q** (*quantile-quantile plot*) pone los cuantiles simulados frente a los teóricos: si el modelo es el correcto, los puntos caen sobre la diagonal. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `suma_exponenciales.py` y ejecútalo con `python suma_exponenciales.py`.

```
"""La suma de k exponenciales independientes de tasa lam es una gamma(k, lam): cuantiles simulados frente a teóricos (Q-Q).

Uso: python suma_exponenciales.py
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
lam = 1 / 750          # tasa: una exponencial de media 750 dólares
k = 2                  # cuántas exponenciales se suman
n = 10_000             # cuántas sumas se simulan

# numpy y scipy usan la escala (scale = 1/lam), no la tasa
sumas = rng.exponential(scale=1 / lam, size=(n, k)).sum(axis=1)
p = (np.arange(1, n + 1) - 0.5) / n                       # probabilidades de los cuantiles
simulados = np.sort(sumas)

print(f"media simulada {sumas.mean():8.1f}   teórica {k / lam:8.1f}")
print(f"varianza simulada {sumas.var():11.0f}   teórica {k / lam**2:11.0f}")
print(" prob   simulado   gamma(k)   gamma(k+1)")
for q in (0.10, 0.50, 0.90, 0.95, 0.99):
    i = int(q * n) - 1
    print(f" {q:4.2f}  {simulados[i]:9.1f}  {stats.gamma(k, scale=1 / lam).ppf(q):9.1f}"
          f"  {stats.gamma(k + 1, scale=1 / lam).ppf(q):9.1f}")

fig, ejes = plt.subplots(1, 2, figsize=(10, 4.5))
for ax, kt in zip(ejes, (k, k + 1)):
    teoricos = stats.gamma(kt, scale=1 / lam).ppf(p)
    ax.plot(teoricos, simulados, ".", ms=2)
    tope = max(teoricos[-1], simulados[-1])
    ax.plot([0, tope], [0, tope], "k--", lw=1)
    ax.set_xlabel(f"cuantiles teóricos de gamma({kt}, 1/750)")
    ax.set_ylabel(f"cuantiles de la suma de {k} exponenciales")
    ax.set_title("forma correcta" if kt == k else "forma equivocada: se curva")
plt.tight_layout()
plt.savefig("suma_exponenciales.png", dpi=120)
plt.show()
```

2. Mira la salida y la figura `suma_exponenciales.png`. En esta máquina, la salida fue:

```
media simulada   1508.2   teórica   1500.0
varianza simulada     1124028   teórica     1125000
 prob   simulado   gamma(k)   gamma(k+1)
 0.10      415.9      398.9      826.5
 0.50     1260.1     1258.8     2005.5
 0.90     2944.0     2917.3     3991.7
 0.95     3573.3     3557.9     4721.8
 0.99     4920.3     4978.8     6304.5
```

3. Cambia `k = 2` por `k = 5` y vuelve a correrlo.

**Qué observar:** con la forma correcta, los cuantiles simulados siguen a los de $\text{Gamma}(2,1/750)$ y los puntos del panel izquierdo caen sobre la diagonal, salvo unos pocos en la cola, donde hay pocos datos. Con la forma equivocada, $\text{Gamma}(3,1/750)$, los puntos se curvan por debajo: la suma de dos exponenciales es más chica que la de tres. Con $k=5$ la nube sigue sobre la recta y la forma de la gamma se acerca a una campana. La mediana de la suma de dos, $1258{,}8$, es la del monto de un reclamo de la última sección.

## Beta: proporciones en [0, 1]

> **Imagínalo así.** La fracción de pólizas que reclamarán este año no se conoce, pero no es cualquier número: vive entre 0 y 1, quizá cerca de 0,15, quizá con más dudas hacia arriba. La beta es la familia flexible para describir una cantidad así, encerrada en un intervalo.

**Definición 9.15** (distribución beta). Sean $\alpha,\beta>0$. La **función beta** (*beta function*) es $B(\alpha,\beta)=\int_0^1x^{\alpha-1}(1-x)^{\beta-1}dx$, y $X$ tiene **distribución beta** (*beta distribution*), $X\sim\text{Beta}(\alpha,\beta)$, si

$$
f_X(x)=\frac{x^{\alpha-1}(1-x)^{\beta-1}}{B(\alpha,\beta)}\,\mathbf 1_{(0,1)}(x).\tag{9.8}
$$

**Teorema 9.16** (la beta con la gamma). $B(\alpha,\beta)=\dfrac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)}$.

La idea: el producto $\Gamma(\alpha)\Gamma(\beta)$ es una integral doble en el cuadrante; en coordenadas «total y proporción», $u=x+y$ y $v=x/(x+y)$, se separa en una gamma por una beta.

**Demostración · [Teorema 9.16](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-beta-gamma).** Por el teorema de Tonelli (el integrando es no negativo; ver [Teoría de la medida](https://aaramirez.github.io/medida/10-medida-producto.html)),

$$
\Gamma(\alpha)\Gamma(\beta)=\int_0^\infty\!\!\int_0^\infty x^{\alpha-1}y^{\beta-1}e^{-(x+y)}\,dx\,dy.
$$

El cambio $x=uv$, $y=u(1-v)$, con $u>0$ y $0<v<1$, es una biyección diferenciable del cuadrante abierto en la franja $(0,\infty)\times(0,1)$, con jacobiano $\left|\det\begin{pmatrix}v&u\\1-v&-u\end{pmatrix}\right|=u$ ([Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)). Entonces

$$
\Gamma(\alpha)\Gamma(\beta)=\int_0^\infty\!\!\int_0^1(uv)^{\alpha-1}\big(u(1-v)\big)^{\beta-1}e^{-u}\,u\,dv\,du=\int_0^\infty u^{\alpha+\beta-1}e^{-u}du\int_0^1v^{\alpha-1}(1-v)^{\beta-1}dv,
$$

que es $\Gamma(\alpha+\beta)\,B(\alpha,\beta)$. $\blacksquare$

∎

La misma cuenta dice algo más, que el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) formaliza: si $X\sim\text{Gamma}(\alpha,1)$ e $Y\sim\text{Gamma}(\beta,1)$ son independientes, la proporción $X/(X+Y)$ es $\text{Beta}(\alpha,\beta)$, y es independiente del total $X+Y$.

**Proposición 9.17** (momentos de la beta). Si $X\sim\text{Beta}(\alpha,\beta)$: $E(X^r)=\dfrac{B(\alpha+r,\beta)}{B(\alpha,\beta)}$, $E(X)=\dfrac{\alpha}{\alpha+\beta}$ y $\operatorname{Var}(X)=\dfrac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$.

La demostración es el ejercicio 9.4. La forma depende de si cada parámetro es mayor o menor que 1: con $\alpha=\beta=1$ es la uniforme; con los dos mayores que 1, una campana con moda $\frac{\alpha-1}{\alpha+\beta-2}$; con los dos menores que 1, una U que se dispara en los extremos; y si uno es menor o igual que 1 y el otro no, una J, monótona.

*Diagrama: **Las cuatro formas de la beta.** Cuatro paneles: $\text{Beta}(0{,}5;\,0{,}5)$, una U; $\text{Beta}(2,5)$, una campana asimétrica con la moda en $0{,}2$; $\text{Beta}(1,3)$, una J que baja desde 3 en el origen; y $\text{Beta}(1,1)$, plana. Bajo cada panel, la regla: los dos parámetros menores que 1, los dos mayores, uno a cada lado del 1, los dos iguales a 1.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-5))

> **Laboratorio interactivo: Predice la beta: mueve α y β, apuesta la forma (U, campana, J o plana) y luego mírala**
>
> Elige $\alpha$ y $\beta$ (o pide unos al azar), apuesta la forma con los botones y pulsa «Mostrar». La página dibuja la densidad, dice si acertaste y lleva la cuenta. La lectura da la media, la moda si la hay y la regla que decide la forma.
>
> Tu apuesta:
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-5

**Ejemplo 9.18** (una creencia sobre una proporción). Una analista que cree que la fracción de pólizas con reclamo ronda el 20 % puede describir su duda con $\text{Beta}(2,5)$: moda $0{,}2$, media $2/7=0{,}2857$ y desviación $\sqrt{0{,}02551}=0{,}1597$. La beta es la distribución a priori natural de una proporción; cómo se actualiza con datos es tema de [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html).

## La normal: la integral de Gauss, estandarizar y la tabla

> **Imagínalo así.** El error al pesar un paquete en una balanza suma muchas causas pequeñas: una corriente de aire, la temperatura, cómo se apoyó. Ninguna domina, y entre todas dibujan una campana. El teorema central del límite del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) dice por qué; aquí se arma la campana y se prueba que su área vale 1.

**Teorema 9.19** (integral de Gauss)

$$
\int_{-\infty}^{\infty}e^{-x^2}\,dx=\sqrt\pi,\qquad\text{y por lo tanto}\qquad\int_{-\infty}^{\infty}e^{-x^2/2}\,dx=\sqrt{2\pi}.\tag{9.9}
$$

La idea: el cuadrado de la integral es una integral doble de $e^{-(x^2+y^2)}$, que no depende del ángulo. En un disco se calcula en polares, y el cuadrado queda atrapado entre dos discos.

**Demostración · [Teorema 9.19](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gauss).** La integral converge, porque $e^{-x^2}\le e^{1-2|x|}$. Sea $I_R=\int_{-R}^Re^{-x^2}dx$. Por Fubini en el cuadrado $Q_R=[-R,R]^2$,

$$
I_R^2=\iint_{Q_R}e^{-(x^2+y^2)}\,dx\,dy.
$$

Sea $D_r$ el disco de radio $r$ centrado en el origen. En polares, con jacobiano $r$ ([Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)), $\iint_{D_r}e^{-(x^2+y^2)}dx\,dy=\int_0^{2\pi}\!\!\int_0^re^{-\rho^2}\rho\,d\rho\,d\theta=\pi\big(1-e^{-r^2}\big)$. Como $D_R\subseteq Q_R\subseteq D_{R\sqrt2}$ y el integrando es positivo,

$$
\pi\big(1-e^{-R^2}\big)\le I_R^2\le\pi\big(1-e^{-2R^2}\big).
$$

Las dos cotas tienden a $\pi$ cuando $R\to\infty$, así que $I_R^2\to\pi$ e $\int_{-\infty}^\infty e^{-x^2}dx=\lim_RI_R=\sqrt\pi$. Con $x=u/\sqrt2$ sale la segunda forma. $\blacksquare$

∎

*Diagrama: **El cuadrado entre dos discos.** El cuadrado $Q_R$ de lado $2R$, sombreado según la altura de $e^{-(x^2+y^2)}$, más oscuro en el centro; el disco inscrito $D_R$ en verde y el circunscrito $D_{R\sqrt2}$ en naranja. A la derecha, la cadena de desigualdades $\pi(1-e^{-R^2})\le I_R^2\le\pi(1-e^{-2R^2})$ y su límite, $\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-6))

> **Laboratorio interactivo: La integral de Gauss: mira la demostración con coordenadas polares animada, del cuadrado al disco, hasta el valor √π**
>
> Recorre los pasos con «Siguiente» y mueve $R$, o pulsa «Animar» para que crezca solo. La figura de la izquierda dibuja el integrando, el cuadrado y los dos discos (en el paso de las polares, los anillos de área $2\pi\rho\,d\rho$); la de la derecha, las dos cotas y $I_R^2$ en función de $R$. La lectura da los tres valores y la raíz de $I_R^2$ frente a $\sqrt\pi=1{,}7725$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-4

**Corolario 9.20** (Γ(1/2)). $\Gamma\big(\tfrac12\big)=\sqrt\pi$.

**Demostración · [Corolario 9.20](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-medio).** Con $x=u^2$, $dx=2u\,du$: $\Gamma(\frac12)=\int_0^\infty x^{-1/2}e^{-x}dx=\int_0^\infty\frac{1}{u}e^{-u^2}2u\,du=2\int_0^\infty e^{-u^2}du=\sqrt\pi$, por la simetría del integrando de [(9.9)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-gauss). $\blacksquare$

∎

**Definición 9.21** (normal). Sean $\mu\in\mathbb R$ y $\sigma^2>0$. $X$ tiene **distribución normal** (*normal distribution*) o gaussiana, $X\sim N(\mu,\sigma^2)$, si

$$
f_X(x)=\frac{1}{\sigma\sqrt{2\pi}}\exp\!\Big(-\frac{(x-\mu)^2}{2\sigma^2}\Big),\qquad x\in\mathbb R.\tag{9.10}
$$

La **normal estándar** (*standard normal*) es $N(0,1)$, con densidad $\varphi(z)=e^{-z^2/2}/\sqrt{2\pi}$ y función de distribución $\Phi(z)=\int_{-\infty}^z\varphi(u)\,du$.

Por el [Teorema 9.19](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gauss), la densidad integra 1. El segundo parámetro es la **varianza**, no la desviación: en SciPy, en cambio, `norm(loc=μ, scale=σ)` y en R `pnorm(x, mean = μ, sd = σ)` piden la desviación.

**Proposición 9.22** (estandarizar y momentos). (a) $X\sim N(\mu,\sigma^2)$ si y solo si $Z=(X-\mu)/\sigma\sim N(0,1)$; en general, $aX+b\sim N(a\mu+b,a^2\sigma^2)$ para $a\ne0$. (b) $E(X)=\mu$, $\operatorname{Var}(X)=\sigma^2$ y $M_X(t)=\exp\big(\mu t+\tfrac12\sigma^2t^2\big)$ para todo $t$. (c) $\Phi(-z)=1-\Phi(z)$, y $F_X(x)=\Phi\big(\frac{x-\mu}{\sigma}\big)$.

**Demostración · [Proposición 9.22](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-normal-props).** (a) Por el cambio de variable para $g$ monótona del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html), $Y=aX+b$ tiene densidad $\frac1{|a|}f_X\big(\frac{y-b}{a}\big)$, que es [(9.10)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-normal) con media $a\mu+b$ y desviación $|a|\sigma$. Con $a=1/\sigma$ y $b=-\mu/\sigma$ sale $Z$, y la recíproca es $X=\mu+\sigma Z$. (b) Para $Z$, completando el cuadrado, $tz-\frac{z^2}2=\frac{t^2}2-\frac{(z-t)^2}2$, así que $M_Z(t)=e^{t^2/2}\int\varphi(z-t)\,dz=e^{t^2/2}$. Entonces $M_X(t)=E(e^{t(\mu+\sigma Z)})=e^{\mu t}M_Z(\sigma t)$. Derivando en $0$: $M_Z'(0)=0$ y $M_Z''(0)=1$, así que $E(Z)=0$ y $\operatorname{Var}(Z)=1$, y por linealidad $E(X)=\mu$ y $\operatorname{Var}(X)=\sigma^2$. (c) $\varphi$ es par, y $F_X(x)=P(Z\le\frac{x-\mu}\sigma)$. $\blacksquare$

∎

$\Phi$ no tiene una fórmula con funciones elementales: se calcula con la **función de error** (*error function*), $\Phi(z)=\frac12\big(1+\operatorname{erf}(z/\sqrt2)\big)$, que las bibliotecas evalúan con aproximaciones racionales. Antes de las computadoras se usaba una tabla; estas son las filas que más se consultan:

| $z$ | 1 | 1,645 | 1,96 | 2 | 2,326 | 2,576 | 3 |
|---|---|---|---|---|---|---|---|
| $\Phi(z)$ | 0,8413 | 0,9500 | 0,9750 | 0,9772 | 0,9900 | 0,9950 | 0,9987 |

Con (c), $P(|X-\mu|\le k\sigma)=2\Phi(k)-1$: $0{,}6827$, $0{,}9545$ y $0{,}9973$ para $k=1,2,3$, la regla del 68-95-99,7.

*Diagrama: **Estandarizar: dos reglas para la misma campana.** Una densidad normal con las franjas $|z|\le1$ y $|z|\le2$ sombreadas, rotuladas con $68{,}27\,\%$ y $95{,}45\,\%$. Debajo, dos escalas alineadas: la de $x$, con $\mu-2\sigma,\dots,\mu+2\sigma$, y la de $z$, con $-2,\dots,2$, unidas por $z=(x-\mu)/\sigma$. Toda pregunta sobre $N(\mu,\sigma^2)$ se traduce a la escala de $z$ y se responde con $\Phi$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-7))

**Ejemplo 9.23** (la tabla en una cuenta). Si $X\sim N(1500,\,1060{,}66^2)$, $P(X>3000)=1-\Phi\big(\frac{3000-1500}{1060{,}66}\big)=1-\Phi(1{,}4142)=0{,}0786$. En la última sección se ve que esta normal, con la media y la varianza del monto de un reclamo, se equivoca en la cola.

## Cauchy: una densidad sin media

> **Imagínalo así.** Un faro gira en una isla a un kilómetro de una costa recta y, en un instante al azar, su haz toca la costa. Casi siempre lo hace cerca, pero cuando el haz va casi paralelo a la orilla el punto se va lejísimos. Esos puntos lejanos son tan frecuentes que el promedio de muchos no se asienta nunca.

**Definición 9.24** (Cauchy). Sean $x_0\in\mathbb R$ y $\gamma>0$. $X\sim\text{Cauchy}(x_0,\gamma)$ si

$$
f_X(x)=\frac{1}{\pi\gamma\Big(1+\big(\frac{x-x_0}{\gamma}\big)^2\Big)},\qquad F_X(x)=\frac12+\frac1\pi\arctan\frac{x-x_0}{\gamma}.\tag{9.11}
$$

$x_0$ es la mediana y $x_0\pm\gamma$ son los cuartiles. El faro es la $\text{Cauchy}(0,1)$: si el ángulo $\Theta$ del haz es $U(-\pi/2,\pi/2)$, el punto es $X=\tan\Theta$ y $P(X\le x)=P(\Theta\le\arctan x)=\frac{\arctan x+\pi/2}{\pi}$.

**Proposición 9.25** (la Cauchy no tiene media). Si $X\sim\text{Cauchy}(0,1)$, entonces $E|X|=\infty$: la esperanza de $X$ no existe.

**Demostración · [Proposición 9.25](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-cauchy-sin-media).** $E|X|=2\int_0^\infty\frac{x}{\pi(1+x^2)}dx=\lim_{M\to\infty}\frac{\ln(1+M^2)}{\pi}=\infty$. Por la definición del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), $E(X)$ existe solo si $E|X|<\infty$. $\blacksquare$

∎

No sirve decir que la media es 0 «por simetría»: $\int_{-M}^{M}\frac{x\,dx}{\pi(1+x^2)}=0$, pero $\int_{-M}^{2M}\frac{x\,dx}{\pi(1+x^2)}=\frac{1}{2\pi}\ln\frac{1+4M^2}{1+M^2}\to\frac{\ln2}{\pi}$: el valor depende de cómo se agranden los extremos, y una esperanza no puede depender de eso.

**Teorema 9.26** (el promedio de Cauchy). Si $X_1,\dots,X_n$ son independientes y $\text{Cauchy}(0,1)$, el promedio $\bar X_n=\frac1n\sum_iX_i$ también es $\text{Cauchy}(0,1)$, para todo $n$.

Se demuestra con la función característica, $\varphi_X(t)=e^{-|t|}$, o con la convolución del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html); la característica se estudia en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html). La consecuencia es fuerte: promediar mil datos de Cauchy no da más precisión que mirar uno. La ley de los grandes números del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) pide media finita, y aquí falta.

*Diagrama: **Colas pesadas.** La densidad de $\text{Cauchy}(0,1)$, en naranja, y la de $N(0,1)$, en azul, entre $-6$ y $6$. En el centro la normal es más alta; desde $|x|=3$ hacia afuera, la Cauchy queda muy por encima. Las colas $|x|>3$ de la Cauchy, sombreadas, suman $0{,}2048$; las de la normal, $0{,}0027$. Más allá de $|x|>10$, la Cauchy todavía conserva $0{,}0635$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-8))

> **Laboratorio interactivo: Promedios de Cauchy: sube el número de datos y mira cómo el promedio no se estabiliza nunca**
>
> Mueve $n$ (en escala logarítmica, hasta 100 000) y pulsa «Otra semilla» para repetir el experimento con otros datos. La gráfica dibuja el promedio acumulado $\bar X_m$, para $m\le n$, de datos $\text{Cauchy}(0,1)$ en naranja y $N(0,1)$ en azul. La lectura da los dos promedios, el dato más grande en valor absoluto y la semilla.
>
> El eje horizontal va en escala logarítmica: cada marca multiplica por 10 la cantidad de datos. Los saltos del promedio de Cauchy los provoca un solo dato enorme.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-2

## El mapa de las relaciones entre distribuciones

Los modelos de este capítulo y del anterior no son una lista: forman una red. Cada flecha del mapa es una de cuatro relaciones. Un **caso particular** fija parámetros: $\text{Exp}(\lambda)=\text{Gamma}(1,\lambda)$, $\chi^2_k=\text{Gamma}(k/2,1/2)$, $U(0,1)=\text{Beta}(1,1)$. Una **suma** de independientes: exponenciales dan gamma ([Teorema 9.13](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-suma-gammas)), normales dan normal ([cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)). Una **transformación** de una o varias variables: $-\ln(U)/\lambda\sim\text{Exp}(\lambda)$ ([cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html)), $X/(X+Y)$ con gammas da una beta, $(X-\mu)/\sigma$ da la estándar, $\tan\Theta$ y el cociente de dos normales independientes dan una Cauchy. Un **límite** en un parámetro: la geométrica reescalada tiende a la exponencial (ejercicio 9.7), y la binomial, la Poisson y la gamma estandarizadas tienden a la normal ([cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html)).

*Diagrama: **El mapa de las distribuciones.** Once nodos en tres filas, los discretos con borde punteado: geométrica, exponencial, gamma y chi-cuadrado arriba; uniforme, beta y normal estándar en el medio; binomial, Poisson, normal y Cauchy abajo. Las flechas llevan el color de su tipo: verde para los casos particulares (beta a uniforme, gamma a chi-cuadrado), azul para las sumas (exponencial a gamma, cuadrados de normales a chi-cuadrado), naranja para las transformaciones ($-\ln U/\lambda$, $X/(X+Y)$, estandarizar, $Z_1/Z_2$) y negro punteado para los límites (geométrica a exponencial, binomial a Poisson, binomial, Poisson y gamma a normal).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-9))

**Proposición 9.27** (la gamma y la Poisson se cuentan entre sí). Si $T\sim\text{Gamma}(k,\lambda)$ con $k\in\mathbb N$, entonces para $t>0$

$$
P(T>t)=\sum_{j=0}^{k-1}e^{-\lambda t}\frac{(\lambda t)^j}{j!}=P\big(N\le k-1\big),\qquad N\sim\text{Poi}(\lambda t).\tag{9.12}
$$

La lectura: esperar más de $t$ a la $k$-ésima llegada es lo mismo que contar menos de $k$ llegadas hasta $t$. La demostración, por inducción con integración por partes, es el ejercicio 9.6, y el proceso de Poisson que la explica es de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/temario.html).

> **Laboratorio interactivo: El mapa de las distribuciones: haz clic en una flecha entre dos modelos (suma, límite o caso particular) y mira la relación simulada**
>
> Haz clic en una flecha del mapa (o elígela en la lista) y mueve su parámetro: $k$ en las sumas, $a$ en la beta, $p$ en la geométrica, $\alpha$ en el límite de la gamma. Abajo, 20 000 valores simulados con semilla se dibujan en un histograma sobre la densidad de llegada. La lectura da la media simulada frente a la teórica y la distancia máxima entre la función de distribución empírica y la teórica.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-6

> **Laboratorio interactivo: El explorador de densidades: elige una distribución, mueve sus parámetros y mira la densidad, la distribución y los cuantiles**
>
> Elige un modelo y mueve sus dos parámetros y la probabilidad $u$. Arriba, la densidad con el área $u$ sombreada hasta el cuantil $F^{-1}(u)$ y, si lo pides, un histograma de 10 000 valores simulados con semilla; abajo, la función de distribución con el punto $(F^{-1}(u),u)$. La lectura da la media, la varianza (o que no existen, en la Cauchy), el cuantil y la media simulada.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-1

## El hilo del curso: el monto de un reclamo como gamma

**Observación 9.28** (La cartera). La cartera de 200 pólizas de auto ya tiene el suceso «la póliza tiene siniestro en el mes» ([cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html)), las 30 pólizas con siniestro el año pasado ([cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html)) y el número de siniestros del mes, $N\sim\text{Bin}(200;0{,}02)$ ([cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html)). Le falta el tamaño de cada reclamo. El monto $X$ de un reclamo, en dólares, es $\text{Gamma}(2,\,1/750)$: forma 2, tasa $1/750$, escala 750. El [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) ya lo usó para el pago con deducible; aquí se justifica.

¿Por qué una gamma? Un monto es positivo y asimétrico: muchos reclamos chicos y pocos grandes. La gamma tiene esa forma, y su forma 2 tiene una lectura concreta: es la suma de dos exponenciales independientes de media 750, como si cada reclamo sumara dos partidas, la reparación y la mano de obra, cada una sin memoria. La exponencial sola, con la moda en cero, daría demasiados reclamos minúsculos.

Con [Proposición 9.27](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-poisson-gamma) y $k=2$, la cola tiene fórmula cerrada: $P(X>x)=e^{-x/750}\big(1+\frac{x}{750}\big)$.

**Ejemplo 9.29** (el monto de un reclamo). Por el [Proposición 9.12](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-mom): $E(X)=2\cdot750=1500$, $\operatorname{Var}(X)=2\cdot750^2=1\,125\,000$ y $\sigma_X=1060{,}66$; la moda es $750$. La probabilidad de un reclamo de más de 3000 dólares es $P(X>3000)=e^{-4}(1+4)=0{,}0916$, y la de uno de 500 o menos, la del átomo del pago con deducible, $1-e^{-2/3}\big(1+\frac23\big)=0{,}1443$. Los cuantiles no tienen fórmula: la mediana resuelve $e^{-m/750}(1+m/750)=\frac12$, y numéricamente vale $1258{,}8$; el cuantil 95 % es $3557{,}9$ y el 99 %, $4978{,}8$. En SciPy: `stats.gamma(2, scale=750).ppf([0.5, 0.95, 0.99])`.

*Diagrama: **El monto de un reclamo.** La densidad de $\text{Gamma}(2,1/750)$ entre 0 y 6000 dólares, con marcas verticales en la moda (750), la mediana (1258,8), la media (1500), el cuantil 95 % (3557,9) y el cuantil 99 % (4978,8). La cola desde 3000 está sombreada y rotulada con $0{,}0916$. La moda, la mediana y la media quedan en ese orden, como en toda densidad con cola larga a la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-10))

La forma importa en la cola. Con la misma media de 1500, una exponencial daría $P(X>3000)=e^{-2}=0{,}1353$ y un cuantil 95 % de $4493{,}6$: más reclamos grandes. Una normal con la misma media y varianza daría $0{,}0786$, menos, y además le asignaría probabilidad a los montos negativos. Las tres coinciden en la media y discrepan justo donde se juega la reserva de la aseguradora. El [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) suma los montos del mes para obtener el total de la cartera.

> **En la práctica.** **Los modelos continuos en el software.** Cada modelo de este capítulo está en `scipy.stats` (`uniform`, `expon`, `gamma`, `chi2`, `beta`, `norm`, `cauchy`) con los mismos métodos: `pdf`, `cdf`, `ppf` (el cuantil), `sf` (la cola), `rvs` y `stats`; todos aceptan `loc` y `scale`, por eso la tasa entra como `scale = 1/λ`. `numpy.random.Generator` los simula (`exponential`, `gamma`, `beta`, `standard_normal`, `standard_cauchy`); R los llama `dgamma`, `pgamma`, `qgamma`, `rgamma`, y la calculadora de probabilidad de GeoGebra los dibuja sin instalar nada. En seguros, la gamma es el modelo de severidad de los **modelos lineales generalizados** (*generalized linear models*, GLM) con que se tarifica (familia `Gamma` en statsmodels). En centros de llamadas, la Erlang y la exponencial dimensionan turnos. La beta es la distribución de una tasa de conversión en las pruebas A/B bayesianas, y la Cauchy, con el nombre de perfil de Lorentz, describe el ancho de las líneas de un espectro. En Lean, mathlib tiene `Real.Gamma`, `Real.Gamma_one_half_eq` e `integral_gaussian`.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Si $X\sim U(0,10)$, calcula $E(X)$, $\operatorname{Var}(X)$ y $P(X>7\mid X>4)$.

**Pista.** Usa el [Proposición 9.2](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-unif-props), también para la condicional.

**Solución.** $E(X)=5$, $\operatorname{Var}(X)=100/12=8{,}33$. Condicionada a $X>4$, $X\sim U(4,10)$, así que $P(X>7\mid X>4)=3/6=0{,}5$, distinto de $P(X>3)=0{,}7$: la uniforme sí tiene memoria.

**Ejercicio 9.2** ★☆☆. Con la cartera, calcula la probabilidad de que un reclamo cueste entre 1000 y 2000 dólares.

**Pista.** $F_X(x)=1-e^{-x/750}(1+x/750)$.

**Solución.** $F_X(2000)=1-e^{-8/3}\cdot\frac{11}{3}=0{,}7451$ y $F_X(1000)=1-e^{-4/3}\cdot\frac73=0{,}3849$. La probabilidad es $0{,}3603$.

**Ejercicio 9.3** ★★☆. Sea $X>0$ con densidad continua y tasa de falla $h(t)=f_X(t)/(1-F_X(t))$. Demuestra que $P(X>t)=\exp\big(-\int_0^th(u)\,du\big)$ y deduce que $h$ es constante si y solo si $X$ es exponencial.

**Pista.** $h(t)=-\frac{d}{dt}\ln\big(1-F_X(t)\big)$.

**Solución.** Con $G=1-F_X$, $G'=-f_X$, así que $(\ln G)'=-h$. Integrando de $0$ a $t$ con $G(0)=1$: $\ln G(t)=-\int_0^th$. Si $h\equiv\lambda$, $G(t)=e^{-\lambda t}$; si $X\sim\text{Exp}(\lambda)$, $h=\lambda e^{-\lambda t}/e^{-\lambda t}=\lambda$.

**Ejercicio 9.4** ★★☆. Demuestra el [Proposición 9.17](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-beta-mom).

**Pista.** Escribe $E(X^r)$ como un cociente de funciones beta y usa el [Teorema 9.16](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-beta-gamma) con $\Gamma(\alpha+1)=\alpha\Gamma(\alpha)$.

**Solución.** $E(X^r)=\frac1{B(\alpha,\beta)}\int_0^1x^{\alpha+r-1}(1-x)^{\beta-1}dx=\frac{B(\alpha+r,\beta)}{B(\alpha,\beta)}=\frac{\Gamma(\alpha+r)\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\alpha+\beta+r)}$. Con $r=1$: $\frac{\alpha}{\alpha+\beta}$. Con $r=2$: $\frac{\alpha(\alpha+1)}{(\alpha+\beta)(\alpha+\beta+1)}$, y restando $\frac{\alpha^2}{(\alpha+\beta)^2}$ queda $\frac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$.

**Ejercicio 9.5** ★★☆. Sea $X\sim N(\mu,\sigma^2)$. Demuestra que $P(|X-\mu|\le z\sigma)=2\Phi(z)-1$ y encuentra $c$ con $P(X>\mu+c\sigma)=0{,}05$.

**Pista.** Estandariza y usa $\Phi(-z)=1-\Phi(z)$.

**Solución.** $P(|Z|\le z)=\Phi(z)-\Phi(-z)=2\Phi(z)-1$. $P(Z>c)=0{,}05$ pide $\Phi(c)=0{,}95$: $c=1{,}645$.

**Ejercicio 9.6** ★★★. Demuestra la [Proposición 9.27](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-poisson-gamma).

**Pista.** Inducción en $k$. Integra por partes $\int_t^\infty\frac{\lambda^{k+1}x^ke^{-\lambda x}}{k!}dx$ con $u=x^k$.

**Solución.** Para $k=1$, $P(T>t)=e^{-\lambda t}$. Si vale para $k$, por partes, $\int_t^\infty\frac{\lambda^{k+1}x^k}{k!}e^{-\lambda x}dx=\Big[-\frac{\lambda^kx^k}{k!}e^{-\lambda x}\Big]_t^\infty+\int_t^\infty\frac{\lambda^kx^{k-1}}{(k-1)!}e^{-\lambda x}dx=e^{-\lambda t}\frac{(\lambda t)^k}{k!}+\sum_{j=0}^{k-1}e^{-\lambda t}\frac{(\lambda t)^j}{j!}$.

**Ejercicio 9.7** ★★★. Sea $T_p\sim\text{Geo}(p)$, el número de ensayos hasta el primer éxito. Demuestra que $P(pT_p>t)\to e^{-t}$ para todo $t>0$ cuando $p\to0$: la geométrica reescalada tiende a $\text{Exp}(1)$.

**Pista.** $P(T_p>n)=(1-p)^n$, y $pT_p>t$ equivale a $T_p>\lfloor t/p\rfloor$.

**Solución.** $P(pT_p>t)=(1-p)^{\lfloor t/p\rfloor}=\exp\big(\lfloor t/p\rfloor\ln(1-p)\big)$. Como $t/p-1<\lfloor t/p\rfloor\le t/p$ y $\ln(1-p)=-p+O(p^2)$, el exponente tiende a $-t$.

**Ejercicio 9.8** ★★☆. Demuestra que si $X\sim\text{Cauchy}(0,1)$, entonces $1/X\sim\text{Cauchy}(0,1)$.

**Pista.** Con el faro: si $X=\tan\Theta$, entonces $1/X=\tan(\pi/2-\Theta)$.

**Solución.** Si $\Theta\sim U(-\pi/2,\pi/2)$, $1/\tan\Theta=\tan\Theta'$ con $\Theta'=\pi/2-\Theta$ si $\Theta>0$ y $\Theta'=-\pi/2-\Theta$ si $\Theta<0$. $\Theta'$ es otra vez uniforme en $(-\pi/2,\pi/2)$ (cada mitad va a una mitad, preservando longitudes), así que $1/X$ es Cauchy.

**Ejercicio 9.9** ★★☆. Calcula la mediana del monto de un reclamo con el método de Newton, empezando en $m_0=1500$.

**Pista.** Con $u=m/750$, resuelve $g(u)=e^{-u}(1+u)-\frac12=0$; $g'(u)=-ue^{-u}$.

**Solución.** $u_0=2$: $g=-0{,}0940$, $g'=-0{,}2707$, $u_1=1{,}65274$; $u_2=1{,}67822$; $u_3=1{,}67835$, que ya no cambia en cinco decimales. La mediana es $750\cdot1{,}67835=1258{,}8$.

**Ejercicio 9.10** ★☆☆. Con el [Proposición 9.12](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-mom), calcula la media, la varianza y la moda de $\chi^2_k$.

**Pista.** $\alpha=k/2$, $\lambda=1/2$.

**Solución.** $E=\frac{k/2}{1/2}=k$, $\operatorname{Var}=\frac{k/2}{1/4}=2k$ y, para $k\ge3$, moda $\frac{k/2-1}{1/2}=k-2$; para $k=1,2$ la densidad decrece desde el origen.

## Con la IA

### Prompt para la IA: Elige el modelo conmigo

```
Descríbeme una magnitud continua de la vida real (un tiempo de espera, un monto, una proporción, un error de medición) y pídeme que elija entre uniforme, exponencial, gamma, beta, normal y Cauchy. Después de mi respuesta, pregúntame qué mecanismo justifica la elección y qué propiedad la descartaría, sin darme la respuesta hasta que la intente.
```

### Prompt para la IA: Revisa mi demostración de la falta de memoria

```
Te voy a pasar mi demostración de que la única variable continua sin memoria es la exponencial. Revisa que use la continuidad por la derecha donde hace falta, que descarte $G(1)=0$ y $G(1)=1$, y que pase bien de los racionales a los reales. Señala el primer paso que falte, sin escribir la demostración completa.
```

## La idea clave

La uniforme reparte por longitud; la exponencial es la única espera sin memoria, y la falta de memoria la caracteriza; la gamma suma exponenciales, se normaliza con la función $\Gamma$ y contiene a la chi-cuadrado; la beta describe proporciones y se escribe con gammas; la normal se normaliza con la integral de Gauss y se estandariza para usar $\Phi$; la Cauchy tiene colas tan pesadas que no tiene media, y su promedio no se estabiliza. El monto de un reclamo de la cartera es $\text{Gamma}(2,1/750)$, con media 1500 y una cola que ni la exponencial ni la normal reproducen. **Los modelos continuos forman una familia: la exponencial suma gammas, la gamma da la chi-cuadrado y la normal está en el centro.**

## Pruébate

### Pruébate

- **¿Cuál es la única distribución continua sin memoria?**
  Respuesta: La exponencial; en los enteros positivos, la geométrica.
- **¿Qué gamma es la chi-cuadrado con $k$ grados de libertad?**
  Respuesta: $\text{Gamma}(k/2,\,1/2)$.
- **¿Cuánto vale $\Gamma(5)$ y cuánto $\Gamma(1/2)$?**
  Respuesta: $4!=24$ y $\sqrt\pi$.
- **¿Qué forma tiene $\text{Beta}(0{,}5;\,0{,}5)$?**
  Respuesta: Una U: los dos parámetros son menores que 1.
- **¿Por qué el promedio de datos Cauchy no se estabiliza?**
  Respuesta: Porque la Cauchy no tiene media y el promedio de $n$ datos independientes vuelve a ser $\text{Cauchy}(0,1)$.
- **¿Cuál es la probabilidad de que un reclamo de la cartera pase de 3000 dólares?**
  Respuesta: $e^{-4}\cdot5=0{,}0916$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distribución de Weibull y por qué se usa en confiabilidad cuando la tasa de falla no es constante?
   Pista: busca «Weibull distribution hazard function reliability».
2. ¿Qué dice la fórmula de Stirling para $\Gamma(x)$ y qué tan buena es para $x$ pequeño?
   Pista: busca «Stirling approximation gamma function error».
3. ¿Qué es la distribución lognormal y por qué compite con la gamma como modelo del monto de los siniestros?
   Pista: busca «lognormal vs gamma claim severity».
4. ¿Cómo calculan las bibliotecas numéricas la función de error y la inversa de $\Phi$?
   Pista: busca «Cody rational approximation erf» y «Wichura normal quantile algorithm».
5. ¿Qué es la fórmula de Erlang C y qué supone sobre las llegadas y las duraciones de las llamadas?
   Pista: busca «Erlang C formula call center assumptions».

## Para saber más

### Para saber más

- [Exponential distribution](https://en.wikipedia.org/wiki/Exponential_distribution) · la exponencial, la falta de memoria y sus usos, en inglés
- [Gamma distribution](https://en.wikipedia.org/wiki/Gamma_distribution) · parametrizaciones con forma y tasa o escala, momentos y relaciones, en inglés
- [Gaussian integral](https://en.wikipedia.org/wiki/Gaussian_integral) · varias demostraciones de la integral de Gauss, en inglés
- [Univariate Distribution Relationships](http://www.math.wm.edu/~leemis/chart/UDR/UDR.html) · el mapa interactivo de Leemis con decenas de distribuciones y sus relaciones, en inglés
- [scipy.stats](https://docs.scipy.org/doc/scipy/reference/stats.html) · las distribuciones continuas de SciPy y sus métodos, en inglés
- [Cauchy distribution](https://en.wikipedia.org/wiki/Cauchy_distribution) · la Cauchy, su función característica y por qué no tiene media, en inglés
