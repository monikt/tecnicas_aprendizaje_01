# CLAUDE.md — Actividad 1: Regresión Lineal y Árboles de Decisión
## Técnicas de Aprendizaje Automático (TAA)

Este archivo guía el desarrollo del notebook `.ipynb` según la rúbrica oficial de la actividad.

---

## Contexto de la actividad

El notebook debe resolver una tarea de **regresión** usando un dataset ambiental (variables CO, NOx, NO2). Se deben implementar y comparar:
1. Análisis exploratorio de datos (EDA)
2. Regresión lineal simple y múltiple
3. Regresión con árboles de decisión
4. Investigación de un artículo científico

---

## Reglas de entrega (1 punto)

- El fichero debe entregarse como `.ipynb` con **todas las celdas ejecutadas** (sin ejecutar penaliza -0.5)
- La no entrega penaliza con -3 puntos
- **Calidad y profundidad**: Las respuestas deben ser completas y bien explicadas. Respuestas básicas no puntúan al máximo. El nivel A (máximo) implica hacer más de lo pedido.
- **Uso de IA generativa**: Si se usa IA, debe declararse, justificarse y demostrarse contribución propia. El uso no declarado penaliza -10 puntos. El uso declarado pero sin justificación penaliza -5.

---

## Sección 1 — Exploratory Data Analysis · EDA (2 puntos)

Para cada ítem, el nivel máximo (A) exige **contestación correcta Y explicada**.

### Checklist de ítems obligatorios

- [ ] Cargar el dataset correctamente
- [ ] Responder: ¿cuántas instancias tiene el dataset?
- [ ] Responder: ¿cuál es el tipo de datos de cada columna?
- [ ] Responder: ¿cuántas columnas categóricas hay? ¿y cuántas continuas?
- [ ] Responder: ¿existen valores nulos en el dataset?
- [ ] Responder: ¿cuál es la variable respuesta y de qué tipo es?
- [ ] Analizar la distribución de las variables **CO, NOx y NO2** (estadísticos descriptivos)
- [ ] Responder: ¿estas variables muestran alguna distribución especial? ¿tienen datos faltantes? ¿y datos anómalos?
- [ ] Analizar las correlaciones entre todas las variables del dataset
- [ ] Responder: ¿qué tres variables son las más correlacionadas con la variable objetivo?
- [ ] Responder: ¿existe alguna variable sin correlación?
- [ ] Formular suposiciones y conclusiones para el modelo predictivo
- [ ] Separar datos en **train y test**
- [ ] Escoger la variable predictora más relevante según el EDA para regresión simple

### Estándares de código para EDA

```python
# Siempre incluir visualizaciones que soporten las respuestas
# Usar: histogramas, boxplots, heatmap de correlación, pairplot si aplica
# Comentar cada decisión tomada con base en los datos
```

---

## Sección 2 — Regresión Lineal (3 puntos)

### Checklist de ítems obligatorios

- [ ] Entrenar modelo de **regresión lineal simple** con los datos de entrenamiento
- [ ] Reportar e interpretar los parámetros aprendidos (intercepto β₀ y pendiente β₁)
- [ ] Realizar predicciones sobre el conjunto de test
- [ ] Justificar qué métrica es más adecuada para este problema (MAE, MSE, RMSE, R²)
- [ ] Calcular el error del modelo y explicarlo en detalle
- [ ] Entrenar un segundo modelo: **regresión lineal múltiple** con todas las variables
- [ ] Realizar predicciones del segundo modelo
- [ ] Comparar ambos modelos: ¿cuál es mejor y por qué?

### Estándares de código para regresión lineal

```python
# Usar sklearn: LinearRegression
# Calcular siempre: MAE, MSE/RMSE y R²
# Visualizar la recta de regresión sobre los datos (para el modelo simple)
# Explicar los coeficientes: qué significa cada uno en el contexto del problema
```

---

## Sección 3 — Regresión con Árboles de Decisión (3 puntos)

### Checklist de ítems obligatorios

- [ ] Explicar cada uno de estos hiperparámetros de `DecisionTreeRegressor`:
  - `splitter`
  - `criterion`
  - `max_depth`
  - `min_samples_split`
  - `min_samples_leaf`
  - `max_features`
  - `min_impurity_decrease`
- [ ] Entrenar un modelo de árbol de decisión para regresión
- [ ] Calcular **MAE, R² y RMSLE**
- [ ] Explicar los errores cometidos por el modelo
- [ ] Analizar si existe **overfitting** (comparar métricas en train vs test)
- [ ] Comparativa final: ¿este modelo es mejor, peor o igual que la regresión lineal simple y múltiple?

### Estándares de código para árboles de decisión

```python
# Visualizar el árbol con plot_tree o export_graphviz
# Comparar train score vs test score para detectar overfitting
# Tabla comparativa final con todos los modelos y sus métricas
```

---

## Sección 4 — Investigación (2 puntos)

### Checklist de ítems obligatorios

- [ ] Artículo de **revista científica**, posterior a **2015**, sin deep learning
- [ ] Encontrado en **Google Académico**
- [ ] Usa regresión lineal y/o árboles de decisión
- [ ] Explicar:
  - El objetivo de la investigación (problema real al que se aplica la regresión)
  - Cómo se usan las técnicas de regresión y si hay adaptaciones de los algoritmos
  - Los principales resultados de la aplicación e investigación

### Nivel A (máximo)

La explicación debe demostrar comprensión del artículo, presentarse de forma **clara y concisa**, yendo más allá del resumen superficial.

---

## Criterios de calidad del notebook

### Estructura esperada del `.ipynb`

```
1. Introducción y carga de datos
2. EDA (con visualizaciones y respuestas explicadas)
3. Preprocesamiento y split train/test
4. Regresión Lineal Simple
5. Regresión Lineal Múltiple
6. Comparativa modelos lineales
7. Árbol de Decisión para Regresión
8. Comparativa final de todos los modelos
9. Investigación (artículo científico)
```

### Buenas prácticas obligatorias

- Todas las celdas ejecutadas antes de entregar
- Markdown cells explicando cada sección
- Código limpio, comentado y reproducible
- Visualizaciones que soporten TODAS las respuestas analíticas
- Tabla resumen de métricas al final para comparar modelos
- Declarar explícitamente si se usó IA y cómo

---

## Tabla de puntajes por sección

| Sección | Puntos máximos |
|---|---|
| Entrega y calidad general | 1 pt |
| 1. EDA | 2 pt |
| 2. Regresión Lineal | 3 pt |
| 3. Árboles de Decisión | 3 pt |
| 4. Investigación | 2 pt |
| **TOTAL** | **11 pt** |

> ⚠️ Penalizaciones posibles: no entregar (-3), celdas sin ejecutar (-0.5), uso de IA no declarado (-10), uso de IA sin justificación (-5), uso de IA con contribución propia limitada (-2).

## Skills y referencias activas

- Antes de generar cualquier código Python, lee y aplica las convenciones de: @skills/python-clean-code.md
- Aplicar tono y estilo de @skills/estilo-escritura-usuario.md
- Antes de enviar un prompt debe validarse con la skill de @skills/prompt-master.md

### Skill específica por tema

- **Árboles de decisión**: Antes de generar cualquier código o explicación sobre `DecisionTreeRegressor`,
  hiperparámetros, overfitting o comparativas, leer y aplicar: @skills/arboles-decision.md
  La fuente de términos y definiciones es el PDF: `proyectos_similares/Arboles_decision/Tema 6_TAA.pdf`


## Estilo de código Python — regla de compacidad

- **Máximo 20 líneas de código por celda.** Si la lógica requiere más, dividir en metodos separadoss con propósito distinto, sin embargo hagamos codigo sencillo y especifico a la solicitud.
- **Sin funciones helper locales** en las celdas del notebook. Usar bucles `for`, operaciones encadenadas de pandas y llamadas directas a la librería (matplotlib, sklearn, seaborn). El estilo de referencia es todos los proyectos python de la carpeta `proyectos_similares/*.ipynb`.
- Las constantes (listas de columnas, parámetros fijos) se definen al inicio de la celda en MAYÚSCULAS antes de cualquier lógica.

## Salida del codigo en python languaje
- Tener presente que el nombramiento de metodos, variables y logica en python debe ser en español.
- El nombre de las variables y metodos debe coincidir con el contexto, las buenas practicas indican que ellas mismas deben describir, el proceso efectuado.

## Estructura del proyecto 

tecnicas_aprendizaje_01/
├── CLAUDE.md              ← contexto del proyecto
├── skills/
│   └── references/
│       └── advanced-patterns.md
|   python-clean-code.md 
├── src/
│   ├── Laboratorio_Actividad_1.ipynb.py       ← Proyecto de entrega
├── proyectos_similares/air-quality.ipynb      ← Proyectos de regresion lineal similares
├── output/                ← resultados
├── requirements.txt  ← librerias python


## Contexto académico
- Proyecto de maestría, materia tecnicas de aprendizaje automatizado
- Cada técnica debe ser explicable y demostrable
- Guardar comparativa antes/después de cada corrección