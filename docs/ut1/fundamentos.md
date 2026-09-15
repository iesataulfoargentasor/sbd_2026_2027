---
title: "1.2. Fundamentos para tratar datos"
tags: [SBD, RA1]
---

# 1.2. Fundamentos para tratar datos

## Conjuntos y relaciones con nombres conocidos

Sea R el conjunto de reservas y H el de hoteles. Cada reserva contiene un `id_hotel` que debe corresponder a un elemento de H. La relación es muchas reservas a un hotel. Su representación tabular permite un join; no obliga a que el resultado conserve el número de filas si el catálogo contiene claves repetidas.

- **Unión:** reúne elementos; en datos hay que decidir si se conservan duplicados.
- **Intersección:** identifica claves presentes en ambas fuentes.
- **Diferencia:** descubre reservas sin hotel conocido.
- **Función:** asigna una salida a cada entrada; una normalización de canal debe ser determinista.

## Predicados y lógica

Un predicado decide si un registro cumple una condición. `noches > 0 AND canal = 'web'` exige ambas. `OR` permite cualquiera. `NOT` niega.

| A | B | A AND B | A OR B |
| --- | --- | --- | --- |
| verdadero | verdadero | verdadero | verdadero |
| verdadero | falso | falso | verdadero |
| falso | verdadero | falso | verdadero |
| falso | falso | falso | falso |

Un nulo no equivale a cero. En SQL, comparar con un nulo puede producir desconocido: usa `IS NULL` para detectarlo. Una fila cuyo filtro no es verdadero no se conserva. Decide el tratamiento de los ausentes antes de calcular.

## Algoritmos y complejidad

Para localizar el hotel de cada reserva podemos recorrer todo el catálogo cada vez:

```python
for reserva in reservas:
    for hotel in hoteles:
        if reserva['id_hotel'] == hotel['id_hotel']:
            print(reserva['id_reserva'], hotel['hotel'])
```

Con n reservas y m hoteles, se realizan n × m comparaciones: **O(nm)**. Otra estrategia construye un diccionario:

```python
por_id = {h['id_hotel']: h['hotel'] for h in hoteles}
for reserva in reservas:
    nombre = por_id.get(reserva['id_hotel'])
```

Con claves únicas y búsqueda hash de coste medio constante, el trabajo esperado es **O(n+m)** y el diccionario consume **O(m)** memoria. No es una garantía universal de tiempo constante ni describe todos los joins de Spark.

O(n) crece proporcionalmente a las filas; una ordenación por comparaciones suele requerir O(n log n). La notación expresa crecimiento, no segundos. Red, disco, serialización y distribución también influyen.

## Tarea para practicar en clase

Para 1 000 000 de reservas y 200 hoteles, compara el número aproximado de pasos de las dos estrategias. Después explica qué sucede si dos hoteles comparten identificador.

??? success "Comprueba tu respuesta"
    La búsqueda anidada realiza 200 millones de comparaciones. La estrategia de diccionario requiere aproximadamente 200 inserciones y un millón de búsquedas, bajo sus supuestos. Una clave repetida sobrescribe una entrada: antes de construir el diccionario hay que validar unicidad.

En [integración](integracion.md) trasladaremos estas ideas a DataFrames. No cargues un catálogo arbitrariamente grande en memoria solo porque el ejemplo pequeño permite hacerlo.
