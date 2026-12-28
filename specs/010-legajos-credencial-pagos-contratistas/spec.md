# Spec 010: Legajos, credencial QR y pagos a contratistas

- **Estado:** Aprobado (27/12/2026, tras la clarificación con el usuario)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `010-legajos-credencial-pagos-contratistas`

## 1. Resumen
Mantener legajos completos y vigentes de contratistas, ayudantes y diseñadores, emitir la credencial digital QR y pagar las tareas aprobadas con comprobante, anticipos y protección ante cambios de CBU.

## 2. Contexto y motivación
- **Fuentes:** MVP §3.4 (Pagos, Legajos), §3.5, §4 regla 7, §11.3.3, §13.1, §13.4.3, §18.2 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Administración | Legajos completos (con datos sensibles), documentación, ayudantes, credenciales, pagos, anticipos, confirmación de CBU, listado de legajos pendientes |
| Arquitecta | Legajos en lectura **sin DNI, CUIT, CBU ni fecha de nacimiento**; calificación; pagos en lectura; aviso "Legajo incompleto" al asignar |
| Contratista | Su legajo completo (edita 3 campos), su credencial y la de sus ayudantes, sus cobros |
| Diseñador | Su legajo (lectura) |
| Cliente | Del contratista: nombre, apellido y foto |
| Público (QR) | Foto, nombre, gremio y habilitación del día (sí/no) |
| Sis | — |

## 4. Historias de usuario
- **HU-1:** Completar el legajo (Administración) (→ RF-1)
- **HU-2:** Ayudantes (→ RF-2)
- **HU-3:** Vencimientos (→ RF-3)
- **HU-4:** Datos que edita el contratista (→ RF-4)
- **HU-5:** Historial y calificación (→ RF-5)
- **HU-6:** Ver mi credencial (Contratista) (→ RF-6)
- **HU-7:** Verificar una credencial (→ RF-7)
- **HU-8:** Pagar tareas aprobadas (Administración) (→ RF-8)
- **HU-9:** Anticipos (→ RF-9)
- **HU-10:** Mis cobros (Contratista) (→ RF-10)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. No se asignan tareas con ART o seguro vencidos (regla 7). La habilitación se exige en cada asignación y reasignación **nueva**; las tareas ya enviadas o aceptadas antes de esta spec siguen su curso (CA-1.5).
2. Un pago solo se habilita por la aprobación de la arquitecta, no por las fotos (Administración no las ve).
3. Cambios de CBU requieren confirmación de Administración (§13.4).
4. Las cuentas las crea Sis; los legajos los completa Administración.
5. DNI, CUIT, CBU/alias y fecha de nacimiento solo los ven Administración y el propio titular del legajo. No figuran en los registros técnicos del sistema; en la auditoría el CBU queda enmascarado (últimos 4 dígitos) (Constitución II).
6. Los pagos a contratistas son en pesos y por tareas completas.
7. Hasta la spec 018, los avisos de este módulo van solo por email.

<!-- Grupo A: Legajos -->

### RF-1: Completar el legajo (Administración)

**Criterios de aceptación**
- **CA-1.1** Al crearse la cuenta de un contratista (001/RF-1), Administración completa: identidad (nombre, apellido, DNI, fecha de nacimiento, foto de perfil, nombre de fantasía, teléfono, email), fiscal y bancario (CUIT, condición IVA monotributo/RI, banco, CBU/alias), gremios (uno o más), zona de trabajo, cantidad de ayudantes.
- **CA-1.1b** El CBU tiene 22 dígitos con dígitos verificadores válidos; el alias, de 6 a 20 caracteres. Un valor inválido se rechaza indicando el motivo.
- **CA-1.2** Documentación: ART o accidentes personales, seguro de RC, certificado de antecedentes; cada uno con archivo y fecha de vencimiento. Los archivos se suben como las fotos de la 007 (comprimidos si son imagen, con subida que se retoma).
- **CA-1.3** Un contratista con legajo incompleto o documentación vencida queda **no habilitado** y no se le pueden asignar ni reasignar tareas. Sus gremios reemplazan el filtro provisorio de la 007 (todos los contratistas activos) al elegir contratista.
- **CA-1.4** Los diseñadores tienen legajo con identidad, fiscal y bancario, sin habilitación ni credencial.
- **CA-1.5** Dado un contratista no habilitado con tareas enviadas o aceptadas antes de esta spec, entonces esas tareas siguen su curso y la Arquitecta ve el aviso "Legajo incompleto" junto al contratista en la asignación y en el Gantt.
- **CA-1.6** Administración tiene un listado de legajos pendientes (incompletos o con documentación vencida o por vencer) para completarlos.
- **CA-1.7** Dado que soy la Arquitecta, cuando abro un legajo, entonces lo veo sin DNI, CUIT, CBU/alias ni fecha de nacimiento (regla 5).

### RF-2: Ayudantes

**Criterios de aceptación**
- **CA-2.1** Administración registra ayudantes vinculados a un contratista: nombre, DNI, foto, ART propia con vencimiento.
- **CA-2.2** Los ayudantes no son usuarios (sin login).

### RF-3: Vencimientos

**Criterios de aceptación**
- **CA-3.1** Se avisa a Administración y a la arquitecta 30 días antes, 15 días antes y el día del vencimiento de cada documento de un contratista o ayudante (por email hasta la 018, regla 7).
- **CA-3.2** Al vencer, el contratista (o ayudante) pasa a no habilitado; si tiene tareas futuras asignadas, se avisa a la arquitecta para reasignar o esperar la renovación. El sistema no reasigna solo ni cambia el estado de esas tareas.

### RF-4: Datos que edita el contratista

**Criterios de aceptación**
- **CA-4.1** El contratista edita solo teléfono, nombre de fantasía y CBU/alias.
- **CA-4.2** Un cambio de CBU queda `Pendiente de confirmación`; Administración lo confirma o rechaza. Hasta entonces los pagos usan el CBU anterior. Queda en la auditoría, con el CBU enmascarado (regla 5).

### RF-5: Historial y calificación

**Criterios de aceptación**
- **CA-5.1** El legajo muestra obras y tareas realizadas, % de tareas con correcciones y días de atraso acumulados, con las mismas definiciones de la 007 (CA-7.2).
- **CA-5.2** El promedio de calificación (calidad, puntualidad, limpieza) solo lo ve la arquitecta.
- **CA-5.3** La foto de perfil del legajo reemplaza las iniciales del contratista en la galería del cliente (007 CA-10.2).

<!-- Grupo B: Credencial digital QR -->

### RF-6: Ver mi credencial (Contratista)

**Criterios de aceptación**
- **CA-6.1** Muestra foto, nombre, DNI, gremio, obra asignada hoy, vigencia de la ART y un QR.
- **CA-6.2** También veo las credenciales de mis ayudantes para mostrarlas.

### RF-7: Verificar una credencial

**Criterios de aceptación**
- **CA-7.1** Al escanear el QR con cualquier celular se abre una página pública que muestra foto, nombre, gremio y si está **habilitado hoy** (sí/no), y nada más: sin DNI, sin nombre ni dirección de la obra.
- **CA-7.1b** Un contratista está **habilitado hoy** si tiene el legajo completo, la documentación vigente y al menos una tarea suya con turno hoy en el cronograma (006). Un ayudante lo está si su ART está vigente y su contratista está habilitado hoy.
- **CA-7.2** El QR contiene un token no adivinable, uno por persona, que no lleva datos personales. Administración puede revocarlo y se revoca solo al dar de baja al contratista o al ayudante. Un token revocado muestra "Credencial no válida".

<!-- Grupo C: Pagos a contratistas -->

### RF-8: Pagar tareas aprobadas (Administración)

**Criterios de aceptación**
- **CA-8.1** Veo las tareas `Aprobada` a pagar agrupadas por contratista, con monto, obra y anticipos pendientes de descontar.
- **CA-8.2** Registro el pago de una o varias tareas completas: monto, medio (transferencia / efectivo), fecha y comprobante (transferencia o recibo firmado). No se exige factura. El monto del pago es la suma de los montos de las tareas menos los anticipos descontados (RF-9). Solo en pesos (regla 6).
- **CA-8.3** Las tareas pasan a `Pagada`, se notifica al contratista y el comprobante se archiva en Pagos a contratistas.
- **CA-8.4** No hay pagos parciales de una tarea: una tarea se paga entera en un solo pago.
- **CA-8.5** Dado un contratista dado de baja con tareas `Aprobada`, entonces Administración puede pagárselas igual.

### RF-9: Anticipos

**Criterios de aceptación**
- **CA-9.1** Registro un anticipo a un contratista (vinculado a una obra o tarea), con comprobante.
- **CA-9.2** Al pagar tareas, el sistema propone descontar los anticipos pendientes; puedo ajustar cuánto descontar, sin superar el saldo del anticipo ni el total de las tareas.

### RF-10: Mis cobros (Contratista)

**Criterios de aceptación**
- **CA-10.1** Veo por tarea: aprobado, pagado, anticipos y saldo; y los comprobantes.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).
- Los datos sensibles del legajo no aparecen en registros técnicos ni en respuestas para perfiles que no los ven (regla 5).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- Pagos a diseñadores: quedan como pregunta abierta de la spec 020.
- Pagos parciales de una tarea y pagos en USD.

## 9. Dependencias y supuestos
- **Depende de:** 001, 006 (turnos del día para la habilitación), 007
- **La usan:** 006, 007 (habilitación al asignar, foto en la galería), 020

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Legajo | usuario, identidad, fiscal, bancario, gremios, zona, habilitado |
| DocumentoLegajo | legajo o ayudante, tipo, archivo, vencimiento |
| Ayudante | contratista, nombre, DNI, foto |
| Credencial | persona (contratista o ayudante), token, estado (activa / revocada) |
| CambioCBU | legajo, CBU anterior, nuevo, estado, confirmado por |
| PagoContratista | contratista, tareas, monto, anticipos descontados, medio, fecha, comprobante |
| Anticipo | contratista, obra o tarea, monto, saldo, comprobante |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Qué muestra el QR? → **Mínimo**: foto, nombre, gremio y habilitado hoy sí/no (CA-7.1).

### Clarificaciones (2026-12-27, con el usuario)
- Arranque sin legajos → la habilitación se exige en asignaciones nuevas; lo ya enviado sigue con aviso "Legajo incompleto"; listado de pendientes para Administración (regla 1, CA-1.5, CA-1.6).
- "Habilitado hoy" → legajo completo, documentación vigente y una tarea con turno hoy; sí/no sin nombre de obra; ayudantes según su ART y su contratista; token por persona revocable (CA-7.1, CA-7.1b, CA-7.2).
- Pagos → tareas completas, en pesos, menos anticipos; a un contratista dado de baja se le paga igual (regla 6, CA-8.2, CA-8.4, CA-8.5).
- Datos sensibles → solo Administración y el titular; la Arquitecta sin DNI, CUIT, CBU ni fecha de nacimiento; CBU enmascarado en auditoría; validación de CBU y alias (regla 5, CA-1.1b, CA-1.7, CA-4.2).
- Diseñadores → solo legajo; sus pagos quedan para la 020 (CA-1.4, §8).
- Vencimientos → avisos a los 30 días, a los 15 y el día; al vencer, aviso a la Arquitecta sin reasignar (CA-3.1, CA-3.2).
- Supuestos confirmados: la foto de perfil y los gremios reemplazan lo provisorio de la 007 (CA-1.3, CA-5.3); métricas de la 007 (CA-5.1); comprobantes y documentos se suben como las fotos de la 007 (CA-1.2).

## 11. Decisiones del plan (28/12/2026, delegadas)
Huecos que resolvió el plan (ver plan §8 y DECISIONES N-033 a N-040):
- **H1.** Nombre, apellido y email son los de la cuenta, de solo lectura en el legajo. El teléfono es un solo dato, guardado en la cuenta.
- **H3.** Gremio es un rubro del catálogo. La credencial del ayudante muestra los gremios de su contratista.
- **H6.** El documento vale hasta el día del vencimiento, inclusive.
- **H9.** Hay a lo sumo un cambio de CBU pendiente por legajo. El contratista no lo anula.
- **H11.** La Arquitecta ve el tipo y el vencimiento de los documentos, pero no el archivo ni el DNI de los ayudantes.
- **H15.** La credencial muestra todas las obras con turno hoy.
- **H18.** El descuento de anticipos se reparte por tarea: primero la tarea del anticipo, después su obra, después el resto.
- **H19.** Las tareas aprobadas de una obra cancelada se pueden pagar.
- **H20.** Pagos y anticipos no se editan ni se anulan en el MVP.
- **H21.** Un pago con monto 0 no exige comprobante.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): página pública mínima del QR |
| 2026-12-27 | Clarificación con el usuario: arranque, habilitado hoy, pagos, datos sensibles, diseñadores y vencimientos (reglas 1, 5-7; CA-1.1b, 1.2, 1.3, 1.4-1.7, 3.1, 3.2, 4.2, 5.1, 5.3, 7.1, 7.1b, 7.2, 8.2, 8.4, 8.5, 9.2) |
| 2026-12-27 | Spec aprobada por el usuario |
| 2026-12-28 | Decisiones del plan (§11), delegadas en modo automático | Claude |
