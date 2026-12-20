---
titulo: "Distribuciones relacionadas con la normal"
curso: "Probabilidad"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Distribuciones relacionadas con la normal

*Con normales independientes se arman, sumando cuadrados y dividiendo, cuatro distribuciones que sostienen casi toda la estadística: la chi-cuadrado, la t de Student, la F de Snedecor y la z de Fisher. Este capítulo deduce sus densidades una por una, con la generatriz de momentos, el condicionamiento y el cambio de variable de los capítulos anteriores. También estudia sus versiones no centrales, que aparecen en cuanto las normales tienen media distinta de cero, y mide con la cartera qué pasa cuando las variables que se elevan al cuadrado no son del todo normales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) presentó la chi-cuadrado como un caso de la gamma, y el [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html) dejó listo el vector normal y su regla más útil: si dos bloques de un vector normal no están correlacionados, son independientes. Aquí se juntan las dos cosas. Se toman normales estándar independientes, se elevan al cuadrado, se suman, se dividen, y se pregunta qué distribución tiene el resultado. El mapa completo cabe en una figura.

*Diagrama: **El mapa de las distribuciones que nacen de la normal.** Cada flecha es una operación con normales estándar independientes $Z_1,Z_2,\dots$: sumar sus cuadrados da la chi-cuadrado $\chi^2_k$; sumar cuadrados de normales con medias $\mu_i$ da la no central $\chi^2_k(\delta)$; dividir una normal por la raíz de una chi-cuadrado sobre sus grados da la $t_k$; dividir dos chi-cuadrado da la $F_{m,n}$, y medio logaritmo de la $F$ da la $z$ de Fisher. Las flechas punteadas son identidades: $\chi^2_k=\text{Gamma}(k/2,1/2)$, $T^2\sim F_{1,k}$, $t_1$ es la Cauchy y $t_\infty$ la normal.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-1))

## Chi-cuadrado central: suma de cuadrados de normales, deducida

> **Imagínalo así.** Un tirador apunta al centro de una diana. Su error horizontal y su error vertical son normales, independientes y del mismo tamaño. ¿Qué tan lejos del centro cae el dardo? La distancia al cuadrado es la suma de los dos errores al cuadrado. Si el blanco estuviera en el espacio, con tres coordenadas, serían tres cuadrados; con $k$ fuentes de error, $k$. La chi-cuadrado es la distribución de esa distancia al cuadrado, y el número de fuentes se llama grados de libertad.

**Definición 15.1** (chi-cuadrado). Sean $Z_1,\dots,Z_k$ normales estándar independientes. La distribución de

$$
Q=Z_1^2+\cdots+Z_k^2
$$

se llama **chi-cuadrado con $k$ grados de libertad** (*chi-squared distribution with $k$ degrees of freedom*) y se escribe $Q\sim\chi^2_k$. El número $k$ es el de **grados de libertad** (*degrees of freedom*).

La definición dice cómo se construye $Q$, no cuál es su densidad. El cap. 9 dio una densidad con ese nombre, la de la $\text{Gamma}(k/2,1/2)$. Lo que sigue demuestra que las dos cosas coinciden.

**Lema 15.2** (el cuadrado de una normal estándar). Si $Z\sim N(0,1)$, entonces $Z^2\sim\text{Gamma}(1/2,1/2)$ y $M_{Z^2}(t)=(1-2t)^{-1/2}$ para $t<1/2$.

**Demostración · [Lema 15.2](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-z2).** Para $y>0$, $F_{Z^2}(y)=P(-\sqrt y\le Z\le\sqrt y)=2\Phi(\sqrt y)-1$. Derivando, $f_{Z^2}(y)=2\varphi(\sqrt y)\cdot\frac1{2\sqrt y}=\frac{1}{\sqrt{2\pi}}\,y^{-1/2}e^{-y/2}$, que es la densidad $\lambda^\alpha y^{\alpha-1}e^{-\lambda y}/\Gamma(\alpha)$ con $\alpha=\lambda=1/2$, porque $\Gamma(1/2)=\sqrt\pi$ y $(1/2)^{1/2}/\sqrt\pi=1/\sqrt{2\pi}$. Es el cambio de variable no monótono del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html). La generatriz es

$$
M_{Z^2}(t)=\int_{-\infty}^{\infty}e^{tz^2}\frac{e^{-z^2/2}}{\sqrt{2\pi}}\,dz=\int_{-\infty}^{\infty}\frac{e^{-(1-2t)z^2/2}}{\sqrt{2\pi}}\,dz=(1-2t)^{-1/2},
$$

pues el último integrando es $(1-2t)^{-1/2}$ veces la densidad de una $N(0,(1-2t)^{-1})$. $\blacksquare$

∎

**Teorema 15.3** (densidad de la chi-cuadrado). Si $Q\sim\chi^2_k$, entonces $Q\sim\text{Gamma}(k/2,1/2)$, es decir,

$$
f_Q(x)=\frac{1}{2^{k/2}\,\Gamma(k/2)}\,x^{k/2-1}e^{-x/2},\qquad x>0,\tag{15.1}
$$

con $M_Q(t)=(1-2t)^{-k/2}$ para $t<1/2$, $E(Q)=k$ y $\operatorname{Var}(Q)=2k$.

La idea: la generatriz de una suma de independientes es el producto de las generatrices, y una generatriz determina la distribución.

**Demostración · [Teorema 15.3](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-chi2).** Las $Z_i^2$ son independientes por ser funciones de variables independientes ([cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html)). Por el [Lema 15.2](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-z2) y la regla del producto del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html),

$$
M_Q(t)=\prod_{i=1}^kM_{Z_i^2}(t)=(1-2t)^{-k/2},\qquad t<1/2.
$$

La generatriz de la $\text{Gamma}(\alpha,\lambda)$ es $(1-t/\lambda)^{-\alpha}$ para $t<\lambda$ (cap. 9); con $\alpha=k/2$ y $\lambda=1/2$ es la misma función en un intervalo abierto alrededor de $0$. Por la unicidad de la generatriz de momentos (cap. 7), $Q\sim\text{Gamma}(k/2,1/2)$, cuya densidad es [(15.1)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-chi2). La media y la varianza de la gamma son $\alpha/\lambda=k$ y $\alpha/\lambda^2=2k$; también salen de $E(Z_i^2)=1$ y $\operatorname{Var}(Z_i^2)=E(Z_i^4)-1=3-1=2$. $\blacksquare$

∎

*Diagrama: **El camino de la demostración.** Seis cajas en dos filas: la normal $Z$, su cuadrado como $\text{Gamma}(1/2,1/2)$ por el cambio de variable, su generatriz $(1-2t)^{-1/2}$, el producto de $k$ generatrices independientes, la identificación con la generatriz de la gamma y, por la unicidad, $Q\sim\chi^2_k$. La nota de abajo recuerda la otra ruta, la convolución de gammas con la misma tasa del cap. 11.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-3))

**Corolario 15.4** (la chi-cuadrado es aditiva). Si $U\sim\chi^2_a$ y $V\sim\chi^2_b$ son independientes, entonces $U+V\sim\chi^2_{a+b}$.

**Demostración · [Corolario 15.4](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-aditiva).** $M_{U+V}(t)=(1-2t)^{-a/2}(1-2t)^{-b/2}=(1-2t)^{-(a+b)/2}$, y se aplica la unicidad. $\blacksquare$

∎

La forma de la densidad depende de $k$. Con $k=1$ tiende a infinito en $0$, porque $Z^2$ cae cerca de cero con mucha frecuencia; con $k=2$ es una exponencial; desde $k=3$ empieza en cero, sube hasta su moda $k-2$ y baja con una cola derecha larga, cuya asimetría $\sqrt{8/k}$ se va a cero. Como $Q$ es una suma de $k$ variables independientes, el teorema central del límite del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) dice que $(Q-k)/\sqrt{2k}$ se acerca a la normal estándar.

*Diagrama: **La familia chi-cuadrado.** Las densidades de $\chi^2_k$ para $k=1,2,3,5,10$ entre $0$ y $20$. La de $k=1$ se dispara en el origen, la de $k=2$ vale $1/2$ en el origen y decrece, y desde $k=3$ cada curva sube desde cero hasta su moda $k-2$. Al crecer $k$ la curva se corre a la derecha (media $k$) y se ensancha (varianza $2k$).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-2))

**Ejemplo 15.5** (dos grados: la exponencial). Con $k=2$, [(15.1)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-chi2) da $f_Q(x)=\frac12e^{-x/2}$: $\chi^2_2=\text{Exp}(1/2)$. Entonces $P(Z_1^2+Z_2^2\le r^2)=1-e^{-r^2/2}$, que con $r=2$ vale $1-e^{-2}=0{,}8647$. Es la probabilidad de que un punto normal estándar del plano caiga en el disco de radio $2$. El mismo resultado sale en coordenadas polares: la densidad conjunta $\frac1{2\pi}e^{-(x^2+y^2)/2}$ solo depende del radio, el ángulo es uniforme y $\int_0^r\rho e^{-\rho^2/2}\,d\rho=1-e^{-r^2/2}$. Es la cuenta de la integral de Gauss del cap. 9.

*Diagrama: **La chi-cuadrado con dos grados como distancia al origen.** Seiscientos puntos normales estándar del plano, simulados con semilla 2026, y el círculo de radio $2$. Los puntos de dentro van en azul y los de fuera en naranja; la proporción de dentro se acerca a $1-e^{-2}=0{,}8647$. A la derecha, la cuenta en polares que convierte la distancia al cuadrado en una exponencial de tasa $1/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-4))

> **Laboratorio interactivo: Construye la chi-cuadrado sumando cuadrados de normales uno a uno y mira su densidad tomar forma**
>
> Pulsa «Agregar un cuadrado» o mueve $k$. Cada repetición guarda treinta normales estándar con semilla 2026, y la gráfica muestra el histograma de $Z_1^2+\cdots+Z_k^2$ con la densidad $\chi^2_k$ encima y la normal $N(k,2k)$ punteada. Con $k=1$ el histograma se amontona en cero; desde $k=3$ aparece la joroba en $k-2$, y hacia $k=20$ la normal ya casi coincide. La lectura compara la media y la varianza simuladas con $k$ y $2k$.
>
> Cada repetición guarda 30 normales; subir k suma una más a cada repetición, así que el histograma cambia sin que cambien los cuadrados anteriores.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-lab-1

**Observación 15.6** (La cartera: doce meses estandarizados). El monto total del mes $S$ de la cartera, la Poisson compuesta del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html), tiene media $6000$ y desviación $3674{,}23$. Si se estandarizan doce meses independientes, $Z_i=(S_i-6000)/3674{,}23$, y se suman sus cuadrados, $Q=Z_1^2+\cdots+Z_{12}^2$ tiene media exactamente $12$, porque $E(Z_i^2)=1$. Pero $Q$ **no** es $\chi^2_{12}$: las $Z_i$ no son normales, y $\operatorname{Var}(Z_i^2)=E(Z_i^4)-1$ depende de la curtosis. Los cumulantes de una Poisson compuesta son $\kappa_r=\lambda E(X^r)$; con la gamma de forma $2$ y escala $750$, $E(X^r)=(r+1)!\,750^r$, y la curtosis en exceso de $S$ es $\kappa_4/\kappa_2^2=120/(4\cdot36)=0{,}8333$. Así $\operatorname{Var}(Z_i^2)=2{,}8333$ y $\operatorname{Var}(Q)=34$, no $24$. En 100 000 años simulados con semilla 2026, $Q$ tuvo media $11{,}98$ y varianza $33{,}76$, y pasó del cuantil 95 % de $\chi^2_{12}$, que es $21{,}026$, el $7{,}39$ % de las veces en lugar del $5$ %. La chi-cuadrado pide normalidad, no solo media cero y varianza uno, y su cola es la que más sufre.

Friedrich Robert Helmert obtuvo esta distribución en 1875 y 1876 al estudiar los errores de medición, y Karl Pearson la puso en el centro de la estadística en 1900. Hoy vive en `scipy.stats.chi2` (con `pdf`, `cdf`, `ppf`, `rvs`) y en R como `dchisq`, `pchisq`, `qchisq` y `rchisq`.

## Chi-cuadrado no central y su parámetro de no centralidad

Si las normales tienen medias distintas de cero, la suma de sus cuadrados se corre a la derecha. Lo sorprendente es que su distribución no depende de las $k$ medias por separado, sino de un solo número.

**Definición 15.7** (chi-cuadrado no central). Sean $X_i\sim N(\mu_i,1)$, $i=1,\dots,k$, independientes. La distribución de $Q=X_1^2+\cdots+X_k^2$ se llama **chi-cuadrado no central** (*noncentral chi-squared distribution*) con $k$ grados y **parámetro de no centralidad** (*noncentrality parameter*) $\delta=\mu_1^2+\cdots+\mu_k^2$, y se escribe $Q\sim\chi^2_k(\delta)$.

Hay que justificar que la notación tiene sentido, es decir, que dos vectores de medias con la misma $\delta$ dan la misma distribución. Atención con las convenciones: aquí, en `scipy.stats.ncx2(df, nc)` y en el argumento `ncp` de R, el parámetro es $\delta=\sum\mu_i^2$; algunos libros usan $\lambda=\delta/2$ o $\sqrt\delta$.

**Proposición 15.8** (solo importa δ). Si $X\sim N_k(\mu,I)$ y $\delta=\|\mu\|^2>0$, entonces $\|X\|^2$ tiene la distribución de $(W_1+\sqrt\delta)^2+W_2^2+\cdots+W_k^2$, con $W_1,\dots,W_k$ normales estándar independientes.

La idea: girar los ejes no cambia la longitud de $X$ ni la normal estándar, y se puede girar hasta que $\mu$ apunte en la dirección del primer eje.

**Demostración · [Proposición 15.8](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-rotacion).** Sea $H$ una matriz ortogonal de $k\times k$ cuya primera fila es $\mu^\top/\|\mu\|$ (se completa con Gram-Schmidt). Escribe $X=\mu+Z$ con $Z\sim N_k(0,I)$. Entonces $HX=H\mu+HZ$, con $H\mu=(\sqrt\delta,0,\dots,0)^\top$ y $W=HZ\sim N_k(0,HH^\top)=N_k(0,I)$ por las transformaciones lineales del [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html). Como $H$ es ortogonal, $\|X\|^2=\|HX\|^2=(W_1+\sqrt\delta)^2+W_2^2+\cdots+W_k^2$. $\blacksquare$

∎

*Diagrama: **La rotación que reduce todo a δ.** En el plano, el vector de medias $\mu$ y los ejes nuevos, punteados, con el primero en la dirección de $\mu$. Un punto $X=Z+\mu$ y un círculo de radio fijo alrededor de $\mu$: al girar, el círculo se mueve sobre el primer eje y $\|X\|$ no cambia. A la derecha, la cuenta de la demostración.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-5))

**Teorema 15.9** (la no central como mezcla de Poisson). Si $Q\sim\chi^2_k(\delta)$, entonces

$$
M_Q(t)=(1-2t)^{-k/2}\exp\!\Big(\frac{\delta t}{1-2t}\Big),\qquad t<\tfrac12,\tag{15.2}
$$

y $Q$ tiene la distribución de una mezcla: con $J\sim\text{Poi}(\delta/2)$, condicionada a $J=j$ es $\chi^2_{k+2j}$. Su densidad es

$$
f_Q(x)=\sum_{j=0}^\infty e^{-\delta/2}\frac{(\delta/2)^j}{j!}\,f_{\chi^2_{k+2j}}(x),\qquad x>0,\tag{15.3}
$$

con $E(Q)=k+\delta$ y $\operatorname{Var}(Q)=2k+4\delta$.

**Demostración · [Teorema 15.9](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-ncx2).** Por la [Proposición 15.8](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-rotacion), basta calcular la generatriz de $(W+a)^2$ con $W\sim N(0,1)$ y $a=\sqrt\delta$. Completando el cuadrado,

$$
E\big(e^{t(W+a)^2}\big)=\int\frac{1}{\sqrt{2\pi}}e^{t(w+a)^2-w^2/2}\,dw=(1-2t)^{-1/2}\exp\!\Big(\frac{a^2t}{1-2t}\Big),
$$

porque $t(w+a)^2-\frac{w^2}{2}=-\frac{1-2t}{2}\big(w-\frac{2at}{1-2t}\big)^2+\frac{a^2t}{1-2t}$. Multiplicando por $(1-2t)^{-(k-1)/2}$, la generatriz de $W_2^2+\cdots+W_k^2$, sale [(15.2)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-mgf-ncx2). Ahora, $\frac{\delta t}{1-2t}=\frac\delta2\big(\frac1{1-2t}-1\big)$, así que

$$
M_Q(t)=\sum_{j=0}^\infty e^{-\delta/2}\frac{(\delta/2)^j}{j!}\,(1-2t)^{-(k+2j)/2},
$$

que es la generatriz de la mezcla: el promedio de las generatrices de $\chi^2_{k+2j}$ con pesos de Poisson. Por la unicidad, $Q$ tiene esa distribución, y la densidad es el mismo promedio de densidades (intercambiar suma e integral está permitido porque los términos son positivos). Para los momentos, $E(W+a)^2=1+a^2$ y $\operatorname{Var}\big((W+a)^2\big)=\operatorname{Var}(W^2+2aW)=2+4a^2$, porque $\operatorname{Cov}(W^2,W)=E(W^3)=0$; sumando las $k-1$ chi-cuadrado restantes, $E(Q)=k+\delta$ y $\operatorname{Var}(Q)=2+4\delta+2(k-1)=2k+4\delta$. $\blacksquare$

∎

*Diagrama: **Cómo se corre la no central.** Las densidades de $\chi^2_4(\delta)$ para $\delta=0,2,5,10$. La de $\delta=0$, punteada, es la central. La línea vertical es $9{,}488$, el cuantil 95 % de $\chi^2_4$; el área sombreada a su derecha bajo la curva con $\delta=10$ vale $0{,}716$: la probabilidad de que una suma de cuatro cuadrados pase del umbral cuando las medias no son cero.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-6))

**Ejemplo 15.10** (pasar el umbral). Con $k=4$, el umbral $c=9{,}488$ deja $5$ % de probabilidad a la derecha cuando todas las medias son cero. Si las medias valen $(1,1,1,1)$, $\delta=4$; si valen $(2,0,0,0)$, también. En los dos casos $P(Q>c)$ es la misma, y con $\delta=2$, $5$ y $10$ vale $0{,}1715$, $0{,}3962$ y $0{,}7160$. Esa probabilidad, vista como función de $\delta$, es lo que Inferencia estadística llama la potencia de una prueba.

> **Laboratorio interactivo: No centralidad: desplaza las medias de las normales y mira la chi-cuadrado no central correrse a la derecha según el parámetro δ**
>
> Mueve $k$ y el desplazamiento $\mu$, y elige cómo se reparte: todas las medias iguales, o toda la no centralidad en la primera. La gráfica muestra el histograma de 20 000 sumas simuladas, la densidad no central [(15.3)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-ncx2) y la central punteada, con el cuantil 95 % de la central marcado. Los dos primeros modos dan la misma $\delta=k\mu^2$ y la misma distribución, aunque las medias sean muy distintas.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-lab-3

## La t de Student: normal entre raíz de chi-cuadrado

William Sealy Gosset trabajaba en la cervecería Guinness de Dublín con muestras de cebada muy chicas. Cuando la desviación de la población es desconocida y se reemplaza por una estimada, el cociente que resulta ya no es normal: tiene colas más pesadas. Publicó su distribución en 1908, en la revista *Biometrika*, con el seudónimo «Student». Aquí se define por su construcción y se deduce su densidad; por qué aparece al estimar la desviación lo explica [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html).

**Definición 15.11** (t de Student). Si $Z\sim N(0,1)$ y $V\sim\chi^2_k$ son independientes, la distribución de

$$
T=\frac{Z}{\sqrt{V/k}}
$$

se llama **t de Student con $k$ grados de libertad** (*Student's t-distribution*) y se escribe $T\sim t_k$.

**Teorema 15.12** (densidad de la t). Si $T\sim t_k$,

$$
f_T(t)=\frac{\Gamma\big(\frac{k+1}2\big)}{\sqrt{k\pi}\;\Gamma\big(\frac k2\big)}\Big(1+\frac{t^2}{k}\Big)^{-(k+1)/2},\qquad t\in\mathbb R.\tag{15.4}
$$

La idea: condicionada a $V=v$, $T$ es una normal con varianza $k/v$; se promedia esa normal con el peso de la chi-cuadrado y queda una integral gamma.

**Demostración · [Teorema 15.12](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-t).** Por la independencia, dado $V=v>0$ la variable $T=Z\sqrt{k/v}$ es $N(0,k/v)$ ([cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html)). Por la probabilidad total para densidades,

$$
f_T(t)=\int_0^\infty\sqrt{\frac{v}{2\pi k}}\,e^{-t^2v/(2k)}\;\frac{v^{k/2-1}e^{-v/2}}{2^{k/2}\Gamma(k/2)}\,dv
=\frac{1}{\sqrt{2\pi k}\,2^{k/2}\Gamma(k/2)}\int_0^\infty v^{\frac{k+1}2-1}e^{-v\,b/2}\,dv,
$$

con $b=1+t^2/k$. La integral es $\Gamma\big(\frac{k+1}2\big)(2/b)^{(k+1)/2}$ (la constante de una gamma de forma $\frac{k+1}2$ y tasa $b/2$). Juntando las potencias de $2$, $2^{(k+1)/2}/(\sqrt2\cdot2^{k/2})=1$, y queda [(15.4)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-t). $\blacksquare$

∎

La densidad es simétrica y tiene forma de campana, pero decae como una potencia, $|t|^{-(k+1)}$, y no como $e^{-t^2/2}$. Con $k=1$ es $\frac{1}{\pi(1+t^2)}$, la $\text{Cauchy}(0,1)$, que no tiene media. En general $E|T|^r$ es finita si y solo si $r<k$ (ejercicio 15.6): la $t_k$ tiene media $0$ si $k>1$ y varianza $k/(k-2)$ si $k>2$.

**Proposición 15.13** (la t tiende a la normal). Para cada $t$, $f_{t_k}(t)\to\varphi(t)$ cuando $k\to\infty$.

**Demostración · [Proposición 15.13](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-t-normal).** Sea $g_k(t)=(1+t^2/k)^{-(k+1)/2}$, de modo que $f_{t_k}=c_kg_k$ con $c_k=1/\int g_k$. Como $\log(1+x)=x+O(x^2)$, $\log g_k(t)=-\frac{k+1}2\big(\frac{t^2}k+O(k^{-2})\big)\to-\frac{t^2}2$, así que $g_k(t)\to e^{-t^2/2}$. Por la desigualdad de Bernoulli, $(1+t^2/k)^{(k+1)/2}\ge1+\frac{k+1}{2k}t^2\ge1+\frac{t^2}2$, y $g_k(t)\le\frac{1}{1+t^2/2}$, que es integrable. Por la convergencia dominada ([Teoría de la medida](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html)), $\int g_k\to\int e^{-t^2/2}=\sqrt{2\pi}$, luego $c_k\to1/\sqrt{2\pi}$ y $f_{t_k}(t)\to\varphi(t)$. $\blacksquare$

∎

*Diagrama: **La t frente a la normal.** Las densidades de $t_1$, $t_3$ y $t_{30}$ con la normal estándar punteada. Con pocos grados la t es más baja en el centro y más alta en las colas; las colas de $t_1$ más allá de $\pm2$ están sombreadas. La tabla de la derecha da $P(|T|>2)$: $0{,}295$, $0{,}139$, $0{,}055$ y, en la normal, $0{,}046$. Con 30 grados la diferencia ya es de menos de un punto porcentual.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-7))

> **Laboratorio interactivo: La t contra la normal: sube los grados de libertad y mira cómo se adelgazan las colas**
>
> Mueve $\nu$ y el umbral $c$. La gráfica muestra la densidad $t_\nu$, la normal punteada y el histograma de 20 000 cocientes $Z/\sqrt{V/\nu}$ simulados con semilla 2026, con las colas más allá de $\pm c$ sombreadas. Cambia a la escala logarítmica para ver las colas: la normal cae como una parábola y la $t$ como una recta inclinada. La lectura da $P(|T|>c)$ exacta y simulada, cuántas veces más pesada es la cola que la normal y el cuantil $0{,}975$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-lab-2

### Práctica (en la terminal): La t simulada frente a qt en R

Vas a construir la $t$ con su definición, una normal entre la raíz de una chi-cuadrado sobre sus grados, y a comparar sus cuantiles con los exactos de R. Corre en R instalado o, sin instalar nada, en [webR](https://webr.r-wasm.org/latest/), R en el navegador. Si usas R en la terminal, entra a la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html):

```
# Windows
cd $HOME\probabilidad

# macOS y Linux
cd ~/probabilidad
```

1. Guarda este guion como `t_student.R` y ejecútalo con `Rscript t_student.R`, o pégalo en webR.

```
# Cociente de una normal estándar y la raíz de una chi-cuadrado sobre sus grados,
# comparado con los cuantiles exactos de la t (qt) y de la normal (qnorm).
# Uso: Rscript t_student.R   (o pégalo en https://webr.r-wasm.org/latest/)
set.seed(2026)
n <- 100000
p <- c(0.9, 0.975, 0.995)
for (k in c(1, 3, 10, 30)) {
  z <- rnorm(n)
  v <- rchisq(n, df = k)          # independiente de z
  t <- z / sqrt(v / k)
  sim <- quantile(t, p)
  cat(sprintf("k = %2d   simulados %8.3f %8.3f %8.3f   P(|T| > 3) = %.4f\n",
              k, sim[1], sim[2], sim[3], mean(abs(t) > 3)))
  cat(sprintf("         qt        %8.3f %8.3f %8.3f   exacta      %.4f\n",
              qt(p[1], k), qt(p[2], k), qt(p[3], k), 2 * pt(-3, k)))
}
cat(sprintf("normal   qnorm     %8.3f %8.3f %8.3f   exacta      %.4f\n",
            qnorm(p[1]), qnorm(p[2]), qnorm(p[3]), 2 * pnorm(-3)))
```

2. Compara la salida con esta, que es la de webR en esta máquina:

```
k =  1   simulados    3.115   12.767   65.010   P(|T| > 3) = 0.2053
         qt           3.078   12.706   63.657   exacta      0.2048
k =  3   simulados    1.641    3.190    5.738   P(|T| > 3) = 0.0568
         qt           1.638    3.182    5.841   exacta      0.0577
k = 10   simulados    1.370    2.230    3.159   P(|T| > 3) = 0.0135
         qt           1.372    2.228    3.169   exacta      0.0133
k = 30   simulados    1.314    2.048    2.766   P(|T| > 3) = 0.0055
         qt           1.310    2.042    2.750   exacta      0.0054
normal   qnorm        1.282    1.960    2.576   exacta      0.0027
```

**Qué observar:** con un grado de libertad el cuantil $0{,}995$ es $63{,}66$, veinticinco veces el de la normal, y $P(|T|>3)$ es $0{,}205$, unas setenta y cinco veces la de la normal: son las colas pesadas de la Cauchy. Con 30 grados los cuantiles ya difieren de los normales en el segundo decimal, aunque $P(|T|>3)$ todavía es el doble. Los cuantiles simulados más extremos son los que más se alejan de `qt`, porque en la cola hay pocos datos. R instalado usa el mismo generador que webR, así que con la semilla 2026 deberías ver los mismos números; los exactos no dependen de la semilla.

## La F de Snedecor central y no central

**Definición 15.14** (F de Snedecor). Si $U\sim\chi^2_m$ y $V\sim\chi^2_n$ son independientes, la distribución de

$$
F=\frac{U/m}{V/n}
$$

se llama **F de Snedecor** (*F-distribution*) con $m$ grados en el numerador y $n$ en el denominador, y se escribe $F\sim F_{m,n}$.

Ronald Fisher estudió en 1924 una distribución de este tipo para comparar varianzas, y George Snedecor la tabuló en 1934 y le dio la letra $F$ en su honor.

**Teorema 15.15** (densidad de la F). Si $F\sim F_{m,n}$,

$$
f_F(x)=\frac{(m/n)^{m/2}}{B\big(\frac m2,\frac n2\big)}\;\frac{x^{m/2-1}}{\big(1+\frac mn x\big)^{(m+n)/2}},\qquad x>0,\tag{15.5}
$$

donde $B(a,b)=\Gamma(a)\Gamma(b)/\Gamma(a+b)$.

La idea: se calcula primero la densidad del cociente $W=U/V$ con la fórmula del cociente del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) y después se cambia la escala.

**Demostración · [Teorema 15.15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-f).** Con $U$ y $V$ independientes y positivas, la densidad de $W=U/V$ es $f_W(w)=\int_0^\infty v\,f_U(wv)f_V(v)\,dv$ (cap. 11). Sustituyendo las densidades gamma,

$$
f_W(w)=\frac{w^{m/2-1}}{2^{(m+n)/2}\Gamma(\frac m2)\Gamma(\frac n2)}\int_0^\infty v^{\frac{m+n}2-1}e^{-v(1+w)/2}\,dv
=\frac{1}{B(\frac m2,\frac n2)}\,\frac{w^{m/2-1}}{(1+w)^{(m+n)/2}},
$$

porque la integral vale $\Gamma\big(\frac{m+n}2\big)\big(\frac2{1+w}\big)^{(m+n)/2}$. Como $F=\frac nm W$, el cambio de escala del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) da $f_F(x)=\frac mn f_W\big(\frac mn x\big)$, que es [(15.5)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-f). $\blacksquare$

∎

**Corolario 15.16** (propiedades de la F). (a) Si $F\sim F_{m,n}$, entonces $1/F\sim F_{n,m}$. (b) Si $T\sim t_k$, entonces $T^2\sim F_{1,k}$. (c) Si $F\sim F_{m,n}$, entonces $\frac{mF/n}{1+mF/n}\sim\text{Beta}\big(\frac m2,\frac n2\big)$. (d) $E(F)=\frac n{n-2}$ si $n>2$.

**Demostración · [Corolario 15.16](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-f-props).** (a) $1/F=(V/n)/(U/m)$ es un cociente del mismo tipo con los papeles cambiados. (b) $T^2=Z^2/(V/k)$ y $Z^2\sim\chi^2_1$ es independiente de $V$. (c) $\frac{mF/n}{1+mF/n}=\frac{U}{U+V}$, y el cambio de variable $b=w/(1+w)$ en $f_W$ da $b^{m/2-1}(1-b)^{n/2-1}/B(\frac m2,\frac n2)$. (d) Por la independencia, $E(F)=E(U/m)\,E(n/V)=1\cdot\frac n{n-2}$, con $E(1/V)=\frac1{n-2}$ (ejercicio 15.3). $\blacksquare$

∎

El inciso (a) es el que permite tabular solo la cola derecha: el cuantil 5 % de $F_{m,n}$ es el inverso del cuantil 95 % de $F_{n,m}$. El (b) dice que $t_{k,0{,}975}^2=F_{1,k;\,0{,}95}$: con $k=10$, $2{,}2281^2=4{,}9646$.

**Definición 15.17** (F no central). Si $U\sim\chi^2_m(\delta)$ y $V\sim\chi^2_n$ son independientes, $\frac{U/m}{V/n}$ sigue la **F no central** (*noncentral F-distribution*) $F_{m,n}(\delta)$.

Por el [Teorema 15.9](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-ncx2), condicionada a $J=j$ con $J\sim\text{Poi}(\delta/2)$, $U$ es $\chi^2_{m+2j}$, así que $F=\frac{m+2j}{m}\cdot\frac{U/(m+2j)}{V/n}$ es $\frac{m+2j}m$ veces una $F_{m+2j,n}$. La densidad es la mezcla correspondiente, y $E(F)=\frac{n(m+\delta)}{m(n-2)}$ para $n>2$, porque $E(U)=m+\delta$. Vive en `scipy.stats.ncf` y en R como `pf(x, m, n, ncp)`.

*Diagrama: **La familia F.** Las densidades de $F_{2,10}$, $F_{5,10}$ y $F_{10,30}$ entre $0$ y $5$. Con dos grados en el numerador la densidad empieza en $1$ y decrece; con más, sube desde cero, tiene la moda antes de $1$ y una cola derecha larga. En $F_{5,10}$ está sombreada la cola a la derecha de $3{,}326$, que tiene probabilidad $5$ %.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-8))

> **Laboratorio interactivo: La F como cociente: elige los grados del numerador y del denominador y mira la densidad F sobre el histograma de cocientes de chi-cuadrado simuladas**
>
> Mueve $m$ y $n$ y elige cuántas repeticiones simular. Cada cociente se arma con $m+n$ normales estándar (semilla 2026), y el histograma se dibuja bajo la densidad [(15.5)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-f) con el cuantil 95 % marcado. «Intercambiar m y n» muestra el inciso (a) del corolario en la lectura, y con $m=1$ aparece la relación con la $t$. Con $n\le2$ la media simulada no se estabiliza: la media exacta es infinita.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-lab-4

## La z de Fisher como transformación de la F

La $F$ tiene una cola derecha larga, sobre todo con pocos grados. Fisher, en un trabajo presentado en el Congreso Internacional de Matemáticos de Toronto en 1924, propuso tabular en su lugar medio logaritmo: el logaritmo convierte cocientes en diferencias y acerca la distribución a una normal.

**Definición 15.18** (z de Fisher). Si $F\sim F_{m,n}$, la distribución de $z=\frac12\log F$ se llama **z de Fisher** (*Fisher's z-distribution*) con $m$ y $n$ grados.

**Proposición 15.19** (densidad y momentos de la z). La densidad de $z$ es

$$
f_z(z)=\frac{2\,m^{m/2}n^{n/2}}{B\big(\frac m2,\frac n2\big)}\;\frac{e^{mz}}{\big(m\,e^{2z}+n\big)^{(m+n)/2}},\qquad z\in\mathbb R,\tag{15.6}
$$

y, con la **función digamma** (*digamma function*) $\psi=\Gamma'/\Gamma$ y su derivada $\psi'$,

$$
E(z)=\tfrac12\Big[\psi\big(\tfrac m2\big)-\log\tfrac m2-\psi\big(\tfrac n2\big)+\log\tfrac n2\Big],\qquad \operatorname{Var}(z)=\tfrac14\Big[\psi'\big(\tfrac m2\big)+\psi'\big(\tfrac n2\big)\Big].\tag{15.7}
$$

**Demostración · [Proposición 15.19](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-z).** La función $x\mapsto\frac12\log x$ es creciente de $(0,\infty)$ en $\mathbb R$, con inversa $x=e^{2z}$ y $dx/dz=2e^{2z}$. El cambio de variable monótono del cap. 6 da $f_z(z)=f_F(e^{2z})\,2e^{2z}$, y sustituyendo [(15.5)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-f) y multiplicando numerador y denominador por $n^{(m+n)/2}$ sale [(15.6)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-z). Para los momentos, $2z=\log U-\log m-\log V+\log n$, con $U$ y $V$ independientes. Si $U\sim\chi^2_m$, $E(U^s)=2^s\Gamma(\frac m2+s)/\Gamma(\frac m2)$ para $s>-\frac m2$ (es una integral gamma). Esa función de $s$ es la generatriz de momentos de $\log U$, porque $E(U^s)=E(e^{s\log U})$; su logaritmo, $s\log2+\log\Gamma(\frac m2+s)-\log\Gamma(\frac m2)$, es la generatriz de cumulantes, y sus derivadas en $0$ dan $E(\log U)=\log2+\psi(\frac m2)$ y $\operatorname{Var}(\log U)=\psi'(\frac m2)$. Restando y dividiendo por $2$ queda [(15.7)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-momentos-z); el $\log2$ se cancela. $\blacksquare$

∎

Como $\psi(x)=\log x-\frac1{2x}+O(x^{-2})$ y $\psi'(x)=\frac1x+O(x^{-2})$, las fórmulas exactas dan la aproximación de Fisher:

$$
z\;\approx\;N\Big(\tfrac12\big(\tfrac1n-\tfrac1m\big),\ \tfrac12\big(\tfrac1m+\tfrac1n\big)\Big).\tag{15.8}
$$

Con $m=3$ y $n=12$, la $F$ tiene asimetría $3{,}42$ y la $z$, $-0{,}68$: cinco veces menos, y de signo contrario (el tercer cumulante de $z$ es $\frac18[\psi''(\frac m2)-\psi''(\frac n2)]$, por la misma cuenta). Con $m=10$ y $n=30$ ya baja a $-0{,}28$. El cuantil 95 % exacto de $z$ es $\frac12\log3{,}4903=0{,}6250$, y la aproximación [(15.8)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-fisher-aprox) da $-0{,}125+1{,}6449\sqrt{0{,}2083}=0{,}6258$. Con $m=n$ la $z$ es exactamente simétrica, por el inciso (a) del [Corolario 15.16](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-f-props).

**Observación 15.20** (dos z de Fisher). No hay que confundirla con la **transformación z de Fisher del coeficiente de correlación** (*Fisher z-transformation*), $\frac12\log\frac{1+r}{1-r}$, que vuelve casi normal la distribución del coeficiente de correlación muestral. Las dos son de Fisher, las dos usan medio logaritmo, y la segunda es de Inferencia estadística.

*Diagrama: **El logaritmo endereza la F.** A la izquierda, la densidad de $F_{3,12}$, con la cola derecha larga (asimetría $3{,}42$). A la derecha, la densidad [(15.6)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-z) de $z=\frac12\log F$ con los mismos grados, mucho menos sesgada (asimetría $-0{,}68$), y la normal aproximada de Fisher, punteada, con media $-0{,}125$ y varianza $0{,}208$. Debajo, los dos cuantiles 95 %.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-9))

> **Laboratorio interactivo: La z de Fisher: cambia los grados y mira cómo ½ log F acerca a la normal una densidad sesgada**
>
> Mueve $m$ y $n$. Arriba, 20 000 cocientes $F$ simulados con su densidad; abajo, los mismos cocientes transformados con $\frac12\log$, con la densidad exacta de $z$ y la normal de Fisher punteada. La lectura compara la asimetría simulada de $F$ y de $z$, los momentos exactos [(15.7)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-momentos-z) con la aproximación [(15.8)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-fisher-aprox) y el cuantil 95 % exacto con el aproximado. Pon $m=n$ y mira la asimetría de $z$ irse a cero; con $m=3$ y $n=12$ baja de $3{,}4$ a $-0{,}7$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-lab-5

## Cómo se usan en la estimación y los contrastes: está en Inferencia estadística

Estas cuatro distribuciones son el idioma de la estadística clásica. Si $X_1,\dots,X_n$ son normales independientes con media $\mu$ y varianza $\sigma^2$, la media muestral y la varianza muestral son independientes, $(n-1)S^2/\sigma^2\sim\chi^2_{n-1}$, y $\sqrt n(\bar X-\mu)/S\sim t_{n-1}$; el cociente de dos varianzas muestrales de poblaciones normales es una $F$, y la tabla del análisis de la varianza termina en una $F$. La independencia y el $\chi^2_{n-1}$ se demuestran en el [cap. 16](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html), con las formas cuadráticas; cómo se construyen con eso intervalos de confianza y contrastes, y qué significan, es de [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html) y de [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html).

*Diagrama: **¿Qué distribución tiene este estadístico?** Un diagrama de flujo con cuatro preguntas en orden. ¿Es una suma de cuadrados de $k$ normales independientes de varianza uno? Entonces $\chi^2_k$, o $\chi^2_k(\delta)$ si las medias no son cero. ¿Es una normal estándar entre la raíz de una $\chi^2_k/k$ independiente? Entonces $t_k$. ¿Es un cociente de chi-cuadrado independientes divididas por sus grados? Entonces $F_{m,n}$, no central si el numerador lo es. ¿Es medio logaritmo de una $F$? Entonces la $z$ de Fisher, casi normal. Si nada aplica, hay que revisar la independencia y las varianzas, o simular.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#15-diagrama-10))

> **En la práctica.** **Las tablas que ya no se imprimen.** Durante medio siglo estas distribuciones vivieron en tablas al final de los libros, con los cuantiles 90 %, 95 % y 99 % para unos pocos grados. Hoy `scipy.stats` tiene `chi2`, `ncx2`, `t`, `nct`, `f` y `ncf`, cada una con `pdf`, `cdf`, `ppf` y `rvs`; R tiene `dchisq`, `qt`, `pf` y sus parientes, con el argumento `ncp` para las no centrales; la calculadora de probabilidad de GeoGebra y Wolfram Alpha las dibujan sin instalar nada. La chi-cuadrado decide cuándo un punto es anómalo con la distancia de Mahalanobis del [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html), porque esa distancia al cuadrado es $\chi^2_k$ en la normal; la prueba de consistencia de un filtro de Kalman compara la innovación normalizada al cuadrado con cuantiles de $\chi^2$. La $t$ está detrás de cada prueba A/B que compara dos medias con pocos datos, y la $F$, de cada tabla de análisis de la varianza de `statsmodels`. La no central es la que se usa para calcular cuántos datos hacen falta para detectar un efecto.

## Ejercicios

**Ejercicio 15.1** ★☆☆. Demuestra que el cuantil 95 % de $\chi^2_2$ es $2\log20$ y calcúlalo.

**Pista.** $\chi^2_2=\text{Exp}(1/2)$.

**Solución.** $P(Q>c)=e^{-c/2}=0{,}05$ da $c=2\log20=5{,}9915$, el valor de las tablas.

**Ejercicio 15.2** ★☆☆. Si $U\sim\chi^2_5$ y $V\sim\chi^2_7$ son independientes, ¿qué distribución tienen $U+V$ y $\frac{U/5}{V/7}$? Da la media y la varianza de $U+V$.

**Pista.** Usa el [Corolario 15.4](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-aditiva) y la definición de la $F$.

**Solución.** $U+V\sim\chi^2_{12}$, con media $12$ y varianza $24$; $\frac{U/5}{V/7}\sim F_{5,7}$.

**Ejercicio 15.3** ★★☆. Demuestra que si $V\sim\chi^2_k$ con $k>2$, entonces $E(1/V)=\frac1{k-2}$, y deduce que $\operatorname{Var}(T)=\frac k{k-2}$ para $T\sim t_k$.

**Pista.** Escribe $E(1/V)$ como una integral gamma con forma $k/2-1$.

**Solución.** $E(1/V)=\frac{1}{2^{k/2}\Gamma(k/2)}\int_0^\infty v^{k/2-2}e^{-v/2}\,dv=\frac{2^{k/2-1}\Gamma(k/2-1)}{2^{k/2}\Gamma(k/2)}=\frac{1}{2(k/2-1)}=\frac1{k-2}$. Como $E(T)=0$ y $Z$ es independiente de $V$, $\operatorname{Var}(T)=E(Z^2)\,E(k/V)=\frac k{k-2}$.

**Ejercicio 15.4** ★★☆. Demuestra que $\chi^2_k/k$ converge en probabilidad a $1$ cuando $k\to\infty$ y explica con eso, sin densidades, por qué la $t_k$ se parece a la normal.

**Pista.** Chebyshev con $\operatorname{Var}(\chi^2_k/k)=2/k$.

**Solución.** $P(|V/k-1|>\varepsilon)\le\frac{2/k}{\varepsilon^2}\to0$ por Chebyshev ([cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)). Entonces el denominador $\sqrt{V/k}$ de $T$ se acerca a $1$ y $T$ se parece a $Z$. Formalizar el paso «el cociente converge en distribución» es el lema de Slutsky, de [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html).

**Ejercicio 15.5** ★★☆. Comprueba con [(15.5)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-f) y [(15.4)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-t) que la densidad de $T^2$, con $T\sim t_k$, es la de $F_{1,k}$.

**Pista.** Para $y>0$, $f_{T^2}(y)=\frac{1}{\sqrt y}f_T(\sqrt y)$ por la simetría de $f_T$.

**Solución.** $f_{T^2}(y)=\frac{1}{\sqrt y}\frac{\Gamma(\frac{k+1}2)}{\sqrt{k\pi}\Gamma(\frac k2)}(1+y/k)^{-(k+1)/2}$. Con $m=1$, [(15.5)](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#eq:prob15-densidad-f) es $\frac{k^{-1/2}}{B(\frac12,\frac k2)}y^{-1/2}(1+y/k)^{-(k+1)/2}$, y $B(\frac12,\frac k2)=\sqrt\pi\,\Gamma(\frac k2)/\Gamma(\frac{k+1}2)$: son la misma función.

**Ejercicio 15.6** ★★★. Demuestra que $E|T|^r<\infty$ para $T\sim t_k$ si y solo si $0\le r<k$.

**Pista.** $|T|^r=k^{r/2}|Z|^rV^{-r/2}$ con $Z$ y $V$ independientes; mira el comportamiento de $v^{k/2-r/2-1}$ cerca de $0$.

**Solución.** Por la independencia, $E|T|^r=k^{r/2}E|Z|^r\,E(V^{-r/2})$, y $E|Z|^r$ es finita para todo $r\ge0$. $E(V^{-r/2})=\frac{1}{2^{k/2}\Gamma(k/2)}\int_0^\infty v^{(k-r)/2-1}e^{-v/2}\,dv$: cerca de infinito converge siempre por la exponencial, y cerca de $0$ converge si y solo si $(k-r)/2>0$, es decir, $r<k$. Para $r<k$ vale $2^{-r/2}\Gamma(\frac{k-r}2)/\Gamma(\frac k2)$.

**Ejercicio 15.7** ★★★. Sea $X\sim N_k(\mu,\sigma^2I)$. ¿Qué distribución tiene $\|X\|^2/\sigma^2$? Úsalo para calcular $E\|X\|^2$ y $\operatorname{Var}\|X\|^2$.

**Pista.** $X/\sigma\sim N_k(\mu/\sigma,I)$.

**Solución.** $\|X\|^2/\sigma^2=\|X/\sigma\|^2\sim\chi^2_k(\delta)$ con $\delta=\|\mu\|^2/\sigma^2$. Por el [Teorema 15.9](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html#prob15-ncx2), $E\|X\|^2=\sigma^2(k+\delta)=k\sigma^2+\|\mu\|^2$ y $\operatorname{Var}\|X\|^2=\sigma^4(2k+4\delta)=2k\sigma^4+4\sigma^2\|\mu\|^2$.

**Ejercicio 15.8** ★★☆. Con los datos de la cartera, verifica que $\operatorname{Var}(Q)=34$ para $Q=Z_1^2+\cdots+Z_{12}^2$, con $Z_i$ los totales mensuales estandarizados. ¿Qué varianza tendría con montos exponenciales de la misma media?

**Pista.** $\operatorname{Var}(Z^2)=2+\kappa_4/\kappa_2^2$ y $\kappa_r=\lambda E(X^r)$. Para la exponencial de media $1500$, $E(X^r)=r!\,1500^r$.

**Solución.** Con la gamma, $\kappa_4/\kappa_2^2=\frac{4\cdot120\cdot750^4}{(4\cdot6\cdot750^2)^2}=\frac{120}{144}=0{,}8333$, $\operatorname{Var}(Z^2)=2{,}8333$ y $\operatorname{Var}(Q)=12\cdot2{,}8333=34$. Con la exponencial, $\kappa_4/\kappa_2^2=\frac{24}{4\cdot2^2}=1{,}5$, $\operatorname{Var}(Z^2)=3{,}5$ y $\operatorname{Var}(Q)=42$: montos con cola más pesada alejan más a $Q$ de la $\chi^2_{12}$, que tendría $24$.

## Con la IA

### Prompt para la IA: Deduce conmigo una densidad

```
Quiero deducir paso a paso la densidad de la F de Snedecor a partir de dos chi-cuadrado independientes. No me des la respuesta: pregúntame qué fórmula uso para la densidad de un cociente, déjame escribir la integral y revísame cada paso, señalando el primer error que encuentres y por qué es un error.
```

### Prompt para la IA: Ponme a prueba con estadísticos

```
Dame cinco estadísticos construidos con normales (sumas de cuadrados, cocientes, logaritmos), algunos con una trampa, como falta de independencia o varianzas distintas. Para cada uno pregúntame qué distribución tiene y con cuántos grados; si me equivoco, dime qué hipótesis falla.
```

## La idea clave

Sumar los cuadrados de $k$ normales estándar independientes da la $\chi^2_k$, que es la $\text{Gamma}(k/2,1/2)$; si las normales tienen medias, la suma es una no central que solo depende de $\delta=\sum\mu_i^2$ y es una mezcla de chi-cuadrado con pesos de Poisson. Una normal entre la raíz de una chi-cuadrado independiente sobre sus grados es la $t$, con colas de potencia que se adelgazan hasta la normal; un cociente de chi-cuadrado sobre sus grados es la $F$, y medio logaritmo de la $F$ es la $z$ de Fisher, mucho más cercana a la normal. Todas las densidades salen de la generatriz, del condicionamiento y del cambio de variable, y todas piden normalidad e independencia: la cartera muestra que sin ellas la cola es la primera en fallar. **Chi-cuadrado, t y F se arman con normales independientes: sumas de cuadrados y cocientes.**

## Pruébate

### Pruébate

- **¿Qué distribución de la familia gamma es $\chi^2_k$?**
  Respuesta: La $\text{Gamma}(k/2,1/2)$: forma $k/2$ y tasa $1/2$.
- **¿Cuánto valen la media y la varianza de $\chi^2_k(\delta)$?**
  Respuesta: $k+\delta$ y $2k+4\delta$.
- **¿Por qué la no central depende solo de $\delta=\sum\mu_i^2$?**
  Respuesta: Porque una rotación lleva el vector de medias al primer eje sin cambiar la norma de $X$ ni la normal estándar.
- **¿Qué es la $t$ con un grado de libertad?**
  Respuesta: La Cauchy estándar, que no tiene media.
- **Si $T\sim t_k$, ¿qué distribución tiene $T^2$?**
  Respuesta: $F_{1,k}$.
- **¿Por qué se usa $\frac12\log F$ en lugar de $F$?**
  Respuesta: Porque es casi normal, con media $\frac12(\frac1n-\frac1m)$ y varianza $\frac12(\frac1m+\frac1n)$, mientras que $F$ es muy sesgada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distribución t no central y en qué se diferencia de la F no central?
   Pista: busca «noncentral t-distribution».
2. ¿Qué es la distribución de Wishart y por qué se llama la chi-cuadrado de las matrices?
   Pista: busca «Wishart distribution sample covariance».
3. ¿Cómo calculaban las tablas de la t antes de las computadoras?
   Pista: busca «history of Student's t tables Fisher».
4. ¿Qué es la distribución de Hotelling y cómo se relaciona con la F?
   Pista: busca «Hotelling's T-squared distribution».
5. ¿Por qué la prueba chi-cuadrado de Pearson para tablas de conteo usa una chi-cuadrado si los conteos no son normales?
   Pista: busca «Pearson chi-squared test asymptotic distribution».

## Para saber más

### Para saber más

- [Chi-squared distribution](https://en.wikipedia.org/wiki/Chi-squared_distribution) · propiedades, historia y relaciones con otras distribuciones, en inglés
- [Noncentral chi-squared distribution](https://en.wikipedia.org/wiki/Noncentral_chi-squared_distribution) · la mezcla de Poisson y las distintas convenciones del parámetro, en inglés
- [Student's t-distribution](https://en.wikipedia.org/wiki/Student%27s_t-distribution) · la densidad, sus momentos y la historia de Gosset, en inglés
- [F-distribution](https://en.wikipedia.org/wiki/F-distribution) · la F central, su relación con la beta y con la t, en inglés
- [Fisher's z-distribution](https://en.wikipedia.org/wiki/Fisher%27s_z-distribution) · la distribución de ½ log F y el trabajo de Fisher de 1924, en inglés
- [scipy.stats.ncx2](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ncx2.html) · la chi-cuadrado no central en SciPy, con su parámetro nc, en inglés
- [The t distribution en R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/TDist.html) · dt, pt, qt y rt, con el argumento ncp, en inglés
- [William Sealy Gosset en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Gosset/) · biografía de «Student», en inglés
