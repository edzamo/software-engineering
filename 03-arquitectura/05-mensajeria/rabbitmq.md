# RabbitMQ — colas con enrutamiento, ack y reintentos

El broker de colas más usado para **trabajo por mensaje**: lo que se ejecuta una vez, con confirmación, reintentos y cola de errores.

> Relacionado: [`README.md`](README.md) (cuándo elegir cada tecnología), [`kafka.md`](kafka.md) (el log de eventos), [`glosario.md`](glosario.md), [`../system-design/caso-buscador-subastas.md`](../../04-system-design/02-casos/caso-buscador-subastas.md) (lo usa para indexar).

## 🍎 Con la frutería
RabbitMQ es el **mostrador de pedidos** con un **clasificador**: el pedido entra por la ventanilla (*exchange*), el clasificador lo manda a la fila correcta (*queue*) según su etiqueta (*routing key*), y un cajero lo atiende y **sella "hecho"** (*ack*). Si el cajero se desmaya sin sellar, el pedido **vuelve a la fila**. Si falla 3 veces, va al **cajón de problemas** (*DLQ*) para que alguien lo revise.

| Concepto | En la frutería |
|---|---|
| **Producer** | Quien deja el pedido |
| **Exchange** | El clasificador (no guarda nada, solo reparte) |
| **Binding** | La regla "pedidos de pera → fila de pera" |
| **Queue** | La fila |
| **Consumer** | El cajero |
| **Ack / Nack** | Sello de "hecho" / "no pude" |
| **Prefetch** | Cuántos pedidos puede tener el cajero en la mano a la vez |
| **DLX / DLQ** | El cajón de problemas y su ventanilla |

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Producer → exchange → queue → consumer; qué es un ack |
| 🟡 **Mid** | Los tipos de exchange; durable + persistent; prefetch; DLQ y reintentos con espera; idempotencia del consumidor |
| 🔴 **Senior** | Quorum queues vs classic; publisher confirms; orden y competing consumers; backpressure; RabbitMQ vs Kafka; qué se pierde en una caída |

## 1. Flujo
```mermaid
graph LR
    P["Producer"] -->|"routing key: item.updated"| X{{"Exchange<br/>(topic)"}}
    X -->|"binding item.*"| Q1["Cola: indexador"]
    X -->|"binding item.updated"| Q2["Cola: notificaciones"]
    Q1 --> C1["Consumer A"]
    Q1 --> C2["Consumer B"]
    Q1 -.->|"rechazo sin reintento"| DLX{{"DLX"}} --> DLQ["DLQ"]
```
Dos consumidores sobre **la misma cola** = *competing consumers*: se reparten el trabajo (cada mensaje lo procesa **uno**). Dos colas con el mismo binding = **cada una** recibe una copia (pub/sub).

## 2. Tipos de exchange
| Tipo | Enruta por | Úsalo para |
|---|---|---|
| **direct** | Routing key exacta | Tareas a una cola concreta |
| **topic** | Patrón (`item.*`, `pago.#`) | Eventos por categoría; el más flexible |
| **fanout** | Ignora la clave; copia a todas | Difundir a todos los suscriptores |
| **headers** | Cabeceras del mensaje | Casos raros de enrutamiento |

## 3. Fiabilidad (lo que de verdad se pregunta)
| Pieza | Qué garantiza | Si la olvidas |
|---|---|---|
| **Cola durable** + mensaje **persistente** | Sobrevive a un reinicio del broker | Pierdes mensajes al reiniciar |
| **Publisher confirms** | El broker confirma que **recibió** el mensaje | Publicas y no sabes si llegó |
| **Ack manual** (tras procesar) | El mensaje se borra solo si se procesó | Con *auto-ack*, si el consumidor muere, se pierde |
| **Prefetch** (p. ej. 10–50) | Reparto justo; evita inundar a un consumidor | Un consumidor lento acapara todo |
| **Quorum queues** | Réplica por consenso (Raft) para alta disponibilidad; son la opción recomendada para datos importantes | Las *classic mirrored* están en retirada |

**Entrega *al menos una vez*:** un ack perdido o un reinicio provoca **duplicados**. El consumidor debe ser **idempotente** (usar un id de mensaje y descartar repetidos, o que la operación sea naturalmente repetible).

## 4. Reintentos y DLQ
Rechazar con `requeue=true` en bucle crea un **mensaje venenoso** que atasca la fila. Patrón:
1. Falla → `nack` **sin** reencolar → va al **DLX**.
2. El DLX lo manda a una **cola de espera** con **TTL** (p. ej. 10 s, luego 1 min, luego 10 min) cuyo DLX lo devuelve a la cola original.
3. Tras N intentos (contador en una cabecera), se envía a la **DLQ final** y salta una alerta.

Distingue errores: **transitorios** (red, timeout → reintentar) vs **permanentes** (mensaje inválido → DLQ directo).

## 5. Orden
Una cola entrega en orden, pero con **varios consumidores** o reintentos el orden de *procesamiento* se pierde. Si el orden por entidad importa (todos los cambios del ítem 42), usa un solo consumidor por cola, o una cola por partición de clave (*consistent hash exchange*), o versiona el dato para ignorar lo viejo.

## 6. RabbitMQ vs Kafka
| | RabbitMQ | Kafka |
|---|---|---|
| Modelo | Cola inteligente; el broker rastrea cada mensaje | Log; el consumidor lleva su posición |
| Tras consumir | El mensaje se **borra** | Se **conserva** (retención) |
| Reproducir historia | No | Sí |
| Enrutamiento | Rico (exchanges) | Por tópico y partición |
| Mejor para | Trabajos, tareas, reintentos, prioridades | Flujos de eventos, analítica, muchos consumidores |
| Rendimiento | Muy bueno | Más alto para volúmenes enormes |

Regla: **trabajo → cola; hechos que se reproducen → log**. RabbitMQ también ofrece *streams* (log), pero si ese es tu caso principal, Kafka es el estándar.

## Checklist
- [ ] Colas durables, mensajes persistentes, publisher confirms
- [ ] Ack manual tras procesar; prefetch fijado
- [ ] Consumidor idempotente
- [ ] Reintentos con espera creciente y DLQ con alerta
- [ ] Métricas: profundidad de cola, edad del mensaje más viejo, tamaño de DLQ
