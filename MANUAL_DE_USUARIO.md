# Manual de Usuario — SDD Gateway

> Guía práctica para usar `spec-kit-sdd-gateway` en tu día a día.
> Está pensada para que **no necesites recordar comandos `/speckit.*`**:
> con un único comando inicial, Gateway te lleva de la mano por todo el flujo.

---

## Tabla de contenido

1. [¿Para quién es este manual?](#1-para-quién-es-este-manual)
2. [Conceptos previos en 2 minutos](#2-conceptos-previos-en-2-minutos)
3. [Instalación paso a paso](#3-instalación-paso-a-paso)
4. [Tu primer flujo con SDD Gateway](#4-tu-primer-flujo-con-sdd-gateway)
5. [Los tres comandos que necesitas conocer](#5-los-tres-comandos-que-necesitas-conocer)
6. [Cómo interpretar el triage](#6-cómo-interpretar-el-triage)
7. [Cómo responder a Gateway](#7-cómo-responder-a-gateway)
8. [Casos de uso típicos](#8-casos-de-uso-típicos)
9. [Trabajar en codebase existente (brownfield)](#9-trabajar-en-codebase-existente-brownfield)
10. [Monitorear la salud de tus specs](#10-monitorear-la-salud-de-tus-specs)
11. [Preguntas frecuentes (FAQ)](#11-preguntas-frecuentes-faq)
12. [Solución de problemas](#12-solución-de-problemas)
13. [Glosario rápido](#13-glosario-rápido)

---

## 1. ¿Para quién es este manual?

Este manual está dirigido a:

- **Desarrolladores** que quieren aplicar Spec-Driven Development sin tener
  que aprenderse de memoria los comandos de spec-kit.
- **Tech leads** que necesitan que su equipo siga un flujo SDD consistente
  sin imponer ceremonia innecesaria a tareas pequeñas.
- **Equipos en proyectos existentes (brownfield)** que necesitan introducir
  SDD sin reescribir su historia.

**No necesitas** experiencia previa con spec-kit. Sí asumimos que sabes usar
una terminal y trabajar con un agente IA (Copilot, Claude, Cursor, etc.).

---

## 2. Conceptos previos en 2 minutos

- **SDD (Spec-Driven Development)**: trabajas redactando primero la
  especificación de lo que quieres construir; el código se deriva de ahí.
- **spec-kit**: toolkit oficial de GitHub que implementa SDD. Ofrece
  comandos como `/speckit.specify`, `/speckit.plan`, `/speckit.tasks`,
  `/speckit.implement`.
- **SDD Gateway**: extensión que se sienta **encima** de spec-kit y decide
  por ti qué comandos ejecutar y en qué orden, según el tamaño y contexto
  de tu tarea.

> **Idea clave**: tú escribes lo que quieres hacer en lenguaje natural.
> Gateway hace el resto.

---

## 3. Instalación paso a paso

### 3.1 Requisitos previos

| Componente | Versión mínima | Cómo verificar                     |
| ---------- | -------------- | ---------------------------------- |
| Python     | 3.10           | `python3 --version`                |
| spec-kit   | 0.7.0          | `specify --version`                |
| Agente IA  | —              | Copilot, Claude Code, Cursor, etc. |

Si no tienes spec-kit:

```bash
pipx install specify-cli
# o
pip install --user specify-cli
```

### 3.2 Inicializar tu proyecto con spec-kit

Si tu proyecto **aún no usa** spec-kit:

```bash
cd mi-proyecto
specify init . --ai copilot       # cambia copilot por tu agente
```

Esto crea la carpeta `.specify/` y los archivos de configuración del agente.

### 3.3 Instalar SDD Gateway

**Opción A — Local (desarrollo o pruebas):**

```bash
specify extension add --dev /ruta/a/spec-kit-sdd-gateway
```

**Opción B — Desde release publicado:**

```bash
specify extension add sdd-gateway \
  --from https://github.com/sdd-gateway/spec-kit-sdd-gateway/archive/refs/tags/v0.1.0.zip
```

### 3.4 Verificar instalación

```bash
specify extension list
```

Debes ver una línea similar a:

```
sdd-gateway   0.1.0   (3 commands)
```

Y dentro de tu agente IA debe aparecer disponible el comando
`/speckit.sdd-gateway.start`.

---

## 4. Tu primer flujo con SDD Gateway

Vamos a recorrer un ejemplo completo. Imagina que necesitas agregar un
endpoint `GET /health` a tu API.

### Paso 1 — Llamar al gateway

En tu agente IA, escribe:

```
/speckit.sdd-gateway.start "agregar endpoint GET /health que devuelva {status: ok}"
```

### Paso 2 — Leer el triage

Gateway te responde con un cuadro como este:

```
═══════════════════════════════════════════════════
  SDD GATEWAY — Análisis de tarea
═══════════════════════════════════════════════════
  Tarea      : agregar endpoint GET /health
  Nivel      : DIRECT
  Proyecto   : brownfield
  Motivo     : cambio acotado (1 archivo), sin lógica de negocio
───────────────────────────────────────────────────
  Acción sugerida:
    Implementación directa, sin spec.
───────────────────────────────────────────────────
  ¿Continuar? CONTINUAR / LITE / FULL / CANCELAR
═══════════════════════════════════════════════════
```

### Paso 3 — Confirmar o cambiar de nivel

- Escribe `CONTINUAR` para aceptar lo propuesto.
- Escribe `LITE` o `FULL` si quieres forzar más ceremonia.
- Escribe `CANCELAR` para abortar.

### Paso 4 — Dejar que Gateway ejecute

Gateway anunciará cada paso antes de ejecutarlo:

```
[SDD Gateway] Paso 1/1 — Implementación directa
...
[SDD Gateway] Listo. Resumen:
  · Archivos modificados: src/routes/health.py
  · Tests añadidos: tests/test_health.py
```

¡Eso es todo! No tuviste que recordar ningún comando `/speckit.*`.

---

## 5. Los tres comandos que necesitas conocer

| Comando                       | Cuándo usarlo                                               |
| ----------------------------- | ----------------------------------------------------------- |
| `/speckit.sdd-gateway.start`  | **Siempre que empieces una tarea nueva.** Punto de entrada. |
| `/speckit.sdd-gateway.status` | Cuando quieras ver el estado del proyecto y alertas.        |
| `/speckit.sdd-gateway.impact` | Solo si quieres preparar contexto brownfield manualmente.   |

> En la práctica, **el 90 % del tiempo solo usarás `start`**. Los otros dos
> los necesitarás de manera puntual.

### `start` — punto de entrada

```text
/speckit.sdd-gateway.start "<descripción libre de tu tarea>"
```

### `status` — fotografía del proyecto

```text
/speckit.sdd-gateway.status
```

Ejemplo de salida:

```
SDD STATUS — mi-proyecto
────────────────────────────────────────
Features activas: 3
  · auth-refresh-token   FASE: implement   tareas: 7/12
  · user-export-csv      FASE: tasks       tareas: 0/8
  · admin-dashboard-v2   FASE: specify     tareas: —

Alertas:
  ⚠  SPEC_STALE   user-export-csv  (código modificado hace 5 días sin tocar spec)
  ⚠  TASK_STALE   admin-dashboard-v2  (sin progreso desde hace 21 días)

Próximo paso sugerido:
  Resumir admin-dashboard-v2 con /speckit.sdd-gateway.start "continuar
  admin-dashboard-v2" o cancelar la feature.
```

### `impact` — análisis del codebase

```text
/speckit.sdd-gateway.impact "agregar refresh tokens al login"
```

Genera `.specify/features/<slug>/impact-report.md` con módulos afectados,
patrones existentes, tests en riesgo y deuda técnica relacionada.

---

## 6. Cómo interpretar el triage

Gateway clasifica cada tarea en uno de tres niveles:

### `DIRECT` — sin spec

- **Cuándo**: cambios ≤ 2 archivos, sin lógica de negocio, sin contratos
  públicos (rutas, esquemas, eventos).
- **Ejemplos**: typo en un mensaje, ajustar copy, cambiar un timeout,
  endpoint trivial de health.
- **Flujo**: implementación directa, sin generar artefactos en `.specify/`.

### `LITE` — flujo ligero

- **Cuándo**: 3-10 archivos, lógica acotada, sin impacto arquitectural.
- **Ejemplos**: agregar un campo a un formulario, un nuevo endpoint CRUD,
  una validación nueva.
- **Flujo**: `clarify` → `specify` → `tasks` → `implement` (omite `plan`).

### `FULL` — flujo completo

- **Cuándo**: cambios arquitecturales, nuevas integraciones, cambios en
  contratos públicos, features con múltiples actores.
- **Ejemplos**: nuevo módulo de autenticación, integración con servicio
  externo, refactor de una capa entera.
- **Flujo**: `clarify` → `specify` → `plan` → `tasks` → `implement`.
  (Si el proyecto es brownfield, agrega `impact` al inicio.)

---

## 7. Cómo responder a Gateway

Cuando Gateway te muestra un triage, tus respuestas válidas son:

| Respuesta   | Efecto                                                        |
| ----------- | ------------------------------------------------------------- |
| `CONTINUAR` | Acepta el nivel propuesto y ejecuta el flujo correspondiente. |
| `DIRECT`    | Fuerza nivel `DIRECT` (omite todo el flujo SDD).              |
| `LITE`      | Fuerza nivel `LITE`.                                          |
| `FULL`      | Fuerza nivel `FULL`.                                          |
| `CANCELAR`  | Aborta sin ejecutar nada.                                     |

> ✨ **Tip**: si dudas, deja que Gateway elija (`CONTINUAR`). Solo fuerza
> un nivel cuando tengas un motivo concreto (por ejemplo: "esto luce trivial
> pero rompe un contrato público, fuerzo `FULL`").

---

## 8. Casos de uso típicos

### 8.1 Bug fix simple

```text
/speckit.sdd-gateway.start "el botón Guardar del perfil no muestra el spinner"
```

Resultado típico: `DIRECT` → cambio aplicado en 1-2 archivos.

### 8.2 Feature acotada

```text
/speckit.sdd-gateway.start "permitir exportar lista de usuarios a CSV"
```

Resultado típico: `LITE` → genera `spec.md` y `tasks.md`, salta `plan.md`.

### 8.3 Feature arquitectural

```text
/speckit.sdd-gateway.start "implementar sistema de notificaciones push con FCM"
```

Resultado típico: `FULL` → genera `spec.md`, `plan.md`, `tasks.md`. Si es
brownfield, primero genera `impact-report.md`.

### 8.4 Continuar una feature en curso

```text
/speckit.sdd-gateway.start "continuar feature auth-refresh-token"
```

Gateway detecta que la feature ya existe en `.specify/features/` y retoma
desde la fase pendiente.

### 8.5 Revisar antes de empezar la jornada

```text
/speckit.sdd-gateway.status
```

Te dice qué hay en curso y qué necesita atención.

---

## 9. Trabajar en codebase existente (brownfield)

Cuando Gateway detecta que tu proyecto tiene código preexistente
(`src/`, `lib/`, etc. con archivos), activa el modo **brownfield**:

1. Antes de `clarify`, ejecuta `/speckit.sdd-gateway.impact` automáticamente.
2. El Impact Report se guarda en
   `.specify/features/<slug>/impact-report.md`.
3. La spec posterior **se redacta tomando ese reporte como contexto**, lo
   que evita que el agente proponga soluciones que ignoren patrones,
   arquitectura o módulos ya existentes.

### Qué incluye el Impact Report

- Módulos y archivos potencialmente afectados (máx. 10 más relevantes).
- Patrones de arquitectura en uso que la spec debe respetar.
- Tests existentes que podrían verse impactados.
- Deuda técnica relacionada (`TODO`, `FIXME`).
- Funcionalidad similar ya existente (candidatos a reutilizar en lugar
  de duplicar).

### Cuándo invocarlo manualmente

```text
/speckit.sdd-gateway.impact "rediseñar pantalla de checkout"
```

Útil cuando quieres **explorar** el impacto antes de comprometerte a una
feature. No genera spec ni plan.

---

## 10. Monitorear la salud de tus specs

Ejecuta `/speckit.sdd-gateway.status` periódicamente (semanal es buena
cadencia) y revisa las alertas:

| Alerta          | Qué significa                                                        | Acción sugerida                              |
| --------------- | -------------------------------------------------------------------- | -------------------------------------------- |
| `SPEC_STALE`    | El código fue modificado pero la spec no se actualizó.               | Actualizar spec o documentar la divergencia. |
| `SPEC_ORPHAN`   | La spec sigue viva pero el código que describía fue eliminado.       | Archivar o eliminar la feature.              |
| `SPEC_OVERLOAD` | La spec tiene >25 ítems; la calidad de las instrucciones se degrada. | Dividir en sub-features.                     |
| `TASK_STALE`    | Tareas sin progreso por más de 14 días.                              | Cerrar, retomar o reasignar la feature.      |

---

## 11. Preguntas frecuentes (FAQ)

**¿Tengo que usar SDD Gateway para _todo_ lo que haga?**
No. Para tareas obvias y triviales puedes seguir trabajando como siempre.
Pero si tienes la duda de "¿esto necesita spec o no?", `start` resuelve
exactamente esa pregunta por ti.

**¿Qué pasa si no me gusta cómo Gateway redactó la spec?**
Los artefactos generados son archivos Markdown normales en
`.specify/features/<slug>/`. Edítalos a mano y vuelve a ejecutar el
siguiente comando.

**¿Puedo usar Gateway con varios agentes IA?**
Sí. Gateway es agnóstico al agente: solo invoca comandos `speckit.*` que
todos los agentes soportados ejecutan igual.

**¿Reemplaza a `/speckit.specify`, `/speckit.plan`, etc.?**
No. Los **invoca por ti** en el orden correcto. Puedes seguir usándolos
manualmente cuando quieras un control fino.

**¿Funciona offline?**
Las decisiones de Gateway las ejecuta el agente IA, así que necesitas la
misma conectividad que ya requiere tu agente.

**¿Cómo desinstalo Gateway?**

```bash
specify extension remove sdd-gateway
```

Tus artefactos en `.specify/` permanecen intactos y compatibles con
spec-kit estándar.

---

## 12. Solución de problemas

### Tras instalar veo `⚠  Configuration may be required`

Es un mensaje **genérico** de `specify extension add` que aparece tras
instalar cualquier extensión. Te apunta al directorio
`.specify/extensions/sdd-gateway/` por si la extensión hubiera incluido
algún `config-template.yml` que necesitaras copiar y personalizar.

**SDD Gateway no requiere configuración** (no usa APIs externas, ni
tokens, ni variables de entorno). Puedes ignorar el warning con seguridad.

### El comando `/speckit.sdd-gateway.start` no aparece en el agente

1. Verifica que esté instalado: `specify extension list`.
2. Si aparece, regenera los archivos del agente:
   ```bash
   specify init . --ai <agente>
   ```
3. Reinicia el chat del agente (o recarga la ventana de tu editor).

### `specify extension add sdd-gateway` falla con exit code 1

- Si lo instalaste **localmente**, asegúrate de usar `--dev` y la ruta
  absoluta a la carpeta:
  ```bash
  specify extension add --dev /ruta/absoluta/spec-kit-sdd-gateway
  ```
- Si lo instalaste **desde URL**, verifica que la URL apunte a un `.zip`
  válido y que tu spec-kit sea ≥ 0.7.0.

### Error: `Not a spec-kit project (no .specify/ directory)`

`specify extension add` debe ejecutarse **desde la raíz de un proyecto que
ya tenga spec-kit inicializado**, no desde la carpeta de la extensión.

```bash
# ❌ Mal: estás dentro de la carpeta de la extensión
cd /ruta/a/spec-kit-sdd-gateway
specify extension add --dev .

# ✅ Bien: estás dentro del proyecto destino
cd /ruta/a/mi-proyecto          # contiene .specify/
specify extension add --dev /ruta/a/spec-kit-sdd-gateway
```

Si aún no tienes un proyecto destino, créalo:

```bash
mkdir -p /tmp/test-gateway && cd /tmp/test-gateway
specify init . --ai copilot
specify extension add --dev /ruta/a/spec-kit-sdd-gateway
```

### Error: `Validation Error: Command 'speckit.<algo>' must use extension namespace '<id>'`

spec-kit exige que el nombre de cada comando siga el patrón
`speckit.<extension-id>.<comando>`, donde `<extension-id>` debe coincidir
**exacto** con el campo `id` declarado en `extension.yml` (incluyendo guiones).

Por ejemplo, si tu `extension.yml` declara:

```yaml
extension:
  id: "sdd-gateway"
```

Entonces los comandos deben llamarse `speckit.sdd-gateway.start`,
**no** `speckit.sddgateway.start` ni `speckit.sdd_gateway.start`.

Para corregirlo:

1. Renombra los archivos en `commands/` para que el nombre coincida.
2. Actualiza los campos `name` y `file` en `extension.yml`.
3. Reemplaza todas las referencias internas en los `.md` de los comandos.

### El triage clasifica todo como `DIRECT` (o todo como `FULL`)

Tu descripción probablemente es demasiado vaga ("hacer algo en el login")
o demasiado específica ("cambiar este `if`"). Usa frases que mencionen el
**dominio** y el **tipo de cambio**:

- ❌ "arreglar el login"
- ✅ "permitir login con número de teléfono además de email"

### El Impact Report no detecta archivos relevantes

Igual que arriba: incluye nombres de dominio o módulos en tu descripción.
"agregar feature" es genérico; "agregar refresh tokens al sistema de login"
guía mejor el análisis.

### Gateway ejecuta pasos que yo no quiero

Cancela con `CANCELAR` y vuelve a invocar `start` forzando un nivel
distinto (`LITE` o `DIRECT`). Recuerda: el triage es una sugerencia, tú
tienes la última palabra.

---

## 13. Glosario rápido

- **Artefacto**: archivo generado por spec-kit (`spec.md`, `plan.md`,
  `tasks.md`, `impact-report.md`).
- **Brownfield**: proyecto con código preexistente.
- **Feature**: unidad de trabajo con su propia carpeta en
  `.specify/features/<slug>/`.
- **Gateway**: esta extensión (`spec-kit-sdd-gateway`).
- **Greenfield**: proyecto recién iniciado, sin código previo.
- **Impact Report**: análisis del codebase que precede a la spec en modo
  brownfield.
- **Slug**: identificador kebab-case de una feature
  (ej. `auth-refresh-token`).
- **Triage**: clasificación automática del nivel de ceremonia
  (`DIRECT` / `LITE` / `FULL`).

---

## ¿Listo?

Ejecuta tu primer comando ahora:

```text
/speckit.sdd-gateway.start "<lo que quieras hacer hoy>"
```

Y deja que Gateway haga el resto.
