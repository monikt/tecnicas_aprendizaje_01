# Patrones Avanzados — Python Clean Code

Para cuando el código va más allá de funciones sueltas: clases, módulos, arquitectura.

---

## Dataclasses en lugar de dicts

Cuando pasas configuración o agrupas datos relacionados:

```python
# ❌
def run_model(config):
    lr = config['learning_rate']
    epochs = config['epochs']

# ✅
from dataclasses import dataclass

@dataclass
class TrainingConfig:
    learning_rate: float = 0.001
    epochs: int = 100
    batch_size: int = 32
    early_stopping: bool = True

def run_model(config: TrainingConfig) -> None:
    ...
```

---

## Context managers para recursos

```python
# ❌
conn = get_db_connection()
result = conn.query(sql)
conn.close()  # Se olvida fácil

# ✅
with get_db_connection() as conn:
    result = conn.query(sql)
# Se cierra automáticamente
```

---

## Generators para datasets grandes

Cuando no necesitas todo en memoria:

```python
# ❌ Carga todo en RAM
def load_all_chunks(filepath: str) -> list[pd.DataFrame]:
    return [chunk for chunk in pd.read_csv(filepath, chunksize=10_000)]

# ✅ Procesa de a poco
def stream_chunks(filepath: str, size: int = 10_000):
    yield from pd.read_csv(filepath, chunksize=size)

for chunk in stream_chunks('big_file.csv'):
    process(chunk)
```

---

## Módulos: una responsabilidad por archivo

```
project/
├── data/
│   ├── loaders.py      # Solo carga de datos
│   ├── cleaners.py     # Solo limpieza
│   └── validators.py   # Solo validación
├── features/
│   ├── engineering.py  # Creación de features
│   └── selection.py    # Selección de features
├── models/
│   ├── training.py
│   └── evaluation.py
└── config.py           # Constantes y configuración global
```

Cada archivo tiene un rol claro. Si un archivo empieza a crecer más allá de ~200 líneas,
probablemente está haciendo dos cosas.

---

## Logging en lugar de prints

```python
# ❌ Para producción
print(f"Procesando {len(df)} filas...")

# ✅
import logging
logger = logging.getLogger(__name__)

logger.info(f"Procesando {len(df)} filas...")
logger.warning(f"Se encontraron {nulls} valores nulos en columna 'revenue'")
```

---

## Validación de inputs con assertions claras

```python
def calculate_growth_rate(current: float, previous: float) -> float:
    if previous == 0:
        raise ValueError("El valor anterior no puede ser cero — división indefinida")
    if current < 0 or previous < 0:
        raise ValueError(f"Los valores deben ser positivos. Recibido: current={current}, previous={previous}")
    
    return (current - previous) / previous
```