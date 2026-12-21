# Entrega: ramas, ambientes, feature flags y rollback

Cómo llega un cambio del editor a producción sin romper nada: qué estrategia de ramas, qué ambientes, qué controles, y cómo se vuelve atrás.

> Relacionado: [`README.md`](README.md) §3 (el pipeline) y §4 (DevSecOps) · [`incidentes-y-postmortem.md`](incidentes-y-postmortem.md) · [`../../04-system-design/de-producto-a-tecnologia.md`](../../04-system-design/00-producto-y-negocio/de-producto-a-tecnologia.md) · práctica en [`ws-devops`](https://github.com/edzamo/ws-devops).

## 🍎 Con la frutería
Las cajas de fruta nuevas salen del almacén (**rama**), pasan por el **inspector** (PR y pruebas), se prueban en una **tienda piloto** (QA), luego en la **tienda de ensayo** (staging) y al final llegan al **mostrador** (producción). Algunas cajas llegan al mostrador **tapadas con una tela** (feature flag): ya están ahí, pero el dueño decide cuándo destaparlas. Si algo huele mal, **se tapa la caja** (apagar el flag) o **se devuelve el camión** (rollback).

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | De qué rama sale la tuya y a dónde vuelve; qué es un PR, CI y un commit convencional |
| 🟡 **Mid** | Git Flow vs. trunk-based; gates del PR; por qué "mergeado" no es "desplegado"; flag vs. variable de configuración |
| 🔴 **Senior** | Estrategia de entrega y promoción entre ambientes, orden de despliegue entre servicios, rollback con base de datos compatible, ciclo de vida de los flags |

---

## 1. Estrategias de ramas

| | **Git Flow** | **Trunk-based** |
|---|---|---|
| Ramas largas | `master` + `develop` | Solo `main` |
| Tu rama sale de | `develop` | `main` |
| Ramas de apoyo | `feature/*`, `release/*`, `hotfix/*` | `feature/*` cortas (horas o pocos días) |
| Llega a producción | `develop` → `release/x.y.z` → `master` + tag | Cada merge a `main` despliega a QA; un tag `vX.Y.Z` promueve a staging/producción |
| Funcionalidad incompleta | Espera en su rama | Entra a `main` **apagada con un flag** |
| Riesgo típico | Ramas largas → merges difíciles | Romper `main` → exige CI fuerte y flags |
| Va bien con | Releases planificados y control formal de cambios (sistemas heredados) | Entrega continua (plataformas nuevas de microservicios) |

```mermaid
flowchart LR
    subgraph GF["Git Flow"]
        f1["feature/x"] --> dv["develop"] --> rl["release/1.4.0"] --> ms["master<br/>tag 1.4.0 → PRD"]
    end
    subgraph TB["Trunk-based"]
        f2["feature/x (corta)"] --> mn["main"] --> qa["QA automático"] --> rc["tag v1.4.0"] --> pr["STG / PRD"]
    end
```

**Cómo saber cuál usa un repo (antes de crear la rama):** `git branch -r` (¿existe `origin/develop`?, ¿cuál es la rama por defecto?) · el README y los pipelines (qué rama dispara cada despliegue) · a qué rama apuntan los últimos PR mergeados. Si la historia de usuario dice otra cosa, **manda el repo** y se confirma con el equipo.

**Prácticas que acompañan:**
- Nombre de rama con el ticket y la descripción en inglés: `feature/<TICKET>-<descripcion>`.
- **Commits convencionales** (`feat`, `fix`, `refactor`, `test`…), a veces validados con *commitlint*.
- **Squash merge**: el título del PR se vuelve el commit de la rama principal.
- Commits firmados (GPG o SSH) para probar autoría.
- **Versionado semántico** `MAJOR.MINOR.PATCH`; candidatos `-rc.N` para certificación.

## 2. El camino a producción

```mermaid
flowchart LR
    R["Rama"] --> PR["PR<br/>checks + revisión"] --> M["Merge"] --> CI["CI/CD"] --> QA["QA"] --> STG["STG / CERT<br/>vX.Y.Z-rc.N"] --> PRD["PRD<br/>aprobación + plan de rollback"]
```

| Etapa | Qué se valida |
|---|---|
| **PR** | Pruebas, cobertura, calidad (Sonar), seguridad (SAST, secretos, dependencias), título del PR; revisión de dos personas |
| **QA** | Que funcione **desplegado**, con datos y servicios reales del ambiente |
| **STG / CERT** | Versión candidata congelada y certificación |
| **PRD** | Ventana de pase, aprobación y plan de rollback |

- **CI** (integración continua): cada push o PR compila, prueba y analiza.
- **CD** (entrega/despliegue continuo): cada merge despliega solo a un ambiente bajo; los altos suelen ser **manuales**.

| Gate | Qué mide | Regla práctica |
|---|---|---|
| Cobertura | % de código ejecutado por pruebas | Lo que tocaste, cerca del 100 %; el mínimo del pipeline es menor |
| Calidad (Sonar) | Bugs, code smells, duplicación | Sin problemas nuevos |
| SAST / secretos / SCA | Vulnerabilidades en código, claves, librerías | 0 nuevos ([`README.md`](README.md) §4) |
| DAST | Ataques contra la app **desplegada** | Reporte tras el deploy a QA |

## 3. Orden al entregar varios servicios
- **Primero el proveedor, después el consumidor** (el micro antes que el BFF que lo llama).
- **Configuración antes del código:** variables y flags nuevos creados en **todos** los ambientes antes del merge.
- **Todo nace apagado:** con flags, el código llega a producción sin exponerse (*dark launch*) y los PR de distintos servicios pueden ir en paralelo.
- **Mergeado ≠ desplegado ≠ configurado.** Para cada pieza (código, flag, variable, cuenta de prueba) pregunta qué la pone viva en cada ambiente y quién lo hace.
- **Local ≠ QA.** Si en local todas las URLs base apuntan al mismo sitio, un host equivocado nunca falla. Un test que acepta cualquier URL no prueba la integración: afirma host **y** ruta.
- **Los límites gastan tu entorno:** un flujo con máximo de intentos se consume al probar; planifica cuántas llamadas necesitas y revisa el log antes de repetir una petición.

## 4. Definition of Done de una historia de backend
- [ ] Código mergeado, **desplegado en QA y probado** por quien lo desarrolla (colección de API guardada para el siguiente paso).
- [ ] Configuración y flags creados en todos los ambientes.
- [ ] Contrato y códigos de error documentados.
- [ ] Sin datos personales en logs, caché ni bases ([`seguridad-de-apis`](../../03-arquitectura/04-integracion/seguridad-de-apis.md)).
- [ ] Reportes de seguridad sin hallazgos nuevos.

## 5. Feature flags (toggles)

Un **flag** es un `if` cuyo valor no está en el código ni en el despliegue, sino en un servicio que se consulta en ejecución:
```java
if (toggles.isEnabled("always-ask-code")) { ... } else { ... }
```
Separa **desplegar** (subir código) de **liberar** (que el usuario lo use). El código llega a producción apagado y se enciende cuando el negocio decide, sin redeploy.

**Regla corta:** si cambia *"cómo se conecta"*, es **configuración**; si cambia *"qué hace el sistema para el usuario"*, es un **flag**.

| | Variable de entorno / ConfigMap | Servicio de flags (Unleash, LaunchDarkly, Flagsmith…) |
|---|---|---|
| Cambiar el valor | Editar y **reiniciar** pods | Un clic o un PR; los pods lo leen solos en segundos |
| Granularidad | Igual para todos | Por usuario, %, plataforma, versión, país |
| Riesgo | Bajo (estático) | ¿Qué pasa si el servicio no responde? |
| Ideal para | URLs, timeouts, límites, credenciales | Activar o desviar una funcionalidad |

| Tipo de flag | Para qué | Vida |
|---|---|---|
| **Release** | Subir código apagado y encender al liberar | Corta: se borra cuando está estable |
| **Ops / kill switch** | Apagar algo ante un incidente | Larga |
| **Experimento** | A/B, % de usuarios | Corta |
| **Permiso / negocio** | Cambiar una regla para un segmento | Larga |

**Sí usarlo:** funcionalidad que se despliega antes de liberarse; migraciones que deben poder volver atrás; algo riesgoso que hay que poder apagar al instante; liberación gradual. **No usarlo:** para configuración, para secretos, como lógica permanente "por si acaso" (cada flag duplica caminos y pruebas), ni para decisiones que deben ser idénticas en todas las réplicas al mismo milisegundo.

**Buenas prácticas:** nombre que diga qué hace y quién es el dueño; **default seguro (apagado)**; probar los dos caminos; **borrar el flag y el código muerto** cuando ya no se usa; en cadena (BFF → micro) saber qué responde cada capa con OFF; definir qué pasa si el servidor no responde (el SDK usa la última copia en memoria; el valor se evalúa localmente, sin llamada de red por petición).

Preguntas antes de crear uno: ¿comportamiento o configuración? · ¿quién lo enciende, con qué evidencia y cuándo se borra? · ¿qué ve el usuario con OFF en cada capa? · ¿qué pasa si el servidor no responde? · ¿hay pruebas de los dos caminos?

Aplicado en un diseño completo: [`caso-cambio-de-numero-por-pasos.md`](../../04-system-design/02-casos/caso-cambio-de-numero-por-pasos.md) §5.

## 6. Rollback
Si algo falla en producción hay dos palancas: **apagar el flag** (inmediato) o **redesplegar la versión anterior**. Por eso cada versión lleva su tag, y los cambios de base de datos deben ser **compatibles hacia atrás** (primero agregar, después migrar, al final borrar). Detalle de la respuesta a incidentes: [`incidentes-y-postmortem.md`](incidentes-y-postmortem.md).

## 7. Preguntas de arquitecto
- ¿Cuánto tarda un cambio en llegar a producción y por qué?
- ¿Cómo se apaga algo que salió mal: flag o rollback?
- Un cambio que debe ir en dos repos con estrategias distintas: ¿en qué orden se coordina?
