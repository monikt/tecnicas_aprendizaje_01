# Diccionario de Datos — Dataset CoverType (UCI id=31)

Dataset para **predecir el tipo de cubierta forestal** a partir de variables cartográficas, en el Bosque Nacional Roosevelt (norte de Colorado). Cada observación corresponde a una celda de 30 × 30 metros.

- **Total de columnas:** 55 (54 predictoras + 1 objetivo)
- **Instancias:** 581.012
- **Valores nulos:** ninguno
- **Variable objetivo:** `Cover_Type`

El orden de las columnas en esta tabla corresponde al orden original de la base de datos.

---

## 1. Variables Continuas (10) — cuantitativas

| # | Variable | Tipo | Unidad | Descripción |
|---|----------|------|--------|-------------|
| 1 | `Elevation` | Entero | Metros | Elevación sobre el nivel del mar |
| 2 | `Aspect` | Entero | Grados azimut | Orientación de la ladera en grados acimutales (0–360) |
| 3 | `Slope` | Entero | Grados | Pendiente del terreno |
| 4 | `Horizontal_Distance_To_Hydrology` | Entero | Metros | Distancia horizontal a la masa de agua superficial más cercana |
| 5 | `Vertical_Distance_To_Hydrology` | Entero | Metros | Distancia vertical a la masa de agua superficial más cercana |
| 6 | `Horizontal_Distance_To_Roadways` | Entero | Metros | Distancia horizontal a la carretera más cercana |
| 7 | `Hillshade_9am` | Entero | Índice 0–255 | Índice de sombreado del relieve a las 9:00 (solsticio de verano) |
| 8 | `Hillshade_Noon` | Entero | Índice 0–255 | Índice de sombreado del relieve al mediodía (solsticio de verano) |
| 9 | `Hillshade_3pm` | Entero | Índice 0–255 | Índice de sombreado del relieve a las 15:00 (solsticio de verano) |
| 10 | `Horizontal_Distance_To_Fire_Points` | Entero | Metros | Distancia horizontal al punto de ignición de incendios más cercano |

> Nota técnica: aunque su tipo de dato es entero (`int64`), son variables **continuas** porque miden magnitudes en una escala numérica. Esto es relevante para SVM, que **sí requiere normalización** de estas columnas.

---

## 2. Variables Categóricas (44) — cualitativas binarias (0/1)

Codificadas con *one-hot encoding*: `0` = ausencia, `1` = presencia.

### 2.1 Áreas Silvestres — `Wilderness_Area` (4 columnas)

Designación del área silvestre a la que pertenece la observación.

| Variable | Área Silvestre | Perfil de elevación |
|----------|----------------|---------------------|
| `Wilderness_Area1` | Rawah | Intermedio/bajo |
| `Wilderness_Area2` | Neota | Más alto |
| `Wilderness_Area3` | Comanche Peak | Intermedio/bajo |
| `Wilderness_Area4` | Cache la Poudre | Más bajo |

### 2.2 Tipos de Suelo — `Soil_Type` (40 columnas)

Designación del tipo de suelo según los códigos ELU (*Ecological Land Unit*) del Servicio Forestal de EE. UU. Cada columna `Soil_Type1` … `Soil_Type40` indica la presencia (1) o ausencia (0) de un tipo de suelo concreto en esa celda.

> Las 40 columnas son mutuamente excluyentes a nivel de fila: cada observación tiene exactamente un tipo de suelo activo. El detalle geológico de cada código ELU está en el archivo oficial `covtype.info` del repositorio UCI.

---

## 3. Variable Objetivo — `Cover_Type`

Tipo de cubierta forestal a predecir. Entero del 1 al 7 (problema de clasificación multiclase).

| Código | Etiqueta (inglés) | Etiqueta (español) |
|--------|-------------------|--------------------|
| 1 | Spruce/Fir | Abeto/Pícea |
| 2 | Lodgepole Pine | Pino Lodgepole |
| 3 | Ponderosa Pine | Pino Ponderosa |
| 4 | Cottonwood/Willow | Álamo/Sauce |
| 5 | Aspen | Álamo temblón |
| 6 | Douglas-fir | Abeto de Douglas |
| 7 | Krummholz | Krummholz (vegetación de límite arbóreo) |

### Distribución por área (contexto ecológico)

- **Neota (Área 2):** predomina *Spruce/Fir* (Tipo 1).
- **Rawah y Comanche Peak (Áreas 1 y 3):** predomina *Lodgepole Pine* (Tipo 2), seguido de *Spruce/Fir* y *Aspen* (Tipo 5).
- **Cache la Poudre (Área 4):** *Ponderosa Pine* (Tipo 3), *Douglas-fir* (Tipo 6) y *Cottonwood/Willow* (Tipo 4).

---

## 4. Notas para el Modelado

- **El dataset está desbalanceado:** las clases 1 y 2 concentran más del 85% de las instancias. Tenerlo en cuenta al evaluar (usar F1 por clase, no solo accuracy).
- **Árboles de Decisión:** no requieren normalización (invariantes a escala).
- **SVM:** requiere normalizar las 10 variables continuas con `StandardScaler`. Las 44 binarias ya están en escala 0/1.
- **Origen:** datos del USGS y USFS; cubierta real determinada por el RIS del USFS Región 2.

---

*Fuente: UCI Machine Learning Repository — Covertype Data Set (https://archive.ics.uci.edu/dataset/31/covertype) y archivo `covtype.info`.*
