---
title: "1.5. Integrar fuentes y relacionar datos"
tags: [SBD, RA1]
---

# 1.5. Integrar fuentes y relacionar datos

## El join tiene consecuencias

En la sesión de [1.4](spark.md), carga el catálogo:

```python
h = spark.read.schema('id_hotel int, hotel string, localidad string').option('header', True).csv('datos/hoteles.csv')
r.join(h, 'id_hotel', 'left').show()
r.join(h, 'id_hotel', 'left_anti').show()
```

El `left` conserva reservas; si falta hotel, sus atributos serán nulos. El `left_anti` detecta reservas sin correspondencia. Un `inner` las descartaría, pudiendo ocultar errores. El catálogo debe tener una sola fila por clave.

## JSON anidado y múltiples eventos

```python
e = spark.read.schema('id_evento long, id_reserva long, tipo string, detalle struct<origen:string>').json('datos/eventos.jsonl')
e.select('id_evento', 'id_reserva', 'detalle.origen').show()
```

Una reserva confirmada y después cancelada tiene dos eventos. Si unimos ambos directamente y sumamos el importe, la reserva aparece dos veces. Para nuestra pregunta primero resumimos los eventos a **una fila por reserva**:

```python
canceladas = e.filter(F.col('tipo') == 'cancelacion').select('id_reserva').distinct().withColumn('cancelada', F.lit(1))
integrado = r.join(h, 'id_hotel', 'left').join(canceladas, 'id_reserva', 'left').fillna({'cancelada': 0})
```

Aquí `distinct` es correcto porque la regla es existencia de cancelación, no número de eventos. Una reapertura exigiría otra regla y una secuencia temporal: no la inventamos.

## Comprobaciones

- Seis reservas antes y después del join en el conjunto mínimo.
- Cero reservas sin hotel y cero eventos sin reserva.
- Dos reservas con cancelación.
- El importe total inicial sigue siendo 1 660 euros.

`unionByName` sirve para apilar lotes de estructura compatible; no relaciona una reserva con un hotel. Requiere revisar tipos y duplicados entre lotes.

## Puente con MongoDB y BDA

El paquete incluye `extraer_mongo.py`, que lee **solo** `id_hotel`, `hotel` y `localidad` desde una colección y exporta el catálogo. No contiene credenciales. Con una colección preparada por el profesor:

```bash
python -m pip install pymongo==4.10.1
python extraer_mongo.py --base hotel --coleccion hoteles --salida catalogo_mongo.csv
```

La URI se proporciona en la variable `MONGO_URI` del entorno, nunca en los apuntes. Los documentos deben tener las claves del diccionario; si los de BDA tienen otra forma, documenta la correspondencia antes de usarlos. El análisis admite `--catalogo catalogo_mongo.csv`. Así conectamos el sistema de origen, el fichero intermedio y Spark sin reconstruir el replica set.

Extensión guiada en `mongosh`: `db.hoteles.aggregate([{$project: {_id: 0, id_hotel: 1, hotel: 1, localidad: 1}}])`. Seleccionar en origen reduce transferencia; no prueba distribución del cálculo.

## Tarea para practicar en clase

Predice el resultado de unir reservas con **todos** los eventos antes de resumir. En el conjunto pequeño aparecerán ocho filas y el total inflado será 2 040 euros. Explica de dónde vienen los 380 euros adicionales y corrige el orden del proceso.
