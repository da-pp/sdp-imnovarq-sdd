# Verificación 012: Gastos del cliente

- **Fecha:** 2026-12-28 (modo automático)
- **Resultado global:** ✅ Cumple. El verificador dio "aprobado con observaciones" y las observaciones R1–R5 se corrigieron en T019. Los 20 CA tienen código y test e2e. El Playwright del flujo completo pasó dos corridas seguidas.

## Criterios de aceptación
| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| CA-1.1 | ✅ | `gastos-cliente/cuentas/cuentas.service.ts`; UNIQUE (obra, moneda); e2e `gastos-cliente-cuentas` |
| CA-1.2 | ✅ | `SALDO_NO_CERO` (T019: también con comprobantes por validar); historial y auditoría; e2e `gastos-cliente-cuentas` |
| CA-2.1 | ✅ | Ticket foto (sin EXIF) o PDF en la carpeta del cliente; e2e `gastos-cliente-gastos` |
| CA-2.2 | ✅ | Cargado suma al saldo; unit `saldo.spec.ts`; e2e |
| CA-2.3 | ✅ | Sin ticket queda Pendiente de aceptación; e2e `gastos-cliente-gastos` |
| CA-2.4 | ✅ | `CuentaClienteReal.cargarCompra` dentro de la transacción de la compra de la 009; e2e `gastos-cliente-compras` (7 casos más la concurrencia de T019) |
| CA-2.5 | ✅ | Rechazado es final y lleva motivo; CHECK en la migración; e2e |
| CA-3.1 | ✅ | Umbral estricto, 409 `APROBACION_PREVIA_REQUERIDA`; e2e `gastos-cliente-solicitudes` |
| CA-3.2 | ✅ | `montoEstimado` frente al monto real; e2e |
| CA-4.1 | ✅ | Vista del cliente por moneda; e2e `gastos-cliente-visibilidad` |
| CA-4.2 | ✅ | El titular o un contacto Completo decide; e2e |
| CA-4.3 | ✅ | Circuito de la 004 con serie REC compartida, PDF, imputación a Pagado; e2e `gastos-cliente-pagos` (la 004 no cambia) |
| CA-5.1 | ✅ | Depósito al fondo y descuento; e2e |
| CA-5.2 | ✅ | Aviso de reposición una vez por cruce; e2e |
| CA-6.1 | ✅ | Compra directa de la 009 sin cambios; enlace en el portal; e2e |
| CA-7.1 | ✅ | `liquidada` lista para la 019; devolución con tope; e2e `gastos-cliente-liquidacion` |
| CA-7.2 | ✅ | Saldo por moneda en la cancelación, calculado dentro de la transacción con la obra bloqueada (T019, e2e de concurrencia) |

## Reglas y decisiones
Se cumplen las reglas 1–6 y H1–H16. H16 queda como hueco declarado: un pago validado después de la cancelación no rehace la liquidación. La web muestra en esas obras "El saldo se liquidó en la cancelación de la obra." (T019).

## Requisitos no funcionales y constitución
| Requisito | Estado | Nota |
|-----------|--------|------|
| Visibilidad en el backend | ✅ | `@Requiere` en los 17 endpoints. Ninguna respuesta al cliente trae ids internos; el e2e también recorre las respuestas de las acciones (T019). |
| Auditoría | ✅ | 12 acciones con contexto |
| Montos exactos | ✅ | `decimal.ts`, serializadores, `openapi-ids.spec` |
| Mobile-first | ✅ | Playwright en celular |
| Constitución VIII | ⚠️ justificado | Parámetros por variable de entorno hasta la 020 (N-054) |

## Desviaciones y pendientes
- **Sin resolver, para una enmienda (spec §11):** la corrección de un gasto mal cargado y la anulación de recibos de la cuenta.
- **Contrato (N-056):** se renombraron los controladores porque repetían `operationId` con caja chica. Un test de arquitectura lo impide.

## Ejecución de tests
```
backend  unit 1013/1013; lint sin errores (3 avisos previos); prettier limpio
backend  e2e completo 1162/1162 (antes de T019); después de T019, los e2e
         de gastos-cliente, obra-cancelacion, obra-liquidacion,
         materiales-compras, openapi y contrato: 92/92
backend  e2e completo después de T019: 1165/1165 en 130 archivos
web      unit 320/320; typecheck, lint y build OK
web      playwright gastos-cliente.spec.ts 2/2 seguidas; materiales.spec.ts 7/7
```
