# SQL: índices y tuning con EXPLAIN ANALYZE

Cómo saber **por qué** una consulta es lenta y qué cambiar. Los ejemplos son de PostgreSQL; MySQL 8 tiene `EXPLAIN ANALYZE` con ideas equivalentes.

> Relacionado: [`02-databases-sql-vs-nosql.md`](02-databases-sql-vs-nosql.md), [`caso-buscador-subastas.md`](../02-casos/caso-buscador-subastas.md), [`../java-core/data-structures-decision-guide.md`](../../02-lenguajes-y-frameworks/java-core/data-structures-decision-guide.md) (Big-O).

## 🍎 Con la frutería
Sin índice, para hallar "las manzanas rojas" el empleado **abre todas las cajas** (*seq scan*). Con índice, mira la **etiqueta del estante** y va directo (*index scan*). `EXPLAIN ANALYZE` es **grabar al empleado** mientras busca para ver dónde pierde tiempo. Y ojo: cada índice es una etiqueta más que **actualizar en cada entrega**.

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Qué es un índice y por qué acelera leer pero frena escribir; `WHERE` sobre columna indexada |
| 🟡 **Mid** | Leer un plan (Seq Scan vs Index Scan); índice compuesto y su orden; N+1; paginación por keyset |
| 🔴 **Senior** | Estadísticas y `ANALYZE`; índices parciales y de cobertura; selectividad; bloat y vacuum; pool de conexiones; réplicas de lectura; cuándo desnormalizar |

## 1. Método (siempre en este orden)
1. **Medir**: ¿qué consulta es lenta de verdad? (logs de consultas lentas, `pg_stat_statements`).
2. **Ver el plan**: `EXPLAIN (ANALYZE, BUFFERS) SELECT …` (ejecuta la consulta de verdad: en escrituras, dentro de una transacción con `ROLLBACK`).
3. **Cambiar una cosa**: índice, reescritura o esquema.
4. **Volver a medir.**

## 2. Leer un plan
| Señal | Qué significa | Qué probar |
|---|---|---|
| `Seq Scan` en tabla grande con filtro selectivo | Recorre todo | Índice en la columna filtrada |
| `rows=10` estimado vs `rows=50000` real | Estadísticas viejas | `ANALYZE tabla` |
| `Sort` con mucha memoria/disco | Ordena sin índice | Índice con el orden pedido |
| `Nested Loop` con miles de iteraciones | Unión por fila | Índice en la clave de unión |
| `Buffers: read` alto | Va a disco | Índice, más memoria, menos columnas |

Un `Seq Scan` **no siempre es malo**: si la consulta devuelve gran parte de la tabla, es lo óptimo.

## 3. Índices que se usan de verdad
| Tipo | Cuándo |
|---|---|
| **B-tree** (por defecto) | Igualdad, rangos, orden |
| **Compuesto** `(estado, ends_at)` | Filtra por `estado` y ordena/rangea por `ends_at`. **El orden importa**: sirve para `estado` solo o `estado + ends_at`, no para `ends_at` solo |
| **Parcial** `WHERE estado='activa'` | La mayoría de filas no interesa: índice pequeño |
| **Cobertura** (`INCLUDE`) | La consulta se contesta solo con el índice |
| **GIN** | JSONB, arrays, texto completo básico |

**Lo que rompe un índice:** una función sobre la columna (`WHERE lower(email)=…` sin índice funcional), conversión de tipos, `LIKE '%texto'` (comodín al inicio), `OR` entre columnas distintas.

**Costo:** cada índice ralentiza `INSERT/UPDATE/DELETE` y ocupa espacio. Se crean los que **un plan demuestra necesarios** y se borran los que no se usan.

## 4. Los fallos clásicos
| Problema | Ejemplo | Arreglo |
|---|---|---|
| **N+1** | 1 consulta de pujas + 1 por cada ítem para su vendedor | `JOIN` o `IN (…)` en una sola consulta; en JPA, `JOIN FETCH` |
| **`SELECT *`** | Trae columnas grandes que no usas | Pide solo lo necesario |
| **Paginación con `OFFSET` grande** | `OFFSET 100000` lee y descarta 100 mil filas | **Keyset**: `WHERE (ends_at, id) > (:ultimo_ends_at, :ultimo_id) ORDER BY ends_at, id LIMIT 20` |
| **`COUNT(*)` exacto en tablas enormes** | Escanea todo | Estimado, o contador mantenido aparte |
| **Transacciones largas** | Bloqueos y bloat | Transacciones cortas |
| **Demasiadas conexiones** | Cada petición abre una | Pool (HikariCP, PgBouncer) con tamaño acotado |

## 5. Esquema y escala
- **Normalizar** para escribir con integridad; **desnormalizar a propósito** para leer rápido (o mover la lectura a otro motor: ver [`busqueda-elasticsearch.md`](busqueda-elasticsearch.md)).
- Tipos correctos (dinero en `numeric`, no `float`; fechas con zona).
- **Réplicas de lectura** para repartir consultas: ojo al retraso (*lag*) de replicación.
- **Particionado** por fecha cuando la tabla crece sin fin (borrar una partición es instantáneo).
- Mantenimiento: autovacuum sano y estadísticas al día.

## Checklist
- [ ] Hay plan (`EXPLAIN ANALYZE`) antes y después del cambio
- [ ] Índices compuestos en el orden filtro → orden
- [ ] Sin N+1, sin `SELECT *`, paginación por keyset
- [ ] Pool de conexiones acotado
- [ ] Consultas lentas registradas y revisadas
