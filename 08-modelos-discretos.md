---
titulo: "Modelos probabilísticos discretos"
curso: "Probabilidad"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelos probabilísticos discretos

*¿Cuántas de las 200 pólizas tendrán un siniestro este mes? ¿Cuántas siniestradas saldrán en una muestra de diez? ¿Cuántos meses pasarán hasta el primer reclamo de una póliza? Cada pregunta cuenta algo, y cada manera de contar tiene su modelo: ensayos independientes, extracciones sin reemplazo, esperas hasta un éxito, sucesos raros. Este capítulo presenta la uniforme, la Bernoulli, la binomial, la hipergeométrica, la geométrica, la binomial negativa y la Poisson, deduce cada una de su mecanismo, calcula su media, su varianza y su generatriz, demuestra que la geométrica es la única sin memoria y que la binomial con muchos ensayos raros se vuelve Poisson, y modela con las dos el número de siniestros de la cartera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) definió la masa de una variable discreta y el [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) le dio media, varianza y generatriz de probabilidades. Ahora llegan los modelos con nombre propio. Ninguno se elige por su fórmula: cada uno sale de un mecanismo (repetir un ensayo, sacar de una urna, esperar un éxito) y la fórmula se deduce del mecanismo. Reconocer el mecanismo es la mitad del trabajo de modelar.

*Diagrama: **Cómo elegir el modelo discreto.** Un diagrama de flujo que empieza con la pregunta «¿qué cuentas?». Un ensayo con dos salidas: Bernoulli. Resultados igual de probables: uniforme. Sucesos raros en un intervalo, sin un número de ensayos claro: Poisson. Éxitos en $n$ ensayos fijos: binomial si hay reemplazo o los ensayos son independientes, hipergeométrica si se extrae sin reemplazo de una población finita. Ensayos hasta un éxito: geométrica si es el primero, binomial negativa si es el $r$-ésimo.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-1))

## Uniforme discreta y Bernoulli

> **Imagínalo así.** El modelo más simple es el de un dado honesto: todos los resultados pesan lo mismo. El siguiente es el de una moneda cargada: dos resultados, uno con probabilidad $p$. Con esas dos piezas, repetidas y combinadas, se arman todos los modelos de este capítulo.

**Definición 8.1** (uniforme discreta y Bernoulli). $X$ tiene **distribución uniforme discreta** (*discrete uniform distribution*) en $\{1,\dots,n\}$ si $P(X=k)=1/n$ para cada $k$. $X$ tiene **distribución de Bernoulli** (*Bernoulli distribution*) con parámetro $p\in[0,1]$, $X\sim\text{Ber}(p)$, si $P(X=1)=p$ y $P(X=0)=1-p$. Un experimento con dos resultados, «éxito» y «fracaso», se llama **ensayo de Bernoulli** (*Bernoulli trial*).

**Proposición 8.2** (momentos de la uniforme y de la Bernoulli). Si $X$ es uniforme en $\{1,\dots,n\}$, $E(X)=\frac{n+1}2$ y $\operatorname{Var}(X)=\frac{n^2-1}{12}$. Si $X\sim\text{Ber}(p)$, $E(X)=p$, $\operatorname{Var}(X)=p(1-p)$ y $G_X(s)=1-p+ps$.

**Demostración · [Proposición 8.2](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-unif-mom).** Con $\sum_{k=1}^nk=\frac{n(n+1)}2$ y $\sum_{k=1}^nk^2=\frac{n(n+1)(2n+1)}6$, $E(X)=\frac{n+1}2$ y $E(X^2)=\frac{(n+1)(2n+1)}6$, así que $\operatorname{Var}(X)=\frac{(n+1)(2n+1)}6-\frac{(n+1)^2}4=\frac{(n+1)(n-1)}{12}$. Para la Bernoulli, $X^2=X$, así que $E(X^2)=E(X)=p$ y $\operatorname{Var}(X)=p-p^2$; $G_X(s)=(1-p)s^0+ps^1$. $\blacksquare$

∎

Toda indicadora $\mathbf 1_A$ es una Bernoulli con $p=P(A)$. Un dado da $E(X)=3{,}5$ y $\operatorname{Var}(X)=35/12$.

**Observación 8.3** (La cartera). El siniestro de la póliza $i$ en un mes es la indicadora $I_i=\mathbf 1_{A_i}\sim\text{Ber}(0{,}02)$ del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con media $0{,}02$ y varianza $0{,}0196$, y las 200 pólizas se suponen independientes. Este capítulo le da su ley al número de siniestros del mes, $N=I_1+\dots+I_{200}$.

## Binomial: n ensayos independientes

Repite $n$ veces, de manera independiente, un ensayo de Bernoulli con la misma probabilidad de éxito $p$, y cuenta los éxitos.

**Definición 8.4** (distribución binomial). $X$ tiene **distribución binomial** (*binomial distribution*) con parámetros $n\ge1$ y $p\in[0,1]$, $X\sim\text{Bin}(n,p)$, si

$$
P(X=k)=\binom nk p^k(1-p)^{n-k},\qquad k=0,1,\dots,n.\tag{8.1}
$$

**Proposición 8.5** (la binomial cuenta éxitos en ensayos independientes). Si $I_1,\dots,I_n$ son ensayos de Bernoulli independientes con probabilidad $p$, entonces $X=I_1+\dots+I_n\sim\text{Bin}(n,p)$. Además $G_X(s)=(1-p+ps)^n$, $E(X)=np$ y $\operatorname{Var}(X)=np(1-p)$.

**Demostración · [Proposición 8.5](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-bin-mec).** Cada sucesión de resultados con exactamente $k$ éxitos tiene, por la independencia ([cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html)), probabilidad $p^k(1-p)^{n-k}$, y hay $\binom nk$ sucesiones así: las maneras de elegir qué $k$ ensayos son éxitos ([Matemáticas discretas, cap. 2](https://aaramirez.github.io/matematicas-discretas/02-conteo.html)). Como son incompatibles, se suman y sale [(8.1)](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#eq:prob08-bin); por el teorema del binomio, las masas suman $(p+1-p)^n=1$. La generatriz sale de la propiedad (d) de la generatriz de probabilidades del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html): el producto de $n$ factores $1-p+ps$. Derivando, $G'(1)=np$ y $G''(1)=n(n-1)p^2$, así que $\operatorname{Var}(X)=n(n-1)p^2+np-n^2p^2=np(1-p)$. $\blacksquare$

∎

*Diagrama: **El árbol de tres ensayos.** Cada nivel es un ensayo, con rama verde de éxito (probabilidad $p$) y roja de fracaso ($q=1-p$). Las ocho hojas, de tres éxitos a tres fracasos, llevan su número de éxitos $k$ y su probabilidad $p^kq^{3-k}$. Las tres hojas con dos éxitos, en azul, suman $3p^2q$: el coeficiente $\binom32=3$ cuenta las ramas.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-3))

La binomial crece hasta su **moda** y después decrece. El cociente entre masas consecutivas,

$$
\frac{P(X=k)}{P(X=k-1)}=\frac{(n-k+1)\,p}{k\,(1-p)},
$$

es mayor que 1 exactamente cuando $k<(n+1)p$, así que la moda es $\lfloor(n+1)p\rfloor$ (y hay dos modas si $(n+1)p$ es entero). Con $p<1/2$ la masa se amontona a la izquierda y la cola va a la derecha; con $p=1/2$ es simétrica.

*Diagrama: **Tres binomiales con $n=10$.** Con $p=0{,}1$ la masa se amontona en 0 y 1, con la cola a la derecha; con $p=0{,}5$ es simétrica alrededor de 5; con $p=0{,}8$ se amontona en 8, con la cola a la izquierda. Un triángulo marca la media $np$, y debajo de cada panel van la media y la varianza $np(1-p)$, que es máxima en $p=1/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-4))

## Hipergeométrica: extraer sin reemplazo, y su límite binomial

El [cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html) contó las muestras de una urna sin reemplazo y construyó el espacio de probabilidad de la hipergeométrica. Aquí se la trata como variable.

**Definición 8.6** (distribución hipergeométrica). De una población de $N$ objetos, $K$ de ellos marcados, se extrae una muestra de $n$ sin reemplazo, con todas las muestras igual de probables. El número $X$ de marcados en la muestra tiene **distribución hipergeométrica** (*hypergeometric distribution*), $X\sim\text{Hiper}(N,K,n)$:

$$
P(X=k)=\frac{\binom Kk\binom{N-K}{n-k}}{\binom Nn},\qquad\max(0,n-N+K)\le k\le\min(n,K).\tag{8.2}
$$

**Proposición 8.7** (media y varianza de la hipergeométrica). Si $X\sim\text{Hiper}(N,K,n)$ y $q=K/N$, entonces $E(X)=nq$ y

$$
\operatorname{Var}(X)=nq(1-q)\,\frac{N-n}{N-1}.\tag{8.3}
$$

**Demostración · [Proposición 8.7](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-hiper-mom).** Con la identidad $k\binom Kk=K\binom{K-1}{k-1}$ y la de Vandermonde $\sum_j\binom aj\binom b{m-j}=\binom{a+b}m$,

$$
E(X)=\frac{K}{\binom Nn}\sum_k\binom{K-1}{k-1}\binom{N-K}{n-k}=\frac{K\binom{N-1}{n-1}}{\binom Nn}=\frac{nK}N.
$$

Del mismo modo, con $k(k-1)\binom Kk=K(K-1)\binom{K-2}{k-2}$, $E[X(X-1)]=\dfrac{K(K-1)\binom{N-2}{n-2}}{\binom Nn}=\dfrac{n(n-1)K(K-1)}{N(N-1)}$. Entonces $\operatorname{Var}(X)=E[X(X-1)]+E(X)-E(X)^2$, y al sacar factor común $nq$,

$$
\operatorname{Var}(X)=nq\Bigl[\frac{(n-1)(K-1)}{N-1}+1-nq\Bigr]=nq\,\frac{(n-1)(K-1)+(N-1)-nq(N-1)}{N-1}.
$$

El numerador es $nK-n-K+N-nqN+nq=N-n-K+nq=(N-n)(1-q)$, porque $K=qN$. $\blacksquare$

∎

La media es la de la binomial $\text{Bin}(n,q)$, y la varianza es la binomial multiplicada por el **factor de corrección por población finita** (*finite population correction*) $\frac{N-n}{N-1}<1$: sin reemplazo, cada extracción da información sobre las que siguen, y la cuenta varía menos. Si $N$ es grande frente a $n$, sacar sin reemplazo casi no se distingue de sacar con reemplazo.

**Teorema 8.8** (límite binomial de la hipergeométrica). Si $N\to\infty$ y $K=K_N$ con $K_N/N\to q\in(0,1)$, con $n$ fijo, entonces para cada $k$, $P(X_N=k)\to\binom nk q^k(1-q)^{n-k}$.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-hiper-bin).** Desarrollando los combinatorios de [(8.2)](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#eq:prob08-hiper),

$$
P(X_N=k)=\binom nk\,\frac{K(K-1)\cdots(K-k+1)\cdot(N-K)(N-K-1)\cdots(N-K-n+k+1)}{N(N-1)\cdots(N-n+1)}.
$$

Hay $n$ factores arriba y $n$ abajo. Divide cada uno por $N$: los $k$ primeros de arriba son $\frac{K-j}N\to q$, los $n-k$ siguientes son $\frac{N-K-j}N\to1-q$, y los de abajo, $\frac{N-j}N\to1$. Como $n$ está fijo, el límite de un producto de $n$ factores es el producto de los límites. $\blacksquare$

∎

**Ejemplo 8.9** (la muestra del auditor). El año pasado, 30 de las 200 pólizas tuvieron siniestro. Un auditor revisa 10 pólizas al azar sin reemplazo: el número de siniestradas es $X\sim\text{Hiper}(200,30,10)$, con $E(X)=1{,}5$ y $\operatorname{Var}(X)=10\cdot0{,}15\cdot0{,}85\cdot\frac{190}{199}=1{,}2173$. La probabilidad de que vea al menos dos es $P(X\ge2)=0{,}4590$ ([cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html)). Con reemplazo sería $\text{Bin}(10;0{,}15)$, con varianza $1{,}275$ y $P(X\ge2)=0{,}4557$: con una muestra del 5 % de la población, la diferencia es de tres milésimas.

*Diagrama: **Sin reemplazo y con reemplazo, casi iguales.** Barras pareadas de $\text{Hiper}(200,30,10)$, en azul, y de $\text{Bin}(10;0{,}15)$, en naranja, para $k=0,\dots,6$. En $k=1$, $0{,}352$ y $0{,}347$. Las dos dan $P(X\ge2)$ cerca de $0{,}46$; la hipergeométrica concentra un poco más la masa cerca de la media.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-5))

> **Laboratorio interactivo: Sin reemplazo y con reemplazo: sube el tamaño de la urna con la proporción fija y mira la hipergeométrica pegarse a la binomial**
>
> La urna tiene $N$ pólizas, con una proporción fija de 15 % siniestradas, y se sacan $n$. Mueve $N$ desde 20 hasta 5000 y el tamaño de la muestra. Las barras de la hipergeométrica y de la binomial se superponen cada vez más, y la lectura da $P(X\ge2)$ con cada modelo, las dos varianzas con el factor $\frac{N-n}{N-1}$ y la distancia en variación total. «Simular» saca 1000 muestras sin reemplazo con semilla 2026 y compara la frecuencia de $X\ge2$.
>
> La proporción de siniestradas es siempre 15 %: K = 0,15·N redondeado. Con N = 200, K = 30 y n = 10 es la muestra del auditor.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-lab-3

## Geométrica desde cero y desde uno, y la falta de memoria

Repite ensayos de Bernoulli independientes hasta el primer éxito.

**Definición 8.10** (distribución geométrica). El número $X$ de **ensayos** hasta el primer éxito, contando el del éxito, tiene **distribución geométrica** (*geometric distribution*) desde uno, $X\sim\text{Geo}(p)$:

$$
P(X=k)=(1-p)^{k-1}p,\qquad k=1,2,\dots,\qquad\text{y}\qquad P(X>k)=(1-p)^k.\tag{8.4}
$$

El número de **fracasos** antes del primer éxito, $Y=X-1$, es la geométrica desde cero: $P(Y=k)=(1-p)^kp$ para $k=0,1,\dots$

$P(X>k)$ es la probabilidad de que los primeros $k$ ensayos sean fracasos. La [Proposición 7.6](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-colas) del cap. 7 da $E(X)=\sum_{k\ge1}P(X\ge k)=\sum_{k\ge0}(1-p)^k=1/p$, y la generatriz es $G_X(s)=\sum_kp(1-p)^{k-1}s^k=\frac{ps}{1-(1-p)s}$ para $|s|<\frac1{1-p}$. Derivando, $\operatorname{Var}(X)=\frac{1-p}{p^2}$. La versión desde cero tiene media $\frac{1-p}p$, la misma varianza y $G_Y(s)=\frac{p}{1-(1-p)s}$.

**Teorema 8.11** (la geométrica es la única sin memoria). Sea $X$ una variable con valores en $\{1,2,\dots\}$. Son equivalentes:

(a) $P(X>m+n)=P(X>m)\,P(X>n)$ para todos $m,n\ge0$; si $P(X>m)>0$, es decir, $P(X>m+n\mid X>m)=P(X>n)$;

(b) $X\sim\text{Geo}(p)$ para algún $p\in(0,1]$.

La idea: (a) dice que la función $g(n)=P(X>n)$ convierte sumas en productos, y las únicas funciones así en los enteros son las potencias.

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-memoria).** (b) ⇒ (a): por [(8.4)](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#eq:prob08-geo), $(1-p)^{m+n}=(1-p)^m(1-p)^n$.

(a) ⇒ (b): sea $g(n)=P(X>n)$, con $g(0)=1$ porque $X\ge1$. Sea $q=g(1)$. Por (a) con $m=1$ e inducción, $g(n+1)=g(n)\,q$, así que $g(n)=q^n$ para todo $n$. Como $\{X>n\}$ decrece hacia el vacío, la continuidad de la probabilidad del [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html) da $g(n)\to0$, de modo que $q<1$. Con $p=1-q\in(0,1]$, $P(X=k)=g(k-1)-g(k)=q^{k-1}(1-q)=(1-p)^{k-1}p$. $\blacksquare$

∎

Haber esperado $m$ ensayos sin éxito no acerca el éxito: lo que falta tiene la misma ley que al principio. El [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) demuestra lo mismo para la exponencial en tiempo continuo.

**Ejemplo 8.12** (el primer siniestro de una póliza). Los meses hasta el primer siniestro de una póliza son $X\sim\text{Geo}(0{,}02)$: media $1/0{,}02=50$ meses y varianza $0{,}98/0{,}02^2=2450$. La probabilidad de pasar un año sin siniestros es $P(X>12)=0{,}98^{12}=0{,}7847$. Y una póliza que ya pasó un año limpio tiene, para el año siguiente, la misma probabilidad $0{,}7847$: en este modelo, la antigüedad sin siniestros no premia ni castiga. Las bonificaciones por buen historial de los seguros reales suponen lo contrario: que el riesgo cambia de una póliza a otra.

*Diagrama: **La falta de memoria, en barras.** Arriba, las masas de $\text{Geo}(0{,}2)$ de 1 a 15, en gris las de $k\le4$ y en azul las de $k>4$. Abajo, las barras azules corridas 4 lugares y divididas por $P(X>4)=0{,}8^4=0{,}4096$, con las de la geométrica original encima, en naranja: coinciden.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-6))

> **Laboratorio interactivo: La falta de memoria: ya llevas k fracasos; mueve k y mira que la distribución de los que faltan es la misma geométrica**
>
> Elige el modelo de espera (geométrica, uniforme en $\{1,\dots,20\}$ o binomial más uno) y mueve $p$ y $k$. La página simula 100 000 esperas con semilla 2026, se queda con las que superan $k$ y grafica cuántos ensayos más hicieron falta, junto con la ley original. Con la geométrica, las dos coinciden para todo $k$; con los otros modelos, la ley de lo que falta cambia con $k$. La lectura da la distancia en variación total entre las dos.
>
> Se simulan 100 000 esperas con semilla. Abajo solo cuentan las que superaron k: para ellas, X − k es lo que todavía falta.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-lab-4

## Binomial negativa desde cero y desde r

Repite ensayos hasta el $r$-ésimo éxito.

**Definición 8.13** (distribución binomial negativa). El número $Y$ de fracasos antes del $r$-ésimo éxito, en ensayos de Bernoulli independientes con probabilidad $p$, tiene **distribución binomial negativa** (*negative binomial distribution*), $Y\sim\text{BinNeg}(r,p)$:

$$
P(Y=k)=\binom{k+r-1}{k}p^r(1-p)^k,\qquad k=0,1,2,\dots\tag{8.5}
$$

El número total de ensayos, $T=Y+r$, es la versión desde $r$: $P(T=n)=\binom{n-1}{r-1}p^r(1-p)^{n-r}$ para $n\ge r$.

La fórmula sale del mecanismo: $Y=k$ quiere decir que el ensayo $k+r$ es un éxito y que en los $k+r-1$ anteriores hay $r-1$ éxitos y $k$ fracasos, en cualquier orden. El nombre viene de que $\binom{k+r-1}k=(-1)^k\binom{-r}k$, así que las masas son los términos del desarrollo binomial de $p^r\bigl(1-(1-p)\bigr)^{-r}=1$.

*Diagrama: **Contar desde cero o desde $r$.** Una fila de nueve ensayos, F F É F F F É F É, con el tercer éxito en el ensayo 9. Desde cero, $Y=6$ fracasos; desde $r$, $T=9$ ensayos. El último ensayo es siempre un éxito, y los otros dos éxitos se reparten entre los 8 anteriores de $\binom82$ maneras.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-7))

**Proposición 8.14** (la binomial negativa como suma de geométricas). $Y\sim\text{BinNeg}(r,p)$ tiene la ley de la suma de $r$ geométricas desde cero independientes. Por lo tanto $G_Y(s)=\Bigl(\dfrac{p}{1-(1-p)s}\Bigr)^r$, $E(Y)=\dfrac{r(1-p)}p$ y $\operatorname{Var}(Y)=\dfrac{r(1-p)}{p^2}$.

**Demostración · [Proposición 8.14](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-binneg-mom).** Los fracasos antes del primer éxito, los que hay entre el primero y el segundo, y así hasta el $r$-ésimo, son $r$ bloques de ensayos disjuntos; por la independencia de los ensayos, son geométricas desde cero independientes, y su suma es $Y$. La generatriz es el producto de las $r$ generatrices $G(s)=\frac p{1-(1-p)s}$ ([cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)). Con $G_Y=G^r$ y $G(1)=1$, $G_Y'(1)=rG'(1)$ y $G_Y''(1)=r(r-1)G'(1)^2+rG''(1)$, así que $G_Y''(1)+G_Y'(1)-G_Y'(1)^2=r\bigl[G''(1)+G'(1)-G'(1)^2\bigr]$: la media y la varianza son $r$ veces las de la geométrica desde cero, $\frac{1-p}p$ y $\frac{1-p}{p^2}$. $\blacksquare$

∎

**Ejemplo 8.15** (buscar tres fraudes). El 5 % de los reclamos es fraudulento ([cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html)). Una auditora revisa reclamos al azar hasta encontrar 3 fraudes. Los reclamos honestos que revisa en el camino son $Y\sim\text{BinNeg}(3;0{,}05)$, con media $3\cdot0{,}95/0{,}05=57$ y varianza $3\cdot0{,}95/0{,}05^2=1140$ (desviación típica $33{,}8$); en total revisa en promedio $T=60$ reclamos.

La binomial negativa tiene varianza mayor que su media: $\operatorname{Var}(Y)=E(Y)+E(Y)^2/r$. Por eso, con $r$ real positivo (con $\Gamma$ en lugar del combinatorio), es el modelo habitual de conteos más dispersos que la Poisson, como los reclamos de una cartera heterogénea.

## Poisson y el teorema de aproximación de la binomial, demostrado

**Definición 8.16** (distribución de Poisson). $X$ tiene **distribución de Poisson** (*Poisson distribution*) con parámetro $\lambda>0$, $X\sim\text{Poi}(\lambda)$, si

$$
P(X=k)=e^{-\lambda}\frac{\lambda^k}{k!},\qquad k=0,1,2,\dots\tag{8.6}
$$

Las masas suman 1 por la serie de $e^\lambda$ ([Sucesiones y series, cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html)). La generatriz es $G_X(s)=e^{-\lambda}\sum_k(\lambda s)^k/k!=e^{\lambda(s-1)}$, y derivando, $E(X)=\lambda$ y $E[X(X-1)]=\lambda^2$, así que $\operatorname{Var}(X)=\lambda$: la media y la varianza coinciden.

¿De dónde sale este modelo? De muchos ensayos, cada uno con probabilidad chica de éxito. Siméon-Denis Poisson lo dedujo así en 1837, y Ladislaus Bortkiewicz lo popularizó en 1898 como la «ley de los números pequeños», con las muertes por coces de caballo en el ejército prusiano.

**Teorema 8.17** (aproximación de Poisson a la binomial). Si $n\to\infty$ y $p_n\in(0,1)$ cumple $np_n\to\lambda>0$, entonces para cada $k\ge0$

$$
\binom nk p_n^k(1-p_n)^{n-k}\longrightarrow e^{-\lambda}\frac{\lambda^k}{k!}.\tag{8.7}
$$

La idea: con $k$ fijo, los $k$ éxitos se pueden elegir de unas $n^k/k!$ maneras, cada una con probabilidad $p_n^k\approx(\lambda/n)^k$, y la probabilidad de que los demás ensayos fallen, $(1-\lambda/n)^n$, tiende a $e^{-\lambda}$.

**Demostración · [Teorema 8.17](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-aprox-poisson).** Escribe la masa binomial como un producto de cuatro factores:

$$
\binom nk p_n^k(1-p_n)^{n-k}=\frac{n(n-1)\cdots(n-k+1)}{n^k}\cdot\frac{(np_n)^k}{k!}\cdot(1-p_n)^n\cdot(1-p_n)^{-k}.
$$

El primer factor es el producto de los $k$ números $1-j/n$, con $j<k$; como $k$ está fijo, tiende a 1. El segundo tiende a $\lambda^k/k!$ por hipótesis. El cuarto tiende a 1 porque $p_n\to0$ (ya que $p_n=np_n/n$ y $np_n$ está acotada). Para el tercero, $(1-p_n)^n=\exp\bigl(n\log(1-p_n)\bigr)$. Para $0<x\le1/2$, la serie de Taylor de $\log(1-x)$ da $-x-x^2\le\log(1-x)\le-x$, así que, cuando $p_n\le1/2$,

$$
-np_n-np_n^2\le n\log(1-p_n)\le-np_n.
$$

Como $np_n\to\lambda$ y $np_n^2=(np_n)^2/n\to0$, los dos extremos tienden a $-\lambda$, y por la continuidad de la exponencial el tercer factor tiende a $e^{-\lambda}$. El límite del producto es el producto de los límites. $\blacksquare$

∎

*Diagrama: **El esquema de la demostración.** La masa binomial arriba; debajo, sus cuatro factores con sus límites: $\frac{n(n-1)\cdots(n-k+1)}{n^k}\to1$, $\frac{(np_n)^k}{k!}\to\frac{\lambda^k}{k!}$, $(1-p_n)^n\to e^{-\lambda}$ porque $n\log(1-p_n)\to-\lambda$, y $(1-p_n)^{-k}\to1$. Abajo, su producto: la masa de Poisson.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-10))

El teorema dice que cada masa converge. Para medir qué tan buena es la aproximación entera se usa una distancia entre distribuciones.

**Definición 8.18** (distancia en variación total). La **distancia en variación total** (*total variation distance*) entre dos distribuciones $P$ y $Q$ sobre $\{0,1,2,\dots\}$ es $d_{TV}(P,Q)=\sup_A|P(A)-Q(A)|=\frac12\sum_k|P(\{k\})-Q(\{k\})|$.

La igualdad de las dos expresiones se demuestra tomando $A=\{k:P(\{k\})>Q(\{k\})\}$. El **teorema de Le Cam** (1960) da una cota explícita: si $X$ es la suma de ensayos de Bernoulli independientes con probabilidades $p_1,\dots,p_n$ y $\lambda=\sum p_i$, entonces $d_{TV}\bigl(X,\text{Poi}(\lambda)\bigr)\le\sum p_i^2$. Para $\text{Bin}(n,\lambda/n)$ la cota es $\lambda^2/n$: la aproximación mejora como $1/n$. Le Cam permite además que cada ensayo tenga su propia probabilidad, lo que la binomial no admite.

*Diagrama: **El número de siniestros, binomial y Poisson.** Barras pareadas de $\text{Bin}(200;0{,}02)$, en azul, y de $\text{Poi}(4)$, en verde, para $k=0,\dots,11$. Casi coinciden: en $k=0$, $0{,}0176$ y $0{,}0183$; en $k=4$, $0{,}1973$ y $0{,}1954$; en $k=8$, $0{,}0292$ y $0{,}0298$. La distancia en variación total es $0{,}00507$, muy por debajo de la cota de Le Cam, $200\cdot0{,}02^2=0{,}08$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-8))

> **Laboratorio interactivo: La binomial que se vuelve Poisson: sube n y baja p con np fijo y mira cómo se superponen las dos funciones de masa**
>
> Fija $\lambda$ y mueve $n$, de 5 a 5000; la página usa $p=\lambda/n$. Las barras de $\text{Bin}(n,\lambda/n)$ y de $\text{Poi}(\lambda)$ se superponen cada vez más. La lectura da la distancia en variación total, la mayor diferencia entre masas, la cota de Le Cam $\lambda^2/n$ y el producto $n\cdot d_{TV}$, que se estabiliza. «La cartera» pone $n=200$ y $\lambda=4$.
>
> p = λ/n se ajusta solo al mover n, para que la media de la binomial sea siempre λ.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-lab-1

### Práctica (en la terminal): Binomial frente a Poisson en R

Vas a medir en R la distancia en variación total entre $\text{Bin}(n,\lambda/n)$ y $\text{Poi}(\lambda)$ con $\lambda=4$, para $n=10$, 100 y 1000, y a comparar las masas de la cartera. Corre en R instalado o, sin instalar nada, en webR (https://webr.r-wasm.org/latest/), R en el navegador.

1. Guarda este guion como `poisson_binomial.R` en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html) (o pégalo en la consola de webR).

```
# Binomial(n, lambda/n) frente a Poisson(lambda): distancia en variación total
# Uso: Rscript poisson_binomial.R   (o pegarlo en https://webr.r-wasm.org/latest/)
lambda <- 4

dtv <- function(n, p, lambda) {
  k <- 0:n
  # la Poisson también pone masa en k > n, donde la binomial vale 0
  0.5 * (sum(abs(dbinom(k, n, p) - dpois(k, lambda))) +
         ppois(n, lambda, lower.tail = FALSE))
}

cat("    n    distancia TV   n x distancia\n")
for (n in c(10, 100, 1000)) {
  d <- dtv(n, lambda / n, lambda)
  cat(sprintf("%5d    %.4f         %.3f\n", n, d, n * d))
}

# la cartera: 200 pólizas con p = 0.02
k <- 0:8
tabla <- data.frame(k = k,
                    binomial = round(dbinom(k, 200, 0.02), 4),
                    poisson  = round(dpois(k, 4), 4))
print(tabla, row.names = FALSE)
cat(sprintf("P(N >= 8): binomial %.4f   Poisson %.4f\n",
            pbinom(7, 200, 0.02, lower.tail = FALSE),
            ppois(7, 4, lower.tail = FALSE)))
cat(sprintf("Distancia TV Bin(200; 0,02) vs Poi(4): %.5f\n", dtv(200, 0.02, 4)))
```

2. Ejecútalo desde la carpeta (en webR basta pegarlo y pulsar Enter):

```
Rscript poisson_binomial.R
```

**Qué observar:** la distancia vale $0{,}1267$ con $n=10$, $0{,}0102$ con $n=100$ y $0{,}0010$ con $n=1000$, y el producto $n\cdot d_{TV}$ se queda cerca de 1 ($1{,}267$; $1{,}024$; $1{,}005$): la distancia baja como $1/n$, como dice la cota de Le Cam. La tabla de la cartera repite las barras de la figura del número de siniestros, y la distancia para $\text{Bin}(200;0{,}02)$ es $0{,}00507$. En R, `dbinom` y `dpois` son las masas, `pbinom` y `ppois` las funciones de distribución, y `lower.tail = FALSE` da la cola $P(X>x)$.

## Media, varianza y función generatriz de cada modelo

La tabla reúne los resultados del capítulo; cada generatriz se obtuvo con la propiedad del producto del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), y la media y la varianza, derivándola en $s=1$.

| Modelo | Valores | P(X = k) | E(X) | Var(X) | G(s) |
|---|---|---|---|---|---|
| Uniforme en {1, …, n} | 1, …, n | 1/n | (n + 1)/2 | (n² − 1)/12 | s(1 − sⁿ)/(n(1 − s)) |
| Ber(p) | 0, 1 | pᵏ(1 − p)¹⁻ᵏ | p | p(1 − p) | 1 − p + ps |
| Bin(n, p) | 0, …, n | C(n, k) pᵏ(1 − p)ⁿ⁻ᵏ | np | np(1 − p) | (1 − p + ps)ⁿ |
| Hiper(N, K, n) | 0, …, mín(n, K) | [(8.2)](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#eq:prob08-hiper) | nK/N | [(8.3)](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#eq:prob08-hiper-var) | sin forma simple |
| Geo(p), desde uno | 1, 2, … | (1 − p)ᵏ⁻¹ p | 1/p | (1 − p)/p² | ps/(1 − (1 − p)s) |
| BinNeg(r, p), desde cero | 0, 1, … | C(k + r − 1, k) pʳ(1 − p)ᵏ | r(1 − p)/p | r(1 − p)/p² | (p/(1 − (1 − p)s))ʳ |
| Poi(λ) | 0, 1, … | e^(−λ) λᵏ/k! | λ | λ | e^(λ(s − 1)) |

Con la propiedad del producto también se reconocen sumas de independientes, porque la generatriz determina la distribución.

**Proposición 8.19** (sumas de independientes). Si los sumandos son independientes: $\text{Bin}(n,p)+\text{Bin}(m,p)=\text{Bin}(n+m,p)$; $\text{Poi}(\lambda)+\text{Poi}(\mu)=\text{Poi}(\lambda+\mu)$; $\text{BinNeg}(r,p)+\text{BinNeg}(t,p)=\text{BinNeg}(r+t,p)$.

**Demostración · [Proposición 8.19](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-sumas).** Multiplica las generatrices: $(1-p+ps)^n(1-p+ps)^m=(1-p+ps)^{n+m}$; $e^{\lambda(s-1)}e^{\mu(s-1)}=e^{(\lambda+\mu)(s-1)}$; $\bigl(\frac p{1-(1-p)s}\bigr)^r\bigl(\frac p{1-(1-p)s}\bigr)^t=\bigl(\frac p{1-(1-p)s}\bigr)^{r+t}$. En cada caso, el producto es la generatriz del modelo de la derecha, y la generatriz determina la distribución. $\blacksquare$

∎

*Diagrama: **El mapa de los modelos discretos.** Bernoulli, sumada $n$ veces, da la binomial; la hipergeométrica tiende a la binomial cuando la población crece; la binomial tiende a la Poisson con $np\to\lambda$. Bernoulli, repetida hasta el primer éxito, da la geométrica; $r$ geométricas desde cero suman una binomial negativa, que tiende a la Poisson cuando $r\to\infty$ con media fija. Las Poisson independientes se suman en otra Poisson.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-2))

*Diagrama: **Varianza frente a media.** Tres curvas: la binomial con $n=10$, $\operatorname{Var}=m(1-m/10)$, debajo de la diagonal (subdispersión); la Poisson, sobre la diagonal $\operatorname{Var}=m$; la binomial negativa con $r=2$, $\operatorname{Var}=m+m^2/2$, encima (sobredispersión). El número de siniestros, con media 4 y varianza $3{,}92$, queda casi sobre la diagonal.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-diagrama-9))

> **Laboratorio interactivo: El explorador de modelos discretos: elige uno, mueve sus parámetros y mira la masa, la media y la varianza**
>
> Elige el modelo (uniforme, Bernoulli, binomial, hipergeométrica, geométrica desde uno o desde cero, binomial negativa desde cero o desde $r$, Poisson) y mueve sus parámetros. Las barras azules son la masa exacta y, al lado de cada una, la gris es el histograma de 10 000 valores simulados con semilla 2026. La lectura compara la media y la varianza simuladas con las de la tabla, da el cociente varianza/media y escribe la masa del modelo.
>
> La simulación usa el método de la inversa: un número uniforme u se convierte en el primer k con F(k) ≥ u. Los deslizadores que el modelo no usa quedan apagados.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-lab-2

## El hilo del curso: el número de siniestros del mes como binomial y como Poisson

La cartera tiene ahora todas las piezas para contar. Con pólizas independientes, cada una con probabilidad $0{,}02$ de siniestro en el mes, el número de siniestros es $N=I_1+\dots+I_{200}\sim\text{Bin}(200;0{,}02)$, con media 4 y varianza $3{,}92$. Como $n$ es grande y $p$ chica, el [Teorema 8.17](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-aprox-poisson) la aproxima por $\text{Poi}(4)$:

| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| binomial | 0,0176 | 0,0718 | 0,1458 | 0,1963 | 0,1973 | 0,1579 | 0,1047 | 0,0592 | 0,0292 |
| Poisson | 0,0183 | 0,0733 | 0,1465 | 0,1954 | 0,1954 | 0,1563 | 0,1042 | 0,0595 | 0,0298 |

La probabilidad de un mes malo, con ocho o más siniestros, es $P(N\ge8)=0{,}0493$ con la binomial y $0{,}0511$ con la Poisson. El [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) la compara con la normal, que con corrección da $0{,}0401$.

¿Por qué usar la Poisson, si la binomial es la exacta? Por tres razones. Necesita un solo parámetro, la frecuencia esperada, que es lo que se estima de los datos; no hace falta saber cuántas pólizas hay ni suponer que todas tienen la misma probabilidad (Le Cam). Se suma bien: con meses independientes, el número de siniestros de un año es $\text{Poi}(48)$, por la [Proposición 8.19](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#prob08-sumas), y el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) lo usa para el monto total. Y es la que se ajusta en la práctica con los modelos lineales generalizados de frecuencia. Si la cartera fuera heterogénea, con pólizas de riesgos distintos, los datos mostrarían una varianza mayor que la media, y el modelo pasaría a ser la binomial negativa.

> **Laboratorio interactivo: Los siniestros del mes: simula meses con semilla, cuenta los siniestros y compara el histograma con la binomial y la Poisson ajustadas**
>
> Elige cuántos meses simular (de 12 a 100 000), el número de pólizas y la probabilidad de siniestro. En cada mes simulado, cada póliza tiene o no un siniestro, con semilla 2026. El histograma de los conteos queda junto a las barras de $\text{Bin}(n,p)$ y de $\text{Poi}(np)$. La lectura da la media y la varianza simuladas, la frecuencia de meses con ocho o más siniestros frente a $0{,}0493$ y $0{,}0511$, y la semilla.
>
> En cada mes simulado, cada una de las n pólizas tiene un siniestro con probabilidad p, de manera independiente. Con 100 000 meses son hasta 40 millones de ensayos: la página los corre por tandas.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#08-lab-5

> **En la práctica.** **Dónde viven estos modelos.** El muestreo de aceptación de la industria decide si se acepta un lote revisando una muestra sin reemplazo: la probabilidad de aceptar es hipergeométrica, y cuando el lote es grande las tablas de muestreo usan la binomial o la Poisson en su lugar. Las pruebas A/B cuentan conversiones con la binomial. Los centros de llamadas modelan con la Poisson las llamadas que llegan en cada intervalo para dimensionar cuántos agentes poner ([Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/temario.html) estudia el proceso de Poisson). Las aseguradoras tarifican la frecuencia de siniestros con modelos lineales generalizados de Poisson o de binomial negativa: en Python, `statsmodels` trae `GLM` con `families.Poisson` y `families.NegativeBinomial`; en R, `glm(family = poisson)` y `MASS::glm.nb`. Cada modelo del capítulo está en `scipy.stats` (`randint`, `bernoulli`, `binom`, `hypergeom`, `geom`, `nbinom`, `poisson`) con `pmf`, `cdf`, `ppf`, `rvs` y `stats`; ojo, que `geom` cuenta desde uno y `nbinom` cuenta fracasos, desde cero, como este curso. En R son `dbinom`, `dhyper`, `dgeom` (desde cero), `dnbinom` y `dpois`, y webR los corre en el navegador. La teoría del riesgo usa la Poisson y la binomial negativa como frecuencia del modelo colectivo ([Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html)).

## Ejercicios

**Ejercicio 8.1** ★☆☆. Con la cartera, calcula $P(N\le2)$ con la binomial y con la Poisson, usando la tabla de la última sección.

**Pista.** Suma las tres primeras columnas.

**Solución.** Binomial: $0{,}0176+0{,}0718+0{,}1458=0{,}2352$. Poisson: $0{,}0183+0{,}0733+0{,}1465=0{,}2381$. La Poisson pone un poco más de masa en los extremos porque su varianza, 4, es mayor que $3{,}92$.

**Ejercicio 8.2** ★☆☆. Un auditor revisa 20 de las 200 pólizas, de las cuales 30 tuvieron siniestro. Calcula la media y la varianza del número de siniestradas en la muestra, sin reemplazo y con reemplazo.

**Pista.** Usa [(8.3)](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html#eq:prob08-hiper-var) con $q=0{,}15$.

**Solución.** Media 3 en los dos casos. Varianza con reemplazo: $20\cdot0{,}15\cdot0{,}85=2{,}55$; sin reemplazo, $2{,}55\cdot\frac{180}{199}=2{,}3065$.

**Ejercicio 8.3** ★☆☆. Con los meses hasta el primer siniestro $X\sim\text{Geo}(0{,}02)$, calcula la probabilidad de que el primer siniestro llegue en el segundo año (meses 13 a 24).

**Pista.** $P(12<X\le24)=P(X>12)-P(X>24)$.

**Solución.** $0{,}98^{12}-0{,}98^{24}=0{,}7847-0{,}6158=0{,}1689$. Es $0{,}7847\cdot(1-0{,}7847)$: llegar limpio al año 12 y después tener un siniestro en los 12 meses siguientes, que por la falta de memoria vale lo mismo que en el primer año.

**Ejercicio 8.4** ★★☆. Demuestra que si $(n+1)p$ no es entero, la binomial tiene una única moda, $\lfloor(n+1)p\rfloor$, y que si es entero tiene dos, $(n+1)p-1$ y $(n+1)p$. ¿Cuál es la moda de $N$?

**Pista.** Usa el cociente $P(X=k)/P(X=k-1)$ de la sección de la binomial.

**Solución.** El cociente es mayor que 1 si $k<(n+1)p$, igual a 1 si $k=(n+1)p$ y menor si $k>(n+1)p$. Las masas crecen hasta el mayor entero menor que $(n+1)p$ y luego decrecen; si $(n+1)p$ es entero, las masas en $(n+1)p-1$ y $(n+1)p$ son iguales. Para $N$, $(n+1)p=4{,}02$, y la moda es 4.

**Ejercicio 8.5** ★★☆. Demuestra que las masas de la binomial negativa suman 1, usando la serie $\sum_{k\ge0}\binom{k+r-1}kx^k=(1-x)^{-r}$ para $|x|<1$, y demuestra esa serie derivando $r-1$ veces la serie geométrica.

**Pista.** $\frac{d^{r-1}}{dx^{r-1}}\frac1{1-x}=\frac{(r-1)!}{(1-x)^r}$.

**Solución.** Derivar $r-1$ veces $\sum_jx^j$ da $\sum_{j\ge r-1}\frac{j!}{(j-r+1)!}x^{j-r+1}=\frac{(r-1)!}{(1-x)^r}$. Con $k=j-r+1$ y dividiendo por $(r-1)!$, sale $\sum_k\binom{k+r-1}kx^k=(1-x)^{-r}$. Con $x=1-p$, $\sum_kP(Y=k)=p^r\cdot p^{-r}=1$.

**Ejercicio 8.6** ★★☆. Demuestra que la geométrica desde cero cumple $P(Y\ge m+n\mid Y\ge m)=P(Y\ge n)$ y calcula su media con la fórmula de las colas del cap. 7.

**Pista.** $P(Y\ge n)=(1-p)^n$.

**Solución.** $P(Y\ge n)=P(X>n)=(1-p)^n$, y el cociente da $(1-p)^{m+n}/(1-p)^m=(1-p)^n$. $E(Y)=\sum_{k\ge1}P(Y\ge k)=\sum_{k\ge1}(1-p)^k=\frac{1-p}p$.

**Ejercicio 8.7** ★★★. Sean $X\sim\text{Poi}(\lambda)$ e $Y\sim\text{Poi}(\mu)$ independientes. Demuestra que, condicionada a $X+Y=n$, $X$ es $\text{Bin}\bigl(n,\frac\lambda{\lambda+\mu}\bigr)$.

**Pista.** $P(X=k\mid X+Y=n)=P(X=k)P(Y=n-k)/P(X+Y=n)$, y $X+Y\sim\text{Poi}(\lambda+\mu)$.

**Solución**

$$
\frac{e^{-\lambda}\frac{\lambda^k}{k!}e^{-\mu}\frac{\mu^{n-k}}{(n-k)!}}{e^{-(\lambda+\mu)}\frac{(\lambda+\mu)^n}{n!}}=\binom nk\Bigl(\frac\lambda{\lambda+\mu}\Bigr)^k\Bigl(\frac\mu{\lambda+\mu}\Bigr)^{n-k}.
$$

Si los siniestros de particulares y de flotas son Poisson independientes, sabido el total, la parte de particulares es binomial.

**Ejercicio 8.8** ★★★. El número de reclamos de un mes es $N\sim\text{Poi}(4)$, y cada reclamo, de manera independiente, es fraudulento con probabilidad $0{,}05$. Demuestra que el número de fraudes del mes es $\text{Poi}(0{,}2)$ y calcula la probabilidad de un mes sin fraudes.

**Pista.** $P(F=k)=\sum_{n\ge k}P(N=n)\binom nk0{,}05^k0{,}95^{n-k}$. Saca $\frac{(4\cdot0{,}05)^k}{k!}$ fuera de la suma.

**Solución.** $P(F=k)=\sum_{n\ge k}e^{-4}\frac{4^n}{n!}\frac{n!}{k!(n-k)!}0{,}05^k0{,}95^{n-k}=e^{-4}\frac{(0{,}2)^k}{k!}\sum_{j\ge0}\frac{(3{,}8)^j}{j!}=e^{-0{,}2}\frac{0{,}2^k}{k!}$. Un mes sin fraudes tiene probabilidad $e^{-0{,}2}=0{,}8187$. A esta operación se le llama **adelgazamiento** (*thinning*) de la Poisson.

## Con la IA

### Prompt para la IA: ¿Qué modelo es?

```
Descríbeme ocho situaciones de conteo (de seguros, de calidad, de llamadas, de juegos) sin nombrar el modelo. Para cada una yo diré qué distribución discreta usar, con sus parámetros, y si es desde cero o desde uno. Corrígeme cuando confunda extraer con reemplazo y sin reemplazo, o contar ensayos y contar fracasos.
```

### Prompt para la IA: Revisa mi aproximación de Poisson

```
Te voy a pasar un cálculo en que aproximo una binomial por una Poisson. Revisa que $n$ sea grande y $p$ chica, que el parámetro sea $\lambda=np$, y estima con la cota de Le Cam cuánto puede equivocarse la aproximación. Dime si la conclusión cambia con el modelo exacto, sin rehacer todo el cálculo.
```

## La idea clave

Los modelos discretos no se eligen por su fórmula sino por su mecanismo. Un ensayo de dos salidas es una Bernoulli; $n$ ensayos independientes, una binomial; extraer sin reemplazo, una hipergeométrica, que se vuelve binomial cuando la población es grande; esperar el primer éxito, una geométrica, la única distribución sin memoria en los enteros; esperar el $r$-ésimo, una binomial negativa; muchos ensayos raros, una Poisson, el límite de la binomial con $np$ fijo. Las generatrices dan sus momentos y reconocen sus sumas. El número de siniestros de la cartera es binomial, y la Poisson de media 4 lo aproxima con un error de cinco milésimas en variación total. **Cada modelo discreto nace de un mecanismo: ensayos, extracciones o esperas; reconocer el mecanismo es elegir el modelo.**

## Pruébate

### Pruébate

- **¿Qué cuenta la binomial y qué hipótesis pide?**
  Respuesta: Los éxitos en $n$ ensayos de Bernoulli independientes con la misma probabilidad $p$.
- **¿Por qué la varianza de la hipergeométrica es menor que la de la binomial con la misma media?**
  Respuesta: Por el factor $\frac{N-n}{N-1}<1$: sin reemplazo, cada extracción informa sobre las siguientes.
- **¿Cuánto vale $P(X\ge2)$ en la muestra de 10 pólizas, sin reemplazo y con reemplazo?**
  Respuesta: $0{,}4590$ y $0{,}4557$.
- **¿Qué distribución con valores en los enteros positivos no tiene memoria?**
  Respuesta: Solo la geométrica.
- **¿Qué diferencia hay entre la binomial negativa desde cero y desde $r$?**
  Respuesta: Desde cero cuenta los fracasos antes del $r$-ésimo éxito; desde $r$ cuenta todos los ensayos, $T=Y+r$.
- **¿Qué dice el teorema de aproximación de Poisson?**
  Respuesta: Que si $n\to\infty$ con $np_n\to\lambda$, cada masa binomial tiende a $e^{-\lambda}\lambda^k/k!$.
- **¿Qué distancia en variación total hay entre $\text{Bin}(200;0{,}02)$ y $\text{Poi}(4)$?**
  Respuesta: $0{,}00507$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método de Stein-Chen y cómo da cotas para la aproximación de Poisson cuando los ensayos no son independientes?
   Pista: busca «Stein-Chen method Poisson approximation dependent events».
2. ¿Qué es la distribución de Poisson inflada en ceros y cuándo se usa para contar siniestros?
   Pista: busca «zero-inflated Poisson insurance claims».
3. ¿Cómo se obtiene la binomial negativa como una mezcla de Poisson con parámetro gamma?
   Pista: busca «negative binomial gamma-Poisson mixture overdispersion».
4. ¿Qué es la distribución multinomial y cómo generaliza a la binomial cuando hay más de dos resultados?
   Pista: busca «multinomial distribution marginal binomial».
5. ¿Qué son los sistemas bonus-malus de los seguros de auto y qué modelo de frecuencia suponen?
   Pista: busca «bonus-malus system Markov chain claim frequency».

## Para saber más

### Para saber más

- [Poisson distribution](https://en.wikipedia.org/wiki/Poisson_distribution) · la distribución, su historia con Bortkiewicz y sus aplicaciones, en inglés
- [Poisson limit theorem](https://en.wikipedia.org/wiki/Poisson_limit_theorem) · el teorema de aproximación y sus demostraciones, en inglés
- [Le Cam's theorem](https://en.wikipedia.org/wiki/Le_Cam%27s_theorem) · la cota de la distancia entre una suma de Bernoulli y una Poisson, en inglés
- [Negative binomial distribution](https://en.wikipedia.org/wiki/Negative_binomial_distribution) · las versiones desde cero y desde r, y su uso con sobredispersión, en inglés
- [The Binomial Distribution en R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Binomial.html) · la documentación de dbinom, pbinom, qbinom y rbinom, en inglés
- [webR](https://webr.r-wasm.org/latest/) · R en el navegador, sin instalar nada, para correr la práctica, en inglés
