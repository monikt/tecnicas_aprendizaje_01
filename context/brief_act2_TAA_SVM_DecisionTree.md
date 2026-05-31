# 📋 Brief — Actividad 2: Clasificación con SVM y Árboles de Decisión
**Asignatura:** Técnicas de Aprendizaje Automático (TAA)
**Entregable:** Notebook Python (`.ipynb`) con celdas ejecutadas

---

## 📝 Resumen del Enunciado

Actividad práctica de clasificación supervisada. Hay que trabajar sobre un dataset dado, hacer análisis exploratorio, entrenar modelos de **Decision Tree** y **SVM**, evaluar sus resultados y buscar un artículo científico que aplique alguna de estas técnicas.

---

## 🎯 Objetivos

- Comprender el preprocesamiento necesario para modelos de clasificación
- Aplicar **Árboles de Decisión** a un problema real
- Aplicar **Support Vector Machine (SVM)** a un problema real
- Evaluar y comparar los resultados de los clasificadores
- Investigar una aplicación real de estas técnicas en literatura científica

---

## 📐 Pautas y Lineamientos

Toda la actividad se desarrolla **dentro del notebook base adjunto**. Hay que:
1. Completar el código solicitado en cada sección
2. Responder las preguntas planteadas en el notebook
3. No usar técnicas de **deep learning** en la sección de investigación

---

## 📄 Formato y Extensión

- **Formato:** Notebook Python (`.ipynb`)
- **Condición crítica:** Todas las celdas deben estar **ejecutadas** antes de entregar — si el notebook no tiene outputs visibles, hay penalización directa de −0.5 pts en el criterio de Entrega

---

## 🗂 Estructura Requerida del Notebook

### 1. Exploratory Data Analysis (EDA) — 2 pts
- Cargar el dataset
- Responder estas preguntas específicas:
  - ¿Cuántas instancias tiene el dataset?
  - ¿Cuántas variables continuas hay?
  - ¿Cuántas variables categóricas hay? (indicar las categorías)
  - ¿Cómo es la distribución de etiquetas de clase? ¿Hay desbalance?
  - ¿Existen valores nulos o perdidos?
  - ¿Alguna variable está altamente correlacionada con la clase?
  - ¿Qué tres variables consideras más influyentes para la clasificación?
  - ¿Cómo son las correlaciones entre variables del dataset?

### 2. Árboles de Decisión — 3 pts
- Explicar los hiperparámetros: `max_depth`, `min_samples_split` y al menos uno más
- Justificar si hace falta normalizar los datos para este algoritmo
- Entrenar el modelo
- Visualizar la **matriz de confusión** del modelo con 20 niveles
- Analizar cuántos ejemplos clasifica correctamente (por clase)
- Entrenar y mostrar resultados del resto de modelos (variaciones de hiperparámetros)
- Identificar el **modelo ganador** y hacer análisis por clase en detalle

### 3. Support Vector Machine — 3 pts
- Explicar los hiperparámetros: `decision_function_shape` y los que apliquen
- Justificar si hace falta normalizar los datos para SVM
- Entrenar el modelo
- Visualizar las **matrices de confusión**
- Analizar cuántos ejemplos clasifica correctamente (por clase)
- Entrenar y mostrar resultados del resto de modelos (variaciones de hiperparámetros)
- Identificar el **modelo ganador**, análisis por clase y **comparativa global SVM vs Decision Tree**

### 4. Investigación — 2 pts
Buscar un artículo científico en **Google Académico** que cumpla:
- Publicado **después de 2015**
- En revista científica (no blog, no TFG, no conferencia menor)
- Aplica **Decision Tree** y/o **SVM** a un caso real de clasificación
- **Sin deep learning**

Para el artículo, responder en el notebook:
1. **Objetivo:** ¿qué problema real resuelve?
2. **Técnica:** ¿cómo usa SVM/DT? ¿hace alguna adaptación del algoritmo?
3. **Resultados:** ¿qué encontró la investigación?

---

## ✅ Checklist de Entregables

- [ ] Notebook `.ipynb` con **todas las celdas ejecutadas**
- [ ] Sección EDA completa con las 8 preguntas respondidas
- [ ] Sección Decision Tree: hiperparámetros explicados + entrenamiento + matriz de confusión + análisis + modelo ganador
- [ ] Sección SVM: hiperparámetros explicados + entrenamiento + matrices de confusión + análisis + comparativa global
- [ ] Artículo científico citado con sus 3 puntos analizados (objetivo / técnica / resultados)
- [ ] Declaración del uso de IA (si la usaste, justificarla explícitamente en el notebook)

---

## 📊 Criterios de Evaluación — Detalle por Rúbrica

> La nota satura en **10 puntos**, aunque la suma total es 11.

### Entrega (1 pt)
| Nivel | Puntos |
|-------|--------|
| No entrega el fichero | −3 |
| Entrega sin celdas ejecutadas | −0.5 |
| Entrega con celdas ejecutadas ✅ | 0 (base) |
| Calidad de código: respuestas básicas | +0 |
| Calidad media-baja (explica pero no se extiende) | +0.5 |
| Buen trabajo pero no pulido del todo | +0.75 |
| Excepcional, hace más de lo pedido | +1.0 |

> ⚠️ **Uso de IA:**
> | Situación | Impacto |
> |-----------|---------|
> | Uso no declarado o inapropiado | −10 pts |
> | Declarado pero sin justificación / uso excesivo | −5 pts |
> | Declarado pero contribución propia limitada | −2 pts |
> | Declarado, justificado y ético ✅ | 0 (sin penalización) |

---

### Criterio 1 — EDA (2 pts) — 8 preguntas
Cada pregunta se evalúa individualmente entre 0 y 0.2–0.3 pts según dificultad:

| Pregunta | Pts máx |
|----------|---------|
| Cargar dataset | 0.2 |
| Número de instancias | 0.2 |
| Variables continuas | 0.2 |
| Variables categóricas + categorías | 0.2 |
| Distribución de clases + análisis desbalance | 0.3 |
| Valores nulos | 0.2 |
| Correlación con variable de clase | 0.3 |
| 3 variables más influyentes | 0.2 |
| Correlaciones entre variables | 0.2 |

---

### Criterio 2 — Árboles de Decisión (3 pts) — 7 ítems
| Ítem | Pts máx |
|------|---------|
| Explicar hiperparámetros | 0.5 |
| ¿Normalizar? | 0.2 |
| Entrenamiento del modelo | 0.5 |
| Matriz de confusión (20 niveles) | 0.3 |
| Análisis de resultados por clase | 0.5 |
| Entrenamiento resto de modelos | 0.5 |
| Análisis modelo ganador | 0.5 |

---

### Criterio 3 — SVM (3 pts) — 7 ítems
| Ítem | Pts máx |
|------|---------|
| Explicar hiperparámetros | 0.5 |
| ¿Normalizar? | 0.2 |
| Entrenamiento del modelo | 0.5 |
| Matrices de confusión | 0.3 |
| Análisis de resultados por clase | 0.5 |
| Entrenamiento resto de modelos | 0.5 |
| Modelo ganador + comparativa global | 0.5 |

---

### Criterio 4 — Investigación (2 pts) — 2 ítems
| Ítem | Pts máx |
|------|---------|
| Artículo presentado (válido, post-2015, revista) | 1.0 |
| Explicación del artículo (objetivo + técnica + resultados) | 1.0 |

---

## 📚 Conceptos Clave para Tener Presentes

**Árboles de Decisión:**
- Hiperparámetros: `max_depth`, `min_samples_split`, `min_samples_leaf`, `criterion`
- No requieren normalización (son invariantes a escala)
- Métricas: accuracy, precision, recall, F1 por clase
- Herramienta de visualización: `plot_tree` o `export_graphviz`

**SVM:**
- Hiperparámetros: `C`, `kernel` (linear, rbf, poly), `gamma`, `decision_function_shape` (ovo/ovr)
- **Sí requieren normalización** (StandardScaler o similar)
- Multiclase: estrategia OvO vs OvR
- Métricas: igual que DT + comparativa entre ambos

**EDA:**
- `df.info()`, `df.describe()`, `df.isnull().sum()`
- `value_counts()` para distribución de clases
- `corr()` + heatmap para correlaciones

---

## 🗒 Notas Adicionales

- El uso de IA debe declararse **dentro del notebook**, no en un doc aparte
- Si usas ChatGPT o Claude para generar código, documenta qué prompt usaste y qué ajustaste tú
- La comparativa global SVM vs Decision Tree al final es uno de los puntos más valorados: no la dejes como un párrafo de dos líneas
- En investigación: Google Scholar → filtrar por fecha desde 2016 → buscar "SVM classification [tu dominio]" o "decision tree [tu dominio]"
