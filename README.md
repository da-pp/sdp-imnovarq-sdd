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
- Constitución, base y 20 specs: **Borrador**.
- Próximo paso: `/sdd-clarify` sobre 001 a 005 (camino del presupuesto a la obra creada) para cerrar las marcas `[NECESITA ACLARACIÓN]` y aprobarlas.

## Orden de implementación sugerido
1. 001 Usuarios → 002 Clientes → 003 Presupuestos → 004 Cobros → 005 Obras
2. 017 Documentos y 018 Notificaciones (transversales)
3. 007 Tareas → 006 Cronograma → 010 Legajos y pagos → 009 Materiales → 008 Diseño
4. 015 Incidencias → 016 Chat → 019 Cierre y garantía
5. 011 Caja chica → 012 Gastos del cliente → 014 Encargos → 013 Terminaciones → 020 Configuración y reportes

## Preguntas abiertas (consolidado)

- **001-usuarios-acceso-auditoria**: ¿El cliente puede entrar con Google además de email y contraseña?
- **001-usuarios-acceso-auditoria**: ¿Duración del modo soporte: 60 minutos te parece bien?
- **002-clientes-agenda-relevamiento**: ¿Querés sincronizar la agenda con Google Calendar de la arquitecta en el MVP o queda para después?
- **002-clientes-agenda-relevamiento**: ¿Se envía recordatorio automático de cita al cliente?
- **003-catalogo-presupuestos**: ¿Numeración de presupuestos: correlativa global (`PRE-2026-0001`) con sufijo de versión (`v2`)?
- **003-catalogo-presupuestos**: ¿Al aceptar parcialmente, el plan de cuotas se recalcula solo o la arquitecta lo ajusta antes de habilitar el cobro?
- **003-catalogo-presupuestos**: ¿Al aplicar un aumento masivo, actualizamos los borradores abiertos o los dejamos como están?
- **004-cobros-cuotas-recibos**: ¿Se aceptan pagos parciales de una cuota, o solo cuotas completas?
- **004-cobros-cuotas-recibos**: ¿Qué datos bancarios del estudio se muestran (puede haber más de una cuenta, ARS y USD)?
- **005-obras-ficha-checklist**: ¿Las obras sin diseñador existen (por ejemplo, una reforma chica sin renders)?
- **005-obras-ficha-checklist**: Al cancelar, ¿el sistema debe calcular el saldo a favor o en contra del cliente?
- **006-cronograma-gantt**: ¿Una tarea larga puede partirse (por ejemplo, unos días a la mañana y otros día completo)?
- **006-cronograma-gantt**: ¿Los sábados por la mañana cuentan como hábiles para obras (el estudio atiende sábados de 9 a 12)?
- **007-tareas-evidencias**: ¿La arquitecta elige qué fotos ve el cliente, o se publican todas las de una tarea aprobada?
- **007-tareas-evidencias**: ¿Las fotos llevan fecha, hora y ubicación estampadas ya en la web, o solo en la app futura?
- **008-diseno-colaborativo**: ¿El diseño se aprueba completo o por ambiente? (Afecta cuándo se cierra el chat con el diseñador.)
- **008-diseno-colaborativo**: ¿El cliente puede comentar planos en PDF con marcadores o solo imágenes?
- **009-materiales-entregas**: ¿La arquitecta necesita un catálogo de materiales con proveedores habituales en el MVP, o alcanza con texto libre?
- **010-legajos-credencial-pagos-contratistas**: ¿Qué muestra exactamente la página pública del QR (¿DNI parcial? ¿obra?)
- **011-caja-chica**: ¿Quién usa la caja chica en obra además de la arquitecta (¿un contratista de confianza?)?
- **012-gastos-del-cliente**: ¿El umbral es global o configurable por obra?
- **013-terminaciones-catalogo-estudio**: ¿El cliente puede navegar el catálogo libremente o solo ve lo que la arquitecta le ofrece?
- **014-encargos-a-terceros**: ¿Registrar pagos al proveedor del encargo entra en el MVP?
- **015-incidencias**: ¿El cliente elige la criticidad de su reclamo o la define la arquitecta?
- **016-chat**: ¿Los mensajes directos son por obra o globales entre dos personas?
- **017-documentos**: MVP 1: ¿Google Drive o VPS propio? (Afecta costo y la capa de almacenamiento.)
- **019-cierre-garantia**: ¿Puede haber entrega con observaciones menores pendientes (conformidad parcial)?

Más las 3 dudas de `.sdd/base/permisos.md`.

Además, cada spec lista como `[NECESITA ACLARACIÓN]` los comportamientos marcados "(propuesta)" que hay que confirmar.
