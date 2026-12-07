# Spec 004: Cobros, cuotas y recibos

- **Estado:** Aprobado
- **Fecha:** 2026-12-07
- **Rama sugerida:** `004-cobros-cuotas-recibos`

## 1. Resumen
Cobrar al cliente con trazabilidad: el cliente sube comprobantes, Administración valida, el sistema emite recibos internos y lleva cuotas, morosos y el indicador de ejecutado contra pagado. La validación de la seña es el disparador que crea la obra.

## 2. Contexto y motivación
- **Fuentes:** MVP §2 (etapa 2), §3.3, §3.4 Cobros, §8.3 (hitos), §12.4, §14.6, §15.5, §15.7, §16.3, §18 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Ve cuotas, pagos, morosos e indicador; edita el plan; aprueba hitos |
| Administración | Valida, rechaza, registra pagos, emite y anula recibos, marca hitos de evento, morosos, recordatorios |
| Cliente | Sube comprobantes, ve plan, pagos, recibos e indicador |
| Diseñador, Contratista | — |
| Sis | — (no ve montos) |

## 4. Historias de usuario
- **HU-1:** Como Cliente, quiero subir el comprobante de una transferencia, para que el estudio registre mi pago. (→ RF-1)
- **HU-2:** Validar o rechazar comprobante (Administración) (→ RF-2)
- **HU-3:** La seña dispara la obra (→ RF-3)
- **HU-4:** Como Administración, quiero registrar pagos en efectivo o transferencias sin comprobante subido por el cliente. (→ RF-4)
- **HU-5:** Recibo interno PDF (→ RF-5)
- **HU-6:** Cuotas por hito (→ RF-6)
- **HU-7:** Editar el plan de cuotas con la obra en curso (Arquitecta) (→ RF-7)
- **HU-8:** Recordatorios y morosos (→ RF-8)
- **HU-9:** Ejecutado contra pagado (→ RF-9)
- **HU-10:** Pagos en USD (→ RF-10)
- **HU-11:** Estado de cuenta del cliente (→ RF-11)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. El flujo de la obra empieza con la seña validada por Administración (regla 2).
2. Solo Administración valida comprobantes y registra pagos manuales.
3. Recibos con numeración correlativa e inmutables (anulación con motivo).
4. Sin facturación fiscal; condición fiscal del estudio configurable para el futuro (§18).
5. Montos en decimal exacto con moneda; ARS y USD nunca se suman entre sí.

### RF-1: Subir comprobante (Cliente)

Como Cliente, quiero subir el comprobante de una transferencia, para que el estudio registre mi pago.

**Criterios de aceptación**
- **CA-1.1** Veo mis cuotas habilitadas con monto, moneda y vencimiento, y los datos bancarios de la cuenta del estudio en la moneda de esa cuota (CBU/alias, titular, CUIT); el estudio puede tener varias cuentas, en ARS y en USD.
- **CA-1.2** Elijo la cuota, cargo monto, fecha y adjunto el comprobante (imagen o PDF, máx. 10 MB). No se aceptan pagos parciales: si pagué en más de una transferencia, subo un comprobante por cada una y la cuota se valida cuando la suma cubre el total.
- **CA-1.3** El comprobante queda `Subido` y se notifica a Administración (app y email).
- **CA-1.4** Un contacto adicional con permiso `Completo` también puede subirlo; queda a su nombre.

### RF-2: Validar o rechazar comprobante (Administración)

**Criterios de aceptación**
- **CA-2.1** Veo la lista de comprobantes por validar en mi panel de pendientes, con cliente, obra, cuota, monto declarado y archivo con visor integrado.
- **CA-2.2** Al **validar**, confirmo el monto efectivamente recibido y la fecha de acreditación; se registra el pago, se emite el recibo y se notifica al cliente y a la arquitecta.
- **CA-2.3** Al **rechazar**, indico el motivo (obligatorio); se notifica al cliente con el motivo y la cuota vuelve a quedar habilitada.
- **CA-2.4** Si lo recibido no cubre el total de la cuota, Administración no la valida: la deja `En validación` a la espera del resto o rechaza el comprobante indicando el faltante.

### RF-3: La seña dispara la obra

**Criterios de aceptación**
- **CA-3.1** Dado un presupuesto `Aceptado` (no adicional), cuando Administración valida el pago de la cuota 1, entonces se crea la obra en `Pendiente de inicio` (spec 005) y se notifica a la arquitecta y al cliente.
- **CA-3.2** La obra se crea solo con la seña validada por su total.
- **CA-3.3** Para un adicional, validar su primera cuota suma sus tareas e ítems a la obra existente.
- **CA-3.4** Al validarse la seña se calculan las fechas de las cuotas con plazo relativo ("25 días desde el anticipo") y se llevan al cronograma.

### RF-4: Registrar pago manual (Administración)

Como Administración, quiero registrar pagos en efectivo o transferencias sin comprobante subido por el cliente.

**Criterios de aceptación**
- **CA-4.1** Cargo cliente, obra, cuota, monto, moneda, medio (efectivo / transferencia), fecha y adjunto (recibo firmado si es efectivo, comprobante si es transferencia).
- **CA-4.2** Se registra como validado y se emite el recibo.

### RF-5: Recibo interno PDF

**Criterios de aceptación**
- **CA-5.1** Cada pago validado genera un recibo con número correlativo por tipo (formato configurable, por ejemplo `REC-2026-0001`), fecha, cliente, obra, concepto, monto, moneda y medio de pago, con la plantilla elegida (spec 020).
- **CA-5.2** El recibo indica que es un comprobante interno no fiscal.
- **CA-5.3** Se archiva en Comprobantes y recibos; el cliente lo ve y descarga desde su portal.
- **CA-5.4** Un recibo emitido no se edita. Si hubo un error, Administración lo **anula** con motivo y emite uno nuevo; el anulado queda visible como anulado.

### RF-6: Cuotas por hito

**Criterios de aceptación**
- **CA-6.1** Las cuotas atadas a un hito del cronograma se habilitan cuando la arquitecta aprueba el hito (spec 006).
- **CA-6.2** Las cuotas atadas a un hito de evento ("fin de fabricación", "contra entrega") se habilitan cuando Administración marca el hito cumplido.
- **CA-6.3** Al habilitarse una cuota se notifica al cliente.

### RF-7: Editar el plan de cuotas con la obra en curso (Arquitecta)

**Criterios de aceptación**
- **CA-7.1** Puedo cambiar montos, fechas o disparadores de cuotas no pagadas; la suma debe seguir igualando el total (presupuesto + adicionales aceptados).
- **CA-7.2** Al guardar se notifica al cliente y a Administración con el detalle del cambio.
- **CA-7.3** El historial del plan conserva cada versión.

### RF-8: Recordatorios y morosos

**Criterios de aceptación**
- **CA-8.1** El cliente recibe recordatorio 3 días antes y el día del vencimiento de cada cuota.
- **CA-8.2** Una cuota vencida sin pago pasa a `Vencida`, se avisa a Administración y aparece en la lista de morosos (cliente, obra, cuota, días de atraso, monto).
- **CA-8.3** Administración puede enviar un recordatorio manual desde la lista.

### RF-9: Ejecutado contra pagado

**Criterios de aceptación**
- **CA-9.1** El avance certificado por rubro = tareas aprobadas ponderadas por su monto en el presupuesto.
- **CA-9.2** La arquitecta y el cliente ven siempre % ejecutado vs % pagado de la obra.
- **CA-9.3** Si lo pagado supera lo ejecutado más allá del umbral configurable, se avisa a la arquitecta.

### RF-10: Pagos en USD

**Criterios de aceptación**
- **CA-10.1** Las cuotas de encargos y la cuenta corriente pueden ser en USD; los pagos, saldos y recibos se llevan en su moneda, sin conversión automática.

### RF-11: Estado de cuenta del cliente

**Criterios de aceptación**
- **CA-11.1** El cliente ve su plan completo: cuotas con estado (programada, habilitada, en validación, pagada, vencida), pagos, comprobantes y recibos, saldo por moneda.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
Pasarela de pago online y Mercado Pago. Facturación fiscal. Cobros de gastos del cliente (spec 012) y de encargos (spec 014) usan este mismo circuito de comprobante y recibo, pero se especifican en sus módulos.

## 9. Dependencias y supuestos
- **Depende de:** 001, 003
- **La usan:** 005 (crea la obra), 006 (hitos), 019 (cierre), 020 (reportes)

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Cuota | id, obra o presupuesto, número, concepto, monto, moneda, disparador, fecha prevista, estado, saldo |
| Comprobante | id, cuota, subido por, monto declarado, fecha, archivo, estado, motivo de rechazo, validado por, fecha de validación |
| Pago | id, cuota, monto recibido, moneda, medio, fecha de acreditación, comprobante o adjunto, registrado por |
| Recibo | id, número, pago, plantilla usada, PDF, estado (`Emitido`/`Anulado`), motivo de anulación |
| CambioPlan | obra, versión, detalle antes → después, usuario, fecha |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Pagos parciales? → **No**. Se pueden subir varios comprobantes por cuota, pero se valida solo por el total (CA-1.2, CA-2.4, CA-3.2). Decisión D-008.
- ¿Datos bancarios? → Varias cuentas del estudio por moneda; cada cuota muestra la de su moneda (CA-1.1).
- ¿Recibo con error? → Se anula con motivo y se reemite (CA-5.4).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): sin pagos parciales, cuentas por moneda, anulación de recibos |
| 2026-12-07 | Aprobada por Dani |
