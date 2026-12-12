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
- No centralidad: desplaza las medias de las normales y mira la chi-cuadrado no central correrse a la derecha según λ
- La F como cociente: elige los grados del numerador y del denominador y mira la densidad F sobre el histograma de cocientes de chi-cuadrado simuladas
- La z de Fisher: cambia los grados y mira cómo ½ log F vuelve casi simétrica una densidad sesgada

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
