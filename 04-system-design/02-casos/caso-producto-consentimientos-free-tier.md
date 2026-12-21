# Caso de diseño — Producto pequeño en cuentas gratuitas (front + back + Google)

Un producto propio, ya lanzado, hecho por una sola persona: **un front, un back y credenciales de Google** para conectar servicios, todo sobre cuentas gratuitas. Es un caso pequeño a propósito: sirve para practicar a explicar un diseño sencillo, sus límites y cómo crecería.

> Los puntos marcados con 🔎 son supuestos a confirmar con el producto real. Los números son ilustrativos.
> Relacionado: [`01-scale-from-zero-to-millions.md`](../01-escala-y-datos/01-scale-from-zero-to-millions.md) · [`03-api-styles.md`](../01-escala-y-datos/03-api-styles.md)

## 🍎 Con manzanas

Una frutería de barrio con un solo puesto: el **cartel y el mostrador** (front), el **encargado** que atiende (back) y la **libreta** donde anota (datos). Para pedir mercadería al mayorista usas un **carnet de proveedor** (credenciales de Google) que solo tú guardas. No necesitas camión ni bodega: necesitas que el puesto abra a la hora, que el carnet no se pierda y que, si llegan muchos clientes, sepas qué se rompe primero.

| Nivel | Qué se espera explicar |
|---|---|
| 🟢 Junior | Qué hace el front, qué hace el back y dónde se guardan los datos |
| 🟡 Mid | Cómo se autentican los usuarios, dónde viven los secretos y qué pasa si el servicio gratuito se duerme o se llena |
| 🔴 Senior | Los límites de cada plan gratuito, qué se rompe primero con carga, cómo migrar sin reescribir y cómo proteger credenciales y datos personales |

## Arquitectura

```mermaid
flowchart LR
    U[Usuario] --> F[Front web<br/>hosting estático gratuito]
    F -->|HTTPS + token| B[Back API<br/>hosting gratuito]
    B --> D[(Base de datos<br/>plan gratuito) 🔎]
    B -->|credenciales OAuth / cuenta de servicio| G[APIs de Google 🔎]
    U -. inicio de sesión .-> GI[Google Identity 🔎]
    B -. secretos .-> S[Variables de entorno / gestor de secretos]
```

| Pieza | Responsabilidad | Riesgo a vigilar |
|---|---|---|
| Front | Interfaz y validaciones de entrada (p. ej. correo al salir del campo) | Validar solo en el front: el back **siempre** revalida |
| Back | Reglas de negocio, autenticación, acceso a datos y a Google | Plan gratuito que "duerme" (arranque en frío) y límites de CPU/memoria |
| Datos | Persistencia del producto | Cuota de almacenamiento y conexiones; copias de seguridad |
| Credenciales de Google | Conectar servicios externos | Nunca en el repositorio ni en el front; rotación; mínimos permisos (scopes) |

## Decisiones y trade-offs

| Decisión | Por qué | Alternativa y cuándo cambiar |
|---|---|---|
| Cuentas gratuitas | Costo cero y velocidad de lanzamiento | Plan de pago cuando haya SLA, picos o requisitos legales |
| Front y back separados | Desplegar y escalar por separado | Monolito si el equipo es una persona y el tráfico es bajo |
| Secretos fuera del código | Evitar filtraciones | Gestor de secretos del proveedor al crecer |
| Datos personales mínimos | Menos riesgo y menos obligaciones | Cifrado, retención y borrado documentados al escalar |

## Qué se rompe primero y cómo crecer

1. **Arranque en frío** del back gratuito: latencia en la primera petición. Mitigar con *health check* periódico o plan básico.
2. **Cuotas** de la base de datos y de las APIs de Google: medir y poner caché o colas si se acercan al límite.
3. **Un único back**: sin redundancia. Pasar a varias instancias detrás de un balanceador y datos gestionados.
4. **Observabilidad**: logs y alertas básicas antes de tener usuarios, no después.

## Cómo contarlo en una entrevista (2 minutos)

*"Es un producto propio: front y back separados sobre cuentas gratuitas, con credenciales de Google guardadas fuera del código. Elegí lo mínimo para lanzar rápido; sé qué límites tiene (arranque en frío, cuotas) y cómo lo haría crecer: datos gestionados, varias instancias, secretos en un gestor y observabilidad."*

## Por completar con el producto real 🔎

- ¿Qué proveedor aloja el front, el back y la base de datos?
- ¿Qué usa de Google: inicio de sesión, correo, hojas, otra API?
- ¿Cómo se autentican los usuarios y dónde se guardan los secretos?
- ¿Qué datos personales guarda y por cuánto tiempo?
