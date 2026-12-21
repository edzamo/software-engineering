# Software Engineering — Ruta de estudio

Repositorio de estudio y repaso rápido para llegar a **Arquitecto de Soluciones** (de junior a senior): fundamentos y calidad de código, arquitectura de software, diseño de sistemas, plataforma (Docker, Kubernetes, nubes), IA aplicada y liderazgo técnico.

> Este repo es **solo documentación**: píldoras en Markdown con diagramas Mermaid, para repasar rápido y consultar en el momento. El detalle y la práctica viven en repos aparte: [`springboot`](https://github.com/edzamo/springboot) (Spring Boot 4 + Java 21, con pruebas) y [`ws-devops`](https://github.com/edzamo/ws-devops) (Docker, Kubernetes, pipelines). **Aquí el resumen; allá la profundización.**

## 🧭 La ruta (siempre lo primero)

```mermaid
flowchart LR
    J["🟢 Junior<br/>entiende cada pieza"] --> M["🟡 Mid<br/>explica el porqué y los trade-offs"] --> S["🔴 Senior<br/>diseña, mide, decide y lidera"]
    T["🛠️ Técnica"] --- A["🏛️ Arquitectura"] --- P["☁️ Plataforma"] --- I["🤖 IA"] --- L["🤝 Liderazgo"]
```

Un arquitecto de soluciones se apoya en **cinco pilares**: técnica, arquitectura, plataforma, IA y liderazgo (decidir por escrito, comunicar, lograr que el equipo adopte). El orden y los frentes en curso están en un plan **privado** que no se modifica a cada rato: se **depura y se sigue**. Cuando algo se sale del camino, se pregunta al agente `guardian-del-plan`.

**Ahora el foco es: Plataforma → Kubernetes** ([`05-plataforma/devops`](05-plataforma/devops)), con **Azure** como nube principal.

## Mapa por áreas (como una malla curricular)

```mermaid
graph LR
    F["01-fundamentos<br/>POO · SOLID · patrones · clean code · TDD · UML"] --> L["02-lenguajes-y-frameworks<br/>Java · Spring · Quarkus · NestJS"]
    L --> AR["03-arquitectura<br/>estilos · DDD · patrones distribuidos · integración · mensajería"]
    AR --> SD["04-system-design<br/>diseño a escala y casos"]
    SD --> PL["05-plataforma<br/>Docker · Kubernetes · CI/CD · nubes"]
    AR --> IA["06-ia<br/>IA aplicada y agentes"]
    SD --> EQ["07-equipo<br/>agilidad · entrevistas"]
    style PL fill:#0d7d72,color:#fff
```

Cada tema tiene **un solo hogar**; lo demás son enlaces.

| Área | Contiene | Estado |
|---|---|---|
| **[01-fundamentos](01-fundamentos)** | [`oop-design`](01-fundamentos/oop-design) · [`solid-principles`](01-fundamentos/solid-principles) · [`design-pattern`](01-fundamentos/design-pattern) (22 GoF) · [`clean-code`](01-fundamentos/clean-code) · [`tdd`](01-fundamentos/tdd) · [`uml`](01-fundamentos/uml) | ✅ |
| **[02-lenguajes-y-frameworks](02-lenguajes-y-frameworks)** | [`java-core`](02-lenguajes-y-frameworks/java-core) (8→21, colecciones, streams) · [`frameworks`](02-lenguajes-y-frameworks/frameworks): [`spring-boot`](02-lenguajes-y-frameworks/frameworks/spring-boot) (WebFlux, datos, seguridad, resiliencia) · [`quarkus`](02-lenguajes-y-frameworks/frameworks/quarkus) · [`nestjs`](02-lenguajes-y-frameworks/frameworks/nestjs) | 🟡 |
| **[03-arquitectura](03-arquitectura)** | [`01-estilos-de-aplicacion`](03-arquitectura/01-estilos-de-aplicacion) (hexagonal, clean, cebolla, MVC y **decisiones/ADR**) · [`02-ddd`](03-arquitectura/02-ddd) · [`03-patrones-distribuidos`](03-arquitectura/03-patrones-distribuidos) (microservicios, **CQRS**, event sourcing, saga, outbox) · [`04-integracion`](03-arquitectura/04-integracion) · [`05-mensajeria`](03-arquitectura/05-mensajeria) (Kafka, RabbitMQ, Quartz) | ✅ / 🟡 integración |
| **[04-system-design](04-system-design)** | El proceso del arquitecto, de **producto y requisitos** a escala, casos y medición: [`00-producto-y-negocio`](04-system-design/00-producto-y-negocio) · [`01-escala-y-datos`](04-system-design/01-escala-y-datos) · [`02-casos`](04-system-design/02-casos) · [`03-practica`](04-system-design/03-practica). Incluye el **marco de referencia** (SWEBOK, SEI, C4/arc42, Well-Architected, SRE…) y el mapa de cobertura | 🟡 |
| **[05-plataforma](05-plataforma)** | [`devops`](05-plataforma/devops) (Docker, **Kubernetes**, pipeline, DevSecOps, incidentes) · [`cloud`](05-plataforma/cloud) (**Azure** primero, AWS y GCP en tabla de equivalencias) | 🟡 en curso |
| **[06-ia](06-ia)** | [`ai-engineering`](06-ia/ai-engineering) (roadmap para construir con IA) · [`ia-agentes`](06-ia/ia-agentes) (agentes y skills de Claude Code) | 🟡 |
| **[07-equipo](07-equipo)** | [`agilidad`](07-equipo/agilidad) · [`entrevistas`](07-equipo/entrevistas) (panorama y preparación técnica) | 🟡 |

## Cómo está organizado

- **Un tema, un hogar.** Antes de crear una carpeta o nota, buscar si ya existe un tema parecido y enlazarlo.
- **Poco texto, más dibujo.** Cada tema abre con una cápsula **🍎 con manzanas** (la analogía de la frutería), una tabla de qué debe dominar un 🟢 junior, un 🟡 mid y un 🔴 senior, y diagramas en **Mermaid** (GitHub los dibuja sin herramientas externas).
- **Resumen aquí, profundización en el repo de práctica.** Si necesitas código o ejercicios, ve a `springboot` o `ws-devops`; esas notas enlazan de vuelta.
- **Fuentes primarias antes que gurús:** documentación y artículos de AWS, Azure, Google, y papers; los libros de terceros solo para huecos concretos (ver [`04-system-design`](04-system-design)).
- **Lo personal es privado** (`mi-ruta/` y `_privado/`, fuera de git): la ruta, cursos, ofertas, procesos de entrevista y datos de empleador. Aquí solo conceptos.

## Cómo estudiar con este repo

1. Abre el área que necesitas; cada `README` se lee solo.
2. Si tienes poco tiempo, mira los **diagramas** primero y vuelve al texto.
3. Refuerza primero lo marcado 🟡, empezando por el foco actual (**05-plataforma**).
