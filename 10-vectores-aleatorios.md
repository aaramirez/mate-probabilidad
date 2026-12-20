---
titulo: "Vectores aleatorios y distribución conjunta"
curso: "Probabilidad"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Vectores aleatorios y distribución conjunta

*Una póliza no es un número: es una ficha con varias casillas, como el tipo de vehículo, los reclamos del año y el monto de cada uno. Para estudiar varias variables a la vez hace falta su ley conjunta, que dice no solo cómo se reparte cada una, sino cómo se mueven juntas. Este capítulo define el vector aleatorio con los borelianos de ℝⁿ, la función de distribución conjunta con sus cuatro propiedades (la cuarta, la del rectángulo, no se deduce de las otras), la masa y la densidad conjuntas, las marginales que se leen en los márgenes y las condicionales, que en el caso continuo condicionan a sucesos de probabilidad cero. Termina con la independencia de variables y su prueba práctica: la densidad factoriza. La cartera gana su primera tabla de doble entrada: el tipo de póliza contra el número de reclamos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí cada variable vivía sola: su función de distribución, su masa o su densidad ([cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html)), sus momentos ([cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)), sus modelos ([cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) y [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html)). Este capítulo las junta. Usa la probabilidad condicional y la independencia de sucesos del [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html), las σ-álgebras del [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html) y, para las densidades, integrales dobles ([Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html)).

## Los borelianos de Rⁿ y el vector aleatorio

> **Imagínalo así.** La ficha de una póliza tiene varias casillas que se llenan a la vez cuando se elige la póliza: el tipo, los reclamos del año, el monto. Mirar cada casilla por separado es mirar una variable; mirar la ficha completa es mirar un vector. Lo que se pierde al separar las casillas es justo lo interesante: si las flotas reclaman más.

**Definición 10.1** (borelianos de ℝⁿ). La σ-álgebra de **Borel** de $\mathbb R^n$ (*Borel σ-algebra*), $\mathcal B(\mathbb R^n)$, es la generada por los abiertos de $\mathbb R^n$. Sus elementos son los **borelianos** (*Borel sets*).

**Proposición 10.2** (tres familias que generan los borelianos). $\mathcal B(\mathbb R^n)$ también es la σ-álgebra generada por los rectángulos $\prod_{i=1}^n(a_i,b_i]$ y la generada por los cuadrantes $\prod_{i=1}^n(-\infty,x_i]$.

**Demostración · [Proposición 10.2](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-generadores).** Sean $\mathcal C$ los cuadrantes y $\mathcal R$ los rectángulos. *Los cuadrantes son borelianos*: son cerrados. Luego $\sigma(\mathcal C)\subseteq\mathcal B(\mathbb R^n)$. *Los rectángulos están en $\sigma(\mathcal C)$*: en $\mathbb R^2$, $(a_1,b_1]\times(a_2,b_2]$ es el cuadrante de esquina $(b_1,b_2)$ menos la unión de los de esquinas $(a_1,b_2)$ y $(b_1,a_2)$; en $\mathbb R^n$ se quitan los $n$ cuadrantes que cambian una coordenada $b_i$ por $a_i$. *Los abiertos están en $\sigma(\mathcal R)$*: cada punto de un abierto $U$ está en un rectángulo con extremos racionales contenido en $U$, y como esos rectángulos son numerables, $U$ es una unión numerable de ellos. Así $\mathcal B(\mathbb R^n)\subseteq\sigma(\mathcal R)\subseteq\sigma(\mathcal C)\subseteq\mathcal B(\mathbb R^n)$. $\blacksquare$

∎

*Diagrama: **Tres maneras de generar los borelianos del plano.** A la izquierda, un cuadrante $(-\infty,x]\times(-\infty,y]$ sombreado hasta su esquina. Al centro, un rectángulo $(a_1,b_1]\times(a_2,b_2]$ como el cuadrante grande menos dos cuadrantes que se solapan. A la derecha, un disco abierto cubierto por rectángulos con extremos racionales cada vez más finos, que llenan el disco sin salirse. Cuadrantes, rectángulos y abiertos generan la misma σ-álgebra.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-2))

Hay más detalle sobre σ-álgebras generadas en [Teoría de la medida](https://aaramirez.github.io/medida/02-sigma-algebras.html). Lo que importa aquí es que basta revisar los cuadrantes.

**Definición 10.3** (vector aleatorio). Sea $(\Omega,\mathcal F,P)$ un espacio de probabilidad. Un **vector aleatorio** (*random vector*) es una función $X=(X_1,\dots,X_n)^\top:\Omega\to\mathbb R^n$ tal que $X^{-1}(B)=\{\omega:X(\omega)\in B\}\in\mathcal F$ para todo $B\in\mathcal B(\mathbb R^n)$. Su **ley** o **distribución conjunta** (*joint distribution*) es la probabilidad $P_X(B)=P(X\in B)$ en $\mathcal B(\mathbb R^n)$.

$P_X$ es una probabilidad porque las preimágenes respetan complementos y uniones numerables, igual que para una variable en el [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html).

**Teorema 10.4** (un vector es una lista de variables). $X=(X_1,\dots,X_n)^\top$ es un vector aleatorio si y solo si cada $X_i$ es una variable aleatoria.

La idea: los conjuntos cuya preimagen es un suceso forman una σ-álgebra, y basta que contenga a los cuadrantes.

**Demostración · [Teorema 10.4](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-componentes).** (⇒) $\{X_i\le x\}=X^{-1}\big(\mathbb R\times\cdots\times(-\infty,x]\times\cdots\times\mathbb R\big)$, y ese conjunto es cerrado, luego boreliano.

(⇐) Sea $\mathcal G=\{B\subseteq\mathbb R^n:X^{-1}(B)\in\mathcal F\}$. Como $X^{-1}(B^c)=X^{-1}(B)^c$ y $X^{-1}(\bigcup_kB_k)=\bigcup_kX^{-1}(B_k)$, $\mathcal G$ es una σ-álgebra. Contiene a los cuadrantes: $X^{-1}\big(\prod_i(-\infty,x_i]\big)=\bigcap_i\{X_i\le x_i\}\in\mathcal F$, porque cada $X_i$ es una variable. Entonces $\mathcal G\supseteq\sigma(\mathcal C)=\mathcal B(\mathbb R^n)$ por la [Proposición 10.2](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-generadores). $\blacksquare$

∎

*Diagrama: **Un vector aleatorio lleva sucesos a borelianos.** A la izquierda, el espacio muestral $\Omega$ como una mancha con algunos resultados $\omega$; a la derecha, el plano $\mathbb R^2$ con un rectángulo $B$. La flecha $X=(X_1,X_2)$ manda cada $\omega$ a un punto del plano, y la región de $\Omega$ que cae en $B$, sombreada, es el suceso $X^{-1}(B)$. Abajo y a la izquierda del plano, las proyecciones a los ejes son $X_1$ y $X_2$, cada una una variable aleatoria.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-1))

## La función de distribución conjunta y sus propiedades

**Definición 10.5** (función de distribución conjunta). La **función de distribución conjunta** (*joint cumulative distribution function*) de $X=(X_1,\dots,X_n)^\top$ es $F_X(x_1,\dots,x_n)=P(X_1\le x_1,\dots,X_n\le x_n)$, la probabilidad del cuadrante con esquina en $(x_1,\dots,x_n)$.

En lo que sigue, $n=2$ y el vector es $(X,Y)$; todo se extiende a $n$ con más índices.

**Proposición 10.6** (la probabilidad de un rectángulo). Si $a_1<b_1$ y $a_2<b_2$,

$$
P(a_1<X\le b_1,\ a_2<Y\le b_2)=F(b_1,b_2)-F(a_1,b_2)-F(b_1,a_2)+F(a_1,a_2).\tag{10.1}
$$

**Demostración · [Proposición 10.6](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-rectangulo).** Sean $C=\{X\le b_1,Y\le b_2\}$, $A_1=\{X\le a_1,Y\le b_2\}$ y $A_2=\{X\le b_1,Y\le a_2\}$. El suceso del rectángulo es $C\setminus(A_1\cup A_2)$ y $A_1\cup A_2\subseteq C$, así que su probabilidad es $P(C)-P(A_1)-P(A_2)+P(A_1\cap A_2)$ por inclusión y exclusión ([cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html)), con $A_1\cap A_2=\{X\le a_1,Y\le a_2\}$. $\blacksquare$

∎

*Diagrama: **Cuatro esquinas, cuatro signos.** Un rectángulo $(a_1,b_1]\times(a_2,b_2]$ con sus cuatro esquinas marcadas: $+F(b_1,b_2)$ arriba a la derecha, $-F(a_1,b_2)$ arriba a la izquierda, $-F(b_1,a_2)$ abajo a la derecha y $+F(a_1,a_2)$ abajo a la izquierda. Al lado, los tres cuadrantes de la cuenta: el grande, los dos que se restan y el chico que se restó dos veces y se devuelve.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-3))

**Teorema 10.7** (propiedades de la distribución conjunta). La función de distribución conjunta $F$ de $(X,Y)$ cumple:

1. es no decreciente en cada variable;
2. es continua por la derecha: si $x_k\downarrow x$ e $y_k\downarrow y$, entonces $F(x_k,y_k)\to F(x,y)$;
3. $F(x,y)\to0$ si $x\to-\infty$ o $y\to-\infty$, y $F(x,y)\to1$ si $x\to\infty$ e $y\to\infty$;
4. para todo rectángulo, el lado derecho de [(10.1)](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#eq:prob10-rectangulo) es mayor o igual que cero.

Además, las marginales se recuperan con un límite: $F_X(x)=\lim_{y\to\infty}F(x,y)$ y $F_Y(y)=\lim_{x\to\infty}F(x,y)$.

La idea: cada propiedad es la continuidad de la probabilidad ([cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html)) aplicada a una sucesión monótona de cuadrantes.

**Demostración · [Teorema 10.7](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-propiedades).** (1) Si $x\le x'$, el cuadrante de esquina $(x,y)$ está dentro del de esquina $(x',y)$. (2) Los sucesos $\{X\le x_k,Y\le y_k\}$ decrecen y su intersección es $\{X\le x,Y\le y\}$, porque $X\le x_k$ para todo $k$ equivale a $X\le x$; la continuidad por arriba da el límite. (3) Por la monotonía, basta tomar sucesiones. Si $x_k\downarrow-\infty$, $\{X\le x_k,Y\le y\}$ decrece a $\varnothing$. Si $x_k,y_k\uparrow\infty$, $\{X\le x_k,Y\le y_k\}$ crece a $\Omega$, porque cada $\omega$ tiene $X(\omega)$ e $Y(\omega)$ finitos. (4) Es una probabilidad, por la [Proposición 10.6](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-rectangulo). Para la marginal, si $y_k\uparrow\infty$, $\{X\le x,Y\le y_k\}$ crece a $\{X\le x\}$. $\blacksquare$

∎

Las tres primeras propiedades copian las del caso de una variable. La cuarta es nueva y no se deduce de las otras.

**Ejemplo 10.8** (monótona, continua y con los límites, pero no es una distribución). Sea $G(x,y)=1$ si $x\ge0$, $y\ge0$ y $x+y\ge1$, y $G(x,y)=0$ en otro caso. $G$ es no decreciente en cada variable, continua por la derecha (vale 1 en un cerrado) y tiene los límites de (3). Pero en el rectángulo $(0,1]\times(0,1]$, $G(1,1)-G(0,1)-G(1,0)+G(0,0)=1-1-1+0=-1$: le daría probabilidad negativa. Ningún vector tiene esa función de distribución.

*Diagrama: **La cuarta propiedad no sale de las otras.** El primer cuadrante con la región $x+y\ge1$ sombreada, donde $G=1$. El cuadrado $(0,1]\times(0,1]$ con los valores de $G$ en sus esquinas: $0$ en el origen y $1$ en las otras tres. La suma con signos da $-1$, una «probabilidad» negativa para el cuadrado.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-4))

Al revés, toda $F$ con las cuatro propiedades es la función de distribución de algún vector: la probabilidad se construye en los rectángulos con [(10.1)](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#eq:prob10-rectangulo) y se extiende a los borelianos con el teorema de extensión de [Teoría de la medida](https://aaramirez.github.io/medida/03-medidas.html). Y dos vectores con la misma $F$ tienen la misma ley, porque los cuadrantes forman un **π-sistema** (*π-system*, una familia cerrada por intersecciones finitas) que genera $\mathcal B(\mathbb R^2)$ y dos probabilidades que coinciden en él coinciden en todo (la unicidad del mismo capítulo).

> **Laboratorio interactivo: La distribución conjunta en el plano: arrastra la esquina (x, y) y mira la probabilidad del cuadrante, y la de un rectángulo con cuatro valores de F**
>
> Elige la ley (la densidad $x+y$ en el cuadrado unidad o la tabla de la cartera) y el modo. En «cuadrante», arrastra la esquina o usa los deslizadores: la región sombreada es $\{X\le x,Y\le y\}$ y su probabilidad es $F(x,y)$. En «rectángulo», arrastra las dos esquinas: la lectura arma [(10.1)](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#eq:prob10-rectangulo) con los cuatro valores de $F$. Con la tabla, $F$ salta al cruzar un punto con masa.
>
> Arrastra los puntos naranjas sobre la figura, o usa los deslizadores. En la cartera, T = 0 es particular y T = 1 es flota.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-lab-3

## Vectores discretos, continuos y mixtos; la densidad conjunta

**Definición 10.9** (vector discreto). $(X,Y)$ es **discreto** si toma valores en un conjunto numerable $S\subseteq\mathbb R^2$. Su **función de masa conjunta** (*joint probability mass function*) es $p(x,y)=P(X=x,Y=y)$, y $P((X,Y)\in B)=\sum_{(x,y)\in B\cap S}p(x,y)$.

**Observación 10.10** (La cartera). La cartera de 200 pólizas de auto ([cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html)) tenía 30 pólizas con siniestro el año pasado ([cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html)). Ahora se anota de qué tipo es cada una: **particular** o **flota de reparto**. Sea $T$ el tipo de una póliza elegida al azar ($T=0$ particular, $T=1$ flota) y $K$ su número de reclamos del año pasado. La tabla de conteos es esta:

|  | $K=0$ | $K=1$ | $K=2$ | total |
|---|---|---|---|---|
| particular | 142 | 15 | 3 | 160 |
| flota | 28 | 9 | 3 | 40 |
| total | 170 | 24 | 6 | 200 |

Dividiendo entre 200 sale la masa conjunta: $p(0,0)=0{,}71$, $p(0,1)=0{,}075$, $p(0,2)=0{,}015$, $p(1,0)=0{,}14$, $p(1,1)=0{,}045$, $p(1,2)=0{,}015$. La fila del total repite los 30 siniestros: $24+6$.

*Diagrama: **La tabla de la cartera con sus márgenes.** La tabla de doble entrada tipo por reclamos, en probabilidades, con las celdas sombreadas según su tamaño. A la derecha, la columna de totales, $0{,}8$ y $0{,}2$, es la marginal del tipo; abajo, la fila de totales, $0{,}85$, $0{,}12$ y $0{,}03$, es la marginal de los reclamos. Debajo de la tabla, la fila de las flotas dividida entre $0{,}2$: $0{,}70$, $0{,}225$, $0{,}075$, la condicional de los reclamos dado que la póliza es una flota.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-6))

**Definición 10.11** (densidad conjunta). $(X,Y)$ es **continuo** (o absolutamente continuo) si existe una función $f\ge0$, la **densidad conjunta** (*joint probability density function*), con

$$
P\big((X,Y)\in B\big)=\iint_Bf(x,y)\,dx\,dy\qquad\text{para todo }B\in\mathcal B(\mathbb R^2).\tag{10.2}
$$

Por la unicidad de la sección anterior, basta pedirlo para los cuadrantes: $F(x,y)=\int_{-\infty}^x\int_{-\infty}^yf(u,v)\,dv\,du$. Donde $f$ es continua, $f=\frac{\partial^2F}{\partial x\,\partial y}$. La densidad no es una probabilidad: $f(x,y)\,\Delta x\,\Delta y$ es, aproximadamente, la probabilidad de un rectángulo chico alrededor de $(x,y)$.

**Ejemplo 10.12** (la densidad x + y). $f(x,y)=x+y$ en $[0,1]^2$ es una densidad: $\int_0^1\int_0^1(x+y)\,dy\,dx=\frac12+\frac12=1$. Para $x,y\in[0,1]$, $F(x,y)=\int_0^x\int_0^y(u+v)\,dv\,du=\frac{xy(x+y)}{2}$, y $P(X\le\frac12,Y\le\frac12)=\frac18$.

**Ejemplo 10.13** (los dos primeros reclamos). Si los reclamos llegan según un proceso de Poisson de tasa 1 por semana, el instante $X$ del primero y el $Y$ del segundo tienen densidad conjunta $f(x,y)=e^{-y}$ en $0<x<y$ (el proceso es de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/temario.html); aquí se toma la densidad como dato). Integra 1: $\int_0^\infty\int_0^ye^{-y}\,dx\,dy=\int_0^\infty ye^{-y}dy=1$.

Que cada coordenada sea continua no hace continuo al vector. Si $U\sim U(0,1)$, el vector $(U,U)$ vive en la diagonal, un conjunto de área cero; ninguna densidad le da probabilidad 1, porque la integral de cualquier $f$ sobre un conjunto de área cero es 0. Su función de distribución es $F(x,y)=\min(x,y)$ en el cuadrado (ejercicio 10.7). Y hay vectores **mixtos**, con una coordenada discreta y otra continua, como el tipo de una póliza y el monto de su reclamo: se describen con $P(T=t)$ y una densidad del monto para cada tipo.

## Distribuciones y densidades marginales

Las **marginales** (*marginal distributions*) son las leyes de cada coordenada por separado. Se llaman así porque en una tabla se escriben en los márgenes.

**Proposición 10.14** (marginales). Si $(X,Y)$ es discreto, $p_X(x)=\sum_yp(x,y)$ y $p_Y(y)=\sum_xp(x,y)$. Si $(X,Y)$ tiene densidad $f$, entonces $X$ e $Y$ tienen densidades

$$
f_X(x)=\int_{-\infty}^{\infty}f(x,y)\,dy,\qquad f_Y(y)=\int_{-\infty}^{\infty}f(x,y)\,dx.\tag{10.3}
$$

**Demostración · [Proposición 10.14](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-marginales).** Discreto: $\{X=x\}$ es la unión disjunta numerable de los $\{X=x,Y=y\}$. Con densidad: para $A\in\mathcal B(\mathbb R)$, $P(X\in A)=P\big((X,Y)\in A\times\mathbb R\big)=\iint_{A\times\mathbb R}f=\int_A\Big(\int_{\mathbb R}f(x,y)\,dy\Big)dx$, por Tonelli, porque $f\ge0$ ([Teoría de la medida](https://aaramirez.github.io/medida/10-medida-producto.html)). Entonces $f_X$ cumple la definición de densidad de $X$. $\blacksquare$

∎

En la cartera, la marginal del tipo es $P(T=0)=0{,}8$ y $P(T=1)=0{,}2$, y la de los reclamos, $P(K=0)=0{,}85$, $P(K=1)=0{,}12$ y $P(K=2)=0{,}03$, con $E(K)=0{,}18$. En los dos primeros reclamos, $f_X(x)=\int_x^\infty e^{-y}dy=e^{-x}$ y $f_Y(y)=\int_0^ye^{-y}dx=ye^{-y}$: el primero es $\text{Exp}(1)$ y el segundo $\text{Gamma}(2,1)$, la suma de dos esperas exponenciales del [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html).

La conjunta determina las marginales. Al revés no.

**Ejemplo 10.15** (marginales uniformes, conjuntas distintas). Para $\theta\in[-1,1]$, $f_\theta(x,y)=1+\theta(1-2x)(1-2y)$ en $[0,1]^2$ es una densidad (es no negativa porque $|(1-2x)(1-2y)|\le1$) y, como $\int_0^1(1-2y)\,dy=0$, sus dos marginales son $U(0,1)$ para todo $\theta$. Es la familia de **Farlie-Gumbel-Morgenstern** (*FGM copula*). Con $\theta=0$ es el par independiente; con $\theta>0$, valores chicos de $X$ acompañan valores chicos de $Y$: $P(X\le\frac12,Y\le\frac12)=\frac14+\frac{\theta}{16}$. Los vectores $(U,U)$ y $(U,1-U)$ también tienen marginales uniformes.

*Diagrama: **Tres conjuntas, las mismas marginales.** Tres cuadrados unidad sombreados según la densidad FGM con $\theta=-1$, $0$ y $1$: con $\theta=-1$ la masa se carga en las esquinas opuestas a la diagonal, con $\theta=0$ es pareja y con $\theta=1$ se carga cerca de la diagonal. Sobre cada cuadrado y a su derecha, la misma marginal plana, $U(0,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-5))

> **Laboratorio interactivo: Marginales iguales, conjuntas distintas: mueve la dependencia y mira cómo las marginales no cambian**
>
> Elige la familia (FGM, o una mezcla con la diagonal: con probabilidad $|d|$, $Y=X$ si $d>0$ o $Y=1-X$ si $d<0$) y mueve la dependencia $d$. La página simula 3000 puntos con semilla y dibuja la nube, con los histogramas de $X$ arriba y de $Y$ a la derecha. La lectura compara $P(X\le\frac12,Y\le\frac12)$ teórica y simulada con el $\frac14$ de la independencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-lab-2

Una ley conjunta con marginales uniformes se llama **cópula** (*copula*). El teorema de Sklar (1959) dice que toda conjunta se escribe con sus marginales y una cópula; se usa en finanzas y en seguros para modelar la dependencia aparte de las marginales, y se estudia en [Análisis multivariante](https://aaramirez.github.io/mate-multivariante/temario.html) y en [Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html).

> **Laboratorio interactivo: Las marginales en los márgenes: mira una tabla de doble entrada sumar filas y columnas y escribir las marginales a los lados**
>
> Pulsa «Sumar» para ver sumar cada fila y cada columna de la tabla de la cartera y escribir los totales en los márgenes. Elige qué se muestra: probabilidades, condicionales por fila o por columna, o el producto de las marginales. Mueve «hacia la independencia» para acercar la tabla al producto de sus marginales: las celdas cambian y los márgenes no. La gráfica compara la condicional de los reclamos en cada tipo con la marginal.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-lab-4

## Distribuciones condicionales: caso discreto y caso con densidad conjunta

En el caso discreto, la condicional es la del [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html).

**Definición 10.16** (condicional discreta). Si $p_X(x)>0$, la **masa condicional** (*conditional probability mass function*) de $Y$ dado $X=x$ es $p_{Y\mid X}(y\mid x)=P(Y=y\mid X=x)=\dfrac{p(x,y)}{p_X(x)}$.

En la cartera, dividiendo cada fila por su total: si la póliza es particular, $K$ vale 0, 1, 2 con probabilidades $0{,}8875$, $0{,}09375$ y $0{,}01875$, con media $0{,}131$; si es una flota, $0{,}70$, $0{,}225$ y $0{,}075$, con media $0{,}375$. Una flota tiene $P(K\ge1)=0{,}30$; una particular, $0{,}1125$.

Con densidad, $P(X=x)=0$ para todo $x$ y la fórmula del cap. 4 no se puede usar. Se define la condicional como el cociente de densidades, y se justifica con un límite.

**Definición 10.17** (densidad condicional). Si $(X,Y)$ tiene densidad $f$ y $f_X(x)>0$, la **densidad condicional** (*conditional density*) de $Y$ dado $X=x$ es

$$
f_{Y\mid X}(y\mid x)=\frac{f(x,y)}{f_X(x)}.\tag{10.4}
$$

**Proposición 10.18** (la condicional es una densidad y recompone la conjunta). (a) Para cada $x$ con $f_X(x)>0$, $y\mapsto f_{Y\mid X}(y\mid x)$ es una densidad. (b) $f(x,y)=f_X(x)\,f_{Y\mid X}(y\mid x)$. (c) $f_Y(y)=\int f_{Y\mid X}(y\mid x)\,f_X(x)\,dx$. (d) $f_{X\mid Y}(x\mid y)=\dfrac{f_{Y\mid X}(y\mid x)\,f_X(x)}{f_Y(y)}$ si $f_Y(y)>0$. (e) Si $f_X$ y $u\mapsto\int_{-\infty}^yf(u,v)\,dv$ son continuas en $x$, con $f_X(x)>0$, entonces $P(Y\le y\mid x\le X\le x+h)\to\int_{-\infty}^yf_{Y\mid X}(v\mid x)\,dv$ cuando $h\downarrow0$.

**Demostración · [Proposición 10.18](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-cond-props).** (a) Es no negativa e integra $f_X(x)/f_X(x)=1$ por [(10.3)](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#eq:prob10-marginal). (b) Es la definición. (c) Es [(10.3)](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#eq:prob10-marginal) con (b). (d) Se aplica (b) en los dos órdenes, $f_X(x)f_{Y\mid X}(y\mid x)=f(x,y)=f_Y(y)f_{X\mid Y}(x\mid y)$; es la regla de Bayes del [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html) para densidades. (e) $P(Y\le y\mid x\le X\le x+h)=\dfrac{\frac1h\int_x^{x+h}\int_{-\infty}^yf(u,v)\,dv\,du}{\frac1h\int_x^{x+h}f_X(u)\,du}$. Numerador y denominador son promedios en $[x,x+h]$ de funciones continuas en $x$, así que tienden a sus valores en $x$: $\int_{-\infty}^yf(x,v)\,dv$ y $f_X(x)$. El cociente es $\int_{-\infty}^yf_{Y\mid X}(v\mid x)\,dv$. $\blacksquare$

∎

**Ejemplo 10.19** (condicionar en los dos primeros reclamos). Con $f(x,y)=e^{-y}$ en $0<x<y$: $f_{Y\mid X}(y\mid x)=\frac{e^{-y}}{e^{-x}}=e^{-(y-x)}$ para $y>x$. Dado que el primer reclamo llegó en $x$, la espera hasta el segundo, $Y-x$, es $\text{Exp}(1)$: otra vez la falta de memoria. Al revés, $f_{X\mid Y}(x\mid y)=\frac{e^{-y}}{ye^{-y}}=\frac1y$ en $0<x<y$: sabiendo que el segundo llegó en $y$, el primero es $U(0,y)$.

*Diagrama: **Cortar y renormalizar.** A la izquierda, el triángulo $0<x<y$ sombreado según $e^{-y}$, más oscuro abajo, con una recta vertical en $x=1$. A la derecha, dos curvas sobre el eje $y$: el corte $f(1,y)=e^{-y}$ para $y>1$, bajo y punteado, de área $f_X(1)=e^{-1}$, y la condicional $e^{-(y-1)}$, la misma forma dividida entre esa área, que empieza en 1 y tiene área 1.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-7))

> **Laboratorio interactivo: Una densidad conjunta en tres dimensiones: córtala en x fijo y mira la densidad condicional que queda, renormalizada**
>
> Elige la densidad ($x+y$ en el cuadrado, $e^{-y}$ en $0<x<y$, o la uniforme en un triángulo) y mueve $x_0$. A la izquierda, la superficie $z=f(x,y)$ en 3D con el corte en $x=x_0$ resaltado; arrastra sobre ella o usa «Girar la vista». A la derecha, el corte $f(x_0,y)$ punteado y la condicional $f(x_0,y)/f_X(x_0)$ sólida. La lectura da $f_X(x_0)$, el área del corte, y la fórmula de la condicional.
>
> Arrastra sobre la superficie para girarla (también con el dedo), o usa «Girar la vista».
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-lab-1

La condicional dado un suceso de probabilidad cero depende de cómo se describe ese suceso: condicionar a $X=x$ como límite de franjas verticales no es lo mismo que condicionar al mismo conjunto descrito con otra variable. La versión rigurosa, la esperanza condicional respecto de una σ-álgebra, está en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html), y la esperanza condicional $E(Y\mid X)$ en el [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html).

## Independencia de variables aleatorias y la factorización de la densidad

**Definición 10.20** (independencia de variables). Las variables $X_1,\dots,X_n$ son **independientes** (*independent random variables*) si

$$
P(X_1\in B_1,\dots,X_n\in B_n)=\prod_{i=1}^nP(X_i\in B_i)\qquad\text{para todos }B_1,\dots,B_n\in\mathcal B(\mathbb R).\tag{10.5}
$$

Una familia infinita es independiente si lo es cada subfamilia finita.

Son infinitas condiciones, una por cada elección de borelianos. El criterio siguiente las reduce a los cuadrantes.

**Teorema 10.21** (criterio de la función de distribución). $X$ e $Y$ son independientes si y solo si $F(x,y)=F_X(x)F_Y(y)$ para todos $x,y\in\mathbb R$. En el caso discreto, si y solo si $p(x,y)=p_X(x)p_Y(y)$ para todos $x,y$.

La idea: dos probabilidades que coinciden en los cuadrantes coinciden en todos los borelianos; se aplica una vez en cada coordenada.

**Demostración · [Teorema 10.21](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-criterio-F).** (⇒) Se toman $B_1=(-\infty,x]$ y $B_2=(-\infty,y]$.

(⇐) Fija $y$ y compara, en $\mathcal B(\mathbb R)$, las medidas finitas $\mu(A)=P(X\in A,Y\le y)$ y $\nu(A)=P(X\in A)F_Y(y)$. Coinciden en las semirrectas $(-\infty,x]$ y en $\mathbb R$, que forman un π-sistema que genera $\mathcal B(\mathbb R)$. Por el teorema de unicidad de medidas ([Teoría de la medida](https://aaramirez.github.io/medida/03-medidas.html)), $\mu=\nu$: $P(X\in A,Y\le y)=P(X\in A)F_Y(y)$ para todo boreliano $A$ y todo $y$. Ahora fija $A$ y repite el argumento en la segunda coordenada con $B\mapsto P(X\in A,Y\in B)$ y $B\mapsto P(X\in A)P(Y\in B)$: coinciden en las semirrectas, luego en todo $\mathcal B(\mathbb R)$.

Discreto: (⇒) con $B_1=\{x\}$ y $B_2=\{y\}$. (⇐) $P(X\in A,Y\in B)=\sum_{x\in A}\sum_{y\in B}p_X(x)p_Y(y)=P(X\in A)P(Y\in B)$. $\blacksquare$

∎

**Teorema 10.22** (la densidad factoriza). Sea $(X,Y)$ con densidad conjunta $f$. Son equivalentes:

1. $X$ e $Y$ son independientes;
2. $f(x,y)=f_X(x)f_Y(y)$ salvo en un conjunto de área cero;
3. existen funciones $g,h\ge0$ con $f(x,y)=g(x)h(y)$ salvo en un conjunto de área cero.

La idea: de (3) a (2), integrar cada variable dice que $g$ y $h$ son las marginales salvo constantes; de (2) a (1), integrar sobre cuadrantes da el criterio de la $F$; de (1) a (2), la densidad de una ley es única salvo en un conjunto de área cero.

**Demostración · [Teorema 10.22](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-factorizacion).** (2 ⇒ 3) Con $g=f_X$, $h=f_Y$.

(3 ⇒ 2) Sean $c_g=\int g$ y $c_h=\int h$. Por Tonelli, $1=\iint f=c_gc_h$, así que las dos son finitas y positivas. Por [(10.3)](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#eq:prob10-marginal), $f_X(x)=g(x)c_h$ y $f_Y(y)=h(y)c_g$, y entonces $f_X(x)f_Y(y)=g(x)h(y)c_gc_h=g(x)h(y)=f(x,y)$.

(2 ⇒ 1) Por Tonelli, $F(x,y)=\int_{-\infty}^x\int_{-\infty}^yf_X(u)f_Y(v)\,dv\,du=F_X(x)F_Y(y)$, y el [Teorema 10.21](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-criterio-F) da la independencia.

(1 ⇒ 2) Si son independientes, la función $f_X(x)f_Y(y)$ integra sobre cada cuadrante $F_X(x)F_Y(y)=F(x,y)$, lo mismo que $f$. Por la unicidad de medidas, las dos integrales coinciden en todo boreliano $B$. Dos funciones integrables con la misma integral en todo boreliano coinciden salvo en un conjunto de medida cero ([Teoría de la medida](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html)): basta integrar en $B=\{f>f_Xf_Y\}$ y en $B=\{f<f_Xf_Y\}$. $\blacksquare$

∎

**Corolario 10.23** (el soporte delata la dependencia). Si $X$ e $Y$ son independientes con densidad, el conjunto $\{f>0\}$ es, salvo área cero, un producto $A\times B$ con $A=\{f_X>0\}$ y $B=\{f_Y>0\}$. En particular, si $f$ es positiva en un triángulo y nula fuera, $X$ e $Y$ son dependientes, aunque la fórmula de $f$ sea una constante.

**Demostración · [Corolario 10.23](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-soporte).** Por el [Teorema 10.22](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-factorizacion), $f=f_Xf_Y$ salvo área cero, y $f_X(x)f_Y(y)>0$ si y solo si $x\in A$ e $y\in B$. Un triángulo no es un producto $A\times B$, salvo área cero: contendría, con dos de sus puntos, $(x_1,y_1)$ y $(x_2,y_2)$, también los de esquinas cruzadas $(x_1,y_2)$ y $(x_2,y_1)$. $\blacksquare$

∎

**Ejemplo 10.24** (constante en el triángulo y aun así dependientes). La uniforme en $\{0<y<x<1\}$ tiene $f=2$ allí. Sus marginales son $f_X(x)=2x$ y $f_Y(y)=2(1-y)$, y su producto $4x(1-y)$ no es $f$. Directamente: $P(X<\frac12,\,Y>\frac12)=0$, pero $P(X<\frac12)\,P(Y>\frac12)=\frac14\cdot\frac14=\frac1{16}$. En cambio, la uniforme en el cuadrado, $f=1=1\cdot1$, sí factoriza. Lo mismo pasa con los dos primeros reclamos: $e^{-y}$ en $0<x<y$ «parece» depender solo de $y$, pero el soporte es un triángulo y $X$ e $Y$ son dependientes.

*Diagrama: **Cuadrado contra triángulo.** A la izquierda, la uniforme en el cuadrado unidad, con sus marginales planas en los bordes: el producto de las marginales vuelve a dar el cuadrado. A la derecha, la uniforme en el triángulo bajo la diagonal, con marginales $2x$ (rampa que sube) y $2(1-y)$ (rampa que baja): su producto es positivo en todo el cuadrado, también en el triángulo de arriba, sombreado en naranja, donde la conjunta vale cero.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-8))

> **Laboratorio interactivo: ¿Factoriza? Mueve el soporte de una densidad uniforme del cuadrado al triángulo y mira que las variables pasan a ser dependientes aunque la fórmula sea constante**
>
> Mueve $t$ de 0 a 1: el soporte es $\{0\le x\le1,\ 0\le y\le1-tx\}$, del cuadrado ($t=0$) al triángulo ($t=1$), y la densidad es la constante $1/(1-t/2)$. La gráfica dibuja el soporte, 2000 puntos simulados con semilla, las marginales en los bordes y, en naranja, la región donde el producto de las marginales es positivo y la conjunta vale cero. La lectura compara $P(X>0{,}8,\,Y>0{,}8)$ con el producto de las marginales.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-lab-5

**Proposición 10.25** (funciones de independientes). Si $X$ e $Y$ son independientes y $g,h:\mathbb R\to\mathbb R$ son borelianas, $g(X)$ y $h(Y)$ son independientes.

**Demostración · [Proposición 10.25](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-funciones).** $P(g(X)\in A,h(Y)\in B)=P(X\in g^{-1}(A),\,Y\in h^{-1}(B))=P(X\in g^{-1}(A))\,P(Y\in h^{-1}(B))$, porque $g^{-1}(A)$ y $h^{-1}(B)$ son borelianos. $\blacksquare$

∎

En la cartera, $T$ y $K$ no son independientes: $p(1,0)=0{,}14$ y $p_T(1)p_K(0)=0{,}2\cdot0{,}85=0{,}17$. La celda más alejada en proporción es la de las flotas con dos reclamos: $0{,}015$ frente a $0{,}006$, dos veces y media.

*Diagrama: **¿Son independientes?** Un diagrama de flujo. Si el vector es discreto, se compara cada celda $p(x,y)$ con $p_X(x)p_Y(y)$: basta una celda distinta para la dependencia. Si tiene densidad, primero se mira el soporte: si no es un producto $A\times B$, son dependientes. Si lo es, se intenta escribir $f(x,y)=g(x)h(y)$: si se puede, son independientes; si no, dependientes. En cualquier caso, el criterio general es $F=F_XF_Y$ en todo el plano.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-9))

### Práctica (en la terminal): La tabla conjunta de la cartera con NumPy

Vas a armar la tabla del tipo de póliza y el número de reclamos, sacar marginales y condicionales, y compararla con el producto de las marginales. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `tabla_conjunta.py` y ejecútalo con `python tabla_conjunta.py`.

```
"""Tabla conjunta del tipo de póliza y el número de reclamos del año en la cartera de 200 pólizas:
marginales, condicionales y comparación con el producto de las marginales.

Uso: python tabla_conjunta.py
"""
import numpy as np

tipos = ["particular", "flota"]
reclamos = [0, 1, 2]
conteos = np.array([[142, 15, 3],      # particular
                    [28, 9, 3]])       # flota de reparto
n = conteos.sum()
p = conteos / n                         # masa conjunta p(t, k)

p_tipo = p.sum(axis=1)                  # marginal del tipo: suma de cada fila
p_rec = p.sum(axis=0)                   # marginal de los reclamos: suma de cada columna
print("pólizas:", n)
print("marginal del tipo:     ", {t: round(float(v), 4) for t, v in zip(tipos, p_tipo)})
print("marginal de reclamos:  ", {k: round(float(v), 4) for k, v in zip(reclamos, p_rec)})

cond = p / p_tipo[:, None]              # p(k | t): cada fila dividida entre su marginal
for t, fila in zip(tipos, cond):
    print(f"reclamos | {t:10s}: {fila.round(4)}   media {fila @ reclamos:.4f}")

producto = np.outer(p_tipo, p_rec)      # lo que habría si fueran independientes
print("\n celda              conjunta  producto  cociente")
for i, t in enumerate(tipos):
    for j, k in enumerate(reclamos):
        print(f" {t:10s} k = {k}    {p[i, j]:.4f}    {producto[i, j]:.4f}    {p[i, j] / producto[i, j]:.2f}")

# ¿Cuánto se alejan 200 pólizas por puro azar si de verdad fueran independientes?
rng = np.random.default_rng(2026)
sims = rng.multinomial(n, producto.ravel(), size=10_000).reshape(-1, 2, 3)
obs = conteos[1, 1:].sum()                          # flotas con al menos un reclamo
esp = n * producto[1, 1:].sum()
print(f"\nflotas con al menos un reclamo: observadas {obs}, esperadas si fueran independientes {esp:.1f}")
print(f"de 10 000 carteras independientes simuladas, una fracción {np.mean(sims[:, 1, 1:].sum(axis=1) >= obs):.4f} llega a {obs} o más")
```

2. Mira la salida. En esta máquina fue:

```
pólizas: 200
marginal del tipo:      {'particular': 0.8, 'flota': 0.2}
marginal de reclamos:   {0: 0.85, 1: 0.12, 2: 0.03}
reclamos | particular: [0.8875 0.0938 0.0188]   media 0.1313
reclamos | flota     : [0.7   0.225 0.075]   media 0.3750

 celda              conjunta  producto  cociente
 particular k = 0    0.7100    0.6800    1.04
 particular k = 1    0.0750    0.0960    0.78
 particular k = 2    0.0150    0.0240    0.62
 flota      k = 0    0.1400    0.1700    0.82
 flota      k = 1    0.0450    0.0240    1.88
 flota      k = 2    0.0150    0.0060    2.50

flotas con al menos un reclamo: observadas 12, esperadas si fueran independientes 6.0
de 10 000 carteras independientes simuladas, una fracción 0.0182 llega a 12 o más
```

**Qué observar:** las marginales son las sumas de filas y columnas (`axis=1` y `axis=0`), y cada condicional es su fila dividida entre el total de la fila. Las celdas que más se alejan del producto son las de las flotas con reclamos, con cocientes de 1,88 y 2,50: el doble de lo que daría la independencia. La simulación con semilla 2026 dice que, si tipo y reclamos fueran independientes, apenas un 1,8 % de las carteras tendría 12 o más flotas con reclamos. Decidir con ese número es un contraste de hipótesis, tema de [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html).

## Independencia de eventos frente a independencia de variables

La independencia de sucesos del [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html) y la de variables son la misma idea a distintas escalas. Para un suceso $A$, la indicadora $\mathbf 1_A$ es una variable que solo dice si $A$ ocurrió.

**Proposición 10.26** (sucesos e indicadoras). Los sucesos $A$ y $B$ son independientes si y solo si las variables $\mathbf 1_A$ y $\mathbf 1_B$ son independientes.

**Demostración · [Proposición 10.26](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-indicadoras).** (⇐) $P(A\cap B)=P(\mathbf 1_A=1,\mathbf 1_B=1)=P(A)P(B)$. (⇒) Por el [Teorema 10.21](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-criterio-F), hay que revisar las cuatro celdas. $(1,1)$ es la hipótesis. $(1,0)$: $P(A\cap B^c)=P(A)-P(A\cap B)=P(A)(1-P(B))=P(A)P(B^c)$. $(0,1)$ es simétrica, y $(0,0)$: $P(A^c\cap B^c)=1-P(A\cup B)=1-P(A)-P(B)+P(A)P(B)=P(A^c)P(B^c)$. $\blacksquare$

∎

Así, la independencia de dos variables es la de todos los pares de sucesos que ellas determinan, $\{X\in A\}$ y $\{Y\in B\}$, y no la de un solo par. Con tres o más, la diferencia entre «dos a dos» y «todas juntas» del cap. 4 reaparece.

**Ejemplo 10.27** (dos a dos, pero no las tres). Lanza dos monedas justas independientes, $X,Y\in\{0,1\}$, y sea $Z=1$ si coinciden y $Z=0$ si no. Cada par es independiente: por ejemplo, $P(X=1,Z=1)=P(X=1,Y=1)=\frac14=P(X=1)P(Z=1)$, y lo mismo en las otras celdas y con $(Y,Z)$. Pero $P(X=1,Y=1,Z=0)=0\ne\frac18$: las tres no son independientes, porque $X$ e $Y$ juntas determinan $Z$.

*Diagrama: **Dos a dos sí, las tres no.** A la izquierda, los cuatro resultados de las dos monedas en una cuadrícula $2\times2$, cada uno con probabilidad $\frac14$ y su valor de $Z$: 1 en la diagonal y 0 fuera. A la derecha, los ocho vértices de un cubo $\{0,1\}^3$: solo cuatro tienen probabilidad $\frac14$ y los otros cuatro, vacíos, tienen 0. Las tres caras proyectadas, una por par, quedan parejas, con $\frac14$ en cada celda; el cubo entero no lo está.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#10-diagrama-10))

En la cartera, el supuesto del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html) de que las pólizas tienen siniestro en el mes de manera independiente es independencia de las 200 indicadoras como variables, todas juntas: eso es lo que hace a $N\sim\text{Bin}(200;0{,}02)$ en el [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html). Y la independencia no es lo mismo que la falta de correlación del [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html): es mucho más.

> **En la práctica.** **Tablas conjuntas y dependencia en el software.** En pandas, `pd.crosstab(df.tipo, df.reclamos, margins=True, normalize=True)` arma la tabla conjunta con sus marginales, y en **SQL** (*Structured Query Language*, el lenguaje de consultas de las bases de datos) es un `GROUP BY tipo, reclamos`; NumPy suma marginales con `axis`. `scipy.stats.contingency.expected_freq` calcula el producto de las marginales que usa el contraste de independencia. `numpy.histogram2d` estima una densidad conjunta con datos, y `scipy.stats.gaussian_kde` la suaviza. Las cópulas están en `statsmodels.distributions.copula` y modelan la dependencia entre los ramos de una aseguradora o entre los activos de una cartera de inversión. En Lean, mathlib define la independencia de dos variables con `ProbabilityTheory.IndepFun` y la de una familia con `ProbabilityTheory.iIndepFun`.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Con la tabla de la cartera, calcula $P(T=\text{flota}\mid K\ge1)$ y compárala con $P(T=\text{flota})$.

**Pista.** Mira la columna de los reclamos: 30 pólizas tienen al menos uno.

**Solución.** $P(T=1\mid K\ge1)=\frac{9+3}{30}=0{,}4$, el doble de $P(T=1)=0{,}2$: saber que una póliza reclamó hace el doble de probable que sea una flota.

**Ejercicio 10.2** ★☆☆. Sea $f(x,y)=c(x+y)$ en $[0,1]^2$. Encuentra $c$, las marginales y decide si $X$ e $Y$ son independientes.

**Pista.** Usa el [Ejemplo 10.12](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-ej-xy) y la [Proposición 10.14](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-marginales).

**Solución.** $c=1$. $f_X(x)=x+\frac12$ y $f_Y(y)=y+\frac12$. Como $(x+\frac12)(y+\frac12)\ne x+y$ (en $(0,0)$ vale $\frac14$ y $f$ vale 0), no son independientes.

**Ejercicio 10.3** ★★☆. Demuestra las cotas de Fréchet: $\max\{F_X(x)+F_Y(y)-1,\,0\}\le F(x,y)\le\min\{F_X(x),F_Y(y)\}$.

**Pista.** La de arriba es monotonía; la de abajo, $P(A\cap B)\ge P(A)+P(B)-1$.

**Solución.** $\{X\le x,Y\le y\}$ está dentro de $\{X\le x\}$ y de $\{Y\le y\}$. Y $P(A\cap B)=P(A)+P(B)-P(A\cup B)\ge P(A)+P(B)-1$, con $A=\{X\le x\}$ y $B=\{Y\le y\}$. Los vectores $(U,U)$ y $(U,1-U)$ alcanzan las cotas.

**Ejercicio 10.4** ★★☆. Con $f(x,y)=e^{-y}$ en $0<x<y$, calcula $P(Y>2X)$: la probabilidad de que el segundo reclamo tarde más que el doble del primero.

**Pista.** Integra primero en $y$ desde $2x$.

**Solución.** $\int_0^\infty\int_{2x}^\infty e^{-y}\,dy\,dx=\int_0^\infty e^{-2x}dx=\frac12$. Con la condicional: $Y-X$ es $\text{Exp}(1)$ dado $X=x$, y $P(Y-X>X\mid X=x)=e^{-x}$; integrando con $f_X(x)=e^{-x}$ sale $\frac12$.

**Ejercicio 10.5** ★★☆. Comprueba que $f_\theta$ del [Ejemplo 10.15](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-fgm) es una densidad para $|\theta|\le1$ y calcula $P(X\le\frac12,Y\le\frac12)$.

**Pista.** $\int_0^{1/2}(1-2x)\,dx=\frac14$.

**Solución.** $f_\theta\ge1-|\theta|\ge0$ e integra $1+\theta\cdot0\cdot0=1$. $P=\frac14+\theta\big(\int_0^{1/2}(1-2x)\,dx\big)^2=\frac14+\frac{\theta}{16}$.

**Ejercicio 10.6** ★★★. Demuestra que si $X$ es independiente de sí misma, entonces es constante con probabilidad 1.

**Pista.** Aplica el [Teorema 10.21](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-criterio-F) con $x=y$.

**Solución.** $F_X(x)=P(X\le x,X\le x)=F_X(x)^2$, así que $F_X(x)\in\{0,1\}$ para todo $x$. Como $F_X$ es no decreciente, continua por la derecha, con límites 0 y 1, salta de 0 a 1 en un único punto $c=\inf\{x:F_X(x)=1\}$, y $P(X=c)=1$.

**Ejercicio 10.7** ★★★. Sea $U\sim U(0,1)$. Demuestra que $(U,U)$ tiene $F(x,y)=\min(x,y)$ en $[0,1]^2$ y que no tiene densidad conjunta, aunque sus dos coordenadas la tengan.

**Pista.** Si tuviera densidad $f$, ¿cuánto valdría $P(X=Y)$?

**Solución.** $F(x,y)=P(U\le x,U\le y)=P(U\le\min(x,y))=\min(x,y)$. Si hubiera $f$, $P(X=Y)=\iint_{\{x=y\}}f=0$, porque la diagonal tiene área cero; pero $P(X=Y)=1$.

**Ejercicio 10.8** ★★☆. Sea $(X,Y)$ uniforme en el disco unidad. Calcula $f_X$ y explica sin cuentas por qué $X$ e $Y$ no son independientes.

**Pista.** El corte vertical en $x$ mide $2\sqrt{1-x^2}$.

**Solución.** $f=\frac1\pi$ en el disco, así que $f_X(x)=\frac2\pi\sqrt{1-x^2}$ en $[-1,1]$, y lo mismo $f_Y$. El soporte, un disco, no es un producto $A\times B$: por el [Corolario 10.23](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-soporte), son dependientes. Por ejemplo, $P(X>0{,}8,\,Y>0{,}8)=0$ y las marginales dan un producto positivo.

**Ejercicio 10.9** ★★★. Sean $X$ e $Y$ independientes, $X\sim\text{Exp}(\lambda)$ e $Y\sim\text{Exp}(\mu)$. Escribe su densidad conjunta y calcula $P(X<Y)$.

**Pista.** Por el [Teorema 10.22](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html#prob10-factorizacion), la conjunta es el producto. Integra en la región $x<y$.

**Solución.** $f(x,y)=\lambda\mu e^{-\lambda x-\mu y}$ en $x,y>0$. $P(X<Y)=\int_0^\infty\lambda e^{-\lambda x}\int_x^\infty\mu e^{-\mu y}\,dy\,dx=\int_0^\infty\lambda e^{-(\lambda+\mu)x}dx=\frac{\lambda}{\lambda+\mu}$.

## Con la IA

### Prompt para la IA: Tablas para practicar

```
Dame una tabla de doble entrada de 2 por 3 con conteos inventados de un tema de seguros o de una tienda. Pídeme las marginales, una condicional por fila y una por columna, y que decida si las variables son independientes. Corrige cada número y, si me equivoco, dime qué fila o columna sumé mal.
```

### Prompt para la IA: ¿Independientes o no?

```
Proponme densidades conjuntas, una por vez, algunas con soporte rectangular y otras con soporte triangular o circular, y pregúntame si las variables son independientes. Pídeme que justifique con el soporte o con la factorización, y explícame el error si la fórmula me engañó.
```

## La idea clave

Un vector aleatorio es una lista de variables definidas en el mismo espacio, y su ley se decide en los cuadrantes: la función de distribución conjunta, con cuatro propiedades, la última la del rectángulo. La masa o la densidad conjunta dan las marginales, que se obtienen sumando o integrando la otra variable, y las condicionales, que son cortes renormalizados. La independencia es la factorización: de la $F$, de la masa o de la densidad, y el soporte de la densidad la delata en un vistazo. En la cartera, el tipo de póliza y el número de reclamos son dependientes: las flotas reclaman casi el triple. **La conjunta determina las marginales, pero las marginales no determinan la conjunta: la dependencia es información extra.**

## Pruébate

### Pruébate

- **¿Qué familia de conjuntos basta revisar para saber que $(X,Y)$ es un vector aleatorio?**
  Respuesta: Los cuadrantes $(-\infty,x]\times(-\infty,y]$: basta que cada coordenada sea una variable.
- **¿Qué propiedad de la distribución conjunta no tiene análogo en una variable?**
  Respuesta: La del rectángulo: $F(b_1,b_2)-F(a_1,b_2)-F(b_1,a_2)+F(a_1,a_2)\ge0$.
- **¿Cómo se obtiene la densidad de $X$ a partir de la conjunta?**
  Respuesta: Integrando la otra variable: $f_X(x)=\int f(x,y)\,dy$.
- **En la cartera, ¿cuál es la probabilidad de que una flota tenga al menos un reclamo?**
  Respuesta: $0{,}30$, frente a $0{,}1125$ en una particular.
- **¿Por qué la uniforme en un triángulo no tiene coordenadas independientes, si su densidad es constante?**
  Respuesta: Porque su soporte no es un producto $A\times B$.
- **¿Son independientes tres variables si lo son dos a dos?**
  Respuesta: No necesariamente: dos monedas y la variable «coinciden» son independientes dos a dos, pero no las tres.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la paradoja de Borel-Kolmogorov y qué enseña sobre condicionar a un suceso de probabilidad cero?
   Pista: busca «Borel–Kolmogorov paradox great circle».
2. ¿Qué dice el teorema de Sklar y por qué la cópula de una conjunta continua es única?
   Pista: busca «Sklar's theorem copula uniqueness».
3. ¿Qué es la paradoja de Simpson y cómo puede invertirse una asociación al agregar una tabla de doble entrada?
   Pista: busca «Simpson's paradox contingency table».
4. ¿Qué es el teorema π-λ de Dynkin y cómo se demuestra?
   Pista: busca «Dynkin pi-lambda theorem proof».
5. ¿Qué es la información mutua y cómo mide la distancia entre una conjunta y el producto de sus marginales?
   Pista: busca «mutual information Kullback-Leibler product of marginals».

## Para saber más

### Para saber más

- [Joint probability distribution](https://en.wikipedia.org/wiki/Joint_probability_distribution) · masa, densidad y distribución conjuntas con ejemplos, en inglés
- [Marginal distribution](https://en.wikipedia.org/wiki/Marginal_distribution) · las marginales y su nombre, en inglés
- [Conditional probability distribution](https://en.wikipedia.org/wiki/Conditional_probability_distribution) · condicionales discretas y con densidad, en inglés
- [Independence (probability theory)](https://en.wikipedia.org/wiki/Independence_%28probability_theory%29) · independencia de sucesos y de variables, dos a dos y mutua, en inglés
- [Copula (probability theory)](https://en.wikipedia.org/wiki/Copula_%28statistics%29) · cópulas, el teorema de Sklar y la familia FGM, en inglés
- [pandas.crosstab](https://pandas.pydata.org/docs/reference/api/pandas.crosstab.html) · tablas de doble entrada con márgenes en pandas, en inglés
