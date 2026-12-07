# Spec 010: Legajos, credencial QR y pagos a contratistas

- **Estado:** En revisión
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
| Administración | Legajos, documentación, ayudantes, credenciales, pagos, anticipos, confirmación de CBU |
| Arquitecta | Legajos en lectura, calificación, pagos en lectura |
| Contratista | Su legajo (edita 3 campos), su credencial y la de sus ayudantes, sus cobros |
| Cliente | Del contratista: nombre, apellido y foto |
| Público (QR) | Habilitación del día |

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
1. No se asignan tareas con ART o seguro vencidos (regla 7).
2. Un pago solo se habilita por la aprobación de la arquitecta, no por las fotos (Administración no las ve).
3. Cambios de CBU requieren confirmación de Administración (§13.4).
4. Las cuentas las crea Sis; los legajos los completa Administración.

<!-- Grupo A: Legajos -->

### RF-1: Completar el legajo (Administración)

**Criterios de aceptación**
- **CA-1.1** Al crearse la cuenta de un contratista (001/RF-1), Administración completa: identidad (nombre, apellido, DNI, fecha de nacimiento, foto de perfil, nombre de fantasía, teléfono, email), fiscal y bancario (CUIT, condición IVA monotributo/RI, banco, CBU/alias), gremios (uno o más), zona de trabajo, cantidad de ayudantes.
- **CA-1.2** Documentación: ART o accidentes personales, seguro de RC, certificado de antecedentes; cada uno con archivo y fecha de vencimiento.
- **CA-1.3** Un contratista con legajo incompleto o documentación vencida queda **no habilitado** y no se le pueden asignar tareas.
- **CA-1.4** Lo mismo para diseñadores (identidad, fiscal, bancario).

### RF-2: Ayudantes

**Criterios de aceptación**
- **CA-2.1** Administración registra ayudantes vinculados a un contratista: nombre, DNI, foto, ART propia con vencimiento.
- **CA-2.2** Los ayudantes no son usuarios (sin login).

### RF-3: Vencimientos

**Criterios de aceptación**
- **CA-3.1** 15 días antes de cada vencimiento se avisa a Administración y a la arquitecta (spec 018).
- **CA-3.2** Al vencer, el contratista (o ayudante) pasa a no habilitado; si tiene tareas futuras asignadas, se avisa a la arquitecta para reasignar o esperar la renovación.

### RF-4: Datos que edita el contratista

**Criterios de aceptación**
- **CA-4.1** El contratista edita solo teléfono, nombre de fantasía y CBU/alias.
- **CA-4.2** Un cambio de CBU queda `Pendiente de confirmación`; Administración lo confirma o rechaza. Hasta entonces los pagos usan el CBU anterior. Queda en la auditoría.

### RF-5: Historial y calificación

**Criterios de aceptación**
- **CA-5.1** El legajo muestra obras y tareas realizadas, % de tareas con correcciones y días de atraso acumulados.
- **CA-5.2** El promedio de calificación (calidad, puntualidad, limpieza) solo lo ve la arquitecta.

<!-- Grupo B: Credencial digital QR -->

### RF-6: Ver mi credencial (Contratista)

**Criterios de aceptación**
- **CA-6.1** Muestra foto, nombre, DNI, gremio, obra asignada hoy, vigencia de la ART y un QR.
- **CA-6.2** También veo las credenciales de mis ayudantes para mostrarlas.

### RF-7: Verificar una credencial

**Criterios de aceptación**
- **CA-7.1** Al escanear el QR con cualquier celular se abre una página pública que muestra foto, nombre, gremio y si está **habilitado hoy en esa obra** (sí/no), y nada más (sin DNI ni dirección de la obra).
- **CA-7.2** El QR contiene un token firmado, no datos personales; se puede revocar.

<!-- Grupo C: Pagos a contratistas -->

### RF-8: Pagar tareas aprobadas (Administración)

**Criterios de aceptación**
- **CA-8.1** Veo las tareas `Aprobada` a pagar agrupadas por contratista, con monto, obra y anticipos pendientes de descontar.
- **CA-8.2** Registro el pago de una o varias tareas: monto, medio (transferencia / efectivo), fecha y comprobante (transferencia o recibo firmado). No se exige factura.
- **CA-8.3** Las tareas pasan a `Pagada`, se notifica al contratista y el comprobante se archiva en Pagos a contratistas.

### RF-9: Anticipos

**Criterios de aceptación**
- **CA-9.1** Registro un anticipo a un contratista (vinculado a una obra o tarea), con comprobante.
- **CA-9.2** Al pagar tareas, el sistema propone descontar los anticipos pendientes; puedo ajustar cuánto descontar.

### RF-10: Mis cobros (Contratista)

**Criterios de aceptación**
- **CA-10.1** Veo por tarea: aprobado, pagado, anticipos y saldo; y los comprobantes.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 001, 007
- **La usan:** 006, 007, 020

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Legajo | usuario, identidad, fiscal, bancario, gremios, zona, habilitado |
| DocumentoLegajo | legajo o ayudante, tipo, archivo, vencimiento |
| Ayudante | contratista, nombre, DNI, foto |
| Credencial | persona (contratista o ayudante), token, estado |
| CambioCBU | legajo, CBU anterior, nuevo, estado, confirmado por |
| PagoContratista | contratista, tareas, monto, anticipos descontados, medio, fecha, comprobante |
| Anticipo | contratista, obra o tarea, monto, saldo, comprobante |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Qué muestra el QR? → **Mínimo**: foto, nombre, gremio y habilitado hoy sí/no (CA-7.1).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): página pública mínima del QR |
