# 📘 Batch vs Streaming

## Batch Processing

El batch processing es un enfoque de procesamiento de datos donde la información se maneja en bloques discretos (por ejemplo, archivos, particiones por fecha o rangos de tiempo). Los datos se recopilan durante un periodo y luego se procesan en una sola ejecución.

### Características principales:

* Procesamiento por ventanas de tiempo.
* Alta reproducibilidad y auditabilidad.
* Menor complejidad operativa.
* Ideal para cargas históricas y entrenamiento de modelos de IA.

## Streaming Processing

El streaming processing procesa los datos de forma continua a medida que los eventos llegan al sistema, con baja latencia y manejo de estado en tiempo real.

### Características principales:

* Procesamiento evento a evento.
* Latencia baja.
* Mayor complejidad (manejo de estado, eventos tardíos).
* Útil para features en tiempo real y sistemas online.

En arquitecturas de datos modernas, el batch suele ser la fuente de verdad histórica, mientras que el streaming actúa como una optimización para casos de uso en tiempo real.

# 🔁 Idempotencia

Un pipeline de datos es idempotente cuando puede ejecutarse múltiples veces produciendo siempre el mismo resultado final, sin generar duplicados ni inconsistencias.

## La idempotencia permite:

* Reprocesar datos históricos (backfills).
* Corregir errores sin comprometer la integridad del dataset.
* Garantizar consistencia en features usados por modelos de IA.
* En sistemas de IA, la idempotencia es un requisito de diseño, no una optimización.

# 🤖 Importancia del reprocesamiento en sistemas de IA

### En sistemas de IA, el reprocesamiento es una operación habitual debido a:

* Cambios en reglas de limpieza.
* Corrección de errores históricos.
* Evolución de features.
* Nuevas versiones de modelos.

### Si un pipeline no es idempotente, el reprocesamiento puede:

* Alterar silenciosamente los datos.
* Invalidar entrenamientos previos.
* Romper la trazabilidad y explicabilidad del modelo.

Un pipeline idempotente permite reconstruir datasets completos de forma confiable y reproducible, garantizando la estabilidad del sistema de IA.

# 🧱 Estrategias de escritura de datos

## Append-only

Estrategia en la que los datos solo se insertan, sin modificar ni eliminar registros existentes.

### Características:

* Conserva el histórico completo.
* Simple de implementar.
* Requiere deduplicación posterior si hay reprocesamientos.

Uso común: capas de datos crudos (raw), logs y eventos.

## Upsert (Insert + Update)

Estrategia que inserta nuevos registros o actualiza los existentes basándose en una clave única.

### Características:

* Soporta idempotencia.
* Permite corrección de datos históricos.
* Requiere una clave bien definida.

Uso común: datos limpios (cleaned), dimensiones y tablas de features.

## Overwrite (Replace)

Estrategia en la que un conjunto de datos se elimina y se vuelve a cargar completamente, generalmente por partición.

### Características:

* Resultados deterministas.
* Simple conceptualmente.
* Puede ser costosa en grandes volúmenes si no se particiona.

Uso común: snapshots, particiones por fecha y datasets para entrenamiento de modelos.

# 🧠 Resumen conceptual

## Capa de datos	Estrategia recomendada
-----------------------------------------------------------------------
Raw	              -> Append-only
Cleaned	          -> Upsert
Features	        -> Upsert / Overwrite por partición
Training datasets	-> Overwrite versionado