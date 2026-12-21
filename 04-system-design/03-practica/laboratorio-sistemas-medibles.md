# Laboratorio — sistemas que se construyen, se cargan y se miden

Un reclutador de rol arquitecto pregunta: *¿qué sistema diseñaste, cuál fue tu aporte, a qué escala, cómo lo mediste, cómo lo observabas?* La mejor preparación es **tener hecho el ejercicio**: construir sistemas pequeños con **demanda simulada**, medirlos y mejorarlos. Así la respuesta sale de la experiencia, no de un guion.

> Diseño ya hecho para el primer laboratorio: [`caso-cambio-de-numero-por-pasos.md`](../02-casos/caso-cambio-de-numero-por-pasos.md). Pendientes del temario (#4 estimación, #5 rate limiter, #6 notificaciones, #8 acortador): [`README.md`](../README.md).

## 🍎 Con manzanas

Leer sobre abrir una frutería no te enseña nada. **Abres una de verdad (pequeña)**, mandas a 500 clientes falsos de golpe, **cuentas** cuánto tarda cada uno, dónde se forma la fila y qué se rompe. Luego pones un mostrador rápido y vuelves a contar. Lo que recuerdas después no es la teoría: es "la fila bajó de 8 s a 300 ms al poner el mostrador".

## El ciclo de cada laboratorio

```
Demanda → Estimación → Diseño → Construir → Carga → Observar → Medir → Mejorar → Documentar
```

| Paso | Qué haces | Herramienta sugerida |
|---|---|---|
| **Demanda** | Escribes el escenario creativo y los números: usuarios, picos | Texto |
| **Estimación** | Usuarios → req/s → datos | Papel (tema #4 del temario) |
| **Diseño** | Diagrama, trade-offs, qué NO construyes | Mermaid, [`arch-validator-agent`](../../06-ia/ia-agentes) |
| **Construir** | Implementas con agentes (Claude Code), con TDD | Docker Compose |
| **Carga** | Simulas la demanda y subes hasta que algo se rompe | k6 |
| **Observar** | Métricas, logs y trazas | OpenTelemetry + Prometheus + Grafana |
| **Medir** | Comparas antes/después | Tabla de resultados |
| **Mejorar** | Atacas el cuello de botella real | Caché, índices, colas, límites |

## Qué se observa (lo que pregunta el reclutador)

| Señal | Pregunta que responde | Ejemplo |
|---|---|---|
| **Tasa** | ¿Cuántas peticiones/s? | 400 req/s en el pico |
| **Errores** | ¿Cuántas fallan? | < 0,1 % |
| **Duración** | ¿Qué tan lento, p50/p95/p99? | p95 < 300 ms |
| **Saturación** | ¿Qué se agota primero? | CPU, conexiones, memoria de Redis |
| **SLO** | ¿Qué prometo? | "99 % de pasos 1 en < 500 ms" |

Nivel 🟢: sabes qué es p95. 🟡: pones métricas y un dashboard. 🔴: defines SLO, encuentras el cuello de botella con datos y justificas el cambio.

## Laboratorios propuestos (de menor a mayor)

| # | Escenario con demanda | Qué se mide | Qué aprendes |
|---|---|---|---|
| **1** | **Cambio de número por pasos** (el caso de este repo): 2.000 usuarios intentan recuperar su cuenta en un pico | Carrera de intentos sin Lua vs con Lua; p95 por paso; sesiones vencidas | Estado distribuido, atómicos, toggles |
| 2 | **Venta de entradas** que se agotan en un minuto: 5.000 compradores, 200 entradas | Sobreventa (¿se vendieron 201?), colas, idempotencia del pago | Concurrencia, bloqueos, reservas |
| 3 | **Acortador de enlaces** con tráfico de lectura 100:1 | Cache hit ratio, p99, costo por millón de lecturas | Caché y lectura intensiva |
| 4 | **Notificaciones** con picos y destinos caídos | Tiempo en cola, reintentos, DLQ | Kafka, backoff, resiliencia |

Empieza por el **1**: el diseño ya existe y es el que más se parece a tu trabajo real.

## Plantilla de ficha (una por laboratorio)

```
# Lab N — nombre
Escenario y demanda estimada:  [usuarios, picos, cómo calculé]
Diseño y trade-offs:            [diagrama, qué descarté]
Experimento de carga:           [herramienta, perfil de carga]
Resultados (antes → después):   [tabla p95 / errores / req/s]
Cuello de botella encontrado:   [qué era y cómo lo comprobé]
Qué haría distinto:             [...]
Uso de IA:                      [qué delegué, cómo verifiqué: tests, revisión]
```

## Reglas de honestidad

- Estos números son de **un laptop con Docker**, no de producción. En entrevista se dice así: *"lo construí y lo probé con carga simulada: 500 req/s, p95 de 120 ms en mi máquina"*. Es verdad y se defiende.
- No mezclar con lo que se hizo en el trabajo: el laboratorio es práctica.
- Código en un repo aparte (por ejemplo `system-design-labs`); aquí solo queda la ficha y el diseño.

## Siguiente paso

Crear el repo de laboratorios y levantar el **Lab 1**: Docker Compose con el micro, Redis, un servicio de toggles y k6; primero sin Lua (ver cómo se rompe el límite) y luego con Lua.
