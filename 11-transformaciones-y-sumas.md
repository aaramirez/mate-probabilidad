---
titulo: "Transformaciones de vectores aleatorios y convolución"
curso: "Probabilidad"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transformaciones de vectores aleatorios y convolución

*Un mes de la cartera trae un número al azar de reclamos, cada uno con un monto al azar, y a la aseguradora le importa sobre todo una cuenta: la suma. ¿Qué distribución tiene? Para responder hay que saber qué le pasa a la ley de un vector cuando se le aplica una función. En el caso discreto basta sumar la masa de las preimágenes; en el continuo, el **jacobiano** dice cuánto se estira o se encoge cada trocito del plano. De ahí salen la ley del máximo, del mínimo y del cociente, y la **convolución**, que da la ley de la suma de dos independientes y que las funciones generatrices convierten en un simple producto. El capítulo termina con el monto total del mes, una suma con un número aleatorio de sumandos y un átomo en cero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) resolvió el problema para una sola variable: si $Y=g(X)$, la ley de $Y$ sale de la de $X$ sumando masas o, con densidad y $g$ monótona, con la fórmula $f_Y(y)=f_X(g^{-1}(y))\,|(g^{-1})'(y)|$. El [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html) armó los vectores aleatorios, con su densidad conjunta, sus marginales y la independencia como factorización. Aquí se juntan las dos cosas: un vector $X=(X_1,\dots,X_n)^\top$ entra en una función $g:\mathbb R^n\to\mathbb R^m$, y se pide la ley de $Y=g(X)$. El caso más importante, con mucho, es la suma de dos variables independientes.

## Caso discreto: sumar la masa sobre las preimágenes

> **Imagínalo así.** Una urna de bolas numeradas se vacía en cajas según una regla: la bola $(i,j)$ va a la caja $i+j$. Para saber cuánto pesa una caja, no hace falta ninguna fórmula nueva: se suman los pesos de todas las bolas que fueron a parar allí.

**Proposición 11.1** (ley de una función de un vector discreto). Sea $X$ un vector aleatorio discreto con masa $p_X$ y sea $g:\mathbb R^n\to\mathbb R^m$ una función cualquiera. Entonces $Y=g(X)$ es discreto y su masa es

$$
p_Y(y)=P(g(X)=y)=\sum_{x\,:\,g(x)=y}p_X(x).\tag{11.1}
$$

**Demostración · [Proposición 11.1](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-discreto).** $X$ toma valores en un conjunto numerable $C$ con $P(X\in C)=1$, así que $g(X)$ toma valores en el conjunto numerable $g(C)$. El suceso $\{g(X)=y\}$ es la unión disjunta de los sucesos $\{X=x\}$ con $x\in C$ y $g(x)=y$, y la aditividad numerable da [(11.1)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-preimagen). $\blacksquare$

∎

La fórmula es la misma del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html); lo nuevo es que las preimágenes de un valor suelen ser muchas y estar desparramadas por el plano, y el trabajo consiste en describirlas bien.

**Ejemplo 11.2** (suma y máximo de dos dados). Sea $(D_1,D_2)$ el resultado de dos dados equilibrados e independientes: los 36 pares tienen masa $1/36$. La suma $Z=D_1+D_2$ vale $z$ en los pares de la diagonal $i+j=z$, que son $6-|z-7|$ para $z=2,\dots,12$:

$$
p_Z(z)=\frac{6-|z-7|}{36},\qquad z=2,\dots,12.
$$

El máximo $M=\max(D_1,D_2)$ vale $m$ en los pares de la «escuadra» que tiene su vértice en $(m,m)$: los $m$ pares con $i=m$ y $j\le m$, más los $m-1$ con $j=m$ e $i<m$. Así $p_M(m)=(2m-1)/36$, y $P(M=6)=11/36\approx0{,}306$.

*Diagrama: **Las preimágenes en la cuadrícula de dos dados.** A la izquierda, los 36 resultados como puntos de una cuadrícula de $6\times6$. Las diagonales $i+j=z$ van coloreadas: cada una es la preimagen de un valor de la suma, y la del 7, la más larga, tiene seis puntos. A la derecha, la masa de la suma como barras de alto $(6-|z-7|)/36$, cada barra con el color de su diagonal. Abajo, la escuadra de vértice $(4,4)$, la preimagen de $\max=4$, con sus siete puntos.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-1))

Un caso que vuelve en todo el capítulo: si $X$ e $Y$ son independientes y toman valores enteros, la preimagen de $\{X+Y=z\}$ es la diagonal $\{(k,z-k):k\in\mathbb Z\}$, y la independencia factoriza cada término:

$$
p_{X+Y}(z)=\sum_k p_X(k)\,p_Y(z-k).\tag{11.2}
$$

Esa suma es la **convolución discreta** (*discrete convolution*) de las dos masas; la sección de la convolución la estudia a fondo.

**Ejemplo 11.3** (la suma de dos Poisson independientes). Si $X\sim\text{Poi}(\lambda)$ e $Y\sim\text{Poi}(\mu)$ son independientes, [(11.2)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-conv-discreta) y el binomio de Newton dan

$$
p_{X+Y}(z)=\sum_{k=0}^{z}e^{-\lambda}\frac{\lambda^k}{k!}\,e^{-\mu}\frac{\mu^{z-k}}{(z-k)!}
=\frac{e^{-(\lambda+\mu)}}{z!}\sum_{k=0}^{z}\binom zk\lambda^k\mu^{z-k}
=e^{-(\lambda+\mu)}\frac{(\lambda+\mu)^z}{z!}.
$$

La suma es $\text{Poi}(\lambda+\mu)$.

**Observación 11.4** (La cartera). El número de siniestros de un mes es $N\sim\text{Bin}(200;\,0{,}02)$, que el [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) aproxima por $\text{Poi}(4)$. Con el modelo de Poisson y meses independientes, el número de siniestros de un bimestre es $\text{Poi}(8)$, y el de un año, $\text{Poi}(48)$. Con el modelo exacto pasa lo mismo, por otro camino: la suma de dos $\text{Bin}(200;\,0{,}02)$ independientes es $\text{Bin}(400;\,0{,}02)$, porque cuenta los siniestros entre 400 pólizas-mes independientes ([Ejercicio 11.1](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-ejr-vandermonde)).

## Caso continuo: el teorema del cambio de variable con el jacobiano

Con densidades no se pueden sumar masas puntuales: hay que seguir cómo cambia el **volumen**. Si $g$ estira una región pequeña al doble de su área, la misma probabilidad queda repartida en el doble de superficie, y la densidad se divide por dos. El factor de estiramiento local de una función diferenciable es el valor absoluto de su **jacobiano** (*Jacobian*), el determinante de la matriz de derivadas parciales. El cambio de variables en las integrales múltiples está en [Cálculo en varias variables, cap. 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html); aquí se usa tal cual.

*Diagrama: **El jacobiano mide cuánto se estira cada celda.** A la izquierda, el plano $(r,\theta)$ con una celda rectangular de lados $\Delta r$ y $\Delta\theta$. A la derecha, su imagen por $(r,\theta)\mapsto(r\cos\theta,\,r\sin\theta)$: un trozo de corona de área aproximada $r\,\Delta r\,\Delta\theta$. Dos celdas iguales a la izquierda, una cerca de $r=0{,}5$ y otra cerca de $r=2$, dan imágenes de áreas muy distintas: el factor es $|J|=r$. Debajo, la regla: la probabilidad de la celda se conserva, así que la densidad se divide por $|J|$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-3))

**Teorema 11.5** (cambio de variable para vectores). Sea $X$ un vector aleatorio de $\mathbb R^n$ con densidad $f_X$ y sea $U\subseteq\mathbb R^n$ un abierto con $P(X\in U)=1$. Sea $g:U\to V$ una biyección sobre un abierto $V$, de clase $C^1$, cuya inversa $h=g^{-1}:V\to U$ es de clase $C^1$ con jacobiano $J_h(y)=\det Dh(y)$ distinto de cero en todo $V$. Entonces $Y=g(X)$ tiene densidad

$$
f_Y(y)=f_X\bigl(h(y)\bigr)\,\bigl|J_h(y)\bigr|\,\mathbf 1_V(y).\tag{11.3}
$$

La idea: $P(Y\in B)$ es $P(X\in h(B))$, una integral de $f_X$ sobre $h(B)$; el cambio de variable $x=h(y)$ la convierte en una integral sobre $B$, y lo que queda adentro es la densidad buscada.

**Demostración · [Teorema 11.5](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-jacobiano).** Sea $B\subseteq V$ un boreliano. Como $g$ es biyectiva de $U$ en $V$ y $P(X\in U)=1$,

$$
P(Y\in B)=P\bigl(X\in h(B)\bigr)=\int_{h(B)}f_X(x)\,dx=\int_Bf_X\bigl(h(y)\bigr)\,|J_h(y)|\,dy,
$$

donde la última igualdad es el teorema del cambio de variables para integrales de funciones no negativas, aplicado al difeomorfismo $h:V\to U$. Si $B$ es un boreliano cualquiera de $\mathbb R^n$, $P(Y\in B)=P(Y\in B\cap V)$, porque $P(Y\in V)=1$. Así, la función de [(11.3)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-jacobiano) es no negativa, medible, y su integral sobre cada boreliano $B$ es $P(Y\in B)$: es una densidad de $Y$. $\blacksquare$

∎

En la práctica, el jacobiano que hay que calcular es el de la inversa. A veces es más cómodo el de $g$: por la regla de la cadena, $Dh(y)=\bigl(Dg(h(y))\bigr)^{-1}$, así que $|J_h(y)|=1/|J_g(h(y))|$.

**Ejemplo 11.6** (suma y diferencia de dos normales estándar). Sean $X,Y$ independientes, $N(0,1)$. Sea $(U,V)=(X+Y,\,X-Y)$. La inversa es $x=(u+v)/2$, $y=(u-v)/2$, con

$$
J_h=\det\begin{pmatrix}1/2&1/2\\1/2&-1/2\end{pmatrix}=-\tfrac12 .
$$

Como $x^2+y^2=(u^2+v^2)/2$,

$$
f_{U,V}(u,v)=\frac12\cdot\frac1{2\pi}e^{-(u^2+v^2)/4}=\frac1{\sqrt{4\pi}}e^{-u^2/4}\cdot\frac1{\sqrt{4\pi}}e^{-v^2/4}.
$$

La densidad factoriza: $U$ y $V$ son **independientes** y cada una es $N(0,2)$. Que la suma y la diferencia de dos variables iid sean independientes es una rareza de la normal (el [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html) explica por qué); con dos dados, la suma $12$ obliga a la diferencia $0$.

**Ejemplo 11.7** (la normal en coordenadas polares). Sean $X,Y$ independientes, $N(0,1)$, y sea $(R,\Theta)$ el punto $(X,Y)$ en polares, con $R>0$ y $\Theta\in(0,2\pi)$ (el semieje que falta tiene probabilidad cero). La inversa es $x=r\cos\theta$, $y=r\operatorname{sen}\theta$, con jacobiano $r$:

$$
f_{R,\Theta}(r,\theta)=\frac1{2\pi}e^{-r^2/2}\cdot r=\underbrace{r\,e^{-r^2/2}}_{r>0}\cdot\underbrace{\frac1{2\pi}}_{0<\theta<2\pi}.
$$

$R$ y $\Theta$ son independientes, $\Theta$ es uniforme en $(0,2\pi)$ y $R$ tiene la **densidad de Rayleigh** (*Rayleigh distribution*). Por el cap. 6, $R^2$ es $\text{Exp}(1/2)$: $P(R^2>t)=P(R>\sqrt t)=e^{-t/2}$.

Leído al revés, es una receta para fabricar normales: si $U_1,U_2$ son uniformes independientes en $(0,1)$, entonces $R=\sqrt{-2\ln U_1}$ tiene la ley de Rayleigh, $\Theta=2\pi U_2$ es uniforme, y $X=R\cos\Theta$, $Y=R\operatorname{sen}\Theta$ son dos normales estándar independientes. Es el **método de Box-Muller** (*Box–Muller transform*, 1958), con el que los laboratorios de este curso convierten el generador uniforme en normales.

> **Laboratorio interactivo: El jacobiano en el plano: aplica (x, y) → (x + y, x − y) o el paso a polares y mira deformarse una cuadrícula y cambiar el área de cada celda**
>
> Elige la transformación: la lineal $(x,y)\mapsto(x+y,\,x-y)$, el paso de polares $(r,\theta)\mapsto(r\cos\theta,\,r\operatorname{sen}\theta)$ o el de la gamma y la beta, $(s,b)\mapsto(bs,\,(1-b)s)$. A la izquierda, la cuadrícula del dominio con una celda resaltada; a la derecha, su imagen deformada. Mueve la celda con los deslizadores: la lectura compara el área de la imagen, medida en la figura, con $|J|$ por el área de la celda, y dice cuánto se divide la densidad en ese lugar.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-3

Cuando $g$ no es inyectiva, el dominio se parte en trozos donde sí lo es, y se suma, como en el caso discreto, sobre las preimágenes.

**Corolario 11.8** (cambio de variable por trozos). Supón que hay abiertos disjuntos $U_1,\dots,U_k$ con $P\bigl(X\in U_1\cup\dots\cup U_k\bigr)=1$ y que, en cada $U_i$, $g$ es una biyección de clase $C^1$ sobre un abierto $V_i$, con inversa $h_i$ de clase $C^1$ y jacobiano no nulo. Entonces

$$
f_Y(y)=\sum_{i=1}^{k}f_X\bigl(h_i(y)\bigr)\,|J_{h_i}(y)|\,\mathbf 1_{V_i}(y).
$$

**Demostración · [Corolario 11.8](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-trozos).** Para un boreliano $B$, $P(Y\in B)=\sum_iP(Y\in B,\ X\in U_i)=\sum_iP\bigl(X\in h_i(B\cap V_i)\bigr)$, porque los $U_i$ son disjuntos y cubren a $X$ con probabilidad uno. Cada término es $\int_{B}f_X(h_i(y))|J_{h_i}(y)|\mathbf 1_{V_i}(y)\,dy$ por la demostración del [Teorema 11.5](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-jacobiano), y se suman las integrales. $\blacksquare$

∎

Queda un caso frecuente: la función tiene **menos** coordenadas que el vector, como $Z=X+Y$ o $Z=X/Y$. El teorema pide una biyección, así que se completa $g$ con una **variable auxiliar** (*auxiliary variable*), por ejemplo $(Z,W)=(X+Y,\,Y)$, se aplica el teorema al par y se integra la variable auxiliar para quedarse con la marginal de $Z$. Las dos secciones que siguen lo hacen así. La otra salida es el **método de la función de distribución**: calcular $P(Z\le z)$ como una integral sobre la región $\{g\le z\}$ y derivar, que es lo natural para el máximo y el mínimo.

*Diagrama: **Qué camino tomar ante $Y=g(X)$.** Un diagrama de flujo de arriba abajo. Primera pregunta: ¿$X$ es discreto? Si sí, sumar la masa de las preimágenes. Si tiene densidad: ¿$g$ tiene tantas coordenadas como $X$? Si no, completar con variables auxiliares o ir a la función de distribución. Si sí: ¿$g$ es inyectiva? Si sí, fórmula del jacobiano; si no, partir el dominio en trozos inyectivos y sumar. Al costado, un atajo: si $g$ es una suma de independientes, convolución o producto de generatrices; si es un máximo o un mínimo, producto de funciones de distribución.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-2))

**Ejemplo 11.9** (gamma más gamma: el total y la proporción). Sean $X\sim\text{Gamma}(\alpha,\lambda)$ e $Y\sim\text{Gamma}(\beta,\lambda)$ independientes, con la misma tasa. Sea $S=X+Y$ y $B=X/(X+Y)$. La función va de $U=(0,\infty)^2$ a $V=(0,\infty)\times(0,1)$, con inversa $x=bs$, $y=(1-b)s$ y

$$
J_h=\det\begin{pmatrix}b&s\\1-b&-s\end{pmatrix}=-bs-s(1-b)=-s.
$$

Entonces

$$
f_{S,B}(s,b)=\frac{\lambda^{\alpha+\beta}}{\Gamma(\alpha)\Gamma(\beta)}(bs)^{\alpha-1}\bigl((1-b)s\bigr)^{\beta-1}e^{-\lambda s}\,s
=\underbrace{\frac{\lambda^{\alpha+\beta}s^{\alpha+\beta-1}e^{-\lambda s}}{\Gamma(\alpha+\beta)}}_{\text{Gamma}(\alpha+\beta,\lambda)}\cdot\underbrace{\frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)}b^{\alpha-1}(1-b)^{\beta-1}}_{\text{Beta}(\alpha,\beta)}.
$$

Tres conclusiones de una vez: $S\sim\text{Gamma}(\alpha+\beta,\lambda)$, $B\sim\text{Beta}(\alpha,\beta)$, y $S$ y $B$ son independientes. Como cada factor integra uno, sale además la identidad $\int_0^1b^{\alpha-1}(1-b)^{\beta-1}db=\Gamma(\alpha)\Gamma(\beta)/\Gamma(\alpha+\beta)$ que el [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) usa para normalizar la beta.

**Observación 11.10** (La cartera). Cada reclamo tiene monto $X\sim\text{Gamma}(2,\,1/750)$ en dólares, con media 1500, el modelo del [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html). Para dos reclamos independientes, el ejemplo dice que el total $X_1+X_2$ es $\text{Gamma}(4,\,1/750)$, con media 3000, y que la fracción del total que se lleva el primero, $X_1/(X_1+X_2)$, es $\text{Beta}(2,2)$, con densidad $6b(1-b)$, **independiente del total**. Saber que entre los dos sumaron 8000 dólares no dice nada sobre cómo se reparten: la proporción tiene la misma ley que si sumaran 800.

*Diagrama: **La demostración del cambio de variable, como cadena de igualdades.** Cuatro cajas en fila unidas por flechas: «$P(Y\in B)$»; «$P(X\in h(B))$», con la nota «$g$ biyectiva»; «$\int_{h(B)}f_X(x)\,dx$», con la nota «$X$ tiene densidad»; «$\int_Bf_X(h(y))|J_h(y)|\,dy$», con la nota «cambio de variables, $x=h(y)$». Una flecha final, «vale para todo boreliano $B$», lleva a la conclusión: lo que queda dentro de la integral es la densidad de $Y$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-4))

## Distribuciones de funciones de variables independientes: máximo, mínimo, cociente

El máximo y el mínimo de varias variables no tienen jacobiano cómodo, pero sí una función de distribución muy simple, porque «el máximo es a lo sumo $x$» quiere decir que **todas** lo son.

**Proposición 11.11** (máximo y mínimo de independientes). Sean $X_1,\dots,X_n$ independientes con funciones de distribución $F_1,\dots,F_n$, y sean $M=\max_iX_i$ y $m=\min_iX_i$. Entonces

$$
F_M(x)=\prod_{i=1}^nF_i(x),\qquad F_m(x)=1-\prod_{i=1}^n\bigl(1-F_i(x)\bigr).\tag{11.4}
$$

Si además son idénticamente distribuidas, con densidad $f$ y distribución $F$, el máximo y el mínimo tienen densidades $f_M=nF^{n-1}f$ y $f_m=n(1-F)^{n-1}f$.

**Demostración · [Proposición 11.11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-max-min).** $\{M\le x\}=\bigcap_i\{X_i\le x\}$, y por la independencia $P(M\le x)=\prod_iP(X_i\le x)$. Del mismo modo, $\{m>x\}=\bigcap_i\{X_i>x\}$, así que $P(m>x)=\prod_i(1-F_i(x))$. En el caso iid, $F_M=F^n$ y $F_m=1-(1-F)^n$ son derivables donde $F$ lo es, con las derivadas del enunciado; como $F^n$ es absolutamente continua cuando $F$ lo es, esas derivadas son densidades. $\blacksquare$

∎

**Ejemplo 11.12** (el máximo de n uniformes). Si $X_1,\dots,X_n$ son iid $U(0,1)$, entonces $F_M(x)=x^n$ y $f_M(x)=nx^{n-1}$ en $(0,1)$: el máximo es $\text{Beta}(n,1)$, con media $n/(n+1)$. El mínimo es $\text{Beta}(1,n)$, con media $1/(n+1)$. Con diez uniformes, el máximo queda en promedio en $0{,}909$ y el mínimo en $0{,}091$: los $n$ puntos parten el intervalo en $n+1$ tramos que, en promedio, miden lo mismo.

**Ejemplo 11.13** (el mínimo de exponenciales). Si $X_i\sim\text{Exp}(\lambda_i)$ son independientes, $P(m>x)=\prod_ie^{-\lambda_ix}=e^{-(\lambda_1+\dots+\lambda_n)x}$: el mínimo es $\text{Exp}(\lambda_1+\dots+\lambda_n)$. Si tres operarios atienden llamadas con tiempos exponenciales de media 4, 6 y 12 minutos, el primero en terminar lo hace en un tiempo exponencial de tasa $\tfrac14+\tfrac16+\tfrac1{12}=\tfrac12$: en promedio, dos minutos. El máximo, en cambio, no es exponencial: con $n$ exponenciales iid de tasa $\lambda$ su media es $\tfrac1\lambda\bigl(1+\tfrac12+\dots+\tfrac1n\bigr)$ ([Ejercicio 11.3](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-ejr-max-exp)).

*Diagrama: **Funciones de distribución del máximo y del mínimo de uniformes.** Un gráfico en $[0,1]$ con la diagonal $F(x)=x$ de una sola uniforme y, por debajo, las curvas $x^3$ y $x^{10}$ del máximo de tres y de diez, que se pegan al eje hasta cerca del 1 y suben de golpe al final. Por encima de la diagonal, $1-(1-x)^3$ y $1-(1-x)^{10}$, las del mínimo, que suben de golpe al principio. Una línea vertical en $x=0{,}8$ marca los valores $0{,}8$, $0{,}512$ y $0{,}107$: la probabilidad de que el máximo de uno, de tres o de diez no pase de $0{,}8$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-5))

> **Laboratorio interactivo: Máximo y mínimo: elige n y la distribución y mira la densidad del máximo y del mínimo de n independientes junto al histograma simulado**
>
> Elige la distribución de partida (uniforme en $(0,1)$, exponencial de tasa 1 o el monto de un reclamo, $\text{Gamma}(2,\,1/750)$), el número $n$ de variables y si quieres ver el máximo o el mínimo. La página simula 20 000 grupos de $n$ variables con la semilla que se muestra y dibuja el histograma junto a la densidad $nF^{n-1}f$ o $n(1-F)^{n-1}f$. La lectura compara la media simulada con la exacta. Sube $n$ y mira al máximo correrse hacia la cola de la derecha y al mínimo apretarse contra el borde izquierdo.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-4

**Observación 11.14** (La cartera). ¿Qué tan probable es que el reclamo más grande de un mes pase de 3000 dólares? Para un solo reclamo, $P(X>3000)=0{,}0916$ ([cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html)). Si el mes trae exactamente 4 reclamos, [(11.4)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-max-min) da $P(M>3000)=1-0{,}9084^4=0{,}3190$. Pero el número de reclamos es aleatorio, $N\sim\text{Poi}(4)$, independiente de los montos. Separando según el valor de $N$ (con $M=0$ si no hay reclamos),

$$
P(M\le x)=\sum_{n\ge0}P(N=n)\,F(x)^n=E\bigl(F(x)^N\bigr)=G_N\bigl(F(x)\bigr)=e^{-4(1-F(x))},
$$

con la generatriz de probabilidades $G_N(s)=e^{4(s-1)}$ del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html). Con $x=3000$, $P(M\le3000)=e^{-4\cdot0{,}0916}=0{,}6933$, y la probabilidad de algún reclamo de más de 3000 en el mes es $0{,}3067$: un poco menos que con 4 reclamos fijos. No es casualidad: $n\mapsto F(x)^n$ es convexa, y por la desigualdad de Jensen del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) $E\bigl(F(x)^N\bigr)\ge F(x)^{E(N)}$.

El cociente es el caso típico de la variable auxiliar.

**Proposición 11.15** (densidad del cociente). Sean $X$ e $Y$ independientes con densidades $f_X$ y $f_Y$. Entonces $Z=X/Y$ (definido con probabilidad uno, porque $P(Y=0)=0$) tiene densidad

$$
f_Z(z)=\int_{-\infty}^{\infty}|y|\,f_X(zy)\,f_Y(y)\,dy.\tag{11.5}
$$

**Demostración · [Proposición 11.15](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-cociente).** Sea $U=\{(x,y):y\ne0\}$, con $P((X,Y)\in U)=1$, y $g(x,y)=(x/y,\,y)$, una biyección de $U$ en sí mismo con inversa $h(z,w)=(zw,\,w)$, de clase $C^1$ y jacobiano $\det\begin{pmatrix}w&z\\0&1\end{pmatrix}=w\ne0$. Por el [Teorema 11.5](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-jacobiano) y la independencia, $(Z,W)$ tiene densidad $f_X(zw)f_Y(w)|w|$. La densidad marginal de $Z$ se obtiene integrando en $w$ ([cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html)), y es [(11.5)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-cociente). $\blacksquare$

∎

**Ejemplo 11.16** (el cociente de dos normales es Cauchy). Si $X,Y$ son independientes, $N(0,1)$, el integrando de [(11.5)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-cociente) es par en $y$, y

$$
f_Z(z)=\frac2{2\pi}\int_0^\infty y\,e^{-(1+z^2)y^2/2}\,dy=\frac1\pi\left[-\frac{e^{-(1+z^2)y^2/2}}{1+z^2}\right]_0^\infty=\frac1{\pi(1+z^2)}.
$$

$Z$ es $\text{Cauchy}(0,1)$, la variable sin media del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html). Dos variables con todos sus momentos producen, al dividirse, una sin ninguno: el denominador pasa cerca de cero con la frecuencia justa para que el cociente tenga colas de orden $1/z^2$. $P(|Z|>3)=0{,}2048$, contra $0{,}0027$ para una normal estándar.

*Diagrama: **La Cauchy frente a la normal: el peso de las colas.** Las densidades de la $N(0,1)$ y de la $\text{Cauchy}(0,1)$ en $[-6,6]$. La Cauchy es más baja en el centro, $1/\pi\approx0{,}318$ contra $0{,}399$, y mucho más alta en las colas. Las regiones $|z|>3$ van sombreadas bajo cada curva, con sus áreas: $0{,}0027$ para la normal y $0{,}2048$ para la Cauchy. Un recuadro recuerda de dónde sale: el cociente $X/Y$ de dos normales estándar independientes.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-6))

## La convolución: caso discreto, de densidades y de funciones de distribución

> **Imagínalo así.** Lanzas dos dados, uno rojo y uno azul, y quieres saber de cuántas maneras suman 9. Recorres los valores del rojo: si el rojo da 3, el azul tiene que dar 6; si da 4, el azul tiene que dar 5, y así. La convolución es exactamente ese recorrido: para cada valor del primero, el segundo queda obligado, y se suman las probabilidades de todas esas parejas.

**Definición 11.17** (convolución). La **convolución** (*convolution*) de dos masas en $\mathbb Z$ es $(p*q)(z)=\sum_kp(k)\,q(z-k)$. La de dos densidades es $(f*g)(z)=\int_{-\infty}^{\infty}f(z-y)\,g(y)\,dy$. La de dos funciones de distribución $F$ y $G$ es

$$
(F*G)(z)=\int_{\mathbb R}F(z-y)\,dG(y)=E\bigl(F(z-Y)\bigr),\qquad Y\sim G.\tag{11.6}
$$

Las tres son conmutativas (cambia $k$ por $z-k$, o $y$ por $z-y$) y asociativas, como la suma de variables que van a representar. La versión con funciones de distribución sirve para cualquier par de variables, discretas, continuas o mixtas.

**Teorema 11.18** (la ley de la suma de independientes es la convolución). Sean $X$ e $Y$ independientes, con funciones de distribución $F_X$ y $F_Y$. Entonces:

(a) $F_{X+Y}=F_X*F_Y$, es decir, $P(X+Y\le z)=E\bigl(F_X(z-Y)\bigr)$;

(b) si $X$ e $Y$ toman valores enteros, $p_{X+Y}=p_X*p_Y$;

(c) si $X$ tiene densidad $f_X$, $X+Y$ tiene densidad $z\mapsto E\bigl(f_X(z-Y)\bigr)$; en particular, si las dos tienen densidad, $f_{X+Y}=f_X*f_Y$.

La idea: se fija el valor de $Y$, y lo que falta es una probabilidad sobre $X$ solo; la independencia permite promediar después sobre $Y$ sin que $X$ se entere.

**Demostración · [Teorema 11.18](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-teo-conv).** (a) Por la independencia, la ley del par $(X,Y)$ es el producto $P_X\otimes P_Y$ de sus leyes marginales ([cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html)). El teorema de Fubini para funciones indicadoras no negativas ([Teoría de la medida, cap. 10](https://aaramirez.github.io/medida/10-medida-producto.html)) da

$$
P(X+Y\le z)=\iint\mathbf 1\{x+y\le z\}\,dP_X(x)\,dP_Y(y)=\int P_X\bigl((-\infty,z-y]\bigr)\,dP_Y(y)=\int F_X(z-y)\,dP_Y(y).
$$

(b) Es [(11.2)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-conv-discreta), deducida en la primera sección: $\{X+Y=z\}$ es la unión disjunta de los $\{X=k,\,Y=z-k\}$, y cada uno tiene probabilidad $p_X(k)p_Y(z-k)$.

(c) En (a), escribe $F_X(z-y)=\int_{-\infty}^{z-y}f_X(x)\,dx=\int_{-\infty}^{z}f_X(u-y)\,du$, con $x=u-y$. Por Fubini para funciones no negativas,

$$
P(X+Y\le z)=\int\!\!\int_{-\infty}^{z}f_X(u-y)\,du\,dP_Y(y)=\int_{-\infty}^{z}E\bigl(f_X(u-Y)\bigr)\,du.
$$

Una función cuya integral hasta $z$ es la función de distribución, para todo $z$, es una densidad. Si $Y$ tiene densidad $f_Y$, $E(f_X(u-Y))=\int f_X(u-y)f_Y(y)\,dy=(f_X*f_Y)(u)$. $\blacksquare$

∎

La parte (c) dice algo que sorprende la primera vez: basta que **uno** de los sumandos tenga densidad para que la suma la tenga. Sumarle a cualquier variable un error continuo independiente la «alisa».

**Ejemplo 11.19** (dos uniformes: la densidad triangular). Si $X,Y$ son iid $U(0,1)$, $f_X(z-y)f_Y(y)$ vale 1 cuando $0<y<1$ y $0<z-y<1$, es decir, para $y\in(\max(0,z-1),\,\min(1,z))$. La longitud de ese intervalo es la densidad de la suma:

$$
f_{X+Y}(z)=\begin{cases}z,&0\le z\le1,\\2-z,&1\le z\le2,\\0,&\text{en otro caso.}\end{cases}
$$

Dos densidades planas, con saltos en los bordes, dan una densidad continua con un pico. Una tercera uniforme da tres trozos de parábola con derivada continua ([Ejercicio 11.2](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-ejr-tres-uniformes)): cada convolución suaviza un grado más.

*Diagrama: **La convolución como una ventana que se desliza.** Arriba, la densidad $f_Y(y)$ de una uniforme en $(0,1)$, fija, y la densidad $f_X(z-y)$ como función de $y$: la misma uniforme reflejada y corrida hasta quedar en $(z-1,z)$, con $z=1{,}4$. La zona donde las dos se superponen, $(0{,}4;\,1)$, va sombreada; su área, $0{,}6$, es $f_{X+Y}(1{,}4)$. Abajo, la densidad triangular de la suma en $[0,2]$, con el punto $(1{,}4;\,0{,}6)$ marcado y una flecha que lo une con el área sombreada de arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-7))

> **Laboratorio interactivo: La convolución deslizante: mueve una densidad sobre la otra y mira construirse la densidad de la suma**
>
> Elige las dos densidades ($U(0,1)$, $\text{Exp}(1)$ o $N(0,1)$) y mueve $z$. Arriba, $f_Y(y)$ fija y $f_X(z-y)$ reflejada y corrida hasta $z$, con el producto $f_X(z-y)f_Y(y)$ sombreado; su área es $f_{X+Y}(z)$. Abajo, la densidad de la suma se va dibujando hasta el $z$ actual, sobre el histograma de 20 000 sumas simuladas con la semilla que se muestra. La lectura da el área calculada, la fracción simulada cerca de $z$ y la media y la varianza de la suma.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-1

**Ejemplo 11.20** (dos exponenciales: la gamma de forma 2). Si $X,Y$ son iid $\text{Exp}(\lambda)$, para $z>0$

$$
f_{X+Y}(z)=\int_0^z\lambda e^{-\lambda(z-y)}\,\lambda e^{-\lambda y}\,dy=\lambda^2e^{-\lambda z}\int_0^zdy=\lambda^2z\,e^{-\lambda z},
$$

que es la densidad $\text{Gamma}(2,\lambda)$. Por inducción, o por el ejemplo de la gamma y la beta, la suma de $n$ exponenciales iid de tasa $\lambda$ es $\text{Gamma}(n,\lambda)$.

**Observación 11.21** (La cartera). El monto de un reclamo, $\text{Gamma}(2,\,1/750)$, tiene la misma ley que la suma de dos exponenciales independientes de media 750 dólares. Es lo que usan los laboratorios del curso para simularlo: con dos uniformes $U_1,U_2$ del generador, $-750\ln U_1-750\ln U_2$ es un monto. Y el total de $n$ reclamos independientes es $\text{Gamma}(2n,\,1/750)$, la suma de $2n$ exponenciales: es la pieza que falta para el monto total del mes.

**Ejemplo 11.22** (una suma mixta). La parte (a) del teorema sirve sin densidades. Sea $B$ una Bernoulli de parámetro $1/2$ e $Y\sim U(0,1)$, independientes. La función $F_B(z-Y)$ vale $0$, $\tfrac12$ o $1$ según $z-Y$ sea negativo, esté en $[0,1)$ o sea al menos 1, así que $P(B+Y\le z)=E(F_B(z-Y))=\tfrac12P(z-1<Y\le z)+P(Y\le z-1)$, y para $z\in[0,2]$ sale $F_{B+Y}(z)=z/2$. La suma es $U(0,2)$: una moneda que elige la mitad del intervalo y una uniforme que se reparte en ella. Y por la parte (c), basta la densidad de $Y$ para que $B+Y$ tenga densidad, aunque $B$ sea discreta.

## Funciones generatrices y transformadas de Fourier y Laplace: la suma independiente se vuelve producto

Calcular convoluciones a mano es pesado: una suma o una integral por cada valor de $z$, y otra más por cada sumando que se agrega. Las funciones generatrices del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) cambian la convolución por un producto, porque $e^{t(X+Y)}=e^{tX}e^{tY}$.

**Proposición 11.23** (la transformada de una suma independiente es el producto). Sean $X$ e $Y$ independientes. Entonces, para todo $t\in\mathbb R$ y todo $s\in[-1,1]$ (en el caso de valores enteros no negativos),

$$
\varphi_{X+Y}(t)=\varphi_X(t)\,\varphi_Y(t),\qquad G_{X+Y}(s)=G_X(s)\,G_Y(s),\tag{11.7}
$$

y $M_{X+Y}(t)=M_X(t)M_Y(t)$ para todo $t$ en que las dos generatrices de momentos son finitas. Si $X,Y\ge0$, lo mismo vale para la **transformada de Laplace** (*Laplace transform*) $\mathcal L_X(s)=E(e^{-sX})$, $s\ge0$.

**Demostración · [Proposición 11.23](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-producto-transformadas).** Para funciones medibles $u$ y $v$, las variables $u(X)$ y $v(Y)$ son independientes, porque $\{u(X)\in A\}=\{X\in u^{-1}(A)\}$ y lo mismo para $v$. Si son integrables, $E\bigl(u(X)v(Y)\bigr)=E(u(X))\,E(v(Y))$: es el teorema de la esperanza del producto, que el [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html) demuestra en general. Con densidades basta Fubini: $\iint u(x)v(y)f_X(x)f_Y(y)\,dx\,dy=\int u f_X\cdot\int vf_Y$. Se aplica con $u(x)=e^{tx}$, $v(y)=e^{ty}$ para $M$; con $s^x$ y $s^y$ para $G$; con $e^{-sx}$ y $e^{-sy}$ para $\mathcal L$; y con $\cos$ y $\operatorname{sen}$ por separado para $\varphi$, porque $e^{it(x+y)}=e^{itx}e^{ity}$ y la esperanza de una variable compleja acotada es la de su parte real más $i$ por la de su parte imaginaria. $\blacksquare$

∎

Junto con la **unicidad** del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) (dos variables con la misma generatriz de momentos, finita cerca de cero, tienen la misma ley), la proposición reconoce sumas sin hacer ninguna integral.

**Ejemplo 11.24** (sumas reconocidas por su transformada). (a) **Poisson.** $G_X(s)=e^{\lambda(s-1)}$, así que $G_{X+Y}(s)=e^{(\lambda+\mu)(s-1)}$: otra vez $\text{Poi}(\lambda+\mu)$, ahora en una línea.

(b) **Normal.** Con $M(t)=e^{\mu t+\sigma^2t^2/2}$, $M_X(t)M_Y(t)=e^{(\mu_1+\mu_2)t+(\sigma_1^2+\sigma_2^2)t^2/2}$: la suma de normales independientes es $N(\mu_1+\mu_2,\,\sigma_1^2+\sigma_2^2)$. Las medias se suman y **las varianzas se suman**; las desviaciones, no.

(c) **Gamma.** Con $M(t)=\bigl(\lambda/(\lambda-t)\bigr)^\alpha$ para $t<\lambda$, $\text{Gamma}(\alpha,\lambda)+\text{Gamma}(\beta,\lambda)=\text{Gamma}(\alpha+\beta,\lambda)$, como en el ejemplo del jacobiano. Si las tasas son distintas, el producto no es de esa forma y la suma ya no es gamma.

(d) **Cauchy.** No tiene generatriz de momentos, pero sí característica: $\varphi(t)=e^{-|t|}$. La media de $n$ Cauchy iid tiene característica $\varphi(t/n)^n=e^{-|t|}$: es **otra vez** $\text{Cauchy}(0,1)$. Promediar mil Cauchy no reduce en nada la dispersión, un contraste con la ley de los grandes números del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html), que pide una media finita.

*Diagrama: **El mapa de las sumas de independientes.** Cajas para cada familia unidas por flechas rotuladas «suma de $n$ iid» o «suma de dos independientes». Bernoulli$(p)$ lleva a $\text{Bin}(n,p)$, y dos binomiales con el mismo $p$ suman binomial. $\text{Poi}(\lambda)+\text{Poi}(\mu)=\text{Poi}(\lambda+\mu)$. $\text{Geo}(p)$ (versión desde cero) lleva a $\text{BinNeg}(r,p)$. $\text{Exp}(\lambda)$ lleva a $\text{Gamma}(n,\lambda)$, y dos gammas con la misma tasa suman gamma; la chi-cuadrado, como gamma, hereda la regla. Normal más normal es normal. Cauchy: la media de $n$ es Cauchy. Una nota al pie: en todas, la prueba más corta es el producto de transformadas.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-8))

*Diagrama: **Las cuatro transformadas de este capítulo.** Una tabla con una fila por transformada: generatriz de probabilidades $E(s^X)$, para variables con valores $0,1,2,\dots$; generatriz de momentos $E(e^{tX})$, cuando es finita cerca de cero; transformada de Laplace $E(e^{-sX})$, para variables no negativas, siempre finita; función característica $E(e^{itX})$, para cualquier variable, siempre finita. Columnas: para quién sirve, si existe siempre, qué dan sus derivadas (probabilidades o momentos), y la misma última columna en todas: la transformada de $X+Y$ es el producto de las transformadas.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-9))

**Ejemplo 11.25** (n dados por su generatriz). Un dado tiene generatriz de probabilidades $g(s)=\tfrac16(s+s^2+\dots+s^6)$, y la suma de $n$ dados independientes, $g(s)^n$. El coeficiente de $s^z$ en ese polinomio es $P(\text{suma}=z)$. Con tres dados, el coeficiente de $s^{10}$ en $(s+\dots+s^6)^3$ es 27, así que $P(\text{suma}=10)=27/216=0{,}125$, igual que $P(\text{suma}=11)$. Multiplicar polinomios **es** convolucionar sus listas de coeficientes: es la misma cuenta escrita de dos maneras, y es lo que la práctica comprueba.

> **Laboratorio interactivo: Suma dados: agrega dados uno por uno y mira la forma de la distribución de la suma**
>
> Pulsa «Agregar un dado» o mueve el número de dados, de 1 a 12, y elige un dado equilibrado o uno cargado hacia el 6. La masa exacta de la suma, calculada por convolución, se dibuja con puntos sobre el histograma de 10 000 lanzamientos simulados con la semilla que se muestra. La lectura da la media y la varianza de la suma, que crecen como $n$ veces las de un dado, y la probabilidad del valor más frecuente. Mira cómo la forma se vuelve campana también con el dado cargado.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-2

La conexión con el análisis de Fourier es literal. Si $X$ tiene densidad $f$, su característica $\varphi_X(t)=\int e^{itx}f(x)\,dx$ es la **transformada de Fourier** (*Fourier transform*) de $f$, con la convención de signo de la probabilidad, y [(11.7)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-producto) es el **teorema de convolución** (*convolution theorem*) del análisis: la transformada de $f*g$ es el producto de las transformadas. La transformada de Laplace hace lo mismo para las variables no negativas, que son las de los montos y los tiempos de espera.

### Práctica (en la terminal): La suma de n dados por dos caminos

Vas a calcular la masa de la suma de $n$ dados con `numpy.convolve` y con el producto de generatrices en SymPy, y a comprobar que coinciden. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `suma_dados.py` dentro de `probabilidad`.

```
"""La suma de n dados por convolución (NumPy) y por generatriz de probabilidades (SymPy).

Uso: python suma_dados.py
"""
from fractions import Fraction

import matplotlib.pyplot as plt
import numpy as np
import sympy as sp

dado = np.full(6, 1 / 6)                     # masa de 1, 2, ..., 6
s = sp.symbols("s")
g = sum(s**k for k in range(1, 7)) / 6        # generatriz de un dado

fig, eje = plt.subplots(figsize=(8, 4.5))
masa = np.array([1.0])                        # masa de la suma de 0 dados: todo en 0
for n in range(1, 7):
    masa = np.convolve(masa, dado)            # suma de n dados: índice i <-> valor i + n
    poli = sp.Poly(sp.expand(g**n), s)
    exacta = [poli.coeff_monomial(s**z) for z in range(n, 6 * n + 1)]
    dif = max(abs(float(e) - m) for e, m in zip(exacta, masa))
    valores = np.arange(n, 6 * n + 1)
    media = (valores * masa).sum()
    var = ((valores - media) ** 2 * masa).sum()
    print(f"n = {n}: media {media:.2f}, varianza {var:.4f}, "
          f"máx |NumPy - SymPy| = {dif:.1e}")
    eje.plot(valores, masa, marker="o", ms=3, label=f"{n} dado(s)")

poli3 = sp.Poly(sp.expand(g**3), s)
print("Tres dados: P(10) =", Fraction(str(poli3.coeff_monomial(s**10))),
      " P(11) =", Fraction(str(poli3.coeff_monomial(s**11))))

eje.set_xlabel("suma")
eje.set_ylabel("probabilidad")
eje.set_title("La suma de n dados: convolución repetida")
eje.legend()
plt.tight_layout()
plt.savefig("suma_dados.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python suma_dados.py
```

3. Mira la tabla de la terminal y la figura `suma_dados.png`.

**Qué observar:** para cada $n$, la diferencia máxima entre la masa de `numpy.convolve` y los coeficientes del polinomio $g(s)^n$ de SymPy es cero o del orden de $10^{-17}$, el error de redondeo: los dos caminos dan los mismos coeficientes. La media sale $3{,}5n$ y la varianza $35n/12$ ($2{,}9167$ con un dado, $17{,}5$ con seis), y con tres dados $P(10)=P(11)=1/8$. En la figura, la escalera plana de un dado se vuelve triángulo con dos y campana con seis.

## El hilo del curso: el monto total como suma de reclamos

Ahora sí: el monto total del mes. No es una suma de un número fijo de términos, porque el número de reclamos también es aleatorio.

**Definición 11.26** (suma aleatoria y Poisson compuesta). Sean $X_1,X_2,\dots$ iid con distribución $F$ y sea $N$ una variable con valores en $\{0,1,2,\dots\}$, independiente de las $X_i$. La **suma aleatoria** (*random sum*) es $S=X_1+\dots+X_N$, con $S=0$ si $N=0$. Si $N\sim\text{Poi}(\lambda)$, la ley de $S$ se llama **Poisson compuesta** (*compound Poisson*).

*Diagrama: **Cómo se arma el monto total de un mes.** A la izquierda, el sorteo del número de reclamos $N\sim\text{Poi}(4)$, con ramas para $N=0,1,2,3,\dots$ y sus probabilidades $0{,}0183$; $0{,}0733$; $0{,}1465$; $0{,}1954$. La rama $N=0$ lleva directamente a $S=0$, el átomo. Cada rama $N=n\ge1$ lleva a $n$ montos gamma independientes y a su suma, $\text{Gamma}(2n,\,1/750)$. A la derecha, el resultado: la ley de $S$, una barra en cero de alto $0{,}0183$ más una densidad continua con media 6000 y cuantil 95 % cerca de 12 800.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-10))

**Teorema 11.27** (ley y generatriz de una suma aleatoria). Con las hipótesis de la definición, y escribiendo $F^{*n}$ para la convolución de $n$ copias de $F$ (con $F^{*0}=\mathbf 1_{[0,\infty)}$, la ley de la constante 0):

(a) $F_S(s)=\sum_{n\ge0}P(N=n)\,F^{*n}(s)$;

(b) $M_S(t)=G_N\bigl(M_X(t)\bigr)$ para todo $t$ con $M_X(t)$ finita y $M_X(t)$ en el dominio de $G_N$. Para la Poisson compuesta, $M_S(t)=\exp\bigl(\lambda(M_X(t)-1)\bigr)$.

**Demostración · [Teorema 11.27](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-teo-compuesta).** (a) Los sucesos $\{N=n\}$ parten $\Omega$. En $\{N=n\}$, $S=X_1+\dots+X_n$, y como $N$ es independiente del vector $(X_1,\dots,X_n)$,

$$
P(S\le s)=\sum_{n\ge0}P(N=n,\ X_1+\dots+X_n\le s)=\sum_{n\ge0}P(N=n)\,P(X_1+\dots+X_n\le s),
$$

y por el [Teorema 11.18](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-teo-conv), aplicado $n-1$ veces, $P(X_1+\dots+X_n\le s)=F^{*n}(s)$.

(b) Del mismo modo, como $e^{tS}\ge0$ y los $\{N=n\}$ son disjuntos,

$$
E(e^{tS})=\sum_{n\ge0}E\bigl(e^{t(X_1+\dots+X_n)}\mathbf 1_{\{N=n\}}\bigr)=\sum_{n\ge0}P(N=n)\,M_X(t)^n=G_N\bigl(M_X(t)\bigr),
$$

usando la independencia de $N$ y las $X_i$ y la [Proposición 11.23](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-producto-transformadas). Con $G_N(u)=e^{\lambda(u-1)}$ sale la fórmula de la Poisson compuesta. $\blacksquare$

∎

**Corolario 11.28** (media y varianza de la Poisson compuesta). Si $N\sim\text{Poi}(\lambda)$ y $M_X$ es finita cerca de cero, con $\mu=E(X)$, entonces $E(S)=\lambda\mu$ y $\operatorname{Var}(S)=\lambda E(X^2)$.

**Demostración · [Corolario 11.28](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-media-var-compuesta).** Sea $K(t)=\ln M_S(t)=\lambda(M_X(t)-1)$. Como $K'=M_S'/M_S$ y $K''=M_S''/M_S-(M_S'/M_S)^2$, en $t=0$ queda $K'(0)=E(S)$ y $K''(0)=E(S^2)-E(S)^2=\operatorname{Var}(S)$. Y derivando $\lambda(M_X(t)-1)$, $K'(0)=\lambda M_X'(0)=\lambda\mu$ y $K''(0)=\lambda M_X''(0)=\lambda E(X^2)$. $\blacksquare$

∎

**Observación 11.29** (La cartera). Con $N\sim\text{Poi}(4)$ y montos $\text{Gamma}(2,\,1/750)$, $E(X^2)=\operatorname{Var}(X)+\mu^2=1\,125\,000+2\,250\,000=3\,375\,000$, así que

$$
E(S)=4\cdot1500=6000,\qquad\operatorname{Var}(S)=4\cdot3\,375\,000=13\,500\,000,\qquad\sigma_S=3674{,}23 .
$$

La generatriz es $M_S(t)=\exp\bigl(4\bigl((1-750t)^{-2}-1\bigr)\bigr)$ para $t<1/750$. Y la ley es explícita, porque la suma de $n$ montos es $\text{Gamma}(2n,\,1/750)$:

$$
P(S=0)=e^{-4}=0{,}0183,\qquad P(S\le s)=e^{-4}+\sum_{n\ge1}e^{-4}\frac{4^n}{n!}\,P\bigl(\text{Gamma}(2n,\,1/750)\le s\bigr).
$$

Sumando la serie con SciPy, $P(S>12\,000)=0{,}0681$ y el cuantil 95 % es 12 801 dólares: un mes de cada veinte el total pasa de 12 800, más del doble de la media. $S$ no es discreta ni continua: es mixta, con un átomo en cero y densidad en $(0,\infty)$, como el pago con deducible del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html). De dónde viene cada parte de la varianza es una pregunta del [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html), y qué tan bien la aproxima una normal, del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html).

> **Laboratorio interactivo: El monto total: simula con semilla el número de reclamos y sus montos y mira el histograma del total, con su átomo en cero**
>
> Mueve la tasa $\lambda$ del número de reclamos (empieza en 4) y el número de meses simulados, hasta 100 000; los montos son $\text{Gamma}(2,\,1/750)$. La página sortea cada mes con la semilla que se muestra, por tandas, y dibuja el histograma del total con una barra aparte para el átomo $S=0$, junto a la densidad exacta de la serie del teorema. La lectura compara lo simulado con lo exacto: la media con $\lambda\mu$, la varianza con $\lambda E(X^2)$, $P(S=0)$ con $e^{-\lambda}$ y la cola $P(S>12\,000)$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-5

> **En la práctica.** **Frecuencia, severidad y la convolución en las aseguradoras.** Las aseguradoras tarifican con el **modelo colectivo** (*collective risk model*) de este capítulo: un modelo de **frecuencia** para el número de reclamos y otro de **severidad** para cada monto, que se combinan en la ley del total. Ese total no suele tener fórmula cerrada, y se calcula de tres maneras: por simulación de Monte Carlo, como el laboratorio; por la **recursión de Panjer** (*Panjer recursion*, 1981), una convolución discreta hecha con astucia; o con la **transformada rápida de Fourier** (*fast Fourier transform*, FFT), que aplica la [Proposición 11.23](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-producto-transformadas) a una versión discretizada de la severidad: transforma, eleva a la generatriz de la frecuencia y antitransforma. En Python, `numpy.convolve` hace la convolución directa y `scipy.signal.fftconvolve` la hace por Fourier, mucho más rápido para listas largas. La misma idea vive en el procesamiento de señales y de imágenes, donde filtrar es convolucionar con un núcleo, y en las redes convolucionales de visión por computador. Los modelos de riesgo y la probabilidad de ruina siguen en [Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html).

## Los estadísticos de orden de una muestra están en Inferencia estadística

El máximo y el mínimo de $X_1,\dots,X_n$ son los extremos de la muestra ordenada $X_{(1)}\le X_{(2)}\le\dots\le X_{(n)}$, los **estadísticos de orden** (*order statistics*). Aquí se calcularon los dos extremos, que salen de [(11.4)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-max-min) con una sola intersección de sucesos. La densidad del $k$-ésimo, la ley conjunta de varios, la mediana muestral y el rango, con su papel en la estimación y en los contrastes, están en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html). Generar variables a partir de uniformes, como hace Box-Muller, se estudia a fondo en [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html).

## Ejercicios

**Ejercicio 11.1** ★☆☆. Demuestra con la convolución discreta que si $X\sim\text{Bin}(m,p)$ e $Y\sim\text{Bin}(n,p)$ son independientes, entonces $X+Y\sim\text{Bin}(m+n,p)$. Hazlo otra vez con generatrices de probabilidades.

**Pista.** La identidad de Vandermonde: $\sum_k\binom mk\binom n{z-k}=\binom{m+n}z$.

**Solución.** $p_{X+Y}(z)=\sum_k\binom mkp^k(1-p)^{m-k}\binom n{z-k}p^{z-k}(1-p)^{n-z+k}=p^z(1-p)^{m+n-z}\sum_k\binom mk\binom n{z-k}$, y por Vandermonde es $\binom{m+n}zp^z(1-p)^{m+n-z}$. Con generatrices: $G_X(s)G_Y(s)=(1-p+ps)^m(1-p+ps)^n=(1-p+ps)^{m+n}$, la generatriz de $\text{Bin}(m+n,p)$, y la generatriz determina la masa. Para la cartera: dos meses independientes con $\text{Bin}(200;\,0{,}02)$ dan $\text{Bin}(400;\,0{,}02)$.

**Ejercicio 11.2** ★★☆. Calcula la densidad de la suma de tres uniformes independientes en $(0,1)$ y comprueba que es continua y con derivada continua.

**Pista.** Convoluciona la triangular con una uniforme: $f_3(z)=\int_{z-1}^{z}f_2(y)\,dy$.

**Solución.** $f_3(z)=z^2/2$ en $[0,1]$; $f_3(z)=(-2z^2+6z-3)/2$ en $[1,2]$; $f_3(z)=(3-z)^2/2$ en $[2,3]$. En $z=1$ los dos trozos valen $1/2$ y tienen derivada 1; en $z=2$, valen $1/2$ y tienen derivada $-1$. El máximo, en $z=3/2$, es $3/4$.

**Ejercicio 11.3** ★★☆. Sean $X_1,\dots,X_n$ iid $\text{Exp}(\lambda)$ y sea $M$ su máximo. Demuestra que $E(M)=\tfrac1\lambda\bigl(1+\tfrac12+\dots+\tfrac1n\bigr)$.

**Pista.** Por la falta de memoria, después del primer fallo quedan $n-1$ exponenciales nuevas: el tiempo entre el $k$-ésimo fallo y el siguiente es el mínimo de $n-k$ exponenciales.

**Solución.** Sean $X_{(1)}<\dots<X_{(n)}$ los valores ordenados. $X_{(1)}$ es el mínimo de $n$ exponenciales, $\text{Exp}(n\lambda)$, con media $1/(n\lambda)$. Por la falta de memoria del [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html), dado lo que pasó hasta $X_{(k)}$, las $n-k$ que siguen vivas empiezan de nuevo, y $X_{(k+1)}-X_{(k)}$ es el mínimo de $n-k$ exponenciales, con media $1/((n-k)\lambda)$. Sumando, $E(M)=\sum_{k=0}^{n-1}\frac1{(n-k)\lambda}=\frac1\lambda\sum_{j=1}^n\frac1j$. Con $n=10$ y $\lambda=1$, $E(M)=2{,}929$.

**Ejercicio 11.4** ★★☆. Sean $X\sim\text{Exp}(\lambda)$ e $Y\sim\text{Exp}(\mu)$ independientes. Demuestra que $P(X<Y)=\lambda/(\lambda+\mu)$ y que el mínimo es independiente del suceso $\{X<Y\}$.

**Pista.** Calcula $P(X<Y,\ \min(X,Y)>t)=\int_t^\infty\lambda e^{-\lambda x}e^{-\mu x}\,dx$.

**Solución.** $P(X<Y,\ X>t)=\int_t^\infty\lambda e^{-\lambda x}P(Y>x)\,dx=\frac{\lambda}{\lambda+\mu}e^{-(\lambda+\mu)t}$. Con $t=0$ sale $P(X<Y)=\lambda/(\lambda+\mu)$, y como $P(\min>t)=e^{-(\lambda+\mu)t}$, la igualdad dice $P(X<Y,\ \min>t)=P(X<Y)\,P(\min>t)$: independencia. En el ejemplo de los tres operarios, el de media 4 minutos es el primero en terminar con probabilidad $\frac{1/4}{1/2}=\frac12$.

**Ejercicio 11.5** ★★☆. Demuestra que si $X$ e $Y$ son independientes con densidades, $Z=XY$ tiene densidad $f_Z(z)=\int f_X(x)\,f_Y(z/x)\,\frac{dx}{|x|}$. Aplícalo a dos uniformes en $(0,1)$.

**Pista.** Usa la variable auxiliar $W=X$ y la inversa $(z,w)\mapsto(w,\,z/w)$.

**Solución.** La inversa $x=w$, $y=z/w$ tiene jacobiano $\det\begin{pmatrix}0&1\\1/w&-z/w^2\end{pmatrix}=-1/w$, y el teorema da $f_{Z,W}(z,w)=f_X(w)f_Y(z/w)/|w|$; se integra en $w$. Con uniformes, el integrando vale $1/x$ cuando $0<x<1$ y $0<z/x<1$, es decir, $z<x<1$: $f_Z(z)=\int_z^1\frac{dx}x=-\ln z$ en $(0,1)$.

**Ejercicio 11.6** ★★★. Sean $X_1,\dots,X_n$ iid $\text{Cauchy}(0,1)$. Demuestra que $\bar X=(X_1+\dots+X_n)/n$ es $\text{Cauchy}(0,1)$ y explica por qué esto no contradice la ley de los grandes números.

**Pista.** $\varphi_{X}(t)=e^{-|t|}$, y $\varphi_{aX}(t)=\varphi_X(at)$. La característica determina la ley (cap. 7).

**Solución.** Por la [Proposición 11.23](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-producto-transformadas), $\varphi_{X_1+\dots+X_n}(t)=e^{-n|t|}$, y $\varphi_{\bar X}(t)=e^{-n|t/n|}=e^{-|t|}$, la característica de la $\text{Cauchy}(0,1)$; por la unicidad, $\bar X$ tiene esa ley. La ley de los grandes números del cap. 13 supone que la media de cada sumando existe, y la Cauchy no tiene media: $E|X|=\int\frac{|x|}{\pi(1+x^2)}dx=\infty$.

**Ejercicio 11.7** ★★★. Repite el cálculo de la cartera con el modelo exacto $N\sim\text{Bin}(200;\,0{,}02)$ en lugar de $\text{Poi}(4)$: encuentra $M_S$, $E(S)$, $\operatorname{Var}(S)$ y $P(S=0)$, y compara con la Poisson compuesta.

**Pista.** $G_N(u)=(0{,}98+0{,}02u)^{200}$. Calcula $K(t)=\ln M_S(t)$ y derívala dos veces en cero.

**Solución.** $M_S(t)=\bigl(0{,}98+0{,}02M_X(t)\bigr)^{200}$ y $K(t)=200\ln(0{,}98+0{,}02M_X(t))$. Entonces $K'(0)=200\cdot0{,}02\,\mu=6000$ y $K''(0)=200\bigl(0{,}02E(X^2)-0{,}02^2\mu^2\bigr)=4\cdot3\,375\,000-0{,}08\cdot2\,250\,000=13\,320\,000$. $P(S=0)=0{,}98^{200}=0{,}0176$. La media no cambia, la varianza baja un 1,3 % (la binomial tiene varianza 3,92 y no 4) y el átomo baja de 0,0183 a 0,0176.

**Ejercicio 11.8** ★★☆. Usa el ejemplo de las polares para demostrar que si $X,Y$ son iid $N(0,1)$, entonces $X^2+Y^2\sim\text{Exp}(1/2)$, y deduce $P(X^2+Y^2>4)$.

**Pista.** $X^2+Y^2=R^2$.

**Solución.** Por el ejemplo, $R$ tiene densidad $re^{-r^2/2}$, y $P(R^2>t)=\int_{\sqrt t}^\infty re^{-r^2/2}dr=e^{-t/2}$: $R^2\sim\text{Exp}(1/2)$, que es la $\text{Gamma}(1,1/2)$, es decir, la $\chi^2_2$ del cap. 9. $P(X^2+Y^2>4)=e^{-2}=0{,}1353$: el punto $(X,Y)$ cae fuera del círculo de radio 2 con probabilidad 13,5 %.

## Con la IA

### Prompt para la IA: ¿Qué camino tomo?

```
Dame seis problemas de la forma «encuentra la ley de $g(X,Y)$» con variables y funciones variadas (sumas, cocientes, máximos, cambios a polares, funciones no inyectivas), sin resolverlos. Para cada uno yo diré qué método usaría: preimágenes, jacobiano, jacobiano por trozos, variable auxiliar, función de distribución o producto de generatrices. Corrígeme si elijo un camino que no funciona o uno mucho más largo que otro.
```

### Prompt para la IA: Revisa mi jacobiano

```
Te voy a pasar un cálculo de la densidad de una transformación de un vector aleatorio. Revisa que haya usado el jacobiano de la inversa (o el recíproco del de la función directa), que haya tomado su valor absoluto, que haya escrito bien la región imagen $V$ y que, si integré una variable auxiliar, los límites de integración salgan de esa región. Señala el primer error sin darme el resultado correcto.
```

## La idea clave

Para conocer la ley de una función de un vector aleatorio, en el caso discreto se suma la masa sobre las preimágenes, y en el continuo la densidad se corrige por el jacobiano, que mide cuánto estira la transformación cada trocito de espacio. El máximo y el mínimo de independientes salen de multiplicar funciones de distribución, y el cociente, de una variable auxiliar; dos normales estándar dan, al dividirse, una Cauchy. La suma de dos independientes tiene por ley la convolución de las leyes, que basta con que uno de los dos sumandos tenga densidad para producir una densidad. Las generatrices y las transformadas de Fourier y de Laplace convierten esa convolución en un producto, y con ellas el monto total del mes, una Poisson compuesta, tiene media 6000, varianza 13 500 000 y un átomo en cero. **La ley de una suma de independientes es la convolución de las leyes; en el mundo de las transformadas, un producto.**

## Pruébate

### Pruébate

- **¿Cuál es la masa del máximo de dos dados?**
  Respuesta: $P(M=m)=(2m-1)/36$, para $m=1,\dots,6$.
- **¿Qué jacobiano aparece en la fórmula de la densidad de $Y=g(X)$?**
  Respuesta: El de la inversa $h=g^{-1}$, en valor absoluto: $f_Y(y)=f_X(h(y))\,|J_h(y)|$.
- **¿Cuál es el jacobiano del paso a polares?**
  Respuesta: $r$: una celda $\Delta r\,\Delta\theta$ se convierte en un trozo de corona de área $r\,\Delta r\,\Delta\theta$.
- **Si $X$ y $Y$ son $N(0,1)$ independientes, ¿cómo son $X+Y$ y $X-Y$?**
  Respuesta: Independientes, y cada una $N(0,2)$.
- **¿Qué ley tiene el mínimo de exponenciales independientes de tasas $\lambda_1,\dots,\lambda_n$?**
  Respuesta: $\text{Exp}(\lambda_1+\dots+\lambda_n)$.
- **¿Qué ley tiene el cociente de dos normales estándar independientes?**
  Respuesta: $\text{Cauchy}(0,1)$.
- **¿Qué densidad tiene la suma de dos uniformes independientes en $(0,1)$?**
  Respuesta: La triangular: $z$ en $[0,1]$ y $2-z$ en $[1,2]$.
- **¿Por qué $M_{X+Y}=M_XM_Y$ cuando $X$ e $Y$ son independientes?**
  Respuesta: Porque $e^{t(X+Y)}=e^{tX}e^{tY}$ y la esperanza del producto de funciones de variables independientes es el producto de las esperanzas.
- **¿Cuánto valen la media y la varianza del monto total del mes?**
  Respuesta: $E(S)=\lambda\mu=6000$ y $\operatorname{Var}(S)=\lambda E(X^2)=13\,500\,000$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona la recursión de Panjer y para qué familias de distribuciones del número de reclamos vale?
   Pista: busca «Panjer recursion (a,b,0) class aggregate loss».
2. ¿Por qué la transformada rápida de Fourier calcula la convolución de dos listas de $m$ números en un tiempo del orden de $m\log m$ y no de $m^2$?
   Pista: busca «FFT convolution complexity Cooley-Tukey».
3. ¿Qué son las distribuciones estables y qué tienen en común la normal y la Cauchy cuando se suman copias independientes?
   Pista: busca «stable distribution Lévy normal Cauchy sums».
4. ¿Qué es la familia de Tweedie y por qué la Poisson compuesta con montos gamma se usa en los modelos lineales generalizados de seguros?
   Pista: busca «Tweedie distribution compound Poisson gamma generalized linear model insurance».
5. ¿Qué algoritmo usa NumPy para generar normales y por qué es más rápido que Box-Muller?
   Pista: busca «ziggurat algorithm normal random numbers Marsaglia».

## Para saber más

### Para saber más

- [Convolution of probability distributions](https://en.wikipedia.org/wiki/Convolution_of_probability_distributions) · la convolución de masas y densidades, con los casos conocidos, en inglés
- [Box–Muller transform](https://en.wikipedia.org/wiki/Box%E2%80%93Muller_transform) · la receta de las polares para generar normales y su forma polar de Marsaglia, en inglés
- [Compound Poisson distribution](https://en.wikipedia.org/wiki/Compound_Poisson_distribution) · la Poisson compuesta, su generatriz y sus momentos, en inglés
- [numpy.convolve](https://numpy.org/doc/stable/reference/generated/numpy.convolve.html) · la convolución discreta de la práctica, en inglés
- [scipy.signal.fftconvolve](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.fftconvolve.html) · la convolución por la transformada rápida de Fourier, en inglés
- [Introduction to Probability, de Grinstead y Snell](https://math.dartmouth.edu/~prob/prob/prob.pdf) · libro libre; el capítulo 7 trata las sumas de variables independientes, en inglés
