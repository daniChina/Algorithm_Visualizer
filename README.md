# Visualización de algoritmos: Graham Scan y Color Coding

Este repositorio reúne dos páginas web didácticas e interactivas para estudiar algoritmos de **geometría computacional** y **teoría de grafos**. Cada página explica la idea del algoritmo, muestra ejemplos y permite seguir su funcionamiento mediante una visualización.

## 📚 Algoritmos incluidos

### 1. Graham Scan — Cierre convexo

Graham Scan calcula el **cierre convexo** de un conjunto de puntos del plano: el polígono convexo más pequeño que contiene todos los puntos.

La página explica:

- Qué es el cierre convexo y qué significa que un conjunto sea convexo.
- El predicado de orientación (*producto cruzado*), que permite identificar giros a la izquierda, a la derecha o puntos colineales.
- La elección del punto ancla y la ordenación por ángulo polar.
- El uso de una pila para construir el contorno.
- Una simulación paso a paso que muestra cómo se agregan y eliminan puntos.
- Pseudocódigo, un ejemplo desarrollado y la demostración de correctitud.
- El análisis de complejidad: **Θ(n log n) de tiempo** y **O(n) de espacio**.

**Archivo:** `graham_scan_guia_interactiva.html`

### 2. Color Coding — Caminos y ciclos simples

Color Coding es una técnica probabilística que permite buscar estructuras pequeñas en un grafo mediante coloraciones aleatorias y programación dinámica sobre subconjuntos de colores.

Se estudian dos problemas:

- **k-Path:** encontrar un camino simple con exactamente `k` vértices.
- **k-Cycle:** encontrar un ciclo simple con exactamente `k` vértices.

La explicación aborda:

- La asignación aleatoria de uno de `k` colores a cada vértice.
- La idea de una estructura *colorida*: sus vértices tienen colores distintos.
- La programación dinámica con máscaras o subconjuntos de colores.
- La detección de caminos y la extensión para detectar ciclos.
- Ejemplos positivos, rondas desfavorables y casos negativos.
- La probabilidad de éxito, el parámetro de error `δ` y la repetición de rondas independientes.
- La demostración de correctitud y la ausencia de falsos positivos.
- El análisis de complejidad temporal y espacial.

Para una ejecución, la probabilidad de que un camino simple fijo de `k` vértices reciba `k` colores distintos es:

```text
p = k! / k^k >= e^(-k)
```

Repitiendo el proceso

```text
T = ceil(e^k * ln(1/delta))
```

veces, la probabilidad de no detectar un camino existente queda acotada por `δ`.

**Complejidad descrita en el material:**

| Variante | Tiempo total |
|---|---|
| `k-Path` | $O((2e)^k \, m \, \log(1/\delta))$ |
| `k-Cycle` | $O(n(2e)^k \, m \, \log(1/\delta))$ |

La tabla de programación dinámica utiliza `O(n · 2^k)` estados. El grafo se almacena en `O(n + m)` espacio, además de la memoria para la coloración y los estados de la DP.

**Archivo:** `color_coding.html`  


## 🎯 Objetivo académico

El objetivo del repositorio es facilitar el aprendizaje de dos técnicas algorítmicas mediante explicaciones visuales y accesibles, conectando:

- La intuición del problema.
- La descripción paso a paso del algoritmo.
- Los ejemplos de ejecución.
- La demostración de correctitud.
- El análisis de complejidad temporal y espacial.

---

**Nota:** las visualizaciones son material educativo. Para los detalles matemáticos y las garantías formales, consulta las explicaciones incluidas en cada página.
