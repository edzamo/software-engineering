# Caso integrado: buscador de un marketplace de subastas

Diseñar el buscador de una plataforma de subastas global: millones de ítems, precios y tiempos que cambian cada segundo, muchos usuarios buscando a la vez. Es el mismo estilo que [`caso-pasarela-pagos.md`](caso-pasarela-pagos.md): fuente de verdad transaccional + eventos + vista de lectura.

> Relacionado: [`busqueda-elasticsearch.md`](../01-escala-y-datos/busqueda-elasticsearch.md), [`../messaging-streaming/rabbitmq.md`](../../03-arquitectura/05-mensajeria/rabbitmq.md), [`../integracion/airflow-pipelines-batch.md`](../../03-arquitectura/04-integracion/airflow-pipelines-batch.md), [`sql-tuning.md`](../01-escala-y-datos/sql-tuning.md), [`../microservices-patterns/`](../../03-arquitectura/03-patrones-distribuidos) (Outbox, CQRS), [`../devops/incidentes-y-postmortem.md`](../../05-plataforma/devops/incidentes-y-postmortem.md).

## 🍎 Con la frutería
Una frutería con **subastas**: cada caja se vende al mejor postor y el precio sube minuto a minuto. El almacén (BD) es la verdad; el **índice de la entrada** (Elasticsearch) lo ve el cliente. Cuando alguien puja, hay que **avisar al índice** sin frenar la caja registradora. Un **cartel de "lo más buscado"** (Redis) evita contestar lo mismo mil veces, y un **contador nocturno** (Airflow) calcula qué cajas se mueven más para subirlas en la vitrina.

## 1. Requisitos
| Funcionales | No funcionales |
|---|---|
| Buscar por texto, categoría, precio, estado | Latencia p95 de búsqueda < 300 ms |
| Filtros y orden (relevancia, termina pronto, precio) | Alta disponibilidad de lectura; el buscador **no puede tumbar las pujas** |
| Autocompletar y sugerencias | Tolerar picos (subastas que cierran) |
| Precio actual y tiempo restante razonablemente frescos | Frescura: segundos, no milisegundos |

**Supuesto clave:** el buscador puede ir **unos segundos atrasado**; la puja y el cierre, **no**. Se acepta consistencia eventual en la lectura, nunca en el dinero.

## 2. Arquitectura
```mermaid
graph LR
    U["Usuario"] --> API["API de búsqueda<br/>(FastAPI)"]
    API --> R[("Redis<br/>caché de consultas")]
    API --> ES[("Elasticsearch<br/>alias 'items'")]
    API -.->|"detalle y precio exacto"| DB

    subgraph Escritura
        SVC["Servicio de subastas"] --> DB[("PostgreSQL<br/>fuente de verdad")]
        SVC -->|"misma transacción"| OB["Tabla outbox"]
    end
    OB -->|"relay"| MQ["RabbitMQ<br/>exchange items.events"]
    MQ --> IDX["Indexador<br/>(consumidor idempotente)"]
    IDX -->|"_bulk"| ES
    MQ -->|"falla repetida"| DLQ["Cola de errores (DLQ)"]

    DB -->|"extracción diaria"| DW[("Warehouse")]
    DW --> AF["Airflow<br/>señales de ranking"]
    AF --> ES
```

**Idea central:** la BD manda; Elasticsearch es una **vista derivada y reconstruible**.

## 3. Decisiones y trade-offs
| Decisión | Alternativa | Por qué esta |
|---|---|---|
| **Outbox** en la misma transacción que el cambio | Publicar a la cola tras `commit` | Evita "guardé pero no avisé" (o al revés). Ver [`../microservices-patterns/`](../../03-arquitectura/03-patrones-distribuidos) |
| **Cola (RabbitMQ)** para indexar | Kafka | Trabajo por mensaje con *ack*, reintentos y DLQ; no se necesita reproducir historia. Kafka si el mismo flujo alimenta muchos consumidores o hay que reprocesar ([`../messaging-streaming/README.md`](../../03-arquitectura/05-mensajeria/README.md)) |
| **Indexador idempotente** | Confiar en que no hay duplicados | La entrega es *al menos una vez*: se usa el `id` del ítem como `_id` y la **versión** del cambio (`version_type=external`) para que un mensaje viejo no pise a uno nuevo |
| **Actualización parcial** de precio/tiempo | Reindexar el documento entero | Menos carga; pero cada actualización reescribe el documento (Lucene es inmutable): **agrupa** pujas rápidas en ventanas de 1–2 s |
| **Tiempo restante calculado en la consulta** (`ends_at` como fecha) | Guardar "segundos restantes" | Un dato que cambia cada segundo no se indexa: se guarda la **fecha de fin** y se calcula al buscar |
| **Precio exacto leído de la BD en el detalle** | Confiar en el precio del índice | El listado tolera atraso; la pantalla de pujar, no |
| **Redis** para consultas populares con TTL corto | Sin caché | Absorbe picos; invalidar por TTL (5–30 s) es más simple que por evento. Ojo con el *stampede*: un solo proceso recalcula, los demás esperan |
| **Señales de ranking en lote (Airflow)** | Calcularlas en línea | Popularidad, tasa de puja, CTR por ítem cambian despacio; se calculan de noche y se cargan al índice |

## 4. Modelo del documento (resumen)
| Campo | Tipo | Nota |
|---|---|---|
| `id` | keyword | También es el `_id` |
| `titulo` | text + keyword | Multi-field; `titulo^3` |
| `descripcion` | text | Peso bajo |
| `categoria`, `estado`, `pais` | keyword | Filtros |
| `precio_actual` | scaled_float | Actualización parcial |
| `ends_at` | date | Para "termina pronto" y excluir cerradas |
| `vendedor_score`, `popularidad` | float | Señales de ranking (lote) |

Ranking: BM25 del texto **+** `function_score` con popularidad, recencia y urgencia (poco tiempo restante). Los pesos se ajustan con NDCG offline y A/B online, no a ojo ([`busqueda-elasticsearch.md`](../01-escala-y-datos/busqueda-elasticsearch.md)).

## 5. Qué se rompe y cómo se responde
| Falla | Síntoma | Respuesta |
|---|---|---|
| El indexador se cae | La cola crece; precios atrasados | Alerta por **edad del mensaje más viejo**; escalar consumidores; el buscador sigue sirviendo lo último indexado |
| Mensaje "venenoso" | Falla una y otra vez | Reintentos con espera → DLQ → revisión manual |
| Índice corrupto o mapping malo | Resultados raros | Reconstruir `items_v2` desde la BD → mover el alias |
| Subasta que cierra y pico de tráfico | Latencia sube | Caché de consultas populares; límite de tasa; réplicas de lectura de ES |
| ES lento o caído | Búsqueda falla | *Circuit breaker* y degradación: caché, o consulta mínima a la BD en categorías clave |
| Desfase BD ↔ índice | Ítems cerrados aún visibles | Filtro `ends_at > now` en la consulta **y** job de conciliación que compara BD e índice |

## 6. Observabilidad (qué mirar)
| Señal | Por qué |
|---|---|
| Latencia p50/p95/p99 de `/search` | La experiencia del usuario |
| **Lag del indexador** (segundos entre cambio en BD y reflejo en ES) | La métrica propia de este diseño |
| Profundidad y edad de la cola, tamaño de la DLQ | Salud del pipeline |
| Tasa de caché (*hit ratio*) | Si Redis ayuda |
| Zero-result rate y CTR | Salud de la relevancia |
| Rechazos de bulk en ES, GC, CPU | Capacidad del clúster |

## 7. Cómo se cuenta en una entrevista (5 pasos)
1. Aclarar requisitos y qué se tolera atrasado (todo menos el dinero).
2. Fuente de verdad + vista derivada (BD → ES).
3. Cómo viaja el cambio: outbox → cola → indexador idempotente.
4. Relevancia y cómo se mide (BM25 + señales; NDCG, CTR, A/B).
5. Fallos, reconstrucción y métricas (lag, DLQ).

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Por qué se busca en un índice y no en la BD; el flujo BD → cola → índice |
| 🟡 **Mid** | Outbox, idempotencia, DLQ, caché con TTL, filtros vs consultas |
| 🔴 **Senior** | Consistencia eventual acotada, versión externa, ventanas de agrupación, reconstrucción con alias, métrica de lag, medir relevancia y decidir con A/B |
