---
title: "1.7. Analizar datos que siguen llegando"
tags: [SBD, RA1]
---

# 1.7. Analizar datos que siguen llegando

## Un informe que se actualiza

Batch procesa un conjunto delimitado. Un flujo puede seguir recibiendo datos. En esta introducción emplearemos microprocesamiento por lotes: cada grupo de eventos actualiza el resultado. No hay una promesa de respuesta instantánea.

El laboratorio cuenta **eventos por tipo**; no calcula el estado definitivo de las reservas. Eso permite ver la llegada incremental sin confundir un evento con una reserva.

## Ensayo reproducible

En la carpeta del laboratorio, con el entorno activo:

```bash
python streaming.py --entrada datos --trabajo flujo_01
```

El programa crea un directorio de entrada vacío y un checkpoint. Publica un primer fichero con confirmaciones, espera a procesarlo y comprueba seis eventos. Después publica otro con dos cancelaciones y comprueba ocho. Escribe `flujo_01/evidencias.json` y detiene la consulta. Para repetir, utiliza una carpeta nueva.

El núcleo del ensayo es:

```python
flujo = spark.readStream.schema(esquema_eventos).json(carpeta_entrada)
conteo = flujo.groupBy('tipo').count()
consulta = conteo.writeStream.outputMode('complete').format('memory').queryName('conteo_eventos').start()
```

El script descargable añade checkpoint, publicación de lotes, espera y verificaciones. La tabla en memoria es una salida de demostración, no un almacén de producción ni una prueba de recuperación duradera.

## Tiempo del hecho y tiempo de llegada

Una cancelación puede producirse a las 10:00 y recibirse a las 10:05. Nuestro primer ensayo solo distingue el orden de llegada. Si quisiéramos informes por hora real, necesitaríamos fecha del evento y política para datos tardíos. Ventanas, watermarking y joins entre flujos se ampliarán después.

## Tarea para practicar en clase

Explica qué pasaría si el segundo fichero se volviera a publicar con otro nombre: se trataría como otra entrada y el conteo de eventos podría repetirse. Un checkpoint no sustituye una regla de deduplicación por identidad de negocio.

??? success "Comprobación"
    Primera etapa: seis confirmaciones. Segunda: seis confirmaciones y dos cancelaciones. No son ocho reservas; siguen siendo seis. Guarda los dos resultados y la duración observada, sin extrapolar garantías a un clúster.

Consulta técnica: [guía oficial de Structured Streaming](https://spark.apache.org/docs/3.5.6/structured-streaming-programming-guide.html).
