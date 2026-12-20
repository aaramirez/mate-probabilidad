---
titulo: "Transformaciones de variables aleatorias"
curso: "Probabilidad"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transformaciones de variables aleatorias

*Si el monto de un reclamo sube un 10 % por la inflación, ¿cómo queda su distribución? ¿Y la del cuadrado de un error de medición, o la del tramo de severidad en que cae un reclamo? Todas son la misma pregunta: conocida la ley de $X$, hallar la de $Y=g(X)$. Este capítulo la responde en sus tres casos: cuando $X$ es discreta, cuando $X$ es continua y $Y$ discreta, y cuando las dos son continuas, donde el **teorema del cambio de variable** dice cómo compensar lo que la transformación estira. Termina con la **transformada integral de probabilidad**: aplicada a sí misma por su propia función de distribución, toda variable continua se vuelve uniforme.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html), el pago con deducible $Y=\max(X-500,0)$ fue la primera transformación de una variable: una regla fija aplicada al monto $X$. Allí bastó calcular $P(Y\le y)$ directamente. Este capítulo convierte ese cálculo en un método, con una pregunta guía: si se conoce la ley de $X$ y una función $g$, ¿cuál es la ley de $g(X)$? La respuesta depende de si $X$ y $Y$ son discretas o continuas, y en el caso continuo aparece la fórmula central del capítulo.

## Función medible y la ley de probabilidad de Y = g(X)

> **Imagínalo así.** Una casa de cambio recibe dólares y entrega euros con una regla fija. Si sabes cómo se reparten los montos que llegan en dólares, sabes cómo se reparten los que salen en euros: no hace falta volver a mirar a cada cliente. Lo mismo vale para cualquier regla, siempre que se pueda preguntar «¿qué montos de entrada producen esta salida?».

Para que $g(X)$ sea variable aleatoria, la pregunta «¿qué valores de $X$ llevan a $Y\in B$?» tiene que tener por respuesta un boreliano.

**Definición 6.1** (función de Borel). Una función $g:\mathbb R\to\mathbb R$ es **de Borel** o **medible** (*Borel measurable*) si $g^{-1}(B)\in\mathcal B(\mathbb R)$ para todo $B\in\mathcal B(\mathbb R)$. Por el principio de los buenos conjuntos del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html), basta pedirlo para las semirrectas $(-\infty,y]$.

**Proposición 6.2** (la ley de una transformación). Si $X$ es variable aleatoria y $g$ es de Borel, entonces $Y=g(X)$ es variable aleatoria y

$$
P_Y(B)=P_X\bigl(g^{-1}(B)\bigr)\qquad\text{para todo }B\in\mathcal B(\mathbb R).\tag{6.1}
$$

En particular, la ley de $Y$ depende solo de la ley de $X$ y de $g$.

**Demostración · [Proposición 6.2](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#prob06-ley).** Para todo boreliano $B$, $\{g(X)\in B\}=\{\omega: X(\omega)\in g^{-1}(B)\}=X^{-1}\bigl(g^{-1}(B)\bigr)$. Como $g^{-1}(B)$ es boreliano y $X$ es variable aleatoria, ese conjunto está en $\mathcal F$, y su probabilidad es $P_X(g^{-1}(B))$. $\blacksquare$

∎

*Diagrama: **Dos flechas hacia adelante, dos preimágenes hacia atrás.** Tres cajas en fila: $\Omega$, la recta de los valores de $X$ y la recta de los valores de $Y$, unidas por las flechas $X$ y $g$. En la tercera, un boreliano $B$; en la segunda, su preimagen $g^{-1}(B)$, que puede tener varios pedazos; en la primera, la preimagen de esa preimagen, $X^{-1}(g^{-1}(B))=\{Y\in B\}$. Debajo, la fórmula $P_Y(B)=P_X(g^{-1}(B))$: para la ley de $Y$ basta la ley de $X$, sin volver a $\Omega$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-1))

Casi todas las funciones que aparecen en la práctica son de Borel.

**Proposición 6.3** (continuas y monótonas son de Borel). Toda función continua $g:\mathbb R\to\mathbb R$ es de Borel, y también toda función monótona.

**Demostración · [Proposición 6.3](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#prob06-continuas).** Si $g$ es continua, la preimagen de un abierto es abierta, y los abiertos son borelianos. Los abiertos $(-\infty,y)$ generan $\mathcal B(\mathbb R)$ ([cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html)), y el principio de los buenos conjuntos hace el resto. Si $g$ es no decreciente, $\{x: g(x)\le y\}$ es un intervalo: si contiene a $x$ y $x'<x$, entonces $g(x')\le g(x)\le y$, así que contiene a $x'$. Un intervalo, abierto, cerrado o semiabierto, es boreliano. Si $g$ es no creciente, se aplica lo anterior a $-g$, porque $\{g\le y\}=\{-g\ge-y\}$ es el complemento de $\{-g<-y\}=\bigcup_n\{-g\le-y-1/n\}$. $\blacksquare$

∎

Hay funciones que no son de Borel, como la indicadora de un conjunto no medible de [Teoría de la medida](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html), pero no aparecen al modelar. Lo que sí cambia de un problema a otro es cómo se calcula [(6.1)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#eq:prob06-ley). Siempre funciona el **método de la función de distribución** (*CDF method*): escribir $F_Y(y)=P_X(\{x: g(x)\le y\})$ y calcular. Pero hay atajos según el tipo de $X$ y de $Y$.

*Diagrama: **Qué caso es.** Un diagrama de flujo. Primera pregunta: «¿$X$ es discreta?». Si sí, caso 1: sumar las masas de los $x$ con $g(x)=y$. Si no, segunda pregunta: «¿$Y=g(X)$ toma una cantidad numerable de valores?». Si sí, caso 2: integrar la densidad sobre cada $g^{-1}(\{y\})$. Si no, tercera pregunta: «¿$g$ es derivable con $g'\neq0$ en el soporte?». Si sí, caso 3 con la fórmula del cambio de variable; si es así por tramos, sumar sobre las ramas. Si no, como en el pago con deducible, que tiene un átomo, volver al método de la función de distribución.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-2))

## Caso 1: X y Y discretas

Si $X$ es discreta, $Y=g(X)$ también lo es, porque la imagen de un conjunto numerable es numerable. Lo único que hay que hacer es juntar la masa de los valores de $X$ que van a parar al mismo $y$.

**Proposición 6.4** (la masa de una transformación discreta). Si $X$ es discreta con soporte $S$ y $Y=g(X)$, entonces $Y$ es discreta con soporte contenido en $g(S)$ y

$$
p_Y(y)=\sum_{x\in S:\ g(x)=y}p_X(x).\tag{6.2}
$$

**Demostración · [Proposición 6.4](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#prob06-caso1).** $P(Y\in g(S))\ge P(X\in S)=1$, y $g(S)$ es numerable. Fuera de un suceso de probabilidad cero, $\{Y=y\}$ es la unión disjunta de los $\{X=x\}$ con $x\in S$ y $g(x)=y$, una unión numerable. La σ-aditividad da la fórmula. $\blacksquare$

∎

**Ejemplo 6.5** (un dado y un cuadrado). Sea $X$ un dado y $Y=(X-3)^2$. Los valores 1, 2, 3, 4, 5 y 6 van a 4, 1, 0, 1, 4 y 9. Juntando, $p_Y(0)=\frac16$, $p_Y(1)=\frac26$, $p_Y(4)=\frac26$ y $p_Y(9)=\frac16$. La transformación no es inyectiva, y por eso dos valores de $X$ suman su masa en uno de $Y$.

*Diagrama: **Las masas que se juntan.** Arriba, las seis barras de un dado, de altura $1/6$, en 1, 2, 3, 4, 5 y 6. Abajo, las barras de $Y=(X-3)^2$ en 0, 1, 4 y 9. Flechas de cada valor de arriba a su imagen: el 2 y el 4 van al 1, el 1 y el 5 van al 4. Las barras de abajo que reciben dos flechas miden el doble, $2/6$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-3))

**Observación 6.6** (La cartera). Este capítulo transforma las piezas de la cartera del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html): el número de siniestros de unas pocas pólizas, el monto de un reclamo $X$, con densidad gamma de forma 2 y tasa $1/750$, y su función de distribución $F_X(x)=1-e^{-x/750}(1+x/750)$. Primero, un caso discreto. Con tres pólizas, el número $N$ de siniestros del mes tiene masa $0{,}941192$, $0{,}057624$, $0{,}001176$ y $0{,}000008$ en 0, 1, 2 y 3. Si un contrato de reaseguro paga todos los siniestros a partir del segundo, el reasegurador cubre $R=\max(N-1,0)$, con $p_R(0)=0{,}941192+0{,}057624=0{,}998816$, $p_R(1)=0{,}001176$ y $p_R(2)=0{,}000008$.

> **Laboratorio interactivo: De discreta a discreta: agrupa los valores de X que van a la misma imagen y mira sumarse sus masas en Y = g(X)**
>
> Elige la variable $X$ (un dado, la suma de dos dados o el número de siniestros de tres pólizas) y la función $g$ de la lista: $(x-3)^2$, $|x-7|$, el resto de dividir entre 3, $\min(x,4)$ o $\max(x-1,0)$. Arriba, las barras de $X$; abajo, las de $Y$; las flechas unen cada valor con su imagen y los valores que comparten imagen se pintan del mismo color. Junto a cada barra de $Y$, un punto da la frecuencia de miles de valores simulados con semilla 2026; «Otra semilla» cambia la tanda.
>
> Los valores de X que van a la misma imagen comparten color, y sus masas se apilan en una sola barra de Y. Con las tres pólizas las masas son muy desiguales: la lectura da los valores exactos.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-lab-3

## Caso 2: X continua y Y discreta

Una variable continua puede volverse discreta si $g$ toma pocos valores: redondear, clasificar en tramos, contar en qué mes ocurrió algo.

**Proposición 6.7** (de una densidad a una masa). Si $X$ tiene densidad $f_X$ y $g$ es de Borel con imagen numerable $\{y_1,y_2,\dots\}$, entonces $Y=g(X)$ es discreta y

$$
p_Y(y_k)=\int_{g^{-1}(\{y_k\})}f_X(x)\,dx.\tag{6.3}
$$

**Demostración · [Proposición 6.7](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#prob06-caso2).** $P(Y=y_k)=P_X\bigl(g^{-1}(\{y_k\})\bigr)$ por [(6.1)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#eq:prob06-ley), y la probabilidad de un boreliano es la integral de la densidad sobre él ([cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html)). Los $y_k$ agotan los valores de $Y$, así que $Y$ es discreta. $\blacksquare$

∎

**Ejemplo 6.8** (los tramos de severidad de la cartera). La aseguradora clasifica cada reclamo como leve si $X\le1000$, medio si $1000<X\le3000$ y grave si $X>3000$. La clase es $Y=g(X)$ con $g$ escalonada, y [(6.3)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#eq:prob06-caso2) da las tres áreas bajo la densidad del monto:

$$
P(\text{leve})=F_X(1000)=0{,}3849,\qquad P(\text{medio})=0{,}5235,\qquad P(\text{grave})=5e^{-4}=0{,}0916.
$$

*Diagrama: **Cortar una densidad en tramos.** A la izquierda, la densidad del monto entre 0 y 6000 dólares, cortada por dos rectas verticales en 1000 y 3000, con cada área pintada de un color. A la derecha, tres barras de los mismos colores: leve $0{,}3849$, medio $0{,}5235$ y grave $0{,}0916$. Cada área se vuelve una barra de la misma altura numérica.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-4))

**Ejemplo 6.9** (redondear una exponencial da una geométrica). Sea $X$ exponencial de tasa $\lambda$, el tiempo, en meses, hasta el primer siniestro de una póliza, e $Y=\lceil X\rceil$ el número del mes en que ocurre. Para $k\ge1$,

$$
P(Y=k)=P(k-1<X\le k)=e^{-\lambda(k-1)}-e^{-\lambda k}=\bigl(e^{-\lambda}\bigr)^{k-1}\bigl(1-e^{-\lambda}\bigr).
$$

Es la masa geométrica $\text{Geo}(p)$, el número de ensayos hasta el primer éxito, con $p=1-e^{-\lambda}$: cada mes es un ensayo que «tiene siniestro» con probabilidad $p$. Con $\lambda=1$, $p=0{,}6321$. El [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) y el [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) vuelven sobre este vínculo con la falta de memoria.

*Diagrama: **La exponencial redondeada hacia arriba.** Arriba, la densidad $e^{-x}$ entre 0 y 6, con las franjas $(0,1]$, $(1,2]$, $(2,3]$… pintadas alternando dos tonos. Abajo, las barras de $\lceil X\rceil$ en 1, 2, 3, …: $0{,}632$, $0{,}233$, $0{,}086$, $0{,}031$, cada una igual al área de la franja que tiene encima, y cada una $e^{-1}=0{,}368$ veces la anterior, como en una geométrica.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-5))

No todo lo que sale de una continua es continuo o discreto: el pago con deducible del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) es una $g$ constante en $[0,500]$ y creciente después, y da una variable mixta.

> **Laboratorio interactivo: De continua a discreta: corta la recta con una función escalón y mira el área de cada tramo convertirse en una barra**
>
> Elige la densidad de $X$ (el monto de un reclamo, una exponencial o una normal) y mueve los dos cortes. Arriba, la densidad con cada tramo pintado; abajo, una barra por tramo con su área exacta y, a su lado, la frecuencia de miles de valores simulados con semilla 2026. Con los cortes en 1000 y 3000 y el monto, salen los tramos leve, medio y grave de la cartera. La lectura da cada área, su frecuencia simulada y la diferencia.
>
> La función escalón g vale 1, 2 o 3 según el tramo en que cae x. Su ley es discreta: cada barra mide el área bajo la densidad en su tramo. Si cruzas los cortes, se ordenan solos.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-lab-4

## Caso 3: X y Y continuas: el teorema del cambio de variable para g monótona, demostrado

> **Imagínalo así.** Estira una masa de pizza con el rodillo. La masa no se crea ni se pierde: donde la estiras al doble de largo, queda la mitad de gruesa. Una densidad hace lo mismo. Si $g$ estira un tramo chico de la recta al triple de largo, la probabilidad de ese tramo se reparte en un largo triple, y la densidad baja a un tercio. El grosor nuevo es el viejo dividido por cuánto estiró $g$.

En un tramo chico $[x,x+dx]$, la probabilidad es $f_X(x)\,dx$. La función $g$ lo lleva a un tramo de largo $|g'(x)|\,dx$ alrededor de $y=g(x)$, con la misma probabilidad. Igualando, $f_Y(y)\,|g'(x)|\,dx=f_X(x)\,dx$. El teorema convierte esa cuenta en una demostración.

**Teorema 6.10** (cambio de variable para g monótona). Sea $X$ con densidad $f_X$ y $P(X\in I)=1$ para un intervalo abierto $I$. Sea $g:I\to\mathbb R$ continuamente derivable con $g'(x)\neq0$ para todo $x\in I$, $J=g(I)$ y $h=g^{-1}:J\to I$. Entonces $Y=g(X)$ tiene densidad

$$
f_Y(y)=\begin{cases}f_X\bigl(h(y)\bigr)\,\bigl|h'(y)\bigr|,&y\in J,\\[2pt] 0,&y\notin J.\end{cases}\tag{6.4}
$$

Como $h'(y)=1/g'(h(y))$, también se escribe $f_Y(y)=f_X(x)/|g'(x)|$ con $x=h(y)$.

La idea: si $g$ es creciente, $F_Y(y)=F_X(h(y))$, y la sustitución $x=h(t)$ en la integral de $F_X$ deja $F_Y$ escrita como la integral de la fórmula. Si $g$ es decreciente, la desigualdad se da vuelta y el signo de $h'$ lo corrige el valor absoluto.

**Demostración · [Teorema 6.10](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#prob06-cambio).** **$g$ es estrictamente monótona.** $g'$ es continua y no se anula en el intervalo $I$, así que por el teorema del valor intermedio tiene signo constante, y $g$ es estrictamente creciente o estrictamente decreciente. Entonces $J=g(I)$ es un intervalo abierto, $J=(c,e)$ con $-\infty\le c<e\le\infty$, y por el teorema de la función inversa de una variable, $h$ es continuamente derivable con $h'(y)=1/g'(h(y))$.

**$g$ creciente.** Sea $I=(a,b)$. Para $y\in J$, como $X\in I$ con probabilidad 1 y $g$ es creciente, $\{Y\le y\}$ y $\{X\le h(y)\}$ difieren en un suceso de probabilidad cero, así que

$$
F_Y(y)=F_X\bigl(h(y)\bigr)=\int_a^{h(y)}f_X(x)\,dx=\int_c^{y}f_X\bigl(h(t)\bigr)\,h'(t)\,dt,
$$

por la sustitución $x=h(t)$, que lleva $t\in(c,y]$ a $x\in(a,h(y)]$. La regla de sustitución vale para integrandos no negativos e integrales impropias ([Teoría de la medida](https://aaramirez.github.io/medida/09-derivar-e-integrar.html)). Si $y\le c$, $F_Y(y)=0$, y si $y\ge e$, $F_Y(y)=1$. Así $F_Y(y)=\int_{-\infty}^yf_Y(t)\,dt$ para todo $y$, con $f_Y$ dada por [(6.4)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#eq:prob06-cambio), porque $h'=|h'|$: es la definición de densidad.

**$g$ decreciente.** Ahora $g(X)\le y$ equivale a $X\ge h(y)$, y como $P(X=h(y))=0$,

$$
F_Y(y)=\int_{h(y)}^{b}f_X(x)\,dx=\int_{y}^{c}f_X\bigl(h(t)\bigr)\,h'(t)\,dt=\int_c^yf_X\bigl(h(t)\bigr)\,\bigl(-h'(t)\bigr)\,dt,
$$

porque la sustitución $x=h(t)$ lleva $x=h(y)$ a $t=y$ y $x\to b$ a $t\to c$. Como $h'<0$, $-h'=|h'|$, y se concluye igual. $\blacksquare$

∎

*Diagrama: **El tramo chico y su imagen.** En el centro, la gráfica de una $g$ creciente y curva. Sobre el eje horizontal, un tramo $[x,x+dx]$; sobre el eje vertical, su imagen $[y,y+dy]$, con $dy\approx g'(x)\,dx$, unidos por la curva. Abajo, la densidad $f_X$ con una franja de ancho $dx$ y alto $f_X(x)$; a la izquierda, la densidad $f_Y$ con una franja de ancho $dy$ y alto $f_Y(y)$. Las dos franjas tienen la misma área: $f_Y(y)\,dy=f_X(x)\,dx$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-6))

*Diagrama: **Cómo se demuestra el cambio de variable.** Un esquema en cinco cajas. «$g'$ continua y distinta de cero» lleva a «$g$ estrictamente monótona y $h=g^{-1}$ derivable». De ahí salen dos ramas: «creciente: $F_Y(y)=F_X(h(y))$» y «decreciente: $F_Y(y)=1-F_X(h(y))$». Las dos llegan, con la sustitución $x=h(t)$, a «$F_Y(y)=\int_{-\infty}^y f_X(h(t))\,|h'(t)|\,dt$», y la última caja dice «eso es ser densidad de $Y$».* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-7))

**Ejemplo 6.11** (transformaciones lineales). Si $Y=aX+b$ con $a\neq0$, entonces $h(y)=(y-b)/a$, $|h'(y)|=1/|a|$ y

$$
f_Y(y)=\frac1{|a|}\,f_X\Bigl(\frac{y-b}{a}\Bigr).\tag{6.5}
$$

Trasladar corre la densidad; multiplicar por $a$ la estira $|a|$ veces a lo ancho y la baja $|a|$ veces a lo alto. Con $a=1/\sigma$ y $b=-\mu/\sigma$ es la **estandarización** (*standardization*) $Z=(X-\mu)/\sigma$ que el [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) usa con la normal.

**Ejemplo 6.12** (la inflación en la cartera). Si los costos de reparación suben un 10 %, el monto pasa a ser $Y=1{,}1X$. Por [(6.5)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#eq:prob06-lineal),

$$
f_Y(y)=\frac1{1{,}1}\cdot\frac{y/1{,}1}{750^2}\,e^{-y/(1{,}1\cdot750)}=\frac{y}{825^2}\,e^{-y/825},\qquad y>0:
$$

otra gamma de forma 2, ahora con tasa $1/825$. La media pasa de 1500 a 1650 dólares, un 10 % más, como era de esperar. Pero la cola se mueve más: $P(Y>3000)=e^{-3000/825}\bigl(1+\tfrac{3000}{825}\bigr)=0{,}1222$, contra $0{,}0916$ sin inflación. Un aumento del 10 % en los costos hace un tercio más probables los reclamos graves.

**Ejemplo 6.13** (el pago de los reclamos que sí se pagan). El pago con deducible del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) tiene un átomo en cero. Si la aseguradora mira solo los reclamos que pagó, mira $X-500$ dado $X>500$: la ley condicional del [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html), trasladada. Condicionar a $X>500$ deja la densidad $f_X(x)/P(X>500)$ en $x>500$, y el traslado $g(x)=x-500$ tiene $|h'|=1$, así que la densidad del pago por reclamo pagado es

$$
\frac{f_X(y+500)}{P(X>500)}=\frac{(y+500)\,e^{-(y+500)/750}}{750^2\cdot\frac53e^{-2/3}}=\frac{(y+500)\,e^{-y/750}}{937\,500},\qquad y>0,
$$

que integra 1 porque $\int_0^\infty(y+500)e^{-y/750}\,dy=750^2+500\cdot750=937\,500$. Es la parte continua del pago con deducible, ahora como una variable por sí misma; el [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) calcula su media, 1200 dólares.

*Diagrama: **El monto antes y después de la inflación.** Dos densidades sobre el mismo eje, de 0 a 7000 dólares: la del monto, con máximo en 750, y la de $1{,}1X$, más baja y más ancha, con máximo en 825. A la derecha de 3000, las dos colas sombreadas, la segunda claramente mayor: $0{,}0916$ y $0{,}1222$. Una nota: estirar 10 % a lo ancho baja la altura en la misma proporción, y el área sigue siendo 1.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-8))

> **Laboratorio interactivo: El cambio de variable paso a paso: elige g monótona, mira un intervalo pequeño de x y su imagen, y cómo el cociente de longitudes |g′| fija la nueva altura de la densidad**
>
> Elige la densidad de $X$ y una $g$ monótona: $2x+1$, $e^x$, $x^3$, $1{,}1x$ o $-\log x$. Mueve el punto $x$ y el ancho $dx$ del tramo. En el centro, la gráfica de $g$ lleva el tramo $[x,x+dx]$ a su imagen; abajo, la franja de $f_X$; a la izquierda, la franja de $f_Y$ con la misma área. La lectura da el cociente de longitudes $dy/dx$ frente a $|g'(x)|$, la altura nueva $f_X(x)/|g'(x)|$ y el valor exacto $f_Y(y)$ del teorema: al achicar $dx$, coinciden.
>
> La franja de abajo y el rectángulo de la izquierda tienen la misma área: la probabilidad del tramo. Si g estira el tramo (|g′| > 1), el rectángulo queda más bajo; si lo comprime, más alto. Achica dx y mira la altura promedio acercarse a f_X(x)/|g′(x)|.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-lab-5

## g no monótona: sumar sobre las ramas de la inversa

Si $g$ no es inyectiva, cada $y$ tiene varias preimágenes, y cada una aporta su parte. La fórmula es la del teorema, sumada.

**Teorema 6.14** (cambio de variable por ramas). Sea $X$ con densidad $f_X$, e $I_1,\dots,I_m$ intervalos abiertos disjuntos con $P\bigl(X\in\bigcup_kI_k\bigr)=1$. Si en cada $I_k$ la función $g$ es continuamente derivable con $g'\neq0$, con $J_k=g(I_k)$ y $h_k=(g|_{I_k})^{-1}$, entonces $Y=g(X)$ tiene densidad

$$
f_Y(y)=\sum_{k:\ y\in J_k}f_X\bigl(h_k(y)\bigr)\,\bigl|h_k'(y)\bigr|.\tag{6.6}
$$

**Demostración · [Teorema 6.14](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#prob06-ramas).** Como los $I_k$ son disjuntos y cubren a $X$ con probabilidad 1, $F_Y(y)=\sum_kP\bigl(X\in I_k,\ g(X)\le y\bigr)$. La demostración del [Teorema 6.10](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#prob06-cambio) no usó que la masa total fuera 1: aplicada a $f_X\mathbf 1_{I_k}$, que es la densidad de $X$ restringida a $I_k$, da

$$
P\bigl(X\in I_k,\ g(X)\le y\bigr)=\int_{-\infty}^{y}f_X\bigl(h_k(t)\bigr)\,\bigl|h_k'(t)\bigr|\,\mathbf 1_{J_k}(t)\,dt.
$$

Sumando las $m$ integrales sale $F_Y(y)=\int_{-\infty}^yf_Y$, con $f_Y$ dada por [(6.6)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#eq:prob06-ramas). $\blacksquare$

∎

La versión con una cantidad numerable de ramas vale igual, con convergencia monótona para intercambiar suma e integral.

**Ejemplo 6.15** (el cuadrado de una variable). Para $Y=X^2$, las ramas son $I_1=(-\infty,0)$ e $I_2=(0,\infty)$, con $h_{1,2}(y)=\mp\sqrt y$ y $|h_k'(y)|=\frac1{2\sqrt y}$. Para $y>0$,

$$
f_Y(y)=\frac{f_X(\sqrt y)+f_X(-\sqrt y)}{2\sqrt y}.\tag{6.7}
$$

(a) Si $Z$ es normal estándar, con densidad $\varphi(z)=e^{-z^2/2}/\sqrt{2\pi}$, entonces $Z^2$ tiene densidad $\dfrac{e^{-y/2}}{\sqrt{2\pi y}}$ para $y>0$, que no está acotada cerca de 0. El [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) la llama chi-cuadrado con un grado de libertad, y el [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html) parte de aquí.

(b) Si $X$ es uniforme en $(-1,2)$, con densidad $1/3$, el número de ramas cambia con $y$. Para $0<y<1$, $\pm\sqrt y$ están en $(-1,2)$ y $f_Y(y)=\frac{2/3}{2\sqrt y}=\frac1{3\sqrt y}$. Para $1<y<4$, solo $\sqrt y$ lo está, y $f_Y(y)=\frac1{6\sqrt y}$. La densidad salta a la mitad en $y=1$, y las dos partes integran $\frac23$ y $\frac13$.

El mismo resultado sale del método de la función de distribución: $F_Y(y)=P(-\sqrt y\le X\le\sqrt y)=F_X(\sqrt y)-F_X(-\sqrt y)$, y derivando donde $f_X$ es continua se recupera [(6.7)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#eq:prob06-cuadrado). Las dos rutas siempre coinciden; la de las ramas evita derivar.

*Diagrama: **Las dos ramas de $y=x^2$.** Arriba, la parábola con una recta horizontal a la altura $y$ que la corta en $-\sqrt y$ y en $\sqrt y$, cada punto con un tramo chico de ancho $dx$ y una franja en la densidad normal de abajo. A la derecha, la densidad de $Z^2$, que explota en 0, con su franja de ancho $dy$ en $y$: su área es la suma de las dos franjas de la normal, una por rama.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-9))

> **Laboratorio interactivo: Y = X²: mira cómo se suman las dos ramas cuando g no es monótona**
>
> Elige la ley de $X$: una normal de media $\mu$, con $\mu$ en un deslizador, o la uniforme en $(-1,2)$. Mueve $y$. Arriba, la parábola con las dos preimágenes $\pm\sqrt y$ y la densidad de $X$ con las dos franjas; abajo, el histograma de miles de cuadrados simulados con semilla 2026 y la densidad exacta de $X^2$, pintada como dos áreas apiladas, una por rama. La lectura da cuánto aporta cada rama en el $y$ elegido y su suma.
>
> Cada y > 0 tiene dos preimágenes, √y y −√y, y cada una aporta f_X(±√y)/(2√y). Con la uniforme en (−1, 2), para y > 1 la rama negativa se sale del soporte y deja de aportar.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-lab-2

> **Laboratorio interactivo: Transforma una densidad: elige g y mira cómo se estira y se comprime el histograma de Y**
>
> Elige la ley de $X$ (uniforme en $(0,1)$, normal estándar, exponencial o el monto de un reclamo) y la transformación $g$ (lineal, $e^x$, $x^2$, $\sqrt{|x|}$, $-\log x$ o $1/x$). Arriba, el histograma de los valores simulados de $X$; abajo, el de $Y=g(X)$ con la densidad exacta encima, calculada por ramas. Cambia el número de valores, de 1000 a 100 000, y la semilla. La lectura compara una probabilidad simulada con la exacta, y la media simulada con la exacta cuando existe: con $1/x$ o $e^x$ de una exponencial, no.
>
> Donde g estira la recta, el histograma de Y se aplana; donde la comprime, se apila. La ventana de Y va del cuantil 0,5 % al 99,5 % de la muestra. −log x solo se aplica a variables positivas.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-lab-1

## La transformada integral de probabilidad: F(X) es uniforme

Hay una transformación especial: aplicarle a $X$ su propia función de distribución. El resultado siempre se reparte igual, sea cual sea $X$, con tal de que $F_X$ no tenga saltos.

**Teorema 6.16** (transformada integral de probabilidad). Si $X$ tiene función de distribución $F$ continua, entonces $U=F(X)$ es uniforme en $(0,1)$: $P(U\le u)=u$ para todo $u\in[0,1]$.

La idea: $F(X)\le u$ ocurre exactamente cuando $X$ no pasa del último punto donde $F$ vale $u$, y la probabilidad de eso es $F$ evaluada en ese punto, es decir, $u$. No hace falta que $F$ sea estrictamente creciente.

**Demostración · [Teorema 6.16](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#prob06-pit).** Sea $u\in(0,1)$. Como $F$ es continua y va de 0 a 1, el conjunto $\{x: F(x)=u\}$ no es vacío, por el teorema del valor intermedio; es cerrado, por la continuidad, y acotado por arriba, porque $F\to1>u$. Sea $x^*$ su máximo. Si $X(\omega)\le x^*$, entonces $F(X(\omega))\le F(x^*)=u$. Si $X(\omega)>x^*$, entonces $F(X(\omega))\ge u$ y no vale $u$, porque $x^*$ es el mayor punto con ese valor, así que $F(X(\omega))>u$. Luego $\{U\le u\}=\{X\le x^*\}$, y $P(U\le u)=F(x^*)=u$.

Para $u=0$: si $F>0$ en toda la recta, $\{U\le0\}=\varnothing$; si no, sea $x_0$ el máximo de $\{F=0\}$, y $\{U\le0\}=\{X\le x_0\}$, de probabilidad $F(x_0)=0$. Para $u=1$, $P(U\le1)=1$. $\blacksquare$

∎

La continuidad hace falta. Si $X$ es un dado, $F(X)$ toma los valores $\frac16,\frac26,\dots,1$, cada uno con probabilidad $\frac16$: no tiene densidad. En general, un átomo en $a$ hace que $F(X)$ valga $F(a)$ con probabilidad al menos $P(X=a)>0$.

*Diagrama: **Aplanar una densidad con su propia F.** Tres paneles. A la izquierda, la densidad del monto, alta cerca de 750 y con cola larga, dividida en diez franjas de igual área $0{,}1$, angostas donde la densidad es alta y anchas en la cola. En el centro, la gráfica de $F_X$, que lleva los bordes de las franjas a los niveles $0{,}1,\ 0{,}2,\dots,0{,}9$ del eje vertical. A la derecha, la densidad de $U=F_X(X)$: un rectángulo de altura 1 sobre $(0,1)$, partido en diez franjas iguales.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-diagrama-10))

Con el teorema de la función cuantil del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) se tienen los dos sentidos: $F^{-1}(U)$ tiene distribución $F$ para cualquier $F$, y $F(X)$ es uniforme si $F$ es continua. Juntos, permiten llevar una variable continua a cualquier otra ley: si $G$ es una función de distribución, $G^{-1}\bigl(F_X(X)\bigr)$ tiene distribución $G$. Por ejemplo, $-\log\bigl(1-F_X(X)\bigr)$ es exponencial de tasa 1 para toda $X$ continua. Generar variables de esta manera, y saber cuándo conviene, es tema de [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html).

> **Laboratorio interactivo: F(X) es uniforme: aplica a X su propia F y mira aplanarse el histograma; aplica una F equivocada y mira que no**
>
> Elige la ley de $X$ (el monto de un reclamo, una exponencial, una normal o un dado) y la función que se le aplica: su propia $F$ o una equivocada, como la de una exponencial con otra media o la de una normal. Arriba, el histograma de $X$; abajo, el de $F(X)$ con la recta de altura 1 de la uniforme. La lectura da la mayor distancia entre la distribución empírica de $F(X)$ y la recta $u$: chica y decreciente con la muestra si la $F$ es la correcta y continua, grande si no.
>
> Con la F correcta y continua, todas las barras rondan la altura 1. Con una F equivocada, el histograma se carga hacia un lado o hacia el centro; con el dado, F(X) solo toma seis valores.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#06-lab-6

### Práctica (en la terminal): De una uniforme a una exponencial, con SymPy y con NumPy

Vas a derivar con SymPy la densidad de $Y=-\log U$ para $U$ uniforme en $(0,1)$, con el [Teorema 6.10](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#prob06-cambio), y a compararla con cien mil valores simulados. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `menos_log_uniforme.py` dentro de `probabilidad`.

```
"""Densidad de Y = -log(U) con SymPy y con cien mil valores simulados.

Uso: python menos_log_uniforme.py
"""
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

# 1. La cuenta simbólica: g(u) = -log(u) es decreciente en (0, 1)
u, y = sp.symbols("u y", positive=True)
g = -sp.log(u)
h = sp.solve(sp.Eq(y, g), u)[0]             # inversa: u = h(y)
f_U = 1                                     # densidad de U en (0, 1)
f_Y = sp.simplify(f_U * sp.Abs(sp.diff(h, y)))
print("inversa h(y) =", h)
print("densidad f_Y(y) =", f_Y, " para y > 0")
print("integral de f_Y en (0, oo) =", sp.integrate(f_Y, (y, 0, sp.oo)))
F_Y = sp.integrate(f_Y.subs(y, sp.Symbol("t")), (sp.Symbol("t"), 0, y))
print("F_Y(y) =", F_Y)

# 2. La simulación
rng = np.random.default_rng(2026)
U = rng.random(100_000)
Y = -np.log(U)
print("media simulada:", round(Y.mean(), 4), "  P(Y > 1) simulada:", round(np.mean(Y > 1), 4),
      "  exacta e^(-1):", round(float(sp.exp(-1)), 4))

# 3. La misma idea con otra F invertible: -750 log(U) es exponencial de media 750
Z = -750 * np.log(rng.random(100_000))
print("con -750 log(U): media simulada", round(Z.mean(), 1), "(exacta 750)")

densidad = sp.lambdify(y, f_Y, "numpy")
xs = np.linspace(0.001, 8, 400)
fig, eje = plt.subplots(figsize=(8, 4.5))
eje.hist(Y, bins=80, range=(0, 8), density=True, alpha=0.5, label="100 000 valores de -log(U)")
eje.plot(xs, densidad(xs) * np.ones_like(xs), color="black", lw=1.5, label="densidad de SymPy")
eje.set_xlabel("y")
eje.set_ylabel("densidad")
eje.set_title("Y = -log(U) es exponencial de tasa 1")
eje.legend()
plt.tight_layout()
plt.savefig("menos_log_uniforme.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python menos_log_uniforme.py
```

3. Mira lo que imprime la terminal y la figura `menos_log_uniforme.png`.

**Qué observar:** SymPy encuentra la inversa $h(y)=e^{-y}$ y la densidad $e^{-y}$, que integra 1, con $F_Y(y)=1-e^{-y}$: aparece la exponencial de tasa 1. El histograma de los cien mil valores se pega a esa curva, con media simulada $1{,}0058$ y $P(Y>1)$ simulada $0{,}3698$ frente a la exacta $0{,}3679$. Como $1-U$ también es uniforme, $-\log U$ es $F^{-1}(1-U)$ para la exponencial: la misma idea sirve para cualquier distribución con $F$ invertible, y multiplicar por 750 da la exponencial de media 750, con media simulada $753{,}1$.

> **En la práctica.** **De la transformada integral a los flujos normalizantes.** La transformada integral está detrás de varias herramientas de uso diario. Una **cópula** (*copula*) separa la forma de cada variable de su dependencia: se aplica a cada una su propia $F$, todas quedan uniformes, y la dependencia se modela aparte. Las aseguradoras y los bancos la usan para sumar riesgos de líneas distintas, y en Python está en paquetes como `statsmodels` y `copulae`. Los meteorólogos evalúan sus pronósticos probabilísticos con el **histograma PIT** (*probability integral transform*): si el pronóstico es bueno, $F_{\text{pronóstico}}(\text{lo que pasó})$ es uniforme, y un histograma en U delata un pronóstico demasiado seguro. El cambio de variable, por su parte, es el motor de los **flujos normalizantes** (*normalizing flows*), modelos de aprendizaje automático que transforman una normal con una cadena de funciones invertibles y llevan la cuenta de la densidad con $|h'|$, o con el jacobiano en varias dimensiones ([cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)). PyTorch los ofrece como `torch.distributions.TransformedDistribution`, y SymPy deriva densidades transformadas con `sympy.stats`.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Sea $X$ uniforme en $\{-2,-1,0,1,2\}$. Calcula la masa de $X^2$ y la de $|X|$. ¿Tienen la misma ley?

**Pista.** Junta los valores con la misma imagen, como en [(6.2)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#eq:prob06-caso1).

**Solución.** $X^2$ vale 0, 1 y 4 con probabilidades $\frac15$, $\frac25$ y $\frac25$; $|X|$ vale 0, 1 y 2 con las mismas probabilidades. Las masas tienen la misma forma pero en valores distintos: no tienen la misma ley. Sí la tienen $X^2$ y $|X|^2$, que son la misma variable.

**Ejercicio 6.2** ★☆☆. Si $X$ es uniforme en $(0,1)$, halla la densidad de $Y=3X+2$ y la de $W=X^3$.

**Pista.** Para $W$, $h(w)=w^{1/3}$.

**Solución.** Por [(6.5)](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html#eq:prob06-lineal), $f_Y(y)=\frac13$ en $(2,5)$: uniforme en $(2,5)$. Para $W$, $h'(w)=\frac13w^{-2/3}$, así que $f_W(w)=\frac13w^{-2/3}$ en $(0,1)$, que no está acotada cerca de 0 y sí integra 1.

**Ejercicio 6.3** ★★☆. Con una inflación del 5 %, el monto de la cartera es $1{,}05X$. Halla su densidad, su media y la probabilidad de un reclamo grave, mayor que 3000 dólares.

**Pista.** Repite el ejemplo de la inflación con $1{,}05\cdot750=787{,}5$.

**Solución.** $f(y)=\dfrac{y}{787{,}5^2}e^{-y/787{,}5}$ para $y>0$: gamma de forma 2 y tasa $1/787{,}5$, con media $1575$. $P(1{,}05X>3000)=e^{-3000/787{,}5}\bigl(1+\tfrac{3000}{787{,}5}\bigr)=0{,}1066$, contra $0{,}0916$ sin inflación.

**Ejercicio 6.4** ★★☆. Sea $X$ exponencial de tasa $\lambda$. Demuestra que $\lfloor X\rfloor$ cuenta los fracasos antes del primer éxito en ensayos con probabilidad de éxito $1-e^{-\lambda}$: $P(\lfloor X\rfloor=k)=e^{-\lambda k}(1-e^{-\lambda})$ para $k\ge0$.

**Pista.** $\{\lfloor X\rfloor=k\}=\{k\le X<k+1\}$.

**Solución.** $P(k\le X<k+1)=e^{-\lambda k}-e^{-\lambda(k+1)}=(e^{-\lambda})^k(1-e^{-\lambda})$. Es la geométrica desde cero, el número de fracasos, con $p=1-e^{-\lambda}$; difiere de $\lceil X\rceil$ en uno con probabilidad 1.

**Ejercicio 6.5** ★★☆. Si $Z$ es normal estándar, halla la densidad de $|Z|$ y la de $e^Z$.

**Pista.** $|Z|$ tiene dos ramas que llegan a cada $y>0$; $e^z$ es creciente con inversa $\log y$.

**Solución.** $f_{|Z|}(y)=\varphi(y)+\varphi(-y)=2\varphi(y)=\sqrt{2/\pi}\,e^{-y^2/2}$ para $y>0$ (la seminormal). $f_{e^Z}(y)=\varphi(\log y)\cdot\frac1y=\dfrac{1}{y\sqrt{2\pi}}e^{-(\log y)^2/2}$ para $y>0$ (la lognormal estándar).

**Ejercicio 6.6** ★★☆. Demuestra que si $g$ es continua y estrictamente creciente en $\mathbb R$ y $X$ es continua, los cuantiles conmutan con $g$: $F_{g(X)}^{-1}(u)=g\bigl(F_X^{-1}(u)\bigr)$. Úsalo para dar la mediana del monto con la inflación del 10 %.

**Pista.** $F_{g(X)}(y)=F_X(g^{-1}(y))$, y la equivalencia del cuantil del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html).

**Solución.** $F_{g(X)}(y)\ge u$ si y solo si $F_X(g^{-1}(y))\ge u$, si y solo si $g^{-1}(y)\ge F_X^{-1}(u)$, si y solo si $y\ge g(F_X^{-1}(u))$. El ínfimo de esos $y$ es $g(F_X^{-1}(u))$. La mediana de $1{,}1X$ es $1{,}1\cdot1258{,}8=1384{,}6$ dólares.

**Ejercicio 6.7** ★★★. Si $X$ tiene densidad $f(x)=\dfrac{1}{\pi(1+x^2)}$, la de Cauchy, demuestra que $1/X$ tiene la misma densidad.

**Pista.** Usa las ramas $(-\infty,0)$ y $(0,\infty)$; en cada una, $g(x)=1/x$ es decreciente con $h(y)=1/y$.

**Solución.** Cada rama cubre los $y$ de su mismo signo, con $|h'(y)|=1/y^2$. Para $y\ne0$, una sola rama contribuye: $f_Y(y)=\dfrac{1}{\pi(1+1/y^2)}\cdot\dfrac1{y^2}=\dfrac1{\pi(y^2+1)}$. El punto $x=0$ tiene probabilidad cero.

**Ejercicio 6.8** ★★★. Demuestra que si $F=F_X$ es continua, entonces $F^{-1}\bigl(F(X)\bigr)=X$ con probabilidad 1.

**Pista.** Por la equivalencia del cuantil, $F^{-1}(F(x))\le x$ siempre. La desigualdad es estricta solo si $x$ está en un tramo plano de $F$ y no es su extremo izquierdo. ¿Cuántos tramos planos puede haber?

**Solución.** Por el teorema, $F(X)\in(0,1)$ con probabilidad 1, así que $F^{-1}(F(X))$ está definido. Para $u=F(x)$, la equivalencia da $F^{-1}(F(x))\le x$. Si $F^{-1}(F(x))=x'<x$, entonces $F(x')\ge F(x)$, luego $F$ es constante en $[x',x]$ y $x$ está en un tramo plano, fuera de su extremo izquierdo. Los interiores de los tramos planos son intervalos abiertos disjuntos, cada uno con un racional, así que son numerables; cada tramo plano $(x',x'']$ tiene probabilidad $F(x'')-F(x')=0$. La unión numerable de esos tramos tiene probabilidad cero, y fuera de ella $F^{-1}(F(X))=X$.

## Con la IA

### Prompt para la IA: ¿Qué caso es?

```
Dame ocho pares de una variable $X$ y una función $g$, mezclando discretas, continuas, funciones monótonas, no monótonas y escalonadas. Para cada uno yo diré en qué caso cae $Y=g(X)$ y calcularé su masa o su densidad. Corrígeme con la cuenta completa solo en los que me equivoque, y que en uno $Y$ salga mixta.
```

### Prompt para la IA: Revisa mi cambio de variable

```
Te voy a pasar el cálculo de la densidad de una transformación $Y=g(X)$. Revisa que haya comprobado que $g$ es monótona en cada tramo, que use la derivada de la inversa en valor absoluto y no la de $g$ sin invertir, que sume todas las ramas y que diga dónde vale cero la densidad. Señala el primer error sin darme la respuesta final.
```

## La idea clave

Una transformación $Y=g(X)$ con $g$ de Borel es otra variable aleatoria, y su ley sale de la de $X$: $P_Y(B)=P_X(g^{-1}(B))$. Si $X$ es discreta, se suman las masas de los valores con la misma imagen; si $X$ es continua e $Y$ discreta, se integra la densidad sobre cada preimagen; si las dos son continuas y $g$ es monótona y derivable, la densidad se transporta y se corrige por lo que $g$ estira, y si $g$ no es monótona se suman las ramas. Aplicarle a una variable continua su propia función de distribución la vuelve uniforme, y con la función cuantil del capítulo anterior se puede ir de cualquier ley continua a cualquier otra. **Para transformar una densidad hay que compensar cuánto estira la transformación: el valor absoluto de la derivada de la inversa.**

## Pruébate

### Pruébate

- **¿Por qué $g(X)$ es variable aleatoria si $g$ es continua?**
  Respuesta: Porque las funciones continuas son de Borel, y $\{g(X)\in B\}=X^{-1}(g^{-1}(B))$ es un suceso.
- **Si $X$ es discreta, ¿qué hay que hacer para hallar la masa de $g(X)$?**
  Respuesta: Sumar las masas de todos los valores $x$ con $g(x)=y$.
- **¿Por qué redondear una exponencial hacia arriba da una geométrica?**
  Respuesta: Porque $P(\lceil X\rceil=k)=P(k-1<X\le k)=(e^{-\lambda})^{k-1}(1-e^{-\lambda})$.
- **¿Por qué aparece el valor absoluto en la fórmula del cambio de variable?**
  Respuesta: Porque si $g$ es decreciente, $F_Y(y)=1-F_X(h(y))$ y la derivada sale con el signo de $h'$, que es negativo.
- **¿Cuánto se mueve la probabilidad de un reclamo grave con una inflación del 10 %?**
  Respuesta: De $0{,}0916$ a $0{,}1222$, un tercio más.
- **¿Por qué la densidad de $Z^2$ no está acotada cerca de 0?**
  Respuesta: Por el factor $1/(2\sqrt y)$: la parábola es plana en el origen y comprime mucha probabilidad en valores chicos de $y$.
- **¿Qué condición pide la transformada integral y qué falla sin ella?**
  Respuesta: Que $F$ sea continua; si $X$ tiene un átomo en $a$, $F(X)$ vale $F(a)$ con probabilidad positiva y no es uniforme.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Sklar sobre las cópulas y por qué la cópula de dos variables no cambia si a cada una se le aplica una función creciente?
   Pista: busca «Sklar's theorem copula invariance under monotone transformations».
2. ¿Cómo se adapta la transformada integral a variables discretas para que $F(X)$ salga uniforme, con un sorteo adicional?
   Pista: busca «randomized probability integral transform discrete».
3. ¿Qué es una transformación estabilizadora de la varianza, como la raíz cuadrada para conteos o el arcoseno para proporciones?
   Pista: busca «variance-stabilizing transformation Anscombe arcsine».
4. ¿Qué es la transformación de Box-Cox y cómo se elige su parámetro?
   Pista: busca «Box–Cox transformation maximum likelihood lambda».
5. ¿Por qué los flujos normalizantes usan capas cuyo jacobiano es triangular?
   Pista: busca «normalizing flows coupling layers triangular Jacobian RealNVP».

## Para saber más

### Para saber más

- [Probability integral transform](https://en.wikipedia.org/wiki/Probability_integral_transform) · el teorema, su recíproco y sus aplicaciones, en inglés
- [Probability density function](https://en.wikipedia.org/wiki/Probability_density_function) · incluye la densidad de una función de una variable y las ramas de la inversa, en inglés
- [Copula (probability theory)](https://en.wikipedia.org/wiki/Copula_%28probability_theory%29) · cópulas, el teorema de Sklar y su uso en finanzas y seguros, en inglés
- [sympy.stats](https://docs.sympy.org/latest/modules/stats.html) · variables aleatorias simbólicas en SymPy, con densidades de transformaciones, en inglés
- [torch.distributions](https://pytorch.org/docs/stable/distributions.html) · distribuciones de PyTorch, con TransformedDistribution y las transformaciones invertibles, en inglés
