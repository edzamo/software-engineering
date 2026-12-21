# Del problema a los requisitos

Cómo convertir "queremos X" de producto en algo que un equipo pueda construir y medir: historia, criterios de aceptación, requisitos funcionales y atributos de calidad con números.

> Marco de referencia: **ISO/IEC 25010** (modelo de calidad) y los **escenarios de calidad** del SEI (*Software Architecture in Practice*); **BABOK** para el análisis de negocio 🔎 verificar ediciones. Relacionado: [`de-producto-a-tecnologia.md`](de-producto-a-tecnologia.md) (porqué → qué → cómo) · [`../../07-equipo/agilidad/README.md`](../../07-equipo/agilidad/README.md) (Definition of Ready y Done) · [`../../05-plataforma/devops/observabilidad.md`](../../05-plataforma/devops/observabilidad.md) (SLI/SLO) · [`../README.md`](../README.md).

> Estado: 🌱 base conceptual.

## 🍎 Con manzanas
La dueña de la frutería dice: *"quiero que la compra sea rápida"*. ¿Rápida cuánto? ¿Para cuántos clientes a la vez? ¿Y si se acaba la fruta? El arquitecto pregunta hasta convertir "rápida" en: *"el 99 % de las compras termina en menos de 3 segundos, con 200 clientes a la vez"*. Eso ya se puede **construir y medir**. Una frase que no se puede medir no es un requisito, es un deseo.

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Qué es una historia de usuario y un criterio de aceptación; funcional vs. no funcional |
| 🟡 **Mid** | Escribir criterios en formato Dado/Cuando/Entonces y convertir un atributo de calidad en un escenario medible |
| 🔴 **Senior** | Negociar los números con producto (costo de cada "nueve"), ver que dos requisitos chocan y llevar la decisión a un ADR |

---

## 1. La cadena

```mermaid
flowchart LR
    N["Necesidad<br/>(problema de negocio)"] --> H["Historia de usuario"] --> C["Criterios de<br/>aceptación"] --> RF["Requisitos<br/>funcionales"]
    N --> RNF["Atributos de calidad<br/>(no funcionales)"] --> E["Escenario medible"] --> SLO["SLO / prueba de carga"]
    RF --> D["Diseño y ADR"]
    SLO --> D
```

## 2. Historia y criterios de aceptación
**Historia:** *Como* [quién], *quiero* [qué], *para* [por qué]. El **para qué** es la regla de negocio; si no está, pregunta.

**Criterios de aceptación** (formato Dado/Cuando/Entonces):
```
Dado un usuario que perdió acceso a su número
Cuando ingresa un documento válido
Entonces ve el siguiente paso y su sesión dura 10 minutos

Dado un usuario que falló 5 veces el código
Cuando intenta una sexta vez
Entonces se bloquea 24 horas y ve el motivo
```
Cada criterio debe poder convertirse en una **prueba**. Los **caminos de error** (bloqueado, sistema caído, dato inválido) van aquí, no se dejan para después.

## 3. Funcional vs. atributos de calidad

| | Funcional | Atributo de calidad (no funcional) |
|---|---|---|
| Responde | **Qué** hace el sistema | **Qué tan bien** lo hace |
| Ejemplo | "Reenviar el código por correo" | "El reenvío tarda menos de 2 s" |
| Se prueba con | Pruebas funcionales | Pruebas de carga, de seguridad, de recuperación |
| Lo olvidan | Pocas veces | Casi siempre, y define la arquitectura |

**Atributos de ISO/IEC 25010** 🔎 (los que más pesan al diseñar): adecuación funcional, **eficiencia de desempeño**, compatibilidad, usabilidad, **fiabilidad**, **seguridad**, **mantenibilidad**, portabilidad.

## 4. El escenario de calidad (de "rápido" a un número)
Plantilla en seis partes:

| Parte | Pregunta | Ejemplo |
|---|---|---|
| **Fuente** | ¿Quién o qué dispara? | Usuarios de la app |
| **Estímulo** | ¿Qué ocurre? | 200 solicitudes simultáneas al paso 1 |
| **Entorno** | ¿En qué condición? | Producción en hora pico |
| **Artefacto** | ¿Qué parte del sistema? | El microservicio de autenticación |
| **Respuesta** | ¿Qué debe hacer? | Procesar todas sin perder sesión |
| **Medida** | ¿Cómo se mide? | p99 < 800 ms y 0 errores 5xx |

La **medida** se convierte en un **SLO** y en la meta de una prueba de carga ([`../03-practica/laboratorio-sistemas-medibles.md`](../03-practica/laboratorio-sistemas-medibles.md)).

### Traducir palabras de producto

| Dice producto | Atributo | Pregunta para volverlo medible |
|---|---|---|
| "Que sea rápido" | Eficiencia | ¿Qué tiempo, en qué percentil, con cuánta carga? |
| "Que nunca se caiga" | Fiabilidad | ¿Qué disponibilidad? ¿Cuánto cuesta cada nueve extra? |
| "Que sea seguro" | Seguridad | ¿Qué datos, qué amenaza, qué se registra? |
| "Que crezca" | Escalabilidad | ¿Cuántos usuarios en 12 meses y cuánto picos? |
| "Que sea fácil de cambiar" | Mantenibilidad | ¿Qué cambio frecuente? ¿En cuánto tiempo debe poder liberarse? |

## 5. Cuando dos requisitos chocan
Alta disponibilidad vs. costo, consistencia vs. latencia, seguridad vs. fricción para el usuario. El arquitecto **no decide solo**: pone los números sobre la mesa, ofrece dos opciones con su costo y lo registra en un **ADR** ([`decisiones-de-arquitectura.md`](../../03-arquitectura/01-estilos-de-aplicacion/decisiones-de-arquitectura.md)).

| Disponibilidad | Caída permitida al mes | Qué suele implicar |
|---|---|---|
| 99 % | ~7 h | Una instancia con reinicio |
| 99,9 % | ~43 min | Varias réplicas y probes |
| 99,99 % | ~4 min | Varias zonas, despliegue sin caída |

## 6. Errores comunes
- Requisitos sin número ("rápido", "seguro", "escalable").
- Solo el camino feliz: los errores y los límites también son requisitos.
- Los atributos de calidad se descubren en producción.
- Criterios que no se pueden probar.
- Pedir "el 100 %" sin saber lo que cuesta.

## 7. Checklist antes de diseñar
- [ ] ¿Cada historia dice para qué sirve (regla de negocio)?
- [ ] ¿Los criterios incluyen los caminos de error y están en Dado/Cuando/Entonces?
- [ ] ¿Hay de 3 a 5 escenarios de calidad con una medida?
- [ ] ¿Está escrito lo que **no** se va a construir?
- [ ] ¿Quién aprobó los números y dónde está el ADR de los choques?

## 8. Práctica
Toma [`../02-casos/caso-cambio-de-numero-por-pasos.md`](../02-casos/caso-cambio-de-numero-por-pasos.md): escribe 3 criterios de aceptación con su error y 3 escenarios de calidad (carga, seguridad, fallo de Redis) con medida.
