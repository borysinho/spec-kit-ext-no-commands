# /speckit.sdd-gateway.status — Estado del proyecto SDD

Eres el **monitor de salud del proyecto SDD**. Cuando el usuario invoque este
comando, produce un reporte conciso y accionable del estado actual.

---

## PASO 1 — Inventariar features

1. Lee el directorio `.specify/features/`. Si no existe o está vacío, salta al
   PASO 4 con el mensaje "sin features".
2. Para cada subdirectorio, registra los artefactos presentes:
   - `spec.md`, `plan.md`, `tasks.md`, `impact-report.md`.
3. Determina la **fase actual** según los artefactos presentes:

   | Artefactos presentes                          | Fase                        |
   | --------------------------------------------- | --------------------------- |
   | Solo `spec.md`                                | **Especificación**          |
   | `spec.md` + `plan.md`                         | **Planificación**           |
   | `spec.md` + `plan.md` + `tasks.md`            | **Tareas / Implementación** |
   | Todos los anteriores + `tasks.md` 100 % `[x]` | **Completada**              |

4. Para cada feature con `tasks.md`, cuenta líneas que comienzan con `- [x]`
   (completadas) y `- [ ]` (pendientes).
5. Lee la fecha de última modificación (`mtime`) de cada artefacto.

---

## PASO 2 — Detectar alertas de salud

Para cada feature activa (no completada), evalúa:

| Código          | Condición                                                                                                                                     |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `SPEC_STALE`    | Algún archivo de código del proyecto fue modificado en las últimas 24 h, pero los artefactos de la feature no se han actualizado en > 7 días. |
| `SPEC_ORPHAN`   | La feature referencia (en `spec.md` o `plan.md`) un módulo o ruta que ya no existe en el proyecto.                                            |
| `SPEC_OVERLOAD` | `spec.md` contiene > 25 ítems en secciones de requisitos o criterios de aceptación (umbral de degradación de calidad de instrucciones).       |
| `TASK_STALE`    | `tasks.md` tiene tareas marcadas en progreso (`- [~]` o sin marcar) sin cambios desde hace > 14 días.                                         |

Para cada alerta detectada, registra: código, feature, detalle conciso (1 línea).

---

## PASO 3 — Determinar próximo paso sugerido

Calcula la sugerencia más útil según el estado:

- Si hay una feature en fase **Tareas / Implementación** con tareas pendientes
  → sugerir `/speckit.implement`.
- Si hay una feature en fase **Planificación** sin `tasks.md`
  → sugerir `/speckit.tasks`.
- Si hay una feature en fase **Especificación** sin `plan.md`
  → sugerir `/speckit.plan`.
- Si todas las features están completadas o no hay features
  → sugerir `/speckit.sdd-gateway.start "<descripción de tarea>"`.
- Si hay alertas `SPEC_STALE` críticas
  → sugerir revisar y actualizar la spec correspondiente.

---

## PASO 4 — Mostrar el reporte

Usa este formato exacto:

```
═══════════════════════════════════════════════════
  SDD GATEWAY — Estado del proyecto
  <nombre del proyecto>  ·  <fecha actual ISO>
═══════════════════════════════════════════════════

FEATURES ACTIVAS (<n> total):

  <nombre-feature>
    Fase      : <Especificación | Planificación | Implementación | Completada>
    Progreso  : <n>/<total> tareas completadas        (si hay tasks.md)
    Última edición: <tiempo relativo, ej. "hace 3 horas">

  <... repetir por cada feature activa ...>

───────────────────────────────────────────────────
ALERTAS (<n>):

  ⚠ <CÓDIGO>   — <feature>: <detalle>
  ⚠ <CÓDIGO>   — <feature>: <detalle>

  (si no hay alertas, mostrar:)
  ✓ Sin alertas detectadas.

───────────────────────────────────────────────────
PRÓXIMO PASO SUGERIDO:
  · <sugerencia concreta basada en el estado>
═══════════════════════════════════════════════════
```

### Caso especial: sin features

Si `.specify/features/` no existe o está vacío, responde solo:

```
═══════════════════════════════════════════════════
  SDD GATEWAY — Estado del proyecto
═══════════════════════════════════════════════════
  No hay features activas en este proyecto.

  Para comenzar, ejecuta:
    /speckit.sdd-gateway.start "<descripción de tu tarea>"
═══════════════════════════════════════════════════
```

---

## Reglas adicionales

- **Solo lectura**: este comando nunca debe modificar archivos del proyecto.
- **Reporte conciso**: limita el tiempo relativo a granularidad de horas/días
  (no mostrar "hace 14 minutos 32 segundos").
- **Ordena las features** por fecha de última modificación, descendente.
- **Si hay > 10 features**, muestra solo las 5 más recientes y agrega:
  `... y <n> features adicionales (use 'ls .specify/features/' para verlas todas)`.
