---
titulo: "Valor esperado, momentos y funciones generatrices"
curso: "Probabilidad"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Valor esperado, momentos y funciones generatrices

*¿Cuánto paga en promedio la aseguradora por un reclamo? ¿Qué tan lejos de ese promedio puede caer un mes malo? La primera pregunta la responde el **valor esperado**, el centro de masa de la distribución; la segunda, la **varianza** y las desigualdades de Markov y de Chebyshev, que acotan las colas sin conocer la distribución. Este capítulo define la esperanza de una variable y de cualquier función de ella, demuestra sus propiedades y las dos desigualdades, mide la forma con la mediana, la asimetría y la curtosis, y reúne todos los momentos en tres funciones: la generatriz de probabilidades, la de momentos y la característica. Derivar en cero devuelve los momentos, y la función entera devuelve la distribución.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html), la función de distribución describía una variable aleatoria por completo, y en el [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) se aprendió a obtener la de una transformación $g(X)$. Pero casi nunca hace falta la distribución entera: alcanza con unos pocos números que digan dónde está el centro, cuánto se dispersa la variable y qué forma tiene. Este capítulo los define y demuestra cómo se calculan. El más importante, el valor esperado, se puede calcular para $g(X)$ sin conocer la distribución de $g(X)$.

## Valor esperado de una variable y de una función de una variable

> **Imagínalo así.** Pon sobre una regla sin peso unas fichas: en cada valor posible de la variable, una ficha que pesa lo que su probabilidad. El punto donde la regla se equilibra sobre un dedo es el valor esperado. Si alejas una ficha, aunque sea liviana, el punto de equilibrio se corre hacia ella.

**Definición 7.1** (valor esperado). Sea $X$ una variable aleatoria. Si $X$ es discreta con masa $p_X$, su **valor esperado** o **esperanza** (*expected value*, *expectation*) es

$$
E(X)=\sum_x x\,p_X(x),\tag{7.1}
$$

siempre que $\sum_x|x|\,p_X(x)<\infty$. Si $X$ es continua con densidad $f_X$, es $E(X)=\int_{-\infty}^{\infty}x\,f_X(x)\,dx$, siempre que $\int|x|\,f_X(x)\,dx<\infty$. Si la condición falla, se dice que $X$ **no tiene esperanza**. También se llama **media** (*mean*) y se escribe $\mu$ o $\mu_X$.

La condición de convergencia absoluta no es un tecnicismo: sin ella, el valor de la serie dependería del orden de los sumandos. En general, para cualquier variable, $E(X)=\int_\Omega X\,dP$ es la integral de Lebesgue de $X$ respecto de $P$ ([Teoría de la medida, cap. 6](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html)); las dos fórmulas de arriba son sus casos discreto y continuo, y una variable mixta suma la parte de los átomos y la integral de la parte continua.

*Diagrama: **La esperanza como centro de masa.** Arriba, masas $0{,}1$; $0{,}3$; $0{,}4$ y $0{,}2$ en los puntos 0, 1, 2 y 5: la regla se equilibra en $E(X)=0\cdot0{,}1+1\cdot0{,}3+2\cdot0{,}4+5\cdot0{,}2=2{,}1$. Abajo, la masa de $0{,}2$ se mueve de 5 a 8 y el equilibrio pasa a $2{,}7$: la esperanza es sensible a los valores lejanos.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-1))

**Ejemplo 7.2** (tres esperanzas). (a) Un dado equilibrado: $E(X)=\frac16(1+2+\dots+6)=3{,}5$, un valor que el dado nunca muestra.

(b) La indicadora de un suceso: $E(\mathbf 1_A)=1\cdot P(A)+0\cdot P(A^c)=P(A)$. Toda probabilidad es una esperanza.

(c) Una variable sin esperanza: la $\text{Cauchy}(0,1)$, con densidad $f(x)=\frac1{\pi(1+x^2)}$. Como $\int_0^M\frac{x}{\pi(1+x^2)}dx=\frac1{2\pi}\log(1+M^2)\to\infty$, la integral de $|x|f(x)$ diverge. La densidad es simétrica alrededor de 0, pero 0 no es su media: no tiene ninguna.

**Observación 7.3** (La cartera). El monto $X$ de un reclamo de la cartera de 200 pólizas sigue el modelo gamma del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html), $f_X(x)=\lambda^2xe^{-\lambda x}$ para $x>0$, con $\lambda=1/750$ (el [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) lo justifica). Integrando por partes dos veces, $\int_0^\infty x^2e^{-\lambda x}dx=2/\lambda^3$, así que

$$
E(X)=\lambda^2\cdot\frac{2}{\lambda^3}=\frac2\lambda=1500\ \text{dólares}.
$$

El siniestro de una póliza en un mes, la indicadora del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), tiene esperanza $0{,}02$.

> **Laboratorio interactivo: La esperanza como centro de masa: mueve las masas de una variable discreta y mira el punto de equilibrio**
>
> Seis fichas sobre la regla: cinco en los valores 0 a 4 y una sexta que puedes llevar hasta 20. Con los deslizadores cambias el peso de cada ficha (la página las normaliza para que sumen 1) y la posición de la sexta. Mueve también el punto de apoyo: si no está en $E(X)$, la regla se inclina hacia el lado que pesa más. «Equilibrar» lleva el apoyo a $E(X)$. La lectura da $E(X)$, la varianza y el momento $\sum(x-c)p(x)$ respecto del apoyo. Lleva una masa chica muy lejos y mira cuánto se corre el equilibrio.
>
> El momento respecto del apoyo es Σ(x − c)·p(x): positivo si la derecha pesa más. Vale cero exactamente cuando c = E(X).
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-1

Muchas veces interesa la esperanza de una función de $X$: el pago con deducible, el cuadrado de un error, $e^{tX}$. El camino largo es hallar la distribución de $Y=g(X)$ con el [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) y aplicar la definición. El teorema siguiente da un atajo: basta la distribución de $X$.

**Teorema 7.4** (esperanza de una función de X). Sea $g:\mathbb R\to\mathbb R$ medible. Si $X$ es discreta, $E(g(X))=\sum_x g(x)\,p_X(x)$, y si es continua, $E(g(X))=\int g(x)\,f_X(x)\,dx$, siempre que la serie o la integral converja absolutamente.

Se le dice, en broma, la **ley del estadístico inconsciente** (*law of the unconscious statistician*), porque se usa sin pensar que hay algo que demostrar.

**Demostración · [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus).** **Caso discreto.** $Y=g(X)$ es discreta, con $p_Y(y)=\sum_{x:\,g(x)=y}p_X(x)$. Como $\sum_x|g(x)|p_X(x)<\infty$, la serie doble se puede reordenar y agrupar por los valores de $g$:

$$
\sum_x g(x)\,p_X(x)=\sum_y\ \sum_{x:\,g(x)=y}y\,p_X(x)=\sum_y y\,p_Y(y)=E(Y),
$$

y la misma cuenta con $|g|$ da la convergencia absoluta que pide la definición para $Y$.

**Caso continuo con $g$ monótona y derivable, con $g'\ne0$.** Por el [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html), $f_Y(y)=f_X(g^{-1}(y))\,|(g^{-1})'(y)|$ en la imagen de $g$. El cambio de variable $y=g(x)$ en la integral da $\int y\,f_Y(y)\,dy=\int g(x)\,f_X(x)\,dx$.

**Caso general.** $P_X$ es la medida imagen de $P$ por $X$, y el teorema de cambio de variable para medidas imagen dice que $\int_\Omega g(X)\,dP=\int_{\mathbb R}g\,dP_X$; la demostración, que aproxima $g$ por funciones simples, está en [Teoría de la medida, cap. 6](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html). $\blacksquare$

∎

*Diagrama: **Dos caminos hacia $E(g(X))$.** Arriba, el largo: hallar la distribución de $Y=g(X)$, sumando las masas de los $x$ con el mismo valor $g(x)$, y luego promediar $y$. Abajo, el atajo del [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus): promediar $g(x)$ con la distribución de $X$. Ejemplo: el pago con deducible, cuya ley es mixta, tiene esperanza $1026{,}83$ sin que haga falta escribirla.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-2))

**Proposición 7.5** (linealidad y monotonía). Si $X$ e $Y$ tienen esperanza y $a,b\in\mathbb R$: (a) $E(aX+b)=aE(X)+b$; (b) $E(X+Y)=E(X)+E(Y)$; (c) si $X\le Y$, entonces $E(X)\le E(Y)$; (d) $|E(X)|\le E|X|$.

**Demostración · [Proposición 7.5](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lineal).** (a) Por el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus) con $g(x)=ax+b$: $\sum(ax+b)p_X(x)=a\sum x\,p_X(x)+b\sum p_X(x)=aE(X)+b$, y lo mismo con integrales. (b) En el caso discreto, con la masa conjunta $p(x,y)$ del [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html), $\sum_{x,y}(x+y)p(x,y)=\sum_x x\sum_yp(x,y)+\sum_y y\sum_xp(x,y)$, y las sumas interiores son las masas de $X$ y de $Y$; la reordenación vale por la convergencia absoluta. En general, (b), (c) y (d) son la linealidad y la monotonía de la integral de Lebesgue. $\blacksquare$

∎

La linealidad no pide independencia. Por eso el número esperado de siniestros entre 200 pólizas es $200\cdot0{,}02=4$, aunque las pólizas estuvieran correlacionadas.

Para variables no negativas hay una fórmula que usa solo la cola de la distribución.

**Proposición 7.6** (la esperanza como área de la cola). Si $X\ge0$, entonces $E(X)=\int_0^\infty P(X>x)\,dx$ (los dos lados pueden valer $\infty$). Si $X$ toma valores en $\{0,1,2,\dots\}$, $E(X)=\sum_{k\ge1}P(X\ge k)$.

**Demostración · [Proposición 7.6](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-colas).** Para cada $\omega$, $X(\omega)=\int_0^\infty\mathbf 1\{x<X(\omega)\}\,dx$. La función $(x,\omega)\mapsto\mathbf 1\{x<X(\omega)\}$ es no negativa y medible en el producto, así que el teorema de Tonelli ([Teoría de la medida, cap. 10](https://aaramirez.github.io/medida/10-medida-producto.html)) permite intercambiar la esperanza con la integral en $x$:

$$
E(X)=E\int_0^\infty\mathbf 1\{x<X\}\,dx=\int_0^\infty E(\mathbf 1\{X>x\})\,dx=\int_0^\infty P(X>x)\,dx.
$$

Si $X$ es entera, $P(X>x)=P(X\ge k)$ para $x\in[k-1,k)$, y la integral es la suma. $\blacksquare$

∎

**Ejemplo 7.7** (el pago con deducible). El pago $Y=\max(X-500,0)$ del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) cumple $Y>y$ si y solo si $X>500+y$, para $y\ge0$. La cola de la gamma es $P(X>x)=e^{-\lambda x}(1+\lambda x)$, y con la [Proposición 7.6](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-colas)

$$
E(Y)=\int_{500}^\infty e^{-\lambda x}(1+\lambda x)\,dx=\frac{e^{-500\lambda}}{\lambda}\,(2+500\lambda)=750\,e^{-2/3}\cdot\tfrac83=1026{,}83\ \text{dólares}.\tag{7.2}
$$

Con el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus), $\int_{500}^\infty(x-500)f_X(x)\,dx$, sale el mismo número. El deducible le ahorra a la aseguradora $1500-1026{,}83=473{,}17$ dólares por reclamo, el $31{,}5$ %.

*Diagrama: **La esperanza es el área sobre la función de distribución.** La función de distribución $F$ del monto, de 0 a 6000 dólares, y la recta de altura 1. El área entre las dos, $\int_0^\infty(1-F(x))\,dx$, vale $1500$. La parte a la derecha de 500, en naranja, vale $1026{,}83$, la esperanza del pago con deducible; la franja azul de 0 a 500 vale $473{,}17$, lo que ahorra el deducible.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-3))

## Momentos, media y varianza, con sus propiedades

**Definición 7.8** (momentos y varianza). Sea $r>0$. El **momento de orden $r$** (*$r$-th moment*) de $X$ es $E(X^r)$, el **momento absoluto** es $E|X|^r$ y, si $X$ tiene media $\mu$, el **momento centrado** (*central moment*) es $E(X-\mu)^r$. La **varianza** (*variance*) es el momento centrado de orden 2, $\operatorname{Var}(X)=E(X-\mu)^2$, y la **desviación típica** (*standard deviation*) es $\sigma_X=\sqrt{\operatorname{Var}(X)}$, que tiene las unidades de $X$.

**Proposición 7.9** (los momentos menores existen). Si $E|X|^r<\infty$ y $0<s<r$, entonces $E|X|^s<\infty$.

**Demostración · [Proposición 7.9](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-menores).** Si $|x|\le1$, $|x|^s\le1$; si $|x|>1$, $|x|^s\le|x|^r$. Así $|X|^s\le1+|X|^r$, y por la monotonía $E|X|^s\le1+E|X|^r<\infty$. $\blacksquare$

∎

En particular, si $X$ tiene varianza finita, tiene media. El recíproco es falso: la densidad $f(x)=2/x^3$ en $[1,\infty)$ tiene media 2 y $E(X^2)=\int_1^\infty 2/x\,dx=\infty$.

**Proposición 7.10** (propiedades de la varianza). Si $E(X^2)<\infty$ y $\mu=E(X)$: (a) $\operatorname{Var}(X)=E(X^2)-\mu^2$; (b) $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$; (c) $\operatorname{Var}(X)=0$ si y solo si $P(X=\mu)=1$; (d) para todo $c\in\mathbb R$, $E(X-c)^2=\operatorname{Var}(X)+(\mu-c)^2$, que es mínimo en $c=\mu$.

**Demostración · [Proposición 7.10](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-var).** (d) Desarrolla $(X-c)^2=(X-\mu)^2+2(X-\mu)(\mu-c)+(\mu-c)^2$ y toma esperanzas: el término del medio vale $2(\mu-c)E(X-\mu)=0$. (a) es (d) con $c=0$. (b) $aX+b$ tiene media $a\mu+b$, así que $\operatorname{Var}(aX+b)=E(aX-a\mu)^2=a^2\operatorname{Var}(X)$. (c) Si $P(X=\mu)=1$, $(X-\mu)^2=0$ casi seguro y su esperanza es 0. El recíproco sale de la desigualdad de Chebyshev de la sección siguiente: $P(|X-\mu|\ge1/n)\le n^2\operatorname{Var}(X)=0$ para cada $n$, y por la continuidad de la probabilidad del [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html), $P(X\ne\mu)=\lim_nP(|X-\mu|\ge1/n)=0$. $\blacksquare$

∎

*Diagrama: **La media minimiza el error cuadrático.** La parábola $c\mapsto E(N-c)^2$ para el número de siniestros del mes, con media 4 y varianza $3{,}92$. Es la varianza más el cuadrado de la distancia de $c$ a la media: su mínimo está en $c=4$ y vale $3{,}92$. En $c=6{,}5$, la flecha verde mide el exceso, $(4-6{,}5)^2=6{,}25$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-4))

La parte (d) dice que la media es el número que mejor predice a $X$ en error cuadrático medio, y que la varianza es ese error mínimo. El [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html) generaliza la idea: la esperanza condicional es la mejor predicción de $Y$ con la información de $X$.

**Ejemplo 7.11** (varianzas de la cartera). (a) El siniestro de una póliza, indicadora con $p=0{,}02$: $E(\mathbf 1_A^2)=E(\mathbf 1_A)=p$, así que $\operatorname{Var}=p-p^2=p(1-p)=0{,}0196$.

(b) El monto: $E(X^2)=\lambda^2\int_0^\infty x^3e^{-\lambda x}dx=\lambda^2\cdot6/\lambda^4=6\cdot750^2=3\,375\,000$, y $\operatorname{Var}(X)=3\,375\,000-1500^2=1\,125\,000$, con desviación típica $\sigma_X=1060{,}66$ dólares.

(c) El pago con deducible: con el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus), $E(Y^2)=\int_{500}^\infty(x-500)^2f_X(x)\,dx=2\,117\,846$, así que $\operatorname{Var}(Y)=2\,117\,846-1026{,}83^2=1\,063\,457$ y $\sigma_Y=1031{,}24$. El deducible baja la media un 31,5 %, pero la desviación típica solo un 2,8 %: quita los reclamos chicos, no la incertidumbre de los grandes.

Una desigualdad más compara una función convexa de la media con la media de la función. La usa el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html).

**Proposición 7.12** (desigualdad de Jensen). Si $\phi:\mathbb R\to\mathbb R$ es convexa y $X$ y $\phi(X)$ tienen esperanza, entonces $\phi(E(X))\le E(\phi(X))$.

**Demostración · [Proposición 7.12](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-jensen).** Sea $\mu=E(X)$. Una función convexa tiene en cada punto una recta de apoyo: existe $m$ con $\phi(x)\ge\phi(\mu)+m(x-\mu)$ para todo $x$ (sirve cualquier $m$ entre las derivadas laterales en $\mu$). Con $x=X$ y tomando esperanzas, $E(\phi(X))\ge\phi(\mu)+m\,E(X-\mu)=\phi(\mu)$. $\blacksquare$

∎

Con $\phi(x)=x^2$ sale de nuevo $E(X^2)\ge(E X)^2$, que es $\operatorname{Var}(X)\ge0$.

## Las desigualdades de Markov y de Chebyshev, demostradas

Conocer la media y la varianza ya dice algo sobre las colas, sin saber nada más de la distribución.

**Teorema 7.13** (desigualdad de Markov). Si $X\ge0$ y $a>0$, entonces $P(X\ge a)\le\dfrac{E(X)}{a}$.

La idea: la variable $a\,\mathbf 1\{X\ge a\}$ vale $a$ donde $X\ge a$ y 0 en el resto, así que nunca supera a $X$.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-markov).** Como $X\ge0$, en todo $\omega$ se cumple $a\,\mathbf 1\{X\ge a\}\le X$: si $X\ge a$, el lado izquierdo es $a\le X$, y si no, es $0\le X$. Por la monotonía y por el [Ejemplo 7.2](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-ej-primeros) (b), $a\,P(X\ge a)=E(a\,\mathbf 1\{X\ge a\})\le E(X)$. $\blacksquare$

∎

La cota se alcanza: si $X$ vale $a$ con probabilidad $q$ y 0 con probabilidad $1-q$, entonces $E(X)/a=q=P(X\ge a)$. Es la única manera, porque la igualdad pide $a\,\mathbf 1\{X\ge a\}=X$ casi seguro.

**Corolario 7.14** (desigualdad de Chebyshev). Si $X$ tiene media $\mu$ y varianza $\sigma^2$ finitas, para todo $\varepsilon>0$

$$
P(|X-\mu|\ge\varepsilon)\le\frac{\sigma^2}{\varepsilon^2},\qquad\text{y con }\varepsilon=k\sigma:\quad P(|X-\mu|\ge k\sigma)\le\frac1{k^2}.\tag{7.3}
$$

**Demostración · [Corolario 7.14](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-chebyshev).** $|X-\mu|\ge\varepsilon$ equivale a $(X-\mu)^2\ge\varepsilon^2$. Aplica el [Teorema 7.13](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-markov) a la variable no negativa $(X-\mu)^2$ con $a=\varepsilon^2$: $P\bigl((X-\mu)^2\ge\varepsilon^2\bigr)\le E(X-\mu)^2/\varepsilon^2=\sigma^2/\varepsilon^2$. $\blacksquare$

∎

El mismo argumento con $|X|^r$ da $P(|X|\ge a)\le E|X|^r/a^r$, y con $e^{tX}$, la cota de Chernoff de la sección de la generatriz de momentos.

*Diagrama: **Las dos desigualdades puntuales de las demostraciones.** A la izquierda, la recta $y=x$ y el escalón $a\,\mathbf 1\{x\ge a\}$ con $a=3$: el escalón queda siempre debajo, y al tomar esperanzas sale Markov. A la derecha, la parábola $(x-\mu)^2$ y el escalón $\varepsilon^2\,\mathbf 1\{|x-\mu|\ge\varepsilon\}$: sale Chebyshev.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-5))

**Ejemplo 7.15** (las cotas frente a la cartera). (a) Markov para el monto: $P(X\ge3000)\le1500/3000=0{,}5$, cuando la probabilidad exacta es $0{,}0916$. La cota no sabe que la gamma tiene cola exponencial.

(b) Chebyshev para el número de siniestros $N$, con media 4 y varianza $3{,}92$ ([cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html)): con $k=2$, $2\sigma=3{,}96$, y $|N-4|\ge3{,}96$ quiere decir $N=0$ o $N\ge8$. La cota da $0{,}25$; la binomial, $0{,}0176+0{,}0493=0{,}0669$.

(c) Para el monto con $k=2$, $P(|X-1500|\ge2121{,}32)=P(X\ge3621{,}32)=0{,}0466$, contra la cota $0{,}25$.

Chebyshev también se alcanza: si $X$ vale $\mu\pm k\sigma$ con probabilidad $\frac1{2k^2}$ cada uno y $\mu$ con probabilidad $1-\frac1{k^2}$, su varianza es $\sigma^2$ y $P(|X-\mu|\ge k\sigma)=1/k^2$. Por eso la cota no se puede mejorar sin saber más de la distribución. Su valor está en que vale siempre: el [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) la usa para demostrar la ley débil de los grandes números, y con ella una moneda necesita $n=2000$ lanzamientos para que la frecuencia esté a menos de $0{,}05$ de $1/2$ con probabilidad $0{,}95$.

*Diagrama: **La cota de Chebyshev frente a la realidad, con $k=2$.** Barras de $P(|X-\mu|\ge2\sigma)$: la cota $0{,}25$, la variable de tres puntos que la alcanza, el número de siniestros ($0{,}0669$), la exponencial ($0{,}0498$), el monto gamma ($0{,}0466$), la normal ($0{,}0455$) y la uniforme ($0$, porque nunca se aleja $2\sigma=1{,}15$ veces su semiancho).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-6))

> **Laboratorio interactivo: Chebyshev: elige una distribución y k, y compara la cota con la probabilidad real de alejarse k desviaciones**
>
> Elige el modelo (normal, uniforme, exponencial, el monto gamma de la cartera, el número de siniestros o la variable de tres puntos) y mueve $k$. Arriba, la densidad o la masa con las colas $|x-\mu|\ge k\sigma$ sombreadas y el histograma de 20 000 simulaciones con semilla 2026; abajo, la curva de la cota $1/k^2$ y la de la probabilidad exacta en función de $k$. La lectura compara la cota, el valor exacto y la frecuencia simulada. «Otra semilla» repite la simulación.
>
> Las colas sombreadas son los x con |x − μ| ≥ kσ. La cota de Chebyshev, 1/k², vale para todas las distribuciones con varianza finita.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-2

> **Laboratorio interactivo: Markov frente a la realidad: elige una variable no negativa y a, compara la cota E(X)/a con P(X ≥ a) y busca la variable que hace exacta la cota**
>
> Elige la variable (exponencial, el monto gamma, uniforme en $[0,2\mu]$, Poisson o la de dos puntos $\{0,a_0\}$) y mueve $a$. La gráfica muestra la cola $P(X\ge a)$ y la hipérbola $E(X)/a$, que siempre queda encima. La lectura da el cociente entre la cota y el valor real. Con la variable de dos puntos, lleva $a$ hasta $a_0$: la cota se vuelve igualdad.
>
> La desigualdad de Markov dice que la curva verde nunca supera a la naranja. Solo una variable que toma los valores 0 y a la toca en a.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-3

## Otras características: mediana, moda, cuantiles, asimetría y curtosis

La media no es la única manera de decir dónde está el centro, ni la varianza la única de medir la forma.

**Definición 7.16** (mediana, moda, asimetría y curtosis). Una **mediana** (*median*) de $X$ es un $m$ con $P(X\le m)\ge\frac12$ y $P(X\ge m)\ge\frac12$; el cuantil $F^{-1}(1/2)$ del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) es una. Una **moda** (*mode*) es un punto donde la masa o la densidad alcanza su máximo. Si $E|X|^3<\infty$, el **coeficiente de asimetría** (*skewness*) es $\gamma_1=E(X-\mu)^3/\sigma^3$, y si $E(X^4)<\infty$, la **curtosis** (*kurtosis*) es $\beta_2=E(X-\mu)^4/\sigma^4$; el **exceso de curtosis** es $\beta_2-3$.

Los dos coeficientes no tienen unidades y no cambian si $X$ se reemplaza por $aX+b$ con $a>0$. Una distribución simétrica alrededor de $\mu$ tiene $\gamma_1=0$; una con cola larga a la derecha, $\gamma_1>0$. La normal tiene curtosis 3, y por eso se mide el exceso respecto de ella: una curtosis grande indica colas pesadas y valores extremos más frecuentes. Así como la media minimiza $E(X-c)^2$, la mediana minimiza $E|X-c|$ (lo demuestra el [Ejercicio 7.7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-ejr-mediana)), y por eso la mediana resiste mejor a los valores extremos.

**Ejemplo 7.17** (la forma de la cartera). (a) El monto gamma tiene la moda donde la densidad $\lambda^2xe^{-\lambda x}$ es máxima: su derivada se anula en $x=1/\lambda=750$. La mediana, que resuelve $F(m)=1/2$ numéricamente, es $1258{,}8$, y la media, $1500$. El orden moda < mediana < media es el típico de una cola a la derecha, aunque no es un teorema. Con los momentos de la práctica de este capítulo, $\gamma_1=\sqrt2=1{,}414$ y $\beta_2=6$. Los cuantiles del 95 % y el 99 % son $3557{,}9$ y $4978{,}8$ dólares.

(b) El número de siniestros $N$ tiene media 4, mediana 4 ($P(N\le3)=0{,}4315$ y $P(N\le4)=0{,}6288$) y moda 4 (las masas en 3 y en 4 son $0{,}1963$ y $0{,}1973$). Es casi simétrico: $\gamma_1=0{,}485$ y exceso de curtosis $0{,}225$. Su cuantil del 95 % es 7.

*Diagrama: **Centro y cola del monto de un reclamo.** La densidad gamma de 0 a 6000 dólares con tres marcas: la moda en 750, la mediana en $1258{,}8$ y la media en $1500$. La cola por encima del cuantil del 95 %, $3557{,}9$, está sombreada y tiene área $0{,}05$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-7))

*Diagrama: **Asimetría y curtosis.** Tres paneles. Simétrica: la normal, con asimetría 0 y curtosis 3. Sesgo a la derecha: una gamma de forma 2, con asimetría $1{,}41$. Colas pesadas: la Laplace frente a la normal con la misma varianza; la Laplace es más alta en el centro y más gruesa en las colas, con curtosis 6.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-8))

> **Laboratorio interactivo: Arrastra la cola: deforma una distribución y mira moverse la media, la mediana y la moda junto con la asimetría y la curtosis**
>
> Una distribución discreta en $0,1,\dots,40$: una gamma discretizada con la forma que elijas, más una pequeña masa de contaminación que puedes alejar y engordar. Mueve la forma, el peso y la posición de la contaminación. Las tres marcas, media, mediana y moda, se mueven a ritmos muy distintos, y la lectura da $\gamma_1$ y el exceso de curtosis. Una masa de 2 % lejos mueve la media varias unidades y casi no mueve la mediana.
>
> La base es una gamma de forma α y escala 1,5 discretizada en 0, 1, …, 40. La contaminación pone una masa extra en un solo punto lejano, como un reclamo extraordinario.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-4

## La función generatriz de probabilidades para variables con valores enteros

Para una variable que cuenta, como el número de siniestros, hay una manera de guardar toda la masa en una sola función.

**Definición 7.18** (función generatriz de probabilidades). Si $X$ toma valores en $\{0,1,2,\dots\}$ con masas $p_k=P(X=k)$, su **función generatriz de probabilidades** (*probability generating function*) es

$$
G_X(s)=E(s^X)=\sum_{k=0}^\infty p_k\,s^k,\qquad |s|\le1.\tag{7.4}
$$

Es la función generadora de la sucesión $(p_k)$ que se estudia como serie formal en [Matemáticas discretas, cap. 5](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html); aquí, además, converge.

**Proposición 7.19** (propiedades de la generatriz de probabilidades). (a) La serie converge absolutamente para $|s|\le1$, $G_X(1)=1$ y $G_X(0)=p_0$.

(b) $p_k=G_X^{(k)}(0)/k!$: la generatriz determina la distribución.

(c) $E(X)=G_X'(1^-)=\lim_{s\uparrow1}G_X'(s)$, y en general $E[X(X-1)\cdots(X-k+1)]=G_X^{(k)}(1^-)$, finitos o no. Si $E(X^2)<\infty$, $\operatorname{Var}(X)=G_X''(1)+G_X'(1)-G_X'(1)^2$.

(d) Si $X$ e $Y$ son independientes, $G_{X+Y}=G_X\,G_Y$.

**Demostración · [Proposición 7.19](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-prop-fgp).** (a) $\sum|p_ks^k|\le\sum p_k=1$. (b) Una serie de potencias con radio de convergencia al menos 1 se deriva término a término en $|s|<1$ ([Sucesiones y series, cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html)), y su coeficiente $k$ es la derivada $k$-ésima en 0 dividida por $k!$. (c) Para $0\le s<1$, $G_X'(s)=\sum_kk\,p_ks^{k-1}$. Los términos son no negativos y crecen con $s$, así que por el teorema de convergencia monótona aplicado a la serie la suma tiende, cuando $s\uparrow1$, a $\sum_kk\,p_k=E(X)$. Con la derivada $k$-ésima, los coeficientes son $j(j-1)\cdots(j-k+1)p_j$. Para la varianza, $E(X^2)=E[X(X-1)]+E(X)=G''(1)+G'(1)$. (d) Con independencia, $P(X+Y=n)=\sum_{k=0}^nP(X=k)P(Y=n-k)$, que es el coeficiente de $s^n$ en el producto de Cauchy de las dos series, absolutamente convergentes. $\blacksquare$

∎

**Ejemplo 7.20** (la generatriz del número de siniestros). Cada póliza aporta una indicadora con $G(s)=0{,}98+0{,}02s$. Con pólizas independientes, por (d), el número de siniestros tiene $G_N(s)=(0{,}98+0{,}02s)^{200}$. Entonces $G_N(0)=0{,}98^{200}=0{,}0176$ es la probabilidad de un mes sin siniestros, $G_N'(1)=200\cdot0{,}02=4$ y $G_N''(1)=200\cdot199\cdot0{,}02^2=15{,}92$, así que $\operatorname{Var}(N)=15{,}92+4-16=3{,}92$. El [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) reconoce aquí la binomial y calcula la generatriz de cada modelo.

*Diagrama: **La generatriz del número de siniestros.** La curva $G_N(s)=(0{,}98+0{,}02s)^{200}$ en $[0,1]$: arranca en $G_N(0)=0{,}0176$, la probabilidad de cero siniestros, y llega a $G_N(1)=1$. La recta tangente en $s=1$ tiene pendiente $G_N'(1)=4$, la media. La curvatura en 1 guarda el segundo momento factorial.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-9))

> **Laboratorio interactivo: La generatriz de probabilidades: escribe G(s) y mira sus coeficientes convertirse en las barras de la masa y su derivada en s = 1 dar la media**
>
> Elige una generatriz de la lista (Bernoulli, el número de siniestros, la Poisson, la geométrica) o escribe los coeficientes de un polinomio separados por espacios, como `0.1 0.2 0.3 0.4`, que la página normaliza. A la izquierda, la curva $G(s)$ con su tangente en el punto $s$; a la derecha, las barras $p_k=G^{(k)}(0)/k!$, que la página extrae de $G$ evaluándola en la circunferencia $|s|=1$, sin mirar la masa del modelo. Mueve el punto $s$ hasta 1: la pendiente de la tangente se vuelve la media, y la lectura da también la varianza con el momento factorial.
>
> La página extrae cada p_k = G⁽ᵏ⁾(0)/k! evaluando G en 128 puntos de la circunferencia |s| = 1 (la fórmula integral de Cauchy, discretizada): no usa la masa del modelo.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-5

## La función generatriz de momentos: propiedades y unicidad

Para variables que no son enteras se reemplaza $s$ por $e^t$.

**Definición 7.21** (función generatriz de momentos). La **función generatriz de momentos** (*moment generating function*) de $X$ es $M_X(t)=E(e^{tX})$, para los $t$ en que la esperanza es finita. Siempre $M_X(0)=1$. Se dice que **$X$ tiene generatriz de momentos** si $M_X$ es finita en un intervalo $(-h,h)$ con $h>0$.

**Teorema 7.22** (la generatriz de momentos da todos los momentos). Si $M_X$ es finita en $(-h,h)$, entonces $X$ tiene momentos de todos los órdenes y, para $|t|<h$,

$$
M_X(t)=\sum_{k=0}^\infty\frac{E(X^k)}{k!}\,t^k,\qquad\text{así que}\qquad M_X^{(k)}(0)=E(X^k).\tag{7.5}
$$

La idea: $e^{tX}=\sum(tX)^k/k!$, y la hipótesis permite intercambiar la esperanza con la suma.

**Demostración · [Teorema 7.22](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-fgm-momentos).** Sea $|t|<h$. Como $e^{|tx|}\le e^{tx}+e^{-tx}$, se tiene $E(e^{|t||X|})\le M_X(t)+M_X(-t)<\infty$. Para cada $k$, $\frac{|t|^k|x|^k}{k!}\le e^{|t||x|}$, así que $E|X|^k\le k!\,|t|^{-k}E(e^{|t||X|})<\infty$ si $t\ne0$: todos los momentos son finitos. Las sumas parciales de $\sum_k(tX)^k/k!$ convergen a $e^{tX}$ y están acotadas en valor absoluto por $e^{|t||X|}$, que es integrable. Por el teorema de convergencia dominada ([Teoría de la medida, cap. 7](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html)), $M_X(t)=E\sum_k\frac{(tX)^k}{k!}=\sum_k\frac{t^kE(X^k)}{k!}$. Una serie de potencias que converge en $(-h,h)$ tiene como coeficiente $k$ a su derivada $k$-ésima en 0 dividida por $k!$, de donde $M_X^{(k)}(0)=E(X^k)$. $\blacksquare$

∎

**Proposición 7.23** (cambio de escala y sumas). (a) $M_{aX+b}(t)=e^{bt}M_X(at)$. (b) Si $X$ e $Y$ son independientes, $M_{X+Y}(t)=M_X(t)\,M_Y(t)$ donde las dos son finitas.

(a) es $E(e^{t(aX+b)})=e^{bt}E(e^{(at)X})$. (b) pide que $e^{tX}$ y $e^{tY}$ sean independientes y que la esperanza de un producto de independientes sea el producto de esperanzas, lo que demuestra el [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html); el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) lo usa para reconocer sumas.

Lo que hace útil a la generatriz es que no solo da los momentos: determina la distribución.

**Teorema 7.24** (unicidad de la generatriz de momentos). Si $M_X(t)=M_Y(t)$ para todo $t$ en un intervalo $(-h,h)$ con $h>0$, entonces $X$ e $Y$ tienen la misma distribución: $F_X=F_Y$.

La demostración no se hace aquí. La idea es que $M_X$, finita en $(-h,h)$, se extiende a una función analítica en la franja $|\operatorname{Re}z|<h$ del plano complejo, y que su valor en el eje imaginario es la función característica de la sección siguiente; dos funciones analíticas que coinciden en un intervalo coinciden en toda la franja, y la **fórmula de inversión** recupera $F$ a partir de la característica. Las dos piezas están en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html).

**Ejemplo 7.25** (la generatriz del monto). Para la gamma de forma $\alpha$ y tasa $\lambda$, si $t<\lambda$,

$$
M_X(t)=\int_0^\infty e^{tx}\frac{\lambda^\alpha x^{\alpha-1}e^{-\lambda x}}{\Gamma(\alpha)}dx=\frac{\lambda^\alpha}{(\lambda-t)^\alpha}\int_0^\infty\frac{(\lambda-t)^\alpha x^{\alpha-1}e^{-(\lambda-t)x}}{\Gamma(\alpha)}dx=\Bigl(\frac{\lambda}{\lambda-t}\Bigr)^{\alpha},
$$

porque la última integral es la de una densidad gamma con tasa $\lambda-t$; si $t\ge\lambda$, la integral diverge. Para el monto, $M_X(t)=(1-750t)^{-2}$ si $t<1/750$. Derivando, $M_X'(0)=2\cdot750=1500$ y $M_X''(0)=2\cdot3\cdot750^2=3\,375\,000$, los momentos del [Ejemplo 7.11](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-ej-varianzas).

No toda variable tiene generatriz de momentos: la Cauchy no tiene ni media, y la **lognormal** (*lognormal*), $e^Z$ con $Z$ normal, tiene todos sus momentos y sin embargo $E(e^{te^Z})=\infty$ para todo $t>0$.

Con Markov aplicado a $e^{tX}$ sale una cota que decae mucho más rápido que las de la sección anterior.

**Corolario 7.26** (cota de Chernoff). Para todo $a$ y todo $t>0$ con $M_X(t)<\infty$, $P(X\ge a)\le e^{-ta}M_X(t)$; por lo tanto $P(X\ge a)\le\inf_{t>0}e^{-ta}M_X(t)$.

Para el monto con $a=6000$, el mínimo está en $t=1/1000$ y la cota vale $16e^{-6}=0{,}0397$, contra $0{,}25$ de Markov y $0{,}0030$ exacto. Con $a=3000$ la cota, $4e^{-2}=0{,}541$, pierde contra Markov: Chernoff gana en la cola lejana.

> **Laboratorio interactivo: Calculadora de momentos: deriva M(t) en cero paso a paso para varios modelos y mira salir la media y la varianza**
>
> Elige el modelo (Bernoulli, Poisson, exponencial, el monto gamma, normal o uniforme) y sus parámetros. La gráfica muestra $M(t)$ cerca de 0, su recta tangente y su parábola de Taylor. Pulsa «Siguiente paso»: la página escribe $M(0)=1$, luego $M'(0)=E(X)$, luego $M''(0)=E(X^2)$ y por último $\operatorname{Var}(X)=M''(0)-M'(0)^2$, y compara cada derivada numérica con la fórmula del modelo.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-6

### Práctica (en la terminal): La generatriz de momentos del monto con SymPy

Vas a calcular con SymPy la generatriz de momentos de la gamma de la cartera, derivarla en cero y comparar con SciPy. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `fgm_gamma.py` dentro de `probabilidad`. SciPy usa la escala $1/\lambda$: `gamma(2, scale=750)`.

```
"""Generatriz de momentos de la gamma del monto de un reclamo (forma 2, tasa 1/750) con SymPy.

Uso: python fgm_gamma.py
"""
import sympy as sp
from scipy import stats
import numpy as np
import matplotlib.pyplot as plt

t, x = sp.symbols("t x", real=True)
alfa, lam = sp.Integer(2), sp.Rational(1, 750)          # forma y tasa
f = lam**alfa * x**(alfa - 1) * sp.exp(-lam * x) / sp.gamma(alfa)

# M(t) = E(e^{tX}) = integral de e^{tx} f(x); converge solo si t < lam
M = sp.simplify(sp.integrate(sp.exp(t * x) * f, (x, 0, sp.oo), conds="none"))
print("M(t) =", M)

momentos = [sp.simplify(sp.diff(M, t, k).subs(t, 0)) for k in range(1, 5)]
for k, m in enumerate(momentos, 1):
    print(f"E(X^{k}) = M^({k})(0) = {m}")

media = momentos[0]
varianza = sp.simplify(momentos[1] - media**2)
asimetria = sp.simplify((momentos[2] - 3 * media * momentos[1] + 2 * media**3) / varianza**sp.Rational(3, 2))
print("media =", media, "  varianza =", varianza, "  asimetría =", asimetria, "=", float(asimetria))

# SciPy usa la escala 1/lam: gamma(2, scale=750)
m, v, s = stats.gamma(2, scale=750).stats(moments="mvs")
print("SciPy: media =", float(m), "  varianza =", float(v), "  asimetría =", round(float(s), 4))

# M(t) cerca de 0 con su recta tangente (pendiente E X) y su parábola de Taylor
Mf = sp.lambdify(t, M, "numpy")
ts = np.linspace(-1 / 750, 0.6 / 750, 300)
plt.figure(figsize=(7, 4.2))
plt.plot(ts * 750, Mf(ts), label="M(t)")
plt.plot(ts * 750, 1 + float(media) * ts, "--", label="1 + E(X) t")
plt.plot(ts * 750, 1 + float(media) * ts + float(momentos[1]) * ts**2 / 2, ":", label="+ E(X²) t²/2")
plt.xlabel("750 t")
plt.ylabel("M(t)")
plt.title("Generatriz de momentos de la gamma(2, 1/750)")
plt.legend()
plt.tight_layout()
plt.savefig("fgm_gamma.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python fgm_gamma.py
```

3. Mira la terminal y la figura `fgm_gamma.png`.

**Qué observar:** SymPy devuelve $M(t)=(750t-1)^{-2}$, que es $(1-750t)^{-2}$, y sus derivadas en cero dan $E(X)=1500$, $E(X^2)=3\,375\,000$, $E(X^3)=10\,125\,000\,000$ y $E(X^4)=37\,968\,750\,000\,000$. La varianza, $1\,125\,000$, y la asimetría, $\sqrt2$, coinciden con las de `scipy.stats`. En la figura, la recta y la parábola se pegan a $M(t)$ cerca de $t=0$: cada derivada en cero es un momento.

## La función característica: definición y primeras propiedades

La generatriz de momentos puede no existir. Con un exponente imaginario, la esperanza existe siempre.

**Definición 7.27** (función característica). La **función característica** (*characteristic function*) de $X$ es $\varphi_X(t)=E(e^{itX})=E(\cos tX)+i\,E(\operatorname{sen}tX)$, para $t\in\mathbb R$.

**Proposición 7.28** (primeras propiedades). (a) $\varphi_X(t)$ existe para todo $t$, $|\varphi_X(t)|\le1$ y $\varphi_X(0)=1$. (b) $\varphi_X(-t)=\overline{\varphi_X(t)}$. (c) $\varphi_X$ es uniformemente continua en $\mathbb R$. (d) $\varphi_{aX+b}(t)=e^{ibt}\varphi_X(at)$. (e) Si $M_X$ es finita en $(-h,h)$, $\varphi_X(t)=M_X(it)$ en el sentido de la extensión analítica; si $X$ es entera, $\varphi_X(t)=G_X(e^{it})$.

**Demostración · [Proposición 7.28](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-prop-caract).** (a) $|e^{itx}|=1$, así que coseno y seno son acotados, sus esperanzas existen y $|\varphi_X(t)|\le E|e^{itX}|=1$ por la [Proposición 7.5](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lineal) (d), que vale también para variables complejas. (b) $e^{-itx}$ es el conjugado de $e^{itx}$, y la esperanza conmuta con la conjugación. (c) $|\varphi_X(t+u)-\varphi_X(t)|=|E(e^{itX}(e^{iuX}-1))|\le E|e^{iuX}-1|$, una cota que no depende de $t$. Cuando $u\to0$, $|e^{iuX}-1|\to0$ en cada $\omega$ y está acotado por 2; por convergencia dominada, la cota tiende a 0. (d) $E(e^{it(aX+b)})=e^{itb}E(e^{i(at)X})$. (e) Es la definición evaluada en $s=e^{it}$, que cumple $|s|=1$. $\blacksquare$

∎

**Ejemplo 7.29** (tres características). (a) La indicadora del siniestro: $\varphi(t)=0{,}98+0{,}02e^{it}$. (b) El monto: $\varphi_X(t)=(1-750it)^{-2}$, la generatriz de momentos evaluada en $it$. (c) La Cauchy: $\varphi(t)=e^{-|t|}$, que se calcula con el teorema de los residuos. No es derivable en $t=0$, y eso concuerda con que no tenga media: si $E|X|<\infty$, $\varphi$ es derivable y $\varphi'(0)=iE(X)$.

Como las otras dos, la característica determina la distribución, y si $E|X|^k<\infty$ se cumple $\varphi_X^{(k)}(0)=i^kE(X^k)$. Las demostraciones, la fórmula de inversión y el teorema de continuidad de Lévy, que la convierten en la herramienta del teorema central del límite, están en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html).

*Diagrama: **Las tres funciones generatrices.** Tres cajas de izquierda a derecha, de la menos a la más general. La de probabilidades, $E(s^X)$, para variables enteras no negativas; la de momentos, $E(e^{tX})$, si es finita cerca de 0; la característica, $E(e^{itX})$, que existe siempre. Flechas: $M(t)=G(e^t)$, $\varphi(t)=M(it)$ y $\varphi(t)=G(e^{it})$. Debajo, cómo da cada una los momentos y un ejemplo: Bernoulli, gamma y Cauchy.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-10))

> **En la práctica.** **Frecuencia, severidad y prima pura.** Una aseguradora tarifica con dos modelos: la **frecuencia** (*frequency*), el número de reclamos, y la **severidad** (*severity*), el monto de cada uno. La **prima pura** (*pure premium*) es la esperanza de lo que se va a pagar, y la linealidad la arma por piezas: para la cartera, 4 reclamos esperados por mes a 1500 dólares cada uno dan 6000 dólares, o 4107 con el deducible de 500. La varianza y los cuantiles fijan el recargo de seguridad y el capital, y el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) calcula la ley del total. En software, cada distribución de `scipy.stats` trae `mean`, `var` y `stats(moments="mvsk")` (media, varianza, asimetría y exceso de curtosis) y un método `expect(g)` que calcula $E(g(X))$ con el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus); en R, `integrate` hace la misma cuenta, y `sympy.stats` da `E`, `variance` y `moment_generating_function` en forma simbólica. Las pruebas A/B comparan dos medias, y las cotas de Chernoff y de Hoeffding son las que garantizan el tamaño de muestra en el aprendizaje automático. En Lean, la biblioteca mathlib tiene `ProbabilityTheory.mgf` para la generatriz de momentos y `ProbabilityTheory.meas_ge_le_variance_div_sq` para Chebyshev.

## Ejercicios

**Ejercicio 7.1** ★☆☆. $X$ vale $-1$, $0$ y $2$ con probabilidades $0{,}2$; $0{,}5$ y $0{,}3$. Calcula $E(X)$, $E(X^2)$, $\operatorname{Var}(X)$ y $E(e^X)$.

**Pista.** Usa el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus) para $X^2$ y para $e^X$.

**Solución.** $E(X)=-0{,}2+0{,}6=0{,}4$; $E(X^2)=0{,}2+1{,}2=1{,}4$; $\operatorname{Var}(X)=1{,}4-0{,}16=1{,}24$; $E(e^X)=0{,}2e^{-1}+0{,}5+0{,}3e^2=0{,}0736+0{,}5+2{,}2167=2{,}790$.

**Ejercicio 7.2** ★☆☆. Con el monto de la cartera y un deducible de 1000 dólares, calcula la esperanza del pago con la [Proposición 7.6](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-colas).

**Pista.** Repite [(7.2)](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#eq:prob07-EY) con 1000 en lugar de 500.

**Solución.** $E(\max(X-1000,0))=750\,e^{-4/3}\bigl(2+\tfrac43\bigr)=2500\,e^{-4/3}=658{,}99$ dólares, contra $1026{,}83$ con el deducible de 500.

**Ejercicio 7.3** ★★☆. Demuestra que si $X\ge0$ y $E(X)=0$, entonces $P(X=0)=1$.

**Pista.** Markov con $a=1/n$, y la continuidad de la probabilidad.

**Solución.** Por Markov, $P(X\ge1/n)\le n\,E(X)=0$. Los sucesos $\{X\ge1/n\}$ crecen hacia $\{X>0\}$, así que $P(X>0)=\lim_nP(X\ge1/n)=0$.

**Ejercicio 7.4** ★★☆. Calcula la generatriz de momentos de $\text{Exp}(\lambda)$ y deduce que $E(X^k)=k!/\lambda^k$.

**Pista.** Es la gamma con $\alpha=1$. Desarrolla $\lambda/(\lambda-t)$ en serie geométrica.

**Solución.** $M(t)=\lambda/(\lambda-t)=\sum_k(t/\lambda)^k$ para $|t|<\lambda$. Comparando con [(7.5)](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#eq:prob07-taylor), $E(X^k)/k!=\lambda^{-k}$.

**Ejercicio 7.5** ★★☆. Una variable tiene generatriz de probabilidades $G(s)=s/(2-s)$. Halla su masa, su media y su varianza.

**Pista.** $\frac{s}{2-s}=\frac s2\cdot\frac1{1-s/2}$.

**Solución.** $G(s)=\sum_{k\ge1}(s/2)^k$, así que $P(X=k)=2^{-k}$ para $k\ge1$: la geométrica desde uno con $p=1/2$. $G'(s)=2/(2-s)^2$ y $G''(s)=4/(2-s)^3$, así que $E(X)=2$ y $\operatorname{Var}(X)=4+2-4=2$.

**Ejercicio 7.6** ★☆☆. Compara para el monto, con $a=4500$, la cota de Markov, la de Chernoff y la probabilidad exacta $0{,}0174$.

**Pista.** Con $a=1500c$, el mínimo de $e^{-ta}(1-750t)^{-2}$ está en $1-750t=1/c$ y vale $c^2e^{2-2c}$.

**Solución.** Markov: $1500/4500=0{,}333$. Chernoff con $c=3$: $9e^{-4}=0{,}165$. Las dos son válidas y las dos sobran; Chernoff la mitad.

**Ejercicio 7.7** ★★★. Sea $X$ continua con $E|X|<\infty$ y densidad positiva. Demuestra que $c\mapsto E|X-c|$ es mínima en la mediana.

**Pista.** Escribe $E|X-c|=\int_{-\infty}^c(c-x)f(x)\,dx+\int_c^\infty(x-c)f(x)\,dx$ y deriva en $c$.

**Solución.** Por el teorema fundamental del cálculo, la derivada es $F(c)-(1-F(c))=2F(c)-1$, negativa si $F(c)<1/2$ y positiva si $F(c)>1/2$. La función es convexa y su mínimo está donde $F(c)=1/2$, la mediana.

**Ejercicio 7.8** ★★★. Demuestra la **desigualdad de Cantelli** (*one-sided Chebyshev inequality*): si $X$ tiene media $\mu$ y varianza $\sigma^2$, para $a>0$, $P(X-\mu\ge a)\le\dfrac{\sigma^2}{\sigma^2+a^2}$.

**Pista.** Para $u\ge0$, $\{X-\mu\ge a\}\subseteq\{(X-\mu+u)^2\ge(a+u)^2\}$. Aplica Markov y elige $u=\sigma^2/a$.

**Solución.** Por Markov, $P(X-\mu\ge a)\le\dfrac{E(X-\mu+u)^2}{(a+u)^2}=\dfrac{\sigma^2+u^2}{(a+u)^2}$. Con $u=\sigma^2/a$ la fracción vale $\dfrac{\sigma^2(a^2+\sigma^2)/a^2}{(a^2+\sigma^2)^2/a^2}=\dfrac{\sigma^2}{\sigma^2+a^2}$. Para el número de siniestros con $a=3{,}96$ da $0{,}2$, contra $0{,}0493$ exacto para $N\ge8$.

**Ejercicio 7.9** ★★☆. Calcula la función característica de la uniforme en $(-1,1)$ y explica por qué es real.

**Pista.** $\int_{-1}^1\frac12e^{itx}dx$, y la parte imaginaria es la integral de una función impar.

**Solución.** $\varphi(t)=\frac{e^{it}-e^{-it}}{2it}=\frac{\operatorname{sen}t}{t}$ (y $1$ en $t=0$). Es real porque $\frac12\int_{-1}^1\operatorname{sen}(tx)\,dx=0$: toda variable simétrica alrededor de 0 tiene característica real, por (b), ya que $X$ y $-X$ tienen la misma ley y $\varphi_{-X}(t)=\varphi_X(-t)=\overline{\varphi_X(t)}$.

## Con la IA

### Prompt para la IA: ¿Existe la esperanza?

```
Dame seis variables aleatorias, discretas y continuas, sin decirme si tienen media o varianza. Para cada una yo diré si $E(X)$ y $E(X^2)$ son finitos y por qué. Corrígeme con la serie o la integral concreta cuando me equivoque, y señala si confundo «la integral converge» con «la integral converge absolutamente».
```

### Prompt para la IA: Revisa mi cálculo de momentos con la generatriz

```
Te voy a pasar el cálculo de la media y la varianza de un modelo derivando su generatriz de momentos o de probabilidades. Revisa el dominio donde la generatriz es finita, que las derivadas se evalúen en el punto correcto (0 para la de momentos, 1 para la de probabilidades) y que la varianza use los momentos factoriales cuando corresponde. Señala el primer error sin darme el resultado.
```

## La idea clave

El valor esperado es el centro de masa de la distribución, y el de una función $g(X)$ se calcula con la distribución de $X$, sin buscar la de $g(X)$. Es lineal, y para variables positivas es el área de la cola. La varianza mide el error cuadrático alrededor de la media, y Markov y Chebyshev acotan las colas con solo la media y la varianza, con cotas que se alcanzan. La mediana, la moda, la asimetría y la curtosis completan la forma. Las tres funciones generatrices empaquetan la distribución: la de probabilidades para conteos, la de momentos cuando existe cerca de cero, y la característica siempre. **Una función generatriz guarda todos los momentos en una sola función: derivar en cero los recupera.**

## Pruébate

### Pruébate

- **¿Por qué la definición de esperanza pide convergencia absoluta?**
  Respuesta: Porque sin ella el valor de la serie dependería del orden de los sumandos, y la Cauchy muestra que puede no haber ningún valor razonable.
- **¿Qué dice la ley del estadístico inconsciente?**
  Respuesta: Que $E(g(X))=\sum g(x)p_X(x)$ o $\int g(x)f_X(x)dx$, sin hallar la distribución de $g(X)$.
- **¿Cuánto vale la esperanza del pago con deducible de 500 y cómo se calcula más rápido?**
  Respuesta: $1026{,}83$ dólares, con el área de la cola: $\int_{500}^\infty P(X>x)\,dx$.
- **¿Qué variable hace exacta la desigualdad de Markov?**
  Respuesta: Una que solo toma los valores 0 y $a$.
- **¿Qué da Chebyshev para el número de siniestros con $k=2$ y cuánto vale la probabilidad exacta?**
  Respuesta: La cota $0{,}25$; la exacta, $P(N=0)+P(N\ge8)=0{,}0669$.
- **¿Por qué el monto tiene moda < mediana < media?**
  Respuesta: Porque su distribución tiene la cola larga a la derecha: 750, $1258{,}8$ y $1500$, con asimetría $\sqrt2$.
- **¿Qué condición garantiza que la generatriz de momentos dé todos los momentos y determine la distribución?**
  Respuesta: Que sea finita en un intervalo abierto alrededor de 0.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la paradoja de San Petersburgo y cómo la resolvió Daniel Bernoulli con la utilidad esperada?
   Pista: busca «St. Petersburg paradox expected utility Daniel Bernoulli 1738».
2. ¿Por qué los momentos de la lognormal no determinan su distribución y qué es el problema de los momentos de Hamburger?
   Pista: busca «lognormal moment problem Heyde indeterminate».
3. ¿Qué dice la desigualdad de Hoeffding y por qué se usa para acotar el error de un clasificador?
   Pista: busca «Hoeffding inequality bounded random variables generalization bound».
4. ¿Qué son los cumulantes y por qué la asimetría y la curtosis se escriben con ellos?
   Pista: busca «cumulant generating function skewness excess kurtosis».
5. ¿Qué es una medida de riesgo coherente y por qué el valor en riesgo no lo es, mientras que el valor en riesgo condicional sí?
   Pista: busca «coherent risk measure Artzner expected shortfall subadditivity».

## Para saber más

### Para saber más

- [Expected value](https://en.wikipedia.org/wiki/Expected_value) · definición, propiedades e historia, de Huygens a Kolmogorov, en inglés
- [Chebyshev's inequality](https://en.wikipedia.org/wiki/Chebyshev%27s_inequality) · la desigualdad, su historia y las versiones más finas, en inglés
- [Moment-generating function](https://en.wikipedia.org/wiki/Moment-generating_function) · la generatriz de momentos, sus propiedades y la cota de Chernoff, en inglés
- [scipy.stats.rv_continuous.expect](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.rv_continuous.expect.html) · la esperanza de una función de una variable en SciPy, en inglés
- [Sympy stats](https://docs.sympy.org/latest/modules/stats.html) · esperanza, varianza y generatrices simbólicas con SymPy, en inglés
- [Introduction to Probability, de Grinstead y Snell](https://math.dartmouth.edu/~prob/prob/prob.pdf) · libro libre; los capítulos 6 y 10 tratan la esperanza y las generatrices, en inglés
