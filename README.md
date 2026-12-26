# 📐 Álgebra y Geometría Analítica

**Cursada completa, resuelta y verificada — desde álgebra vectorial hasta superficies cuádricas y coordenadas espaciales.**

Notebooks de Jupyter con el desarrollo matemático, la verificación numérica y la resolución comentada de los ejercicios de las tres áreas de la materia — cada fórmula contrastada contra `numpy`/`scipy` y cada resultado reproducible con semilla fija.

![Python](https://img.shields.io/badge/Python_3.13-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-4D77CF?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white)
![SymPy](https://img.shields.io/badge/SymPy-00629B?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/JupyterLab-F37626?logo=jupyter&logoColor=white)

---

## 📖 Resumen de la teoría

Toda la cursada sigue un mismo hilo: **plantear un problema de ingeniería con álgebra y geometría analítica, resolverlo analítico y verificarlo numéricamente.**

1. **Sistemas de ecuaciones lineales (01)** — compatibilidad por Rouché-Frobenius, inversión matricial, regla de Cramer, eliminación de Gauss y Gauss-Jordan, y ajuste por mínimos cuadrados con matriz pseudoinversa en sistemas sobredeterminados.
2. **Matrices y determinantes (02)** — operaciones matriciales, leyes de formación, transposición, descomposición simétrica/antisimétrica, determinantes por Sarrus y cofactores, inversa por adjunta, rango matricial y cadenas de Markov.
3. **Álgebra vectorial (03)** — operaciones en $\mathbb{R}^2$ y $\mathbb{R}^3$, módulos, versores, cosenos directores, producto escalar, ángulo entre vectores, proyecciones, producto vectorial, producto mixto y aplicaciones geométricas (áreas y volúmenes).
4. **Espacios vectoriales (04)** — axiomas de espacio vectorial, subespacios, combinación lineal, dependencia e independencia lineal, bases, coordenadas y cambio de base, y ortonormalización de Gram-Schmidt.
5. **Sistemas de coordenadas (05)** — distancia y punto medio en $\mathbb{R}^1$ y $\mathbb{R}^2$, división de segmentos en razón dada, colinealidad, clasificación de triángulos y conversión entre coordenadas cartesianas y polares.
6. **Recta y plano en $\mathbb{R}^3$ (06)** — ecuaciones del plano (punto-normal, general, segmentaria, normal), distancia punto-plano y plano-plano, ángulos entre planos, ecuaciones de la recta y posiciones relativas entre rectas (corte, paralelo, alabeadas).
7. **Secciones cónicas (07)** — circunferencia, elipse, parábola e hipérbola; clasificación por excentricidad e invariante cuadrático $B^2-4AC$; rotación de ejes y reducción a forma canónica; aplicaciones de ingeniería (túneles, radiolocalización hiperbólica).
8. **Superficies (08)** — cilindros, conos, esferas, elipsoides, hiperboloides y paraboloides; superficies doblemente regladas y sus generatrices; coordenadas cilíndricas y esféricas; aplicaciones de optimización y solenoides toroidales.

La regla de oro del repositorio: **ninguna fórmula se da por buena sin verificación numérica** — resultados analíticos confirmados a nivel de coma flotante con `numpy`, y todas las figuras generadas dentro de las propias celdas de código.

---

## ✨ ¿Qué hay acá?

Ocho notebooks que se leen en orden. Cada notebook trae **marco teórico completo, ejercicios resueltos paso a paso con interpretación técnica de cada resultado, figuras y una sección de validación numérica**.

| Notebook | Tema |
|---|---|
| `01-sistemas-de-ecuaciones-lineales.ipynb` | 🔢 Compatibilidad, métodos exactos y mínimos cuadrados |
| `02-matrices-y-determinantes.ipynb` | 🧮 Operaciones, determinantes, inversa, rango y cadenas de Markov |
| `03-algebra-vectorial.ipynb` | 🏹 Vectores en $\mathbb{R}^2$ y $\mathbb{R}^3$: producto escalar, vectorial y mixto |
| `04-espacios-vectoriales.ipynb` | 🏗️ Subespacios, bases, coordenadas y Gram-Schmidt |
| `05-sistemas-de-coordenadas.ipynb` | 📏 Métrica euclidiana y coordenadas polares |
| `06-recta-y-plano-en-el-espacio.ipynb` | 📐 Plano y recta en $\mathbb{R}^3$: ecuaciones y posiciones relativas |
| `07-secciones-conicas.ipynb` | 🌙 Cónicas: canónicas, rotación, invariantes y aplicaciones |
| `08-superficies.ipynb` | 🌐 Cuádricas, superficies regladas y coordenadas espaciales |

---

## 🔬 Cómo está construido cada notebook

1. **Marco teórico y metodología** — introducción técnica de la unidad, marco teórico formal y ecuaciones fundamentales en LaTeX (`$...$` y `$$...$$`).
2. **Desarrollo por cada problema** — enunciado, datos y parámetros, modelo matemático, resolución analítica paso a paso, bloque de código Python autocontenido y representación gráfica con `matplotlib`.
3. **Verificación numérica** — cada resultado analítico se reproduce y verifica con `numpy` (o `sympy`), con comprobaciones `assert` y residuos a nivel de coma flotante.
4. **Figuras técnicas** — gráficos 2D y 3D con títulos, ejes rotulados, grilla, leyenda y puntos críticos, generados dentro de las celdas de código.

---

## 🚀 Puesta en marcha

Requisitos: **Python 3.11+**.

```bash
# 1. Crear y activar el entorno virtual
python -m venv .venv
.venv\Scripts\Activate.ps1        # Windows (PowerShell)
# source .venv/bin/activate       # Linux / macOS

# 2. Instalar dependencias
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# 3. Abrir JupyterLab y ejecutar cualquier notebook (Run All)
python -m jupyter lab
```

Para reejecutar un notebook completo y actualizar sus salidas almacenadas:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace 01-sistemas-de-ecuaciones-lineales.ipynb
```

Cada notebook es autocontenido y su ejecución secuencial reproduce todas las cifras y figuras. Los resultados son **determinísticos entre ejecuciones**: las simulaciones y gráficos usan semilla fija.

---

## 📌 Convenciones

- **Tono técnico e ingenieril**: cada caso se plantea como un problema a resolver o caso de estudio técnico, sin referencias a facultades, cátedras ni trabajos prácticos.
- **Formato**: alternancia equilibrada de celdas de Markdown (con ecuaciones en LaTeX) y celdas de código Python autocontenidas, limpias y reproducibles.
- **Verificación numérica**: ninguna fórmula se da por buena sin contrastarla con `numpy`/`scipy`; se ejecutan `assert` y se reportan residuos.
- **Reproducibilidad**: dependencias fijadas por versión en `requirements.txt`; generación de figuras con `matplotlib` y semilla fija (`SEED = 20261224`).
- **Artefactos en inglés**: código, identificadores, comentarios, etiquetas de gráficos y documentación técnica están en inglés, salvo que el usuario solicite otro idioma explícitamente.
- **Entrega por fases**: los notebooks se numeran `01-...` a `08-...` y se entregan de a 1 o 2 por entrega, verificando que todas las celdas de código se ejecuten sin errores.
