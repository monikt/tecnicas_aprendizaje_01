# 🎯 Sesiones que necesitas para la Actividad 2
**Actividad:** Clasificación con SVM y Árboles de Decisión
**Entrega:** 01/06/2026 16:59

---

## Vista rápida: criterio → tema del curso → semana

| Criterio Actividad | Tema del Curso | Semana | Estado |
|---|---|---|---|
| EDA — análisis exploratorio | Tema 2: Análisis descriptivo y exploratorio | Semana 2 | 📚 Repasa |
| EDA — nulos, normalización | Tema 3: Datos ausentes y normalización | Semana 3 | 📚 Repasa |
| Evaluación — matriz de confusión, métricas | Tema 5: Evaluación de clasificación | Semana 5 | 📚 Repasa |
| Decision Tree completo | Tema 6: Árboles de decisión | Semana 6 | 🔑 Clave |
| SVM completo | Tema 7: SVM | Semanas 7–8 | 🔑 Clave |

---

## Detalle por criterio

---

### ✅ Criterio 1 — EDA (2 pts)

**Lo que pide la actividad:**
- Tipos de variables (continuas / categóricas)
- Distribución de clases, desbalance
- Nulos y valores ausentes
- Correlaciones entre variables y con la clase

**Temas que lo cubren:**

#### 📗 Tema 2: Análisis descriptivo y exploratorio (Semana 2)
- `2.2` Tipos de variables → para identificar continuas vs. categóricas
- `2.3` Caracterización de distribuciones → para analizar etiquetas de clase
- `2.5` Detección de outliers → análisis exploratorio completo
- `2.6–2.7` Diagramas de dispersión y correlación → pregunta sobre variables más influyentes
- `2.8` Matriz de covarianza → pregunta de correlaciones entre variables

#### 📗 Tema 3: Datos ausentes y normalización (Semana 3)
- `3.2–3.3` Atributos redundantes y duplicados → EDA completo
- `3.4–3.5` Imputación de valores ausentes → pregunta ¿existen nulos?

**Herramientas Python clave:** `df.info()`, `df.describe()`, `df.isnull().sum()`, `value_counts()`, `corr()`, `sns.heatmap()`

---

### ✅ Criterio 2 — Decision Tree (3 pts)

**Lo que pide la actividad:**
- Explicar hiperparámetros (`max_depth`, `min_samples_split`, etc.)
- Justificar si normalizar o no
- Entrenar múltiples modelos, identificar el ganador
- Matriz de confusión + análisis por clase

**Temas que lo cubren:**

#### 📗 Tema 6: Árboles de Decisión (Semana 6) 🔑
- `6.2` Conceptos fundamentales → para explicar los hiperparámetros con base
- `6.3` Criterio de división (Gini/Entropía) → explica `criterion`
- `6.4` Poda → explica `max_depth`, `min_samples_split`, `min_samples_leaf`
- `6.5` Árboles vs. modelos lineales → argumento para "¿hace falta normalizar?"
- `6.6` Cuaderno de ejercicios → práctica directa del código

#### 📗 Tema 5: Evaluación de clasificación (Semana 5)
- `5.4` Matriz de confusión → visualización e interpretación
- `5.2–5.3` Métricas por clase (precision, recall, F1) → análisis por clase

**Respuesta directa:** Los árboles de decisión **no requieren normalización** (son invariantes a escala) — el Tema 6 lo fundamenta.

---

### ✅ Criterio 3 — SVM (3 pts)

**Lo que pide la actividad:**
- Explicar hiperparámetros (`decision_function_shape`, `C`, `kernel`, `gamma`)
- Justificar si normalizar o no
- Entrenar múltiples modelos, matrices de confusión
- Comparativa global SVM vs. Decision Tree (punto más pesado)

**Temas que lo cubren:**

#### 📗 Tema 7: SVM (Semanas 7–8) 🔑
- `7.2` Conceptos básicos → base para explicar todos los hiperparámetros
- `7.3` Separación en hiperplanos → intuición de `decision_function_shape` (OvO/OvR)
- `7.4` Clasificador del margen máximo → explica `C` (regularización)
- `7.5` Soft margin → profundiza `C` y casos no linealmente separables
- `7.6` El truco del kernel → explica `kernel` (linear, rbf, poly) y `gamma`
- `7.7` Aplicaciones → contexto para el artículo de investigación

#### 📗 Tema 5: Evaluación de clasificación (Semana 5)
- Para las matrices de confusión y análisis por clase de SVM (mismo que DT)

#### 📗 Tema 3: Normalización (Semana 3)
- `3.6–3.7` Normalización min-max y z-score → **SVM sí requiere normalización**

**Respuesta directa:** SVM **sí requiere normalización** (StandardScaler) — el Tema 3 lo fundamenta. El Tema 7 lo contextualiza.

---

### ✅ Criterio 4 — Investigación (2 pts)

**Lo que pide la actividad:**
- Artículo científico post-2015 con SVM y/o Decision Tree en clasificación real
- Sin deep learning

**Temas que ayudan a entender y evaluar el artículo:**

#### 📗 Tema 7: SVM — sección `7.7` Aplicaciones
- Da ejemplos de dominios donde SVM es usado (texto, bioinformática, visión)
- Útil para identificar qué tipo de adaptaciones se hacen en la literatura

#### 📗 Tema 6: Árboles de Decisión — sección `6.5`
- Contexto sobre cuándo los árboles superan a otros modelos

**Tips para buscar el artículo:**
- Google Scholar: `"SVM" OR "support vector machine" classification [dominio] site:sciencedirect.com OR site:springer.com` — filtrar desde 2016
- Dominios fáciles de explicar: salud (diagnóstico), finanzas (fraude), medio ambiente (calidad del aire), spam

---

## 🗺 Orden de estudio recomendado

Tenés hasta el **01/06/2026**. Estás en la semana 10 (25 may). Faltan ~7 días.

```
PRIORIDAD MÁXIMA (esta semana):
  Tema 7 completo (Semanas 7–8) → SVM es el criterio más denso

REPASAR RÁPIDO:
  Tema 6 sección 6.2–6.5 → hiperparámetros DT y la pregunta de normalización
  Tema 5 sección 5.3–5.4 → matrices de confusión y métricas por clase

REFRESCAR PUNTUAL:
  Tema 2 secciones 2.6–2.8 → correlaciones para EDA
  Tema 3 secciones 3.6–3.7 → normalización para justificar en SVM
```

---

## ⚠️ Los puntos donde más se pierde (y cómo evitarlo)

| Riesgo | Origen | Cómo cubrirlo |
|---|---|---|
| No ejecutar celdas del notebook | Criterio Entrega | Siempre `Kernel → Restart & Run All` antes de entregar |
| Explicar hiperparámetros muy por encima | Criterios 2 y 3 | Leer T6 sec. 6.3–6.4 y T7 sec. 7.3–7.6 antes de escribir |
| No hacer la comparativa DT vs SVM | Criterio 3 (modelo ganador) | Es el último ítem del criterio 3 — no lo dejes para el final |
| Artículo no válido (TFG, blog, sin revista) | Criterio 4 | Verificar que tenga DOI y esté en Scopus/WoS |
| IA no declarada | Criterio Entrega | Agregar celda Markdown al inicio con declaración explícita |
