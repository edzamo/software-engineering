# Búsqueda con Elasticsearch: índices, Query DSL y relevancia

Cómo un buscador encuentra y **ordena** resultados entre millones de documentos, y cómo se mide si los ordena bien. Sirve igual para OpenSearch (el fork de Elasticsearch).

> Relacionado: [`caso-buscador-subastas.md`](../02-casos/caso-buscador-subastas.md) (el caso completo), [`02-databases-sql-vs-nosql.md`](02-databases-sql-vs-nosql.md), [`../microservices-patterns/cqrs.md`](../../03-arquitectura/03-patrones-distribuidos/cqrs.md) (Elasticsearch como vista de lectura), [`../ai-engineering/conceptos/06-memoria-busqueda-y-rag.md`](../../06-ia/ai-engineering/conceptos/06-memoria-busqueda-y-rag.md) (vectores y RAG).

## 🍎 Con la frutería
La base de datos es el **almacén**: sabe exactamente qué caja tiene cada fruta. Elasticsearch es el **índice alfabético pegado en la entrada**: dice "manzana → cajas 4, 9, 31" sin recorrer el almacén. Y la **relevancia** es el empleado que, entre las 31 cajas, pone **arriba la que el cliente probablemente quiere**.

| Concepto | En la frutería |
|---|---|
| **Índice invertido** | El índice del libro: palabra → en qué cajas aparece |
| **Documento** | La ficha de una caja (JSON) |
| **Mapping** | La regla de la ficha: "precio es número, nombre es texto" |
| **Analyzer** | El que normaliza lo que escribe el cliente: "Manzanas Rojas" → `manzana`, `roja` |
| **Shard** | Una sección del almacén; varias secciones se buscan en paralelo |
| **Réplica** | Copia de la sección: más lectura y tolerancia a fallos |
| **Alias** | El letrero "FRUTA" que se cambia de un estante viejo a uno nuevo sin cerrar la tienda |

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Qué es el índice invertido; `text` vs `keyword`; una consulta `match` y un filtro |
| 🟡 **Mid** | `bool` (`must`/`filter`/`should`/`must_not`); analyzers; `_bulk`; refresh (casi tiempo real); paginar con `search_after` |
| 🔴 **Senior** | Reindexar sin caída con alias; dimensionar shards; mapping explosion; BM25 y `function_score`; medir con NDCG/CTR y A/B; híbrida (BM25 + vectores); consistencia eventual con la BD |

## 1. El índice invertido
```mermaid
graph LR
    D1["Doc 1: manzana roja"] --> I
    D2["Doc 2: manzana verde"] --> I
    D3["Doc 3: pera verde"] --> I
    I["Índice invertido<br/>manzana → 1,2<br/>roja → 1<br/>verde → 2,3<br/>pera → 3"]
```
Buscar "manzana verde" = intersecar/unir listas ya armadas, no leer documentos. Por eso es rápido; el costo se paga **al indexar**.

## 2. Mapping y analyzers
| Tipo | Para qué | Ojo |
|---|---|---|
| `text` | Búsqueda de texto: se **analiza** (se parte en términos) | No sirve para ordenar ni agregar |
| `keyword` | Valor exacto: estado, categoría, id | Para filtros, orden y agregaciones |
| `integer`, `date`, `scaled_float` | Rangos y orden | El precio como `scaled_float` evita errores de redondeo |
| Multi-field | El mismo campo como `text` **y** `keyword` | Patrón típico para el título |

Un **analyzer** son 3 etapas: *char filters* (limpiar, p. ej. quitar HTML) → *tokenizer* (partir en palabras) → *token filters* (minúsculas, quitar tildes, *stemming*, sinónimos). **El mismo analyzer** debe aplicarse al indexar y al buscar, o no habrá coincidencias.

Reglas de oro: define el **mapping explícito** (no dejes que se adivine); evita campos dinámicos sin límite (**mapping explosion**); el mapping de un campo **no se cambia**: se reindexa.

## 3. Query DSL (lo que se usa a diario)
```json
{
  "query": {
    "bool": {
      "must":   [ { "match": { "titulo": "reloj antiguo" } } ],
      "filter": [ { "term": { "estado": "activa" } },
                  { "range": { "precio": { "lte": 500 } } } ],
      "should": [ { "term": { "destacada": true } } ],
      "must_not": [ { "term": { "vendedor_bloqueado": true } } ]
    }
  },
  "sort": [ { "_score": "desc" }, { "id": "asc" } ],
  "size": 20
}
```
| Cláusula | Puntúa | Se cachea | Úsala para |
|---|---|---|---|
| `must` | Sí | No | Lo que el usuario **escribió** |
| `filter` | **No** | Sí | Estado, categoría, rango de precio (más rápido) |
| `should` | Sí (suma) | No | Dar un empujón (destacada, envío gratis) |
| `must_not` | No | Sí | Excluir |

**Regla:** lo que no afecta el orden va en `filter`. Es el ajuste de rendimiento más barato.

## 4. Indexar y mantener
- **`_bulk`**: se indexa por lotes (cientos o miles), no documento a documento.
- **Casi tiempo real**: un documento es buscable tras el siguiente *refresh* (por defecto ~1 s), no al instante.
- **Shards**: su número se fija al crear el índice. Muchos shards pequeños cuestan memoria; pocos y enormes limitan el paralelismo. Se dimensiona por tamaño (referencia habitual: decenas de GB por shard) y se mide.
- **Reindexado sin caída**: crear `items_v2` con el mapping nuevo → copiar con la API de reindex → mover el **alias** `items` de v1 a v2 en una operación atómica → borrar v1.
- **Paginación**: `from + size` es barato al inicio y caro en páginas profundas. Para recorrer mucho, `search_after` (con *point in time*) y un orden estable (usa un campo único como desempate).

## 5. Relevancia: cómo se ordena
- **BM25** (el puntaje por defecto): sube con la frecuencia del término en el documento (con saturación), baja si el término es común en todo el índice (*IDF*) y normaliza por largo del campo. Idea: *"una palabra rara y repetida en un título corto pesa mucho"*.
- **Boost por campo**: `titulo^3`, `descripcion^1`. El título vale más que la descripción.
- **`function_score`**: mezcla el puntaje de texto con **señales de negocio**: popularidad, recencia, tiempo restante, vendedor confiable. Cuidado: una señal mal escalada aplasta al texto.
- **Sinónimos, typos y prefijos**: `fuzziness` para errores, `edge_ngram` para autocompletar.
- **Búsqueda semántica / híbrida**: BM25 entiende **palabras**; los **vectores** (embeddings, búsqueda kNN) entienden **significado** ("reloj de bolsillo" ≈ "reloj antiguo"). La **híbrida** ejecuta ambas y fusiona rankings (p. ej. *Reciprocal Rank Fusion*). Útil cuando el texto es corto o ambiguo.

## 6. Medir si la relevancia mejora
Sin medir, "mejorar el ranking" es opinión.

| Métrica | Qué dice |
|---|---|
| **CTR** (click-through rate) | De quienes vieron resultados, cuántos hicieron clic. Barato, pero sesgado: se hace más clic arriba por estar arriba |
| **NDCG@k** | Calidad del orden de los primeros *k* resultados con **juicios de relevancia** (0–3); premia poner lo mejor arriba |
| **MRR** | Qué tan arriba aparece el **primer** resultado bueno |
| **Zero-result rate** | % de búsquedas sin resultados (señal de sinónimos o typos faltantes) |
| **Conversión** (puja, compra) | Lo que de verdad importa al negocio |

Proceso: conjunto de consultas de prueba + juicios → cambiar el ranking → comparar NDCG **offline** → **A/B test** online con CTR y conversión. **Learning-to-rank (LTR)** entrena un modelo que reordena los mejores N resultados usando señales (texto, popularidad, precio, clics pasados); es el paso siguiente cuando el ajuste manual de pesos ya no alcanza.

## 7. Cuándo NO usar Elasticsearch
- **No es tu base de verdad**: sin transacciones ACID ni joins; la fuente es la BD relacional y ES es una **vista derivada** que se puede reconstruir.
- Lecturas por id o por clave simple: la BD o Redis son más baratas.
- Consistencia inmediata tras escribir: ES es eventual (ver el caso).

## Checklist de revisión
- [ ] Mapping explícito y revisado; sin campos dinámicos ilimitados
- [ ] Lo que no puntúa va en `filter`
- [ ] Alias delante del índice (reindexado sin caída)
- [ ] Paginación profunda con `search_after`
- [ ] Hay un conjunto de consultas de prueba y una métrica (NDCG/CTR) antes de tocar pesos
- [ ] El índice se puede reconstruir desde la BD
