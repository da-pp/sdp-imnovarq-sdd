# Spec 007: Tareas y evidencias

- **Estado:** Aprobado (15/12/2026)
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
- **HU-11:** Avance real de la obra (→ RF-11)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Terminar requiere foto y aprobación de la arquitecta; recién ahí se notifica al cliente y queda a pagar (regla 6).
2. No se asignan tareas con ART o seguro vencidos (regla 7).
3. El cliente nunca ve tareas rechazadas, correcciones ni montos de tareas (regla 9).
4. Aceptar exige pedidos de material o "No necesito materiales" (§8.2.3).

### RF-1: Armar las tareas desde el presupuesto (Arquitecta)

**Criterios de aceptación**
- **CA-1.1** La propuesta de una tarea por rubro y ambiente la hace la 006 al crearse la obra (006 CA-1.1). Sobre esas tareas puedo unir, dividir, renombrar y agregar tareas; al unir o dividir, los ítems vinculados se reparten sin perder ni duplicar cantidades.
- **CA-1.2** Cada tarea tiene: título, alcance (ítems del presupuesto vinculados, con cantidad y unidad), rubro, ambiente, monto a pagar al contratista (por defecto el costo de mano de obra de sus ítems, editable), duración y modalidad (spec 006), planos adjuntos.
- **CA-1.3** El monto de la tarea es interno: el cliente nunca lo ve.

### RF-2: Asignar contratista

**Criterios de aceptación**
- **CA-2.0** El contratista que elijo en el cronograma (006) es un **previsto**: no lo notifica ni le abre la obra, y la tarea sigue `Planificada`. Cuando decido, uso **"Enviar asignación"** sobre una tarea o sobre todas las que tienen previsto; recién ahí se valida CA-2.2 y la tarea pasa a `Asignada`.
- **CA-2.1** Al elegir el contratista veo los contratistas del gremio (hasta que la 010 registre gremios, todos los contratistas activos) con su calificación interna promedio, % de correcciones, días de atraso acumulados y disponibilidad.
- **CA-2.2** No se puede asignar a un contratista con ART o seguro vencidos (regla 7) ni si viola la regla de turnos (spec 006); el sistema indica el motivo. La vigencia de ART y seguro la informa la 010; hasta que exista, no se verifica y la pantalla muestra "Habilitación sin verificar (pendiente de legajos)".
- **CA-2.3** La tarea pasa a `Asignada` y el contratista recibe notificación (por email hasta que la 018 sume la app y push; un solo email por contratista en cada envío). En un envío de varias tareas, las que no cumplen CA-2.2 quedan `Planificada` con su motivo y las demás se envían.
- **CA-2.4** Si cambio el previsto de una tarea ya enviada, es una reasignación (RF-9).
- **CA-2.5** Si una tarea `Asignada` o `Aceptada` cambia de fechas o de turno (edición del cronograma, recálculo o suspensión), sigue en su estado y el contratista recibe un aviso con las fechas nuevas. Si no puede cumplirlas, lo resuelve la Arquitecta reasignando (RF-9).

### RF-3: Aceptar o rechazar (Contratista)

**Criterios de aceptación**
- **CA-3.1** En el detalle de la tarea que me asignaron veo alcance (sin precios del presupuesto), fechas, turno, monto, dirección, horarios permitidos y planos, para poder decidir. La carpeta de la obra y la ficha completa no se me abren hasta aceptar (CA-3.5).
- **CA-3.2** Para **aceptar** debo cargar mis pedidos de materiales con la fecha en que los necesito o marcar "No necesito materiales" (spec 009); sin eso no puedo confirmar. Hasta que exista la 009, el pedido se carga como texto libre (material, cantidad y fecha en que lo necesito) y se guarda con la tarea, sin flujo de compra; la 009 lo toma después.
- **CA-3.3** Para **rechazar** indico motivo; la arquitecta es notificada y reasigna (al mismo contratista o a otro, como una asignación nueva).
- **CA-3.4** Si no respondo en 24 h corridas desde el envío, recibo un recordatorio y se avisa a la arquitecta, una sola vez por asignación.
- **CA-3.5** Al aceptar, se me abre la carpeta de la obra con su ficha, como fijó la 006 (S3).

### RF-4: Marcar inicio (Contratista)

**Criterios de aceptación**
- **CA-4.1** Solo puedo marcar inicio si la obra está `En curso` y los materiales de la tarea fueron entregados. La entrega se consulta a la 009; hasta que exista, no se exige.
- **CA-4.2** La tarea pasa a `En curso` y se registra fecha y hora real de inicio.

### RF-5: Terminar con evidencias (Contratista)

**Criterios de aceptación**
- **CA-5.1** Subo una o más fotos (obligatorio al menos una) y un comentario; las fotos se comprimen y la subida es reanudable.
- **CA-5.2** La tarea pasa a `En revisión` y se notifica a la arquitecta.
- **CA-5.3** Cada foto guarda fecha, hora y, si el dispositivo lo permite, ubicación, como datos de la foto (sin dibujarlos encima).

### RF-6: Revisar (Arquitecta)

**Criterios de aceptación**
- **CA-6.1** Veo las fotos con visor y el comentario.
- **CA-6.2** **Aprobar** (con sello animado y deslizar para confirmar): la tarea pasa a `Aprobada`, las fotos aprobadas se publican en la galería del cliente, se notifica al cliente (avance y fotos nuevas, sin la tarea ni montos), a Administración ("a pagar") y al contratista. Si la tarea es hito de una cuota, el hito queda aprobado en la misma operación (006 S1).
- **CA-6.3** Al aprobar califico al contratista en calidad, puntualidad y limpieza (1 a 5); la calificación es obligatoria, una por tarea, va al contratista que la entregó y es solo visible para mí.
- **CA-6.6** La ubicación de las fotos la veo solo yo; ningún otro perfil la recibe y las fotos que se sirven no la llevan.
- **CA-6.4** **Rechazar con comentario**: la tarea pasa a `Con correcciones`, vuelve al contratista; el cliente no ve nada de esto.
- **CA-6.5** Al aprobar elijo qué fotos se publican al cliente (todas vienen tildadas).

### RF-7: Corregir (Contratista)

**Criterios de aceptación**
- **CA-7.1** Veo el comentario, corrijo y subo nuevas fotos; vuelve a `En revisión`.
- **CA-7.2** Las correcciones suman al % de correcciones del contratista: tareas que entregó con al menos un pedido de correcciones, sobre las tareas que entregó (la misma definición que la 010). Los días de atraso son los días de obra entre el fin planificado y la aprobación, si es positivo.

### RF-8: Bloqueo por incidencia

**Criterios de aceptación**
- **CA-8.1** Si reporto una incidencia de bloqueo sobre mi tarea (spec 015), la tarea pasa a `Bloqueada` y el cronograma se mueve.
- **CA-8.2** Al resolverse la incidencia, vuelve a `En curso` y se recalcula el cronograma.
- **CA-8.3** Hasta que exista la 015, el contratista (sobre su tarea `En curso`) o la Arquitecta marcan **Bloqueada** con un motivo obligatorio, y solo la Arquitecta la desbloquea. El cronograma se recalcula en ambos casos, igual que en CA-8.1 y CA-8.2. Con la 015, la incidencia de bloqueo dispara lo mismo.
- **CA-8.4** Solo se bloquea una tarea `En curso`. Cada día de obra que pasa bloqueada suma a su duración las horas que tenía planificadas ese día, y las tareas que dependen de ella se corren.

### RF-9: Reasignar (Arquitecta)

**Criterios de aceptación**
- **CA-9.1** Con la obra pendiente de inicio, en curso o suspendida puedo reasignar a otro contratista, con motivo, una tarea enviada y no aprobada (en cualquier estado entre `Asignada` y `Con correcciones`); ambos son notificados. Antes del inicio, cambiar el previsto de una tarea ya enviada también es reasignar (CA-2.4).
- **CA-9.2** La tarea reasignada vuelve a `Asignada` para el nuevo contratista, que debe aceptarla (RF-3). Las evidencias y revisiones anteriores se conservan en el historial de la tarea; las ve la Arquitecta, no el nuevo contratista. El anterior pierde el acceso a la tarea.
### RF-10: Galería del cliente

**Criterios de aceptación**
- **CA-10.1** El cliente ve una galería de fotos aprobadas por obra, ordenada por fecha y filtrable por etapa.
- **CA-10.2** De los contratistas ve solo nombre, apellido y foto de perfil.
- **CA-10.3** Ve solo las fotos que la Arquitecta publicó (CA-6.5), con fecha y etapa; nunca la tarea, el monto ni la ubicación de la foto. El contacto del cliente y el Diseñador ven la misma galería. En el MVP una foto publicada no se despublica.

### RF-11: Avance y fechas reales de la obra

**Criterios de aceptación**
- **CA-11.1** El % de avance de la obra = suma del precio al cliente de los ítems de las tareas `Aprobada` o `Pagada` / precio total de los ítems de todas sus tareas. Es el que usan la 004 (avance certificado, CA-9.1), el Resumen de la 005 (CA-8.2) y la línea de tiempo de la 006. Sin ítems vinculados, el avance no se muestra.
- **CA-11.2** Las fechas reales de inicio (CA-4.2) y de aprobación de cada tarea se entregan al cronograma (006) para medir el desvío contra lo real y activar las alertas de tareas atrasadas y por vencer (006 CA-6.4 y CA-11.1).
- **CA-11.3** En un encargo (tareas sin ítems, 006 S2), cada tarea queda vinculada a su partida y pesa por el precio de esa partida; su monto al contratista se carga a mano.
- **CA-11.4** El **monto ejecutado** de la obra (el que comparan la 004 y la 005, incluida la liquidación al cancelar) es la parte del total del presupuesto aceptado que corresponde a las tareas aprobadas o pagadas, en la misma base que ese total: con imprevistos e IVA.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).
- Fotos: hasta 20 por entrega y 10 MB cada una, en JPEG, PNG o WebP; valores configurables (por variable de entorno hasta la 020).
- La ubicación de las fotos es un dato personal: no va a logs ni a telemetría.

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 005, 006. De la 009 (pedidos y entregas), la 010 (ART, seguro, gremio, disponibilidad y la foto de perfil del contratista) y la 015 (incidencias) se usa un puerto con implementación nula hasta que existan (CA-2.1, CA-2.2, CA-3.2, CA-4.1, CA-8.3, CA-10.2: hasta la 010, la galería muestra las iniciales del contratista).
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

### Clarificaciones (2026-12-15)
- ¿Elegir el contratista en el Gantt ya asigna? → **No**: es un previsto; la Arquitecta usa "Enviar asignación" y recién ahí la tarea pasa a `Asignada` y se notifica (CA-2.0). Nuevo estado `Planificada` en `.sdd/base/estados.md`.
- ¿Un cambio de fechas pide volver a aceptar? → **No**, solo se avisa al contratista; si no puede, la Arquitecta reasigna (CA-2.5).
- ¿Materiales antes de la 009? → **Puerto nulo**: se acepta con "No necesito materiales" o con un pedido de texto libre, y el inicio no exige entrega (CA-3.2, CA-4.1).
- ¿% de avance? → **Ponderado por el precio al cliente** de los ítems de las tareas aprobadas o pagadas (CA-11.1).
- ¿Bloqueo antes de la 015? → **Manual con motivo**: lo marca el contratista o la Arquitecta y solo la Arquitecta desbloquea (CA-8.3).
- Al planificar (15/12) aparecieron más huecos. Respondidos por el usuario: ART y seguro por puerto nulo con aviso visible hasta la 010 (CA-2.2); encargos pesados por su partida (CA-11.3); ejecutado en la base del total, con imprevistos e IVA (CA-11.4); el contratista ve dirección y horarios antes de aceptar, pero no la carpeta (CA-3.1). Tomados por defecto: notificaciones solo por email hasta la 018 (CA-2.3); galería con solo fotos publicadas y sin ubicación, igual para contacto y Diseñador (CA-10.3, CA-6.6); calificación obligatoria al contratista que entregó (CA-6.3); definición de correcciones y atraso (CA-7.2); bloqueo solo desde `En curso` y su efecto en la duración (CA-8.4); reasignación desde cualquier estado enviado no aprobado y con la obra pendiente, en curso o suspendida (CA-9.1); límites de fotos; estado `Cancelada` al cancelar la obra (estados.md).
- Tomados por defecto en esta ronda: 24 h corridas y un solo recordatorio (CA-3.4); al reasignar se conserva el historial (CA-9.2); la propuesta inicial de tareas es de la 006 (CA-1.1).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): curaduría de fotos, metadatos sin estampar |
| 2026-12-15 | Clarificación ronda 3 (/sdd-clarify): envío de asignaciones y estado `Planificada`, cambios de plan sin reaceptar, puertos a la 009 y la 015, bloqueo manual, RF-11 (% de avance y fechas reales), CA-1.1 alineado con la 006 |
| 2026-12-15 | Aprobada por el usuario |
| 2026-12-15 | Segunda verificación: la foto de perfil del contratista (CA-10.2) pasa a §9 como dependencia de la 010 (T048) |
| 2026-12-15 | Huecos encontrados al planificar: habilitación sin la 010, encargos, base del ejecutado, qué ve el contratista antes de aceptar, galería y ubicación, calificación, métricas, bloqueo, reasignación, límites de fotos; RF-11 movido después de RF-10 |
