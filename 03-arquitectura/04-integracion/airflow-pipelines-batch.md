# Airflow y pipelines por lotes (batch)

Cómo se orquestan trabajos que corren **por horario o por dependencia** (no por mensaje): cargas diarias, señales de ranking, reportes.

> Relacionado: [`README.md`](README.md) (orquestación vs coreografía), [`../messaging-streaming/quartz-scheduler.md`](../05-mensajeria/quartz-scheduler.md) (otro scheduler), [`../system-design/caso-buscador-subastas.md`](../../04-system-design/02-casos/caso-buscador-subastas.md).

## 🍎 Con la frutería
Airflow es el **jefe de turno con una lista de tareas nocturnas**: "1.º cuenta las cajas vendidas, 2.º con ese conteo arma el cartel de lo más popular, 3.º cuelga el cartel". Si el paso 1 falla, **no sigue al 2** y avisa. Si ayer no se hizo, puede **rehacer ayer** sin duplicar nada.

| Concepto de Airflow | En la frutería |
|---|---|
| **DAG** | La lista de tareas con su orden (sin ciclos) |
| **Task / Operator** | Un paso concreto (ejecutar SQL, llamar a una API, correr un contenedor) |
| **Scheduler** | El jefe que mira el reloj y lanza lo que toca |
| **Executor / workers** | Los empleados que hacen las tareas (Celery o pods de Kubernetes) |
| **Data interval / logical date** | "De **qué día** son los datos que se procesan" (no cuándo corrió) |
| **Backfill / catchup** | Rehacer días pasados |
| **Sensor** | Esperar a que aparezca algo (un archivo, una partición) |
| **XCom** | Pasar un papelito pequeño de una tarea a otra |

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Qué es un DAG y una tarea; por qué no basta un `cron` |
| 🟡 **Mid** | Dependencias, reintentos, `catchup`/backfill, XCom pequeño, secretos en conexiones |
| 🔴 **Senior** | **Idempotencia por intervalo**; Airflow orquesta, no procesa datos pesados; executor en Kubernetes; calidad de datos; alertas y SLAs; dónde termina Airflow y empieza el streaming |

## 1. Un DAG de ejemplo (señales de ranking)
```mermaid
graph LR
    A["Extraer pujas y clics<br/>del día (warehouse)"] --> B["Calcular popularidad<br/>y CTR por ítem"]
    B --> C{"¿Datos válidos?<br/>(filas > 0, sin nulos)"}
    C -->|sí| D["Cargar señales<br/>a Elasticsearch"]
    C -->|no| E["Alerta y detener"]
    D --> F["Registrar métrica<br/>de cierre"]
```
```python
with DAG("senales_ranking", schedule="0 2 * * *", start_date=datetime(2026, 1, 1),
         catchup=False, default_args={"retries": 3, "retry_delay": timedelta(minutes=5)}):
    extraer >> calcular >> validar >> cargar
```

## 2. Las reglas que separan lo correcto de lo frágil
| Regla | Por qué |
|---|---|
| **Cada tarea es idempotente por intervalo** | Correrla dos veces para el mismo día da el mismo resultado: se **sobrescribe la partición del día**, no se "añade". Así reintentos y backfills son seguros |
| **Usa el intervalo de datos, no `now()`** | Si reproceses el 3 de marzo, debe leer los datos del 3 de marzo |
| **Airflow orquesta; el trabajo pesado va en otro lado** | Spark, SQL en el warehouse o un contenedor: no cargues millones de filas en el worker |
| **XCom solo para datos pequeños** (ids, rutas, conteos) | Los datos grandes viajan por almacenamiento (S3, tabla) |
| **Tareas pequeñas y con un solo propósito** | Reintentar un paso corto es barato |
| **Validar antes de publicar** | Mejor no actualizar el ranking que publicar uno vacío |
| **Secretos en el backend de secretos/conexiones** | Nunca en el código del DAG |
| **Alertas** en fallo y en retraso (SLA) | Un DAG que no corre en silencio es el peor caso |

## 3. Airflow frente a las otras opciones
| Necesidad | Herramienta |
|---|---|
| Flujo con **dependencias y reintentos**, por horario, de datos | **Airflow** |
| "Ejecutar X cada 5 min" en una app Java | Quartz o `@Scheduled` |
| Reaccionar **a cada evento** al instante | Cola o Kafka, no Airflow |
| Transformar datos pesados | Spark / SQL del warehouse (Airflow solo lo dispara) |

Airflow no es *streaming*: su unidad mínima razonable es de minutos, no de milisegundos.

## 4. Operación
- **Executor**: Celery (workers fijos) o Kubernetes (un pod por tarea: aislamiento y escala bajo demanda).
- **Entornos**: DAGs en git, revisados y desplegados por pipeline, con pruebas (importar el DAG sin errores, lógica de tareas aislada).
- **Observabilidad**: duración por tarea, tasa de fallos, tareas atrasadas, frescura de los datos producidos.

## Checklist
- [ ] Cada tarea es idempotente por intervalo (reintento y backfill seguros)
- [ ] Nada pesado se procesa dentro del worker
- [ ] Validación de datos antes de publicar
- [ ] Reintentos con espera, alertas y SLA definidos
- [ ] Secretos fuera del código; DAGs probados antes de desplegar
