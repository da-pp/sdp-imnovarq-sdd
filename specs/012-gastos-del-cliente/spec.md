# Spec 012: Gastos del cliente (cuenta corriente y fondo anticipado)

- **Estado:** En revisión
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
| Arquitecta | Carga, solicita aprobación, ve todo |
| Cliente | Ve, acepta, aprueba, paga, registra compras directas |
| Administración | Valida pagos y fondos, reportes |
| Resto | — |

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
2. Sobre el umbral: aprobación previa a la compra.
3. ARS y USD con saldos separados.
4. Saldo liquidado antes del acta.

### RF-1: Elegir modalidad

**Criterios de aceptación**
- **CA-1.1** Por obra, la arquitecta configura (a elección del cliente) **cuenta corriente** o **fondo anticipado**, y la moneda (ARS y/o USD).

### RF-2: Cargar un gasto (Arquitecta)

**Criterios de aceptación**
- **CA-2.1** Cargo concepto, proveedor, monto, moneda, fecha, ticket o foto, y si el comprobante está a nombre del cliente o del estudio.
- **CA-2.2** Con ticket, el gasto queda `Cargado` y suma al saldo.
- **CA-2.3** **Sin ticket**, queda `Pendiente de aceptación` hasta que el cliente lo acepta explícitamente; no suma al saldo hasta entonces.
- **CA-2.4** Un pedido de material comprado con "paga el cliente" (spec 009) se carga solo.

### RF-3: Aprobación previa por monto

**Criterios de aceptación**
- **CA-3.1** Si el gasto supera el umbral (global configurable, por ejemplo $100.000, que la arquitecta puede ajustar en cada obra), antes de comprar envío la solicitud; el cliente aprueba o rechaza; recién aprobado lo puedo cargar como comprado.

### RF-4: El cliente ve y paga

**Criterios de aceptación**
- **CA-4.1** El cliente ve cada gasto con su ticket, y el saldo a favor o en contra por moneda.
- **CA-4.2** Acepta o rechaza gastos sin ticket y aprueba los que superan el umbral.
- **CA-4.3** Paga el saldo con el circuito de comprobante y recibo (spec 004).

### RF-5: Fondo anticipado

**Criterios de aceptación**
- **CA-5.1** El cliente deposita un fondo (circuito de spec 004); los gastos se descuentan.
- **CA-5.2** Cuando el saldo baja de un mínimo configurable, se avisa al cliente que debe reponer.

### RF-6: Compra directa del cliente

**Criterios de aceptación**
- **CA-6.1** El cliente registra lo que compró él (dónde, qué, factura, fecha de entrega); no suma al saldo, pero genera una entrega en la agenda (spec 009).

### RF-7: Liquidación al cierre

**Criterios de aceptación**
- **CA-7.1** El saldo se liquida antes del acta de entrega (spec 019).

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 004, 005, 009
- **La usan:** 019 (liquidación al cierre), 020

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| CuentaCliente | obra, modalidad, moneda, saldo, mínimo de reposición |
| GastoCliente | cuenta, concepto, proveedor, monto, moneda, fecha, comprobante, a nombre de, estado |
| SolicitudAprobacionGasto | cuenta, concepto, monto estimado, estado, respuesta del cliente |
| CompraDirecta | obra, cliente, comercio, detalle, factura, fecha de entrega |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Umbral global o por obra? → **Global con ajuste por obra** (CA-3.1).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): umbral global con ajuste por obra |
