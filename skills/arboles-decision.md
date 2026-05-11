# Skill: Árboles de Decisión — TAA

## Propósito

Este skill define cómo trabajar el tema de árboles de decisión en el notebook de entrega.
Se aplica cada vez que se habla de `DecisionTreeRegressor`, hiperparámetros, overfitting
o comparativas con modelos lineales.

---

## Fuente de referencia

Todos los términos, definiciones y criterios técnicos de esta sección se basan en:

**`proyectos_similares/Arboles_decision/Tema 6_TAA.pdf`**
_Técnicas de Aprendizaje Automático — Prof. José Manuel Bernal — UNIR_

Antes de responder cualquier pregunta sobre árboles de decisión, consultar ese PDF
para usar los mismos términos y definiciones que el profesor utiliza en la asignatura.

---

## Qué evaluar al generar código Python para árboles de decisión

1. **Verificar estilo** contra `@skills/python-clean-code.md` antes de escribir.
2. **Máximo 20 líneas por celda** — si la lógica es mayor, dividir en celdas con propósito distinto.
3. **Constantes en MAYÚSCULAS** al inicio de celda: `MAX_PROFUNDIDAD`, `MIN_MUESTRAS_HOJA`, etc.
4. **Variables en español** que describan lo que contienen:
   - `modelo_arbol` no `dt` ni `clf`
   - `profundidad_maxima` no `max_d`
   - `predicciones_test` no `y_pred`
5. Sin funciones helper locales. Usar llamadas directas a sklearn y matplotlib.

---

## Hiperparámetros clave — terminología del PDF

Cuando se expliquen hiperparámetros, usar los términos del Tema 6. Los nombres en
código son los de sklearn; la explicación debe usar el lenguaje del PDF.

| Hiperparámetro sklearn | Qué controla |
|---|---|
| `criterion` | Función de impureza para evaluar la calidad de cada división |
| `splitter` | Estrategia para elegir la división en cada nodo |
| `max_depth` | Profundidad máxima del árbol (controla complejidad) |
| `min_samples_split` | Mínimo de muestras para dividir un nodo interno |
| `min_samples_leaf` | Mínimo de muestras que debe tener una hoja |
| `max_features` | Número máximo de variables a considerar por división |
| `min_impurity_decrease` | Reducción mínima de impureza para aceptar una división |

---

## Métricas obligatorias para árboles de decisión

La rúbrica exige: **MAE, R² y RMSLE**. El RMSLE es específico de esta sección;
no se usa en regresión lineal.

```python
from sklearn.metrics import mean_absolute_error, r2_score, mean_squared_log_error
import numpy as np

RMSLE = np.sqrt(mean_squared_log_error(y_real, y_predicho))
```

Nota: `mean_squared_log_error` requiere que todos los valores sean positivos.
Si `y` está estandarizado (valores negativos), aplicar shift antes de calcular RMSLE.

---

## Detección de overfitting — patrón obligatorio

Comparar siempre métricas train vs test. El patrón estándar:

```python
r2_entrenamiento = r2_score(y_train, modelo_arbol.predict(X_train))
r2_test          = r2_score(y_test,  modelo_arbol.predict(X_test))
print(f"R² entrenamiento: {r2_entrenamiento:.4f}")
print(f"R² test:          {r2_test:.4f}")
print(f"Diferencia:       {r2_entrenamiento - r2_test:.4f}")
```

Umbral de referencia del PDF: si la diferencia supera 0.10, hay overfitting significativo.

---

## Visualización del árbol

La rúbrica exige visualizar el árbol. Usar `plot_tree` con profundidad limitada
para que sea legible:

```python
from sklearn.tree import plot_tree
plot_tree(modelo_arbol, max_depth=3, feature_names=X.columns,
          filled=True, rounded=True, fontsize=8)
```

No visualizar el árbol completo si `max_depth > 5` — sería ilegible.

---

## Comparativa final — tabla obligatoria

La rúbrica exige una tabla resumen con todos los modelos. Formato mínimo:

| Modelo | MAE test | R² test | Observación |
|---|---|---|---|
| Regresión Lineal Simple | — | — | 1 variable predictora |
| Regresión Lineal Múltiple | — | — | 12 variables predictoras |
| Árbol de Decisión | — | — | depth=10, criterion=poisson |