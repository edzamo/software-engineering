# DevOps y DevSecOps · cápsulas de conceptos

Aquí van las **ideas principales**, en cápsulas cortas. Para profundizar (comandos, scripts, manifiestos, pipelines) hay un enlace al repo de ejercicios [`ws-devops`](https://github.com/edzamo/ws-devops). Teoría aquí, práctica allá, sin repetir.

## 🍎 Con manzanas
Una frutería con **línea de empaque**: cada caja sale idéntica (**imagen**), se abre en cualquier tienda y funciona igual (**contenedor**), un **jefe de tiendas** decide cuántas abrir y las repone si una se cae (**Kubernetes**), el **camión** lleva siempre la misma caja sin abrirla (**pipeline**) y un **inspector** revisa en cada paso, no solo al final (**DevSecOps**).

---

## 1 · Docker
**La idea en una frase:** empacar la app con todo lo que necesita para que corra igual en tu máquina, en pruebas y en producción.

| Pieza | Qué es | Manzanas |
|---|---|---|
| **Dockerfile** | La receta para construir la imagen | La receta de la caja |
| **Imagen** | Paquete de solo lectura, hecho de capas | La caja sellada |
| **Contenedor** | Una imagen **en ejecución** | La caja abierta en una tienda |
| **Volumen** | Carpeta que sobrevive al contenedor | El almacén que no se borra |
| **Red** | Cómo se hablan los contenedores | Los pasillos entre cajas |
| **Registro** (Docker Hub, ACR, ECR) | Dónde se guardan las imágenes | El depósito central |

**Cómo se levanta**
```bash
docker build -t miapp:1.0 .            # construir la imagen
docker run -d -p 8080:8080 miapp:1.0   # levantar un contenedor
docker compose up -d                   # levantar varios servicios juntos
```
**Claves:** una imagen se construye **una vez**; las capas que menos cambian van primero (caché); `.dockerignore`; usuario no root; versión fija, no `latest`; ningún secreto dentro de la imagen.

**¿Con qué corro los contenedores en mi máquina?** La imagen y el `Dockerfile` son los mismos; cambia el motor que los ejecuta:

| Motor | Qué es | Cuándo |
|---|---|---|
| **Docker Desktop** | El clásico con interfaz gráfica; licencia de pago en empresas grandes | Lo más simple para empezar |
| **Colima** | Motor gratuito para macOS/Linux: levanta una VM ligera y expone el mismo comando `docker` | Alternativa libre a Docker Desktop en Mac |
| **Podman** | Compatible con los comandos de Docker, **sin demonio** y por defecto **sin root** (más seguro) | Entornos con requisitos de seguridad; es común en Red Hat/OpenShift |

Lo que cambia es el motor, no lo que sabes: `Dockerfile`, imágenes y registros funcionan igual. Minikube puede usar cualquiera de ellos como *driver*.

> ⏳ **Pendiente en `ws-devops/01-docker`:** apuntes y práctica de Colima y Podman (hoy solo está Docker).

👉 **Profundiza:** [`ws-devops/01-docker`](https://github.com/edzamo/ws-devops/tree/main/01-docker) (Dockerfiles, volúmenes, redes, Compose).

## 2 · Kubernetes
**La idea en una frase:** un **orquestador**: tú dices *qué quieres* ("3 copias de mi app") y él se encarga de lograrlo y mantenerlo.

### La frutería de Kubernetes (el dibujo)

Idea adaptada de un post de LinkedIn que comparaba Kubernetes con una tienda de dulces, redibujada con nuestra frutería. Dos dibujos: **lo que ve el cliente** y **lo que hay detrás del mostrador**.

**Dibujo 1 · El camino del cliente**

```mermaid
flowchart LR
    CLI(["🧑 Cliente"])
    subgraph tienda["🏬 Clúster = la frutería"]
        ING["🚪 INGRESS<br/>el letrero de la entrada<br/>/chile → mostrador A<br/>/peru → mostrador B"]
        SVCA["🛎️ SERVICE A<br/>número fijo<br/>(elige por label origen=chile)"]
        SVCB["🛎️ SERVICE B<br/>número fijo<br/>(elige por label origen=peru)"]
        subgraph depA["👔 DEPLOYMENT: 'siempre 2 cajas chilenas'"]
            A1["📦 POD<br/>manzanas 🇨🇱"]
            A2["📦 POD<br/>manzanas 🇨🇱"]
        end
        subgraph depB["👔 DEPLOYMENT: 'siempre 2 cajas peruanas'"]
            B1["📦 POD<br/>manzanas 🇵🇪"]
            B2["📦 POD<br/>manzanas 🇵🇪"]
        end
        CFG["🪧 CONFIGMAP<br/>el cartel de precios<br/>(configuración que no es secreta)"]
        SEC["🔐 SECRET<br/>la caja fuerte<br/>(contraseñas y tokens)"]
    end
    CLI --> ING
    ING --> SVCA --> A1 & A2
    ING --> SVCB --> B1 & B2
    CFG -.-> depA & depB
    SEC -.-> depA & depB
```

Un Service reparte entre copias **idénticas**. Si las cajas son distintas (otro origen, otra versión), cada tipo lleva su propio Deployment, su label y su Service. La configuración y los secretos **no viven dentro de la caja**: llegan desde afuera, y así la misma imagen sirve en cualquier ambiente.

**Dibujo 2 · Detrás del mostrador (datos, configuración y turno noche)**

```mermaid
flowchart LR
    subgraph tienda["🏬 Clúster"]
        POD["📦 PODS de la app<br/>(sin estado: no guardan nada)"]
        CFG["🪧 CONFIGMAP / 🔐 SECRET<br/>cartel de precios y caja fuerte<br/>(llegan como variables de entorno)"]
        subgraph opA["Opción A · base dentro del clúster"]
            DB["🧾 POD de Postgres<br/>(StatefulSet)<br/>el encargado del inventario"]
            PV[("🗄️ VOLUMEN PERSISTENTE<br/>el disco de la base:<br/>solo espacio, no sabe de tablas<br/>(no es para contraseñas ni configuración)")]
            DB --> PV
        end
        CRON["🌙 CRONJOB<br/>turno noche, por reloj<br/>(no pasa por el Ingress)"]
        JOB["🔧 JOB<br/>una sola vez:<br/>migrar la base antes de desplegar"]
    end
    RDS[("☁️ Opción B · base gestionada<br/>RDS / Azure Database / Cloud SQL<br/>proveedor de otro edificio")]
    CFG -.-> POD
    POD -->|"Service de la BD"| DB
    POD -->|"red, credenciales en Secret"| RDS
    CRON -->|"respaldo, conciliación, limpieza"| DB
    JOB -->|"Flyway"| DB
```

| Pieza | Qué es **y qué no es** |
|---|---|
| **Volumen persistente (PV/PVC)** | Solo el **disco**: un espacio que sobrevive al Pod. **No es una base de datos.** |
| **Base de datos** | Un **programa** (Postgres) que usa ese disco. Corre en un Pod (StatefulSet) **o** está fuera, gestionada (RDS) y entonces no hay volumen tuyo |
| **Pods de la app** | **Sin estado**: nacen y mueren; lo importante se guarda en la base, no en el Pod |
| **Job** | Tarea que **termina**: migraciones de esquema antes de desplegar |
| **CronJob** | Tarea que se repite **por reloj**: respaldo nocturno, conciliación o reportes de fin de día, limpieza de vencidos, un Spring Batch |

**Qué pasa cuando algo falla**

| Si… | Entonces… |
|---|---|
| Se cae una caja | El **Deployment** crea otra (nombre e IP nuevos); el **Service** solo manda a cajas disponibles |
| Cambias el cartel de precios | Cambias el **ConfigMap** y reinicias; si no, las cajas siguen con el viejo |
| Se cae el Pod de Postgres | El StatefulSet lo recrea y **reengancha el mismo volumen**: los datos siguen |
| Borras el volumen | Los datos se pierden, aunque el Pod vuelva a nacer |
| No hay Ingress controller | El letrero no hace nada: el Ingress solo declara reglas |

**Dibujo 3 · Sale una versión nueva**

```mermaid
flowchart LR
    S1["1️⃣ JOB de migración<br/>ajusta el esquema de la base<br/>(una sola vez, antes)"] --> S2["2️⃣ DEPLOYMENT<br/>cambia la imagen v1 → v2"]
    S2 --> S3["3️⃣ Rolling update<br/>nace una caja v2, se retira una v1,<br/>de una en una"]
    S3 --> S4{"¿La caja nueva<br/>pasa su readiness?"}
    S4 -- sí --> S5["✅ Todas en v2<br/>el Service nunca dejó de atender"]
    S4 -- no --> S6["↩️ kubectl rollout undo<br/>vuelve a v1"]
```

**¿Dónde guardo qué?**

| Qué | Dónde | En la frutería |
|---|---|---|
| Configuración que no es secreta (URL de un servicio, entorno, flags) | **ConfigMap** | El cartel de precios |
| Contraseñas, tokens, llaves | **Secret** (en producción, traídos de un gestor externo: Key Vault, Secrets Manager; nunca en git) | La caja fuerte |
| Datos del negocio | **Base de datos** (con volumen si corre en el clúster, o gestionada) | El libro de inventario |

> Los Secrets en Kubernetes solo están codificados en base64, **no cifrados**, salvo que se configure. Por eso el gestor externo es la práctica de producción.
> **Caché, key-value (Redis) y sesiones** son diseño de sistemas, no orquestación: ver [`system-design/`](../../04-system-design/README.md) y [Redis en Azure](../cloud/azure/redis-cache.md).

**¿Cómo actualizo qué?**

| Qué cambia | Con qué | Reversible |
|---|---|---|
| La versión de la app | **Deployment** (rolling update) | `kubectl rollout undo` |
| Configuración | Editar el **ConfigMap/Secret** y reiniciar los Pods | Sí, con el valor anterior |
| El esquema de la base | **Job** de migración (Flyway), antes de desplegar | Con migración inversa; por eso se prueba antes |

**Qué debe explicar cada nivel con los tres dibujos**

| Nivel | Debe poder explicar |
|---|---|
| Junior | Qué es cada pieza y por qué un Pod es desechable |
| Mid | Por qué el Service solo mira labels, y la diferencia entre volumen, base en el clúster y base gestionada |
| Senior | Dónde falla el camino cliente → Ingress → Service → Pod, cómo se diagnostica (probes, eventos) y cuándo conviene RDS en vez de Postgres propio |

👉 **Profundiza en `ws-devops`:** [Pods](https://github.com/edzamo/ws-devops/blob/main/02-kubernetes/01-documentation/04-pods.md) · [Deployments](https://github.com/edzamo/ws-devops/blob/main/02-kubernetes/01-documentation/11-deployments.md) · [Services](https://github.com/edzamo/ws-devops/blob/main/02-kubernetes/01-documentation/10-services.md) · [Ingress](https://github.com/edzamo/ws-devops/blob/main/02-kubernetes/01-documentation/23-ingress-controller-nginx.md) · [Volúmenes](https://github.com/edzamo/ws-devops/blob/main/02-kubernetes/01-documentation/12-volumenes.md) · [StatefulSet](https://github.com/edzamo/ws-devops/blob/main/02-kubernetes/01-documentation/16-statefulset.md) · [Jobs](https://github.com/edzamo/ws-devops/blob/main/02-kubernetes/01-documentation/20-jobs.md) · [CronJobs](https://github.com/edzamo/ws-devops/blob/main/02-kubernetes/01-documentation/21-cronjobs.md).

**Las piezas, una por una**

| Pieza | Qué es | Manzanas |
|---|---|---|
| **Pod** | La unidad mínima: uno o más contenedores juntos | Una caja abierta con su ayudante |
| **Deployment** (y ReplicaSet) | Mantiene N pods y hace actualizaciones | "Siempre 3 tiendas abiertas" |
| **Service** | Una dirección estable hacia los pods | El teléfono fijo de la tienda |
| **Ingress** | La puerta de entrada desde afuera | La puerta de la calle |
| **ConfigMap / Secret** | Configuración y datos sensibles | El cartel de precios y la caja fuerte |
| **Namespace** | Separa entornos o equipos | Los pisos del centro comercial |
| **Labels y selectores** | Etiquetas para agrupar y encontrar | Las etiquetas de colores |
| **Helm / Kustomize** | Empaquetan y adaptan los manifiestos por ambiente | La plantilla de apertura de tienda |
| **Probes** (liveness / readiness) | Le dicen a K8s si el pod vive y si ya puede recibir tráfico | El vigilante que pregunta "¿abierto?" antes de dejar pasar clientes |
| **Requests y limits** | CPU/memoria garantizada y tope por contenedor | El espacio asignado en la estantería |
| **StatefulSet + PVC** | Pods con identidad y **disco propio** para correr una base de datos dentro del clúster (el disco no es la base) | El encargado del inventario con su propia estantería |
| **Job / CronJob** | Tareas que terminan, a demanda o programadas | El conteo de inventario nocturno |
| **HPA** | Escala réplicas según CPU/métricas | Abrir más cajas cuando hay fila |

**Dónde corre:** un **plano de control** (decide) y **nodos** (ejecutan). Minikube es un clúster de juguete en tu máquina; AKS, EKS y GKE son clústeres gestionados.

**Cómo se levanta**
```bash
minikube start
kubectl apply -f pod.yml        # le dices lo que quieres (manifiesto)
kubectl get pods                # ¿qué hay corriendo?
kubectl logs <pod>              # ¿qué dice?
```
**Claves:** declarativo (describes el estado deseado); límites de recursos y sondas de salud; RBAC de mínimo privilegio; secretos fuera de git.

**Diagnóstico en orden** (la mitad del oficio): `kubectl describe pod` → `kubectl logs <pod> --previous` → `kubectl get events --sort-by=.lastTimestamp`.

| Síntoma | Causa más común |
|---|---|
| `ImagePullBackOff` | Nombre/tag de imagen mal escrito o registro privado sin credenciales |
| `CrashLoopBackOff` | La app falla al arrancar (config, BD no disponible); mira `logs --previous` |
| `Pending` | No hay recursos (requests muy altos) o el PVC no se enlaza |
| Pod `Running` pero sin tráfico | Falla la readiness probe o el selector del Service no coincide con los labels |
| `OOMKilled` | El `limit` de memoria es menor que lo que usa la JVM |

**Spring Boot sobre Kubernetes** (el puente con [Resiliencia y operación](../../02-lenguajes-y-frameworks/frameworks/spring-boot/resiliencia-y-operacion.md)):
- Probes → `/actuator/health/liveness` y `/readiness` (con `management.endpoint.health.probes.enabled=true`).
- Apagado ordenado → `server.shutdown=graceful` para que un rolling update no corte peticiones en vuelo.
- JVM y memoria → el `limit` del contenedor debe dejar margen sobre el heap (`-XX:MaxRAMPercentage`).
- Configuración → `ConfigMap` y `Secret` como variables de entorno, nunca dentro de la imagen.

**Dónde voy en la práctica** (`ws-devops`): 26 apuntes completos y 4 laboratorios; labs 01-03 aprobados (Pod, labels/selectores, Deployment + Service). Lab 04 (`poc-credit-evaluation` completo en Minikube: Postgres con StatefulSet, 2 backends, Angular + Ingress, rolling update y rollback) con manifiestos listos y pendiente de ejecutar. Nube (EKS/AKS/GKE): solo conceptual, al cerrar Minikube.

👉 **Profundiza:** [`ws-devops/02-kubernetes`](https://github.com/edzamo/ws-devops/tree/main/02-kubernetes) (26 apuntes y 4 laboratorios). Ver también [AKS](../cloud/azure/aks-kubernetes.md).

## 3 · Ciclo de vida de un despliegue (el pipeline)
**La idea en una frase:** una cadena automática que lleva un cambio desde el código hasta producción, **construyendo una sola vez** y probando en cada paso.

```mermaid
flowchart LR
    C["Código<br/>(commit)"] --> B["Compilar y<br/>pruebas unitarias"]
    B --> S["Revisión de seguridad<br/>SAST · dependencias · secretos"]
    S --> P["Empaquetar imagen<br/>+ escanearla"]
    P --> R[("Registro<br/>de imágenes")]
    R --> T["Desplegar en pruebas<br/>+ integración / DAST"]
    T --> A{"Aprobación"}
    A --> D["Producción"]
    D --> M["Monitoreo<br/>y rollback"]
```

| Paso | Qué ocurre | Credenciales |
|---|---|---|
| Compilar y probar | Falla rápido si algo se rompe | — |
| Empaquetar y subir | Se construye **la** imagen y se sube al registro | Acceso al registro |
| Desplegar | El mismo artefacto sube de ambiente en ambiente | Acceso al clúster o a la nube |
| Operar | Métricas, logs y alertas; volver atrás si falla | — |

**Credenciales:** viven en el **almacén de secretos** del pipeline o en una bóveda (p. ej. Key Vault), **nunca en el repo**; mejor identidades federadas de corta vida que claves permanentes (🔎 verificar según la plataforma).

**Tres palabras que se confunden:** *Integración continua* (probar y juntar todo el tiempo) · *Entrega continua* (siempre listo para producción, con un botón) · *Despliegue continuo* (llega a producción solo).

**Infraestructura como código (Terraform):** el plano de la tienda escrito en archivos; se revisa, se versiona y se reconstruye entera. Estado remoto, `plan` revisado antes de aplicar.

👉 **Profundiza (scripts y pipelines):** [`ws-devops/05-devsecops-microservicios`](https://github.com/edzamo/ws-devops/tree/main/05-devsecops-microservicios): pipeline completo de 10 etapas en cuatro plataformas. Terraform queda pendiente en el repo.

## 4 · DevSecOps
**La idea en una frase:** mover la seguridad **al principio** y dentro del pipeline, no al final.

| Revisión | Qué busca | Cuándo |
|---|---|---|
| **SAST** | Fallos en tu código fuente | En cada cambio |
| **SCA** | Dependencias con vulnerabilidades conocidas | En cada cambio |
| **Detección de secretos** | Claves o contraseñas en el código | Antes de subir (hook) y en el PR |
| **Escaneo de imagen** | Vulnerabilidades en la imagen | Al empaquetar |
| **DAST** | Ataques simulados contra la app corriendo | En pruebas |
| **Firma y SBOM** | Quién construyó la imagen y qué lleva dentro | Al publicar |

**Y además:** contenedor sin root, mínimo privilegio, secretos en bóveda, ramas protegidas, aprobación antes de producción. Para el código: [OWASP Top 10](../../03-arquitectura/03-patrones-distribuidos/README.md).

**Dónde se practica cada control** (pipeline de 10 etapas en [`ws-devops/05-devsecops-microservicios`](https://github.com/edzamo/ws-devops/tree/main/05-devsecops-microservicios), ejecutado en local el 2026-10-30):

| Control | Etapa | Herramienta | Estado |
|---|---|---|---|
| Detección de secretos | 1 | Gitleaks | ✅ |
| Pruebas y cobertura | 2–3 | Maven, JaCoCo | ✅ (con umbral mínimo) |
| Calidad de código | 5 | SonarQube | ✅ |
| **SAST** | 6 | Semgrep | ✅ |
| **SCA** | 6 | Trivy | ✅ |
| Escaneo de imagen y **SBOM** | 8 | Trivy | ✅ |
| **DAST** | 10 | OWASP ZAP (tras levantar el stack) | ✅ |
| Firma de imágenes | — | Cosign | ⏳ pendiente |
| Secretos como `Secret` de Kubernetes | — | — | ⏳ pendiente (paso a Minikube) |

El pipeline corre en **GitHub Actions, Jenkins, Azure DevOps y AWS CodePipeline**, con las mismas etapas.

**Para profundizar** (en `ws-devops`):
- [Conceptos de DevSecOps y ruta de junior a arquitecto](https://github.com/edzamo/ws-devops/blob/main/05-devsecops-microservicios/devsecops-pipeline/docs/05-DEVSECOPS-APRENDIZAJE.md): qué es cada control, SAST vs SCA vs DAST vs IAST, herramientas.
- [Qué hace cada etapa y en qué orden](https://github.com/edzamo/ws-devops/blob/main/05-devsecops-microservicios/devsecops-pipeline/docs/02-ETAPAS.md), con los hallazgos reales de la ejecución.
- [Arquitectura del pipeline](https://github.com/edzamo/ws-devops/blob/main/05-devsecops-microservicios/devsecops-pipeline/docs/01-ARQUITECTURA.md): capas, cómo viajan los secretos, Bash vs Python.
- [Gobernanza y nube](https://github.com/edzamo/ws-devops/blob/main/05-devsecops-microservicios/devsecops-pipeline/docs/04-GOBERNANZA-Y-NUBE.md): aprobaciones, ramas → ambientes, equivalencias AWS y Azure.
- [Plantillas de pipeline](https://github.com/edzamo/ws-devops/blob/main/05-devsecops-microservicios/devsecops-pipeline/docs/06-PLANTILLAS-DE-PIPELINE.md): Azure `extends`, reusable workflows, Jenkins Shared Library.

**Medir si mejoras (DORA):** frecuencia de despliegue · tiempo de entrega · tasa de fallos · tiempo de recuperación.

**Marcos de referencia (🔎 versión vigente):** OWASP DevSecOps Guideline · CIS Benchmarks · NIST SSDF · Twelve-Factor App.

## 4a · Ramas, ambientes, flags y observabilidad
- Estrategia de ramas (Git Flow vs. trunk-based), camino a producción, feature flags y rollback: [`entrega-y-ramas.md`](entrega-y-ramas.md).
- Logs, métricas, trazas y SLI/SLO: [`observabilidad.md`](observabilidad.md).
- Secretos y datos personales: [`seguridad-de-apis.md`](../../03-arquitectura/04-integracion/seguridad-de-apis.md).

## 4b · Cuando algo se cae
Respuesta a incidentes, runbooks, SLO y postmortem sin culpa: [`incidentes-y-postmortem.md`](incidentes-y-postmortem.md).

## 5 · Qué debe dominar cada nivel

| 🟢 Junior | 🟡 Mid | 🔴 Senior / arquitecto |
|---|---|---|
| Dockerfile y Compose; imagen vs contenedor | Pipeline con pruebas y artefacto inmutable; manifiestos y Helm; secretos fuera del código | **Estrategia de entrega** (ramas, ambientes, promoción, rollback), modelo de seguridad del pipeline y gobierno entre equipos |

**Entrevista — «¿Cómo aseguras un pipeline?»:** 🟢 "Corro pruebas y un escáner" → 🟡 "SAST, SCA y secretos en cada PR, imagen firmada, el mismo artefacto a todos los ambientes" → 🔴 "…y defino qué rompe el build según el riesgo, cómo se gestionan las excepciones y qué se mide para saber si mejora".

## 6 · Cómo se organiza
| Qué | Dónde |
|---|---|
| Conceptos (esta página) | `software-engineering/devops/` |
| Ejercicios, scripts, manifiestos, pipelines | [`ws-devops`](https://github.com/edzamo/ws-devops) |

Los apuntes largos que hoy están en otro repo (Docker ×3, Terraform ×1, CI/CD ×3) se **resumen en estas cápsulas**; los detalles viven en `ws-devops`.

Relacionado: [`cloud/azure/`](../cloud/azure/README.md) · [`integracion/`](../../03-arquitectura/04-integracion/README.md) · [`microservices-patterns/`](../../03-arquitectura/03-patrones-distribuidos/README.md).
