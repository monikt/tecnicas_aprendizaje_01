# 🗓 Plan de Trabajo — Actividad 2 TAA
**Entrega:** Viernes 30 de mayo de 2026 (antes del fin de semana, no el 1 de junio — para tener margen)
**Horas disponibles confirmadas:** 13 hrs · **Horas fin de semana disponibles:** hasta ~8 hrs adicionales según avance

---

## Visión general del plan

La idea es simple: **estudiar y hacer van juntos, no separados.** No vas a terminar de leer el Tema 7 y después empezar el notebook — vas a leer una sección, y la aplicas de inmediato. Eso te ahorra tiempo y fija el concepto mucho mejor.

```
Martes   → EDA (estudio + código)           → 2 hrs
Miércoles → Decision Tree (estudio + código) → 1 hr
Viernes  → SVM parte 1 (estudio + código)   → 2 hrs
Sábado   → SVM parte 2 + ajustes + artículo → 4-5 hrs
Domingo  → Pulir, comparativa final, entrega → 3-4 hrs
```

Total estimado con este plan: **12–14 hrs** → encaja perfecto con lo que tenés.

---

## 📅 Martes 27 mayo — 2 horas
### Objetivo: EDA terminado al 100%

**Por qué arrancar con EDA:** es el bloque que menos conceptos nuevos exige — ya los viste en Temas 2 y 3. Con 2 horas bien usadas lo cerrás entero.

**Hora 1 — Repaso express + código base**
- 15 min: Revisar Tema 2 secciones 2.6, 2.7 y 2.8 (correlaciones y dispersión) — solo lectura rápida
- 45 min: Abrir el notebook y completar:
  - Carga del dataset (`pd.read_csv`, `df.head()`, `df.info()`)
  - Instancias y variables (`df.shape`, `df.dtypes`)
  - Variables categóricas (`df.select_dtypes`, `value_counts()`)
  - Nulos (`df.isnull().sum()`)

**Hora 2 — Las preguntas que más puntúan**
- 30 min: Distribución de clases → `value_counts(normalize=True)` + gráfico de barras + párrafo analizando si hay desbalance (esto vale 0.3 pts, no lo dejes en una línea)
- 30 min: Correlaciones → `df.corr()` + `sns.heatmap()` + identificar las 3 variables más influyentes con justificación

**Al salir del martes:** criterio 1 cerrado, 2 pts asegurados.

---

## 📅 Miércoles 28 mayo — 1 hora
### Objetivo: Decision Tree — hiperparámetros explicados + primer modelo entrenado

Una hora es ajustada, así que hay que ser quirúrgico.

**30 min — Leer Tema 6 secciones 6.2, 6.3 y 6.4**
Enfocate en entender qué hace cada hiperparámetro, no en memorizar fórmulas:
- `max_depth` → controla hasta dónde crece el árbol (poda preventiva)
- `min_samples_split` → mínimo de ejemplos para seguir dividiendo un nodo
- `criterion` → Gini vs Entropía — cómo mide la "pureza" de los nodos

**30 min — Código en el notebook**
- Responder la pregunta de normalización (DT no la necesita — argumentarlo desde la invarianza de escala)
- Entrenar el primer modelo con parámetros por defecto: `DecisionTreeClassifier(max_depth=20)` y generar la matriz de confusión

**Al salir del miércoles:** base del criterio 2 lista. Lo que falta (resto de modelos + análisis ganador) lo completan el fin de semana.

---

## 📅 Viernes 30 mayo — 2 horas
### Objetivo: SVM — conceptos claros + primer modelo entrenado + normalización resuelta

Este es el criterio más pesado (3 pts) y el que más gente deja incompleto. Dale todo el foco.

**Hora 1 — Tema 7 completo a ritmo sostenido**
- 7.2 y 7.3: qué es un hiperplano, margen máximo → intuición de `C`
- 7.4 y 7.5: soft margin → por qué `C` grande = menos tolerancia a errores
- 7.6: truco del kernel → diferencias entre `linear`, `rbf` y `poly`, y qué hace `gamma`
- 7.3 también: `decision_function_shape` → OvO (uno vs uno) vs OvR (uno vs resto) en multiclase

**Hora 2 — Código SVM en el notebook**
- Normalizar los datos: `StandardScaler` → `fit_transform` en train, `transform` en test (ojo: no fitear en test)
- Explicar los hiperparámetros con tus propias palabras en celdas Markdown
- Entrenar el primer modelo (`SVC(kernel='rbf', C=1)`) y visualizar la primera matriz de confusión

**Al salir del viernes:** criterios 2 y 3 con el 60% resuelto, base sólida para el fin de semana.

---

## 📅 Sábado — 4 a 5 horas (recomiendo las 5)
### Objetivo: Cerrar Decision Tree + SVM completo + artículo encontrado

**Bloque 1 — 1.5 hrs: Terminar Decision Tree**
- Entrenar al menos 3 variaciones de hiperparámetros (ej: `max_depth` en 5, 10, 20; cambiar `criterion`)
- Identificar el modelo ganador con tabla comparativa de accuracy/F1
- Análisis por clase del ganador: `classification_report` de sklearn + párrafo interpretando qué clases le cuestan más al modelo

**Bloque 2 — 2 hrs: Terminar SVM**
- Entrenar variaciones: al menos kernel `linear` vs `rbf`, y dos valores de `C` (ej: 0.1, 1, 10)
- Matrices de confusión para cada variante
- Análisis por clase del modelo ganador SVM
- **La comparativa global DT vs SVM** — este ítem vale 0.5 pts y es lo que más diferencia al nivel "básico" del "bueno":
  - Tabla: accuracy, precision, recall, F1 de ambos modelos ganadores
  - Párrafo: en qué clases uno supera al otro y por qué (ej: SVM puede manejar mejor espacios de alta dimensión)

**Bloque 3 — 1 hr: Artículo científico**
- Búsqueda en Google Scholar: `"SVM" classification medical diagnosis 2020` o el dominio que prefieras
- Verificar que tenga DOI y esté en una revista (Elsevier, Springer, IEEE)
- Tomar notas de los 3 puntos: objetivo del estudio, cómo usaron SVM/DT, resultados

**Al salir del sábado:** criterios 1, 2 y 3 cerrados. Criterio 4 en borrador.

---

## 📅 Domingo — 3 a 4 horas
### Objetivo: Pulir, redactar investigación, validar y entregar

**1 hr — Redactar el artículo en el notebook**
- Celda Markdown con los 3 puntos bien desarrollados: objetivo, técnica usada y resultados
- No lo dejes como bullet points secos — dos párrafos bien escritos marcan la diferencia entre 0.66 y 1.0 pts

**1 hr — Revisión de calidad**
- Revisar que todas las respuestas en celdas Markdown sean más que una línea
- Asegurarse que los análisis expliquen el **por qué**, no solo el número
- Agregar al inicio del notebook la celda de **declaración de uso de IA** (obligatoria)

**30 min — Validación técnica final**
- `Kernel → Restart & Run All` — que todo corra sin errores de punta a punta
- Revisar que no haya celdas vacías ni warnings molestos

**30 min — Entrega**
- Guardar como `.ipynb`
- Subir a la plataforma y confirmar la entrega

---

## 💡 ¿Amplías el fin de semana?

**Mi recomendación: sí, agrega 2 horas el sábado si puedes.**

El punto donde más se pierde nota es la comparativa final DT vs SVM — no por falta de código sino por falta de análisis. Dos horas extra el sábado te permiten hacer esa comparativa en profundidad y pasar de un 8 a un 9.5. El domingo mejor tenerlo reservado como colchón, no como tiempo de producción.

---

## ⚡ Resumen ejecutivo (para pegar en tu agenda)

| Día | Tiempo | Entregable del día |
|-----|--------|-------------------|
| **Martes 27** | 2 hrs | ✅ EDA completo (8 preguntas + análisis) |
| **Miércoles 28** | 1 hr | ✅ DT: hiperparámetros explicados + 1er modelo |
| **Viernes 30** | 2 hrs | ✅ SVM: conceptos + normalización + 1er modelo |
| **Sábado** | 4–5 hrs | ✅ DT cerrado + SVM cerrado + artículo encontrado |
| **Domingo** | 3–4 hrs | ✅ Investigación redactada + revisión + entrega |

**Horas totales:** 12–14 hrs · **Margen de seguridad:** domingo completo como buffer
