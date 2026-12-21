# Code smells: Data Clumps (y su familia)

Un *code smell* es una señal en el código de que **probablemente** hay un problema de diseño. No es un error: compila y funciona, pero cuesta cambiarlo. **Data Clumps** es uno de los más comunes en entidades y DTOs.

> Origen del término: el catálogo de *smells* de **Martin Fowler** (*Refactoring*, con Kent Beck) y es de uso general en la industria. *Clean Code* de Robert C. Martin (cap. 17, "Smells and Heuristics") habla de la misma familia de ideas, pero el nombre "Data Clumps" es de Fowler.
>
> Relacionado: [`../ddd/entities-vs-value-objects.md`](../../03-arquitectura/02-ddd/entities-vs-value-objects.md) (la solución de fondo), [`dry-kiss-yagni.md`](dry-kiss-yagni.md), [`code-review.md`](code-review.md), [`../oop-design/`](../oop-design) (cohesión), [`../solid-principles/`](../solid-principles) (SRP).

## 🍎 Con la frutería
Cada pedido lleva **calle, ciudad, código postal y país** escritos por separado, en la ficha del cliente, en la de la factura y en la de envío. Siempre viajan **juntos**, nunca uno solo. Eso es un **grupo de datos pegados** (*clump*). Lo natural es escribir una sola etiqueta: **"Dirección"**. Si mañana se añade "piso" o "referencia", se cambia en **un** lugar, no en tres fichas ni en diez formularios.

### Qué debes dominar según tu nivel
| Nivel | Debes poder explicar |
|---|---|
| 🟢 **Junior** | Qué es un data clump y reconocerlo: los mismos 3–4 campos que aparecen siempre juntos |
| 🟡 **Mid** | Las 3 refactorizaciones (*Extract Class*, *Introduce Parameter Object*, *Preserve Whole Object*) y cómo mapearlo en JPA con `@Embeddable` |
| 🔴 **Senior** | Cuándo **no** extraer; distinguir Value Object de Entity; impacto en la API, en la BD y en la migración; la relación con *Primitive Obsession* y con los límites de un agregado |

## 1. Cómo reconocerlo
Hay un data clump cuando:
1. **Los mismos campos aparecen juntos en varios lugares**: varias clases, o varios métodos con los mismos 3 o 4 parámetros.
2. **Prueba de la eliminación:** si quitas uno de los campos, los demás **dejan de tener sentido** (¿qué es "ciudad" sin "país"?).
3. **Cambian juntos:** añadir un campo obliga a tocar muchos sitios.

### Ejemplo: antes
```java
@Entity
class Cliente {
    @Id Long id;
    String nombre;
    // — clump 1: dirección —
    String calle;
    String ciudad;
    String codigoPostal;
    String pais;
    // — clump 2: dispositivo —
    String deviceId;
    String deviceModelo;
    String deviceSistemaOperativo;
    String deviceVersionApp;
}

// y los mismos campos viajan por los métodos:
void registrarDispositivo(Long clienteId, String deviceId, String modelo, String so, String version) { ... }
void notificar(String deviceId, String modelo, String so, String version, String mensaje) { ... }
```
Síntomas: la entidad crece sin parar (cohesión baja), las listas de parámetros son largas y la misma validación se copia en cada lugar.

## 2. Las tres refactorizaciones
| Refactorización | Cuándo | Qué hace |
|---|---|---|
| **Extract Class** | El grupo vive como **campos** de una entidad o clase | Crea una clase nueva (`Direccion`, `Dispositivo`) y mueve los campos allí |
| **Introduce Parameter Object** | El grupo viaja como **parámetros** de métodos | Sustituye 4 parámetros por 1 objeto |
| **Preserve Whole Object** | Extraes varios valores de un objeto para pasarlos a otro método | Pasa el objeto entero, no sus pedazos |

### Después
```java
// Value Object: inmutable, igualdad por valor, valida al crearse
@Embeddable
record Direccion(String calle, String ciudad, String codigoPostal, String pais) {
    Direccion {                                   // validación en un solo lugar
        Objects.requireNonNull(pais);
    }
}

@Embeddable
record Dispositivo(String id, String modelo, String sistemaOperativo, String versionApp) {}

@Entity
class Cliente {
    @Id Long id;
    String nombre;
    @Embedded Direccion direccion;
    @Embedded Dispositivo dispositivo;
}

void registrarDispositivo(Long clienteId, Dispositivo dispositivo) { ... }
void notificar(Dispositivo dispositivo, String mensaje) { ... }
```
**Detalles de JPA** (verifica con tu versión): `@Embeddable` sobre un `record` está soportado en Hibernate 6.2 y posteriores; en versiones anteriores se usa una clase con constructor sin argumentos. Con `@Embedded` **las columnas de la tabla siguen siendo las mismas**, así que no hace falta una migración de esquema; si quieres otros nombres, `@AttributeOverride`.

## 3. Por qué conviene (y a quién ayuda)
| Beneficio | Cómo |
|---|---|
| **Cohesión** | `Cliente` deja de saber los detalles de una dirección |
| **Un solo lugar** para validar y para añadir campos | Cambias `Direccion` y todo el sistema se entera |
| **Comportamiento junto a los datos** | `direccion.esInternacional()`, `dispositivo.soportaPush()` (evita *Feature Envy*) |
| **Firmas legibles** | Un parámetro con significado, no cuatro `String` que se pueden **intercambiar por error** sin que el compilador avise |
| **Lenguaje del dominio** | El código habla de "dirección" y "dispositivo", como el negocio |

## 4. Cuándo NO extraer
- **Coincidencia:** dos campos que aparecen juntos hoy pero **no** forman un concepto (`fechaCreacion` y `nombre`).
- **Solo aparece una vez** y no hay lógica: extraer añade una clase sin beneficio (YAGNI, ver [`dry-kiss-yagni.md`](dry-kiss-yagni.md)).
- **Datos de una API externa** que no controlas: mejor mapear en el borde que contaminar el dominio.
- **Limite de agregado:** si el grupo tiene **identidad propia** y ciclo de vida (un `Dispositivo` que se registra, se revoca y se consulta por separado), ya no es un Value Object, es una **Entity** ([`../ddd/entities-vs-value-objects.md`](../../03-arquitectura/02-ddd/entities-vs-value-objects.md)) y probablemente su propia tabla.

Regla práctica: **extrae cuando el grupo tiene un nombre en el negocio** (si no sabes cómo llamarlo, quizá no es un concepto).

## 5. Datos pegados en la API (DTOs y JSON)
El mismo olor aparece en la API: un JSON plano con `calle`, `ciudad`, `pais`…
```json
{ "nombre": "Ana", "direccion": { "calle": "...", "ciudad": "...", "pais": "EC" } }
```
Agrupar en la API es un **cambio de contrato**: se versiona o se acepta ambos formatos un tiempo ([`../integracion/contratos-openapi-asyncapi.md`](../../03-arquitectura/04-integracion/contratos-openapi-asyncapi.md)). Se puede **agrupar primero en el dominio** y dejar el DTO plano hasta que haya ocasión de versionar.

## 6. La familia de smells (para el vocabulario de entrevista)
| Smell | En una frase | Se corrige con |
|---|---|---|
| **Data Clumps** | Mismos datos que viajan juntos | Extract Class / Parameter Object |
| **Primitive Obsession** | `String`/`long` donde hay un concepto (`Email`, `Dinero`, `Iban`) | Value Objects |
| **Long Parameter List** | Métodos con 5+ parámetros | Parameter Object, Preserve Whole Object |
| **Feature Envy** | Un método usa más datos de **otra** clase que de la suya | Move Method |
| **Large Class / God Object** | Una clase que hace de todo | Extract Class (SRP) |
| **Shotgun Surgery** | Un cambio obliga a tocar muchos archivos | Agrupar lo que cambia junto |
| **Divergent Change** | Una clase cambia por motivos distintos | Separar responsabilidades |
| **Message Chains** | `a.getB().getC().getD()` | Ocultar la cadena (ver Law of Demeter en [`object-communication-principles.md`](object-communication-principles.md)) |
| **Duplicated Code** | Mismo código en varios lugares | Extract Method, DRY |

Data Clumps y Primitive Obsession suelen ir de la mano: el clump son varios primitivos que forman un concepto, y su solución es el mismo Value Object.

## 7. Cómo detectarlo en la práctica
- **En la revisión de código:** pregunta "¿estos campos viajan siempre juntos?" y "¿qué pasa si añado uno?" ([`code-review.md`](code-review.md)).
- **Con herramientas:** SonarQube y PMD marcan listas largas de parámetros y clases grandes; el IDE (IntelliJ) ofrece *Extract Parameter Object* e *Introduce Parameter Object* automáticos.
- **Con IA:** pide a la revisión que busque grupos de 3+ campos repetidos en clases y firmas.
- **Con una prueba de refactor segura:** antes de extraer, que haya tests que pasen; el cambio es mecánico y no debe cambiar el comportamiento.

## Checklist
- [ ] ¿Hay grupos de 3+ campos que siempre aparecen juntos?
- [ ] ¿El grupo tiene nombre en el negocio? Si sí, extrae un Value Object (`record` + `@Embeddable`)
- [ ] ¿Tiene identidad y ciclo de vida propio? Entonces es una Entity, no un Value Object
- [ ] Los métodos reciben el objeto, no sus pedazos
- [ ] La validación vive en el constructor del Value Object, una sola vez
- [ ] Si afecta a la API, se versiona el contrato
