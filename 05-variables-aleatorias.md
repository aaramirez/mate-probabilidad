---
titulo: "Variables aleatorias y su distribución"
curso: "Probabilidad"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Variables aleatorias y su distribución

*A la aseguradora no le interesa cada detalle de un choque: le interesa cuánto va a pagar. Esa traducción de un resultado del azar a un número es una **variable aleatoria**. Este capítulo la define como una función que respeta los sucesos, muestra que lleva la probabilidad del experimento a una probabilidad sobre la recta y demuestra que toda esa probabilidad cabe en una sola función creciente, la **función de distribución**. Con ella se leen las variables discretas, las continuas y las mixtas, como el pago de una póliza con deducible, que vale cero con probabilidad 0,1443 y se reparte de manera continua en el resto, y se definen los cuantiles con que se fija el capital de una aseguradora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta el [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html), el azar vivía en un espacio de probabilidad $(\Omega,\mathcal F,P)$ cuyos puntos podían ser cualquier cosa: caras de una moneda, pares de dados, cuerdas de un círculo. Casi siempre, sin embargo, lo que se observa del experimento es un número: la suma de los dados, el número de siniestros, el monto de un reclamo. Este capítulo le da forma a esa idea. Una variable aleatoria convierte resultados en números, y con eso la probabilidad del experimento se vuelve una probabilidad sobre la recta, que se puede graficar, comparar y calcular.

## Variable aleatoria y función de probabilidad inducida

> **Imagínalo así.** En una caja de supermercado, cada producto pasa por el lector y sale con un precio. Al cajero no le importa si el paquete es azul o rojo: solo el número. Una variable aleatoria es ese lector. A cada resultado $\omega$ del experimento le asigna un número $X(\omega)$, y la pregunta deja de ser «¿qué pasó?» para volverse «¿cuánto marcó?».

Para preguntar por $P(X\le x)$, el conjunto de resultados en que el lector marca a lo sumo $x$ tiene que ser un suceso, es decir, estar en $\mathcal F$. Esa es toda la exigencia.

**Definición 5.1** (variable aleatoria). Sea $(\Omega,\mathcal F,P)$ un espacio de probabilidad. Una **variable aleatoria** (*random variable*) es una función $X:\Omega\to\mathbb R$ tal que, para todo $x\in\mathbb R$,

$$
\{X\le x\}=\{\omega\in\Omega: X(\omega)\le x\}\in\mathcal F.
$$

**Ejemplo 5.2** (la suma de dos dados). Con $\Omega=\{1,\dots,6\}^2$, $\mathcal F$ todas las partes y $P$ uniforme, la suma $X(\omega_1,\omega_2)=\omega_1+\omega_2$ es una variable aleatoria: con todas las partes en $\mathcal F$, cualquier función lo es. El suceso $\{X=7\}$ es la diagonal $\{(1,6),(2,5),\dots,(6,1)\}$, con probabilidad $6/36$.

**Ejemplo 5.3** (una función que ve demasiado). Sea $\Omega=\{1,2,3,4\}$ con $\mathcal F=\{\varnothing,\{1,2\},\{3,4\},\Omega\}$: la σ-álgebra de alguien que solo sabe si salió «chico» o «grande». La función $X(\omega)=\omega$ no es variable aleatoria, porque $\{X\le1\}=\{1\}\notin\mathcal F$: pide distinguir resultados que $\mathcal F$ no distingue. En cambio, $Y=\mathbf 1_{\{3,4\}}$ sí lo es. En general, una indicadora $\mathbf 1_A$ es variable aleatoria si y solo si $A\in\mathcal F$.

*Diagrama: **La variable aleatoria como función.** A la izquierda, el espacio muestral de dos dados como una cuadrícula de 36 puntos. A la derecha, la recta de 2 a 12. Cada punto de la cuadrícula manda una flecha al valor de su suma. La diagonal resaltada son los seis resultados que van a parar al 7: el suceso $\{X=7\}$ es la preimagen de un punto, y su probabilidad, $6/36$, es la masa que llega a ese punto de la recta.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-1))

La definición pide solo las semirrectas $(-\infty,x]$, pero con eso alcanza para todos los borelianos del [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html).

**Proposición 5.4** (las preimágenes de borelianos son sucesos). $X:\Omega\to\mathbb R$ es variable aleatoria si y solo si $X^{-1}(B)\in\mathcal F$ para todo $B\in\mathcal B(\mathbb R)$.

La idea: los conjuntos cuya preimagen es un suceso forman una σ-álgebra, y una σ-álgebra que contiene a las semirrectas contiene a todos los borelianos. Es el **principio de los buenos conjuntos** (*good sets principle*).

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-borel).** Si las preimágenes de todos los borelianos son sucesos, en particular lo son las de las semirrectas $(-\infty,x]$, que son borelianas. Al revés, sea $\mathcal G=\{B\subseteq\mathbb R: X^{-1}(B)\in\mathcal F\}$. La preimagen respeta las operaciones de conjuntos: $X^{-1}(\mathbb R)=\Omega$, $X^{-1}(B^c)=\bigl(X^{-1}(B)\bigr)^c$ y $X^{-1}\bigl(\bigcup_nB_n\bigr)=\bigcup_nX^{-1}(B_n)$. Como $\mathcal F$ es una σ-álgebra, $\mathcal G$ también lo es. Por hipótesis contiene a todas las semirrectas $(-\infty,x]$, que generan $\mathcal B(\mathbb R)$ ([cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html)). Como $\sigma(\mathcal C)$ es la menor σ-álgebra que contiene a $\mathcal C$, $\mathcal B(\mathbb R)\subseteq\mathcal G$. $\blacksquare$

∎

En el lenguaje de [Teoría de la medida](https://aaramirez.github.io/medida/05-funciones-medibles.html), una variable aleatoria es una función medible de $(\Omega,\mathcal F)$ en $(\mathbb R,\mathcal B(\mathbb R))$. Con esa proposición, $P(X\in B)$ tiene sentido para cualquier boreliano $B$, y eso define una probabilidad nueva.

**Definición 5.5** (ley o distribución de una variable). La **ley** o **distribución** (*law*, *distribution*) de $X$ es la función $P_X:\mathcal B(\mathbb R)\to[0,1]$ dada por

$$
P_X(B)=P(X\in B)=P\bigl(X^{-1}(B)\bigr).\tag{5.1}
$$

También se la llama **probabilidad inducida** (*induced probability*) por $X$.

**Teorema 5.6** (la ley es una probabilidad). $P_X$ es una probabilidad sobre $(\mathbb R,\mathcal B(\mathbb R))$.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-inducida).** $P_X(B)=P(X^{-1}(B))\ge0$, y $P_X(\mathbb R)=P(\Omega)=1$. Si $B_1,B_2,\dots$ son borelianos disjuntos, sus preimágenes son sucesos disjuntos (un $\omega$ en dos de ellas tendría $X(\omega)$ en dos de los $B_n$), y por la σ-aditividad de $P$,

$$
P_X\Bigl(\bigcup_nB_n\Bigr)=P\Bigl(\bigcup_nX^{-1}(B_n)\Bigr)=\sum_nP\bigl(X^{-1}(B_n)\bigr)=\sum_nP_X(B_n).\qquad\blacksquare
$$

∎

*Diagrama: **La probabilidad viaja hacia atrás por la preimagen.** Arriba, el espacio $(\Omega,\mathcal F,P)$; abajo, la recta con sus borelianos $(\mathbb R,\mathcal B(\mathbb R),P_X)$. La flecha $X$ baja de $\Omega$ a la recta. Un boreliano $B$ marcado en la recta y su preimagen $X^{-1}(B)$ sombreada en $\Omega$, unidos por una flecha que sube. La fórmula del centro: $P_X(B)=P(X^{-1}(B))$. Para medir $B$ se vuelve a $\Omega$ y se mide allá.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-2))

*Diagrama: **Por qué bastan las semirrectas.** Un esquema de demostración en cuatro cajas. «$X^{-1}((-\infty,x])\in\mathcal F$ para todo $x$» (la definición) y «la preimagen respeta complementos y uniones numerables» llevan a «$\mathcal G=\{B: X^{-1}(B)\in\mathcal F\}$ es una σ-álgebra que contiene a las semirrectas». Esa caja, con «las semirrectas generan $\mathcal B(\mathbb R)$» del cap. 2, lleva a la conclusión: «$X^{-1}(B)\in\mathcal F$ para todo boreliano $B$».* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-3))

Lo importante de $P_X$ es que olvida a $\Omega$. Dos variables definidas en espacios distintos pueden tener la misma ley: la indicadora de «cara» al lanzar una moneda y la indicadora de «par» al lanzar un dado son funciones distintas sobre espacios distintos, y las dos valen 1 con probabilidad $1/2$. Se dice que son **iguales en distribución** (*equal in distribution*), $X\overset{d}{=}Y$. Casi toda la teoría que sigue habla de leyes y no de funciones.

**Observación 5.7** (La cartera). La cartera de 200 pólizas de auto de Seguros Ejemplo ya tiene variables aleatorias. El siniestro de una póliza en un mes, el suceso $A$ del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), da la indicadora $I=\mathbf 1_A$, que vale 1 con probabilidad $0{,}02$. Este capítulo le agrega dos piezas. El **monto de un reclamo** $X$, en dólares, que se modela con una densidad gamma de forma 2 y tasa $1/750$: un modelo que el [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) justifica y que aquí solo se usa. Y el **pago con deducible** $Y=\max(X-500,0)$: si el daño no pasa de 500 dólares, la aseguradora no paga nada, y si pasa, paga el exceso.

> **Laboratorio interactivo: La variable como flecha: elige un experimento y una regla X(ω) y mira cómo cada resultado lleva su probabilidad a un punto de la recta**
>
> Elige el experimento (dos monedas, un dado, dos dados o tres pólizas de la cartera) y la regla $X(\omega)$ de la lista. A la izquierda, cada resultado es un punto con su probabilidad; a la derecha, la recta. Las flechas llevan cada resultado a su valor y la masa se acumula en barras. Toca un valor de la recta para resaltar su preimagen. La lectura da la ley $P_X$ completa y comprueba que suma 1.
>
> Toca un valor de la recta (o elígelo en la lista) para resaltar su preimagen: el conjunto de resultados que la variable manda a ese punto. Su probabilidad es la masa del valor.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-lab-3

## Operaciones con variables aleatorias: sumas, productos y máximos siguen siendo variables

Si $X$ y $Y$ son variables aleatorias sobre el mismo espacio, uno quiere poder hablar de $X+Y$, del producto y del mayor de los dos sin volver a revisar la definición cada vez.

**Proposición 5.8** (operaciones que conservan la medibilidad). Sean $X$, $Y$ y $X_1,X_2,\dots$ variables aleatorias sobre $(\Omega,\mathcal F,P)$ y $c\in\mathbb R$. Entonces son variables aleatorias:

(a) $\max(X,Y)$ y $\min(X,Y)$;

(b) $cX$ y $X+Y$;

(c) $X^2$ y $XY$;

(d) $\sup_nX_n$ e $\inf_nX_n$, cuando son finitos en cada $\omega$.

La idea: cada suceso $\{Z\le x\}$ se escribe con uniones e intersecciones numerables de sucesos sobre $X$ y $Y$. El paso delicado es la suma, donde los racionales sirven de puente.

**Demostración · [Proposición 5.8](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-operaciones).** Primero, $\{X<x\}=\bigcup_n\{X\le x-1/n\}\in\mathcal F$, y por complemento también $\{X\ge x\}$ y $\{X>x\}$.

(a) $\{\max(X,Y)\le x\}=\{X\le x\}\cap\{Y\le x\}$, porque el mayor de dos números es a lo sumo $x$ si y solo si ambos lo son. Y $\{\min(X,Y)>x\}=\{X>x\}\cap\{Y>x\}$, cuyo complemento es $\{\min(X,Y)\le x\}$.

(b) Si $c>0$, $\{cX\le x\}=\{X\le x/c\}$; si $c<0$, $\{cX\le x\}=\{X\ge x/c\}$; si $c=0$, el suceso es $\varnothing$ u $\Omega$. Para la suma, veamos que

$$
\{X+Y<x\}=\bigcup_{q\in\mathbb Q}\bigl(\{X<q\}\cap\{Y<x-q\}\bigr).\tag{5.2}
$$

Si $X(\omega)<q$ y $Y(\omega)<x-q$, sumando, $X(\omega)+Y(\omega)<x$. Al revés, si $X(\omega)+Y(\omega)<x$, entonces $X(\omega)<x-Y(\omega)$, y entre dos reales distintos hay un racional $q$: $X(\omega)<q<x-Y(\omega)$, de donde $Y(\omega)<x-q$. La unión es numerable, así que $\{X+Y<x\}\in\mathcal F$, y $\{X+Y\le x\}=\bigcap_n\{X+Y<x+1/n\}\in\mathcal F$.

(c) $\{X^2\le x\}$ es $\varnothing$ si $x<0$ y, si $x\ge0$, es $\{X\le\sqrt x\}\cap\{X\ge-\sqrt x\}$. Para el producto, $XY=\tfrac14\bigl((X+Y)^2-(X-Y)^2\bigr)$, que se arma con (b) y con el cuadrado.

(d) $\{\sup_nX_n\le x\}=\bigcap_n\{X_n\le x\}$: el supremo es a lo sumo $x$ si y solo si cada término lo es. Para el ínfimo, $\inf_nX_n=-\sup_n(-X_n)$. $\blacksquare$

∎

*Diagrama: **La suma, armada con racionales.** El plano de los valores $(X,Y)$ con la recta $x+y=3$ y el semiplano $x+y<3$ sombreado debajo. Encima, cuadrantes $\{X<q\}\cap\{Y<3-q\}$ para varios racionales $q$, cada uno un rectángulo infinito hacia abajo a la izquierda con la esquina sobre la recta. Juntos forman una escalera que llena el semiplano sin pasarse: la unión numerable de [(5.2)](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#eq:prob05-suma).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-4))

Con (d) también son variables aleatorias $\limsup X_n$ y $\liminf X_n$, y el límite de una sucesión de variables cuando existe en cada punto (ejercicio 5.7). Cualquier función continua de una o dos variables aleatorias también lo es: lo demuestra el [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) para una variable y el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) para vectores.

**Ejemplo 5.9** (el máximo de dos dados). Sea $M=\max(\omega_1,\omega_2)$ en el espacio de dos dados. Por la parte (a), $\{M\le k\}=\{\omega_1\le k\}\cap\{\omega_2\le k\}$, que tiene $k^2$ resultados, así que $P(M\le k)=k^2/36$ y

$$
P(M=k)=\frac{k^2-(k-1)^2}{36}=\frac{2k-1}{36},\qquad k=1,\dots,6.
$$

El 6 es el valor más probable, con $11/36$: el máximo se carga hacia arriba.

En la cartera, si $I_1$ e $I_2$ son las indicadoras de siniestro de dos pólizas independientes, $I_1+I_2$ cuenta los siniestros, $\max(I_1,I_2)$ es la indicadora de «al menos una», con probabilidad $1-0{,}98^2=0{,}0396$, y el producto $I_1I_2$ es la de «las dos», con probabilidad $0{,}0004$.

> **Laboratorio interactivo: Suma, producto y máximo de dos dados: mira la tabla de 36 resultados recolorearse para cada variable y la masa que resulta**
>
> Elige la variable: suma, producto, máximo, mínimo o diferencia absoluta. La tabla de $6\times6$ resultados se colorea según el valor de cada celda, y a la derecha aparecen las barras de la masa exacta. Toca una barra para resaltar las celdas que la forman. Con «Lanzar» se simulan miles de pares de dados con semilla 2026 y la frecuencia de cada valor se dibuja junto a la barra exacta; «Otra semilla» cambia la tanda.
>
> Toca una barra o una celda para resaltar todas las celdas con ese valor: son el suceso {Z = z}, y su número dividido entre 36 es la masa.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-lab-4

## La función de distribución y sus propiedades, demostradas

La ley $P_X$ es una función de conjuntos, difícil de dibujar. Pero basta mirarla en las semirrectas.

**Definición 5.10** (función de distribución). La **función de distribución** (*cumulative distribution function*, CDF) de $X$ es $F_X:\mathbb R\to[0,1]$,

$$
F_X(x)=P(X\le x)=P_X\bigl((-\infty,x]\bigr).
$$

Se escribe $F$ cuando no hay confusión, y $F(x^-)=\lim_{t\uparrow x}F(t)$ para el límite por la izquierda.

**Teorema 5.11** (propiedades de la función de distribución). Toda función de distribución cumple:

(a) es **no decreciente**: $x<y$ implica $F(x)\le F(y)$;

(b) $\lim_{x\to-\infty}F(x)=0$ y $\lim_{x\to+\infty}F(x)=1$;

(c) es **continua por la derecha** (*right-continuous*): $\lim_{t\downarrow x}F(t)=F(x)$;

(d) tiene límite por la izquierda en cada punto, $F(x^-)=P(X<x)$, y $P(X=x)=F(x)-F(x^-)$.

La idea: todo sale de la continuidad de la probabilidad del [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html), aplicada a semirrectas que crecen o se encogen. La asimetría entre derecha e izquierda viene de que $(-\infty,x]$ incluye su extremo.

**Demostración · [Teorema 5.11](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-propF).** (a) Si $x<y$, $\{X\le x\}\subseteq\{X\le y\}$, y la probabilidad es monótona.

(b) Como $F$ es monótona, sus límites en $\pm\infty$ existen y basta calcularlos por sucesiones. Los sucesos $A_n=\{X\le-n\}$ decrecen y su intersección es vacía, porque ningún número real es menor que $-n$ para todo $n$. Por la continuidad por arriba, $F(-n)=P(A_n)\to P(\varnothing)=0$. Los sucesos $\{X\le n\}$ crecen hacia $\Omega$, porque todo real es menor que algún $n$, y por la continuidad por abajo $F(n)\to1$.

(c) Como $F$ es monótona, basta la sucesión $x+1/n$. Los sucesos $\{X\le x+1/n\}$ decrecen y su intersección es $\{X\le x\}$: si $X(\omega)\le x+1/n$ para todo $n$, entonces $X(\omega)\le x$. Por la continuidad por arriba, $F(x+1/n)\to F(x)$.

(d) Los sucesos $\{X\le x-1/n\}$ crecen y su unión es $\{X<x\}$. Por la continuidad por abajo, $F(x-1/n)\to P(X<x)$, y por la monotonía ese es el límite por la izquierda. Finalmente, $\{X\le x\}$ es la unión disjunta de $\{X<x\}$ y $\{X=x\}$, y $P(X=x)=F(x)-F(x^-)$. $\blacksquare$

∎

**Corolario 5.12** (probabilidades de intervalos). Para $a<b$: $P(a<X\le b)=F(b)-F(a)$, $P(a\le X\le b)=F(b)-F(a^-)$, $P(a<X<b)=F(b^-)-F(a)$ y $P(X>x)=1-F(x)$.

*Diagrama: **Anatomía de una función de distribución.** Una curva que sale de 0 a la izquierda y llega a 1 a la derecha. En $x=a$ tiene un salto: punto lleno arriba, en $F(a)$, y punto vacío abajo, en $F(a^-)$; la altura del salto es $P(X=a)$. Entre $c$ y $d$ es plana: allí no hay probabilidad. Una llave vertical entre $F(a)$ y $F(b)$ marca $P(a<X\le b)$. Las asíntotas punteadas en 0 y 1 marcan los límites del teorema.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-5))

Un salto de $F$ es un valor que $X$ toma con probabilidad positiva, un **átomo** (*atom*). No puede haber muchos.

**Proposición 5.13** (los saltos son numerables). El conjunto de puntos donde $F$ es discontinua es finito o numerable.

**Demostración · [Proposición 5.13](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-saltos).** Por el teorema, $F$ es discontinua en $x$ exactamente cuando $P(X=x)>0$. Sea $D_n=\{x: P(X=x)>1/n\}$. Si $D_n$ tuviera $n$ puntos distintos $x_1,\dots,x_n$, los sucesos disjuntos $\{X=x_i\}$ sumarían más que $n\cdot\frac1n=1$, imposible; así que $D_n$ tiene menos de $n$ puntos. El conjunto de discontinuidades es $\bigcup_nD_n$, una unión numerable de conjuntos finitos. $\blacksquare$

∎

El teorema que sigue es el que da su nombre a la idea clave del capítulo: $F$ no pierde nada de la ley.

**Teorema 5.14** (la función de distribución determina la ley). Si $F_X=F_Y$, entonces $P_X(B)=P_Y(B)$ para todo $B\in\mathcal B(\mathbb R)$.

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-determina).** Las semirrectas $(-\infty,x]$ forman un **π-sistema** (*π-system*): la intersección de dos es otra, $(-\infty,\min(x,y)]$. Generan $\mathcal B(\mathbb R)$, y $P_X$ y $P_Y$ coinciden en ellas, porque $F_X=F_Y$. El teorema de unicidad de [Teoría de la medida](https://aaramirez.github.io/medida/03-medidas.html), que sale del teorema π-λ de Dynkin, dice que dos probabilidades que coinciden en un π-sistema coinciden en la σ-álgebra que genera. $\blacksquare$

∎

Y al revés: toda función con las propiedades (a), (b) y (c) es la función de distribución de alguna variable. La demostración usa la función cuantil y está en la última sección ([Teorema 5.27](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-existe)).

## Variables discretas y la función de masa

**Definición 5.15** (variable discreta y función de masa). $X$ es **discreta** (*discrete*) si hay un conjunto finito o numerable $S\subseteq\mathbb R$ con $P(X\in S)=1$. Su **función de masa** (*probability mass function*, PMF) es $p_X(x)=P(X=x)$, y su **soporte** (*support*) es $\{x: p_X(x)>0\}$.

**Proposición 5.16** (la masa determina todo). Si $X$ es discreta con soporte $S$, entonces $\sum_{x\in S}p_X(x)=1$ y, para todo boreliano $B$,

$$
P_X(B)=\sum_{x\in B\cap S}p_X(x),\qquad F_X(x)=\sum_{t\in S,\ t\le x}p_X(t).\tag{5.3}
$$

Al revés, toda función $p\ge0$ sobre un conjunto numerable $S$ con $\sum_Sp=1$ es la masa de alguna variable discreta.

**Demostración · [Proposición 5.16](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-masa).** El soporte es numerable, porque está dentro de $S$. $B\cap S$ es numerable y $\{X\in B\}$ difiere de la unión disjunta de los sucesos $\{X=x\}$, con $x\in B\cap S$, en un suceso contenido en $\{X\notin S\}$, de probabilidad cero. La σ-aditividad da la primera fórmula; con $B=\mathbb R$ sale que la masa suma 1, y con $B=(-\infty,x]$, la fórmula de $F$. Para el recíproco, toma $\Omega=S$, $\mathcal F$ todas las partes, $P(A)=\sum_{s\in A}p(s)$, que es una probabilidad por la σ-aditividad de las series de términos positivos, y $X(s)=s$. $\blacksquare$

∎

Si los puntos del soporte están aislados, $F$ es una escalera: constante entre ellos y con un salto de altura $p_X(x)$ en cada $x$. Pero la palabra «escalera» engaña cuando el soporte es denso.

**Ejemplo 5.17** (una discreta sin escalones visibles). Enumera los racionales, $q_1,q_2,\dots$, y pon $p(q_n)=2^{-n}$. La masa suma 1 y define una variable discreta. Su $F$ salta en **cada** racional, y entre dos reales cualesquiera hay racionales, así que $F$ es estrictamente creciente: no tiene ningún tramo plano, y aun así toda la probabilidad está en átomos.

**Ejemplo 5.18** (la masa y la función de distribución de la suma de dos dados). Para la suma $X$ de dos dados, $p_X(k)=\dfrac{6-|k-7|}{36}$ para $k=2,\dots,12$. Entonces $F_X(7)=\frac{1+2+3+4+5+6}{36}=\frac{21}{36}$ y $F_X(7^-)=F_X(6{,}5)=\frac{15}{36}$, con salto $\frac6{36}=p_X(7)$. Entre 7 y 8, $F_X$ no cambia: $F_X(7{,}9)=F_X(7)$.

*Diagrama: **La masa y la escalera de la suma de dos dados.** Arriba, las once barras de la masa, de $1/36$ en el 2 a $6/36$ en el 7 y de vuelta a $1/36$ en el 12. Abajo, la función de distribución: una escalera con un punto lleno en el extremo izquierdo de cada peldaño y un punto vacío al final, que sube de 0 a 1. Cada salto de la escalera mide lo mismo que la barra que tiene encima.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-6))

En la cartera, tres pólizas independientes con probabilidad de siniestro $0{,}02$ en el mes dan un número de siniestros con masa $0{,}98^3=0{,}941192$ en 0, $3\cdot0{,}02\cdot0{,}98^2=0{,}057624$ en 1, $3\cdot0{,}02^2\cdot0{,}98=0{,}001176$ en 2 y $0{,}02^3=0{,}000008$ en 3. El [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) la reconoce como binomial.

## Variables continuas y la función de densidad

> **Imagínalo así.** Piensa en arena repartida a lo largo de una regla. En un solo punto no hay arena, pero en cada tramo sí, y la arena por centímetro varía: más en unas zonas, menos en otras. La densidad es esa arena por centímetro. Nunca es una cantidad de arena, sino una tasa: para tener arena hay que multiplicar por un largo, o integrar.

**Definición 5.19** (variable continua y densidad). $X$ es **continua** (*continuous*, más precisamente *absolutely continuous*) si existe una función $f\ge0$, integrable, con

$$
F_X(x)=\int_{-\infty}^{x}f(t)\,dt\qquad\text{para todo }x\in\mathbb R.\tag{5.4}
$$

Una tal $f=f_X$ es una **densidad** (*probability density function*, PDF) de $X$.

**Proposición 5.20** (propiedades de una variable continua). Si $X$ tiene densidad $f$:

(a) $\int_{-\infty}^{\infty}f=1$;

(b) $F_X$ es continua, y $P(X=x)=0$ para todo $x$;

(c) $P(X\in B)=\int_Bf$ para todo boreliano $B$; en particular $P(a<X\le b)=P(a\le X\le b)=\int_a^bf$;

(d) si $f$ es continua en $x$, entonces $F_X'(x)=f(x)$.

**Demostración · [Proposición 5.20](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-propdens).** (a) Es el límite $x\to\infty$ en [(5.4)](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#eq:prob05-densidad), que vale 1 por el [Teorema 5.11](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-propF).

(b) Para $h>0$, $F(x+h)-F(x)=\int_x^{x+h}f$, que tiende a 0 cuando $h\to0$ porque la integral de una función integrable sobre conjuntos de medida que tiende a cero tiende a cero ([Teoría de la medida](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html)); lo mismo por la izquierda. Sin saltos, $P(X=x)=F(x)-F(x^-)=0$.

(c) $B\mapsto\int_Bf$ es una probabilidad sobre $\mathcal B(\mathbb R)$ que coincide con $P_X$ en las semirrectas; por el [Teorema 5.14](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-determina), coinciden en todo boreliano. Como los puntos tienen probabilidad cero, incluir o no los extremos no cambia nada.

(d) Es el teorema fundamental del cálculo aplicado a [(5.4)](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#eq:prob05-densidad). $\blacksquare$

∎

La densidad no es única: cambiarla en un número finito de puntos, o en un conjunto de longitud cero, no cambia la integral ni $F$. Y $f(x)$ no es una probabilidad: la uniforme en $(0,\tfrac12)$ tiene densidad 2. Lo que sí vale es $P(x<X\le x+h)\approx f(x)\,h$ para $h$ chico.

**Ejemplo 5.21** (tres densidades). (a) **Uniforme** en $(0,1)$: $f=1$ en $(0,1)$ y $0$ fuera; $F(x)=x$ en $[0,1]$.

(b) **Exponencial** de tasa $\lambda>0$: $f(x)=\lambda e^{-\lambda x}$ para $x>0$; $F(x)=1-e^{-\lambda x}$.

(c) **El monto de un reclamo.** La densidad de la cartera es

$$
f_X(x)=\frac{x}{750^2}\,e^{-x/750},\qquad x>0,\tag{5.5}
$$

y su función de distribución, $F_X(x)=1-e^{-x/750}\bigl(1+\tfrac{x}{750}\bigr)$, como se comprueba derivando: $\frac{d}{dx}\bigl[-e^{-x/750}(1+\tfrac x{750})\bigr]=\frac1{750}e^{-x/750}(1+\tfrac x{750})-\frac1{750}e^{-x/750}=\frac{x}{750^2}e^{-x/750}$. La densidad sube desde 0, tiene su máximo en $x=750$ y baja con una cola larga. La probabilidad de un reclamo entre 1000 y 3000 dólares es $F_X(3000)-F_X(1000)=0{,}5235$, y la de uno mayor que 3000, $5e^{-4}=0{,}0916$.

*Diagrama: **La densidad del monto de un reclamo.** La curva $f_X(x)=x\,e^{-x/750}/750^2$ entre 0 y 6000 dólares. El área entre 1000 y 3000 está sombreada y rotulada $0{,}5235$; la cola a la derecha de 3000, sombreada con otro tono, $0{,}0916$. Tres marcas verticales: la moda en 750, la mediana en 1258,8 y la media en 1500, en ese orden, porque la cola larga empuja la media hacia la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-7))

Una $F$ continua no garantiza una densidad. La **función de Cantor** (*Cantor function*), la escalera del diablo de [Teoría de la medida](https://aaramirez.github.io/medida/09-derivar-e-integrar.html), es continua, sube de 0 a 1 y tiene derivada cero en casi todo punto. La variable que tiene esa $F$ no tiene átomos ni densidad: es **singular** (*singular*). Por eso en este curso «continua» quiere decir «con densidad».

> **Laboratorio interactivo: Dibuja una función de distribución con escalones y tramos continuos y mira la masa y la densidad que le corresponden**
>
> Mueve las masas de tres átomos, en 0,5, 1,5 y 3, y elige cómo se reparte la probabilidad que sobra: uniforme en $[0,4]$, triangular o en dos tramos con un hueco. Arriba se dibuja $F$, con sus saltos y sus tramos continuos; en el medio, las barras de la masa; abajo, la densidad de la parte continua. Mueve $x$ para leer $F(x)$, $F(x^-)$ y $P(X=x)$, y mira qué pasa cuando las masas suman 1 (discreta), cuando valen 0 (continua) y en medio (mixta).
>
> Si las tres masas suman 1, la variable es discreta y la densidad desaparece. Si las tres valen 0, es continua y F no tiene saltos. En medio, es mixta. Una masa que haría pasar el total de 1 se recorta sola.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-lab-1

## Variables mixtas: el monto de un reclamo con deducible

> **Imagínalo así.** Un taller recibe autos con daños de todos los tamaños, pero la póliza dice que los primeros 500 dólares los paga el cliente. Todos los choques chicos, cada uno distinto, terminan en la misma cuenta para la aseguradora: cero. Muchos resultados que caían en un continuo se apilan en un solo punto, y ahí aparece un átomo.

**Definición 5.22** (variable mixta). $X$ es **mixta** (*mixed*) si su función de distribución se escribe

$$
F_X=a\,F_d+(1-a)\,F_c,\qquad 0<a<1,\tag{5.6}
$$

donde $F_d$ es la función de distribución de una variable discreta y $F_c$ la de una continua. Los átomos de $X$ son los de $F_d$, con masa $a\,p_d(x)$.

**Proposición 5.23** (el pago con deducible es mixto). Sea $X\ge0$ con densidad $f_X$, $d>0$ con $0<F_X(d)<1$, e $Y=\max(X-d,0)$. Entonces

$$
F_Y(y)=\begin{cases}0,&y<0,\\ F_X(y+d),&y\ge0,\end{cases}\tag{5.7}
$$

$Y$ tiene un átomo en 0 de masa $F_X(d)$, y es mixta con $a=F_X(d)$, $F_d=\mathbf 1_{[0,\infty)}$ y parte continua de densidad $f_X(y+d)/(1-F_X(d))$ para $y>0$.

**Demostración · [Proposición 5.23](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-deducible).** $Y$ es variable aleatoria por la [Proposición 5.8](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-operaciones). Si $y<0$, $\{Y\le y\}=\varnothing$, porque $Y\ge0$. Si $y\ge0$, $\max(X-d,0)\le y$ equivale a $X-d\le y$, porque $0\le y$ siempre; luego $F_Y(y)=P(X\le y+d)=F_X(y+d)$. El salto en 0 es $F_Y(0)-F_Y(0^-)=F_X(d)-0$. Para $y\ge0$,

$$
F_Y(y)=F_X(d)+\int_0^{y}f_X(t+d)\,dt=a\cdot1+(1-a)\int_0^{y}\frac{f_X(t+d)}{1-F_X(d)}\,dt,
$$

y la última integral es la función de distribución de una variable con esa densidad, que integra $\frac{1-F_X(d)}{1-F_X(d)}=1$. $\blacksquare$

∎

**Ejemplo 5.24** (el pago de la cartera con deducible de 500). Con el monto [(5.5)](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#eq:prob05-monto) y $d=500$, el átomo es

$$
P(Y=0)=F_X(500)=1-e^{-2/3}\bigl(1+\tfrac23\bigr)=0{,}1443.
$$

Uno de cada siete reclamos no le cuesta nada a la aseguradora. El 85,57 % restante se reparte de manera continua: $P(Y\le1000)=F_X(1500)=1-3e^{-2}=0{,}5940$, así que $P(0<Y\le1000)=0{,}4497$. $Y$ no es discreta, porque $F_Y$ crece de manera continua en $(0,\infty)$, ni continua, porque tiene un átomo. El [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) calcula su valor esperado, $E(Y)=1026{,}83$ dólares, contra $1500$ del monto sin deducible.

*Diagrama: **La función de distribución del pago con deducible.** El eje horizontal va de $-500$ a 5000 dólares. La curva punteada es $F_X$, la del monto. La curva llena es $F_Y$: vale 0 a la izquierda de 0, salta en 0 hasta $0{,}1443$, con punto lleno arriba y vacío abajo, y desde ahí sigue la forma de $F_X$ corrida 500 a la izquierda. Una flecha horizontal marca el corrimiento y un rótulo sobre el salto dice «$P(Y=0)=F_X(500)$».* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-8))

Con un **límite** (*policy limit*) pasa lo mismo del otro lado: si la póliza paga a lo sumo $L$, el pago $\min(X,L)$ tiene un átomo en $L$ de masa $P(X\ge L)$; con $L=5000$, $0{,}0098$.

*Diagrama: **Las clases de variables y la descomposición de Lebesgue.** Cuatro cajas con su $F$ en miniatura: discreta (escalera; la suma de dos dados), continua (curva suave; el monto), mixta (salto más curva; el pago con deducible) y singular (escalera del diablo; la función de Cantor). Debajo, la fórmula que las junta: toda $F$ se escribe como $a\,F_d+b\,F_{ac}+c\,F_s$ con $a+b+c=1$, la **descomposición de Lebesgue** del curso de Teoría de la medida. Las tres primeras cajas son las que usa este curso.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-9))

> **Laboratorio interactivo: Mueve el deducible de una póliza y mira cómo aparece un salto en cero en la distribución del pago**
>
> Mueve el deducible $d$ entre 0 y 3000 dólares. Arriba, $F_Y$ con su salto en cero, encima de $F_X$ punteada; abajo, el histograma de miles de pagos simulados con semilla 2026, con una barra aparte para los pagos nulos y la densidad de la parte continua encima. La lectura da el átomo exacto $F_X(d)$ frente a la proporción simulada de ceros, la mediana del pago y su valor esperado. Con $d=500$, el átomo es $0{,}1443$.
>
> El monto X es la gamma de la cartera (forma 2, tasa 1/750). Los montos simulados no cambian al mover el deducible: solo cambia el pago que se calcula con ellos.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-lab-2

### Práctica (en la terminal): La distribución empírica de mil pagos con deducible

Vas a simular montos de la cartera, aplicarles el deducible de 500 dólares y comparar la **función de distribución empírica** (*empirical distribution function*), la proporción de pagos menores o iguales que cada $y$, con la teórica [(5.7)](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#eq:prob05-FY). Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `pago_deducible.py` dentro de `probabilidad`. En SciPy la gamma se da con la escala, `scale = 1/tasa = 750`.

```
"""Distribución empírica del pago con deducible frente a la teórica.

Uso: python pago_deducible.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

rng = np.random.default_rng(2026)
monto = stats.gamma(2, scale=750)      # forma 2, tasa 1/750: en SciPy, scale = 1/tasa
d = 500                                # deducible en dólares

def F_pago(y):
    """F_Y(y) = P(max(X - d, 0) <= y): 0 antes de 0 y F_X(y + d) desde 0."""
    y = np.asarray(y, dtype=float)
    return np.where(y < 0, 0.0, monto.cdf(y + d))

print("átomo teórico P(Y = 0) = F_X(500) =", round(monto.cdf(d), 4))
print("   n   P(Y=0) simulada   mayor distancia |F_n - F|")
for n in [100, 1000, 10000, 100000]:
    x = monto.rvs(size=n, random_state=rng)
    y = np.maximum(x - d, 0)
    e = stats.ecdf(y).cdf                       # función de distribución empírica
    puntos = e.quantiles                        # donde salta la empírica
    # la mayor distancia se alcanza en un salto: se mira antes y después de cada uno
    antes = np.concatenate([[0.0], e.probabilities[:-1]])
    dist = max(np.max(np.abs(e.probabilities - F_pago(puntos))),
               np.max(np.abs(antes - F_pago(puntos - 1e-9))))
    print(f"{n:6d}   {np.mean(y == 0):.4f}            {dist:.4f}")
    if n == 1000:
        y_mil = y

ys = np.linspace(-300, 5000, 2000)
fig, eje = plt.subplots(figsize=(8, 4.5))
stats.ecdf(y_mil).cdf.plot(eje, label="empírica, 1000 pagos")
eje.plot(ys, F_pago(ys), color="black", lw=1.2, label="teórica F_Y")
eje.set_xlabel("pago y (dólares)")
eje.set_ylabel("F(y)")
eje.set_title("Pago con deducible de 500: salto de 0,1443 en cero")
eje.legend()
plt.tight_layout()
plt.savefig("pago_deducible.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python pago_deducible.py
```

3. Mira la tabla de la terminal y la figura `pago_deducible.png`.

**Qué observar:** la empírica también salta en cero, y la proporción de ceros se acerca al átomo $0{,}1443$ al crecer la muestra: $0{,}1600$ con 100 pagos, $0{,}1340$ con 1000, $0{,}1498$ con 10 000 y $0{,}1439$ con 100 000. La mayor distancia entre la empírica y la teórica baja de $0{,}0656$ a $0{,}0027$, más o menos a la mitad cada vez que la muestra se multiplica por cuatro: la empírica se pega a $F_Y$ en toda la recta a la vez.

## Cuantiles y la función cuantil

La función de distribución responde «¿qué probabilidad hay de no pasar de $x$?». La pregunta inversa, «¿qué monto no se pasa con probabilidad $0{,}99$?», es la que hace un regulador. Si $F$ fuera continua y estrictamente creciente, la respuesta sería $F^{-1}(0{,}99)$. Para que siempre exista, con saltos y tramos planos, se toma el menor $x$ que alcanza la probabilidad pedida.

**Definición 5.25** (función cuantil). La **función cuantil** (*quantile function*) de $F$ es

$$
F^{-1}(u)=\inf\{x\in\mathbb R: F(x)\ge u\},\qquad 0<u<1.\tag{5.8}
$$

$F^{-1}(u)$ es el **cuantil** (*quantile*) de orden $u$; $F^{-1}(1/2)$ es la **mediana** (*median*).

En un salto de $F$, muchos $u$ dan el mismo cuantil: el punto del salto. En un tramo plano de $F$ a la altura $u$, el ínfimo elige el extremo izquierdo del tramo. Todo se resume en una equivalencia.

**Lema 5.26** (la equivalencia del cuantil). Para $u\in(0,1)$ y $x\in\mathbb R$: $F^{-1}(u)\le x$ si y solo si $u\le F(x)$. En particular, $F\bigl(F^{-1}(u)\bigr)\ge u$.

**Demostración · [Lema 5.26](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-galois).** Sea $A_u=\{x: F(x)\ge u\}$. No es vacío, porque $F\to1>u$, y está acotado por abajo, porque $F\to0<u$; así que $F^{-1}(u)=\inf A_u$ es un número real. Por la monotonía, si $x\in A_u$ y $x'>x$, también $x'\in A_u$: $A_u$ es una semirrecta. Contiene a su ínfimo: hay $x_n\in A_u$ con $x_n\downarrow F^{-1}(u)$, y por la continuidad por la derecha $F\bigl(F^{-1}(u)\bigr)=\lim F(x_n)\ge u$. Luego $A_u=[F^{-1}(u),\infty)$, y $u\le F(x)$, que es $x\in A_u$, equivale a $x\ge F^{-1}(u)$. $\blacksquare$

∎

Con el lema se cierra lo que quedó pendiente: cualquier función con las tres propiedades es una función de distribución.

**Teorema 5.27** (toda F es una función de distribución). Sea $F:\mathbb R\to[0,1]$ no decreciente, continua por la derecha, con límites 0 en $-\infty$ y 1 en $+\infty$. En $\Omega=(0,1)$ con sus borelianos y $P$ la longitud, $X(\omega)=F^{-1}(\omega)$ es una variable aleatoria con $F_X=F$.

**Demostración · [Teorema 5.27](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-existe).** Por el [Lema 5.26](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-galois), $\{X\le x\}=\{\omega\in(0,1):\omega\le F(x)\}$, que es $(0,F(x)]\cap(0,1)$: un intervalo, luego un suceso, de longitud $F(x)$. Así $X$ es variable aleatoria y $P(X\le x)=F(x)$. Que la longitud sea una probabilidad sobre los borelianos de $(0,1)$ es la existencia de la medida de Lebesgue ([Teoría de la medida](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html)). $\blacksquare$

∎

La misma cuenta dice que si $U$ es uniforme en $(0,1)$, entonces $F^{-1}(U)$ tiene distribución $F$, sea $F$ discreta, continua o mixta. Es el **método de la inversa** (*inverse transform sampling*), y generar variables con él es tema de [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html). El camino de vuelta, de $X$ a $F(X)$, es el final del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html).

*Diagrama: **El cuantil en un salto y en un tramo plano.** Una función de distribución con un salto en $x=1$, de $0{,}2$ a $0{,}5$, y un tramo plano a la altura $0{,}7$ entre $x=2$ y $x=3$. Tres niveles $u$ trazados como rectas horizontales desde el eje vertical: $u=0{,}35$ choca con el salto y su cuantil es 1; $u=0{,}7$ toca el tramo plano y su cuantil es el extremo izquierdo, 2; $u=0{,}9$ corta la parte creciente en un solo punto. Al costado, la equivalencia $F^{-1}(u)\le x\iff u\le F(x)$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-diagrama-10))

**Ejemplo 5.28** (cuantiles de los dados, del monto y del pago). (a) Para la suma de dos dados, $F(6)=15/36<1/2\le F(7)=21/36$: la mediana es 7, y lo es también el cuantil de cualquier orden $u\in(15/36,\,21/36]$.

(b) Para el monto, la ecuación $1-e^{-x/750}(1+x/750)=u$ no se despeja con funciones elementales y se resuelve numéricamente: la mediana es $1258{,}8$, el cuantil 95 % es $3557{,}9$ y el 99 % es $4978{,}8$ dólares.

(c) Para el pago con deducible, $F_Y^{-1}(u)=0$ si $u\le0{,}1443$ y $F_Y^{-1}(u)=F_X^{-1}(u)-500$ si $u>0{,}1443$: la mediana del pago es $758{,}8$ dólares y su cuantil 95 %, $3057{,}9$.

> **Laboratorio interactivo: La función cuantil: arrastra u en el eje vertical y mira el cuantil saltar en un escalón o elegir el extremo de un tramo plano de F**
>
> Elige la función de distribución: la suma de dos dados, una mixta con un salto y un tramo plano, el monto de un reclamo o el pago con deducible. Arrastra $u$ por el eje vertical: una recta horizontal sale desde la altura $u$, choca con la gráfica de $F$ y baja al eje horizontal en $F^{-1}(u)$. Abajo se dibuja la función cuantil completa, con el punto actual. La lectura comprueba la equivalencia del lema: $F^{-1}(u)\le x$ y $u\le F(x)$ valen a la vez.
>
> En un salto de F, muchos niveles u comparten el mismo cuantil. En un tramo plano de F, el cuantil elige el extremo izquierdo: el menor x con F(x) ≥ u.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#05-lab-5

> **En la práctica.** **El capital de una aseguradora es un cuantil.** El régimen europeo Solvencia II pide a cada aseguradora un capital que cubra sus pérdidas de un año con probabilidad $0{,}995$: el **valor en riesgo** (*value at risk*, VaR) al 99,5 %, que no es otra cosa que $F^{-1}(0{,}995)$ de la pérdida. Para un reclamo de la cartera vale $5572{,}6$ dólares. En software, cada distribución de `scipy.stats` trae `cdf` para $F$ y `ppf` (*percent point function*) para $F^{-1}$; en R son `pgamma` y `qgamma`, y `scipy.stats.ecdf` da la empírica que usó la práctica. Los equipos de sistemas usan la misma idea con otro nombre: el percentil 99 de la latencia de un servicio, que aparece en los tableros de monitoreo como «p99». Y en Lean, la biblioteca mathlib define la función de distribución de una medida de probabilidad sobre la recta como `ProbabilityTheory.cdf`, con las propiedades del [Teorema 5.11](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-propF) demostradas.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Sea $\Omega=\{1,2,3,4\}$ con $\mathcal F=\{\varnothing,\{1\},\{2,3,4\},\Omega\}$. ¿Cuáles de estas funciones son variables aleatorias: $X(\omega)=\omega$; $Y=\mathbf 1_{\{1\}}$; $Z(\omega)=5$ para todo $\omega$; $W(\omega)=\min(\omega-1,1)$?

**Pista.** Una función es variable aleatoria para esta $\mathcal F$ si y solo si es constante en $\{2,3,4\}$.

**Solución.** $X$ no, porque $\{X\le2\}=\{1,2\}\notin\mathcal F$. $Y$ sí, porque $\{1\}\in\mathcal F$. $Z$ sí: toda constante lo es, sus sucesos $\{Z\le x\}$ son $\varnothing$ u $\Omega$. $W$ vale $0$ en 1 y $1$ en $2$, $3$ y $4$, así que $W=\mathbf 1_{\{2,3,4\}}$, que sí lo es.

**Ejercicio 5.2** ★☆☆. Para el mínimo $m=\min(\omega_1,\omega_2)$ de dos dados, calcula $P(m\ge k)$, la masa de $m$ y su mediana.

**Pista.** $\{m\ge k\}=\{\omega_1\ge k\}\cap\{\omega_2\ge k\}$.

**Solución.** $P(m\ge k)=(7-k)^2/36$, así que $P(m=k)=\frac{(7-k)^2-(6-k)^2}{36}=\frac{13-2k}{36}$: $11/36,\ 9/36,\ 7/36,\ 5/36,\ 3/36,\ 1/36$. $F(1)=11/36<1/2\le F(2)=20/36$: la mediana es 2.

**Ejercicio 5.3** ★★☆. Demuestra que $P(a\le X<b)=F(b^-)-F(a^-)$ y que $F$ es continua en $x$ si y solo si $P(X=x)=0$.

**Pista.** Escribe $\{a\le X<b\}=\{X<b\}\setminus\{X<a\}$ y usa la parte (d) del [Teorema 5.11](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-propF).

**Solución.** Como $\{X<a\}\subseteq\{X<b\}$, $P(a\le X<b)=P(X<b)-P(X<a)=F(b^-)-F(a^-)$. $F$ es continua por la derecha siempre, así que es continua en $x$ si y solo si $F(x^-)=F(x)$, es decir, si $P(X=x)=F(x)-F(x^-)=0$.

**Ejercicio 5.4** ★★☆. Con el monto de la cartera y un deducible de 1000 dólares, calcula el átomo $P(Y=0)$ y $P(Y>2000)$. ¿Cuánto cambia el átomo respecto del deducible de 500?

**Pista.** $P(Y=0)=F_X(1000)$ y $P(Y>y)=1-F_X(y+1000)$, con $F_X(x)=1-e^{-x/750}(1+x/750)$.

**Solución.** $P(Y=0)=1-e^{-4/3}\cdot\frac73=0{,}3849$, más del doble que $0{,}1443$. $P(Y>2000)=e^{-4}\cdot5=0{,}0916$: es la probabilidad de un monto mayor que 3000, la misma de la sección de densidades.

**Ejercicio 5.5** ★★☆. Sea $f(x)=c\,x(1-x)$ en $(0,1)$ y $0$ fuera. Encuentra $c$, la función de distribución, la mediana y $P(X>3/4)$.

**Pista.** $\int_0^1x(1-x)\,dx=1/6$. La densidad es simétrica respecto de $1/2$.

**Solución.** $c=6$. $F(x)=3x^2-2x^3$ en $[0,1]$, 0 antes y 1 después. Por la simetría, $F(1/2)=3/4-1/4=1/2$: la mediana es $1/2$. $P(X>3/4)=1-F(3/4)=1-\frac{27}{16}+\frac{27}{32}=\frac{5}{32}=0{,}15625$.

**Ejercicio 5.6** ★★☆. Demuestra que la función cuantil $F^{-1}$ es no decreciente y continua por la izquierda en $(0,1)$.

**Pista.** Para la monotonía, compara los conjuntos $A_u$ del [Lema 5.26](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-galois). Para la continuidad, toma $u_n\uparrow u$ y usa la equivalencia con $x=\lim F^{-1}(u_n)$.

**Solución.** Si $u<v$, $A_v\subseteq A_u$, así que $\inf A_u\le\inf A_v$. Sea $u_n\uparrow u$. La sucesión $F^{-1}(u_n)$ crece y está acotada por $F^{-1}(u)$; sea $x$ su límite, con $x\le F^{-1}(u)$. Como $F^{-1}(u_n)\le x$, el lema da $u_n\le F(x)$ para todo $n$, luego $u\le F(x)$, y otra vez por el lema $F^{-1}(u)\le x$. Así $x=F^{-1}(u)$.

**Ejercicio 5.7** ★★★. Demuestra que si $X_n$ son variables aleatorias y $X(\omega)=\lim_nX_n(\omega)$ existe y es finito para todo $\omega$, entonces $X$ es variable aleatoria.

**Pista.** Cuando el límite existe, coincide con $\limsup_nX_n=\inf_k\sup_{n\ge k}X_n$. Cuida que los supremos intermedios sean finitos.

**Solución.** Una sucesión convergente es acotada, así que $Y_k=\sup_{n\ge k}X_n$ es finito en cada $\omega$ y es variable aleatoria por la parte (d) de la [Proposición 5.8](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#prob05-operaciones). La sucesión $Y_k(\omega)$ decrece hacia $\limsup_nX_n(\omega)=X(\omega)$, que es finito, y $X=\inf_kY_k$ es variable aleatoria por la misma parte (d).

**Ejercicio 5.8** ★★★. Sea $F(x)=0$ para $x<0$, $F(x)=\tfrac14+\tfrac x2$ para $0\le x<1$ y $F(x)=1$ para $x\ge1$. Comprueba que es una función de distribución, escríbela como en [(5.6)](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html#eq:prob05-mixta) y calcula su función cuantil.

**Pista.** Hay dos saltos, en 0 y en 1. Entre ellos, la pendiente es $1/2$.

**Solución.** Es no decreciente, continua por la derecha y va de 0 a 1. Los saltos son $F(0)-F(0^-)=1/4$ y $F(1)-F(1^-)=1-3/4=1/4$, así que $a=1/2$ con $F_d$ la de una variable que vale 0 o 1 con probabilidad $1/2$ cada uno, y $F_c$ la uniforme en $(0,1)$: $F=\frac12F_d+\frac12F_c$. El cuantil: $F^{-1}(u)=0$ si $u\le1/4$; $F^{-1}(u)=2u-\tfrac12$ si $1/4<u\le3/4$; $F^{-1}(u)=1$ si $u>3/4$.

## Con la IA

### Prompt para la IA: ¿Discreta, continua o mixta?

```
Dame seis funciones de distribución escritas por tramos, sin decirme de qué tipo son. Para cada una yo diré si es discreta, continua o mixta, cuáles son sus átomos con su masa y cuál es su densidad si la tiene. Corrígeme señalando el punto exacto donde me equivoque, y que al menos una tenga un tramo plano y otra no sea continua por la derecha, para que yo la descarte.
```

### Prompt para la IA: Revisa mi demostración de las propiedades de F

```
Te voy a pasar mi demostración de que una función de distribución es continua por la derecha y tiene límites 0 y 1. Revisa que use la continuidad de la probabilidad con sucesiones de sucesos monótonas y no con límites de números sin justificar, y que la intersección o la unión de los sucesos esté bien calculada. Señala el primer paso flojo sin darme la demostración correcta.
```

## La idea clave

Una variable aleatoria es una función que traduce resultados en números sin pedir más de lo que la σ-álgebra sabe: basta que $\{X\le x\}$ sea un suceso, y entonces lo son las preimágenes de todos los borelianos. Su ley $P_X$ es una probabilidad sobre la recta, y la función de distribución $F_X(x)=P(X\le x)$ la determina: es no decreciente, continua por la derecha, va de 0 a 1, y sus saltos son los átomos. Las discretas viven en sus saltos, las continuas en su densidad y las mixtas, como el pago con deducible, en las dos cosas a la vez. La función cuantil invierte $F$ incluso con saltos y tramos planos, y con ella se construye una variable para cualquier $F$. **Toda la información de una variable aleatoria está en su función de distribución.**

## Pruébate

### Pruébate

- **¿Qué se le pide a una función $X:\Omega\to\mathbb R$ para ser variable aleatoria?**
  Respuesta: Que $\{X\le x\}\in\mathcal F$ para todo $x$; con eso, las preimágenes de todos los borelianos son sucesos.
- **¿Por qué la suma de dos variables aleatorias es variable aleatoria?**
  Respuesta: Porque $\{X+Y<x\}$ es la unión, sobre los racionales $q$, de $\{X<q\}\cap\{Y<x-q\}$: una unión numerable de sucesos.
- **¿Por qué $F$ es continua por la derecha y no necesariamente por la izquierda?**
  Respuesta: Porque $\{X\le x+1/n\}$ decrece hacia $\{X\le x\}$, mientras que $\{X\le x-1/n\}$ crece hacia $\{X<x\}$, que puede tener menos probabilidad.
- **¿Cómo se lee $P(X=x)$ en la gráfica de $F$?**
  Respuesta: Es la altura del salto en $x$: $F(x)-F(x^-)$.
- **¿Puede una densidad valer más que 1?**
  Respuesta: Sí: la uniforme en $(0,1/2)$ tiene densidad 2. La densidad es una tasa, no una probabilidad.
- **¿Por qué el pago con deducible no es continuo ni discreto?**
  Respuesta: Porque tiene un átomo en 0, de masa $F_X(500)=0{,}1443$, y en $(0,\infty)$ su $F$ crece sin saltos.
- **¿Qué cuantil elige $F^{-1}$ cuando $F$ es plana a la altura $u$?**
  Respuesta: El extremo izquierdo del tramo plano, el menor $x$ con $F(x)\ge u$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Glivenko-Cantelli sobre la distancia entre la función de distribución empírica y la teórica, y qué agrega la desigualdad de Dvoretzky-Kiefer-Wolfowitz?
   Pista: busca «Glivenko–Cantelli theorem Dvoretzky–Kiefer–Wolfowitz inequality empirical distribution function».
2. ¿Cómo se usa la función W de Lambert para escribir en forma cerrada los cuantiles de una gamma de forma 2?
   Pista: busca «Lambert W function quantile gamma shape 2» o «Erlang distribution quantile Lambert W».
3. ¿Por qué Solvencia II eligió el valor en riesgo al 99,5 % y qué ventajas se le atribuyen al valor en riesgo condicional (*expected shortfall*) que usan otras normas?
   Pista: busca «Solvency II VaR 99.5 vs expected shortfall coherent risk measure».
4. ¿Cómo estiman los sistemas de monitoreo el percentil 99 de millones de mediciones sin guardarlas todas?
   Pista: busca «t-digest quantile estimation streaming» y «HdrHistogram percentiles».
5. ¿Qué es una medida de probabilidad sobre un espacio que no es la recta, como una variable aleatoria con valores en un espacio de funciones?
   Pista: busca «random element metric space Borel probability measure».

## Para saber más

### Para saber más

- [Cumulative distribution function](https://en.wikipedia.org/wiki/Cumulative_distribution_function) · propiedades, ejemplos y la función de distribución empírica, en inglés
- [Quantile function](https://en.wikipedia.org/wiki/Quantile_function) · la inversa generalizada y su uso para simular, en inglés
- [scipy.stats.ecdf](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ecdf.html) · la función de distribución empírica de la práctica, en inglés
- [scipy.stats.gamma](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.gamma.html) · la gamma de SciPy con sus métodos cdf, pdf y ppf, en inglés
- [Seeing Theory: distribuciones de probabilidad](https://seeing-theory.brown.edu/probability-distributions/index.html) · visualizaciones de variables discretas y continuas de la Universidad Brown, en inglés
- [Andrei Kolmogorov en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Kolmogorov/) · el autor de la axiomática de 1933 que define la variable aleatoria como función medible, en inglés
