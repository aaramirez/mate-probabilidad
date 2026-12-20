---
titulo: "Sumas de muchas variables: ley de los grandes números y teorema central del límite"
curso: "Probabilidad"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sumas de muchas variables: ley de los grandes números y teorema central del límite

*Lanza una moneda diez veces y la proporción de caras puede ser 0,3 o 0,8. Lánzala diez mil veces y casi seguro quedará entre 0,49 y 0,51. Suma treinta variables cualesquiera, ni siquiera simétricas, y el histograma de la suma dibuja una campana. Son los dos hechos más usados de la probabilidad: el promedio se estabiliza y la suma se vuelve normal. Este capítulo demuestra la **ley débil de los grandes números** con la desigualdad de Chebyshev, deduce de ella el teorema de Bernoulli, demuestra el teorema de **De Moivre-Laplace** con la fórmula de Stirling y enuncia el **teorema central del límite**, con la corrección por continuidad y con una pregunta que casi nadie hace: cuántos datos hacen falta para que la aproximación normal no mienta en la cola.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html) la frecuencia relativa de caras se estabilizaba alrededor de 1/2, y ese hecho de experiencia fue lo que el modelo tenía que respetar. Ahora el modelo devuelve el favor: con los axiomas, la esperanza y la varianza se **demuestra** que el promedio de muchas variables independientes se acerca a su media. Y se demuestra algo más fino, que dice **cómo** se distribuye el error: la suma, centrada y escalada, se parece a una normal. Aquí se usan la desigualdad de Chebyshev del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), la varianza de una suma del [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html) y la normal del [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html).

## La desigualdad de Chebyshev y la ley débil de los grandes números

> **Imagínalo así.** Un restaurante no sabe cuánto gastará el próximo cliente: puede pedir un café o una cena para cuatro. Pero sabe muy bien cuánto gasta, en promedio, un cliente a lo largo del mes, porque los pedidos grandes y los chicos se compensan. Cuantos más clientes entran en el promedio, menos lo mueve cualquiera de ellos. La ley de los grandes números convierte esa compensación en un teorema, con una cota de cuánto puede fallar.

La herramienta es la desigualdad de Chebyshev, demostrada en el [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html): si $X$ tiene media $\mu$ y varianza $\sigma^2$ finita, para todo $\varepsilon>0$,

$$
P\bigl(|X-\mu|\ge\varepsilon\bigr)\le\frac{\sigma^2}{\varepsilon^2}.\tag{13.1}
$$

Por sí sola es una cota floja. Su fuerza aparece cuando la variable es un promedio, porque la varianza de un promedio baja como $1/n$.

**Definición 13.1** (convergencia en probabilidad). Una sucesión de variables $Y_1,Y_2,\dots$ definidas en el mismo espacio $(\Omega,\mathcal F,P)$ **converge en probabilidad** (*converges in probability*) a la constante $c$ si para todo $\varepsilon>0$

$$
\lim_{n\to\infty}P\bigl(|Y_n-c|\ge\varepsilon\bigr)=0.
$$

Se escribe $Y_n\xrightarrow{P}c$. Dice que, para $n$ grande, es muy poco probable que $Y_n$ esté lejos de $c$; no dice que cada trayectoria $Y_1(\omega),Y_2(\omega),\dots$ converja, que es otra cosa.

**Teorema 13.2** (ley débil de los grandes números, versión de Chebyshev). Sean $X_1,X_2,\dots$ variables con la misma media $\mu$, la misma varianza $\sigma^2<\infty$ y no correlacionadas dos a dos: $\operatorname{Cov}(X_i,X_j)=0$ si $i\ne j$. Sea $\bar X_n=\frac1n(X_1+\dots+X_n)$. Entonces, para todo $\varepsilon>0$ y todo $n$,

$$
P\bigl(|\bar X_n-\mu|\ge\varepsilon\bigr)\le\frac{\sigma^2}{n\,\varepsilon^2},\tag{13.2}
$$

y en consecuencia $\bar X_n\xrightarrow{P}\mu$.

La idea: el promedio tiene la misma media que cada variable y una varianza $n$ veces menor; Chebyshev convierte esa varianza chica en una probabilidad chica.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#prob13-ley-debil).** Por la linealidad de la esperanza, $E(\bar X_n)=\frac1n\sum_{i=1}^nE(X_i)=\mu$. Por la fórmula de la varianza de una suma del [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html),

$$
\operatorname{Var}\Bigl(\sum_{i=1}^nX_i\Bigr)=\sum_{i=1}^n\operatorname{Var}(X_i)+2\sum_{i<j}\operatorname{Cov}(X_i,X_j)=n\sigma^2,
$$

porque las covarianzas valen cero. Como $\operatorname{Var}(aY)=a^2\operatorname{Var}(Y)$, se tiene $\operatorname{Var}(\bar X_n)=n\sigma^2/n^2=\sigma^2/n$. La desigualdad de Chebyshev [(13.1)](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#eq:prob13-chebyshev) aplicada a $\bar X_n$ da [(13.2)](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#eq:prob13-cota-ley). El lado derecho tiende a $0$ cuando $n\to\infty$, con $\varepsilon$ fijo, así que $P(|\bar X_n-\mu|\ge\varepsilon)\to0$. $\blacksquare$

∎

La hipótesis es más débil que la independencia: basta que no haya correlación. Las variables independientes con varianza finita son no correlacionadas ([cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html)), así que el teorema vale, en particular, para una sucesión de variables independientes e idénticamente distribuidas, que se abrevia **i.i.d.** (*independent and identically distributed*).

*Diagrama: **De Markov a la ley débil, qué implica qué.** Cuatro cajas encadenadas. La desigualdad de Markov, $P(Y\ge a)\le E(Y)/a$ para $Y\ge0$; aplicada a $Y=(X-\mu)^2$ da Chebyshev; aplicada al promedio, cuya varianza es $\sigma^2/n$ por la fórmula de la varianza de una suma sin covarianzas, da la cota $\sigma^2/(n\varepsilon^2)$; al hacer $n\to\infty$ sale la ley débil. A la derecha, en otra columna, lo que cada paso necesita: $Y\ge0$, varianza finita, no correlación, $\varepsilon$ fijo.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-1))

**Ejemplo 13.3** (el promedio de un dado). Un dado equilibrado tiene media $3{,}5$ y varianza $35/12\approx2{,}917$. Con $n$ lanzamientos, la cota [(13.2)](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#eq:prob13-cota-ley) con $\varepsilon=0{,}1$ es $2{,}917/(0{,}01\,n)$: inútil para $n=100$ (da $2{,}9$, más que 1), igual a $0{,}29$ para $n=1000$ y a $0{,}029$ para $n=10\,000$. Visto al revés, con probabilidad al menos $1-\delta$ el promedio queda en la **banda de Chebyshev** $3{,}5\pm\sigma/\sqrt{n\delta}$; con $\delta=0{,}05$ esa banda mide $\pm0{,}76$ para $n=100$, $\pm0{,}24$ para $n=1000$ y $\pm0{,}076$ para $n=10\,000$. La banda se cierra como $1/\sqrt n$: para reducir el error a la mitad hay que cuadruplicar los datos.

*Diagrama: **La banda de Chebyshev se cierra como $1/\sqrt n$.** El eje horizontal es $n$, de 1 a 1000 en escala logarítmica, y el vertical el promedio de los lanzamientos de un dado. La recta horizontal $\mu=3{,}5$ y, alrededor, la banda $3{,}5\pm\sigma/\sqrt{0{,}05\,n}$ sombreada, que empieza más ancha que todo el rango del dado y se angosta. Tres trayectorias del promedio, que saltan al principio y después quedan dentro de la banda, cada vez más pegadas a 3,5.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-2))

**Observación 13.4** (La cartera). El monto total de los reclamos de un mes, $S$, tiene media $6000$ dólares y varianza $13\,500\,000$ ([cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)). Si los meses son independientes y con la misma distribución, el promedio de $k$ meses tiene varianza $13\,500\,000/k$. Con diez años de historia, $k=120$, la ley débil garantiza

$$
P\bigl(|\bar S_{120}-6000|\ge1000\bigr)\le\frac{13\,500\,000}{120\cdot1000^2}=0{,}1125.
$$

Con un año, $k=12$, la cota es $1{,}125$ y no dice nada. Es la razón por la que una aseguradora tarifica con muchos años o con muchas pólizas: el promedio de una cartera chica todavía se mueve mucho.

> **Laboratorio interactivo: El promedio que se estabiliza: lanza monedas o dados y mira la banda de Chebyshev cerrarse**
>
> Elige la variable (moneda, dado o una de Cauchy, que no tiene media) y la confianza $1-\delta$. El laboratorio lanza 20 trayectorias de hasta 10 000 lanzamientos, con semilla 2026, y dibuja los promedios $\bar X_n$ con la banda $\mu\pm\sigma/\sqrt{n\delta}$ en escala logarítmica de $n$. La lectura cuenta cuántas trayectorias están fuera de la banda en el $n$ que elijas y lo compara con la cota $\delta$. Con la Cauchy no hay banda: mira qué pasa con los promedios.
>
> Cada línea es una serie de 10 000 lanzamientos con la misma semilla inicial. La banda es μ ± σ/√(nδ): Chebyshev garantiza que cada promedio está dentro con probabilidad al menos 1 − δ.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-lab-1

La desigualdad de Chebyshev pide varianza finita, pero la conclusión vale con menos. Para variables i.i.d. con media finita, aunque la varianza sea infinita, también $\bar X_n\xrightarrow{P}\mu$: es el teorema de Khinchin (1929), cuya demostración trunca las variables y se estudia en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html). Sin media no hay ley: el promedio de $n$ variables de Cauchy estándar es otra Cauchy estándar ([cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html)), y no se estabiliza nunca, como muestra el laboratorio.

## La frecuencia relativa como estimación de la probabilidad (Bernoulli)

El caso más importante de la ley débil es el de los indicadores. Si se repite un experimento y $X_i=\mathbf 1_A$ en la repetición $i$, el promedio $\bar X_n$ es la **frecuencia relativa** de $A$, la proporción de veces que ocurrió.

**Corolario 13.5** (teorema de Bernoulli). Sean $X_1,X_2,\dots$ independientes con distribución de Bernoulli de parámetro $p$, y $f_n=\bar X_n$ la frecuencia relativa de éxitos. Para todo $\varepsilon>0$,

$$
P\bigl(|f_n-p|\ge\varepsilon\bigr)\le\frac{p(1-p)}{n\varepsilon^2}\le\frac1{4n\varepsilon^2},\tag{13.3}
$$

y $f_n\xrightarrow{P}p$.

**Demostración · [Corolario 13.5](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#prob13-bernoulli).** Cada $X_i$ tiene media $p$ y varianza $p(1-p)$, y son independientes, luego no correlacionadas. La [Teorema 13.2](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#prob13-ley-debil) da la primera desigualdad. Para la segunda, $p(1-p)=\tfrac14-\bigl(p-\tfrac12\bigr)^2\le\tfrac14$, con igualdad en $p=1/2$. $\blacksquare$

∎

Jakob Bernoulli lo demostró con cuentas directas sobre la binomial, sin varianzas, y se publicó en 1713, ocho años después de su muerte, en *Ars Conjectandi*. Es la justificación matemática de estimar una probabilidad por una frecuencia: la concepción frecuencial del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html) pasa de definición a teorema. La segunda cota de [(13.3)](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#eq:prob13-bernoulli) no depende de $p$, y por eso sirve para planear: antes de recoger los datos no se conoce $p$.

**Ejemplo 13.6** (cuántos lanzamientos para un error de 0,05). Se quiere estimar la probabilidad de cara con un error menor que $\varepsilon=0{,}05$ y una confianza de $95\,\%$, es decir, $P(|f_n-p|\ge0{,}05)\le0{,}05$. La cota que no depende de $p$ pide

$$
\frac1{4n(0{,}05)^2}\le0{,}05\iff n\ge\frac1{4\cdot0{,}0025\cdot0{,}05}=2000.
$$

Con $n=2000$ la probabilidad exacta de equivocarse en más de $0{,}05$, si la moneda es equilibrada, es $P(|f_{2000}-0{,}5|\ge0{,}05)=6{,}9\cdot10^{-6}$: muchísimo menos que el $0{,}05$ pedido. La cota de Chebyshev es segura, pero pesimista. La sección del teorema central del límite muestra que bastan $n=385$.

*Diagrama: **Chebyshev contra el teorema central del límite: el tamaño de muestra.** Barras horizontales para estimar una probabilidad con error $0{,}05$ y confianza $95\,\%$: la cota de Chebyshev pide $n=2000$ y la aproximación normal pide $n=385$, poco más de un quinto. Debajo, las mismas barras para un error de $0{,}02$: $12\,500$ contra $2401$. La razón entre las dos es siempre $1/(\delta z^2)$, que con $\delta=0{,}05$ y $z=1{,}96$ vale $5{,}2$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-3))

> **Laboratorio interactivo: Bernoulli: fija el error y la confianza y compara el n que pide la cota de Chebyshev con el que pide el teorema central del límite**
>
> Mueve el error $\varepsilon$, la confianza $1-\delta$ y la probabilidad verdadera $p$. Las barras muestran el $n$ que pide Chebyshev, $1/(4\delta\varepsilon^2)$, y el que pide la aproximación normal, $z^2/(4\varepsilon^2)$. Pulsa «Simular»: con semilla 2026 se repite 2000 veces el experimento de $n$ ensayos, con cada uno de los dos tamaños, y la lectura da la proporción de repeticiones en que la frecuencia quedó a menos de $\varepsilon$ de $p$.
>
> Los dos tamaños se calculan sin conocer p, en el peor caso p(1 − p) = 1/4. La simulación usa la p que elijas: con p lejos de 1/2 los dos métodos sobran.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-lab-3

## De Moivre-Laplace: la binomial se acerca a la normal

La ley débil dice que $f_n-p$ es chico; no dice cómo se reparte. Abraham de Moivre, calculando probabilidades de la binomial con $n$ grande para los jugadores de su época, encontró en 1733 que las masas de la binomial siguen una curva de campana. Laplace lo extendió a cualquier $p$ en su *Théorie analytique des probabilités* (1812).

> **Imagínalo así.** Mira un histograma de la binomial con $n=10$ y otro con $n=1000$. El segundo está más a la derecha y es más ancho, pero si corres el origen a la media y achicas la escala horizontal por la desviación, los dos se ven casi iguales, y el de $n=1000$ es una campana lisa. El teorema dice que, después de centrar y escalar, todas las binomiales con $n$ grande tienen la misma forma.

La herramienta es una aproximación del factorial, que se usa aquí sin demostrarla.

**Lema 13.7** (fórmula de Stirling). $n!=\sqrt{2\pi n}\,\bigl(\tfrac ne\bigr)^n\bigl(1+r_n\bigr)$ con $r_n\to0$ cuando $n\to\infty$. Ya con $n=10$ el error relativo es menor que $1\,\%$.

Sea $S_n\sim\text{Bin}(n,p)$, $q=1-p$, y para cada entero $k$ entre $0$ y $n$ sea $x_k=(k-np)/\sqrt{npq}$, la posición de $k$ en unidades de desviación.

**Teorema 13.8** (De Moivre-Laplace, forma local). Para cada $C>0$,

$$
P(S_n=k)=\frac{1}{\sqrt{npq}}\,\varphi(x_k)\,\bigl(1+\eta_n(k)\bigr),\qquad \varphi(x)=\frac{e^{-x^2/2}}{\sqrt{2\pi}},\tag{13.4}
$$

con $\max\{|\eta_n(k)|:\ |x_k|\le C\}\to0$ cuando $n\to\infty$.

La idea: con Stirling en los tres factoriales, la masa binomial se escribe como una raíz por una exponencial; la raíz da $1/\sqrt{2\pi npq}$ y el exponente, desarrollado por Taylor hasta segundo orden, da $-x_k^2/2$.

**Demostración · [Teorema 13.8](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#prob13-dml-local).** Fija $C$ y considera solo los $k$ con $|x_k|\le C$. Escribe $\delta=k-np=x_k\sqrt{npq}$, de modo que $|\delta|\le C\sqrt{npq}$, y entonces $k=np+\delta$ y $n-k=nq-\delta$ tienden a infinito uniformemente, con $k/n\to p$ y $(n-k)/n\to q$.

**Paso 1: Stirling.** Aplicada a $n!$, $k!$ y $(n-k)!$,

$$
\binom nk p^kq^{n-k}=\underbrace{\sqrt{\frac{n}{2\pi k(n-k)}}}_{A}\;\underbrace{\Bigl(\frac{np}{k}\Bigr)^{k}\Bigl(\frac{nq}{n-k}\Bigr)^{n-k}}_{B}\;\frac{1+r_n}{(1+r_k)(1+r_{n-k})},
$$

y la última fracción tiende a $1$ uniformemente, porque $k$ y $n-k$ tienden a infinito.

**Paso 2: el factor $A$.** $\dfrac{k(n-k)}{n}=n\cdot\dfrac kn\cdot\dfrac{n-k}n=npq\,(1+o(1))$ uniformemente, así que $A=\dfrac{1+o(1)}{\sqrt{2\pi npq}}$.

**Paso 3: el factor $B$.** Su logaritmo es

$$
-\log B=(np+\delta)\log\Bigl(1+\frac{\delta}{np}\Bigr)+(nq-\delta)\log\Bigl(1-\frac{\delta}{nq}\Bigr).
$$

Con $\log(1+u)=u-\tfrac{u^2}2+O(u^3)$, válido para $|u|\le\tfrac12$, y como $\delta/(np)$ y $\delta/(nq)$ son $O(n^{-1/2})$,

$$
(np+\delta)\Bigl(\frac{\delta}{np}-\frac{\delta^2}{2n^2p^2}+O\bigl(\tfrac{|\delta|^3}{n^3}\bigr)\Bigr)=\delta+\frac{\delta^2}{2np}+O\Bigl(\frac{|\delta|^3}{n^2}\Bigr),
$$

$$
(nq-\delta)\Bigl(-\frac{\delta}{nq}-\frac{\delta^2}{2n^2q^2}+O\bigl(\tfrac{|\delta|^3}{n^3}\bigr)\Bigr)=-\delta+\frac{\delta^2}{2nq}+O\Bigl(\frac{|\delta|^3}{n^2}\Bigr).
$$

Al sumar, los términos $\pm\delta$ se cancelan y

$$
-\log B=\frac{\delta^2}{2n}\Bigl(\frac1p+\frac1q\Bigr)+O\Bigl(\frac{|\delta|^3}{n^2}\Bigr)=\frac{\delta^2}{2npq}+O\Bigl(\frac{C^3}{\sqrt n}\Bigr)=\frac{x_k^2}{2}+O\Bigl(\frac{1}{\sqrt n}\Bigr),
$$

uniformemente en $|x_k|\le C$. Luego $B=e^{-x_k^2/2}(1+o(1))$.

**Paso 4.** Multiplicando, $P(S_n=k)=\dfrac{e^{-x_k^2/2}}{\sqrt{2\pi npq}}(1+o(1))$, con el $o(1)$ uniforme en $|x_k|\le C$, que es [(13.4)](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#eq:prob13-local). $\blacksquare$

∎

*Diagrama: **La demostración local, en cuatro pasos.** Un diagrama de flujo de arriba abajo: la masa binomial con tres factoriales; Stirling los cambia por raíces y potencias; la raíz da $1/\sqrt{2\pi npq}$ porque $k/n\to p$; el logaritmo del resto se desarrolla con $\log(1+u)=u-u^2/2+\dots$; los términos de primer orden se cancelan y queda $-x^2/2$; la salida es $\varphi(x_k)/\sqrt{npq}$. Al costado, por qué hace falta $|x_k|\le C$: para que $\delta/n$ sea chico y el resto de Taylor sea $O(1/\sqrt n)$ uniforme.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-5))

**Teorema 13.9** (De Moivre-Laplace, forma integral). Si $S_n\sim\text{Bin}(n,p)$ con $0<p<1$, para todos $a<b$,

$$
\lim_{n\to\infty}P\Bigl(a\le\frac{S_n-np}{\sqrt{npq}}\le b\Bigr)=\Phi(b)-\Phi(a)=\int_a^b\varphi(x)\,dx.\tag{13.5}
$$

La idea: la probabilidad es la suma de las masas con $x_k\in[a,b]$; por la forma local, cada masa es $\varphi(x_k)$ por el paso $1/\sqrt{npq}$ entre dos $x_k$ consecutivos, y la suma es una suma de Riemann de $\varphi$.

**Demostración · [Teorema 13.9](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#prob13-dml).** Sea $h=1/\sqrt{npq}$, que es exactamente la distancia entre dos valores consecutivos $x_k$ y $x_{k+1}$. Con $C=\max(|a|,|b|)$, la forma local da

$$
P\Bigl(a\le\tfrac{S_n-np}{\sqrt{npq}}\le b\Bigr)=\sum_{k:\,a\le x_k\le b}h\,\varphi(x_k)\,(1+\eta_n(k)).
$$

Por la uniformidad, $\bigl|\sum h\,\varphi(x_k)\,\eta_n(k)\bigr|\le\max|\eta_n|\cdot\sum h\,\varphi(x_k)$, y la suma $\sum h\,\varphi(x_k)$ está acotada por $(b-a+h)\max\varphi$; luego ese término tiende a $0$. Lo que queda, $\sum_{a\le x_k\le b}h\,\varphi(x_k)$, es una suma de Riemann de $\varphi$ sobre $[a,b]$ con puntos separados por $h\to0$ (salvo a lo sumo un trozo de largo menor que $h$ en cada extremo, que aporta $O(h)$). Como $\varphi$ es continua, converge a $\int_a^b\varphi$. $\blacksquare$

∎

El mismo resultado vale para intervalos abiertos o semiabiertos, y para $a=-\infty$: como la masa de la binomial fuera de $|x_k|\le C$ es menor que $1/C^2$ por Chebyshev, y la de $\varphi$ también es chica, se puede tomar $C$ grande primero y $n$ grande después. Así $P(S_n\le np+x\sqrt{npq})\to\Phi(x)$ para todo $x$.

**Ejemplo 13.10** (cien lanzamientos de una moneda). Con $S\sim\text{Bin}(100;0{,}5)$, la media es $50$ y la desviación $5$. La forma local da $P(S=55)\approx\varphi(1)/5=0{,}04839$, frente al exacto $0{,}04847$. Para la acumulada, el valor exacto es $P(S\le55)=0{,}8644$. La normal evaluada en $55$ da $\Phi\bigl((55-50)/5\bigr)=\Phi(1)=0{,}8413$, un error de 2,3 puntos. Evaluada en $55{,}5$, el borde derecho de la barra de $55$, da $\Phi(1{,}1)=0{,}8643$: el error baja a una diezmilésima.

*Diagrama: **La corrección por continuidad, en una barra.** Las barras de $\text{Bin}(100;0{,}5)$ entre 40 y 60, cada una de ancho 1 centrada en su entero, con la densidad $N(50,25)$ encima. Las barras hasta 55 están sombreadas. La normal acumulada hasta 55 deja afuera la mitad derecha de la barra de 55 (una franja marcada en naranja); hasta 55,5 la incluye entera. Rótulos: exacta $0{,}8644$, sin corrección $0{,}8413$, con corrección $0{,}8643$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-4))

> **Laboratorio interactivo: De Moivre-Laplace: sube n y mira la binomial con la normal encima, y P(X ≤ k) con y sin corrección por continuidad**
>
> Mueve $n$, $p$ y el punto de corte $k$. La gráfica pinta las masas de $\text{Bin}(n,p)$ como barras de ancho 1, sombrea las que están hasta $k$ y dibuja encima la densidad normal con la misma media y varianza. La lectura da $P(X\le k)$ exacta, la normal en $k$ y en $k+\tfrac12$, y el error de cada una. Prueba $p=0{,}02$ con $n=200$: la binomial de los siniestros de la cartera es asimétrica y la campana le queda corrida.
>
> Cada barra ocupa el intervalo [j − ½, j + ½]. Evaluar la normal en k deja afuera media barra; en k + ½ la incluye entera.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-lab-4

## El teorema central del límite: enunciado y uso, con la corrección por continuidad

Una binomial es una suma de indicadores de Bernoulli independientes. Lo notable es que la forma de campana no depende de que los sumandos sean indicadores: aparece con sumandos uniformes, exponenciales, de cualquier distribución con varianza finita. Para enunciarlo hace falta un segundo modo de convergencia, que compara funciones de distribución.

**Definición 13.11** (convergencia en distribución). $Y_n$ **converge en distribución** (*converges in distribution*) a $Y$ si $F_{Y_n}(x)\to F_Y(x)$ en cada punto $x$ donde $F_Y$ es continua. Se escribe $Y_n\xrightarrow{d}Y$. Las variables pueden estar definidas en espacios distintos: solo importan sus distribuciones.

**Teorema 13.12** (teorema central del límite). Sean $X_1,X_2,\dots$ i.i.d. con media $\mu$ y varianza $0<\sigma^2<\infty$, y $S_n=X_1+\dots+X_n$. Entonces

$$
Z_n=\frac{S_n-n\mu}{\sigma\sqrt n}=\frac{\bar X_n-\mu}{\sigma/\sqrt n}\xrightarrow{d}N(0,1),\tag{13.6}
$$

es decir, $P(Z_n\le x)\to\Phi(x)$ para todo $x$.

Es el **teorema central del límite** (*central limit theorem*, TCL). El nombre se lo puso George Pólya en 1920: «central» porque ocupa el centro de la teoría. La demostración para sumandos cualesquiera con varianza finita se debe a Lyapunov (1901, con una hipótesis algo más fuerte) y a Lindeberg (1922); usa la función característica $\varphi_X(t)=E(e^{itX})$ y un teorema de continuidad que dice que la convergencia de las funciones características implica la convergencia en distribución. Todo eso está en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html). Aquí el teorema se enuncia y se usa. La idea, cuando existe la generatriz de momentos del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), cabe en una línea: si $Y=(X-\mu)/\sigma$, entonces $M_{Z_n}(t)=M_Y(t/\sqrt n)^n$ y

$$
\log M_{Z_n}(t)=n\log\Bigl(1+\frac{t^2}{2n}+o\bigl(\tfrac1n\bigr)\Bigr)\longrightarrow\frac{t^2}2,
$$

que es el logaritmo de la generatriz de $N(0,1)$; lo que falta, y no es poco, es justificar que la convergencia de generatrices dé la de distribuciones.

*Diagrama: **Sumas de uniformes que se vuelven campana.** Cuatro paneles pequeños con la densidad de $S_n=U_1+\dots+U_n$, con $U_i\sim U(0,1)$, estandarizada: $n=1$ es un rectángulo, $n=2$ un triángulo, $n=3$ tres arcos de parábola pegados y $n=4$ ya casi no se distingue de la normal estándar, dibujada punteada encima. Cada paso es una convolución del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) que suaviza la anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-7))

> **Laboratorio interactivo: Suma de variables: elige la distribución de partida y el número de sumandos, y mira cómo el histograma se vuelve normal**
>
> Elige la distribución de cada sumando (uniforme, dado, exponencial, Bernoulli con $p=0{,}1$ o el monto gamma de la cartera) y el número de sumandos $n$. Con semilla 2026 se simulan 20 000 sumas, se estandarizan con $n\mu$ y $\sigma\sqrt n$ y se dibuja su histograma con la densidad normal estándar encima. La lectura da $P(Z_n>1{,}645)$ simulada frente al $0{,}05$ de la normal y la mayor distancia entre la acumulada simulada y $\Phi$.
>
> Cada suma se estandariza: Zₙ = (Sₙ − nμ)/(σ√n). Si el TCL funciona, el histograma se pega a la campana. Mira primero el centro y después la cola sombreada.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-lab-2

**Corolario 13.13** (la aproximación normal de una suma). Con las hipótesis del [Teorema 13.12](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#prob13-tcl), para $n$ grande, $S_n$ tiene distribución aproximadamente $N(n\mu,n\sigma^2)$ y $\bar X_n$, aproximadamente $N(\mu,\sigma^2/n)$:

$$
P(S_n\le s)\approx\Phi\Bigl(\frac{s-n\mu}{\sigma\sqrt n}\Bigr).
$$

**Demostración · [Corolario 13.13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#prob13-aprox).** Es [(13.6)](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#eq:prob13-tcl) con $x=(s-n\mu)/(\sigma\sqrt n)$. El símbolo $\approx$ no tiene contenido preciso sin una cota del error; la sección siguiente da una. $\blacksquare$

∎

Cuando los $X_i$ toman valores enteros, $S_n$ también, y $P(S_n\le k)=P(S_n\le k+\tfrac12)$. La normal no distingue entre esos dos números, pero es mejor evaluarla en el punto medio entre $k$ y $k+1$: es la **corrección por continuidad** (*continuity correction*),

$$
P(S_n\le k)\approx\Phi\Bigl(\frac{k+\frac12-n\mu}{\sigma\sqrt n}\Bigr),\qquad P(S_n\ge k)\approx1-\Phi\Bigl(\frac{k-\frac12-n\mu}{\sigma\sqrt n}\Bigr).\tag{13.7}
$$

Así cada barra de la masa se compara con el área de la normal sobre el intervalo de ancho 1 que la barra ocupa, como en el ejemplo de los cien lanzamientos.

**Ejemplo 13.14** (los 385 lanzamientos). Volvamos a la moneda con error $0{,}05$ y confianza $95\,\%$. Por el TCL, $f_n$ es aproximadamente $N(p,\,p(1-p)/n)$, y

$$
P\bigl(|f_n-p|<\varepsilon\bigr)\approx2\Phi\Bigl(\frac{\varepsilon\sqrt n}{\sqrt{p(1-p)}}\Bigr)-1.
$$

Para que valga $0{,}95$ hace falta $\varepsilon\sqrt n/\sqrt{p(1-p)}\ge z=\Phi^{-1}(0{,}975)=1{,}96$, es decir, $n\ge z^2p(1-p)/\varepsilon^2$. En el peor caso, $p=1/2$: $n\ge1{,}96^2/(4\cdot0{,}0025)=384{,}1$, así que $n=385$. Con la binomial exacta y $p=1/2$, la probabilidad de equivocarse en $0{,}05$ o más con $n=385$ es $0{,}0526$: la aproximación es casi justa, a diferencia de Chebyshev.

**Observación 13.15** (La cartera: ocho o más siniestros en un mes). El número de siniestros del mes es $N\sim\text{Bin}(200;0{,}02)$, con media $4$ y varianza $3{,}92$ ([cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html)). La probabilidad exacta de un mes con ocho o más siniestros es $P(N\ge8)=0{,}0493$, y la de la Poisson de media 4 es $0{,}0511$. La normal con media $4$ y varianza $3{,}92$ da $1-\Phi(4/1{,}98)=0{,}0217$ sin corrección y $1-\Phi(3{,}5/1{,}98)=0{,}0385$ con corrección; si se usa la varianza $4$ de la Poisson, con corrección da $0{,}0401$. La corrección duplica la aproximación, pero aun así le falta una quinta parte: con $np=4$ la binomial es asimétrica a la derecha y la cola derecha pesa más que la de la campana.

*Diagrama: **¿Se puede usar la aproximación normal?** Un diagrama de decisión. ¿La variable es una suma o un promedio de muchas piezas? Si no, no hay TCL. ¿Son independientes, o casi? Si no, hace falta otra versión. ¿Tienen varianza finita? Si no (Cauchy, Pareto con cola pesada), la suma no se vuelve normal. ¿Qué tan asimétricas son y qué parte de la distribución interesa? El centro se aproxima bien pronto; la cola pide un $n$ que crece con el cuadrado de la asimetría. ¿Los valores son enteros? Entonces, corrección por continuidad.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-6))

## Qué tan rápido: tamaño de muestra y límites de la aproximación

El TCL es un límite: no dice nada de un $n$ concreto. La regla escolar «con $n\ge30$ ya es normal» no viene de ningún teorema, y falla en los casos que más importan, las colas de distribuciones asimétricas. El resultado que da una cota es el siguiente.

**Teorema 13.16** (Berry-Esseen). Si además $\rho=E|X_1-\mu|^3<\infty$, para todo $n$ y todo $x$,

$$
\bigl|P(Z_n\le x)-\Phi(x)\bigr|\le\frac{C\,\rho}{\sigma^3\sqrt n},\tag{13.8}
$$

con una constante universal $C$; Shevtsova (2011) demostró que $C\le0{,}4748$ sirve.

Lo demostraron por separado Andrew Berry (1941) y Carl-Gustav Esseen (1942); la demostración está en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html). Dice dos cosas. La primera, que el error baja como $1/\sqrt n$: para dividirlo por diez hacen falta cien veces más sumandos. La segunda, que la constante depende de $\rho/\sigma^3$, un pariente de la **asimetría** (*skewness*) $\gamma=E(X-\mu)^3/\sigma^3$. El primer término del error, cuando se desarrolla con más cuidado, es proporcional a $\gamma/\sqrt n$, así que para un error fijo el $n$ necesario crece como $\gamma^2$.

**Ejemplo 13.17** (cuántos sumandos para la cola del 5 %). Sumandos gamma con forma $\alpha$ tienen asimetría $\gamma=2/\sqrt\alpha$, y la suma de $n$ de ellos es exactamente gamma con forma $n\alpha$ ([cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)), así que el error de la normal se calcula sin simular. Se mira la cola derecha que la normal pone en $5\,\%$, $P(Z_n>1{,}645)$, y se busca el primer $n$ desde el cual el error es menor que un punto porcentual:

| $\alpha$ | asimetría $\gamma$ | $n$ necesario |
|---|---|---|
| 25 | 0,4 | 1 |
| 4 | 1 | 6 |
| 1 (exponencial) | 2 | 23 |
| 0,25 | 4 | 92 |
| 0,1 | 6,3 | 228 |

Al duplicar la asimetría el $n$ se multiplica por cuatro, como predice el término $\gamma/\sqrt n$. Para la cola del $1\,\%$ los números son menores (15 para la exponencial) porque el error absoluto es menor, pero el error **relativo**, el que importa al reservar capital, es mayor.

*Diagrama: **El $n$ que hace falta crece con el cuadrado de la asimetría.** Un gráfico de puntos en escala logarítmica en los dos ejes: en el horizontal la asimetría $\gamma$ de los sumandos gamma, de 0,4 a 6,3; en el vertical el primer $n$ desde el cual la cola del $5\,\%$ falla menos de un punto. Los puntos (0,4; 1), (1; 6), (2; 23), (4; 92) y (6,3; 228) caen casi sobre una recta de pendiente 2, la de $n\approx5{,}75\,\gamma^2$. Una línea horizontal punteada marca la regla escolar $n=30$, que solo sirve a la izquierda de $\gamma\approx2{,}3$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-10))

> **Laboratorio interactivo: ¿Cuántos datos hacen falta? Elige la asimetría de la distribución de partida y mira desde qué n la aproximación normal de la cola falla menos de un punto porcentual**
>
> Mueve la forma $\alpha$ de los sumandos gamma, y con ella la asimetría $2/\sqrt\alpha$, y elige la cola ($5\,\%$ o $1\,\%$). La gráfica de arriba muestra la densidad exacta de la suma estandarizada para el $n$ que elijas, con la normal encima y las dos colas sombreadas. La de abajo da el error de la cola en función de $n$, en escala logarítmica, con la franja de un punto porcentual. La lectura dice desde qué $n$ el error queda dentro de la franja y compara con la regla «$n\ge30$».
>
> La suma de n gammas de forma α es una gamma de forma nα, así que el error se calcula exacto, sin simular. La asimetría de cada sumando es 2/√α; la de la suma, 2/√(nα).
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-lab-5

### Práctica (en la terminal): Promedios de exponenciales para n = 1, 5 y 30

Vas a simular 10 000 promedios de $n$ variables exponenciales de media 1 para tres valores de $n$, estandarizarlos y compararlos con la normal estándar del TCL, en el centro y en las dos colas. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `tcl_exponencial.py` dentro de `probabilidad`.

```
"""Teorema central del límite con exponenciales: 10 000 promedios de n variables Exp(1) para n = 1, 5 y 30.

Uso: python tcl_exponencial.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

rng = np.random.default_rng(2026)
repeticiones = 10_000
z95 = stats.norm.ppf(0.95)                     # 1,645: deja 5 % en cada cola de la normal

fig, ejes = plt.subplots(1, 3, figsize=(12, 3.8), sharey=True)
print(" n   asimetría   P(Z > 1,645)   P(Z < -1,645)   distancia máxima")
for eje, n in zip(ejes, [1, 5, 30]):
    promedios = rng.exponential(scale=1.0, size=(repeticiones, n)).mean(axis=1)
    z = (promedios - 1.0) * np.sqrt(n)         # media 1 y desviación 1/sqrt(n): estandarizado
    derecha = np.mean(z > z95)
    izquierda = np.mean(z < -z95)
    ks = stats.kstest(z, "norm").statistic
    print(f"{n:2d}   {stats.skew(z):9.3f}   {derecha:12.4f}   {izquierda:13.4f}   {ks:12.4f}")
    eje.hist(z, bins=60, range=(-4, 6), density=True, alpha=0.6, label="promedios simulados")
    x = np.linspace(-4, 6, 400)
    eje.plot(x, stats.norm.pdf(x), lw=2, label="normal estándar")
    eje.set_title(f"n = {n}")
    eje.set_xlabel("(promedio − 1)·√n")
ejes[0].legend(fontsize=8)
print("La normal pone 0,0500 en cada cola.")
plt.tight_layout()
plt.savefig("tcl_exponencial.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python tcl_exponencial.py
```

3. Mira la tabla y la figura `tcl_exponencial.png`. La columna «distancia máxima» es la mayor diferencia entre la función de distribución empírica y $\Phi$, el estadístico de Kolmogorov-Smirnov, que SciPy calcula con `stats.kstest`.

**Qué observar:** con $n=1$ la cola derecha simulada pesa $0{,}0771$ y la izquierda $0{,}0000$ (una exponencial no baja de $0$, que está a una desviación de la media), con una asimetría de $1{,}90$ cerca de la teórica 2. Con $n=5$ las colas son $0{,}0633$ y $0{,}0113$; con $n=30$, $0{,}0561$ y $0{,}0399$, y la distancia máxima baja de $0{,}159$ a $0{,}030$. El centro ya se parece a la campana con $n=5$, pero las colas siguen torcidas con $n=30$: la derecha pesa más y la izquierda menos que en la normal, en el sentido de la asimetría, que baja como $2/\sqrt n$.

**Observación 13.18** (La cartera: la aproximación normal del total falla en la cola). El total del mes $S$ tiene media $6000$, desviación $3674{,}23$ y asimetría $\gamma\approx0{,}82$ (su tercer cumulante es $\lambda E(X^3)=4\cdot24\cdot750^3$). Es una suma de un número Poisson de montos, que con media $4$ es como sumar pocas piezas. La aproximación normal $N(6000;\,13\,500\,000)$ da $P(S>12\,000)=1-\Phi(1{,}633)=0{,}0512$; el valor exacto, sumando las densidades gamma de cada número de reclamos, es $0{,}0681$, y la simulación de 100 000 meses del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) dio $0{,}0682$. El cuantil del $95\,\%$ normal es $12\,044$ dólares, y el verdadero, $12\,801$ (simulado, $12\,795$): una reserva calculada con la normal quedaría corta en 750 dólares. Más lejos, en $P(S>20\,000)$, la normal da $0{,}00007$ y el exacto es $0{,}0020$, casi treinta veces más. Para el total de un año, que suma doce meses, la asimetría baja a $0{,}82/\sqrt{12}=0{,}24$ y la aproximación mejora: $P(T>95\,000)$ es $0{,}0354$ con la normal y $0{,}0417$ exacta. Por eso en seguros las colas se modelan con la distribución exacta, con simulación o con aproximaciones que corrigen la asimetría, y no con la campana.

*Diagrama: **La cola del total de la cartera.** La densidad exacta del total del mes $S$, una mezcla de gammas con un átomo de $0{,}0183$ en el cero (dibujado como una barra), y encima la normal $N(6000;\,13\,500\,000)$ punteada, que pone masa en los montos negativos. A la derecha de 12 000 las dos colas sombreadas: $0{,}0681$ la exacta y $0{,}0512$ la normal. Marcas en los dos cuantiles del $95\,\%$: 12 044 la normal y 12 801 la exacta.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-8))

## Las demostraciones con convergencia en distribución, la ley fuerte y Lindeberg-Feller están en Probabilidades avanzadas

Este capítulo se quedó en la versión elemental de los teoremas límite: la ley débil, demostrada con Chebyshev; De Moivre-Laplace, demostrado con Stirling, y el TCL, enunciado. Lo que sigue, que pide la teoría de la medida y la función característica, es de [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html):

- La **ley fuerte de los grandes números** (*strong law of large numbers*): $P(\bar X_n\to\mu)=1$, la convergencia de casi todas las trayectorias, no solo de las probabilidades. La demostró Émile Borel en 1909 para la moneda y Kolmogorov, para variables i.i.d. con media finita, en 1930.
- Los modos de convergencia (casi segura, en probabilidad, en media cuadrática, en distribución) y qué implica qué; el teorema de continuidad de Lévy para funciones características.
- El TCL para sumandos independientes **no** idénticos: la condición de Lindeberg (1922), que pide que ningún sumando pese en la varianza total, y su recíproco de Feller (1935).
- Las versiones vectoriales: el TCL multivariante, que lleva a la normal multivariante del [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html).

*Diagrama: **Lo que hay aquí y lo que hay después.** Dos columnas. A la izquierda, este capítulo: ley débil (Chebyshev, varianza finita), Bernoulli, De Moivre-Laplace local e integral, TCL enunciado, Berry-Esseen enunciado. A la derecha, Probabilidades avanzadas: ley débil de Khinchin (solo media finita), ley fuerte de Borel y Kolmogorov, modos de convergencia, teorema de continuidad de Lévy, TCL de Lindeberg-Feller, TCL multivariante. Flechas de cada resultado elemental al que lo generaliza.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#13-diagrama-9))

> **En la práctica.** **El margen de error de una encuesta y el de un Monte Carlo.** Cuando una encuesta de 1000 personas informa un «margen de error de $\pm3{,}1$ puntos con 95 % de confianza», está usando el TCL con el peor caso $p=1/2$: $1{,}96\cdot\sqrt{0{,}25/1000}=0{,}031$. Las pruebas A/B de las páginas web comparan dos proporciones con la misma aproximación normal, y los cálculos de tamaño de muestra son el del ejemplo de los 385 lanzamientos. En Monte Carlo, el error de estimar una esperanza con $n$ simulaciones baja como $\sigma/\sqrt n$, sin importar la dimensión del problema: es la razón de su éxito en finanzas y en física, y también de su lentitud, porque cada cifra decimal más cuesta cien veces más simulaciones. En Python, `scipy.stats.norm.ppf(0.975)` da el $1{,}96$ y `scipy.stats.binom.cdf` el valor exacto contra el que conviene comparar; en R, `pnorm`, `qnorm` y `pbinom`. En Lean, la biblioteca mathlib tiene la ley fuerte como `ProbabilityTheory.strong_law_ae`.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Un dado se lanza $n$ veces. Usa la ley débil para encontrar un $n$ que garantice, con probabilidad al menos $0{,}9$, que la frecuencia relativa del 6 esté a menos de $0{,}01$ de $1/6$. Compara con el $n$ que pide la aproximación normal.

**Pista.** La varianza de un indicador con $p=1/6$ es $5/36$. Para la normal, $\Phi^{-1}(0{,}95)=1{,}645$.

**Solución.** Chebyshev: $\frac{5/36}{n\cdot0{,}0001}\le0{,}1$ pide $n\ge13\,889$. Normal: $n\ge1{,}645^2\cdot\frac{5}{36}/0{,}0001=3759$. Chebyshev pide unas 3,7 veces más.

**Ejercicio 13.2** ★☆☆. Con $S\sim\text{Bin}(100;0{,}5)$, aproxima $P(45\le S\le55)$ con la normal, con y sin corrección por continuidad. El valor exacto es $0{,}7287$.

**Pista.** Con corrección, el intervalo de la normal es $[44{,}5;\ 55{,}5]$.

**Solución.** Sin corrección: $\Phi(1)-\Phi(-1)=0{,}6827$. Con corrección: $\Phi(1{,}1)-\Phi(-1{,}1)=0{,}7287$. Sin corrección se pierden media barra en cada extremo, unos 4,6 puntos.

**Ejercicio 13.3** ★★☆. Demuestra la ley débil para variables independientes con medias $\mu_i$ y varianzas $\sigma_i^2\le M$ acotadas, no necesariamente iguales: $\bar X_n-\frac1n\sum\mu_i\xrightarrow{P}0$.

**Pista.** Repite la demostración del [Teorema 13.2](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html#prob13-ley-debil) con $\operatorname{Var}(\bar X_n)\le M/n$.

**Solución.** $E(\bar X_n)=\frac1n\sum\mu_i$ y, por la independencia, $\operatorname{Var}(\bar X_n)=\frac1{n^2}\sum\sigma_i^2\le\frac Mn$. Chebyshev da $P\bigl(|\bar X_n-\frac1n\sum\mu_i|\ge\varepsilon\bigr)\le\frac M{n\varepsilon^2}\to0$.

**Ejercicio 13.4** ★★☆. La cartera tiene 200 pólizas con siniestro mensual de probabilidad $0{,}02$, independientes. Con la normal y la corrección por continuidad, aproxima la probabilidad de que en un año (2400 pólizas-mes) haya más de 60 siniestros. Di si esperas que la aproximación se quede corta o se pase.

**Pista.** El número anual es $\text{Bin}(2400;0{,}02)$: media $48$, varianza $47{,}04$. Más de 60 es $\ge61$.

**Solución.** $1-\Phi\bigl((60{,}5-48)/\sqrt{47{,}04}\bigr)=1-\Phi(1{,}823)=0{,}0342$. La binomial es asimétrica a la derecha (asimetría $0{,}14$), así que la normal tiende a quedarse corta en la cola derecha; el valor exacto es $0{,}0380$.

**Ejercicio 13.5** ★★☆. Sea $\bar X_n$ el promedio de $n$ variables i.i.d. de Cauchy estándar. Usando que $\bar X_n$ es otra vez Cauchy estándar, calcula $P(|\bar X_n|\ge1)$ para todo $n$ y explica qué hipótesis de la ley débil falla.

**Pista.** La función de distribución de la Cauchy estándar es $\tfrac12+\tfrac1\pi\arctan x$.

**Solución.** $P(|\bar X_n|\ge1)=2\bigl(1-F(1)\bigr)=2\bigl(\tfrac12-\tfrac14\bigr)=\tfrac12$ para todo $n$: no tiende a $0$. La Cauchy no tiene media (la integral de $|x|$ contra su densidad diverge), y con más razón no tiene varianza; ni Chebyshev ni Khinchin se aplican.

**Ejercicio 13.6** ★★☆. Con la forma local de De Moivre-Laplace, aproxima $P(S=50)$ para $S\sim\text{Bin}(100;0{,}5)$ y $P(S=1000)$ para $S\sim\text{Bin}(2000;0{,}5)$. ¿Cómo baja la probabilidad del valor central con $n$?

**Pista.** En el centro $x_k=0$ y $\varphi(0)=1/\sqrt{2\pi}$.

**Solución.** $P(S=50)\approx\frac{1}{5\sqrt{2\pi}}=0{,}0798$ (exacta $0{,}0796$) y $P(S=1000)\approx\frac{1}{\sqrt{500}\sqrt{2\pi}}=0{,}0178$. En general, $P(S_n=n/2)\approx\sqrt{2/(\pi n)}$: baja como $1/\sqrt n$, aunque la mitad sea el valor más probable.

**Ejercicio 13.7** ★★★. Demuestra que si $Y_n\xrightarrow{P}c$ y $g$ es continua en $c$, entonces $g(Y_n)\xrightarrow{P}g(c)$. Úsalo para mostrar que $f_n(1-f_n)\xrightarrow{P}p(1-p)$ en el teorema de Bernoulli.

**Pista.** Dado $\varepsilon$, la continuidad da un $\delta$ con $|y-c|<\delta\Rightarrow|g(y)-g(c)|<\varepsilon$. Compara los sucesos.

**Solución.** Con ese $\delta$, el suceso $\{|g(Y_n)-g(c)|\ge\varepsilon\}$ está contenido en $\{|Y_n-c|\ge\delta\}$, cuya probabilidad tiende a $0$. Con $g(y)=y(1-y)$, continua, y $f_n\xrightarrow{P}p$, sale $f_n(1-f_n)\xrightarrow{P}p(1-p)$: la varianza estimada converge a la verdadera, que es lo que permite usar $f_n(1-f_n)$ en lugar de $p(1-p)$ en un intervalo de confianza.

**Ejercicio 13.8** ★★★. Sea $X\sim\text{Poi}(\lambda)$. Demuestra con generatrices de momentos que $(X-\lambda)/\sqrt\lambda$ tiene generatriz que tiende a $e^{t^2/2}$ cuando $\lambda\to\infty$, y aproxima $P(X\le95)$ para $\lambda=100$ con corrección por continuidad.

**Pista.** $M_X(t)=\exp\bigl(\lambda(e^t-1)\bigr)$. Desarrolla $e^{t/\sqrt\lambda}$ hasta el término cuadrático.

**Solución.** $\log M_{(X-\lambda)/\sqrt\lambda}(t)=\lambda\bigl(e^{t/\sqrt\lambda}-1\bigr)-t\sqrt\lambda=\lambda\bigl(\tfrac{t}{\sqrt\lambda}+\tfrac{t^2}{2\lambda}+O(\lambda^{-3/2})\bigr)-t\sqrt\lambda=\tfrac{t^2}2+O(\lambda^{-1/2})\to\tfrac{t^2}{2}$. Para $\lambda=100$: $\Phi\bigl((95{,}5-100)/10\bigr)=\Phi(-0{,}45)=0{,}3264$; el valor exacto es $0{,}3312$.

## Con la IA

### Prompt para la IA: ¿Aplica el TCL aquí?

```
Dame seis situaciones (conteos, montos, tiempos, promedios de encuestas, máximos, cocientes) sin decirme si la aproximación normal sirve. Para cada una yo diré si es una suma de muchas piezas, si las piezas son independientes, si tienen varianza finita y si la parte que importa es el centro o la cola. Corrígeme con un cálculo concreto cuando me equivoque.
```

### Prompt para la IA: Revisa mi demostración de la ley débil

```
Te voy a pasar mi demostración de una ley débil de los grandes números. Revisa que diga dónde usa la no correlación, que la varianza del promedio esté bien calculada, que la cota de Chebyshev se aplique a la variable correcta y que el límite se tome con $\varepsilon$ fijo. Señala el primer paso equivocado sin darme la demostración correcta.
```

## La idea clave

El promedio de $n$ variables no correlacionadas con varianza finita tiene una varianza $n$ veces menor, y Chebyshev convierte eso en la ley débil: el promedio se queda cerca de la media con probabilidad que tiende a 1. Con indicadores es el teorema de Bernoulli, que justifica estimar una probabilidad por una frecuencia. De Moivre-Laplace, demostrado con Stirling, dice cómo se reparte el error de la binomial, y el teorema central del límite dice que ese reparto en campana aparece con sumandos de cualquier distribución con varianza finita. La velocidad depende de la asimetría: el centro se vuelve normal pronto, la cola tarda, y en la cartera la normal subestima los meses malos. **El promedio se estabiliza y la suma estandarizada se vuelve normal, sin importar mucho de dónde vienen las variables.**

## Pruébate

### Pruébate

- **¿Qué hipótesis usa la ley débil en la versión de Chebyshev?**
  Respuesta: Misma media, misma varianza finita y covarianzas cero entre cada par; no hace falta independencia completa.
- **¿Cómo baja el ancho de la banda de Chebyshev con $n$?**
  Respuesta: Como $1/\sqrt n$: para reducir el error a la mitad hay que cuadruplicar los datos.
- **¿Cuántos lanzamientos de una moneda pide Chebyshev para un error de 0,05 con 95 % de confianza, y cuántos el TCL?**
  Respuesta: 2000 y 385.
- **¿Qué es la corrección por continuidad?**
  Respuesta: Evaluar la normal en $k+\tfrac12$ para aproximar $P(S\le k)$ de una variable entera, de modo que cada barra se compare con el área de la normal sobre su intervalo de ancho 1.
- **¿Por qué el promedio de variables de Cauchy no se estabiliza?**
  Respuesta: Porque la Cauchy no tiene media; el promedio de $n$ Cauchy estándar es otra Cauchy estándar.
- **¿Cómo crece el $n$ necesario para la aproximación normal de una cola con la asimetría?**
  Respuesta: Como el cuadrado de la asimetría: el error de la cola es del orden de $\gamma/\sqrt n$.
- **¿La normal sobrestima o subestima $P(S>12\,000)$ en la cartera?**
  Respuesta: La subestima: da $0{,}0512$ frente a $0{,}0681$, porque el total es asimétrico a la derecha.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se demuestra la fórmula de Stirling y de dónde sale el factor $\sqrt{2\pi}$?
   Pista: busca «Stirling formula proof Wallis product» o «Laplace method Stirling».
2. ¿Qué es la aproximación de Edgeworth y cómo corrige la normal con la asimetría?
   Pista: busca «Edgeworth expansion skewness correction central limit theorem».
3. ¿Qué distribuciones aparecen como límite de sumas cuando la varianza es infinita?
   Pista: busca «stable distributions generalized central limit theorem».
4. ¿Qué es la aproximación normal con potencia (*normal power*) que se usa en seguros para el total de reclamos?
   Pista: busca «normal power approximation aggregate claims».
5. ¿Por qué el intervalo de Wald para una proporción falla con $p$ cerca de 0 o de 1, y qué propusieron Wilson y Agresti-Coull?
   Pista: busca «Wilson score interval vs Wald interval coverage».

## Para saber más

### Para saber más

- [Central limit theorem](https://en.wikipedia.org/wiki/Central_limit_theorem) · enunciados, historia y variantes del TCL, en inglés
- [De Moivre–Laplace theorem](https://en.wikipedia.org/wiki/De_Moivre%E2%80%93Laplace_theorem) · la demostración con Stirling y la corrección por continuidad, en inglés
- [Berry–Esseen theorem](https://en.wikipedia.org/wiki/Berry%E2%80%93Esseen_theorem) · la cota del error y la historia de su constante, en inglés
- [Abraham de Moivre en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/De_Moivre/) · el matemático que encontró la curva normal en 1733, en inglés
- [Introduction to Probability, de Grinstead y Snell](https://math.dartmouth.edu/~prob/prob/prob.pdf) · libro libre; los capítulos 8 y 9 tratan la ley de los grandes números y el TCL, en inglés
- [Seeing Theory](https://seeing-theory.brown.edu/) · visualizaciones interactivas de probabilidad, con el TCL, de la Universidad Brown, en inglés
