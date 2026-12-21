# Caso de diseño — Cambio de número de teléfono por pasos (toggles + Redis)

Una app de pagos móvil necesita que el usuario **recupere su cuenta cuando ya no tiene su número** (cambió de chip y no le llega el SMS). Se valida su identidad con el **documento nacional** contra el **registro civil**, en varios pasos, con una **funcionalidad que se enciende y apaga sin desplegar** y con **estado temporal en Redis**.

> Caso anonimizado: sin nombres de banco, empresa, país ni códigos internos. Lo que importa es el patrón.
> Relacionado: [`de-producto-a-tecnologia.md`](../00-producto-y-negocio/de-producto-a-tecnologia.md) (cómo se traduce el pedido de producto a este diseño) · [`entrega-y-ramas.md`](../../05-plataforma/devops/entrega-y-ramas.md) (feature flags) · [`seguridad-de-apis.md`](../../03-arquitectura/04-integracion/seguridad-de-apis.md) · [`03-api-styles.md`](../01-escala-y-datos/03-api-styles.md) (GraphQL) · [`../cloud/azure/redis-cache.md`](../../05-plataforma/cloud/azure/redis-cache.md) · [`../integracion/`](../../03-arquitectura/04-integracion) · [`caso-transferencias-asincronas.md`](caso-transferencias-asincronas.md) (idempotencia y reintentos)

## 🍎 Con manzanas (empieza aquí)

Un cliente perdió su carnet de socio de la frutería y quiere recuperar su cuenta. **No hay un solo mostrador: hay una fila de ventanillas** (pasos). En cada una se hace una sola cosa y, si todo va bien, te dan un **papelito** para la siguiente:

1. **Interruptor en la puerta** (*feature toggle*): el dueño abre o cierra esta atención desde su oficina, sin construir de nuevo la tienda.
2. **Ventanilla 1:** muestras tu cédula; el empleado **llama al registro civil** para confirmar que existe y es tuya.
3. **Cuaderno de sesión** (Redis): anota "este cliente pasó la ventanilla 1" y **la hoja caduca a los 10 minutos**. La ventanilla 2 lo lee en vez de pedirte todo otra vez.
4. **Contador en la puerta:** máximo N intentos por persona. Si alguien insiste 50 veces, queda bloqueado un rato.

| Pieza del diseño | En la frutería |
|---|---|
| **App móvil** | El cliente con su lista |
| **BFF** (GraphQL) | El **recepcionista**: revisa el interruptor, valida lo básico y traduce la respuesta para el cliente. No decide el negocio |
| **Microservicio de autenticación** | El **empleado de ventanilla**: aquí vive la regla de negocio |
| **Servicio de feature toggles** (p. ej. Unleash) | El **interruptor general** del dueño |
| **Registro civil** | La **oficina del Estado**: dice si la cédula es válida |
| **Redis** | El **cuaderno que caduca** + el **contador de intentos** + el mostrador con lo más pedido |

### Qué debes dominar según tu nivel

| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Qué es un feature toggle y por qué una app con varias réplicas no puede guardar la sesión en memoria del pod |
| 🟡 **Mid** | Flujo por pasos con estado externo (máquina de estados), TTL, cifrar lo sensible, por qué el BFF no lleva reglas de negocio |
| 🔴 **Senior** | Contadores atómicos (Lua), reserva→confirmación, qué pasa si Redis cae o el toggle no responde, costo de cada operación publicada en el contrato, y decidir **qué NO construir** |

---

## 1. Requisitos

- **Funcional:** desde la pantalla (con o sin bloqueo) el usuario inicia "cambiar número"; solo se valida con **documento nacional**; el flujo tiene pasos ordenados y cada uno depende del anterior.
- **No funcional:** encender/apagar sin desplegar; sin datos personales en claro en Redis; límite de intentos por persona; un flujo abandonado se limpia solo; varias réplicas sin sesión pegajosa.
- **Fuera de alcance:** el detalle de cada pantalla y la integración interna del registro civil.

## 2. Arquitectura

```mermaid
flowchart LR
  App[App móvil] -->|GraphQL| BFF[BFF]
  BFF -->|¿activo?| FF[(Servicio de toggles)]
  BFF -->|REST/gRPC| Auth[Microservicio de autenticación]
  Auth -->|valida documento| RC[Registro civil]
  Auth <-->|sesión · intentos · caché de token| R[(Redis)]
  Auth --> DB[(Bases del core)]
```

**Idea clave:** el BFF **orquesta hacia afuera** (toggle, forma de la respuesta); el micro **decide** (reglas, intentos, estado). Si la regla viviera en el BFF, cada canal nuevo (web, otra app) la reescribiría.

## 3. Secuencia por pasos

```mermaid
sequenceDiagram
  participant A as App
  participant B as BFF
  participant T as Toggles
  participant M as Micro auth
  participant R as Redis
  participant C as Registro civil
  A->>B: paso 1 (documento, deviceId)
  B->>T: ¿flujo activo?
  T-->>B: sí / no
  alt apagado
    B-->>A: NO_DISPONIBLE (la app lo muestra)
  else activo
    B->>M: paso 1
    M->>R: ¿intentos disponibles? (reserva atómica)
    M->>C: ¿documento válido?
    C-->>M: ok
    M->>R: guardar sesión {estado=PASO_1_OK} TTL 10 min, cifrada
    M-->>B: ok
    B-->>A: siguiente paso
  end
  A->>B: paso 2
  B->>M: paso 2
  M->>R: leer sesión → exige estado=PASO_1_OK
  M->>R: actualizar estado / confirmar intento
```

## 4. Redis: tres patrones en un mismo flujo

| Patrón | Key (forma) | Quién escribe / lee | TTL | Contenido |
|---|---|---|---|---|
| **Caché** de algo caro | `tokenCache:<ambiente>` | Cualquier flujo que llame al core | El del token (renovar 1 min antes) | Token de servicio. 1.ª capa en memoria del pod, 2.ª en Redis compartido |
| **Sesión / máquina de estados** | `flujoSesion:<deviceId>` | Paso 1 escribe; los siguientes leen y actualizan | 10 min | `{estado, deviceId…}` **cifrado (AES)** |
| **Contador de intentos** | `seguridad:{<hash del correo/doc>-FLUJO}:state` y `:pending` | Script **Lua** (`reservar`, `confirmar`) | Ventana (1–24 h) | Intentos confirmados, bloqueos, reservas en curso |

Por qué cada decisión (lo que se pregunta en entrevista):

| Decisión | Razón |
|---|---|
| Key de sesión = `deviceId` | El usuario **aún no inició sesión**: lo único estable entre pasos es el dispositivo |
| TTL corto | Un flujo abandonado se borra solo y obliga a empezar de nuevo |
| Value cifrado, id **hasheado** en la key | Si alguien lee Redis no ve datos personales; se cuenta por persona sin guardarla |
| **Lua** para intentos | Leer + comparar + sumar en **un paso atómico**: dos peticiones simultáneas no pasan ambas el límite |
| Reserva → confirmación | Se aparta el cupo al empezar; solo cuenta si el flujo termina; si falla, la reserva vence sola (*lease*) |
| Llaves `{…}` en la key | *Hash tag* de Redis Cluster: `:state` y `:pending` caen en el mismo nodo (requisito del script Lua) |

Reglas de oro: **siempre TTL**, nada sensible en claro, prefijo por dominio, operaciones atómicas, `SCAN` y no `KEYS` en ambientes compartidos, y **Redis no es la fuente de verdad** (si se pierde, el usuario repite el paso).

## 5. Feature toggles (Unleash u otro)

| Uso | Para qué |
|---|---|
| **Kill switch** | Apagar el flujo ante un incidente sin desplegar |
| **Rollout gradual** | 5 % → 25 % → 100 % de usuarios; revertir en segundos |
| **Separar despliegue de lanzamiento** | El código llega a producción apagado; "lanzar" es decisión de negocio |

Riesgos de un senior: ¿qué pasa si el servicio de toggles **no responde**? (definir **valor por defecto seguro**: apagado) · toggles viejos que nadie borra (**deuda**) · el mismo toggle revisado en dos sitios (hay que cambiar ambos).

## 6. Decisión de arquitecto: ¿una query solo para devolver el toggle?

Revisión de código: *"¿de verdad hace falta una query y un servicio nuevos solo para devolver el estado de un toggle?"*. La operación del paso 1 **ya revisa ese mismo toggle** y responde `NO_DISPONIBLE` si está apagado.

```
A · Dos llamadas                       B · Una llamada
App ─► disponibilidad ─► BFF: toggle   App ─► paso 1 ─► BFF: toggle
App ─► paso 1         ─► BFF: toggle                      ├─ OFF ─► NO_DISPONIBLE
   (toggle revisado 2 veces)                              └─ ON  ─► micro ─► flujo
```

| | A · con query | B · sin query |
|---|---|---|
| Experiencia | El botón no aparece si está apagado | El botón aparece y falla al tocarlo |
| Contrato | Una operación más **para siempre** | Mínimo |
| Lógica | Toggle en 2 sitios | Toggle en 1 sitio |
| Conviene si | La app no tiene flags propios y el producto no quiere botones "muertos" | La app maneja su UI con su propio *remote config* |

**Resultado:** se eligió **B** (el diagrama del diseño mostraba una sola operación; la historia de usuario era ambigua y **manda el diagrama**). Cuando HU y diagrama no cuadran, **no decide el dev: se escala** con contexto y opciones.

Modelos mentales que salen de aquí:
- **La app orquesta:** en GraphQL cada operación es una llamada independiente; ninguna "baja" a otra.
- **Cada operación publicada es un contrato:** agregar es barato, quitar rompe la app.
- **Una sola fuente de verdad** para cada regla.
- **YAGNI:** no construyas hasta que un caso real lo pida.
- **Pregunta antes de crear una operación:** ¿quién la consume, en qué pantalla y qué decide la app con la respuesta? Si no hay respuesta clara, sobra.

## 7. Modos de falla

| Falla | Efecto | Mitigación |
|---|---|---|
| Redis caído | No hay sesión ni contador | Fallar **cerrado** (no dejar pasar sin límite); reintento acotado; alerta |
| Registro civil lento | Se agotan hilos del micro | Timeout + circuit breaker + mensaje claro al usuario |
| Dos peticiones simultáneas | Pasan el límite de intentos | Reserva atómica con Lua |
| Reserva de un flujo fallido | Ocupa un cupo hasta vencer | `liberar` explícito al fallar (hoy espera el lease) |
| Sesión vigente tras terminar | Datos cifrados hasta el TTL | Borrarla en el último paso; guardar solo lo mínimo |

## 8. Preguntas de entrevista (escalera de respuesta)

**"¿Cómo guardas el estado de un flujo de varios pasos con varias réplicas?"**
- 🟢 *"En Redis, no en memoria del pod, porque la siguiente petición puede caer en otra réplica."*
- 🟡 *"Con key por dispositivo, TTL de 10 minutos y el valor cifrado; cada paso valida el estado anterior."*
- 🔴 *"Es una máquina de estados con contador atómico en Lua (reserva→confirmación), falla cerrado si Redis cae, y Redis nunca es la fuente de verdad."*

**"¿Cómo lo lanzas sin riesgo?"** → toggle apagado en producción, rollout gradual, kill switch y valor por defecto seguro.

## 9. Por qué este caso es de arquitecto

No es el código: es **dónde vive cada responsabilidad** (BFF vs micro), **qué estado es temporal** (Redis) vs **verdad** (core), **cómo se lanza** (toggle) y **qué se decide no construir** (la query extra). Para practicarlo con carga y métricas: [`laboratorio-sistemas-medibles.md`](../03-practica/laboratorio-sistemas-medibles.md) (Lab 1).
