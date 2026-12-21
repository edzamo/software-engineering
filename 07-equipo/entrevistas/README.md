# Entrevistas — método y preparación técnica

Aquí vive lo **público y reutilizable** de las entrevistas: el método para evaluaciones técnicas en vivo y los casos de práctica. Lo específico de cada proceso (empresa, fit cultural, retrospectivas, estado de la oferta) es **privado** y vive en `mi-ruta/entrevistas/`, fuera de git.

> Regla de oro: lo técnico general (reactivo, microservicios, nube, arquitectura) vive **una sola vez** en su carpeta temática y aquí solo se enlaza. Aquí no hay nombres de empresas ni de personas.

## 🍎 Con manzanas

Una entrevista es como atender a un cliente exigente en la frutería: no gana quien recita los nombres de todas las frutas, sino quien **explica con calma por qué recomienda cada una** y lo respalda con algo que ya vendió. El panorama de abajo cuenta cómo atendieron otros dueños y qué aprendí.

| Nivel | Qué debes poder hacer |
|---|---|
| 🟢 **Junior** | Contestar con claridad qué es cada concepto y dar un ejemplo sencillo |
| 🟡 **Mid** | Explicar el porqué y los trade-offs, y relacionarlo con un proyecto real |
| 🔴 **Senior** | Plantear el diseño, medir su costo, anticipar fallos y decidir qué **no** construir |

## Cómo están las entrevistas hoy

[`panorama-entrevistas.md`](panorama-entrevistas.md): formatos, temas, resultado de las últimas entrevistas (entidades anonimizadas), causa de los fallos y qué se aprendió.

## Practicar sistemas medibles

[`laboratorio-sistemas-medibles.md`](../../04-system-design/03-practica/laboratorio-sistemas-medibles.md): construir sistemas con demanda simulada (carga, observabilidad, SLOs) para responder con experiencia real a "qué diseñaste, a qué escala y cómo lo mediste".

## Dónde repasar cada tema

| Tema | Carpeta |
|---|---|
| Java, Spring, Quarkus, NestJS | [`02-lenguajes-y-frameworks/`](../../02-lenguajes-y-frameworks) |
| Hexagonal, DDD, CQRS, Kafka | [`03-arquitectura/`](../../03-arquitectura) |
| Diseño de sistemas | [`04-system-design/`](../../04-system-design) |
| Docker, Kubernetes, nubes | [`05-plataforma/`](../../05-plataforma) |

## Pendientes de estudio

- [ ] **Kafka, reintentos y fallos:** ejercicio de reintento + DLQ en [`practica-kafka-ejercicios.md`](../../03-arquitectura/05-mensajeria/practica-kafka-ejercicios.md); repasar productor idempotente, Outbox y consumidor idempotente en [`kafka.md`](../../03-arquitectura/05-mensajeria/kafka.md).
- [ ] **Node.js / NestJS:** repasar [`nestjs/`](../../02-lenguajes-y-frameworks/frameworks/nestjs) (ciclo de petición en [`request-lifecycle.md`](../../02-lenguajes-y-frameworks/frameworks/nestjs/request-lifecycle.md)) y el event loop.
- [ ] Un ejemplo corto de DataLoader (GraphQL N+1).
- [ ] Practicar en voz alta la respuesta de 30 segundos de Kafka.

## Qué va dónde (público vs privado)

| Público (esta carpeta) | Privado (`mi-ruta/entrevistas/`) |
|---|---|
| Panorama anonimizado: resultado y lecciones | Procesos por empresa, fit cultural, estado de ofertas |
| Preguntas técnicas genéricas | Cheat sheet de un proceso concreto, **Kaizen** (retrospectivas, registro y simulacros) |
