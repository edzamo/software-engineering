# Panorama de entrevistas backend senior (casos anonimizados)

> Procesos reales, contados **sin nombres**: las entidades son pseudónimos y no hay fechas, personas ni condiciones. Solo el **resultado final**: qué preguntaron, cómo salió, cuál fue la causa y qué haría distinto. El análisis fino (Kaizen) es trabajo privado. Método de preparación en [`README.md`](README.md).

## 🍎 Con manzanas

Entrar a una frutería nueva como encargado no se parece a una prueba de memoria: el dueño te hace conversar, te pone un cajón de manzanas delante y mira **cómo piensas**. Antes preguntaban "¿cuántas variedades conoces?"; hoy preguntan "si el camión se avería a mitad de camino, ¿cuál es tu plan B y por qué?".

| Nivel | Lo que se espera en la entrevista |
|---|---|
| 🟢 Junior | Conocer conceptos y sintaxis; responder lo que se pregunta. |
| 🟡 Mid | Explicar el *cómo* y comparar alternativas con ejemplos propios. |
| 🔴 Senior | Conducir la conversación: aclarar el problema, proponer, justificar el *por qué*, nombrar riesgos y revisar críticamente (también lo que genera la IA). |

## Los tres formatos que he visto

```mermaid
flowchart LR
    A[Filtro de competencias] --> B{Formato técnico}
    B -->|Conversacional| C[Entidad A: conceptos + casos]
    B -->|En vivo con caso práctico| D[Entidad B: ejercicio compartiendo pantalla]
    C --> F[Fit cultural y valores]
    D --> F
    F --> G[Cierre / decisión]
```

| | Entidad A (consultora de software, clientes regionales) | Entidad B (startup de salud digital, Colombia) |
|---|---|---|
| Etapas | Filtro de competencias → técnica conversacional → fit cultural → test de integridad | Charla inicial → técnica en vivo → conversación final de producto y fit |
| Técnica | Conversación con perfil técnico senior: conceptos, casos y experiencia | Preguntas conceptuales + ejercicio de microservicios con la pantalla compartida y herramientas de IA permitidas |
| Stack | Java moderno, framework (Quarkus o Spring Boot), Kafka, PostgreSQL con JPA, hexagonal, resiliencia, pruebas con JUnit y Mockito | Java reciente, programación reactiva, nube, microservicios |
| Ritmo | Corto (días) y con urgencia | Varias etapas espaciadas |

## Resultado por entrevista

| Entidad | Resultado | Causa principal | Qué haría distinto |
|---|---|---|---|
| A (consultora) | Avancé en el proceso | Buena conversación y respuesta sólida en cambio de contrato (OpenAPI primero). Flojo en **fallos de Kafka** (reintentos, DLQ, idempotencia, outbox) y en GraphQL/N+1 | Preparar el "plan B" de la mensajería y no responder a lo que no se preguntó |
| B (salud digital, Colombia) | No pasé la etapa técnica en vivo | Ejercicio de microservicios con IA: **la IA diseñó e implementó** y yo lo expliqué. Sin tests, sin aclarar el enunciado, sin frenar ni corregir a la IA; a "¿qué cambiarías?" cité lo que la IA hizo bien | Conducir yo el análisis y el diseño, y usar la IA como ayudante bajo mi control |

## Guion para un ejercicio en vivo con IA

1. **Aclara antes de tocar nada:** haz preguntas sobre el enunciado y el dominio; si no entiendes algo, pídelo de nuevo.
2. **Dilo en voz alta:** qué vas a hacer, qué agentes o herramientas usarás y qué hará cada uno.
3. **Diseña tú primero:** dibuja capas, servicios y contratos; propone alternativas y elige con motivo.
4. **Guía por especificación y pruebas (SDD + TDD):** primero la especificación, luego el test que falla, después el código. Si la IA salta a implementar, frénala y corrígela.
5. **Revisa lo que genera:** al final preguntarán cómo funciona la lógica; debes saber qué creó la IA, dónde se equivocó y qué cambiarías (no solo lo que hizo bien).
6. **Cierra con riesgos:** qué falta, qué fallaría en producción y qué harías después.

## Qué preguntan (temas recurrentes)

- **Java y el framework:** diferencias entre frameworks, inyección, transacciones, configuración.
- **Mensajería (Kafka):** garantías de entrega y, sobre todo, **qué pasa cuando algo falla**: reintentos con espera creciente, cola de mensajes fallidos, idempotencia, outbox y orden.
- **Persistencia:** N+1, carga perezosa, transacciones, control de concurrencia optimista.
- **Arquitectura:** hexagonal, dónde va cada lógica, CQRS, comunicación entre servicios.
- **Resiliencia y observabilidad:** timeouts, circuit breaker, logs y trazas.
- **Contratos:** cambio de contrato con servicios ya construidos (OpenAPI primero, compatibilidad hacia atrás, pruebas de contrato).
- **Blandas:** cómo escalas un bloqueo, cómo estimas, cómo comunicas decisiones.

## Cómo evolucionan las entrevistas

1. **De la teoría al criterio.** Menos "define X", más "¿qué harías si falla X y por qué?".
2. **La IA entra a la sala.** Permiten usarla, pero evalúan si **tú** analizas el problema, defines la solución y explicas las decisiones. Delegar el diseño a la IA y aceptar su resultado sin tests ni revisión se nota enseguida.
3. **Autonomía antes de código.** Esperan que aclares el enunciado, hagas preguntas, dibujes el diseño y propongas alternativas **antes** de escribir.
4. **Fallos y bordes.** Los casos felices ya no diferencian; sí los reintentos, duplicados, orden y recuperación.
5. **Fit cultural cuenta.** Valores y forma de trabajo pesan tanto como la técnica.

## Lecciones que me llevo (aplicables a cualquiera)

| Si te pasa... | Haz esto |
|---|---|
| No entiendes una pregunta | Pídela de nuevo o reformúlala; **no supongas**. |
| Te dan un ejercicio con IA | Primero entiende y dibuja; luego guía a la IA con TDD y revisa cada salida en voz alta. |
| Preguntan por fallos en mensajería | Reintento con espera, DLQ, idempotencia, outbox, orden. |
| No conoces la herramienta exacta | Conecta con el equivalente que sí usaste y dilo con honestidad. |

## Qué NO está aquí (a propósito)

Nombres reales, personas, fechas y condiciones viven en un archivo privado. El Kaizen (retrospectivas y análisis de errores) también es privado.

Ver también: [`README.md`](README.md) (método y preparación).
