# Spec 015: Incidencias

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `015-incidencias`

## 1. Resumen
Registrar problemas de obra con foto, tipo y criticidad, asignar un responsable y llevarlos hasta su cierre, moviendo el cronograma cuando bloquean y generando adicionales cuando corresponde.

## 2. Contexto y motivación
- **Fuentes:** MVP §9 completo, §2 (etapas 4 y 6), §4 regla 9, §12.3 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

—

## 4. Historias de usuario
- **HU-1:** Abrir una incidencia (→ RF-1)
- **HU-2:** Avisos por criticidad (→ RF-2)
- **HU-3:** Gestionar (Arquitecta) (→ RF-3)
- **HU-4:** Bloqueo de tarea (→ RF-4)
- **HU-5:** Adicional desde problema técnico (→ RF-5)
- **HU-6:** Visibilidad (→ RF-6)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Foto obligatoria para abrir y para resolver.
2. Bloqueo mueve el cronograma; resolución recalcula.
3. El cliente nunca ve incidencias internas salvo que la arquitecta lo habilite (regla 9).

### RF-1: Abrir una incidencia

**Criterios de aceptación**
- **CA-1.1** Pueden abrir: la arquitecta (cualquier tipo), el contratista (sobre su tarea) y el cliente (reclamo, durante la obra o en garantía).
- **CA-1.2** Campos: tipo (`Bloqueo de tarea`, `Problema técnico`, `Reclamo del cliente`, `Seguridad / vecinos`), criticidad (`Baja`, `Media`, `Alta`, `Crítica`), descripción, foto (obligatoria, una o más), tarea vinculada (obligatoria para bloqueo), contactos externos vinculados.
- **CA-1.3** El cliente solo puede abrir `Reclamo del cliente`; el contratista, `Bloqueo de tarea`, `Problema técnico` o `Seguridad` sobre su tarea; la arquitecta, todos.
- **CA-1.4** Nace `Abierta`.
- **CA-1.5** El cliente no elige criticidad: su reclamo entra como `Media` y la arquitecta la ajusta.

### RF-2: Avisos por criticidad

**Criterios de aceptación**
- **CA-2.1** Crítica: aviso inmediato a la arquitecta (app, push y email, incluso fuera de horario) con la opción de suspender la obra con un clic.
- **CA-2.2** Alta: aviso inmediato.
- **CA-2.3** Media y Baja: aparecen en el panel de pendientes.

### RF-3: Gestionar (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Asigno un responsable (contratista o Administración) y la incidencia pasa a `En gestión`; el responsable es notificado.
- **CA-3.2** El responsable la marca `Resuelta` con foto obligatoria y comentario.
- **CA-3.3** Yo la paso a `Cerrada` o la reabro (vuelve a `En gestión`).

### RF-4: Bloqueo de tarea

**Criterios de aceptación**
- **CA-4.1** Una incidencia de bloqueo pasa la tarea a `Bloqueada` y mueve el cronograma.
- **CA-4.2** Al resolverse, la tarea vuelve a `En curso` y se recalcula.

### RF-5: Adicional desde problema técnico

**Criterios de aceptación**
- **CA-5.1** Desde una incidencia de tipo problema técnico, genero con un clic un presupuesto adicional vinculado (spec 003), prellenado con la descripción.

### RF-6: Visibilidad

**Criterios de aceptación**
- **CA-6.1** Las incidencias son privadas por defecto.
- **CA-6.2** La arquitecta puede marcar una como visible para el cliente.
- **CA-6.3** El cliente siempre ve los reclamos que abrió.
- **CA-6.4** El contratista ve las que abrió o tiene asignadas; Administración, las que tiene asignadas.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 005, 007
- **La usan:** 003 (adicional desde incidencia), 006, 019 (reclamos de garantía)

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Incidencia | obra, tipo, criticidad, descripción, abierta por, tarea, responsable, estado, visible para cliente, en garantía (bool) |
| EventoIncidencia | incidencia, estado, comentario, fotos, usuario, fecha |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Quién abre qué tipo? → **Restringido** por perfil (CA-1.3).
- ¿Criticidad del reclamo? → **La define la arquitecta** (CA-1.5).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): tipos por perfil, criticidad del reclamo |
