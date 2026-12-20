# Probabilidad

> La teoría de la probabilidad de un curso universitario completo: axiomas y σ-álgebras, probabilidad condicional y Bayes, variables y vectores aleatorios, momentos y funciones generatrices, los modelos discretos y continuos, la normal multivariante, sus distribuciones derivadas y las formas cuadráticas.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-probabilidad/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · El espacio de probabilidad

Qué es un experimento aleatorio, cómo se le asigna probabilidad a sus sucesos y cómo cambia esa probabilidad con la información.

### 01. La naturaleza de la teoría de la probabilidad

Situaciones que piden un modelo de azar, las concepciones de la probabilidad y la decisión de tratarla como teoría axiomática.

- Situaciones que requieren modelos probabilísticos: juegos, mediciones, seguros y colas
- Concepciones de la probabilidad: clásica, frecuencial y subjetiva
- La frecuencia relativa y su estabilidad: lo que el modelo debe respetar
- Experimento aleatorio, espacio muestral y sucesos, caso discreto y caso continuo
- El álgebra de los sucesos: unión, intersección y complemento (los conjuntos están en Lógica y conjuntos)
- De Pascal y Fermat a Kolmogorov (1933): por qué hizo falta una axiomática

**Laboratorios**

- Lanza una moneda 10, 100 y 10 000 veces y mira la frecuencia relativa de caras estabilizarse alrededor de un valor
- Diagrama de Venn vivo: arma sucesos con unión, intersección y complemento y mira la región que resulta
- Probabilidad subjetiva como apuesta: fija tus probabilidades para tres sucesos, acepta apuestas a esas cuotas y mira cómo un adversario te gana seguro si no suman uno
- Arma el espacio muestral: elige un experimento (dos dados, una espera, lanzar hasta la primera cara) y mira cada resultado como punto y cada suceso como región resaltada
- Predice la frecuencia: antes de lanzar 50 veces, apuesta un intervalo para la proporción de caras y luego mira en cuántas de 100 repeticiones con semilla acertaste

**Prácticas**

- Simula en Python con `numpy.random.default_rng` diez series de mil lanzamientos de un dado y grafica la frecuencia relativa del 6 contra el número de lanzamientos. Qué observar: las series se separan al principio y se juntan alrededor de 1/6.

**La idea clave:** La probabilidad es un modelo de la frecuencia relativa: se define por axiomas y se contrasta con la experiencia.

### 02. σ-álgebras y los axiomas de Kolmogorov

Los sucesos forman una σ-álgebra, la probabilidad es una función sobre ella y de tres axiomas salen todas las reglas.

- σ-álgebra, espacio probabilizable y sus teoremas básicos
- La σ-álgebra generada y los borelianos de la recta
- Función de probabilidad y espacio probabilizado: los tres axiomas
- Las primeras consecuencias, demostradas: complemento, monotonía, unión de dos sucesos
- Inclusión y exclusión para n sucesos y las desigualdades de Boole y Bonferroni
- Continuidad de la probabilidad en sucesiones monótonas de sucesos
- La construcción de la medida de Lebesgue y la integral general están en Teoría de la medida

**Laboratorios**

- Genera la σ-álgebra de una partición: elige los bloques y mira aparecer todos los sucesos que hay que agregar
- Inclusión y exclusión: mueve las áreas de tres sucesos y mira cada término de la fórmula sumar y restar
- ¿Es σ-álgebra? Propón una colección de subconjuntos de un conjunto de cuatro puntos y mira qué axioma falla, con el suceso que falta resaltado
- Borelianos desde intervalos: combina intervalos con uniones numerables y complementos y mira construirse un punto, los racionales de [0, 1] y el conjunto de Cantor
- Bonferroni en escalera: agrega términos de la inclusión y exclusión uno a uno y mira las cotas alternar por encima y por debajo de la probabilidad verdadera
- Continuidad: encoge los intervalos (0, 1/n] y agranda los [0, 1 − 1/n] y mira la probabilidad de cada suceso tender a la del límite

**Prácticas**

- Verifica en Python, enumerando los 2⁶ subconjuntos de un dado, que una función definida por pesos cumple los tres axiomas. Qué observar: qué axioma falla si los pesos no suman 1 o si uno es negativo.

**La idea clave:** Tres axiomas sobre una σ-álgebra bastan: toda regla de cálculo de probabilidades es un teorema.

### 03. Espacios probabilizados finitos e infinitos

Equiprobabilidad y conteo, los modelos multinomial e hipergeométrico, y los espacios numerables y no numerables.

- Espacios finitos y espacios con puntos equiprobables
- Contar para calcular: permutaciones, combinaciones, pares, extracciones con y sin reemplazo (el conteo está en Matemáticas discretas)
- Las probabilidades multinomial e hipergeométrica
- Espacios numerables: esperar el primer éxito
- Espacios no numerables: probabilidad geométrica y la aguja de Buffon
- La paradoja de Bertrand: el modelo hay que elegirlo

**Laboratorios**

- La aguja de Buffon: lanza agujas sobre las tablas del piso y mira la estimación de π acercarse
- La paradoja de Bertrand: elige uno de tres métodos para trazar una cuerda al azar y mira cómo cambia la probabilidad
- Calculadora de conteo: describe una extracción (con o sin orden, con o sin reemplazo) y mira la fórmula, los pasos y la lista de casos cuando son pocos
- La multinomial en un triángulo: reparte n lanzamientos entre tres caras y mira la probabilidad de cada reparto como un mapa de calor sobre el triángulo
- Esperar el primer éxito: mueve p y mira la masa repartida sobre infinitos puntos y la suma parcial acercarse a 1
- El encuentro: dos personas llegan al azar en una hora y esperan un rato; mueve la espera y mira el área del cuadrado donde se encuentran

**Prácticas**

- Calcula en Python con `scipy.stats.hypergeom` la probabilidad de encontrar al menos dos pólizas con siniestro en una muestra de diez, y compárala con mil extracciones simuladas sin reemplazo. Qué observar: lo cerca que quedan la fórmula y la simulación, y cuánto cambia con reemplazo.

**La idea clave:** En un espacio finito equiprobable, calcular una probabilidad es contar; en uno continuo, es medir.

### 04. Probabilidad condicional e independencia

Cómo se actualiza la probabilidad con información: el teorema del producto, la probabilidad total, Bayes y la independencia.

- La función de probabilidad condicional y por qué es otra probabilidad
- El teorema del producto y los diagramas de árbol
- El teorema de la probabilidad total
- El teorema de Bayes: de la causa al efecto y de vuelta
- Independencia de dos sucesos
- Independencia de n sucesos: a pares no es lo mismo que mutua
- Casos: pruebas diagnósticas, el problema de Monty Hall y el fraude en reclamos

**Laboratorios**

- La prueba diagnóstica: mueve la prevalencia, la sensibilidad y la especificidad y mira cuántos positivos son verdaderos
- Monty Hall: juega cambiando y sin cambiar de puerta y mira la frecuencia de aciertos de cada estrategia
- Condicionar es recortar: elige un suceso B en un espacio de puntos y mira cómo las probabilidades de los demás se reescalan dentro de B y siguen sumando uno
- El árbol de dos etapas: mueve las probabilidades de cada rama y mira el producto en cada hoja y la probabilidad total al sumar las hojas
- ¿Independientes? Predice si dos sucesos sobre un dado lo son y compruébalo con la tabla P(A ∩ B) frente a P(A)·P(B)
- A pares no es mutua: lanza dos monedas, define A, B y C = «coinciden», y mira las tres parejas independientes y la terna que no lo es

**Prácticas**

- Escribe en Python o en R una función que aplique Bayes a una tabla de prevalencias y verifícala con diez mil pacientes simulados. Qué observar: con prevalencia baja la mayoría de los positivos son falsos aunque la prueba sea muy buena.

**La idea clave:** La información reduce el espacio muestral: condicionar es renormalizar.

## Parte 2 · Variables aleatorias

Ponerle números al azar: la distribución de una variable, sus transformaciones, sus momentos y los modelos que más se usan.

### 05. Variables aleatorias y su distribución

La variable aleatoria como función medible, la probabilidad que induce y la función de distribución que la describe.

- Variable aleatoria y función de probabilidad inducida
- Operaciones con variables aleatorias: sumas, productos y máximos siguen siendo variables
- La función de distribución y sus propiedades, demostradas
- Variables discretas y la función de masa
- Variables continuas y la función de densidad
- Variables mixtas: el monto de un reclamo con deducible
- Cuantiles y la función cuantil

**Laboratorios**

- Dibuja una función de distribución con escalones y tramos continuos y mira la masa y la densidad que le corresponden
- Mueve el deducible de una póliza y mira cómo aparece un salto en cero en la distribución del pago
- La variable como flecha: elige un experimento y una regla X(ω) y mira cómo cada resultado lleva su probabilidad a un punto de la recta
- Suma, producto y máximo de dos dados: mira la tabla de 36 resultados recolorearse para cada variable y la masa que resulta
- La función cuantil: arrastra u en el eje vertical y mira el cuantil saltar en un escalón o elegir el extremo de un tramo plano de F

**Prácticas**

- Grafica en Python la función de distribución empírica de mil montos simulados con un deducible y compárala con la teórica usando `scipy.stats`. Qué observar: el salto en cero y que la empírica se pega a la teórica al crecer la muestra.

**La idea clave:** Toda la información de una variable aleatoria está en su función de distribución.

### 06. Transformaciones de variables aleatorias

La ley de Y = g(X) cuando X e Y son discretas, cuando X es continua e Y discreta y cuando ambas son continuas.

- Función medible y la ley de probabilidad de Y = g(X)
- Caso 1: X y Y discretas
- Caso 2: X continua y Y discreta
- Caso 3: X y Y continuas: el teorema del cambio de variable para g monótona, demostrado
- g no monótona: sumar sobre las ramas de la inversa
- La transformada integral de probabilidad: F(X) es uniforme; generar variables con ella está en Simulación

**Laboratorios**

- Transforma una densidad: elige g y mira cómo se estira y se comprime el histograma de Y
- Y = X²: mira cómo se suman las dos ramas cuando g no es monótona
- De discreta a discreta: agrupa los valores de X que van a la misma imagen y mira sumarse sus masas en Y = g(X)
- De continua a discreta: corta la recta con una función escalón y mira el área de cada tramo convertirse en una barra
- El cambio de variable paso a paso: elige g monótona, mira un intervalo pequeño de x y su imagen, y cómo el cociente de longitudes |g′| fija la nueva altura de la densidad
- F(X) es uniforme: aplica a X su propia F y mira aplanarse el histograma; aplica una F equivocada y mira que no

**Prácticas**

- Deriva con SymPy la densidad de Y = −log(U) para U uniforme y compárala con el histograma de cien mil valores simulados en NumPy. Qué observar: aparece la exponencial, y la misma idea sirve para cualquier distribución con F invertible.

**La idea clave:** Para transformar una densidad hay que compensar cuánto estira la transformación: el valor absoluto de la derivada de la inversa.

### 07. Valor esperado, momentos y funciones generatrices

El valor esperado de una función de X, la media y la varianza, la desigualdad de Chebyshev y las funciones que codifican todos los momentos.

- Valor esperado de una variable y de una función de una variable
- Momentos, media y varianza, con sus propiedades
- Las desigualdades de Markov y de Chebyshev, demostradas
- Otras características: mediana, moda, cuantiles, asimetría y curtosis
- La función generatriz de probabilidades para variables con valores enteros
- La función generatriz de momentos: propiedades y unicidad
- La función característica: definición y primeras propiedades (su teoría completa está en Probabilidades avanzadas)

**Laboratorios**

- La esperanza como centro de masa: mueve las masas de una variable discreta y mira el punto de equilibrio
- Chebyshev: elige una distribución y k, y compara la cota con la probabilidad real de alejarse k desviaciones
- Markov frente a la realidad: elige una variable no negativa y a, compara la cota E(X)/a con P(X ≥ a) y busca la variable que hace exacta la cota
- Arrastra la cola: deforma una distribución y mira moverse la media, la mediana y la moda junto con la asimetría y la curtosis
- La generatriz de probabilidades: escribe G(s) y mira sus coeficientes convertirse en las barras de la masa y su derivada en s = 1 dar la media
- Calculadora de momentos: deriva M(t) en cero paso a paso para varios modelos y mira salir la media y la varianza

**Prácticas**

- Calcula con SymPy la función generatriz de momentos de una gamma, deriva para obtener la media y la varianza, y compáralas con `scipy.stats.gamma.stats`. Qué observar: cada derivada en cero da un momento.

**La idea clave:** Una función generatriz guarda todos los momentos en una sola función: derivar en cero los recupera.

### 08. Modelos probabilísticos discretos

Uniforme, Bernoulli, binomial, hipergeométrica, geométrica, binomial negativa y Poisson, con dónde aparece cada una.

- Uniforme discreta y Bernoulli
- Binomial: n ensayos independientes
- Hipergeométrica: extraer sin reemplazo, y su límite binomial
- Geométrica desde cero y desde uno, y la falta de memoria
- Binomial negativa desde cero y desde r
- Poisson y el teorema de aproximación de la binomial, demostrado
- Media, varianza y función generatriz de cada modelo
- El hilo del curso: el número de siniestros del mes como binomial y como Poisson

**Laboratorios**

- La binomial que se vuelve Poisson: sube n y baja p con np fijo y mira cómo se superponen las dos funciones de masa
- El explorador de modelos discretos: elige uno, mueve sus parámetros y mira la masa, la media y la varianza
- Sin reemplazo y con reemplazo: sube el tamaño de la urna con la proporción fija y mira la hipergeométrica pegarse a la binomial
- La falta de memoria: ya llevas k fracasos; mueve k y mira que la distribución de los que faltan es la misma geométrica
- Los siniestros del mes: simula meses con semilla, cuenta los siniestros y compara el histograma con la binomial y la Poisson ajustadas

**Prácticas**

- Compara en R con `dbinom` y `dpois` la binomial(n, λ/n) y la Poisson(λ) para n = 10, 100 y 1000, y mide la distancia en variación total. Qué observar: la distancia baja como 1/n.

**La idea clave:** Cada modelo discreto nace de un mecanismo: ensayos, extracciones o esperas; reconocer el mecanismo es elegir el modelo.

### 09. Modelos probabilísticos continuos

Uniforme, exponencial, gamma, chi-cuadrado, beta, normal y Cauchy, y las relaciones entre ellas.

- Uniforme continua
- Exponencial y la falta de memoria, demostrada como caracterización
- Gamma, la función Γ y la chi-cuadrado como caso particular
- Beta: proporciones en [0, 1]
- La normal: la integral de Gauss, estandarizar y la tabla
- Cauchy: una densidad sin media
- El mapa de las relaciones entre distribuciones
- El hilo del curso: el monto de un reclamo como gamma

**Laboratorios**

- El explorador de densidades: elige una distribución, mueve sus parámetros y mira la densidad, la distribución y los cuantiles
- Promedios de Cauchy: sube el número de datos y mira cómo el promedio no se estabiliza nunca
- La exponencial sin memoria: mueve el tiempo ya esperado y mira la cola condicional coincidir con la original; cambia a una gamma y mira que no
- La integral de Gauss: mira la demostración con coordenadas polares animada, del cuadrado al disco, hasta el valor √π
- Predice la beta: mueve α y β, apuesta la forma (U, campana, J o plana) y luego mírala
- El mapa de las distribuciones: haz clic en una flecha entre dos modelos (suma, límite o caso particular) y mira la relación simulada

**Prácticas**

- Verifica en Python con `scipy.stats` que la suma de k exponenciales independientes de tasa λ tiene la densidad gamma(k, λ), comparando cuantiles simulados y teóricos en un gráfico Q-Q. Qué observar: los puntos sobre la recta, y la curvatura si cambias k.

**La idea clave:** Los modelos continuos forman una familia: la exponencial suma gammas, la gamma da la chi-cuadrado y la normal está en el centro.

## Parte 3 · Vectores aleatorios

Varias variables a la vez: su ley conjunta, sus marginales y condicionales, la independencia y cómo se transforman y se suman.

### 10. Vectores aleatorios y distribución conjunta

La ley de un vector, la densidad conjunta, las marginales, las condicionales y la independencia de variables.

- Los borelianos de Rⁿ y el vector aleatorio
- La función de distribución conjunta y sus propiedades
- Vectores discretos, continuos y mixtos; la densidad conjunta
- Distribuciones y densidades marginales
- Distribuciones condicionales: caso discreto y caso con densidad conjunta
- Independencia de variables aleatorias y la factorización de la densidad
- Independencia de eventos frente a independencia de variables

**Laboratorios**

- Una densidad conjunta en tres dimensiones: córtala en x fijo y mira la densidad condicional que queda, renormalizada
- Marginales iguales, conjuntas distintas: mueve la dependencia y mira cómo las marginales no cambian
- La distribución conjunta en el plano: arrastra la esquina (x, y) y mira la probabilidad del cuadrante, y la de un rectángulo con cuatro valores de F
- Las marginales en los márgenes: mira una tabla de doble entrada sumar filas y columnas y escribir las marginales a los lados
- ¿Factoriza? Mueve el soporte de una densidad uniforme del cuadrado al triángulo y mira que las variables pasan a ser dependientes aunque la fórmula sea constante

**Prácticas**

- Construye en Python la tabla conjunta del número de reclamos y el tipo de póliza, calcula marginales y condicionales con NumPy y prueba la independencia comparando con el producto. Qué observar: qué celdas se alejan del producto de las marginales.

**La idea clave:** La conjunta determina las marginales, pero las marginales no determinan la conjunta: la dependencia es información extra.

### 11. Transformaciones de vectores aleatorios y convolución

La ley de una función de un vector, el jacobiano y la suma de variables independientes por convolución y por transformadas.

- Caso discreto: sumar la masa sobre las preimágenes
- Caso continuo: el teorema del cambio de variable con el jacobiano (el jacobiano está en Cálculo en varias variables)
- Distribuciones de funciones de variables independientes: máximo, mínimo, cociente
- La convolución: caso discreto, de densidades y de funciones de distribución
- Funciones generatrices y transformadas de Fourier y Laplace: la suma independiente se vuelve producto
- El hilo del curso: el monto total como suma de reclamos
- Los estadísticos de orden de una muestra están en Inferencia estadística

**Laboratorios**

- La convolución deslizante: mueve una densidad sobre la otra y mira construirse la densidad de la suma
- Suma dados: agrega dados uno por uno y mira la forma de la distribución de la suma
- El jacobiano en el plano: aplica (x, y) → (x + y, x − y) o el paso a polares y mira deformarse una cuadrícula y cambiar el área de cada celda
- Máximo y mínimo: elige n y la distribución y mira la densidad del máximo y del mínimo de n independientes junto al histograma simulado
- El monto total: simula con semilla el número de reclamos y sus montos y mira el histograma del total, con su átomo en cero

**Prácticas**

- Calcula en Python con `numpy.convolve` la distribución de la suma de n dados y compárala con la que da el producto de funciones generatrices en SymPy. Qué observar: los dos caminos dan los mismos coeficientes.

**La idea clave:** La ley de una suma de independientes es la convolución de las leyes; en el mundo de las transformadas, un producto.

### 12. Covarianza, correlación y esperanza condicional

Cómo varían juntas dos variables, la esperanza condicional como mejor predicción y la regresión.

- El valor esperado de un producto de variables independientes
- Covarianza y la varianza de una suma
- El coeficiente de correlación y la desigualdad de Cauchy-Schwarz
- Esperanza condicional: caso discreto y con densidad
- Las leyes de la esperanza total y de la varianza total, demostradas
- Regresión: la esperanza condicional como el mejor predictor cuadrático
- La función generatriz de momentos de un vector
- La esperanza condicional respecto de una σ-álgebra está en Probabilidades avanzadas

**Laboratorios**

- Nube de puntos con correlación: mueve ρ y mira la nube, la recta de regresión y la curva de esperanza condicional
- Correlación cero sin independencia: arma una nube con forma de parábola y mira que ρ = 0
- La varianza de una suma: mueve la covarianza y mira el término 2Cov(X, Y) agrandar o achicar la dispersión de X + Y
- Varianza total en barras: separa la varianza en la media de las varianzas condicionales y la varianza de las medias, y mueve cuán distintos son los grupos
- El mejor predictor: dibuja una función h(x), mira su error cuadrático medio y arrástrala hasta comprobar que el mínimo es E(Y | X)

**Prácticas**

- Simula en Python el monto total con número de reclamos Poisson y montos gamma, y verifica la ley de la varianza total comparando con la fórmula. Qué observar: qué parte de la varianza viene del número de reclamos y qué parte de los montos.

**La idea clave:** La esperanza condicional es la mejor predicción de una variable con la información de otra.

### 13. Sumas de muchas variables: ley de los grandes números y teorema central del límite

Por qué el promedio se estabiliza y por qué la suma se parece a una normal, en su versión elemental.

- La desigualdad de Chebyshev y la ley débil de los grandes números
- La frecuencia relativa como estimación de la probabilidad (Bernoulli)
- De Moivre-Laplace: la binomial se acerca a la normal
- El teorema central del límite: enunciado y uso, con la corrección por continuidad
- Qué tan rápido: tamaño de muestra y límites de la aproximación
- Las demostraciones con convergencia en distribución, la ley fuerte y Lindeberg-Feller están en Probabilidades avanzadas

**Laboratorios**

- El promedio que se estabiliza: lanza monedas o dados y mira la banda de Chebyshev cerrarse
- Suma de variables: elige la distribución de partida y el número de sumandos, y mira cómo el histograma se vuelve normal
- Bernoulli: fija el error y la confianza y compara el n que pide la cota de Chebyshev con el que pide el teorema central del límite
- De Moivre-Laplace: sube n y mira la binomial con la normal encima, y P(X ≤ k) con y sin corrección por continuidad
- ¿Cuántos datos hacen falta? Elige la asimetría de la distribución de partida y mira desde qué n la aproximación normal de la cola falla menos de un punto porcentual

**Prácticas**

- En Python, simula 10.000 promedios de n variables exponenciales para n = 1, 5, 30 y compáralos con la normal del TCL. Qué observar: a partir de qué n la aproximación es buena y dónde falla primero (las colas)

**La idea clave:** El promedio se estabiliza y la suma estandarizada se vuelve normal, sin importar mucho de dónde vienen las variables.

## Parte 4 · La normal y sus parientes

La normal en varias dimensiones y las distribuciones que nacen de ella, que son el lenguaje de toda la estadística.

### 14. La distribución normal multivariante

El vector normal, su matriz de covarianzas, sus marginales y condicionales, y las correlaciones parcial y múltiple.

- Definición por combinaciones lineales y la densidad con la matriz de covarianzas
- Las elipses de igual densidad y los valores propios de la covarianza
- Transformaciones lineales de un vector normal
- En la normal, no correlacionadas implica independientes, demostrado
- Distribuciones marginales y condicionales, demostradas con el complemento de Schur
- Coeficiente de correlación parcial
- Coeficiente de correlación múltiple

**Laboratorios**

- La normal bivariada: mueve las varianzas y ρ y mira las elipses de nivel girar y estirarse
- Condiciona en X = x: arrastra x y mira la normal condicional de Y moverse por la recta de regresión con varianza fija
- Transforma la normal: aplica una matriz A a una nube normal estándar y mira la nube nueva y su covarianza AAᵀ
- No correlacionadas, ¿independientes? Compara una normal bivariada con ρ = 0 y un par (X, S·X) con signo S al azar: marginales normales, correlación cero y dependencia total
- Correlación parcial: mueve la influencia de Z sobre X y sobre Y y mira la correlación de X y Y antes y después de quitar Z
- Correlación múltiple: agrega predictores uno a uno y mira crecer el coeficiente R entre Y y su mejor combinación lineal

**Prácticas**

- Genera en Python normales bivariadas con `numpy.random.Generator.multivariate_normal` y verifica la fórmula de la media y la varianza condicional promediando en franjas finas de x. Qué observar: la varianza condicional no depende de x.

**La idea clave:** En la normal multivariante todo se calcula con la media y la matriz de covarianzas, y condicionar es una regresión lineal.

### 15. Distribuciones relacionadas con la normal

La chi-cuadrado, la t de Student, la F de Snedecor y la z de Fisher, centrales y no centrales, con sus densidades deducidas.

- Chi-cuadrado central: suma de cuadrados de normales, deducida
- Chi-cuadrado no central y su parámetro de no centralidad
- La t de Student: normal entre raíz de chi-cuadrado
- La F de Snedecor central y no central
- La z de Fisher como transformación de la F
- Cómo se usan en la estimación y los contrastes: está en Inferencia estadística

**Laboratorios**

- Construye la chi-cuadrado sumando cuadrados de normales uno a uno y mira su densidad tomar forma
- La t contra la normal: sube los grados de libertad y mira cómo se adelgazan las colas
- No centralidad: desplaza las medias de las normales y mira la chi-cuadrado no central correrse a la derecha según el parámetro δ
- La F como cociente: elige los grados del numerador y del denominador y mira la densidad F sobre el histograma de cocientes de chi-cuadrado simuladas
- La z de Fisher: cambia los grados y mira cómo ½ log F acerca a la normal una densidad sesgada

**Prácticas**

- Simula en R el cociente de una normal estándar y la raíz de una chi-cuadrado sobre sus grados de libertad, y compara cuantiles con `qt`. Qué observar: las colas pesadas con pocos grados de libertad y el acercamiento a la normal.

**La idea clave:** Chi-cuadrado, t y F se arman con normales independientes: sumas de cuadrados y cocientes.

### 16. Distribución de formas cuadráticas

Cuándo una forma cuadrática en normales es chi-cuadrado y cuándo dos de ellas son independientes.

- Formas cuadráticas en vectores normales
- La forma es chi-cuadrado si y solo si la matriz es idempotente: condiciones necesarias y suficientes
- Independencia de una forma lineal y una cuadrática
- Independencia de dos formas cuadráticas: el teorema de Craig
- El teorema de Cochran
- Lo que viene: la media y la varianza muestrales en poblaciones normales están en Inferencia estadística; el modelo lineal, en Modelos lineales

**Laboratorios**

- Proyecciones e idempotencia: elige una matriz de proyección y mira el histograma de la forma cuadrática ajustarse a una chi-cuadrado con tantos grados como su rango
- Cochran en vivo: descompón la suma de cuadrados en dos proyecciones y mira la nube de las dos partes sin correlación
- La media de una forma: elige Σ y A y mira la media tr(AΣ) frente a la media de XᵀAX simulada
- Lineal y cuadrática: mira la nube de (BX, XᵀAX) cuando BA = 0 y cuando BA ≠ 0, y su correlación de rangos
- Craig: elige dos matrices A y B, mira el producto AB y la nube de las dos formas cuadráticas, sin estructura solo cuando AB = 0

**Prácticas**

- Verifica en Python con NumPy y SciPy, simulando, que xᵀAx sigue una chi-cuadrado con grados igual al rango cuando A es idempotente y que no la sigue cuando no lo es. Qué observar: el estadístico de Kolmogorov-Smirnov frente a la chi-cuadrado en los dos casos.

**La idea clave:** Proyectar un vector normal sobre subespacios ortogonales da sumas de cuadrados independientes y chi-cuadrado.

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

---

# Espacios probabilizados finitos e infinitos

*De las 200 pólizas de la cartera, 30 tuvieron siniestro el año pasado. Un auditor saca diez al azar: ¿qué tan probable es que encuentre al menos dos con siniestro? Si las saca sin devolverlas, la respuesta es 0,4590; si las devuelve, 0,4557. Las dos cuentas salen de contar casos igualmente probables. Este capítulo arma los espacios de probabilidad que se usan todos los días: los **finitos equiprobables**, donde calcular es contar; los **numerables**, como el de esperar el primer éxito, donde la probabilidad se reparte en infinitos puntos, y los **no numerables**, donde calcular es medir longitudes y áreas, como en la aguja de Buffon. Al final, la paradoja de Bertrand muestra que «al azar» no basta: el modelo hay que elegirlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html), un espacio de probabilidad $(\Omega,\mathcal F,P)$ quedó definido por tres axiomas, y de ellos salieron todas las reglas de cálculo. Pero los axiomas no dicen **cuánto** vale $P$ en cada suceso: dicen solo qué propiedades debe tener. Este capítulo construye las probabilidades concretas. Hay tres tipos de espacio, según el tamaño de $\Omega$, y en cada uno la probabilidad se define de una manera distinta: con pesos en los puntos cuando $\Omega$ es finito o numerable, y con longitudes, áreas o volúmenes cuando no lo es.

## Espacios finitos y espacios con puntos equiprobables

> **Imagínalo así.** Una tómbola de rifa tiene bolas numeradas del mismo tamaño y del mismo peso. Nadie discute que cada bola tiene la misma oportunidad de salir: la simetría física de la tómbola es el argumento. Si además le pegas a una bola un poco de plomo, la simetría se rompe y cada bola tiene su propio peso. Los espacios finitos son eso: una tómbola con un peso en cada bola; los equiprobables, una tómbola sin plomo.

**Definición 3.1** (espacio de probabilidad discreto). Un espacio de probabilidad $(\Omega,\mathcal F,P)$ es **discreto** (*discrete*) si $\Omega$ es finito o numerable y $\mathcal F=\mathcal P(\Omega)$, la familia de todos los subconjuntos. Si $\Omega$ es finito, se dice **espacio finito** (*finite probability space*). Los números $p_\omega=P(\{\omega\})$ son los **pesos** (*weights*) de los puntos.

**Proposición 3.2** (una probabilidad discreta es una lista de pesos). Sea $\Omega$ finito o numerable. Si $P$ es una probabilidad sobre $\mathcal P(\Omega)$, sus pesos cumplen $p_\omega\ge0$, $\sum_{\omega\in\Omega}p_\omega=1$ y

$$
P(A)=\sum_{\omega\in A}p_\omega\qquad\text{para todo }A\subseteq\Omega.\tag{3.1}
$$

Al revés, cualquier familia de números $p_\omega\ge0$ con suma $1$ define, por [(3.1)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-pesos), una probabilidad sobre $\mathcal P(\Omega)$.

La idea: un suceso de un espacio numerable es la unión disjunta y numerable de sus puntos, así que la aditividad numerable lo descompone en pesos; y al revés, una suma de términos no negativos se puede reagrupar como se quiera.

**Demostración · [Proposición 3.2](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-pesos).** Sea $P$ una probabilidad. Cada $p_\omega=P(\{\omega\})$ es no negativo por el primer axioma. Un suceso $A$ es finito o numerable, y es la unión disjunta de los conjuntos $\{\omega\}$ con $\omega\in A$; la aditividad numerable da [(3.1)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-pesos). Con $A=\Omega$, la suma de todos los pesos es $P(\Omega)=1$.

Al revés, sean $p_\omega\ge0$ con suma $1$ y defina $P$ por [(3.1)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-pesos). Entonces $P(A)\ge0$ y $P(\Omega)=1$. Si $A_1,A_2,\dots$ son disjuntos y $A=\bigcup_iA_i$, cada punto de $A$ está en exactamente un $A_i$, y como los términos son no negativos la serie se puede reordenar y agrupar por bloques sin cambiar su suma ([Sucesiones y series, cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)):

$$
P(A)=\sum_{\omega\in A}p_\omega=\sum_{i}\sum_{\omega\in A_i}p_\omega=\sum_iP(A_i).
$$

Los tres axiomas se cumplen. $\blacksquare$

∎

Cuando todos los pesos son iguales, la fórmula [(3.1)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-pesos) se vuelve un conteo.

**Definición 3.3** (espacio equiprobable). Un espacio finito con $|\Omega|=m$ es **equiprobable** (*equally likely*, o de puntos equiprobables) si $p_\omega=1/m$ para todo $\omega$. En él,

$$
P(A)=\frac{|A|}{|\Omega|}=\frac{\text{casos favorables}}{\text{casos posibles}}.\tag{3.2}
$$

La fórmula [(3.2)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-laplace) es la **regla de Laplace** (*Laplace's rule*), y era la definición de probabilidad antes de Kolmogorov, como se vio en el [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html). Aquí ya no es una definición sino un caso particular de la proposición anterior, con una hipótesis que hay que justificar: que los puntos sean simétricos.

**Ejemplo 3.4** (dos dados). Se lanzan dos dados distinguibles, uno rojo y uno azul. El espacio $\Omega=\{1,\dots,6\}^2$ tiene $36$ pares $(i,j)$, y la simetría de cada dado y la falta de influencia de uno sobre otro justifican la equiprobabilidad. La suma vale $7$ en los seis pares $(1,6),(2,5),\dots,(6,1)$, así que $P(\text{suma}=7)=6/36=1/6$. La suma vale $2$ solo en $(1,1)$: $P(\text{suma}=2)=1/36$. El máximo de los dos vale $4$ en los $16-9=7$ pares de $\{1,\dots,4\}^2$ que no están en $\{1,2,3\}^2$: probabilidad $7/36$.

*Diagrama: **Dos dados como cuadrícula de 36 puntos.** El dado rojo en el eje horizontal y el azul en el vertical; cada punto es un resultado $(i,j)$. Las diagonales que bajan de izquierda a derecha agrupan los pares con la misma suma: la de suma $7$, resaltada, tiene seis puntos, la más larga. A la derecha, la cuenta: $6$ casos favorables entre $36$ posibles, $P=1/6$. Contar puntos de la cuadrícula es calcular probabilidades.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-1))

El error clásico es tomar como equiprobables resultados que no lo son.

**Ejemplo 3.5** (el error de D'Alembert). Se lanzan dos monedas. Si se describe el resultado por el **número de caras**, $\Omega'=\{0,1,2\}$, y se le pone peso $1/3$ a cada punto, sale $P(\text{al menos una cara})=2/3$. Es el razonamiento que se le atribuye a D'Alembert en su artículo «Croix ou pile» de la *Encyclopédie* (1754). Pero con monedas distinguibles el espacio simétrico es $\Omega=\{CC,CS,SC,SS\}$, con cuatro puntos equiprobables, y «una cara» ocupa dos de ellos. Los pesos correctos de $\Omega'$ son $1/4$, $1/2$ y $1/4$, y $P(\text{al menos una cara})=3/4$. Los dos espacios describen el mismo experimento; solo en el segundo la simetría justifica pesos iguales.

*Diagrama: **Dos espacios para dos monedas.** A la izquierda, $\Omega=\{CC,CS,SC,SS\}$ con cuatro casillas del mismo tamaño. A la derecha, $\Omega'=\{0,1,2\}$, el número de caras, con barras de alto $1/4$, $1/2$ y $1/4$: las flechas muestran que $CS$ y $SC$ van a parar al mismo punto $1$. Abajo, en gris, las barras iguales de $1/3$ del error de D'Alembert, tachadas.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-2))

## Contar para calcular: permutaciones, combinaciones, pares, extracciones con y sin reemplazo

En un espacio equiprobable todo se reduce a contar $|A|$ y $|\Omega|$. Las técnicas de conteo están en [Matemáticas discretas, cap. 2](https://aaramirez.github.io/matematicas-discretas/02-conteo.html); aquí se usan, y lo que importa es elegir el espacio en el que los puntos son de verdad equiprobables.

La herramienta de base es la **regla del producto** (*rule of product*): si un resultado se arma en dos etapas, con $a$ opciones en la primera y $b$ en la segunda sin importar qué se eligió antes, hay $ab$ **pares** posibles. Repetida $k$ veces da los cuatro modelos de extracción de $k$ objetos de una urna con $n$.

**Proposición 3.6** (los cuatro modelos de extracción). El número de maneras de extraer $k$ objetos de un conjunto de $n$ es:

(a) con orden y con reemplazo (listas de largo $k$): $n^k$;

(b) con orden y sin reemplazo (**variaciones** o **permutaciones parciales**, *k-permutations*), si $k\le n$: $(n)_k=n(n-1)\cdots(n-k+1)=\dfrac{n!}{(n-k)!}$, y con $k=n$, las $n!$ **permutaciones** (*permutations*);

(c) sin orden y sin reemplazo (**combinaciones**, *combinations*): $\dbinom nk=\dfrac{n!}{k!\,(n-k)!}$;

(d) sin orden y con reemplazo (**combinaciones con repetición**, *multisets*): $\dbinom{n+k-1}{k}$.

**Demostración · [Proposición 3.6](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-extracciones).** (a) y (b) son la regla del producto: $n$ opciones en cada etapa, o $n,n-1,\dots,n-k+1$ si los objetos no vuelven. (c) Cada subconjunto de $k$ objetos se puede ordenar de $k!$ maneras, y cada lista sin repeticiones sale de exactamente un subconjunto; luego $(n)_k=k!\binom nk$. (d) Un multiconjunto de tamaño $k$ queda determinado por cuántas veces se elige cada objeto, y eso se codifica como una fila de $k$ estrellas y $n-1$ barras que separan los objetos: elegir las posiciones de las $k$ estrellas entre $n+k-1$ lugares da $\binom{n+k-1}k$. $\blacksquare$

∎

*Diagrama: **Los cuatro modelos de extracción en una tabla de dos por dos.** Las filas dicen si importa el orden y las columnas si hay reemplazo. Cada casilla lleva la fórmula y el valor para $n=5$ objetos y $k=3$ extracciones: $5^3=125$, $(5)_3=60$, $\binom53=10$ y $\binom73=35$. La casilla de las combinaciones con repetición lleva un aviso: sus resultados no son equiprobables cuando se extrae al azar.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-3))

Ese aviso es la lección del ejemplo de D'Alembert en otra forma. Si se sacan dos bolas con reemplazo de una urna con las bolas $1$ y $2$, las listas $(1,1),(1,2),(2,1),(2,2)$ son equiprobables, y los multiconjuntos $\{1,1\},\{1,2\},\{2,2\}$ no: tienen probabilidades $1/4$, $1/2$ y $1/4$. Las combinaciones con repetición sirven para **contar** los resultados, pero para calcular probabilidades hay que pasar por las listas.

> **Laboratorio interactivo: Calculadora de conteo: describe una extracción (con o sin orden, con o sin reemplazo) y mira la fórmula, los pasos y la lista de casos cuando son pocos**
>
> Elige $n$ y $k$ y marca si importa el orden y si hay reemplazo. La calculadora escribe la fórmula, el número de casos y, cuando son pocos, la lista completa. En el modelo sin orden y con reemplazo, cada multiconjunto aparece con su probabilidad real cuando se extrae al azar, que no es la misma para todos. La lectura compara el número de listas con el de resultados sin orden.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-3

Sin reemplazo, da lo mismo contar con orden o sin orden, siempre que se cuente igual arriba y abajo.

**Proposición 3.7** (el orden no cambia la probabilidad). Sea $A$ un suceso de una extracción de $k$ objetos sin reemplazo que solo depende de **qué** objetos salieron. Su probabilidad es la misma en el espacio de las $(n)_k$ listas equiprobables que en el de los $\binom nk$ subconjuntos equiprobables.

**Demostración · [Proposición 3.7](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-orden).** Cada subconjunto corresponde a exactamente $k!$ listas, y si el subconjunto está en $A$ también lo están sus $k!$ listas. Así, $|A_{\text{listas}}|=k!\,|A_{\text{subconj}}|$ y $(n)_k=k!\binom nk$, y los cocientes de [(3.2)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-laplace) coinciden. $\blacksquare$

∎

*Diagrama: **Elegir el espacio de una extracción.** Un diagrama de flujo con dos preguntas: «¿los objetos vuelven a la urna?» y «¿importa el orden?». Las cuatro salidas llevan a $n^k$, $(n)_k$, $\binom nk$ y $\binom{n+k-1}k$. Una tercera pregunta, «¿son equiprobables los resultados?», devuelve la rama de los multiconjuntos a las listas con reemplazo. Al pie, la regla: cuenta en el espacio donde la simetría justifica pesos iguales.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-4))

## Las probabilidades multinomial e hipergeométrica

**Observación 3.8** (La cartera). La cartera del curso tiene $N=200$ pólizas de auto. El año pasado, $K=30$ de ellas tuvieron al menos un siniestro, el $15\,\%$. Un auditor revisa una muestra de $n=10$ pólizas elegidas al azar. Sea $X$ el número de pólizas con siniestro en la muestra. ¿Cuánto vale $P(X\ge2)$?

**Teorema 3.9** (probabilidad hipergeométrica). De una población de $N$ objetos, $K$ de ellos marcados, se extraen $n$ sin reemplazo y al azar (los $\binom Nn$ subconjuntos de tamaño $n$ son equiprobables). La probabilidad de obtener exactamente $j$ marcados es

$$
P(X=j)=\frac{\dbinom Kj\dbinom{N-K}{n-j}}{\dbinom Nn},\qquad \max(0,\,n-N+K)\le j\le\min(n,K).\tag{3.3}
$$

Estas probabilidades suman $1$.

**Demostración · [Teorema 3.9](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-hiper).** Por la regla del producto, un subconjunto con exactamente $j$ marcados se arma eligiendo $j$ de los $K$ marcados y $n-j$ de los $N-K$ sin marcar: hay $\binom Kj\binom{N-K}{n-j}$. La regla de Laplace da [(3.3)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-hiper). Los sucesos $\{X=j\}$ son disjuntos y cubren $\Omega$, porque cada muestra tiene algún número de marcados; por la aditividad, sus probabilidades suman $P(\Omega)=1$. Leído al revés, esto demuestra la **identidad de Vandermonde** (*Vandermonde's identity*) $\sum_j\binom Kj\binom{N-K}{n-j}=\binom Nn$. $\blacksquare$

∎

Con la cartera, $\binom{200}{10}=22\,451\,004\,309\,013\,280$ muestras equiprobables. Las que tienen exactamente dos pólizas con siniestro son $\binom{30}2\binom{170}8$, y restando del total los casos de cero y de una:

$$
P(X=0)=0{,}1889,\qquad P(X=1)=0{,}3521,\qquad P(X\ge2)=0{,}4590.
$$

El modelo es la **distribución hipergeométrica** $\text{Hiper}(N,K,n)$; aquí es un espacio de probabilidad construido contando, y el [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) la retoma como variable aleatoria. Con reemplazo, el auditor podría ver dos veces la misma póliza, y la cuenta cambia.

**Teorema 3.10** (extracciones con reemplazo). Si los $n$ objetos se extraen **con** reemplazo y las $N^n$ listas son equiprobables, la probabilidad de obtener exactamente $j$ marcados es

$$
P(X=j)=\binom nj p^j(1-p)^{n-j},\qquad p=\frac{K}{N},\quad j=0,1,\dots,n.\tag{3.4}
$$

**Demostración · [Teorema 3.10](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-binom).** Una lista con exactamente $j$ marcados se arma eligiendo las $j$ posiciones de los marcados, de $\binom nj$ maneras, después un objeto marcado para cada una de esas posiciones, de $K^j$ maneras, y uno sin marcar para cada una de las otras, de $(N-K)^{n-j}$ maneras. Al dividir entre $N^n$ queda $\binom nj(K/N)^j\bigl((N-K)/N\bigr)^{n-j}$. $\blacksquare$

∎

Con $p=0{,}15$, $P(X\ge2)=1-0{,}1969-0{,}3474=0{,}4557$: un poco menos que sin reemplazo. Las dos distribuciones casi coinciden porque la muestra es chica frente a la población: sacar una póliza con siniestro apenas cambia la proporción de las que quedan.

*Diagrama: **Sin reemplazo y con reemplazo en la cartera.** Barras pareadas para $j=0,1,\dots,5$ pólizas con siniestro en la muestra de diez: la hipergeométrica $(200,30,10)$ y la binomial $(10;\,0{,}15)$. Las alturas casi coinciden ($0{,}1889$ frente a $0{,}1969$ en $j=0$; $0{,}3521$ frente a $0{,}3474$ en $j=1$; $0{,}2836$ frente a $0{,}2759$ en $j=2$). A la derecha, las dos colas $P(X\ge2)$: $0{,}4590$ y $0{,}4557$. La hipergeométrica está un poco más concentrada en el centro.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-5))

**Teorema 3.11** (de la hipergeométrica a la binomial). Si $N\to\infty$ y $K=K_N$ con $K_N/N\to p\in(0,1)$, entonces, para $n$ y $j$ fijos,

$$
\frac{\dbinom{K_N}j\dbinom{N-K_N}{n-j}}{\dbinom Nn}\longrightarrow\binom nj p^j(1-p)^{n-j}.
$$

La idea: con la población enorme, cada extracción deja la proporción de marcados casi igual, y extraer sin reemplazo se parece a extraer con reemplazo.

**Demostración · [Teorema 3.11](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-hiper-binom).** Escribe cada combinatorio como cociente de factoriales descendentes: $\binom Kj=(K)_j/j!$, y lo mismo con los otros dos. Entonces

$$
\frac{\binom Kj\binom{N-K}{n-j}}{\binom Nn}=\frac{n!}{j!\,(n-j)!}\cdot\frac{(K)_j\,(N-K)_{n-j}}{(N)_n}
=\binom nj\prod_{i=0}^{j-1}\frac{K-i}{N-i}\cdot\prod_{i=0}^{n-j-1}\frac{N-K-i}{N-j-i},
$$

donde el denominador $(N)_n=N(N-1)\cdots(N-n+1)$ se repartió entre los dos productos. Para $i$ fijo, $\frac{K_N-i}{N-i}=\frac{K_N/N-i/N}{1-i/N}\to p$ y $\frac{N-K_N-i}{N-j-i}\to1-p$. Hay $j$ factores del primer tipo y $n-j$ del segundo, un número fijo, así que el producto converge a $p^j(1-p)^{n-j}$. $\blacksquare$

∎

### Práctica (en la terminal): Al menos dos pólizas con siniestro en una muestra de diez

Vas a calcular $P(X\ge2)$ con `scipy.stats.hypergeom` y a compararla con mil muestras simuladas sin reemplazo, y lo mismo con reemplazo. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `hipergeometrica_cartera.py` dentro de `probabilidad`.

```
"""Al menos dos pólizas con siniestro en una muestra de diez: fórmula y simulación.

La cartera tiene 200 pólizas y 30 tuvieron siniestro el año pasado.
Uso: python hipergeometrica_cartera.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

N, K, n = 200, 30, 10                      # población, con siniestro, muestra
sin_reemplazo = stats.hypergeom(N, K, n)   # SciPy: hypergeom(M=N, n=K, N=n)
con_reemplazo = stats.binom(n, K / N)

print("P(X >= 2) sin reemplazo, fórmula:", round(sin_reemplazo.sf(1), 4))
print("P(X >= 2) con reemplazo, fórmula:", round(con_reemplazo.sf(1), 4))

rng = np.random.default_rng(2026)
cartera = np.array([1] * K + [0] * (N - K))   # 1 = tuvo siniestro
repeticiones = 1000
sin = np.array([rng.choice(cartera, n, replace=False).sum() for _ in range(repeticiones)])
con = np.array([rng.choice(cartera, n, replace=True).sum() for _ in range(repeticiones)])
print("P(X >= 2) sin reemplazo, simulada:", (sin >= 2).mean())
print("P(X >= 2) con reemplazo, simulada:", (con >= 2).mean())

k = np.arange(0, 7)
frec = np.array([(sin == j).mean() for j in k])
fig, eje = plt.subplots(figsize=(8, 4.5))
eje.bar(k - 0.2, frec, width=0.4, label="1000 muestras simuladas (sin reemplazo)")
eje.bar(k + 0.2, sin_reemplazo.pmf(k), width=0.4, label="hipergeométrica (200, 30, 10)")
eje.plot(k, con_reemplazo.pmf(k), "o--", color="black", label="binomial (10; 0,15)")
eje.set_xlabel("pólizas con siniestro en la muestra")
eje.set_ylabel("probabilidad")
eje.legend()
plt.tight_layout()
plt.savefig("hipergeometrica_cartera.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python hipergeometrica_cartera.py
```

3. Compara las cuatro líneas de la terminal y mira la figura `hipergeometrica_cartera.png`.

**Qué observar:** la fórmula sin reemplazo da $0{,}459$ y la simulación con semilla 2026, $0{,}477$; con reemplazo, $0{,}4557$ y $0{,}426$. Con mil repeticiones, la simulación se aparta de la fórmula en un par de centésimas, más que la diferencia entre los dos modelos ($0{,}003$): para distinguir el muestreo con y sin reemplazo en una muestra de diez de 200 harían falta muchísimas más repeticiones. El [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) dice cuántas.

La hipergeométrica cuenta dos clases de objetos sin reemplazo. Cuando cada repetición tiene más de dos resultados posibles y las repeticiones no se influyen, aparece la multinomial.

**Teorema 3.12** (probabilidad multinomial). Un experimento con $r$ resultados posibles, de probabilidades $p_1,\dots,p_r$ (con $p_i\ge0$ y $\sum p_i=1$), se repite $n$ veces. El espacio es $\Omega=\{1,\dots,r\}^n$, con peso $p_{\omega_1}p_{\omega_2}\cdots p_{\omega_n}$ en cada lista $\omega$. Si $N_i$ es el número de repeticiones con resultado $i$, para $n_1+\dots+n_r=n$,

$$
P(N_1=n_1,\dots,N_r=n_r)=\frac{n!}{n_1!\,n_2!\cdots n_r!}\,p_1^{n_1}p_2^{n_2}\cdots p_r^{n_r}.\tag{3.5}
$$

**Demostración · [Teorema 3.12](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-multinomial).** Los pesos son no negativos y suman $\sum_\omega\prod_ip_{\omega_i}=(p_1+\dots+p_r)^n=1$, al desarrollar el producto de $n$ factores iguales; por la [Proposición 3.2](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-pesos), definen una probabilidad. Todas las listas con $n_i$ resultados $i$ para cada $i$ tienen el mismo peso, $\prod_ip_i^{n_i}$, porque el producto no depende del orden. Cuántas son: hay que elegir las $n_1$ posiciones del resultado $1$, de $\binom n{n_1}$ maneras, después las $n_2$ del resultado $2$ entre las $n-n_1$ que quedan, y así sucesivamente; el producto de los combinatorios se simplifica en el **coeficiente multinomial** (*multinomial coefficient*) $\frac{n!}{n_1!\cdots n_r!}$. La aditividad suma los pesos iguales. $\blacksquare$

∎

Ese peso en producto es lo que quiere decir que las repeticiones «no se influyen»; en el [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html) se llama independencia. Con $r=2$, la [(3.5)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-multinomial) es la binomial [(3.4)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-binom).

**Ejemplo 3.13** (seis caras en seis lanzamientos). Al lanzar un dado seis veces, la probabilidad de ver cada cara exactamente una vez es $\frac{6!}{1!\cdots1!}(1/6)^6=720/46\,656=0{,}0154$. Con tres resultados de probabilidades $0{,}5$, $0{,}3$ y $0{,}2$ y $n=10$, el reparto más probable es $(5,3,2)$, el proporcional, y aun así tiene probabilidad $\frac{10!}{5!\,3!\,2!}0{,}5^5\,0{,}3^3\,0{,}2^2=2520\cdot0{,}00003375=0{,}0850$.

*Diagrama: **De dónde sale la fórmula multinomial.** Tres pasos de izquierda a derecha. Primero, una lista de diez resultados con cinco $1$, tres $2$ y dos $3$, cada casilla con su color. Segundo, su peso: $0{,}5^5\cdot0{,}3^3\cdot0{,}2^2$, el mismo para todas las listas con esos conteos, en cualquier orden. Tercero, cuántas listas hay: elegir las posiciones de los $1$, después las de los $2$, y los $3$ quedan en el resto, $\binom{10}5\binom53=2520=\frac{10!}{5!\,3!\,2!}$. El resultado, $0{,}0850$, es el número de listas por el peso común.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-6))

> **Laboratorio interactivo: La multinomial en un triángulo: reparte n lanzamientos entre tres caras y mira la probabilidad de cada reparto como un mapa de calor sobre el triángulo**
>
> Cada punto del triángulo es un reparto $(n_1,n_2,n_3)$ con $n_1+n_2+n_3=n$, y su color es la probabilidad multinomial. Mueve $n$ y las probabilidades $p_1$ y $p_2$ ($p_3$ es lo que falta para $1$); toca un punto para ver su probabilidad y su coeficiente. La lectura marca el reparto más probable, la suma de todas las probabilidades, que siempre da $1$, y cuánto se concentra la masa cerca de $(np_1,np_2,np_3)$ cuando $n$ crece. «Simular» lanza 2000 experimentos con semilla y compara la frecuencia del reparto elegido con su probabilidad.
>
> Toca un punto del triángulo para elegir un reparto. Vértice de abajo a la izquierda: todo en la cara 1; abajo a la derecha: todo en la 2; arriba: todo en la 3.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-4

Cuando la población tiene $r$ clases y se extrae sin reemplazo, el mismo argumento de la [Teorema 3.9](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-hiper) da la **hipergeométrica multivariante** (*multivariate hypergeometric*): $\prod_i\binom{K_i}{n_i}\big/\binom Nn$.

## Espacios numerables: esperar el primer éxito

> **Imagínalo así.** Un vendedor de rifas toca puertas hasta vender la primera. Puede venderla en la primera puerta, en la segunda o en la número cien. No hay un número máximo de puertas, pero cada vez es menos probable seguir sin vender. La probabilidad se reparte entre infinitos resultados, cada uno con menos peso que el anterior, y la suma total sigue siendo uno.

La [Proposición 3.2](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-pesos) vale también si $\Omega$ es numerable: basta una sucesión de pesos con suma $1$. Lo que ya no existe es la equiprobabilidad.

**Proposición 3.14** (no hay probabilidad uniforme en los naturales). Si $\Omega$ es infinito numerable, ninguna probabilidad sobre $\mathcal P(\Omega)$ da el mismo peso a todos los puntos.

**Demostración · [Proposición 3.14](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-no-uniforme).** Si $p_\omega=c$ para todo $\omega$, la [Proposición 3.2](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-pesos) da $1=\sum_{\omega\in\Omega}c$. Si $c=0$, la suma vale $0$; si $c>0$, la serie de infinitos términos iguales a $c$ diverge. Ninguno de los dos casos da $1$. $\blacksquare$

∎

Por eso «elige un número natural al azar» no tiene sentido sin decir con qué pesos. El ejemplo más importante de un espacio numerable es el de la espera.

**Ejemplo 3.15** (esperar el primer éxito). Se repite un ensayo que sale bien con probabilidad $p\in(0,1)$, y las repeticiones no se influyen, como en la [Teorema 3.12](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-multinomial) con $r=2$. Sea $T$ el número del ensayo en que sale el primer éxito. El suceso $\{T=k\}$ dice que los $k-1$ primeros ensayos fallan y el $k$-ésimo sale bien; en el modelo de $n\ge k$ repeticiones su probabilidad es $(1-p)^{k-1}p$, sea cual sea $n$. Así que el espacio natural es $\Omega=\{1,2,3,\dots\}$, con pesos

$$
p_k=(1-p)^{k-1}p,\qquad \sum_{k=1}^\infty(1-p)^{k-1}p=\frac{p}{1-(1-p)}=1.\tag{3.6}
$$

La suma es una serie geométrica. ¿Y el resultado «el éxito no llega nunca»? Está contenido en cada suceso «no hay éxito en los primeros $n$ ensayos», de probabilidad $(1-p)^n$. Esos sucesos decrecen, y por la continuidad de la probabilidad ([cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html)) su intersección tiene probabilidad $\lim(1-p)^n=0$. Se puede dejar fuera de $\Omega$ sin perder nada.

Este modelo es la distribución geométrica $\text{Geo}(p)$, que cuenta ensayos desde uno; el [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) la estudia como variable aleatoria, con sus momentos y su falta de memoria.

**Ejemplo 3.16** (La cartera: buscar una póliza con siniestro). El auditor saca pólizas de la cartera **con** reemplazo hasta dar con una que tuvo siniestro: $p=0{,}15$. La probabilidad de encontrarla en la primera es $0{,}15$; en la segunda, $0{,}85\cdot0{,}15=0{,}1275$. La de necesitar a lo sumo cinco es $1-0{,}85^5=0{,}5563$, y la de necesitar más de diez, $0{,}85^{10}=0{,}1969$. Otra espera: si una póliza tiene siniestro en un mes con probabilidad $0{,}02$, independientemente de un mes a otro, la probabilidad de que pase un año entero sin siniestro es $0{,}98^{12}=0{,}7847$.

*Diagrama: **La masa de la espera repartida en infinitos puntos.** Arriba, barras de alto $(0{,}85)^{k-1}\cdot0{,}15$ para $k=1,\dots,20$, que bajan geométricamente sin llegar a cero; una flecha a la derecha dice «sigue para siempre». Abajo, la suma parcial $1-0{,}85^k$ como una escalera que sube hacia la recta punteada en $1$ sin tocarla: $0{,}15$; $0{,}2775$; $0{,}3859$; … ; $0{,}5563$ en $k=5$; $0{,}8031$ en $k=10$; $0{,}9612$ en $k=20$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-7))

> **Laboratorio interactivo: Esperar el primer éxito: mueve p y mira la masa repartida sobre infinitos puntos y la suma parcial acercarse a 1**
>
> Mueve $p$ y el número de puntos $k$ que se suman. La gráfica muestra las barras $(1-p)^{j-1}p$ y, encima, la suma parcial $1-(1-p)^k$ que se acerca a $1$. «Simular» repite la espera 10 000 veces con semilla y pone las frecuencias al lado de las barras. La lectura da la masa que falta, $(1-p)^k$, y cuántos puntos hacen falta para que quede menos de un $1\,\%$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-5

## Espacios no numerables: probabilidad geométrica y la aguja de Buffon

Elegir un punto al azar de $[0,1]$ no se puede describir con pesos. Si todos los puntos tuvieran el mismo peso positivo, cualquier conjunto infinito numerable de ellos ya tendría probabilidad infinita; así que cada punto tiene probabilidad $0$, y la suma de los pesos no reconstruye nada. La probabilidad ahora se reparte como se reparte la longitud: un intervalo de largo $\ell$ tiene probabilidad $\ell$, sin que ningún punto en particular pese algo.

**Definición 3.17** (probabilidad geométrica). Sea $\Omega\subseteq\mathbb R^d$ un boreliano con medida de Lebesgue $0<\lambda(\Omega)<\infty$ (longitud si $d=1$, área si $d=2$, volumen si $d=3$). La **probabilidad geométrica** (*geometric probability*) o uniforme en $\Omega$ es

$$
P(A)=\frac{\lambda(A)}{\lambda(\Omega)},\qquad A\in\mathcal B(\mathbb R^d),\ A\subseteq\Omega.\tag{3.7}
$$

Es una probabilidad porque $\lambda$ es una medida: no negativa, numerablemente aditiva, y se divide por $\lambda(\Omega)$ para que el total sea $1$. La construcción de $\lambda$ y la razón por la que la σ-álgebra son los borelianos y no todos los subconjuntos están en [Teoría de la medida, cap. 4](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html). En la práctica, las áreas se calculan con integrales dobles, como en [Cálculo en varias variables, cap. 7](https://aaramirez.github.io/mate-calculo-varias-variables/07-integrales-multiples.html).

**Observación 3.18** (probabilidad cero no es imposible). En la probabilidad geométrica, cada punto $\{x\}$ y cada conjunto numerable, como $\mathbb Q\cap[0,1]$, tienen probabilidad $0$, y sin embargo el punto elegido es alguno. Un suceso de probabilidad $0$ puede ocurrir; uno vacío, no. Lo mismo pasó con «el éxito no llega nunca» en el ejemplo de la espera.

**Ejemplo 3.19** (el encuentro). Dos personas quedan en verse entre las 12:00 y la 13:00. Cada una llega en un instante al azar, sin ponerse de acuerdo, y espera $15$ minutos a la otra antes de irse. Midiendo en horas, el par de llegadas $(x,y)$ es un punto uniforme del cuadrado $[0,1]^2$, y se encuentran si $|x-y|\le1/4$. El complemento son dos triángulos rectángulos de catetos $3/4$, de área total $2\cdot\frac12(3/4)^2=9/16$. Así,

$$
P(\text{se encuentran})=1-\frac9{16}=\frac7{16}=0{,}4375.
$$

Con una espera de $w$ horas, la misma cuenta da $1-(1-w)^2$.

*Diagrama: **El encuentro como un área.** El cuadrado unitario con la llegada de una persona en el eje horizontal y la de la otra en el vertical. La franja alrededor de la diagonal, $|x-y|\le1/4$, está sombreada: son los pares de llegadas en que se encuentran. Las dos esquinas sin sombra son triángulos de catetos $3/4$, de área $9/32$ cada uno. Al costado: área de la franja $=7/16=0{,}4375$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-8))

> **Laboratorio interactivo: El encuentro: dos personas llegan al azar en una hora y esperan un rato; mueve la espera y mira el área del cuadrado donde se encuentran**
>
> Mueve la espera $w$, de $0$ a $60$ minutos. La franja $|x-y|\le w$ se sombrea en el cuadrado, y su área exacta, $1-(1-w)^2$, aparece en la lectura. «Simular» lanza 2000 pares de llegadas con semilla: los puntos verdes son encuentros y los grises no. La lectura compara la proporción de encuentros con el área y da la espera que hace falta para que la probabilidad llegue a $1/2$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-6

La probabilidad geométrica más famosa es la de Buffon, que planteó el problema en 1733 y lo publicó en su *Essai d'arithmétique morale* de 1777.

**Teorema 3.20** (la aguja de Buffon). Un piso está hecho de tablas paralelas de ancho $d$. Se deja caer al azar una aguja de largo $\ell\le d$. La probabilidad de que la aguja cruce una de las rayas entre tablas es

$$
P(\text{cruza})=\frac{2\ell}{\pi d}.\tag{3.8}
$$

Con $\ell=d$, vale $2/\pi=0{,}6366$.

Hay que decir qué quiere decir «al azar». La posición de la aguja queda fija con dos números: la distancia $x$ de su centro a la raya más cercana, entre $0$ y $d/2$, y el ángulo agudo $\theta$ que forma con las rayas, entre $0$ y $\pi/2$. El modelo es que $(x,\theta)$ es uniforme en el rectángulo $[0,d/2]\times[0,\pi/2]$.

**Demostración · [Teorema 3.20](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-buffon).** La mitad de la aguja que apunta hacia la raya más cercana se aleja del centro una distancia vertical $\frac\ell2\operatorname{sen}\theta$. La aguja cruza esa raya si y solo si $x\le\frac\ell2\operatorname{sen}\theta$. No puede cruzar otra: la siguiente está a distancia $d-x\ge d/2\ge\ell/2$ del centro, y solo la toca, en un caso de probabilidad $0$, si $x=d/2$ y $\ell=d$. El suceso «cruza» es la región bajo la curva $x=\frac\ell2\operatorname{sen}\theta$ dentro del rectángulo, que la contiene entera porque $\frac\ell2\operatorname{sen}\theta\le\frac d2$. Su área es

$$
\int_0^{\pi/2}\frac\ell2\operatorname{sen}\theta\,d\theta=\frac\ell2\Bigl[-\cos\theta\Bigr]_0^{\pi/2}=\frac\ell2,
$$

y el área del rectángulo es $\frac d2\cdot\frac\pi2=\frac{\pi d}4$. Por [(3.7)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-geom), $P(\text{cruza})=\frac{\ell/2}{\pi d/4}=\frac{2\ell}{\pi d}$. $\blacksquare$

∎

*Diagrama: **La aguja de Buffon en dos dibujos.** A la izquierda, tres tablas de ancho $d$ y una aguja con su centro a distancia $x$ de la raya más cercana y ángulo $\theta$; la proyección vertical de media aguja, $\frac\ell2\operatorname{sen}\theta$, se compara con $x$. A la derecha, el rectángulo de los pares $(\theta,x)$, de $0$ a $\pi/2$ y de $0$ a $d/2$, con la región bajo la curva $x=\frac\ell2\operatorname{sen}\theta$ sombreada: es el suceso «cruza», de área $\ell/2$ sobre un total de $\pi d/4$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-9))

La fórmula se puede leer al revés: si se lanzan $n$ agujas y $H$ de ellas cruzan, la proporción $H/n$ se acerca a $2\ell/(\pi d)$, y despejando, $\hat\pi=\dfrac{2\ell n}{dH}$ estima $\pi$. Es uno de los primeros ejemplos de un **método de Monte Carlo** (*Monte Carlo method*), mucho antes de que tuviera nombre: calcular un número con un experimento aleatorio. Es lento: con miles de agujas se acierta en el segundo decimal, y el [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) explica por qué el error baja como $1/\sqrt n$.

> **Laboratorio interactivo: La aguja de Buffon: lanza agujas sobre las tablas del piso y mira la estimación de π acercarse**
>
> Elige el largo de la aguja como fracción del ancho de las tablas y lanza agujas de a 10, de a 100 o de a 1000, con semilla 2026 al empezar; «Otra semilla» la cambia. Las agujas que cruzan una raya se dibujan en color y las demás en gris. Abajo, la estimación $\hat\pi=2\ell n/(dH)$ contra el número de agujas, con la recta de $\pi$ como referencia. La lectura da $H$, $n$, la proporción frente a $2\ell/(\pi d)$ y el error de la estimación.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-1

## La paradoja de Bertrand: el modelo hay que elegirlo

En su *Calcul des probabilités* de 1889, Joseph Bertrand propuso un problema de apariencia inocente: en un círculo de radio $r$ se traza una **cuerda al azar**; ¿cuál es la probabilidad de que sea más larga que el lado del triángulo equilátero inscrito, que mide $r\sqrt3$? Tres maneras razonables de elegir la cuerda dan tres respuestas distintas.

**Proposición 3.21** (tres cuerdas al azar, tres respuestas). Una cuerda de un círculo de radio $r$ es más larga que $r\sqrt3$ si y solo si su punto medio está a distancia menor que $r/2$ del centro. Según el modelo:

(a) **extremos al azar**: se fija un extremo y el otro es uniforme en la circunferencia; la probabilidad es $1/3$;

(b) **radio al azar**: se elige un radio y un punto uniforme sobre él, y la cuerda es la perpendicular al radio por ese punto; la probabilidad es $1/2$;

(c) **punto medio al azar**: el punto medio es uniforme en el disco; la probabilidad es $1/4$.

**Demostración · [Proposición 3.21](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#prob03-bertrand).** Una cuerda cuyo punto medio está a distancia $\rho$ del centro mide $2\sqrt{r^2-\rho^2}$, por Pitágoras en el triángulo que forman el centro, el punto medio y un extremo. Es mayor que $r\sqrt3$ si y solo si $4(r^2-\rho^2)>3r^2$, es decir, $\rho<r/2$.

(a) Con un extremo fijo en $A$, la cuerda $AB$ subtiende un ángulo central $\alpha\in[0,2\pi)$, uniforme, y su punto medio está a distancia $\rho=r\cos(\alpha/2)$ en valor absoluto. La condición $|\cos(\alpha/2)|<1/2$ equivale a $\alpha\in(2\pi/3,\,4\pi/3)$: un arco de largo $2\pi/3$ entre $2\pi$, probabilidad $1/3$. Son los puntos $B$ del arco opuesto a $A$ entre los otros dos vértices del triángulo inscrito con vértice en $A$.

(b) La distancia $\rho$ es uniforme en $[0,r]$, y $\rho<r/2$ tiene probabilidad $1/2$.

(c) El punto medio cae en el disco de radio $r/2$, de área $\pi r^2/4$, con probabilidad $\frac{\pi r^2/4}{\pi r^2}=1/4$. $\blacksquare$

∎

*Diagrama: **Tres maneras de trazar una cuerda al azar.** Tres círculos iguales con el triángulo equilátero inscrito. En el primero, un extremo fijo y el arco de $120°$ donde debe caer el otro para que la cuerda sea larga: $1/3$. En el segundo, un radio con su mitad interior resaltada, donde debe caer el punto: $1/2$. En el tercero, el disco interior de radio $r/2$ sombreado, donde debe caer el punto medio: $1/4$. Debajo de cada uno, su modelo y su resultado.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-diagrama-10))

> **Laboratorio interactivo: La paradoja de Bertrand: elige uno de tres métodos para trazar una cuerda al azar y mira cómo cambia la probabilidad**
>
> Elige el método (extremos al azar, radio al azar o punto medio al azar) y lanza cuerdas de a 100 o de a 1000, con semilla. Las cuerdas largas se dibujan en color y las cortas en gris; los puntos medios aparecen en un segundo círculo, y se ve que cada método los reparte distinto. La lectura da la proporción de cuerdas largas, el valor exacto del método y la diferencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#03-lab-2

No hay contradicción: hay tres experimentos distintos, cada uno con su espacio de probabilidad. La palabra «al azar» no define una probabilidad cuando $\Omega$ es infinito: hace falta decir **qué** es uniforme. En un espacio finito, la simetría suele imponer la respuesta; en uno continuo, una misma figura admite varias parametrizaciones, y la uniforme en una no es la uniforme en otra. El físico Edwin Jaynes propuso en 1973 elegir el modelo que no cambia al mover, girar o agrandar el círculo, y ese criterio deja solo el del radio al azar, con $1/2$. Es una buena razón para preferir un modelo, pero sigue siendo una elección, que se contrasta, como pide el [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con la frecuencia de un experimento real.

> **En la práctica.** **Contar, simular y muestrear.** La hipergeométrica es la base del **muestreo de aceptación** (*acceptance sampling*) en control de calidad: un comprador revisa $n$ piezas de un lote de $N$ y lo acepta si encuentra a lo sumo $c$ defectuosas; las tablas de la norma ISO (Organización Internacional de Normalización, *International Organization for Standardization*) 2859-1 se calculan con ella o con sus aproximaciones binomial y de Poisson. En Python está en `scipy.stats.hypergeom` y `scipy.stats.multinomial`, con `pmf`, `cdf` y `rvs`; en R, en `dhyper` y `dmultinom`. Las simulaciones de este capítulo usan `numpy.random.default_rng(2026)`, un generador PCG64 (generador congruencial permutado, *permuted congruential generator*): con la misma semilla produce la misma sucesión de números, y por eso un resultado simulado se puede reproducir y revisar. Monte Carlo, que empezó con la aguja de Buffon, es hoy la herramienta con que se valúan opciones financieras exóticas, se calcula el transporte de neutrones en un reactor y se estiman integrales en muchas dimensiones; el curso de [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html) lo estudia a fondo. Para explorar sin programar, la calculadora de probabilidad de GeoGebra tiene la hipergeométrica y la binomial con sus gráficas.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Se lanzan dos dados. Calcula la probabilidad de que el máximo sea $4$, de que la suma sea a lo sumo $4$ y de que los dos dados muestren números distintos.

**Pista.** Cuenta puntos en la cuadrícula de $6\times6$. Para el máximo, $\{\max\le4\}$ menos $\{\max\le3\}$.

**Solución.** $P(\max=4)=(16-9)/36=7/36$. La suma es a lo sumo $4$ en $(1,1),(1,2),(2,1),(1,3),(2,2),(3,1)$: $6/36=1/6$. Los dos dados coinciden en $6$ pares, así que son distintos en $30$: $30/36=5/6$.

**Ejercicio 3.2** ★☆☆. En la cartera, el auditor saca diez pólizas. Calcula la probabilidad de que ninguna haya tenido siniestro, sin reemplazo y con reemplazo, y explica por qué la primera es menor.

**Pista.** Sin reemplazo, $\binom{170}{10}/\binom{200}{10}=\prod_{i=0}^{9}\frac{170-i}{200-i}$.

**Solución.** Sin reemplazo, $\prod_{i=0}^9\frac{170-i}{200-i}=0{,}1889$; con reemplazo, $0{,}85^{10}=0{,}1969$. Cada póliza sin siniestro que sale sin volver baja la proporción de las sin siniestro que quedan ($169/199<170/200$), así que cada factor del producto es menor que $0{,}85$, salvo el primero.

**Ejercicio 3.3** ★★☆. Demuestra que la hipergeométrica es simétrica en el tamaño de la muestra y el número de marcados: la probabilidad de $j$ marcados en $\text{Hiper}(N,K,n)$ es la misma que en $\text{Hiper}(N,n,K)$.

**Pista.** Escribe los combinatorios con factoriales y compara.

**Solución.** $\binom Kj\binom{N-K}{n-j}\big/\binom Nn=\dfrac{K!\,(N-K)!\,n!\,(N-n)!}{j!\,(K-j)!\,(n-j)!\,(N-K-n+j)!\,N!}$, una expresión que no cambia al intercambiar $K$ y $n$. Contado de otra manera: marcar $K$ objetos y extraer $n$, o extraer primero $n$ y después marcar $K$, da los mismos pares (muestra, marcados) con $j$ en común.

**Ejercicio 3.4** ★★☆. En la espera del primer éxito con probabilidad $p$, calcula la probabilidad de que el primer éxito llegue en un ensayo par. Evalúala con $p=0{,}15$.

**Pista.** Suma los pesos $p_2,p_4,p_6,\dots$: es una serie geométrica de razón $(1-p)^2$.

**Solución.** $\sum_{m\ge1}(1-p)^{2m-1}p=\dfrac{(1-p)p}{1-(1-p)^2}=\dfrac{1-p}{2-p}$. Con $p=0{,}15$, $0{,}85/1{,}85=0{,}4595$: menos de la mitad, porque el ensayo $1$, impar, es el más probable.

**Ejercicio 3.5** ★★☆. En el encuentro, ¿cuánto tiene que esperar cada persona para que la probabilidad de encontrarse sea $1/2$?

**Pista.** Resuelve $1-(1-w)^2=1/2$.

**Solución.** $(1-w)^2=1/2$ da $w=1-1/\sqrt2=0{,}2929$ horas, unos $17{,}6$ minutos. Pasar de $15$ a $17{,}6$ minutos sube la probabilidad de $0{,}4375$ a $0{,}5$.

**Ejercicio 3.6** ★★☆. En los tres modelos de Bertrand, calcula la probabilidad de que la cuerda sea más larga que el radio $r$.

**Pista.** La cuerda mide más que $r$ si y solo si $\rho<\frac{\sqrt3}2r$.

**Solución.** $2\sqrt{r^2-\rho^2}>r$ equivale a $\rho<\frac{\sqrt3}2r$. (a) El ángulo central debe estar en $(\pi/3,5\pi/3)$: probabilidad $2/3$. (b) $\sqrt3/2=0{,}8660$. (c) El área del disco de radio $\frac{\sqrt3}2r$ entre la total: $3/4$. Otra vez tres respuestas.

**Ejercicio 3.7** ★★★. Demuestra que en el modelo multinomial la probabilidad de que el resultado $1$ salga exactamente $n_1$ veces es $\binom n{n_1}p_1^{n_1}(1-p_1)^{n-n_1}$: agrupar resultados de una multinomial da otra.

**Pista.** Suma la [(3.5)](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html#eq:prob03-multinomial) sobre todos los $(n_2,\dots,n_r)$ con suma $n-n_1$ y usa el teorema multinomial en $(p_2+\dots+p_r)^{n-n_1}$.

**Solución.** $\sum\frac{n!}{n_1!\,n_2!\cdots n_r!}p_1^{n_1}\prod_{i\ge2}p_i^{n_i}=\frac{n!}{n_1!\,(n-n_1)!}p_1^{n_1}\sum\frac{(n-n_1)!}{n_2!\cdots n_r!}\prod_{i\ge2}p_i^{n_i}=\binom n{n_1}p_1^{n_1}(p_2+\dots+p_r)^{n-n_1}$, y $p_2+\dots+p_r=1-p_1$. Sin cuentas: llamar «fracaso» a todo lo que no es $1$ da el modelo con dos resultados.

**Ejercicio 3.8** ★★★. Se eligen tres puntos al azar, independientes y uniformes, sobre una circunferencia. Demuestra que la probabilidad de que el triángulo que forman contenga al centro es $1/4$.

**Pista.** Fija el primer punto. El triángulo contiene al centro si y solo si ninguno de los tres arcos entre puntos consecutivos mide más de media vuelta. Parametriza los otros dos puntos por sus ángulos $(u,v)\in[0,1]^2$, en vueltas.

**Solución.** El triángulo no contiene al centro si y solo si los tres puntos caen en una semicircunferencia. Con el primer punto en el ángulo $0$ y los otros en $u,v\in[0,1)$ (en vueltas), el par $(u,v)$ es uniforme en el cuadrado. Si $u<v$, los arcos miden $u$, $v-u$ y $1-v$, y todos son menores que $1/2$ cuando $v>1/2$, $u<1/2$ y $v-u<1/2$: un triángulo de área $1/8$ dentro del triángulo $u<v$. Por simetría, otro $1/8$ con $v<u$. Total, $1/4$.

**Ejercicio 3.9** ★★★. Demuestra que no existe ninguna probabilidad $P$ sobre $\mathcal P(\mathbb N)$ tal que $P(\{n,n+1,n+2,\dots\})=1$ para todo $n$.

**Pista.** Usa la continuidad de la probabilidad en la sucesión decreciente $A_n=\{n,n+1,\dots\}$.

**Solución.** Los $A_n$ decrecen y su intersección es vacía, porque cada natural $m$ queda fuera de $A_{m+1}$. Por la continuidad, $P(A_n)\to P(\varnothing)=0$, en contra de $P(A_n)=1$ para todo $n$. Es otra forma de ver que la probabilidad no puede «escaparse al infinito» en un espacio numerable: la masa de la espera, por ejemplo, se queda en los primeros puntos.

## Con la IA

### Prompt para la IA: ¿Con o sin orden?

```
Dame seis problemas de probabilidad con dados, cartas, urnas o comités, sin resolverlos. Para cada uno diré qué espacio equiprobable uso (listas con o sin reemplazo, subconjuntos o multiconjuntos), cuántos casos tiene y la probabilidad. Corrígeme si cuento en un espacio cuyos puntos no son equiprobables y muéstrame dónde se rompe la simetría.
```

### Prompt para la IA: Otra paradoja de Bertrand

```
Plantéame un problema de probabilidad geométrica en el que «al azar» admita al menos dos modelos razonables con respuestas distintas (en un segmento, un triángulo o una esfera). No me des las respuestas: yo propondré los modelos y las calcularé, y tú revisa si cada modelo está bien definido como probabilidad uniforme en algún espacio.
```

## La idea clave

En un espacio discreto, la probabilidad es una lista de pesos que suma uno; cuando los pesos son iguales, calcular es contar, y lo difícil es elegir un espacio cuyos puntos sean de verdad simétricos: listas en lugar de multiconjuntos, monedas distinguibles en lugar de número de caras. Así salen la hipergeométrica, la binomial y la multinomial. En un espacio numerable los pesos no pueden ser iguales, y la espera del primer éxito reparte su masa en infinitos puntos con suma uno. En un continuo los puntos no pesan nada y la probabilidad es una longitud o un área: la aguja de Buffon y el encuentro se resuelven midiendo, y la paradoja de Bertrand recuerda que antes de medir hay que decidir qué es uniforme. **En un espacio finito equiprobable, calcular una probabilidad es contar; en uno continuo, es medir.**

## Pruébate

### Pruébate

- **¿Qué hay que dar para definir una probabilidad en un espacio numerable?**
  Respuesta: Un peso no negativo para cada punto, con suma 1; la probabilidad de un suceso es la suma de los pesos de sus puntos.
- **¿Por qué la probabilidad de al menos una cara con dos monedas es 3/4 y no 2/3?**
  Respuesta: Porque el espacio simétrico tiene cuatro resultados equiprobables, $CC$, $CS$, $SC$ y $SS$; en el número de caras, el 1 pesa el doble.
- **¿Cuándo da lo mismo contar con orden o sin orden?**
  Respuesta: Sin reemplazo y para sucesos que solo dependen de qué objetos salieron: cada subconjunto corresponde a k! listas, arriba y abajo.
- **¿Por qué la hipergeométrica (200, 30, 10) y la binomial (10; 0,15) casi coinciden?**
  Respuesta: Porque diez pólizas son pocas frente a 200: cada extracción apenas cambia la proporción de las que quedan.
- **¿Por qué no se puede elegir un natural al azar con todos igual de probables?**
  Respuesta: Porque una serie de términos iguales vale 0 o diverge; nunca suma 1.
- **¿Qué tiene de raro un suceso de probabilidad cero en un espacio continuo?**
  Respuesta: Que puede ocurrir: cada punto de [0, 1] tiene probabilidad 0 y siempre sale alguno.
- **¿Qué enseña la paradoja de Bertrand?**
  Respuesta: Que «al azar» no define una probabilidad en un espacio infinito: hay que decir qué es uniforme, y cada elección es otro modelo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las estadísticas de Maxwell-Boltzmann, de Bose-Einstein y de Fermi-Dirac, y por qué los fotones se comportan como si los multiconjuntos fueran equiprobables?
   Pista: busca «Bose-Einstein statistics indistinguishable particles counting».
2. ¿Por qué no se le puede asignar longitud a todo subconjunto de $[0,1]$ de manera numerablemente aditiva e invariante por traslaciones?
   Pista: busca «conjunto de Vitali» o «Vitali set non-measurable».
3. ¿Qué es el principio de máxima entropía de Jaynes y cómo elige una distribución cuando solo se conocen algunos promedios?
   Pista: busca «principle of maximum entropy Jaynes».
4. ¿Cómo se diseña un plan de muestreo de aceptación con la curva característica de operación (*OC curve*)?
   Pista: busca «acceptance sampling operating characteristic curve hypergeometric».
5. ¿Qué pasa en la aguja de Buffon si la aguja es más larga que el ancho de las tablas?
   Pista: busca «Buffon's needle long needle case».

## Para saber más

### Para saber más

- [Buffon's needle problem](https://en.wikipedia.org/wiki/Buffon%27s_needle_problem) · el problema, sus variantes y la historia de las estimaciones de π, en inglés
- [Bertrand paradox](https://en.wikipedia.org/wiki/Bertrand_paradox_%28probability%29) · los tres métodos y la solución de Jaynes, en inglés
- [scipy.stats.hypergeom](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.hypergeom.html) · la hipergeométrica en SciPy, con la convención de sus parámetros, en inglés
- [Generadores aleatorios de NumPy](https://numpy.org/doc/stable/reference/random/generator.html) · default_rng, PCG64 y la semilla, en inglés
- [Introduction to Probability, de Grinstead y Snell](https://math.dartmouth.edu/~prob/prob/prob.pdf) · libro libre; los capítulos 2 y 3 tratan la probabilidad continua y el conteo, en inglés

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

---

# Valor esperado, momentos y funciones generatrices

*¿Cuánto paga en promedio la aseguradora por un reclamo? ¿Qué tan lejos de ese promedio puede caer un mes malo? La primera pregunta la responde el **valor esperado**, el centro de masa de la distribución; la segunda, la **varianza** y las desigualdades de Markov y de Chebyshev, que acotan las colas sin conocer la distribución. Este capítulo define la esperanza de una variable y de cualquier función de ella, demuestra sus propiedades y las dos desigualdades, mide la forma con la mediana, la asimetría y la curtosis, y reúne todos los momentos en tres funciones: la generatriz de probabilidades, la de momentos y la característica. Derivar en cero devuelve los momentos, y la función entera devuelve la distribución.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html), la función de distribución describía una variable aleatoria por completo, y en el [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) se aprendió a obtener la de una transformación $g(X)$. Pero casi nunca hace falta la distribución entera: alcanza con unos pocos números que digan dónde está el centro, cuánto se dispersa la variable y qué forma tiene. Este capítulo los define y demuestra cómo se calculan. El más importante, el valor esperado, se puede calcular para $g(X)$ sin conocer la distribución de $g(X)$.

## Valor esperado de una variable y de una función de una variable

> **Imagínalo así.** Pon sobre una regla sin peso unas fichas: en cada valor posible de la variable, una ficha que pesa lo que su probabilidad. El punto donde la regla se equilibra sobre un dedo es el valor esperado. Si alejas una ficha, aunque sea liviana, el punto de equilibrio se corre hacia ella.

**Definición 7.1** (valor esperado). Sea $X$ una variable aleatoria. Si $X$ es discreta con masa $p_X$, su **valor esperado** o **esperanza** (*expected value*, *expectation*) es

$$
E(X)=\sum_x x\,p_X(x),\tag{7.1}
$$

siempre que $\sum_x|x|\,p_X(x)<\infty$. Si $X$ es continua con densidad $f_X$, es $E(X)=\int_{-\infty}^{\infty}x\,f_X(x)\,dx$, siempre que $\int|x|\,f_X(x)\,dx<\infty$. Si la condición falla, se dice que $X$ **no tiene esperanza**. También se llama **media** (*mean*) y se escribe $\mu$ o $\mu_X$.

La condición de convergencia absoluta no es un tecnicismo: sin ella, el valor de la serie dependería del orden de los sumandos. En general, para cualquier variable, $E(X)=\int_\Omega X\,dP$ es la integral de Lebesgue de $X$ respecto de $P$ ([Teoría de la medida, cap. 6](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html)); las dos fórmulas de arriba son sus casos discreto y continuo, y una variable mixta suma la parte de los átomos y la integral de la parte continua.

*Diagrama: **La esperanza como centro de masa.** Arriba, masas $0{,}1$; $0{,}3$; $0{,}4$ y $0{,}2$ en los puntos 0, 1, 2 y 5: la regla se equilibra en $E(X)=0\cdot0{,}1+1\cdot0{,}3+2\cdot0{,}4+5\cdot0{,}2=2{,}1$. Abajo, la masa de $0{,}2$ se mueve de 5 a 8 y el equilibrio pasa a $2{,}7$: la esperanza es sensible a los valores lejanos.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-1))

**Ejemplo 7.2** (tres esperanzas). (a) Un dado equilibrado: $E(X)=\frac16(1+2+\dots+6)=3{,}5$, un valor que el dado nunca muestra.

(b) La indicadora de un suceso: $E(\mathbf 1_A)=1\cdot P(A)+0\cdot P(A^c)=P(A)$. Toda probabilidad es una esperanza.

(c) Una variable sin esperanza: la $\text{Cauchy}(0,1)$, con densidad $f(x)=\frac1{\pi(1+x^2)}$. Como $\int_0^M\frac{x}{\pi(1+x^2)}dx=\frac1{2\pi}\log(1+M^2)\to\infty$, la integral de $|x|f(x)$ diverge. La densidad es simétrica alrededor de 0, pero 0 no es su media: no tiene ninguna.

**Observación 7.3** (La cartera). El monto $X$ de un reclamo de la cartera de 200 pólizas sigue el modelo gamma del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html), $f_X(x)=\lambda^2xe^{-\lambda x}$ para $x>0$, con $\lambda=1/750$ (el [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) lo justifica). Integrando por partes dos veces, $\int_0^\infty x^2e^{-\lambda x}dx=2/\lambda^3$, así que

$$
E(X)=\lambda^2\cdot\frac{2}{\lambda^3}=\frac2\lambda=1500\ \text{dólares}.
$$

El siniestro de una póliza en un mes, la indicadora del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), tiene esperanza $0{,}02$.

> **Laboratorio interactivo: La esperanza como centro de masa: mueve las masas de una variable discreta y mira el punto de equilibrio**
>
> Seis fichas sobre la regla: cinco en los valores 0 a 4 y una sexta que puedes llevar hasta 20. Con los deslizadores cambias el peso de cada ficha (la página las normaliza para que sumen 1) y la posición de la sexta. Mueve también el punto de apoyo: si no está en $E(X)$, la regla se inclina hacia el lado que pesa más. «Equilibrar» lleva el apoyo a $E(X)$. La lectura da $E(X)$, la varianza y el momento $\sum(x-c)p(x)$ respecto del apoyo. Lleva una masa chica muy lejos y mira cuánto se corre el equilibrio.
>
> El momento respecto del apoyo es Σ(x − c)·p(x): positivo si la derecha pesa más. Vale cero exactamente cuando c = E(X).
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-1

Muchas veces interesa la esperanza de una función de $X$: el pago con deducible, el cuadrado de un error, $e^{tX}$. El camino largo es hallar la distribución de $Y=g(X)$ con el [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) y aplicar la definición. El teorema siguiente da un atajo: basta la distribución de $X$.

**Teorema 7.4** (esperanza de una función de X). Sea $g:\mathbb R\to\mathbb R$ medible. Si $X$ es discreta, $E(g(X))=\sum_x g(x)\,p_X(x)$, y si es continua, $E(g(X))=\int g(x)\,f_X(x)\,dx$, siempre que la serie o la integral converja absolutamente.

Se le dice, en broma, la **ley del estadístico inconsciente** (*law of the unconscious statistician*), porque se usa sin pensar que hay algo que demostrar.

**Demostración · [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus).** **Caso discreto.** $Y=g(X)$ es discreta, con $p_Y(y)=\sum_{x:\,g(x)=y}p_X(x)$. Como $\sum_x|g(x)|p_X(x)<\infty$, la serie doble se puede reordenar y agrupar por los valores de $g$:

$$
\sum_x g(x)\,p_X(x)=\sum_y\ \sum_{x:\,g(x)=y}y\,p_X(x)=\sum_y y\,p_Y(y)=E(Y),
$$

y la misma cuenta con $|g|$ da la convergencia absoluta que pide la definición para $Y$.

**Caso continuo con $g$ monótona y derivable, con $g'\ne0$.** Por el [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html), $f_Y(y)=f_X(g^{-1}(y))\,|(g^{-1})'(y)|$ en la imagen de $g$. El cambio de variable $y=g(x)$ en la integral da $\int y\,f_Y(y)\,dy=\int g(x)\,f_X(x)\,dx$.

**Caso general.** $P_X$ es la medida imagen de $P$ por $X$, y el teorema de cambio de variable para medidas imagen dice que $\int_\Omega g(X)\,dP=\int_{\mathbb R}g\,dP_X$; la demostración, que aproxima $g$ por funciones simples, está en [Teoría de la medida, cap. 6](https://aaramirez.github.io/medida/06-integral-de-lebesgue.html). $\blacksquare$

∎

*Diagrama: **Dos caminos hacia $E(g(X))$.** Arriba, el largo: hallar la distribución de $Y=g(X)$, sumando las masas de los $x$ con el mismo valor $g(x)$, y luego promediar $y$. Abajo, el atajo del [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus): promediar $g(x)$ con la distribución de $X$. Ejemplo: el pago con deducible, cuya ley es mixta, tiene esperanza $1026{,}83$ sin que haga falta escribirla.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-2))

**Proposición 7.5** (linealidad y monotonía). Si $X$ e $Y$ tienen esperanza y $a,b\in\mathbb R$: (a) $E(aX+b)=aE(X)+b$; (b) $E(X+Y)=E(X)+E(Y)$; (c) si $X\le Y$, entonces $E(X)\le E(Y)$; (d) $|E(X)|\le E|X|$.

**Demostración · [Proposición 7.5](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lineal).** (a) Por el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus) con $g(x)=ax+b$: $\sum(ax+b)p_X(x)=a\sum x\,p_X(x)+b\sum p_X(x)=aE(X)+b$, y lo mismo con integrales. (b) En el caso discreto, con la masa conjunta $p(x,y)$ del [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html), $\sum_{x,y}(x+y)p(x,y)=\sum_x x\sum_yp(x,y)+\sum_y y\sum_xp(x,y)$, y las sumas interiores son las masas de $X$ y de $Y$; la reordenación vale por la convergencia absoluta. En general, (b), (c) y (d) son la linealidad y la monotonía de la integral de Lebesgue. $\blacksquare$

∎

La linealidad no pide independencia. Por eso el número esperado de siniestros entre 200 pólizas es $200\cdot0{,}02=4$, aunque las pólizas estuvieran correlacionadas.

Para variables no negativas hay una fórmula que usa solo la cola de la distribución.

**Proposición 7.6** (la esperanza como área de la cola). Si $X\ge0$, entonces $E(X)=\int_0^\infty P(X>x)\,dx$ (los dos lados pueden valer $\infty$). Si $X$ toma valores en $\{0,1,2,\dots\}$, $E(X)=\sum_{k\ge1}P(X\ge k)$.

**Demostración · [Proposición 7.6](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-colas).** Para cada $\omega$, $X(\omega)=\int_0^\infty\mathbf 1\{x<X(\omega)\}\,dx$. La función $(x,\omega)\mapsto\mathbf 1\{x<X(\omega)\}$ es no negativa y medible en el producto, así que el teorema de Tonelli ([Teoría de la medida, cap. 10](https://aaramirez.github.io/medida/10-medida-producto.html)) permite intercambiar la esperanza con la integral en $x$:

$$
E(X)=E\int_0^\infty\mathbf 1\{x<X\}\,dx=\int_0^\infty E(\mathbf 1\{X>x\})\,dx=\int_0^\infty P(X>x)\,dx.
$$

Si $X$ es entera, $P(X>x)=P(X\ge k)$ para $x\in[k-1,k)$, y la integral es la suma. $\blacksquare$

∎

**Ejemplo 7.7** (el pago con deducible). El pago $Y=\max(X-500,0)$ del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) cumple $Y>y$ si y solo si $X>500+y$, para $y\ge0$. La cola de la gamma es $P(X>x)=e^{-\lambda x}(1+\lambda x)$, y con la [Proposición 7.6](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-colas)

$$
E(Y)=\int_{500}^\infty e^{-\lambda x}(1+\lambda x)\,dx=\frac{e^{-500\lambda}}{\lambda}\,(2+500\lambda)=750\,e^{-2/3}\cdot\tfrac83=1026{,}83\ \text{dólares}.\tag{7.2}
$$

Con el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus), $\int_{500}^\infty(x-500)f_X(x)\,dx$, sale el mismo número. El deducible le ahorra a la aseguradora $1500-1026{,}83=473{,}17$ dólares por reclamo, el $31{,}5$ %.

*Diagrama: **La esperanza es el área sobre la función de distribución.** La función de distribución $F$ del monto, de 0 a 6000 dólares, y la recta de altura 1. El área entre las dos, $\int_0^\infty(1-F(x))\,dx$, vale $1500$. La parte a la derecha de 500, en naranja, vale $1026{,}83$, la esperanza del pago con deducible; la franja azul de 0 a 500 vale $473{,}17$, lo que ahorra el deducible.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-3))

## Momentos, media y varianza, con sus propiedades

**Definición 7.8** (momentos y varianza). Sea $r>0$. El **momento de orden $r$** (*$r$-th moment*) de $X$ es $E(X^r)$, el **momento absoluto** es $E|X|^r$ y, si $X$ tiene media $\mu$, el **momento centrado** (*central moment*) es $E(X-\mu)^r$. La **varianza** (*variance*) es el momento centrado de orden 2, $\operatorname{Var}(X)=E(X-\mu)^2$, y la **desviación típica** (*standard deviation*) es $\sigma_X=\sqrt{\operatorname{Var}(X)}$, que tiene las unidades de $X$.

**Proposición 7.9** (los momentos menores existen). Si $E|X|^r<\infty$ y $0<s<r$, entonces $E|X|^s<\infty$.

**Demostración · [Proposición 7.9](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-menores).** Si $|x|\le1$, $|x|^s\le1$; si $|x|>1$, $|x|^s\le|x|^r$. Así $|X|^s\le1+|X|^r$, y por la monotonía $E|X|^s\le1+E|X|^r<\infty$. $\blacksquare$

∎

En particular, si $X$ tiene varianza finita, tiene media. El recíproco es falso: la densidad $f(x)=2/x^3$ en $[1,\infty)$ tiene media 2 y $E(X^2)=\int_1^\infty 2/x\,dx=\infty$.

**Proposición 7.10** (propiedades de la varianza). Si $E(X^2)<\infty$ y $\mu=E(X)$: (a) $\operatorname{Var}(X)=E(X^2)-\mu^2$; (b) $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$; (c) $\operatorname{Var}(X)=0$ si y solo si $P(X=\mu)=1$; (d) para todo $c\in\mathbb R$, $E(X-c)^2=\operatorname{Var}(X)+(\mu-c)^2$, que es mínimo en $c=\mu$.

**Demostración · [Proposición 7.10](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-var).** (d) Desarrolla $(X-c)^2=(X-\mu)^2+2(X-\mu)(\mu-c)+(\mu-c)^2$ y toma esperanzas: el término del medio vale $2(\mu-c)E(X-\mu)=0$. (a) es (d) con $c=0$. (b) $aX+b$ tiene media $a\mu+b$, así que $\operatorname{Var}(aX+b)=E(aX-a\mu)^2=a^2\operatorname{Var}(X)$. (c) Si $P(X=\mu)=1$, $(X-\mu)^2=0$ casi seguro y su esperanza es 0. El recíproco sale de la desigualdad de Chebyshev de la sección siguiente: $P(|X-\mu|\ge1/n)\le n^2\operatorname{Var}(X)=0$ para cada $n$, y por la continuidad de la probabilidad del [cap. 2](https://aaramirez.github.io/mate-probabilidad/02-axiomas-y-sigma-algebras.html), $P(X\ne\mu)=\lim_nP(|X-\mu|\ge1/n)=0$. $\blacksquare$

∎

*Diagrama: **La media minimiza el error cuadrático.** La parábola $c\mapsto E(N-c)^2$ para el número de siniestros del mes, con media 4 y varianza $3{,}92$. Es la varianza más el cuadrado de la distancia de $c$ a la media: su mínimo está en $c=4$ y vale $3{,}92$. En $c=6{,}5$, la flecha verde mide el exceso, $(4-6{,}5)^2=6{,}25$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-4))

La parte (d) dice que la media es el número que mejor predice a $X$ en error cuadrático medio, y que la varianza es ese error mínimo. El [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html) generaliza la idea: la esperanza condicional es la mejor predicción de $Y$ con la información de $X$.

**Ejemplo 7.11** (varianzas de la cartera). (a) El siniestro de una póliza, indicadora con $p=0{,}02$: $E(\mathbf 1_A^2)=E(\mathbf 1_A)=p$, así que $\operatorname{Var}=p-p^2=p(1-p)=0{,}0196$.

(b) El monto: $E(X^2)=\lambda^2\int_0^\infty x^3e^{-\lambda x}dx=\lambda^2\cdot6/\lambda^4=6\cdot750^2=3\,375\,000$, y $\operatorname{Var}(X)=3\,375\,000-1500^2=1\,125\,000$, con desviación típica $\sigma_X=1060{,}66$ dólares.

(c) El pago con deducible: con el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus), $E(Y^2)=\int_{500}^\infty(x-500)^2f_X(x)\,dx=2\,117\,846$, así que $\operatorname{Var}(Y)=2\,117\,846-1026{,}83^2=1\,063\,457$ y $\sigma_Y=1031{,}24$. El deducible baja la media un 31,5 %, pero la desviación típica solo un 2,8 %: quita los reclamos chicos, no la incertidumbre de los grandes.

Una desigualdad más compara una función convexa de la media con la media de la función. La usa el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html).

**Proposición 7.12** (desigualdad de Jensen). Si $\phi:\mathbb R\to\mathbb R$ es convexa y $X$ y $\phi(X)$ tienen esperanza, entonces $\phi(E(X))\le E(\phi(X))$.

**Demostración · [Proposición 7.12](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-jensen).** Sea $\mu=E(X)$. Una función convexa tiene en cada punto una recta de apoyo: existe $m$ con $\phi(x)\ge\phi(\mu)+m(x-\mu)$ para todo $x$ (sirve cualquier $m$ entre las derivadas laterales en $\mu$). Con $x=X$ y tomando esperanzas, $E(\phi(X))\ge\phi(\mu)+m\,E(X-\mu)=\phi(\mu)$. $\blacksquare$

∎

Con $\phi(x)=x^2$ sale de nuevo $E(X^2)\ge(E X)^2$, que es $\operatorname{Var}(X)\ge0$.

## Las desigualdades de Markov y de Chebyshev, demostradas

Conocer la media y la varianza ya dice algo sobre las colas, sin saber nada más de la distribución.

**Teorema 7.13** (desigualdad de Markov). Si $X\ge0$ y $a>0$, entonces $P(X\ge a)\le\dfrac{E(X)}{a}$.

La idea: la variable $a\,\mathbf 1\{X\ge a\}$ vale $a$ donde $X\ge a$ y 0 en el resto, así que nunca supera a $X$.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-markov).** Como $X\ge0$, en todo $\omega$ se cumple $a\,\mathbf 1\{X\ge a\}\le X$: si $X\ge a$, el lado izquierdo es $a\le X$, y si no, es $0\le X$. Por la monotonía y por el [Ejemplo 7.2](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-ej-primeros) (b), $a\,P(X\ge a)=E(a\,\mathbf 1\{X\ge a\})\le E(X)$. $\blacksquare$

∎

La cota se alcanza: si $X$ vale $a$ con probabilidad $q$ y 0 con probabilidad $1-q$, entonces $E(X)/a=q=P(X\ge a)$. Es la única manera, porque la igualdad pide $a\,\mathbf 1\{X\ge a\}=X$ casi seguro.

**Corolario 7.14** (desigualdad de Chebyshev). Si $X$ tiene media $\mu$ y varianza $\sigma^2$ finitas, para todo $\varepsilon>0$

$$
P(|X-\mu|\ge\varepsilon)\le\frac{\sigma^2}{\varepsilon^2},\qquad\text{y con }\varepsilon=k\sigma:\quad P(|X-\mu|\ge k\sigma)\le\frac1{k^2}.\tag{7.3}
$$

**Demostración · [Corolario 7.14](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-chebyshev).** $|X-\mu|\ge\varepsilon$ equivale a $(X-\mu)^2\ge\varepsilon^2$. Aplica el [Teorema 7.13](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-markov) a la variable no negativa $(X-\mu)^2$ con $a=\varepsilon^2$: $P\bigl((X-\mu)^2\ge\varepsilon^2\bigr)\le E(X-\mu)^2/\varepsilon^2=\sigma^2/\varepsilon^2$. $\blacksquare$

∎

El mismo argumento con $|X|^r$ da $P(|X|\ge a)\le E|X|^r/a^r$, y con $e^{tX}$, la cota de Chernoff de la sección de la generatriz de momentos.

*Diagrama: **Las dos desigualdades puntuales de las demostraciones.** A la izquierda, la recta $y=x$ y el escalón $a\,\mathbf 1\{x\ge a\}$ con $a=3$: el escalón queda siempre debajo, y al tomar esperanzas sale Markov. A la derecha, la parábola $(x-\mu)^2$ y el escalón $\varepsilon^2\,\mathbf 1\{|x-\mu|\ge\varepsilon\}$: sale Chebyshev.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-5))

**Ejemplo 7.15** (las cotas frente a la cartera). (a) Markov para el monto: $P(X\ge3000)\le1500/3000=0{,}5$, cuando la probabilidad exacta es $0{,}0916$. La cota no sabe que la gamma tiene cola exponencial.

(b) Chebyshev para el número de siniestros $N$, con media 4 y varianza $3{,}92$ ([cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html)): con $k=2$, $2\sigma=3{,}96$, y $|N-4|\ge3{,}96$ quiere decir $N=0$ o $N\ge8$. La cota da $0{,}25$; la binomial, $0{,}0176+0{,}0493=0{,}0669$.

(c) Para el monto con $k=2$, $P(|X-1500|\ge2121{,}32)=P(X\ge3621{,}32)=0{,}0466$, contra la cota $0{,}25$.

Chebyshev también se alcanza: si $X$ vale $\mu\pm k\sigma$ con probabilidad $\frac1{2k^2}$ cada uno y $\mu$ con probabilidad $1-\frac1{k^2}$, su varianza es $\sigma^2$ y $P(|X-\mu|\ge k\sigma)=1/k^2$. Por eso la cota no se puede mejorar sin saber más de la distribución. Su valor está en que vale siempre: el [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) la usa para demostrar la ley débil de los grandes números, y con ella una moneda necesita $n=2000$ lanzamientos para que la frecuencia esté a menos de $0{,}05$ de $1/2$ con probabilidad $0{,}95$.

*Diagrama: **La cota de Chebyshev frente a la realidad, con $k=2$.** Barras de $P(|X-\mu|\ge2\sigma)$: la cota $0{,}25$, la variable de tres puntos que la alcanza, el número de siniestros ($0{,}0669$), la exponencial ($0{,}0498$), el monto gamma ($0{,}0466$), la normal ($0{,}0455$) y la uniforme ($0$, porque nunca se aleja $2\sigma=1{,}15$ veces su semiancho).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-6))

> **Laboratorio interactivo: Chebyshev: elige una distribución y k, y compara la cota con la probabilidad real de alejarse k desviaciones**
>
> Elige el modelo (normal, uniforme, exponencial, el monto gamma de la cartera, el número de siniestros o la variable de tres puntos) y mueve $k$. Arriba, la densidad o la masa con las colas $|x-\mu|\ge k\sigma$ sombreadas y el histograma de 20 000 simulaciones con semilla 2026; abajo, la curva de la cota $1/k^2$ y la de la probabilidad exacta en función de $k$. La lectura compara la cota, el valor exacto y la frecuencia simulada. «Otra semilla» repite la simulación.
>
> Las colas sombreadas son los x con |x − μ| ≥ kσ. La cota de Chebyshev, 1/k², vale para todas las distribuciones con varianza finita.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-2

> **Laboratorio interactivo: Markov frente a la realidad: elige una variable no negativa y a, compara la cota E(X)/a con P(X ≥ a) y busca la variable que hace exacta la cota**
>
> Elige la variable (exponencial, el monto gamma, uniforme en $[0,2\mu]$, Poisson o la de dos puntos $\{0,a_0\}$) y mueve $a$. La gráfica muestra la cola $P(X\ge a)$ y la hipérbola $E(X)/a$, que siempre queda encima. La lectura da el cociente entre la cota y el valor real. Con la variable de dos puntos, lleva $a$ hasta $a_0$: la cota se vuelve igualdad.
>
> La desigualdad de Markov dice que la curva verde nunca supera a la naranja. Solo una variable que toma los valores 0 y a la toca en a.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-3

## Otras características: mediana, moda, cuantiles, asimetría y curtosis

La media no es la única manera de decir dónde está el centro, ni la varianza la única de medir la forma.

**Definición 7.16** (mediana, moda, asimetría y curtosis). Una **mediana** (*median*) de $X$ es un $m$ con $P(X\le m)\ge\frac12$ y $P(X\ge m)\ge\frac12$; el cuantil $F^{-1}(1/2)$ del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) es una. Una **moda** (*mode*) es un punto donde la masa o la densidad alcanza su máximo. Si $E|X|^3<\infty$, el **coeficiente de asimetría** (*skewness*) es $\gamma_1=E(X-\mu)^3/\sigma^3$, y si $E(X^4)<\infty$, la **curtosis** (*kurtosis*) es $\beta_2=E(X-\mu)^4/\sigma^4$; el **exceso de curtosis** es $\beta_2-3$.

Los dos coeficientes no tienen unidades y no cambian si $X$ se reemplaza por $aX+b$ con $a>0$. Una distribución simétrica alrededor de $\mu$ tiene $\gamma_1=0$; una con cola larga a la derecha, $\gamma_1>0$. La normal tiene curtosis 3, y por eso se mide el exceso respecto de ella: una curtosis grande indica colas pesadas y valores extremos más frecuentes. Así como la media minimiza $E(X-c)^2$, la mediana minimiza $E|X-c|$ (lo demuestra el [Ejercicio 7.7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-ejr-mediana)), y por eso la mediana resiste mejor a los valores extremos.

**Ejemplo 7.17** (la forma de la cartera). (a) El monto gamma tiene la moda donde la densidad $\lambda^2xe^{-\lambda x}$ es máxima: su derivada se anula en $x=1/\lambda=750$. La mediana, que resuelve $F(m)=1/2$ numéricamente, es $1258{,}8$, y la media, $1500$. El orden moda < mediana < media es el típico de una cola a la derecha, aunque no es un teorema. Con los momentos de la práctica de este capítulo, $\gamma_1=\sqrt2=1{,}414$ y $\beta_2=6$. Los cuantiles del 95 % y el 99 % son $3557{,}9$ y $4978{,}8$ dólares.

(b) El número de siniestros $N$ tiene media 4, mediana 4 ($P(N\le3)=0{,}4315$ y $P(N\le4)=0{,}6288$) y moda 4 (las masas en 3 y en 4 son $0{,}1963$ y $0{,}1973$). Es casi simétrico: $\gamma_1=0{,}485$ y exceso de curtosis $0{,}225$. Su cuantil del 95 % es 7.

*Diagrama: **Centro y cola del monto de un reclamo.** La densidad gamma de 0 a 6000 dólares con tres marcas: la moda en 750, la mediana en $1258{,}8$ y la media en $1500$. La cola por encima del cuantil del 95 %, $3557{,}9$, está sombreada y tiene área $0{,}05$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-7))

*Diagrama: **Asimetría y curtosis.** Tres paneles. Simétrica: la normal, con asimetría 0 y curtosis 3. Sesgo a la derecha: una gamma de forma 2, con asimetría $1{,}41$. Colas pesadas: la Laplace frente a la normal con la misma varianza; la Laplace es más alta en el centro y más gruesa en las colas, con curtosis 6.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-8))

> **Laboratorio interactivo: Arrastra la cola: deforma una distribución y mira moverse la media, la mediana y la moda junto con la asimetría y la curtosis**
>
> Una distribución discreta en $0,1,\dots,40$: una gamma discretizada con la forma que elijas, más una pequeña masa de contaminación que puedes alejar y engordar. Mueve la forma, el peso y la posición de la contaminación. Las tres marcas, media, mediana y moda, se mueven a ritmos muy distintos, y la lectura da $\gamma_1$ y el exceso de curtosis. Una masa de 2 % lejos mueve la media varias unidades y casi no mueve la mediana.
>
> La base es una gamma de forma α y escala 1,5 discretizada en 0, 1, …, 40. La contaminación pone una masa extra en un solo punto lejano, como un reclamo extraordinario.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-4

## La función generatriz de probabilidades para variables con valores enteros

Para una variable que cuenta, como el número de siniestros, hay una manera de guardar toda la masa en una sola función.

**Definición 7.18** (función generatriz de probabilidades). Si $X$ toma valores en $\{0,1,2,\dots\}$ con masas $p_k=P(X=k)$, su **función generatriz de probabilidades** (*probability generating function*) es

$$
G_X(s)=E(s^X)=\sum_{k=0}^\infty p_k\,s^k,\qquad |s|\le1.\tag{7.4}
$$

Es la función generadora de la sucesión $(p_k)$ que se estudia como serie formal en [Matemáticas discretas, cap. 5](https://aaramirez.github.io/matematicas-discretas/05-funciones-generadoras.html); aquí, además, converge.

**Proposición 7.19** (propiedades de la generatriz de probabilidades). (a) La serie converge absolutamente para $|s|\le1$, $G_X(1)=1$ y $G_X(0)=p_0$.

(b) $p_k=G_X^{(k)}(0)/k!$: la generatriz determina la distribución.

(c) $E(X)=G_X'(1^-)=\lim_{s\uparrow1}G_X'(s)$, y en general $E[X(X-1)\cdots(X-k+1)]=G_X^{(k)}(1^-)$, finitos o no. Si $E(X^2)<\infty$, $\operatorname{Var}(X)=G_X''(1)+G_X'(1)-G_X'(1)^2$.

(d) Si $X$ e $Y$ son independientes, $G_{X+Y}=G_X\,G_Y$.

**Demostración · [Proposición 7.19](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-prop-fgp).** (a) $\sum|p_ks^k|\le\sum p_k=1$. (b) Una serie de potencias con radio de convergencia al menos 1 se deriva término a término en $|s|<1$ ([Sucesiones y series, cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html)), y su coeficiente $k$ es la derivada $k$-ésima en 0 dividida por $k!$. (c) Para $0\le s<1$, $G_X'(s)=\sum_kk\,p_ks^{k-1}$. Los términos son no negativos y crecen con $s$, así que por el teorema de convergencia monótona aplicado a la serie la suma tiende, cuando $s\uparrow1$, a $\sum_kk\,p_k=E(X)$. Con la derivada $k$-ésima, los coeficientes son $j(j-1)\cdots(j-k+1)p_j$. Para la varianza, $E(X^2)=E[X(X-1)]+E(X)=G''(1)+G'(1)$. (d) Con independencia, $P(X+Y=n)=\sum_{k=0}^nP(X=k)P(Y=n-k)$, que es el coeficiente de $s^n$ en el producto de Cauchy de las dos series, absolutamente convergentes. $\blacksquare$

∎

**Ejemplo 7.20** (la generatriz del número de siniestros). Cada póliza aporta una indicadora con $G(s)=0{,}98+0{,}02s$. Con pólizas independientes, por (d), el número de siniestros tiene $G_N(s)=(0{,}98+0{,}02s)^{200}$. Entonces $G_N(0)=0{,}98^{200}=0{,}0176$ es la probabilidad de un mes sin siniestros, $G_N'(1)=200\cdot0{,}02=4$ y $G_N''(1)=200\cdot199\cdot0{,}02^2=15{,}92$, así que $\operatorname{Var}(N)=15{,}92+4-16=3{,}92$. El [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) reconoce aquí la binomial y calcula la generatriz de cada modelo.

*Diagrama: **La generatriz del número de siniestros.** La curva $G_N(s)=(0{,}98+0{,}02s)^{200}$ en $[0,1]$: arranca en $G_N(0)=0{,}0176$, la probabilidad de cero siniestros, y llega a $G_N(1)=1$. La recta tangente en $s=1$ tiene pendiente $G_N'(1)=4$, la media. La curvatura en 1 guarda el segundo momento factorial.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-9))

> **Laboratorio interactivo: La generatriz de probabilidades: escribe G(s) y mira sus coeficientes convertirse en las barras de la masa y su derivada en s = 1 dar la media**
>
> Elige una generatriz de la lista (Bernoulli, el número de siniestros, la Poisson, la geométrica) o escribe los coeficientes de un polinomio separados por espacios, como `0.1 0.2 0.3 0.4`, que la página normaliza. A la izquierda, la curva $G(s)$ con su tangente en el punto $s$; a la derecha, las barras $p_k=G^{(k)}(0)/k!$, que la página extrae de $G$ evaluándola en la circunferencia $|s|=1$, sin mirar la masa del modelo. Mueve el punto $s$ hasta 1: la pendiente de la tangente se vuelve la media, y la lectura da también la varianza con el momento factorial.
>
> La página extrae cada p_k = G⁽ᵏ⁾(0)/k! evaluando G en 128 puntos de la circunferencia |s| = 1 (la fórmula integral de Cauchy, discretizada): no usa la masa del modelo.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-5

## La función generatriz de momentos: propiedades y unicidad

Para variables que no son enteras se reemplaza $s$ por $e^t$.

**Definición 7.21** (función generatriz de momentos). La **función generatriz de momentos** (*moment generating function*) de $X$ es $M_X(t)=E(e^{tX})$, para los $t$ en que la esperanza es finita. Siempre $M_X(0)=1$. Se dice que **$X$ tiene generatriz de momentos** si $M_X$ es finita en un intervalo $(-h,h)$ con $h>0$.

**Teorema 7.22** (la generatriz de momentos da todos los momentos). Si $M_X$ es finita en $(-h,h)$, entonces $X$ tiene momentos de todos los órdenes y, para $|t|<h$,

$$
M_X(t)=\sum_{k=0}^\infty\frac{E(X^k)}{k!}\,t^k,\qquad\text{así que}\qquad M_X^{(k)}(0)=E(X^k).\tag{7.5}
$$

La idea: $e^{tX}=\sum(tX)^k/k!$, y la hipótesis permite intercambiar la esperanza con la suma.

**Demostración · [Teorema 7.22](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-fgm-momentos).** Sea $|t|<h$. Como $e^{|tx|}\le e^{tx}+e^{-tx}$, se tiene $E(e^{|t||X|})\le M_X(t)+M_X(-t)<\infty$. Para cada $k$, $\frac{|t|^k|x|^k}{k!}\le e^{|t||x|}$, así que $E|X|^k\le k!\,|t|^{-k}E(e^{|t||X|})<\infty$ si $t\ne0$: todos los momentos son finitos. Las sumas parciales de $\sum_k(tX)^k/k!$ convergen a $e^{tX}$ y están acotadas en valor absoluto por $e^{|t||X|}$, que es integrable. Por el teorema de convergencia dominada ([Teoría de la medida, cap. 7](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html)), $M_X(t)=E\sum_k\frac{(tX)^k}{k!}=\sum_k\frac{t^kE(X^k)}{k!}$. Una serie de potencias que converge en $(-h,h)$ tiene como coeficiente $k$ a su derivada $k$-ésima en 0 dividida por $k!$, de donde $M_X^{(k)}(0)=E(X^k)$. $\blacksquare$

∎

**Proposición 7.23** (cambio de escala y sumas). (a) $M_{aX+b}(t)=e^{bt}M_X(at)$. (b) Si $X$ e $Y$ son independientes, $M_{X+Y}(t)=M_X(t)\,M_Y(t)$ donde las dos son finitas.

(a) es $E(e^{t(aX+b)})=e^{bt}E(e^{(at)X})$. (b) pide que $e^{tX}$ y $e^{tY}$ sean independientes y que la esperanza de un producto de independientes sea el producto de esperanzas, lo que demuestra el [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html); el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) lo usa para reconocer sumas.

Lo que hace útil a la generatriz es que no solo da los momentos: determina la distribución.

**Teorema 7.24** (unicidad de la generatriz de momentos). Si $M_X(t)=M_Y(t)$ para todo $t$ en un intervalo $(-h,h)$ con $h>0$, entonces $X$ e $Y$ tienen la misma distribución: $F_X=F_Y$.

La demostración no se hace aquí. La idea es que $M_X$, finita en $(-h,h)$, se extiende a una función analítica en la franja $|\operatorname{Re}z|<h$ del plano complejo, y que su valor en el eje imaginario es la función característica de la sección siguiente; dos funciones analíticas que coinciden en un intervalo coinciden en toda la franja, y la **fórmula de inversión** recupera $F$ a partir de la característica. Las dos piezas están en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html).

**Ejemplo 7.25** (la generatriz del monto). Para la gamma de forma $\alpha$ y tasa $\lambda$, si $t<\lambda$,

$$
M_X(t)=\int_0^\infty e^{tx}\frac{\lambda^\alpha x^{\alpha-1}e^{-\lambda x}}{\Gamma(\alpha)}dx=\frac{\lambda^\alpha}{(\lambda-t)^\alpha}\int_0^\infty\frac{(\lambda-t)^\alpha x^{\alpha-1}e^{-(\lambda-t)x}}{\Gamma(\alpha)}dx=\Bigl(\frac{\lambda}{\lambda-t}\Bigr)^{\alpha},
$$

porque la última integral es la de una densidad gamma con tasa $\lambda-t$; si $t\ge\lambda$, la integral diverge. Para el monto, $M_X(t)=(1-750t)^{-2}$ si $t<1/750$. Derivando, $M_X'(0)=2\cdot750=1500$ y $M_X''(0)=2\cdot3\cdot750^2=3\,375\,000$, los momentos del [Ejemplo 7.11](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-ej-varianzas).

No toda variable tiene generatriz de momentos: la Cauchy no tiene ni media, y la **lognormal** (*lognormal*), $e^Z$ con $Z$ normal, tiene todos sus momentos y sin embargo $E(e^{te^Z})=\infty$ para todo $t>0$.

Con Markov aplicado a $e^{tX}$ sale una cota que decae mucho más rápido que las de la sección anterior.

**Corolario 7.26** (cota de Chernoff). Para todo $a$ y todo $t>0$ con $M_X(t)<\infty$, $P(X\ge a)\le e^{-ta}M_X(t)$; por lo tanto $P(X\ge a)\le\inf_{t>0}e^{-ta}M_X(t)$.

Para el monto con $a=6000$, el mínimo está en $t=1/1000$ y la cota vale $16e^{-6}=0{,}0397$, contra $0{,}25$ de Markov y $0{,}0030$ exacto. Con $a=3000$ la cota, $4e^{-2}=0{,}541$, pierde contra Markov: Chernoff gana en la cola lejana.

> **Laboratorio interactivo: Calculadora de momentos: deriva M(t) en cero paso a paso para varios modelos y mira salir la media y la varianza**
>
> Elige el modelo (Bernoulli, Poisson, exponencial, el monto gamma, normal o uniforme) y sus parámetros. La gráfica muestra $M(t)$ cerca de 0, su recta tangente y su parábola de Taylor. Pulsa «Siguiente paso»: la página escribe $M(0)=1$, luego $M'(0)=E(X)$, luego $M''(0)=E(X^2)$ y por último $\operatorname{Var}(X)=M''(0)-M'(0)^2$, y compara cada derivada numérica con la fórmula del modelo.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-lab-6

### Práctica (en la terminal): La generatriz de momentos del monto con SymPy

Vas a calcular con SymPy la generatriz de momentos de la gamma de la cartera, derivarla en cero y comparar con SciPy. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `fgm_gamma.py` dentro de `probabilidad`. SciPy usa la escala $1/\lambda$: `gamma(2, scale=750)`.

```
"""Generatriz de momentos de la gamma del monto de un reclamo (forma 2, tasa 1/750) con SymPy.

Uso: python fgm_gamma.py
"""
import sympy as sp
from scipy import stats
import numpy as np
import matplotlib.pyplot as plt

t, x = sp.symbols("t x", real=True)
alfa, lam = sp.Integer(2), sp.Rational(1, 750)          # forma y tasa
f = lam**alfa * x**(alfa - 1) * sp.exp(-lam * x) / sp.gamma(alfa)

# M(t) = E(e^{tX}) = integral de e^{tx} f(x); converge solo si t < lam
M = sp.simplify(sp.integrate(sp.exp(t * x) * f, (x, 0, sp.oo), conds="none"))
print("M(t) =", M)

momentos = [sp.simplify(sp.diff(M, t, k).subs(t, 0)) for k in range(1, 5)]
for k, m in enumerate(momentos, 1):
    print(f"E(X^{k}) = M^({k})(0) = {m}")

media = momentos[0]
varianza = sp.simplify(momentos[1] - media**2)
asimetria = sp.simplify((momentos[2] - 3 * media * momentos[1] + 2 * media**3) / varianza**sp.Rational(3, 2))
print("media =", media, "  varianza =", varianza, "  asimetría =", asimetria, "=", float(asimetria))

# SciPy usa la escala 1/lam: gamma(2, scale=750)
m, v, s = stats.gamma(2, scale=750).stats(moments="mvs")
print("SciPy: media =", float(m), "  varianza =", float(v), "  asimetría =", round(float(s), 4))

# M(t) cerca de 0 con su recta tangente (pendiente E X) y su parábola de Taylor
Mf = sp.lambdify(t, M, "numpy")
ts = np.linspace(-1 / 750, 0.6 / 750, 300)
plt.figure(figsize=(7, 4.2))
plt.plot(ts * 750, Mf(ts), label="M(t)")
plt.plot(ts * 750, 1 + float(media) * ts, "--", label="1 + E(X) t")
plt.plot(ts * 750, 1 + float(media) * ts + float(momentos[1]) * ts**2 / 2, ":", label="+ E(X²) t²/2")
plt.xlabel("750 t")
plt.ylabel("M(t)")
plt.title("Generatriz de momentos de la gamma(2, 1/750)")
plt.legend()
plt.tight_layout()
plt.savefig("fgm_gamma.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python fgm_gamma.py
```

3. Mira la terminal y la figura `fgm_gamma.png`.

**Qué observar:** SymPy devuelve $M(t)=(750t-1)^{-2}$, que es $(1-750t)^{-2}$, y sus derivadas en cero dan $E(X)=1500$, $E(X^2)=3\,375\,000$, $E(X^3)=10\,125\,000\,000$ y $E(X^4)=37\,968\,750\,000\,000$. La varianza, $1\,125\,000$, y la asimetría, $\sqrt2$, coinciden con las de `scipy.stats`. En la figura, la recta y la parábola se pegan a $M(t)$ cerca de $t=0$: cada derivada en cero es un momento.

## La función característica: definición y primeras propiedades

La generatriz de momentos puede no existir. Con un exponente imaginario, la esperanza existe siempre.

**Definición 7.27** (función característica). La **función característica** (*characteristic function*) de $X$ es $\varphi_X(t)=E(e^{itX})=E(\cos tX)+i\,E(\operatorname{sen}tX)$, para $t\in\mathbb R$.

**Proposición 7.28** (primeras propiedades). (a) $\varphi_X(t)$ existe para todo $t$, $|\varphi_X(t)|\le1$ y $\varphi_X(0)=1$. (b) $\varphi_X(-t)=\overline{\varphi_X(t)}$. (c) $\varphi_X$ es uniformemente continua en $\mathbb R$. (d) $\varphi_{aX+b}(t)=e^{ibt}\varphi_X(at)$. (e) Si $M_X$ es finita en $(-h,h)$, $\varphi_X(t)=M_X(it)$ en el sentido de la extensión analítica; si $X$ es entera, $\varphi_X(t)=G_X(e^{it})$.

**Demostración · [Proposición 7.28](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-prop-caract).** (a) $|e^{itx}|=1$, así que coseno y seno son acotados, sus esperanzas existen y $|\varphi_X(t)|\le E|e^{itX}|=1$ por la [Proposición 7.5](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lineal) (d), que vale también para variables complejas. (b) $e^{-itx}$ es el conjugado de $e^{itx}$, y la esperanza conmuta con la conjugación. (c) $|\varphi_X(t+u)-\varphi_X(t)|=|E(e^{itX}(e^{iuX}-1))|\le E|e^{iuX}-1|$, una cota que no depende de $t$. Cuando $u\to0$, $|e^{iuX}-1|\to0$ en cada $\omega$ y está acotado por 2; por convergencia dominada, la cota tiende a 0. (d) $E(e^{it(aX+b)})=e^{itb}E(e^{i(at)X})$. (e) Es la definición evaluada en $s=e^{it}$, que cumple $|s|=1$. $\blacksquare$

∎

**Ejemplo 7.29** (tres características). (a) La indicadora del siniestro: $\varphi(t)=0{,}98+0{,}02e^{it}$. (b) El monto: $\varphi_X(t)=(1-750it)^{-2}$, la generatriz de momentos evaluada en $it$. (c) La Cauchy: $\varphi(t)=e^{-|t|}$, que se calcula con el teorema de los residuos. No es derivable en $t=0$, y eso concuerda con que no tenga media: si $E|X|<\infty$, $\varphi$ es derivable y $\varphi'(0)=iE(X)$.

Como las otras dos, la característica determina la distribución, y si $E|X|^k<\infty$ se cumple $\varphi_X^{(k)}(0)=i^kE(X^k)$. Las demostraciones, la fórmula de inversión y el teorema de continuidad de Lévy, que la convierten en la herramienta del teorema central del límite, están en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html).

*Diagrama: **Las tres funciones generatrices.** Tres cajas de izquierda a derecha, de la menos a la más general. La de probabilidades, $E(s^X)$, para variables enteras no negativas; la de momentos, $E(e^{tX})$, si es finita cerca de 0; la característica, $E(e^{itX})$, que existe siempre. Flechas: $M(t)=G(e^t)$, $\varphi(t)=M(it)$ y $\varphi(t)=G(e^{it})$. Debajo, cómo da cada una los momentos y un ejemplo: Bernoulli, gamma y Cauchy.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#07-diagrama-10))

> **En la práctica.** **Frecuencia, severidad y prima pura.** Una aseguradora tarifica con dos modelos: la **frecuencia** (*frequency*), el número de reclamos, y la **severidad** (*severity*), el monto de cada uno. La **prima pura** (*pure premium*) es la esperanza de lo que se va a pagar, y la linealidad la arma por piezas: para la cartera, 4 reclamos esperados por mes a 1500 dólares cada uno dan 6000 dólares, o 4107 con el deducible de 500. La varianza y los cuantiles fijan el recargo de seguridad y el capital, y el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) calcula la ley del total. En software, cada distribución de `scipy.stats` trae `mean`, `var` y `stats(moments="mvsk")` (media, varianza, asimetría y exceso de curtosis) y un método `expect(g)` que calcula $E(g(X))$ con el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus); en R, `integrate` hace la misma cuenta, y `sympy.stats` da `E`, `variance` y `moment_generating_function` en forma simbólica. Las pruebas A/B comparan dos medias, y las cotas de Chernoff y de Hoeffding son las que garantizan el tamaño de muestra en el aprendizaje automático. En Lean, la biblioteca mathlib tiene `ProbabilityTheory.mgf` para la generatriz de momentos y `ProbabilityTheory.meas_ge_le_variance_div_sq` para Chebyshev.

## Ejercicios

**Ejercicio 7.1** ★☆☆. $X$ vale $-1$, $0$ y $2$ con probabilidades $0{,}2$; $0{,}5$ y $0{,}3$. Calcula $E(X)$, $E(X^2)$, $\operatorname{Var}(X)$ y $E(e^X)$.

**Pista.** Usa el [Teorema 7.4](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-lotus) para $X^2$ y para $e^X$.

**Solución.** $E(X)=-0{,}2+0{,}6=0{,}4$; $E(X^2)=0{,}2+1{,}2=1{,}4$; $\operatorname{Var}(X)=1{,}4-0{,}16=1{,}24$; $E(e^X)=0{,}2e^{-1}+0{,}5+0{,}3e^2=0{,}0736+0{,}5+2{,}2167=2{,}790$.

**Ejercicio 7.2** ★☆☆. Con el monto de la cartera y un deducible de 1000 dólares, calcula la esperanza del pago con la [Proposición 7.6](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#prob07-colas).

**Pista.** Repite [(7.2)](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#eq:prob07-EY) con 1000 en lugar de 500.

**Solución.** $E(\max(X-1000,0))=750\,e^{-4/3}\bigl(2+\tfrac43\bigr)=2500\,e^{-4/3}=658{,}99$ dólares, contra $1026{,}83$ con el deducible de 500.

**Ejercicio 7.3** ★★☆. Demuestra que si $X\ge0$ y $E(X)=0$, entonces $P(X=0)=1$.

**Pista.** Markov con $a=1/n$, y la continuidad de la probabilidad.

**Solución.** Por Markov, $P(X\ge1/n)\le n\,E(X)=0$. Los sucesos $\{X\ge1/n\}$ crecen hacia $\{X>0\}$, así que $P(X>0)=\lim_nP(X\ge1/n)=0$.

**Ejercicio 7.4** ★★☆. Calcula la generatriz de momentos de $\text{Exp}(\lambda)$ y deduce que $E(X^k)=k!/\lambda^k$.

**Pista.** Es la gamma con $\alpha=1$. Desarrolla $\lambda/(\lambda-t)$ en serie geométrica.

**Solución.** $M(t)=\lambda/(\lambda-t)=\sum_k(t/\lambda)^k$ para $|t|<\lambda$. Comparando con [(7.5)](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html#eq:prob07-taylor), $E(X^k)/k!=\lambda^{-k}$.

**Ejercicio 7.5** ★★☆. Una variable tiene generatriz de probabilidades $G(s)=s/(2-s)$. Halla su masa, su media y su varianza.

**Pista.** $\frac{s}{2-s}=\frac s2\cdot\frac1{1-s/2}$.

**Solución.** $G(s)=\sum_{k\ge1}(s/2)^k$, así que $P(X=k)=2^{-k}$ para $k\ge1$: la geométrica desde uno con $p=1/2$. $G'(s)=2/(2-s)^2$ y $G''(s)=4/(2-s)^3$, así que $E(X)=2$ y $\operatorname{Var}(X)=4+2-4=2$.

**Ejercicio 7.6** ★☆☆. Compara para el monto, con $a=4500$, la cota de Markov, la de Chernoff y la probabilidad exacta $0{,}0174$.

**Pista.** Con $a=1500c$, el mínimo de $e^{-ta}(1-750t)^{-2}$ está en $1-750t=1/c$ y vale $c^2e^{2-2c}$.

**Solución.** Markov: $1500/4500=0{,}333$. Chernoff con $c=3$: $9e^{-4}=0{,}165$. Las dos son válidas y las dos sobran; Chernoff la mitad.

**Ejercicio 7.7** ★★★. Sea $X$ continua con $E|X|<\infty$ y densidad positiva. Demuestra que $c\mapsto E|X-c|$ es mínima en la mediana.

**Pista.** Escribe $E|X-c|=\int_{-\infty}^c(c-x)f(x)\,dx+\int_c^\infty(x-c)f(x)\,dx$ y deriva en $c$.

**Solución.** Por el teorema fundamental del cálculo, la derivada es $F(c)-(1-F(c))=2F(c)-1$, negativa si $F(c)<1/2$ y positiva si $F(c)>1/2$. La función es convexa y su mínimo está donde $F(c)=1/2$, la mediana.

**Ejercicio 7.8** ★★★. Demuestra la **desigualdad de Cantelli** (*one-sided Chebyshev inequality*): si $X$ tiene media $\mu$ y varianza $\sigma^2$, para $a>0$, $P(X-\mu\ge a)\le\dfrac{\sigma^2}{\sigma^2+a^2}$.

**Pista.** Para $u\ge0$, $\{X-\mu\ge a\}\subseteq\{(X-\mu+u)^2\ge(a+u)^2\}$. Aplica Markov y elige $u=\sigma^2/a$.

**Solución.** Por Markov, $P(X-\mu\ge a)\le\dfrac{E(X-\mu+u)^2}{(a+u)^2}=\dfrac{\sigma^2+u^2}{(a+u)^2}$. Con $u=\sigma^2/a$ la fracción vale $\dfrac{\sigma^2(a^2+\sigma^2)/a^2}{(a^2+\sigma^2)^2/a^2}=\dfrac{\sigma^2}{\sigma^2+a^2}$. Para el número de siniestros con $a=3{,}96$ da $0{,}2$, contra $0{,}0493$ exacto para $N\ge8$.

**Ejercicio 7.9** ★★☆. Calcula la función característica de la uniforme en $(-1,1)$ y explica por qué es real.

**Pista.** $\int_{-1}^1\frac12e^{itx}dx$, y la parte imaginaria es la integral de una función impar.

**Solución.** $\varphi(t)=\frac{e^{it}-e^{-it}}{2it}=\frac{\operatorname{sen}t}{t}$ (y $1$ en $t=0$). Es real porque $\frac12\int_{-1}^1\operatorname{sen}(tx)\,dx=0$: toda variable simétrica alrededor de 0 tiene característica real, por (b), ya que $X$ y $-X$ tienen la misma ley y $\varphi_{-X}(t)=\varphi_X(-t)=\overline{\varphi_X(t)}$.

## Con la IA

### Prompt para la IA: ¿Existe la esperanza?

```
Dame seis variables aleatorias, discretas y continuas, sin decirme si tienen media o varianza. Para cada una yo diré si $E(X)$ y $E(X^2)$ son finitos y por qué. Corrígeme con la serie o la integral concreta cuando me equivoque, y señala si confundo «la integral converge» con «la integral converge absolutamente».
```

### Prompt para la IA: Revisa mi cálculo de momentos con la generatriz

```
Te voy a pasar el cálculo de la media y la varianza de un modelo derivando su generatriz de momentos o de probabilidades. Revisa el dominio donde la generatriz es finita, que las derivadas se evalúen en el punto correcto (0 para la de momentos, 1 para la de probabilidades) y que la varianza use los momentos factoriales cuando corresponde. Señala el primer error sin darme el resultado.
```

## La idea clave

El valor esperado es el centro de masa de la distribución, y el de una función $g(X)$ se calcula con la distribución de $X$, sin buscar la de $g(X)$. Es lineal, y para variables positivas es el área de la cola. La varianza mide el error cuadrático alrededor de la media, y Markov y Chebyshev acotan las colas con solo la media y la varianza, con cotas que se alcanzan. La mediana, la moda, la asimetría y la curtosis completan la forma. Las tres funciones generatrices empaquetan la distribución: la de probabilidades para conteos, la de momentos cuando existe cerca de cero, y la característica siempre. **Una función generatriz guarda todos los momentos en una sola función: derivar en cero los recupera.**

## Pruébate

### Pruébate

- **¿Por qué la definición de esperanza pide convergencia absoluta?**
  Respuesta: Porque sin ella el valor de la serie dependería del orden de los sumandos, y la Cauchy muestra que puede no haber ningún valor razonable.
- **¿Qué dice la ley del estadístico inconsciente?**
  Respuesta: Que $E(g(X))=\sum g(x)p_X(x)$ o $\int g(x)f_X(x)dx$, sin hallar la distribución de $g(X)$.
- **¿Cuánto vale la esperanza del pago con deducible de 500 y cómo se calcula más rápido?**
  Respuesta: $1026{,}83$ dólares, con el área de la cola: $\int_{500}^\infty P(X>x)\,dx$.
- **¿Qué variable hace exacta la desigualdad de Markov?**
  Respuesta: Una que solo toma los valores 0 y $a$.
- **¿Qué da Chebyshev para el número de siniestros con $k=2$ y cuánto vale la probabilidad exacta?**
  Respuesta: La cota $0{,}25$; la exacta, $P(N=0)+P(N\ge8)=0{,}0669$.
- **¿Por qué el monto tiene moda < mediana < media?**
  Respuesta: Porque su distribución tiene la cola larga a la derecha: 750, $1258{,}8$ y $1500$, con asimetría $\sqrt2$.
- **¿Qué condición garantiza que la generatriz de momentos dé todos los momentos y determine la distribución?**
  Respuesta: Que sea finita en un intervalo abierto alrededor de 0.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la paradoja de San Petersburgo y cómo la resolvió Daniel Bernoulli con la utilidad esperada?
   Pista: busca «St. Petersburg paradox expected utility Daniel Bernoulli 1738».
2. ¿Por qué los momentos de la lognormal no determinan su distribución y qué es el problema de los momentos de Hamburger?
   Pista: busca «lognormal moment problem Heyde indeterminate».
3. ¿Qué dice la desigualdad de Hoeffding y por qué se usa para acotar el error de un clasificador?
   Pista: busca «Hoeffding inequality bounded random variables generalization bound».
4. ¿Qué son los cumulantes y por qué la asimetría y la curtosis se escriben con ellos?
   Pista: busca «cumulant generating function skewness excess kurtosis».
5. ¿Qué es una medida de riesgo coherente y por qué el valor en riesgo no lo es, mientras que el valor en riesgo condicional sí?
   Pista: busca «coherent risk measure Artzner expected shortfall subadditivity».

## Para saber más

### Para saber más

- [Expected value](https://en.wikipedia.org/wiki/Expected_value) · definición, propiedades e historia, de Huygens a Kolmogorov, en inglés
- [Chebyshev's inequality](https://en.wikipedia.org/wiki/Chebyshev%27s_inequality) · la desigualdad, su historia y las versiones más finas, en inglés
- [Moment-generating function](https://en.wikipedia.org/wiki/Moment-generating_function) · la generatriz de momentos, sus propiedades y la cota de Chernoff, en inglés
- [scipy.stats.rv_continuous.expect](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.rv_continuous.expect.html) · la esperanza de una función de una variable en SciPy, en inglés
- [Sympy stats](https://docs.sympy.org/latest/modules/stats.html) · esperanza, varianza y generatrices simbólicas con SymPy, en inglés
- [Introduction to Probability, de Grinstead y Snell](https://math.dartmouth.edu/~prob/prob/prob.pdf) · libro libre; los capítulos 6 y 10 tratan la esperanza y las generatrices, en inglés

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

---

# Modelos probabilísticos continuos

*El capítulo 8 armó los modelos discretos a partir de un mecanismo: ensayos, extracciones, conteos. Aquí el mecanismo da magnitudes que varían de forma continua: un instante elegido al azar, el tiempo hasta un suceso que no envejece, la suma de varias esperas, una proporción, el error que suma muchas causas pequeñas. De ahí salen la uniforme, la exponencial, la gamma con la chi-cuadrado como caso particular, la beta, la normal y la Cauchy, que no tiene media. Cada una con su densidad, su función de distribución, sus momentos y, sobre todo, sus parentescos: la exponencial es la única sin memoria, las exponenciales suman gammas, el cociente de gammas da una beta y la integral de Gauss explica la constante de la campana normal. Al final, la cartera recibe el monto de cada reclamo, una gamma de forma 2 y media de 1500 dólares.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) definió la densidad $f_X$ y la función de distribución $F_X$; el [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html), cómo cambia una densidad al transformar la variable; el [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), la esperanza, los momentos y la generatriz de momentos $M_X(t)=E(e^{tX})$, con su teorema de unicidad. Aquí se usan las tres cosas para estudiar los modelos continuos que aparecen una y otra vez, y el mapa que los une. Los modelos discretos son del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html).

## Uniforme continua

> **Imagínalo así.** Una ruleta sin casillas: el puntero se detiene en cualquier ángulo y ningún tramo del borde tiene preferencia. La probabilidad de que caiga en un arco solo depende de lo largo que sea, no de dónde esté.

**Definición 9.1** (uniforme continua). Sean $a<b$. $X$ tiene **distribución uniforme** (*uniform distribution*) en $(a,b)$, $X\sim U(a,b)$, si su densidad es

$$
f_X(x)=\frac{1}{b-a}\,\mathbf 1_{(a,b)}(x),\qquad F_X(x)=\begin{cases}0,&x\le a,\\ \dfrac{x-a}{b-a},&a<x<b,\\ 1,&x\ge b.\end{cases}\tag{9.1}
$$

**Proposición 9.2** (momentos y condicionamiento de la uniforme). Si $X\sim U(a,b)$, entonces $E(X)=\frac{a+b}{2}$, $\operatorname{Var}(X)=\frac{(b-a)^2}{12}$ y $M_X(t)=\frac{e^{tb}-e^{ta}}{t(b-a)}$ para $t\ne0$. Si $a\le c<d\le b$, la ley de $X$ condicionada a $X\in(c,d)$ es $U(c,d)$.

**Demostración · [Proposición 9.2](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-unif-props).** $E(X)=\frac1{b-a}\int_a^bx\,dx=\frac{b^2-a^2}{2(b-a)}=\frac{a+b}2$ y $E(X^2)=\frac{b^3-a^3}{3(b-a)}=\frac{a^2+ab+b^2}3$, así que $\operatorname{Var}(X)=\frac{a^2+ab+b^2}3-\frac{(a+b)^2}4=\frac{(b-a)^2}{12}$. La generatriz es $\frac1{b-a}\int_a^be^{tx}dx$. Para $x\in(c,d)$, $P(X\le x\mid X\in(c,d))=\frac{P(c<X\le x)}{P(c<X<d)}=\frac{(x-c)/(b-a)}{(d-c)/(b-a)}=\frac{x-c}{d-c}$, la función de distribución de $U(c,d)$. $\blacksquare$

∎

*Diagrama: **La uniforme: un rectángulo y una rampa.** A la izquierda, la densidad de $U(a,b)$, un rectángulo de altura $1/(b-a)$, con el tramo $(c,d)$ sombreado: su área, $(d-c)/(b-a)$, es la probabilidad de caer allí, sin importar dónde esté el tramo. A la derecha, la función de distribución: cero hasta $a$, una rampa recta hasta $b$ y uno después.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-1))

La uniforme en $(0,1)$ es la pieza con que se fabrica todo lo demás: si $F$ es continua y estrictamente creciente, $F^{-1}(U)$ tiene distribución $F$, y si $X$ tiene $F$ continua, $F(X)\sim U(0,1)$ (la transformada integral del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html)). Cómo se usa eso para generar variables en la computadora es tema de [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html).

**Ejemplo 9.3** (la hora de un reclamo). Si la hora en que entra un reclamo al centro de atención es $U(0,24)$, la probabilidad de que entre de madrugada, entre las 0 y las 6, es $6/24=0{,}25$, y la de que entre entre las 18 y las 24, también. Sabiendo que entró de noche, después de las 18, la hora es $U(18,24)$, con media 21.

## Exponencial y la falta de memoria, demostrada como caracterización

> **Imagínalo así.** Un foco que no envejece: si lleva cien horas encendido, la probabilidad de que dure diez más es la misma que tenía recién estrenado. Nada en su historia le anuncia el final. Las llamadas que llegan a un centro de atención, las desintegraciones de un átomo y el tiempo hasta el próximo reclamo de una cartera grande se parecen a ese foco.

**Definición 9.4** (exponencial). Sea $\lambda>0$. $X$ tiene **distribución exponencial** (*exponential distribution*) de tasa $\lambda$, $X\sim\text{Exp}(\lambda)$, si

$$
f_X(x)=\lambda e^{-\lambda x}\,\mathbf 1_{[0,\infty)}(x),\qquad F_X(x)=1-e^{-\lambda x},\qquad P(X>x)=e^{-\lambda x}\quad(x\ge0).\tag{9.2}
$$

La tasa $\lambda$ es el número medio de sucesos por unidad de tiempo; su inverso es la espera media. En SciPy, `expon(scale=1/λ)`: la biblioteca pide la escala, no la tasa.

**Proposición 9.5** (momentos de la exponencial). Si $X\sim\text{Exp}(\lambda)$: $E(X^n)=\frac{n!}{\lambda^n}$ para $n\ge1$, $E(X)=\frac1\lambda$, $\operatorname{Var}(X)=\frac1{\lambda^2}$ y $M_X(t)=\frac{\lambda}{\lambda-t}$ para $t<\lambda$.

**Demostración · [Proposición 9.5](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-exp-mom).** $M_X(t)=\int_0^\infty\lambda e^{-(\lambda-t)x}dx=\frac{\lambda}{\lambda-t}$ si $t<\lambda$ (para $t\ge\lambda$ la integral diverge). Para $|t|<\lambda$, $\frac{\lambda}{\lambda-t}=\sum_{n\ge0}\frac{t^n}{\lambda^n}$, y comparando con $M_X(t)=\sum_nE(X^n)\frac{t^n}{n!}$ ([cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)) sale $E(X^n)=n!/\lambda^n$. Con $n=1,2$: $\operatorname{Var}(X)=\frac2{\lambda^2}-\frac1{\lambda^2}$. $\blacksquare$

∎

**Definición 9.6** (falta de memoria). Una variable $X\ge0$ con $P(X>t)>0$ para todo $t\ge 0$ tiene la **propiedad de falta de memoria** (*memoryless property*) si

$$
P(X>s+t\mid X>s)=P(X>t)\qquad\text{para todo } s,t\ge0.\tag{9.3}
$$

La exponencial la cumple: $\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}=e^{-\lambda t}$. Lo notable es que es la única.

**Teorema 9.7** (la exponencial es la única sin memoria). Sea $X\ge0$ una variable con $P(X>0)>0$ y con la propiedad de falta de memoria. Entonces existe $\lambda>0$ con $X\sim\text{Exp}(\lambda)$.

La idea: la falta de memoria dice que la cola $G(t)=P(X>t)$ convierte sumas en productos. Eso la fija en los racionales, y la continuidad por la derecha de $F_X$ la fija en todos los reales.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-caracterizacion).** Sea $G(t)=P(X>t)=1-F_X(t)$. Por el [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html), $G$ es no creciente, continua por la derecha y $G(t)\to0$ cuando $t\to\infty$. Como $\{X>s+t\}\subseteq\{X>s\}$, la propiedad dice

$$
G(s+t)=G(s)\,G(t)\qquad (s,t\ge0).\tag{9.4}
$$

*Paso 1: $G(0)=1$.* Con $s=t=0$, $G(0)=G(0)^2$, y $G(0)=P(X>0)>0$, así que $G(0)=1$.

*Paso 2: racionales.* Por inducción en [(9.4)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-ecuacion-funcional), $G(nt)=G(t)^n$ para todo $n\in\mathbb N$. Sea $c=G(1)$. Con $t=1/n$, $G(1/n)^n=c$, es decir, $G(1/n)=c^{1/n}$, y entonces $G(m/n)=G(1/n)^m=c^{m/n}$ para todo racional $m/n\ge0$.

*Paso 3: $0<c<1$.* Si $c=0$, $G(1/n)=0$ para todo $n$ y, por la continuidad por la derecha, $G(0)=\lim_nG(1/n)=0$, contra el paso 1. Si $c=1$, $G(n)=1$ para todo $n$, contra $G(t)\to0$. Sea $\lambda=-\ln c>0$, de modo que $G(q)=e^{-\lambda q}$ para todo racional $q\ge0$.

*Paso 4: reales.* Dado $t\ge0$, sea $q_k$ una sucesión de racionales que decrece a $t$. Por la continuidad por la derecha, $G(t)=\lim_kG(q_k)=\lim_ke^{-\lambda q_k}=e^{-\lambda t}$. Entonces $F_X(t)=1-e^{-\lambda t}$ para $t\ge0$ y, como $X\ge0$, $F_X(t)=0$ para $t<0$: es la función de distribución de $\text{Exp}(\lambda)$. $\blacksquare$

∎

*Diagrama: **El camino de la demostración.** Cinco cajas en cadena: «falta de memoria», «$G(s+t)=G(s)G(t)$», «$G(m/n)=c^{m/n}$ en los racionales», «$0<c<1$» y «$G(t)=e^{-\lambda t}$ en los reales». Bajo cada flecha, lo que se usa: la definición de probabilidad condicional, la inducción, la continuidad por la derecha con el límite de $G$ en infinito, y otra vez la continuidad por la derecha. Abajo, el caso discreto: en $\{1,2,\dots\}$ el mismo argumento solo llega a los enteros y deja la geométrica del cap. 8.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-3))

El argumento discreto es el mismo y se detiene en el paso 2: en $\{1,2,\dots\}$, $G(n)=c^n$, y la única sin memoria es la geométrica del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html). La exponencial es su versión continua (ejercicio 9.7).

*Diagrama: **La falta de memoria en la gráfica.** A la izquierda, la densidad $\lambda e^{-\lambda x}$ con la cola desde $s$ sombreada en azul claro y la cola desde $s+t$ en azul oscuro. A la derecha, la cola desde $s$ trasladada al origen y dividida entre su área $e^{-\lambda s}$: coincide punto a punto con la densidad original, dibujada punteada. La parte que ya se esperó no cambia la forma de lo que falta.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-2))

Otra forma de decirlo usa la **tasa de falla** (*hazard rate*) $h(t)=f_X(t)/P(X>t)$, la probabilidad instantánea de que el suceso ocurra justo después de $t$ sabiendo que no ha ocurrido. Para la exponencial, $h(t)=\lambda$ constante; una tasa creciente es desgaste, y una decreciente, rodaje (ejercicio 9.3).

**Ejemplo 9.8** (llamadas en un centro de atención). Si la duración de una llamada es exponencial con media de 4 minutos ($\lambda=1/4$), la probabilidad de que dure más de 4 minutos es $e^{-1}=0{,}3679$. Si ya lleva 10 minutos, la de que dure más de 14 es la misma, $0{,}3679$. Este supuesto, junto con llegadas de Poisson, es el que usan las fórmulas de Erlang para dimensionar centros de llamadas; el proceso de Poisson se estudia en [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/temario.html).

> **Laboratorio interactivo: La exponencial sin memoria: mueve el tiempo ya esperado y mira la cola condicional coincidir con la original; cambia a una gamma y mira que no**
>
> Mueve $s$, el tiempo ya esperado, y elige el modelo: $\text{Exp}(1)$, $\text{Gamma}(2,2)$ o $U(0,2)$, los tres con media 1. La gráfica dibuja la cola original $P(X>t)$ y la condicional $P(X>s+t\mid X>s)$, con 100 000 valores simulados con semilla. La lectura compara las dos en $t=1$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-3

## Gamma, la función Γ y la chi-cuadrado como caso particular

**Definición 9.9** (función gamma). Para $\alpha>0$, la **función gamma** (*gamma function*) es

$$
\Gamma(\alpha)=\int_0^\infty x^{\alpha-1}e^{-x}\,dx.\tag{9.5}
$$

La integral converge: cerca de $0$, $x^{\alpha-1}e^{-x}\le x^{\alpha-1}$, integrable si $\alpha>0$; lejos, $x^{\alpha-1}e^{-x}\le Ce^{-x/2}$. Las integrales impropias están en [Cálculo](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html).

**Proposición 9.10** (propiedades de Γ). $\Gamma(1)=1$, $\Gamma(\alpha+1)=\alpha\,\Gamma(\alpha)$ para $\alpha>0$, y por lo tanto $\Gamma(n)=(n-1)!$ para $n\in\mathbb N$.

**Demostración · [Proposición 9.10](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-props).** $\Gamma(1)=\int_0^\infty e^{-x}dx=1$. Integrando por partes en $[\varepsilon,M]$ con $u=x^\alpha$ y $dv=e^{-x}dx$: $\int_\varepsilon^Mx^\alpha e^{-x}dx=\big[-x^\alpha e^{-x}\big]_\varepsilon^M+\alpha\int_\varepsilon^Mx^{\alpha-1}e^{-x}dx$. El corchete tiende a $0$ cuando $\varepsilon\to0$ y $M\to\infty$, porque $\alpha>0$. Queda $\Gamma(\alpha+1)=\alpha\Gamma(\alpha)$, y la inducción da $\Gamma(n)=(n-1)!$. $\blacksquare$

∎

El valor en $\frac12$ necesita la integral de Gauss: $\Gamma(\frac12)=\sqrt\pi$ es el [Corolario 9.20](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-medio), más abajo.

**Definición 9.11** (distribución gamma). Sean $\alpha,\lambda>0$. $X$ tiene **distribución gamma** (*gamma distribution*) de forma $\alpha$ y tasa $\lambda$, $X\sim\text{Gamma}(\alpha,\lambda)$, si

$$
f_X(x)=\frac{\lambda^\alpha}{\Gamma(\alpha)}\,x^{\alpha-1}e^{-\lambda x}\,\mathbf 1_{(0,\infty)}(x).\tag{9.6}
$$

Con el cambio $y=\lambda x$, la integral de [(9.6)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-gamma) es $\Gamma(\alpha)/\Gamma(\alpha)=1$. Con $\alpha=1$ es la exponencial. En SciPy, `gamma(a=α, scale=1/λ)`; en R, `dgamma(x, shape = α, rate = λ)`.

*Diagrama: **La familia gamma con tasa 1.** Cuatro densidades: $\alpha=0{,}5$ (azul, que se dispara en el origen), $\alpha=1$ (naranja, la exponencial, que empieza en 1 y decrece), $\alpha=2$ (verde, que sube desde cero, tiene la moda en 1 y baja) y $\alpha=5$ (negra, más simétrica, con la moda en 4). Al crecer la forma, la densidad se corre a la derecha y se parece cada vez más a una campana: es la suma de más exponenciales.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-4))

**Proposición 9.12** (momentos de la gamma). Si $X\sim\text{Gamma}(\alpha,\lambda)$: $E(X^r)=\dfrac{\Gamma(\alpha+r)}{\Gamma(\alpha)\lambda^r}$ para $r>-\alpha$; $E(X)=\dfrac\alpha\lambda$, $\operatorname{Var}(X)=\dfrac{\alpha}{\lambda^2}$, y $M_X(t)=\Big(\dfrac{\lambda}{\lambda-t}\Big)^\alpha$ para $t<\lambda$. Si $\alpha>1$, la moda es $(\alpha-1)/\lambda$. Además, $cX\sim\text{Gamma}(\alpha,\lambda/c)$ para $c>0$.

**Demostración · [Proposición 9.12](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-mom).** $E(X^r)=\frac{\lambda^\alpha}{\Gamma(\alpha)}\int_0^\infty x^{\alpha+r-1}e^{-\lambda x}dx=\frac{\lambda^\alpha}{\Gamma(\alpha)}\cdot\frac{\Gamma(\alpha+r)}{\lambda^{\alpha+r}}$, con la integral de [(9.6)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-gamma) para la forma $\alpha+r$. Con $r=1$, $\frac{\alpha\Gamma(\alpha)}{\Gamma(\alpha)\lambda}=\frac\alpha\lambda$; con $r=2$, $E(X^2)=\frac{\alpha(\alpha+1)}{\lambda^2}$, y se resta $\frac{\alpha^2}{\lambda^2}$. La generatriz: $\frac{\lambda^\alpha}{\Gamma(\alpha)}\int_0^\infty x^{\alpha-1}e^{-(\lambda-t)x}dx=\frac{\lambda^\alpha}{(\lambda-t)^\alpha}$. Derivando $\ln f_X$, $\frac{\alpha-1}{x}-\lambda=0$ en $x=(\alpha-1)/\lambda$, un máximo. La escala sale del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html): $f_{cX}(y)=\frac1cf_X(y/c)$, que es la densidad gamma con tasa $\lambda/c$. $\blacksquare$

∎

**Teorema 9.13** (suma de gammas independientes). Si $X_1,\dots,X_k$ son independientes y $X_i\sim\text{Gamma}(\alpha_i,\lambda)$, con la misma tasa, entonces $X_1+\dots+X_k\sim\text{Gamma}(\alpha_1+\dots+\alpha_k,\lambda)$. En particular, la suma de $k$ exponenciales independientes de tasa $\lambda$ es $\text{Gamma}(k,\lambda)$.

**Demostración · [Teorema 9.13](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-suma-gammas).** Para variables independientes, la generatriz de la suma es el producto de las generatrices; ese hecho se demuestra en el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html), con la independencia de variables del [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html). Aquí da, para $t<\lambda$, $M_{X_1+\dots+X_k}(t)=\prod_i\big(\frac{\lambda}{\lambda-t}\big)^{\alpha_i}=\big(\frac{\lambda}{\lambda-t}\big)^{\sum\alpha_i}$, la generatriz de $\text{Gamma}(\sum\alpha_i,\lambda)$, finita en un intervalo alrededor de $0$. Por la unicidad de la generatriz de momentos ([cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)), las leyes coinciden. Con $\alpha_i=1$ se tiene la suma de exponenciales. $\blacksquare$

∎

La gamma de forma entera se llama **de Erlang** (*Erlang distribution*), por el ingeniero danés A. K. Erlang, que la usó para el tráfico telefónico: el tiempo hasta la $k$-ésima llamada cuando las esperas entre llamadas son exponenciales independientes.

**Definición 9.14** (chi-cuadrado). Para $k\in\mathbb N$, la **distribución chi-cuadrado** (*chi-squared distribution*) con $k$ grados de libertad es $\chi^2_k=\text{Gamma}(k/2,\,1/2)$:

$$
f(x)=\frac{1}{2^{k/2}\Gamma(k/2)}\,x^{k/2-1}e^{-x/2},\qquad x>0.\tag{9.7}
$$

Por el [Proposición 9.12](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-mom), $E=k$ y $\operatorname{Var}=2k$; por el [Teorema 9.13](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-suma-gammas), $\chi^2_m+\chi^2_n=\chi^2_{m+n}$ si son independientes. Con $k=2$ es $\text{Exp}(1/2)$. Por qué se llama así, como suma de cuadrados de normales, se deduce en el [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html).

### Práctica (en la terminal): Suma de exponenciales contra la gamma, en un gráfico Q-Q

Vas a simular sumas de $k$ exponenciales independientes y comparar sus cuantiles con los de la gamma. Un **gráfico Q-Q** (*quantile-quantile plot*) pone los cuantiles simulados frente a los teóricos: si el modelo es el correcto, los puntos caen sobre la diagonal. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `suma_exponenciales.py` y ejecútalo con `python suma_exponenciales.py`.

```
"""La suma de k exponenciales independientes de tasa lam es una gamma(k, lam): cuantiles simulados frente a teóricos (Q-Q).

Uso: python suma_exponenciales.py
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
lam = 1 / 750          # tasa: una exponencial de media 750 dólares
k = 2                  # cuántas exponenciales se suman
n = 10_000             # cuántas sumas se simulan

# numpy y scipy usan la escala (scale = 1/lam), no la tasa
sumas = rng.exponential(scale=1 / lam, size=(n, k)).sum(axis=1)
p = (np.arange(1, n + 1) - 0.5) / n                       # probabilidades de los cuantiles
simulados = np.sort(sumas)

print(f"media simulada {sumas.mean():8.1f}   teórica {k / lam:8.1f}")
print(f"varianza simulada {sumas.var():11.0f}   teórica {k / lam**2:11.0f}")
print(" prob   simulado   gamma(k)   gamma(k+1)")
for q in (0.10, 0.50, 0.90, 0.95, 0.99):
    i = int(q * n) - 1
    print(f" {q:4.2f}  {simulados[i]:9.1f}  {stats.gamma(k, scale=1 / lam).ppf(q):9.1f}"
          f"  {stats.gamma(k + 1, scale=1 / lam).ppf(q):9.1f}")

fig, ejes = plt.subplots(1, 2, figsize=(10, 4.5))
for ax, kt in zip(ejes, (k, k + 1)):
    teoricos = stats.gamma(kt, scale=1 / lam).ppf(p)
    ax.plot(teoricos, simulados, ".", ms=2)
    tope = max(teoricos[-1], simulados[-1])
    ax.plot([0, tope], [0, tope], "k--", lw=1)
    ax.set_xlabel(f"cuantiles teóricos de gamma({kt}, 1/750)")
    ax.set_ylabel(f"cuantiles de la suma de {k} exponenciales")
    ax.set_title("forma correcta" if kt == k else "forma equivocada: se curva")
plt.tight_layout()
plt.savefig("suma_exponenciales.png", dpi=120)
plt.show()
```

2. Mira la salida y la figura `suma_exponenciales.png`. En esta máquina, la salida fue:

```
media simulada   1508.2   teórica   1500.0
varianza simulada     1124028   teórica     1125000
 prob   simulado   gamma(k)   gamma(k+1)
 0.10      415.9      398.9      826.5
 0.50     1260.1     1258.8     2005.5
 0.90     2944.0     2917.3     3991.7
 0.95     3573.3     3557.9     4721.8
 0.99     4920.3     4978.8     6304.5
```

3. Cambia `k = 2` por `k = 5` y vuelve a correrlo.

**Qué observar:** con la forma correcta, los cuantiles simulados siguen a los de $\text{Gamma}(2,1/750)$ y los puntos del panel izquierdo caen sobre la diagonal, salvo unos pocos en la cola, donde hay pocos datos. Con la forma equivocada, $\text{Gamma}(3,1/750)$, los puntos se curvan por debajo: la suma de dos exponenciales es más chica que la de tres. Con $k=5$ la nube sigue sobre la recta y la forma de la gamma se acerca a una campana. La mediana de la suma de dos, $1258{,}8$, es la del monto de un reclamo de la última sección.

## Beta: proporciones en [0, 1]

> **Imagínalo así.** La fracción de pólizas que reclamarán este año no se conoce, pero no es cualquier número: vive entre 0 y 1, quizá cerca de 0,15, quizá con más dudas hacia arriba. La beta es la familia flexible para describir una cantidad así, encerrada en un intervalo.

**Definición 9.15** (distribución beta). Sean $\alpha,\beta>0$. La **función beta** (*beta function*) es $B(\alpha,\beta)=\int_0^1x^{\alpha-1}(1-x)^{\beta-1}dx$, y $X$ tiene **distribución beta** (*beta distribution*), $X\sim\text{Beta}(\alpha,\beta)$, si

$$
f_X(x)=\frac{x^{\alpha-1}(1-x)^{\beta-1}}{B(\alpha,\beta)}\,\mathbf 1_{(0,1)}(x).\tag{9.8}
$$

**Teorema 9.16** (la beta con la gamma). $B(\alpha,\beta)=\dfrac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)}$.

La idea: el producto $\Gamma(\alpha)\Gamma(\beta)$ es una integral doble en el cuadrante; en coordenadas «total y proporción», $u=x+y$ y $v=x/(x+y)$, se separa en una gamma por una beta.

**Demostración · [Teorema 9.16](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-beta-gamma).** Por el teorema de Tonelli (el integrando es no negativo; ver [Teoría de la medida](https://aaramirez.github.io/medida/10-medida-producto.html)),

$$
\Gamma(\alpha)\Gamma(\beta)=\int_0^\infty\!\!\int_0^\infty x^{\alpha-1}y^{\beta-1}e^{-(x+y)}\,dx\,dy.
$$

El cambio $x=uv$, $y=u(1-v)$, con $u>0$ y $0<v<1$, es una biyección diferenciable del cuadrante abierto en la franja $(0,\infty)\times(0,1)$, con jacobiano $\left|\det\begin{pmatrix}v&u\\1-v&-u\end{pmatrix}\right|=u$ ([Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)). Entonces

$$
\Gamma(\alpha)\Gamma(\beta)=\int_0^\infty\!\!\int_0^1(uv)^{\alpha-1}\big(u(1-v)\big)^{\beta-1}e^{-u}\,u\,dv\,du=\int_0^\infty u^{\alpha+\beta-1}e^{-u}du\int_0^1v^{\alpha-1}(1-v)^{\beta-1}dv,
$$

que es $\Gamma(\alpha+\beta)\,B(\alpha,\beta)$. $\blacksquare$

∎

La misma cuenta dice algo más, que el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) formaliza: si $X\sim\text{Gamma}(\alpha,1)$ e $Y\sim\text{Gamma}(\beta,1)$ son independientes, la proporción $X/(X+Y)$ es $\text{Beta}(\alpha,\beta)$, y es independiente del total $X+Y$.

**Proposición 9.17** (momentos de la beta). Si $X\sim\text{Beta}(\alpha,\beta)$: $E(X^r)=\dfrac{B(\alpha+r,\beta)}{B(\alpha,\beta)}$, $E(X)=\dfrac{\alpha}{\alpha+\beta}$ y $\operatorname{Var}(X)=\dfrac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$.

La demostración es el ejercicio 9.4. La forma depende de si cada parámetro es mayor o menor que 1: con $\alpha=\beta=1$ es la uniforme; con los dos mayores que 1, una campana con moda $\frac{\alpha-1}{\alpha+\beta-2}$; con los dos menores que 1, una U que se dispara en los extremos; y si uno es menor o igual que 1 y el otro no, una J, monótona.

*Diagrama: **Las cuatro formas de la beta.** Cuatro paneles: $\text{Beta}(0{,}5;\,0{,}5)$, una U; $\text{Beta}(2,5)$, una campana asimétrica con la moda en $0{,}2$; $\text{Beta}(1,3)$, una J que baja desde 3 en el origen; y $\text{Beta}(1,1)$, plana. Bajo cada panel, la regla: los dos parámetros menores que 1, los dos mayores, uno a cada lado del 1, los dos iguales a 1.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-5))

> **Laboratorio interactivo: Predice la beta: mueve α y β, apuesta la forma (U, campana, J o plana) y luego mírala**
>
> Elige $\alpha$ y $\beta$ (o pide unos al azar), apuesta la forma con los botones y pulsa «Mostrar». La página dibuja la densidad, dice si acertaste y lleva la cuenta. La lectura da la media, la moda si la hay y la regla que decide la forma.
>
> Tu apuesta:
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-5

**Ejemplo 9.18** (una creencia sobre una proporción). Una analista que cree que la fracción de pólizas con reclamo ronda el 20 % puede describir su duda con $\text{Beta}(2,5)$: moda $0{,}2$, media $2/7=0{,}2857$ y desviación $\sqrt{0{,}02551}=0{,}1597$. La beta es la distribución a priori natural de una proporción; cómo se actualiza con datos es tema de [Estadística bayesiana](https://aaramirez.github.io/mate-estadistica-bayesiana/temario.html).

## La normal: la integral de Gauss, estandarizar y la tabla

> **Imagínalo así.** El error al pesar un paquete en una balanza suma muchas causas pequeñas: una corriente de aire, la temperatura, cómo se apoyó. Ninguna domina, y entre todas dibujan una campana. El teorema central del límite del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) dice por qué; aquí se arma la campana y se prueba que su área vale 1.

**Teorema 9.19** (integral de Gauss)

$$
\int_{-\infty}^{\infty}e^{-x^2}\,dx=\sqrt\pi,\qquad\text{y por lo tanto}\qquad\int_{-\infty}^{\infty}e^{-x^2/2}\,dx=\sqrt{2\pi}.\tag{9.9}
$$

La idea: el cuadrado de la integral es una integral doble de $e^{-(x^2+y^2)}$, que no depende del ángulo. En un disco se calcula en polares, y el cuadrado queda atrapado entre dos discos.

**Demostración · [Teorema 9.19](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gauss).** La integral converge, porque $e^{-x^2}\le e^{1-2|x|}$. Sea $I_R=\int_{-R}^Re^{-x^2}dx$. Por Fubini en el cuadrado $Q_R=[-R,R]^2$,

$$
I_R^2=\iint_{Q_R}e^{-(x^2+y^2)}\,dx\,dy.
$$

Sea $D_r$ el disco de radio $r$ centrado en el origen. En polares, con jacobiano $r$ ([Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)), $\iint_{D_r}e^{-(x^2+y^2)}dx\,dy=\int_0^{2\pi}\!\!\int_0^re^{-\rho^2}\rho\,d\rho\,d\theta=\pi\big(1-e^{-r^2}\big)$. Como $D_R\subseteq Q_R\subseteq D_{R\sqrt2}$ y el integrando es positivo,

$$
\pi\big(1-e^{-R^2}\big)\le I_R^2\le\pi\big(1-e^{-2R^2}\big).
$$

Las dos cotas tienden a $\pi$ cuando $R\to\infty$, así que $I_R^2\to\pi$ e $\int_{-\infty}^\infty e^{-x^2}dx=\lim_RI_R=\sqrt\pi$. Con $x=u/\sqrt2$ sale la segunda forma. $\blacksquare$

∎

*Diagrama: **El cuadrado entre dos discos.** El cuadrado $Q_R$ de lado $2R$, sombreado según la altura de $e^{-(x^2+y^2)}$, más oscuro en el centro; el disco inscrito $D_R$ en verde y el circunscrito $D_{R\sqrt2}$ en naranja. A la derecha, la cadena de desigualdades $\pi(1-e^{-R^2})\le I_R^2\le\pi(1-e^{-2R^2})$ y su límite, $\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-6))

> **Laboratorio interactivo: La integral de Gauss: mira la demostración con coordenadas polares animada, del cuadrado al disco, hasta el valor √π**
>
> Recorre los pasos con «Siguiente» y mueve $R$, o pulsa «Animar» para que crezca solo. La figura de la izquierda dibuja el integrando, el cuadrado y los dos discos (en el paso de las polares, los anillos de área $2\pi\rho\,d\rho$); la de la derecha, las dos cotas y $I_R^2$ en función de $R$. La lectura da los tres valores y la raíz de $I_R^2$ frente a $\sqrt\pi=1{,}7725$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-4

**Corolario 9.20** (Γ(1/2)). $\Gamma\big(\tfrac12\big)=\sqrt\pi$.

**Demostración · [Corolario 9.20](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-medio).** Con $x=u^2$, $dx=2u\,du$: $\Gamma(\frac12)=\int_0^\infty x^{-1/2}e^{-x}dx=\int_0^\infty\frac{1}{u}e^{-u^2}2u\,du=2\int_0^\infty e^{-u^2}du=\sqrt\pi$, por la simetría del integrando de [(9.9)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-gauss). $\blacksquare$

∎

**Definición 9.21** (normal). Sean $\mu\in\mathbb R$ y $\sigma^2>0$. $X$ tiene **distribución normal** (*normal distribution*) o gaussiana, $X\sim N(\mu,\sigma^2)$, si

$$
f_X(x)=\frac{1}{\sigma\sqrt{2\pi}}\exp\!\Big(-\frac{(x-\mu)^2}{2\sigma^2}\Big),\qquad x\in\mathbb R.\tag{9.10}
$$

La **normal estándar** (*standard normal*) es $N(0,1)$, con densidad $\varphi(z)=e^{-z^2/2}/\sqrt{2\pi}$ y función de distribución $\Phi(z)=\int_{-\infty}^z\varphi(u)\,du$.

Por el [Teorema 9.19](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gauss), la densidad integra 1. El segundo parámetro es la **varianza**, no la desviación: en SciPy, en cambio, `norm(loc=μ, scale=σ)` y en R `pnorm(x, mean = μ, sd = σ)` piden la desviación.

**Proposición 9.22** (estandarizar y momentos). (a) $X\sim N(\mu,\sigma^2)$ si y solo si $Z=(X-\mu)/\sigma\sim N(0,1)$; en general, $aX+b\sim N(a\mu+b,a^2\sigma^2)$ para $a\ne0$. (b) $E(X)=\mu$, $\operatorname{Var}(X)=\sigma^2$ y $M_X(t)=\exp\big(\mu t+\tfrac12\sigma^2t^2\big)$ para todo $t$. (c) $\Phi(-z)=1-\Phi(z)$, y $F_X(x)=\Phi\big(\frac{x-\mu}{\sigma}\big)$.

**Demostración · [Proposición 9.22](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-normal-props).** (a) Por el cambio de variable para $g$ monótona del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html), $Y=aX+b$ tiene densidad $\frac1{|a|}f_X\big(\frac{y-b}{a}\big)$, que es [(9.10)](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#eq:prob09-normal) con media $a\mu+b$ y desviación $|a|\sigma$. Con $a=1/\sigma$ y $b=-\mu/\sigma$ sale $Z$, y la recíproca es $X=\mu+\sigma Z$. (b) Para $Z$, completando el cuadrado, $tz-\frac{z^2}2=\frac{t^2}2-\frac{(z-t)^2}2$, así que $M_Z(t)=e^{t^2/2}\int\varphi(z-t)\,dz=e^{t^2/2}$. Entonces $M_X(t)=E(e^{t(\mu+\sigma Z)})=e^{\mu t}M_Z(\sigma t)$. Derivando en $0$: $M_Z'(0)=0$ y $M_Z''(0)=1$, así que $E(Z)=0$ y $\operatorname{Var}(Z)=1$, y por linealidad $E(X)=\mu$ y $\operatorname{Var}(X)=\sigma^2$. (c) $\varphi$ es par, y $F_X(x)=P(Z\le\frac{x-\mu}\sigma)$. $\blacksquare$

∎

$\Phi$ no tiene una fórmula con funciones elementales: se calcula con la **función de error** (*error function*), $\Phi(z)=\frac12\big(1+\operatorname{erf}(z/\sqrt2)\big)$, que las bibliotecas evalúan con aproximaciones racionales. Antes de las computadoras se usaba una tabla; estas son las filas que más se consultan:

| $z$ | 1 | 1,645 | 1,96 | 2 | 2,326 | 2,576 | 3 |
|---|---|---|---|---|---|---|---|
| $\Phi(z)$ | 0,8413 | 0,9500 | 0,9750 | 0,9772 | 0,9900 | 0,9950 | 0,9987 |

Con (c), $P(|X-\mu|\le k\sigma)=2\Phi(k)-1$: $0{,}6827$, $0{,}9545$ y $0{,}9973$ para $k=1,2,3$, la regla del 68-95-99,7.

*Diagrama: **Estandarizar: dos reglas para la misma campana.** Una densidad normal con las franjas $|z|\le1$ y $|z|\le2$ sombreadas, rotuladas con $68{,}27\,\%$ y $95{,}45\,\%$. Debajo, dos escalas alineadas: la de $x$, con $\mu-2\sigma,\dots,\mu+2\sigma$, y la de $z$, con $-2,\dots,2$, unidas por $z=(x-\mu)/\sigma$. Toda pregunta sobre $N(\mu,\sigma^2)$ se traduce a la escala de $z$ y se responde con $\Phi$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-7))

**Ejemplo 9.23** (la tabla en una cuenta). Si $X\sim N(1500,\,1060{,}66^2)$, $P(X>3000)=1-\Phi\big(\frac{3000-1500}{1060{,}66}\big)=1-\Phi(1{,}4142)=0{,}0786$. En la última sección se ve que esta normal, con la media y la varianza del monto de un reclamo, se equivoca en la cola.

## Cauchy: una densidad sin media

> **Imagínalo así.** Un faro gira en una isla a un kilómetro de una costa recta y, en un instante al azar, su haz toca la costa. Casi siempre lo hace cerca, pero cuando el haz va casi paralelo a la orilla el punto se va lejísimos. Esos puntos lejanos son tan frecuentes que el promedio de muchos no se asienta nunca.

**Definición 9.24** (Cauchy). Sean $x_0\in\mathbb R$ y $\gamma>0$. $X\sim\text{Cauchy}(x_0,\gamma)$ si

$$
f_X(x)=\frac{1}{\pi\gamma\Big(1+\big(\frac{x-x_0}{\gamma}\big)^2\Big)},\qquad F_X(x)=\frac12+\frac1\pi\arctan\frac{x-x_0}{\gamma}.\tag{9.11}
$$

$x_0$ es la mediana y $x_0\pm\gamma$ son los cuartiles. El faro es la $\text{Cauchy}(0,1)$: si el ángulo $\Theta$ del haz es $U(-\pi/2,\pi/2)$, el punto es $X=\tan\Theta$ y $P(X\le x)=P(\Theta\le\arctan x)=\frac{\arctan x+\pi/2}{\pi}$.

**Proposición 9.25** (la Cauchy no tiene media). Si $X\sim\text{Cauchy}(0,1)$, entonces $E|X|=\infty$: la esperanza de $X$ no existe.

**Demostración · [Proposición 9.25](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-cauchy-sin-media).** $E|X|=2\int_0^\infty\frac{x}{\pi(1+x^2)}dx=\lim_{M\to\infty}\frac{\ln(1+M^2)}{\pi}=\infty$. Por la definición del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html), $E(X)$ existe solo si $E|X|<\infty$. $\blacksquare$

∎

No sirve decir que la media es 0 «por simetría»: $\int_{-M}^{M}\frac{x\,dx}{\pi(1+x^2)}=0$, pero $\int_{-M}^{2M}\frac{x\,dx}{\pi(1+x^2)}=\frac{1}{2\pi}\ln\frac{1+4M^2}{1+M^2}\to\frac{\ln2}{\pi}$: el valor depende de cómo se agranden los extremos, y una esperanza no puede depender de eso.

**Teorema 9.26** (el promedio de Cauchy). Si $X_1,\dots,X_n$ son independientes y $\text{Cauchy}(0,1)$, el promedio $\bar X_n=\frac1n\sum_iX_i$ también es $\text{Cauchy}(0,1)$, para todo $n$.

Se demuestra con la función característica, $\varphi_X(t)=e^{-|t|}$, o con la convolución del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html); la característica se estudia en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html). La consecuencia es fuerte: promediar mil datos de Cauchy no da más precisión que mirar uno. La ley de los grandes números del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) pide media finita, y aquí falta.

*Diagrama: **Colas pesadas.** La densidad de $\text{Cauchy}(0,1)$, en naranja, y la de $N(0,1)$, en azul, entre $-6$ y $6$. En el centro la normal es más alta; desde $|x|=3$ hacia afuera, la Cauchy queda muy por encima. Las colas $|x|>3$ de la Cauchy, sombreadas, suman $0{,}2048$; las de la normal, $0{,}0027$. Más allá de $|x|>10$, la Cauchy todavía conserva $0{,}0635$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-8))

> **Laboratorio interactivo: Promedios de Cauchy: sube el número de datos y mira cómo el promedio no se estabiliza nunca**
>
> Mueve $n$ (en escala logarítmica, hasta 100 000) y pulsa «Otra semilla» para repetir el experimento con otros datos. La gráfica dibuja el promedio acumulado $\bar X_m$, para $m\le n$, de datos $\text{Cauchy}(0,1)$ en naranja y $N(0,1)$ en azul. La lectura da los dos promedios, el dato más grande en valor absoluto y la semilla.
>
> El eje horizontal va en escala logarítmica: cada marca multiplica por 10 la cantidad de datos. Los saltos del promedio de Cauchy los provoca un solo dato enorme.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-2

## El mapa de las relaciones entre distribuciones

Los modelos de este capítulo y del anterior no son una lista: forman una red. Cada flecha del mapa es una de cuatro relaciones. Un **caso particular** fija parámetros: $\text{Exp}(\lambda)=\text{Gamma}(1,\lambda)$, $\chi^2_k=\text{Gamma}(k/2,1/2)$, $U(0,1)=\text{Beta}(1,1)$. Una **suma** de independientes: exponenciales dan gamma ([Teorema 9.13](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-suma-gammas)), normales dan normal ([cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html)). Una **transformación** de una o varias variables: $-\ln(U)/\lambda\sim\text{Exp}(\lambda)$ ([cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html)), $X/(X+Y)$ con gammas da una beta, $(X-\mu)/\sigma$ da la estándar, $\tan\Theta$ y el cociente de dos normales independientes dan una Cauchy. Un **límite** en un parámetro: la geométrica reescalada tiende a la exponencial (ejercicio 9.7), y la binomial, la Poisson y la gamma estandarizadas tienden a la normal ([cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html)).

*Diagrama: **El mapa de las distribuciones.** Once nodos en tres filas, los discretos con borde punteado: geométrica, exponencial, gamma y chi-cuadrado arriba; uniforme, beta y normal estándar en el medio; binomial, Poisson, normal y Cauchy abajo. Las flechas llevan el color de su tipo: verde para los casos particulares (beta a uniforme, gamma a chi-cuadrado), azul para las sumas (exponencial a gamma, cuadrados de normales a chi-cuadrado), naranja para las transformaciones ($-\ln U/\lambda$, $X/(X+Y)$, estandarizar, $Z_1/Z_2$) y negro punteado para los límites (geométrica a exponencial, binomial a Poisson, binomial, Poisson y gamma a normal).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-9))

**Proposición 9.27** (la gamma y la Poisson se cuentan entre sí). Si $T\sim\text{Gamma}(k,\lambda)$ con $k\in\mathbb N$, entonces para $t>0$

$$
P(T>t)=\sum_{j=0}^{k-1}e^{-\lambda t}\frac{(\lambda t)^j}{j!}=P\big(N\le k-1\big),\qquad N\sim\text{Poi}(\lambda t).\tag{9.12}
$$

La lectura: esperar más de $t$ a la $k$-ésima llegada es lo mismo que contar menos de $k$ llegadas hasta $t$. La demostración, por inducción con integración por partes, es el ejercicio 9.6, y el proceso de Poisson que la explica es de [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/temario.html).

> **Laboratorio interactivo: El mapa de las distribuciones: haz clic en una flecha entre dos modelos (suma, límite o caso particular) y mira la relación simulada**
>
> Haz clic en una flecha del mapa (o elígela en la lista) y mueve su parámetro: $k$ en las sumas, $a$ en la beta, $p$ en la geométrica, $\alpha$ en el límite de la gamma. Abajo, 20 000 valores simulados con semilla se dibujan en un histograma sobre la densidad de llegada. La lectura da la media simulada frente a la teórica y la distancia máxima entre la función de distribución empírica y la teórica.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-6

> **Laboratorio interactivo: El explorador de densidades: elige una distribución, mueve sus parámetros y mira la densidad, la distribución y los cuantiles**
>
> Elige un modelo y mueve sus dos parámetros y la probabilidad $u$. Arriba, la densidad con el área $u$ sombreada hasta el cuantil $F^{-1}(u)$ y, si lo pides, un histograma de 10 000 valores simulados con semilla; abajo, la función de distribución con el punto $(F^{-1}(u),u)$. La lectura da la media, la varianza (o que no existen, en la Cauchy), el cuantil y la media simulada.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-lab-1

## El hilo del curso: el monto de un reclamo como gamma

**Observación 9.28** (La cartera). La cartera de 200 pólizas de auto ya tiene el suceso «la póliza tiene siniestro en el mes» ([cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html)), las 30 pólizas con siniestro el año pasado ([cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html)) y el número de siniestros del mes, $N\sim\text{Bin}(200;0{,}02)$ ([cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html)). Le falta el tamaño de cada reclamo. El monto $X$ de un reclamo, en dólares, es $\text{Gamma}(2,\,1/750)$: forma 2, tasa $1/750$, escala 750. El [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html) ya lo usó para el pago con deducible; aquí se justifica.

¿Por qué una gamma? Un monto es positivo y asimétrico: muchos reclamos chicos y pocos grandes. La gamma tiene esa forma, y su forma 2 tiene una lectura concreta: es la suma de dos exponenciales independientes de media 750, como si cada reclamo sumara dos partidas, la reparación y la mano de obra, cada una sin memoria. La exponencial sola, con la moda en cero, daría demasiados reclamos minúsculos.

Con [Proposición 9.27](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-poisson-gamma) y $k=2$, la cola tiene fórmula cerrada: $P(X>x)=e^{-x/750}\big(1+\frac{x}{750}\big)$.

**Ejemplo 9.29** (el monto de un reclamo). Por el [Proposición 9.12](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-mom): $E(X)=2\cdot750=1500$, $\operatorname{Var}(X)=2\cdot750^2=1\,125\,000$ y $\sigma_X=1060{,}66$; la moda es $750$. La probabilidad de un reclamo de más de 3000 dólares es $P(X>3000)=e^{-4}(1+4)=0{,}0916$, y la de uno de 500 o menos, la del átomo del pago con deducible, $1-e^{-2/3}\big(1+\frac23\big)=0{,}1443$. Los cuantiles no tienen fórmula: la mediana resuelve $e^{-m/750}(1+m/750)=\frac12$, y numéricamente vale $1258{,}8$; el cuantil 95 % es $3557{,}9$ y el 99 %, $4978{,}8$. En SciPy: `stats.gamma(2, scale=750).ppf([0.5, 0.95, 0.99])`.

*Diagrama: **El monto de un reclamo.** La densidad de $\text{Gamma}(2,1/750)$ entre 0 y 6000 dólares, con marcas verticales en la moda (750), la mediana (1258,8), la media (1500), el cuantil 95 % (3557,9) y el cuantil 99 % (4978,8). La cola desde 3000 está sombreada y rotulada con $0{,}0916$. La moda, la mediana y la media quedan en ese orden, como en toda densidad con cola larga a la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#09-diagrama-10))

La forma importa en la cola. Con la misma media de 1500, una exponencial daría $P(X>3000)=e^{-2}=0{,}1353$ y un cuantil 95 % de $4493{,}6$: más reclamos grandes. Una normal con la misma media y varianza daría $0{,}0786$, menos, y además le asignaría probabilidad a los montos negativos. Las tres coinciden en la media y discrepan justo donde se juega la reserva de la aseguradora. El [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) suma los montos del mes para obtener el total de la cartera.

> **En la práctica.** **Los modelos continuos en el software.** Cada modelo de este capítulo está en `scipy.stats` (`uniform`, `expon`, `gamma`, `chi2`, `beta`, `norm`, `cauchy`) con los mismos métodos: `pdf`, `cdf`, `ppf` (el cuantil), `sf` (la cola), `rvs` y `stats`; todos aceptan `loc` y `scale`, por eso la tasa entra como `scale = 1/λ`. `numpy.random.Generator` los simula (`exponential`, `gamma`, `beta`, `standard_normal`, `standard_cauchy`); R los llama `dgamma`, `pgamma`, `qgamma`, `rgamma`, y la calculadora de probabilidad de GeoGebra los dibuja sin instalar nada. En seguros, la gamma es el modelo de severidad de los **modelos lineales generalizados** (*generalized linear models*, GLM) con que se tarifica (familia `Gamma` en statsmodels). En centros de llamadas, la Erlang y la exponencial dimensionan turnos. La beta es la distribución de una tasa de conversión en las pruebas A/B bayesianas, y la Cauchy, con el nombre de perfil de Lorentz, describe el ancho de las líneas de un espectro. En Lean, mathlib tiene `Real.Gamma`, `Real.Gamma_one_half_eq` e `integral_gaussian`.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Si $X\sim U(0,10)$, calcula $E(X)$, $\operatorname{Var}(X)$ y $P(X>7\mid X>4)$.

**Pista.** Usa el [Proposición 9.2](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-unif-props), también para la condicional.

**Solución.** $E(X)=5$, $\operatorname{Var}(X)=100/12=8{,}33$. Condicionada a $X>4$, $X\sim U(4,10)$, así que $P(X>7\mid X>4)=3/6=0{,}5$, distinto de $P(X>3)=0{,}7$: la uniforme sí tiene memoria.

**Ejercicio 9.2** ★☆☆. Con la cartera, calcula la probabilidad de que un reclamo cueste entre 1000 y 2000 dólares.

**Pista.** $F_X(x)=1-e^{-x/750}(1+x/750)$.

**Solución.** $F_X(2000)=1-e^{-8/3}\cdot\frac{11}{3}=0{,}7451$ y $F_X(1000)=1-e^{-4/3}\cdot\frac73=0{,}3849$. La probabilidad es $0{,}3603$.

**Ejercicio 9.3** ★★☆. Sea $X>0$ con densidad continua y tasa de falla $h(t)=f_X(t)/(1-F_X(t))$. Demuestra que $P(X>t)=\exp\big(-\int_0^th(u)\,du\big)$ y deduce que $h$ es constante si y solo si $X$ es exponencial.

**Pista.** $h(t)=-\frac{d}{dt}\ln\big(1-F_X(t)\big)$.

**Solución.** Con $G=1-F_X$, $G'=-f_X$, así que $(\ln G)'=-h$. Integrando de $0$ a $t$ con $G(0)=1$: $\ln G(t)=-\int_0^th$. Si $h\equiv\lambda$, $G(t)=e^{-\lambda t}$; si $X\sim\text{Exp}(\lambda)$, $h=\lambda e^{-\lambda t}/e^{-\lambda t}=\lambda$.

**Ejercicio 9.4** ★★☆. Demuestra el [Proposición 9.17](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-beta-mom).

**Pista.** Escribe $E(X^r)$ como un cociente de funciones beta y usa el [Teorema 9.16](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-beta-gamma) con $\Gamma(\alpha+1)=\alpha\Gamma(\alpha)$.

**Solución.** $E(X^r)=\frac1{B(\alpha,\beta)}\int_0^1x^{\alpha+r-1}(1-x)^{\beta-1}dx=\frac{B(\alpha+r,\beta)}{B(\alpha,\beta)}=\frac{\Gamma(\alpha+r)\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\alpha+\beta+r)}$. Con $r=1$: $\frac{\alpha}{\alpha+\beta}$. Con $r=2$: $\frac{\alpha(\alpha+1)}{(\alpha+\beta)(\alpha+\beta+1)}$, y restando $\frac{\alpha^2}{(\alpha+\beta)^2}$ queda $\frac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$.

**Ejercicio 9.5** ★★☆. Sea $X\sim N(\mu,\sigma^2)$. Demuestra que $P(|X-\mu|\le z\sigma)=2\Phi(z)-1$ y encuentra $c$ con $P(X>\mu+c\sigma)=0{,}05$.

**Pista.** Estandariza y usa $\Phi(-z)=1-\Phi(z)$.

**Solución.** $P(|Z|\le z)=\Phi(z)-\Phi(-z)=2\Phi(z)-1$. $P(Z>c)=0{,}05$ pide $\Phi(c)=0{,}95$: $c=1{,}645$.

**Ejercicio 9.6** ★★★. Demuestra la [Proposición 9.27](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-poisson-gamma).

**Pista.** Inducción en $k$. Integra por partes $\int_t^\infty\frac{\lambda^{k+1}x^ke^{-\lambda x}}{k!}dx$ con $u=x^k$.

**Solución.** Para $k=1$, $P(T>t)=e^{-\lambda t}$. Si vale para $k$, por partes, $\int_t^\infty\frac{\lambda^{k+1}x^k}{k!}e^{-\lambda x}dx=\Big[-\frac{\lambda^kx^k}{k!}e^{-\lambda x}\Big]_t^\infty+\int_t^\infty\frac{\lambda^kx^{k-1}}{(k-1)!}e^{-\lambda x}dx=e^{-\lambda t}\frac{(\lambda t)^k}{k!}+\sum_{j=0}^{k-1}e^{-\lambda t}\frac{(\lambda t)^j}{j!}$.

**Ejercicio 9.7** ★★★. Sea $T_p\sim\text{Geo}(p)$, el número de ensayos hasta el primer éxito. Demuestra que $P(pT_p>t)\to e^{-t}$ para todo $t>0$ cuando $p\to0$: la geométrica reescalada tiende a $\text{Exp}(1)$.

**Pista.** $P(T_p>n)=(1-p)^n$, y $pT_p>t$ equivale a $T_p>\lfloor t/p\rfloor$.

**Solución.** $P(pT_p>t)=(1-p)^{\lfloor t/p\rfloor}=\exp\big(\lfloor t/p\rfloor\ln(1-p)\big)$. Como $t/p-1<\lfloor t/p\rfloor\le t/p$ y $\ln(1-p)=-p+O(p^2)$, el exponente tiende a $-t$.

**Ejercicio 9.8** ★★☆. Demuestra que si $X\sim\text{Cauchy}(0,1)$, entonces $1/X\sim\text{Cauchy}(0,1)$.

**Pista.** Con el faro: si $X=\tan\Theta$, entonces $1/X=\tan(\pi/2-\Theta)$.

**Solución.** Si $\Theta\sim U(-\pi/2,\pi/2)$, $1/\tan\Theta=\tan\Theta'$ con $\Theta'=\pi/2-\Theta$ si $\Theta>0$ y $\Theta'=-\pi/2-\Theta$ si $\Theta<0$. $\Theta'$ es otra vez uniforme en $(-\pi/2,\pi/2)$ (cada mitad va a una mitad, preservando longitudes), así que $1/X$ es Cauchy.

**Ejercicio 9.9** ★★☆. Calcula la mediana del monto de un reclamo con el método de Newton, empezando en $m_0=1500$.

**Pista.** Con $u=m/750$, resuelve $g(u)=e^{-u}(1+u)-\frac12=0$; $g'(u)=-ue^{-u}$.

**Solución.** $u_0=2$: $g=-0{,}0940$, $g'=-0{,}2707$, $u_1=1{,}65274$; $u_2=1{,}67822$; $u_3=1{,}67835$, que ya no cambia en cinco decimales. La mediana es $750\cdot1{,}67835=1258{,}8$.

**Ejercicio 9.10** ★☆☆. Con el [Proposición 9.12](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html#prob09-gamma-mom), calcula la media, la varianza y la moda de $\chi^2_k$.

**Pista.** $\alpha=k/2$, $\lambda=1/2$.

**Solución.** $E=\frac{k/2}{1/2}=k$, $\operatorname{Var}=\frac{k/2}{1/4}=2k$ y, para $k\ge3$, moda $\frac{k/2-1}{1/2}=k-2$; para $k=1,2$ la densidad decrece desde el origen.

## Con la IA

### Prompt para la IA: Elige el modelo conmigo

```
Descríbeme una magnitud continua de la vida real (un tiempo de espera, un monto, una proporción, un error de medición) y pídeme que elija entre uniforme, exponencial, gamma, beta, normal y Cauchy. Después de mi respuesta, pregúntame qué mecanismo justifica la elección y qué propiedad la descartaría, sin darme la respuesta hasta que la intente.
```

### Prompt para la IA: Revisa mi demostración de la falta de memoria

```
Te voy a pasar mi demostración de que la única variable continua sin memoria es la exponencial. Revisa que use la continuidad por la derecha donde hace falta, que descarte $G(1)=0$ y $G(1)=1$, y que pase bien de los racionales a los reales. Señala el primer paso que falte, sin escribir la demostración completa.
```

## La idea clave

La uniforme reparte por longitud; la exponencial es la única espera sin memoria, y la falta de memoria la caracteriza; la gamma suma exponenciales, se normaliza con la función $\Gamma$ y contiene a la chi-cuadrado; la beta describe proporciones y se escribe con gammas; la normal se normaliza con la integral de Gauss y se estandariza para usar $\Phi$; la Cauchy tiene colas tan pesadas que no tiene media, y su promedio no se estabiliza. El monto de un reclamo de la cartera es $\text{Gamma}(2,1/750)$, con media 1500 y una cola que ni la exponencial ni la normal reproducen. **Los modelos continuos forman una familia: la exponencial suma gammas, la gamma da la chi-cuadrado y la normal está en el centro.**

## Pruébate

### Pruébate

- **¿Cuál es la única distribución continua sin memoria?**
  Respuesta: La exponencial; en los enteros positivos, la geométrica.
- **¿Qué gamma es la chi-cuadrado con $k$ grados de libertad?**
  Respuesta: $\text{Gamma}(k/2,\,1/2)$.
- **¿Cuánto vale $\Gamma(5)$ y cuánto $\Gamma(1/2)$?**
  Respuesta: $4!=24$ y $\sqrt\pi$.
- **¿Qué forma tiene $\text{Beta}(0{,}5;\,0{,}5)$?**
  Respuesta: Una U: los dos parámetros son menores que 1.
- **¿Por qué el promedio de datos Cauchy no se estabiliza?**
  Respuesta: Porque la Cauchy no tiene media y el promedio de $n$ datos independientes vuelve a ser $\text{Cauchy}(0,1)$.
- **¿Cuál es la probabilidad de que un reclamo de la cartera pase de 3000 dólares?**
  Respuesta: $e^{-4}\cdot5=0{,}0916$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distribución de Weibull y por qué se usa en confiabilidad cuando la tasa de falla no es constante?
   Pista: busca «Weibull distribution hazard function reliability».
2. ¿Qué dice la fórmula de Stirling para $\Gamma(x)$ y qué tan buena es para $x$ pequeño?
   Pista: busca «Stirling approximation gamma function error».
3. ¿Qué es la distribución lognormal y por qué compite con la gamma como modelo del monto de los siniestros?
   Pista: busca «lognormal vs gamma claim severity».
4. ¿Cómo calculan las bibliotecas numéricas la función de error y la inversa de $\Phi$?
   Pista: busca «Cody rational approximation erf» y «Wichura normal quantile algorithm».
5. ¿Qué es la fórmula de Erlang C y qué supone sobre las llegadas y las duraciones de las llamadas?
   Pista: busca «Erlang C formula call center assumptions».

## Para saber más

### Para saber más

- [Exponential distribution](https://en.wikipedia.org/wiki/Exponential_distribution) · la exponencial, la falta de memoria y sus usos, en inglés
- [Gamma distribution](https://en.wikipedia.org/wiki/Gamma_distribution) · parametrizaciones con forma y tasa o escala, momentos y relaciones, en inglés
- [Gaussian integral](https://en.wikipedia.org/wiki/Gaussian_integral) · varias demostraciones de la integral de Gauss, en inglés
- [Univariate Distribution Relationships](http://www.math.wm.edu/~leemis/chart/UDR/UDR.html) · el mapa interactivo de Leemis con decenas de distribuciones y sus relaciones, en inglés
- [scipy.stats](https://docs.scipy.org/doc/scipy/reference/stats.html) · las distribuciones continuas de SciPy y sus métodos, en inglés
- [Cauchy distribution](https://en.wikipedia.org/wiki/Cauchy_distribution) · la Cauchy, su función característica y por qué no tiene media, en inglés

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

---

# Transformaciones de vectores aleatorios y convolución

*Un mes de la cartera trae un número al azar de reclamos, cada uno con un monto al azar, y a la aseguradora le importa sobre todo una cuenta: la suma. ¿Qué distribución tiene? Para responder hay que saber qué le pasa a la ley de un vector cuando se le aplica una función. En el caso discreto basta sumar la masa de las preimágenes; en el continuo, el **jacobiano** dice cuánto se estira o se encoge cada trocito del plano. De ahí salen la ley del máximo, del mínimo y del cociente, y la **convolución**, que da la ley de la suma de dos independientes y que las funciones generatrices convierten en un simple producto. El capítulo termina con el monto total del mes, una suma con un número aleatorio de sumandos y un átomo en cero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html) resolvió el problema para una sola variable: si $Y=g(X)$, la ley de $Y$ sale de la de $X$ sumando masas o, con densidad y $g$ monótona, con la fórmula $f_Y(y)=f_X(g^{-1}(y))\,|(g^{-1})'(y)|$. El [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html) armó los vectores aleatorios, con su densidad conjunta, sus marginales y la independencia como factorización. Aquí se juntan las dos cosas: un vector $X=(X_1,\dots,X_n)^\top$ entra en una función $g:\mathbb R^n\to\mathbb R^m$, y se pide la ley de $Y=g(X)$. El caso más importante, con mucho, es la suma de dos variables independientes.

## Caso discreto: sumar la masa sobre las preimágenes

> **Imagínalo así.** Una urna de bolas numeradas se vacía en cajas según una regla: la bola $(i,j)$ va a la caja $i+j$. Para saber cuánto pesa una caja, no hace falta ninguna fórmula nueva: se suman los pesos de todas las bolas que fueron a parar allí.

**Proposición 11.1** (ley de una función de un vector discreto). Sea $X$ un vector aleatorio discreto con masa $p_X$ y sea $g:\mathbb R^n\to\mathbb R^m$ una función cualquiera. Entonces $Y=g(X)$ es discreto y su masa es

$$
p_Y(y)=P(g(X)=y)=\sum_{x\,:\,g(x)=y}p_X(x).\tag{11.1}
$$

**Demostración · [Proposición 11.1](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-discreto).** $X$ toma valores en un conjunto numerable $C$ con $P(X\in C)=1$, así que $g(X)$ toma valores en el conjunto numerable $g(C)$. El suceso $\{g(X)=y\}$ es la unión disjunta de los sucesos $\{X=x\}$ con $x\in C$ y $g(x)=y$, y la aditividad numerable da [(11.1)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-preimagen). $\blacksquare$

∎

La fórmula es la misma del [cap. 6](https://aaramirez.github.io/mate-probabilidad/06-transformaciones-de-variables.html); lo nuevo es que las preimágenes de un valor suelen ser muchas y estar desparramadas por el plano, y el trabajo consiste en describirlas bien.

**Ejemplo 11.2** (suma y máximo de dos dados). Sea $(D_1,D_2)$ el resultado de dos dados equilibrados e independientes: los 36 pares tienen masa $1/36$. La suma $Z=D_1+D_2$ vale $z$ en los pares de la diagonal $i+j=z$, que son $6-|z-7|$ para $z=2,\dots,12$:

$$
p_Z(z)=\frac{6-|z-7|}{36},\qquad z=2,\dots,12.
$$

El máximo $M=\max(D_1,D_2)$ vale $m$ en los pares de la «escuadra» que tiene su vértice en $(m,m)$: los $m$ pares con $i=m$ y $j\le m$, más los $m-1$ con $j=m$ e $i<m$. Así $p_M(m)=(2m-1)/36$, y $P(M=6)=11/36\approx0{,}306$.

*Diagrama: **Las preimágenes en la cuadrícula de dos dados.** A la izquierda, los 36 resultados como puntos de una cuadrícula de $6\times6$. Las diagonales $i+j=z$ van coloreadas: cada una es la preimagen de un valor de la suma, y la del 7, la más larga, tiene seis puntos. A la derecha, la masa de la suma como barras de alto $(6-|z-7|)/36$, cada barra con el color de su diagonal. Abajo, la escuadra de vértice $(4,4)$, la preimagen de $\max=4$, con sus siete puntos.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-1))

Un caso que vuelve en todo el capítulo: si $X$ e $Y$ son independientes y toman valores enteros, la preimagen de $\{X+Y=z\}$ es la diagonal $\{(k,z-k):k\in\mathbb Z\}$, y la independencia factoriza cada término:

$$
p_{X+Y}(z)=\sum_k p_X(k)\,p_Y(z-k).\tag{11.2}
$$

Esa suma es la **convolución discreta** (*discrete convolution*) de las dos masas; la sección de la convolución la estudia a fondo.

**Ejemplo 11.3** (la suma de dos Poisson independientes). Si $X\sim\text{Poi}(\lambda)$ e $Y\sim\text{Poi}(\mu)$ son independientes, [(11.2)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-conv-discreta) y el binomio de Newton dan

$$
p_{X+Y}(z)=\sum_{k=0}^{z}e^{-\lambda}\frac{\lambda^k}{k!}\,e^{-\mu}\frac{\mu^{z-k}}{(z-k)!}
=\frac{e^{-(\lambda+\mu)}}{z!}\sum_{k=0}^{z}\binom zk\lambda^k\mu^{z-k}
=e^{-(\lambda+\mu)}\frac{(\lambda+\mu)^z}{z!}.
$$

La suma es $\text{Poi}(\lambda+\mu)$.

**Observación 11.4** (La cartera). El número de siniestros de un mes es $N\sim\text{Bin}(200;\,0{,}02)$, que el [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html) aproxima por $\text{Poi}(4)$. Con el modelo de Poisson y meses independientes, el número de siniestros de un bimestre es $\text{Poi}(8)$, y el de un año, $\text{Poi}(48)$. Con el modelo exacto pasa lo mismo, por otro camino: la suma de dos $\text{Bin}(200;\,0{,}02)$ independientes es $\text{Bin}(400;\,0{,}02)$, porque cuenta los siniestros entre 400 pólizas-mes independientes ([Ejercicio 11.1](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-ejr-vandermonde)).

## Caso continuo: el teorema del cambio de variable con el jacobiano

Con densidades no se pueden sumar masas puntuales: hay que seguir cómo cambia el **volumen**. Si $g$ estira una región pequeña al doble de su área, la misma probabilidad queda repartida en el doble de superficie, y la densidad se divide por dos. El factor de estiramiento local de una función diferenciable es el valor absoluto de su **jacobiano** (*Jacobian*), el determinante de la matriz de derivadas parciales. El cambio de variables en las integrales múltiples está en [Cálculo en varias variables, cap. 8](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html); aquí se usa tal cual.

*Diagrama: **El jacobiano mide cuánto se estira cada celda.** A la izquierda, el plano $(r,\theta)$ con una celda rectangular de lados $\Delta r$ y $\Delta\theta$. A la derecha, su imagen por $(r,\theta)\mapsto(r\cos\theta,\,r\sin\theta)$: un trozo de corona de área aproximada $r\,\Delta r\,\Delta\theta$. Dos celdas iguales a la izquierda, una cerca de $r=0{,}5$ y otra cerca de $r=2$, dan imágenes de áreas muy distintas: el factor es $|J|=r$. Debajo, la regla: la probabilidad de la celda se conserva, así que la densidad se divide por $|J|$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-3))

**Teorema 11.5** (cambio de variable para vectores). Sea $X$ un vector aleatorio de $\mathbb R^n$ con densidad $f_X$ y sea $U\subseteq\mathbb R^n$ un abierto con $P(X\in U)=1$. Sea $g:U\to V$ una biyección sobre un abierto $V$, de clase $C^1$, cuya inversa $h=g^{-1}:V\to U$ es de clase $C^1$ con jacobiano $J_h(y)=\det Dh(y)$ distinto de cero en todo $V$. Entonces $Y=g(X)$ tiene densidad

$$
f_Y(y)=f_X\bigl(h(y)\bigr)\,\bigl|J_h(y)\bigr|\,\mathbf 1_V(y).\tag{11.3}
$$

La idea: $P(Y\in B)$ es $P(X\in h(B))$, una integral de $f_X$ sobre $h(B)$; el cambio de variable $x=h(y)$ la convierte en una integral sobre $B$, y lo que queda adentro es la densidad buscada.

**Demostración · [Teorema 11.5](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-jacobiano).** Sea $B\subseteq V$ un boreliano. Como $g$ es biyectiva de $U$ en $V$ y $P(X\in U)=1$,

$$
P(Y\in B)=P\bigl(X\in h(B)\bigr)=\int_{h(B)}f_X(x)\,dx=\int_Bf_X\bigl(h(y)\bigr)\,|J_h(y)|\,dy,
$$

donde la última igualdad es el teorema del cambio de variables para integrales de funciones no negativas, aplicado al difeomorfismo $h:V\to U$. Si $B$ es un boreliano cualquiera de $\mathbb R^n$, $P(Y\in B)=P(Y\in B\cap V)$, porque $P(Y\in V)=1$. Así, la función de [(11.3)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-jacobiano) es no negativa, medible, y su integral sobre cada boreliano $B$ es $P(Y\in B)$: es una densidad de $Y$. $\blacksquare$

∎

En la práctica, el jacobiano que hay que calcular es el de la inversa. A veces es más cómodo el de $g$: por la regla de la cadena, $Dh(y)=\bigl(Dg(h(y))\bigr)^{-1}$, así que $|J_h(y)|=1/|J_g(h(y))|$.

**Ejemplo 11.6** (suma y diferencia de dos normales estándar). Sean $X,Y$ independientes, $N(0,1)$. Sea $(U,V)=(X+Y,\,X-Y)$. La inversa es $x=(u+v)/2$, $y=(u-v)/2$, con

$$
J_h=\det\begin{pmatrix}1/2&1/2\\1/2&-1/2\end{pmatrix}=-\tfrac12 .
$$

Como $x^2+y^2=(u^2+v^2)/2$,

$$
f_{U,V}(u,v)=\frac12\cdot\frac1{2\pi}e^{-(u^2+v^2)/4}=\frac1{\sqrt{4\pi}}e^{-u^2/4}\cdot\frac1{\sqrt{4\pi}}e^{-v^2/4}.
$$

La densidad factoriza: $U$ y $V$ son **independientes** y cada una es $N(0,2)$. Que la suma y la diferencia de dos variables iid sean independientes es una rareza de la normal (el [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html) explica por qué); con dos dados, la suma $12$ obliga a la diferencia $0$.

**Ejemplo 11.7** (la normal en coordenadas polares). Sean $X,Y$ independientes, $N(0,1)$, y sea $(R,\Theta)$ el punto $(X,Y)$ en polares, con $R>0$ y $\Theta\in(0,2\pi)$ (el semieje que falta tiene probabilidad cero). La inversa es $x=r\cos\theta$, $y=r\operatorname{sen}\theta$, con jacobiano $r$:

$$
f_{R,\Theta}(r,\theta)=\frac1{2\pi}e^{-r^2/2}\cdot r=\underbrace{r\,e^{-r^2/2}}_{r>0}\cdot\underbrace{\frac1{2\pi}}_{0<\theta<2\pi}.
$$

$R$ y $\Theta$ son independientes, $\Theta$ es uniforme en $(0,2\pi)$ y $R$ tiene la **densidad de Rayleigh** (*Rayleigh distribution*). Por el cap. 6, $R^2$ es $\text{Exp}(1/2)$: $P(R^2>t)=P(R>\sqrt t)=e^{-t/2}$.

Leído al revés, es una receta para fabricar normales: si $U_1,U_2$ son uniformes independientes en $(0,1)$, entonces $R=\sqrt{-2\ln U_1}$ tiene la ley de Rayleigh, $\Theta=2\pi U_2$ es uniforme, y $X=R\cos\Theta$, $Y=R\operatorname{sen}\Theta$ son dos normales estándar independientes. Es el **método de Box-Muller** (*Box–Muller transform*, 1958), con el que los laboratorios de este curso convierten el generador uniforme en normales.

> **Laboratorio interactivo: El jacobiano en el plano: aplica (x, y) → (x + y, x − y) o el paso a polares y mira deformarse una cuadrícula y cambiar el área de cada celda**
>
> Elige la transformación: la lineal $(x,y)\mapsto(x+y,\,x-y)$, el paso de polares $(r,\theta)\mapsto(r\cos\theta,\,r\operatorname{sen}\theta)$ o el de la gamma y la beta, $(s,b)\mapsto(bs,\,(1-b)s)$. A la izquierda, la cuadrícula del dominio con una celda resaltada; a la derecha, su imagen deformada. Mueve la celda con los deslizadores: la lectura compara el área de la imagen, medida en la figura, con $|J|$ por el área de la celda, y dice cuánto se divide la densidad en ese lugar.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-3

Cuando $g$ no es inyectiva, el dominio se parte en trozos donde sí lo es, y se suma, como en el caso discreto, sobre las preimágenes.

**Corolario 11.8** (cambio de variable por trozos). Supón que hay abiertos disjuntos $U_1,\dots,U_k$ con $P\bigl(X\in U_1\cup\dots\cup U_k\bigr)=1$ y que, en cada $U_i$, $g$ es una biyección de clase $C^1$ sobre un abierto $V_i$, con inversa $h_i$ de clase $C^1$ y jacobiano no nulo. Entonces

$$
f_Y(y)=\sum_{i=1}^{k}f_X\bigl(h_i(y)\bigr)\,|J_{h_i}(y)|\,\mathbf 1_{V_i}(y).
$$

**Demostración · [Corolario 11.8](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-trozos).** Para un boreliano $B$, $P(Y\in B)=\sum_iP(Y\in B,\ X\in U_i)=\sum_iP\bigl(X\in h_i(B\cap V_i)\bigr)$, porque los $U_i$ son disjuntos y cubren a $X$ con probabilidad uno. Cada término es $\int_{B}f_X(h_i(y))|J_{h_i}(y)|\mathbf 1_{V_i}(y)\,dy$ por la demostración del [Teorema 11.5](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-jacobiano), y se suman las integrales. $\blacksquare$

∎

Queda un caso frecuente: la función tiene **menos** coordenadas que el vector, como $Z=X+Y$ o $Z=X/Y$. El teorema pide una biyección, así que se completa $g$ con una **variable auxiliar** (*auxiliary variable*), por ejemplo $(Z,W)=(X+Y,\,Y)$, se aplica el teorema al par y se integra la variable auxiliar para quedarse con la marginal de $Z$. Las dos secciones que siguen lo hacen así. La otra salida es el **método de la función de distribución**: calcular $P(Z\le z)$ como una integral sobre la región $\{g\le z\}$ y derivar, que es lo natural para el máximo y el mínimo.

*Diagrama: **Qué camino tomar ante $Y=g(X)$.** Un diagrama de flujo de arriba abajo. Primera pregunta: ¿$X$ es discreto? Si sí, sumar la masa de las preimágenes. Si tiene densidad: ¿$g$ tiene tantas coordenadas como $X$? Si no, completar con variables auxiliares o ir a la función de distribución. Si sí: ¿$g$ es inyectiva? Si sí, fórmula del jacobiano; si no, partir el dominio en trozos inyectivos y sumar. Al costado, un atajo: si $g$ es una suma de independientes, convolución o producto de generatrices; si es un máximo o un mínimo, producto de funciones de distribución.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-2))

**Ejemplo 11.9** (gamma más gamma: el total y la proporción). Sean $X\sim\text{Gamma}(\alpha,\lambda)$ e $Y\sim\text{Gamma}(\beta,\lambda)$ independientes, con la misma tasa. Sea $S=X+Y$ y $B=X/(X+Y)$. La función va de $U=(0,\infty)^2$ a $V=(0,\infty)\times(0,1)$, con inversa $x=bs$, $y=(1-b)s$ y

$$
J_h=\det\begin{pmatrix}b&s\\1-b&-s\end{pmatrix}=-bs-s(1-b)=-s.
$$

Entonces

$$
f_{S,B}(s,b)=\frac{\lambda^{\alpha+\beta}}{\Gamma(\alpha)\Gamma(\beta)}(bs)^{\alpha-1}\bigl((1-b)s\bigr)^{\beta-1}e^{-\lambda s}\,s
=\underbrace{\frac{\lambda^{\alpha+\beta}s^{\alpha+\beta-1}e^{-\lambda s}}{\Gamma(\alpha+\beta)}}_{\text{Gamma}(\alpha+\beta,\lambda)}\cdot\underbrace{\frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)}b^{\alpha-1}(1-b)^{\beta-1}}_{\text{Beta}(\alpha,\beta)}.
$$

Tres conclusiones de una vez: $S\sim\text{Gamma}(\alpha+\beta,\lambda)$, $B\sim\text{Beta}(\alpha,\beta)$, y $S$ y $B$ son independientes. Como cada factor integra uno, sale además la identidad $\int_0^1b^{\alpha-1}(1-b)^{\beta-1}db=\Gamma(\alpha)\Gamma(\beta)/\Gamma(\alpha+\beta)$ que el [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html) usa para normalizar la beta.

**Observación 11.10** (La cartera). Cada reclamo tiene monto $X\sim\text{Gamma}(2,\,1/750)$ en dólares, con media 1500, el modelo del [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html). Para dos reclamos independientes, el ejemplo dice que el total $X_1+X_2$ es $\text{Gamma}(4,\,1/750)$, con media 3000, y que la fracción del total que se lleva el primero, $X_1/(X_1+X_2)$, es $\text{Beta}(2,2)$, con densidad $6b(1-b)$, **independiente del total**. Saber que entre los dos sumaron 8000 dólares no dice nada sobre cómo se reparten: la proporción tiene la misma ley que si sumaran 800.

*Diagrama: **La demostración del cambio de variable, como cadena de igualdades.** Cuatro cajas en fila unidas por flechas: «$P(Y\in B)$»; «$P(X\in h(B))$», con la nota «$g$ biyectiva»; «$\int_{h(B)}f_X(x)\,dx$», con la nota «$X$ tiene densidad»; «$\int_Bf_X(h(y))|J_h(y)|\,dy$», con la nota «cambio de variables, $x=h(y)$». Una flecha final, «vale para todo boreliano $B$», lleva a la conclusión: lo que queda dentro de la integral es la densidad de $Y$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-4))

## Distribuciones de funciones de variables independientes: máximo, mínimo, cociente

El máximo y el mínimo de varias variables no tienen jacobiano cómodo, pero sí una función de distribución muy simple, porque «el máximo es a lo sumo $x$» quiere decir que **todas** lo son.

**Proposición 11.11** (máximo y mínimo de independientes). Sean $X_1,\dots,X_n$ independientes con funciones de distribución $F_1,\dots,F_n$, y sean $M=\max_iX_i$ y $m=\min_iX_i$. Entonces

$$
F_M(x)=\prod_{i=1}^nF_i(x),\qquad F_m(x)=1-\prod_{i=1}^n\bigl(1-F_i(x)\bigr).\tag{11.4}
$$

Si además son idénticamente distribuidas, con densidad $f$ y distribución $F$, el máximo y el mínimo tienen densidades $f_M=nF^{n-1}f$ y $f_m=n(1-F)^{n-1}f$.

**Demostración · [Proposición 11.11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-max-min).** $\{M\le x\}=\bigcap_i\{X_i\le x\}$, y por la independencia $P(M\le x)=\prod_iP(X_i\le x)$. Del mismo modo, $\{m>x\}=\bigcap_i\{X_i>x\}$, así que $P(m>x)=\prod_i(1-F_i(x))$. En el caso iid, $F_M=F^n$ y $F_m=1-(1-F)^n$ son derivables donde $F$ lo es, con las derivadas del enunciado; como $F^n$ es absolutamente continua cuando $F$ lo es, esas derivadas son densidades. $\blacksquare$

∎

**Ejemplo 11.12** (el máximo de n uniformes). Si $X_1,\dots,X_n$ son iid $U(0,1)$, entonces $F_M(x)=x^n$ y $f_M(x)=nx^{n-1}$ en $(0,1)$: el máximo es $\text{Beta}(n,1)$, con media $n/(n+1)$. El mínimo es $\text{Beta}(1,n)$, con media $1/(n+1)$. Con diez uniformes, el máximo queda en promedio en $0{,}909$ y el mínimo en $0{,}091$: los $n$ puntos parten el intervalo en $n+1$ tramos que, en promedio, miden lo mismo.

**Ejemplo 11.13** (el mínimo de exponenciales). Si $X_i\sim\text{Exp}(\lambda_i)$ son independientes, $P(m>x)=\prod_ie^{-\lambda_ix}=e^{-(\lambda_1+\dots+\lambda_n)x}$: el mínimo es $\text{Exp}(\lambda_1+\dots+\lambda_n)$. Si tres operarios atienden llamadas con tiempos exponenciales de media 4, 6 y 12 minutos, el primero en terminar lo hace en un tiempo exponencial de tasa $\tfrac14+\tfrac16+\tfrac1{12}=\tfrac12$: en promedio, dos minutos. El máximo, en cambio, no es exponencial: con $n$ exponenciales iid de tasa $\lambda$ su media es $\tfrac1\lambda\bigl(1+\tfrac12+\dots+\tfrac1n\bigr)$ ([Ejercicio 11.3](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-ejr-max-exp)).

*Diagrama: **Funciones de distribución del máximo y del mínimo de uniformes.** Un gráfico en $[0,1]$ con la diagonal $F(x)=x$ de una sola uniforme y, por debajo, las curvas $x^3$ y $x^{10}$ del máximo de tres y de diez, que se pegan al eje hasta cerca del 1 y suben de golpe al final. Por encima de la diagonal, $1-(1-x)^3$ y $1-(1-x)^{10}$, las del mínimo, que suben de golpe al principio. Una línea vertical en $x=0{,}8$ marca los valores $0{,}8$, $0{,}512$ y $0{,}107$: la probabilidad de que el máximo de uno, de tres o de diez no pase de $0{,}8$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-5))

> **Laboratorio interactivo: Máximo y mínimo: elige n y la distribución y mira la densidad del máximo y del mínimo de n independientes junto al histograma simulado**
>
> Elige la distribución de partida (uniforme en $(0,1)$, exponencial de tasa 1 o el monto de un reclamo, $\text{Gamma}(2,\,1/750)$), el número $n$ de variables y si quieres ver el máximo o el mínimo. La página simula 20 000 grupos de $n$ variables con la semilla que se muestra y dibuja el histograma junto a la densidad $nF^{n-1}f$ o $n(1-F)^{n-1}f$. La lectura compara la media simulada con la exacta. Sube $n$ y mira al máximo correrse hacia la cola de la derecha y al mínimo apretarse contra el borde izquierdo.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-4

**Observación 11.14** (La cartera). ¿Qué tan probable es que el reclamo más grande de un mes pase de 3000 dólares? Para un solo reclamo, $P(X>3000)=0{,}0916$ ([cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html)). Si el mes trae exactamente 4 reclamos, [(11.4)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-max-min) da $P(M>3000)=1-0{,}9084^4=0{,}3190$. Pero el número de reclamos es aleatorio, $N\sim\text{Poi}(4)$, independiente de los montos. Separando según el valor de $N$ (con $M=0$ si no hay reclamos),

$$
P(M\le x)=\sum_{n\ge0}P(N=n)\,F(x)^n=E\bigl(F(x)^N\bigr)=G_N\bigl(F(x)\bigr)=e^{-4(1-F(x))},
$$

con la generatriz de probabilidades $G_N(s)=e^{4(s-1)}$ del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html). Con $x=3000$, $P(M\le3000)=e^{-4\cdot0{,}0916}=0{,}6933$, y la probabilidad de algún reclamo de más de 3000 en el mes es $0{,}3067$: un poco menos que con 4 reclamos fijos. No es casualidad: $n\mapsto F(x)^n$ es convexa, y por la desigualdad de Jensen del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) $E\bigl(F(x)^N\bigr)\ge F(x)^{E(N)}$.

El cociente es el caso típico de la variable auxiliar.

**Proposición 11.15** (densidad del cociente). Sean $X$ e $Y$ independientes con densidades $f_X$ y $f_Y$. Entonces $Z=X/Y$ (definido con probabilidad uno, porque $P(Y=0)=0$) tiene densidad

$$
f_Z(z)=\int_{-\infty}^{\infty}|y|\,f_X(zy)\,f_Y(y)\,dy.\tag{11.5}
$$

**Demostración · [Proposición 11.15](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-cociente).** Sea $U=\{(x,y):y\ne0\}$, con $P((X,Y)\in U)=1$, y $g(x,y)=(x/y,\,y)$, una biyección de $U$ en sí mismo con inversa $h(z,w)=(zw,\,w)$, de clase $C^1$ y jacobiano $\det\begin{pmatrix}w&z\\0&1\end{pmatrix}=w\ne0$. Por el [Teorema 11.5](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-jacobiano) y la independencia, $(Z,W)$ tiene densidad $f_X(zw)f_Y(w)|w|$. La densidad marginal de $Z$ se obtiene integrando en $w$ ([cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html)), y es [(11.5)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-cociente). $\blacksquare$

∎

**Ejemplo 11.16** (el cociente de dos normales es Cauchy). Si $X,Y$ son independientes, $N(0,1)$, el integrando de [(11.5)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-cociente) es par en $y$, y

$$
f_Z(z)=\frac2{2\pi}\int_0^\infty y\,e^{-(1+z^2)y^2/2}\,dy=\frac1\pi\left[-\frac{e^{-(1+z^2)y^2/2}}{1+z^2}\right]_0^\infty=\frac1{\pi(1+z^2)}.
$$

$Z$ es $\text{Cauchy}(0,1)$, la variable sin media del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html). Dos variables con todos sus momentos producen, al dividirse, una sin ninguno: el denominador pasa cerca de cero con la frecuencia justa para que el cociente tenga colas de orden $1/z^2$. $P(|Z|>3)=0{,}2048$, contra $0{,}0027$ para una normal estándar.

*Diagrama: **La Cauchy frente a la normal: el peso de las colas.** Las densidades de la $N(0,1)$ y de la $\text{Cauchy}(0,1)$ en $[-6,6]$. La Cauchy es más baja en el centro, $1/\pi\approx0{,}318$ contra $0{,}399$, y mucho más alta en las colas. Las regiones $|z|>3$ van sombreadas bajo cada curva, con sus áreas: $0{,}0027$ para la normal y $0{,}2048$ para la Cauchy. Un recuadro recuerda de dónde sale: el cociente $X/Y$ de dos normales estándar independientes.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-6))

## La convolución: caso discreto, de densidades y de funciones de distribución

> **Imagínalo así.** Lanzas dos dados, uno rojo y uno azul, y quieres saber de cuántas maneras suman 9. Recorres los valores del rojo: si el rojo da 3, el azul tiene que dar 6; si da 4, el azul tiene que dar 5, y así. La convolución es exactamente ese recorrido: para cada valor del primero, el segundo queda obligado, y se suman las probabilidades de todas esas parejas.

**Definición 11.17** (convolución). La **convolución** (*convolution*) de dos masas en $\mathbb Z$ es $(p*q)(z)=\sum_kp(k)\,q(z-k)$. La de dos densidades es $(f*g)(z)=\int_{-\infty}^{\infty}f(z-y)\,g(y)\,dy$. La de dos funciones de distribución $F$ y $G$ es

$$
(F*G)(z)=\int_{\mathbb R}F(z-y)\,dG(y)=E\bigl(F(z-Y)\bigr),\qquad Y\sim G.\tag{11.6}
$$

Las tres son conmutativas (cambia $k$ por $z-k$, o $y$ por $z-y$) y asociativas, como la suma de variables que van a representar. La versión con funciones de distribución sirve para cualquier par de variables, discretas, continuas o mixtas.

**Teorema 11.18** (la ley de la suma de independientes es la convolución). Sean $X$ e $Y$ independientes, con funciones de distribución $F_X$ y $F_Y$. Entonces:

(a) $F_{X+Y}=F_X*F_Y$, es decir, $P(X+Y\le z)=E\bigl(F_X(z-Y)\bigr)$;

(b) si $X$ e $Y$ toman valores enteros, $p_{X+Y}=p_X*p_Y$;

(c) si $X$ tiene densidad $f_X$, $X+Y$ tiene densidad $z\mapsto E\bigl(f_X(z-Y)\bigr)$; en particular, si las dos tienen densidad, $f_{X+Y}=f_X*f_Y$.

La idea: se fija el valor de $Y$, y lo que falta es una probabilidad sobre $X$ solo; la independencia permite promediar después sobre $Y$ sin que $X$ se entere.

**Demostración · [Teorema 11.18](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-teo-conv).** (a) Por la independencia, la ley del par $(X,Y)$ es el producto $P_X\otimes P_Y$ de sus leyes marginales ([cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html)). El teorema de Fubini para funciones indicadoras no negativas ([Teoría de la medida, cap. 10](https://aaramirez.github.io/medida/10-medida-producto.html)) da

$$
P(X+Y\le z)=\iint\mathbf 1\{x+y\le z\}\,dP_X(x)\,dP_Y(y)=\int P_X\bigl((-\infty,z-y]\bigr)\,dP_Y(y)=\int F_X(z-y)\,dP_Y(y).
$$

(b) Es [(11.2)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-conv-discreta), deducida en la primera sección: $\{X+Y=z\}$ es la unión disjunta de los $\{X=k,\,Y=z-k\}$, y cada uno tiene probabilidad $p_X(k)p_Y(z-k)$.

(c) En (a), escribe $F_X(z-y)=\int_{-\infty}^{z-y}f_X(x)\,dx=\int_{-\infty}^{z}f_X(u-y)\,du$, con $x=u-y$. Por Fubini para funciones no negativas,

$$
P(X+Y\le z)=\int\!\!\int_{-\infty}^{z}f_X(u-y)\,du\,dP_Y(y)=\int_{-\infty}^{z}E\bigl(f_X(u-Y)\bigr)\,du.
$$

Una función cuya integral hasta $z$ es la función de distribución, para todo $z$, es una densidad. Si $Y$ tiene densidad $f_Y$, $E(f_X(u-Y))=\int f_X(u-y)f_Y(y)\,dy=(f_X*f_Y)(u)$. $\blacksquare$

∎

La parte (c) dice algo que sorprende la primera vez: basta que **uno** de los sumandos tenga densidad para que la suma la tenga. Sumarle a cualquier variable un error continuo independiente la «alisa».

**Ejemplo 11.19** (dos uniformes: la densidad triangular). Si $X,Y$ son iid $U(0,1)$, $f_X(z-y)f_Y(y)$ vale 1 cuando $0<y<1$ y $0<z-y<1$, es decir, para $y\in(\max(0,z-1),\,\min(1,z))$. La longitud de ese intervalo es la densidad de la suma:

$$
f_{X+Y}(z)=\begin{cases}z,&0\le z\le1,\\2-z,&1\le z\le2,\\0,&\text{en otro caso.}\end{cases}
$$

Dos densidades planas, con saltos en los bordes, dan una densidad continua con un pico. Una tercera uniforme da tres trozos de parábola con derivada continua ([Ejercicio 11.2](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-ejr-tres-uniformes)): cada convolución suaviza un grado más.

*Diagrama: **La convolución como una ventana que se desliza.** Arriba, la densidad $f_Y(y)$ de una uniforme en $(0,1)$, fija, y la densidad $f_X(z-y)$ como función de $y$: la misma uniforme reflejada y corrida hasta quedar en $(z-1,z)$, con $z=1{,}4$. La zona donde las dos se superponen, $(0{,}4;\,1)$, va sombreada; su área, $0{,}6$, es $f_{X+Y}(1{,}4)$. Abajo, la densidad triangular de la suma en $[0,2]$, con el punto $(1{,}4;\,0{,}6)$ marcado y una flecha que lo une con el área sombreada de arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-7))

> **Laboratorio interactivo: La convolución deslizante: mueve una densidad sobre la otra y mira construirse la densidad de la suma**
>
> Elige las dos densidades ($U(0,1)$, $\text{Exp}(1)$ o $N(0,1)$) y mueve $z$. Arriba, $f_Y(y)$ fija y $f_X(z-y)$ reflejada y corrida hasta $z$, con el producto $f_X(z-y)f_Y(y)$ sombreado; su área es $f_{X+Y}(z)$. Abajo, la densidad de la suma se va dibujando hasta el $z$ actual, sobre el histograma de 20 000 sumas simuladas con la semilla que se muestra. La lectura da el área calculada, la fracción simulada cerca de $z$ y la media y la varianza de la suma.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-1

**Ejemplo 11.20** (dos exponenciales: la gamma de forma 2). Si $X,Y$ son iid $\text{Exp}(\lambda)$, para $z>0$

$$
f_{X+Y}(z)=\int_0^z\lambda e^{-\lambda(z-y)}\,\lambda e^{-\lambda y}\,dy=\lambda^2e^{-\lambda z}\int_0^zdy=\lambda^2z\,e^{-\lambda z},
$$

que es la densidad $\text{Gamma}(2,\lambda)$. Por inducción, o por el ejemplo de la gamma y la beta, la suma de $n$ exponenciales iid de tasa $\lambda$ es $\text{Gamma}(n,\lambda)$.

**Observación 11.21** (La cartera). El monto de un reclamo, $\text{Gamma}(2,\,1/750)$, tiene la misma ley que la suma de dos exponenciales independientes de media 750 dólares. Es lo que usan los laboratorios del curso para simularlo: con dos uniformes $U_1,U_2$ del generador, $-750\ln U_1-750\ln U_2$ es un monto. Y el total de $n$ reclamos independientes es $\text{Gamma}(2n,\,1/750)$, la suma de $2n$ exponenciales: es la pieza que falta para el monto total del mes.

**Ejemplo 11.22** (una suma mixta). La parte (a) del teorema sirve sin densidades. Sea $B$ una Bernoulli de parámetro $1/2$ e $Y\sim U(0,1)$, independientes. La función $F_B(z-Y)$ vale $0$, $\tfrac12$ o $1$ según $z-Y$ sea negativo, esté en $[0,1)$ o sea al menos 1, así que $P(B+Y\le z)=E(F_B(z-Y))=\tfrac12P(z-1<Y\le z)+P(Y\le z-1)$, y para $z\in[0,2]$ sale $F_{B+Y}(z)=z/2$. La suma es $U(0,2)$: una moneda que elige la mitad del intervalo y una uniforme que se reparte en ella. Y por la parte (c), basta la densidad de $Y$ para que $B+Y$ tenga densidad, aunque $B$ sea discreta.

## Funciones generatrices y transformadas de Fourier y Laplace: la suma independiente se vuelve producto

Calcular convoluciones a mano es pesado: una suma o una integral por cada valor de $z$, y otra más por cada sumando que se agrega. Las funciones generatrices del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) cambian la convolución por un producto, porque $e^{t(X+Y)}=e^{tX}e^{tY}$.

**Proposición 11.23** (la transformada de una suma independiente es el producto). Sean $X$ e $Y$ independientes. Entonces, para todo $t\in\mathbb R$ y todo $s\in[-1,1]$ (en el caso de valores enteros no negativos),

$$
\varphi_{X+Y}(t)=\varphi_X(t)\,\varphi_Y(t),\qquad G_{X+Y}(s)=G_X(s)\,G_Y(s),\tag{11.7}
$$

y $M_{X+Y}(t)=M_X(t)M_Y(t)$ para todo $t$ en que las dos generatrices de momentos son finitas. Si $X,Y\ge0$, lo mismo vale para la **transformada de Laplace** (*Laplace transform*) $\mathcal L_X(s)=E(e^{-sX})$, $s\ge0$.

**Demostración · [Proposición 11.23](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-producto-transformadas).** Para funciones medibles $u$ y $v$, las variables $u(X)$ y $v(Y)$ son independientes, porque $\{u(X)\in A\}=\{X\in u^{-1}(A)\}$ y lo mismo para $v$. Si son integrables, $E\bigl(u(X)v(Y)\bigr)=E(u(X))\,E(v(Y))$: es el teorema de la esperanza del producto, que el [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html) demuestra en general. Con densidades basta Fubini: $\iint u(x)v(y)f_X(x)f_Y(y)\,dx\,dy=\int u f_X\cdot\int vf_Y$. Se aplica con $u(x)=e^{tx}$, $v(y)=e^{ty}$ para $M$; con $s^x$ y $s^y$ para $G$; con $e^{-sx}$ y $e^{-sy}$ para $\mathcal L$; y con $\cos$ y $\operatorname{sen}$ por separado para $\varphi$, porque $e^{it(x+y)}=e^{itx}e^{ity}$ y la esperanza de una variable compleja acotada es la de su parte real más $i$ por la de su parte imaginaria. $\blacksquare$

∎

Junto con la **unicidad** del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) (dos variables con la misma generatriz de momentos, finita cerca de cero, tienen la misma ley), la proposición reconoce sumas sin hacer ninguna integral.

**Ejemplo 11.24** (sumas reconocidas por su transformada). (a) **Poisson.** $G_X(s)=e^{\lambda(s-1)}$, así que $G_{X+Y}(s)=e^{(\lambda+\mu)(s-1)}$: otra vez $\text{Poi}(\lambda+\mu)$, ahora en una línea.

(b) **Normal.** Con $M(t)=e^{\mu t+\sigma^2t^2/2}$, $M_X(t)M_Y(t)=e^{(\mu_1+\mu_2)t+(\sigma_1^2+\sigma_2^2)t^2/2}$: la suma de normales independientes es $N(\mu_1+\mu_2,\,\sigma_1^2+\sigma_2^2)$. Las medias se suman y **las varianzas se suman**; las desviaciones, no.

(c) **Gamma.** Con $M(t)=\bigl(\lambda/(\lambda-t)\bigr)^\alpha$ para $t<\lambda$, $\text{Gamma}(\alpha,\lambda)+\text{Gamma}(\beta,\lambda)=\text{Gamma}(\alpha+\beta,\lambda)$, como en el ejemplo del jacobiano. Si las tasas son distintas, el producto no es de esa forma y la suma ya no es gamma.

(d) **Cauchy.** No tiene generatriz de momentos, pero sí característica: $\varphi(t)=e^{-|t|}$. La media de $n$ Cauchy iid tiene característica $\varphi(t/n)^n=e^{-|t|}$: es **otra vez** $\text{Cauchy}(0,1)$. Promediar mil Cauchy no reduce en nada la dispersión, un contraste con la ley de los grandes números del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html), que pide una media finita.

*Diagrama: **El mapa de las sumas de independientes.** Cajas para cada familia unidas por flechas rotuladas «suma de $n$ iid» o «suma de dos independientes». Bernoulli$(p)$ lleva a $\text{Bin}(n,p)$, y dos binomiales con el mismo $p$ suman binomial. $\text{Poi}(\lambda)+\text{Poi}(\mu)=\text{Poi}(\lambda+\mu)$. $\text{Geo}(p)$ (versión desde cero) lleva a $\text{BinNeg}(r,p)$. $\text{Exp}(\lambda)$ lleva a $\text{Gamma}(n,\lambda)$, y dos gammas con la misma tasa suman gamma; la chi-cuadrado, como gamma, hereda la regla. Normal más normal es normal. Cauchy: la media de $n$ es Cauchy. Una nota al pie: en todas, la prueba más corta es el producto de transformadas.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-8))

*Diagrama: **Las cuatro transformadas de este capítulo.** Una tabla con una fila por transformada: generatriz de probabilidades $E(s^X)$, para variables con valores $0,1,2,\dots$; generatriz de momentos $E(e^{tX})$, cuando es finita cerca de cero; transformada de Laplace $E(e^{-sX})$, para variables no negativas, siempre finita; función característica $E(e^{itX})$, para cualquier variable, siempre finita. Columnas: para quién sirve, si existe siempre, qué dan sus derivadas (probabilidades o momentos), y la misma última columna en todas: la transformada de $X+Y$ es el producto de las transformadas.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-9))

**Ejemplo 11.25** (n dados por su generatriz). Un dado tiene generatriz de probabilidades $g(s)=\tfrac16(s+s^2+\dots+s^6)$, y la suma de $n$ dados independientes, $g(s)^n$. El coeficiente de $s^z$ en ese polinomio es $P(\text{suma}=z)$. Con tres dados, el coeficiente de $s^{10}$ en $(s+\dots+s^6)^3$ es 27, así que $P(\text{suma}=10)=27/216=0{,}125$, igual que $P(\text{suma}=11)$. Multiplicar polinomios **es** convolucionar sus listas de coeficientes: es la misma cuenta escrita de dos maneras, y es lo que la práctica comprueba.

> **Laboratorio interactivo: Suma dados: agrega dados uno por uno y mira la forma de la distribución de la suma**
>
> Pulsa «Agregar un dado» o mueve el número de dados, de 1 a 12, y elige un dado equilibrado o uno cargado hacia el 6. La masa exacta de la suma, calculada por convolución, se dibuja con puntos sobre el histograma de 10 000 lanzamientos simulados con la semilla que se muestra. La lectura da la media y la varianza de la suma, que crecen como $n$ veces las de un dado, y la probabilidad del valor más frecuente. Mira cómo la forma se vuelve campana también con el dado cargado.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-2

La conexión con el análisis de Fourier es literal. Si $X$ tiene densidad $f$, su característica $\varphi_X(t)=\int e^{itx}f(x)\,dx$ es la **transformada de Fourier** (*Fourier transform*) de $f$, con la convención de signo de la probabilidad, y [(11.7)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-producto) es el **teorema de convolución** (*convolution theorem*) del análisis: la transformada de $f*g$ es el producto de las transformadas. La transformada de Laplace hace lo mismo para las variables no negativas, que son las de los montos y los tiempos de espera.

### Práctica (en la terminal): La suma de n dados por dos caminos

Vas a calcular la masa de la suma de $n$ dados con `numpy.convolve` y con el producto de generatrices en SymPy, y a comprobar que coinciden. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `suma_dados.py` dentro de `probabilidad`.

```
"""La suma de n dados por convolución (NumPy) y por generatriz de probabilidades (SymPy).

Uso: python suma_dados.py
"""
from fractions import Fraction

import matplotlib.pyplot as plt
import numpy as np
import sympy as sp

dado = np.full(6, 1 / 6)                     # masa de 1, 2, ..., 6
s = sp.symbols("s")
g = sum(s**k for k in range(1, 7)) / 6        # generatriz de un dado

fig, eje = plt.subplots(figsize=(8, 4.5))
masa = np.array([1.0])                        # masa de la suma de 0 dados: todo en 0
for n in range(1, 7):
    masa = np.convolve(masa, dado)            # suma de n dados: índice i <-> valor i + n
    poli = sp.Poly(sp.expand(g**n), s)
    exacta = [poli.coeff_monomial(s**z) for z in range(n, 6 * n + 1)]
    dif = max(abs(float(e) - m) for e, m in zip(exacta, masa))
    valores = np.arange(n, 6 * n + 1)
    media = (valores * masa).sum()
    var = ((valores - media) ** 2 * masa).sum()
    print(f"n = {n}: media {media:.2f}, varianza {var:.4f}, "
          f"máx |NumPy - SymPy| = {dif:.1e}")
    eje.plot(valores, masa, marker="o", ms=3, label=f"{n} dado(s)")

poli3 = sp.Poly(sp.expand(g**3), s)
print("Tres dados: P(10) =", Fraction(str(poli3.coeff_monomial(s**10))),
      " P(11) =", Fraction(str(poli3.coeff_monomial(s**11))))

eje.set_xlabel("suma")
eje.set_ylabel("probabilidad")
eje.set_title("La suma de n dados: convolución repetida")
eje.legend()
plt.tight_layout()
plt.savefig("suma_dados.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python suma_dados.py
```

3. Mira la tabla de la terminal y la figura `suma_dados.png`.

**Qué observar:** para cada $n$, la diferencia máxima entre la masa de `numpy.convolve` y los coeficientes del polinomio $g(s)^n$ de SymPy es cero o del orden de $10^{-17}$, el error de redondeo: los dos caminos dan los mismos coeficientes. La media sale $3{,}5n$ y la varianza $35n/12$ ($2{,}9167$ con un dado, $17{,}5$ con seis), y con tres dados $P(10)=P(11)=1/8$. En la figura, la escalera plana de un dado se vuelve triángulo con dos y campana con seis.

## El hilo del curso: el monto total como suma de reclamos

Ahora sí: el monto total del mes. No es una suma de un número fijo de términos, porque el número de reclamos también es aleatorio.

**Definición 11.26** (suma aleatoria y Poisson compuesta). Sean $X_1,X_2,\dots$ iid con distribución $F$ y sea $N$ una variable con valores en $\{0,1,2,\dots\}$, independiente de las $X_i$. La **suma aleatoria** (*random sum*) es $S=X_1+\dots+X_N$, con $S=0$ si $N=0$. Si $N\sim\text{Poi}(\lambda)$, la ley de $S$ se llama **Poisson compuesta** (*compound Poisson*).

*Diagrama: **Cómo se arma el monto total de un mes.** A la izquierda, el sorteo del número de reclamos $N\sim\text{Poi}(4)$, con ramas para $N=0,1,2,3,\dots$ y sus probabilidades $0{,}0183$; $0{,}0733$; $0{,}1465$; $0{,}1954$. La rama $N=0$ lleva directamente a $S=0$, el átomo. Cada rama $N=n\ge1$ lleva a $n$ montos gamma independientes y a su suma, $\text{Gamma}(2n,\,1/750)$. A la derecha, el resultado: la ley de $S$, una barra en cero de alto $0{,}0183$ más una densidad continua con media 6000 y cuantil 95 % cerca de 12 800.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-diagrama-10))

**Teorema 11.27** (ley y generatriz de una suma aleatoria). Con las hipótesis de la definición, y escribiendo $F^{*n}$ para la convolución de $n$ copias de $F$ (con $F^{*0}=\mathbf 1_{[0,\infty)}$, la ley de la constante 0):

(a) $F_S(s)=\sum_{n\ge0}P(N=n)\,F^{*n}(s)$;

(b) $M_S(t)=G_N\bigl(M_X(t)\bigr)$ para todo $t$ con $M_X(t)$ finita y $M_X(t)$ en el dominio de $G_N$. Para la Poisson compuesta, $M_S(t)=\exp\bigl(\lambda(M_X(t)-1)\bigr)$.

**Demostración · [Teorema 11.27](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-teo-compuesta).** (a) Los sucesos $\{N=n\}$ parten $\Omega$. En $\{N=n\}$, $S=X_1+\dots+X_n$, y como $N$ es independiente del vector $(X_1,\dots,X_n)$,

$$
P(S\le s)=\sum_{n\ge0}P(N=n,\ X_1+\dots+X_n\le s)=\sum_{n\ge0}P(N=n)\,P(X_1+\dots+X_n\le s),
$$

y por el [Teorema 11.18](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-teo-conv), aplicado $n-1$ veces, $P(X_1+\dots+X_n\le s)=F^{*n}(s)$.

(b) Del mismo modo, como $e^{tS}\ge0$ y los $\{N=n\}$ son disjuntos,

$$
E(e^{tS})=\sum_{n\ge0}E\bigl(e^{t(X_1+\dots+X_n)}\mathbf 1_{\{N=n\}}\bigr)=\sum_{n\ge0}P(N=n)\,M_X(t)^n=G_N\bigl(M_X(t)\bigr),
$$

usando la independencia de $N$ y las $X_i$ y la [Proposición 11.23](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-producto-transformadas). Con $G_N(u)=e^{\lambda(u-1)}$ sale la fórmula de la Poisson compuesta. $\blacksquare$

∎

**Corolario 11.28** (media y varianza de la Poisson compuesta). Si $N\sim\text{Poi}(\lambda)$ y $M_X$ es finita cerca de cero, con $\mu=E(X)$, entonces $E(S)=\lambda\mu$ y $\operatorname{Var}(S)=\lambda E(X^2)$.

**Demostración · [Corolario 11.28](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-media-var-compuesta).** Sea $K(t)=\ln M_S(t)=\lambda(M_X(t)-1)$. Como $K'=M_S'/M_S$ y $K''=M_S''/M_S-(M_S'/M_S)^2$, en $t=0$ queda $K'(0)=E(S)$ y $K''(0)=E(S^2)-E(S)^2=\operatorname{Var}(S)$. Y derivando $\lambda(M_X(t)-1)$, $K'(0)=\lambda M_X'(0)=\lambda\mu$ y $K''(0)=\lambda M_X''(0)=\lambda E(X^2)$. $\blacksquare$

∎

**Observación 11.29** (La cartera). Con $N\sim\text{Poi}(4)$ y montos $\text{Gamma}(2,\,1/750)$, $E(X^2)=\operatorname{Var}(X)+\mu^2=1\,125\,000+2\,250\,000=3\,375\,000$, así que

$$
E(S)=4\cdot1500=6000,\qquad\operatorname{Var}(S)=4\cdot3\,375\,000=13\,500\,000,\qquad\sigma_S=3674{,}23 .
$$

La generatriz es $M_S(t)=\exp\bigl(4\bigl((1-750t)^{-2}-1\bigr)\bigr)$ para $t<1/750$. Y la ley es explícita, porque la suma de $n$ montos es $\text{Gamma}(2n,\,1/750)$:

$$
P(S=0)=e^{-4}=0{,}0183,\qquad P(S\le s)=e^{-4}+\sum_{n\ge1}e^{-4}\frac{4^n}{n!}\,P\bigl(\text{Gamma}(2n,\,1/750)\le s\bigr).
$$

Sumando la serie con SciPy, $P(S>12\,000)=0{,}0681$ y el cuantil 95 % es 12 801 dólares: un mes de cada veinte el total pasa de 12 800, más del doble de la media. $S$ no es discreta ni continua: es mixta, con un átomo en cero y densidad en $(0,\infty)$, como el pago con deducible del [cap. 5](https://aaramirez.github.io/mate-probabilidad/05-variables-aleatorias.html). De dónde viene cada parte de la varianza es una pregunta del [cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html), y qué tan bien la aproxima una normal, del [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html).

> **Laboratorio interactivo: El monto total: simula con semilla el número de reclamos y sus montos y mira el histograma del total, con su átomo en cero**
>
> Mueve la tasa $\lambda$ del número de reclamos (empieza en 4) y el número de meses simulados, hasta 100 000; los montos son $\text{Gamma}(2,\,1/750)$. La página sortea cada mes con la semilla que se muestra, por tandas, y dibuja el histograma del total con una barra aparte para el átomo $S=0$, junto a la densidad exacta de la serie del teorema. La lectura compara lo simulado con lo exacto: la media con $\lambda\mu$, la varianza con $\lambda E(X^2)$, $P(S=0)$ con $e^{-\lambda}$ y la cola $P(S>12\,000)$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#11-lab-5

> **En la práctica.** **Frecuencia, severidad y la convolución en las aseguradoras.** Las aseguradoras tarifican con el **modelo colectivo** (*collective risk model*) de este capítulo: un modelo de **frecuencia** para el número de reclamos y otro de **severidad** para cada monto, que se combinan en la ley del total. Ese total no suele tener fórmula cerrada, y se calcula de tres maneras: por simulación de Monte Carlo, como el laboratorio; por la **recursión de Panjer** (*Panjer recursion*, 1981), una convolución discreta hecha con astucia; o con la **transformada rápida de Fourier** (*fast Fourier transform*, FFT), que aplica la [Proposición 11.23](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-producto-transformadas) a una versión discretizada de la severidad: transforma, eleva a la generatriz de la frecuencia y antitransforma. En Python, `numpy.convolve` hace la convolución directa y `scipy.signal.fftconvolve` la hace por Fourier, mucho más rápido para listas largas. La misma idea vive en el procesamiento de señales y de imágenes, donde filtrar es convolucionar con un núcleo, y en las redes convolucionales de visión por computador. Los modelos de riesgo y la probabilidad de ruina siguen en [Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html).

## Los estadísticos de orden de una muestra están en Inferencia estadística

El máximo y el mínimo de $X_1,\dots,X_n$ son los extremos de la muestra ordenada $X_{(1)}\le X_{(2)}\le\dots\le X_{(n)}$, los **estadísticos de orden** (*order statistics*). Aquí se calcularon los dos extremos, que salen de [(11.4)](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#eq:prob11-max-min) con una sola intersección de sucesos. La densidad del $k$-ésimo, la ley conjunta de varios, la mediana muestral y el rango, con su papel en la estimación y en los contrastes, están en [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html). Generar variables a partir de uniformes, como hace Box-Muller, se estudia a fondo en [Simulación](https://aaramirez.github.io/mate-simulacion/temario.html).

## Ejercicios

**Ejercicio 11.1** ★☆☆. Demuestra con la convolución discreta que si $X\sim\text{Bin}(m,p)$ e $Y\sim\text{Bin}(n,p)$ son independientes, entonces $X+Y\sim\text{Bin}(m+n,p)$. Hazlo otra vez con generatrices de probabilidades.

**Pista.** La identidad de Vandermonde: $\sum_k\binom mk\binom n{z-k}=\binom{m+n}z$.

**Solución.** $p_{X+Y}(z)=\sum_k\binom mkp^k(1-p)^{m-k}\binom n{z-k}p^{z-k}(1-p)^{n-z+k}=p^z(1-p)^{m+n-z}\sum_k\binom mk\binom n{z-k}$, y por Vandermonde es $\binom{m+n}zp^z(1-p)^{m+n-z}$. Con generatrices: $G_X(s)G_Y(s)=(1-p+ps)^m(1-p+ps)^n=(1-p+ps)^{m+n}$, la generatriz de $\text{Bin}(m+n,p)$, y la generatriz determina la masa. Para la cartera: dos meses independientes con $\text{Bin}(200;\,0{,}02)$ dan $\text{Bin}(400;\,0{,}02)$.

**Ejercicio 11.2** ★★☆. Calcula la densidad de la suma de tres uniformes independientes en $(0,1)$ y comprueba que es continua y con derivada continua.

**Pista.** Convoluciona la triangular con una uniforme: $f_3(z)=\int_{z-1}^{z}f_2(y)\,dy$.

**Solución.** $f_3(z)=z^2/2$ en $[0,1]$; $f_3(z)=(-2z^2+6z-3)/2$ en $[1,2]$; $f_3(z)=(3-z)^2/2$ en $[2,3]$. En $z=1$ los dos trozos valen $1/2$ y tienen derivada 1; en $z=2$, valen $1/2$ y tienen derivada $-1$. El máximo, en $z=3/2$, es $3/4$.

**Ejercicio 11.3** ★★☆. Sean $X_1,\dots,X_n$ iid $\text{Exp}(\lambda)$ y sea $M$ su máximo. Demuestra que $E(M)=\tfrac1\lambda\bigl(1+\tfrac12+\dots+\tfrac1n\bigr)$.

**Pista.** Por la falta de memoria, después del primer fallo quedan $n-1$ exponenciales nuevas: el tiempo entre el $k$-ésimo fallo y el siguiente es el mínimo de $n-k$ exponenciales.

**Solución.** Sean $X_{(1)}<\dots<X_{(n)}$ los valores ordenados. $X_{(1)}$ es el mínimo de $n$ exponenciales, $\text{Exp}(n\lambda)$, con media $1/(n\lambda)$. Por la falta de memoria del [cap. 9](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html), dado lo que pasó hasta $X_{(k)}$, las $n-k$ que siguen vivas empiezan de nuevo, y $X_{(k+1)}-X_{(k)}$ es el mínimo de $n-k$ exponenciales, con media $1/((n-k)\lambda)$. Sumando, $E(M)=\sum_{k=0}^{n-1}\frac1{(n-k)\lambda}=\frac1\lambda\sum_{j=1}^n\frac1j$. Con $n=10$ y $\lambda=1$, $E(M)=2{,}929$.

**Ejercicio 11.4** ★★☆. Sean $X\sim\text{Exp}(\lambda)$ e $Y\sim\text{Exp}(\mu)$ independientes. Demuestra que $P(X<Y)=\lambda/(\lambda+\mu)$ y que el mínimo es independiente del suceso $\{X<Y\}$.

**Pista.** Calcula $P(X<Y,\ \min(X,Y)>t)=\int_t^\infty\lambda e^{-\lambda x}e^{-\mu x}\,dx$.

**Solución.** $P(X<Y,\ X>t)=\int_t^\infty\lambda e^{-\lambda x}P(Y>x)\,dx=\frac{\lambda}{\lambda+\mu}e^{-(\lambda+\mu)t}$. Con $t=0$ sale $P(X<Y)=\lambda/(\lambda+\mu)$, y como $P(\min>t)=e^{-(\lambda+\mu)t}$, la igualdad dice $P(X<Y,\ \min>t)=P(X<Y)\,P(\min>t)$: independencia. En el ejemplo de los tres operarios, el de media 4 minutos es el primero en terminar con probabilidad $\frac{1/4}{1/2}=\frac12$.

**Ejercicio 11.5** ★★☆. Demuestra que si $X$ e $Y$ son independientes con densidades, $Z=XY$ tiene densidad $f_Z(z)=\int f_X(x)\,f_Y(z/x)\,\frac{dx}{|x|}$. Aplícalo a dos uniformes en $(0,1)$.

**Pista.** Usa la variable auxiliar $W=X$ y la inversa $(z,w)\mapsto(w,\,z/w)$.

**Solución.** La inversa $x=w$, $y=z/w$ tiene jacobiano $\det\begin{pmatrix}0&1\\1/w&-z/w^2\end{pmatrix}=-1/w$, y el teorema da $f_{Z,W}(z,w)=f_X(w)f_Y(z/w)/|w|$; se integra en $w$. Con uniformes, el integrando vale $1/x$ cuando $0<x<1$ y $0<z/x<1$, es decir, $z<x<1$: $f_Z(z)=\int_z^1\frac{dx}x=-\ln z$ en $(0,1)$.

**Ejercicio 11.6** ★★★. Sean $X_1,\dots,X_n$ iid $\text{Cauchy}(0,1)$. Demuestra que $\bar X=(X_1+\dots+X_n)/n$ es $\text{Cauchy}(0,1)$ y explica por qué esto no contradice la ley de los grandes números.

**Pista.** $\varphi_{X}(t)=e^{-|t|}$, y $\varphi_{aX}(t)=\varphi_X(at)$. La característica determina la ley (cap. 7).

**Solución.** Por la [Proposición 11.23](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html#prob11-producto-transformadas), $\varphi_{X_1+\dots+X_n}(t)=e^{-n|t|}$, y $\varphi_{\bar X}(t)=e^{-n|t/n|}=e^{-|t|}$, la característica de la $\text{Cauchy}(0,1)$; por la unicidad, $\bar X$ tiene esa ley. La ley de los grandes números del cap. 13 supone que la media de cada sumando existe, y la Cauchy no tiene media: $E|X|=\int\frac{|x|}{\pi(1+x^2)}dx=\infty$.

**Ejercicio 11.7** ★★★. Repite el cálculo de la cartera con el modelo exacto $N\sim\text{Bin}(200;\,0{,}02)$ en lugar de $\text{Poi}(4)$: encuentra $M_S$, $E(S)$, $\operatorname{Var}(S)$ y $P(S=0)$, y compara con la Poisson compuesta.

**Pista.** $G_N(u)=(0{,}98+0{,}02u)^{200}$. Calcula $K(t)=\ln M_S(t)$ y derívala dos veces en cero.

**Solución.** $M_S(t)=\bigl(0{,}98+0{,}02M_X(t)\bigr)^{200}$ y $K(t)=200\ln(0{,}98+0{,}02M_X(t))$. Entonces $K'(0)=200\cdot0{,}02\,\mu=6000$ y $K''(0)=200\bigl(0{,}02E(X^2)-0{,}02^2\mu^2\bigr)=4\cdot3\,375\,000-0{,}08\cdot2\,250\,000=13\,320\,000$. $P(S=0)=0{,}98^{200}=0{,}0176$. La media no cambia, la varianza baja un 1,3 % (la binomial tiene varianza 3,92 y no 4) y el átomo baja de 0,0183 a 0,0176.

**Ejercicio 11.8** ★★☆. Usa el ejemplo de las polares para demostrar que si $X,Y$ son iid $N(0,1)$, entonces $X^2+Y^2\sim\text{Exp}(1/2)$, y deduce $P(X^2+Y^2>4)$.

**Pista.** $X^2+Y^2=R^2$.

**Solución.** Por el ejemplo, $R$ tiene densidad $re^{-r^2/2}$, y $P(R^2>t)=\int_{\sqrt t}^\infty re^{-r^2/2}dr=e^{-t/2}$: $R^2\sim\text{Exp}(1/2)$, que es la $\text{Gamma}(1,1/2)$, es decir, la $\chi^2_2$ del cap. 9. $P(X^2+Y^2>4)=e^{-2}=0{,}1353$: el punto $(X,Y)$ cae fuera del círculo de radio 2 con probabilidad 13,5 %.

## Con la IA

### Prompt para la IA: ¿Qué camino tomo?

```
Dame seis problemas de la forma «encuentra la ley de $g(X,Y)$» con variables y funciones variadas (sumas, cocientes, máximos, cambios a polares, funciones no inyectivas), sin resolverlos. Para cada uno yo diré qué método usaría: preimágenes, jacobiano, jacobiano por trozos, variable auxiliar, función de distribución o producto de generatrices. Corrígeme si elijo un camino que no funciona o uno mucho más largo que otro.
```

### Prompt para la IA: Revisa mi jacobiano

```
Te voy a pasar un cálculo de la densidad de una transformación de un vector aleatorio. Revisa que haya usado el jacobiano de la inversa (o el recíproco del de la función directa), que haya tomado su valor absoluto, que haya escrito bien la región imagen $V$ y que, si integré una variable auxiliar, los límites de integración salgan de esa región. Señala el primer error sin darme el resultado correcto.
```

## La idea clave

Para conocer la ley de una función de un vector aleatorio, en el caso discreto se suma la masa sobre las preimágenes, y en el continuo la densidad se corrige por el jacobiano, que mide cuánto estira la transformación cada trocito de espacio. El máximo y el mínimo de independientes salen de multiplicar funciones de distribución, y el cociente, de una variable auxiliar; dos normales estándar dan, al dividirse, una Cauchy. La suma de dos independientes tiene por ley la convolución de las leyes, que basta con que uno de los dos sumandos tenga densidad para producir una densidad. Las generatrices y las transformadas de Fourier y de Laplace convierten esa convolución en un producto, y con ellas el monto total del mes, una Poisson compuesta, tiene media 6000, varianza 13 500 000 y un átomo en cero. **La ley de una suma de independientes es la convolución de las leyes; en el mundo de las transformadas, un producto.**

## Pruébate

### Pruébate

- **¿Cuál es la masa del máximo de dos dados?**
  Respuesta: $P(M=m)=(2m-1)/36$, para $m=1,\dots,6$.
- **¿Qué jacobiano aparece en la fórmula de la densidad de $Y=g(X)$?**
  Respuesta: El de la inversa $h=g^{-1}$, en valor absoluto: $f_Y(y)=f_X(h(y))\,|J_h(y)|$.
- **¿Cuál es el jacobiano del paso a polares?**
  Respuesta: $r$: una celda $\Delta r\,\Delta\theta$ se convierte en un trozo de corona de área $r\,\Delta r\,\Delta\theta$.
- **Si $X$ y $Y$ son $N(0,1)$ independientes, ¿cómo son $X+Y$ y $X-Y$?**
  Respuesta: Independientes, y cada una $N(0,2)$.
- **¿Qué ley tiene el mínimo de exponenciales independientes de tasas $\lambda_1,\dots,\lambda_n$?**
  Respuesta: $\text{Exp}(\lambda_1+\dots+\lambda_n)$.
- **¿Qué ley tiene el cociente de dos normales estándar independientes?**
  Respuesta: $\text{Cauchy}(0,1)$.
- **¿Qué densidad tiene la suma de dos uniformes independientes en $(0,1)$?**
  Respuesta: La triangular: $z$ en $[0,1]$ y $2-z$ en $[1,2]$.
- **¿Por qué $M_{X+Y}=M_XM_Y$ cuando $X$ e $Y$ son independientes?**
  Respuesta: Porque $e^{t(X+Y)}=e^{tX}e^{tY}$ y la esperanza del producto de funciones de variables independientes es el producto de las esperanzas.
- **¿Cuánto valen la media y la varianza del monto total del mes?**
  Respuesta: $E(S)=\lambda\mu=6000$ y $\operatorname{Var}(S)=\lambda E(X^2)=13\,500\,000$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona la recursión de Panjer y para qué familias de distribuciones del número de reclamos vale?
   Pista: busca «Panjer recursion (a,b,0) class aggregate loss».
2. ¿Por qué la transformada rápida de Fourier calcula la convolución de dos listas de $m$ números en un tiempo del orden de $m\log m$ y no de $m^2$?
   Pista: busca «FFT convolution complexity Cooley-Tukey».
3. ¿Qué son las distribuciones estables y qué tienen en común la normal y la Cauchy cuando se suman copias independientes?
   Pista: busca «stable distribution Lévy normal Cauchy sums».
4. ¿Qué es la familia de Tweedie y por qué la Poisson compuesta con montos gamma se usa en los modelos lineales generalizados de seguros?
   Pista: busca «Tweedie distribution compound Poisson gamma generalized linear model insurance».
5. ¿Qué algoritmo usa NumPy para generar normales y por qué es más rápido que Box-Muller?
   Pista: busca «ziggurat algorithm normal random numbers Marsaglia».

## Para saber más

### Para saber más

- [Convolution of probability distributions](https://en.wikipedia.org/wiki/Convolution_of_probability_distributions) · la convolución de masas y densidades, con los casos conocidos, en inglés
- [Box–Muller transform](https://en.wikipedia.org/wiki/Box%E2%80%93Muller_transform) · la receta de las polares para generar normales y su forma polar de Marsaglia, en inglés
- [Compound Poisson distribution](https://en.wikipedia.org/wiki/Compound_Poisson_distribution) · la Poisson compuesta, su generatriz y sus momentos, en inglés
- [numpy.convolve](https://numpy.org/doc/stable/reference/generated/numpy.convolve.html) · la convolución discreta de la práctica, en inglés
- [scipy.signal.fftconvolve](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.fftconvolve.html) · la convolución por la transformada rápida de Fourier, en inglés
- [Introduction to Probability, de Grinstead y Snell](https://math.dartmouth.edu/~prob/prob/prob.pdf) · libro libre; el capítulo 7 trata las sumas de variables independientes, en inglés

---

# Covarianza, correlación y esperanza condicional

*Un mes con muchos reclamos suele traer un monto total alto, pero no siempre: a veces llegan cinco reclamos chicos y a veces uno enorme. ¿Cuánto dice el número de reclamos sobre el total? Este capítulo mide cómo varían juntas dos variables con la **covarianza** y la **correlación**, demuestra que la correlación nunca pasa de uno con la desigualdad de Cauchy-Schwarz y define la **esperanza condicional**, la mejor predicción de una variable cuando se conoce otra. Con ella, la varianza del monto total se parte en dos pedazos que se pueden nombrar: dos tercios vienen de cuántos reclamos hay y un tercio de cuánto cuesta cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) resumió una variable con su media y su varianza. El [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html) armó la ley conjunta de varias, y el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html), la ley de su suma. Una ley conjunta tiene mucha información, y casi siempre se quiere un resumen. Para un vector el resumen tiene una pieza nueva: cuánto varían **juntas** dos coordenadas. Y aparece una pregunta que una sola variable no puede plantear: si observo $X$, ¿qué es lo mejor que puedo decir de $Y$?

## El valor esperado de un producto de variables independientes

La esperanza es lineal sin condiciones: $E(X+Y)=E(X)+E(Y)$ siempre. Con el producto no pasa lo mismo. Si $X$ vale $\pm1$ con probabilidad $1/2$, entonces $E(X)=0$ pero $E(X\cdot X)=1$. La independencia es lo que permite separar.

**Teorema 12.1** (esperanza del producto de independientes). Si $X$ e $Y$ son independientes e integrables, entonces $XY$ es integrable y

$$
E(XY)=E(X)\,E(Y).\tag{12.1}
$$

En consecuencia, para funciones medibles $g$ y $h$ con $g(X)$ y $h(Y)$ integrables, $E\bigl(g(X)h(Y)\bigr)=E(g(X))\,E(h(Y))$.

La idea: para indicadoras, la fórmula es la definición de independencia; por linealidad vale para variables simples, por convergencia monótona para las no negativas y, separando partes positiva y negativa, para las integrables.

**Demostración · [Teorema 12.1](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-producto).** **Paso 1: indicadoras y simples.** Si $X=\mathbf 1_A$ con $A=\{X\in A'\}$ e $Y=\mathbf 1_B$, la independencia dice $E(\mathbf 1_A\mathbf 1_B)=P(A\cap B)=P(A)P(B)$. Si $X=\sum_ia_i\mathbf 1_{\{X=a_i\}}$ e $Y=\sum_jb_j\mathbf 1_{\{Y=b_j\}}$ toman finitos valores, por la linealidad

$$
E(XY)=\sum_{i,j}a_ib_j\,P(X=a_i,\,Y=b_j)=\sum_{i,j}a_ib_j\,P(X=a_i)P(Y=b_j)=E(X)E(Y).
$$

**Paso 2: no negativas.** Si $X,Y\ge0$, sean $X_n=\min\bigl(n,\,2^{-n}\lfloor2^nX\rfloor\bigr)$ e $Y_n$ la misma función de $Y$. Son simples, crecen con $n$ y tienden a $X$ y a $Y$; además $X_n$ es función de $X$ e $Y_n$ de $Y$, así que son independientes. Por el paso 1, $E(X_nY_n)=E(X_n)E(Y_n)$. Como $X_nY_n\uparrow XY$, el teorema de convergencia monótona ([Teoría de la medida, cap. 7](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html)) da $E(XY)=E(X)E(Y)$ en $[0,\infty]$.

**Paso 3: integrables.** Por el paso 2 aplicado a $|X|$ y $|Y|$, $E|XY|=E|X|\,E|Y|<\infty$: $XY$ es integrable. Escribe $X=X^+-X^-$ e $Y=Y^+-Y^-$; cada parte de $X$ es función de $X$ y cada parte de $Y$ es función de $Y$, así que el paso 2 se aplica a los cuatro productos, y la linealidad da $E(XY)=E(X^+-X^-)\,E(Y^+-Y^-)$.

Para la consecuencia, $g(X)$ y $h(Y)$ son independientes, porque $\{g(X)\in C\}=\{X\in g^{-1}(C)\}$, y se aplica lo anterior. $\blacksquare$

∎

*Diagrama: **La escalera de la demostración.** Cuatro peldaños de abajo arriba, cada uno con la clase de variables y el argumento que lo sube. Indicadoras: la definición de independencia, $P(A\cap B)=P(A)P(B)$. Simples: linealidad de la esperanza. No negativas: aproximar por simples crecientes que siguen siendo funciones de $X$ y de $Y$, y convergencia monótona. Integrables: partes positiva y negativa. Al costado, la advertencia: la recíproca es falsa, $E(XY)=E(X)E(Y)$ no implica independencia.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-1))

Con densidades, el teorema es una línea de Fubini: si $f_{X,Y}(x,y)=f_X(x)f_Y(y)$, como dice el [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html) para independientes, entonces $\iint xy\,f_X(x)f_Y(y)\,dx\,dy=\int xf_X\cdot\int yf_Y$. El [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) usó la consecuencia con $g(x)=e^{tx}$ para multiplicar generatrices.

La recíproca es falsa, y el contraejemplo más simple es una parábola. Si $X$ es uniforme en $\{-1,0,1\}$ e $Y=X^2$, entonces $E(XY)=E(X^3)=0=E(X)E(Y)$, aunque $Y$ es una función de $X$: conocer $X$ determina $Y$ por completo.

## Covarianza y la varianza de una suma

> **Imagínalo así.** Dos personas caminan por un parque. Si cuando una se aleja del centro hacia el norte la otra también tiende a irse al norte, se mueven «a favor»; si tiende a irse al sur, «en contra»; si lo que hace una no dice nada de la otra, en promedio ni una cosa ni la otra. La covarianza promedia el producto de las dos desviaciones respecto del centro: positivo cuando se mueven a favor, negativo cuando se mueven en contra.

**Definición 12.2** (covarianza). Sean $X,Y$ con segundo momento finito, $\mu_X=E(X)$ y $\mu_Y=E(Y)$. Su **covarianza** (*covariance*) es

$$
\operatorname{Cov}(X,Y)=E\bigl((X-\mu_X)(Y-\mu_Y)\bigr)=E(XY)-\mu_X\mu_Y .\tag{12.2}
$$

Si $\operatorname{Cov}(X,Y)=0$, las variables son **no correlacionadas** (*uncorrelated*).

La esperanza existe porque $|XY|\le\tfrac12(X^2+Y^2)$, y la segunda forma sale de desarrollar el producto. Por el teorema de la sección anterior, **independientes implica no correlacionadas**; la parábola muestra que no al revés.

**Proposición 12.3** (propiedades de la covarianza). Para variables con segundo momento finito y constantes $a,b,c,d$:

(a) $\operatorname{Cov}(X,X)=\operatorname{Var}(X)$ y $\operatorname{Cov}(X,Y)=\operatorname{Cov}(Y,X)$;

(b) $\operatorname{Cov}(aX+b,\;cY+d)=ac\,\operatorname{Cov}(X,Y)$: las constantes sumadas no importan;

(c) es bilineal: $\operatorname{Cov}\bigl(\sum_ia_iX_i,\;\sum_jb_jY_j\bigr)=\sum_{i,j}a_ib_j\operatorname{Cov}(X_i,Y_j)$.

**Demostración · [Proposición 12.3](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-cov-prop).** (a) Es la definición. (b) $(aX+b)-E(aX+b)=a(X-\mu_X)$ y lo mismo para $Y$; se saca $ac$ de la esperanza. (c) $\sum_ia_iX_i-E(\cdot)=\sum_ia_i(X_i-\mu_i)$; el producto de dos sumas es la suma doble de los productos, y la esperanza es lineal. $\blacksquare$

∎

**Corolario 12.4** (varianza de una suma)

$$
\operatorname{Var}\Bigl(\sum_{i=1}^nX_i\Bigr)=\sum_{i=1}^n\operatorname{Var}(X_i)+2\sum_{i<j}\operatorname{Cov}(X_i,X_j).\tag{12.3}
$$

En particular, si las $X_i$ son no correlacionadas dos a dos (por ejemplo, independientes), la varianza de la suma es la suma de las varianzas.

**Demostración · [Corolario 12.4](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-var-suma).** Por (a) y (c), $\operatorname{Var}(\sum_iX_i)=\operatorname{Cov}(\sum_iX_i,\sum_jX_j)=\sum_{i,j}\operatorname{Cov}(X_i,X_j)$. Los términos con $i=j$ son las varianzas, y cada par $i\ne j$ aparece dos veces, como $(i,j)$ y como $(j,i)$. $\blacksquare$

∎

> **Laboratorio interactivo: La varianza de una suma: mueve la covarianza y mira el término 2Cov(X, Y) agrandar o achicar la dispersión de X + Y**
>
> Mueve las desviaciones $\sigma_X$ y $\sigma_Y$ y la correlación $\rho$, que fija $\operatorname{Cov}(X,Y)=\rho\,\sigma_X\sigma_Y$. La página simula 20 000 pares normales con la semilla que se muestra y dibuja la nube y el histograma de $X+Y$ con la densidad normal de varianza $\sigma_X^2+\sigma_Y^2+2\operatorname{Cov}(X,Y)$ encima. Unas barras apiladas muestran los tres términos, con $2\operatorname{Cov}$ hacia atrás cuando es negativo. La lectura compara la varianza simulada de la suma con la fórmula. Lleva $\rho$ a $-1$ con $\sigma_X=\sigma_Y$ y mira desaparecer la dispersión.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-3

**Ejemplo 12.5** (la varianza del número de siniestros). El número de siniestros del mes es $N=\mathbf 1_{A_1}+\dots+\mathbf 1_{A_{200}}$, donde $A_i$ es el suceso «la póliza $i$ tiene siniestro», con $P(A_i)=0{,}02$ y pólizas independientes. Cada indicadora tiene varianza $0{,}02\cdot0{,}98=0{,}0196$, y las covarianzas son cero, así que $\operatorname{Var}(N)=200\cdot0{,}0196=3{,}92$, el valor del [cap. 8](https://aaramirez.github.io/mate-probabilidad/08-modelos-discretos.html), ahora sin sumar la serie de la masa.

**Observación 12.6** (La cartera). En el [cap. 3](https://aaramirez.github.io/mate-probabilidad/03-espacios-probabilizados.html), 30 de las 200 pólizas tuvieron siniestro el año pasado y se sacó una muestra de 10 sin reemplazo. Sea $X=\mathbf 1_{B_1}+\dots+\mathbf 1_{B_{10}}$ el número de pólizas con siniestro en la muestra, donde $B_k$ es «la $k$-ésima póliza sacada tuvo siniestro». Cada $P(B_k)=30/200=0{,}15$, pero las indicadoras ya no son independientes: si la primera póliza tuvo siniestro, quedan 29 de 199. Para $k\ne l$,

$$
\operatorname{Cov}(\mathbf 1_{B_k},\mathbf 1_{B_l})=\frac{30}{200}\cdot\frac{29}{199}-0{,}15^2=-\frac{0{,}15\cdot0{,}85}{199}=-0{,}000641 .
$$

La covarianza es **negativa**: sacar una póliza con siniestro hace menos probable la siguiente. Por [(12.3)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-var-suma), con 10 varianzas y 90 pares ordenados,

$$
\operatorname{Var}(X)=10\cdot0{,}1275-90\cdot0{,}000641=1{,}2173,
$$

menor que la varianza $1{,}275$ de la binomial con reemplazo. El factor $\frac{200-10}{200-1}=0{,}955$ que las separa es la **corrección por población finita** (*finite population correction*) de las encuestas.

Para un vector $X=(X_1,\dots,X_n)^\top$ con segundos momentos finitos, todas las covarianzas se ordenan en una matriz.

**Definición 12.7** (matriz de covarianzas). La **matriz de covarianzas** (*covariance matrix*) de $X$ es $\Sigma=E\bigl((X-\mu)(X-\mu)^\top\bigr)$, con $\mu=E(X)$, es decir, $\Sigma_{ij}=\operatorname{Cov}(X_i,X_j)$.

**Proposición 12.8** (la matriz de covarianzas es semidefinida positiva). $\Sigma$ es simétrica y, para todo $a\in\mathbb R^n$, $\operatorname{Var}(a^\top X)=a^\top\Sigma a\ge0$. Para una matriz $A$ de $m\times n$, $Y=AX+b$ tiene media $A\mu+b$ y matriz de covarianzas $A\Sigma A^\top$.

**Demostración · [Proposición 12.8](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-sigma).** La simetría es la de la covarianza. $a^\top X-a^\top\mu=a^\top(X-\mu)$, así que $\operatorname{Var}(a^\top X)=E\bigl(a^\top(X-\mu)(X-\mu)^\top a\bigr)=a^\top\Sigma a$, y una varianza no es negativa. Para $Y$, $Y-E(Y)=A(X-\mu)$ y $E\bigl(A(X-\mu)(X-\mu)^\top A^\top\bigr)=A\Sigma A^\top$, por la linealidad de la esperanza aplicada entrada por entrada. $\blacksquare$

∎

Si $a^\top\Sigma a=0$ para algún $a\ne0$, la variable $a^\top X$ es constante con probabilidad uno: el vector vive en un hiperplano. La normal multivariante del [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html) queda determinada por $\mu$ y $\Sigma$, y los valores propios de $\Sigma$, del [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html), dan los ejes de sus elipses.

## El coeficiente de correlación y la desigualdad de Cauchy-Schwarz

La covarianza depende de las unidades: medir los montos en miles de dólares la divide por mil. Para comparar, se divide por las dos desviaciones.

**Definición 12.9** (coeficiente de correlación). Si $0<\operatorname{Var}(X),\operatorname{Var}(Y)<\infty$, el **coeficiente de correlación** (*correlation coefficient*) de Pearson es

$$
\rho_{XY}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}.
$$

Por la propiedad (b), $\rho_{aX+b,\,cY+d}=\operatorname{sgn}(ac)\,\rho_{XY}$: no cambia con las unidades ni con el origen, salvo el signo. Su límite lo pone una desigualdad que el lector ya vio con vectores.

**Teorema 12.10** (desigualdad de Cauchy-Schwarz). Si $E(X^2)$ y $E(Y^2)$ son finitos,

$$
\bigl(E(XY)\bigr)^2\le E(X^2)\,E(Y^2),\tag{12.4}
$$

con igualdad si y solo si existen $a,b$ no ambos nulos con $aX+bY=0$ con probabilidad uno.

La idea: la función $q(t)=E\bigl((Y-tX)^2\bigr)$ es un polinomio de grado dos que nunca es negativo, así que su discriminante no puede ser positivo.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-cs).** Si $E(X^2)=0$, entonces $X=0$ con probabilidad uno, los dos lados valen cero y $1\cdot X+0\cdot Y=0$. Si $E(X^2)>0$, para todo $t\in\mathbb R$,

$$
0\le q(t)=E\bigl((Y-tX)^2\bigr)=E(Y^2)-2t\,E(XY)+t^2E(X^2).
$$

Un polinomio cuadrático con coeficiente principal positivo que no toma valores negativos tiene discriminante no positivo: $4E(XY)^2-4E(X^2)E(Y^2)\le0$, que es [(12.4)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-cs). Hay igualdad si y solo si el discriminante es cero, es decir, si $q$ tiene una raíz $t_0$: $E\bigl((Y-t_0X)^2\bigr)=0$, que equivale a $Y=t_0X$ con probabilidad uno. Recíprocamente, si $aX+bY=0$ con $b\ne0$, entonces $Y=-(a/b)X$ y $q(-a/b)=0$; si $b=0$, entonces $a\ne0$, $X=0$ y estamos en el primer caso. $\blacksquare$

∎

*Diagrama: **Cauchy-Schwarz con una parábola.** Tres parábolas $q(t)=E\bigl((Y-tX)^2\bigr)$ sobre el eje $t$. La primera queda siempre por encima del eje: discriminante negativo, desigualdad estricta. La segunda toca el eje en un punto $t_0$: discriminante cero, igualdad, y $Y=t_0X$. La tercera, punteada y tachada, cruza el eje: imposible, porque una esperanza de un cuadrado no es negativa. Abajo, la cuenta: discriminante $=4E(XY)^2-4E(X^2)E(Y^2)\le0$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-4))

**Corolario 12.11** (la correlación está entre −1 y 1). $|\rho_{XY}|\le1$, y $|\rho_{XY}|=1$ si y solo si $Y=a+bX$ con probabilidad uno para algunas constantes $a$ y $b\ne0$, con $b$ del signo de $\rho$.

**Demostración · [Corolario 12.11](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-rho-cota).** Aplica el teorema a $X-\mu_X$ e $Y-\mu_Y$: $\operatorname{Cov}(X,Y)^2\le\operatorname{Var}(X)\operatorname{Var}(Y)$, que es $\rho^2\le1$. La igualdad ocurre si y solo si $Y-\mu_Y=t_0(X-\mu_X)$ con probabilidad uno (el caso $X-\mu_X=0$ queda excluido porque $\operatorname{Var}(X)>0$), es decir, $Y=a+bX$ con $b=t_0$ y $a=\mu_Y-t_0\mu_X$. Entonces $\operatorname{Cov}(X,Y)=b\operatorname{Var}(X)$ tiene el signo de $b$, y $b\ne0$ porque $\operatorname{Var}(Y)>0$. $\blacksquare$

∎

El coeficiente mide, entonces, cuán **lineal** es la relación. No mide dependencia en general: la parábola tiene $\rho=0$ y dependencia total.

*Diagrama: **Correlación cero, dependencia total.** Dos nubes de puntos lado a lado. A la izquierda, $X$ uniforme en $(-1,1)$ e $Y=X^2$ con un poco de ruido: una parábola simétrica. A la derecha, puntos uniformes sobre una circunferencia: un anillo. En las dos, la recta de regresión es horizontal y $\rho=0$, y sin embargo conocer $X$ dice muchísimo de $Y$: en la parábola la determina, y en el anillo la deja en dos valores posibles. Debajo, la moraleja: $\rho$ solo ve la parte lineal de la dependencia.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-5))

> **Laboratorio interactivo: Correlación cero sin independencia: arma una nube con forma de parábola y mira que ρ = 0**
>
> $X$ es uniforme en $(-1,1)$ e $Y=(X-c)^2+\varepsilon$, con un ruido normal $\varepsilon$ de desviación que eliges. Mueve el desplazamiento $c$ y el ruido. Con $c=0$ la nube es una parábola simétrica y $\rho=0$ exactamente, aunque $Y$ dependa por completo de $X$; al mover $c$ aparece la covarianza $\operatorname{Cov}(X,Y)=-2c/3$. La lectura da el $\rho$ exacto y el muestral, y una prueba de dependencia: $P(Y>0{,}5)$ frente a $P(Y>0{,}5\mid|X|>0{,}7)$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-2

*Diagrama: **Cinco nubes con correlaciones distintas.** Cinco paneles pequeños con 300 puntos normales cada uno, simulados con semilla 2026, para $\rho=-0{,}9$; $-0{,}5$; $0$; $0{,}5$ y $0{,}9$. Con $\rho$ cerca de $\pm1$ los puntos se aprietan alrededor de una recta, de pendiente negativa o positiva; con $\rho=0$ forman una mancha redonda. Debajo de cada panel, el $\rho$ teórico y el muestral.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-3))

> **Laboratorio interactivo: Nube de puntos con correlación: mueve ρ y mira la nube, la recta de regresión y la curva de esperanza condicional**
>
> Mueve $\rho$ y el número de puntos, y elige el modelo: la normal bivariada, donde la esperanza condicional es una recta, o una relación curva, donde no lo es. La página simula la nube con la semilla que se muestra, dibuja la recta de regresión $\mu_Y+\rho\frac{\sigma_Y}{\sigma_X}(x-\mu_X)$, la curva exacta de $E(Y\mid X=x)$ y las medias de $Y$ por franjas de $x$. La lectura da el $\rho$ teórico y el muestral, y el error cuadrático medio de la recta y de la curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-1

*Diagrama: **La covarianza como un producto interno.** Dos flechas que salen de un mismo punto, de largos $\sigma_X$ y $\sigma_Y$, con un ángulo $\theta$ entre ellas tal que $\cos\theta=\rho$. Su suma, la diagonal del paralelogramo, mide $\sigma_{X+Y}$, y la ley de los cosenos es la fórmula de la varianza de una suma: $\sigma_{X+Y}^2=\sigma_X^2+\sigma_Y^2+2\rho\,\sigma_X\sigma_Y$. Tres casos al costado: ángulo recto ($\rho=0$, las varianzas se suman como en Pitágoras), ángulo cero ($\rho=1$, las desviaciones se suman) y ángulo llano ($\rho=-1$, las desviaciones se restan).* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-2))

La figura no es solo una imagen: en el espacio de las variables centradas con segundo momento finito, $\langle U,V\rangle=E(UV)$ es un producto interno, su norma es la desviación y $\rho$ es el coseno del ángulo. Cauchy-Schwarz es la de siempre, en ese espacio. Que el coeficiente muestral $r_n$ de $n$ pares iid se acerque a $\rho$ cuando $n$ crece se escribe $r_n\xrightarrow{P}\rho$, la convergencia en probabilidad que el [cap. 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html) justifica.

## Esperanza condicional: caso discreto y con densidad

> **Imagínalo así.** Un tasador mira las fotos del choque antes de que llegue la factura del taller. No sabe el monto exacto, pero con lo que ve hace su mejor estimación. Si mañana ve otras fotos, estima otra cosa. La esperanza condicional es esa regla: a cada información posible le asigna el promedio de lo que puede pasar con esa información.

El [cap. 10](https://aaramirez.github.io/mate-probabilidad/10-vectores-aleatorios.html) definió la masa condicional $p_{Y\mid X}(y\mid x)=p_{X,Y}(x,y)/p_X(x)$ y la densidad condicional $f_{Y\mid X}(y\mid x)=f_{X,Y}(x,y)/f_X(x)$. Cada una es una ley de probabilidad en $y$, para cada $x$ fijo, y tiene su media.

**Definición 12.12** (esperanza condicional). Sea $Y$ integrable. En el caso discreto, para cada $x$ con $p_X(x)>0$, y en el caso con densidad conjunta, para cada $x$ con $f_X(x)>0$,

$$
E(Y\mid X=x)=\sum_yy\,p_{Y\mid X}(y\mid x)\qquad\text{o}\qquad E(Y\mid X=x)=\int y\,f_{Y\mid X}(y\mid x)\,dy .
$$

Si $m(x)=E(Y\mid X=x)$, la **esperanza condicional** (*conditional expectation*) de $Y$ dado $X$ es la variable aleatoria $E(Y\mid X)=m(X)$.

Hay que distinguir las dos cosas: $E(Y\mid X=x)$ es un número para cada $x$, una función; $E(Y\mid X)$ es esa función evaluada en la variable $X$, y por lo tanto es **aleatoria**. Antes de ver $X$ no se sabe qué predicción se va a hacer.

**Ejemplo 12.13** (un dado y la suma de dos). Sea $X$ el primer dado y $Z=X+D_2$ la suma con un segundo dado independiente. Dado $X=x$, $Z$ es uniforme en $\{x+1,\dots,x+6\}$, así que $E(Z\mid X)=X+3{,}5$. Al revés, dado $Z=z$, los pares $(x,z-x)$ posibles son igualmente probables y simétricos, así que $E(X\mid Z=z)=z/2$: si los dos dados suman 9, el primero vale en promedio 4,5. Las dos funciones son rectas, pero no son inversas una de la otra: predecir en un sentido no es despejar la predicción en el otro.

**Ejemplo 12.14** (romper un palo dos veces). Un palo de largo 1 se rompe en un punto uniforme $X$, y el trozo de la izquierda se rompe otra vez en un punto uniforme $Y$ de $(0,X)$. La densidad conjunta es $f(x,y)=\frac1x$ en $0<y<x<1$. Dado $X=x$, $Y$ es uniforme en $(0,x)$, así que $E(Y\mid X)=X/2$. La marginal de $Y$ es $f_Y(y)=\int_y^1\frac{dx}x=-\ln y$, y

$$
E(X\mid Y=y)=\int_y^1x\cdot\frac{1/x}{-\ln y}\,dx=\frac{1-y}{-\ln y},\qquad 0<y<1 .
$$

Esta curva no es una recta: vale $0{,}317$ en $y=0{,}05$, $0{,}541$ en $y=0{,}25$ y $0{,}949$ en $y=0{,}9$. Vuelve en la sección de la regresión.

**Observación 12.15** (La cartera). El monto total del mes es $S=X_1+\dots+X_N$, con $N\sim\text{Poi}(4)$ y montos $\text{Gamma}(2,\,1/750)$ independientes de $N$, como en el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html). Dado $N=n$, $S$ es la suma de $n$ montos independientes, con media $1500n$ y varianza $1\,125\,000\,n$. Así

$$
E(S\mid N)=1500\,N,\qquad\operatorname{Var}(S\mid N)=1\,125\,000\,N .
$$

Saber que el mes trajo 6 reclamos cambia la predicción del total de 6000 a 9000 dólares, y también su incertidumbre.

*Diagrama: **El monto total según el número de reclamos.** Una nube de meses simulados con $N$ en el eje horizontal, de 0 a 10, y $S$ en el vertical, en miles de dólares: columnas de puntos, una por valor de $N$, cada vez más altas y más anchas. Sobre cada columna, un punto rojo en $E(S\mid N=n)=1500n$ y una barra de $\pm$ una desviación condicional, $\sqrt{1\,125\,000\,n}$. Los puntos rojos caen en la recta $1500n$; las barras se alargan como $\sqrt n$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-6))

## Las leyes de la esperanza total y de la varianza total, demostradas

Si se promedian las predicciones condicionales con el peso de cada información, se recupera la media sin condicionar. Es la versión con medias de la ley de probabilidad total del [cap. 4](https://aaramirez.github.io/mate-probabilidad/04-probabilidad-condicional.html).

**Teorema 12.16** (ley de la esperanza total). Si $Y$ es integrable, $E\bigl(E(Y\mid X)\bigr)=E(Y)$. Más en general, para toda $h$ acotada (o con $h(X)Y$ integrable),

$$
E\bigl(h(X)\,E(Y\mid X)\bigr)=E\bigl(h(X)\,Y\bigr).\tag{12.5}
$$

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-total).** **Caso discreto.** Con $m(x)=\sum_yy\,p_{X,Y}(x,y)/p_X(x)$,

$$
E\bigl(h(X)m(X)\bigr)=\sum_xh(x)\,m(x)\,p_X(x)=\sum_x\sum_yh(x)\,y\,p_{X,Y}(x,y)=E\bigl(h(X)Y\bigr),
$$

donde el cambio del orden de las sumas está permitido porque la serie doble converge absolutamente cuando $h(X)Y$ es integrable.

**Caso con densidad.** Igual, con integrales y Fubini: $\int h(x)\Bigl(\int y\frac{f_{X,Y}(x,y)}{f_X(x)}dy\Bigr)f_X(x)\,dx=\iint h(x)\,y\,f_{X,Y}(x,y)\,dy\,dx$.

Con $h=1$ sale $E(m(X))=E(Y)$. $\blacksquare$

∎

La igualdad [(12.5)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-propiedad) es la propiedad que caracteriza a la esperanza condicional, y la que se generaliza en Probabilidades avanzadas. Dice que el error $Y-E(Y\mid X)$ tiene media cero **contra cualquier función de $X$**: $E\bigl(h(X)(Y-m(X))\bigr)=0$.

**Corolario 12.17** (media de una suma aleatoria). Si $N$ toma valores en $\{0,1,2,\dots\}$ y es independiente de las $X_i$ iid integrables con media $\mu$, la suma $S=X_1+\dots+X_N$ tiene $E(S)=E(N)\,\mu$.

**Demostración · [Corolario 12.17](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-wald).** Dado $N=n$, $S$ es la suma de $n$ variables independientes de $N$, así que $E(S\mid N=n)=n\mu$ y $E(S\mid N)=N\mu$. La ley de la esperanza total da $E(S)=E(N\mu)=\mu E(N)$. (Para aplicarla con $S$ integrable, se hace primero con $|X_i|$, que da $E\sum_{i\le N}|X_i|=E(N)E|X_1|$, finito si $E(N)<\infty$.) $\blacksquare$

∎

Para la varianza hace falta la varianza condicional: $\operatorname{Var}(Y\mid X)=E\bigl((Y-m(X))^2\mid X\bigr)=E(Y^2\mid X)-m(X)^2$, la varianza de la ley condicional, evaluada en $X$.

**Teorema 12.18** (ley de la varianza total). Si $E(Y^2)<\infty$,

$$
\operatorname{Var}(Y)=E\bigl(\operatorname{Var}(Y\mid X)\bigr)+\operatorname{Var}\bigl(E(Y\mid X)\bigr).\tag{12.6}
$$

La idea: la dispersión total es la que queda dentro de cada grupo más la que hay entre las medias de los grupos.

**Demostración · [Teorema 12.18](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-var-total).** Sea $m=m(X)=E(Y\mid X)$. Por la ley de la esperanza total aplicada a $Y^2$ y a $Y$,

$$
\operatorname{Var}(Y)=E(Y^2)-E(Y)^2=E\bigl(E(Y^2\mid X)\bigr)-E(m)^2 .
$$

Como $E(Y^2\mid X)=\operatorname{Var}(Y\mid X)+m^2$,

$$
\operatorname{Var}(Y)=E\bigl(\operatorname{Var}(Y\mid X)\bigr)+E(m^2)-E(m)^2=E\bigl(\operatorname{Var}(Y\mid X)\bigr)+\operatorname{Var}(m).
$$

$m$ tiene segundo momento finito porque, por Cauchy-Schwarz aplicada a la ley condicional, $m(x)^2\le E(Y^2\mid X=x)$, y la esperanza de lo de la derecha es $E(Y^2)$. $\blacksquare$

∎

**Corolario 12.19** (varianza de una suma aleatoria). Con las hipótesis del corolario anterior y $\sigma^2=\operatorname{Var}(X_i)$ y $E(N^2)$ finitos, $\operatorname{Var}(S)=E(N)\,\sigma^2+\operatorname{Var}(N)\,\mu^2$. Si $N\sim\text{Poi}(\lambda)$, $\operatorname{Var}(S)=\lambda\sigma^2+\lambda\mu^2=\lambda E(X^2)$.

**Demostración · [Corolario 12.19](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-var-suma-aleatoria).** $\operatorname{Var}(S\mid N)=N\sigma^2$ y $E(S\mid N)=N\mu$. Por el teorema, $\operatorname{Var}(S)=E(N\sigma^2)+\operatorname{Var}(N\mu)=E(N)\sigma^2+\mu^2\operatorname{Var}(N)$. Para la Poisson, $E(N)=\operatorname{Var}(N)=\lambda$. $\blacksquare$

∎

**Observación 12.20** (La cartera). Con $\lambda=4$, $\mu=1500$ y $\sigma^2=1\,125\,000$:

$$
\operatorname{Var}(S)=\underbrace{4\cdot1\,125\,000}_{E[\operatorname{Var}(S\mid N)]\,=\,4\,500\,000}+\underbrace{4\cdot1500^2}_{\operatorname{Var}(E[S\mid N])\,=\,9\,000\,000}=13\,500\,000 .
$$

Es la varianza que el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html) obtuvo derivando la generatriz, pero ahora partida en dos con nombre. **Dos tercios** de la varianza del total vienen de no saber **cuántos** reclamos habrá, y un tercio de no saber **cuánto** cuesta cada uno. Para reducir la incertidumbre del mes, conocer el número de reclamos vale el doble que conocer los montos. Con el modelo exacto $N\sim\text{Bin}(200;\,0{,}02)$, $\operatorname{Var}(N)=3{,}92$ y la varianza baja a $4\,500\,000+3{,}92\cdot2\,250\,000=13\,320\,000$.

*Diagrama: **La varianza total en barras.** Una barra horizontal de largo proporcional a $13\,500\,000$, partida en dos tramos: $E[\operatorname{Var}(S\mid N)]=4\,500\,000$, rotulado «dentro: cuánto cuesta cada reclamo», y $\operatorname{Var}(E[S\mid N])=9\,000\,000$, rotulado «entre: cuántos reclamos hay». Debajo, la barra de la simulación de la práctica, con 100 000 meses y semilla 2026: $4\,469\,927$ y $8\,990\,184$, que suman la varianza simulada $13\,460\,111$. A la derecha, la fracción: dos tercios.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-7))

> **Laboratorio interactivo: Varianza total en barras: separa la varianza en la media de las varianzas condicionales y la varianza de las medias, y mueve cuán distintos son los grupos**
>
> Elige el ejemplo. Con «tres grupos», mueve la separación entre las medias de tres grupos y la dispersión dentro de cada uno: la página simula 6000 datos con la semilla que se muestra, los dibuja por grupo y parte su varianza en las dos barras. Con «monto total», mueve $\lambda$ y la forma $\alpha$ de los montos gamma, con media fija de 1500 dólares: las barras son $\lambda\sigma^2=\lambda\mu^2/\alpha$ y $\lambda\mu^2$, junto a las de 20 000 meses simulados. La lectura da las dos partes, su suma y la fracción de la varianza que explican los grupos.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-4

### Práctica (en la terminal): La varianza total del monto del mes

Vas a simular 100 000 meses de la cartera y a partir la varianza del total en la parte que viene del número de reclamos y la que viene de los montos. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `varianza_total.py` dentro de `probabilidad`. En NumPy, la gamma se da con la escala, `scale = 1/λ = 750`.

```
"""El monto total del mes (Poisson compuesta) y la ley de la varianza total.

Uso: python varianza_total.py
"""
import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(2026)
meses, lam = 100_000, 4
forma, escala = 2, 750                       # monto Gamma(2, tasa 1/750): en NumPy, scale = 750
mu, var_x = forma * escala, forma * escala**2

N = rng.poisson(lam, meses)                                 # número de reclamos de cada mes
S = np.array([rng.gamma(forma, escala, n).sum() for n in N])  # monto total de cada mes

print(f"media de S:   simulada {S.mean():10.1f}   fórmula {lam * mu:10.1f}")
print(f"varianza:     simulada {S.var():10.0f}   fórmula {lam * (var_x + mu**2):10.0f}")
print(f"P(S = 0):     simulada {np.mean(S == 0):.4f}   fórmula {np.exp(-lam):.4f}")
print(f"cuantil 95 %: {np.quantile(S, 0.95):.0f}    P(S > 12000) = {np.mean(S > 12000):.4f}")

# Ley de la varianza total, con las medias y varianzas condicionales por grupos de N
valores, cuenta = np.unique(N, return_counts=True)
peso = cuenta / meses
media_c = np.array([S[N == n].mean() for n in valores])     # E(S | N = n), estimada
var_c = np.array([S[N == n].var() for n in valores])        # Var(S | N = n), estimada
dentro = np.sum(peso * var_c)                               # E[Var(S | N)]
entre = np.sum(peso * (media_c - S.mean())**2)              # Var(E[S | N])
print(f"E[Var(S|N)]:  simulada {dentro:10.0f}   fórmula {lam * var_x:10.0f}")
print(f"Var(E[S|N]):  simulada {entre:10.0f}   fórmula {lam * mu**2:10.0f}")
print(f"suma:         {dentro + entre:10.0f}   (= varianza simulada {S.var():.0f})")
print(f"fracción que viene del número de reclamos: {entre / S.var():.3f}")
print(f"correlación de N y S: {np.corrcoef(N, S)[0, 1]:.4f}   fórmula {np.sqrt(2 / 3):.4f}")

fig, (a, b) = plt.subplots(1, 2, figsize=(10, 4))
a.hist(S[S > 0], bins=80, density=True, color="tab:blue", alpha=0.6)
a.set_title(f"Monto total del mes; P(S = 0) = {np.mean(S == 0):.4f}")
a.set_xlabel("dólares")
muestra = rng.choice(meses, 3000, replace=False)
b.scatter(N[muestra] + rng.uniform(-0.2, 0.2, 3000), S[muestra], s=3, alpha=0.3)
b.plot(valores, media_c, "o-", color="tab:red", label="E(S | N = n) simulada")
b.plot(valores, mu * valores, "k--", label="1500 n")
b.set_xlabel("número de reclamos N")
b.set_ylabel("S")
b.legend()
plt.tight_layout()
plt.savefig("varianza_total.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python varianza_total.py
```

3. Mira la tabla de la terminal y la figura `varianza_total.png`.

**Qué observar:** la media simulada es 5973,3 contra 6000, la varianza 13 460 111 contra 13 500 000 y $P(S=0)=0{,}0186$ contra $e^{-4}=0{,}0183$; el cuantil 95 % sale 12 795 y $P(S>12\,000)=0{,}0682$. La varianza se parte en $E[\operatorname{Var}(S\mid N)]\approx4\,469\,927$, lo que aportan los montos, y $\operatorname{Var}(E[S\mid N])\approx8\,990\,184$, lo que aporta el número de reclamos: las dos suman exactamente la varianza simulada, y la segunda es el 66,8 % del total. En la figura de la derecha, las medias por columna caen sobre la recta $1500n$, y la correlación de $N$ y $S$ sale $0{,}8172$, cerca de $\sqrt{2/3}=0{,}8165$.

## Regresión: la esperanza condicional como el mejor predictor cuadrático

Si hay que adivinar $Y$ con un número fijo y se paga el cuadrado del error, el mejor número es $E(Y)$, y lo que se paga es $\operatorname{Var}(Y)$ ([cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html)). Si antes se puede mirar $X$, se puede adivinar con una función $h(X)$. ¿Cuál es la mejor?

**Teorema 12.21** (la esperanza condicional es el mejor predictor). Sea $E(Y^2)<\infty$ y $m(X)=E(Y\mid X)$. Para toda función $h$ con $E\bigl(h(X)^2\bigr)<\infty$,

$$
E\bigl((Y-h(X))^2\bigr)=E\bigl((Y-m(X))^2\bigr)+E\bigl((m(X)-h(X))^2\bigr).\tag{12.7}
$$

En consecuencia, $m(X)$ minimiza el **error cuadrático medio** (*mean squared error*) entre todos los predictores $h(X)$, y es el único minimizador salvo un conjunto de probabilidad cero.

La idea: el error de $m$ es ortogonal a toda función de $X$, por [(12.5)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-propiedad), así que el error de $h$ se descompone como en Pitágoras.

**Demostración · [Teorema 12.21](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-mejor).** Escribe $Y-h(X)=\bigl(Y-m(X)\bigr)+\bigl(m(X)-h(X)\bigr)$ y desarrolla el cuadrado:

$$
E\bigl((Y-h)^2\bigr)=E\bigl((Y-m)^2\bigr)+2E\bigl((Y-m)(m-h)\bigr)+E\bigl((m-h)^2\bigr).
$$

La función $g(X)=m(X)-h(X)$ tiene segundo momento finito (el de $m(X)$ lo es por la demostración de la varianza total), así que $g(X)Y$ es integrable por Cauchy-Schwarz, y [(12.5)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-propiedad) con $h=g$ da $E\bigl(g(X)(Y-m(X))\bigr)=0$. El término cruzado desaparece y queda [(12.7)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-pitagoras). El último sumando es no negativo y vale cero solo si $h(X)=m(X)$ con probabilidad uno. $\blacksquare$

∎

*Diagrama: **La esperanza condicional como proyección ortogonal.** Un plano horizontal rotulado «funciones de $X$» y un vector $Y$ que sale del origen hacia arriba y en diagonal. Su proyección ortogonal sobre el plano es $E(Y\mid X)$; el segmento vertical que los une, $Y-E(Y\mid X)$, forma un ángulo recto con el plano. Otro punto del plano, $h(X)$, une con $Y$ por un segmento más largo: la hipotenusa de un triángulo rectángulo cuyos catetos son el error de la proyección y la distancia de $h(X)$ a ella. Al costado, la misma figura leída como la varianza total: $\operatorname{Var}(Y)=\operatorname{Var}(E(Y\mid X))+E(\operatorname{Var}(Y\mid X))$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-8))

La función $x\mapsto E(Y\mid X=x)$ se llama **función de regresión** (*regression function*) de $Y$ sobre $X$. Con $h$ constante igual a $E(Y)$, [(12.7)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-pitagoras) vuelve a dar la ley de la varianza total: el error de predecir con la media, $\operatorname{Var}(Y)$, es el error de la regresión, $E[\operatorname{Var}(Y\mid X)]$, más lo que la regresión gana, $\operatorname{Var}(E(Y\mid X))$. Las proyecciones ortogonales en espacios con producto interno están en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html).

La función de regresión puede ser complicada. Si solo se permiten rectas, el problema es más modesto y tiene una solución que solo usa medias, varianzas y la covarianza.

**Proposición 12.22** (el mejor predictor lineal). Sea $0<\operatorname{Var}(X)<\infty$ y $E(Y^2)<\infty$. Entre los predictores $a+bX$, el error cuadrático medio es mínimo con

$$
b^*=\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}=\rho\,\frac{\sigma_Y}{\sigma_X},\qquad a^*=\mu_Y-b^*\mu_X,
$$

y ese mínimo vale $\sigma_Y^2(1-\rho^2)$.

**Demostración · [Proposición 12.22](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-lineal).** Con $\tilde X=X-\mu_X$ e $\tilde Y=Y-\mu_Y$, el error es $E\bigl((\tilde Y-b\tilde X-c)^2\bigr)$ con $c=a+b\mu_X-\mu_Y$. Como $\tilde X$ e $\tilde Y$ tienen media cero, desarrollando

$$
E\bigl((\tilde Y-b\tilde X)^2\bigr)+c^2=\sigma_Y^2-2b\operatorname{Cov}(X,Y)+b^2\sigma_X^2+c^2 .
$$

Se minimiza con $c=0$ y, completando el cuadrado en $b$, con $b=\operatorname{Cov}(X,Y)/\sigma_X^2$. El valor mínimo es $\sigma_Y^2-\operatorname{Cov}(X,Y)^2/\sigma_X^2=\sigma_Y^2(1-\rho^2)$. $\blacksquare$

∎

Así se lee $\rho^2$: es la fracción de la varianza de $Y$ que explica la mejor recta. Y como la regresión es el mejor predictor entre **todas** las funciones, hay una cadena de errores:

$$
\underbrace{\operatorname{Var}(Y)}_{\text{constante}}\;\ge\;\underbrace{\sigma_Y^2(1-\rho^2)}_{\text{recta}}\;\ge\;\underbrace{E\bigl(\operatorname{Var}(Y\mid X)\bigr)}_{E(Y\mid X)} .\tag{12.8}
$$

La segunda desigualdad es una igualdad exactamente cuando la función de regresión es una recta.

*Diagrama: **Tres predictores y sus errores.** Tres barras horizontales que se acortan de arriba abajo, con el ejemplo del palo roto: predecir $X$ con la constante $E(X)=1/2$ cuesta $\operatorname{Var}(X)=1/12\approx0{,}0833$; con la mejor recta, $\tfrac27+\tfrac67Y$, cuesta $1/21\approx0{,}0476$; con $E(X\mid Y)=\frac{1-Y}{-\ln Y}$, cuesta $0{,}0457$. Al costado, el mismo trío para la cartera, donde las dos últimas barras miden lo mismo, $4\,500\,000$, porque $E(S\mid N)=1500N$ ya es una recta.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-9))

**Ejemplo 12.23** (el palo roto: la recta no alcanza). En el palo roto, $\operatorname{Var}(X)=1/12$, $E(Y)=1/4$, $\operatorname{Var}(Y)=E(X^2/12)+\operatorname{Var}(X/2)=\tfrac1{36}+\tfrac1{48}=\tfrac7{144}$ por la varianza total, y $\operatorname{Cov}(X,Y)=E\bigl(X\,E(Y\mid X)\bigr)-\tfrac12\cdot\tfrac14=E(X^2/2)-\tfrac18=\tfrac1{24}$. Para predecir $X$ a partir de $Y$, la mejor recta tiene $b^*=\frac{1/24}{7/144}=\frac67$ y $a^*=\frac12-\frac67\cdot\frac14=\frac27$, con $\rho^2=3/7$ y error $\frac1{12}\cdot\frac47=\frac1{21}=0{,}0476$. La función de regresión $\frac{1-y}{-\ln y}$ tiene error $\tfrac13-\ln\tfrac43=0{,}0457$, un 4 % menor. La recta además se equivoca de forma visible: en $y=0{,}9$ predice $1{,}057$, un largo imposible para un palo de largo 1, mientras que la regresión da $0{,}949$.

**Observación 12.24** (La cartera). Para predecir el total con el número de reclamos, $E(S\mid N)=1500N$ ya es una recta, así que la recta de regresión coincide con la esperanza condicional. Su pendiente es $\operatorname{Cov}(N,S)/\operatorname{Var}(N)$, con $\operatorname{Cov}(N,S)=E\bigl(N\,E(S\mid N)\bigr)-E(N)E(S)=1500E(N^2)-4\cdot6000=1500\cdot20-24\,000=6000$, y $6000/4=1500$. La correlación es

$$
\rho_{NS}=\frac{6000}{\sqrt{4\cdot13\,500\,000}}=\sqrt{\tfrac23}=0{,}8165,
$$

y $\rho^2=2/3$ es la misma fracción de la varianza total que explica el número de reclamos. El error de la mejor predicción es $13\,500\,000\cdot\tfrac13=4\,500\,000$, que es $E[\operatorname{Var}(S\mid N)]$: en la cadena [(12.8)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-cadena), las dos últimas barras son iguales.

> **Laboratorio interactivo: El mejor predictor: dibuja una función h(x), mira su error cuadrático medio y arrástrala hasta comprobar que el mínimo es E(Y | X)**
>
> La nube, de 1500 puntos simulados con la semilla que se muestra, viene de un modelo con $X$ uniforme en $(0,1)$, una función de regresión $E(Y\mid X=x)$ conocida (una poligonal con nodos en $0$, $0{,}25$, $0{,}5$, $0{,}75$ y $1$) y un ruido de desviación $0{,}12$. Tu predictor $h$ es otra poligonal con nodos en los mismos puntos: arrástralos en la gráfica, o elige un nodo y mueve su altura con el deslizador. La lectura da el error cuadrático medio de $h$, el de la esperanza condicional (el mínimo posible, $E[\operatorname{Var}(Y\mid X)]$) y la diferencia, que es $E[(m(X)-h(X))^2]$, como dice el teorema. Los botones ponen la constante $E(Y)$, la mejor recta o la esperanza condicional, para comparar los tres errores de la cadena [(12.8)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-cadena).
>
> Arrastra los nodos de la poligonal naranja hacia arriba o hacia abajo, o elige un nodo y mueve su altura.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-lab-5

> **En la práctica.** **Covarianza, regresión y varianza total en los sistemas.** La matriz de covarianzas es la materia prima de la teoría de carteras de Markowitz (1952): la varianza de una cartera con pesos $w$ es $w^\top\Sigma w$, y diversificar funciona porque las covarianzas negativas o pequeñas achican ese número. En las pruebas A/B de las plataformas web, el método **CUPED** (*Controlled-experiment Using Pre-Experiment Data*, Deng y coautores, 2013) resta a la métrica del experimento la mejor predicción lineal hecha con datos de antes del experimento; la varianza baja en el factor $1-\rho^2$ de este capítulo, y con ella el tamaño de muestra que hace falta. En seguros, la varianza total separa la variabilidad entre asegurados de la variabilidad de cada uno, que es la base de la teoría de la credibilidad que se estudia en [Matemática actuarial](https://aaramirez.github.io/mate-matematica-actuarial/temario.html). En Python, `numpy.cov` y `numpy.corrcoef` calculan las versiones muestrales, `statsmodels` ajusta regresiones lineales, y los modelos de aprendizaje automático entrenados con error cuadrático, desde la regresión lineal hasta los árboles de gradiente, intentan aproximar justamente $E(Y\mid X)$.

## La función generatriz de momentos de un vector

Las generatrices del [cap. 7](https://aaramirez.github.io/mate-probabilidad/07-esperanza-y-momentos.html) tienen una versión para vectores, con tantos argumentos como coordenadas.

**Definición 12.25** (generatriz de momentos de un vector). La **generatriz de momentos** (*moment generating function*) de $X=(X_1,\dots,X_n)^\top$ es

$$
M_X(t)=E\bigl(e^{t^\top X}\bigr)=E\bigl(e^{t_1X_1+\dots+t_nX_n}\bigr),\qquad t\in\mathbb R^n,
$$

cuando es finita en un entorno de $t=0$.

**Proposición 12.26** (propiedades de la generatriz conjunta). Si $M_X$ es finita en un entorno de cero:

(a) **marginales:** $M_{X_1}(s)=M_X(s,0,\dots,0)$, y en general $M_{a^\top X}(u)=M_X(ua)$;

(b) **momentos:** $\dfrac{\partial M_X}{\partial t_i}(0)=E(X_i)$ y $\dfrac{\partial^2M_X}{\partial t_i\,\partial t_j}(0)=E(X_iX_j)$;

(c) **independencia:** si las coordenadas son independientes, $M_X(t)=\prod_iM_{X_i}(t_i)$; y recíprocamente, si $M_X$ factoriza así en un entorno de cero, las coordenadas son independientes.

**Demostración · [Proposición 12.26](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-fgm-prop).** (a) Es sustituir: $e^{t^\top X}$ con $t=ua$ es $e^{u\,a^\top X}$. (b) Supón $M_X$ finita en el cubo $(-2\delta,2\delta)^n$. Como $e^{\delta|x|}\le e^{\delta x}+e^{-\delta x}$, el producto $e^{\delta\sum_i|X_i|}$ está acotado por una suma de $2^n$ términos $e^{t^\top X}$ con $t\in\{\pm\delta\}^n$, todos integrables. Para $|t_i|<\delta/2$, las derivadas $X_ie^{t^\top X}$ y $X_iX_je^{t^\top X}$ están acotadas por una constante por $e^{\delta\sum_i|X_i|}$, porque $|x|e^{-\delta|x|/2}$ es acotada; por convergencia dominada se puede derivar bajo la esperanza, como en una variable. Derivando $e^{t^\top X}$ respecto de $t_i$ sale $X_ie^{t^\top X}$, y otra vez respecto de $t_j$, $X_iX_je^{t^\top X}$; en $t=0$ quedan $E(X_i)$ y $E(X_iX_j)$. (c) Si son independientes, $e^{t^\top X}=\prod_ie^{t_iX_i}$ es un producto de funciones de variables independientes, y el [Teorema 12.1](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#prob12-producto) da el producto de las esperanzas. Para la recíproca, el producto $\prod_iM_{X_i}(t_i)$ es la generatriz de un vector con las mismas marginales y coordenadas independientes; si las dos generatrices coinciden en un entorno de cero, el **teorema de unicidad** para vectores (la generatriz finita cerca de cero determina la ley conjunta) dice que los dos vectores tienen la misma ley, y por lo tanto las coordenadas de $X$ son independientes. La unicidad se enuncia aquí y se demuestra, con la función característica, en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html). $\blacksquare$

∎

*Diagrama: **Lo que sale de la generatriz conjunta.** Una caja central, $M_{X,Y}(s,t)=E(e^{sX+tY})$, con cuatro flechas. Hacia arriba, «poner $t=0$»: la marginal $M_X(s)$. Hacia la derecha, «poner $s=t$»: la generatriz de la suma, $M_{X+Y}(t)$. Hacia abajo, «derivar en $s$ y en $t$ en el origen»: $E(XY)$ y, con las medias, la covarianza. Hacia la izquierda, «¿factoriza como $M_X(s)M_Y(t)$?»: independencia, con la unicidad como puente.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#12-diagrama-10))

**Observación 12.27** (La cartera). Para el par $(N,S)$ del monto total, separando según $N$ como en el [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html),

$$
M_{N,S}(u,t)=E\bigl(e^{uN}M_X(t)^N\bigr)=\exp\bigl(4\,(e^uM_X(t)-1)\bigr),\qquad M_X(t)=(1-750t)^{-2}.
$$

Con $K=\ln M_{N,S}=4(e^uM_X(t)-1)$, la derivada cruzada en el origen es la covarianza (para el logaritmo de la generatriz, $\partial^2K/\partial u\,\partial t(0)=E(NS)-E(N)E(S)$): $\partial^2K/\partial u\,\partial t=4e^uM_X'(t)$, que en $(0,0)$ vale $4\cdot1500=6000$, como en la sección de la regresión. Y $M_{N,S}(u,t)$ no es $M_N(u)M_S(t)$: $N$ y $S$ no son independientes, lo que nadie dudaba.

## La esperanza condicional respecto de una σ-álgebra está en Probabilidades avanzadas

Aquí $E(Y\mid X)$ se definió con masas o densidades condicionales, lo que deja fuera casos que importan: el vector $(X,Y)$ puede no tener densidad conjunta, o $X$ puede ser una trayectoria entera. La teoría general condiciona respecto de una σ-álgebra $\mathcal G$ ($\sigma(X)$, la información que da $X$, es la que se usó aquí): $E(Y\mid\mathcal G)$ es la única variable $\mathcal G$-medible que cumple $E(\mathbf 1_GY)=E(\mathbf 1_GE(Y\mid\mathcal G))$ para todo $G\in\mathcal G$, la propiedad [(12.5)](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html#eq:prob12-propiedad) con indicadoras. Su existencia sale del teorema de Radon-Nikodym o de la proyección ortogonal en $L^2$ ([Teoría de la medida](https://aaramirez.github.io/medida/08-espacios-lp.html)), y es la base de las martingalas. Todo eso está en [Probabilidades avanzadas](https://aaramirez.github.io/mate-probabilidades-avanzadas/temario.html); la regresión lineal múltiple con varios predictores, en [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html).

## Ejercicios

**Ejercicio 12.1** ★☆☆. Calcula $\operatorname{Var}(S-1500N)$ con los valores de la cartera y explica por qué da $E[\operatorname{Var}(S\mid N)]$.

**Pista.** $\operatorname{Var}(S-1500N)=\operatorname{Var}(S)+1500^2\operatorname{Var}(N)-2\cdot1500\operatorname{Cov}(N,S)$.

**Solución.** $13\,500\,000+2\,250\,000\cdot4-3000\cdot6000=13\,500\,000+9\,000\,000-18\,000\,000=4\,500\,000$. Es el error del mejor predictor: $S-1500N=S-E(S\mid N)$, que tiene media cero y varianza $E\bigl((S-m(N))^2\bigr)=E[\operatorname{Var}(S\mid N)]$.

**Ejercicio 12.2** ★☆☆. Demuestra que $\rho_{aX+b,\,cY+d}=\operatorname{sgn}(ac)\,\rho_{XY}$ para $a,c\ne0$. ¿Cambia la correlación entre el número de reclamos y el monto total si el monto se mide en miles de dólares?

**Pista.** Usa la propiedad (b) de la covarianza y $\sigma_{aX+b}=|a|\sigma_X$.

**Solución.** $\operatorname{Cov}(aX+b,cY+d)=ac\operatorname{Cov}(X,Y)$ y $\sigma_{aX+b}\sigma_{cY+d}=|a||c|\sigma_X\sigma_Y$; el cociente es $\frac{ac}{|ac|}\rho_{XY}$. No cambia: con $c=1/1000>0$, sigue siendo $0{,}8165$.

**Ejercicio 12.3** ★★☆. Sea $X$ uniforme en $(-1,1)$ e $Y=(X-c)^2$. Calcula $\operatorname{Cov}(X,Y)$ y di para qué $c$ las variables son no correlacionadas. ¿Son independientes para ese $c$?

**Pista.** $E(X)=E(X^3)=0$ y $E(X^2)=1/3$.

**Solución.** $\operatorname{Cov}(X,Y)=E\bigl(X(X-c)^2\bigr)=E(X^3)-2cE(X^2)+c^2E(X)=-2c/3$. Son no correlacionadas solo con $c=0$, y entonces $Y=X^2$ depende por completo de $X$: por ejemplo, $P(Y\le1/4)=1/2$, pero $P(Y\le1/4\mid X>1/2)=0$.

**Ejercicio 12.4** ★★☆. Sean $U_1,U_2$ uniformes independientes en $(0,1)$, $M$ su máximo y $m$ su mínimo. Calcula $\operatorname{Cov}(M,m)$ y $\rho_{Mm}$.

**Pista.** $Mm=U_1U_2$, así que $E(Mm)=E(U_1)E(U_2)$. Las leyes de $M$ y $m$ están en el cap. 11: $\text{Beta}(2,1)$ y $\text{Beta}(1,2)$.

**Solución.** $E(Mm)=1/4$, $E(M)=2/3$ y $E(m)=1/3$, así que $\operatorname{Cov}(M,m)=\tfrac14-\tfrac29=\tfrac1{36}$. Las dos varianzas valen $1/18$, y $\rho_{Mm}=\frac{1/36}{1/18}=\frac12$: el máximo y el mínimo están correlacionados positivamente, aunque las $U_i$ sean independientes.

**Ejercicio 12.5** ★★☆. Con la ley de la varianza total, calcula $\operatorname{Var}(S)$ para el modelo exacto $N\sim\text{Bin}(200;\,0{,}02)$ y la fracción que viene del número de reclamos. Compara con el ejercicio del cap. 11 que hizo la cuenta con la generatriz.

**Pista.** $E(N)=4$, $\operatorname{Var}(N)=3{,}92$.

**Solución.** $E[\operatorname{Var}(S\mid N)]=4\cdot1\,125\,000=4\,500\,000$ y $\operatorname{Var}(E[S\mid N])=1500^2\cdot3{,}92=8\,820\,000$. La suma, $13\,320\,000$, es la del [cap. 11](https://aaramirez.github.io/mate-probabilidad/11-transformaciones-y-sumas.html), y la fracción del número de reclamos es $8\,820\,000/13\,320\,000=0{,}662$, un poco menos de dos tercios.

**Ejercicio 12.6** ★★☆. En el palo roto, comprueba la ley de la esperanza total calculando $E(X)$ de dos maneras: directamente y como $E\bigl(E(X\mid Y)\bigr)=\int_0^1\frac{1-y}{-\ln y}(-\ln y)\,dy$.

**Pista.** El integrando se simplifica.

**Solución.** Directamente, $E(X)=1/2$. Por la esperanza total, $\int_0^1(1-y)\,dy=1/2$. Los logaritmos se cancelan: la densidad marginal $-\ln y$ es justo el denominador de la esperanza condicional.

**Ejercicio 12.7** ★★★. En el caso discreto, demuestra que $E\bigl(g(X)Y\mid X\bigr)=g(X)\,E(Y\mid X)$ para $g$ acotada, y que si $X$ e $Y$ son independientes, $E(Y\mid X)=E(Y)$. Deduce que $E(Y\mid X)=E(Y)$ implica $\operatorname{Cov}(X,Y)=0$, y muestra con un ejemplo que la recíproca es falsa.

**Pista.** Dado $X=x$, $g(X)$ vale la constante $g(x)$. Para la covarianza, usa la esperanza total con $h(x)=x$.

**Solución.** $E(g(X)Y\mid X=x)=\sum_yg(x)\,y\,p_{Y\mid X}(y\mid x)=g(x)E(Y\mid X=x)$. Si son independientes, $p_{Y\mid X}(y\mid x)=p_Y(y)$ y la media condicional es $E(Y)$. Si $E(Y\mid X)=E(Y)$, entonces $E(XY)=E\bigl(X\,E(Y\mid X)\bigr)=E(X)E(Y)$. La recíproca falla: con $X$ uniforme en $\{-1,0,1\}$ e $Y=X^2$, $\operatorname{Cov}(X,Y)=0$, pero $E(Y\mid X)=X^2$ no es la constante $E(Y)=2/3$.

**Ejercicio 12.8** ★★★. Sea $M_{N,S}(u,t)=\exp\bigl(4(e^uM_X(t)-1)\bigr)$. Comprueba que $M_{N,S}(u,0)$ es la generatriz de $\text{Poi}(4)$ y $M_{N,S}(0,t)$ la de la Poisson compuesta del cap. 11, y usa la derivada segunda en $t$ de $\ln M_{N,S}$ para recuperar $\operatorname{Var}(S)$.

**Pista.** $M_X(0)=1$, $M_X'(0)=1500$ y $M_X''(0)=E(X^2)=3\,375\,000$.

**Solución.** $M_{N,S}(u,0)=\exp(4(e^u-1))$, la de $\text{Poi}(4)$; $M_{N,S}(0,t)=\exp(4(M_X(t)-1))$, la de la Poisson compuesta. Con $K=4(e^uM_X(t)-1)$, $\partial^2K/\partial t^2=4e^uM_X''(t)$, que en el origen vale $4\cdot3\,375\,000=13\,500\,000=\operatorname{Var}(S)$.

## Con la IA

### Prompt para la IA: ¿Correlación o dependencia?

```
Dame seis pares de variables aleatorias definidas con fórmulas (algunas independientes, algunas dependientes con correlación cero, algunas con correlación negativa), sin decirme cuál es cuál. Para cada par yo calcularé la covarianza y diré si son independientes. Corrígeme con un suceso concreto cuyo cálculo muestre la dependencia cuando diga que son independientes y no lo sean.
```

### Prompt para la IA: Revisa mi descomposición de la varianza

```
Te voy a pasar un cálculo de la ley de la varianza total para un modelo con una variable de grupo (por ejemplo, un número aleatorio de sumandos o una mezcla de poblaciones). Revisa que haya calculado bien la media y la varianza condicionales como funciones de la variable de grupo, que haya tomado la esperanza de la varianza condicional y la varianza de la media condicional, y no al revés, y que las dos partes sumen la varianza total. Señala el primer error sin darme el resultado.
```

## La idea clave

La esperanza de un producto de independientes es el producto de las esperanzas; la covarianza mide cuánto se aparta de eso, y con ella la varianza de una suma lleva el término $2\operatorname{Cov}$, positivo o negativo. La correlación es la covarianza sin unidades, y la desigualdad de Cauchy-Schwarz la encierra entre $-1$ y $1$, con los extremos solo para relaciones lineales exactas; correlación cero no es independencia. La esperanza condicional promedia $Y$ con la información de $X$: su media es la de $Y$, la varianza se parte en la que queda dentro de cada valor de $X$ y la que hay entre las medias, y entre todas las funciones de $X$ es la que predice con menor error cuadrático. En la cartera, el número de reclamos explica dos tercios de la varianza del total. **La esperanza condicional es la mejor predicción de una variable con la información de otra.**

## Pruébate

### Pruébate

- **¿Qué condición basta para que $E(XY)=E(X)E(Y)$? ¿Es necesaria?**
  Respuesta: La independencia (con $X$ e $Y$ integrables). No es necesaria: $X$ uniforme en $\{-1,0,1\}$ e $Y=X^2$ cumplen la igualdad y son dependientes.
- **¿Cuánto vale $\operatorname{Var}(X+Y)$?**
  Respuesta: $\operatorname{Var}(X)+\operatorname{Var}(Y)+2\operatorname{Cov}(X,Y)$.
- **¿Por qué la varianza del número de pólizas con siniestro en una muestra sin reemplazo es menor que la binomial?**
  Respuesta: Porque las indicadoras de cada extracción tienen covarianza negativa: $-p(1-p)/(N-1)$.
- **¿Qué dice $|\rho|=1$?**
  Respuesta: Que $Y=a+bX$ con probabilidad uno, con $b$ del signo de $\rho$.
- **¿Qué diferencia hay entre $E(Y\mid X=x)$ y $E(Y\mid X)$?**
  Respuesta: La primera es un número para cada $x$; la segunda es esa función evaluada en $X$, una variable aleatoria.
- **¿Qué dice la ley de la varianza total?**
  Respuesta: $\operatorname{Var}(Y)=E[\operatorname{Var}(Y\mid X)]+\operatorname{Var}(E[Y\mid X])$.
- **¿Qué fracción de la varianza del monto total viene del número de reclamos?**
  Respuesta: Dos tercios: $9\,000\,000$ de $13\,500\,000$.
- **¿Qué error cuadrático medio tiene la mejor recta para predecir $Y$ con $X$?**
  Respuesta: $\sigma_Y^2(1-\rho^2)$.
- **¿Cuándo coinciden la mejor recta y la esperanza condicional?**
  Respuesta: Cuando la función de regresión $E(Y\mid X=x)$ es una recta, como en la cartera, donde $E(S\mid N)=1500N$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué miden los coeficientes de correlación de Spearman y de Kendall y cuándo conviene usarlos en lugar del de Pearson?
   Pista: busca «Spearman Kendall rank correlation vs Pearson».
2. ¿Qué es la paradoja de Simpson y qué tiene que ver con promediar medias condicionales con pesos distintos?
   Pista: busca «Simpson's paradox law of total expectation weights».
3. ¿Por qué se llama «regresión» y qué observó Francis Galton con las estaturas de padres e hijos?
   Pista: busca «Galton regression toward the mean heights 1886».
4. ¿Qué es la información mutua y por qué detecta dependencias que la correlación no ve?
   Pista: busca «mutual information versus correlation nonlinear dependence».
5. ¿Qué dice el lema de Doob-Dynkin sobre las variables que son funciones de otra?
   Pista: busca «Doob–Dynkin lemma sigma(X)-measurable function of X».

## Para saber más

### Para saber más

- [Law of total variance](https://en.wikipedia.org/wiki/Law_of_total_variance) · la ley de la varianza total, su demostración y su lectura como varianza explicada, en inglés
- [Conditional expectation](https://en.wikipedia.org/wiki/Conditional_expectation) · la esperanza condicional, desde el caso discreto hasta la σ-álgebra, en inglés
- [Cauchy–Schwarz inequality](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality) · la desigualdad en sus versiones algebraica y probabilística, en inglés
- [numpy.cov](https://numpy.org/doc/stable/reference/generated/numpy.cov.html) · la matriz de covarianzas muestral en NumPy, en inglés
- [numpy.corrcoef](https://numpy.org/doc/stable/reference/generated/numpy.corrcoef.html) · el coeficiente de correlación muestral, en inglés
- [Regresión lineal en statsmodels](https://www.statsmodels.org/stable/regression.html) · mínimos cuadrados y sus diagnósticos en Python, en inglés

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

---

# Distribución de formas cuadráticas

*Una suma de cuadrados de normales es chi-cuadrado, pero casi ninguna suma de cuadrados que aparece en la práctica es así de simple: la suma de los cuadrados de las desviaciones a la media, la suma de cuadrados entre grupos o la de los residuos de una regresión son formas cuadráticas XᵀAX en un vector normal. Este capítulo dice cuándo una de ellas es chi-cuadrado (cuando la matriz es una proyección), cuándo una forma lineal y una cuadrática son independientes, cuándo lo son dos formas cuadráticas (el teorema de Craig) y cuándo una suma de cuadrados se parte en pedazos chi-cuadrado independientes (el teorema de Cochran). Todo se reduce a una imagen: proyectar un vector normal sobre subespacios perpendiculares.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html) dedujo la chi-cuadrado como suma de cuadrados de normales estándar independientes, $Z^\top Z$. Aquí se reemplaza la identidad por una matriz cualquiera, $X^\top AX$, y el vector por uno normal con media y covarianza, $X\sim N_n(\mu,\Sigma)$, como en el [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html). Las herramientas de álgebra lineal son el teorema espectral, el rango y las proyecciones ortogonales; se usan sin demostrarlas y se enlazan a [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html).

## Formas cuadráticas en vectores normales

> **Imagínalo así.** Una linterna en el techo proyecta la sombra de una vara sobre el piso. La vara, su sombra y la línea vertical que las une forman un triángulo rectángulo: el largo de la vara al cuadrado es la sombra al cuadrado más la altura al cuadrado. Si la vara se lanza al azar con una ley normal, la sombra y la altura son dos números al azar que se reparten el largo al cuadrado. Este capítulo trata de esa repartición: cuánto se lleva cada pedazo, cuándo cada uno es chi-cuadrado y cuándo uno no le dice nada al otro.

**Definición 16.1** (forma cuadrática). Sea $A$ una matriz real de $n\times n$ y $X=(X_1,\dots,X_n)^\top$ un vector aleatorio. La variable $X^\top AX=\sum_{i,j}a_{ij}X_iX_j$ es una **forma cuadrática** (*quadratic form*) en $X$. Como $X^\top AX=X^\top\frac{A+A^\top}2X$, en adelante $A$ es **simétrica**. Una forma lineal es $BX$, con $B$ de $p\times n$.

La suma de cuadrados $\sum X_i^2$ es la forma de $A=I$. La suma de los cuadrados de las desviaciones, $\sum(X_i-\bar X)^2$, es la forma de $I-J/n$, donde $J$ es la matriz de unos: $(I-J/n)X$ es el vector de desviaciones $X_i-\bar X$ y la matriz es simétrica e idempotente. Y $X_1X_2$ es la forma de la matriz con $\frac12$ fuera de la diagonal y ceros en ella.

*Diagrama: **Tres formas, tres tipos de curvas de nivel.** Las curvas $x^\top Ax=c$ en el plano para una matriz definida positiva (elipses concéntricas), una semidefinida de rango uno (pares de rectas paralelas, porque la forma solo mira una dirección) y una indefinida (hipérbolas, azules donde la forma es positiva y naranjas donde es negativa). Debajo de cada una, sus valores propios: sus signos deciden la forma de las curvas.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-2))

**Teorema 16.2** (media de una forma cuadrática). Si $E(X)=\mu$ y $\operatorname{Cov}(X)=\Sigma$, entonces $E(X^\top AX)=\operatorname{tr}(A\Sigma)+\mu^\top A\mu$, sin importar la distribución de $X$.

La idea: un número es su propia traza, y la traza deja rotar los factores de un producto.

**Demostración · [Teorema 16.2](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-media).** Como $X^\top AX$ es un número, $X^\top AX=\operatorname{tr}(X^\top AX)=\operatorname{tr}(AXX^\top)$. La traza y la esperanza son lineales y conmutan, así que $E(X^\top AX)=\operatorname{tr}\big(A\,E(XX^\top)\big)$, y $E(XX^\top)=\Sigma+\mu\mu^\top$ ([cap. 12](https://aaramirez.github.io/mate-probabilidad/12-momentos-de-vectores.html)). Queda $\operatorname{tr}(A\Sigma)+\operatorname{tr}(A\mu\mu^\top)=\operatorname{tr}(A\Sigma)+\mu^\top A\mu$. $\blacksquare$

∎

La media no pide normalidad; la distribución, sí. Para conocerla se diagonaliza $A$.

**Teorema 16.3** (la forma como suma ponderada de chi-cuadrado). Sea $X\sim N_n(0,I)$ y $A=Q\Lambda Q^\top$, con $Q$ ortogonal y $\Lambda=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$. Entonces

$$
X^\top AX\;\overset{d}{=}\;\lambda_1Y_1^2+\cdots+\lambda_nY_n^2,\tag{16.1}
$$

con $Y_1,\dots,Y_n$ normales estándar independientes. En consecuencia, $\operatorname{Var}(X^\top AX)=2\operatorname{tr}(A^2)$ y

$$
M_{X^\top AX}(t)=\prod_{i=1}^n(1-2t\lambda_i)^{-1/2}=\det(I-2tA)^{-1/2}\tag{16.2}
$$

para $|t|<1/(2\max_i|\lambda_i|)$.

**Demostración · [Teorema 16.3](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-diag).** El teorema espectral da $Q$ y $\Lambda$ ([Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html)). Sea $Y=Q^\top X$. Por las transformaciones lineales del [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html), $Y\sim N_n(0,Q^\top Q)=N_n(0,I)$, y $X^\top AX=X^\top Q\Lambda Q^\top X=Y^\top\Lambda Y=\sum\lambda_iY_i^2$. Los $\lambda_iY_i^2$ son independientes, con varianza $\lambda_i^2\cdot2$, y $\sum\lambda_i^2=\operatorname{tr}(\Lambda^2)=\operatorname{tr}(A^2)$. Por el [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html), $E(e^{t\lambda_iY_i^2})=(1-2t\lambda_i)^{-1/2}$ si $2t\lambda_i<1$; el producto de estos factores es [(16.2)](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#eq:prob16-mgf), porque $\det(I-2tA)=\det(Q(I-2t\Lambda)Q^\top)=\prod(1-2t\lambda_i)$. $\blacksquare$

∎

*Diagrama: **Diagonalizar es rotar.** Cuatro cajas en cadena: $X\sim N_n(0,I)$; $A=Q\Lambda Q^\top$ por el teorema espectral; $Y=Q^\top X$, que sigue siendo normal estándar porque rotar no la cambia; y $X^\top AX=\sum\lambda_iY_i^2$. Debajo, lo que sale gratis: la media $\operatorname{tr}(A)$, la varianza $2\operatorname{tr}(A^2)$, la generatriz $\det(I-2tA)^{-1/2}$ y, con media y covarianza, $E(X^\top AX)=\operatorname{tr}(A\Sigma)+\mu^\top A\mu$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-3))

Con media y covarianza generales se pasa al caso anterior con $W=\Sigma^{-1/2}(X-\mu)\sim N_n(0,I)$: la forma $(X-\mu)^\top A(X-\mu)=W^\top(\Sigma^{1/2}A\Sigma^{1/2})W$ es una suma ponderada de $\chi^2_1$ con los valores propios de $\Sigma^{1/2}A\Sigma^{1/2}$, que son los de $A\Sigma$. Y si $\mu\neq0$, escribiendo $X=\mu+V$, $X^\top AX=V^\top AV+2\mu^\top AV+\mu^\top A\mu$; el término cuadrático y el lineal no están correlacionados, porque los momentos de orden tres de $V$ son cero, así que $\operatorname{Var}(X^\top AX)=2\operatorname{tr}(A\Sigma A\Sigma)+4\mu^\top A\Sigma A\mu$.

**Ejemplo 16.4** (una forma que cambia de signo). Con $X\sim N_2(0,I)$ y $Q=X_1^2+4X_1X_2+X_2^2$, la matriz es $A=\begin{pmatrix}1&2\\2&1\end{pmatrix}$, con valores propios $3$ y $-1$. Entonces $Q\overset d=3Y_1^2-Y_2^2$: $E(Q)=\operatorname{tr}A=2$ y $\operatorname{Var}(Q)=2(9+1)=20$. No es chi-cuadrado ni de ninguna familia con nombre; es una **chi-cuadrado generalizada** (*generalized chi-squared distribution*).

> **Laboratorio interactivo: La media de una forma: elige Σ y A y mira la media tr(AΣ) frente a la media de XᵀAX simulada**
>
> Mueve las desviaciones $\sigma_1$, $\sigma_2$, la correlación $\rho$ y las tres entradas de $A$. Arriba, la nube de 2500 vectores $X\sim N_2(0,\Sigma)$ coloreada por el signo de $X^\top AX$; abajo, el histograma de 20 000 valores con la línea continua en $\operatorname{tr}(A\Sigma)$ y la punteada en la media simulada. La lectura da también la varianza $2\operatorname{tr}(A\Sigma A\Sigma)$ y los valores propios de $A\Sigma$, los pesos de la suma ponderada.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-3

## La forma es chi-cuadrado si y solo si la matriz es idempotente: condiciones necesarias y suficientes

Por [(16.1)](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#eq:prob16-diag), $X^\top AX$ es chi-cuadrado cuando los pesos $\lambda_i$ son ceros y unos. Una matriz simétrica con valores propios $0$ y $1$ es una **proyección ortogonal** (*orthogonal projection*): simétrica e **idempotente** (*idempotent*), $A^2=A$. El recíproco es el contenido del teorema.

**Teorema 16.5** (chi-cuadrado si y solo si idempotente). Sea $X\sim N_n(0,I)$ y $A$ simétrica. Entonces $X^\top AX\sim\chi^2_r$ para algún $r$ si y solo si $A^2=A$. En ese caso $r=\operatorname{rango}(A)=\operatorname{tr}(A)$.

La idea: las dos generatrices son potencias de polinomios en $t$; si coinciden cerca de cero, los polinomios son iguales, y sus raíces dicen cuáles son los valores propios.

**Demostración · [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem).** (⇐) Si $A^2=A$ y $Av=\lambda v$ con $v\neq0$, entonces $\lambda v=A^2v=\lambda^2v$, así que $\lambda\in\{0,1\}$. Si $r$ valores propios valen $1$, [(16.1)](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#eq:prob16-diag) da $X^\top AX\overset d=Y_1^2+\cdots+Y_r^2\sim\chi^2_r$, y $r$ es el número de valores propios no nulos, es decir, el rango, y también la suma de los valores propios, la traza.

(⇒) Si $X^\top AX\sim\chi^2_r$, las generatrices coinciden cerca de $0$: $\prod_i(1-2t\lambda_i)^{-1/2}=(1-2t)^{-r/2}$. Elevando a $-2$, $\prod_{i=1}^n(1-2t\lambda_i)=(1-2t)^r$ en un intervalo alrededor de $0$. Los dos lados son polinomios en $t$; si coinciden en infinitos puntos, son el mismo polinomio. Las raíces del lado derecho son $t=\frac12$ con multiplicidad $r$; las del izquierdo, los $\frac1{2\lambda_i}$ con $\lambda_i\neq0$. Así, exactamente $r$ de los $\lambda_i$ son no nulos, y todos valen $1$; los demás son $0$. Entonces $A=Q\Lambda Q^\top$ con $\Lambda^2=\Lambda$, y $A^2=Q\Lambda^2Q^\top=A$. $\blacksquare$

∎

*Diagrama: **Proyectar y aplicar Pitágoras.** El subespacio $V$, imagen de la proyección $P$, dibujado como un plano. Desde el origen salen $X$ y su proyección $PX$ sobre el plano; el residuo $(I-P)X$ va de la punta de $PX$ a la de $X$, en ángulo recto con el plano. Como $P$ es simétrica e idempotente, $X^\top P(I-P)X=0$, y $\|X\|^2=X^\top PX+X^\top(I-P)X$. Con $X$ normal estándar, una $\chi^2_n$ se parte en una $\chi^2_r$ y una $\chi^2_{n-r}$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-1))

Una proyección de rango $r$ se escribe $A=VV^\top$, con $V$ de $n\times r$ y columnas ortonormales; entonces $X^\top AX=\|V^\top X\|^2$, la longitud al cuadrado de las $r$ coordenadas de $X$ en una base de la imagen. Con media, el mismo cálculo da una no central.

**Corolario 16.6** (con media y con covarianza). (a) Si $X\sim N_n(\mu,I)$ y $A$ es simétrica e idempotente de rango $r$, entonces $X^\top AX\sim\chi^2_r(\delta)$ con $\delta=\mu^\top A\mu$. (b) Si $X\sim N_n(\mu,\Sigma)$ con $\Sigma$ definida positiva y $A\Sigma A=A$, entonces $X^\top AX\sim\chi^2_r(\mu^\top A\mu)$ con $r=\operatorname{rango}(A)$; si $\mu=0$, la condición $A\Sigma A=A$ también es necesaria.

**Demostración · [Corolario 16.6](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem-media).** (a) Con $A=VV^\top$, $V^\top X\sim N_r(V^\top\mu,V^\top V)=N_r(V^\top\mu,I)$, y $X^\top AX=\|V^\top X\|^2\sim\chi^2_r(\|V^\top\mu\|^2)$ por la definición del cap. 15, con $\|V^\top\mu\|^2=\mu^\top VV^\top\mu=\mu^\top A\mu$. (b) Sea $W=\Sigma^{-1/2}X\sim N_n(\Sigma^{-1/2}\mu,I)$ y $C=\Sigma^{1/2}A\Sigma^{1/2}$, simétrica, de modo que $X^\top AX=W^\top CW$. Como $\Sigma^{1/2}$ es invertible, $C^2=C$ equivale a $\Sigma^{1/2}A\Sigma A\Sigma^{1/2}=\Sigma^{1/2}A\Sigma^{1/2}$, es decir, a $A\Sigma A=A$, y $\operatorname{rango}(C)=\operatorname{rango}(A)$. Por (a), $W^\top CW\sim\chi^2_r(\delta)$ con $\delta=\mu^\top\Sigma^{-1/2}C\Sigma^{-1/2}\mu=\mu^\top A\mu$. Si $\mu=0$, el [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem) aplicado a $W^\top CW$ da la necesidad. $\blacksquare$

∎

Con $\mu\neq0$ la condición también es necesaria, pero la prueba compara generatrices con exponenciales y no se hace aquí. El caso más usado de (b) es $A=\Sigma^{-1}$: la **distancia de Mahalanobis** (*Mahalanobis distance*) al cuadrado, $(X-\mu)^\top\Sigma^{-1}(X-\mu)$, es $\chi^2_n$, porque $\Sigma^{-1}\Sigma\Sigma^{-1}=\Sigma^{-1}$. Por eso los detectores de anomalías con esa distancia usan cuantiles de la chi-cuadrado como umbral.

*Diagrama: **Lo que la media no ve.** Tres matrices de $6\times6$, dibujadas por las barras de sus valores propios. La proyección, con valores $1,1,1,0,0,0$, da $\chi^2_3$: media $3$, varianza $6$. La matriz con valores $1{,}5$, $0{,}5$ y $1$ tiene la misma media, $3$, pero varianza $7$, y no es chi-cuadrado. Y $2P$, con valores $2,2,2$, es $2\chi^2_3$: media $6$ y varianza $24$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-5))

> **Laboratorio interactivo: Proyecciones e idempotencia: elige una matriz de proyección y mira el histograma de la forma cuadrática ajustarse a una chi-cuadrado con tantos grados como su rango**
>
> Elige la matriz $A$ (una proyección sobre un subespacio de dimensión $k$ al azar, $J/n$, $I-J/n$, o dos que no son idempotentes) y mueve $n$ y $k$. La gráfica muestra el histograma de 10 000 valores de $X^\top AX$ con $X\sim N_n(0,I)$ y, encima, la densidad $\chi^2_r$ con $r$ el rango de $A$. La lectura dice si $A^2=A$, da los valores propios y compara con la chi-cuadrado mediante la distancia de **Kolmogorov-Smirnov** (*Kolmogorov-Smirnov statistic*), la mayor diferencia entre la función de distribución empírica y la teórica.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-1

### Práctica (en la terminal): Idempotente o no: la prueba de Kolmogorov-Smirnov

Vas a simular $x^\top Ax$ para cuatro matrices de $6\times6$, dos idempotentes y dos que no, y a medir con `scipy.stats.kstest` cuánto se alejan de la chi-cuadrado con grados igual al rango. Trabaja en la carpeta `probabilidad` del [cap. 1](https://aaramirez.github.io/mate-probabilidad/01-naturaleza-de-la-probabilidad.html), con el entorno activado:

```
# Windows
cd $HOME\probabilidad
.venv\Scripts\activate

# macOS y Linux
cd ~/probabilidad
source .venv/bin/activate
```

1. Guarda este programa como `formas_cuadraticas.py` y ejecútalo con `python formas_cuadraticas.py`.

```
"""La forma cuadrática x^T A x con x ~ N(0, I): chi-cuadrado cuando A es idempotente, y no cuando no lo es.

Uso: python formas_cuadraticas.py
"""
import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

rng = np.random.default_rng(2026)
n, k, N = 6, 3, 20000
Q, _ = np.linalg.qr(rng.standard_normal((n, n)))   # base ortonormal al azar de R^6
V = Q[:, :k]                                       # un subespacio de dimensión 3
casos = {
    "P = VV^T": V @ V.T,
    "I - J/n": np.eye(n) - np.ones((n, n)) / n,
    "V diag(1.5, 0.5, 1) V^T": V @ np.diag([1.5, 0.5, 1.0]) @ V.T,
    "2P": 2 * V @ V.T,
}
X = rng.standard_normal((N, n))                    # N vectores normales estándar, uno por fila

fig, ejes = plt.subplots(2, 2, figsize=(9, 6), sharex=True)
for (nombre, A), ax in zip(casos.items(), ejes.ravel()):
    idem = np.allclose(A @ A, A)
    r = np.linalg.matrix_rank(A)
    q = np.einsum("ij,jk,ik->i", X, A, X)          # x^T A x para cada fila
    ks = stats.kstest(q, stats.chi2(r).cdf)
    print(f"{nombre:24s} idempotente={str(idem):5s} rango={r} traza={np.trace(A):.2f} "
          f"media={q.mean():.3f} var={q.var(ddof=1):6.3f}  KS: D={ks.statistic:.4f} p={ks.pvalue:.3g}")
    x = np.linspace(0.01, 20, 400)
    ax.hist(q, bins=80, range=(0, 20), density=True, alpha=0.5)
    ax.plot(x, stats.chi2(r).pdf(x), lw=2)
    ax.set_title(f"{nombre}: frente a chi-cuadrado({r})", fontsize=10)
plt.tight_layout()
plt.savefig("formas_cuadraticas.png", dpi=120)
plt.show()
```

2. Mira la salida y la figura `formas_cuadraticas.png`. En esta máquina, la salida fue:

```
P = VV^T                 idempotente=True  rango=3 traza=3.00 media=2.970 var= 5.934  KS: D=0.0064 p=0.38
I - J/n                  idempotente=True  rango=5 traza=5.00 media=4.975 var= 9.852  KS: D=0.0052 p=0.642
V diag(1.5, 0.5, 1) V^T  idempotente=False rango=3 traza=3.00 media=2.961 var= 6.787  KS: D=0.0271 p=3.38e-13
2P                       idempotente=False rango=3 traza=6.00 media=5.940 var=23.738  KS: D=0.3083 p=0
```

**Qué observar:** las dos idempotentes tienen media y varianza cercanas a $r$ y $2r$, y una distancia $D$ de Kolmogorov-Smirnov del orden de $1/\sqrt N\approx0{,}007$, con un valor p grande. La tercera tiene la misma traza que la primera, y por eso la misma media, pero su varianza es cercana a $7$ y no a $6$, y con 20 000 datos la prueba la distingue sin dudar ($p\approx3\cdot10^{-13}$). La cuarta es el doble de una $\chi^2_3$ y no se parece en nada. Qué es un valor p y cómo se decide con él es de Inferencia estadística; aquí basta comparar las cuatro $D$.

## Independencia de una forma lineal y una cuadrática

¿Cuándo saber $BX$ no dice nada sobre $X^\top AX$? Si la forma cuadrática solo mira las coordenadas de $X$ en la imagen de $A$, y $BX$ solo mira direcciones perpendiculares a esa imagen, en la normal no hay nada que las conecte.

**Teorema 16.7** (forma lineal y forma cuadrática). Sea $X\sim N_n(\mu,\Sigma)$, $A$ simétrica de $n\times n$ y $B$ de $p\times n$. Si $B\Sigma A=0$, entonces $BX$ y $X^\top AX$ son independientes.

La idea: la forma cuadrática es una función de las coordenadas de $X$ en los vectores propios de valor no nulo de $A$; $BA=0$ dice que $BX$ no está correlacionada con esas coordenadas, y en la normal eso basta.

**Demostración · [Teorema 16.7](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-lineal).** Primero con $\Sigma=I$. Escribe $A=Q_r\Lambda_rQ_r^\top$, donde $Q_r$ ($n\times r$) tiene por columnas los vectores propios ortonormales de valor propio no nulo y $\Lambda_r$ es diagonal invertible. Si $BA=0$, multiplicando por la derecha por $Q_r\Lambda_r^{-1}$ y usando $Q_r^\top Q_r=I$, sale $BQ_r=0$. El vector $(BX,Q_r^\top X)$ es normal, porque es una transformación lineal de $X$, y $\operatorname{Cov}(BX,Q_r^\top X)=BQ_r=0$. Por el [cap. 14](https://aaramirez.github.io/mate-probabilidad/14-normal-multivariante.html), $BX$ y $Q_r^\top X$ son independientes, y $X^\top AX=(Q_r^\top X)^\top\Lambda_r(Q_r^\top X)$ es una función de $Q_r^\top X$: es independiente de $BX$.

Con $\Sigma$ general, $W=\Sigma^{-1/2}X\sim N_n(\Sigma^{-1/2}\mu,I)$, $BX=(B\Sigma^{1/2})W$ y $X^\top AX=W^\top(\Sigma^{1/2}A\Sigma^{1/2})W$. La condición del caso anterior es $(B\Sigma^{1/2})(\Sigma^{1/2}A\Sigma^{1/2})=B\Sigma A\Sigma^{1/2}=0$, que equivale a $B\Sigma A=0$. $\blacksquare$

∎

*Diagrama: **La geometría de la independencia.** En el plano, la dirección $u$ de $A=uu^\top$ y la dirección $b$ de la forma lineal $BX=b^\top X$, perpendicular a $u$. Un punto $X$ y sus proyecciones sobre las dos rectas: la forma cuadrática $(u^\top X)^2$ solo mira una, la lineal solo la otra. $BA=(b^\top u)u^\top$ es cero exactamente cuando $b\perp u$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-6))

**Corolario 16.8** (la media y las desviaciones). Si $X_1,\dots,X_n$ son independientes $N(\mu,\sigma^2)$, entonces $\bar X$ y $\sum(X_i-\bar X)^2$ son independientes.

**Demostración · [Corolario 16.8](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-media-varianza).** $X\sim N_n(\mu\mathbf 1,\sigma^2I)$, $\bar X=BX$ con $B=\frac1n\mathbf 1^\top$, y $\sum(X_i-\bar X)^2=X^\top AX$ con $A=I-\frac1nJ$. Como $\mathbf 1^\top J=n\mathbf 1^\top$, $B(\sigma^2I)A=\frac{\sigma^2}n(\mathbf 1^\top-\mathbf 1^\top)=0$, y se aplica el [Teorema 16.7](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-lineal). $\blacksquare$

∎

Es un resultado notable: la media y la dispersión de una muestra normal son independientes aunque se calculen con los mismos datos. Es la pieza que hace que el cociente de Student del cap. 15 sea una $t$. Y es una propiedad de la normal: para muestras de otras distribuciones con varianza finita, $\operatorname{Cov}\big(\bar X,S^2\big)=\mu_3/n$, con $\mu_3=E(X-\mu)^3$, que no es cero si la distribución es asimétrica (ejercicio 16.8).

> **Laboratorio interactivo: Lineal y cuadrática: mira la nube de (BX, XᵀAX) cuando BA = 0 y cuando BA ≠ 0, y su correlación de rangos**
>
> Mueve la dirección $u$ de $A=uu^\top$ y la dirección $b$ de $BX=b^\top X$, o usa los botones. La nube muestra 3000 pares $(BX,X^\top AX)$ con $X\sim N_2(0,I)$ y la curva naranja une las medias de $X^\top AX$ por franjas de $BX$. La correlación de Pearson entre $BX$ y $X^\top AX$ es cero en todos los casos por simetría, así que la lectura usa la **correlación de rangos de Spearman** (*Spearman's rank correlation*) entre $|BX|$ y $X^\top AX$: cero con $BA=0$, positiva en cuanto $b$ se inclina hacia $u$.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-4

## Independencia de dos formas cuadráticas: el teorema de Craig

**Teorema 16.9** (Craig). Sea $X\sim N_n(\mu,\Sigma)$ y $A$, $B$ simétricas. Si $A\Sigma B=0$, entonces $X^\top AX$ y $X^\top BX$ son independientes. Si $\mu=0$, el recíproco también vale: si son independientes, $A\Sigma B=0$.

La suficiencia es la misma idea de la sección anterior; la necesidad es más delicada, y su historia lo muestra: la prueba que Allen Craig publicó en 1943 tenía un hueco, y las correcciones y las versiones con media no nula se discutieron durante décadas. La que sigue usa solo determinantes.

**Demostración · [Teorema 16.9](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-craig).** Como antes, con $W=\Sigma^{-1/2}X$, $\tilde A=\Sigma^{1/2}A\Sigma^{1/2}$ y $\tilde B=\Sigma^{1/2}B\Sigma^{1/2}$, las formas son $W^\top\tilde AW$ y $W^\top\tilde BW$, y $\tilde A\tilde B=\Sigma^{1/2}A\Sigma B\Sigma^{1/2}$ es cero si y solo si $A\Sigma B=0$. Basta el caso $\Sigma=I$.

*Suficiencia.* Escribe $A=Q_r\Lambda_rQ_r^\top$ y $B=P_sM_sP_s^\top$ con sus vectores propios de valor no nulo. De $AB=0$, multiplicando por la izquierda por $\Lambda_r^{-1}Q_r^\top$ y por la derecha por $P_sM_s^{-1}$, sale $Q_r^\top P_s=0$. Entonces $\operatorname{Cov}(Q_r^\top X,P_s^\top X)=Q_r^\top P_s=0$, el par es normal y, por el cap. 14, independiente. Las formas son funciones de $Q_r^\top X$ y de $P_s^\top X$: son independientes.

*Necesidad, con $\mu=0$.* Si $Q_1=X^\top AX$ y $Q_2=X^\top BX$ son independientes, $E(e^{sQ_1+tQ_2})=E(e^{sQ_1})E(e^{tQ_2})$ para $s$, $t$ cerca de $0$. Como $sQ_1+tQ_2=X^\top(sA+tB)X$, [(16.2)](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#eq:prob16-mgf) da, elevando a $-2$,

$$
\det(I-2sA-2tB)=\det(I-2sA)\,\det(I-2tB)
$$

en un entorno de $(0,0)$. Los dos lados son polinomios en $(s,t)$, así que la igualdad vale para todo $s$, $t$ reales (dos polinomios que coinciden en un abierto son iguales); se reescala para quitar los doses. Elige la base en la que $A=\operatorname{diag}(\Lambda_1,0)$, con $\Lambda_1$ invertible de $r\times r$, y escribe $B$ en bloques $B_{11}$, $B_{12}$, $B_{21}=B_{12}^\top$, $B_{22}$. Divide los dos lados por $s^r$ y haz $s\to\infty$. A la izquierda, dividir las $r$ primeras filas de $I-sA-tB$ por $s$ deja una matriz que tiende a $\begin{pmatrix}-\Lambda_1&0\\-tB_{21}&I-tB_{22}\end{pmatrix}$, con determinante $\det(-\Lambda_1)\det(I-tB_{22})$; a la derecha, $\det(I-sA)/s^r\to\det(-\Lambda_1)$. Queda $\det(I-tB_{22})=\det(I-tB)$ para todo $t$. Como $\det(I-tC)=\prod(1-t\gamma_i)$ sobre los valores propios $\gamma_i$ de $C$, la igualdad dice que $B_{22}$ y $B$ tienen los mismos valores propios no nulos, con su multiplicidad, y por lo tanto la misma suma de cuadrados de valores propios: $\operatorname{tr}(B^2)=\operatorname{tr}(B_{22}^2)$. Pero $\operatorname{tr}(B^2)=\|B_{11}\|^2+2\|B_{12}\|^2+\|B_{22}\|^2$, con $\|\cdot\|$ la norma de Frobenius (la raíz de la suma de los cuadrados de las entradas). Entonces $B_{11}=0$ y $B_{12}=0$, $B=\operatorname{diag}(0,B_{22})$ y $AB=\operatorname{diag}(\Lambda_1,0)\operatorname{diag}(0,B_{22})=0$. $\blacksquare$

∎

*Diagrama: **Las dos mitades de Craig.** A la izquierda, la suficiencia en cinco pasos: descomponer $A$ y $B$, deducir $Q_r^\top P_s=0$ de $AB=0$, covarianza cero entre las proyecciones, independencia por la normal y formas independientes por ser funciones de ellas. A la derecha, la necesidad: la generatriz conjunta se factoriza, eso da una identidad de determinantes, el límite $s\to\infty$ la reduce a $\det(I-tB_{22})=\det(I-tB)$, la igualdad de trazas de los cuadrados obliga a $B_{11}=B_{12}=0$ y queda $AB=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-7))

**Ejemplo 16.10** (dos productos que parecen distintos). Con $X\sim N_2(0,I)$, ¿son independientes $X_1X_2$ y $X_1^2-X_2^2$? Sus matrices son $A=\begin{pmatrix}0&1/2\\1/2&0\end{pmatrix}$ y $B=\operatorname{diag}(1,-1)$, y $AB=\begin{pmatrix}0&-1/2\\1/2&0\end{pmatrix}\neq0$: no lo son. En cambio, $(X_1+X_2)^2$ y $(X_1-X_2)^2$ tienen matrices $\begin{pmatrix}1&1\\1&1\end{pmatrix}$ y $\begin{pmatrix}1&-1\\-1&1\end{pmatrix}$, cuyo producto es cero: son independientes, y cada una es $2\chi^2_1$.

> **Laboratorio interactivo: Craig: elige dos matrices A y B, mira el producto AB y la nube de las dos formas cuadráticas, sin estructura solo cuando AB = 0**
>
> Mueve la dirección $u$ de $A=uu^\top$ y la dirección $v$, y elige $B$: la proyección sobre $v$, la proyección sobre la perpendicular a $v$, o una matriz que no es proyección. La nube muestra 3000 pares $(X^\top AX,X^\top BX)$ con $X\sim N_2(0,I)$. La lectura da $A$, $B$, el producto $AB$, la correlación de rangos y compara $P(X^\top AX>1,\,X^\top BX>1)$ con el producto de las dos probabilidades. Con la primera $B$ la independencia llega con $u\perp v$; con la segunda, con $u\parallel v$; con la tercera, nunca.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-5

## El teorema de Cochran

William Cochran publicó en 1934, todavía estudiante en Cambridge, el teorema que dice cuándo una suma de cuadrados se parte en pedazos independientes. Está pensado para la tabla del análisis de la varianza de Fisher.

**Teorema 16.11** (Cochran). Sea $X\sim N_n(0,I)$ y $A_1,\dots,A_k$ simétricas, de rangos $r_1,\dots,r_k$, con $A_1+\cdots+A_k=I$, es decir,

$$
X^\top X=X^\top A_1X+\cdots+X^\top A_kX.\tag{16.3}
$$

Son equivalentes: (a) $r_1+\cdots+r_k=n$; (b) cada $A_i$ es idempotente; (c) $A_iA_j=0$ para $i\neq j$; (d) las formas $X^\top A_iX$ son independientes y $X^\top A_iX\sim\chi^2_{r_i}$.

La idea: si los rangos suman $n$, los vectores propios de todas las $A_i$, juntos, forman una base ortonormal; en ella cada forma es la suma de los cuadrados de su propio bloque de coordenadas.

**Demostración · [Teorema 16.11](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-cochran).** (a)⇒(b), (c) y (d). Escribe cada $A_i=\sum_{j=1}^{r_i}\lambda_{ij}q_{ij}q_{ij}^\top$ con sus vectores propios unitarios de valor no nulo. Forma la matriz $Q$ de $n\times n$ cuyas columnas son todos los $q_{ij}$ (son $n$ por (a)) y $\Lambda$ diagonal con los $\lambda_{ij}$ en el mismo orden. Entonces $I=\sum_iA_i=Q\Lambda Q^\top$. Como $I$ es invertible, $Q$ y $\Lambda$ también, y $\Lambda^{-1}=Q^\top Q$. La diagonal de $Q^\top Q$ son los $\|q_{ij}\|^2=1$, así que $\Lambda=I$, y entonces $Q^\top Q=I$: $Q$ es ortogonal y todos los $\lambda_{ij}$ valen $1$. Cada $A_i=Q_iQ_i^\top$, con $Q_i$ su bloque de columnas, es idempotente, y $A_iA_j=Q_i(Q_i^\top Q_j)Q_j^\top=0$ porque columnas de bloques distintos son ortogonales. Con $Y=Q^\top X\sim N_n(0,I)$, $X^\top A_iX=\|Q_i^\top X\|^2$ es la suma de los cuadrados de las $r_i$ coordenadas de $Y$ de su bloque: los bloques son disjuntos, las formas son independientes y cada una es $\chi^2_{r_i}$.

(d)⇒(a). Por la aditividad de la chi-cuadrado del [cap. 15](https://aaramirez.github.io/mate-probabilidad/15-distribuciones-de-la-normal.html), la suma de chi-cuadrado independientes es $\chi^2_{r_1+\cdots+r_k}$; pero la suma es $X^\top X\sim\chi^2_n$, y la media de una $\chi^2_m$ es $m$: $\sum r_i=n$.

(b)⇒(a). En una idempotente simétrica los valores propios son $0$ y $1$, y el rango es la traza. Entonces $\sum r_i=\sum\operatorname{tr}(A_i)=\operatorname{tr}(I)=n$.

(c)⇒(b). $A_i=A_iI=A_i(A_1+\cdots+A_k)=A_i^2$, porque los demás productos son cero. $\blacksquare$

∎

Con media, $X\sim N_n(\mu,I)$, la misma prueba da formas independientes $\chi^2_{r_i}(\mu^\top A_i\mu)$, porque $Y=Q^\top X\sim N_n(Q^\top\mu,I)$. La condición (a) es la más fácil de revisar: no hace falta multiplicar matrices, basta contar rangos, que en las aplicaciones suelen ser grados de libertad conocidos.

*Diagrama: **Cochran en una barra.** Una barra de longitud $n=10$ partida en bloques de longitudes $3$, $2$ y $5$: la suma de cuadrados se parte en tres formas de rangos $3$, $2$ y $5$, que son $\chi^2_3$, $\chi^2_2$ y $\chi^2_5$ independientes. Debajo, las tres condiciones equivalentes con las flechas de la demostración: rangos que suman $n$, matrices idempotentes y productos cruzados nulos.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-8))

**Ejemplo 16.12** (la media y la varianza muestrales). Con $X\sim N_n(0,I)$, $X^\top X=X^\top\frac Jn X+X^\top\big(I-\frac Jn\big)X=n\bar X^2+\sum(X_i-\bar X)^2$. Los rangos son $1$ y $n-1$ y suman $n$: por Cochran, $n\bar X^2\sim\chi^2_1$ y $\sum(X_i-\bar X)^2\sim\chi^2_{n-1}$, independientes. Con $X_i\sim N(\mu,\sigma^2)$, como $I-J/n$ anula a $\mu\mathbf 1$, la segunda forma no cambia al restar la media, y $\sum(X_i-\bar X)^2/\sigma^2\sim\chi^2_{n-1}$: es el $(n-1)S^2/\sigma^2\sim\chi^2_{n-1}$ que anunciaba el cap. 15. Se pierde un grado de libertad porque el vector de desviaciones vive en el hiperplano perpendicular a $\mathbf 1$, de dimensión $n-1$.

*Diagrama: **La media como una proyección en ℝ³.** Los tres ejes, la recta del vector de unos y el vector $X=(1{,}9;\,0{,}4;\,1{,}3)$. Su proyección sobre la recta es $\bar X\mathbf 1$ con $\bar X=1{,}2$, y el residuo es $(0{,}7;\,-0{,}8;\,0{,}1)$, perpendicular a la recta. Pitágoras: $5{,}46=4{,}32+1{,}14$, es decir, $\|X\|^2=n\bar X^2+\sum(X_i-\bar X)^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-9))

**Observación 16.13** (La cartera: media y dispersión de doce meses). Toma doce meses independientes de la cartera y estandariza cada total mensual con su media $6000$ y su desviación $3674{,}23$, como en el cap. 15: $Z_i=(S_i-6000)/3674{,}23$. La identidad $\sum Z_i^2=12\bar Z^2+\sum(Z_i-\bar Z)^2$ vale siempre, y las medias de las dos partes también son las de Cochran: en 100 000 años simulados con semilla 2026 salieron $0{,}999$ y $10{,}98$, frente a $1$ y $11$. Pero la independencia no: la correlación entre $\bar Z$ y la varianza muestral de los doce $Z_i$ fue $0{,}476$, y la de rangos $0{,}475$; con doce normales estándar, en el mismo experimento, fue $0{,}008$. La culpa es de la asimetría del total mensual, $0{,}8165$: un año con un mes de siniestros muy caros sube a la vez la media y la dispersión. La fórmula del ejercicio 16.8 predice $0{,}470$. Cochran, como la chi-cuadrado, es un teorema de la normal.

> **Laboratorio interactivo: Cochran en vivo: descompón la suma de cuadrados en dos proyecciones y mira la nube de las dos partes sin correlación**
>
> Elige la descomposición ($P$ y $I-P$, la de la media, o una que no es ortogonal) y mueve $n$ y la dimensión $k$ de $P$. La nube muestra 3000 pares $(X^\top A_1X,X^\top A_2X)$ de 20 000 simulados, con líneas en las medianas. La lectura suma los rangos, da el mayor elemento de $A_1A_2$, las correlaciones de Pearson y de Spearman, y compara la proporción de puntos con las dos partes sobre su mediana con el $0{,}25$ de la independencia. Con la descomposición no ortogonal los rangos suman más que $n$ y la nube se inclina.
>
> Se usa en la página: https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-lab-2

## Lo que viene: la media y la varianza muestrales en poblaciones normales están en Inferencia estadística; el modelo lineal, en Modelos lineales

Este capítulo dejó las piezas que usan los cursos siguientes. En [Inferencia estadística](https://aaramirez.github.io/mate-inferencia/temario.html), el [Corolario 16.8](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-media-varianza) y el ejemplo de Cochran se juntan en el teorema que dice que, en una muestra normal, $\bar X$ y $S^2$ son independientes, $(n-1)S^2/\sigma^2\sim\chi^2_{n-1}$ y $\sqrt n(\bar X-\mu)/S\sim t_{n-1}$; de ahí salen los intervalos y los contrastes para la media y la varianza. En [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html), la regresión $y=X\beta+\varepsilon$ con $\varepsilon\sim N_n(0,\sigma^2I)$ proyecta $y$ sobre las columnas de $X$ con la matriz $H=X(X^\top X)^{-1}X^\top$, simétrica e idempotente de rango $p$; la suma de cuadrados de los residuos es $y^\top(I-H)y\sim\sigma^2\chi^2_{n-p}$, independiente de los coeficientes estimados, y las sumas de cuadrados del análisis de la varianza son formas en proyecciones perpendiculares que Cochran vuelve independientes. La versión con vectores de observaciones, donde la chi-cuadrado se vuelve una Wishart, es de [Análisis multivariante](https://aaramirez.github.io/mate-multivariante/temario.html).

*Diagrama: **La tabla del análisis de la varianza, escrita con formas cuadráticas.** Una tabla con columnas fuente, suma de cuadrados, matriz, rango y distribución. Entre grupos: $\sum_jn_j(\bar X_j-\bar X)^2$, matriz $P_G-J/n$, rango $g-1$. Dentro: $\sum_j\sum_i(X_{ij}-\bar X_j)^2$, matriz $I-P_G$, rango $n-g$. Total: matriz $I-J/n$, rango $n-1$. $P_G$ proyecta sobre los indicadores de los $g$ grupos; las dos primeras matrices son idempotentes, su producto es cero y sus rangos suman $n-1$: por Cochran son independientes y, con normales e igualdad de medias, su cociente por grados es una $F_{g-1,n-g}$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-10))

*Diagrama: **¿Qué distribución tiene mi forma cuadrática, y de qué es independiente?** Un diagrama de flujo para $X\sim N_n(\mu,\Sigma)$. ¿Es $A\Sigma$ idempotente? Entonces la forma es $\chi^2_r(\mu^\top A\mu)$ con $r$ el rango de $A$; si no, es una combinación de cuadrados con los valores propios de $A\Sigma$ como pesos. ¿Hay otra forma $X^\top BX$? Es independiente si $A\Sigma B=0$. ¿Hay una forma lineal $LX$? Es independiente si $L\Sigma A=0$. ¿Son varias formas que suman $X^\top\Sigma^{-1}X$? Son chi-cuadrado independientes si los rangos suman $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#16-diagrama-4))

> **En la práctica.** **Proyecciones por todas partes.** Cada vez que `statsmodels` imprime una tabla de análisis de la varianza (`anova_lm`) o un resumen de mínimos cuadrados con sus pruebas $F$, está usando que las sumas de cuadrados son formas en proyecciones perpendiculares; la matriz $H$ se llama la matriz sombrero (*hat matrix*) y su diagonal mide la influencia de cada dato. `numpy.linalg.matrix_rank` y `numpy.linalg.eigh` dan el rango y los valores propios con que se revisan las condiciones de este capítulo. Cuando la matriz no es una proyección, la forma es una chi-cuadrado generalizada, y su función de distribución se calcula con algoritmos numéricos como los de Imhof y de Davies, que usan las pruebas de autocorrelación de los residuos y algunas pruebas de asociación en genética estadística. En los filtros de Kalman y en la detección de anomalías, la distancia de Mahalanobis es la forma con $A=\Sigma^{-1}$, que es chi-cuadrado por el [Corolario 16.6](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem-media). En Lean, mathlib tiene la normal real (`ProbabilityTheory.gaussianReal`) y las proyecciones ortogonales de los espacios con producto interno.

## Ejercicios

**Ejercicio 16.1** ★☆☆. Demuestra que $I-J/n$ es simétrica e idempotente, y calcula su rango.

**Pista.** $J^2=nJ$, y el rango de una idempotente es su traza.

**Solución.** Es simétrica porque $I$ y $J$ lo son. $(I-\frac Jn)^2=I-\frac{2J}n+\frac{J^2}{n^2}=I-\frac{2J}n+\frac Jn=I-\frac Jn$. Su rango es su traza, $n-1$.

**Ejercicio 16.2** ★☆☆. Con $X\sim N_3(0,I)$, calcula la media y la varianza de $Q=2X_1^2+X_2^2-X_3^2+2X_1X_2$ y escríbela como suma ponderada de $\chi^2_1$.

**Pista.** La matriz tiene un bloque de $2\times2$ y un $-1$ en la esquina.

**Solución.** $A=\begin{pmatrix}2&1&0\\1&1&0\\0&0&-1\end{pmatrix}$. $E(Q)=\operatorname{tr}A=2$ y $\operatorname{tr}(A^2)=4+1+1+1+1=8$, sumando los cuadrados de todas las entradas, así que $\operatorname{Var}(Q)=16$. Los valores propios del bloque son $\frac{3\pm\sqrt5}2$, y $Q\overset d=\frac{3+\sqrt5}2Y_1^2+\frac{3-\sqrt5}2Y_2^2-Y_3^2$.

**Ejercicio 16.3** ★★☆. Sea $X\sim N_n(\mu,\sigma^2I)$. Demuestra que $\sum(X_i-\bar X)^2/\sigma^2\sim\chi^2_{n-1}(\delta)$ con $\delta=\sum(\mu_i-\bar\mu)^2/\sigma^2$.

**Pista.** Aplica el [Corolario 16.6](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem-media) a $X/\sigma$ con $A=I-J/n$.

**Solución.** $X/\sigma\sim N_n(\mu/\sigma,I)$ y $A=I-\frac Jn$ es idempotente de rango $n-1$. Entonces $(X/\sigma)^\top A(X/\sigma)\sim\chi^2_{n-1}(\delta)$ con $\delta=\frac{\mu^\top A\mu}{\sigma^2}=\frac{\sum(\mu_i-\bar\mu)^2}{\sigma^2}$, que es cero cuando todas las medias son iguales.

**Ejercicio 16.4** ★★☆. Con $X\sim N_2(0,I)$, ¿son independientes $X_1+X_2$ y $(X_1-X_2)^2$? ¿Y $X_1$ y $X_1^2+X_2^2$?

**Pista.** Usa el [Teorema 16.7](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-lineal) con $B=(1,1)$ y con $B=(1,0)$.

**Solución.** $(1,1)\begin{pmatrix}1&-1\\-1&1\end{pmatrix}=(0,0)$: son independientes. En cambio, $(1,0)I=(1,0)\neq0$; y no son independientes, porque $X_1^2+X_2^2\ge X_1^2$: saber que $|X_1|$ es grande obliga a que la suma lo sea.

**Ejercicio 16.5** ★★☆. Sea $X\sim N_n(0,I)$ y $P_1$, $P_2$ proyecciones ortogonales con $P_1P_2=0$, de rangos $r_1$ y $r_2$. Demuestra que $\frac{X^\top P_1X/r_1}{X^\top P_2X/r_2}\sim F_{r_1,r_2}$.

**Pista.** Craig y el [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem).

**Solución.** Cada forma es $\chi^2_{r_i}$ por el [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem), y son independientes por el [Teorema 16.9](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-craig) porque $P_1P_2=0$. El cociente de chi-cuadrado independientes divididas por sus grados es $F_{r_1,r_2}$ por la definición del cap. 15. Es la estructura de la tabla del análisis de la varianza.

**Ejercicio 16.6** ★★★. Sea $A$ simétrica de rango $r$ con $\operatorname{tr}(A)=\operatorname{tr}(A^2)=r$. Demuestra que $A$ es idempotente. Deduce que si $X^\top AX$, con $X\sim N_n(0,I)$, tiene media $r$, varianza $2r$ y $A$ tiene rango $r$, entonces es $\chi^2_r$.

**Pista.** Calcula $\sum(\lambda_i-1)^2$ sobre los $r$ valores propios no nulos.

**Solución.** Sean $\lambda_1,\dots,\lambda_r$ los valores propios no nulos. $\sum_{i=1}^r(\lambda_i-1)^2=\sum\lambda_i^2-2\sum\lambda_i+r=r-2r+r=0$, así que todos valen $1$ y $A$ es idempotente. Si la media es $r$ y la varianza $2r$, el [Teorema 16.3](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-diag) da $\operatorname{tr}(A)=r$ y $\operatorname{tr}(A^2)=r$, y el [Teorema 16.5](https://aaramirez.github.io/mate-probabilidad/16-formas-cuadraticas.html#prob16-idem) concluye.

**Ejercicio 16.7** ★★★. Sea $X\sim N_4(0,I)$. Demuestra que $X^\top X=Q_1+Q_2+Q_3$ con $Q_1=4\bar X^2$, $Q_2=\frac12(X_1-X_2)^2$ y $Q_3=X^\top X-Q_1-Q_2$, y decide con Cochran si las tres son chi-cuadrado independientes.

**Pista.** Halla los rangos de las matrices de $Q_1$ y $Q_2$ y comprueba que la de $Q_3$ es idempotente.

**Solución.** $Q_1$ tiene matriz $J/4$, de rango $1$; $Q_2$ tiene matriz $\frac12vv^\top$ con $v=(1,-1,0,0)^\top$, una proyección de rango $1$; y $v\perp\mathbf 1$, así que $\frac J4\cdot\frac12vv^\top=0$. La matriz de $Q_3$ es $I-\frac J4-\frac12vv^\top$, la proyección sobre el complemento de $\{\mathbf 1,v\}$, de rango $2$. Los rangos suman $1+1+2=4$: por Cochran, $Q_1\sim\chi^2_1$, $Q_2\sim\chi^2_1$ y $Q_3\sim\chi^2_2$, independientes.

**Ejercicio 16.8** ★★★. Sean $X_1,\dots,X_n$ independientes con media $\mu$, varianza $\sigma^2$ y $\mu_3=E(X-\mu)^3$ finito. Demuestra que $\operatorname{Cov}(\bar X,S^2)=\mu_3/n$, con $S^2=\frac1{n-1}\sum(X_i-\bar X)^2$. Comprueba que con los datos de la cartera ($\sigma=1$, $\mu_3=0{,}8165$, curtosis $3{,}8333$, $n=12$) la correlación es cercana a $0{,}47$.

**Pista.** Supón $\mu=0$ (no cambia nada) y escribe $S^2=\frac1{n-1}\big(\sum X_i^2-n\bar X^2\big)$. Para la correlación, $\operatorname{Var}(S^2)=\frac{\mu_4}n-\frac{(n-3)\sigma^4}{n(n-1)}$.

**Solución.** Con $\mu=0$, $\operatorname{Cov}(\bar X,\sum X_i^2)=\frac1n\sum_{i,j}E(X_iX_j^2)=\frac1n\cdot n\mu_3=\mu_3$, porque solo sobreviven los términos con $i=j$. Y $\operatorname{Cov}(\bar X,n\bar X^2)=nE(\bar X^3)=n\cdot\frac{n\mu_3}{n^3}=\frac{\mu_3}n$. Entonces $\operatorname{Cov}(\bar X,S^2)=\frac1{n-1}\big(\mu_3-\frac{\mu_3}n\big)=\frac{\mu_3}n$. En la normal $\mu_3=0$. Con la cartera, $\operatorname{Cov}=0{,}8165/12=0{,}0680$, $\operatorname{Var}(\bar Z)=1/12$ y $\operatorname{Var}(S^2)=\frac{3{,}8333}{12}-\frac9{132}=0{,}2513$, así que la correlación es $0{,}0680/\sqrt{0{,}0833\cdot0{,}2513}=0{,}470$; la simulación dio $0{,}476$.

## Con la IA

### Prompt para la IA: Revisa mi descomposición

```
Te voy a dar una suma de cuadrados partida en varias formas cuadráticas (por ejemplo, la de un análisis de la varianza con dos factores). Pídeme las matrices y sus rangos, revisa si se cumplen las condiciones de Cochran y, si alguna falla, muéstrame con un ejemplo numérico de $3\times3$ por qué las formas no son independientes.
```

### Prompt para la IA: Explícame Craig con dibujos

```
Explícame con vectores en el plano y en el espacio por qué $AB=0$ hace independientes dos formas cuadráticas en un vector normal. Después dame un par de matrices con $AB\neq0$ cuyas formas tengan correlación cero, y pregúntame por qué no son independientes.
```

## La idea clave

Una forma cuadrática en un vector normal estándar es una suma de cuadrados de normales independientes pesados por los valores propios de su matriz; su media es la traza, en cualquier distribución. Es chi-cuadrado exactamente cuando los pesos son ceros y unos, es decir, cuando la matriz es una proyección, y los grados son el rango. Una forma lineal y una cuadrática son independientes si $B\Sigma A=0$; dos cuadráticas, si $A\Sigma B=0$, y con media cero solo entonces (Craig). Y una suma de cuadrados se parte en chi-cuadrado independientes cuando los rangos suman $n$ (Cochran), que es lo que hace independientes a la media y la varianza muestrales y lo que sostiene la tabla del análisis de la varianza. **Proyectar un vector normal sobre subespacios ortogonales da sumas de cuadrados independientes y chi-cuadrado.**

## Pruébate

### Pruébate

- **¿Cuál es la media de $X^\top AX$ si $X$ tiene media $\mu$ y covarianza $\Sigma$?**
  Respuesta: $\operatorname{tr}(A\Sigma)+\mu^\top A\mu$, sin importar la distribución.
- **¿Qué condición sobre $A$ hace que $X^\top AX$ sea $\chi^2$ con $X\sim N_n(0,I)$?**
  Respuesta: Que sea idempotente; los grados son su rango, que es su traza.
- **¿Por qué $2P$, con $P$ proyección, no da una chi-cuadrado?**
  Respuesta: Porque sus valores propios no nulos valen $2$: es el doble de una chi-cuadrado, con media $2r$ y varianza $8r$.
- **¿Qué condición da la independencia de $X^\top AX$ y $X^\top BX$ con $X\sim N_n(\mu,\Sigma)$?**
  Respuesta: $A\Sigma B=0$; con media cero también es necesaria (Craig).
- **¿Qué hay que contar para aplicar Cochran?**
  Respuesta: Los rangos de las matrices: si suman $n$, las formas son chi-cuadrado independientes.
- **¿Por qué $\sum(X_i-\bar X)^2/\sigma^2$ tiene $n-1$ grados y no $n$?**
  Respuesta: Porque $I-J/n$ proyecta sobre el hiperplano perpendicular a $\mathbf 1$, de dimensión $n-1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distribución de Wishart y cómo generaliza el teorema de Cochran a matrices de sumas de cuadrados?
   Pista: busca «Wishart distribution Cochran theorem multivariate».
2. ¿Cómo calcula el método de Imhof la función de distribución de una chi-cuadrado generalizada?
   Pista: busca «Imhof 1961 quadratic forms in normal variables».
3. ¿Qué es la inversa generalizada de Moore-Penrose y cómo aparece en $X^\top\Sigma^-X$ cuando $\Sigma$ es singular?
   Pista: busca «quadratic form generalized inverse chi-square singular covariance».
4. ¿Qué es la prueba de Durbin-Watson y por qué su estadístico es un cociente de formas cuadráticas?
   Pista: busca «Durbin-Watson statistic ratio of quadratic forms».
5. ¿Qué dice el teorema de Fisher-Cochran en el análisis de la varianza con dos factores?
   Pista: busca «two-way ANOVA sums of squares orthogonal decomposition».

## Para saber más

### Para saber más

- [Cochran's theorem](https://en.wikipedia.org/wiki/Cochran%27s_theorem) · el enunciado, su demostración y el ejemplo de la media y la varianza muestrales, en inglés
- [Quadratic form (statistics)](https://en.wikipedia.org/wiki/Quadratic_form_%28statistics%29) · la media y la varianza de una forma cuadrática y sus usos, en inglés
- [Idempotent matrix](https://en.wikipedia.org/wiki/Idempotent_matrix) · propiedades de las matrices idempotentes, rango y traza, en inglés
- [Generalized chi-squared distribution](https://en.wikipedia.org/wiki/Generalized_chi-squared_distribution) · la distribución de una forma cuadrática cualquiera en normales, en inglés
- [Formas cuadráticas en Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html) · clasificación de formas, signatura y diagonalización
- [Proyecciones en Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html) · Gram-Schmidt y proyecciones ortogonales
- [Análisis de la varianza en statsmodels](https://www.statsmodels.org/stable/anova.html) · las tablas de análisis de la varianza en Python, en inglés
- [William Cochran en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Cochran/) · biografía, con el resumen del artículo de 1934, en inglés
