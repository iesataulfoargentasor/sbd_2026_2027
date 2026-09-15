---
title: "1.4. Primer procesamiento con Spark"
tags: [SBD, RA1]
---

# 1.4. Primer procesamiento con Spark

## Una tabla que se transforma

Un DataFrame contiene columnas con tipos definidos. PySpark permite describir operaciones y Spark prepara su ejecución. En esta unidad trabajamos con DataFrames y SQL; la administración de nodos se coordina con BDA.

En una terminal del entorno, `pyspark --master local[2]` abre una sesión interactiva con dos hilos locales. Desde la carpeta del laboratorio:

```python
from pyspark.sql import functions as F
esquema = 'id_reserva long, id_hotel int, canal string, fecha date, noches int, importe decimal(12,2)'
r = spark.read.schema(esquema).option('header', True).option('mode', 'FAILFAST').csv('datos/reservas.csv')
r.printSchema()
r.show()
r = r.withColumn('canal', F.lower(F.trim('canal')))
r.filter((F.col('canal') == 'web') & (F.col('noches') > 0)).select('id_reserva', 'noches').show()
```

`select` proyecta columnas; `filter` conserva filas; `withColumn` devuelve otro DataFrame. Los paréntesis de cada comparación evitan ambigüedades al combinar expresiones.

## Transformaciones y acciones

`select` y `filter` describen transformaciones. `count`, `show` y una escritura provocan ejecución. Definir una transformación y medir únicamente esa línea no mide el análisis completo. Varias acciones pueden recalcular trabajo si no se decide reutilizar resultados.

```python
r.createOrReplaceTempView('reservas')
spark.sql("SELECT canal, COUNT(*) AS reservas FROM reservas GROUP BY canal").show()
```

La vista temporal permite expresar operaciones sobre el mismo DataFrame con SQL. No es una copia persistente de los datos.

## Guardar una etapa

```python
r.write.mode('errorifexists').parquet('preparado_01')
```

Parquet conserva esquema y organiza datos por columnas. No resuelve por sí mismo errores de significado. Elegimos rutas distintas para fuente y salida.

## Tarea para practicar en clase

Filtra las reservas web y calcula cuántas son. Repite con SQL. Para el conjunto pequeño deben ser **4**. Comprueba que normalizar no cambia el total de seis reservas. Después explica por qué `collect()` sobre millones de filas puede desbordar la memoria del proceso conductor.

??? success "Idea clave"
    `show()` muestra una muestra limitada; `collect()` lleva todas las filas al proceso Python. Para exportar un conjunto grande, escribe desde Spark y recoge solo resúmenes pequeños.

El script completo [del laboratorio](entorno.md) añade controles y métricas a estas operaciones.
