# Laboratorio: Regresión Lineal y Árboles de Decisión

**Técnicas de Aprendizaje Automático — Máster Universitario en Inteligencia Artificial**

## Descripción

Implementación y comparativa de modelos de regresión sobre el dataset de calidad del aire (UCI Air Quality Dataset). El notebook cubre desde el análisis exploratorio hasta la evaluación de modelos de regresión lineal y árboles de decisión.

Dataset: [UCI Air Quality](https://archive.ucimlrepo.edu/dataset/360/air+quality) — 9358 registros horarios de sensores químicos en una ciudad italiana (marzo 2004 – febrero 2005).

## Estructura del proyecto

```
tecnicas_aprendizaje_01/
├── CLAUDE.md                              ← instrucciones del proyecto
├── README.md                              ← este archivo
├── requirements.txt                       ← dependencias Python
├── skills/
│   ├── python-clean-code.md
│   └── estilo-escritura-usuario.md
├── src/
│   └── Laboratorio_Actividad_1.ipynb      ← notebook de entrega
├── proyectos_similares/
│   └── air-quality.ipynb
└── output/                                ← resultados generados
```

## Contenido del notebook

1. Carga y exploración del dataset (EDA)
2. Análisis descriptivo: tipos de variables, nulos, distribuciones
3. Correlaciones y selección de variables
4. Regresión lineal simple
5. Regresión lineal múltiple
6. Regresión con árboles de decisión
7. Comparativa de modelos (MAE, RMSE, R²)
8. Investigación: artículo científico aplicado

## Instalación

```bash
pip install -r requirements.txt
```

## Ejecución

```bash
jupyter notebook src/Laboratorio_Actividad_1.ipynb
```

## Dependencias

| Librería | Uso |
|---|---|
| `ucimlrepo` | Carga del dataset desde UCI ML Repository |
| `pandas` | Manipulación y análisis de datos |
| `numpy` | Operaciones numéricas |
| `matplotlib` | Visualizaciones |
| `scikit-learn` | Modelos de regresión lineal y árboles de decisión |
| `notebook` | Entorno Jupyter para ejecutar el `.ipynb` |