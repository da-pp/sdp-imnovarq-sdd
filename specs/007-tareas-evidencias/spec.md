# Spec 007: Tareas y evidencias

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `007-tareas-evidencias`

## 1. Resumen
Que cada trabajo de la obra sea una tarea asignada a un contratista que la acepta, la ejecuta y la entrega con fotos, y que solo con la aprobación de la arquitecta se notifique al cliente y quede a pagar.

## 2. Contexto y motivación
- **Fuentes:** MVP §2 (etapas 3 y 4), §3.1, §3.5, §4 (reglas 3, 6, 7, 9), §8.2.3, §13.1 (calificación) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Todo: arma, asigna, aprueba, rechaza, califica, reasigna |
| Contratista | Solo sus tareas: acepta, rechaza, inicia, entrega, corrige |
| Cliente | Avance y galería de fotos aprobadas, sin tareas internas |
| Diseñador | Fotos aprobadas |
| Administración | Tareas aprobadas a pagar (sin fotos) |

## 4. Historias de usuario
- **HU-1:** Armar las tareas desde el presupuesto (Arquitecta) (→ RF-1)
- **HU-2:** Asignar contratista (→ RF-2)
- **HU-3:** Aceptar o rechazar (Contratista) (→ RF-3)
- **HU-4:** Marcar inicio (Contratista) (→ RF-4)
- **HU-5:** Terminar con evidencias (Contratista) (→ RF-5)
- **HU-6:** Revisar (Arquitecta) (→ RF-6)
- **HU-7:** Corregir (Contratista) (→ RF-7)
- **HU-8:** Bloqueo por incidencia (→ RF-8)
- **HU-9:** Reasignar (Arquitecta) (→ RF-9)
- **HU-10:** Galería del cliente (→ RF-10)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Terminar requiere foto y aprobación de la arquitecta; recién ahí se notifica al cliente y queda a pagar (regla 6).
2. No se asignan tareas con ART o seguro vencidos (regla 7).
3. El cliente nunca ve tareas rechazadas, correcciones ni montos de tareas (regla 9).
4. Aceptar exige pedidos de material o "No necesito materiales" (§8.2.3).

### RF-1: Armar las tareas desde el presupuesto (Arquitecta)

**Criterios de aceptación**
- **CA-1.1** Se propone una tarea por rubro y ambiente; puedo unir, dividir, renombrar y agregar tareas.
- **CA-1.2** Cada tarea tiene: título, alcance (ítems del presupuesto vinculados, con cantidad y unidad), rubro, ambiente, monto a pagar al contratista (por defecto el costo de mano de obra de sus ítems, editable), duración y modalidad (spec 006), planos adjuntos.
- **CA-1.3** El monto de la tarea es interno: el cliente nunca lo ve.

### RF-2: Asignar contratista

**Criterios de aceptación**
- **CA-2.1** Al asignar veo los contratistas del gremio con su calificación interna promedio, % de correcciones, días de atraso acumulados y disponibilidad.
- **CA-2.2** No se puede asignar a un contratista con ART o seguro vencidos (regla 7) ni si viola la regla de turnos (spec 006); el sistema indica el motivo.
- **CA-2.3** La tarea pasa a `Asignada` y el contratista recibe notificación (app, push, email).

### RF-3: Aceptar o rechazar (Contratista)

**Criterios de aceptación**
- **CA-3.1** Veo alcance, fechas, turno, monto, dirección, horarios permitidos y planos.
- **CA-3.2** Para **aceptar** debo cargar mis pedidos de materiales con la fecha en que los necesito o marcar "No necesito materiales" (spec 009); sin eso no puedo confirmar.
- **CA-3.3** Para **rechazar** indico motivo; la arquitecta es notificada y reasigna.
- **CA-3.4** Si no respondo en 24 h, recibo un recordatorio y se avisa a la arquitecta.

### RF-4: Marcar inicio (Contratista)

**Criterios de aceptación**
- **CA-4.1** Solo puedo marcar inicio si la obra está `En curso` y los materiales de la tarea fueron entregados.
- **CA-4.2** La tarea pasa a `En curso` y se registra fecha y hora real de inicio.

### RF-5: Terminar con evidencias (Contratista)

**Criterios de aceptación**
- **CA-5.1** Subo una o más fotos (obligatorio al menos una) y un comentario; las fotos se comprimen y la subida es reanudable.
- **CA-5.2** La tarea pasa a `En revisión` y se notifica a la arquitecta.
- **CA-5.3** Cada foto guarda fecha, hora y, si el dispositivo lo permite, ubicación, como datos de la foto (sin dibujarlos encima).

### RF-6: Revisar (Arquitecta)

**Criterios de aceptación**
- **CA-6.1** Veo las fotos con visor y el comentario.
- **CA-6.2** **Aprobar** (con sello animado y deslizar para confirmar): la tarea pasa a `Aprobada`, las fotos aprobadas se publican en la galería del cliente, se notifica al cliente, a Administración ("a pagar") y al contratista.
- **CA-6.3** Al aprobar califico al contratista en calidad, puntualidad y limpieza (1 a 5); la calificación es solo visible para mí.
- **CA-6.4** **Rechazar con comentario**: la tarea pasa a `Con correcciones`, vuelve al contratista; el cliente no ve nada de esto.
- **CA-6.5** Al aprobar elijo qué fotos se publican al cliente (todas vienen tildadas).

### RF-7: Corregir (Contratista)

**Criterios de aceptación**
- **CA-7.1** Veo el comentario, corrijo y subo nuevas fotos; vuelve a `En revisión`.
- **CA-7.2** Las correcciones suman al % de correcciones del contratista.

### RF-8: Bloqueo por incidencia

**Criterios de aceptación**
- **CA-8.1** Si reporto una incidencia de bloqueo sobre mi tarea (spec 015), la tarea pasa a `Bloqueada` y el cronograma se mueve.
- **CA-8.2** Al resolverse la incidencia, vuelve a `En curso` y se recalcula el cronograma.

### RF-9: Reasignar (Arquitecta)

**Criterios de aceptación**
- **CA-9.1** Con la obra en curso puedo reasignar una tarea no aprobada a otro contratista, con motivo; ambos son notificados.

### RF-10: Galería del cliente

**Criterios de aceptación**
- **CA-10.1** El cliente ve una galería de fotos aprobadas por obra, ordenada por fecha y filtrable por etapa.
- **CA-10.2** De los contratistas ve solo nombre, apellido y foto de perfil.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 005, 006, 010
- **La usan:** 004 (avance), 009, 010 (pagos), 015, 019

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Tarea | id (generado en el cliente para modo offline futuro), obra, título, rubro, ambiente, ítems vinculados, monto, contratista, estado, fechas reales, motivo de rechazo |
| Evidencia | tarea, ronda (entrega o corrección n), fotos, comentario, fecha |
| Revision | tarea, ronda, resultado, comentario, usuario, fecha |
| Calificacion | tarea, contratista, calidad, puntualidad, limpieza |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Qué fotos ve el cliente? → **Las que elige la arquitecta** al aprobar (CA-6.5).
- ¿Fecha, hora y ubicación? → Se guardan como datos de la foto, sin estampar (CA-5.3).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): curaduría de fotos, metadatos sin estampar |
