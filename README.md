# SDD Gateway

> Punto de entrada único para Spec-Driven Development.
> Clasifica tareas, elige el flujo correcto y guía al usuario sin que necesite
> conocer los comandos de spec-kit.

`spec-kit-sdd-gateway` es una extensión nativa para
[GitHub spec-kit](https://github.com/github/spec-kit) que actúa como
**orquestador inteligente** del flujo SDD. Resuelve el _momento cero_: la
decisión de cuándo y cómo aplicar SDD en cada tarea concreta del día a día.

---

## ¿Qué resuelve?

Las herramientas existentes del ecosistema spec-kit asumen que el developer
ya sabe qué comando ejecutar y cuándo. SDD Gateway elimina esa fricción:

- **Triage automático**: clasifica cada tarea en `DIRECT`, `LITE` o `FULL`.
- **Routing transparente**: invoca los comandos `speckit.*` correctos según
  el nivel asignado.
- **Visibilidad permanente**: el usuario siempre sabe en qué fase está y qué
  viene después.
- **Soporte brownfield nativo**: genera Impact Reports automáticamente antes
  de especificar features en codebases existentes.
- **Monitoreo de salud**: detecta specs obsoletas, huérfanas o sobrecargadas.

---

## Instalación

### Requisitos previos

- [spec-kit](https://github.com/github/spec-kit) versión `>= 0.7.0`.
- Un agente IA soportado por spec-kit (Copilot, Claude, Cursor, Windsurf,
  Gemini, etc.).
- Proyecto inicializado con `specify init`.

### Instalación local (desarrollo)

```bash
# Desde el directorio que contiene spec-kit-sdd-gateway/
specify extension add --dev ./spec-kit-sdd-gateway
```

### Instalación desde release

```bash
specify extension add sdd-gateway \
  --from https://github.com/sdd-gateway/spec-kit-sdd-gateway/archive/refs/tags/v0.1.0.zip
```

### Verificación

```bash
specify extension list
# Debe mostrar: sdd-gateway  0.1.0
```

---

## Comandos

| Comando                      | Propósito                                                                |
| ---------------------------- | ------------------------------------------------------------------------ |
| `/speckit.sdd-gateway.start`  | Punto de entrada único. Triage + ejecución del flujo SDD adecuado.       |
| `/speckit.sdd-gateway.status` | Estado del proyecto: features activas, fase en curso, alertas de salud.  |
| `/speckit.sdd-gateway.impact` | Impact Report (análisis de codebase) previo a especificar en brownfield. |

### `/speckit.sdd-gateway.start`

Punto de entrada principal. Funciona así:

1. Describes tu tarea en lenguaje natural.
2. Gateway clasifica la tarea (`DIRECT` / `LITE` / `FULL`) y detecta si el
   proyecto es greenfield o brownfield.
3. Te muestra el flujo que va a ejecutar y pide confirmación.
4. Ejecuta cada paso anunciándolo, invocando los comandos `speckit.*`
   correctos en orden.
5. Te muestra un resumen final con los artefactos generados.

**Mapeo de niveles a flujos:**

| Nivel             | Flujo                                                                        |
| ----------------- | ---------------------------------------------------------------------------- |
| `DIRECT`          | Sin spec-kit. Cambio acotado aplicado directamente.                          |
| `LITE`            | `clarify` → `specify` → `tasks` → `implement`                                |
| `FULL` greenfield | `clarify` → `specify` → `plan` → `tasks` → `implement`                       |
| `FULL` brownfield | `sdd-gateway.impact` → `clarify` → `specify` → `plan` → `tasks` → `implement` |

### `/speckit.sdd-gateway.status`

Muestra un reporte conciso del estado actual:

- Features activas y su fase (Especificación / Planificación / Implementación).
- Progreso de tareas por feature.
- Alertas de salud:
  - `SPEC_STALE`: código modificado sin actualización de spec.
  - `SPEC_ORPHAN`: spec activa cuyo código fue eliminado.
  - `SPEC_OVERLOAD`: spec con más de 25 ítems (degrada calidad de instrucciones).
  - `TASK_STALE`: tareas sin progreso por más de 14 días.
- Próximo paso sugerido.

### `/speckit.sdd-gateway.impact`

Genera un Impact Report en `.specify/features/<slug>/impact-report.md`. Analiza:

- Módulos y archivos potencialmente afectados.
- Patrones de arquitectura en uso que la spec debe respetar.
- Tests en riesgo.
- Deuda técnica relacionada (`TODO`, `FIXME`).
- Funcionalidad similar ya existente (candidatos a reutilización).

Se invoca automáticamente desde `/speckit.sdd-gateway.start` cuando el triage
detecta `FULL` + brownfield, o de forma standalone para preparar contexto.

---

## Ejemplo end-to-end (proyecto brownfield)

```text
Usuario:
  /speckit.sdd-gateway.start "necesito agregar refresh tokens al login"

SDD Gateway:
  ═══════════════════════════════════════════════════
    SDD GATEWAY — Análisis de tarea
  ═══════════════════════════════════════════════════
    Tarea      : agregar refresh tokens al login
    Nivel      : FULL
    Proyecto   : brownfield
    Motivo     : afecta autenticación (contrato público); proyecto tiene
                 código existente en src/auth/
  ───────────────────────────────────────────────────
    Flujo que se ejecutará:
      [1] /speckit.sdd-gateway.impact — analizar codebase
      [2] /speckit.clarify           — preguntas de clarificación
      [3] /speckit.specify           — especificación
      [4] /speckit.plan              — plan técnico
      [5] /speckit.tasks             — desglose de tareas
      [6] /speckit.implement         — implementación
  ───────────────────────────────────────────────────
    ¿Continuar con este flujo? CONTINUAR / LITE / FULL / DIRECT / CANCELAR
  ═══════════════════════════════════════════════════

Usuario:
  CONTINUAR

SDD Gateway:
  [SDD Gateway] Paso 1/6 — Ejecutando /speckit.sdd-gateway.impact ...
  ...
  [SDD Gateway] Impact Report generado en:
    .specify/features/auth-refresh-token/impact-report.md
  ...
  [SDD Gateway] Paso 2/6 — Ejecutando /speckit.clarify ...
  ...
```

El usuario nunca tuvo que recordar los nombres de los comandos `/speckit.*`.

---

## Estructura de la extensión

```
spec-kit-sdd-gateway/
├── extension.yml                                ← manifiesto oficial
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── commands/
│   ├── speckit.sdd-gateway.start.md
│   ├── speckit.sdd-gateway.status.md
│   └── speckit.sdd-gateway.impact.md
└── templates/
    └── impact-report.md
```

---

## Compatibilidad

- ✅ Compatible con todos los agentes IA soportados por spec-kit.
- ✅ Los artefactos generados (`spec.md`, `plan.md`, `tasks.md`,
  `impact-report.md`) son 100 % compatibles con spec-kit estándar.
- ✅ Se puede desinstalar en cualquier momento sin pérdida de artefactos.
- ✅ Convive con extensiones de comunidad (TinySpec, Brownfield Bootstrap,
  Fleet Orchestrator, Project Health Check, etc.).

---

## Troubleshooting

### El comando `/speckit.sdd-gateway.start` no aparece en el agente

Verifica que la extensión esté instalada:

```bash
specify extension list
```

Si aparece pero el comando no se carga, regenera los archivos del agente:

```bash
specify init . --ai <agente>   # mismo agente que usaste originalmente
```

### El triage asignó un nivel que no me convence

Durante el PASO 3 puedes responder con `LITE`, `FULL` o `DIRECT` (en lugar de
`CONTINUAR`) para forzar un nivel distinto. Gateway respetará tu elección y
ajustará el flujo en consecuencia.

### El Impact Report no detectó archivos relevantes

Verifica que tu descripción incluya nombres concretos de dominios o módulos
del proyecto. Frases como "agregar feature" son demasiado genéricas; descripciones
como "agregar refresh tokens al sistema de login" guían mejor el análisis.

---

## Contribuir

Esta extensión sigue el
[Extension Publishing Guide](https://github.com/github/spec-kit/blob/main/extensions/EXTENSION-PUBLISHING-GUIDE.md)
de spec-kit. Las contribuciones son bienvenidas vía pull request.

## Licencia

[MIT](LICENSE)
