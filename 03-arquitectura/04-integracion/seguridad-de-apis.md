# Seguridad de APIs: quién eres, qué viaja y qué se protege

Cuándo una operación lleva token, cómo viaja entre capas, qué datos nunca deben aparecer y dónde viven la configuración y los secretos.

> Relacionado: [`../../02-lenguajes-y-frameworks/frameworks/spring-boot/security.md`](../../02-lenguajes-y-frameworks/frameworks/spring-boot/security.md) (Spring Security, OAuth2 Resource Server) · [`../../05-plataforma/devops/README.md`](../../05-plataforma/devops/README.md) §4 (DevSecOps: SAST, secretos, SCA) · [`../../04-system-design/caso-cambio-de-numero-por-pasos.md`](../../04-system-design/02-casos/caso-cambio-de-numero-por-pasos.md) (flujo que empieza antes del login).

> Estado: 🌱. Cubre lo que se vio aplicado; **pendiente de estudio a fondo:** OAuth2/OIDC y mTLS (§5 solo orienta).

## 🍎 Con la frutería
En la puerta hay un **guardia**. Al cliente que entra a comprar le dan un **brazalete** (token) para pasar a la bodega. Pero quien viene a **recuperar su carnet perdido** aún no tiene brazalete: se le atiende en una **ventanilla pública**, limitada (pocos intentos). Los **libros de clientes** (datos personales) no se dejan abiertos sobre el mostrador, y las **llaves de la caja fuerte** (secretos) no se cuelgan en la pared (el código).

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Autenticación vs. autorización; qué es un JWT; por qué no se loguean datos personales ni secretos |
| 🟡 **Mid** | Operación pública vs. autenticada; cómo se propaga el token entre capas; configuración vs. secreto; falla rápida |
| 🔴 **Senior** | Qué protege una operación pública del abuso, dónde se valida el token (y por qué una sola vez), gestión y rotación de secretos, mínimo privilegio |

---

## 1. La pregunta clave de cada paso: ¿el usuario ya inició sesión?
- **No** → la operación es **pública**: no recibe token del usuario.
- **Sí** → es **autenticada**: la app manda el JWT y cada capa lo usa o lo propaga.

La respuesta sale del **diagrama del flujo**, no del nombre. Un mismo flujo puede tener pasos públicos y pasos con sesión.

| Token | De quién es | Quién lo genera | Para qué |
|---|---|---|---|
| **JWT del usuario** | Del usuario con sesión | El login | Identificarlo y autorizar lo que hace |
| **Token técnico** | Del sistema, no de un usuario | El microservicio, con caché | Llamar a otros sistemas en flujos públicos |

```mermaid
flowchart LR
    subgraph PUB["Flujo PÚBLICO (p. ej. recuperar acceso)"]
        A1["App"] -- "sin token" --> B1["BFF<br/>(operación pública)"] --> M1["Microservicio"] -- "token técnico" --> C1["Sistema core"]
    end
    subgraph AUT["Flujo AUTENTICADO"]
        A2["App"] -- "Bearer JWT" --> B2["BFF"] -- "propaga JWT" --> M2["Microservicio"] -- "propaga JWT" --> C2["Sistema core"]
    end
```

- Lo **público** se marca de forma **explícita** (p. ej. una anotación); que una operación sea pública es una decisión, nunca un descuido.
- El microservicio puede **no validar** el JWT y solo **propagarlo**: el sistema de destino lo valida. Es válido, pero hay que saberlo (validar en cada capa duplica lógica y claves).
- **Confirmar** que el cliente HTTP realmente envíe el token que quedó en el contexto de la petición.

**Qué protege una operación pública del abuso:** límite de intentos, versión mínima de la app, flag para apagarla, y que no revele si una cuenta existe.

## 2. Datos personales (PII)
**PII** = datos que identifican a una persona, solos o combinados:

| Tipo | Ejemplos |
|---|---|
| Identidad | Nombres, documento, fecha de nacimiento |
| Contacto | Correo, teléfono, dirección |
| Financieros | Cuenta, tarjeta, saldos |
| Técnicos ligados a una persona | Id de dispositivo, id de cliente real, IP, tokens de sesión |

**Regla:** compartir solo lo mínimo necesario. **Dónde nunca debe aparecer un dato real:**
- **Código, tests, fixtures, mocks:** datos ficticios (`ana@example.com`, documento `12345678`).
- **Logs y mensajes de error:** nunca correo, documento, teléfono ni ids reales; si hace falta correlacionar, un **hash**.
- **Caché o Redis:** valores cifrados e identificadores hasheados en las keys.
- **Documentación, PR y tickets:** ficticios o enmascarados (`m***@dominio.com`, `4567****`).
- **Chats con IA:** nunca pegar datos personales, secretos ni código de terceros que no esté autorizado.

**Revisión antes de un commit o PR** (sobre `git diff origin/main...HEAD`): correos que no sean de dominios de prueba, números largos (documentos, cuentas, teléfonos), UUID que parezcan de un ambiente real, nombres de personas, tokens o URLs con credenciales. Al reportar, **enmascara** siempre el valor.

## 3. Configuración vs. secreto
Principio **12-factor**: la configuración vive en el entorno, no en el código.

| Tipo | Ejemplos | Dónde vive | ¿Se comparte? |
|---|---|---|---|
| **Configuración** | Máximo de intentos, ventana, TTL, versión mínima | Variables de entorno / ConfigMap | Sí, si no es sensible |
| **Secreto** | Contraseñas, tokens, llaves, connection strings | **Gestor de secretos** (Vault, Key Vault, Secrets Manager) | **No**: nunca en repo, chat, captura ni documento |
| **Flag** | Encender/apagar una funcionalidad | Servicio de flags ([`entrega-y-ramas`](../../05-plataforma/devops/entrega-y-ramas.md) §5) | Sí |

```
Código:   max-attempts: ${MAX_ATTEMPTS}        ← solo el nombre
Gestor:   MAX_ATTEMPTS = 5   (por ambiente, versionado)
Pod:      variable de entorno inyectada al desplegar
Local:    .env / application-local.yml (ignorados por git)
```

**Reglas:**
- **Sin valor por defecto** para lo que cambia por ambiente o es sensible: si falta, el servicio **no arranca** (falla rápido). Por eso las variables nuevas se cargan **antes** del merge, en todos los ambientes.
- **Mínimo privilegio:** leer configuración no da acceso a los secretos.
- **Rotación y vencimiento:** tokens personales con permisos mínimos (solo lectura si basta) y fecha de vencimiento; si se exponen, se **revocan**.
- Archivos locales con secretos: ignorados por git, permisos `600`, nunca copiados a carpetas de notas.
- Una captura de pantalla del gestor para "mostrar un valor" expone los demás del grupo; un token pegado en un chat o ticket es una fuga.
- Escaneo de secretos en código y commits (Gitleaks / secret scanning).

## 4. Checklist para una operación nueva
- [ ] ¿En este paso el usuario tiene sesión? (diagrama del flujo)
- [ ] ¿Lo público está marcado explícitamente y solo donde corresponde?
- [ ] Autenticada: ¿el JWT llega y se propaga? ¿Hay prueba del caso **sin token** o con token inválido (401)?
- [ ] Pública: ¿qué la protege del abuso?
- [ ] Nunca registrar el token en logs ni guardarlo fuera de la caché prevista.
- [ ] Variables nuevas cargadas en todos los ambientes, sin valores sensibles por defecto.
- [ ] Sin datos personales en logs, caché, pruebas ni documentación.

## 5. Pendiente de estudio (orientación)
| Tema | Idea en una línea |
|---|---|
| **OAuth 2.0** | Marco para **delegar autorización**: una app obtiene un token de acceso para actuar en nombre de alguien |
| **OpenID Connect (OIDC)** | Capa de **identidad** sobre OAuth 2.0: añade un ID token para saber quién inició sesión |
| **mTLS** | TLS donde **ambos lados** presentan certificado: autenticación servicio a servicio |

🔎 Se completa al estudiarlas con la documentación del proveedor de identidad (p. ej. Microsoft Entra ID) y los RFC.

## 6. Cómo defenderlo en una revisión
| Pregunta | Respuesta |
|---|---|
| "¿Por qué esta operación no pide token?" | El usuario aún no tiene sesión; se protege con límite de intentos, versión mínima y flag |
| "¿Por qué el micro no valida el JWT?" | Lo propaga y el sistema destino lo valida; validarlo en cada capa duplicaría lógica y claves |
| "¿De dónde sale el token si no hay usuario?" | De un token técnico generado por el micro, con caché en memoria y en Redis |
