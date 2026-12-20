---
titulo: "La naturaleza de la teoría de la probabilidad"
curso: "Probabilidad"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La naturaleza de la teoría de la probabilidad

*Lanza una moneda diez veces y puedes sacar siete caras; lánzala diez mil y la proporción de caras queda pegada a un medio. Nadie sabe qué saldrá en el próximo lanzamiento y, sin embargo, muchos lanzamientos juntos obedecen reglas firmes. Este capítulo recorre las situaciones que piden un modelo de azar (juegos, mediciones, seguros y colas), las tres maneras de entender qué es una probabilidad, la estabilidad de la frecuencia relativa que todo modelo debe respetar y el lenguaje con que se describe un experimento: el **espacio muestral**, los **sucesos** y sus operaciones. Termina con la historia que llevó de las cartas entre Pascal y Fermat a los axiomas de Kolmogorov.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

Este curso construye la teoría de la probabilidad como una teoría matemática: con definiciones, teoremas y demostraciones, igual que el análisis o el álgebra. Antes de escribir el primer axioma, en el [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html), conviene mirar qué se quiere modelar y qué le exige la experiencia a cualquier modelo. Este capítulo es ese recorrido. Supone lo que viste en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/14-probabilidad-discreta.html), donde se calcularon probabilidades contando en espacios finitos, y las operaciones con conjuntos de [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/04-conjuntos-y-operaciones.html).

## Situaciones que requieren modelos probabilísticos: juegos, mediciones, seguros y colas

> **Imagínalo así.** El dueño de una panadería no sabe quién entrará mañana por la puerta ni qué pedirá cada cliente. Pero sabe que un viernes vende entre 180 y 220 panes, casi nunca menos, casi nunca más. Lo individual es imprevisible; lo colectivo, no. Un modelo probabilístico es la manera de razonar con exactitud sobre esa mezcla de ignorancia y regularidad.

Cuatro familias de situaciones dieron origen a la teoría y siguen siendo sus mejores ejemplos.

**Los juegos de azar.** Un dado, una ruleta o una baraja bien mezclada tienen una simetría física: ninguna cara del dado es preferida por su forma. En una ruleta europea hay 37 casillas, 18 de ellas rojas, y la simetría sugiere que el rojo sale 18 de cada 37 veces a la larga. Fueron el primer laboratorio porque sus resultados se pueden enumerar.

**Las mediciones.** Si mides diez veces la longitud de una mesa con una cinta, obtienes diez números parecidos y distintos. Gauss, en 1809, modeló esos errores con la curva que hoy lleva su nombre, la normal del [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html), y con ella justificó el método de mínimos cuadrados.

**Los seguros.** Una aseguradora no sabe qué asegurado chocará este mes, pero sí cuántos choques suele haber entre miles de pólizas, y con eso fija la prima. En 1693 Edmond Halley publicó una tabla de mortalidad de la ciudad de Breslau para calcular el precio de las rentas vitalicias. Hoy la tarificación de un seguro de auto separa dos modelos: el de la **frecuencia** (*frequency*), cuántos reclamos hay, y el de la **severidad** (*severity*), cuánto cuesta cada uno.

**Las colas.** En 1909 el ingeniero danés Agner Krarup Erlang, de la compañía telefónica de Copenhague, publicó un estudio de las llamadas que llegan a una central: cuántas líneas hacen falta para que casi nadie encuentre ocupado. Las mismas ideas dimensionan hoy los centros de llamadas, los servidores de una página web y las cajas de un supermercado.

*Diagrama: **Cuatro situaciones, un mismo rasgo.** Cuatro tarjetas en fila: juegos (un dado), mediciones (diez marcas alrededor del valor verdadero), seguros (una cuadrícula de pólizas con algunas marcadas) y colas (llamadas que llegan a una central). Debajo de cada tarjeta, lo que no se sabe y lo que sí: qué cara saldrá o la proporción de cada cara; el error de una medición o su dispersión; quién chocará o cuántos choques habrá; cuándo llega la próxima llamada o cuántas llegan por hora. Abajo, el rasgo común: el resultado de cada repetición es imprevisible y el comportamiento de muchas repeticiones es estable.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-1))

En las cuatro, el resultado de cada repetición es imprevisible, y el de muchas repeticiones juntas es estable. No importa si el fenómeno es «realmente» azaroso: una moneda obedece las leyes de Newton, y aun así su resultado depende de diferencias tan pequeñas en la fuerza del pulgar que nadie puede controlarlas. El modelo probabilístico no se pronuncia sobre la causa última; describe la regularidad.

**Observación 1.1** (La cartera). Una aseguradora ficticia, Seguros Ejemplo, tiene una pequeña cartera de **200 pólizas de auto**. Este curso la usa de hilo: cada capítulo le agrega una pieza al modelo. La primera pieza es la más simple. En un mes, cada póliza tiene o no tiene un siniestro, y la experiencia de la aseguradora dice que, mes a mes, alrededor del 2 % de las pólizas lo tiene. El modelo que el curso fija para eso es que cada póliza tiene siniestro con probabilidad $p=0{,}02$, de manera independiente de las demás (la independencia se define en el [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html)). En este capítulo la cartera solo aporta un experimento y sus sucesos; los números llegan después.

## Concepciones de la probabilidad: clásica, frecuencial y subjetiva

¿Qué quiere decir «la probabilidad de cara es un medio»? Hay tres respuestas clásicas, y cada una funciona bien en algunos problemas y mal en otros.

**Definición 1.2** (probabilidad clásica o de Laplace). Si un experimento tiene un número finito de resultados posibles y no hay razón para preferir ninguno, la **probabilidad clásica** (*classical probability*) de un suceso $A$ es

$$
P(A)=\frac{\text{número de casos favorables a }A}{\text{número de casos posibles}}.\tag{1.1}
$$

Laplace la puso como primer principio en su *Ensayo filosófico sobre las probabilidades* (1814). Con dos dados hay 36 pares igualmente posibles, y la suma 7 sale en seis de ellos: $(1,6),(2,5),\dots,(6,1)$, así que su probabilidad clásica es $6/36=1/6$.

La definición tiene tres límites. Es **circular**: «no hay razón para preferir» quiere decir «igualmente probables», que es lo que se quería definir. No se aplica a un dado cargado, donde los casos no son simétricos. Y no se aplica cuando los resultados son infinitos, como el tiempo de espera de una llamada.

La segunda respuesta mira la experiencia. Si un experimento se puede repetir en condiciones iguales, la **probabilidad frecuencial** (*frequentist probability*) de $A$ es el valor al que tiende la proporción de veces que ocurre $A$ cuando el número de repeticiones crece. Richard von Mises la propuso como definición en 1919. Sus límites también son serios: nadie puede repetir un experimento infinitas veces para comprobar que el límite existe, y hay sucesos que no se repiten, como que un candidato gane una elección concreta o que un puente resista cien años.

La tercera respuesta mira a quien razona. La **probabilidad subjetiva** (*subjective probability*) de $A$ para una persona es su grado de creencia en $A$, medido por el precio que considera justo por un boleto que paga 1 si ocurre $A$ y 0 si no. Frank Ramsey (1926) y Bruno de Finetti (1931) la desarrollaron, y es la base de la [estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html). Se aplica a sucesos únicos, pero dos personas pueden asignar probabilidades distintas al mismo suceso. Lo que sí se les puede exigir es **coherencia** (*coherence*): que nadie pueda armar con sus precios una combinación de apuestas que les haga perder pase lo que pase, una **apuesta holandesa** (*Dutch book*).

**Teorema 1.3** (apuesta holandesa para una partición). Sean $A_1,\dots,A_k$ sucesos de los que ocurre exactamente uno, y $q_1,\dots,q_k$ los precios que una persona considera justos para los boletos que pagan 1 si ocurre $A_i$; la persona acepta comprar o vender cualquier cantidad de boletos a esos precios. Si $q_1+\dots+q_k\ne1$, un adversario puede elegir apuestas con las que la persona pierde la misma cantidad positiva, ocurra lo que ocurra. Si los precios son no negativos y suman 1, ninguna elección de apuestas le garantiza una pérdida.

La idea: comprar un boleto de cada suceso es comprar un pago seguro de 1; si ese paquete no cuesta exactamente 1, alguien gana con certeza comprándolo o vendiéndolo.

**Demostración · [Teorema 1.3](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#prob01-holandesa).** Sea $s=q_1+\dots+q_k$. Si $s>1$, el adversario le **vende** a la persona $c>0$ boletos de cada $A_i$. La persona paga $cs$ y, como ocurre exactamente uno de los sucesos, cobra $c$: su ganancia es $c(1-s)<0$ en todos los casos. Si $s<1$, el adversario le **compra** $c$ boletos de cada $A_i$: la persona cobra $cs$ y paga $c$, con ganancia $c(s-1)<0$ en todos los casos.

Si $s=1$, considera apuestas cualesquiera: la persona compra $c_i$ boletos de $A_i$ (un $c_i$ negativo es una venta). Si ocurre $A_j$, su ganancia es $g_j=c_j-\sum_i c_iq_i$. El promedio de las ganancias ponderado por los precios es

$$
\sum_j q_jg_j=\sum_j q_jc_j-\Bigl(\sum_j q_j\Bigr)\Bigl(\sum_i c_iq_i\Bigr)=\sum_j q_jc_j-\sum_i c_iq_i=0.
$$

Si los precios son no negativos y suman 1, un promedio ponderado igual a 0 no puede venir de números todos negativos: algún $g_j\ge0$, y la pérdida no está garantizada. $\blacksquare$

∎

> **Laboratorio interactivo: Probabilidad subjetiva como apuesta: fija tus probabilidades para tres sucesos, acepta apuestas a esas cuotas y mira cómo un adversario te gana seguro si no suman uno**
>
> Un partido de fútbol termina en victoria del local, empate o victoria del visitante. Mueve tus tres precios justos y la cantidad de boletos que el adversario negocia. Las barras muestran tu ganancia en cada resultado: si los precios no suman 1, las tres son negativas e iguales. Pulsa «Jugar 20 partidos» para verlo con resultados simulados con semilla; la lectura da la suma de tus precios, la pérdida segura por partido y la pérdida acumulada.
>
> Cada boleto paga 1 si ocurre su suceso y 0 si no; los precios van de 0 a 1 (aquí, en centésimos). Si tus precios suman más de 1, el adversario te vende un boleto de cada resultado; si suman menos, te los compra.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-lab-3

El mismo argumento, aplicado a dos sucesos incompatibles y a su unión, muestra que un apostador coherente también debe sumar los precios de sucesos que no pueden ocurrir juntos ([Ejercicio 1.6](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#prob01-ejr-holandesa)).

*Diagrama: **Tres concepciones de la probabilidad.** Una tabla con tres columnas, clásica, frecuencial y subjetiva, y cuatro filas: qué es la probabilidad (casos favorables entre posibles; límite de la frecuencia relativa; precio justo de una apuesta), dónde funciona (juegos simétricos; experimentos repetibles; sucesos únicos), qué falla (es circular y solo finita; el límite no se puede verificar; depende de la persona) y quién la propuso (Laplace, 1814; von Mises, 1919; Ramsey, 1926, y de Finetti, 1931). En la fila final, que atraviesa las tres columnas: las tres cumplen las mismas reglas, $0\le P\le1$, $P(\Omega)=1$ y la suma para sucesos incompatibles.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-2))

Las tres concepciones no se ponen de acuerdo en qué **es** una probabilidad, pero sí en cómo se **calcula** con ella: en las tres, la probabilidad está entre 0 y 1, el suceso seguro vale 1 y la probabilidad de que ocurra uno de dos sucesos incompatibles es la suma de las dos. La salida de Kolmogorov fue tomar esas reglas como axiomas y no decir nada más. La teoría vale entonces para cualquiera de las tres interpretaciones, y cada una decide cómo se conecta con el mundo.

## La frecuencia relativa y su estabilidad: lo que el modelo debe respetar

La concepción frecuencial no sirve como definición, pero describe un hecho de la experiencia que ningún modelo puede contradecir.

**Definición 1.4** (frecuencia relativa). Si un experimento se repite $n$ veces y el suceso $A$ ocurre en $n_A$ de ellas, la **frecuencia relativa** (*relative frequency*) de $A$ es $f_n(A)=n_A/n$.

**Proposición 1.5** (las reglas de la frecuencia relativa). Para cualquier serie de $n$ repeticiones:

(a) $0\le f_n(A)\le1$ para todo suceso $A$;

(b) $f_n(\Omega)=1$, donde $\Omega$ es el suceso «ocurre alguno de los resultados posibles»;

(c) si $A$ y $B$ no pueden ocurrir a la vez, $f_n(A\cup B)=f_n(A)+f_n(B)$.

**Demostración · [Proposición 1.5](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#prob01-prop-frecuencia).** (a) $n_A$ cuenta repeticiones, así que $0\le n_A\le n$; divide por $n$. (b) En cada repetición ocurre algún resultado, así que $n_\Omega=n$. (c) Si $A$ y $B$ no ocurren juntos, cada repetición en que ocurre «$A$ o $B$» es de exactamente uno de los dos tipos, y las repeticiones se reparten sin contarse dos veces: $n_{A\cup B}=n_A+n_B$. Divide por $n$. $\blacksquare$

∎

Estas tres reglas son las mismas que comparten las tres concepciones, y son las que el [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html) convierte en axiomas. La razón es esta: si las probabilidades deben parecerse a las frecuencias de series largas, deben cumplir las reglas que las frecuencias cumplen siempre.

Lo segundo que se observa es la **estabilidad**. Durante la Segunda Guerra Mundial, el matemático John Kerrich, internado en Dinamarca, lanzó una moneda 10 000 veces y obtuvo 5067 caras: una frecuencia de 0,5067. Con pocos lanzamientos la frecuencia salta mucho; con muchos, se queda cerca de un valor. El laboratorio lo muestra con la semilla 2026.

> **Laboratorio interactivo: Lanza una moneda 10, 100 y 10 000 veces y mira la frecuencia relativa de caras estabilizarse alrededor de un valor**
>
> Elige hasta dónde llega la serie (10, 100 o 10 000 lanzamientos) y la probabilidad de cara de la moneda. La curva es la frecuencia relativa de caras tras cada lanzamiento, en escala logarítmica, con la línea del valor $p$ y una banda gris que se angosta como $1/\sqrt n$. Activa «Cinco series» para ver otras cuatro series con semillas distintas: al principio se separan, después se juntan. La lectura da el número de caras, la frecuencia y su distancia a $p$, con la semilla.
>
> El eje horizontal está en escala logarítmica: cada marca multiplica por 10 el número de lanzamientos. La banda gris es p ± 2·√(p(1 − p)/n), el ancho típico de las oscilaciones que el cap. 13 explica.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-lab-1

*Diagrama: **Diez series de mil lanzamientos de un dado.** La frecuencia relativa del 6 en diez series simuladas con `numpy` y la semilla 2026, con el eje horizontal en escala logarítmica de 1 a 1000 y la recta punteada en $1/6$. A los 10 lanzamientos las series van de 0 a 0,5; a los 100, de 0,13 a 0,21; a los 1000, de 0,156 a 0,180. Las curvas forman un embudo que se cierra alrededor de $1/6$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-3))

La estabilidad no dice que la frecuencia **llegue** a $1/2$ ni que se acerque de manera monótona: dice que las oscilaciones se achican. Dentro del modelo, ese hecho se vuelve un teorema, la ley de los grandes números del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html), que dice además cuánto se achican: el error típico es del orden de $1/\sqrt n$. Sin esa estabilidad el modelo no tendría cómo contrastarse con la experiencia, y por eso la tomamos como la propiedad que el modelo debe respetar.

> **Laboratorio interactivo: Predice la frecuencia: antes de lanzar 50 veces, apuesta un intervalo para la proporción de caras y luego mira en cuántas de 100 repeticiones con semilla acertaste**
>
> Mueve los extremos de tu intervalo para la proporción de caras en 50 lanzamientos de una moneda justa. Pulsa «Lanzar 100 series de 50»: el histograma muestra las 100 proporciones simuladas y, encima, las barras de la fórmula exacta (la binomial del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html)). La lectura compara cuántas series cayeron en tu intervalo con la probabilidad que da la fórmula. Prueba un intervalo angosto alrededor de 0,5 y uno ancho.
>
> Las barras cuentan cuántas de las 100 series dieron cada proporción de caras k/50. Las marcas oscuras son lo que predice la fórmula: 100 · P(X = k), con X binomial de parámetros 50 y 1/2. Con la misma semilla salen las mismas 100 series; «Otra semilla» lanza otras.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-lab-5

### Práctica (en la terminal): Diez series de mil lanzamientos de un dado

Vas a crear la carpeta de prácticas del curso, `probabilidad`, con su entorno virtual, y a simular diez series de mil lanzamientos de un dado. Necesitas Python 3.10 o más reciente. Todas las prácticas del curso usan esta carpeta; estos comandos la crean e instalan NumPy, SciPy, Matplotlib y SymPy.

```
# Windows
mkdir $HOME\probabilidad
cd $HOME\probabilidad
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib sympy

# macOS y Linux
mkdir -p ~/probabilidad
cd ~/probabilidad
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib sympy
```

1. Guarda este programa como `frecuencia_dado.py` dentro de `probabilidad`.

```
"""Diez series de mil lanzamientos de un dado: la frecuencia relativa del 6 se estabiliza.

Uso: python frecuencia_dado.py
"""
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(2026)          # semilla fija: el experimento se puede repetir
series, n = 10, 1000
tiradas = rng.integers(1, 7, size=(series, n))   # enteros de 1 a 6
seis = tiradas == 6
frec = seis.cumsum(axis=1) / np.arange(1, n + 1)  # frecuencia relativa del 6 tras cada lanzamiento

print("serie   n=10    n=100   n=1000")
for i in range(series):
    print(f"{i + 1:5}   {frec[i, 9]:.3f}   {frec[i, 99]:.3f}   {frec[i, 999]:.3f}")
for k in (10, 100, 1000):
    col = frec[:, k - 1]
    print(f"n = {k:4}: la más baja {col.min():.3f}, la más alta {col.max():.3f}, "
          f"separación {col.max() - col.min():.3f}")
print("1/6 =", round(1 / 6, 4))

fig, eje = plt.subplots(figsize=(8, 4.5))
x = np.arange(1, n + 1)
for i in range(series):
    eje.plot(x, frec[i], lw=1)
eje.axhline(1 / 6, color="black", ls="--", label="1/6")
eje.set_xscale("log")
eje.set_ylim(0, 0.5)
eje.set_xlabel("número de lanzamientos (escala logarítmica)")
eje.set_ylabel("frecuencia relativa del 6")
eje.set_title("Diez series de mil lanzamientos con semilla 2026")
eje.legend()
plt.tight_layout()
plt.savefig("frecuencia_dado.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python frecuencia_dado.py
```

3. Mira la tabla de la terminal y la figura `frecuencia_dado.png`.

**Qué observar:** a los 10 lanzamientos las frecuencias del 6 van de 0 a 0,5 (cuatro series no tienen ni un 6); a los 100, de 0,13 a 0,21; a los 1000, de 0,156 a 0,180, alrededor de $1/6=0{,}1667$. La separación entre la serie más alta y la más baja pasa de 0,5 a 0,08 y a 0,024: se divide por algo más de tres cada vez que $n$ se multiplica por diez, como pide la regla de $1/\sqrt n$. Cambia `2026` por otro entero: las series cambian, el embudo no.

## Experimento aleatorio, espacio muestral y sucesos, caso discreto y caso continuo

Para razonar con exactitud hay que fijar qué se observa. El primer paso de todo modelo es escribir la lista de resultados posibles.

**Definición 1.6** (experimento aleatorio y espacio muestral). Un **experimento aleatorio** (*random experiment*) es un procedimiento que se puede repetir, al menos en principio, cuyo resultado no se puede predecir con certeza, pero cuyos resultados posibles se conocen de antemano. El **espacio muestral** (*sample space*) $\Omega$ es el conjunto de todos los resultados posibles; cada $\omega\in\Omega$ es un **resultado** (*outcome*).

**Definición 1.7** (suceso). Un **suceso** (*event*) es un subconjunto $A\subseteq\Omega$. Se dice que $A$ **ocurre** si el resultado $\omega$ del experimento pertenece a $A$. El conjunto $\Omega$ es el **suceso seguro** (*sure event*), $\varnothing$ es el **suceso imposible** (*impossible event*), y un conjunto de un solo punto $\{\omega\}$ es un **suceso elemental** (*elementary event*).

Por ahora, cualquier subconjunto de $\Omega$ es un suceso. En el caso continuo eso no va a poder sostenerse, y el [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html) elige qué subconjuntos son sucesos.

**Ejemplo 1.8** (cinco experimentos, cinco espacios muestrales). (a) Lanzar una moneda: $\Omega=\{\text{cara},\text{sello}\}$, dos puntos.

(b) Lanzar dos dados distinguibles: $\Omega=\{(i,j):i,j\in\{1,\dots,6\}\}$, 36 puntos. El suceso «la suma es 7» es el conjunto de los seis pares $(1,6)$, $(2,5)$, $(3,4)$, $(4,3)$, $(5,2)$ y $(6,1)$; el suceso «sale un doble», $\{(1,1),\dots,(6,6)\}$.

(c) Lanzar una moneda hasta que salga la primera cara y anotar cuántos lanzamientos hicieron falta: $\Omega=\{1,2,3,\dots\}$, un conjunto infinito numerable. El suceso «hacen falta más de tres» es $\{4,5,6,\dots\}$. Conviene agregar el resultado $\infty$, «nunca sale cara», aunque el modelo le asignará probabilidad 0 ([cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html)).

(d) Esperar la próxima llamada en una central y medir el tiempo en minutos: $\Omega=[0,\infty)$, un intervalo de la recta. El suceso «la llamada llega en menos de dos minutos» es $[0,2)$.

(e) Dos personas llegan a una cita en algún momento de una hora: $\Omega=[0,1]^2$, un cuadrado. El suceso «llegan con menos de un cuarto de hora de diferencia» es la franja $\{(x,y):|x-y|<1/4\}$, que el [cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html) mide.

*Diagrama: **Dos dados: el espacio muestral como cuadrícula.** Una cuadrícula de 6 por 6 puntos, con el primer dado en el eje horizontal y el segundo en el vertical. Resaltados con colores distintos, tres sucesos: «la suma es 7» (la diagonal que baja de $(1,6)$ a $(6,1)$, seis puntos), «sale un doble» (la diagonal que sube, seis puntos) y «el primer dado es mayor que 4» (las dos últimas columnas, doce puntos). Al costado, cada suceso escrito como conjunto y su número de puntos.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-4))

*Diagrama: **Finito, numerable y continuo.** Tres paneles. En el primero, un espacio finito: los seis puntos de un dado, con el suceso «par» rodeado. En el segundo, un espacio infinito numerable: los puntos $1,2,3,\dots$ de «lanzar hasta la primera cara», que se apiñan hacia la derecha, con el suceso «más de tres» rodeado. En el tercero, un espacio continuo: la semirrecta $[0,\infty)$ del tiempo de espera, con el suceso $[0,2)$ como tramo sombreado. Debajo de cada panel, cómo se describen sus sucesos: listando puntos, con una regla sobre los enteros, con intervalos.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-5))

> **Laboratorio interactivo: Arma el espacio muestral: elige un experimento (dos dados, una espera, lanzar hasta la primera cara) y mira cada resultado como punto y cada suceso como región resaltada**
>
> Elige el experimento y, para él, uno de los sucesos de la lista. El dibujo muestra el espacio muestral (la cuadrícula de 36 puntos, la semirrecta del tiempo o la fila infinita de enteros) y resalta el suceso. La lectura escribe el suceso como conjunto, cuenta sus puntos o mide su longitud, y dice si el espacio es finito, infinito numerable o continuo.
>
> Cada punto o cada tramo es un resultado posible; el suceso es el conjunto de los resultados resaltados. Ocurre si el resultado del experimento cae en él.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-lab-4

El espacio muestral no es único: depende de lo que se decide observar. Con dos dados se puede anotar solo la suma, y entonces $\Omega'=\{2,3,\dots,12\}$, con once puntos. Es un espacio legítimo, pero sus puntos no son simétricos: la suma 7 sale de seis pares y la suma 12 de uno solo. Leibniz se equivocó justo aquí: creyó que con dos dados sacar 11 era tan fácil como sacar 12, porque cada suma «se obtiene de una sola manera» (5 y 6, o 6 y 6). En el espacio de pares, el 11 sale de $(5,6)$ y de $(6,5)$, y es dos veces más frecuente. Elegir un espacio donde los resultados sean simétricos facilita el cálculo; elegir uno más grueso no es un error, siempre que no se le aplique la regla de Laplace.

En los espacios finitos y numerables, el **caso discreto** (*discrete case*), cada suceso es una lista de puntos y su probabilidad se obtendrá sumando pesos. En un espacio como $[0,\infty)$, el **caso continuo** (*continuous case*), hay dos novedades. Un suceso elemental, como «la llamada llega exactamente a los $\sqrt2$ minutos», es posible y, sin embargo, tendrá probabilidad 0; la probabilidad de los intervalos no se obtiene sumando la de sus puntos, porque son no numerables. Y no todo subconjunto de la recta va a poder recibir una probabilidad compatible con la longitud, algo que la [Teoría de la medida](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html) demuestra.

**Observación 1.9** (La cartera: su espacio muestral). Para una póliza en un mes, $\Omega_1=\{0,1\}$, donde 1 quiere decir «tiene siniestro». Para la cartera entera, el resultado es la lista de lo que le pasó a cada póliza: $\Omega=\{0,1\}^{200}$, con $2^{200}\approx1{,}6\cdot10^{60}$ puntos. El suceso «la póliza $i$ tiene siniestro» es $A_i=\{\omega\in\Omega:\omega_i=1\}$, la mitad de los puntos de $\Omega$. Nadie va a listar ese espacio: se trabaja con sus sucesos.

## El álgebra de los sucesos: unión, intersección y complemento

Los sucesos son conjuntos, así que se combinan con las operaciones de conjuntos de [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/04-conjuntos-y-operaciones.html). Lo nuevo es leerlas en el lenguaje del experimento.

**Definición 1.10** (operaciones con sucesos). Sean $A,B\subseteq\Omega$.

- La **unión** (*union*) $A\cup B$ es el suceso «ocurre $A$ o ocurre $B$» (o los dos).
- La **intersección** (*intersection*) $A\cap B$ es el suceso «ocurren $A$ y $B$».
- El **complemento** (*complement*) $A^c=\Omega\setminus A$ es el suceso «no ocurre $A$».
- La **diferencia** (*difference*) $A\setminus B=A\cap B^c$ es «ocurre $A$ y no ocurre $B$».
- $A$ y $B$ son **incompatibles** (*mutually exclusive*) si $A\cap B=\varnothing$: no pueden ocurrir a la vez.
- $A\subseteq B$ se lee «$A$ implica $B$»: siempre que ocurre $A$, ocurre $B$.

Para una familia $(A_i)_{i\in I}$, $\bigcup_iA_i$ es «ocurre al menos uno de los $A_i$» y $\bigcap_iA_i$ es «ocurren todos». Una **partición** (*partition*) de $\Omega$ es una familia de sucesos incompatibles dos a dos cuya unión es $\Omega$: en cada repetición ocurre exactamente uno.

*Diagrama: **Las operaciones en diagramas de Venn.** Seis paneles, cada uno con el rectángulo $\Omega$ y dos círculos $A$ y $B$, con la región sombreada: $A\cup B$, $A\cap B$, $A^c$, $A\setminus B$, la diferencia simétrica $A\,\triangle\,B$ y, en el último, dos círculos separados, el caso incompatible $A\cap B=\varnothing$. Debajo de cada panel, la frase del experimento: «$A$ o $B$», «$A$ y $B$», «no $A$», «$A$ pero no $B$», «exactamente uno de los dos», «no pueden ocurrir juntos».* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-6))

*Diagrama: **Dos lenguajes para lo mismo.** Una tabla de dos columnas, conjuntos y experimento: $\Omega$ es el suceso seguro; $\varnothing$, el imposible; $\omega\in A$, «ocurre $A$»; $A\subseteq B$, «$A$ implica $B$»; $A\cup B$, «$A$ o $B$»; $A\cap B$, «$A$ y $B$»; $A^c$, «no $A$»; $A\cap B=\varnothing$, «incompatibles»; una partición, «ocurre exactamente uno»; $\bigcup_n A_n$, «ocurre alguno»; $\bigcap_n A_n$, «ocurren todos».* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-7))

Las reglas del álgebra de conjuntos valen sin cambios. Las que más se usan en probabilidad son las leyes de De Morgan, que convierten «no ocurre ninguno» en «no ocurre el primero y no ocurre el segundo y…».

**Proposición 1.11** (leyes de De Morgan). Para cualquier familia de sucesos $(A_i)_{i\in I}$, finita o infinita,

$$
\Bigl(\bigcup_{i\in I}A_i\Bigr)^c=\bigcap_{i\in I}A_i^c
\qquad\text{y}\qquad
\Bigl(\bigcap_{i\in I}A_i\Bigr)^c=\bigcup_{i\in I}A_i^c.\tag{1.2}
$$

**Demostración · [Proposición 1.11](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#prob01-de-morgan).** Un resultado $\omega$ está en $\bigl(\bigcup_iA_i\bigr)^c$ si y solo si no está en ningún $A_i$, es decir, si y solo si $\omega\in A_i^c$ para todo $i$, que es estar en $\bigcap_iA_i^c$. Para la segunda, aplica la primera a la familia $(A_i^c)$: $\bigl(\bigcup_iA_i^c\bigr)^c=\bigcap_iA_i$, y toma complementos en los dos lados, usando $(E^c)^c=E$. $\blacksquare$

∎

*Diagrama: **De Morgan con dos sucesos.** Dos filas de tres paneles. Arriba: $A\cup B$ sombreado, su complemento sombreado (lo de afuera de los dos círculos) y, al lado, $A^c$ y $B^c$ con rayados en direcciones distintas, cuya zona doblemente rayada coincide con el complemento de la unión. Abajo, lo mismo para $(A\cap B)^c=A^c\cup B^c$: lo que queda fuera de la lente es lo que está fuera de $A$ o fuera de $B$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-8))

Una herramienta convierte el álgebra de sucesos en álgebra de números. La **función indicadora** (*indicator function*) de $A$ es $\mathbf 1_A(\omega)=1$ si $\omega\in A$ y $0$ si no. Se comprueba punto por punto que

$$
\mathbf 1_{A\cap B}=\mathbf 1_A\mathbf 1_B,\qquad \mathbf 1_{A^c}=1-\mathbf 1_A,\qquad \mathbf 1_{A\cup B}=\mathbf 1_A+\mathbf 1_B-\mathbf 1_A\mathbf 1_B.\tag{1.3}
$$

La tercera sale de las dos primeras y de De Morgan: $\mathbf 1_{A\cup B}=1-\mathbf 1_{A^c\cap B^c}=1-(1-\mathbf 1_A)(1-\mathbf 1_B)$. La frecuencia de una serie $\omega_1,\dots,\omega_n$ es un promedio de indicadoras, $f_n(A)=\frac1n\sum_{k=1}^n\mathbf 1_A(\omega_k)$, y promediar [(1.3)](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#eq:prob01-indicadoras) da $f_n(A\cup B)=f_n(A)+f_n(B)-f_n(A\cap B)$ para sucesos cualesquiera. Es la primera fórmula de inclusión y exclusión, que el [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html) demuestra para probabilidades.

> **Laboratorio interactivo: Diagrama de Venn vivo: arma sucesos con unión, intersección y complemento y mira la región que resulta**
>
> Arma un suceso con tres sucesos $A$, $B$ y $C$: elige el primer operando, la operación y el segundo, y si quieres, toma el complemento del resultado. El rectángulo sombrea la región que resulta, las ocho piezas del diagrama se marcan y la lectura dice qué piezas forman el suceso, qué fracción del rectángulo ocupa y si coincide con otra expresión conocida, como en las leyes de De Morgan o en la distributiva.
>
> Las ocho piezas son los resultados según estén o no en A, en B y en C. Cada suceso que se arma con estas operaciones es una unión de piezas.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-lab-2

**Observación 1.12** (La cartera: sucesos con nombre). Con los $A_i$ de la observación anterior, el suceso «alguna póliza tiene siniestro este mes» es $\bigcup_{i=1}^{200}A_i$, y «ninguna tiene siniestro» es su complemento, que por De Morgan es $\bigcap_{i=1}^{200}A_i^c$. «Exactamente una tiene siniestro» es la unión, sobre $i$, de los sucesos $A_i\cap\bigcap_{j\ne i}A_j^c$, que son incompatibles dos a dos. Con el número $N(\omega)=\sum_i\mathbf 1_{A_i}(\omega)$ de pólizas con siniestro, esos sucesos son $\{N\ge1\}$, $\{N=0\}$ y $\{N=1\}$. El [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) le da a $N$ su distribución.

## De Pascal y Fermat a Kolmogorov (1933): por qué hizo falta una axiomática

En 1654 el caballero de Méré, un jugador francés, le planteó a Blaise Pascal dos preguntas. La primera: por qué apostar a sacar al menos un seis en cuatro tiradas de un dado le convenía, y apostar a sacar al menos un doble seis en 24 tiradas de dos dados no. La segunda, el **problema de los puntos** (*problem of points*): cómo repartir lo apostado si un juego a varias partidas se interrumpe antes de terminar. Pascal discutió la segunda por carta con Pierre de Fermat, y entre los dos la resolvieron contando las continuaciones posibles del juego. Esas cartas son el acta de nacimiento de la teoría.

*Diagrama: **De las cartas a los axiomas.** Una línea de tiempo de 1650 a 1940 con nueve hitos: 1654, cartas de Pascal y Fermat; 1657, Huygens publica el primer tratado; 1713, el *Ars Conjectandi* de Jacob Bernoulli, con la ley de los grandes números; 1733, De Moivre aproxima la binomial con la normal; 1812, la *Teoría analítica de las probabilidades* de Laplace; 1889, Bertrand y sus paradojas; 1900, Hilbert pide axiomatizar la probabilidad; 1902 y 1909, la integral de Lebesgue y las probabilidades numerables de Borel; 1933, los *Fundamentos* de Kolmogorov. Debajo, tres franjas de color: juegos y conteo, teoremas límite, fundamentos.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-9))

Christiaan Huygens escribió en 1657 el primer tratado, *De ratiociniis in ludo aleae* (sobre los razonamientos en los juegos de azar), donde aparece la idea de valor esperado del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html). Jacob Bernoulli demostró en el *Ars Conjectandi* (1713, póstumo) la primera ley de los grandes números: la frecuencia de un suceso se acerca a su probabilidad con una probabilidad tan cercana a 1 como se quiera. Abraham de Moivre encontró en 1733 que la binomial se aproxima por la curva normal ([cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html)), y Pierre-Simon Laplace reunió todo en su *Teoría analítica de las probabilidades* (1812).

Durante el siglo XIX la teoría creció en aplicaciones y se debilitó en sus fundamentos. Se calculaba con éxito, pero no estaba claro qué era una probabilidad ni sobre qué conjuntos se definía. Las dificultades aparecían en los espacios infinitos. Joseph Bertrand mostró en 1889 que la pregunta «¿cuál es la probabilidad de que una cuerda trazada al azar en un círculo sea más larga que el lado del triángulo equilátero inscrito?» tiene tres respuestas, según cómo se entienda «al azar»; el [cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html) estudia esa paradoja. La lección es que en un espacio continuo «al azar» no basta: hay que fijar el modelo.

En 1900, en su lista de problemas para el siglo XX, David Hilbert incluyó en el sexto el tratamiento axiomático de las teorías físicas, y mencionó expresamente el cálculo de probabilidades. Las herramientas llegaron pronto. Henri Lebesgue construyó en 1902 su medida y su integral, que asignan longitud a conjuntos muy complicados. Émile Borel las usó en 1909 para hablar de infinitos lanzamientos de una moneda y demostró que casi todo número de $[0,1]$ tiene, en su desarrollo binario, tantos unos como ceros a la larga.

Andréi Kolmogorov cerró la cuestión en 1933 con un libro de 62 páginas, *Grundbegriffe der Wahrscheinlichkeitsrechnung* (Conceptos fundamentales del cálculo de probabilidades). Su propuesta: un experimento se modela con un espacio $\Omega$, una familia $\mathcal F$ de subconjuntos que son los sucesos, y una función $P$ sobre $\mathcal F$ que cumple tres axiomas; dicho en el lenguaje de Lebesgue, $P$ es una medida de masa total 1. Las tres reglas de la frecuencia relativa se vuelven axiomas, con una sola exigencia nueva: que la suma valga también para infinitos sucesos incompatibles.

¿Por qué hizo falta tanto aparato? Por tres razones que ya aparecieron en este capítulo. Primero, los espacios infinitos: el experimento «lanzar una moneda infinitas veces» tiene un espacio $\{0,1\}^{\mathbb N}$ no numerable, donde cada sucesión concreta tiene probabilidad 0, y sin embargo «la frecuencia de caras tiende a $1/2$» es un suceso con probabilidad 1. Segundo, las paradojas como la de Bertrand, que solo se disuelven cuando el modelo se escribe completo. Tercero, la necesidad de demostrar: la ley de los grandes números de Bernoulli es un teorema, y un teorema necesita definiciones precisas de lo que afirma.

*Diagrama: **De la experiencia al modelo.** Un diagrama de flujo de izquierda a derecha. A la izquierda, la experiencia: series de repeticiones con su frecuencia relativa $f_n$. En el centro, las tres reglas que la frecuencia cumple siempre ($0\le f_n\le1$, $f_n(\Omega)=1$, suma para incompatibles), que pasan a ser los axiomas de $P$, con la suma extendida a infinitos sucesos. A la derecha, el modelo $(\Omega,\mathcal F,P)$ y los teoremas que se deducen de él, entre ellos la ley de los grandes números, que vuelve a la izquierda con una flecha rotulada «se contrasta con la experiencia».* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#01-diagrama-10))

Ese círculo es el del curso entero: si la experiencia no confirma lo que el modelo predice, el modelo era malo, no la teoría.

> **En la práctica.** **El azar en la computadora, con semilla.** Las simulaciones de este curso no usan azar verdadero, sino un **generador de números pseudoaleatorios** (*pseudorandom number generator*): un algoritmo determinista que produce una sucesión de números cuyas frecuencias se comportan como las de un experimento aleatorio. En NumPy, `numpy.random.default_rng(2026)` crea un `Generator` con la semilla 2026 y un generador congruencial permutado de 64 bits (*permuted congruential generator*, PCG64): con la misma semilla salen los mismos números, y por eso la práctica de este capítulo da exactamente los valores del texto. Las simulaciones de Monte Carlo en finanzas y seguros fijan la semilla por lo mismo: para poder repetirlas. Y la axiomática de Kolmogorov está formalizada en asistentes de demostración: en Lean, la biblioteca mathlib define una probabilidad como una medida con masa total 1 (la clase `IsProbabilityMeasure`, en el espacio de nombres `MeasureTheory`).

## Ejercicios

**Ejercicio 1.1** ★☆☆. Se lanzan tres monedas distinguibles. Escribe el espacio muestral, el suceso $A$ = «salen al menos dos caras», su complemento y el suceso $B$ = «la primera moneda sale cara». Escribe $A\cap B$ y $A\cup B$.

**Pista.** $\Omega$ tiene $2^3=8$ ternas de letras $c$ y $s$.

**Solución.** $\Omega=\{ccc,ccs,csc,css,scc,scs,ssc,sss\}$. $A=\{ccc,ccs,csc,scc\}$ y $A^c=\{css,scs,ssc,sss\}$, «salen a lo sumo una cara». $B=\{ccc,ccs,csc,css\}$, $A\cap B=\{ccc,ccs,csc\}$ y $A\cup B=\{ccc,ccs,csc,css,scc\}$.

**Ejercicio 1.2** ★☆☆. Con dos dados, calcula la probabilidad clásica de que la suma sea 11 y de que sea 12, usando el espacio de los 36 pares. ¿Por qué no se puede aplicar la regla de Laplace al espacio $\{2,\dots,12\}$ de las sumas?

**Pista.** Lista los pares que dan cada suma.

**Solución.** La suma 11 sale de $(5,6)$ y $(6,5)$: $2/36=1/18$. La suma 12 solo de $(6,6)$: $1/36$. En el espacio de las sumas los once resultados no son simétricos (el 7 viene de seis pares, el 2 de uno), así que contar «uno de once» daría $1/11$ para cada suma, en contra de la frecuencia que se observa.

**Ejercicio 1.3** ★★☆. Demuestra, con funciones indicadoras, la ley distributiva $A\cap(B\cup C)=(A\cap B)\cup(A\cap C)$ y la identidad $\mathbf 1_{A\triangle B}=(\mathbf 1_A-\mathbf 1_B)^2$, donde $A\triangle B=(A\setminus B)\cup(B\setminus A)$.

**Pista.** Dos conjuntos son iguales si y solo si sus indicadoras lo son. Usa [(1.3)](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#eq:prob01-indicadoras) y que $\mathbf 1_A^2=\mathbf 1_A$.

**Solución.** $\mathbf 1_{A\cap(B\cup C)}=\mathbf 1_A(\mathbf 1_B+\mathbf 1_C-\mathbf 1_B\mathbf 1_C)$. Del otro lado, $\mathbf 1_{(A\cap B)\cup(A\cap C)}=\mathbf 1_A\mathbf 1_B+\mathbf 1_A\mathbf 1_C-\mathbf 1_A\mathbf 1_B\mathbf 1_A\mathbf 1_C$, y como $\mathbf 1_A^2=\mathbf 1_A$ es la misma expresión. Para la segunda, $(\mathbf 1_A-\mathbf 1_B)^2$ vale 1 exactamente cuando una indicadora vale 1 y la otra 0, es decir, cuando $\omega$ está en uno solo de los dos conjuntos.

**Ejercicio 1.4** ★★☆. Demuestra que, para tres sucesos cualesquiera y cualquier serie de repeticiones,

$$
f_n(A\cup B\cup C)=f_n(A)+f_n(B)+f_n(C)-f_n(A\cap B)-f_n(A\cap C)-f_n(B\cap C)+f_n(A\cap B\cap C).
$$

**Pista.** Escribe $\mathbf 1_{(A\cup B\cup C)^c}=(1-\mathbf 1_A)(1-\mathbf 1_B)(1-\mathbf 1_C)$, desarrolla y promedia sobre la serie.

**Solución.** Por De Morgan y [(1.3)](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html#eq:prob01-indicadoras), $\mathbf 1_{A\cup B\cup C}=1-(1-\mathbf 1_A)(1-\mathbf 1_B)(1-\mathbf 1_C)=\mathbf 1_A+\mathbf 1_B+\mathbf 1_C-\mathbf 1_A\mathbf 1_B-\mathbf 1_A\mathbf 1_C-\mathbf 1_B\mathbf 1_C+\mathbf 1_A\mathbf 1_B\mathbf 1_C$, y cada producto es la indicadora de la intersección. Evalúa en $\omega_1,\dots,\omega_n$, suma y divide por $n$.

**Ejercicio 1.5** ★★☆. En la cartera, con los sucesos $A_1,\dots,A_{200}$, escribe con uniones, intersecciones y complementos los sucesos «al menos dos pólizas tienen siniestro» y «las pólizas 1 y 2 no tienen siniestro, pero alguna otra sí». ¿Cuántos puntos de $\Omega=\{0,1\}^{200}$ tiene el suceso $\{N=1\}$?

**Pista.** «Al menos dos» es «hay un par $i<j$ con las dos pólizas siniestradas».

**Solución.** «Al menos dos» es $\bigcup_{i<j}(A_i\cap A_j)$, o también el complemento de $\{N=0\}\cup\{N=1\}$. El segundo es $A_1^c\cap A_2^c\cap\bigcup_{i=3}^{200}A_i$. El suceso $\{N=1\}$ tiene 200 puntos: las listas con un solo 1, que puede estar en cualquiera de las 200 posiciones.

**Ejercicio 1.6** ★★☆. Una persona fija precios justos $q_A$, $q_B$ y $q_{A\cup B}$ para dos sucesos incompatibles $A$, $B$ y para su unión. Demuestra que, si $q_{A\cup B}\ne q_A+q_B$, un adversario le garantiza una pérdida.

**Pista.** Un boleto de $A$ más uno de $B$ paga exactamente lo mismo que un boleto de $A\cup B$ en todos los resultados.

**Solución.** Como $A$ y $B$ son incompatibles, $\mathbf 1_A+\mathbf 1_B=\mathbf 1_{A\cup B}$: los dos boletos juntos pagan lo mismo que el boleto de la unión. Si $q_{A\cup B}>q_A+q_B$, el adversario le vende a la persona el boleto de la unión y le compra los de $A$ y $B$: la persona paga $q_{A\cup B}$, cobra $q_A+q_B$, y los pagos posteriores se cancelan; pierde $q_{A\cup B}-q_A-q_B>0$ pase lo que pase. Si la desigualdad es al revés, el adversario hace las operaciones contrarias.

**Ejercicio 1.7** ★★★. Resuelve las dos apuestas del caballero de Méré con la regla de Laplace: calcula la probabilidad de sacar al menos un seis en cuatro tiradas de un dado y la de sacar al menos un doble seis en 24 tiradas de dos dados. ¿Cuál le convenía?

**Pista.** Cuenta el complemento: las tiradas sin ningún seis son $5^4$ de $6^4$.

**Solución.** Hay $6^4=1296$ resultados de cuatro tiradas, y $5^4=625$ sin seis: la probabilidad de al menos un seis es $1-625/1296=671/1296\approx0{,}5177$. Con dos dados hay $36^{24}$ resultados y $35^{24}$ sin doble seis: $1-(35/36)^{24}\approx0{,}4914$. La primera apuesta le daba ventaja y la segunda no, aunque la regla aproximada de la época («4 es a 6 lo que 24 es a 36») las hacía parecer iguales.

**Ejercicio 1.8** ★★★. Construye una sucesión de ceros y unos cuya frecuencia relativa de unos no converja. ¿Qué dice esto sobre la concepción frecuencial tomada como definición?

**Pista.** Alterna bloques de unos y de ceros que se duplican de largo: 1, 00, 1111, 00000000, …

**Solución.** Con bloques de largo $1,2,4,8,\dots$ que alternan unos y ceros, al terminar un bloque de unos de largo $2^{2m}$ se llevan $n=2^{2m+1}-1$ términos, de los que son unos $1+4+\dots+4^m=(4^{m+1}-1)/3$; la frecuencia tiende a $2/3$. Al terminar un bloque de ceros la frecuencia tiende a $1/3$. La frecuencia oscila entre esos valores y no converge. Nada en la definición de «serie de repeticiones» impide una serie así: que la frecuencia converja no se puede probar con lógica, solo observar, o deducir **dentro** de un modelo como un suceso con probabilidad 1, que es lo que hace la ley fuerte de los grandes números.

## Con la IA

### Prompt para la IA: ¿Qué concepción es?

```
Dame ocho afirmaciones de la vida diaria que usen la palabra «probabilidad» (un pronóstico del tiempo, una prima de seguro, una apuesta, un dado, una elección). Para cada una diré si se entiende mejor como probabilidad clásica, frecuencial o subjetiva, y por qué. Corrígeme cuando la que elija no pueda aplicarse, por ejemplo una frecuencial para un suceso que no se repite.
```

### Prompt para la IA: Revisa mi espacio muestral

```
Te voy a describir un experimento y el espacio muestral que escribí para él, con algunos sucesos como conjuntos. Revisa que cada resultado posible esté una sola vez, que los sucesos sean subconjuntos del espacio y que las frases coincidan con las operaciones (unión, intersección, complemento). Señala el primer error sin darme la versión correcta.
```

## La idea clave

Los juegos, las mediciones, los seguros y las colas comparten un rasgo: cada repetición es imprevisible y muchas repeticiones juntas son estables. La probabilidad clásica cuenta casos simétricos, la frecuencial mira el límite de las frecuencias y la subjetiva mide la creencia por apuestas coherentes; las tres discrepan en qué es la probabilidad y coinciden en sus reglas, que son las reglas que cumple siempre la frecuencia relativa. Un experimento se describe con su espacio muestral, finito, numerable o continuo, y sus sucesos se combinan con las operaciones de conjuntos. Kolmogorov tomó esas reglas como axiomas en 1933. **La probabilidad es un modelo de la frecuencia relativa: se define por axiomas y se contrasta con la experiencia.**

## Pruébate

### Pruébate

- **¿Qué rasgo comparten los juegos, las mediciones, los seguros y las colas?**
  Respuesta: Cada repetición es imprevisible y el comportamiento de muchas repeticiones es estable.
- **¿Por qué la definición de Laplace es circular?**
  Respuesta: Porque exige casos «igualmente posibles», que es justo lo que se quería definir.
- **¿Qué tres reglas cumple siempre la frecuencia relativa?**
  Respuesta: Está entre 0 y 1, vale 1 para el suceso seguro y se suma para sucesos incompatibles.
- **¿Qué le pasa a un apostador cuyos precios para una partición no suman 1?**
  Respuesta: Un adversario puede armar apuestas con las que pierde la misma cantidad pase lo que pase.
- **¿De qué tipo es el espacio muestral de «lanzar una moneda hasta la primera cara»?**
  Respuesta: Infinito numerable: $\{1,2,3,\dots\}$.
- **¿Qué dice De Morgan sobre «no ocurre ninguno de los $A_i$»?**
  Respuesta: Que es lo mismo que «no ocurre $A_1$ y no ocurre $A_2$ y …»: $(\bigcup A_i)^c=\bigcap A_i^c$.
- **¿Qué agregó Kolmogorov a las reglas de la frecuencia?**
  Respuesta: Que la suma para sucesos incompatibles valga también para infinitos de ellos, y que $P$ esté definida sobre una familia elegida de sucesos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué una moneda lanzada al aire con el pulgar cae del mismo lado del que empezó un poco más de la mitad de las veces?
   Pista: busca «Diaconis Holmes Montgomery dynamical bias in the coin toss».
2. ¿Qué es la fórmula de Erlang C y cómo se usa para decidir cuántos agentes necesita un centro de llamadas?
   Pista: busca «Erlang C formula call center staffing».
3. ¿Qué es un generador de números aleatorios criptográficamente seguro y por qué PCG64 no sirve para generar contraseñas?
   Pista: busca «cryptographically secure pseudorandom number generator vs PCG64».
4. ¿Qué objeción le hizo Jean Ville a la teoría de los colectivos de von Mises?
   Pista: busca «Ville 1939 collectives von Mises objection».
5. ¿En qué estado está hoy el sexto problema de Hilbert?
   Pista: busca «Hilbert sixth problem axiomatization of physics probability status».

## Para saber más

### Para saber más

- [Interpretations of Probability](https://plato.stanford.edu/entries/probability-interpret/) · las concepciones clásica, frecuencial, subjetiva y otras, en la Enciclopedia de Filosofía de Stanford, en inglés
- [Andrey Kolmogorov en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Kolmogorov/) · la vida y la obra del autor de los axiomas, en inglés
- [Random Generator de NumPy](https://numpy.org/doc/stable/reference/random/generator.html) · default_rng, la semilla y los métodos para simular, en inglés
- [Seeing Theory](https://seeing-theory.brown.edu/) · visualizaciones interactivas de probabilidad de la Universidad Brown, en inglés
- [Dutch book theorems](https://plato.stanford.edu/entries/dutch-book/) · el argumento de la apuesta holandesa y sus variantes, en inglés
