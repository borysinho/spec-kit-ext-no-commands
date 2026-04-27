# Changelog

Todos los cambios notables de esta extensión se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/),
y este proyecto se adhiere a [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-04-23

### Añadido

- Comando `/speckit.sdd-gateway.start`: punto de entrada único con triage en
  3 niveles (`DIRECT` / `LITE` / `FULL`) y detección automática de proyecto
  greenfield vs brownfield.
- Comando `/speckit.sdd-gateway.status`: monitor de salud del proyecto SDD con
  detección de alertas `SPEC_STALE`, `SPEC_ORPHAN`, `SPEC_OVERLOAD`, `TASK_STALE`.
- Comando `/speckit.sdd-gateway.impact`: análisis de codebase para proyectos
  brownfield, generación automática de Impact Report previo a la especificación.
- Plantilla `templates/impact-report.md` para nuevos reportes de impacto.
- Manifiesto `extension.yml` conforme al schema oficial de spec-kit (≥ 0.7.0).
