# Observabilidad: logs, métricas y trazas

Poder responder "¿qué pasó, dónde y por qué?" sin entrar a los servidores.

> Relacionado: [`incidentes-y-postmortem.md`](incidentes-y-postmortem.md) (SLO, runbook) · [`../../02-lenguajes-y-frameworks/frameworks/spring-boot/resiliencia-y-operacion.md`](../../02-lenguajes-y-frameworks/frameworks/spring-boot/resiliencia-y-operacion.md) §4 (trazas con Micrometer) · [`../../06-ia/ai-engineering/conceptos/10-observabilidad-evaluacion-y-costos.md`](../../06-ia/ai-engineering/conceptos/10-observabilidad-evaluacion-y-costos.md) · [`../../04-system-design/laboratorio-sistemas-medibles.md`](../../04-system-design/03-practica/laboratorio-sistemas-medibles.md).

> Estado: 🌱 base conceptual. Pendiente de práctica: OpenTelemetry + un tablero propio (se enlaza al lab de monitoreo de Kubernetes).

## 🍎 Con la frutería
Un cliente se queja: "mi pedido llegó mal". Sin observabilidad, hay que preguntar a cada empleado. Con ella: el **cuaderno de cada empleado** (logs) dice qué hizo; el **tablero de la entrada** (métricas) muestra cuántos pedidos salen mal por hora; y el **número de ticket** que acompaña al pedido por todas las áreas (traza) dice en cuál se perdió.

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Qué es un log, un nivel (`INFO`, `ERROR`) y por qué no se imprimen datos personales |
| 🟡 **Mid** | Los tres pilares, un id de correlación entre servicios, filtrar por servicio + ambiente + hora |
| 🔴 **Senior** | Definir SLI/SLO y alertas útiles (no ruido), muestreo de trazas, costo de retener datos, y diseñar logs y métricas desde el diseño de la solución |

---

## 1. Los tres pilares

| Pilar | Qué es | Pregunta que responde |
|---|---|---|
| **Logs** | Eventos con texto y contexto (`service`, `env`, `level`, `requestId`) | ¿Qué pasó en este servicio a esta hora? |
| **Métricas** | Números agregados en el tiempo (latencia, errores/min, CPU) | ¿Está sano? ¿Desde cuándo empeoró? |
| **Trazas** | El recorrido de **una** petición por todos los servicios, con tiempos | ¿En qué salto falló o tardó? |

Más: **dashboards** (gráficos) y **monitores o alertas** (cuando se cruza un umbral). El **id de correlación** (`traceId` / `Request-ID`) viaja en las cabeceras y une los tres.

```mermaid
flowchart LR
    APP["Servicios<br/>(logs · métricas · trazas)"] --> AG["Agente / colector<br/>(p. ej. OpenTelemetry)"]
    AG --> BE["Plataforma<br/>(almacena y consulta)"]
    BE --> DASH["Dashboards"]
    BE --> ALR["Alertas → guardia"]
```

## 2. Piezas de una plataforma (con equivalentes)

| Concepto | Qué es |
|---|---|
| **Agente / colector** | Proceso que recoge y envía los datos |
| **Tags / etiquetas** | Filtros: `service`, `env`, `version` |
| **Facets** | Filtros por campo (`status:error`, código HTTP) |
| **Live tail** | Logs en vivo |

Equivalentes 🔎 (verificar versión vigente): **Datadog** (plataforma comercial todo en uno) · **Azure Monitor + Application Insights** · **Prometheus + Grafana + Loki + Tempo** (abierto) · **ELK / OpenSearch** (logs) · **OpenTelemetry** (estándar abierto para generar y enviar los datos, independiente de la plataforma). Lo que se aprende en una sirve en las demás.

## 3. Buen diseño de logs
- **Estructurados (JSON)**, no texto libre: se filtran por campo.
- **Nivel correcto:** `ERROR` solo si alguien debe actuar; `WARN` para lo raro pero controlado; `INFO` para hitos del flujo; `DEBUG` apagado en producción.
- **Sin datos personales ni secretos** (correo, documento, teléfono, tokens). Si hace falta correlacionar, un id o un hash ([`seguridad-de-apis`](../../03-arquitectura/04-integracion/seguridad-de-apis.md)).
- **Con contexto:** el código de error de negocio y el id de la petición.
- La **excepción con su causa**, no solo el mensaje.

## 4. Cómo se usa al diagnosticar
1. Reproduce y anota la **hora** y el **código de error**.
2. Filtra por servicio + ambiente + rango de tiempo; luego por código o ruta.
3. Si el error viene de otro servicio, sigue el id de correlación o la traza.
4. **Antes de repetir la petición**, revisa el log: en flujos con límite de intentos, cada prueba gasta un intento.

## 5. De mirar a decidir: SLI, SLO y alertas
- **SLI** = lo que mides (p. ej. % de peticiones exitosas, latencia p99). **SLO** = la meta (99,9 % al mes). **Presupuesto de error** = lo que puedes fallar sin incumplir. Ver [`incidentes-y-postmortem.md`](incidentes-y-postmortem.md) §4.
- Alerta útil = **síntoma que afecta al usuario** y a quien alguien puede actuar; no alertes por cada métrica.
- Cada alerta debe enlazar a su **runbook**.

## 6. Para estudiar (fuentes gratuitas)
Documentación de OpenTelemetry · Google SRE Book (capítulos de monitoreo) · centros de aprendizaje de las plataformas (introducción a observabilidad y gestión de logs).

## 7. Preguntas de práctica
1. ¿Qué pilar uso para "¿está sano?", cuál para "¿qué pasó con este usuario?" y cuál para "¿dónde tardó?"
2. ¿Qué campos mínimos lleva cada log de mi servicio?
3. ¿Qué SLI elegiría para el flujo que diseñé y qué alerta dispararía?
