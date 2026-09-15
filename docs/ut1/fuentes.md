---
title: "1.3. Conocer y preparar las fuentes"
tags: [SBD, RA1]
---

# 1.3. Conocer y preparar las fuentes

## Primero: qué representa cada registro

La **granularidad** es el significado de una fila. Una fila de reservas representa una reserva; una fila de eventos representa un hecho ocurrido sobre ella. Una reserva puede tener varios eventos. Mezclar ambas granularidades antes de sumar puede duplicar importes.

| Fuente | Clave | Campos principales | Granularidad |
| --- | --- | --- | --- |
| reservas.csv | id_reserva | id_hotel, canal, fecha, noches, importe | Una reserva |
| hoteles.csv | id_hotel | hotel, localidad | Un hotel |
| eventos.jsonl | id_evento | id_reserva, tipo, detalle.origen | Un evento |

Los identificadores son enteros; `fecha` es fecha; `importe` usa decimal con dos posiciones. El JSON incluye un objeto anidado `detalle`. No se deduce el significado de una columna únicamente por su tipo.

## Calidad antes de integrar

1. Comprobar campos obligatorios y tipos.
2. Detectar claves repetidas.
3. Validar noches positivas e importe no negativo.
4. Normalizar el canal: espacios y mayúsculas no deben crear categorías artificiales.
5. Comprobar correspondencia entre reservas, hoteles y eventos.
6. Conservar fuente y registrar cualquier cambio.

En el paquete, `analizar.py` rechaza valores inválidos y claves duplicadas. No aplica una eliminación arbitraria de duplicados: dos reservas con la misma clave y distinto importe necesitan una regla de negocio.

## Ejemplo: un dato ausente

Si falta `importe`, reemplazarlo por cero hace que el total parezca completo. Una política posible es separar el registro y publicar cobertura; otra es detener el cálculo. Nuestro laboratorio detiene el proceso, para que ninguna ausencia quede oculta.

Una fecha que no se puede interpretar debe detectarse. El esquema se declara y la lectura usa modo estricto; además se comprueba que no queden nulos en campos obligatorios.

## Tarea para practicar en clase

Genera una carpeta de datos nueva y altera una copia: introduce un identificador de hotel inexistente, unas noches negativas o repite una reserva. Ejecuta el análisis y conserva el mensaje del control que lo detiene. Restaura generando otra carpeta, no borrando el registro para ocultar el problema.

??? success "Qué debe observarse"
    No se genera un informe válido si hay una referencia huérfana, una clave repetida o un valor fuera de dominio. El original permanece disponible y la corrección debe tener una explicación.

Guarda un diccionario con nombre, tipo, significado, unidad, regla y procedencia. Es parte de CE c, d y g.
