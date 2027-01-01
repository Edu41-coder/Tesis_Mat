# Tesis: tiempos de mezcla en MCMC bayesiano

Tesis de grado en Matemáticas, 50 % teoría y 50 % computación en Python, con un plazo de 5-6 meses. El autor tiene nivel avanzado de Python.

- Plan y estado de avance: `etapas.md`. Consultarlo al empezar y actualizarlo al cerrar una tarea.
- Temas y aplicaciones alternativas: `propuesta_temas.md`.

## Pregunta central

¿Cuánto hay que ejecutar un algoritmo MCMC para confiar en su resultado, y en qué medida coinciden las cotas teóricas del tiempo de mezcla con los diagnósticos empíricos de convergencia?

## Hilo conductor

1. **Caso finito:** la distancia a la estacionaria se calcula exactamente con la matriz de transición.
2. **Normal bivariada con Gibbs:** caso continuo con velocidad de convergencia conocida, que sirve para validar código y diagnósticos.
3. **Modelo bayesiano con datos reales:** la distancia exacta no está disponible y hay que recurrir a cotas y diagnósticos.

## Alcance

- **Incluido:** variación total, acoplamiento, hueco espectral, Metropolis-Hastings, Gibbs, condiciones de deriva y minorización, R-hat, ESS y autocorrelación.
- **Fuera, salvo decisión expresa:** HMC/NUTS en profundidad, MCMC adaptativo, inferencia variacional y las aplicaciones alternativas.

## Rigor matemático

- Distinguir siempre qué se demuestra, qué se cita y qué solo se observa numéricamente.
- Enunciar todas las hipótesis. No trasladar resultados de espacios finitos a espacios generales sin justificarlo.
- Los diagnósticos pueden detectar falta de convergencia, pero no demuestran que la haya.
- Distinguir tiempo de mezcla (cercanía a la estacionaria) de ESS (eficiencia de los promedios).
- No inventar referencias, teoremas ni números de página. Marcar lo no comprobado con `[VERIFICAR]`.

### Notación

| Símbolo | Significado |
|---|---|
| $P$, $P^t(x,\cdot)$ | Núcleo de transición y su iteración en $t$ pasos |
| $\pi$ | Distribución estacionaria (la posterior en los modelos bayesianos) |
| $\lVert\mu-\nu\rVert_{TV}$ | Variación total, $\sup_A \lvert\mu(A)-\nu(A)\rvert$ |
| $d(t)$ | $\sup_x \lVert P^t(x,\cdot)-\pi\rVert_{TV}$ |
| $t_{mix}(\varepsilon)$ | $\min\{t: d(t)\le\varepsilon\}$; por defecto, $\varepsilon=1/4$ |
| $\gamma_*$ | Hueco espectral absoluto |

En espacios no acotados $d(t)$ puede no tender a 0. En ese caso, fijar el estado inicial $x$ y estudiar $\lVert P^t(x,\cdot)-\pi\rVert_{TV}$.

## Código

- Implementar los algoritmos MCMC desde cero con NumPy y SciPy. Usar ArviZ o PyMC solo para contrastar.
- Usar `numpy.random.Generator` con semilla explícita, pasada como argumento.
- Trabajar con logaritmos de densidades para evitar desbordamientos.
- Ejecutar varias cadenas desde puntos iniciales dispersos.
- Incluir anotaciones de tipo, docstrings en español y pruebas con `pytest`.
- Validar cada algoritmo contra un caso con solución conocida antes de usarlo con datos reales.
- Generar cada figura y tabla de la memoria con un script reproducible, nunca a mano.

## Estructura prevista

Crear cada carpeta cuando haga falta:

```text
src/           algoritmos, diagnósticos y modelos
tests/         pruebas
experimentos/  scripts que generan resultados
datos/         datos originales y su procedencia
figuras/       figuras generadas
memoria/       texto de la tesis
```

## Forma de trabajo

- Responder y redactar en español.
- Consultar al autor antes de cambiar la pregunta central, el alcance o el modelo principal.
- Presentar los resultados negativos o inesperados tal como salgan.
- Al redactar la memoria, explicar los argumentos de modo que el autor pueda defenderlos ante el tribunal.

## Entorno y repositorio

- Carpeta de trabajo: `C:\Users\<usuario>\Tesis_Mat`, fuera de OneDrive por falta de espacio. Las copias se hacen con Git.
- Python 3.12 en `.venv`, dentro del proyecto y excluido de Git. Ejecutar con `.venv/Scripts/python.exe`.
- Dependencias directas, con versión fija, en `requirements.txt`. Actualizarlo al añadir un paquete.
- Remoto público: https://github.com/Edu41-coder/Tesis_Mat. No subir datos personales, credenciales ni datos sin licencia para redistribuirse.
