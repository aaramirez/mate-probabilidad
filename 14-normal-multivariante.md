---
titulo: "La distribución normal multivariante"
curso: "Probabilidad"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La distribución normal multivariante

*La estatura y el peso de una persona, el número de reclamos y el monto total de una cartera, la posición y la velocidad de un auto que sigue un GPS: son vectores, no números sueltos, y sus componentes se mueven juntas. La **normal multivariante** es el modelo de esos vectores, y tiene una propiedad que ninguna otra familia tiene en el mismo grado: todo se calcula con un vector de medias y una matriz de covarianzas. Sus nubes de puntos son elipses que se leen con los valores propios, sus transformaciones lineales siguen siendo normales, la falta de correlación ya es independencia y condicionar es una regresión lineal, con una varianza que se calcula con el **complemento de Schur**. Este capítulo lo demuestra todo y termina con las correlaciones parcial y múltiple.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html.

El material de Matemática está en proceso de curado: puede tener errores.

La normal de una variable, $N(\mu,\sigma^2)$, está en el [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html), y el [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) explicó por qué aparece tanto: es el límite de las sumas. Con vectores pasa lo mismo, porque una suma de muchos vectores aleatorios independientes se parece a una normal multivariante. Aquí se usan la densidad conjunta y la independencia del [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html), el cambio de variable con el jacobiano del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) y la covarianza y la esperanza condicional del [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html). Del álgebra lineal se usan los [valores propios](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html) y el [teorema espectral](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html).

## Definición por combinaciones lineales y la densidad con la matriz de covarianzas

> **Imagínalo así.** Una nube de mosquitos en una tarde sin viento. Si la miras de frente, de lado o desde arriba, su sombra en cualquier pared siempre tiene la misma forma: más densa al centro y cada vez más rala hacia afuera, como una campana. Un vector normal es una nube así: lo proyectes en la dirección que lo proyectes, la sombra es una normal de una variable.

**Definición 14.1** (vector normal). Un vector aleatorio $X=(X_1,\dots,X_n)^\top$ es **normal multivariante** (*multivariate normal*) si para todo $a\in\mathbb R^n$ la combinación lineal $a^\top X=a_1X_1+\dots+a_nX_n$ tiene distribución normal, admitiendo como normal la degenerada $N(c,0)$, que vale $c$ con probabilidad 1.

La definición no menciona densidades, y eso permite incluir los vectores que viven en un plano o una recta, como $(X_1,2X_1)$. Con $a=e_i$ cada componente es normal, así que existen las medias $\mu_i=E(X_i)$ y la **matriz de covarianzas** (*covariance matrix*) $\Sigma=(\operatorname{Cov}(X_i,X_j))_{ij}$, que es simétrica y semidefinida positiva, porque $a^\top\Sigma a=\operatorname{Var}(a^\top X)\ge0$ ([cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html)).

**Proposición 14.2** (la ley queda determinada por μ y Σ). Si $X$ es normal multivariante con media $\mu$ y covarianzas $\Sigma$, entonces $a^\top X\sim N(a^\top\mu,\ a^\top\Sigma a)$ para todo $a$, y su generatriz de momentos es

$$
M_X(t)=E\bigl(e^{t^\top X}\bigr)=\exp\Bigl(t^\top\mu+\tfrac12\,t^\top\Sigma t\Bigr),\qquad t\in\mathbb R^n.\tag{14.1}
$$

En consecuencia, dos vectores normales con la misma $\mu$ y la misma $\Sigma$ tienen la misma distribución. Se escribe $X\sim N_n(\mu,\Sigma)$.

**Demostración · [Proposición 14.2](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-generatriz).** $a^\top X$ es normal por definición, y su media y su varianza son $a^\top\mu$ y $a^\top\Sigma a$ por la linealidad de la esperanza y la fórmula $\operatorname{Var}(a^\top X)=a^\top\Sigma a$ del [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html). Con $a=t$, la variable $Y=t^\top X$ es $N(t^\top\mu,\,t^\top\Sigma t)$, y la generatriz de una normal de una variable evaluada en $1$ es $E(e^{Y})=\exp\bigl(E(Y)+\tfrac12\operatorname{Var}(Y)\bigr)$ ([cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html)), que es [(14.1)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-mgf). La última afirmación es la unicidad de la generatriz de momentos en varias variables: si dos vectores tienen la misma generatriz, finita en un entorno del origen, tienen la misma distribución. Es la versión vectorial de la unicidad que enuncia el [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), y se demuestra con la función característica en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html). $\blacksquare$

∎

Falta ver que para todo $\mu$ y toda $\Sigma$ semidefinida positiva hay un vector normal con esos parámetros. La construcción es la que usan las computadoras para simularlo.

**Teorema 14.3** (construcción a partir de normales independientes). Sean $Z_1,\dots,Z_k$ independientes $N(0,1)$, $Z=(Z_1,\dots,Z_k)^\top$, $A$ una matriz $n\times k$ y $\mu\in\mathbb R^n$. Entonces $X=\mu+AZ\sim N_n(\mu,AA^\top)$. Como toda $\Sigma$ simétrica semidefinida positiva se escribe $\Sigma=AA^\top$ (por ejemplo con $A=Q\Lambda^{1/2}$, si $\Sigma=Q\Lambda Q^\top$ es su descomposición espectral), existe $N_n(\mu,\Sigma)$ para todos esos $\mu$ y $\Sigma$.

**Demostración · [Teorema 14.3](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-construccion).** Para $a\in\mathbb R^n$, $a^\top X=a^\top\mu+(A^\top a)^\top Z=a^\top\mu+\sum_{j}b_jZ_j$ con $b=A^\top a$. Una suma de normales independientes es normal ([cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)), con varianza $\sum b_j^2=\|A^\top a\|^2=a^\top AA^\top a$; si $b=0$ es la constante $a^\top\mu$. Así cada combinación lineal es normal y $X$ es normal multivariante. Su media es $\mu$ y su matriz de covarianzas es $E\bigl(AZZ^\top A^\top\bigr)=AIA^\top=AA^\top$. Por el teorema espectral, $\Sigma=Q\Lambda Q^\top$ con $Q$ ortogonal y $\Lambda$ diagonal con entradas $\lambda_i\ge0$; con $A=Q\Lambda^{1/2}$ queda $AA^\top=Q\Lambda Q^\top=\Sigma$. $\blacksquare$

∎

*Diagrama: **Tres caras del vector normal.** Tres cajas unidas por flechas de ida y vuelta. Arriba, la definición: toda combinación $a^\top X$ es normal. Abajo a la izquierda, la construcción: $X=\mu+AZ$ con $Z$ normales estándar independientes y $AA^\top=\Sigma$. Abajo a la derecha, la generatriz $\exp(t^\top\mu+\tfrac12t^\top\Sigma t)$. Cada flecha lleva su argumento: suma de normales independientes; varianza $a^\top\Sigma a$; unicidad de la generatriz. Una cuarta caja, unida solo cuando $\Sigma$ es invertible, con la densidad.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-1))

Cuando $\Sigma$ es invertible, el vector tiene densidad, y su fórmula es la versión matricial de la campana.

**Teorema 14.4** (densidad de la normal multivariante). Si $X\sim N_n(\mu,\Sigma)$ con $\Sigma$ definida positiva, $X$ tiene densidad

$$
f_X(x)=\frac{1}{(2\pi)^{n/2}(\det\Sigma)^{1/2}}\exp\Bigl(-\tfrac12\,(x-\mu)^\top\Sigma^{-1}(x-\mu)\Bigr),\qquad x\in\mathbb R^n.\tag{14.2}
$$

La idea: se escribe $X=\mu+AZ$ con $A$ invertible y se cambia de variable; el jacobiano aporta $1/|\det A|=(\det\Sigma)^{-1/2}$ y el exponente $z^\top z$ se convierte en la forma cuadrática con $\Sigma^{-1}$.

**Demostración · [Teorema 14.4](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-densidad).** Sea $A=Q\Lambda^{1/2}$ como en el [Teorema 14.3](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-construccion); como $\Sigma$ es definida positiva, todos los $\lambda_i>0$ y $A$ es invertible, con $(\det A)^2=\det(AA^\top)=\det\Sigma$. Por la proposición anterior, $X$ tiene la misma distribución que $\mu+AZ$ con $Z\sim N_n(0,I)$, cuya densidad, por la independencia, es el producto $f_Z(z)=\prod_i\frac{1}{\sqrt{2\pi}}e^{-z_i^2/2}=(2\pi)^{-n/2}e^{-z^\top z/2}$. La función $g(z)=\mu+Az$ es una biyección afín de $\mathbb R^n$ con inversa $z=A^{-1}(x-\mu)$ y jacobiano de la inversa $\det A^{-1}$. Por el cambio de variable del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html),

$$
f_X(x)=f_Z\bigl(A^{-1}(x-\mu)\bigr)\,|\det A^{-1}|=\frac{1}{(2\pi)^{n/2}(\det\Sigma)^{1/2}}\exp\Bigl(-\tfrac12(x-\mu)^\top(A^{-1})^\top A^{-1}(x-\mu)\Bigr),
$$

y $(A^{-1})^\top A^{-1}=(AA^\top)^{-1}=\Sigma^{-1}$. $\blacksquare$

∎

Si $\Sigma$ es singular, $X$ no tiene densidad: vive en el subespacio afín $\mu+\operatorname{Im}\Sigma$, de medida cero. Por ejemplo, si $X_1\sim N(0,1)$ y $X_2=2X_1$, el vector está sobre la recta $x_2=2x_1$, y $\Sigma=\begin{pmatrix}1&2\\2&4\end{pmatrix}$ tiene determinante cero.

**Ejemplo 14.5** (la normal bivariada). Con $n=2$, $\Sigma=\begin{pmatrix}\sigma_1^2&\rho\sigma_1\sigma_2\\\rho\sigma_1\sigma_2&\sigma_2^2\end{pmatrix}$, $\det\Sigma=\sigma_1^2\sigma_2^2(1-\rho^2)$, que es positivo si y solo si $|\rho|<1$. Con $u_i=(x_i-\mu_i)/\sigma_i$, la densidad [(14.2)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-densidad) queda

$$
f(x_1,x_2)=\frac{1}{2\pi\sigma_1\sigma_2\sqrt{1-\rho^2}}\exp\Bigl(-\frac{u_1^2-2\rho u_1u_2+u_2^2}{2(1-\rho^2)}\Bigr).\tag{14.3}
$$

Con $\rho=\pm1$ la masa se concentra en una recta y no hay densidad.

**Observación 14.6** (La cartera). Sea $M$ el número de reclamos de un año y $T$ el monto total del año. Cada mes aporta un vector $(N_i,S_i)$ con $E(N_i)=4$, $\operatorname{Var}(N_i)=4$, $E(S_i)=6000$, $\operatorname{Var}(S_i)=13\,500\,000$ ([cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)) y, por la covarianza total del [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html), $\operatorname{Cov}(N_i,S_i)=\operatorname{Cov}\bigl(N_i,E(S_i\mid N_i)\bigr)=\operatorname{Cov}(N_i,1500N_i)=6000$. Si los meses son independientes, $(M,T)=\sum_{i=1}^{12}(N_i,S_i)$ tiene

$$
\mu=\begin{pmatrix}48\\72\,000\end{pmatrix},\qquad \Sigma=\begin{pmatrix}48&72\,000\\72\,000&162\,000\,000\end{pmatrix},\qquad \rho=\frac{72\,000}{\sqrt{48\cdot162\,000\,000}}=\sqrt{2/3}=0{,}8165,
$$

y por la versión vectorial del TCL ([cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html)) es aproximadamente $N_2(\mu,\Sigma)$. Que $\rho^2=2/3$ no es casualidad: son los dos tercios de la varianza del total que, según el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html), vienen del número de reclamos.

## Las elipses de igual densidad y los valores propios de la covarianza

La densidad [(14.2)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-densidad) depende de $x$ solo a través de la forma cuadrática del exponente. Su raíz es una distancia que mide en desviaciones y tiene en cuenta la correlación.

**Definición 14.7** (distancia de Mahalanobis). Para $\Sigma$ definida positiva, la **distancia de Mahalanobis** (*Mahalanobis distance*) de $x$ a $\mu$ es $d_\Sigma(x,\mu)=\sqrt{(x-\mu)^\top\Sigma^{-1}(x-\mu)}$. Los conjuntos de nivel de la densidad son los **elipsoides** $\{x:\ d_\Sigma(x,\mu)=c\}$.

La propuso Prasanta Chandra Mahalanobis en 1936. Con $\Sigma=\sigma^2I$ es la distancia euclidiana dividida por $\sigma$; con correlación, un punto en la dirección en que la nube es angosta está más lejos que uno a la misma distancia euclidiana en la dirección en que es ancha.

**Teorema 14.8** (ejes de las elipses). Sea $\Sigma=Q\Lambda Q^\top$ con $Q=(q_1\cdots q_n)$ ortogonal y $\Lambda=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$, $\lambda_i>0$. El elipsoide $\{x:\ (x-\mu)^\top\Sigma^{-1}(x-\mu)=c^2\}$ tiene centro $\mu$, ejes en las direcciones de los vectores propios $q_i$ y semiejes $c\sqrt{\lambda_i}$.

**Demostración · [Teorema 14.8](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-elipses).** $\Sigma^{-1}=Q\Lambda^{-1}Q^\top$. Con las coordenadas $y=Q^\top(x-\mu)$, que son las de $x-\mu$ en la base ortonormal $q_1,\dots,q_n$, la forma cuadrática es $(x-\mu)^\top Q\Lambda^{-1}Q^\top(x-\mu)=y^\top\Lambda^{-1}y=\sum_i y_i^2/\lambda_i$. La ecuación $\sum_iy_i^2/\lambda_i=c^2$ es la de un elipsoide centrado en el origen de las coordenadas $y$, con semieje $c\sqrt{\lambda_i}$ sobre el eje $i$, que en las coordenadas originales es la recta $\mu+tq_i$. $\blacksquare$

∎

¿Cuánta probabilidad encierra cada elipse? En el plano la respuesta es explícita.

**Proposición 14.9** (probabilidad dentro de una elipse). Si $X\sim N_2(\mu,\Sigma)$ con $\Sigma$ invertible, $P\bigl(d_\Sigma(X,\mu)\le c\bigr)=1-e^{-c^2/2}$.

**Demostración · [Proposición 14.9](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-prob-elipse).** Con $Z=A^{-1}(X-\mu)\sim N_2(0,I)$ como en la demostración de la densidad, $d_\Sigma(X,\mu)^2=Z^\top Z=Z_1^2+Z_2^2$. En coordenadas polares,

$$
P(Z_1^2+Z_2^2\le c^2)=\int_0^{2\pi}\!\!\int_0^c\frac{1}{2\pi}e^{-r^2/2}\,r\,dr\,d\theta=\Bigl[-e^{-r^2/2}\Bigr]_0^c=1-e^{-c^2/2}.\ \blacksquare
$$

∎

Así la elipse del $50\,\%$ tiene $c=1{,}177$, la del $90\,\%$ $c=2{,}146$ y la del $95\,\%$ $c^2=-2\log0{,}05=5{,}991$. En dimensión $n$, $d_\Sigma(X,\mu)^2=Z_1^2+\dots+Z_n^2$ es una chi-cuadrado con $n$ grados de libertad, que el [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html) deduce.

**Ejemplo 14.10** (una covarianza con ejes a 45°). Sea $\Sigma=\begin{pmatrix}2&1\\1&2\end{pmatrix}$. Sus valores propios son $3$ y $1$, con vectores propios $(1,1)/\sqrt2$ y $(1,-1)/\sqrt2$. La elipse del $95\,\%$ tiene semiejes $\sqrt{5{,}991\cdot3}=4{,}24$ en la diagonal y $\sqrt{5{,}991}=2{,}45$ en la antidiagonal. Los puntos $(2,2)$ y $(2,-2)$ están a la misma distancia euclidiana del origen, pero a distancias de Mahalanobis $\sqrt{8/3}=1{,}63$ y $\sqrt8=2{,}83$: el segundo va contra la correlación.

*Diagrama: **Las elipses y los valores propios.** Tres elipses concéntricas de la normal con $\Sigma=\begin{pmatrix}2&1\\1&2\end{pmatrix}$, las del $50\,\%$, $90\,\%$ y $95\,\%$, inclinadas a 45°. Sobre la mayor, los dos ejes: el largo en la dirección $(1,1)$, de semieje $c\sqrt3$, y el corto en la dirección $(1,-1)$, de semieje $c\cdot1$. Los puntos $(2,2)$ y $(2,-2)$ marcados, con su distancia de Mahalanobis.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-2))

*Diagrama: **Cómo mueve ρ las elipses.** Cinco paneles con $\sigma_1=\sigma_2=1$ y $\rho=-0{,}8$, $-0{,}4$, $0$, $0{,}4$ y $0{,}8$: la elipse del $90\,\%$ pasa de una franja angosta a lo largo de la antidiagonal a un círculo y a una franja a lo largo de la diagonal. Debajo de cada panel, los valores propios $1\pm\rho$: el área de la elipse es proporcional a $\sqrt{(1-\rho)(1+\rho)}$ y se achica cuando $|\rho|$ crece.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-3))

> **Laboratorio interactivo: La normal bivariada: mueve las varianzas y ρ y mira las elipses de nivel girar y estirarse**
>
> Mueve $\sigma_1$, $\sigma_2$ y $\rho$. Se dibujan las elipses del $50\,\%$, $90\,\%$ y $99\,\%$, los ejes de los valores propios y una nube de 2000 puntos simulados con semilla 2026 (con «Otra semilla» se cambia). La lectura da los valores propios, el ángulo del eje mayor y la proporción de puntos dentro de cada elipse frente a $1-e^{-c^2/2}$.
>
> Con σ₁ = σ₂ los ejes quedan a 45° para cualquier ρ ≠ 0; con ρ = 0 quedan sobre los ejes de coordenadas. Mira cómo el eje corto se achica cuando |ρ| se acerca a 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-lab-1

## Transformaciones lineales de un vector normal

**Teorema 14.11** (transformaciones lineales). Si $X\sim N_n(\mu,\Sigma)$, $B$ es una matriz $m\times n$ y $b\in\mathbb R^m$, entonces $Y=BX+b\sim N_m(B\mu+b,\ B\Sigma B^\top)$.

**Demostración · [Teorema 14.11](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-lineal).** Para $a\in\mathbb R^m$, $a^\top Y=(B^\top a)^\top X+a^\top b$ es una combinación lineal de las componentes de $X$ más una constante, luego normal. Así $Y$ es normal multivariante. Su media es $BE(X)+b=B\mu+b$ y su matriz de covarianzas es $E\bigl(B(X-\mu)(X-\mu)^\top B^\top\bigr)=B\Sigma B^\top$. Por la [Proposición 14.2](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-generatriz), eso determina su distribución. $\blacksquare$

∎

Tres casos se usan todo el tiempo. Con $B$ la matriz que elige unas coordenadas, sale que **las marginales de un vector normal son normales**, con las medias y las covarianzas de esas coordenadas. Con $B=(1\ 1)$, sale que $X_1+X_2\sim N(\mu_1+\mu_2,\ \sigma_1^2+\sigma_2^2+2\sigma_{12})$, sin pedir independencia. Y con $B=\Sigma^{-1/2}=Q\Lambda^{-1/2}Q^\top$, sale que $\Sigma^{-1/2}(X-\mu)\sim N_n(0,I)$: es el **blanqueo** (*whitening*), que convierte una nube elíptica en una redonda.

*Diagrama: **Una matriz convierte la nube redonda en una elipse.** A la izquierda, la nube de $Z\sim N_2(0,I)$ con su círculo del $90\,\%$ y dos flechas unitarias $e_1$, $e_2$. En el centro, una flecha con la matriz $A=\begin{pmatrix}1{,}5&0\\0{,}8&0{,}6\end{pmatrix}$. A la derecha, la nube de $AZ$ con su elipse y las imágenes $Ae_1$, $Ae_2$, que son las columnas de $A$. Debajo, $AA^\top=\begin{pmatrix}2{,}25&1{,}2\\1{,}2&1\end{pmatrix}$: distintas $A$ con el mismo $AA^\top$ dan la misma nube.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-4))

> **Laboratorio interactivo: Transforma la normal: aplica una matriz A a una nube normal estándar y mira la nube nueva y su covarianza AAᵀ**
>
> Mueve las cuatro entradas de $A$. A la izquierda, 1500 puntos de $Z\sim N_2(0,I)$ con semilla 2026; a la derecha, los mismos puntos transformados, $AZ$, con la elipse del $90\,\%$ de $N_2(0,AA^\top)$. La lectura compara $AA^\top$ con la covarianza muestral de la nube nueva y avisa cuando $\det A=0$: la nube cae sobre una recta y no tiene densidad.
>
> Los puntos con z₁ > 0 van en azul y los demás en naranja, para que se vea adónde manda A cada mitad. Una rotación cambia los colores de lugar pero no la nube.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-lab-3

**Ejemplo 14.12** (lo que el número de reclamos no explica). En la cartera, sea $W=T-1500M$, el monto total menos lo que se espera por el número de reclamos. Con $B=(-1500\ \ 1)$,

$$
\begin{aligned}
E(W)&=72\,000-1500\cdot48=0,\\
\operatorname{Var}(W)&=162\,000\,000-2\cdot1500\cdot72\,000+1500^2\cdot48=54\,000\,000,
\end{aligned}
$$

y $\operatorname{Cov}(M,W)=72\,000-1500\cdot48=0$. Bajo la aproximación normal, $W\sim N(0;\,54\,000\,000)$, con desviación $7348$ dólares. El número $54\,000\,000$ va a reaparecer como varianza condicional.

## En la normal, no correlacionadas implica independientes, demostrado

En general, covarianza cero no implica independencia ([cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html)). En un vector normal sí.

**Teorema 14.13** (no correlación e independencia). Sea $X=(X_{(1)},X_{(2)})$ un vector normal partido en dos bloques, con $\Sigma=\begin{pmatrix}\Sigma_{11}&\Sigma_{12}\\\Sigma_{21}&\Sigma_{22}\end{pmatrix}$. Si $\Sigma_{12}=0$, entonces $X_{(1)}$ y $X_{(2)}$ son independientes.

La idea: con $\Sigma$ diagonal por bloques, la forma cuadrática del exponente se parte en una suma y la densidad se factoriza.

**Demostración · [Teorema 14.13](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-no-corr).** Supón primero $\Sigma$ invertible. Entonces $\Sigma_{11}$ y $\Sigma_{22}$ son invertibles, $\Sigma^{-1}=\begin{pmatrix}\Sigma_{11}^{-1}&0\\0&\Sigma_{22}^{-1}\end{pmatrix}$ y $\det\Sigma=\det\Sigma_{11}\det\Sigma_{22}$. Con $x=(x_{(1)},x_{(2)})$,

$$
(x-\mu)^\top\Sigma^{-1}(x-\mu)=(x_{(1)}-\mu_{(1)})^\top\Sigma_{11}^{-1}(x_{(1)}-\mu_{(1)})+(x_{(2)}-\mu_{(2)})^\top\Sigma_{22}^{-1}(x_{(2)}-\mu_{(2)}),
$$

y la densidad [(14.2)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-densidad) es el producto de la densidad de $N(\mu_{(1)},\Sigma_{11})$ en $x_{(1)}$ por la de $N(\mu_{(2)},\Sigma_{22})$ en $x_{(2)}$. Una densidad conjunta que se factoriza en una función de $x_{(1)}$ por una de $x_{(2)}$ es la de dos bloques independientes ([cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html)). En el caso singular se usa la generatriz: $t^\top\Sigma t=t_{(1)}^\top\Sigma_{11}t_{(1)}+t_{(2)}^\top\Sigma_{22}t_{(2)}$, así que $M_X(t)=M_{X_{(1)}}(t_{(1)})\,M_{X_{(2)}}(t_{(2)})$, que es la generatriz de un par de bloques independientes con esas marginales; por la unicidad, $X$ tiene esa distribución. $\blacksquare$

∎

La hipótesis importante es que el **vector** sea normal. Que cada componente lo sea no basta.

**Ejemplo 14.14** (marginales normales, correlación cero y dependencia total). Sea $X\sim N(0,1)$ y $S$ independiente de $X$, con $P(S=1)=P(S=-1)=1/2$. Sea $Y=SX$. Por la simetría de la normal, $P(Y\le y)=\tfrac12P(X\le y)+\tfrac12P(-X\le y)=\Phi(y)$: $Y\sim N(0,1)$. Además $\operatorname{Cov}(X,Y)=E(SX^2)=E(S)E(X^2)=0$. Pero $|Y|=|X|$: conocer $X$ deja dos valores posibles para $Y$, así que no son independientes (por ejemplo, $P(|X|\le1,\ |Y|>1)=0\ne P(|X|\le1)P(|Y|>1)$). El vector $(X,Y)$ no es normal: $X+Y=(1+S)X$ vale $0$ con probabilidad $1/2$, y una normal no degenerada no tiene átomos.

*Diagrama: **Correlación cero con y sin normalidad conjunta.** Dos nubes de 700 puntos. A la izquierda, una normal bivariada con $\rho=0$: una nube redonda, con el histograma de $X$ encima y la densidad normal. A la derecha, $(X,SX)$: los puntos están todos sobre las dos diagonales $y=x$ e $y=-x$, formando una equis, y su histograma de $X$ es el mismo; el de $Y$ también, por simetría. En las dos la correlación es cero; solo en la de la izquierda hay independencia.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-5))

> **Laboratorio interactivo: No correlacionadas, ¿independientes? Compara una normal bivariada con ρ = 0 y un par (X, S·X) con signo S al azar: marginales normales, correlación cero y dependencia total**
>
> Elige el par: la normal bivariada con $\rho=0$ o $(X,SX)$. Se simulan 3000 pares con semilla 2026 y se dibujan la nube y los dos histogramas marginales con la densidad normal encima. La lectura da la correlación muestral de $X$ e $Y$, la de $X^2$ e $Y^2$, que delata la dependencia, y la proporción de veces en que $X+Y=0$.
>
> Los dos histogramas marginales son normales en los dos casos, y la correlación muestral es casi cero en los dos. Mira la nube.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-lab-4

**Observación 14.15** (La cartera: independencia aproximada). En el ejemplo anterior de la cartera, $M$ y $W=T-1500M$ tienen covarianza cero. Bajo la aproximación normal, el teorema dice que son independientes. En el modelo exacto no lo son: dado $M=m$, $W$ es una suma de $m$ montos centrados, con varianza $m\cdot1\,125\,000$, que crece con $m$. La normal conserva las covarianzas, pero no esta dependencia de segundo orden.

## Distribuciones marginales y condicionales, demostradas con el complemento de Schur

Parte $X\sim N_n(\mu,\Sigma)$ en un bloque $X_{(1)}$ de $p$ coordenadas y otro $X_{(2)}$ de $q=n-p$, con

$$
\mu=\begin{pmatrix}\mu_{(1)}\\\mu_{(2)}\end{pmatrix},\qquad\Sigma=\begin{pmatrix}\Sigma_{11}&\Sigma_{12}\\\Sigma_{21}&\Sigma_{22}\end{pmatrix},\qquad\Sigma_{21}=\Sigma_{12}^\top.
$$

Por el [Teorema 14.11](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-lineal), las marginales son $X_{(1)}\sim N_p(\mu_{(1)},\Sigma_{11})$ y $X_{(2)}\sim N_q(\mu_{(2)},\Sigma_{22})$. La pregunta es qué se sabe de $X_{(2)}$ cuando se observa $X_{(1)}$.

**Definición 14.16** (complemento de Schur). Si $\Sigma_{11}$ es invertible, el **complemento de Schur** (*Schur complement*) de $\Sigma_{11}$ en $\Sigma$ es la matriz $q\times q$

$$
\Sigma_{22\cdot1}=\Sigma_{22}-\Sigma_{21}\Sigma_{11}^{-1}\Sigma_{12}.
$$

**Teorema 14.17** (la condicional de una normal es normal). Si $\Sigma_{11}$ es invertible, la distribución condicional de $X_{(2)}$ dado $X_{(1)}=x_{(1)}$ es

$$
X_{(2)}\mid X_{(1)}=x_{(1)}\ \sim\ N_q\Bigl(\mu_{(2)}+\Sigma_{21}\Sigma_{11}^{-1}\bigl(x_{(1)}-\mu_{(1)}\bigr),\ \ \Sigma_{22\cdot1}\Bigr).\tag{14.4}
$$

La media condicional es una función lineal de $x_{(1)}$ y la covarianza condicional no depende de $x_{(1)}$.

La idea: a $X_{(2)}$ se le resta la parte que $X_{(1)}$ explica linealmente; el resto $W$ queda sin correlación con $X_{(1)}$, luego independiente, y condicionar en $X_{(1)}$ ya no lo afecta.

**Demostración · [Teorema 14.17](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-condicional).** Sea $B=\Sigma_{21}\Sigma_{11}^{-1}$ y $W=X_{(2)}-BX_{(1)}$. El vector $(X_{(1)},W)$ es la imagen de $X$ por la matriz invertible $\begin{pmatrix}I&0\\-B&I\end{pmatrix}$, luego es normal por el [Teorema 14.11](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-lineal). Su covarianza cruzada es

$$
\operatorname{Cov}(W,X_{(1)})=\Sigma_{21}-B\Sigma_{11}=\Sigma_{21}-\Sigma_{21}\Sigma_{11}^{-1}\Sigma_{11}=0,
$$

así que $W$ es independiente de $X_{(1)}$ por el [Teorema 14.13](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-no-corr). Además $E(W)=\mu_{(2)}-B\mu_{(1)}$ y

$$
\operatorname{Var}(W)=\Sigma_{22}-B\Sigma_{12}-\Sigma_{21}B^\top+B\Sigma_{11}B^\top=\Sigma_{22}-2\Sigma_{21}\Sigma_{11}^{-1}\Sigma_{12}+\Sigma_{21}\Sigma_{11}^{-1}\Sigma_{12}=\Sigma_{22\cdot1}.
$$

Ahora $X_{(2)}=W+BX_{(1)}$ con $W$ independiente de $X_{(1)}$. Si $\Sigma_{22\cdot1}$ es invertible, la densidad conjunta de $(X_{(1)},W)$ es $f_{X_{(1)}}(x_{(1)})\,f_W(w)$, y el cambio $(x_{(1)},x_{(2)})\mapsto(x_{(1)},\,x_{(2)}-Bx_{(1)})$, de jacobiano 1, da $f_{X}(x_{(1)},x_{(2)})=f_{X_{(1)}}(x_{(1)})\,f_W\bigl(x_{(2)}-Bx_{(1)}\bigr)$. La densidad condicional del [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html) es entonces

$$
f_{X_{(2)}\mid X_{(1)}}(x_{(2)}\mid x_{(1)})=\frac{f_X(x_{(1)},x_{(2)})}{f_{X_{(1)}}(x_{(1)})}=f_W\bigl(x_{(2)}-Bx_{(1)}\bigr),
$$

la densidad de $W+Bx_{(1)}\sim N_q\bigl(\mu_{(2)}+B(x_{(1)}-\mu_{(1)}),\ \Sigma_{22\cdot1}\bigr)$, que es [(14.4)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-condicional). (Si $\Sigma_{22\cdot1}$ es singular se razona igual con distribuciones en vez de densidades.) $\blacksquare$

∎

De paso queda la fórmula del determinante: como $\begin{pmatrix}I&0\\-B&I\end{pmatrix}$ tiene determinante 1 y lleva $\Sigma$ a $\operatorname{diag}(\Sigma_{11},\Sigma_{22\cdot1})$, se tiene $\det\Sigma=\det\Sigma_{11}\,\det\Sigma_{22\cdot1}$.

*Diagrama: **La partición de Σ y el complemento de Schur.** Una matriz dividida en cuatro bloques, $\Sigma_{11}$ arriba a la izquierda ($p\times p$), $\Sigma_{12}$, $\Sigma_{21}$ y $\Sigma_{22}$ abajo a la derecha ($q\times q$). Flechas que salen de los bloques hacia dos fórmulas: la media condicional usa $\Sigma_{21}\Sigma_{11}^{-1}$, los coeficientes de la regresión; la covarianza condicional es $\Sigma_{22}$ menos $\Sigma_{21}\Sigma_{11}^{-1}\Sigma_{12}$, la parte que $X_{(1)}$ explica. Debajo, el caso de dos variables: $\sigma_2^2-\sigma_{12}^2/\sigma_1^2=\sigma_2^2(1-\rho^2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-6))

En dos variables, con $X_{(1)}=X$ y $X_{(2)}=Y$,

$$
E(Y\mid X=x)=\mu_Y+\rho\frac{\sigma_Y}{\sigma_X}(x-\mu_X),\qquad \operatorname{Var}(Y\mid X=x)=\sigma_Y^2(1-\rho^2).\tag{14.5}
$$

La esperanza condicional, que en el [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html) era el mejor predictor entre todas las funciones de $X$, es aquí una recta: la recta de regresión. Y la varianza alrededor de ella es la misma para todo $x$, la propiedad que en estadística se llama **homocedasticidad** (*homoscedasticity*). La palabra «regresión» viene de ahí: Francis Galton, estudiando estaturas de padres e hijos en 1886, vio que los hijos de padres muy altos eran altos pero menos, porque la pendiente $\rho\sigma_Y/\sigma_X$ era menor que 1 en unidades de desviación.

*Diagrama: **Condicionar es cortar la campana.** La elipse del $90\,\%$ de una normal bivariada con $\rho=0{,}6$ y la recta de regresión $E(Y\mid X=x)$, que une los puntos medios de las cuerdas verticales y pasa por los dos puntos de la elipse con tangente vertical. En tres valores $x=-1{,}5$, $0$ y $1{,}5$, la densidad condicional de $Y$ dibujada de costado, centrada en la recta y con el mismo ancho $\sigma_Y\sqrt{1-\rho^2}$ en los tres cortes. Una recta punteada más empinada, el eje mayor de la elipse, para mostrar que no coincide con la regresión.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-7))

> **Laboratorio interactivo: Condiciona en X = x: arrastra x y mira la normal condicional de Y moverse por la recta de regresión con varianza fija**
>
> Mueve $\rho$ y el valor $x$ donde se condiciona. Se dibuja una nube de 4000 puntos con semilla 2026, la recta de regresión y, de costado en la abscisa $x$, la densidad condicional $N\bigl(\rho x\,\sigma_Y/\sigma_X,\ \sigma_Y^2(1-\rho^2)\bigr)$ con el histograma de los puntos simulados que caen en una franja angosta alrededor de $x$. La lectura compara la media y la varianza de esa franja con la fórmula.
>
> También puedes arrastrar sobre la gráfica para mover x. σ_X = 1 y σ_Y = 2 están fijas; la franja tiene ancho 0,3.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-lab-2

**Observación 14.18** (La cartera: el total dado el número de reclamos). Con el vector $(M,T)$ de la cartera, [(14.4)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-condicional) da

$$
\begin{aligned}
E(T\mid M=m)&=72\,000+\frac{72\,000}{48}(m-48)=72\,000+1500\,(m-48),\\
\operatorname{Var}(T\mid M=m)&=162\,000\,000-\frac{72\,000^2}{48}=54\,000\,000.
\end{aligned}
$$

Un año con $m=60$ reclamos tiene un total esperado de $90\,000$ dólares con desviación $7348$. El modelo exacto dice algo parecido y distinto: $E(T\mid M=m)=1500\,m$, que coincide, y $\operatorname{Var}(T\mid M=m)=1\,125\,000\,m$, que crece con $m$ ($67\,500\,000$ para $m=60$). La normal reemplaza esa varianza variable por su promedio, $E[\operatorname{Var}(T\mid M)]=1\,125\,000\cdot48=54\,000\,000$, el primer término de la varianza total del [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html).

### Práctica (en la terminal): La varianza condicional de la normal bivariada no depende de x

Vas a generar 400 000 vectores $(M,T)$ normales con la media y la covarianza de la cartera, verificar la media y la varianza condicionales en franjas finas de $M$ y compararlas con el modelo exacto de Poisson compuesta. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `normal_condicional.py` dentro de `probabilidad`.

```
"""Media y varianza condicional de una normal bivariada, verificadas en franjas finas de x.

El vector es (M, T): número de reclamos y monto total de un año de la cartera, aproximado por una normal
bivariada con la media y la matriz de covarianzas exactas del modelo de Poisson compuesta.
Uso: python normal_condicional.py
"""
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(2026)
mu = np.array([48.0, 72_000.0])
sigma = np.array([[48.0, 72_000.0],
                  [72_000.0, 162_000_000.0]])
n = 400_000

xy = rng.multivariate_normal(mu, sigma, size=n)
m, t = xy[:, 0], xy[:, 1]

pendiente = sigma[0, 1] / sigma[0, 0]                         # Σ21 Σ11^{-1}
var_cond = sigma[1, 1] - sigma[0, 1] ** 2 / sigma[0, 0]       # complemento de Schur
print(f"correlación muestral {np.corrcoef(m, t)[0, 1]:.4f}  (teórica {sigma[0, 1] / np.sqrt(sigma[0, 0] * sigma[1, 1]):.4f})")
print(f"pendiente {pendiente:.0f}   varianza condicional teórica {var_cond:,.0f}")
print("   x    puntos   media en la franja   fórmula     varianza en la franja")
filas = []
for x in [36, 42, 48, 54, 60]:
    franja = np.abs(m - x) < 0.25
    media = t[franja].mean()
    var = t[franja].var()
    formula = mu[1] + pendiente * (x - mu[0])
    filas.append((x, var))
    print(f"{x:4d}  {franja.sum():7d}   {media:16,.0f}   {formula:9,.0f}   {var:18,.0f}")

# El modelo real de la cartera: M Poisson(48) y, dado M = k, T gamma con forma 2k y escala 750.
k = rng.poisson(48, size=n)
t_real = rng.gamma(shape=np.maximum(2 * k, 1e-12), scale=750.0) * (k > 0)
print("Modelo real (Poisson compuesta): varianza de T dado M = x")
for x in [36, 42, 48, 54, 60]:
    print(f"{x:4d}   simulada {t_real[k == x].var():14,.0f}   exacta x·1 125 000 = {x * 1_125_000:12,}")

fig, eje = plt.subplots(figsize=(7, 4.5))
eje.scatter(m[:4000], t[:4000], s=3, alpha=0.3, label="normal bivariada")
xs = np.linspace(25, 70, 2)
eje.plot(xs, mu[1] + pendiente * (xs - mu[0]), lw=2, label="E(T | M = x)")
eje.set_xlabel("M: reclamos del año")
eje.set_ylabel("T: monto total del año (dólares)")
eje.legend()
plt.tight_layout()
plt.savefig("normal_condicional.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python normal_condicional.py
```

3. Mira las dos tablas y la figura `normal_condicional.png`. En el código, la escala de la gamma es `scale = 750`, el inverso de la tasa $\lambda=1/750$.

**Qué observar:** la correlación muestral sale $0{,}8161$ frente a la teórica $0{,}8165$. Las medias de las franjas siguen la recta $72\,000+1500(x-48)$: por ejemplo $53\,967$ frente a $54\,000$ en $x=36$ y $89\,939$ frente a $90\,000$ en $x=60$. Las varianzas de las cinco franjas quedan todas entre $53$ y $56$ millones, alrededor de los $54$ millones del complemento de Schur, sin tendencia con $x$. En el modelo exacto, en cambio, la varianza simulada sube de $41{,}8$ millones con 36 reclamos a $67{,}2$ millones con 60, siguiendo $x\cdot1\,125\,000$: la normal promedia esa varianza.

## Coeficiente de correlación parcial

Dos variables pueden estar correlacionadas solo porque una tercera las mueve a las dos. La correlación parcial mide la correlación que queda después de quitar esa influencia.

**Definición 14.19** (correlación parcial). Sea $X=(X_{(1)},X_{(2)})$ normal con $X_{(1)}=(X_i,X_j)$ y $\Sigma_{22}$ invertible. La **correlación parcial** (*partial correlation*) de $X_i$ y $X_j$ dado $X_{(2)}$ es la correlación de su distribución condicional:

$$
\rho_{ij\cdot(2)}=\frac{\sigma_{ij\cdot2}}{\sqrt{\sigma_{ii\cdot2}\,\sigma_{jj\cdot2}}},\qquad \Sigma_{11\cdot2}=\Sigma_{11}-\Sigma_{12}\Sigma_{22}^{-1}\Sigma_{21}=\begin{pmatrix}\sigma_{ii\cdot2}&\sigma_{ij\cdot2}\\\sigma_{ij\cdot2}&\sigma_{jj\cdot2}\end{pmatrix}.
$$

Aquí se condiciona en el segundo bloque, así que el complemento de Schur es el de $\Sigma_{22}$. Por el [Teorema 14.17](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-condicional), $\Sigma_{11\cdot2}$ es la covarianza de los residuos $X_{(1)}-\Sigma_{12}\Sigma_{22}^{-1}X_{(2)}$, que no depende del valor observado de $X_{(2)}$: la correlación parcial es **la correlación de los residuos** de las dos regresiones lineales sobre $X_{(2)}$. Esa segunda lectura sirve fuera de la normal, como medida de asociación lineal.

**Proposición 14.20** (correlación parcial con tres variables). Si $(X_1,X_2,X_3)$ es normal con correlaciones $\rho_{12}$, $\rho_{13}$, $\rho_{23}$ y $|\rho_{13}|,|\rho_{23}|<1$,

$$
\rho_{12\cdot3}=\frac{\rho_{12}-\rho_{13}\rho_{23}}{\sqrt{(1-\rho_{13}^2)(1-\rho_{23}^2)}}.\tag{14.6}
$$

**Demostración · [Proposición 14.20](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-parcial-3).** La correlación no cambia si cada variable se estandariza, así que se puede tomar $\Sigma$ igual a la matriz de correlaciones. Con $X_{(1)}=(X_1,X_2)$ y $X_{(2)}=X_3$, $\Sigma_{12}=(\rho_{13},\rho_{23})^\top$, $\Sigma_{22}=1$ y

$$
\Sigma_{11\cdot2}=\begin{pmatrix}1&\rho_{12}\\\rho_{12}&1\end{pmatrix}-\begin{pmatrix}\rho_{13}\\\rho_{23}\end{pmatrix}\begin{pmatrix}\rho_{13}&\rho_{23}\end{pmatrix}=\begin{pmatrix}1-\rho_{13}^2&\rho_{12}-\rho_{13}\rho_{23}\\\rho_{12}-\rho_{13}\rho_{23}&1-\rho_{23}^2\end{pmatrix}.
$$

La definición da [(14.6)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-parcial3). $\blacksquare$

∎

**Ejemplo 14.21** (particulares, flotas y lluvia). En la cartera, sean $X_1$ y $X_2$ los reclamos mensuales de las pólizas particulares y de las flotas de reparto, y $X_3$ la lluvia del mes. Supón $\rho_{12}=0{,}6$, $\rho_{13}=0{,}5$ y $\rho_{23}=0{,}7$. Entonces

$$
\rho_{12\cdot3}=\frac{0{,}6-0{,}35}{\sqrt{0{,}75\cdot0{,}51}}=0{,}404.
$$

Quitada la lluvia, a los dos tipos de póliza les queda una correlación de $0{,}40$: la lluvia explica una parte de la asociación, no toda. Si $\rho_{12}$ hubiera sido $0{,}35=\rho_{13}\rho_{23}$, la correlación parcial sería cero: toda la asociación vendría de la lluvia.

*Diagrama: **Una tercera variable que mueve a las dos.** Un diagrama de caminos: la lluvia $Z$ arriba, con flechas hacia los reclamos de particulares $X$ y de flotas $Y$, rotuladas con sus correlaciones $0{,}5$ y $0{,}7$. Entre $X$ e $Y$, una línea punteada con la correlación total $0{,}6$ y, debajo, la que queda después de quitar $Z$: $0{,}404$. A la derecha, la misma cuenta como residuos: $X-\hat X(Z)$ y $Y-\hat Y(Z)$, cuya correlación es la parcial.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-9))

> **Laboratorio interactivo: Correlación parcial: mueve la influencia de Z sobre X y sobre Y y mira la correlación de X y Y antes y después de quitar Z**
>
> El modelo es $X=aZ+E_1$ e $Y=bZ+cE_1+E_2$, con $Z$, $E_1$, $E_2$ normales estándar independientes. Mueve $a$, $b$ y el vínculo directo $c$. A la izquierda, la nube de $(X,Y)$; a la derecha, la nube de los residuos después de restar la regresión sobre $Z$. La lectura da la correlación total y la parcial, teóricas y simuladas con semilla 2026.
>
> X = aZ + E₁ e Y = bZ + cE₁ + E₂, con Z, E₁ y E₂ normales estándar independientes. Con c = 0, toda la correlación de X y Y viene de Z.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-lab-5

## Coeficiente de correlación múltiple

La correlación múltiple responde otra pregunta: ¿qué tan bien se puede predecir una variable con una combinación lineal de varias?

**Definición 14.22** (correlación múltiple). Sea $(X_1,X_{(2)})$ con $X_1$ escalar de varianza $\sigma_{11}>0$, $X_{(2)}$ de dimensión $q$ con covarianza $\Sigma_{22}$ invertible y $\sigma_{12}=\operatorname{Cov}(X_1,X_{(2)})$, un vector fila. El **coeficiente de correlación múltiple** (*multiple correlation coefficient*) de $X_1$ con $X_{(2)}$ es

$$
R_{1\cdot(2)}=\max_{a\ne0}\ \rho\bigl(X_1,\ a^\top X_{(2)}\bigr).
$$

**Teorema 14.23** (fórmula de la correlación múltiple). El máximo se alcanza en $a^*=\Sigma_{22}^{-1}\sigma_{12}^\top$ (y sus múltiplos positivos), y

$$
R_{1\cdot(2)}^2=\frac{\sigma_{12}\Sigma_{22}^{-1}\sigma_{12}^\top}{\sigma_{11}},\qquad 1-R_{1\cdot(2)}^2=\frac{\sigma_{11\cdot2}}{\sigma_{11}},\tag{14.7}
$$

donde $\sigma_{11\cdot2}=\sigma_{11}-\sigma_{12}\Sigma_{22}^{-1}\sigma_{12}^\top$ es el complemento de Schur. En la normal, $a^{*\top}X_{(2)}$ es, salvo la constante, $E(X_1\mid X_{(2)})$.

La idea: la covarianza de $X_1$ con $a^\top X_{(2)}$ es un producto interior entre $a$ y $a^*$ en la geometría de $\Sigma_{22}$, y Cauchy-Schwarz la acota.

**Demostración · [Teorema 14.23](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-multiple-formula).** En $\mathbb R^q$, $\langle u,v\rangle=u^\top\Sigma_{22}v$ es un producto interior, porque $\Sigma_{22}$ es definida positiva. Para $a\ne0$, $\operatorname{Cov}(X_1,a^\top X_{(2)})=\sigma_{12}a=a^\top\Sigma_{22}a^*=\langle a,a^*\rangle$ y $\operatorname{Var}(a^\top X_{(2)})=\langle a,a\rangle$. Por la desigualdad de Cauchy-Schwarz,

$$
\rho\bigl(X_1,a^\top X_{(2)}\bigr)=\frac{\langle a,a^*\rangle}{\sqrt{\sigma_{11}}\sqrt{\langle a,a\rangle}}\le\frac{\sqrt{\langle a^*,a^*\rangle}}{\sqrt{\sigma_{11}}},
$$

con igualdad si y solo si $a$ es un múltiplo positivo de $a^*$. Como $\langle a^*,a^*\rangle=\sigma_{12}\Sigma_{22}^{-1}\Sigma_{22}\Sigma_{22}^{-1}\sigma_{12}^\top=\sigma_{12}\Sigma_{22}^{-1}\sigma_{12}^\top$, sale [(14.7)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-R2), y la segunda igualdad es la definición de $\sigma_{11\cdot2}$. Por el [Teorema 14.17](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-condicional), con los bloques en el orden $(X_{(2)},X_1)$, $E(X_1\mid X_{(2)})=\mu_1+\sigma_{12}\Sigma_{22}^{-1}(X_{(2)}-\mu_{(2)})=\mu_1+a^{*\top}(X_{(2)}-\mu_{(2)})$. $\blacksquare$

∎

Así $R^2$ es la fracción de la varianza de $X_1$ que explica la mejor combinación lineal de las otras, y $1-R^2$ la que queda en la varianza condicional. Es el **coeficiente de determinación** (*coefficient of determination*) de la regresión lineal, que se estudia con datos en [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html). Como el máximo se toma sobre un conjunto mayor, $R$ nunca baja al agregar variables a $X_{(2)}$.

**Ejemplo 14.24** (predecir los reclamos de particulares). Con las correlaciones del ejemplo de la lluvia, predecir $X_1$ con $(X_2,X_3)$ da

$$
R^2_{1\cdot23}=\frac{\rho_{12}^2+\rho_{13}^2-2\rho_{12}\rho_{13}\rho_{23}}{1-\rho_{23}^2}=\frac{0{,}36+0{,}25-0{,}42}{0{,}51}=0{,}3725,\qquad R=0{,}610.
$$

Con solo $X_2$, $R=0{,}6$; agregar la lluvia apenas lo sube a $0{,}610$, porque la lluvia y las flotas cuentan casi la misma historia.

*Diagrama: **La correlación múltiple como un ángulo.** En el espacio de las variables centradas con el producto interior $\operatorname{Cov}$, el vector $X_1$ y el plano generado por $X_2$ y $X_3$. La proyección ortogonal de $X_1$ sobre el plano es la mejor combinación lineal $\hat X_1$, y el residuo $X_1-\hat X_1$ es perpendicular al plano. $R$ es el coseno del ángulo entre $X_1$ y su proyección, y $1-R^2$ el cuadrado de la longitud relativa del residuo. Las proyecciones están en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-8))

> **Laboratorio interactivo: Correlación múltiple: agrega predictores uno a uno y mira crecer el coeficiente R entre Y y su mejor combinación lineal**
>
> Hay una variable $Y$ y cuatro predictores $X_1,\dots,X_4$ con una matriz de correlaciones fija (la lectura la muestra). Agrega o quita predictores con los botones. Las barras muestran $R^2$ con cada conjunto, la teórica de [(14.7)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-R2) y la calculada con 600 datos simulados con semilla 2026; la nube muestra $Y$ contra su mejor predicción lineal. Mira que $R$ nunca baja y que un predictor muy correlacionado con los anteriores casi no agrega.
>
> Y son los reclamos mensuales de las pólizas particulares, en unidades estandarizadas. Las correlaciones de la tabla son fijas e inventadas para el ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-lab-6

*Diagrama: **Cómo se calcula una condicional normal, paso a paso.** Un diagrama de flujo: ordenar las variables en el bloque observado $X_{(1)}$ y el de interés $X_{(2)}$; partir $\mu$ y $\Sigma$; verificar que $\Sigma_{11}$ sea invertible; calcular $B=\Sigma_{21}\Sigma_{11}^{-1}$; la media condicional es $\mu_{(2)}+B(x_{(1)}-\mu_{(1)})$; la covarianza condicional, el complemento de Schur $\Sigma_{22}-B\Sigma_{12}$. A la salida, tres productos: la regresión (la media), la correlación parcial (normalizar el complemento) y $R^2$ (uno menos el cociente de varianzas).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#14-diagrama-10))

> **En la práctica.** **Kalman, procesos gaussianos y anomalías.** El **filtro de Kalman** (*Kalman filter*, Rudolf Kálmán, 1960), con el que un receptor **GPS** (*Global Positioning System*, sistema de posicionamiento global) combina el modelo del movimiento con mediciones ruidosas, es la fórmula de la condicional normal aplicada en cada paso: la predicción es $X_{(2)}$, la medición es $X_{(1)}$ y la «ganancia de Kalman» es $B=\Sigma_{21}\Sigma_{11}^{-1}$. Un **proceso gaussiano** (*Gaussian process*) es una normal multivariante con una coordenada por punto del dominio; predecir en puntos nuevos es condicionar en los observados, que es lo que hace `GaussianProcessRegressor` de scikit-learn. La detección de anomalías marca un dato como raro cuando su distancia de Mahalanobis supera el cuantil de una chi-cuadrado. En Python, `numpy.random.Generator.multivariate_normal` simula con una descomposición de $\Sigma$ (por defecto la de valores singulares, o la de Cholesky con `method="cholesky"`), y `scipy.stats.multivariate_normal` da la densidad y la acumulada.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Sea $X\sim N_3(\mu,\Sigma)$ con $\mu=(1,0,2)^\top$ y $\Sigma=\begin{pmatrix}4&1&0\\1&2&1\\0&1&3\end{pmatrix}$. Da la distribución de $X_1-X_2+X_3$ y la de $(X_1,X_3)$. ¿Son $X_1$ y $X_3$ independientes?

**Pista.** Usa $B=(1,-1,1)$ y $\operatorname{Var}=B\Sigma B^\top$; para el par, elige las coordenadas 1 y 3.

**Solución.** $B\mu=3$ y $B\Sigma B^\top=4+2+3-2\cdot1+2\cdot0-2\cdot1=5$: $X_1-X_2+X_3\sim N(3,5)$. El par es $N_2\bigl((1,2),\ \begin{pmatrix}4&0\\0&3\end{pmatrix}\bigr)$. Como es normal y la covarianza es cero, $X_1$ y $X_3$ son independientes.

**Ejercicio 14.2** ★☆☆. Con $\Sigma=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ y $\mu=0$, ¿qué probabilidad hay de que $X$ caiga dentro de la elipse que pasa por $(2,-2)$?

**Pista.** Calcula la distancia de Mahalanobis de $(2,-2)$ y usa $1-e^{-c^2/2}$.

**Solución.** $\Sigma^{-1}=\frac13\begin{pmatrix}2&-1\\-1&2\end{pmatrix}$, así que $c^2=\frac13(8+8+8)=8$ y la probabilidad es $1-e^{-4}=0{,}982$.

**Ejercicio 14.3** ★★☆. Sea $(X,Y)$ normal bivariada con $\mu_X=\mu_Y=0$, $\sigma_X=1$, $\sigma_Y=2$ y $\rho=0{,}6$. Calcula $E(Y\mid X=1{,}5)$, $\operatorname{Var}(Y\mid X=1{,}5)$ y $P(Y>3\mid X=1{,}5)$.

**Pista.** Usa [(14.5)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-regresion).

**Solución.** $E(Y\mid X=1{,}5)=0{,}6\cdot2\cdot1{,}5=1{,}8$ y $\operatorname{Var}=4\cdot0{,}64=2{,}56$, desviación $1{,}6$. Entonces $P(Y>3\mid X=1{,}5)=1-\Phi(1{,}2/1{,}6)=1-\Phi(0{,}75)=0{,}2266$.

**Ejercicio 14.4** ★★☆. En la cartera, con la aproximación normal de $(M,T)$, calcula la probabilidad de que el total del año supere $95\,000$ dólares si el año tuvo 55 reclamos, y compárala con la incondicional.

**Pista.** La condicional es $N(72\,000+1500\cdot7;\ 54\,000\,000)$; la marginal de $T$ es $N(72\,000;\ 162\,000\,000)$.

**Solución.** $E(T\mid M=55)=82\,500$ y la desviación es $7348$: $P=1-\Phi(12\,500/7348)=1-\Phi(1{,}701)=0{,}0445$. Sin condicionar, $1-\Phi(23\,000/12\,728)=1-\Phi(1{,}807)=0{,}0354$. Saber que hubo más reclamos que el promedio sube la probabilidad de un año caro.

**Ejercicio 14.5** ★★☆. Demuestra que si $X\sim N_n(\mu,\sigma^2I)$ y $Q$ es una matriz ortogonal $n\times n$, entonces $QX\sim N_n(Q\mu,\sigma^2I)$. Deduce que la distribución de $X-\mu$ es invariante por rotaciones.

**Pista.** Aplica el [Teorema 14.11](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-lineal) con $B=Q$ y usa $QQ^\top=I$.

**Solución.** $QX\sim N_n(Q\mu,\ Q\sigma^2IQ^\top)=N_n(Q\mu,\sigma^2I)$. Con $\mu=0$, $QX$ tiene la misma distribución que $X$ para toda $Q$ ortogonal: la nube es redonda en cualquier dimensión. Es el hecho que usa el [cap. 16](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html) para descomponer sumas de cuadrados.

**Ejercicio 14.6** ★★☆. Calcula la correlación parcial $\rho_{13\cdot2}$ y la múltiple $R_{3\cdot12}$ con las correlaciones $\rho_{12}=0{,}6$, $\rho_{13}=0{,}5$, $\rho_{23}=0{,}7$ del ejemplo de la lluvia.

**Pista.** Para la parcial, intercambia los papeles en [(14.6)](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#eq:prob14-parcial3). Para la múltiple, la fórmula de $R^2$ con dos predictores tiene la misma forma que en el ejemplo.

**Solución.** $\rho_{13\cdot2}=\dfrac{0{,}5-0{,}6\cdot0{,}7}{\sqrt{0{,}64\cdot0{,}51}}=\dfrac{0{,}08}{0{,}5713}=0{,}140$. $R^2_{3\cdot12}=\dfrac{0{,}25+0{,}49-2\cdot0{,}6\cdot0{,}5\cdot0{,}7}{1-0{,}36}=\dfrac{0{,}32}{0{,}64}=0{,}5$, $R=0{,}707$.

**Ejercicio 14.7** ★★★. Sea $P=\Sigma^{-1}$ la **matriz de precisión** (*precision matrix*) de un vector normal con $\Sigma$ invertible. Demuestra que la correlación parcial de $X_i$ y $X_j$ dadas todas las demás es $-P_{ij}/\sqrt{P_{ii}P_{jj}}$.

**Pista.** Ordena las variables con $(X_i,X_j)$ primero. La inversa por bloques dice que el bloque superior izquierdo de $\Sigma^{-1}$ es $\Sigma_{11\cdot2}^{-1}$.

**Solución.** Por la fórmula de la inversa por bloques (la misma factorización con $\begin{pmatrix}I&-\Sigma_{12}\Sigma_{22}^{-1}\\0&I\end{pmatrix}$ que en la demostración de la condicional), $(\Sigma^{-1})_{11}=\Sigma_{11\cdot2}^{-1}$. Si $\Sigma_{11\cdot2}=\begin{pmatrix}a&b\\b&d\end{pmatrix}$, su inversa es $\frac1{ad-b^2}\begin{pmatrix}d&-b\\-b&a\end{pmatrix}$, así que $P_{ii}=d/D$, $P_{jj}=a/D$, $P_{ij}=-b/D$ con $D=ad-b^2$, y $-P_{ij}/\sqrt{P_{ii}P_{jj}}=b/\sqrt{ad}=\rho_{ij\cdot\text{resto}}$. En particular, $P_{ij}=0$ si y solo si $X_i$ y $X_j$ son condicionalmente independientes dadas las demás: es la base de los modelos gráficos gaussianos.

**Ejercicio 14.8** ★★★. Demuestra que si $(X,Y)$ es normal bivariada con $|\rho|<1$, entonces $Y-E(Y\mid X)$ es independiente de $X$, y que $E\bigl[(Y-h(X))^2\bigr]\ge\sigma_Y^2(1-\rho^2)$ para toda función $h$ con $E(h(X)^2)<\infty$.

**Pista.** La primera parte es la demostración de la condicional con $p=q=1$. Para la segunda, escribe $Y-h(X)=\bigl(Y-E(Y\mid X)\bigr)+\bigl(E(Y\mid X)-h(X)\bigr)$.

**Solución.** $W=Y-E(Y\mid X)=Y-\mu_Y-\rho\frac{\sigma_Y}{\sigma_X}(X-\mu_X)$ es una combinación lineal de $(X,Y)$, con $\operatorname{Cov}(W,X)=\rho\sigma_X\sigma_Y-\rho\sigma_Y\sigma_X=0$; por el [Teorema 14.13](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html#prob14-no-corr), $W$ es independiente de $X$, con varianza $\sigma_Y^2(1-\rho^2)$. Entonces $E[(Y-h(X))^2]=E(W^2)+2E\bigl[W\,(E(Y\mid X)-h(X))\bigr]+E[(E(Y\mid X)-h(X))^2]$, y el término cruzado es $E(W)\,E[\cdots]=0$ por la independencia. Queda $\ge E(W^2)=\sigma_Y^2(1-\rho^2)$, con igualdad si $h(X)=E(Y\mid X)$.

## Con la IA

### Prompt para la IA: Condicionales de una normal

```
Dame un vector normal de tres o cuatro variables con su media y su matriz de covarianzas, y pídeme la distribución condicional de un bloque dado otro. Revisa que haya partido bien las matrices, que el complemento de Schur sea simétrico y semidefinido positivo y que la media condicional sea lineal en lo observado. Si me equivoco, dime en qué bloque.
```

### Prompt para la IA: ¿Es normal el vector?

```
Dame cinco vectores aleatorios de dos componentes, construidos a partir de normales (combinaciones lineales, signos al azar, valores absolutos, mezclas), sin decirme cuáles son normales bivariados. Para cada uno diré si lo es y por qué, con una combinación lineal que no sea normal cuando diga que no. Corrígeme con un cálculo.
```

## La idea clave

Un vector es normal cuando todas sus proyecciones son normales, y entonces su ley queda fijada por $\mu$ y $\Sigma$: se construye como $\mu+AZ$ con $AA^\top=\Sigma$, tiene densidad cuando $\Sigma$ es invertible y sus conjuntos de nivel son elipses con ejes en los vectores propios. Las transformaciones lineales lo mantienen normal, la covarianza cero ya es independencia y la condicional de un bloque dado otro es normal, con media lineal (la regresión) y covarianza igual al complemento de Schur, que no depende de lo observado. De ahí salen la correlación parcial, que normaliza ese complemento, y la múltiple, que mide cuánta varianza explica la mejor combinación lineal. **En la normal multivariante todo se calcula con la media y la matriz de covarianzas, y condicionar es una regresión lineal.**

## Pruébate

### Pruébate

- **¿Cómo se define un vector normal sin hablar de densidades?**
  Respuesta: Como uno en el que toda combinación lineal $a^\top X$ es normal, admitiendo la degenerada.
- **¿Cuándo tiene densidad $N_n(\mu,\Sigma)$?**
  Respuesta: Cuando $\Sigma$ es invertible, es decir, definida positiva.
- **¿Qué dirección y qué largo tienen los ejes de las elipses de nivel?**
  Respuesta: Las de los vectores propios de $\Sigma$, con semiejes $c\sqrt{\lambda_i}$.
- **¿Qué probabilidad encierra la elipse de Mahalanobis de radio $c$ en el plano?**
  Respuesta: $1-e^{-c^2/2}$.
- **¿Por qué $(X,SX)$, con $S$ un signo al azar, no contradice el teorema de no correlación e independencia?**
  Respuesta: Porque el vector no es normal: $X+SX$ vale 0 con probabilidad 1/2.
- **¿Qué es la varianza condicional de $Y$ dado $X=x$ en la normal bivariada?**
  Respuesta: $\sigma_Y^2(1-\rho^2)$, la misma para todo $x$.
- **¿Qué mide la correlación parcial?**
  Respuesta: La correlación de los residuos de dos variables después de quitarles la parte lineal que explican las demás.
- **¿Puede bajar $R$ al agregar un predictor?**
  Respuesta: No, porque el máximo se toma sobre un conjunto mayor de combinaciones.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Cramér-Wold y por qué reduce las preguntas sobre distribuciones de vectores a preguntas sobre variables?
   Pista: busca «Cramér–Wold theorem characteristic function».
2. ¿Qué es la descomposición de Cholesky y por qué es más barata que la espectral para simular normales?
   Pista: busca «Cholesky decomposition multivariate normal sampling cost».
3. ¿Qué es la cópula gaussiana y por qué se la culpó en parte de la crisis financiera de 2008?
   Pista: busca «Gaussian copula David Li 2000 financial crisis».
4. ¿Qué son las distribuciones elípticas, como la $t$ multivariante, y qué propiedades de la normal conservan?
   Pista: busca «elliptical distributions multivariate t properties».
5. ¿Qué es el lasso gráfico y cómo estima una matriz de precisión con muchos ceros?
   Pista: busca «graphical lasso sparse precision matrix».

## Para saber más

### Para saber más

- [Multivariate normal distribution](https://en.wikipedia.org/wiki/Multivariate_normal_distribution) · definiciones, densidad, condicionales y propiedades, en inglés
- [Schur complement](https://en.wikipedia.org/wiki/Schur_complement) · el complemento de Schur en álgebra lineal y en la normal, en inglés
- [multivariate_normal en NumPy](https://numpy.org/doc/stable/reference/random/generated/numpy.random.Generator.multivariate_normal.html) · cómo simula NumPy un vector normal y qué descomposiciones usa, en inglés
- [multivariate_normal en SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.multivariate_normal.html) · densidad, acumulada y simulación en SciPy, en inglés
- [Gaussian Processes en scikit-learn](https://scikit-learn.org/stable/modules/gaussian_process.html) · la normal multivariante como modelo de funciones, en inglés
- [Partial correlation](https://en.wikipedia.org/wiki/Partial_correlation) · la correlación parcial con residuos, con la matriz de precisión y con la fórmula recursiva, en inglés
