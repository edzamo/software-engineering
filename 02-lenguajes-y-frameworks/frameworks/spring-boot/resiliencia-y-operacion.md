# Spring Boot en producción: 5 errores de microservicios y cómo corregirlos

Timeouts, reintentos, circuit breaker, trazas y probes: lo que separa un servicio que "funciona en mi máquina" de uno que aguanta fallos reales.

> Resumen del patrón (sin código): [`../../microservices-patterns/README.md`](../../../03-arquitectura/03-patrones-distribuidos/README.md) §2 Resiliencia. Versión reactiva de timeout y retry: [`webflux.md`](webflux.md). Probes en Kubernetes: `ws-devops/02-kubernetes` (apunte 19). Incidentes: [`../../devops/incidentes-y-postmortem.md`](../../../05-plataforma/devops/incidentes-y-postmortem.md).
>
> ⚠️ **Versiones:** los nombres de propiedades y anotaciones cambian entre Spring Boot 3.x y 4.x. Cada sección indica la diferencia; **verifica con la versión de tu proyecto**.

## 🍎 Con la frutería
Tu frutería depende de un **proveedor de peras** (otro microservicio). Si el proveedor tarda, tu cajero se queda **esperando con el cliente en la fila** (sin timeout). Si insistes llamándolo cada segundo, lo **ahogas** (reintentos sin backoff). Si sigue caído y aun así todos los cajeros lo llaman, **todo el local se frena** (sin circuit breaker): mejor un cartel "hoy no hay peras, hay manzanas" (fallback). Si algo sale mal, necesitas el **número de ticket** que acompañe al pedido por todas las áreas (traza). Y el jefe necesita saber si un cajero está **vivo** (liveness) y si **está listo para atender** (readiness).

| # | Error | Corrección | Idea |
|---|---|---|---|
| 1 | Llamadas HTTP sin timeout | Timeouts de conexión y lectura | Un servicio lento no bloquea a los demás |
| 2 | Reintentos sin límite ni backoff | Máximo de intentos, pausa creciente, solo idempotentes | Reintenta sin ahogar al otro |
| 3 | Sin circuit breaker | Cortar llamadas al servicio caído + fallback | Falla rápido y degrada con gracia |
| 4 | Sin trazas entre servicios | `traceId` común en cada log | Sigue una petición por todo el sistema |
| 5 | Un solo `/health` para todo | Probes `liveness` y `readiness` separadas | Kubernetes sabe cuándo reiniciar y cuándo enviar tráfico |

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Por qué una llamada sin timeout puede tumbar el sistema; qué hace cada probe |
| 🟡 **Mid** | Configurar timeouts y retry; cuándo NO reintentar; circuit breaker y sus tres estados; leer un `traceId` en los logs |
| 🔴 **Senior** | El **orden** de las capas (timeout < retry < breaker); presupuesto total de tiempo; amplificación de reintentos; idempotencia; qué NO poner en liveness; muestreo de trazas |

---

## 1. Llamadas HTTP sin timeout
**Problema:** por defecto muchos clientes esperan **mucho** (o indefinidamente). Con un proveedor lento, los hilos del servicio se acumulan esperando hasta agotarse y el servicio entero deja de responder, aunque su propio código esté sano.

**Corrección:** timeout de **conexión** (establecer el socket) y de **lectura** (esperar la respuesta), explícitos y cortos.
```yaml
# Spring Boot 4: spring.http.clients.*  (en Boot 3.4 era spring.http.client.*)
# Aplica a los RestClient / RestTemplate / WebClient construidos con el builder de Boot
spring:
  http:
    clients:
      connect-timeout: 500ms
      read-timeout: 1s
```
- **Comprobado** con un proyecto real en Boot 4.2 (ver [`resilience-observability`](../../../../springboot/06-cloud-microservicios/resilience-observability)): `spring.http.client.*` **no** se aplica en Boot 4 y no da error, simplemente no hay timeout. Además, el `RestClient.Builder` lo trae el starter `spring-boot-starter-restclient`.
- En versiones anteriores, se configura en la fábrica de peticiones del cliente (`ClientHttpRequestFactorySettings`/`setReadTimeout`) o en el cliente HTTP subyacente.
- **WebClient** (reactivo): `responseTimeout` en el `HttpClient` de Reactor Netty o `.timeout(Duration)` ([`webflux.md`](webflux.md)).
- Usa **el builder que inyecta Boot** (`RestClient.Builder`); un `new RestClient()` por tu cuenta ignora esta configuración.

**Cómo elegir el valor:** parte del **p99 real** de ese servicio más un margen, y de la latencia que tu propio llamador puede permitirse. Un timeout de 30 s "por si acaso" es casi lo mismo que no tener ninguno.

---

## 2. Reintentos sin límite ni backoff
**Problema:** `while (true) { try { call(); } ... }` es una **tormenta de reintentos**: cuando el proveedor se recupera, lo recibes con todas las peticiones acumuladas y lo vuelves a tumbar. Y si la operación no es idempotente, **duplicas** (dos cobros).

**Corrección:** máximo de intentos, pausa creciente (**backoff exponencial**, idealmente con *jitter* aleatorio) y solo para errores **transitorios**.
```java
// Spring Framework 7 / Boot 4: reintento en el núcleo
@EnableResilientMethods            // en una clase @Configuration
...
@Retryable(maxRetries = 3, delay = 200, multiplier = 2)   // 200 ms, 400 ms, 800 ms
public Precio consultarPrecio(String sku) { ... }
```
- En Boot 3.x el equivalente era la librería **Spring Retry**: `@Retryable(maxAttempts = 3, backoff = @Backoff(delay = 200, multiplier = 2))` con `@EnableRetry`. **Cambian los nombres** (`maxAttempts` vs `maxRetries`).
- Alternativa: **Resilience4j Retry**, que se combina con el circuit breaker.

**Reglas:**
| Regla | Por qué |
|---|---|
| Solo operaciones **idempotentes** (consultas, `PUT`, o `POST` con clave de idempotencia) | Evita duplicar efectos (pagos, correos) |
| No reintentar errores **4xx** ni de validación | Reintentar no los arregla |
| Reintento y timeout se suman | 3 intentos × 1 s = hasta ~3 s + pausas: cuida el tiempo total que tu llamador tolera |
| **Amplificación** | Si cada capa reintenta 3 veces y hay 3 capas, una petición se vuelve 27. Reintenta en **una** capa |

---

## 3. Sin circuit breaker
**Problema:** el proveedor de pagos está caído y **cada petición** espera su timeout completo. Con tráfico alto, los hilos se agotan igual aunque haya timeout.

**Corrección:** el **circuit breaker** mide fallos; al pasar un umbral **abre el circuito** y falla de inmediato (sin llamar), y cada cierto tiempo deja pasar unas pocas pruebas.
```mermaid
stateDiagram-v2
    [*] --> Cerrado
    Cerrado --> Abierto: tasa de fallos > umbral
    Abierto --> SemiAbierto: pasa el tiempo de espera
    SemiAbierto --> Cerrado: las pruebas funcionan
    SemiAbierto --> Abierto: las pruebas fallan
```
```java
// Resilience4j (starter resilience4j-spring-boot3; en Boot 3 requiere también spring-boot-starter-aop)
@CircuitBreaker(name = "pagos", fallbackMethod = "alternativa")
public Pago cobrar(Orden o) { return clientePagos.cobrar(o); }

private Pago alternativa(Orden o, Throwable t) {      // misma firma + la excepción
    return Pago.pendiente(o);                          // p. ej. encolar para cobrar luego
}
```
```yaml
resilience4j.circuitbreaker.instances.pagos:
  sliding-window-size: 20
  failure-rate-threshold: 50          # % de fallos para abrir
  wait-duration-in-open-state: 10s
  permitted-number-of-calls-in-half-open-state: 3
```
**Qué debe hacer el *fallback*** (decisión de negocio, no solo técnica): dato en caché, valor por defecto, encolar para después o un error claro. **Nunca** inventar un éxito en dinero.

**Orden de capas** (de afuera hacia adentro, típico): `circuit breaker → retry → timeout → llamada`. El timeout manda el límite de cada intento; el breaker evita insistir cuando ya sabes que está caído. Conviene añadir **bulkhead** (límite de concurrencia por dependencia) para que un proveedor lento no consuma todos los hilos.

---

## 4. Sin trazas entre servicios
**Problema:** una petición pasa por 5 servicios y cada uno escribe sus logs **sin un identificador común**. Al fallar, nadie puede reconstruir el camino.

**Corrección:** **tracing distribuido** con Micrometer Tracing: cada petición recibe un `traceId` (y cada tramo un `spanId`) que **viaja en las cabeceras** (W3C `traceparent`) y se imprime en cada log.
```xml
<!-- dependencias típicas -->
spring-boot-starter-actuator
micrometer-tracing-bridge-otel        <!-- o -bridge-brave -->
opentelemetry-exporter-otlp           <!-- para enviar a Tempo/Jaeger/Datadog/Dynatrace -->
```
```yaml
management:
  tracing:
    sampling:
      probability: 0.1                # 10 %: el valor por defecto es 0.1; 1.0 solo en desarrollo
```
- Boot incluye el `traceId`/`spanId` en el log (MDC) cuando el tracing está activo; en el patrón de logs aparece como correlación.
- Funciona **automáticamente** con los clientes construidos por Boot (`RestClient.Builder`, `WebClient.Builder`) y con mensajería instrumentada: **otro motivo para usar los builders de Boot**.
- **Muestreo**: guardar el 100 % cuesta. Se muestrea un porcentaje, o se decide **al final** si la traza tuvo error o fue lenta (*tail sampling*, en el recolector).
- Los logs, las **métricas** (Micrometer → Prometheus/Datadog) y las **trazas** son los tres pilares; el `traceId` los une.

---

## 5. Sin health probes
**Problema:** un solo `/health` que devuelve "UP" si el proceso vive. Kubernetes no distingue entre "murió" (hay que reiniciar) y "aún arrancando o saturado" (hay que **no enviarle tráfico**, pero no reiniciar).

**Corrección:** Actuator expone dos grupos separados.
```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true                 # se activa solo si Boot detecta Kubernetes; explícito es más claro
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
```
```yaml
# Deployment de Kubernetes
livenessProbe:
  httpGet: { path: /actuator/health/liveness,  port: 8080 }
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
startupProbe:                          # para arranques lentos: evita que liveness mate el arranque
  httpGet: { path: /actuator/health/liveness,  port: 8080 }
  failureThreshold: 30
  periodSeconds: 5
```
| Probe | Pregunta | Si falla | Qué incluir |
|---|---|---|---|
| **liveness** | ¿El proceso está vivo o atascado sin remedio? | Kubernetes **reinicia** el pod | Solo el estado interno de la app. **No** pongas la base de datos ni servicios externos: si la BD cae, reiniciarías todos los pods en cascada sin arreglar nada |
| **readiness** | ¿Puede atender tráfico ahora? | Kubernetes **lo saca del Service** (sin reiniciar) | Dependencias necesarias para responder; también sirve para **apagado ordenado** |

- Combínalo con `server.shutdown=graceful`: al recibir la señal de apagado, la readiness pasa a "no listo", se terminan las peticiones en curso y recién entonces se cierra.
- Para tu lab de Kubernetes: en Quarkus el equivalente es `/q/health/live` y `/q/health/ready`; la idea es la misma.

---

## Cómo se combinan (ejemplo de un cliente a pagos)
```mermaid
graph LR
    A["Petición"] --> CB{"Circuit breaker<br/>pagos"}
    CB -->|"cerrado"| R["Retry (3, backoff)<br/>solo idempotente"]
    R --> T["Timeout 1 s"]
    T --> P["Servicio de pagos"]
    CB -->|"abierto"| F["Fallback"]
    A -.->|"traceId en cada tramo"| P
```
Y alrededor: `/actuator/health/readiness` para el tráfico y métricas del breaker (`resilience4j.circuitbreaker.state`) en el panel.

## Preguntas típicas de entrevista
| Pregunta | Idea de la respuesta |
|---|---|
| "Un servicio downstream responde lento y se te agotan los hilos. ¿Qué haces?" | Timeouts cortos, bulkhead, circuit breaker con fallback; luego medir |
| "¿Por qué no reintentar siempre?" | Duplicados si no es idempotente; amplificación; mata al proveedor que se recupera |
| "¿Qué va en liveness y qué en readiness?" | Liveness solo lo interno; readiness las dependencias para servir |
| "¿Cómo depuras una petición que pasó por 5 servicios?" | `traceId` propagado + logs/trazas centralizados |

## Checklist de revisión
- [ ] Todo cliente HTTP creado con el builder de Boot y con timeouts explícitos
- [ ] Reintentos acotados, con backoff, solo idempotentes y en **una** capa
- [ ] Circuit breaker + fallback definidos con negocio en cada dependencia crítica
- [ ] `traceId` en los logs y trazas exportadas con muestreo
- [ ] Probes `liveness`, `readiness` (y `startup` si arranca lento); apagado ordenado
