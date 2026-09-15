---
title: "1.1. Del problema a las preguntas de análisis"
tags: [SBD, RA1]
---

# 1.1. Del problema a las preguntas de análisis

## El encargo de dirección

«Tenemos muchas reservas, pero parece que un canal cancela más. ¿Podemos comprobarlo?» Antes de elegir herramientas, acordamos qué significa cada palabra.

En esta práctica, una reserva es un identificador único. Una cancelación es la presencia de al menos un evento de tipo `cancelacion` asociado a esa reserva. Todos los registros pertenecen al periodo sintético de septiembre de 2026. No modelamos reaperturas ni modificaciones de estado posteriores.

## Preguntas comprobables

1. ¿Cuántas reservas hay por hotel y canal?
2. ¿Qué proporción tiene al menos una cancelación registrada?
3. ¿Cuántas noches se reservaron inicialmente y qué importe nominal suman?

El importe nominal incluye las reservas canceladas: no mide ingresos ni reembolsos. Las noches son noches de la reserva, no habitaciones ocupadas por fecha. Cada indicador debe llevar definición, unidad, población y periodo.

## Plan de trabajo

| Tarea | Depende de | Criterio de terminación |
| --- | --- | --- |
| Definir preguntas | Encargo | Tres preguntas y sus límites |
| Inventariar fuentes | Preguntas | Campos y claves documentados |
| Revisar calidad | Inventario | Errores detectados y decisión registrada |
| Integrar | Fuentes válidas | Una fila por reserva y relaciones verificadas |
| Calcular | Integración | Resultado pequeño contrastado |
| Ampliar | Cálculo correcto | Ejecución registrada con datos mayores |
| Comunicar | Verificación | Conclusiones con límites |

Añade responsable, estimación de tiempo y prioridad. Revisa al final tiempo previsto/real y explica una desviación. El criterio e evalúa la organización del trabajo, no entregar un cronograma inventado después.

## Tarea para practicar en clase

Una persona propone «medir la ocupación con la suma de noches». Escribe qué información falta: inventario de habitaciones, fechas efectivas, habitaciones por reserva y reglas para cancelaciones. Reformula la pregunta para poder responder con los datos disponibles.

??? success "Comprueba tu respuesta"
    Sí podemos medir noches reservadas inicialmente. No podemos calcular una tasa de ocupación fiable con esta fuente. El denominador y la distribución por fechas todavía no están disponibles.

Guarda tu encargo y plan: serán la primera parte de la [entrega](practica.md).
