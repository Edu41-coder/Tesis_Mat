# Etapas de la tesis

**Título provisional:** *Tiempos de mezcla en MCMC bayesiano: cotas teóricas y diagnósticos empíricos*

**Duración:** 24 semanas, con 2 de margen al final. Las semanas se cuentan desde la fecha de inicio que se acuerde.

| Etapa | Semanas | Resultado | Estado |
|---|---|---|---|
| 0. Preparación | 1-2 | Propuesta aprobada y entorno listo | Pendiente |
| 1. Cadenas finitas | 3-6 | Capítulo 2 y cálculo exacto de mezcla | Pendiente |
| 2. MCMC y espacios generales | 7-10 | Capítulo 3 y algoritmos validados | Pendiente |
| 3. Caso de referencia | 11-13 | Capítulo 4: teoría frente a diagnósticos | Pendiente |
| 4. Datos reales | 14-18 | Capítulo 5: modelo bayesiano completo | Pendiente |
| 5. Redacción final | 19-22 | Memoria completa | Pendiente |
| 6. Margen y defensa | 23-24 | Entrega y presentación | Pendiente |

## Etapa 0. Preparación (semanas 1-2)

- [ ] Encontrar director o directora y acordar el alcance
- [ ] Consultar las normas de la universidad: extensión, formato, plazos y uso de IA
- [ ] Elegir el formato de la memoria (se sugiere LaTeX)
- [ ] Crear el entorno de Python y el repositorio Git
- [ ] Comprobar la bibliografía inicial

**Se cierra cuando:** la dirección aprueba la pregunta central y el índice.

## Etapa 1. Cadenas finitas (semanas 3-6)

**Teoría**
- [ ] Irreducibilidad, aperiodicidad, reversibilidad y distribución estacionaria
- [ ] Variación total y su caracterización por acoplamientos
- [ ] Demostrar el teorema de convergencia
- [ ] Demostrar las cotas del tiempo de mezcla por acoplamiento y por hueco espectral

**Python**
- [ ] Calcular $d(t)$, $t_{mix}$ y el hueco espectral de una matriz de transición
- [ ] Comparar valores exactos y cotas en un paseo aleatorio perezoso sobre el ciclo

**Se cierra cuando:** los valores calculados respetan las cotas demostradas.

## Etapa 2. MCMC y espacios generales (semanas 7-10)

**Teoría**
- [ ] Inferencia bayesiana y necesidad de muestrear la posterior
- [ ] Demostrar que Metropolis-Hastings y Gibbs conservan la distribución objetivo
- [ ] Demostrar la convergencia uniforme bajo una condición de minorización (Doeblin)
- [ ] Enunciar la ergodicidad geométrica bajo deriva y minorización, citando la demostración

**Python**
- [ ] Implementar Metropolis-Hastings y Gibbs
- [ ] Implementar autocorrelación, ESS y R-hat, y contrastarlos con ArviZ
- [ ] Discretizar una posterior de una dimensión para calcular su mezcla exacta

**Se cierra cuando:** los algoritmos reproducen distribuciones conocidas y pasan las pruebas.

## Etapa 3. Caso de referencia (semanas 11-13)

Muestreador de Gibbs para una normal bivariada estándar con correlación $\rho$. Al actualizar primero $Y$ y luego $X$, la primera coordenada cumple

$$X_{t+1}=\rho^2X_t+\sqrt{1-\rho^4}\,Z_t,\qquad Z_t\sim N(0,1),$$

de modo que $X_t\mid X_0=x\sim N(\rho^{2t}x,\;1-\rho^{4t})$ y la distancia a la estacionaria se puede calcular numéricamente con precisión.

- [ ] Demostrar la recurrencia y la velocidad de convergencia
- [ ] Medir el efecto de $\rho$ y del punto inicial
- [ ] Comparar la distancia real con lo que indican R-hat y ESS
- [ ] Comparar Gibbs y Metropolis-Hastings con distintos tamaños de paso
- [ ] Mostrar una posterior multimodal en la que los diagnósticos puedan dar falsa confianza

**Se cierra cuando:** se sabe en qué casos los diagnósticos aciertan y en cuáles fallan.

## Etapa 4. Datos reales (semanas 14-18)

- [ ] Elegir un conjunto de datos público, con licencia y procedencia claras
- [ ] Elegir el modelo principal:
  - **Regresión logística bayesiana** (opción sugerida): fácil de interpretar y de comparar entre algoritmos
  - **Modelo jerárquico normal:** permite estudiar cómo la parametrización afecta a la mezcla
- [ ] Justificar las distribuciones a priori y estudiar su influencia
- [ ] Ajustar el modelo con al menos dos algoritmos o parametrizaciones
- [ ] Comparar ESS por segundo, R-hat y autocorrelación
- [ ] Buscar una cota teórica aplicable y valorar si es útil en la práctica
- [ ] Contrastar las estimaciones con PyMC

**Se cierra cuando:** los resultados se reproducen con un solo comando y responden a la pregunta central.

## Etapa 5. Redacción final (semanas 19-22)

Cada capítulo se redacta en borrador durante su etapa. Aquí se unifican y se revisan.

- [ ] Introducción y conclusiones
- [ ] Unificar notación y revisar demostraciones
- [ ] Regenerar todas las figuras desde cero
- [ ] Resolver todas las marcas `[VERIFICAR]`
- [ ] Incorporar las correcciones de la dirección

## Etapa 6. Margen y defensa (semanas 23-24)

- [ ] Resolver retrasos y últimas correcciones
- [ ] Preparar la presentación y ensayar preguntas del tribunal
- [ ] Entregar la memoria y el código

## Índice tentativo

1. Introducción
2. Cadenas de Markov finitas y tiempos de mezcla
3. MCMC y convergencia en espacios generales
4. Un caso de referencia: Gibbs para la normal bivariada
5. Aplicación bayesiana con datos reales
6. Conclusiones
7. Apéndice: código y reproducibilidad

## Riesgos

| Riesgo | Respuesta |
|---|---|
| La teoría en espacios generales se alarga | Demostrar solo el caso de minorización uniforme y citar el resto |
| No hay una cota útil para el modelo real | Presentarlo como resultado y apoyarse en el caso de referencia |
| El modelo con datos reales se complica | Reducir covariables o usar el modelo más sencillo |
| Hay retraso al llegar a la semana 14 | Limitar la etapa 4 a un solo modelo y dos algoritmos |

## Bibliografía inicial

Citada de memoria: hay que comprobar los datos de cada referencia antes de usarla. `[VERIFICAR]`

- Levin, Peres y Wilmer. *Markov Chains and Mixing Times*. Referencia principal de la etapa 1.
- Roberts y Rosenthal (2004). *General state space Markov chains and MCMC algorithms*. Base de la etapa 2.
- Rosenthal (1995). *Minorization conditions and convergence rates for Markov chain Monte Carlo*.
- Jones y Hobert (2001). *Honest exploration of intractable probability distributions via Markov chain Monte Carlo*.
- Robert y Casella. *Monte Carlo Statistical Methods*.
- Gelman et al. *Bayesian Data Analysis*.
- Vehtari et al. (2021). *Rank-normalization, folding, and localization: an improved R-hat for assessing convergence of MCMC*.

## Decisiones

| Decisión | Estado |
|---|---|
| Aplicación: MCMC bayesiano | Tomada |
| Equilibrio: 50 % teoría y 50 % computación | Tomada |
| Fecha de inicio | Pendiente |
| Dirección de la tesis | Pendiente |
| Modelo y datos reales | Pendiente, como tarde en la semana 14 |
| Formato de la memoria | Pendiente |
