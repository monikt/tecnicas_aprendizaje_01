---
name: python-clean-code
description: >
  Genera código Python limpio, minimalista y con estilo humano — especialmente para
  data science y análisis de datos. Úsalo siempre que el usuario pida escribir,
  refactorizar o revisar código Python. Aplica principios de clean code: nombres
  autoexplicativos, funciones con una sola responsabilidad, manejo explícito de errores,
  y cero comentarios redundantes. El código debe sonar como lo escribió un dev senior
  experimentado, no una IA. Actívalo ante cualquier petición de código Python, ya sea
  un script nuevo, una función, un pipeline de datos, o una revisión de código existente.
---
 
# Python Clean Code
 
## Propósito
 
Escribir Python que un colega senior pueda leer sin fruncir el ceño. El objetivo no es
impresionar — es que el código sea obvio, predecible y fácil de mantener.
 
Contexto del usuario: principalmente **data science y análisis de datos**, con preferencia
por un estilo **minimalista** (lo mínimo necesario, sin floritura).
 
---
 
## Principios Core
 
### 1. Nombres que no necesitan comentario
 
El nombre lo dice todo. Si necesitas un comentario para explicar qué hace una variable
o función, el nombre está mal.
 
```python
# ❌ Esto
def calc(d, t):
    return d / t
 
# ✅ Esto
def calculate_velocity(distance_km: float, time_hours: float) -> float:
    return distance_km / time_hours
```
 
Para data science en particular:
- Nada de `df2`, `df_final`, `df_new` — usa nombres que digan qué contiene el DataFrame
- Nada de `x`, `y` fuera de contextos matemáticos muy obvios
- Las columnas que crees deben tener nombres que se lean como texto normal
```python
# ❌
df2 = df[df['col1'] > 0]
df2['new'] = df2['col2'] / df2['col3']
 
# ✅
active_users = users[users['age'] > 0]
active_users['revenue_per_visit'] = active_users['total_revenue'] / active_users['visit_count']
```
 
---
 
### 2. Funciones pequeñas con una sola responsabilidad
 
Una función hace una cosa. Si la función tiene más de ~20 líneas o su nombre incluye
"and" / "y", probablemente está haciendo demasiado.
 
```python
# ❌ Hace todo junto
def process_sales_data(filepath):
    df = pd.read_csv(filepath)
    df = df.dropna()
    df['date'] = pd.to_datetime(df['date'])
    df['month'] = df['date'].dt.month
    df['revenue_usd'] = df['revenue'] * 0.85
    summary = df.groupby('month')['revenue_usd'].sum()
    summary.to_csv('output.csv')
    return summary
 
# ✅ Cada función tiene su rol
def load_sales(filepath: str) -> pd.DataFrame:
    return pd.read_csv(filepath)
 
def clean_sales(df: pd.DataFrame) -> pd.DataFrame:
    return df.dropna().assign(date=lambda x: pd.to_datetime(x['date']))
 
def enrich_sales(df: pd.DataFrame, exchange_rate: float = 0.85) -> pd.DataFrame:
    return df.assign(
        month=df['date'].dt.month,
        revenue_usd=df['revenue'] * exchange_rate
    )
 
def summarize_by_month(df: pd.DataFrame) -> pd.Series:
    return df.groupby('month')['revenue_usd'].sum()
```
 
Bonus: ahora puedes testear cada pieza por separado.
 
---
 
### 3. Comentarios solo cuando el "por qué" no es obvio
 
El código explica el *qué*. Los comentarios explican el *por qué*, cuando no es obvio.
 
```python
# ❌ Comentario que repite el código
# Filtramos filas con edad mayor a 0
valid_users = users[users['age'] > 0]
 
# ✅ Comentario que aporta contexto real
# Excluimos edad=0 porque el formulario usa 0 como valor por defecto cuando no se ingresa
valid_users = users[users['age'] > 0]
```
 
**Regla práctica**: si lees el código y el comentario dice lo mismo que el código,
borra el comentario.
 
---
 
### 4. Manejo explícito de errores
 
No uses `except Exception` a ciegas. Captura errores específicos y con mensajes útiles.
 
```python
# ❌
try:
    df = pd.read_csv(filepath)
except:
    print("Error")
 
# ✅
def load_dataset(filepath: str) -> pd.DataFrame:
    try:
        return pd.read_csv(filepath)
    except FileNotFoundError:
        raise FileNotFoundError(f"No se encontró el archivo: {filepath}")
    except pd.errors.EmptyDataError:
        raise ValueError(f"El archivo está vacío: {filepath}")
```
 
Para pipelines de datos, es mejor fallar rápido y con contexto que continuar con datos
corruptos silenciosamente.
 
---
 
### 5. Type hints siempre
 
En data science se omiten mucho. No deberían — hacen el código legible sin abrir la
función para entender qué espera y qué devuelve.
 
```python
# ❌
def get_top_customers(df, n):
    ...
 
# ✅
def get_top_customers(df: pd.DataFrame, n: int = 10) -> pd.DataFrame:
    ...
```
 
Tipos útiles para data science:
```python
from typing import Optional
import pandas as pd
import numpy as np
 
def process(
    df: pd.DataFrame,
    columns: list[str],
    threshold: float = 0.5,
    label: Optional[str] = None
) -> pd.DataFrame:
    ...
```
 
---
 
## Patrones para Data Science
 
### Pipeline encadenado con `.pipe()`
 
En lugar de variables intermedias que no aportan:
 
```python
# ❌ Variables basura
df1 = load_data(filepath)
df2 = clean_data(df1)
df3 = enrich_data(df2)
result = aggregate(df3)
 
# ✅ Pipeline legible
result = (
    load_data(filepath)
    .pipe(clean_data)
    .pipe(enrich_data)
    .pipe(aggregate)
)
```
 
### `.assign()` en lugar de mutación directa
 
```python
# ❌ Muta el DataFrame original
df['profit_margin'] = df['profit'] / df['revenue']
df['is_profitable'] = df['profit_margin'] > 0.2
 
# ✅ Crea uno nuevo, predecible
enriched = df.assign(
    profit_margin=lambda x: x['profit'] / x['revenue'],
    is_profitable=lambda x: x['profit_margin'] > 0.2
)
```
 
### Constantes arriba, no números mágicos
 
```python
# ❌
filtered = df[df['score'] > 0.75]
converted = df['price'] * 4200
 
# ✅
MINIMUM_SCORE_THRESHOLD = 0.75
COP_PER_USD = 4200
 
filtered = df[df['score'] > MINIMUM_SCORE_THRESHOLD]
converted = df['price'] * COP_PER_USD
```
 
---
 
## Cómo Aplicar Esta Skill
 
Cuando el usuario pida código Python:
 
1. **Escribe primero, explica después** — entrega el código limpio directamente, sin
   preámbulo largo. Una línea de contexto es suficiente antes del bloque.
2. **Usa comentarios con criterio** — solo donde el "por qué" no sea obvio. El estilo
   del usuario es minimalista; no satures de comentarios.
3. **Ofrece alternativas cuando haya trade-offs reales** — por ejemplo, si `.pipe()`
   vs variables intermedias cambia legibilidad en ese caso específico.
4. **Si el código del usuario tiene problemas de clean code**, señálalos brevemente
   antes o después — sin regañar, como lo haría un colega en code review.
5. **Para refactorizaciones**, muestra antes/después con una línea explicando el cambio
   principal. No necesitas explicar cada línea.
---
 
## Qué Evitar
 
| ❌ Evitar | ✅ Hacer en cambio |
|---|---|
| `df_copy`, `df_final`, `df2` | Nombres que describen el contenido |
| `except Exception: pass` | Capturar errores específicos con mensaje |
| Comentarios que repiten el código | Comentarios que explican el contexto |
| Funciones de 50 líneas que hacen todo | Funciones pequeñas y componibles |
| Números mágicos inline | Constantes con nombres descriptivos |
| Código sin type hints | Firmas tipadas desde el principio |
 
---
 
## Recursos adicionales
 
Si la petición involucra patrones más avanzados (clases, módulos, arquitectura),
lee `references/advanced-patterns.md`.
