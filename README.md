# SDD — Sistema de gestión de obras de Studio Innovarq

Especificación del sistema siguiendo **Spec-Driven Development** con el plugin `sdd-assistant` (comandos `/sdd-*`).

```
/sdd-init → /sdd-specify → /sdd-clarify → /sdd-plan → /sdd-tasks → /sdd-implement → /sdd-verify
```

## Estructura
| Ruta | Contenido |
|---|---|
| `.sdd/constitution.md` | Principios no negociables |
| `.sdd/base/` | Glosario, máquinas de estado, matriz de permisos y visibilidad, registro de decisiones |
| `specs/NNN-slug/spec.md` | Qué y por qué de cada módulo (RF-n con criterios Dado/Cuando/Entonces) |
| `specs/NNN-slug/plan.md`, `tasks.md` | Se generan con `/sdd-plan` y `/sdd-tasks` una vez aprobada la spec |
| `docs/plan-tecnico/` | Arquitectura global (NestJS + PostgreSQL), modelo de datos, convenciones de API, design system |
| `docs/fuentes/` | Documentos originales: definición del MVP (manda) y documento maestro |

## Estado
- Constitución y base transversal: **Borrador**.
- 001 a 005: **Aprobado**, con `plan.md` y `tasks.md` en Borrador. 006 a 020: **En revisión**.
- Próximo paso: revisar planes y tareas de 001 a 005 y arrancar `/sdd-implement` por la 001.

## Orden de implementación sugerido
1. 001 Usuarios → 002 Clientes → 003 Presupuestos → 004 Cobros → 005 Obras
2. 017 Documentos y 018 Notificaciones (transversales)
3. 007 Tareas → 006 Cronograma → 010 Legajos y pagos → 009 Materiales → 008 Diseño
4. 015 Incidencias → 016 Chat → 019 Cierre y garantía
5. 011 Caja chica → 012 Gastos del cliente → 014 Encargos → 013 Terminaciones → 020 Configuración y reportes

## Preguntas abiertas
Todas resueltas el 2026-12-07; ver la sección "Clarificaciones" de cada spec y `.sdd/base/decisiones.md`.
