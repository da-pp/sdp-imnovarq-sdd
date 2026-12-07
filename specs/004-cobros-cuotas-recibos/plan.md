# Plan técnico 004: Cobros, cuotas y recibos

- **Estado:** Aprobado
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-07

## 1. Enfoque general
Módulo `cobros` con cuotas materializadas a partir del plan del presupuesto aceptado (y de adicionales), comprobantes del cliente, validación por Administración, pagos manuales, recibos PDF numerados e inmutables, cuotas por hito, edición del plan con historial, recordatorios, morosos, estado de cuenta e indicador de ejecutado contra pagado. La validación de la seña emite `SenaValidada`, que consume la spec 005 para crear la obra. Las piezas que dependen de módulos posteriores (hitos del cronograma, tareas aprobadas) se integran por puertos con implementación nula hasta que existan.

## 2. Contexto técnico
- Lenguaje / versión: TypeScript; NestJS + Prisma.
- Dependencias principales: `decimal.js`, worker de PDF de la spec 003, BullMQ (recordatorios, vencimientos), Resend.
- Almacenamiento: PostgreSQL; comprobantes y recibos en `AlmacenamientoPort`.
- Testing: Vitest, Supertest + Testcontainers, reloj simulado para vencimientos, tests de visibilidad.
- Código existente afectado: evento `PresupuestoAceptado` y `PlanConfirmado` (003); `parametros` (cuentas bancarias del estudio y umbral de alerta, base de la spec 020).

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| I. El flujo arranca con el pago | Sí | `SenaValidada` es el único disparador de la creación de la obra |
| II. Visibilidad en backend | Sí | Sis sin acceso a montos; diseñador y contratista sin acceso |
| IV. Trazabilidad | Sí | Recibos inmutables, anulación con motivo; historial del plan |
| VII. Contexto argentino | Sí | ARS y USD separados, sin facturación fiscal, recibo interno |

## 4. Arquitectura y componentes
- **cuotas:** al recibir `PresupuestoAceptado` (y `PlanConfirmado` si hubo aceptación parcial) se crean las cuotas con estado `PROGRAMADA`; la seña pasa a `HABILITADA`. Máquina de estados: `PROGRAMADA` → `HABILITADA` → `EN_VALIDACION` → `PAGADA`, con `VENCIDA` desde `HABILITADA` y vuelta a `HABILITADA` al rechazar.
- **comprobantes:** el cliente sube uno o varios por cuota (sin pagos parciales, D-008); Administración valida cuando la suma recibida cubre el total, o rechaza con motivo.
- **pagos:** registro de pago validado o manual (efectivo o transferencia), con moneda y fecha de acreditación.
- **recibos:** numeración por secuencia del tipo (formato configurable, por ejemplo `REC-2026-0001`), PDF con la plantilla elegida, anulación con motivo y reemisión.
- **disparadores:** `FECHA` (job diario habilita), `HITO_EVENTO` (Administración marca cumplido), `HITO_CRONOGRAMA` (puerto `HitosPort`, implementado en 006), `RELATIVO` (al validar la seña calcula la fecha).
- **seña:** al pasar la cuota 1 a `PAGADA` se emite `SenaValidada {presupuestoId}`; para adicionales se emite `AdicionalValidado {presupuestoId, obraId}`.
- **plan en curso:** edición de cuotas no pagadas con validación de suma (presupuesto + adicionales aceptados), historial versionado y notificación a cliente y Administración.
- **morosos y recordatorios:** jobs diarios (3 días antes, día del vencimiento, vencida → aviso a Administración), lista de morosos y recordatorio manual.
- **ejecutado vs pagado:** servicio que calcula % ejecutado (puerto `AvanceCertificadoPort`, implementado en 007) contra % pagado, con alerta por umbral.
- **cuentas bancarias del estudio:** varias cuentas por moneda en parámetros; cada cuota muestra la de su moneda.

## 5. Modelo de datos
- `cuotas`(id, presupuesto_id, obra_id nullable, numero, concepto, monto numeric(14,2), moneda, disparador_tipo, disparador_valor jsonb, fecha_prevista, estado, es_sena bool).
- `comprobantes`(id, cuota_id, subido_por, monto_declarado, fecha, archivo_key, estado `SUBIDO|VALIDADO|RECHAZADO`, motivo_rechazo, revisado_por, revisado_en).
- `pagos`(id, cuota_id, monto, moneda, medio `TRANSFERENCIA|EFECTIVO`, fecha_acreditacion, comprobantes uuid[], adjunto_key, registrado_por).
- `recibos`(id, numero único, pago_id, plantilla_id, pdf_key, estado `EMITIDO|ANULADO`, motivo_anulacion, reemplazado_por).
- `cambios_plan`(id, obra_id, version, detalle jsonb, usuario_id, fecha).
- `cuentas_bancarias_estudio`(id, moneda, banco, titular, cuit, cbu, alias, activa).
- `secuencias_numeracion`(tipo, anio, ultimo) compartida con presupuestos.

## 6. Contratos / interfaces
- Cliente: `GET /obras/{id}/estado-de-cuenta`; `GET /cuotas/{id}/datos-transferencia`; `POST /cuotas/{id}/comprobantes`.
- Administración: `GET /comprobantes?estado=SUBIDO`; `POST /comprobantes/{id}/rechazar {motivo}`; `POST /cuotas/{id}/validar {montoRecibido, fechaAcreditacion, comprobantes[]}`; `POST /pagos` (manual); `POST /recibos/{id}/anular {motivo}`; `POST /cuotas/{id}/hito-cumplido`; `GET /morosos`; `POST /cuotas/{id}/recordar`.
- Arquitecta: `PUT /obras/{id}/plan-cuotas`; `GET /obras/{id}/ejecutado-vs-pagado`.
- Eventos: `ComprobanteSubido`, `ComprobanteRechazado`, `CuotaPagada`, `SenaValidada`, `AdicionalValidado`, `CuotaHabilitada`, `CuotaVencida`, `PlanModificado`.
- Errores: `CUOTA_NO_HABILITADA`, `MONTO_INSUFICIENTE`, `PLAN_NO_SUMA_TOTAL`, `CUOTA_PAGADA_NO_EDITABLE`, `RECIBO_ANULADO`.

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 | comprobantes, cuentas bancarias | e2e subida por cliente y contacto completo; datos de la cuenta en la moneda de la cuota |
| RF-2 | comprobantes, pagos, recibos | e2e validar con suma suficiente, insuficiente queda en validación, rechazo con motivo |
| RF-3 | cuotas (seña), eventos | e2e `SenaValidada` solo con total; adicional emite `AdicionalValidado`; fechas relativas calculadas |
| RF-4 | pagos manuales | e2e efectivo y transferencia con recibo |
| RF-5 | recibos, worker PDF | e2e numeración correlativa, anulación y reemisión; snapshot del PDF |
| RF-6 | disparadores | e2e hito de evento; unit con `HitosPort` simulado |
| RF-7 | plan en curso | e2e edición válida, suma inválida, historial, notificación |
| RF-8 | jobs, morosos | unit con reloj simulado; e2e lista de morosos |
| RF-9 | ejecutado vs pagado | unit con `AvanceCertificadoPort` simulado; alerta por umbral |
| RF-10 | moneda en cuotas y pagos | e2e cuotas USD; saldos separados por moneda |
| RF-11 | estado de cuenta | e2e vista del cliente con estados y saldos |

## 8. Alternativas consideradas
- **Calcular estados de cuota al vuelo sin persistir:** descartada; los recordatorios, morosos y auditoría necesitan estado persistido.
- **Permitir pagos parciales con saldo:** descartada por decisión D-008.

## 9. Riesgos y mitigaciones
- Doble validación concurrente de una cuota → transición con bloqueo optimista (`version`) e idempotencia por `Idempotency-Key`.
- Numeración con huecos → secuencia transaccional; los anulados conservan su número.
- RF-6 y RF-9 dependen de 006 y 007 → puertos con implementación nula y tests con dobles; se completan al implementar esas specs.

## 10. Excepciones a la constitución
- Ninguna.
