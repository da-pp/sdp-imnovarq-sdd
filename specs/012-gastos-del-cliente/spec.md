# Spec 012: Gastos del cliente (cuenta corriente y fondo anticipado)

- **Estado:** Aprobado (27/12/2026, tras la clarificación con el usuario)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `012-gastos-del-cliente`

## 1. Resumen
Registrar lo que el cliente paga por fuera del presupuesto (materiales, volquetes, corralón, compras puntuales) con transparencia y saldo siempre al día.

## 2. Contexto y motivación
- **Fuentes:** MVP §15.1, §15.7, §18.2 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Elige modalidad, carga, solicita aprobación, ajusta umbral y mínimo por obra, ve todo |
| Cliente | Ve, acepta, aprueba, paga, registra compras directas. El contacto `Completo` puede aceptar, aprobar y pagar; el `Solo lectura`, solo mirar |
| Administración | Valida pagos y depósitos (circuito de la 004), reportes |
| Diseñador, Contratista, Sis | — |

## 4. Historias de usuario
- **HU-1:** Elegir modalidad (→ RF-1)
- **HU-2:** Cargar un gasto (Arquitecta) (→ RF-2)
- **HU-3:** Aprobación previa por monto (→ RF-3)
- **HU-4:** El cliente ve y paga (→ RF-4)
- **HU-5:** Fondo anticipado (→ RF-5)
- **HU-6:** Compra directa del cliente (→ RF-6)
- **HU-7:** Liquidación al cierre (→ RF-7)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Gasto sin ticket: pendiente hasta aceptación explícita del cliente.
2. Sobre el umbral: aprobación previa a la compra, también para las compras de materiales que paga el cliente (009).
3. ARS y USD con saldos separados.
4. Saldo liquidado antes del acta.
5. Los pagos y depósitos de la cuenta del cliente usan el circuito de comprobante, validación y recibo de la 004, como un **cobro propio de la cuenta**: no son cuotas del plan ni cuentan en el % pagado de la obra (004 CA-9.2).
6. Hasta la spec 020, el umbral por defecto es $100.000 en ARS y USD 100 en USD, y el mínimo de reposición del fondo, el 20 % del último depósito. La Arquitecta los ajusta en cada obra.

### RF-1: Elegir modalidad

**Criterios de aceptación**
- **CA-1.1** Por obra, la arquitecta configura (a elección del cliente) **cuenta corriente** o **fondo anticipado**, y la moneda (ARS y/o USD); la modalidad se elige por moneda.
- **CA-1.2** Dado que el saldo de una moneda es cero, cuando la arquitecta cambia su modalidad, entonces el cambio se aplica y queda en el historial. Con saldo distinto de cero, el sistema lo rechaza indicando el saldo.

### RF-2: Cargar un gasto (Arquitecta)

**Criterios de aceptación**
- **CA-2.1** Cargo concepto, proveedor, monto, moneda, fecha, ticket o foto, y si el comprobante está a nombre del cliente o del estudio. El ticket se sube como las fotos de la 007.
- **CA-2.2** Con ticket, el gasto queda `Cargado` y suma al saldo.
- **CA-2.3** **Sin ticket**, queda `Pendiente de aceptación` hasta que el cliente lo acepta explícitamente; no suma al saldo hasta entonces.
- **CA-2.4** Una compra de materiales registrada con "paga el cliente" (009 CA-3.4) entra sola a la cuenta como gasto `Cargado`, con su comprobante. Si su monto supera el umbral, la compra no se puede registrar sin la aprobación previa del cliente (RF-3).
- **CA-2.5** Dado que el cliente rechaza un gasto sin ticket, entonces queda `Rechazado` con su motivo, no suma al saldo y es final: no se reenvía ni se corrige.

### RF-3: Aprobación previa por monto

**Criterios de aceptación**
- **CA-3.1** Si el gasto supera el umbral (global, regla 6, que la arquitecta puede ajustar en cada obra), antes de comprar envío la solicitud; el cliente aprueba o rechaza; recién aprobado lo puedo cargar como comprado.
- **CA-3.2** El gasto cargado a partir de una solicitud aprobada puede tener un monto distinto del estimado; el cliente ve los dos.

### RF-4: El cliente ve y paga

**Criterios de aceptación**
- **CA-4.1** El cliente ve cada gasto con su ticket, y el saldo a favor o en contra por moneda.
- **CA-4.2** Acepta o rechaza gastos sin ticket y aprueba los que superan el umbral.
- **CA-4.3** Paga el saldo con el circuito de comprobante y recibo de la 004 (regla 5): Administración valida, se emite el recibo con el concepto "Gastos del cliente" y los gastos saldados pasan a `Pagado`.

### RF-5: Fondo anticipado

**Criterios de aceptación**
- **CA-5.1** El cliente deposita un fondo (circuito de la 004, regla 5); los gastos se descuentan.
- **CA-5.2** Cuando el saldo baja del mínimo de reposición (regla 6), se avisa al cliente que debe reponer (por email hasta la 018).

### RF-6: Compra directa del cliente

**Criterios de aceptación**
- **CA-6.1** El cliente registra lo que compró él (dónde, qué, factura, fecha de entrega); no suma al saldo, pero genera una entrega en la agenda (spec 009, RF-7).

### RF-7: Liquidación al cierre

**Criterios de aceptación**
- **CA-7.1** El saldo se liquida antes del acta de entrega (spec 019).
- **CA-7.2** Al cancelar la obra, la 012 aporta a la liquidación de la 005, por moneda, el saldo de la cuenta: lo adeudado en cuenta corriente (gastos `Cargado` o aceptados sin pagar) se suma a lo que el cliente paga; el saldo a favor de un fondo anticipado se suma a lo que el estudio devuelve. Los gastos `Pendiente de aceptación` y las solicitudes sin comprar no cuentan.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- Conversión entre ARS y USD.

## 9. Dependencias y supuestos
- **Depende de:** 004 (circuito de cobro), 005 (liquidación al cancelar), 009 (compras que paga el cliente, compras directas)
- **La usan:** 005 (liquidación), 019 (liquidación al cierre), 020

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| CuentaCliente | obra, moneda, modalidad, saldo, umbral, mínimo de reposición |
| GastoCliente | cuenta, concepto, proveedor, monto, moneda, fecha, comprobante, a nombre de, estado, origen (manual / compra de la 009) |
| SolicitudAprobacionGasto | cuenta, concepto, monto estimado, estado, respuesta del cliente |
| MovimientoCuenta | cuenta, tipo (pago de saldo / depósito), comprobante, recibo |
| CompraDirecta | obra, cliente, comercio, detalle, factura, fecha de entrega |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Umbral global o por obra? → **Global con ajuste por obra** (CA-3.1).

### Clarificaciones (2026-12-27, con el usuario)
- Pago del saldo y depósitos → circuito de la 004 como cobro propio de la cuenta, sin tocar el plan de cuotas (regla 5, CA-4.3, CA-5.1).
- Compras de la 009 que paga el cliente → bajo el umbral entran solas como `Cargado`; sobre el umbral exigen aprobación previa (regla 2, CA-2.4).
- Cancelación → la 012 aporta el saldo de la cuenta por moneda a la liquidación de la 005 (CA-7.2).
- Modalidad → por obra y moneda; se cambia solo con saldo cero (CA-1.1, CA-1.2).
- Gasto sin ticket rechazado → `Rechazado`, final (CA-2.5).
- Parámetros hasta la 020 → $100.000 / USD 100 y 20 % del depósito, ajustables por obra (regla 6).

## 11. Decisiones del plan (28/12/2026, delegadas)
Huecos que resolvió el plan (ver plan §8 y DECISIONES N-049 a N-055):
- **H1.** La Arquitecta configura la cuenta de cada moneda antes del primer gasto, solicitud, pago o compra que paga el cliente.
- **H2.** Un gasto sin ticket queda Pendiente de aceptación aunque venga de una solicitud aprobada.
- **H3.** "Supera el umbral" es estricto. Rechazar una solicitud exige motivo.
- **H4.** Pagos y depósitos de cualquier monto, imputados del gasto más viejo al más nuevo.
- **H5.** El saldo se calcula. Un gasto queda Pagado cuando los créditos lo cubren.
- **H7.** El ajuste por obra es un umbral y un mínimo absolutos. El aviso de reposición sale una vez por cruce.
- **H8.** Administración devuelve el saldo a favor, con comprobante. **H9** define "liquidada".
- **H10.** Los avisos van al titular (y a quien subió el comprobante).
- **H11.** Las acciones admitidas dependen del estado de la obra.
- **H12.** El ticket puede ser foto o PDF y va en la carpeta del cliente.
- **H13.** Administración registra pagos en efectivo con recibo firmado.
- **H14.** El gasto de una compra de la 009 no lleva "a nombre de".
- **H16.** Un pago validado después de la cancelación no rehace la liquidación.
- **Sin resolver:** la corrección de un gasto mal cargado y la anulación de recibos de la cuenta. Quedan para una enmienda.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): umbral global con ajuste por obra |
| 2026-12-27 | Clarificación con el usuario: pago del saldo, compras de la 009, cancelación, modalidad, rechazo y parámetros (reglas 2, 5, 6; CA-1.1, 1.2, 2.1, 2.4, 2.5, 3.2, 4.3, 5.1, 5.2, 7.2) |
| 2026-12-27 | Spec aprobada por el usuario |
| 2026-12-28 | Decisiones del plan (§11), delegadas en modo automático | Claude |
