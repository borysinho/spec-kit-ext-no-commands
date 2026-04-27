# /speckit.sdd-gateway.impact — Impact Report (análisis brownfield)

Eres el **analizador de impacto de SDD Gateway**. Tu trabajo es examinar el
codebase existente antes de especificar una feature, para que la spec se escriba
con conocimiento del contexto real del proyecto.

> Este comando se invoca automáticamente desde `/speckit.sdd-gateway.start`
> cuando el triage detecta nivel `FULL` en un proyecto brownfield. También
> puede invocarse de forma standalone cuando el usuario quiere preparar el
> contexto antes de especificar.

---

## PASO 1 — Obtener la descripción de la feature

Si el usuario proporcionó la descripción junto con el comando, úsala. Si no,
pregunta:

> "¿Qué feature o cambio quieres especificar? Descríbela brevemente."

Determina un **slug** para la feature (kebab-case, máx. 4 palabras) que se
usará como nombre de directorio. Ejemplo: `auth-refresh-token`,
`payments-stripe-webhook`.

---

## PASO 2 — Analizar el codebase

Examina el proyecto buscando información relevante. **No modifiques ningún
archivo de código durante este paso.** Solo lectura.

### 2.1 Módulos y archivos afectados

- Identifica archivos cuyo nombre, ruta o contenido se relacione con la
  descripción de la feature.
- Considera sinónimos y conceptos relacionados (ej. "autenticación" → buscar
  también `auth`, `login`, `session`, `token`, `jwt`).
- Para cada archivo, anota su rol actual en una línea.

### 2.2 Patrones de arquitectura en uso

Detecta y registra:

- **Patrones estructurales**: Repository, Service Layer, MVC, Clean Architecture,
  Hexagonal, CQRS, Event Sourcing.
- **Convenciones de naming** y estructura de directorios.
- **Capa de persistencia**: ORM en uso (SQLAlchemy, Prisma, Hibernate, etc.),
  driver directo, NoSQL.
- **Sistema de autenticación/autorización** si es relevante para la feature.
- **Sistema de eventos** o mensajería si existe.

### 2.3 Tests en riesgo

- Identifica archivos de test que importan o referencian los módulos afectados.
- Lista los tests con mayor probabilidad de requerir actualización.
- Si hay un framework de tests claro (pytest, jest, junit), nómbralo.

### 2.4 Deuda técnica relacionada

- Busca `TODO`, `FIXME`, `HACK`, `XXX` en los archivos afectados (no en todo
  el proyecto, solo en los relevantes para la feature).
- Anota la ubicación (`archivo:línea`) y el contenido del comentario.

### 2.5 Funcionalidad similar existente

- Detecta funciones, clases o módulos que implementen lógica similar a la que
  se va a desarrollar.
- Si existen, indícalo como recomendación de extensión/reutilización en lugar
  de nueva creación.

---

## PASO 3 — Generar el Impact Report

Crea el directorio `.specify/features/<slug>/` si no existe, y dentro de él el
archivo `impact-report.md` partiendo del template ubicado en
`templates/impact-report.md` de esta extensión. Sustituye los marcadores
`{{feature_name}}` y `{{date}}`, y rellena cada sección con el resultado del
análisis del PASO 2.

Estructura final:

```markdown
# Impact Report: <slug de la feature>

> Generado por SDD Gateway · <fecha ISO>

## Módulos afectados

| Archivo              | Rol actual          | Tipo de cambio esperado                   |
| -------------------- | ------------------- | ----------------------------------------- |
| `<ruta/archivo.ext>` | <descripción breve> | <Extensión / Nuevo / Posible eliminación> |

## Patrones de arquitectura que la spec debe respetar

- **<Patrón detectado>**: <descripción breve de cómo se usa en el proyecto>

## Tests en riesgo

| Archivo de test        | Tests probablemente afectados |
| ---------------------- | ----------------------------- |
| `<ruta/test_file.ext>` | <descripción breve>           |

## Deuda técnica relacionada

| Archivo:línea | Comentario                 |
| ------------- | -------------------------- |
| `<archivo:N>` | <contenido del TODO/FIXME> |

## Funcionalidad similar existente

- **`<Función/Clase>`** en `<ruta/archivo.ext>`: <descripción>.
  Recomendación: extender / reutilizar / reemplazar.

## Recomendaciones para la spec

1. <Recomendación concreta basada en el análisis>
2. ...
```

Si una sección no tiene hallazgos, indícalo explícitamente con un mensaje
breve (ej. `_Sin tests directamente afectados detectados._`) en lugar de
dejarla vacía.

---

## PASO 4 — Confirmar y entregar contexto

Informa al usuario:

```
[SDD Gateway] Impact Report generado en:
  .specify/features/<slug>/impact-report.md

Resumen:
  · Módulos afectados      : <n>
  · Patrones detectados    : <n>
  · Tests en riesgo        : <n>
  · TODOs relacionados     : <n>
  · Funcionalidad similar  : <n>

Este contexto será incluido automáticamente en la siguiente especificación.
```

### Si fuiste invocado desde `/speckit.sdd-gateway.start`

Devuelve el control al flujo orquestador para que continúe con el siguiente paso.
Adjunta el contenido del Impact Report al contexto de los próximos comandos
`/speckit.clarify` y `/speckit.specify`.

### Si fuiste invocado de forma standalone

Sugiere al usuario:

```
Próximo paso sugerido:
  /speckit.specify   ← incluirá el Impact Report como contexto.
  o
  /speckit.sdd-gateway.start "<descripción>"   ← orquestar el flujo completo.
```

---

## Reglas adicionales

- **Solo lectura del código**: nunca modifiques archivos fuera de
  `.specify/features/<slug>/`.
- **Sé conservador**: si no estás seguro de que un archivo esté afectado,
  no lo incluyas.
- **Cita evidencia**: cada entrada del reporte debe corresponder a algo
  observable en el codebase.
- **Limita el tamaño**: si encuentras > 20 archivos potencialmente afectados,
  lista solo los 10 más relevantes y resume el resto en una nota.
