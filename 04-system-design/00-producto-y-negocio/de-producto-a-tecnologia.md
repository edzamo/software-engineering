# De producto a tecnología (y de vuelta): el lenguaje de producto de un arquitecto

La habilidad central del arquitecto de soluciones: **aterrizar lo que pide producto (PO, negocio) en una solución técnica, y explicar lo que pasa en la técnica con palabras de negocio**. Después, la implementación (a mano o con IA) parte de una especificación clara.

> Marco de referencia: **BABOK** (análisis de negocio), **BPMN** (OMG), **C4** e **ISO/IEC/IEEE 42010** (describir una arquitectura); ver [`../README.md`](../README.md) §"En qué nos basamos". Siguiente paso: [`del-problema-a-los-requisitos.md`](del-problema-a-los-requisitos.md).

> Relacionado: [`caso-cambio-de-numero-por-pasos.md`](../02-casos/caso-cambio-de-numero-por-pasos.md) (ejemplo completo resuelto) · [`../03-arquitectura/01-estilos-de-aplicacion/decisiones-de-arquitectura.md`](../../03-arquitectura/01-estilos-de-aplicacion/decisiones-de-arquitectura.md) (trade-offs y ADR) · [`../05-plataforma/devops/entrega-y-ramas.md`](../../05-plataforma/devops/entrega-y-ramas.md) (feature flags).

## 🍎 Con manzanas
La dueña de la frutería dice: *"quiero que, si un cliente pierde su carnet, pueda recuperar su cuenta, y que lo podamos abrir o cerrar cuando queramos"*. No dice "necesito un interruptor remoto con un cuaderno que caduque". El **arquitecto es el traductor**: entiende la regla ("si se equivoca muchas veces, puede ser fraude"), la convierte en una **capacidad** ("limitar intentos") y recién entonces elige la **herramienta** (un contador atómico en Redis). Y al revés: cuando la dueña dice "los clientes no pasan de la ventanilla 2", el arquitecto sabe en qué pieza mirar.

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Qué dice el negocio y qué hace el código, sin mezclar los dos idiomas. Leer un diagrama de proceso |
| 🟡 **Mid** | Convertir un pedido en capacidades y ofrecer **dos opciones** técnicas. Dibujar proceso, secuencia y estados |
| 🔴 **Senior** | Elegir con criterios (costo, tiempo, riesgo, lo que ya existe, quién lo opera), dejarlo en un ADR, y explicar un incidente a negocio con el paso y la regla, no con el stack trace |

---

## 1. Los tres niveles: porqué → qué → cómo

| Nivel | Pregunta | Quién lo habla | Ejemplo |
|---|---|---|---|
| **Regla de negocio** (porqué) | ¿Por qué existe este paso? | Producto, negocio, riesgo | "Si se equivoca muchas veces, puede ser fraude" |
| **Capacidad** (qué) | ¿Qué debe saber hacer la plataforma? | **Arquitectura (el puente)** | "Proteger contra intentos repetidos" |
| **Componente** (cómo) | ¿Con qué se hace? | Desarrollo, operaciones | Contador atómico con script Lua en Redis |

**La capacidad no nombra herramientas.** Por eso sobrevive a un cambio de tecnología y se lleva de un producto a otro.

## 2. Traducir en los dos sentidos

```mermaid
flowchart TB
    PO["🗣️ Pedido de producto<br/>'Que lo podamos apagar si falla'"] --> CAP["🧩 Capacidad<br/>encender/apagar funciones sin publicar"]
    CAP --> OPC["⚖️ Opciones<br/>servicio de flags · variable del pod · remote config"]
    OPC --> DEC["✅ Decisión con criterios<br/>→ servicio de flags (cambia en caliente y por grupos)"]
    DEC --> BACK["📣 Devolver a producto en su idioma<br/>'Lo apagamos en segundos, sin otra versión de la app'"]
    INC["🚨 Reporte de negocio<br/>'El usuario no pasa del paso 1'"] --> PASO["Paso 1 = 'comprobar que la cuenta existe y está activa'"]
    PASO --> CAPS["Capacidades: función encendida · consulta de cuenta · límite de intentos"]
    CAPS --> MIRO["Dónde miro: el flag · el código de error · los logs · el sistema dueño de la cuenta"]
```

**De arriba hacia abajo (pedido → solución):**
1. Escucha el **verbo de negocio** ("apagar", "recordar", "bloquear", "avisar") y conviértelo en capacidad.
2. Lista **al menos dos** opciones técnicas. Con una sola no hay decisión, hay preferencia.
3. Elige con **criterios explícitos**: costo, tiempo, riesgo, lo que ya existe, quién lo opera.
4. Devuélvelo a producto **en su idioma**.

**De abajo hacia arriba (incidente → causa):** primero explica **qué hace el paso y qué regla se aplicó**; después, dónde estuvo la falla técnica.

## 3. El lenguaje de producto: cuatro herramientas

| Herramienta | Para qué | Quién la lee |
|---|---|---|
| **La historia en un párrafo** | Contar el flujo sin tecnología | Todos |
| **Proceso de negocio (BPMN)** | Decisiones y caminos: ¿disponible? ¿cuenta activa? ¿código correcto? | Producto, negocio |
| **Service blueprint** | Por paso: lo que hace el usuario → lo que ve → regla → capacidad → herramienta | Producto **y** tecnología (es el puente) |
| **Glosario "herramienta → para qué le sirve al negocio"** | Que producto entienda la jerga sin aprender la tecnología | Producto |

### BPMN en una mirada
**BPMN** (*Business Process Model and Notation*, estándar de OMG 🔎 verificar versión y norma ISO vigente) es el lenguaje con el que producto o procesos dibujan **qué pasa y quién lo hace**, sin herramientas. Lo mínimo que hay que saber leer:

| Símbolo | Significa |
|---|---|
| Círculo | **Evento**: inicio, fin, o algo que ocurre (llega un mensaje, vence un plazo) |
| Rectángulo redondeado | **Tarea**: algo que alguien o algo hace |
| Rombo | **Compuerta**: decisión (sí/no) o caminos en paralelo |
| Carriles (*swimlanes*) | **Quién** hace cada cosa: usuario, app, equipo, sistema externo |
| Flecha | Orden de ejecución |

El mismo proceso, en la forma que entiende producto (Mermaid, sin herramientas):

```mermaid
flowchart LR
    S(("Inicio:<br/>pide cambiar número")) --> D1{"¿Función<br/>disponible?"}
    D1 -- No --> N["Mostrar 'no disponible'"] --> F1((Fin))
    D1 -- Sí --> D2{"¿Cuenta activa<br/>y documento válido?"}
    D2 -- No --> E["Mostrar el motivo"] --> F2((Fin))
    D2 -- Sí --> D3{"¿Código<br/>correcto?"}
    D3 -- No, con intentos --> D3
    D3 -- Sí --> OK["Registrar número nuevo"] --> F3((Fin))
```

Cada **rombo** es una **regla de negocio**; cada una acaba en una **capacidad**: el primero es "encender/apagar funciones", el segundo "consultar datos maestros", el tercero "probar que es el dueño" + "limitar intentos".

### Plantilla del service blueprint
| Paso | Lo que hace el usuario | Lo que ve | Regla de negocio (porqué) | Capacidad | Con qué se hace |
|---|---|---|---|---|---|
| 1 | … | … | … | … | … |

Si una fila no tiene **regla**, pregunta por qué existe ese paso. Si no tiene **capacidad**, quizá es un detalle técnico que no va en esta vista.

## 4. Catálogo de capacidades (productos con flujos sensibles)

| Capacidad | Cómo lo dice producto | Opciones técnicas | Criterio para elegir |
|---|---|---|---|
| Encender y apagar funciones | "Lancémoslo apagado", "apágalo ya" | Servicio de flags · variable del pod · remote config en la app | ¿Cambio en caliente? ¿Por segmento? ([`entrega-y-ramas`](../../05-plataforma/devops/entrega-y-ramas.md)) |
| Recordar el paso del trámite | "Si cierra la app, que no empiece de cero" | Caché con TTL · base de datos · token firmado con estado | ¿Cuánto dura? ¿Se puede perder? ¿Es sensible? |
| Probar que es el dueño | "Mandémosle un código" | OTP por correo/SMS · push · biometría | Riesgo, costo por envío, fricción |
| Proteger contra intentos repetidos | "Si se equivoca mucho, bloquéalo un rato" | Contador atómico · servicio de bloqueos · rate limit en el gateway | ¿Por persona, dispositivo o IP? ¿Escala progresiva? |
| Consultar datos maestros | "Validemos que la cuenta esté activa" | API del sistema dueño · réplica o caché | Fuente de verdad, latencia, acoplamiento |
| Configuración segura | "Que nadie vea las claves" | Gestor de secretos · variables de entorno | Sensible o no ([`seguridad-de-apis`](../../03-arquitectura/04-integracion/seguridad-de-apis.md)) |
| Una puerta para la app | "La app habla con un solo lugar" | BFF · API gateway | ¿Una app o varias? ¿Quién adapta las respuestas? |
| Cambiar algo crítico con vuelta atrás | "Si falla a la mitad, que no quede a medias" | Orquestador · saga · transacción | Cuántos sistemas toca; si alguno no es transaccional |
| Saber qué pasó | "¿Por qué este usuario no pudo?" | Logs, métricas y trazas con id de correlación | [`observabilidad`](../../05-plataforma/devops/observabilidad.md) |

## 5. Ejemplo corto (el completo está en el caso)

| Dice el PO | Capacidad | Opciones | Elegimos |
|---|---|---|---|
| "¿Está disponible la función?" | Encender/apagar funciones | Flag en servicio · variable del pod | Flag en servicio: cambia sin reiniciar |
| "Que no empiece de cero si se corta" | Recordar el paso | Redis con TTL · base de datos | Redis con TTL de 10 min y valor cifrado |
| "Si insiste mucho, que se bloquee" | Limitar intentos | Contador atómico · bloqueo por IP | Contador por persona con reserva→confirmación |

Desarrollo del diseño, modos de falla y la decisión "¿una query solo para el toggle?": [`caso-cambio-de-numero-por-pasos.md`](../02-casos/caso-cambio-de-numero-por-pasos.md).

## 6. Qué debe tener la documentación de una solución

Un diagrama, una pregunta: si uno intenta responder todo, no responde nada. Se recorre por niveles de abstracción.

| Diagrama | Responde | Cuándo |
|---|---|---|
| **Service blueprint / BPMN** | ¿Qué hace cada paso para el negocio? | Primera sección; para producto |
| **Contexto** (C4 nivel 1) | ¿Qué sistemas participan y quién llama a quién? | Explicar la solución a alguien nuevo |
| **Contenedores** (C4 nivel 2) | ¿Qué piezas desplegables hay (micros, bases, colas)? | Decidir dónde vive cada responsabilidad |
| **Secuencia** | ¿En qué orden pasan las cosas? Con los errores en bloques `alt` | Un endpoint o un paso |
| **Estados** | ¿Por qué estados pasa una entidad y qué los cambia? | Flujos por pasos |

Índice mínimo de la documentación:
1. Problema y decisión (por qué existe).
2. **En lenguaje de producto**: historia, proceso, blueprint, glosario.
3. Mapa de integraciones, con catálogo: sistema, para qué, qué pasa si falla.
4. Contrato de cada operación: entrada, salida, errores.
5. Secuencia de cada operación (errores incluidos).
6. Datos: qué se guarda, dónde, cuánto dura y cómo se protege.
7. Configuración y flags.
8. Catálogo de errores.
9. Decisiones y pendientes, con quién decidió.

Errores comunes: dibujar solo el camino feliz (los errores son la mitad del diseño), mezclar niveles (clases en el diagrama de contexto), documentar por historia sin una vista integral, y diagramas que dejan de actualizarse. Herramientas: **Mermaid** (versionable como código), draw.io, PlantUML; método **C4** ([c4model.com](https://c4model.com)) para elegir el nivel.

## 7. De la arquitectura a la implementación (con IA)

Cuanto mejor está la especificación, mejor sale la implementación, sea de una persona o de una IA. Una buena especificación de arquitecto contiene: la **regla de negocio**, el **contrato** (entrada, salida, errores), las **transiciones de estado**, los **límites** (intentos, tiempos) y **qué NO se construye**. El arquitecto decide *qué y por qué*; quien implementa decide *cómo escribirlo*. Ver [`../06-ia/`](../../06-ia/ai-engineering/README.md).

## 8. Errores comunes
- Presentar a producto con el diagrama de contexto (cajas con nombres de herramientas).
- Proponer la herramienta antes de entender la regla ("pongamos Redis" en vez de "necesitamos recordar el paso").
- Una sola opción técnica.
- Explicar un incidente con el stack trace en vez de con el paso y la regla que falló.

## 9. Preguntas de práctica
1. ¿Puedo explicar cada paso de mi solución sin nombrar una herramienta?
2. Para cada herramienta que uso, ¿qué capacidad resuelve y qué alternativa descarté?
3. Si producto dice "queremos X", ¿qué capacidad es y qué dos opciones tengo?
4. Si negocio reporta "no funciona el paso N", ¿sé en qué orden revisar?
5. Dibuja en BPMN (o su versión Mermaid) un trámite que conozcas y marca la capacidad de cada rombo.
