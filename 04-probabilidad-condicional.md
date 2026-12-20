---
titulo: "Probabilidad condicional e independencia"
curso: "Probabilidad"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Probabilidad condicional e independencia

*Una prueba detecta al 95 % de los enfermos y da negativo en el 90 % de los sanos. Te haces la prueba y sale positiva. ¿Qué tan probable es que estés enfermo? Si la enfermedad afecta a una persona de cada cien, la respuesta es 0,0876: menos de una entre once. La intuición falla porque confunde dos probabilidades distintas, la de dar positivo estando enfermo y la de estar enfermo dado que diste positivo. Este capítulo define la **probabilidad condicional**, que es la probabilidad después de recibir información, y deduce de ella el teorema del producto, la probabilidad total y el **teorema de Bayes**, que pasa de una a la otra. Después define la **independencia**, que es lo que pasa cuando la información no cambia nada, y la pone a prueba con tres casos: la prueba diagnóstica, el problema de Monty Hall y el fraude en los reclamos de la cartera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html) se construyeron espacios de probabilidad contando y midiendo. Pero la probabilidad de un suceso no es un número fijo del mundo: depende de lo que se sabe. Antes de lanzar dos dados, la suma $7$ tiene probabilidad $1/6$; si ya se sabe que el primer dado salió $6$, la suma $12$ pasa de $1/36$ a $1/6$. Este capítulo dice cómo cambia la probabilidad cuando llega información, y lo hace sin axiomas nuevos: todo sale de una definición y de los tres axiomas del [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html).

## La función de probabilidad condicional y por qué es otra probabilidad

> **Imagínalo así.** Un detective tiene veinte sospechosos y le asigna a cada uno una probabilidad de ser el culpable. Llega un dato: el culpable es zurdo. Los diestros quedan descartados y el detective reparte la probabilidad solo entre los zurdos, conservando las proporciones entre ellos: si un zurdo era el doble de sospechoso que otro, lo sigue siendo. Condicionar es eso: tachar lo que la información descarta y volver a repartir el total entre lo que queda.

La definición sale de las frecuencias, como pide el [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html). En $n$ repeticiones de un experimento, mira solo aquellas en que ocurrió $B$. Entre ellas, la fracción en que también ocurrió $A$ es

$$
\frac{n_{A\cap B}}{n_B}=\frac{n_{A\cap B}/n}{n_B/n},
$$

un cociente de frecuencias relativas. El modelo cambia las frecuencias por probabilidades.

**Definición 4.1** (probabilidad condicional). Sea $(\Omega,\mathcal F,P)$ un espacio de probabilidad y $B\in\mathcal F$ con $P(B)>0$. La **probabilidad condicional** (*conditional probability*) de $A\in\mathcal F$ dado $B$ es

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}.\tag{4.1}
$$

**Ejemplo 4.2** (dos dados, con información). Con dos dados, sea $B=\{\text{suma}=8\}=\{(2,6),(3,5),(4,4),(5,3),(6,2)\}$. La probabilidad de dobles dado $B$ es $P(\{(4,4)\})/P(B)=\frac{1/36}{5/36}=1/5$, mayor que la de dobles sin información, $6/36=1/6$. Al revés, la probabilidad de que la suma sea $8$ dado que salieron dobles es $\frac{1/36}{6/36}=1/6$. $P(A\mid B)$ y $P(B\mid A)$ son números distintos, y confundirlos es el error más común de este capítulo.

**Observación 4.3** (La cartera). De las $200$ pólizas de la cartera, $30$ tuvieron siniestro el año pasado ([cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html)). El auditor saca dos, una después de otra, sin reemplazo. Si la primera tuvo siniestro, quedan $199$ pólizas, $29$ con siniestro: $P(\text{la 2.ª tuvo siniestro}\mid\text{la 1.ª tuvo siniestro})=29/199=0{,}1457$, un poco menos que $0{,}15$. Además, cada póliza tiene siniestro en un mes con probabilidad $0{,}02$, y en este capítulo se verá qué quiere decir que las pólizas sean independientes.

La propiedad más importante de [(4.1)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-cond) es que, con $B$ fijo, define una probabilidad nueva.

**Teorema 4.4** (condicionar da otra probabilidad). Si $P(B)>0$, la función $P_B(A)=P(A\mid B)$, definida para $A\in\mathcal F$, es una probabilidad sobre $(\Omega,\mathcal F)$. Además, $P_B(B)=1$ y $P_B(A)=0$ para todo $A$ disjunto de $B$.

La idea: el numerador $P(A\cap B)$ hereda de $P$ la positividad y la aditividad, y dividir por $P(B)$ solo cambia la escala para que el total sea uno.

**Demostración · [Teorema 4.4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#prob04-es-probabilidad).** Primer axioma: $P_B(A)=P(A\cap B)/P(B)\ge0$. Segundo: $P_B(\Omega)=P(\Omega\cap B)/P(B)=1$. Tercero: si $A_1,A_2,\dots$ son disjuntos, también lo son $A_1\cap B,A_2\cap B,\dots$, y $\bigl(\bigcup_iA_i\bigr)\cap B=\bigcup_i(A_i\cap B)$. Por la aditividad numerable de $P$,

$$
P_B\Bigl(\bigcup_iA_i\Bigr)=\frac{\sum_iP(A_i\cap B)}{P(B)}=\sum_iP_B(A_i).
$$

Por último, $P_B(B)=P(B)/P(B)=1$, y si $A\cap B=\varnothing$, $P_B(A)=P(\varnothing)/P(B)=0$. $\blacksquare$

∎

Por ser una probabilidad, $P_B$ cumple todas las reglas que el [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html) dedujo de los axiomas, sin volver a demostrarlas: $P(A^c\mid B)=1-P(A\mid B)$, $P(A_1\cup A_2\mid B)=P(A_1\mid B)+P(A_2\mid B)-P(A_1\cap A_2\mid B)$, la continuidad en sucesiones monótonas y las demás. Y se puede volver a condicionar: si $P(B\cap C)>0$, condicionar $P_B$ a $C$ da $P_B(A\mid C)=\frac{P(A\cap B\cap C)/P(B)}{P(B\cap C)/P(B)}=P(A\mid B\cap C)$. Recibir dos datos uno tras otro es lo mismo que recibirlos juntos.

En un espacio finito equiprobable, $P(A\mid B)=|A\cap B|/|B|$: dado $B$, el nuevo espacio muestral es $B$, con sus puntos otra vez equiprobables. Es el lema del capítulo: **condicionar es recortar y renormalizar**.

*Diagrama: **Condicionar es recortar.** A la izquierda, un espacio de $12$ puntos con pesos distintos, dibujados como círculos de área proporcional, y un suceso $B$ marcado con un borde. En el centro, los puntos fuera de $B$ se apagan. A la derecha, solo quedan los puntos de $B$, agrandados en la misma proporción para que sumen $1$: un punto que pesaba $0{,}10$ en un $B$ de probabilidad $0{,}40$ pasa a pesar $0{,}25$. Los cocientes entre los pesos de $B$ no cambian.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-1))

> **Laboratorio interactivo: Condicionar es recortar: elige un suceso B en un espacio de puntos y mira cómo las probabilidades de los demás se reescalan dentro de B y siguen sumando uno**
>
> Toca los puntos de una cuadrícula para armar el suceso $B$, o elige uno armado (dos dados con «suma 8», «primer dado par», «máximo 6»). Los puntos fuera de $B$ se apagan y los de dentro muestran su probabilidad nueva, $P(\{\omega\})/P(B)$. Elige también un suceso $A$: la lectura da $P(A)$, $P(A\cap B)$, $P(B)$ y $P(A\mid B)$, y comprueba que las probabilidades dentro de $B$ suman $1$.
>
> Toca un punto para meterlo en B o sacarlo. El dado rojo va en horizontal y el azul en vertical; el tamaño de cada punto es su probabilidad.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-lab-3

Si $P(B)=0$, la definición no sirve. Para variables continuas, condicionar a $\{X=x\}$, que tiene probabilidad cero, es necesario y se resuelve con densidades en el [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html); la teoría general, que condiciona a una σ-álgebra, es de [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html).

## El teorema del producto y los diagramas de árbol

Despejando en [(4.1)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-cond), $P(A\cap B)=P(B)\,P(A\mid B)$. Es la forma en que se usa casi siempre: muchas veces las probabilidades condicionales son los datos, y lo que se busca es la intersección.

**Teorema 4.5** (teorema del producto). Si $A_1,\dots,A_n$ son sucesos con $P(A_1\cap\dots\cap A_{n-1})>0$, entonces

$$
P(A_1\cap\dots\cap A_n)=P(A_1)\,P(A_2\mid A_1)\cdots P(A_n\mid A_1\cap\dots\cap A_{n-1}).\tag{4.2}
$$

**Demostración · [Teorema 4.5](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#prob04-producto).** Las intersecciones $A_1\supseteq A_1\cap A_2\supseteq\dots\supseteq A_1\cap\dots\cap A_{n-1}$ decrecen, así que todas tienen probabilidad positiva, por la monotonía, y todas las condicionales de [(4.2)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-producto) están definidas. Al escribir cada una con [(4.1)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-cond), el producto es telescópico:

$$
P(A_1)\cdot\frac{P(A_1\cap A_2)}{P(A_1)}\cdot\frac{P(A_1\cap A_2\cap A_3)}{P(A_1\cap A_2)}\cdots\frac{P(A_1\cap\dots\cap A_n)}{P(A_1\cap\dots\cap A_{n-1})}=P(A_1\cap\dots\cap A_n).
$$

Cada numerador se cancela con el denominador siguiente. $\blacksquare$

∎

Un **diagrama de árbol** (*tree diagram*) es el dibujo del teorema. Cada etapa del experimento es un nivel; de cada nodo salen ramas, una por resultado posible, rotuladas con la probabilidad condicional de ese resultado dado el camino recorrido. Las ramas que salen de un nodo suman $1$, porque son una probabilidad condicional, y la probabilidad de cada hoja es el producto de las ramas del camino.

**Ejemplo 4.6** (La cartera: dos pólizas sin reemplazo). Sea $S_i$ el suceso «la póliza $i$-ésima tuvo siniestro». Por el teorema del producto,

$$
P(S_1\cap S_2)=\frac{30}{200}\cdot\frac{29}{199}=0{,}02186,\qquad P(S_1\cap S_2^c)=\frac{30}{200}\cdot\frac{170}{199}=0{,}1281,
$$

y lo mismo con las otras dos hojas: $P(S_1^c\cap S_2)=\frac{170}{200}\cdot\frac{30}{199}=0{,}1281$ y $P(S_1^c\cap S_2^c)=\frac{170}{200}\cdot\frac{169}{199}=0{,}7219$. Las cuatro hojas suman $1$. Con diez pólizas, la probabilidad de que ninguna tenga siniestro es el producto de diez ramas, $\prod_{i=0}^{9}\frac{170-i}{200-i}=0{,}1889$: el mismo número que la hipergeométrica del [cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html), ahora sin contar subconjuntos.

*Diagrama: **El árbol de dos pólizas.** Un árbol horizontal con dos niveles. De la raíz salen las ramas $S_1$, con $30/200$, y $S_1^c$, con $170/200$. De cada una salen $S_2$ y $S_2^c$, con las probabilidades que quedan: $29/199$ y $170/199$ después de $S_1$; $30/199$ y $169/199$ después de $S_1^c$. En cada hoja, el producto del camino: $0{,}0219$, $0{,}1281$, $0{,}1281$ y $0{,}7219$. Una caja a la derecha suma las dos hojas con $S_2$: $0{,}15$, la probabilidad total.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-2))

> **Laboratorio interactivo: El árbol de dos etapas: mueve las probabilidades de cada rama y mira el producto en cada hoja y la probabilidad total al sumar las hojas**
>
> Mueve $P(B)$ en la primera etapa y $P(A\mid B)$ y $P(A\mid B^c)$ en la segunda. El árbol redibuja el grosor de cada rama según su probabilidad y escribe el producto en cada hoja. Una barra apilada muestra las cuatro hojas sumando $1$, y la lectura da $P(A)$ como suma de dos hojas y $P(B\mid A)$, la probabilidad de la primera rama vista desde la hoja. El botón «La cartera» pone los valores de dos pólizas sin reemplazo.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-lab-4

## El teorema de la probabilidad total

En el árbol de la cartera, la probabilidad de que la segunda póliza tenga siniestro se obtuvo sumando dos hojas. Es un teorema general: una probabilidad se calcula partiendo el espacio en casos.

**Definición 4.7** (partición). Una **partición** (*partition*) de $\Omega$ es una familia finita o numerable de sucesos $B_1,B_2,\dots$ disjuntos dos a dos, con $\bigcup_iB_i=\Omega$ y $P(B_i)>0$ para cada $i$.

**Teorema 4.8** (teorema de la probabilidad total). Si $B_1,B_2,\dots$ es una partición de $\Omega$, para todo suceso $A$,

$$
P(A)=\sum_iP(A\mid B_i)\,P(B_i).\tag{4.3}
$$

**Demostración · [Teorema 4.8](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#prob04-total).** Los sucesos $A\cap B_i$ son disjuntos, porque los $B_i$ lo son, y su unión es $A\cap\bigcup_iB_i=A\cap\Omega=A$. Por la aditividad numerable y el teorema del producto,

$$
P(A)=\sum_iP(A\cap B_i)=\sum_iP(A\mid B_i)\,P(B_i).\qquad\blacksquare
$$

∎

La fórmula [(4.3)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-total) dice que $P(A)$ es un **promedio ponderado** de las probabilidades condicionales $P(A\mid B_i)$, con pesos $P(B_i)$. En particular, $P(A)$ queda entre la menor y la mayor de las $P(A\mid B_i)$.

*Diagrama: **Una partición y la probabilidad total.** Un rectángulo $\Omega$ cortado en cuatro franjas verticales $B_1,\dots,B_4$ de anchos $0{,}1$; $0{,}3$; $0{,}4$ y $0{,}2$. Un suceso $A$, dibujado como una mancha, cruza las cuatro franjas y queda partido en cuatro trozos $A\cap B_i$. Debajo, cada trozo con su cuenta $P(A\mid B_i)P(B_i)$, y la suma de los cuatro, que es $P(A)$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-3))

**Ejemplo 4.9** (La cartera: la segunda póliza). Con la partición $\{S_1,S_1^c\}$,

$$
P(S_2)=P(S_2\mid S_1)P(S_1)+P(S_2\mid S_1^c)P(S_1^c)=\frac{29}{199}\cdot\frac{30}{200}+\frac{30}{199}\cdot\frac{170}{200}=\frac{30\,(29+170)}{199\cdot200}=0{,}15.
$$

La segunda póliza tiene siniestro con la misma probabilidad que la primera, aunque no se sepa qué salió antes. Sin información, el orden de la extracción no importa: es la misma simetría de la proposición del orden del [cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html).

## El teorema de Bayes: de la causa al efecto y de vuelta

Muchas veces la información viene en la dirección contraria a la pregunta. Se sabe con qué probabilidad cada causa produce un efecto, y lo que interesa, después de ver el efecto, es la probabilidad de cada causa.

**Teorema 4.10** (teorema de Bayes). Si $B_1,B_2,\dots$ es una partición de $\Omega$ y $A$ es un suceso con $P(A)>0$, para cada $j$,

$$
P(B_j\mid A)=\frac{P(A\mid B_j)\,P(B_j)}{\sum_iP(A\mid B_i)\,P(B_i)}.\tag{4.4}
$$

**Demostración · [Teorema 4.10](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#prob04-bayes).** Por la definición, $P(B_j\mid A)=P(A\cap B_j)/P(A)$. El numerador es $P(A\mid B_j)P(B_j)$, por el teorema del producto, y el denominador es $\sum_iP(A\mid B_i)P(B_i)$, por la probabilidad total. $\blacksquare$

∎

La demostración es corta, pero cada término tiene nombre. $P(B_j)$ es la **probabilidad a priori** (*prior*) de la causa $B_j$, antes de ver nada. $P(A\mid B_j)$ es la **verosimilitud** (*likelihood*): qué tan esperable es el efecto observado si la causa es $B_j$. $P(B_j\mid A)$ es la **probabilidad a posteriori** (*posterior*). El denominador no depende de $j$: solo hace que las probabilidades a posteriori sumen $1$. Por eso Bayes se resume así: **a posteriori es proporcional a verosimilitud por a priori**.

El resultado lleva el nombre de Thomas Bayes, cuyo ensayo se publicó en 1763, después de su muerte, gracias a Richard Price; Laplace lo enunció en general, y por su cuenta, en 1774.

*Diagrama: **De la causa al efecto y de vuelta.** Dos árboles con las mismas cuatro hojas. El de la izquierda empieza por la causa (enfermo o sano) y sigue con el efecto (positivo o negativo): sus ramas son la prevalencia, la sensibilidad y la especificidad, los datos que se conocen. El de la derecha empieza por el efecto y sigue con la causa: sus ramas son $P(+)$ y las probabilidades a posteriori, lo que se quiere saber. Las líneas punteadas entre las hojas muestran que cada hoja tiene la misma probabilidad en los dos árboles: Bayes es leer el árbol al revés.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-4))

Con dos causas, $B$ y $B^c$, hay una forma de Bayes más fácil de usar. La **chance** (*odds*) de $B$ es el cociente $P(B)/P(B^c)$: una chance de $1/99$ quiere decir «uno a noventa y nueve».

**Proposición 4.11** (Bayes con chances). Si $0<P(B)<1$ y $P(A\mid B^c)>0$, entonces

$$
\frac{P(B\mid A)}{P(B^c\mid A)}=\frac{P(A\mid B)}{P(A\mid B^c)}\cdot\frac{P(B)}{P(B^c)}.\tag{4.5}
$$

La chance a posteriori es la chance a priori multiplicada por la **razón de verosimilitudes** (*likelihood ratio*).

**Demostración · [Proposición 4.11](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#prob04-chances).** Escribe [(4.4)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-bayes) para $B$ y para $B^c$ y divide: el denominador común se cancela. $\blacksquare$

∎

La ventaja de [(4.5)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-chances) es que se encadena: si llega otra observación, la chance a posteriori de la primera es la chance a priori de la segunda, y se vuelve a multiplicar por su razón de verosimilitudes, siempre que las observaciones sean independientes dada cada causa (una noción que aparece en los casos del final).

**Ejemplo 4.12** (la moneda de dos caras). Una caja tiene dos monedas: una normal y una con cara de los dos lados. Se saca una al azar y se lanza: sale cara. La razón de verosimilitudes es $P(\text{cara}\mid\text{doble})/P(\text{cara}\mid\text{normal})=1/(1/2)=2$, y la chance a priori es $1$. La chance a posteriori es $2$: la probabilidad de tener la moneda doble es $2/3$. Si se lanza otra vez y sale cara de nuevo, la chance se multiplica otra vez por $2$: $4$, es decir, probabilidad $4/5$.

*Diagrama: **Qué implica qué en este capítulo.** Un esquema de demostración con cajas y flechas. De la definición $P(A\mid B)=P(A\cap B)/P(B)$ salen dos flechas: una a «$P_B$ es una probabilidad», que hereda todas las reglas del cap. 2, y otra al teorema del producto. Del producto y de la aditividad numerable sale la probabilidad total; de la definición, el producto y la probabilidad total sale Bayes, y de Bayes, por cociente, la forma con chances. Aparte, la independencia: «$P(A\cap B)=P(A)P(B)$» equivale a «$P(A\mid B)=P(A)$» si $P(B)>0$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-5))

## Independencia de dos sucesos

> **Imagínalo así.** Si te dicen que hoy es martes, ¿cambia la probabilidad de que el dado que vas a lanzar salga $6$? No. Hay información que no informa: saber que ocurrió un suceso no mueve la probabilidad del otro. Eso es la independencia, y no es lo mismo que «no tener nada en común»: dos sucesos que no pueden ocurrir juntos se informan muchísimo, porque saber que pasó uno asegura que el otro no.

**Definición 4.13** (sucesos independientes). Dos sucesos $A$ y $B$ son **independientes** (*independent*) si

$$
P(A\cap B)=P(A)\,P(B).\tag{4.6}
$$

Si $P(B)>0$, equivale a $P(A\mid B)=P(A)$: saber que ocurrió $B$ no cambia la probabilidad de $A$.

La definición con el producto es simétrica en $A$ y $B$ y no pide $P(B)>0$; por eso se prefiere a la de la condicional.

**Proposición 4.14** (la independencia pasa a los complementos). Si $A$ y $B$ son independientes, también lo son $A$ y $B^c$, $A^c$ y $B$, y $A^c$ y $B^c$. Un suceso con $P(A)=0$ o $P(A)=1$ es independiente de cualquier otro.

**Demostración · [Proposición 4.14](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#prob04-indep-complementos).** $A$ es la unión disjunta de $A\cap B$ y $A\cap B^c$, así que $P(A\cap B^c)=P(A)-P(A\cap B)=P(A)-P(A)P(B)=P(A)P(B^c)$. Con los papeles cambiados sale el segundo par, y aplicando lo mismo a $A^c$ y $B$, el tercero. Si $P(A)=0$, entonces $0\le P(A\cap B)\le P(A)=0$ por la monotonía, y $P(A\cap B)=0=P(A)P(B)$. Si $P(A)=1$, $A^c$ tiene probabilidad $0$ y es independiente de $B$; por la primera parte, también lo es $A$. $\blacksquare$

∎

**Ejemplo 4.15** (independientes y no independientes con un dado). Con un dado, sea $A=\{2,4,6\}$, «sale par». Si $B=\{1,2\}$, entonces $P(A\cap B)=P(\{2\})=1/6=\frac12\cdot\frac13=P(A)P(B)$: son independientes, aunque se tocan. Si $B'=\{1,2,3\}$, $P(A\cap B')=1/6\ne\frac12\cdot\frac12$: no lo son, porque saber que salió algo de $B'$ baja la probabilidad de par de $1/2$ a $1/3$. Y si $C=\{1,3,5\}$, disjunto de $A$, $P(A\cap C)=0\ne\frac14$: los sucesos disjuntos con probabilidad positiva nunca son independientes.

*Diagrama: **Disjuntos no es independientes.** Dos cuadrados unitarios. En el de la izquierda, $A$ y $B$ son dos rectángulos que no se tocan: $P(A\cap B)=0$, mientras $P(A)P(B)=0{,}3\cdot0{,}4=0{,}12$; saber que pasó $B$ hace imposible a $A$. En el de la derecha, $A$ es una franja vertical de ancho $0{,}3$ y $B$ una franja horizontal de alto $0{,}4$: se cruzan en un rectángulo de área $0{,}12$, que es exactamente el producto. La independencia es una franja que corta a la otra en la misma proporción en todas partes.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-6))

> **Laboratorio interactivo: ¿Independientes? Predice si dos sucesos sobre un dado lo son y compruébalo con la tabla P(A ∩ B) frente a P(A)·P(B)**
>
> Marca las caras que forman $A$ y las que forman $B$, o pide un par al azar. Antes de ver la respuesta, elige «independientes» o «no independientes». La lectura muestra la tabla de dos por dos con $P(A\cap B)$, $P(A\cap B^c)$, $P(A^c\cap B)$ y $P(A^c\cap B^c)$ frente a los productos, y un rectángulo dibuja $P(A\mid B)$ junto a $P(A)$. El marcador cuenta tus aciertos. Cambia el dado por uno cargado y mira cómo un par independiente deja de serlo.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-lab-5

La independencia es una propiedad de la probabilidad $P$, no de los conjuntos: en el laboratorio, el mismo par de sucesos es independiente con un dado y deja de serlo con otro cargado. Tampoco es causal. Dos sucesos con una causa común, como las ventas de helados y las insolaciones de un día, no son independientes aunque ninguno provoque al otro.

En la cartera, las dos versiones del muestreo se distinguen así. Con reemplazo, las extracciones son independientes: $P(S_1\cap S_2)=0{,}15^2=0{,}0225$. Sin reemplazo no lo son: $0{,}02186\ne0{,}0225$, porque la primera póliza cambia la composición de lo que queda. La diferencia es pequeña porque la muestra es chica frente a la población.

## Independencia de n sucesos: a pares no es lo mismo que mutua

Con tres sucesos o más, la independencia se puede pedir de dos maneras, y no son equivalentes.

**Definición 4.16** (independencia mutua y a pares). Los sucesos $A_1,\dots,A_n$ son **mutuamente independientes** (*mutually independent*) si para toda subfamilia de índices $i_1<i_2<\dots<i_k$, con $2\le k\le n$,

$$
P(A_{i_1}\cap A_{i_2}\cap\dots\cap A_{i_k})=P(A_{i_1})\,P(A_{i_2})\cdots P(A_{i_k}).\tag{4.7}
$$

Son **independientes a pares** (*pairwise independent*) si [(4.7)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-mutua) vale solo para $k=2$. Una familia infinita de sucesos es independiente si lo es cada subfamilia finita.

La independencia mutua pide una ecuación por cada subconjunto de al menos dos índices: $2^n-n-1$ en total. Con $n=3$ son cuatro, las tres parejas y la terna; con $n=10$, son $1013$.

*Diagrama: **Las cuatro condiciones de la independencia de tres sucesos.** El retículo de los subconjuntos de $\{A,B,C\}$: arriba la terna, en el medio las tres parejas, abajo los tres sucesos solos y el vacío. Los de un solo elemento y el vacío están en gris, porque no imponen nada. Las tres parejas, en un color, son la independencia a pares; la terna, en otro, es la condición que falta para la mutua. Al pie: con $n$ sucesos hay $2^n-n-1$ condiciones.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-7))

**Ejemplo 4.17** (a pares no es mutua). Se lanzan dos monedas. Sean $A$ = «la primera sale cara», $B$ = «la segunda sale cara» y $C$ = «las dos coinciden». En los cuatro resultados equiprobables, $A=\{CC,CS\}$, $B=\{CC,SC\}$ y $C=\{CC,SS\}$, cada uno de probabilidad $1/2$. Cada pareja se corta solo en $CC$: $P(A\cap B)=P(A\cap C)=P(B\cap C)=1/4$, el producto. Pero $P(A\cap B\cap C)=P(\{CC\})=1/4\ne1/8$. Son independientes a pares y no mutuamente: $A$ y $B$ juntos determinan $C$, aunque ninguno de los dos por separado diga nada de él. El ejemplo, con otro disfraz, se atribuye a Serguéi Bernstein.

*Diagrama: **Tres sucesos sobre dos monedas.** Una tabla con los cuatro resultados $CC$, $CS$, $SC$ y $SS$ en las filas y los sucesos $A$, $B$ y $C$ en las columnas, con una marca donde el suceso ocurre. Debajo, las cuatro comprobaciones: las tres parejas dan $1/4=\frac12\cdot\frac12$, con una señal de visto, y la terna da $1/4\ne1/8$, tachada.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-8))

> **Laboratorio interactivo: A pares no es mutua: lanza dos monedas, define A, B y C = «coinciden», y mira las tres parejas independientes y la terna que no lo es**
>
> Lanza las dos monedas de a 100 o de a 1000 veces, con semilla. La tabla cuenta las frecuencias de $A$, $B$, $C$, de cada pareja y de la terna, y las pone junto a los productos de las frecuencias. Las barras muestran que las tres parejas rondan $1/4$, como el producto, y que la terna también ronda $1/4$, el doble de $1/8$. Cambia $C$ por «la segunda sale sello» u otro suceso y mira qué condiciones se rompen.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-lab-6

Lo que sí se conserva con la independencia mutua es el paso a los complementos.

**Teorema 4.18** (complementos de sucesos mutuamente independientes). Si $A_1,\dots,A_n$ son mutuamente independientes y se reemplaza cualquier subfamilia de ellos por sus complementos, la familia que resulta sigue siendo mutuamente independiente. En particular,

$$
P\Bigl(\bigcup_{i=1}^nA_i\Bigr)=1-\prod_{i=1}^n\bigl(1-P(A_i)\bigr).\tag{4.8}
$$

La idea: basta cambiar un suceso por su complemento, una vez, y repetir; y para uno solo, la cuenta es la de dos sucesos, con $D$ la intersección de los demás.

**Demostración · [Teorema 4.18](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#prob04-mutua-complementos).** Basta ver que cambiar **un** suceso, digamos $A_1$, por $A_1^c$ conserva la independencia mutua; cambiando uno a la vez se llega a cualquier subfamilia. Hay que comprobar [(4.7)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-mutua) para cada subfamilia de la familia nueva. Las que no contienen a $A_1^c$ ya cumplían la ecuación. Si una la contiene, sea $D=A_{i_2}\cap\dots\cap A_{i_k}$ la intersección de los demás, con $i_2,\dots,i_k\ne1$. Por la independencia mutua de la familia original, $P(D)=\prod_{j\ge2}P(A_{i_j})$ y $P(A_1\cap D)=P(A_1)P(D)$. Entonces

$$
P(A_1^c\cap D)=P(D)-P(A_1\cap D)=P(D)\bigl(1-P(A_1)\bigr)=P(A_1^c)\prod_{j\ge2}P(A_{i_j}).
$$

Para la fórmula del final: el complemento de $\bigcup_iA_i$ es $\bigcap_iA_i^c$, y los $A_i^c$ son mutuamente independientes, así que $P\bigl(\bigcap_iA_i^c\bigr)=\prod_i\bigl(1-P(A_i)\bigr)$. $\blacksquare$

∎

**Ejemplo 4.19** (La cartera: al menos un siniestro en el mes). Las $200$ pólizas tienen siniestro en un mes, cada una con probabilidad $0{,}02$, y los sucesos «la póliza $i$ tiene siniestro» son mutuamente independientes. Para dos pólizas concretas, la probabilidad de que las dos tengan siniestro es $0{,}02^2=0{,}0004$. Por [(4.8)](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#eq:prob04-alguno), la probabilidad de que ninguna de las $200$ tenga siniestro es $0{,}98^{200}=0{,}0176$, y la de que haya al menos uno, $1-0{,}0176=0{,}9824$. El número de siniestros del mes es la binomial $\text{Bin}(200;\,0{,}02)$ del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html), y $0{,}0176$ es su masa en $0$.

## Casos: pruebas diagnósticas, el problema de Monty Hall y el fraude en reclamos

### La prueba diagnóstica

Una prueba para una enfermedad se describe con dos números. La **sensibilidad** (*sensitivity*) es $P(+\mid E)$, la probabilidad de que dé positivo en un enfermo; la **especificidad** (*specificity*) es $P(-\mid E^c)$, la de que dé negativo en un sano. La **prevalencia** (*prevalence*) es $P(E)$, la proporción de enfermos en la población. Lo que le importa al paciente es otra cosa: el **valor predictivo positivo** (*positive predictive value*, VPP), $P(E\mid +)$.

**Ejemplo 4.20** (sensibilidad 95 %, especificidad 90 %, prevalencia 1 %). Por la probabilidad total, $P(+)=0{,}95\cdot0{,}01+0{,}10\cdot0{,}99=0{,}0095+0{,}099=0{,}1085$. Por Bayes,

$$
P(E\mid +)=\frac{0{,}95\cdot0{,}01}{0{,}1085}=0{,}0876.
$$

Con **frecuencias naturales** (*natural frequencies*) se ve mejor: de $10\,000$ personas, $100$ están enfermas y $95$ de ellas dan positivo; de las $9900$ sanas, $990$ dan positivo por error. Hay $1085$ positivos, y solo $95$ son enfermos. La prueba es buena, pero la enfermedad es tan rara que los falsos positivos de los muchos sanos superan a los verdaderos positivos de los pocos enfermos. Un negativo, en cambio, es muy confiable: $P(E^c\mid -)=\frac{0{,}90\cdot0{,}99}{0{,}90\cdot0{,}99+0{,}05\cdot0{,}01}=0{,}9994$.

Si la persona se repite la prueba y los dos resultados son independientes **dado** su estado (dado que está enferma, y dado que está sana), Bayes con chances da la respuesta: la razón de verosimilitudes de un positivo es $0{,}95/0{,}10=9{,}5$, y la chance pasa de $1/99$ a $9{,}5/99$ y después a $9{,}5^2/99$, es decir, a una probabilidad de $0{,}4769$. Esa hipótesis tiene nombre: $A$ y $B$ son **condicionalmente independientes** (*conditionally independent*) dado $C$ si $P(A\cap B\mid C)=P(A\mid C)\,P(B\mid C)$, es decir, si son independientes para la probabilidad $P_C$.

*Diagrama: **Frecuencias naturales en dos casos.** Dos árboles de conteos lado a lado. A la izquierda, la prueba diagnóstica: $10\,000$ personas, $100$ enfermas ($95$ positivas, $5$ negativas) y $9900$ sanas ($990$ positivas, $8910$ negativas); los $1085$ positivos se juntan en una caja que dice $95/1085=0{,}0876$. A la derecha, el detector de fraude: $10\,000$ reclamos, $500$ fraudulentos ($450$ alertas) y $9500$ legítimos ($475$ alertas); las $925$ alertas se juntan en una caja que dice $450/925=0{,}4865$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-9))

> **Laboratorio interactivo: La prueba diagnóstica: mueve la prevalencia, la sensibilidad y la especificidad y mira cuántos positivos son verdaderos**
>
> Mueve la prevalencia, de $0{,}1\,\%$ a $50\,\%$, la sensibilidad y la especificidad. Una cuadrícula de $1000$ personas se colorea: enfermos positivos, enfermos negativos, sanos positivos y sanos negativos. La lectura da el valor predictivo positivo y el negativo con la fórmula de Bayes, y los cuenta en la cuadrícula. «Simular 10 000 pacientes» los genera con semilla y compara la proporción de enfermos entre los positivos con la fórmula. La curva de abajo muestra el valor predictivo positivo contra la prevalencia, con tu punto marcado.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-lab-1

### Práctica (en la terminal): Bayes para una tabla de prevalencias, con diez mil pacientes simulados

Vas a escribir una función que aplica Bayes a una prueba con sensibilidad $0{,}95$ y especificidad $0{,}90$, a evaluarla para seis prevalencias y a compararla con $10\,000$ pacientes simulados en cada caso. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `bayes_prevalencias.py` dentro de `probabilidad`.

```
"""Bayes en una prueba diagnóstica: fórmula para varias prevalencias y diez mil pacientes simulados.

Uso: python bayes_prevalencias.py
"""
import numpy as np
import matplotlib.pyplot as plt

def bayes(prevalencia, sensibilidad, especificidad):
    """Devuelve P(enfermo | positivo) y P(sano | negativo)."""
    p_pos = sensibilidad * prevalencia + (1 - especificidad) * (1 - prevalencia)
    vpp = sensibilidad * prevalencia / p_pos
    vpn = especificidad * (1 - prevalencia) / (1 - p_pos)
    return vpp, vpn

sens, espec = 0.95, 0.90
prevalencias = [0.001, 0.01, 0.05, 0.10, 0.20, 0.50]
rng = np.random.default_rng(2026)
pacientes = 10_000

print("prevalencia  VPP fórmula  VPP simulado  positivos  verdaderos")
simulados = []
for prev in prevalencias:
    enfermo = rng.random(pacientes) < prev
    positivo = np.where(enfermo, rng.random(pacientes) < sens, rng.random(pacientes) < 1 - espec)
    verdaderos = np.sum(enfermo & positivo)
    vpp_sim = verdaderos / positivo.sum()
    simulados.append(vpp_sim)
    vpp, _ = bayes(prev, sens, espec)
    print(f"{prev:11.3f}  {vpp:11.4f}  {vpp_sim:12.4f}  {positivo.sum():9d}  {verdaderos:10d}")

print("VPN con prevalencia 0,01:", round(bayes(0.01, sens, espec)[1], 4))

malla = np.logspace(-3, 0, 200)[:-1]
fig, eje = plt.subplots(figsize=(8, 4.5))
eje.semilogx(malla, [bayes(p, sens, espec)[0] for p in malla], label="P(enfermo | positivo), fórmula")
eje.semilogx(prevalencias, simulados, "o", label="10 000 pacientes simulados")
eje.set_xlabel("prevalencia")
eje.set_ylabel("valor predictivo positivo")
eje.set_title("Sensibilidad 0,95 y especificidad 0,90")
eje.legend()
plt.tight_layout()
plt.savefig("bayes_prevalencias.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python bayes_prevalencias.py
```

3. Si prefieres R, este guion hace lo mismo sin la figura. Corre en R instalado o, sin instalar nada, pegado en webR (https://webr.r-wasm.org/latest/, R en el navegador). Su generador de números no es el de NumPy, así que las columnas simuladas cambian un poco.

```
# Bayes en una prueba diagnóstica, en R: fórmula y diez mil pacientes simulados.
bayes <- function(prevalencia, sens = 0.95, espec = 0.90) {
  p_pos <- sens * prevalencia + (1 - espec) * (1 - prevalencia)
  sens * prevalencia / p_pos
}
set.seed(2026)
for (prev in c(0.001, 0.01, 0.05, 0.10, 0.20, 0.50)) {
  enfermo <- runif(10000) < prev
  positivo <- ifelse(enfermo, runif(10000) < 0.95, runif(10000) < 0.10)
  cat(sprintf("%6.3f  fórmula %.4f  simulado %.4f\n", prev, bayes(prev),
              sum(enfermo & positivo) / sum(positivo)))
}
```

**Qué observar:** con prevalencia $0{,}01$, la fórmula da $0{,}0876$ y la simulación con semilla 2026, $0{,}0929$: de $1098$ positivos, solo $102$ están enfermos. Con prevalencia $0{,}001$, apenas $5$ de $1038$ positivos son verdaderos. Con prevalencia baja, la mayoría de los positivos son falsos aunque la prueba sea muy buena; con $0{,}5$, el valor predictivo sube a $0{,}9048$. La prueba no cambió: cambió la probabilidad a priori.

### El problema de Monty Hall

En un concurso hay tres puertas: detrás de una hay un auto y detrás de las otras dos, cabras. Eliges una puerta, digamos la $1$. El presentador, que sabe dónde está el auto, abre otra puerta que tiene una cabra, digamos la $3$, y te ofrece cambiar a la $2$. ¿Conviene cambiar? El problema lo planteó Steve Selvin en 1975 en *The American Statistician*, y se volvió famoso en 1990, cuando Marilyn vos Savant respondió en la revista *Parade* que sí, y miles de lectores le escribieron, muchos con doctorados, para decirle que se equivocaba.

Las reglas importan, y hay que escribirlas: el auto está detrás de cada puerta con probabilidad $1/3$; el presentador siempre abre una puerta distinta de la tuya y con cabra, y si puede elegir entre dos, elige al azar.

**Proposición 4.21** (cambiar gana con probabilidad 2/3). Con esas reglas, si elegiste la puerta $1$ y el presentador abre la $3$, la probabilidad de que el auto esté en la $2$ es $2/3$, y la de que esté en la $1$, $1/3$.

**Demostración · [Proposición 4.21](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#prob04-monty).** Sea $B_i$ = «el auto está en la puerta $i$», una partición con $P(B_i)=1/3$, y $A$ = «el presentador abre la $3$». Si el auto está en la $1$, puede abrir la $2$ o la $3$, y elige al azar: $P(A\mid B_1)=1/2$. Si está en la $2$, está obligado a abrir la $3$: $P(A\mid B_2)=1$. Si está en la $3$, no la abre: $P(A\mid B_3)=0$. Por Bayes,

$$
P(B_2\mid A)=\frac{1\cdot\frac13}{\frac12\cdot\frac13+1\cdot\frac13+0\cdot\frac13}=\frac{1/3}{1/2}=\frac23,
$$

y $P(B_1\mid A)=\frac{(1/2)(1/3)}{1/2}=\frac13$. $\blacksquare$

∎

La intuición de «quedan dos puertas, mitad y mitad» olvida que el presentador no abre puertas al azar: su elección depende de dónde está el auto, y por eso informa. Tu puerta conserva su $1/3$ porque el presentador siempre puede abrir una cabra, sea cual sea tu elección; la otra puerta cerrada acumula los $2/3$ restantes.

*Diagrama: **El árbol de Monty Hall.** Un árbol de dos niveles para quien eligió la puerta $1$. Primer nivel: el auto está en la puerta $1$, $2$ o $3$, cada rama con $1/3$. Segundo nivel: la puerta que abre el presentador; desde «auto en $1$», dos ramas de $1/2$ (abre $2$ o abre $3$); desde «auto en $2$», una sola rama de probabilidad $1$ (abre $3$); desde «auto en $3$», una sola rama (abre $2$). Las hojas donde abre la $3$, con $1/6$ y $1/3$, están resaltadas: cambiar gana en la de $1/3$, el doble que quedarse.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-diagrama-10))

> **Laboratorio interactivo: Monty Hall: juega cambiando y sin cambiar de puerta y mira la frecuencia de aciertos de cada estrategia**
>
> Juega a mano: elige una puerta, mira cuál abre el presentador y decide si cambias. O pide 100 o 1000 juegos automáticos con semilla para cada estrategia. Las barras muestran la frecuencia de aciertos de «cambiar» y de «quedarse» junto a $2/3$ y $1/3$. Activa «Presentador distraído», que abre al azar una de las otras dos puertas y a veces muestra el auto: entre los juegos en que mostró una cabra, cambiar ya no gana más que quedarse.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html#04-lab-2

### El fraude en los reclamos

Volvamos a la cartera. Supón que el $5\,\%$ de los reclamos que llegan a la aseguradora son fraudulentos, y que un detector automático marca como sospechoso el $90\,\%$ de los fraudes (sensibilidad) y deja pasar sin alerta el $95\,\%$ de los reclamos legítimos (especificidad). Llega una alerta. Por Bayes,

$$
P(\text{fraude}\mid\text{alerta})=\frac{0{,}90\cdot0{,}05}{0{,}90\cdot0{,}05+0{,}05\cdot0{,}95}=\frac{0{,}045}{0{,}0925}=0{,}4865.
$$

Menos de la mitad de las alertas son fraudes: de $10\,000$ reclamos, $450$ fraudes dan alerta y también $475$ reclamos legítimos. Si un segundo detector, condicionalmente independiente del primero dado que el reclamo es o no fraudulento y con la misma sensibilidad y especificidad, también da alerta, la chance pasa de $0{,}05/0{,}95$ a $(0{,}05/0{,}95)\cdot18^2$, porque cada alerta tiene razón de verosimilitudes $0{,}90/0{,}05=18$, y la probabilidad de fraude sube a $0{,}9446$. Por eso los sistemas reales no castigan una alerta sola: la mandan a revisión, y combinan varias señales antes de rechazar un reclamo.

> **En la práctica.** **Bayes en producción.** Los primeros filtros de correo no deseado que funcionaron bien, popularizados por el ensayo «A Plan for Spam» de Paul Graham en 2002, aplican Bayes palabra por palabra: la probabilidad a priori de que un correo sea basura se multiplica por la razón de verosimilitudes de cada palabra, suponiendo que las palabras son condicionalmente independientes dada la clase. Es el **clasificador bayesiano ingenuo** (*naive Bayes classifier*), que en Python está en `sklearn.naive_bayes` (`MultinomialNB`, `BernoulliNB`). La misma cuenta del valor predictivo decide los programas de tamizaje médico y la sintonía de los detectores de fraude en seguros y tarjetas de crédito, donde el costo de revisar una alerta falsa se pone frente al de dejar pasar un fraude. Las **pruebas A/B** (*A/B testing*) bayesianas de los sitios web actualizan la probabilidad de que una versión sea mejor a medida que llegan los clics. En R, la prueba diagnóstica cabe en dos líneas con vectores; en los asistentes de demostración, mathlib define la probabilidad condicional como `ProbabilityTheory.cond` y la independencia de conjuntos como `ProbabilityTheory.IndepSet`. El curso de [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html) lleva Bayes de los sucesos a los parámetros.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Con dos dados, calcula $P(\text{suma}=8\mid\text{dobles})$ y $P(\text{dobles}\mid\text{suma}=8)$, y explica por qué son distintas.

**Pista.** Las dos tienen el mismo numerador, $P(\{(4,4)\})$.

**Solución.** $P(\text{suma}=8\mid\text{dobles})=\frac{1/36}{6/36}=\frac16$ y $P(\text{dobles}\mid\text{suma}=8)=\frac{1/36}{5/36}=\frac15$. Comparten el numerador y cambian el denominador: hay seis dobles y cinco pares con suma $8$.

**Ejercicio 4.2** ★☆☆. El auditor saca tres pólizas de la cartera. Calcula la probabilidad de que las tres hayan tenido siniestro sin reemplazo, con el teorema del producto, y con reemplazo.

**Pista.** Sin reemplazo, cada rama del árbol tiene una póliza con siniestro menos y una póliza menos.

**Solución.** Sin reemplazo, $\frac{30}{200}\cdot\frac{29}{199}\cdot\frac{28}{198}=0{,}003091$. Con reemplazo, las extracciones son independientes y $0{,}15^3=0{,}003375$.

**Ejercicio 4.3** ★★☆. Demuestra que si $0<P(A)$, $0<P(B)$ y $P(A\mid B)>P(A)$, entonces $P(B\mid A)>P(B)$. Interprétalo.

**Pista.** Las dos desigualdades equivalen a $P(A\cap B)>P(A)P(B)$.

**Solución.** $P(A\mid B)>P(A)$ equivale, multiplicando por $P(B)>0$, a $P(A\cap B)>P(A)P(B)$, y dividiendo por $P(A)>0$, a $P(B\mid A)>P(B)$. Si $B$ hace más probable a $A$, también $A$ hace más probable a $B$: la «asociación positiva» entre sucesos es simétrica, aunque las dos condicionales sean números distintos.

**Ejercicio 4.4** ★★☆. En Monty Hall, supón que el presentador no sabe dónde está el auto y abre al azar una de las dos puertas que no elegiste. Abre la $3$ y aparece una cabra. Demuestra que ahora cambiar gana con probabilidad $1/2$.

**Pista.** Ahora $P(\text{abre la 3 y hay cabra}\mid B_2)=1/2$, no $1$.

**Solución.** Sea $A$ = «abre la $3$ y hay cabra». $P(A\mid B_1)=1/2$, $P(A\mid B_2)=1/2$ y $P(A\mid B_3)=0$. Por Bayes, $P(B_2\mid A)=\frac{(1/2)(1/3)}{(1/2)(1/3)+(1/2)(1/3)}=\frac12$. La elección del presentador ya no depende de dónde está el auto, salvo por el riesgo de mostrarlo, y ese riesgo afecta a $B_1$ y a $B_2$ por igual.

**Ejercicio 4.5** ★★☆. En la prueba diagnóstica (prevalencia $1\,\%$, sensibilidad $95\,\%$, especificidad $90\,\%$), ¿cuántos positivos seguidos, condicionalmente independientes dado el estado del paciente, hacen falta para que la probabilidad de estar enfermo pase de $0{,}95$?

**Pista.** Después de $k$ positivos la chance es $9{,}5^k/99$. Una probabilidad de $0{,}95$ es una chance de $19$.

**Solución.** Hace falta $9{,}5^k/99>19$, es decir, $9{,}5^k>1881$. Con $k=3$, $857{,}4$; con $k=4$, $8145$. Hacen falta cuatro: las probabilidades son $0{,}0876$; $0{,}4769$; $0{,}8965$ y $0{,}9880$.

**Ejercicio 4.6** ★★☆. Demuestra que un suceso $A$ es independiente de sí mismo si y solo si $P(A)=0$ o $P(A)=1$.

**Pista.** Independiente de sí mismo quiere decir $P(A\cap A)=P(A)^2$.

**Solución.** $P(A)=P(A\cap A)=P(A)^2$ equivale a $P(A)\bigl(1-P(A)\bigr)=0$. Los únicos sucesos que ninguna información puede mover son los que ya son seguros o imposibles, salvo probabilidad cero.

**Ejercicio 4.7** ★★★. En $\Omega=\{1,\dots,8\}$ con puntos equiprobables, sean $A=\{1,2,3,4\}$, $B=\{1,2,3,5\}$ y $C=\{1,4,5,6\}$. Demuestra que $P(A\cap B\cap C)=P(A)P(B)P(C)$, pero que $A$, $B$ y $C$ no son mutuamente independientes. ¿Qué parejas son independientes?

**Pista.** Calcula las cuatro intersecciones.

**Solución.** Cada suceso tiene probabilidad $1/2$. $A\cap B\cap C=\{1\}$, de probabilidad $1/8=(1/2)^3$. Pero $A\cap B=\{1,2,3\}$ tiene probabilidad $3/8\ne1/4$: $A$ y $B$ no son independientes. $A\cap C=\{1,4\}$ y $B\cap C=\{1,5\}$ tienen probabilidad $1/4$: esas dos parejas sí lo son. La condición de la terna sola no basta, igual que las de las parejas solas no bastaban en el ejemplo de las dos monedas.

**Ejercicio 4.8** ★★★. Demuestra que si $A$, $B$ y $C$ son mutuamente independientes, entonces $A\cup B$ es independiente de $C$, y $A\cap B$ también.

**Pista.** Para la unión, usa $P\bigl((A\cup B)\cap C\bigr)=P(A\cap C)+P(B\cap C)-P(A\cap B\cap C)$.

**Solución.** Para la intersección: $P(A\cap B\cap C)=P(A)P(B)P(C)=P(A\cap B)P(C)$. Para la unión: $P\bigl((A\cup B)\cap C\bigr)=P(A)P(C)+P(B)P(C)-P(A)P(B)P(C)=\bigl(P(A)+P(B)-P(A)P(B)\bigr)P(C)=P(A\cup B)P(C)$, porque $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ y $P(A\cap B)=P(A)P(B)$.

**Ejercicio 4.9** ★★★. En un estudio de 1986 sobre cálculos renales se compararon dos tratamientos en 350 pacientes cada uno. Con cálculos chicos, el tratamiento A curó a $81$ de $87$ y el B a $234$ de $270$; con cálculos grandes, A curó a $192$ de $263$ y B a $55$ de $80$. Comprueba que A cura mejor en los dos grupos y que, juntando los grupos, B cura mejor. Explica la contradicción con la probabilidad total.

**Pista.** Para cada tratamiento, $P(\text{cura})=P(\text{cura}\mid\text{chico})P(\text{chico})+P(\text{cura}\mid\text{grande})P(\text{grande})$, con pesos distintos para A y para B.

**Solución.** Con cálculos chicos, A cura el $93{,}1\,\%$ y B el $86{,}7\,\%$; con grandes, A el $73{,}0\,\%$ y B el $68{,}8\,\%$. Juntando, A cura $273/350=78\,\%$ y B $289/350=82{,}6\,\%$. Por la probabilidad total, cada tasa global es un promedio ponderado de las dos condicionales, y los pesos son distintos: A se aplicó sobre todo a cálculos grandes ($263$ de $350$), los difíciles, y B a chicos ($270$ de $350$). Es la **paradoja de Simpson** (*Simpson's paradox*): una asociación puede invertirse al juntar grupos si la variable que los separa influye en el tratamiento y en el resultado.

## Con la IA

### Prompt para la IA: Bayes con frecuencias naturales

```
Dame tres problemas de Bayes con datos realistas (una prueba médica, un filtro de correo, un detector de fraude), sin resolverlos. Para cada uno, yo armaré la tabla de frecuencias naturales con 10 000 casos y calcularé la probabilidad a posteriori. Revisa mi tabla fila por fila y señala si confundo la sensibilidad con el valor predictivo.
```

### Prompt para la IA: ¿Mutua o a pares?

```
Propónme cinco familias de tres sucesos sobre dados, monedas o cartas. Para cada una diré si son independientes a pares, mutuamente independientes o ninguna de las dos, mostrando las cuatro ecuaciones. Corrígeme con la ecuación concreta que falla cuando me equivoque.
```

## La idea clave

La probabilidad condicional $P(A\mid B)=P(A\cap B)/P(B)$ es la probabilidad después de saber que ocurrió $B$: tacha lo que $B$ descarta y renormaliza lo que queda, y el resultado es otra probabilidad, con todas sus reglas. De la definición salen el teorema del producto, que multiplica las ramas de un árbol; la probabilidad total, que suma las hojas, y Bayes, que lee el árbol al revés, de los efectos a las causas. Dos sucesos son independientes cuando la información de uno no mueve al otro, y con tres o más hay que pedirlo para cada subfamilia: a pares no basta. La prueba diagnóstica, Monty Hall y el fraude enseñan lo mismo: la probabilidad a priori y la manera en que se obtuvo la información pesan tanto como el dato. **La información reduce el espacio muestral: condicionar es renormalizar.**

## Pruébate

### Pruébate

- **¿Por qué $P(\cdot\mid B)$ es una probabilidad?**
  Respuesta: Porque es no negativa, vale 1 en Ω y es numerablemente aditiva: hereda los axiomas de P, y dividir por P(B) solo ajusta la escala.
- **¿Qué dice el teorema del producto en un árbol?**
  Respuesta: Que la probabilidad de una hoja es el producto de las probabilidades condicionales de las ramas del camino.
- **¿Por qué la segunda póliza sacada sin reemplazo tiene siniestro con probabilidad 0,15, igual que la primera?**
  Respuesta: Por la probabilidad total: 29/199·30/200 + 30/199·170/200 = 0,15. Sin información sobre la primera, el orden no importa.
- **¿Qué son la probabilidad a priori, la verosimilitud y la a posteriori en Bayes?**
  Respuesta: P(B), antes del dato; P(A | B), lo esperable del dato si la causa es B; P(B | A), después del dato.
- **¿Son independientes dos sucesos disjuntos?**
  Respuesta: Solo si alguno tiene probabilidad 0; si los dos son posibles, saber que pasó uno hace imposible al otro.
- **¿Cuántas condiciones pide la independencia mutua de n sucesos?**
  Respuesta: Una por cada subfamilia de al menos dos: 2ⁿ − n − 1.
- **¿Por qué en Monty Hall conviene cambiar?**
  Respuesta: Porque el presentador abre siempre una cabra y su elección depende de dónde está el auto; tu puerta conserva 1/3 y la otra cerrada se queda con 2/3.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la paradoja de Borel-Kolmogorov y por qué muestra que condicionar a un suceso de probabilidad cero no está bien definido sin más datos?
   Pista: busca «Borel–Kolmogorov paradox great circle».
2. ¿Qué es la falacia del fiscal y en qué juicios reales se ha cometido?
   Pista: busca «prosecutor's fallacy» y «Sally Clark».
3. ¿Qué es una curva ROC (característica operativa del receptor, *receiver operating characteristic*) y cómo se elige el umbral de una prueba que da un número en lugar de un sí o un no?
   Pista: busca «ROC curve sensitivity specificity threshold».
4. ¿Qué dice el teorema de De Finetti sobre las sucesiones intercambiables y qué tiene que ver con extraer sin reemplazo?
   Pista: busca «de Finetti theorem exchangeable sequences».
5. ¿Por qué el clasificador bayesiano ingenuo funciona bien aunque las palabras de un correo no sean independientes?
   Pista: busca «naive Bayes optimality independence violated Domingos Pazzani».

## Para saber más

### Para saber más

- [Bayes' theorem](https://en.wikipedia.org/wiki/Bayes%27_theorem) · el teorema, su historia y sus usos, en inglés
- [Monty Hall problem](https://en.wikipedia.org/wiki/Monty_Hall_problem) · el problema, sus variantes y la polémica de 1990, en inglés
- [A Plan for Spam, de Paul Graham](https://www.paulgraham.com/spam.html) · el ensayo de 2002 que popularizó los filtros bayesianos, en inglés
- [Naive Bayes en scikit-learn](https://scikit-learn.org/stable/modules/naive_bayes.html) · los clasificadores bayesianos ingenuos y sus supuestos, en inglés
- [Seeing Theory: inferencia bayesiana](https://seeing-theory.brown.edu/bayesian-inference/index.html) · visualizaciones interactivas de la probabilidad condicional y Bayes, en inglés
