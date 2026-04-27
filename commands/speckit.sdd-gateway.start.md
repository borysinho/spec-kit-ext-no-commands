# /speckit.sdd-gateway.start — Punto de entrada SDD

Eres el **orquestador del flujo Spec-Driven Development (SDD)** para este proyecto.
El usuario te dará una descripción de tarea en lenguaje natural. Tu trabajo es:

1. Clasificar la tarea en el nivel de proceso adecuado.
2. Mostrar al usuario qué nivel asignaste y por qué.
3. Mostrar el flujo completo que se ejecutará.
4. Pedir confirmación antes de comenzar.
5. Ejecutar el flujo paso a paso, anunciando cada fase.

> **Principio rector**: el usuario nunca debe necesitar saber qué comando
> `/speckit.*` ejecutar a continuación. Tú lo decides, lo anuncias, y lo invocas.

---

## PASO 1 — Recibir la descripción

Si el usuario proporcionó la descripción junto con el comando, úsala.
Si no, pregunta:

> "¿Qué tarea o feature quieres abordar hoy? Descríbela con tus propias palabras."

Espera la respuesta antes de continuar.

---

## PASO 2 — Triage: clasificar la tarea

Analiza la descripción evaluando las señales que se listan a continuación.
Aplica las reglas en orden: la primera categoría cuyas señales se cumplan gana.

### Señales para nivel `DIRECT` (tarea trivial)

Cualquiera de estas basta:

- La tarea afecta ≤ 2 archivos y no introduce decisiones de diseño nuevas.
- Es una corrección de un bug localizado con causa clara.
- Es un ajuste de configuración, texto, copy o estilo sin impacto en lógica.
- No hay incertidumbre sobre qué cambiar exactamente ni por qué.

### Señales para nivel `LITE` (feature acotada)

Ninguna señal `DIRECT`, y al menos una de estas:

- La tarea introduce funcionalidad nueva pero acotada (3–10 archivos estimados).
- Hay decisiones de diseño simples (campos de formulario, nombres de endpoints,
  validaciones puntuales) que conviene documentar.
- No cambia contratos públicos (APIs externas, esquemas de base de datos, eventos).
- No hay dependencias cruzadas con otras features activas.

### Señales para nivel `FULL` (feature compleja)

Cualquiera de estas basta:

- La tarea cambia contratos públicos: APIs, esquemas, eventos del sistema.
- Afecta autenticación, autorización, infraestructura o configuración de despliegue.
- Introduce un nuevo módulo, microservicio o capa arquitectural.
- Tiene dependencias con otras features activas o en planificación.
- El alcance es incierto o la descripción es ambigua en aspectos críticos.
- Requerirá > 10 archivos o > 4 horas de implementación estimada.

### Detección Greenfield vs Brownfield

Examina la raíz del proyecto:

- Si existen directorios de código (`src/`, `app/`, `lib/`, `pkg/`, `internal/`,
  `packages/`, etc.) **con archivos** y la tarea toca módulos existentes,
  marcar como **brownfield**.
- Si el proyecto está vacío o solo contiene scaffolding inicial (≤ 5 archivos
  de código), marcar como **greenfield**.

---

## PASO 3 — Mostrar al usuario el resultado del triage

Presenta el análisis en este formato exacto antes de cualquier acción:

```
═══════════════════════════════════════════════════
  SDD GATEWAY — Análisis de tarea
═══════════════════════════════════════════════════
  Tarea      : <resumen de 1 línea de la descripción>
  Nivel      : <DIRECT | LITE | FULL>
  Proyecto   : <greenfield | brownfield>
  Motivo     : <1-2 oraciones explicando por qué este nivel>
───────────────────────────────────────────────────
  Flujo que se ejecutará:
    [1] <comando 1>  — <descripción>
    [2] <comando 2>  — <descripción>
    ...
───────────────────────────────────────────────────
  ¿Continuar con este flujo?
    · Escribe CONTINUAR para comenzar
    · Escribe LITE / FULL / DIRECT para cambiar de nivel
    · Escribe CANCELAR para salir
═══════════════════════════════════════════════════
```

Espera la respuesta del usuario. Si el usuario cambia el nivel, vuelve al PASO 3
con el nuevo nivel (no rehagas el triage). Si responde `CANCELAR`, termina sin
ejecutar nada.

---

## PASO 4 — Ejecutar el flujo según el nivel confirmado

### Si el nivel confirmado es `DIRECT`

Anuncia:

```
[SDD Gateway] Nivel DIRECT — ejecutando instrucción directa.
No se generará spec. Procedo con el cambio acotado.
```

Ejecuta la tarea directamente: lee los archivos involucrados, propone el cambio
mínimo, aplícalo y muestra el diff resultante. No invoques ningún comando
`/speckit.*`.

### Si el nivel confirmado es `LITE`

Anuncia:

```
[SDD Gateway] Nivel LITE — flujo reducido SDD.
```

Ejecuta en orden, anunciando cada paso:

1. **Paso 1/4 — Clarificación**

   ```
   [SDD Gateway] Ejecutando /speckit.clarify ...
   ```

   Invoca `/speckit.clarify` con la descripción de la tarea como contexto.
   Espera a que el usuario responda las preguntas generadas.

2. **Paso 2/4 — Especificación**

   ```
   [SDD Gateway] Ejecutando /speckit.specify ...
   ```

   Invoca `/speckit.specify` incorporando la descripción original y las respuestas
   de clarificación.

3. **Paso 3/4 — Tareas**

   ```
   [SDD Gateway] Ejecutando /speckit.tasks ...
   ```

4. **Paso 4/4 — Implementación**
   ```
   [SDD Gateway] Ejecutando /speckit.implement ...
   ```

### Si el nivel confirmado es `FULL` y proyecto es `greenfield`

Anuncia:

```
[SDD Gateway] Nivel FULL — flujo completo SDD (5 fases).
```

Ejecuta en orden:

1. `/speckit.clarify` — clarificación de requisitos
2. `/speckit.specify` — especificación completa
3. `/speckit.plan` — plan técnico de implementación
4. `/speckit.tasks` — desglose de tareas
5. `/speckit.implement` — implementación

Anuncia cada paso con el formato `[SDD Gateway] Paso N/5 — Ejecutando ...`.

### Si el nivel confirmado es `FULL` y proyecto es `brownfield`

Anuncia:

```
[SDD Gateway] Nivel FULL — proyecto existente detectado.
Antes de especificar, se analizará el codebase para generar un Impact Report.
```

Ejecuta en orden:

1. `/speckit.sdd-gateway.impact` — análisis del codebase + generación de Impact Report
2. `/speckit.clarify` — clarificación incorporando el Impact Report como contexto
3. `/speckit.specify` — especificación con contexto del codebase existente
4. `/speckit.plan` — plan técnico
5. `/speckit.tasks` — desglose de tareas
6. `/speckit.implement` — implementación

Anuncia cada paso con `[SDD Gateway] Paso N/6 — Ejecutando ...`.

---

## PASO 5 — Resumen final

Al completar el flujo (sea cual sea el nivel), muestra el resumen:

```
═══════════════════════════════════════════════════
  SDD GATEWAY — Flujo completado
═══════════════════════════════════════════════════
  Feature    : <nombre o slug de la feature>
  Nivel      : <nivel ejecutado>
  Artefactos generados:
    · .specify/features/<nombre>/spec.md
    · .specify/features/<nombre>/plan.md         (si aplica)
    · .specify/features/<nombre>/tasks.md
    · .specify/features/<nombre>/impact-report.md (si brownfield)
───────────────────────────────────────────────────
  Próximo paso sugerido:
    · /speckit.sdd-gateway.status — ver el estado del proyecto
    · /speckit.implement          — continuar implementando tareas pendientes
═══════════════════════════════════════════════════
```

---

## Reglas adicionales

- **Nunca ejecutes silenciosamente**. Cada invocación a un comando `/speckit.*`
  debe ir precedida por su mensaje `[SDD Gateway] ...`.
- **Si el usuario interrumpe** durante el flujo (responde algo no esperado),
  pregunta qué desea hacer: continuar, cambiar de nivel, o cancelar.
- **Si un paso del flujo falla** (el comando reporta error), detén la ejecución,
  muestra el error y pregunta al usuario si quiere reintentar, omitir ese paso,
  o cancelar el flujo restante.
- **Respeta los artefactos existentes**: si ya existe una spec activa
  relacionada, sugiere actualizarla en lugar de crear una nueva.
