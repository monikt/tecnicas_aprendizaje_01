# CLAUDE.md — Técnicas de Aprendizaje Automático (TAA)

## Contexto del Proyecto

**Actividad 2 — Clasificación con SVM y Árboles de Decisión**
- Entregable: Notebook `.ipynb` con todas las celdas ejecutadas
- Dataset: CoverType (UCI) — clasificación de cubierta forestal
- Archivo base: `src/Actividad_2_CoverType.ipynb`

**Fechas clave:**
- Entrega objetivo: 30/05/2026 (margen interno)
- Entrega límite: 01/06/2026 16:59

---

## Estilo de Código Python

**Referencias de estilo obligatorias — leer antes de generar cualquier código:**

1. `skills/python-clean-code.md` — principios de clean code aplicados a data science
2. `proyectos_similares/tema_7_SVC_SCR/SVC.ipynb` — ejemplo de código de referencia para esta actividad

**Reglas que se derivan de esas referencias:**
- Variables y métodos nombrados en español, con nombres lógicos que describan lo que contienen
- Comentarios solo cuando el "por qué" no es obvio — el código se explica solo con buenos nombres
- Código simple y legible: funciones pequeñas, una responsabilidad cada una
- Sin números mágicos sueltos: usar constantes con nombre descriptivo

---

## Rúbrica — Criterios para sacar 10

Archivo completo: `context/brief_act2_TAA_SVM_DecisionTree.md`

| Criterio | Pts | Puntos críticos |
|---|---|---|
| Entrega | 1 pt | Celdas ejecutadas + declaración IA dentro del notebook |
| EDA | 2 pts | Las 8 preguntas respondidas con análisis real, no solo el número |
| Árboles de Decisión | 3 pts | Hiperparámetros explicados + 5 modelos + ganador con análisis por clase |
| SVM | 3 pts | Hiperparámetros explicados + modelos + comparativa global DT vs SVM |
| Investigación | 2 pts | Artículo post-2015, revista con DOI, 3 puntos desarrollados en párrafos |

**Penalizaciones que hay que evitar a toda costa:**
- `-10 pts` si el uso de IA no está declarado en el notebook
- `-0.5 pts` si el notebook no tiene outputs visibles al entregar
- La comparativa final DT vs SVM es el punto que más diferencia una nota media de una nota alta

---

## Notas Técnicas Clave

### Árboles de Decisión
- **No requieren normalización** — son invariantes a escala (Tema 6, sec. 6.5)
- Hiperparámetros a explicar: `max_depth`, `min_samples_split`, `min_samples_leaf`, `criterion`, `max_features`, `ccp_alpha`, `class_weight`
- El notebook pide entrenar con profundidades: 5, 10, 20, 50 y 100

### SVM
- **Sí requieren normalización** — sensibles a escala (Tema 3, sec. 3.6–3.7)
- `StandardScaler`: `fit_transform` en entrenamiento, solo `transform` en prueba — nunca fitear sobre test
- Hiperparámetros a explicar: `C`, `kernel`, `degree`, `gamma`, `decision_function_shape` (OvO vs OvR)
- Dataset grande → reducir a 100.000 instancias antes de entrenar SVM
- Variantes a entrenar: C en [0.1, 1, 10, 100, 1000], kernel rbf, gamma='scale'

### EDA — Las 8 preguntas del notebook
1. ¿Cuántas instancias? → `df.shape`
2. ¿Variables continuas? → `df.select_dtypes(include='number')`
3. ¿Variables categóricas? → categorías con `value_counts()`
4. ¿Distribución de clases? → `value_counts(normalize=True)` + gráfico + análisis desbalance
5. ¿Valores nulos? → `df.isnull().sum()`
6. ¿Correlación con la clase? → filtrar correlaciones > 0.80 con `Cover_Type`
7. ¿3 variables más influyentes? → justificar con pruebas
8. ¿Correlaciones entre variables? → `df.corr()` + `sns.heatmap()`

### Comparativa DT vs SVM (el punto más valorado del criterio 3)
Tabla con accuracy, precision, recall, F1 de ambos modelos ganadores + párrafo explicando en qué clases uno supera al otro y por qué. No dejar como dos líneas.

---

## Contexto de Sesiones

- Mapa criterio → tema → dónde estudiar: `context/sesiones_para_act2_TAA.md`
- Plan de trabajo día a día: `context/plan_trabajo_act2_TAA(1).md`
- Cronograma del curso: `context/cronograma_TAA.md`

---

## Checklist de Entrega

- [ ] `Kernel → Restart & Run All` — todo corre sin errores de punta a punta
- [ ] Celda Markdown al inicio: declaración explícita de uso de IA
- [ ] EDA: 8 preguntas con análisis, no solo el número
- [ ] DT: hiperparámetros explicados + 5 modelos + matriz de confusión (20 niveles) + análisis por clase + ganador
- [ ] SVM: hiperparámetros explicados + modelos + matrices de confusión + análisis por clase + **comparativa global DT vs SVM**
- [ ] Artículo: referencia APA + objetivo + técnica + resultados en dos párrafos completos
