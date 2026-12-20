---
titulo: "Covarianza, correlación y esperanza condicional"
curso: "Probabilidad"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Covarianza, correlación y esperanza condicional

*Un mes con muchos reclamos suele traer un monto total alto, pero no siempre: a veces llegan cinco reclamos chicos y a veces uno enorme. ¿Cuánto dice el número de reclamos sobre el total? Este capítulo mide cómo varían juntas dos variables con la **covarianza** y la **correlación**, demuestra que la correlación nunca pasa de uno con la desigualdad de Cauchy-Schwarz y define la **esperanza condicional**, la mejor predicción de una variable cuando se conoce otra. Con ella, la varianza del monto total se parte en dos pedazos que se pueden nombrar: dos tercios vienen de cuántos reclamos hay y un tercio de cuánto cuesta cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) resumió una variable con su media y su varianza. El [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html) armó la ley conjunta de varias, y el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html), la ley de su suma. Una ley conjunta tiene mucha información, y casi siempre se quiere un resumen. Para un vector el resumen tiene una pieza nueva: cuánto varían **juntas** dos coordenadas. Y aparece una pregunta que una sola variable no puede plantear: si observo $X$, ¿qué es lo mejor que puedo decir de $Y$?

## El valor esperado de un producto de variables independientes

La esperanza es lineal sin condiciones: $E(X+Y)=E(X)+E(Y)$ siempre. Con el producto no pasa lo mismo. Si $X$ vale $\pm1$ con probabilidad $1/2$, entonces $E(X)=0$ pero $E(X\cdot X)=1$. La independencia es lo que permite separar.

**Teorema 12.1** (esperanza del producto de independientes). Si $X$ e $Y$ son independientes e integrables, entonces $XY$ es integrable y

$$
E(XY)=E(X)\,E(Y).\tag{12.1}
$$

En consecuencia, para funciones medibles $g$ y $h$ con $g(X)$ y $h(Y)$ integrables, $E\bigl(g(X)h(Y)\bigr)=E(g(X))\,E(h(Y))$.

La idea: para indicadoras, la fórmula es la definición de independencia; por linealidad vale para variables simples, por convergencia monótona para las no negativas y, separando partes positiva y negativa, para las integrables.

**Demostración · [Teorema 12.1](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-producto).** **Paso 1: indicadoras y simples.** Si $X=\mathbf 1_A$ con $A=\{X\in A'\}$ e $Y=\mathbf 1_B$, la independencia dice $E(\mathbf 1_A\mathbf 1_B)=P(A\cap B)=P(A)P(B)$. Si $X=\sum_ia_i\mathbf 1_{\{X=a_i\}}$ e $Y=\sum_jb_j\mathbf 1_{\{Y=b_j\}}$ toman finitos valores, por la linealidad

$$
E(XY)=\sum_{i,j}a_ib_j\,P(X=a_i,\,Y=b_j)=\sum_{i,j}a_ib_j\,P(X=a_i)P(Y=b_j)=E(X)E(Y).
$$

**Paso 2: no negativas.** Si $X,Y\ge0$, sean $X_n=\min\bigl(n,\,2^{-n}\lfloor2^nX\rfloor\bigr)$ e $Y_n$ la misma función de $Y$. Son simples, crecen con $n$ y tienden a $X$ y a $Y$; además $X_n$ es función de $X$ e $Y_n$ de $Y$, así que son independientes. Por el paso 1, $E(X_nY_n)=E(X_n)E(Y_n)$. Como $X_nY_n\uparrow XY$, el teorema de convergencia monótona ([Teoría de la medida, cap. 7](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html)) da $E(XY)=E(X)E(Y)$ en $[0,\infty]$.

**Paso 3: integrables.** Por el paso 2 aplicado a $|X|$ y $|Y|$, $E|XY|=E|X|\,E|Y|<\infty$: $XY$ es integrable. Escribe $X=X^+-X^-$ e $Y=Y^+-Y^-$; cada parte de $X$ es función de $X$ y cada parte de $Y$ es función de $Y$, así que el paso 2 se aplica a los cuatro productos, y la linealidad da $E(XY)=E(X^+-X^-)\,E(Y^+-Y^-)$.

Para la consecuencia, $g(X)$ y $h(Y)$ son independientes, porque $\{g(X)\in C\}=\{X\in g^{-1}(C)\}$, y se aplica lo anterior. $\blacksquare$

∎

*Diagrama: **La escalera de la demostración.** Cuatro peldaños de abajo arriba, cada uno con la clase de variables y el argumento que lo sube. Indicadoras: la definición de independencia, $P(A\cap B)=P(A)P(B)$. Simples: linealidad de la esperanza. No negativas: aproximar por simples crecientes que siguen siendo funciones de $X$ y de $Y$, y convergencia monótona. Integrables: partes positiva y negativa. Al costado, la advertencia: la recíproca es falsa, $E(XY)=E(X)E(Y)$ no implica independencia.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-1))

Con densidades, el teorema es una línea de Fubini: si $f_{X,Y}(x,y)=f_X(x)f_Y(y)$, como dice el [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html) para independientes, entonces $\iint xy\,f_X(x)f_Y(y)\,dx\,dy=\int xf_X\cdot\int yf_Y$. El [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) usó la consecuencia con $g(x)=e^{tx}$ para multiplicar generatrices.

La recíproca es falsa, y el contraejemplo más simple es una parábola. Si $X$ es uniforme en $\{-1,0,1\}$ e $Y=X^2$, entonces $E(XY)=E(X^3)=0=E(X)E(Y)$, aunque $Y$ es una función de $X$: conocer $X$ determina $Y$ por completo.

## Covarianza y la varianza de una suma

> **Imagínalo así.** Dos personas caminan por un parque. Si cuando una se aleja del centro hacia el norte la otra también tiende a irse al norte, se mueven «a favor»; si tiende a irse al sur, «en contra»; si lo que hace una no dice nada de la otra, en promedio ni una cosa ni la otra. La covarianza promedia el producto de las dos desviaciones respecto del centro: positivo cuando se mueven a favor, negativo cuando se mueven en contra.

**Definición 12.2** (covarianza). Sean $X,Y$ con segundo momento finito, $\mu_X=E(X)$ y $\mu_Y=E(Y)$. Su **covarianza** (*covariance*) es

$$
\operatorname{Cov}(X,Y)=E\bigl((X-\mu_X)(Y-\mu_Y)\bigr)=E(XY)-\mu_X\mu_Y .\tag{12.2}
$$

Si $\operatorname{Cov}(X,Y)=0$, las variables son **no correlacionadas** (*uncorrelated*).

La esperanza existe porque $|XY|\le\tfrac12(X^2+Y^2)$, y la segunda forma sale de desarrollar el producto. Por el teorema de la sección anterior, **independientes implica no correlacionadas**; la parábola muestra que no al revés.

**Proposición 12.3** (propiedades de la covarianza). Para variables con segundo momento finito y constantes $a,b,c,d$:

(a) $\operatorname{Cov}(X,X)=\operatorname{Var}(X)$ y $\operatorname{Cov}(X,Y)=\operatorname{Cov}(Y,X)$;

(b) $\operatorname{Cov}(aX+b,\;cY+d)=ac\,\operatorname{Cov}(X,Y)$: las constantes sumadas no importan;

(c) es bilineal: $\operatorname{Cov}\bigl(\sum_ia_iX_i,\;\sum_jb_jY_j\bigr)=\sum_{i,j}a_ib_j\operatorname{Cov}(X_i,Y_j)$.

**Demostración · [Proposición 12.3](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-cov-prop).** (a) Es la definición. (b) $(aX+b)-E(aX+b)=a(X-\mu_X)$ y lo mismo para $Y$; se saca $ac$ de la esperanza. (c) $\sum_ia_iX_i-E(\cdot)=\sum_ia_i(X_i-\mu_i)$; el producto de dos sumas es la suma doble de los productos, y la esperanza es lineal. $\blacksquare$

∎

**Corolario 12.4** (varianza de una suma)

$$
\operatorname{Var}\Bigl(\sum_{i=1}^nX_i\Bigr)=\sum_{i=1}^n\operatorname{Var}(X_i)+2\sum_{i<j}\operatorname{Cov}(X_i,X_j).\tag{12.3}
$$

En particular, si las $X_i$ son no correlacionadas dos a dos (por ejemplo, independientes), la varianza de la suma es la suma de las varianzas.

**Demostración · [Corolario 12.4](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-var-suma).** Por (a) y (c), $\operatorname{Var}(\sum_iX_i)=\operatorname{Cov}(\sum_iX_i,\sum_jX_j)=\sum_{i,j}\operatorname{Cov}(X_i,X_j)$. Los términos con $i=j$ son las varianzas, y cada par $i\ne j$ aparece dos veces, como $(i,j)$ y como $(j,i)$. $\blacksquare$

∎

> **Laboratorio interactivo: La varianza de una suma: mueve la covarianza y mira el término 2Cov(X, Y) agrandar o achicar la dispersión de X + Y**
>
> Mueve las desviaciones $\sigma_X$ y $\sigma_Y$ y la correlación $\rho$, que fija $\operatorname{Cov}(X,Y)=\rho\,\sigma_X\sigma_Y$. La página simula 20 000 pares normales con la semilla que se muestra y dibuja la nube y el histograma de $X+Y$ con la densidad normal de varianza $\sigma_X^2+\sigma_Y^2+2\operatorname{Cov}(X,Y)$ encima. Unas barras apiladas muestran los tres términos, con $2\operatorname{Cov}$ hacia atrás cuando es negativo. La lectura compara la varianza simulada de la suma con la fórmula. Lleva $\rho$ a $-1$ con $\sigma_X=\sigma_Y$ y mira desaparecer la dispersión.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-3

**Ejemplo 12.5** (la varianza del número de siniestros). El número de siniestros del mes es $N=\mathbf 1_{A_1}+\dots+\mathbf 1_{A_{200}}$, donde $A_i$ es el suceso «la póliza $i$ tiene siniestro», con $P(A_i)=0{,}02$ y pólizas independientes. Cada indicadora tiene varianza $0{,}02\cdot0{,}98=0{,}0196$, y las covarianzas son cero, así que $\operatorname{Var}(N)=200\cdot0{,}0196=3{,}92$, el valor del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html), ahora sin sumar la serie de la masa.

**Observación 12.6** (La cartera). En el [cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html), 30 de las 200 pólizas tuvieron siniestro el año pasado y se sacó una muestra de 10 sin reemplazo. Sea $X=\mathbf 1_{B_1}+\dots+\mathbf 1_{B_{10}}$ el número de pólizas con siniestro en la muestra, donde $B_k$ es «la $k$-ésima póliza sacada tuvo siniestro». Cada $P(B_k)=30/200=0{,}15$, pero las indicadoras ya no son independientes: si la primera póliza tuvo siniestro, quedan 29 de 199. Para $k\ne l$,

$$
\operatorname{Cov}(\mathbf 1_{B_k},\mathbf 1_{B_l})=\frac{30}{200}\cdot\frac{29}{199}-0{,}15^2=-\frac{0{,}15\cdot0{,}85}{199}=-0{,}000641 .
$$

La covarianza es **negativa**: sacar una póliza con siniestro hace menos probable la siguiente. Por [(12.3)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-var-suma), con 10 varianzas y 90 pares ordenados,

$$
\operatorname{Var}(X)=10\cdot0{,}1275-90\cdot0{,}000641=1{,}2173,
$$

menor que la varianza $1{,}275$ de la binomial con reemplazo. El factor $\frac{200-10}{200-1}=0{,}955$ que las separa es la **corrección por población finita** (*finite population correction*) de las encuestas.

Para un vector $X=(X_1,\dots,X_n)^\top$ con segundos momentos finitos, todas las covarianzas se ordenan en una matriz.

**Definición 12.7** (matriz de covarianzas). La **matriz de covarianzas** (*covariance matrix*) de $X$ es $\Sigma=E\bigl((X-\mu)(X-\mu)^\top\bigr)$, con $\mu=E(X)$, es decir, $\Sigma_{ij}=\operatorname{Cov}(X_i,X_j)$.

**Proposición 12.8** (la matriz de covarianzas es semidefinida positiva). $\Sigma$ es simétrica y, para todo $a\in\mathbb R^n$, $\operatorname{Var}(a^\top X)=a^\top\Sigma a\ge0$. Para una matriz $A$ de $m\times n$, $Y=AX+b$ tiene media $A\mu+b$ y matriz de covarianzas $A\Sigma A^\top$.

**Demostración · [Proposición 12.8](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-sigma).** La simetría es la de la covarianza. $a^\top X-a^\top\mu=a^\top(X-\mu)$, así que $\operatorname{Var}(a^\top X)=E\bigl(a^\top(X-\mu)(X-\mu)^\top a\bigr)=a^\top\Sigma a$, y una varianza no es negativa. Para $Y$, $Y-E(Y)=A(X-\mu)$ y $E\bigl(A(X-\mu)(X-\mu)^\top A^\top\bigr)=A\Sigma A^\top$, por la linealidad de la esperanza aplicada entrada por entrada. $\blacksquare$

∎

Si $a^\top\Sigma a=0$ para algún $a\ne0$, la variable $a^\top X$ es constante con probabilidad uno: el vector vive en un hiperplano. La normal multivariante del [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html) queda determinada por $\mu$ y $\Sigma$, y los valores propios de $\Sigma$, del [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html), dan los ejes de sus elipses.

## El coeficiente de correlación y la desigualdad de Cauchy-Schwarz

La covarianza depende de las unidades: medir los montos en miles de dólares la divide por mil. Para comparar, se divide por las dos desviaciones.

**Definición 12.9** (coeficiente de correlación). Si $0<\operatorname{Var}(X),\operatorname{Var}(Y)<\infty$, el **coeficiente de correlación** (*correlation coefficient*) de Pearson es

$$
\rho_{XY}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}.
$$

Por la propiedad (b), $\rho_{aX+b,\,cY+d}=\operatorname{sgn}(ac)\,\rho_{XY}$: no cambia con las unidades ni con el origen, salvo el signo. Su límite lo pone una desigualdad que el lector ya vio con vectores.

**Teorema 12.10** (desigualdad de Cauchy-Schwarz). Si $E(X^2)$ y $E(Y^2)$ son finitos,

$$
\bigl(E(XY)\bigr)^2\le E(X^2)\,E(Y^2),\tag{12.4}
$$

con igualdad si y solo si existen $a,b$ no ambos nulos con $aX+bY=0$ con probabilidad uno.

La idea: la función $q(t)=E\bigl((Y-tX)^2\bigr)$ es un polinomio de grado dos que nunca es negativo, así que su discriminante no puede ser positivo.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-cs).** Si $E(X^2)=0$, entonces $X=0$ con probabilidad uno, los dos lados valen cero y $1\cdot X+0\cdot Y=0$. Si $E(X^2)>0$, para todo $t\in\mathbb R$,

$$
0\le q(t)=E\bigl((Y-tX)^2\bigr)=E(Y^2)-2t\,E(XY)+t^2E(X^2).
$$

Un polinomio cuadrático con coeficiente principal positivo que no toma valores negativos tiene discriminante no positivo: $4E(XY)^2-4E(X^2)E(Y^2)\le0$, que es [(12.4)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-cs). Hay igualdad si y solo si el discriminante es cero, es decir, si $q$ tiene una raíz $t_0$: $E\bigl((Y-t_0X)^2\bigr)=0$, que equivale a $Y=t_0X$ con probabilidad uno. Recíprocamente, si $aX+bY=0$ con $b\ne0$, entonces $Y=-(a/b)X$ y $q(-a/b)=0$; si $b=0$, entonces $a\ne0$, $X=0$ y estamos en el primer caso. $\blacksquare$

∎

*Diagrama: **Cauchy-Schwarz con una parábola.** Tres parábolas $q(t)=E\bigl((Y-tX)^2\bigr)$ sobre el eje $t$. La primera queda siempre por encima del eje: discriminante negativo, desigualdad estricta. La segunda toca el eje en un punto $t_0$: discriminante cero, igualdad, y $Y=t_0X$. La tercera, punteada y tachada, cruza el eje: imposible, porque una esperanza de un cuadrado no es negativa. Abajo, la cuenta: discriminante $=4E(XY)^2-4E(X^2)E(Y^2)\le0$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-4))

**Corolario 12.11** (la correlación está entre −1 y 1). $|\rho_{XY}|\le1$, y $|\rho_{XY}|=1$ si y solo si $Y=a+bX$ con probabilidad uno para algunas constantes $a$ y $b\ne0$, con $b$ del signo de $\rho$.

**Demostración · [Corolario 12.11](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-rho-cota).** Aplica el teorema a $X-\mu_X$ e $Y-\mu_Y$: $\operatorname{Cov}(X,Y)^2\le\operatorname{Var}(X)\operatorname{Var}(Y)$, que es $\rho^2\le1$. La igualdad ocurre si y solo si $Y-\mu_Y=t_0(X-\mu_X)$ con probabilidad uno (el caso $X-\mu_X=0$ queda excluido porque $\operatorname{Var}(X)>0$), es decir, $Y=a+bX$ con $b=t_0$ y $a=\mu_Y-t_0\mu_X$. Entonces $\operatorname{Cov}(X,Y)=b\operatorname{Var}(X)$ tiene el signo de $b$, y $b\ne0$ porque $\operatorname{Var}(Y)>0$. $\blacksquare$

∎

El coeficiente mide, entonces, cuán **lineal** es la relación. No mide dependencia en general: la parábola tiene $\rho=0$ y dependencia total.

*Diagrama: **Correlación cero, dependencia total.** Dos nubes de puntos lado a lado. A la izquierda, $X$ uniforme en $(-1,1)$ e $Y=X^2$ con un poco de ruido: una parábola simétrica. A la derecha, puntos uniformes sobre una circunferencia: un anillo. En las dos, la recta de regresión es horizontal y $\rho=0$, y sin embargo conocer $X$ dice muchísimo de $Y$: en la parábola la determina, y en el anillo la deja en dos valores posibles. Debajo, la moraleja: $\rho$ solo ve la parte lineal de la dependencia.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-5))

> **Laboratorio interactivo: Correlación cero sin independencia: arma una nube con forma de parábola y mira que ρ = 0**
>
> $X$ es uniforme en $(-1,1)$ e $Y=(X-c)^2+\varepsilon$, con un ruido normal $\varepsilon$ de desviación que eliges. Mueve el desplazamiento $c$ y el ruido. Con $c=0$ la nube es una parábola simétrica y $\rho=0$ exactamente, aunque $Y$ dependa por completo de $X$; al mover $c$ aparece la covarianza $\operatorname{Cov}(X,Y)=-2c/3$. La lectura da el $\rho$ exacto y el muestral, y una prueba de dependencia: $P(Y>0{,}5)$ frente a $P(Y>0{,}5\mid|X|>0{,}7)$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-2

*Diagrama: **Cinco nubes con correlaciones distintas.** Cinco paneles pequeños con 300 puntos normales cada uno, simulados con semilla 2026, para $\rho=-0{,}9$; $-0{,}5$; $0$; $0{,}5$ y $0{,}9$. Con $\rho$ cerca de $\pm1$ los puntos se aprietan alrededor de una recta, de pendiente negativa o positiva; con $\rho=0$ forman una mancha redonda. Debajo de cada panel, el $\rho$ teórico y el muestral.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-3))

> **Laboratorio interactivo: Nube de puntos con correlación: mueve ρ y mira la nube, la recta de regresión y la curva de esperanza condicional**
>
> Mueve $\rho$ y el número de puntos, y elige el modelo: la normal bivariada, donde la esperanza condicional es una recta, o una relación curva, donde no lo es. La página simula la nube con la semilla que se muestra, dibuja la recta de regresión $\mu_Y+\rho\frac{\sigma_Y}{\sigma_X}(x-\mu_X)$, la curva exacta de $E(Y\mid X=x)$ y las medias de $Y$ por franjas de $x$. La lectura da el $\rho$ teórico y el muestral, y el error cuadrático medio de la recta y de la curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-1

*Diagrama: **La covarianza como un producto interno.** Dos flechas que salen de un mismo punto, de largos $\sigma_X$ y $\sigma_Y$, con un ángulo $\theta$ entre ellas tal que $\cos\theta=\rho$. Su suma, la diagonal del paralelogramo, mide $\sigma_{X+Y}$, y la ley de los cosenos es la fórmula de la varianza de una suma: $\sigma_{X+Y}^2=\sigma_X^2+\sigma_Y^2+2\rho\,\sigma_X\sigma_Y$. Tres casos al costado: ángulo recto ($\rho=0$, las varianzas se suman como en Pitágoras), ángulo cero ($\rho=1$, las desviaciones se suman) y ángulo llano ($\rho=-1$, las desviaciones se restan).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-2))

La figura no es solo una imagen: en el espacio de las variables centradas con segundo momento finito, $\langle U,V\rangle=E(UV)$ es un producto interno, su norma es la desviación y $\rho$ es el coseno del ángulo. Cauchy-Schwarz es la de siempre, en ese espacio. Que el coeficiente muestral $r_n$ de $n$ pares iid se acerque a $\rho$ cuando $n$ crece se escribe $r_n\xrightarrow{P}\rho$, la convergencia en probabilidad que el [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) justifica.

## Esperanza condicional: caso discreto y con densidad

> **Imagínalo así.** Un tasador mira las fotos del choque antes de que llegue la factura del taller. No sabe el monto exacto, pero con lo que ve hace su mejor estimación. Si mañana ve otras fotos, estima otra cosa. La esperanza condicional es esa regla: a cada información posible le asigna el promedio de lo que puede pasar con esa información.

El [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html) definió la masa condicional $p_{Y\mid X}(y\mid x)=p_{X,Y}(x,y)/p_X(x)$ y la densidad condicional $f_{Y\mid X}(y\mid x)=f_{X,Y}(x,y)/f_X(x)$. Cada una es una ley de probabilidad en $y$, para cada $x$ fijo, y tiene su media.

**Definición 12.12** (esperanza condicional). Sea $Y$ integrable. En el caso discreto, para cada $x$ con $p_X(x)>0$, y en el caso con densidad conjunta, para cada $x$ con $f_X(x)>0$,

$$
E(Y\mid X=x)=\sum_yy\,p_{Y\mid X}(y\mid x)\qquad\text{o}\qquad E(Y\mid X=x)=\int y\,f_{Y\mid X}(y\mid x)\,dy .
$$

Si $m(x)=E(Y\mid X=x)$, la **esperanza condicional** (*conditional expectation*) de $Y$ dado $X$ es la variable aleatoria $E(Y\mid X)=m(X)$.

Hay que distinguir las dos cosas: $E(Y\mid X=x)$ es un número para cada $x$, una función; $E(Y\mid X)$ es esa función evaluada en la variable $X$, y por lo tanto es **aleatoria**. Antes de ver $X$ no se sabe qué predicción se va a hacer.

**Ejemplo 12.13** (un dado y la suma de dos). Sea $X$ el primer dado y $Z=X+D_2$ la suma con un segundo dado independiente. Dado $X=x$, $Z$ es uniforme en $\{x+1,\dots,x+6\}$, así que $E(Z\mid X)=X+3{,}5$. Al revés, dado $Z=z$, los pares $(x,z-x)$ posibles son igualmente probables y simétricos, así que $E(X\mid Z=z)=z/2$: si los dos dados suman 9, el primero vale en promedio 4,5. Las dos funciones son rectas, pero no son inversas una de la otra: predecir en un sentido no es despejar la predicción en el otro.

**Ejemplo 12.14** (romper un palo dos veces). Un palo de largo 1 se rompe en un punto uniforme $X$, y el trozo de la izquierda se rompe otra vez en un punto uniforme $Y$ de $(0,X)$. La densidad conjunta es $f(x,y)=\frac1x$ en $0<y<x<1$. Dado $X=x$, $Y$ es uniforme en $(0,x)$, así que $E(Y\mid X)=X/2$. La marginal de $Y$ es $f_Y(y)=\int_y^1\frac{dx}x=-\ln y$, y

$$
E(X\mid Y=y)=\int_y^1x\cdot\frac{1/x}{-\ln y}\,dx=\frac{1-y}{-\ln y},\qquad 0<y<1 .
$$

Esta curva no es una recta: vale $0{,}317$ en $y=0{,}05$, $0{,}541$ en $y=0{,}25$ y $0{,}949$ en $y=0{,}9$. Vuelve en la sección de la regresión.

**Observación 12.15** (La cartera). El monto total del mes es $S=X_1+\dots+X_N$, con $N\sim\text{Poi}(4)$ y montos $\text{Gamma}(2,\,1/750)$ independientes de $N$, como en el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html). Dado $N=n$, $S$ es la suma de $n$ montos independientes, con media $1500n$ y varianza $1\,125\,000\,n$. Así

$$
E(S\mid N)=1500\,N,\qquad\operatorname{Var}(S\mid N)=1\,125\,000\,N .
$$

Saber que el mes trajo 6 reclamos cambia la predicción del total de 6000 a 9000 dólares, y también su incertidumbre.

*Diagrama: **El monto total según el número de reclamos.** Una nube de meses simulados con $N$ en el eje horizontal, de 0 a 10, y $S$ en el vertical, en miles de dólares: columnas de puntos, una por valor de $N$, cada vez más altas y más anchas. Sobre cada columna, un punto rojo en $E(S\mid N=n)=1500n$ y una barra de $\pm$ una desviación condicional, $\sqrt{1\,125\,000\,n}$. Los puntos rojos caen en la recta $1500n$; las barras se alargan como $\sqrt n$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-6))

## Las leyes de la esperanza total y de la varianza total, demostradas

Si se promedian las predicciones condicionales con el peso de cada información, se recupera la media sin condicionar. Es la versión con medias de la ley de probabilidad total del [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html).

**Teorema 12.16** (ley de la esperanza total). Si $Y$ es integrable, $E\bigl(E(Y\mid X)\bigr)=E(Y)$. Más en general, para toda $h$ acotada (o con $h(X)Y$ integrable),

$$
E\bigl(h(X)\,E(Y\mid X)\bigr)=E\bigl(h(X)\,Y\bigr).\tag{12.5}
$$

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-total).** **Caso discreto.** Con $m(x)=\sum_yy\,p_{X,Y}(x,y)/p_X(x)$,

$$
E\bigl(h(X)m(X)\bigr)=\sum_xh(x)\,m(x)\,p_X(x)=\sum_x\sum_yh(x)\,y\,p_{X,Y}(x,y)=E\bigl(h(X)Y\bigr),
$$

donde el cambio del orden de las sumas está permitido porque la serie doble converge absolutamente cuando $h(X)Y$ es integrable.

**Caso con densidad.** Igual, con integrales y Fubini: $\int h(x)\Bigl(\int y\frac{f_{X,Y}(x,y)}{f_X(x)}dy\Bigr)f_X(x)\,dx=\iint h(x)\,y\,f_{X,Y}(x,y)\,dy\,dx$.

Con $h=1$ sale $E(m(X))=E(Y)$. $\blacksquare$

∎

La igualdad [(12.5)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-propiedad) es la propiedad que caracteriza a la esperanza condicional, y la que se generaliza en Probabilidades avanzadas. Dice que el error $Y-E(Y\mid X)$ tiene media cero **contra cualquier función de $X$**: $E\bigl(h(X)(Y-m(X))\bigr)=0$.

**Corolario 12.17** (media de una suma aleatoria). Si $N$ toma valores en $\{0,1,2,\dots\}$ y es independiente de las $X_i$ iid integrables con media $\mu$, la suma $S=X_1+\dots+X_N$ tiene $E(S)=E(N)\,\mu$.

**Demostración · [Corolario 12.17](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-wald).** Dado $N=n$, $S$ es la suma de $n$ variables independientes de $N$, así que $E(S\mid N=n)=n\mu$ y $E(S\mid N)=N\mu$. La ley de la esperanza total da $E(S)=E(N\mu)=\mu E(N)$. (Para aplicarla con $S$ integrable, se hace primero con $|X_i|$, que da $E\sum_{i\le N}|X_i|=E(N)E|X_1|$, finito si $E(N)<\infty$.) $\blacksquare$

∎

Para la varianza hace falta la varianza condicional: $\operatorname{Var}(Y\mid X)=E\bigl((Y-m(X))^2\mid X\bigr)=E(Y^2\mid X)-m(X)^2$, la varianza de la ley condicional, evaluada en $X$.

**Teorema 12.18** (ley de la varianza total). Si $E(Y^2)<\infty$,

$$
\operatorname{Var}(Y)=E\bigl(\operatorname{Var}(Y\mid X)\bigr)+\operatorname{Var}\bigl(E(Y\mid X)\bigr).\tag{12.6}
$$

La idea: la dispersión total es la que queda dentro de cada grupo más la que hay entre las medias de los grupos.

**Demostración · [Teorema 12.18](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-var-total).** Sea $m=m(X)=E(Y\mid X)$. Por la ley de la esperanza total aplicada a $Y^2$ y a $Y$,

$$
\operatorname{Var}(Y)=E(Y^2)-E(Y)^2=E\bigl(E(Y^2\mid X)\bigr)-E(m)^2 .
$$

Como $E(Y^2\mid X)=\operatorname{Var}(Y\mid X)+m^2$,

$$
\operatorname{Var}(Y)=E\bigl(\operatorname{Var}(Y\mid X)\bigr)+E(m^2)-E(m)^2=E\bigl(\operatorname{Var}(Y\mid X)\bigr)+\operatorname{Var}(m).
$$

$m$ tiene segundo momento finito porque, por Cauchy-Schwarz aplicada a la ley condicional, $m(x)^2\le E(Y^2\mid X=x)$, y la esperanza de lo de la derecha es $E(Y^2)$. $\blacksquare$

∎

**Corolario 12.19** (varianza de una suma aleatoria). Con las hipótesis del corolario anterior y $\sigma^2=\operatorname{Var}(X_i)$ y $E(N^2)$ finitos, $\operatorname{Var}(S)=E(N)\,\sigma^2+\operatorname{Var}(N)\,\mu^2$. Si $N\sim\text{Poi}(\lambda)$, $\operatorname{Var}(S)=\lambda\sigma^2+\lambda\mu^2=\lambda E(X^2)$.

**Demostración · [Corolario 12.19](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-var-suma-aleatoria).** $\operatorname{Var}(S\mid N)=N\sigma^2$ y $E(S\mid N)=N\mu$. Por el teorema, $\operatorname{Var}(S)=E(N\sigma^2)+\operatorname{Var}(N\mu)=E(N)\sigma^2+\mu^2\operatorname{Var}(N)$. Para la Poisson, $E(N)=\operatorname{Var}(N)=\lambda$. $\blacksquare$

∎

**Observación 12.20** (La cartera). Con $\lambda=4$, $\mu=1500$ y $\sigma^2=1\,125\,000$:

$$
\operatorname{Var}(S)=\underbrace{4\cdot1\,125\,000}_{E[\operatorname{Var}(S\mid N)]\,=\,4\,500\,000}+\underbrace{4\cdot1500^2}_{\operatorname{Var}(E[S\mid N])\,=\,9\,000\,000}=13\,500\,000 .
$$

Es la varianza que el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) obtuvo derivando la generatriz, pero ahora partida en dos con nombre. **Dos tercios** de la varianza del total vienen de no saber **cuántos** reclamos habrá, y un tercio de no saber **cuánto** cuesta cada uno. Para reducir la incertidumbre del mes, conocer el número de reclamos vale el doble que conocer los montos. Con el modelo exacto $N\sim\text{Bin}(200;\,0{,}02)$, $\operatorname{Var}(N)=3{,}92$ y la varianza baja a $4\,500\,000+3{,}92\cdot2\,250\,000=13\,320\,000$.

*Diagrama: **La varianza total en barras.** Una barra horizontal de largo proporcional a $13\,500\,000$, partida en dos tramos: $E[\operatorname{Var}(S\mid N)]=4\,500\,000$, rotulado «dentro: cuánto cuesta cada reclamo», y $\operatorname{Var}(E[S\mid N])=9\,000\,000$, rotulado «entre: cuántos reclamos hay». Debajo, la barra de la simulación de la práctica, con 100 000 meses y semilla 2026: $4\,469\,927$ y $8\,990\,184$, que suman la varianza simulada $13\,460\,111$. A la derecha, la fracción: dos tercios.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-7))

> **Laboratorio interactivo: Varianza total en barras: separa la varianza en la media de las varianzas condicionales y la varianza de las medias, y mueve cuán distintos son los grupos**
>
> Elige el ejemplo. Con «tres grupos», mueve la separación entre las medias de tres grupos y la dispersión dentro de cada uno: la página simula 6000 datos con la semilla que se muestra, los dibuja por grupo y parte su varianza en las dos barras. Con «monto total», mueve $\lambda$ y la forma $\alpha$ de los montos gamma, con media fija de 1500 dólares: las barras son $\lambda\sigma^2=\lambda\mu^2/\alpha$ y $\lambda\mu^2$, junto a las de 20 000 meses simulados. La lectura da las dos partes, su suma y la fracción de la varianza que explican los grupos.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-4

### Práctica (en la terminal): La varianza total del monto del mes

Vas a simular 100 000 meses de la cartera y a partir la varianza del total en la parte que viene del número de reclamos y la que viene de los montos. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `varianza_total.py` dentro de `probabilidad`. En NumPy, la gamma se da con la escala, `scale = 1/λ = 750`.

```
"""El monto total del mes (Poisson compuesta) y la ley de la varianza total.

Uso: python varianza_total.py
"""
import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(2026)
meses, lam = 100_000, 4
forma, escala = 2, 750                       # monto Gamma(2, tasa 1/750): en NumPy, scale = 750
mu, var_x = forma * escala, forma * escala**2

N = rng.poisson(lam, meses)                                 # número de reclamos de cada mes
S = np.array([rng.gamma(forma, escala, n).sum() for n in N])  # monto total de cada mes

print(f"media de S:   simulada {S.mean():10.1f}   fórmula {lam * mu:10.1f}")
print(f"varianza:     simulada {S.var():10.0f}   fórmula {lam * (var_x + mu**2):10.0f}")
print(f"P(S = 0):     simulada {np.mean(S == 0):.4f}   fórmula {np.exp(-lam):.4f}")
print(f"cuantil 95 %: {np.quantile(S, 0.95):.0f}    P(S > 12000) = {np.mean(S > 12000):.4f}")

# Ley de la varianza total, con las medias y varianzas condicionales por grupos de N
valores, cuenta = np.unique(N, return_counts=True)
peso = cuenta / meses
media_c = np.array([S[N == n].mean() for n in valores])     # E(S | N = n), estimada
var_c = np.array([S[N == n].var() for n in valores])        # Var(S | N = n), estimada
dentro = np.sum(peso * var_c)                               # E[Var(S | N)]
entre = np.sum(peso * (media_c - S.mean())**2)              # Var(E[S | N])
print(f"E[Var(S|N)]:  simulada {dentro:10.0f}   fórmula {lam * var_x:10.0f}")
print(f"Var(E[S|N]):  simulada {entre:10.0f}   fórmula {lam * mu**2:10.0f}")
print(f"suma:         {dentro + entre:10.0f}   (= varianza simulada {S.var():.0f})")
print(f"fracción que viene del número de reclamos: {entre / S.var():.3f}")
print(f"correlación de N y S: {np.corrcoef(N, S)[0, 1]:.4f}   fórmula {np.sqrt(2 / 3):.4f}")

fig, (a, b) = plt.subplots(1, 2, figsize=(10, 4))
a.hist(S[S > 0], bins=80, density=True, color="tab:blue", alpha=0.6)
a.set_title(f"Monto total del mes; P(S = 0) = {np.mean(S == 0):.4f}")
a.set_xlabel("dólares")
muestra = rng.choice(meses, 3000, replace=False)
b.scatter(N[muestra] + rng.uniform(-0.2, 0.2, 3000), S[muestra], s=3, alpha=0.3)
b.plot(valores, media_c, "o-", color="tab:red", label="E(S | N = n) simulada")
b.plot(valores, mu * valores, "k--", label="1500 n")
b.set_xlabel("número de reclamos N")
b.set_ylabel("S")
b.legend()
plt.tight_layout()
plt.savefig("varianza_total.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python varianza_total.py
```

3. Mira la tabla de la terminal y la figura `varianza_total.png`.

**Qué observar:** la media simulada es 5973,3 contra 6000, la varianza 13 460 111 contra 13 500 000 y $P(S=0)=0{,}0186$ contra $e^{-4}=0{,}0183$; el cuantil 95 % sale 12 795 y $P(S>12\,000)=0{,}0682$. La varianza se parte en $E[\operatorname{Var}(S\mid N)]\approx4\,469\,927$, lo que aportan los montos, y $\operatorname{Var}(E[S\mid N])\approx8\,990\,184$, lo que aporta el número de reclamos: las dos suman exactamente la varianza simulada, y la segunda es el 66,8 % del total. En la figura de la derecha, las medias por columna caen sobre la recta $1500n$, y la correlación de $N$ y $S$ sale $0{,}8172$, cerca de $\sqrt{2/3}=0{,}8165$.

## Regresión: la esperanza condicional como el mejor predictor cuadrático

Si hay que adivinar $Y$ con un número fijo y se paga el cuadrado del error, el mejor número es $E(Y)$, y lo que se paga es $\operatorname{Var}(Y)$ ([cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)). Si antes se puede mirar $X$, se puede adivinar con una función $h(X)$. ¿Cuál es la mejor?

**Teorema 12.21** (la esperanza condicional es el mejor predictor). Sea $E(Y^2)<\infty$ y $m(X)=E(Y\mid X)$. Para toda función $h$ con $E\bigl(h(X)^2\bigr)<\infty$,

$$
E\bigl((Y-h(X))^2\bigr)=E\bigl((Y-m(X))^2\bigr)+E\bigl((m(X)-h(X))^2\bigr).\tag{12.7}
$$

En consecuencia, $m(X)$ minimiza el **error cuadrático medio** (*mean squared error*) entre todos los predictores $h(X)$, y es el único minimizador salvo un conjunto de probabilidad cero.

La idea: el error de $m$ es ortogonal a toda función de $X$, por [(12.5)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-propiedad), así que el error de $h$ se descompone como en Pitágoras.

**Demostración · [Teorema 12.21](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-mejor).** Escribe $Y-h(X)=\bigl(Y-m(X)\bigr)+\bigl(m(X)-h(X)\bigr)$ y desarrolla el cuadrado:

$$
E\bigl((Y-h)^2\bigr)=E\bigl((Y-m)^2\bigr)+2E\bigl((Y-m)(m-h)\bigr)+E\bigl((m-h)^2\bigr).
$$

La función $g(X)=m(X)-h(X)$ tiene segundo momento finito (el de $m(X)$ lo es por la demostración de la varianza total), así que $g(X)Y$ es integrable por Cauchy-Schwarz, y [(12.5)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-propiedad) con $h=g$ da $E\bigl(g(X)(Y-m(X))\bigr)=0$. El término cruzado desaparece y queda [(12.7)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-pitagoras). El último sumando es no negativo y vale cero solo si $h(X)=m(X)$ con probabilidad uno. $\blacksquare$

∎

*Diagrama: **La esperanza condicional como proyección ortogonal.** Un plano horizontal rotulado «funciones de $X$» y un vector $Y$ que sale del origen hacia arriba y en diagonal. Su proyección ortogonal sobre el plano es $E(Y\mid X)$; el segmento vertical que los une, $Y-E(Y\mid X)$, forma un ángulo recto con el plano. Otro punto del plano, $h(X)$, une con $Y$ por un segmento más largo: la hipotenusa de un triángulo rectángulo cuyos catetos son el error de la proyección y la distancia de $h(X)$ a ella. Al costado, la misma figura leída como la varianza total: $\operatorname{Var}(Y)=\operatorname{Var}(E(Y\mid X))+E(\operatorname{Var}(Y\mid X))$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-8))

La función $x\mapsto E(Y\mid X=x)$ se llama **función de regresión** (*regression function*) de $Y$ sobre $X$. Con $h$ constante igual a $E(Y)$, [(12.7)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-pitagoras) vuelve a dar la ley de la varianza total: el error de predecir con la media, $\operatorname{Var}(Y)$, es el error de la regresión, $E[\operatorname{Var}(Y\mid X)]$, más lo que la regresión gana, $\operatorname{Var}(E(Y\mid X))$. Las proyecciones ortogonales en espacios con producto interno están en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html).

La función de regresión puede ser complicada. Si solo se permiten rectas, el problema es más modesto y tiene una solución que solo usa medias, varianzas y la covarianza.

**Proposición 12.22** (el mejor predictor lineal). Sea $0<\operatorname{Var}(X)<\infty$ y $E(Y^2)<\infty$. Entre los predictores $a+bX$, el error cuadrático medio es mínimo con

$$
b^*=\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}=\rho\,\frac{\sigma_Y}{\sigma_X},\qquad a^*=\mu_Y-b^*\mu_X,
$$

y ese mínimo vale $\sigma_Y^2(1-\rho^2)$.

**Demostración · [Proposición 12.22](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-lineal).** Con $\tilde X=X-\mu_X$ e $\tilde Y=Y-\mu_Y$, el error es $E\bigl((\tilde Y-b\tilde X-c)^2\bigr)$ con $c=a+b\mu_X-\mu_Y$. Como $\tilde X$ e $\tilde Y$ tienen media cero, desarrollando

$$
E\bigl((\tilde Y-b\tilde X)^2\bigr)+c^2=\sigma_Y^2-2b\operatorname{Cov}(X,Y)+b^2\sigma_X^2+c^2 .
$$

Se minimiza con $c=0$ y, completando el cuadrado en $b$, con $b=\operatorname{Cov}(X,Y)/\sigma_X^2$. El valor mínimo es $\sigma_Y^2-\operatorname{Cov}(X,Y)^2/\sigma_X^2=\sigma_Y^2(1-\rho^2)$. $\blacksquare$

∎

Así se lee $\rho^2$: es la fracción de la varianza de $Y$ que explica la mejor recta. Y como la regresión es el mejor predictor entre **todas** las funciones, hay una cadena de errores:

$$
\underbrace{\operatorname{Var}(Y)}_{\text{constante}}\;\ge\;\underbrace{\sigma_Y^2(1-\rho^2)}_{\text{recta}}\;\ge\;\underbrace{E\bigl(\operatorname{Var}(Y\mid X)\bigr)}_{E(Y\mid X)} .\tag{12.8}
$$

La segunda desigualdad es una igualdad exactamente cuando la función de regresión es una recta.

*Diagrama: **Tres predictores y sus errores.** Tres barras horizontales que se acortan de arriba abajo, con el ejemplo del palo roto: predecir $X$ con la constante $E(X)=1/2$ cuesta $\operatorname{Var}(X)=1/12\approx0{,}0833$; con la mejor recta, $\tfrac27+\tfrac67Y$, cuesta $1/21\approx0{,}0476$; con $E(X\mid Y)=\frac{1-Y}{-\ln Y}$, cuesta $0{,}0457$. Al costado, el mismo trío para la cartera, donde las dos últimas barras miden lo mismo, $4\,500\,000$, porque $E(S\mid N)=1500N$ ya es una recta.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-9))

**Ejemplo 12.23** (el palo roto: la recta no alcanza). En el palo roto, $\operatorname{Var}(X)=1/12$, $E(Y)=1/4$, $\operatorname{Var}(Y)=E(X^2/12)+\operatorname{Var}(X/2)=\tfrac1{36}+\tfrac1{48}=\tfrac7{144}$ por la varianza total, y $\operatorname{Cov}(X,Y)=E\bigl(X\,E(Y\mid X)\bigr)-\tfrac12\cdot\tfrac14=E(X^2/2)-\tfrac18=\tfrac1{24}$. Para predecir $X$ a partir de $Y$, la mejor recta tiene $b^*=\frac{1/24}{7/144}=\frac67$ y $a^*=\frac12-\frac67\cdot\frac14=\frac27$, con $\rho^2=3/7$ y error $\frac1{12}\cdot\frac47=\frac1{21}=0{,}0476$. La función de regresión $\frac{1-y}{-\ln y}$ tiene error $\tfrac13-\ln\tfrac43=0{,}0457$, un 4 % menor. La recta además se equivoca de forma visible: en $y=0{,}9$ predice $1{,}057$, un largo imposible para un palo de largo 1, mientras que la regresión da $0{,}949$.

**Observación 12.24** (La cartera). Para predecir el total con el número de reclamos, $E(S\mid N)=1500N$ ya es una recta, así que la recta de regresión coincide con la esperanza condicional. Su pendiente es $\operatorname{Cov}(N,S)/\operatorname{Var}(N)$, con $\operatorname{Cov}(N,S)=E\bigl(N\,E(S\mid N)\bigr)-E(N)E(S)=1500E(N^2)-4\cdot6000=1500\cdot20-24\,000=6000$, y $6000/4=1500$. La correlación es

$$
\rho_{NS}=\frac{6000}{\sqrt{4\cdot13\,500\,000}}=\sqrt{\tfrac23}=0{,}8165,
$$

y $\rho^2=2/3$ es la misma fracción de la varianza total que explica el número de reclamos. El error de la mejor predicción es $13\,500\,000\cdot\tfrac13=4\,500\,000$, que es $E[\operatorname{Var}(S\mid N)]$: en la cadena [(12.8)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-cadena), las dos últimas barras son iguales.

> **Laboratorio interactivo: El mejor predictor: dibuja una función h(x), mira su error cuadrático medio y arrástrala hasta comprobar que el mínimo es E(Y | X)**
>
> La nube, de 1500 puntos simulados con la semilla que se muestra, viene de un modelo con $X$ uniforme en $(0,1)$, una función de regresión $E(Y\mid X=x)$ conocida (una poligonal con nodos en $0$, $0{,}25$, $0{,}5$, $0{,}75$ y $1$) y un ruido de desviación $0{,}12$. Tu predictor $h$ es otra poligonal con nodos en los mismos puntos: arrástralos en la gráfica, o elige un nodo y mueve su altura con el deslizador. La lectura da el error cuadrático medio de $h$, el de la esperanza condicional (el mínimo posible, $E[\operatorname{Var}(Y\mid X)]$) y la diferencia, que es $E[(m(X)-h(X))^2]$, como dice el teorema. Los botones ponen la constante $E(Y)$, la mejor recta o la esperanza condicional, para comparar los tres errores de la cadena [(12.8)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-cadena).
>
> Arrastra los nodos de la poligonal naranja hacia arriba o hacia abajo, o elige un nodo y mueve su altura.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-5

> **En la práctica.** **Covarianza, regresión y varianza total en los sistemas.** La matriz de covarianzas es la materia prima de la teoría de carteras de Markowitz (1952): la varianza de una cartera con pesos $w$ es $w^\top\Sigma w$, y diversificar funciona porque las covarianzas negativas o pequeñas achican ese número. En las pruebas A/B de las plataformas web, el método **CUPED** (*Controlled-experiment Using Pre-Experiment Data*, Deng y coautores, 2013) resta a la métrica del experimento la mejor predicción lineal hecha con datos de antes del experimento; la varianza baja en el factor $1-\rho^2$ de este capítulo, y con ella el tamaño de muestra que hace falta. En seguros, la varianza total separa la variabilidad entre asegurados de la variabilidad de cada uno, que es la base de la teoría de la credibilidad que se estudia en [Matemática actuarial](https://aaramirez.github.io/mate-matematica-actuarial/temario.html). En Python, `numpy.cov` y `numpy.corrcoef` calculan las versiones muestrales, `statsmodels` ajusta regresiones lineales, y los modelos de aprendizaje automático entrenados con error cuadrático, desde la regresión lineal hasta los árboles de gradiente, intentan aproximar justamente $E(Y\mid X)$.

## La función generatriz de momentos de un vector

Las generatrices del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) tienen una versión para vectores, con tantos argumentos como coordenadas.

**Definición 12.25** (generatriz de momentos de un vector). La **generatriz de momentos** (*moment generating function*) de $X=(X_1,\dots,X_n)^\top$ es

$$
M_X(t)=E\bigl(e^{t^\top X}\bigr)=E\bigl(e^{t_1X_1+\dots+t_nX_n}\bigr),\qquad t\in\mathbb R^n,
$$

cuando es finita en un entorno de $t=0$.

**Proposición 12.26** (propiedades de la generatriz conjunta). Si $M_X$ es finita en un entorno de cero:

(a) **marginales:** $M_{X_1}(s)=M_X(s,0,\dots,0)$, y en general $M_{a^\top X}(u)=M_X(ua)$;

(b) **momentos:** $\dfrac{\partial M_X}{\partial t_i}(0)=E(X_i)$ y $\dfrac{\partial^2M_X}{\partial t_i\,\partial t_j}(0)=E(X_iX_j)$;

(c) **independencia:** si las coordenadas son independientes, $M_X(t)=\prod_iM_{X_i}(t_i)$; y recíprocamente, si $M_X$ factoriza así en un entorno de cero, las coordenadas son independientes.

**Demostración · [Proposición 12.26](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-fgm-prop).** (a) Es sustituir: $e^{t^\top X}$ con $t=ua$ es $e^{u\,a^\top X}$. (b) Supón $M_X$ finita en el cubo $(-2\delta,2\delta)^n$. Como $e^{\delta|x|}\le e^{\delta x}+e^{-\delta x}$, el producto $e^{\delta\sum_i|X_i|}$ está acotado por una suma de $2^n$ términos $e^{t^\top X}$ con $t\in\{\pm\delta\}^n$, todos integrables. Para $|t_i|<\delta/2$, las derivadas $X_ie^{t^\top X}$ y $X_iX_je^{t^\top X}$ están acotadas por una constante por $e^{\delta\sum_i|X_i|}$, porque $|x|e^{-\delta|x|/2}$ es acotada; por convergencia dominada se puede derivar bajo la esperanza, como en una variable. Derivando $e^{t^\top X}$ respecto de $t_i$ sale $X_ie^{t^\top X}$, y otra vez respecto de $t_j$, $X_iX_je^{t^\top X}$; en $t=0$ quedan $E(X_i)$ y $E(X_iX_j)$. (c) Si son independientes, $e^{t^\top X}=\prod_ie^{t_iX_i}$ es un producto de funciones de variables independientes, y el [Teorema 12.1](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-producto) da el producto de las esperanzas. Para la recíproca, el producto $\prod_iM_{X_i}(t_i)$ es la generatriz de un vector con las mismas marginales y coordenadas independientes; si las dos generatrices coinciden en un entorno de cero, el **teorema de unicidad** para vectores (la generatriz finita cerca de cero determina la ley conjunta) dice que los dos vectores tienen la misma ley, y por lo tanto las coordenadas de $X$ son independientes. La unicidad se enuncia aquí y se demuestra, con la función característica, en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html). $\blacksquare$

∎

*Diagrama: **Lo que sale de la generatriz conjunta.** Una caja central, $M_{X,Y}(s,t)=E(e^{sX+tY})$, con cuatro flechas. Hacia arriba, «poner $t=0$»: la marginal $M_X(s)$. Hacia la derecha, «poner $s=t$»: la generatriz de la suma, $M_{X+Y}(t)$. Hacia abajo, «derivar en $s$ y en $t$ en el origen»: $E(XY)$ y, con las medias, la covarianza. Hacia la izquierda, «¿factoriza como $M_X(s)M_Y(t)$?»: independencia, con la unicidad como puente.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-10))

**Observación 12.27** (La cartera). Para el par $(N,S)$ del monto total, separando según $N$ como en el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html),

$$
M_{N,S}(u,t)=E\bigl(e^{uN}M_X(t)^N\bigr)=\exp\bigl(4\,(e^uM_X(t)-1)\bigr),\qquad M_X(t)=(1-750t)^{-2}.
$$

Con $K=\ln M_{N,S}=4(e^uM_X(t)-1)$, la derivada cruzada en el origen es la covarianza (para el logaritmo de la generatriz, $\partial^2K/\partial u\,\partial t(0)=E(NS)-E(N)E(S)$): $\partial^2K/\partial u\,\partial t=4e^uM_X'(t)$, que en $(0,0)$ vale $4\cdot1500=6000$, como en la sección de la regresión. Y $M_{N,S}(u,t)$ no es $M_N(u)M_S(t)$: $N$ y $S$ no son independientes, lo que nadie dudaba.

## La esperanza condicional respecto de una σ-álgebra está en Probabilidades avanzadas

Aquí $E(Y\mid X)$ se definió con masas o densidades condicionales, lo que deja fuera casos que importan: el vector $(X,Y)$ puede no tener densidad conjunta, o $X$ puede ser una trayectoria entera. La teoría general condiciona respecto de una σ-álgebra $\mathcal G$ ($\sigma(X)$, la información que da $X$, es la que se usó aquí): $E(Y\mid\mathcal G)$ es la única variable $\mathcal G$-medible que cumple $E(\mathbf 1_GY)=E(\mathbf 1_GE(Y\mid\mathcal G))$ para todo $G\in\mathcal G$, la propiedad [(12.5)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-propiedad) con indicadoras. Su existencia sale del teorema de Radon-Nikodym o de la proyección ortogonal en $L^2$ ([Teoría de la medida](https://aaramirez.github.io/medida/08-espacios-lp.html)), y es la base de las martingalas. Todo eso está en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html); la regresión lineal múltiple con varios predictores, en [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html).

## Ejercicios

**Ejercicio 12.1** ★☆☆. Calcula $\operatorname{Var}(S-1500N)$ con los valores de la cartera y explica por qué da $E[\operatorname{Var}(S\mid N)]$.

**Pista.** $\operatorname{Var}(S-1500N)=\operatorname{Var}(S)+1500^2\operatorname{Var}(N)-2\cdot1500\operatorname{Cov}(N,S)$.

**Solución.** $13\,500\,000+2\,250\,000\cdot4-3000\cdot6000=13\,500\,000+9\,000\,000-18\,000\,000=4\,500\,000$. Es el error del mejor predictor: $S-1500N=S-E(S\mid N)$, que tiene media cero y varianza $E\bigl((S-m(N))^2\bigr)=E[\operatorname{Var}(S\mid N)]$.

**Ejercicio 12.2** ★☆☆. Demuestra que $\rho_{aX+b,\,cY+d}=\operatorname{sgn}(ac)\,\rho_{XY}$ para $a,c\ne0$. ¿Cambia la correlación entre el número de reclamos y el monto total si el monto se mide en miles de dólares?

**Pista.** Usa la propiedad (b) de la covarianza y $\sigma_{aX+b}=|a|\sigma_X$.

**Solución.** $\operatorname{Cov}(aX+b,cY+d)=ac\operatorname{Cov}(X,Y)$ y $\sigma_{aX+b}\sigma_{cY+d}=|a||c|\sigma_X\sigma_Y$; el cociente es $\frac{ac}{|ac|}\rho_{XY}$. No cambia: con $c=1/1000>0$, sigue siendo $0{,}8165$.

**Ejercicio 12.3** ★★☆. Sea $X$ uniforme en $(-1,1)$ e $Y=(X-c)^2$. Calcula $\operatorname{Cov}(X,Y)$ y di para qué $c$ las variables son no correlacionadas. ¿Son independientes para ese $c$?

**Pista.** $E(X)=E(X^3)=0$ y $E(X^2)=1/3$.

**Solución.** $\operatorname{Cov}(X,Y)=E\bigl(X(X-c)^2\bigr)=E(X^3)-2cE(X^2)+c^2E(X)=-2c/3$. Son no correlacionadas solo con $c=0$, y entonces $Y=X^2$ depende por completo de $X$: por ejemplo, $P(Y\le1/4)=1/2$, pero $P(Y\le1/4\mid X>1/2)=0$.

**Ejercicio 12.4** ★★☆. Sean $U_1,U_2$ uniformes independientes en $(0,1)$, $M$ su máximo y $m$ su mínimo. Calcula $\operatorname{Cov}(M,m)$ y $\rho_{Mm}$.

**Pista.** $Mm=U_1U_2$, así que $E(Mm)=E(U_1)E(U_2)$. Las leyes de $M$ y $m$ están en el cap. 11: $\text{Beta}(2,1)$ y $\text{Beta}(1,2)$.

**Solución.** $E(Mm)=1/4$, $E(M)=2/3$ y $E(m)=1/3$, así que $\operatorname{Cov}(M,m)=\tfrac14-\tfrac29=\tfrac1{36}$. Las dos varianzas valen $1/18$, y $\rho_{Mm}=\frac{1/36}{1/18}=\frac12$: el máximo y el mínimo están correlacionados positivamente, aunque las $U_i$ sean independientes.

**Ejercicio 12.5** ★★☆. Con la ley de la varianza total, calcula $\operatorname{Var}(S)$ para el modelo exacto $N\sim\text{Bin}(200;\,0{,}02)$ y la fracción que viene del número de reclamos. Compara con el ejercicio del cap. 11 que hizo la cuenta con la generatriz.

**Pista.** $E(N)=4$, $\operatorname{Var}(N)=3{,}92$.

**Solución.** $E[\operatorname{Var}(S\mid N)]=4\cdot1\,125\,000=4\,500\,000$ y $\operatorname{Var}(E[S\mid N])=1500^2\cdot3{,}92=8\,820\,000$. La suma, $13\,320\,000$, es la del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html), y la fracción del número de reclamos es $8\,820\,000/13\,320\,000=0{,}662$, un poco menos de dos tercios.

**Ejercicio 12.6** ★★☆. En el palo roto, comprueba la ley de la esperanza total calculando $E(X)$ de dos maneras: directamente y como $E\bigl(E(X\mid Y)\bigr)=\int_0^1\frac{1-y}{-\ln y}(-\ln y)\,dy$.

**Pista.** El integrando se simplifica.

**Solución.** Directamente, $E(X)=1/2$. Por la esperanza total, $\int_0^1(1-y)\,dy=1/2$. Los logaritmos se cancelan: la densidad marginal $-\ln y$ es justo el denominador de la esperanza condicional.

**Ejercicio 12.7** ★★★. En el caso discreto, demuestra que $E\bigl(g(X)Y\mid X\bigr)=g(X)\,E(Y\mid X)$ para $g$ acotada, y que si $X$ e $Y$ son independientes, $E(Y\mid X)=E(Y)$. Deduce que $E(Y\mid X)=E(Y)$ implica $\operatorname{Cov}(X,Y)=0$, y muestra con un ejemplo que la recíproca es falsa.

**Pista.** Dado $X=x$, $g(X)$ vale la constante $g(x)$. Para la covarianza, usa la esperanza total con $h(x)=x$.

**Solución.** $E(g(X)Y\mid X=x)=\sum_yg(x)\,y\,p_{Y\mid X}(y\mid x)=g(x)E(Y\mid X=x)$. Si son independientes, $p_{Y\mid X}(y\mid x)=p_Y(y)$ y la media condicional es $E(Y)$. Si $E(Y\mid X)=E(Y)$, entonces $E(XY)=E\bigl(X\,E(Y\mid X)\bigr)=E(X)E(Y)$. La recíproca falla: con $X$ uniforme en $\{-1,0,1\}$ e $Y=X^2$, $\operatorname{Cov}(X,Y)=0$, pero $E(Y\mid X)=X^2$ no es la constante $E(Y)=2/3$.

**Ejercicio 12.8** ★★★. Sea $M_{N,S}(u,t)=\exp\bigl(4(e^uM_X(t)-1)\bigr)$. Comprueba que $M_{N,S}(u,0)$ es la generatriz de $\text{Poi}(4)$ y $M_{N,S}(0,t)$ la de la Poisson compuesta del cap. 11, y usa la derivada segunda en $t$ de $\ln M_{N,S}$ para recuperar $\operatorname{Var}(S)$.

**Pista.** $M_X(0)=1$, $M_X'(0)=1500$ y $M_X''(0)=E(X^2)=3\,375\,000$.

**Solución.** $M_{N,S}(u,0)=\exp(4(e^u-1))$, la de $\text{Poi}(4)$; $M_{N,S}(0,t)=\exp(4(M_X(t)-1))$, la de la Poisson compuesta. Con $K=4(e^uM_X(t)-1)$, $\partial^2K/\partial t^2=4e^uM_X''(t)$, que en el origen vale $4\cdot3\,375\,000=13\,500\,000=\operatorname{Var}(S)$.

## Con la IA

### Prompt para la IA: ¿Correlación o dependencia?

```
Dame seis pares de variables aleatorias definidas con fórmulas (algunas independientes, algunas dependientes con correlación cero, algunas con correlación negativa), sin decirme cuál es cuál. Para cada par yo calcularé la covarianza y diré si son independientes. Corrígeme con un suceso concreto cuyo cálculo muestre la dependencia cuando diga que son independientes y no lo sean.
```

### Prompt para la IA: Revisa mi descomposición de la varianza

```
Te voy a pasar un cálculo de la ley de la varianza total para un modelo con una variable de grupo (por ejemplo, un número aleatorio de sumandos o una mezcla de poblaciones). Revisa que haya calculado bien la media y la varianza condicionales como funciones de la variable de grupo, que haya tomado la esperanza de la varianza condicional y la varianza de la media condicional, y no al revés, y que las dos partes sumen la varianza total. Señala el primer error sin darme el resultado.
```

## La idea clave

La esperanza de un producto de independientes es el producto de las esperanzas; la covarianza mide cuánto se aparta de eso, y con ella la varianza de una suma lleva el término $2\operatorname{Cov}$, positivo o negativo. La correlación es la covarianza sin unidades, y la desigualdad de Cauchy-Schwarz la encierra entre $-1$ y $1$, con los extremos solo para relaciones lineales exactas; correlación cero no es independencia. La esperanza condicional promedia $Y$ con la información de $X$: su media es la de $Y$, la varianza se parte en la que queda dentro de cada valor de $X$ y la que hay entre las medias, y entre todas las funciones de $X$ es la que predice con menor error cuadrático. En la cartera, el número de reclamos explica dos tercios de la varianza del total. **La esperanza condicional es la mejor predicción de una variable con la información de otra.**

## Pruébate

### Pruébate

- **¿Qué condición basta para que $E(XY)=E(X)E(Y)$? ¿Es necesaria?**
  Respuesta: La independencia (con $X$ e $Y$ integrables). No es necesaria: $X$ uniforme en $\{-1,0,1\}$ e $Y=X^2$ cumplen la igualdad y son dependientes.
- **¿Cuánto vale $\operatorname{Var}(X+Y)$?**
  Respuesta: $\operatorname{Var}(X)+\operatorname{Var}(Y)+2\operatorname{Cov}(X,Y)$.
- **¿Por qué la varianza del número de pólizas con siniestro en una muestra sin reemplazo es menor que la binomial?**
  Respuesta: Porque las indicadoras de cada extracción tienen covarianza negativa: $-p(1-p)/(N-1)$.
- **¿Qué dice $|\rho|=1$?**
  Respuesta: Que $Y=a+bX$ con probabilidad uno, con $b$ del signo de $\rho$.
- **¿Qué diferencia hay entre $E(Y\mid X=x)$ y $E(Y\mid X)$?**
  Respuesta: La primera es un número para cada $x$; la segunda es esa función evaluada en $X$, una variable aleatoria.
- **¿Qué dice la ley de la varianza total?**
  Respuesta: $\operatorname{Var}(Y)=E[\operatorname{Var}(Y\mid X)]+\operatorname{Var}(E[Y\mid X])$.
- **¿Qué fracción de la varianza del monto total viene del número de reclamos?**
  Respuesta: Dos tercios: $9\,000\,000$ de $13\,500\,000$.
- **¿Qué error cuadrático medio tiene la mejor recta para predecir $Y$ con $X$?**
  Respuesta: $\sigma_Y^2(1-\rho^2)$.
- **¿Cuándo coinciden la mejor recta y la esperanza condicional?**
  Respuesta: Cuando la función de regresión $E(Y\mid X=x)$ es una recta, como en la cartera, donde $E(S\mid N)=1500N$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué miden los coeficientes de correlación de Spearman y de Kendall y cuándo conviene usarlos en lugar del de Pearson?
   Pista: busca «Spearman Kendall rank correlation vs Pearson».
2. ¿Qué es la paradoja de Simpson y qué tiene que ver con promediar medias condicionales con pesos distintos?
   Pista: busca «Simpson's paradox law of total expectation weights».
3. ¿Por qué se llama «regresión» y qué observó Francis Galton con las estaturas de padres e hijos?
   Pista: busca «Galton regression toward the mean heights 1886».
4. ¿Qué es la información mutua y por qué detecta dependencias que la correlación no ve?
   Pista: busca «mutual information versus correlation nonlinear dependence».
5. ¿Qué dice el lema de Doob-Dynkin sobre las variables que son funciones de otra?
   Pista: busca «Doob–Dynkin lemma sigma(X)-measurable function of X».

## Para saber más

### Para saber más

- [Law of total variance](https://en.wikipedia.org/wiki/Law_of_total_variance) · la ley de la varianza total, su demostración y su lectura como varianza explicada, en inglés
- [Conditional expectation](https://en.wikipedia.org/wiki/Conditional_expectation) · la esperanza condicional, desde el caso discreto hasta la σ-álgebra, en inglés
- [Cauchy–Schwarz inequality](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality) · la desigualdad en sus versiones algebraica y probabilística, en inglés
- [numpy.cov](https://numpy.org/doc/stable/reference/generated/numpy.cov.html) · la matriz de covarianzas muestral en NumPy, en inglés
- [numpy.corrcoef](https://numpy.org/doc/stable/reference/generated/numpy.corrcoef.html) · el coeficiente de correlación muestral, en inglés
- [Regresión lineal en statsmodels](https://www.statsmodels.org/stable/regression.html) · mínimos cuadrados y sus diagnósticos en Python, en inglés
