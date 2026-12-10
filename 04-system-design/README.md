# System Design

Conceptos y patrones de diseño de sistemas a gran escala — la parte de "arquitecto" que no se ve en el código de un solo microservicio, sino en cómo se sostiene un sistema completo cuando pasa de 10 a millones de usuarios. Se arma incrementalmente, tema por tema.

## Temario / Progreso

| # | Tema | Archivo | Estado |
|---|---|---|---|
| 1 | Escalar de 0 a millones de usuarios | [`01-scale-from-zero-to-millions.md`](01-scale-from-zero-to-millions.md) | ✅ |
| 2 | Bases de datos: SQL vs NoSQL, ACID vs CAP theorem | [`02-databases-sql-vs-nosql.md`](02-databases-sql-vs-nosql.md) | ✅ |
| 3 | Estilos de API: REST vs GraphQL vs gRPC | [`03-api-styles.md`](03-api-styles.md) | ✅ |
| 3b | Búsqueda: Elasticsearch, Query DSL y relevancia (BM25, NDCG, CTR, híbrida) | [`busqueda-elasticsearch.md`](busqueda-elasticsearch.md) | ✅ |
| 3c | SQL: índices y tuning con EXPLAIN ANALYZE | [`sql-tuning.md`](sql-tuning.md) | ✅ |
| 4 | Back-of-the-envelope estimation | — | ⏳ |
| 5 | Diseño de un rate limiter | — | ⏳ |
| 6 | Diseño de un sistema de notificaciones | — | ⏳ |
| 7 | Diseño de un news feed / timeline | — | ⏳ |
| 8 | Diseño de un acortador de URLs | — | ⏳ |
| 9 | Casos de estudio reales (Netflix, Uber, Twitter, etc.) | — | ⏳ |

## Mapa de cobertura (el roadmap completo y dónde estoy)

Mapa de los 10 bloques que cubre un arquitecto en diseño de sistemas, inspirado en un roadmap publicado en LinkedIn por Neo Kim y reorganizado con nuestras notas. ✅ cubierto · 🟡 parcial · ❌ pendiente.

| # | Bloque | Estado | Dónde está / qué falta |
|---|---|:-:|---|
| 01 | **Fundamentos** (escalabilidad, latencia vs throughput, CAP, estimación, requisitos) | 🟡 | [`01-scale-from-zero-to-millions`](01-scale-from-zero-to-millions.md), [`02-databases-sql-vs-nosql`](02-databases-sql-vs-nosql.md) (CAP/ACID). Falta: back-of-the-envelope |
| 02 | **Redes y APIs** (HTTP/TLS, REST/GraphQL/gRPC, API Gateway, WebSockets/SSE, AuthN/AuthZ) | 🟡 | [`03-api-styles`](03-api-styles.md), seguridad en [`frameworks/spring-boot/security.md`](../02-lenguajes-y-frameworks/frameworks/spring-boot/security.md). Falta: API Gateway, WebSockets |
| 03 | **Tráfico y entrega** (load balancing L4/L7, proxy, CDN, rate limiting, consistent hashing) | ❌ | Pendiente: nota propia |
| 04 | **Bases de datos y almacenamiento** (SQL/NoSQL, modelado, replicación, sharding, transacciones) | 🟡 | [`02-databases-sql-vs-nosql`](02-databases-sql-vs-nosql.md), [`sql-tuning`](sql-tuning.md), [`busqueda-elasticsearch`](busqueda-elasticsearch.md). Falta: replicación y sharding con más fondo |
| 05 | **Caché** (ubicación, estrategias, expulsión y TTL, invalidación, patrones Redis) | 🟡 | Aplicado en [`caso-cambio-de-numero-por-pasos`](caso-cambio-de-numero-por-pasos.md) y [Redis en Azure](../05-plataforma/cloud/azure/redis-cache.md). **Falta: nota propia de estrategias** |
| 06 | **Sistemas distribuidos** (consistencia, quórum, consenso, transacciones distribuidas/sagas, idempotencia) | 🟡 | Idempotencia y reintentos en los casos de [pagos](caso-pasarela-pagos.md) y [transferencias](caso-transferencias-asincronas.md); patrones en [`microservices-patterns/`](../03-arquitectura/03-patrones-distribuidos). Falta: consenso y modelos de consistencia |
| 07 | **Mensajería y asincronía** (colas vs pub/sub, semántica de entrega, Kafka, backpressure y DLQ) | ✅ | [`messaging-streaming/`](../03-arquitectura/05-mensajeria) (Kafka, RabbitMQ) |
| 08 | **Patrones de arquitectura** (monolito vs microservicios, circuit breaker, CQRS/event sourcing, multi-región) | ✅ | [`microservices-patterns/`](../03-arquitectura/03-patrones-distribuidos), [`resiliencia-y-operacion`](../02-lenguajes-y-frameworks/frameworks/spring-boot/resiliencia-y-operacion.md). Falta: multi-región |
| 09 | **Confiabilidad y producción** (observabilidad, SLI/SLO, degradación elegante, CI/CD, secretos) | 🟡 | [`devops/`](../05-plataforma/devops/README.md), [`incidentes-y-postmortem`](../05-plataforma/devops/incidentes-y-postmortem.md), [`laboratorio-sistemas-medibles`](laboratorio-sistemas-medibles.md). Falta: SLOs y error budgets |
| 10 | **Diseños clásicos** (acortador de URLs, rate limiter, chat, feed, notificaciones, archivos, video, buscador, pagos) | 🟡 | Hechos: pagos, transferencias, buscador, cambio de número. Faltan: rate limiter, notificaciones, acortador de URLs, feed, chat |

**Orden sugerido para cerrar huecos:** caché → tráfico (rate limiting, consistent hashing) → SLOs → diseños clásicos (rate limiter, notificaciones).

## Fuentes primarias (gratis, de quienes operan sistemas a escala)

Criterio: preferir **documentación y artículos de las propias empresas** antes que resúmenes de terceros. Un autor o un libro pueden ser reemplazados; estas fuentes se mantienen.

| Fuente | Qué aporta | Bloques |
|---|---|---|
| [AWS Builders' Library](https://aws.amazon.com/builders-library/) | Artículos de ingenieros de Amazon: reintentos con backoff, timeouts, idempotencia, colas, despliegues seguros | 06, 07, 09 |
| [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) | Pilares de buena arquitectura (confiabilidad, seguridad, costo, rendimiento) | 09 |
| [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/) | Catálogo de patrones de diseño en la nube, guías de referencia y Well-Architected | 05, 06, 08 |
| [Google SRE Books](https://sre.google/books/) | SLIs/SLOs, error budgets, postmortems, manejo de incidentes | 09 |
| [Google Cloud Architecture Center](https://cloud.google.com/architecture) | Arquitecturas de referencia y marco de arquitectura | 02-09 |
| Papers fundacionales (Dynamo, Spanner, Raft, Kafka) | De dónde salen consistencia, consenso y logs | 06, 07 |
| Newsletter *System Design* (Neo Kim, gratuito) | Casos explicados, útil como complemento y no como base | 10 |

> Los enlaces son a las páginas principales de cada fuente; verifícalos al usarlos, porque las empresas reorganizan sus sitios.

## Casos de diseño propios

Diseños completos de soluciones reales, con requisitos, diagramas, decisiones y modos de falla. Cada uno está vinculado con los temas de las demás carpetas.

| Caso | Archivo | Qué integra |
|---|---|---|
| Pasarela de pagos con disparadores programados (Quartz) y eventos (Kafka) | [`caso-pasarela-pagos.md`](caso-pasarela-pagos.md) | Outbox, Polling Publisher, CQRS, Circuit Breaker, idempotencia, [`messaging-streaming/`](../03-arquitectura/05-mensajeria), [`microservices-patterns/`](../03-arquitectura/03-patrones-distribuidos) |
| Buscador de un marketplace de subastas: BD → outbox → cola → indexador → Elasticsearch, caché y señales de ranking en lote | [`caso-buscador-subastas.md`](caso-buscador-subastas.md) | Consistencia eventual acotada, indexador idempotente, alias y reconstrucción, lag como métrica, [`busqueda-elasticsearch.md`](busqueda-elasticsearch.md) |
| Transferencias asíncronas con eventos, ejemplo inspirado en banca (interbancaria y exterior), con **revisión crítica** y rediseño actual | [`caso-transferencias-asincronas.md`](caso-transferencias-asincronas.md) | Consumidores Spring Cloud Stream, reintento con espera, tareas programadas, idempotencia, DLQ, offset y ack; **§10: el diseño en Azure (Service Bus + Event Hubs + Durable Functions), AWS y GCP** |
| La misma pasarela **hoy**, con servicios gestionados de AWS, Azure y GCP (qué reemplaza a Quartz) | [`caso-pasarela-pagos-cloud.md`](caso-pasarela-pagos-cloud.md) | Tabla de equivalencias entre nubes, scheduler por pago vs polling, workflows, límites verificados, ruta de migración |
| Cambio de número por pasos: BFF + microservicio, sesión y límites de intentos en Redis, lanzamiento con *feature toggles* (anonimizado) | [`caso-cambio-de-numero-por-pasos.md`](caso-cambio-de-numero-por-pasos.md) | Máquina de estados en Redis, Lua atómico, reserva→confirmación, toggles, BFF vs micro, [`03-api-styles.md`](03-api-styles.md) |
| Producto pequeño en cuentas gratuitas: front + back + credenciales de Google, límites del plan gratuito y cómo crecer | [`caso-producto-consentimientos-free-tier.md`](caso-producto-consentimientos-free-tier.md) | Arranque en frío, cuotas, secretos fuera del código, qué se rompe primero |

## Práctica

| Qué | Archivo |
|---|---|
| Laboratorios con carga simulada, observabilidad y SLOs (Lab 1: cambio de número) | [`laboratorio-sistemas-medibles.md`](laboratorio-sistemas-medibles.md) |

## Series

| Serie | Carpeta | Estado |
|---|---|---|
| Playlist de **Warup Sensei** (YouTube) — un archivo por video | [`warup-sensei/`](warup-sensei/README.md) | 🚧 2 de 25 |

## Fuente

Los módulos parten del curso **[System Design Interview — ByteByteGo](https://bytebytego.com/courses/system-design-interview)**, resumidos a lo esencial (no son transcripciones completas) y con diagramas propios en Mermaid.

La serie de **Warup Sensei** vive en su propia subcarpeta, con numeración propia (sigue el orden de la playlist).

## Cómo seguimos trabajando

1. Se agrega **un tema a la vez**, en su propio archivo `NN-tema.md`.
2. Cada archivo prioriza diagramas y píldoras de repaso rápido sobre texto largo — este es material de consulta antes de una entrevista, no un libro.
3. Este índice se actualiza con cada módulo agregado.

Relacionado: [`microservices-patterns/`](../03-arquitectura/03-patrones-distribuidos) para patrones a nivel de comunicación entre servicios, y [`messaging-streaming/`](../03-arquitectura/05-mensajeria) para colas, Kafka y disparadores programados.

## Referencias

- Xu, A. — *System Design Interview – An Insider's Guide* (Vol. 1 y 2) — estructura y progresión de los temas de escalabilidad.
- [ByteByteGo](https://bytebytego.com/) (Alex Xu) — diagramas y explicaciones en video que sirvieron de base para este módulo.
