---
title: "1.6. Extraer información automáticamente"
tags: [SBD, RA1]
---

# 1.6. Extraer información automáticamente

## Definir antes de sumar

Calcularemos reservas, noches iniciales, importe nominal y proporción de reservas con cancelación. Agrupamos por hotel y canal. El denominador de la tasa son las reservas de cada grupo, no todos los eventos ni todas las reservas del hotel.

Sobre el DataFrame `integrado` de [1.5](integracion.md):

```python
resumen = integrado.groupBy('hotel', 'canal').agg(
    F.count('*').alias('reservas'),
    F.sum('noches').alias('noches'),
    F.sum('importe').alias('importe'),
    F.sum('cancelada').alias('canceladas')
).withColumn('tasa_cancelacion', F.round(F.col('canceladas') / F.col('reservas'), 4))
resumen.orderBy('hotel', 'canal').show()
```

`count('*')` cuenta filas; `count('importe')` excluye nulos de esa columna. No intercambies ambos sin conocer la calidad. Una media global no se obtiene promediando medias de grupos de tamaños distintos.

## Resultado de referencia

| Hotel | Canal | Reservas | Noches | Importe nominal (€) | Canceladas | Proporción |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Laredo | ota | 1 | 2 | 180 | 1 | 1,0000 |
| Laredo | web | 2 | 4 | 400 | 0 | 0,0000 |
| Potes | ota | 1 | 4 | 480 | 0 | 0,0000 |
| Potes | web | 2 | 5 | 600 | 1 | 0,5000 |

Totales: **6 reservas, 15 noches, 1 660 euros nominales y 2 reservas canceladas**. La proporción global es 2/6, no la media de las cuatro proporciones.

## Información e interpretación

Podemos afirmar que, en esta muestra, OTA de Laredo tiene una cancelación de una reserva. No demuestra que el canal cause cancelaciones ni permite generalizar a otro periodo. Con una observación, el porcentaje es muy inestable.

El script `referencia.py` calcula estos datos con Python estándar; `verificar.py` contrasta la salida de Spark con los valores esperados. Dos programas que producen el mismo error no bastan: comprueba también a mano las seis filas y el significado del indicador.

## Tarea para practicar en clase

Añade una salida por canal, conservando una fila por reserva. Resultado global por canal: web tiene cuatro reservas y una cancelada; OTA, dos y una. Explica por qué ordenar solo por número de cancelaciones y ordenar por proporción responde a preguntas diferentes.

Guarda resultados pequeños en CSV y el conjunto integrado en Parquet. Las visualizaciones y cuadros de mando tendrán su desarrollo posterior en SBD.
