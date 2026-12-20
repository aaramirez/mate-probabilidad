---
titulo: "σ-álgebras y los axiomas de Kolmogorov"
curso: "Probabilidad"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# σ-álgebras y los axiomas de Kolmogorov

*Toda regla para calcular probabilidades, desde «la probabilidad de no A es uno menos la de A» hasta la fórmula de inclusión y exclusión, se deduce de tres axiomas. Este capítulo los escribe y los demuestra todos. Antes elige sobre qué conjuntos se define la probabilidad: una **σ-álgebra**, una familia de sucesos cerrada bajo «no» y bajo «o» numerable. Aparecen la σ-álgebra generada, los **borelianos** de la recta, las consecuencias de los axiomas, las desigualdades de Boole y Bonferroni con la cartera de pólizas y la continuidad de la probabilidad, que permite pasar al límite en sucesiones de sucesos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), la frecuencia relativa cumplió tres reglas: está entre 0 y 1, vale 1 en el suceso seguro y se suma en sucesos incompatibles. Este capítulo las convierte en axiomas y deduce de ellas el resto. Antes hay que contestar una pregunta que el cap. 1 dejó abierta: ¿a qué subconjuntos de $\Omega$ se les asigna probabilidad? La respuesta, una σ-álgebra, es el tema que [Teoría de la medida](https://aaramirez.github.io/medida/02-sigma-algebras.html) desarrolla a fondo; aquí se toma lo necesario y se mira con ojos de probabilidad.

## σ-álgebra, espacio probabilizable y sus teoremas básicos

> **Imagínalo así.** Una oficina de informes responde preguntas de sí o no sobre lo que pasó en un experimento. Si sabe responder «¿ocurrió $A$?», también sabe responder «¿no ocurrió $A$?». Si sabe responder sobre cada uno de una lista de sucesos, también sabe responder «¿ocurrió alguno?». Una σ-álgebra es la lista de preguntas que la oficina sabe contestar, con esa doble garantía.

¿Por qué no declarar suceso a todo subconjunto de $\Omega$, como en el cap. 1? En los espacios finitos o numerables se puede, y se hace. En $[0,1]$ no: no existe ninguna función definida en **todos** los subconjuntos de $[0,1]$ que cumpla los axiomas y le dé a cada intervalo su longitud. El ejemplo que lo muestra, el conjunto de Vitali, está en [Teoría de la medida](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html). Hay que elegir una familia más chica de sucesos, y la elección tiene que ser estable bajo las operaciones del cap. 1.

**Definición 2.1** (σ-álgebra y espacio probabilizable). Una familia $\mathcal F$ de subconjuntos de $\Omega$ es una **σ-álgebra** (*σ-algebra*) si

(S1) $\Omega\in\mathcal F$;

(S2) si $A\in\mathcal F$, entonces $A^c\in\mathcal F$;

(S3) si $A_1,A_2,\ldots\in\mathcal F$, entonces $\bigcup_{n=1}^\infty A_n\in\mathcal F$.

Si en (S3) solo se piden uniones finitas, $\mathcal F$ es un **álgebra** (*algebra* o *field of sets*). El par $(\Omega,\mathcal F)$ es un **espacio probabilizable** (*measurable space*), y los elementos de $\mathcal F$ son los sucesos.

*Diagrama: **Las tres piezas de un modelo.** Tres cajas de izquierda a derecha. La primera, $\Omega$, con algunos puntos: los resultados posibles. La segunda, $\mathcal F$, con algunos subconjuntos de $\Omega$ dibujados como regiones: los sucesos, cerrados bajo complemento y unión numerable. La tercera, el intervalo $[0,1]$. Una flecha de $\mathcal F$ a $[0,1]$ rotulada $P$, la probabilidad. Una llave abarca las dos primeras cajas: espacio probabilizable $(\Omega,\mathcal F)$; otra abarca las tres: espacio probabilizado $(\Omega,\mathcal F,P)$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-1))

**Proposición 2.2** (lo que una σ-álgebra contiene). Si $\mathcal F$ es una σ-álgebra y $A,B,A_1,A_2,\ldots\in\mathcal F$, entonces

(a) $\varnothing\in\mathcal F$;

(b) $A\cup B\in\mathcal F$, y toda unión finita de sucesos es un suceso;

(c) $\bigcap_{n=1}^\infty A_n\in\mathcal F$, y $A\cap B\in\mathcal F$;

(d) $A\setminus B\in\mathcal F$ y $A\,\triangle\,B\in\mathcal F$.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-cerrada).** (a) $\varnothing=\Omega^c$, por (S1) y (S2). (b) La sucesión $A,B,\varnothing,\varnothing,\dots$ está en $\mathcal F$ por (a), y su unión es $A\cup B$, que está en $\mathcal F$ por (S3); lo mismo con $n$ sucesos seguidos de vacíos. (c) Por De Morgan ([cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html)), $\bigcap_nA_n=\bigl(\bigcup_nA_n^c\bigr)^c$; cada $A_n^c$ está por (S2), su unión por (S3) y el complemento otra vez por (S2). La intersección de dos es el caso $A,B,\Omega,\Omega,\dots$ (d) $A\setminus B=A\cap B^c$, por (S2) y (c), y $A\triangle B=(A\setminus B)\cup(B\setminus A)$, por (b). $\blacksquare$

∎

Una σ-álgebra es, entonces, una familia donde se puede operar sin salir: con complementos, uniones e intersecciones, finitas o numerables, en cualquier orden.

*Diagrama: **Qué implica qué en una σ-álgebra.** Arriba, los tres axiomas (S1), (S2) y (S3) en cajas. Flechas rotuladas con el argumento llevan a las consecuencias: de (S1) y (S2), $\varnothing\in\mathcal F$; de eso y (S3), las uniones finitas (completar con vacíos); de (S2), (S3) y De Morgan, las intersecciones numerables; de complemento e intersección, la diferencia; de diferencia y unión finita, la diferencia simétrica. Al pie, el contraste: un álgebra tiene todas las flechas finitas y le faltan las numerables.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-2))

**Ejemplo 2.3** (σ-álgebras y una que no lo es). (a) La σ-álgebra **trivial** $\{\varnothing,\Omega\}$, la más pequeña: solo se sabe que ocurrió algo.

(b) Las **partes** de $\Omega$, $2^\Omega$, la más grande: todo subconjunto es un suceso. Es la que se usa en los espacios finitos y numerables.

(c) Para un suceso $A$, la familia $\{\varnothing,A,A^c,\Omega\}$: lo que se sabe cuando solo se observa si ocurrió $A$.

(d) En $\Omega=\mathbb N$, la familia de los conjuntos **finitos o cofinitos** (de complemento finito) es un álgebra, pero no una σ-álgebra: cada $\{2k\}$ es finito, y la unión numerable de todos, los pares, no es finita ni cofinita.

(e) En $\Omega=\mathbb R$, la familia de los conjuntos **numerables o conumerables** es una σ-álgebra ([Ejercicio 2.3](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-ejr-conumerable)). No contiene a $[0,1]$: es demasiado pobre para hablar de intervalos.

> **Laboratorio interactivo: ¿Es σ-álgebra? Propón una colección de subconjuntos de un conjunto de cuatro puntos y mira qué axioma falla, con el suceso que falta resaltado**
>
> Los 16 subconjuntos de $\Omega=\{a,b,c,d\}$ forman un diagrama por niveles, del vacío abajo a $\Omega$ arriba. Toca los subconjuntos para meterlos o sacarlos de tu colección, o parte de una de las colecciones de la lista. La lectura revisa (S1), (S2) y (S3) y nombra el primer suceso que falta; en el dibujo, lo que falta se resalta en otro color. «Completar» agrega lo que falta hasta obtener la σ-álgebra generada.
>
> Toca un subconjunto en el dibujo para meterlo o sacarlo de tu colección. En un conjunto finito, el axioma de uniones numerables se reduce a uniones de dos en dos.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-lab-3

En un conjunto finito, (S3) se reduce a uniones finitas, así que las álgebras y las σ-álgebras coinciden. La diferencia solo aparece en los espacios infinitos, y es la que permite pasar al límite.

**Proposición 2.4** (intersección de σ-álgebras). Si $(\mathcal F_i)_{i\in I}$ es una familia cualquiera de σ-álgebras sobre $\Omega$, entonces $\bigcap_{i\in I}\mathcal F_i$ (los conjuntos que están en todas) es una σ-álgebra.

**Demostración · [Proposición 2.4](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-interseccion).** $\Omega$ está en cada $\mathcal F_i$. Si $A$ está en todas, $A^c$ está en todas, porque cada una cumple (S2). Si cada $A_n$ está en todas, su unión está en todas, porque cada una cumple (S3). $\blacksquare$

∎

La unión de dos σ-álgebras, en cambio, no tiene por qué serlo: en $\Omega=\{1,2,3\}$, la unión de $\{\varnothing,\{1\},\{2,3\},\Omega\}$ y $\{\varnothing,\{2\},\{1,3\},\Omega\}$ contiene $\{1\}$ y $\{2\}$, pero no $\{1,2\}$.

## La σ-álgebra generada y los borelianos de la recta

Casi nunca se escribe una σ-álgebra elemento por elemento: se dice qué sucesos interesan y se toma la menor σ-álgebra que los contiene.

**Definición 2.5** (σ-álgebra generada). Sea $\mathcal C$ una familia de subconjuntos de $\Omega$. La **σ-álgebra generada** (*generated σ-algebra*) por $\mathcal C$ es

$$
\sigma(\mathcal C)=\bigcap\{\mathcal F:\ \mathcal F\text{ es σ-álgebra sobre }\Omega\text{ y }\mathcal C\subseteq\mathcal F\}.\tag{2.1}
$$

La intersección no es vacía, porque $2^\Omega$ es una de esas σ-álgebras, y por la [Proposición 2.4](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-interseccion) es una σ-álgebra. Contiene a $\mathcal C$ y está contenida en cualquier σ-álgebra que contenga a $\mathcal C$: es **la menor**. Esa propiedad es la que se usa en las demostraciones: para probar que $\sigma(\mathcal C)\subseteq\mathcal G$ basta ver que $\mathcal G$ es una σ-álgebra y que contiene a $\mathcal C$.

**Proposición 2.6** (la σ-álgebra de una partición). Si $\{B_1,B_2,\dots\}$ es una partición finita o numerable de $\Omega$, entonces $\sigma(\{B_1,B_2,\dots\})$ es la familia de las uniones $\bigcup_{j\in J}B_j$, con $J$ un conjunto cualquiera de índices. Si la partición tiene $k$ bloques, la σ-álgebra tiene $2^k$ sucesos.

**Demostración · [Proposición 2.6](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-particion).** Sea $\mathcal G$ la familia de esas uniones. Toda σ-álgebra que contenga a los bloques contiene sus uniones numerables, así que $\mathcal G\subseteq\sigma(\{B_j\})$. Al revés, basta ver que $\mathcal G$ es una σ-álgebra, porque contiene a cada bloque. $\Omega$ es la unión de todos los bloques. El complemento de $\bigcup_{j\in J}B_j$ es $\bigcup_{j\notin J}B_j$, porque los bloques son disjuntos y cubren $\Omega$. Una unión de uniones de bloques es la unión de los bloques de la unión de los conjuntos de índices. Distintos $J$ dan uniones distintas, porque los bloques no son vacíos y son disjuntos; con $k$ bloques hay $2^k$ conjuntos $J$. $\blacksquare$

∎

*Diagrama: **La σ-álgebra de una partición en tres bloques.** A la izquierda, $\Omega$ dividido en tres bloques $B_1$, $B_2$ y $B_3$. A la derecha, los $2^3=8$ sucesos de $\sigma(\{B_1,B_2,B_3\})$ como diagrama por niveles: abajo $\varnothing$; en el primer nivel los tres bloques; en el segundo las tres uniones de dos bloques, que son los complementos de los del primer nivel; arriba $\Omega$. Las líneas unen cada suceso con los que lo contienen, y una línea punteada une cada suceso con su complemento.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-3))

Con dos sucesos $A$ y $B$ que no forman una partición, se arma primero la partición en **átomos** (*atoms*): $A\cap B$, $A\cap B^c$, $A^c\cap B$ y $A^c\cap B^c$, descartando los vacíos. La σ-álgebra generada por $\{A,B\}$ es la de esa partición, con a lo sumo $2^4=16$ sucesos. En los espacios finitos toda σ-álgebra sale así, y por eso su número de sucesos es siempre una potencia de 2 ([Ejercicio 2.8](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-ejr-potencia)).

> **Laboratorio interactivo: Genera la σ-álgebra de una partición: elige los bloques y mira aparecer todos los sucesos que hay que agregar**
>
> Hay dos modos. En «Elige los bloques», toca cada cara de un dado para cambiarla de bloque. En «Desde dos sucesos», marca qué caras están en $A$ y cuáles en $B$, y la página arma los átomos. En los dos casos aparece la lista completa de los sucesos de la σ-álgebra generada, cada uno como unión de bloques, con los que diste marcados y los agregados en otro color. La lectura da el número de bloques $k$ y el de sucesos, $2^k$.
>
> Cada suceso de la σ-álgebra generada es una unión de bloques. Los recuadros azules son los conjuntos que diste; los anaranjados, los que la σ-álgebra obliga a agregar.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-lab-1

En la recta, los sucesos que interesan son los intervalos: «la espera dura menos de dos minutos», «el monto está entre 1000 y 2000 dólares».

**Definición 2.7** (borelianos). La σ-álgebra de **Borel** (*Borel σ-algebra*) de la recta es $\mathcal B(\mathbb R)=\sigma(\{\text{abiertos de }\mathbb R\})$. Sus elementos son los **borelianos** (*Borel sets*). En $\mathbb R^n$, $\mathcal B(\mathbb R^n)$ es la σ-álgebra generada por los abiertos de $\mathbb R^n$.

**Teorema 2.8** (generadores de los borelianos). $\mathcal B(\mathbb R)$ también es la σ-álgebra generada por cualquiera de estas familias: los intervalos $(a,b]$; los intervalos $(a,b)$; las semirrectas $(-\infty,x]$, con $a,b,x\in\mathbb R$. Se puede además pedir que $a$, $b$ y $x$ sean racionales.

La idea: cada familia se escribe con operaciones numerables a partir de cualquiera de las otras, y la minimalidad de la σ-álgebra generada hace el resto.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-generadores).** Sean $\mathcal A_{\mathbb Q}$, $\mathcal C_{\mathbb Q}$ y $\mathcal S_{\mathbb Q}$ las familias de los $(r,s)$, de los $(r,s]$ y de las $(-\infty,r]$ con extremos racionales. Se demuestra la cadena

$$
\mathcal B(\mathbb R)\subseteq\sigma(\mathcal A_{\mathbb Q})\subseteq\sigma(\mathcal C_{\mathbb Q})\subseteq\sigma(\mathcal S_{\mathbb Q})\subseteq\mathcal B(\mathbb R).
$$

En cada paso basta ver que los generadores de la izquierda están en la σ-álgebra de la derecha, porque la σ-álgebra generada es la menor que los contiene.

**Primer paso.** Todo abierto $U$ es la unión de los intervalos $(r,s)$ con $r,s$ racionales y $(r,s)\subseteq U$: si $x\in U$, hay $\varepsilon$ con $(x-\varepsilon,x+\varepsilon)\subseteq U$, y hay racionales $r\in(x-\varepsilon,x)$ y $s\in(x,x+\varepsilon)$. Esos intervalos son numerables, porque los pares de racionales lo son, así que $U\in\sigma(\mathcal A_{\mathbb Q})$.

**Segundo paso.** $(r,s)=\bigcup_n(r,\,s-1/n]$, y si $r,s$ son racionales, también lo son los $s-1/n$.

**Tercer paso.** $(r,s]=(-\infty,s]\setminus(-\infty,r]$.

**Cuarto paso.** $(-\infty,r]$ es cerrado, complemento del abierto $(r,\infty)$.

Así las cuatro σ-álgebras son iguales. Para las familias con extremos reales, cada una contiene a su versión racional y está formada por borelianos ($(a,b)$ es abierto, $(-\infty,x]$ es cerrado y $(a,b]=(a,\infty)\cap(-\infty,b]$), así que su σ-álgebra generada queda entre $\sigma$ de la versión racional, que es $\mathcal B(\mathbb R)$, y $\mathcal B(\mathbb R)$. $\blacksquare$

∎

Que las semirrectas $(-\infty,x]$ generen los borelianos tiene una consecuencia que el [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) aprovecha: para conocer la probabilidad de todo boreliano basta conocerla en las semirrectas, es decir, conocer la función de distribución $F(x)=P((-\infty,x])$. Que eso baste es un teorema de unicidad que se enuncia en la última sección.

*Diagrama: **Cuatro puertas a los mismos borelianos.** Cuatro cajas en círculo: abiertos, intervalos $(a,b)$, intervalos $(a,b]$ y semirrectas $(-\infty,x]$. Entre cada par vecino, flechas en los dos sentidos con la operación que convierte una familia en la otra: unión numerable de intervalos racionales; $\bigcup_n(a,b-1/n]$ y $\bigcap_n(a,b+1/n)$; diferencia de semirrectas y $\bigcup_n(x-n,x]$. En el centro, $\mathcal B(\mathbb R)$. Al costado, los borelianos que salen de ahí: un punto, los racionales, los cerrados, el conjunto de Cantor.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-4))

**Ejemplo 2.9** (algunos borelianos). (a) Un punto: $\{x\}=\bigcap_n(x-1/n,\,x]$.

(b) Todo conjunto numerable, como $\mathbb Q$ o $\mathbb Q\cap[0,1]$: es la unión numerable de sus puntos. Su complemento, los irracionales, también es boreliano.

(c) Todo cerrado, por ser complemento de un abierto. Y las uniones numerables de cerrados y las intersecciones numerables de abiertos, y así sin fin.

(d) El **conjunto de Cantor** (*Cantor set*): de $[0,1]$ se quita el tercio central abierto $(1/3,2/3)$, de cada uno de los dos tramos que quedan su tercio central, y así sucesivamente. En el paso $n$ quedan $2^n$ intervalos cerrados de longitud $3^{-n}$, con longitud total $(2/3)^n$. El conjunto de Cantor es lo que queda al final: $[0,1]$ menos una unión numerable de intervalos abiertos, un cerrado y por eso boreliano. Su longitud es 0 y, sin embargo, tiene tantos puntos como $[0,1]$.

> **Laboratorio interactivo: Borelianos desde intervalos: combina intervalos con uniones numerables y complementos y mira construirse un punto, los racionales de [0, 1] y el conjunto de Cantor**
>
> Elige qué construir. Para el punto, mueve $n$ y mira la intersección de los intervalos $(x-1/n,\,x]$ encogerse. Para los racionales, agrega racionales de $[0,1]$ ordenados por denominador, cada uno cubierto por un intervalo de longitud $\varepsilon/2^k$: la unión numerable de puntos es boreliana y la longitud total de la cubierta nunca pasa de $\varepsilon$. Para el conjunto de Cantor, avanza los pasos y mira quitarse los tercios centrales. La lectura dice qué operación se usó (intersección numerable, unión numerable o complemento) y cuánta longitud queda.
>
> Todos estos conjuntos se obtienen de intervalos con uniones numerables, intersecciones numerables y complementos: son borelianos.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-lab-4

¿Es boreliano todo subconjunto de la recta? No. Hay tantos borelianos como números reales, mientras que los subconjuntos de $\mathbb R$ son estrictamente más ([Lógica y conjuntos, cap. 9](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html)); la demostración de que $\mathcal B(\mathbb R)$ tiene la cardinalidad del continuo usa inducción transfinita y no se hace aquí. Lo que importa en la práctica es lo contrario: todo conjunto que aparece en un cálculo de probabilidades, descrito con desigualdades, uniones, intersecciones y límites, es boreliano.

## Función de probabilidad y espacio probabilizado: los tres axiomas

**Definición 2.10** (los axiomas de Kolmogorov). Sea $(\Omega,\mathcal F)$ un espacio probabilizable. Una **función de probabilidad** o **probabilidad** (*probability measure*) es una función $P:\mathcal F\to\mathbb R$ que cumple

(A1) $P(A)\ge0$ para todo $A\in\mathcal F$;

(A2) $P(\Omega)=1$;

(A3) si $A_1,A_2,\ldots\in\mathcal F$ son incompatibles dos a dos, $P\Bigl(\bigcup_{n=1}^\infty A_n\Bigr)=\sum_{n=1}^\infty P(A_n)$.

La terna $(\Omega,\mathcal F,P)$ es un **espacio probabilizado** o **espacio de probabilidad** (*probability space*). La propiedad (A3) se llama **aditividad numerable** o **σ-aditividad** (*countable additivity*).

(A1) y (A2) son las reglas (a) y (b) de la frecuencia en el [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html); (A3) es su regla (c), extendida a infinitos sucesos. La serie de (A3) es de términos no negativos, así que tiene sentido aunque diverja; el axioma dice que converge a la probabilidad de la unión. Y como no depende del orden de los $A_n$, tampoco su suma ([Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)).

**Ejemplo 2.11** (los espacios discretos). Sea $\Omega$ finito o numerable, $\mathcal F=2^\Omega$, y pesos $p_\omega\ge0$ con $\sum_{\omega\in\Omega}p_\omega=1$. Entonces $P(A)=\sum_{\omega\in A}p_\omega$ es una probabilidad. (A1) y (A2) son inmediatos. Para (A3), si los $A_n$ son disjuntos, cada punto de la unión está en exactamente un $A_n$, y una serie de términos no negativos se puede reagrupar por bloques sin cambiar su suma: $\sum_{\omega\in\bigcup A_n}p_\omega=\sum_n\sum_{\omega\in A_n}p_\omega$. Casos particulares: el **equiprobable** (*uniform*) en $\Omega$ finito, $p_\omega=1/|\Omega|$, que es la regla de Laplace; la **delta de Dirac** (*Dirac measure*) $\delta_{\omega_0}$, con todo el peso en un punto. Y al revés: toda probabilidad sobre un $\Omega$ numerable con $\mathcal F=2^\Omega$ es de esta forma, con $p_\omega=P(\{\omega\})$, por (A3).

**Observación 2.12** (La cartera). En el espacio $\Omega=\{0,1\}^{200}$ del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con $N(\omega)$ el número de pólizas con siniestro, el modelo del curso le da a cada lista el peso $p_\omega=p^{N(\omega)}(1-p)^{200-N(\omega)}$, con $p=0{,}02$. Los pesos suman 1 por el binomio de Newton: hay $\binom{200}{k}$ listas con $N=k$, y $\sum_k\binom{200}kp^k(1-p)^{200-k}=(p+1-p)^{200}=1$. Por el ejemplo anterior, eso define una probabilidad, y en ella $P(A_i)=p$ para cada póliza ([Ejercicio 2.4](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-ejr-cartera)). Que esos pesos expresen la independencia entre pólizas es tema del [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html).

¿Por qué aditividad numerable, y no finita, ni arbitraria? **Arbitraria**, para familias no numerables, no puede ser: en la probabilidad uniforme de $[0,1]$, cada punto tiene probabilidad 0, y $[0,1]$ es la unión de sus puntos; una suma no numerable de ceros daría $P([0,1])=0$. **Solo finita** es demasiado débil. Existen funciones finitamente aditivas sobre las partes de $\mathbb N$ que le dan 0 a cada número y 1 a $\mathbb N$, algo así como «elegir un entero al azar, todos con la misma probabilidad». De Finetti las aceptaba, pero con ellas no se puede pasar al límite, y la continuidad de la última sección se pierde. La aditividad numerable es el punto medio que permite límites sin caer en contradicciones.

### Práctica (en la terminal): Los tres axiomas en los 64 sucesos de un dado

Vas a definir funciones sobre los $2^6=64$ subconjuntos de las caras de un dado y a comprobar, uno por uno, si cumplen los axiomas. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `axiomas_dado.py` dentro de `probabilidad`.

```
"""Verifica los tres axiomas de Kolmogorov enumerando los 2^6 = 64 sucesos de un dado.

Uso: python axiomas_dado.py
"""
from itertools import combinations
from fractions import Fraction as Fr

caras = (1, 2, 3, 4, 5, 6)
# todos los subconjuntos de {1, ..., 6}: la σ-álgebra de partes, con 64 sucesos
sucesos = [frozenset(c) for k in range(7) for c in combinations(caras, k)]
omega = frozenset(caras)

def revisar(nombre, pesos=None, funcion=None):
    """P(A) = suma de los pesos de las caras de A (o funcion(A)); cuenta cuántas veces falla cada axioma."""
    if funcion is None:
        P = {A: sum((pesos[c] for c in A), Fr(0)) for A in sucesos}
    else:
        P = {A: funcion(A) for A in sucesos}
    a1 = [A for A in sucesos if P[A] < 0]                     # axioma 1: P(A) >= 0
    a2 = P[omega] == 1                                          # axioma 2: P(Ω) = 1
    pares = [(A, B) for A in sucesos for B in sucesos if not A & B]
    a3 = [(A, B) for A, B in pares if P[A | B] != P[A] + P[B]]  # axioma 3, finito: aditividad
    print(f"\n{nombre}" + (f": pesos {[str(pesos[c]) for c in caras]}" if pesos else ""))
    print(f"  axioma 1 (no negativa): {'cumple' if not a1 else f'falla en {len(a1)} de 64 sucesos, por ejemplo {sorted(min(a1, key=len))}'}")
    print(f"  axioma 2 (P(Ω) = 1):    {'cumple' if a2 else f'falla: P(Ω) = {P[omega]}'}")
    print(f"  axioma 3 (aditividad):  {'cumple' if not a3 else f'falla en {len(a3)} pares'} "
          f"(revisados {len(pares)} pares disjuntos)")
    return P

revisar("Dado equilibrado", {c: Fr(1, 6) for c in caras})
P = revisar("Dado cargado", dict(zip(caras, [Fr(1, 10)] * 5 + [Fr(1, 2)])))
revisar("Pesos que suman 7/6", {c: Fr(7, 36) for c in caras})
revisar("Un peso negativo", dict(zip(caras, [Fr(3, 10), Fr(3, 10), Fr(1, 5), Fr(1, 5), Fr(1, 10), Fr(-1, 10)])))

# una función que no sale de pesos: P(A) = (|A|/6)², no negativa y con P(Ω) = 1
revisar("P(A) = (|A|/6)²", funcion=lambda A: Fr(len(A), 6) ** 2)

# una consecuencia de los axiomas, comprobada en los 64 sucesos del dado cargado
ok = all(P[omega - A] == 1 - P[A] for A in sucesos)
print("\nDado cargado: P(Aᶜ) = 1 − P(A) en los 64 sucesos:", ok)
print("Dado cargado: P(par) =", P[frozenset({2, 4, 6})], " P(mayor que 4) =", P[frozenset({5, 6})],
      " P(par ∪ mayor que 4) =", P[frozenset({2, 4, 5, 6})])
```

2. Ejecútalo:

```
python axiomas_dado.py
```

**Qué observar:** el programa revisa 729 pares de sucesos disjuntos ($3^6$: cada cara va a $A$, a $B$ o a ninguno). El dado equilibrado y el cargado cumplen los tres axiomas. Con pesos que suman $7/6$ falla solo el axioma 2, y con un peso negativo falla solo el 1, en el suceso $\{6\}$: una función definida sumando pesos es siempre aditiva. La función $(|A|/6)^2$ es no negativa y vale 1 en $\Omega$, pero falla la aditividad en 602 de los 729 pares, todos los que tienen los dos sucesos no vacíos. Al final, en el dado cargado, $P(\text{par}\cup\text{mayor que 4})=4/5$, que es $7/10+3/5-1/2$: la fórmula de la unión de la sección siguiente.

## Las primeras consecuencias, demostradas: complemento, monotonía, unión de dos sucesos

De aquí en adelante, $(\Omega,\mathcal F,P)$ es un espacio probabilizado y todos los conjuntos son sucesos.

**Teorema 2.13** (consecuencias de los axiomas). Para sucesos $A$, $B$ y $A_1,\dots,A_n$:

(a) $P(\varnothing)=0$;

(b) si $A_1,\dots,A_n$ son incompatibles dos a dos, $P(A_1\cup\dots\cup A_n)=P(A_1)+\dots+P(A_n)$ (**aditividad finita**);

(c) $P(A^c)=1-P(A)$;

(d) si $A\subseteq B$, entonces $P(B\setminus A)=P(B)-P(A)$ y $P(A)\le P(B)$ (**monotonía**);

(e) $0\le P(A)\le1$;

(f) $P(A\cup B)=P(A)+P(B)-P(A\cap B)$.

La idea de todas: partir el suceso en pedazos incompatibles y sumar.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-consecuencias).** (a) La sucesión $\varnothing,\varnothing,\dots$ es de sucesos incompatibles con unión $\varnothing$. Por (A3), $P(\varnothing)=\sum_nP(\varnothing)$. Una serie de términos iguales a $c\ge0$ converge a un número finito solo si $c=0$; como $P(\varnothing)$ es un número real, $P(\varnothing)=0$.

(b) Completa con $A_{n+1}=A_{n+2}=\dots=\varnothing$. La sucesión es de incompatibles, su unión es $A_1\cup\dots\cup A_n$, y por (A3) y (a), $P(A_1\cup\dots\cup A_n)=\sum_{k\le n}P(A_k)+0$.

(c) $A$ y $A^c$ son incompatibles con unión $\Omega$: por (b) y (A2), $P(A)+P(A^c)=1$.

(d) Si $A\subseteq B$, entonces $B=A\cup(B\setminus A)$, unión de incompatibles. Por (b), $P(B)=P(A)+P(B\setminus A)$, y como $P(B\setminus A)\ge0$ por (A1), $P(A)\le P(B)$.

(e) Por (A1) y por (d) con $B=\Omega$, $0\le P(A)\le P(\Omega)=1$.

(f) $A\cup B=A\cup(B\setminus A)$, con $A$ y $B\setminus A$ incompatibles; y $B=(A\cap B)\cup(B\setminus A)$, también incompatibles. Por (b), $P(A\cup B)=P(A)+P(B\setminus A)$ y $P(B)=P(A\cap B)+P(B\setminus A)$. Resta: $P(A\cup B)-P(B)=P(A)-P(A\cap B)$. $\blacksquare$

∎

*Diagrama: **De tres axiomas a seis reglas.** Un esquema de demostración de arriba abajo. Arriba, (A1), (A2) y (A3). De (A3) sale $P(\varnothing)=0$; de (A3) y eso, la aditividad finita. De la aditividad finita y (A2), el complemento. De la aditividad finita y (A1), la monotonía; de la monotonía y (A2), $P\le1$. De la aditividad finita, aplicada dos veces a las piezas $A$, $B\setminus A$ y $A\cap B$, la fórmula de la unión. Cada flecha lleva la partición que usa la demostración.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-5))

**Ejemplo 2.14** (la unión de dos sucesos). En el dado cargado de la práctica, con peso $1/2$ en el 6 y $1/10$ en las otras caras, $P(\text{par})=7/10$, $P(\text{mayor que }4)=P(\{5,6\})=3/5$, y la intersección es $\{6\}$, con probabilidad $1/2$. Por (f), $P(\text{par}\cup\text{mayor que 4})=7/10+3/5-1/2=4/5$, que coincide con sumar los pesos de $\{2,4,5,6\}$. En la cartera, la probabilidad de que la póliza 1 o la 2 tenga siniestro en el mes es $0{,}02+0{,}02-P(A_1\cap A_2)$, y con los pesos del modelo $P(A_1\cap A_2)=0{,}02^2=0{,}0004$: el resultado es $0{,}0396$.

## Inclusión y exclusión para n sucesos y las desigualdades de Boole y Bonferroni

La regla (f) se generaliza a $n$ sucesos. Contar con inclusión y exclusión es tema de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/03-palomar-e-inclusion-exclusion.html); aquí se demuestra para una probabilidad cualquiera, junto con lo que pasa cuando la suma se corta antes. Para $A_1,\dots,A_n$, sea

$$
S_k=\sum_{1\le i_1<\dots<i_k\le n}P(A_{i_1}\cap\dots\cap A_{i_k}),\qquad k=1,\dots,n,\tag{2.2}
$$

la suma de las probabilidades de todas las intersecciones de $k$ de los sucesos, y $T_m=S_1-S_2+\dots+(-1)^{m+1}S_m$ la suma cortada en el término $m$.

**Teorema 2.15** (inclusión y exclusión, y Bonferroni). Para sucesos $A_1,\dots,A_n$ y $U=A_1\cup\dots\cup A_n$:

(a) $P(U)=T_n=\sum_{k=1}^n(-1)^{k+1}S_k$ (**inclusión y exclusión**, *inclusion–exclusion*);

(b) $T_m\ge P(U)$ si $m$ es impar y $T_m\le P(U)$ si $m$ es par (**desigualdades de Bonferroni**, *Bonferroni inequalities*). En particular, $P(U)\le S_1$ y $P(U)\ge S_1-S_2$.

La idea: se parte $\Omega$ en los átomos de los $n$ sucesos y se mira cuántas veces cuenta cada átomo la suma cortada. Un átomo que está en $r$ de los sucesos aparece $\binom rk$ veces en $S_k$, y todo se reduce a una identidad de números combinatorios.

**Lema 2.16** (sumas alternadas de binomiales). Para enteros $r\ge1$ y $m\ge0$, $\displaystyle\sum_{k=0}^m(-1)^k\binom rk=(-1)^m\binom{r-1}m$.

**Demostración · [Lema 2.16](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-lema-binom).** Por inducción en $m$. Para $m=0$ los dos lados valen 1. Si vale para $m$, la regla de Pascal $\binom r{m+1}=\binom{r-1}{m+1}+\binom{r-1}m$ da

$$
\sum_{k=0}^{m+1}(-1)^k\binom rk=(-1)^m\binom{r-1}m+(-1)^{m+1}\Bigl[\binom{r-1}{m+1}+\binom{r-1}m\Bigr]=(-1)^{m+1}\binom{r-1}{m+1}.\ \blacksquare
$$

∎

**Demostración · [Teorema 2.15](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-inclusion).** Para cada conjunto de índices $J\subseteq\{1,\dots,n\}$, sea el átomo $E_J=\bigcap_{i\in J}A_i\cap\bigcap_{i\notin J}A_i^c$: los resultados que están exactamente en los sucesos de $J$. Los $2^n$ átomos son sucesos (por la [Proposición 2.2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-cerrada)), incompatibles dos a dos y de unión $\Omega$. Una intersección $A_{i_1}\cap\dots\cap A_{i_k}$ es la unión de los átomos con $J\supseteq\{i_1,\dots,i_k\}$, y $U$ es la unión de los átomos con $J\ne\varnothing$. Por la aditividad finita,

$$
S_k=\sum_{J}\binom{|J|}{k}P(E_J),\qquad P(U)=\sum_{J\ne\varnothing}P(E_J),
$$

porque un átomo con $|J|=r$ está en exactamente $\binom rk$ de las intersecciones de $k$ sucesos (y en ninguna si $r=0$). Entonces

$$
T_m-P(U)=\sum_{J\ne\varnothing}P(E_J)\Bigl[\sum_{k=1}^m(-1)^{k+1}\binom{|J|}k-1\Bigr]=-\sum_{J\ne\varnothing}P(E_J)\sum_{k=0}^m(-1)^k\binom{|J|}k.
$$

Por el [Lema 2.16](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-lema-binom), la suma interior vale $(-1)^m\binom{|J|-1}m$, y queda

$$
T_m-P(U)=(-1)^{m+1}\sum_{J\ne\varnothing}\binom{|J|-1}{m}P(E_J).\tag{2.3}
$$

La suma es no negativa: si $m$ es impar, $T_m\ge P(U)$, y si es par, $T_m\le P(U)$. Para $m=n$, cada $\binom{|J|-1}n$ vale 0 porque $|J|-1<n$, y $T_n=P(U)$. $\blacksquare$

∎

*Diagrama: **Cuántas veces cuenta cada región.** Tres diagramas de Venn de $A$, $B$ y $C$, uno por paso de la inclusión y exclusión, con un número en cada una de las siete regiones. Tras $S_1$: 1 en las regiones de un solo suceso, 2 en las de dos, 3 en el centro. Tras $S_1-S_2$: 1, 1 y 0. Tras $S_1-S_2+S_3$: 1 en todas. Debajo, la fila de la cuenta para una región que está en $r$ sucesos: $\binom r1-\binom r2+\binom r3-\cdots$, que siempre termina en 1.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-6))

> **Laboratorio interactivo: Inclusión y exclusión: mueve las áreas de tres sucesos y mira cada término de la fórmula sumar y restar**
>
> Tres círculos $A$, $B$ y $C$ dentro de un cuadrado de área 1, donde la probabilidad de cada suceso es su área. Arrástralos o cambia sus radios con los deslizadores. Elige el paso: tras $S_1$, tras $S_1-S_2$ o tras $S_1-S_2+S_3$, y cada región se colorea según cuántas veces la contó la suma hasta ese paso. La lectura da $S_1$, $S_2$, $S_3$, cada suma parcial y el área de la unión.
>
> Arrastra los círculos. La probabilidad de cada suceso es el área de su parte dentro del cuadrado, que mide 1 × 1. Colores: verde, contada una vez; anaranjado, dos veces; rojo, tres veces; gris, cero veces aunque esté en la unión.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-lab-2

El caso $m=1$ de Bonferroni vale también para infinitos sucesos, y es la desigualdad más usada de la probabilidad.

**Teorema 2.17** (desigualdad de Boole). Para cualquier sucesión de sucesos $A_1,A_2,\dots$, $\displaystyle P\Bigl(\bigcup_{n=1}^\infty A_n\Bigr)\le\sum_{n=1}^\infty P(A_n)$.

La idea: se reemplaza cada $A_n$ por la parte que no estaba en los anteriores; los pedazos son incompatibles, tienen la misma unión y son más chicos.

**Demostración · [Teorema 2.17](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-boole).** Sea $B_1=A_1$ y $B_n=A_n\setminus(A_1\cup\dots\cup A_{n-1})$ para $n\ge2$. Cada $B_n$ es un suceso, $B_n\subseteq A_n$, y los $B_n$ son incompatibles dos a dos: si $m<n$, $B_m\subseteq A_m$ y $B_n$ no corta a $A_m$. Además $\bigcup_nB_n=\bigcup_nA_n$: si $\omega$ está en algún $A_n$, y $n$ es el primero, entonces $\omega\in B_n$. Por (A3) y la monotonía, $P\bigl(\bigcup_nA_n\bigr)=\sum_nP(B_n)\le\sum_nP(A_n)$. $\blacksquare$

∎

*Diagrama: **Hacer disjuntos los sucesos.** A la izquierda, tres sucesos $A_1$, $A_2$ y $A_3$ que se solapan. A la derecha, los mismos convertidos en $B_1=A_1$, $B_2=A_2\setminus A_1$ y $B_3=A_3\setminus(A_1\cup A_2)$, cada uno con su color y sin solaparse, con la misma unión. Debajo, las dos consecuencias: $P(\bigcup A_n)=\sum P(B_n)$ por el axioma 3 y $P(B_n)\le P(A_n)$ por monotonía. El mismo truco demuestra la continuidad.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-7))

**Ejemplo 2.18** (la cartera, con diez pólizas y con doscientas). En la cartera, sea $U$ el suceso «alguna de las pólizas $1,\dots,10$ tiene siniestro en el mes». Con los pesos del modelo, la intersección de $k$ sucesos $A_i$ tiene probabilidad $0{,}02^k$, así que $S_k=\binom{10}k0{,}02^k$, y la probabilidad exacta es $1-0{,}98^{10}=0{,}182927$. Las sumas cortadas son

$$
T_1=0{,}2,\qquad T_2=0{,}182,\qquad T_3=0{,}18296,\qquad T_4=0{,}182926,\qquad T_5=0{,}182927,
$$

alternando por encima y por debajo, con un error que se divide por más de diez en cada paso. Boole ya da una buena cota: $P(U)\le0{,}2$. Con las 200 pólizas la historia cambia: la probabilidad exacta de que alguna tenga siniestro es $1-0{,}98^{200}=0{,}9824$, pero $S_1=4$, $S_2=7{,}96$ y $S_3=10{,}51$, y las cotas $T_1=4$, $T_2=-3{,}96$ y $T_3=6{,}55$ son ciertas e inútiles. Bonferroni sirve cuando $S_1$ es chico.

*Diagrama: **Bonferroni en escalera, con diez pólizas.** Una gráfica con el número de términos $m=1,\dots,5$ en el eje horizontal y la suma cortada $T_m$ en el vertical, entre 0,180 y 0,202. Los puntos $T_1=0{,}2$, $T_2=0{,}182$, $T_3=0{,}18296$, $T_4=0{,}182926$ y $T_5=0{,}182927$ unidos por una línea en zigzag, con los impares marcados «cota superior» y los pares «cota inferior», y una recta horizontal en el valor exacto $1-0{,}98^{10}=0{,}182927$. Un recuadro aparte: con 200 pólizas, $T_1=4$, $T_2=-3{,}96$ y $T_3=6{,}55$, fuera de escala.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-8))

> **Laboratorio interactivo: Bonferroni en escalera: agrega términos de la inclusión y exclusión uno a uno y mira las cotas alternar por encima y por debajo de la probabilidad verdadera**
>
> Elige el escenario. En «Sucesos al azar», $n$ sucesos se sortean, con semilla, entre los 60 puntos equiprobables de una cuadrícula; en «La cartera», son las primeras $n$ pólizas con $p=0{,}02$. Mueve el número de términos $m$ y mira la escalera de las sumas cortadas $T_m$ alrededor de la probabilidad de la unión. La lectura da cada $S_k$, la suma cortada, si es cota superior o inferior y su error. «Otra semilla» sortea otros sucesos.
>
> Tₘ = S₁ − S₂ + … ± Sₘ. Con m impar es cota superior de la probabilidad de la unión; con m par, cota inferior. Los puntos claros son los términos que todavía no agregaste.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-lab-5

## Continuidad de la probabilidad en sucesiones monótonas de sucesos

**Definición 2.19** (sucesiones monótonas de sucesos). Una sucesión de sucesos es **creciente** si $A_1\subseteq A_2\subseteq\cdots$, y entonces se escribe $A_n\uparrow A$ con $A=\bigcup_nA_n$. Es **decreciente** si $A_1\supseteq A_2\supseteq\cdots$, y se escribe $A_n\downarrow A$ con $A=\bigcap_nA_n$.

**Teorema 2.20** (continuidad de la probabilidad). Si $A_n\uparrow A$, entonces $P(A_n)\uparrow P(A)$. Si $A_n\downarrow A$, entonces $P(A_n)\downarrow P(A)$.

La idea para la creciente: $A$ es la unión de los anillos $A_n\setminus A_{n-1}$, incompatibles, y $P(A_n)$ es la suma parcial de sus probabilidades. La decreciente sale de la creciente con complementos.

**Demostración · [Teorema 2.20](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-continuidad).** **Creciente.** Sea $A_0=\varnothing$ y $B_n=A_n\setminus A_{n-1}$. Los $B_n$ son incompatibles, $A_n=B_1\cup\dots\cup B_n$ y $A=\bigcup_nB_n$. Por la aditividad finita y por (A3),

$$
P(A_n)=\sum_{k=1}^nP(B_k)\ \longrightarrow\ \sum_{k=1}^\infty P(B_k)=P(A).
$$

La sucesión $P(A_n)$ crece por la monotonía.

**Decreciente.** Si $A_n\downarrow A$, entonces $A_n^c\uparrow A^c$, porque $\bigl(\bigcap_nA_n\bigr)^c=\bigcup_nA_n^c$ por De Morgan. Por la parte anterior, $1-P(A_n)=P(A_n^c)\to P(A^c)=1-P(A)$, y $P(A_n)\to P(A)$, decreciendo. $\blacksquare$

∎

La continuidad no es una propiedad extra: equivale a la aditividad numerable, si ya se tiene la finita.

**Proposición 2.21** (aditividad numerable y continuidad). Sea $P:\mathcal F\to[0,1]$ finitamente aditiva con $P(\Omega)=1$. Si $P(C_n)\to0$ para toda sucesión $C_n\downarrow\varnothing$, entonces $P$ cumple (A3).

**Demostración · [Proposición 2.21](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-equivalencia).** Sean $A_1,A_2,\dots$ incompatibles, $A=\bigcup_kA_k$ y $C_n=A\setminus(A_1\cup\dots\cup A_n)=\bigcup_{k>n}A_k$. Los $C_n$ decrecen, y su intersección es vacía, porque cada punto de $A$ está en algún $A_k$ y deja de estar en $C_n$ desde $n=k$. Por la aditividad finita, $P(A)=\sum_{k=1}^nP(A_k)+P(C_n)$, y como $P(C_n)\to0$, $P(A)=\sum_{k=1}^\infty P(A_k)$. $\blacksquare$

∎

**Ejemplo 2.22** (intervalos que se encogen y crecen). Con la probabilidad uniforme en $[0,1]$, que le da a cada intervalo su longitud:

(a) $(0,1/n]\downarrow\varnothing$, y $P((0,1/n])=1/n\to0=P(\varnothing)$.

(b) $[0,1-1/n]\uparrow[0,1)$, y $P([0,1-1/n])=1-1/n\to1=P([0,1))$. El límite no es $[0,1]$: el punto 1 no está en ningún $A_n$.

(c) $[0,1/n]\downarrow\{0\}$, y $P([0,1/n])\to0=P(\{0\})$: de aquí sale que cada punto tiene probabilidad 0.

(d) Cambia la probabilidad: mitad uniforme en $[0,1]$ y mitad concentrada en el 0, $P=\tfrac12\,\text{longitud}+\tfrac12\delta_0$. Ahora $P([0,1/n])=\tfrac1{2n}+\tfrac12\to\tfrac12=P(\{0\})$, mientras que $P((0,1/n])=\tfrac1{2n}\to0$. El límite de las probabilidades es la probabilidad del suceso límite, sea cual sea.

(e) Lanzar una moneda justa hasta la primera cara: el suceso $C_n$, «no salió cara en los primeros $n$ lanzamientos», tiene probabilidad $2^{-n}$ (lo cuenta el [cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html)), y $C_n\downarrow\{\text{nunca sale cara}\}$. Por la continuidad, ese suceso tiene probabilidad $\lim2^{-n}=0$, como anunció el cap. 1.

*Diagrama: **Sucesiones monótonas en el intervalo.** Dos columnas. A la izquierda, los intervalos $(0,1/n]$ para $n=1,2,3,4,8$, cada uno en su renglón y cada vez más cortos, con la flecha $\downarrow\varnothing$ y la columna de longitudes $1;\ 0{,}5;\ 0{,}33;\ 0{,}25;\ 0{,}125\to0$. A la derecha, los intervalos $[0,1-1/n]$ para $n=2,3,4,8$, cada vez más largos, con la flecha $\uparrow[0,1)$, el 1 marcado con un círculo vacío y las longitudes $0{,}5;\ 0{,}67;\ 0{,}75;\ 0{,}875\to1$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-9))

> **Laboratorio interactivo: Continuidad: encoge los intervalos (0, 1/n] y agranda los [0, 1 − 1/n] y mira la probabilidad de cada suceso tender a la del límite**
>
> Elige la sucesión ($(0,1/n]$, $[0,1/n]$ o $[0,1-1/n]$) y la probabilidad (la longitud en $[0,1]$, o la mitad de la longitud más un átomo de $1/2$ en el 0). Mueve $n$: arriba se dibuja el suceso $A_n$ sobre el intervalo y abajo la sucesión $P(A_1),\dots,P(A_n)$ con la recta de la probabilidad del límite. La lectura da $A_n$, $P(A_n)$, el suceso límite y su probabilidad.
>
> Círculo relleno: el extremo pertenece al intervalo; círculo vacío: no pertenece. El triángulo marca el átomo de probabilidad ½ en el 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-lab-6

La continuidad es la herramienta con la que se demuestran casi todos los resultados de límites del curso: que la función de distribución es continua por la derecha ([cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html)), el primer lema de Borel-Cantelli ([Ejercicio 2.7](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-ejr-borel-cantelli)) y las leyes de los grandes números.

## La construcción de la medida de Lebesgue y la integral general están en Teoría de la medida

Este capítulo usó dos veces una probabilidad que no construyó: la uniforme en $[0,1]$, que le da a cada intervalo su longitud. Que exista, definida sobre todos los borelianos y numerablemente aditiva, no es obvio: es la **medida de Lebesgue** (*Lebesgue measure*), y su construcción, con la medida exterior y el criterio de Carathéodory, ocupa capítulos enteros de [Teoría de la medida](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html). El curso la usa con dos teoremas que se enuncian sin demostración.

**Teorema 2.23** (extensión de Carathéodory). Si $P_0$ es numerablemente aditiva sobre un álgebra $\mathcal A$ de subconjuntos de $\Omega$, con $P_0(\Omega)=1$, existe una única probabilidad $P$ sobre $\sigma(\mathcal A)$ que coincide con $P_0$ en $\mathcal A$.

**Teorema 2.24** (unicidad por una clase cerrada bajo intersecciones). Si dos probabilidades sobre $\sigma(\mathcal C)$ coinciden en una familia $\mathcal C$ cerrada bajo intersecciones finitas, coinciden en todo $\sigma(\mathcal C)$.

El segundo es el teorema π-λ de Dynkin, demostrado en [Teoría de la medida](https://aaramirez.github.io/medida/03-medidas.html). Las semirrectas $(-\infty,x]$ son cerradas bajo intersecciones, $(-\infty,x]\cap(-\infty,y]=(-\infty,\min(x,y)]$, y generan $\mathcal B(\mathbb R)$ por el [Teorema 2.8](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-generadores): dos probabilidades sobre la recta con la misma función de distribución son la misma. Es la frase con que termina el [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html).

La segunda herramienta que el curso toma de allí es la integral de Lebesgue ([Teoría de la medida, cap. 6](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html)): la esperanza del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) es una integral respecto de $P$, y los teoremas de convergencia que permiten intercambiar límites y esperanzas son los de ese curso. La función característica a fondo, las convergencias y la ley fuerte, que usan toda esa maquinaria, están en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html).

*Diagrama: **Lo que demuestra este curso y lo que toma prestado.** Dos columnas. A la izquierda, lo que se demuestra aquí: las propiedades de las σ-álgebras, los generadores de los borelianos, las consecuencias de los axiomas, inclusión y exclusión, Boole, Bonferroni y la continuidad. A la derecha, lo que viene de Teoría de la medida, con su capítulo: la existencia de la medida de Lebesgue y el conjunto de Vitali (cap. 4), Carathéodory y el teorema π-λ (cap. 3), la integral de Lebesgue y los teoremas de convergencia (caps. 6 y 7). Entre las dos, flechas a lo que el curso usa de cada lado: la uniforme en $[0,1]$, la unicidad por la función de distribución y la esperanza como integral.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#02-diagrama-10))

> **En la práctica.** **Los axiomas en el software.** En SciPy, cada distribución de `scipy.stats` es una probabilidad sobre $\mathcal B(\mathbb R)$ descrita por su función de distribución, `cdf`, justamente porque las semirrectas generan los borelianos: `scipy.stats.norm.cdf(2) - scipy.stats.norm.cdf(-2)` es la probabilidad del intervalo $(-2,2]$. En SymPy, `sympy.stats` define espacios de probabilidad y calcula `P(X > 1)` con integrales exactas. Las desigualdades de Bonferroni dan la **corrección de Bonferroni** (*Bonferroni correction*) de la estadística: si se hacen $m$ pruebas a la vez, cada una con nivel $\alpha/m$, la probabilidad de algún falso positivo es a lo sumo $\alpha$ por la desigualdad de Boole; `statsmodels` la trae en `multipletests`. Y en Lean, mathlib construye todo desde `MeasurableSpace` (la σ-álgebra) y `MeasureTheory.Measure`, con la continuidad en sucesiones crecientes como el teorema `tendsto_measure_iUnion_atTop`.

## Ejercicios

**Ejercicio 2.1** ★☆☆. En $\Omega=\{1,\dots,6\}$, escribe todos los sucesos de $\sigma(\{\{1,2\}\})$ y de $\sigma(\{\{1,2\},\{3\},\{4,5,6\}\})$.

**Pista.** Para la primera, la partición es $\{1,2\}$ y su complemento.

**Solución.** $\sigma(\{\{1,2\}\})=\{\varnothing,\{1,2\},\{3,4,5,6\},\Omega\}$. La segunda es la σ-álgebra de una partición en tres bloques, con $2^3=8$ sucesos: $\varnothing$, $\{1,2\}$, $\{3\}$, $\{4,5,6\}$, $\{1,2,3\}$, $\{1,2,4,5,6\}$, $\{3,4,5,6\}$ y $\Omega$.

**Ejercicio 2.2** ★☆☆. Si $P(A)=0{,}5$, $P(B)=0{,}4$ y $P(A\cap B)=0{,}1$, calcula $P(A\cup B)$, $P(A^c\cap B^c)$, $P(A\setminus B)$ y la probabilidad de que ocurra exactamente uno de los dos.

**Pista.** Usa (f), De Morgan y $A=(A\setminus B)\cup(A\cap B)$.

**Solución.** $P(A\cup B)=0{,}5+0{,}4-0{,}1=0{,}8$; $P(A^c\cap B^c)=1-0{,}8=0{,}2$; $P(A\setminus B)=0{,}5-0{,}1=0{,}4$; exactamente uno: $P(A\cup B)-P(A\cap B)=0{,}7$.

**Ejercicio 2.3** ★★☆. Demuestra que en $\mathbb R$ la familia de los conjuntos numerables o de complemento numerable es una σ-álgebra, y que no contiene a $[0,1]$.

**Pista.** Una unión numerable de numerables es numerable. Si algún conjunto de la unión es conumerable, la unión también lo es.

**Solución.** $\mathbb R$ tiene complemento vacío. La familia es cerrada por complemento por su definición simétrica. Si todos los $A_n$ son numerables, su unión lo es; si algún $A_m$ es conumerable, $\bigl(\bigcup A_n\bigr)^c\subseteq A_m^c$ es numerable. $[0,1]$ no es numerable y su complemento tampoco, porque contiene a $(1,2)$.

**Ejercicio 2.4** ★★☆. En la cartera, con los pesos $p_\omega=p^{N(\omega)}(1-p)^{200-N(\omega)}$, demuestra que $P(A_i)=p$ y que $P(A_i\cap A_j)=p^2$ para $i\ne j$. Calcula con eso $P(A_1\cup A_2\cup A_3)$ para $p=0{,}02$.

**Pista.** Agrupa las listas de $A_i$ según las otras 199 coordenadas y usa el binomio de Newton con 199 términos.

**Solución.** Cada $\omega\in A_i$ tiene $\omega_i=1$, y su peso es $p$ por el peso de las otras 199 coordenadas, $p^{N'}(1-p)^{199-N'}$. Al sumar sobre las $2^{199}$ listas de las otras coordenadas sale $p\,(p+1-p)^{199}=p$. Igual con dos coordenadas fijas: $p^2(p+1-p)^{198}=p^2$, y con tres, $p^3$. Por inclusión y exclusión, $P(A_1\cup A_2\cup A_3)=3(0{,}02)-3(0{,}0004)+0{,}000008=0{,}058808=1-0{,}98^3$.

**Ejercicio 2.5** ★★☆. Demuestra que si $P(A_n)=1$ para todo $n$, entonces $P\bigl(\bigcap_nA_n\bigr)=1$, y que si $P(A_n)=0$ para todo $n$, entonces $P\bigl(\bigcup_nA_n\bigr)=0$.

**Pista.** Boole sobre los complementos.

**Solución.** La segunda: $P\bigl(\bigcup A_n\bigr)\le\sum P(A_n)=0$. La primera: por De Morgan, $P\bigl(\bigcap A_n\bigr)=1-P\bigl(\bigcup A_n^c\bigr)$, y cada $A_n^c$ tiene probabilidad 0, así que su unión también.

**Ejercicio 2.6** ★★☆. Demuestra que $P(A_1\cap\dots\cap A_n)\ge1-\sum_{i=1}^nP(A_i^c)$. ¿Qué cota da para la probabilidad de que ninguna de 10 pólizas tenga siniestro? ¿Y para las 200?

**Pista.** Aplica Boole a los complementos y De Morgan.

**Solución.** Por De Morgan y Boole, $P(\bigcap A_i)=1-P(\bigcup A_i^c)\ge1-\sum P(A_i^c)$. Aplicada a los sucesos $A_i^c$ («la póliza $i$ no tiene siniestro»), la cota dice $P(\bigcap A_i^c)\ge1-\sum P(A_i)$. Para 10 pólizas da $1-0{,}2=0{,}8$, frente al valor exacto $0{,}98^{10}=0{,}8171$. Para 200 da $1-4=-3$: verdadera e inútil, frente a $0{,}98^{200}=0{,}0176$.

**Ejercicio 2.7** ★★★. (Primer lema de Borel-Cantelli.) Sea $A=\bigcap_{n\ge1}\bigcup_{k\ge n}A_k$, el suceso «ocurren infinitos $A_k$». Demuestra que si $\sum_kP(A_k)<\infty$, entonces $P(A)=0$.

**Pista.** Los sucesos $C_n=\bigcup_{k\ge n}A_k$ decrecen a $A$. Acota $P(C_n)$ con Boole.

**Solución.** $C_n\downarrow A$, así que por la continuidad $P(A)=\lim_nP(C_n)$. Por Boole, $P(C_n)\le\sum_{k\ge n}P(A_k)$, que es la cola de una serie convergente y tiende a 0. Luego $P(A)=0$. Por ejemplo, si cada mes la probabilidad de un evento extremo es $1/n^2$ en el mes $n$, con probabilidad 1 solo ocurren finitos.

**Ejercicio 2.8** ★★★. Demuestra que toda σ-álgebra sobre un conjunto finito $\Omega$ tiene $2^k$ elementos, donde $k$ es el número de sus átomos: los sucesos no vacíos que no contienen a otro suceso no vacío.

**Pista.** Para cada $\omega$, la intersección de todos los sucesos que contienen a $\omega$ es un suceso (son finitos). Muestra que esas intersecciones forman una partición de $\Omega$ y usa la [Proposición 2.6](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-particion).

**Solución.** Sea $B(\omega)$ la intersección de los sucesos que contienen a $\omega$: es un suceso por ser intersección finita. Si $\omega'\in B(\omega)$, entonces $B(\omega')\subseteq B(\omega)$; y si $\omega\notin B(\omega')$, el suceso $B(\omega)\setminus B(\omega')$ contiene a $\omega$ y es más chico que $B(\omega)$, una contradicción. Así que dos de estos conjuntos son iguales o disjuntos: forman una partición, y son exactamente los átomos. Todo suceso $A$ es la unión de los $B(\omega)$ con $\omega\in A$. Por la [Proposición 2.6](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html#prob02-particion), $\mathcal F$ es la σ-álgebra de esa partición y tiene $2^k$ sucesos.

## Con la IA

### Prompt para la IA: ¿Es σ-álgebra?

```
Dame seis familias de subconjuntos de un conjunto (finito o infinito) sin decirme cuáles son σ-álgebras. Para cada una diré si lo es y, si no, qué axioma falla con un suceso concreto. Corrígeme cuando diga que falla (S3) con una unión finita que sí está, o cuando no note que una familia es un álgebra pero no una σ-álgebra.
```

### Prompt para la IA: Revisa mi demostración desde los axiomas

```
Te voy a pasar una demostración de una propiedad de la probabilidad (por ejemplo, la desigualdad de Boole o la continuidad). Revisa que cada paso use solo los tres axiomas o resultados ya demostrados a partir de ellos, que los sucesos que sumo sean de verdad incompatibles y que no use aditividad para familias no numerables. Señala el primer paso que no se justifica.
```

## La idea clave

Los sucesos forman una σ-álgebra: una familia cerrada bajo complementos y uniones numerables, y por eso bajo todas las operaciones del cap. 1 hechas una cantidad numerable de veces. La σ-álgebra generada es la menor que contiene a los sucesos que interesan; en la recta, los intervalos generan los borelianos. Una probabilidad es una función sobre la σ-álgebra, no negativa, con $P(\Omega)=1$ y numerablemente aditiva. De ahí salen el complemento, la monotonía, la unión de dos sucesos, la inclusión y exclusión, las cotas de Boole y Bonferroni y la continuidad en sucesiones monótonas. **Tres axiomas sobre una σ-álgebra bastan: toda regla de cálculo de probabilidades es un teorema.**

## Pruébate

### Pruébate

- **¿Qué tres condiciones definen una σ-álgebra?**
  Respuesta: Contiene a $\Omega$, es cerrada bajo complementos y es cerrada bajo uniones numerables.
- **¿Por qué los finitos o cofinitos de $\mathbb N$ no forman una σ-álgebra?**
  Respuesta: Porque los pares son unión numerable de conjuntos finitos y no son ni finitos ni cofinitos.
- **¿Cuántos sucesos tiene la σ-álgebra generada por una partición en $k$ bloques?**
  Respuesta: $2^k$: las uniones de bloques.
- **¿Por qué $\{x\}$ es boreliano?**
  Respuesta: Porque es la intersección numerable de los intervalos $(x-1/n,\,x]$.
- **¿Cómo se demuestra $P(\varnothing)=0$ desde los axiomas?**
  Respuesta: Con (A3) aplicado a la sucesión $\varnothing,\varnothing,\dots$: una serie de términos iguales converge solo si el término es 0.
- **¿Qué dice Bonferroni sobre $S_1-S_2$?**
  Respuesta: Que es una cota inferior de la probabilidad de la unión.
- **¿Cuánto vale $\lim P([0,1/n])$ si $P$ tiene un átomo de $1/2$ en el 0?**
  Respuesta: $1/2$, la probabilidad de $\{0\}$, que es el suceso límite.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se construye el conjunto de Vitali y qué axioma de la teoría de conjuntos necesita?
   Pista: busca «Vitali set construction axiom of choice».
2. ¿Qué es una medida finitamente aditiva sobre los enteros, como la densidad natural, y por qué no es numerablemente aditiva?
   Pista: busca «natural density finitely additive not countably additive».
3. ¿Qué dice el segundo lema de Borel-Cantelli y qué hipótesis agrega al primero?
   Pista: busca «second Borel–Cantelli lemma independence».
4. ¿Qué es la jerarquía de Borel y cuántos niveles tiene?
   Pista: busca «Borel hierarchy sigma pi classes countable ordinals».
5. ¿Qué método de comparaciones múltiples controla la tasa de falsos descubrimientos en lugar de la probabilidad de algún falso positivo?
   Pista: busca «Benjamini Hochberg false discovery rate vs Bonferroni».

## Para saber más

### Para saber más

- [Probability axioms](https://en.wikipedia.org/wiki/Probability_axioms) · los tres axiomas y sus primeras consecuencias, en inglés
- [Borel set](https://en.wikipedia.org/wiki/Borel_set) · los borelianos, sus generadores y la jerarquía de Borel, en inglés
- [Boole's inequality](https://en.wikipedia.org/wiki/Boole%27s_inequality) · la desigualdad de Boole y las de Bonferroni, con demostraciones, en inglés
- [Foundations of the Theory of Probability](https://archive.org/details/foundationsofthe00kolm) · la traducción al inglés del libro de Kolmogorov de 1933, en Internet Archive
- [MeasureTheory.Measure en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/MeasureTheory/Measure/MeasureSpace.html) · las medidas y sus propiedades formalizadas en Lean, en inglés
