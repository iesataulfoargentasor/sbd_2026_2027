---
title: "1.8. Elegir y evaluar la solución"
tags: [SBD, RA1]
---

# 1.8. Elegir y evaluar la solución

## Elegir según el problema

| Opción | Uso razonable en este caso | Coste que considerar |
| --- | --- | --- |
| Python estándar | Referencia pequeña y lógica sencilla | Desarrollo manual y memoria de estructuras |
| SQL en origen | Filtrar o agrupar datos ya disponibles en la base | Carga sobre el sistema operativo de negocio |
| Spark | Integrar fuentes y repetir transformaciones a mayor escala | Arranque, coordinación y recursos |
| Servicio gestionado | Entorno que el centro haya seleccionado | Coste, transferencia y administración |

No se exige contratar servicios. La elección se justifica con requisitos, no con popularidad. Spark local no es siempre más rápido que una consulta SQL o Python en una muestra pequeña.

## Medir una ejecución completa

```bash
python generar.py --salida datos_grandes --copias 10000
python analizar.py --entrada datos_grandes --salida resultados_grandes
python verificar.py resultados_grandes --copias 10000
```

Esto produce 60 000 reservas y 80 000 eventos. Es un escalón para medir, no un umbral universal de Big Data. El profesor ajustará el volumen para el ensayo del CE b y decidirá si debe ejecutarse en recursos del centro.

`metricas.json` registra filas, bytes de entrada, duración total del proceso de análisis —incluye arranque, controles y escrituras— y maestro Spark. Para medir memoria utiliza el monitor de procesos del entorno y registra también la JVM, no solo Python. Anota CPU, RAM, disco, versiones y procesos competidores.

Repite una comparación con la misma entrada y registra al menos tres ensayos si quieres discutir variabilidad. No compares una ejecución completa con otra que solo muestra diez filas. Si se alcanza un límite de memoria, conserva el error y reduce el tamaño.

## Calidad medible

| Dimensión | Control |
| --- | --- |
| Completitud | Cero ausencias en campos obligatorios |
| Unicidad | Una fila por clave de reserva y hotel |
| Validez | Fechas interpretables, noches positivas e importes no negativos |
| Relación | Cero claves huérfanas |
| Reconciliación | Reservas e importes conservados al integrar |
| Trazabilidad | Fuentes, reglas, versión y salida identificadas |

Estos umbrales son del laboratorio. En un proyecto real se acuerdan según uso. Menos tiempo no compensa una respuesta incorrecta. Registra también mantenimiento y esfuerzo de preparación; el coste no se reduce a segundos.

## Tarea para practicar en clase

Compara dos tamaños y explica cómo cambian tiempo y bytes. Separa lo medido de lo esperado. Después formula una decisión: continuar localmente, filtrar antes de transferir o solicitar otro entorno. No extrapoles linealmente a 500 GB sin probar los límites de memoria y E/S.
