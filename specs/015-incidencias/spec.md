# Spec 015: Incidencias

- **Estado:** Aprobado (27/12/2026, tras la clarificación con el usuario)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `015-incidencias`

## 1. Resumen
Registrar problemas de obra con foto, tipo y criticidad, asignar un responsable y llevarlos hasta su cierre, moviendo el cronograma cuando bloquean y generando adicionales cuando corresponde.

## 2. Contexto y motivación
- **Fuentes:** MVP §9 completo, §2 (etapas 4 y 6), §4 regla 9, §12.3 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Abre de cualquier tipo, asigna responsable, cierra, reabre, ajusta criticidad, decide la visibilidad para el cliente; puede ser responsable |
| Contratista | Abre sobre su tarea; ve las que abrió o tiene asignadas; resuelve las asignadas |
| Administración | Ve y resuelve las que tiene asignadas |
| Cliente | Abre reclamos; ve los suyos y las que la Arquitecta hizo visibles, con la vista reducida de CA-6.5. El contacto `Completo` puede abrir reclamos; el `Solo lectura`, solo mirar |
| Diseñador, Sis | — |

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
4. Desde esta spec, una tarea solo se bloquea con una incidencia `Bloqueo de tarea`: el bloqueo manual de la 007 (CA-8.3) deja de existir.
5. La 015 cubre incidencias y reclamos con la obra `Pendiente de inicio`, `En curso` o `Suspendida`. Los reclamos en garantía los habilita la 019 con este mismo circuito. **Enmienda (019, 28/12/2026):** con la spec 019 se podrán abrir reclamos con la obra `En garantía` y asignarlos a un contratista habilitado (010) aunque ya no tenga tareas en la obra; se implementa en la 019.
6. Hasta la spec 018, los avisos van por email y al panel de pendientes; app y push llegan con la 018.

### RF-1: Abrir una incidencia

**Criterios de aceptación**
- **CA-1.1** Pueden abrir: la arquitecta (cualquier tipo), el contratista (sobre su tarea) y el cliente (reclamo durante la obra, regla 5).
- **CA-1.2** Campos: tipo (`Bloqueo de tarea`, `Problema técnico`, `Reclamo del cliente`, `Seguridad / vecinos`), criticidad (`Baja`, `Media`, `Alta`, `Crítica`), descripción, foto (obligatoria, una o más, subida como las fotos de la 007), tarea vinculada (obligatoria para bloqueo), contactos externos vinculados (002).
- **CA-1.3** El cliente solo puede abrir `Reclamo del cliente`; el contratista, `Bloqueo de tarea`, `Problema técnico` o `Seguridad` sobre su tarea; la arquitecta, todos.
- **CA-1.4** Nace `Abierta`.
- **CA-1.5** El cliente no elige criticidad: su reclamo entra como `Media` y la arquitecta la ajusta.
- **CA-1.6** Dada una obra `Cancelada` o `Finalizada`, entonces no se pueden abrir incidencias (regla 5). Con la 019, una obra `En garantía` admite reclamos en garantía (enmienda de la regla 5).

### RF-2: Avisos por criticidad

**Criterios de aceptación**
- **CA-2.1** Crítica: aviso inmediato a la arquitecta (por email, incluso fuera de horario, regla 6), con un enlace para suspender la obra en un paso (005 CA-6.2).
- **CA-2.2** Alta: aviso inmediato.
- **CA-2.3** Media y Baja: aparecen en el panel de pendientes.

### RF-3: Gestionar (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Asigno un responsable y la incidencia pasa a `En gestión`; el responsable es notificado. Puede ser responsable un contratista con tareas en esa obra, Administración o yo misma.
- **CA-3.2** El responsable la marca `Resuelta` con foto obligatoria y comentario.
- **CA-3.3** Yo la paso a `Cerrada` o la reabro (vuelve a `En gestión`).

### RF-4: Bloqueo de tarea

**Criterios de aceptación**
- **CA-4.1** Una incidencia de bloqueo pasa la tarea a `Bloqueada` y mueve el cronograma (solo sobre una tarea `En curso`, 007 CA-8.4).
- **CA-4.2** Cuando la incidencia se marca `Resuelta`, la tarea vuelve a `En curso` y se recalcula el cronograma.
- **CA-4.3** Dado que la Arquitecta reabre una incidencia de bloqueo, entonces la tarea vuelve a `Bloqueada` y el cronograma se recalcula.
- **CA-4.4** Al entrar en vigor esta spec, cada tarea bloqueada a mano (007 CA-8.3) queda con una incidencia `Bloqueo de tarea` `En gestión`, con el motivo del bloqueo manual como descripción, sin foto (única excepción a la regla 1) y con la Arquitecta como responsable.

### RF-5: Adicional desde problema técnico

**Criterios de aceptación**
- **CA-5.1** Desde una incidencia de tipo problema técnico, genero con un clic un presupuesto adicional vinculado (spec 003), prellenado con la descripción.

### RF-6: Visibilidad

**Criterios de aceptación**
- **CA-6.1** Las incidencias son privadas por defecto.
- **CA-6.2** La arquitecta puede marcar una como visible para el cliente.
- **CA-6.3** El cliente siempre ve los reclamos que abrió.
- **CA-6.4** El contratista ve las que abrió o tiene asignadas; Administración, las que tiene asignadas.
- **CA-6.5** Lo que ve el cliente de una incidencia (visible o reclamo propio): tipo, descripción, fotos de apertura y de resolución, estado y fechas. Nunca ve el responsable, los comentarios internos ni la tarea vinculada.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- Reclamos en garantía (spec 019).

## 9. Dependencias y supuestos
- **Depende de:** 002 (contactos externos), 003 (adicional), 005 (suspensión), 006 (recálculo), 007 (bloqueo de tareas)
- **La usan:** 003 (adicional desde incidencia), 006, 007 (reemplaza el bloqueo manual), 019 (reclamos de garantía)

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Incidencia | obra, tipo, criticidad, descripción, abierta por, tarea, responsable, estado, visible para cliente, en garantía (bool, lo usa la 019) |
| EventoIncidencia | incidencia, estado, comentario (interno o visible), fotos, usuario, fecha |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Quién abre qué tipo? → **Restringido** por perfil (CA-1.3).
- ¿Criticidad del reclamo? → **La define la arquitecta** (CA-1.5).

### Clarificaciones (2026-12-27, con el usuario)
- Bloqueo manual de la 007 → desaparece; los vigentes se convierten en incidencias `En gestión` (regla 4, CA-4.4).
- Desbloqueo → al marcarse `Resuelta`; si se reabre, vuelve a `Bloqueada` (CA-4.2, CA-4.3).
- Garantía → la 015 cubre solo la obra activa; la garantía es de la 019 (regla 5, CA-1.6).
- Responsable → contratista de la obra, Administración o la Arquitecta (CA-3.1).
- Vista del cliente → tipo, descripción, fotos, estado y fechas; sin responsable, comentarios internos ni tarea (CA-6.5).
- Supuesto: avisos por email y panel hasta la 018 (regla 6, CA-2.1).

## 11. Decisiones del plan (28/12/2026, delegadas)
Huecos que resolvió el plan (ver plan §8 y DECISIONES N-076 a N-083):
- **H1. Recurso por perfil.** El estudio y el contratista usan `incidencias-internas`, y el cliente y sus contactos `reclamos-cliente`, con rutas propias (`/reclamos`). La matriz ya niega `incidencias-internas` al cliente como restricción dura. El contacto Completo abre reclamos (`reclamos-cliente/EDITAR`, en `contacto.ts`); el Solo lectura solo mira.
- **H2. Administración no abre incidencias** (CA-1.1 no la nombra). Usa su `EDITAR` parcial solo para resolver las asignadas.
- **H3. Fotos.** Se suben por tus antes del alta o de la resolución, con `entidadId` = obra y el id del archivo generado en el cliente, y después se referencian por id. Van de 1 a 10 imágenes, recomprimidas sin EXIF y sin guardar ubicación. Son inmutables.
- **H4. Tarea vinculada.**
- En un bloqueo es obligatoria.
- El contratista la manda siempre ("sobre su tarea"), y tiene que ser una tarea con su asignación vigente sin cerrar.
- La Arquitecta la elige opcional, de la obra y nunca PLANIFICADA ni CANCELADA.
- **H5. Bloqueo al abrir.** La tarea pasa a Bloqueada en el momento del alta, aunque la incidencia esté Abierta y sin responsable. Exige la tarea En curso y la obra En curso (007 CA-8.4); si no, se rechaza todo.
- **H6. Resolver desbloquea** solo si el bloqueo de esa incidencia sigue abierto. Reasignar o cancelar la tarea (007) cierra el bloqueo como hasta ahora, y la incidencia sigue su curso sin error.
- **H7. Reabrir un bloqueo** exige la tarea En curso y la obra En curso, para volver a bloquear (CA-4.3). Si la tarea avanzó (en revisión, aprobada) o la obra está suspendida, da 409: hay que abrir otra incidencia.
- **H8. Responsable.**
- Se puede reasignar dentro de En gestión, con aviso al nuevo.
- Solo el responsable resuelve; la Arquitecta puede asignarse a sí misma.
- Reabrir conserva el responsable.
- **H9. Estado de la obra.** Abrir solo con la obra Pendiente de inicio, En curso o Suspendida (regla 5). Gestionar (asignar, resolver, cerrar, reabrir, editar) se permite en cualquier estado salvo Cerrada, para no dejar incidencias trabadas en una obra cancelada o finalizada.
- **H10. "Los suyos" para el cliente.** Son los reclamos que abrió cualquier persona del lado del cliente de esa obra, titular o contacto (`de_cliente`). Un "Reclamo del cliente" que carga la Arquitecta es interno hasta que lo haga visible.
- **H11. Comentarios.** Van con cada transición (asignar, resolver, cerrar y reabrir).
- Resolver exige comentario y es interno.
- La Arquitecta puede marcar como visible para el cliente el comentario de cerrar o de reabrir.
- No hay "comentar" sin cambiar de estado.
- **H12. Avisos.**
- Crítica y Alta: a la Arquitecta.
- Asignar y reabrir: al responsable.
- Resolver: a la Arquitecta, más `TAREA_DESBLOQUEADA` al contratista si había bloqueo.
- Cerrar un reclamo del cliente: al titular.
- Quien hizo la acción no recibe su propio aviso.
- El aviso de la 007 "tarea bloqueada" no sale cuando el bloqueo viene de una incidencia.
- **H13. Suspender en un paso.** El email de una Crítica lleva un enlace autenticado a la incidencia con el diálogo de suspensión listo (motivo prellenado). Se confirma con un clic y llama al endpoint de la 005. No hay tokens de acción sin sesión: el perfil usa 2FA.
- **H14. Panel de pendientes.** Hasta la 018 no hay un panel global: es la bandeja `/incidencias` (`GET /incidencias?pendientes=true`) más el contador del tablero de la Arquitecta.
- **H15. Adicional.** Un solo presupuesto por incidencia, idempotente:
- tipo OBRA en BORRADOR, del cliente de la obra, con `obraId`;
- objeto "Adicional: <descripción>" recortado a 300 caracteres y la dirección de la ficha;
- la Arquitecta lo completa en el editor de la 003.
- Se puede generar en cualquier estado de la incidencia, con la obra en un estado de apertura.
- **H16. Contactos externos.** Solo los vincula la Arquitecta, del cliente o de la obra. Los ven la Arquitecta, el responsable y quien abrió la incidencia; el cliente nunca.
- **H17. Migración CA-4.4.** Criticidad Media, quien bloqueó como "abierta por", la Arquitecta como responsable (la que bloqueó, o la primera activa) y la fecha original. No suma horas ni toca el cronograma.
- **H18. Fotos y Administración.** Administración ve las fotos solo de las incidencias que tiene asignadas: las necesita para resolver con foto. La galería "Fotos de obra" sigue sin acceso para ella (§11).
- **H19. Bandeja y páginas.** No hay pestaña nueva con contenido propio. La pestaña INCIDENCIAS de la carpeta enlaza a `/obras/[id]/incidencias` (como H17 de la 014). El cliente usa `/mi-obra/reclamos`.
- **Sin resolver:**
  - no hay forma de descartar un reclamo infundado o duplicado;
  - no hay comentarios sin cambio de estado (puede llegar con la 016);
  - la franja de silencio llega con la 018;
  - el adicional no muestra de qué incidencia salió;
  - los reclamos en garantía son de la 019;
  - no se puede generar un segundo adicional si el primero se rechaza.

  Quedan para una enmienda.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): tipos por perfil, criticidad del reclamo |
| 2026-12-27 | Clarificación con el usuario: fin del bloqueo manual, desbloqueo al resolver, alcance sin garantía, responsables y vista del cliente (reglas 4-6; CA-1.1, 1.2, 1.6, 2.1, 3.1, 4.1-4.4, 6.5; actores) |
| 2026-12-27 | Spec aprobada por el usuario |
| 2026-12-28 | Decisiones del plan (§11), delegadas en modo automático | Claude |
| 2026-12-28 | Enmienda por la 019: reclamos con la obra `En garantía`, asignables a un contratista habilitado aunque ya no tenga tareas en la obra (regla 5, CA-1.6); se implementa en la 019 | Claude |
