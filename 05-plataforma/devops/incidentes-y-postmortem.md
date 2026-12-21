# Incidentes en producción: respuesta, runbook y postmortem

Qué hacer cuando algo se cae en producción, y cómo aprender sin buscar culpables.

> Relacionado: [`README.md`](README.md), [`../system-design/caso-buscador-subastas.md`](../../04-system-design/02-casos/caso-buscador-subastas.md) (métricas), [`../ai-engineering/conceptos/10-observabilidad-evaluacion-y-costos.md`](../../06-ia/ai-engineering/conceptos/10-observabilidad-evaluacion-y-costos.md).

## 🍎 Con la frutería
Se **inunda la tienda**. Primero se **para el agua y se saca a la gente** (mitigar); después se averigua qué tubo reventó (causa raíz). Hay **un jefe de emergencia** que da órdenes, y alguien que **anota** todo. Al día siguiente se revisa **qué falló en el sistema**, no "quién dejó la llave abierta".

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Avisar pronto, no improvisar en producción, leer logs y métricas |
| 🟡 **Mid** | Severidades, rollback, runbooks, mirar la línea de tiempo de cambios |
| 🔴 **Senior** | Mando del incidente, comunicación, SLO y presupuesto de error, postmortem sin culpa con acciones que se cumplen |

## 1. Respuesta (en este orden)
```mermaid
graph LR
    D["Detectar<br/>(alerta)"] --> T["Clasificar<br/>severidad"] --> M["Mitigar<br/>(rollback, apagar,<br/>escalar)"] --> C["Comunicar<br/>estado"] --> R["Resolver<br/>y verificar"] --> P["Postmortem"]
```
**Mitigar antes que diagnosticar.** Si el último despliegue coincide con el problema, **revertir** casi siempre es más rápido que investigar. La causa raíz se busca con el servicio ya estable.

| Severidad | Ejemplo | Respuesta |
|---|---|---|
| **SEV1** | Búsqueda o pujas caídas para todos | Llamar a todos; comunicación cada 15–30 min |
| **SEV2** | Degradación fuerte o una región | Equipo de guardia + dueño del servicio |
| **SEV3** | Fallo parcial con alternativa | Horario laboral |

**Roles**: **comandante** (decide, no teclea), **operadores** (investigan y ejecutan), **comunicador** (actualiza a negocio y soporte), **escriba** (línea de tiempo).

## 2. Primeras preguntas (triaje rápido)
1. ¿**Qué cambió** (despliegue, configuración, tráfico, dependencia)?
2. ¿A **quién** afecta y desde **cuándo**?
3. Las **4 señales**: latencia, tráfico, errores, saturación.
4. ¿La causa está en **nuestro servicio o en una dependencia** (BD, cola, ES)?
5. ¿Hay una **mitigación segura** (rollback, *feature flag*, escalar, reiniciar)?

## 3. Runbook (la hoja que se lee a las 3 a. m.)
Un runbook por alerta importante, corto y accionable:

| Sección | Contenido |
|---|---|
| **Alerta** | Qué dispara y qué significa |
| **Impacto** | Qué ve el usuario |
| **Verificar** | 2–3 comandos o paneles concretos |
| **Mitigar** | Pasos en orden, con el comando exacto |
| **Escalar** | A quién llamar y cuándo |
| **Después** | Qué comprobar para cerrar |

## 4. SLO y presupuesto de error
- **SLI**: lo que se mide (p. ej. % de búsquedas < 300 ms).
- **SLO**: la meta (99,9 % al mes).
- **Presupuesto de error**: lo que se puede fallar (0,1 %). Si se gasta, se **frenan los cambios** y se invierte en fiabilidad. Alerta por **ritmo de consumo del presupuesto**, no por cada pico.

## 5. Postmortem sin culpa
Se escribe en los primeros días, se comparte y se **archiva**:

| Sección | Qué lleva |
|---|---|
| Resumen | Qué pasó, impacto y duración |
| Línea de tiempo | Hora a hora: detección, decisiones, mitigación |
| Causa raíz y factores | Por qué ocurrió (técnicas **y** de proceso); "5 porqués" |
| Qué salió bien / mal | Detección, comunicación, herramientas |
| **Acciones** | Cada una con **dueño y fecha**, y prioridad |

**Sin culpa** no es sin responsabilidad: se asume que cada persona actuó con la información que tenía, y se pregunta *"¿qué hizo posible el error?"* (falta de pruebas, alerta ausente, despliegue sin canario). Un postmortem sin acciones cumplidas no sirve.

## Checklist
- [ ] Alertas por síntomas del usuario, con runbook enlazado
- [ ] Rollback probado y rápido; despliegues graduales (canario)
- [ ] Severidades y roles definidos de antemano
- [ ] Postmortem con acciones, dueño y fecha
