# Spring Boot

Píldoras de repaso del ecosistema Spring Boot para entrevista de senior developer: qué es cada proyecto satélite, en qué se diferencia del siguiente, y qué preguntas de entrevista dispara cada uno. Cada documento asume [`fundamentals.md`](fundamentals.md) como base.

## Cobertura actual

```mermaid
graph TB
    subgraph documentado[" Documentado "]
        F["Fundamentos<br/>Spring/Framework/Boot, IoC/DI,<br/>MVC vs WebFlux, JPA vs Hibernate"]
        WF["WebFlux<br/>Reactor, WebClient, WebFilter,<br/>HTTP/2, streaming, performance"]
        SD["Spring Data<br/>JPA + R2DBC, N+1,<br/>@Transactional, Specifications"]
        SB["Spring Batch<br/>Job/Step, chunk processing,<br/>skip/retry, partitioning"]
        SEC["Spring Security<br/>SecurityFilterChain, OAuth2/JWT,<br/>method security"]
        RES["Resiliencia y operación<br/>timeouts, retry, circuit breaker,<br/>trazas, probes"]
    end
    subgraph pendiente[" Pendiente "]
        CLOUD["Spring Cloud<br/>(config, gateway, discovery)"]
        TEST["Spring Boot Test<br/>(@SpringBootTest, Testcontainers)"]
        ACT["Actuator: métricas<br/>y endpoints propios"]
    end

    style documentado fill:#0d7d72,color:#fff
    style pendiente fill:#f5e2d2,color:#111
```

| Tema | Doc | Idea central en una línea |
|---|---|---|
| **Fundamentos** | [`fundamentals.md`](fundamentals.md) | Spring vs Spring Framework vs Spring Boot, IoC/DI, MVC vs WebFlux, JPA vs Hibernate, auto-configuración y las anotaciones que hay que saber explicar sin dudar. |
| **WebFlux** | [`webflux.md`](webflux.md) + [`webflux-operators.md`](webflux-operators.md) + [`webflux-advanced.md`](webflux-advanced.md) | Guía de estudio en 3 partes: Parte 1 — el controlador, por qué existe WebFlux, `Mono`/`Flux`, `map` vs `flatMap`, `WebClient`, `WebTestClient`, seguridad reactiva, y la decisión frente a Spring MVC + Virtual Threads (JEP 444). Parte 2 — el catálogo completo de operadores de Reactor (`zip`, `switchIfEmpty`, `deferContextual`, `then`, `doOnNext`) con frecuencia real de uso en microservicios en producción. Parte 3 — `WebFilter`, HTTP/2, streaming/SSE, optimización de rendimiento, y testing de integración con Testcontainers. |
| **Spring Data** | [`spring-data.md`](spring-data.md) | Repositorios generados por convención de nombre, `@Query`, Specifications, el problema N+1 y sus soluciones, `@Transactional` (y por qué no aplica igual en reactivo), Spring Data R2DBC. |
| **Spring Batch** | [`spring-batch.md`](spring-batch.md) | Job/Step, chunk-oriented processing (Reader/Processor/Writer), `skip`/`retry`, reinicio ante fallo vía `JobRepository`, partitioning. |
| **Spring Security** | [`security.md`](security.md) | Autenticación vs autorización, `SecurityFilterChain`, OAuth2 Resource Server (JWT/Auth0), method security (`@PreAuthorize`), password encoding, CORS. |
| Spring Cloud | ⏳ Pendiente | Config Server, API Gateway, service discovery — relevante para microservicios (ver [`microservices-patterns/`](../../../03-arquitectura/03-patrones-distribuidos)). |
| Spring Boot Test | 🟡 Parcial | `@SpringBootTest` + Testcontainers ya cubierto para el caso reactivo en [`webflux-advanced.md`](webflux-advanced.md) sección 5; slices de test (`@WebFluxTest`, `@DataJpaTest`) para el resto del ecosistema, pendiente. |
| **Resiliencia y operación** | [`resiliencia-y-operacion.md`](resiliencia-y-operacion.md) | Los 5 errores de microservicios: timeouts, reintentos con backoff, circuit breaker (Resilience4j), trazas (Micrometer Tracing) y probes liveness/readiness de Actuator. |
| Actuator + Observabilidad (resto) | 🟡 Parcial | Probes y tracing ya cubiertos arriba; faltan métricas con Micrometer/Prometheus y endpoints personalizados. |

## Dónde se practica (repo `springboot`)

Aquí viven las **píldoras de entrevista**; el código, las pruebas y el detalle viven en [`edzamo/springboot`](https://github.com/edzamo/springboot) (Spring Boot 4.2 + Java 21, 59 pruebas en verde). Su [`ESTADO.md`](https://github.com/edzamo/springboot/blob/main/ESTADO.md) dice qué está hecho, qué falta y dónde enfocarse.

| Tema | Píldora aquí | Práctica allá |
|---|---|---|
| Core / IoC / AOP | [`fundamentals.md`](fundamentals.md) | `01-core-ioc-di` |
| REST / OpenAPI | [`fundamentals.md`](fundamentals.md) | `02-web-rest` |
| Datos (JPA, N+1) | [`spring-data.md`](spring-data.md) | `03-data` |
| Seguridad (JWT) | [`security.md`](security.md) | `04-security` |
| WebFlux | [`webflux.md`](webflux.md) | `05-webflux` |
| Resiliencia y operación | [`resiliencia-y-operacion.md`](resiliencia-y-operacion.md) | `06-cloud-microservicios` |
| Batch | [`spring-batch.md`](spring-batch.md) | `07-mensajeria-batch` |
| Modulith | [`../../microservices-patterns/`](../../../03-arquitectura/03-patrones-distribuidos) | `08-modulith-arquitectura` |

Desplegar estas apps en Kubernetes: ver [`devops/`](../../../05-plataforma/devops/README.md#2--kubernetes).

## Cómo estudiar esta carpeta

1. Empezá por [`fundamentals.md`](fundamentals.md) — resuelve las confusiones de vocabulario (Spring vs Spring Boot, JPA vs Hibernate) que todo lo demás asume resueltas.
2. [`webflux.md`](webflux.md) (con sus Partes 2 y 3, [`webflux-operators.md`](webflux-operators.md) y [`webflux-advanced.md`](webflux-advanced.md)) y [`spring-data.md`](spring-data.md) se leen en cualquier orden entre sí — cubren proyectos satélite independientes (aunque se combinan en la variante reactiva: WebFlux + Spring Data R2DBC). Dentro de WebFlux sí conviene el orden Parte 1 → 2 → 3.
3. [`spring-batch.md`](spring-batch.md) y [`security.md`](security.md) son los más aislados — Batch solo hace falta ante procesamiento masivo, Security se necesita en cualquier momento pero no depende de haber leído los otros primero.
4. Los temas ⏳ se van a ir completando a medida que aparezcan en la práctica o en preparación de entrevista — mismo criterio que el resto del repo: nada de documentos teóricos sin un caso concreto detrás.

Relacionado: [`webflux-operators.md`](webflux-operators.md) para el catálogo completo de operadores de Project Reactor (Parte 2 de la guía de WebFlux), [`webflux-advanced.md`](webflux-advanced.md) para `WebFilter`/HTTP/2/streaming/performance/testing de integración (Parte 3), [`ddd/`](../../../03-arquitectura/02-ddd) para cómo modelar el dominio que estos frameworks terminan sirviendo/persistiendo, y [`software-architectures/hexagonal-architecture.md`](../../../03-arquitectura/01-estilos-de-aplicacion/hexagonal-architecture.md) para dónde encaja cada pieza (`@RestController`, `JpaRepository`, `@Entity`) dentro del layout de carpetas.

## Referencias

- [Spring Boot — Reference Documentation](https://docs.spring.io/spring-boot/documentation.html)
- [Spring Framework — Reference Documentation](https://docs.spring.io/spring-framework/reference/)
