# Propuesta de temas para la tesis de grado en Matemáticas

Una tesis de grado no suele exigir un resultado original. Basta con estudiar a fondo un teorema o una teoría, presentarla con claridad y añadir algo propio, como ejemplos, una aplicación, simulaciones o un caso particular. Con ese criterio, se proponen estos temas:

| Área | Tema | Posible aporte propio | Requisitos | Dificultad |
|---|---|---|---|---|
| **Álgebra / combinatoria** | Teoría espectral de grafos: desigualdad de Cheeger y expansores | Calcular espectros de familias concretas y aplicarlos a detectar comunidades | Álgebra lineal | Media |
| **Teoría de números** | Curvas elípticas: teorema de Mordell-Weil y criptografía | Calcular rangos y torsión en una familia de curvas | Álgebra abstracta | Media-alta |
| **Álgebra** | Bases de Gröbner y sistemas polinomiales | Aplicarlas a robótica, coloreo de grafos o demostración automática en geometría | Anillos e ideales | Media |
| **Análisis** | Teoremas de punto fijo (Banach, Brouwer, Schauder) | Existencia de soluciones para una ecuación diferencial o integral concreta | Análisis real, algo de funcional | Media |
| **Ecuaciones diferenciales** | Bifurcaciones y estabilidad en modelos epidemiológicos o ecológicos | Modificar un modelo, analizarlo y simularlo | EDO, álgebra lineal | Media |
| **Probabilidad** | Cadenas de Markov y tiempos de mezcla | Acotar y simular la mezcla en barajado de cartas o MCMC | Probabilidad | Media |
| **Topología** | Homología persistente y análisis topológico de datos | Demostrar la estabilidad y analizar datos reales | Topología, álgebra lineal | Media-alta |
| **Optimización** | Transporte óptimo: de Monge a Kantorovich | Implementar el algoritmo de Sinkhorn y comparar imágenes o distribuciones | Análisis, medida | Alta |

## Tres recomendaciones

1. **Teoría espectral de grafos**, la más equilibrada: requiere pocos prerrequisitos, tiene teoremas bonitos y es fácil generar ejemplos propios.
2. **Modelos con EDO y bifurcaciones**, si se prefiere lo aplicado: es sencillo delimitar el tema y variar el modelo.
3. **Curvas elípticas**, si gusta la matemática pura: es exigente, pero buena preparación para un posgrado.

Antes de decidir, conviene comprobar qué profesores podrían dirigir la tesis. Un buen director en un tema que guste suele importar más que el tema perfecto. También hay que revisar si la universidad exige originalidad o una extensión determinada.

## Preguntas para afinar la propuesta

- ¿Qué materias gustaron más y cuáles menos?
- ¿Se prefiere matemática pura, aplicada o computacional? ¿Hay experiencia programando?
- ¿Cuánto tiempo hay disponible?
- ¿El plan es seguir un posgrado o ir a la industria?

Con eso se pueden convertir uno o dos temas en una propuesta concreta, con pregunta central, objetivos, índice tentativo, bibliografía y cronograma.

## Tema elegido

**Probabilidad: cadenas de Markov y tiempos de mezcla**, con enfoque aplicado y programación en Python.

- **Aplicación inicial:** MCMC bayesiano
- **Equilibrio:** 50 % teoría y 50 % computación
- **Nivel de Python:** avanzado
- **Plazo:** 5-6 meses

## Opciones de aplicación

| Opción | En qué consiste | Carácter | Estado |
|---|---|---|---|
| **MCMC bayesiano** | Estimar parámetros con datos reales y comparar diagnósticos de convergencia con cotas teóricas | El más cercano a ciencia de datos; en espacios continuos la teoría es más difícil | **Elegida** |
| **MCMC: modelo de Ising** | Muestrear con Metropolis y Glauber, y estudiar cómo la temperatura cambia la velocidad de mezcla | Une teoremas, simulación y gráficos muy visuales | Alternativa |
| **PageRank y redes** | Paseos aleatorios en grafos reales: factor de amortiguamiento, hueco espectral y velocidad de convergencia | La más accesible | Alternativa |
| **Barajado de cartas** | Comparar métodos de barajado y el fenómeno de corte (*cutoff*), incluido el resultado de unas 7 mezclas para 52 cartas | La más teórica y combinatoria | Alternativa |
