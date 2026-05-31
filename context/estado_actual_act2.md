# Estado Actual — Actividad 2 TAA (handoff)

> Documento de traspaso para retomar el trabajo en otra sesión.
> Notebook de trabajo: `src/Actividad_2_CoverType.ipynb`
> Dataset: CoverType (UCI id=31), variable objetivo `Cover_Type` (7 clases, 581.012 instancias).

---

## 1. Hechos clave del dataset (ya verificados)

- **Instancias:** 581.012
- **Variables:** 55 columnas → 10 continuas + 44 categóricas binarias (one-hot) + 1 objetivo
  - Continuas: `Elevation`, `Aspect`, `Slope`, `Horizontal/Vertical_Distance_*`, `Hillshade_*`, etc.
  - Categóricas: `Wilderness_Area1-4` y `Soil_Type1-40` (valores 0/1)
  - Objetivo: `Cover_Type` (1–7)
- **Nulos:** ninguno
- **Desbalance:** Clase 2 (48.8%) + Clase 1 (36.5%) = >85% del total. Clase 4 <1%.
- Diccionario de datos completo: `context/diccionario_datos_covertype.md`

---

## 2. EDA — completado ✅

| Pregunta | Celda | Estado |
|----------|-------|--------|
| Nº instancias | `c21b23d3` | ✅ 581.012 |
| Variables continuas | `9510e492` | ✅ función `clasificador_de_variables` → 11* |
| Variables categóricas | `22955251` | ✅ 44, con tabla de frecuencias |
| Distribución de clases | `bf6f97d3` | ✅ tabla + barras + pie, con `NOMBRES_COBERTURA` |
| Análisis desbalance | `f0b45007` | ✅ redactado |
| Valores nulos | `39995616` | ✅ no hay |
| Correlación con la clase | `1d61da96` | ✅ umbral 0.80, ninguna lo supera |
| Top 10 correlaciones | `625ba0c3` | ✅ tabla en markdown |
| Pruebas de asociación | `81d392df` | ✅ 4 métodos (ver abajo) |

\* Nota: el conteo dice "11 continuas" porque la función incluye `Cover_Type` por cardinalidad; las features continuas reales son 10.

### Métodos de asociación implementados (celda `81d392df`)
- `prueba_chi_cuadrado` → ¿existe asociación? (p < 0.05)
- `v_de_cramer` → fuerza de la asociación (0–1)
- `lambda_goodman_kruskal` → reducción de error al predecir
- `coeficiente_phi` → asociación en tablas 2×2 (clase binarizada one-vs-rest)

**Ojo analítico:** con 581k filas, chi-cuadrado casi siempre da "Sí hay asociación". Para justificar las **3 variables más influyentes**, apoyarse en V de Cramér y Lambda (fuerza), no solo en el p-valor.

---

## 3. Pendiente

### EDA
- [ ] **Celda `ff908697`** — redactar respuesta de las "3 variables más influyentes" usando los resultados de V de Cramér / Lambda de la celda `81d392df`.

### Árboles de Decisión (3 pts)
- [ ] `bd1bad91` — explicar hiperparámetros (`max_depth`, `min_samples_split`, `min_samples_leaf`, `max_features`, `criterion`, `ccp_alpha`)
- [ ] `1b9ca14f` — explicar `class_weight` (útil por el desbalance)
- [ ] `3b753ff5` — ¿normalizar? **No** (DT invariante a escala)
- [ ] `8179eb72` — definir: `max_depth_values=[5,10,20,50,100]`, `criterion='gini'`, `min_samples_split=10`, `min_samples_leaf=2`, `max_features=None`. Falta `from sklearn.tree import DecisionTreeClassifier`
- [ ] `96240675` — entrenar los 5 modelos
- [ ] `2735dc23` — matriz de confusión del modelo de 20 niveles
- [ ] `fab58c9a` — cuántos clasificó bien
- [ ] análisis por clase, modelo ganador + matriz + precision/recall/f1

### SVM (3 pts)
- [ ] explicar hiperparámetros (`C`, `kernel`, `degree`, `gamma`, `decision_function_shape`)
- [ ] ¿normalizar? **Sí** → `StandardScaler` (`fit_transform` en train, solo `transform` en test)
- [ ] reducir a 100.000 instancias (ya está `df.head(100000)`), verificar que sigue balanceado igual
- [ ] entrenar con `C=[0.1,1,10,100,1000]`, `kernel='rbf'`, `gamma='scale'`
- [ ] matrices de confusión + análisis por clase + modelo ganador
- [ ] **comparativa global DT vs SVM** (ítem más valorado — tabla + párrafo)

### Investigación (2 pts)
- [ ] artículo post-2015, revista con DOI, sin deep learning
- [ ] objetivo + técnica + resultados (dos párrafos)

### Entrega (1 pt) — CRÍTICO
- [ ] **Declaración de uso de IA** al inicio del notebook (su ausencia = −10 pts)
- [ ] `Kernel → Restart & Run All` (sin outputs = −0.5 pts)

---

## 4. Reglas de estilo de código (obligatorias)

- Variables y métodos en **español**, nombres descriptivos
- Funciones pequeñas, una responsabilidad, con type hints
- Comentarios solo cuando el "por qué" no es obvio
- Constantes con nombre (sin números mágicos)
- Referencias: `skills/python-clean-code.md` y `proyectos_similares/tema_7_SVC_SCR/SVC.ipynb`

---

## 5. Fechas

- Entrega objetivo interna: 30/05/2026
- Entrega límite: **01/06/2026 16:59**
