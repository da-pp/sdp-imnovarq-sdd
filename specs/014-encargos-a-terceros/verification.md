# Verificación 014: Encargos a terceros

- **Fecha:** 2026-12-28 (modo automático)
- **Resultado global:** ✅ Cumple.
  - El verificador dio "cumple con observaciones": 15 de 16 CA cumplen, y CA-3.3 cumple con dos huecos de test.
  - Las observaciones R1–R3 y R6–R8 se corrigieron en T019.
  - R4 se decidió como N-075, y R5 quedó documentado en el plan §12.

## Criterios de aceptación
| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| CA-1.1 | ✅ | `presupuestos/esquemas.ts`: proveedor solo en ENCARGO; plazo fijo o relativo, excluyentes. e2e `encargos-presupuesto` y `encargos-proveedores` |
| CA-1.2 | ✅ | `encargos/vistas.ts`: costo y margen solo para la Arquitecta; esquema `EncargoAdministracion` (T019). e2e `encargos-visibilidad` |
| CA-2.1 | ✅ | Solo partidas aceptadas. e2e `encargos-activacion` |
| CA-2.2 | ✅ | `activacion.service.ts` y `dominio/plazo.ts`; hito en el Gantt, la línea de tiempo y la semana. e2e `encargos-activacion` y `encargos-entrega` |
| CA-2.3 | ✅ | Pagado y saldo por moneda con el puerto `CUOTAS_PRESUPUESTO`. e2e `encargos-activacion` |
| CA-3.1 | ✅ | Endpoint `hito-cumplido` de la 004; recibir no habilita la cuota sola. e2e `encargos-hitos` |
| CA-3.2 | ✅ | Programar, reprogramar y recibir; vincular la instalación; Google Calendar. e2e `encargos-entrega` |
| CA-3.3 | ✅ | `primerHabil` (unit), máximo con la 009 (e2e `encargos-cronograma`), feriado y activación antes de generar el cronograma (e2e `encargos-verificacion`, T019) |
| CA-3.4 | ✅ | Recálculo con avisos de tareas movidas y fin cambiado; sin recálculos vacíos (T019). e2e `encargos-entrega` y `encargos-verificacion` |
| CA-4.1 | ✅ | Documentos con versiones y plano de partida por tus, también en el link público. e2e `encargos-documentos` |
| CA-4.2 | ✅ | El Diseñador no ve montos; el contratista ve solo los planos de lo que instala. e2e `encargos-documentos` y `encargos-visibilidad` |
| CA-5.1 | ✅ | Pagos al proveedor: solo Administración, comprobante obligatorio, anulación con motivo. e2e `encargos-pagos-proveedor` |
| CA-5.2 | ✅ | `dominio/margen.ts` por moneda, solo para la Arquitecta. Unit `margen` y e2e |
| CA-6.1 | ✅ | Módulo `proveedores`; CUIT válido y único. Unit `cuit` y e2e `encargos-proveedores` |
| CA-6.2 | ✅ | Un proveedor usado da 409 al borrarlo; se inactiva. e2e `encargos-proveedores` |
| CA-6.3 | ✅ | Las compras de la 009 no cambian. e2e `encargos-proveedores` |

## Reglas, RNF y constitución
- **Reglas 1–4 y H1–H18:** se cumplen.
  - H13: un adicional de otro cliente no se activa.
  - R6: con la obra cancelada tampoco se activa, y una fecha fija pasada queda "a confirmar".
- **Visibilidad (II):**
  - Hay proyecciones por rol con esquemas estrictos.
  - El cliente nunca recibe costo, proveedor ni pagos al proveedor (e2e con recorrido profundo de claves).
- **Auditoría (IV):** las 13 acciones nuevas se registran en la misma transacción.
- **Máquinas de estado:** coinciden con `estados.md` (Encargo, Pago al proveedor y Proveedor).
- **Montos exactos:** se usa `decimal.ts` en margen, cuotas y pagos.
- **Concurrencia:**
  - La activación es idempotente, con un advisory lock y `presupuesto_id` UNIQUE.
  - Las transiciones usan FOR UPDATE más versión.
  - Las carreras sobre índices únicos responden 409 o 422 (T019 R2).
- **N-031:** cada tópico tiene su consumidor. La activación nunca lanza errores, y una reconciliación horaria en lotes de 20 recupera los encargos perdidos por errores transitorios (T019 R1).
- **Permisos:** `parcial: { ADMINISTRACION: ['EDITAR'] }` con su UPDATE (N-070). e2e `encargos-migracion`.
- **API primero (V):** openapi regenerado; los e2e de `openapi` y `contrato` pasan, y los operationIds son únicos.

## Tests
- **Backend unit:** 1339/1339.
- **Backend e2e:**
  - suite completa después de T019: 151 archivos, 1319/1319;
  - después del ajuste de lotes: encargos y cronograma 130/130.
- **Web unit:** 401/401; build sin errores.
- **Playwright** `encargos.spec.ts` (celular): 2/2 seguidas después de T019.

## Observaciones que quedan (enmienda de la spec)
- El cliente ve la fecha de entrega sin la franja horaria.
- Los adicionales de tipo OBRA siguen sin sumar tareas (N-021 H5).
- La liquidación de la 005 no cuenta las cuotas de adicionales (N-020).
- Partidas regeneradas como versión nueva después de la activación.
- No hay vista global de pendientes de encargos, y el proveedor no recibe avisos.
- El contacto externo del proveedor no se elige en la web: no hay lista global de contactos.
- Con la obra cancelada, el evento de Google queda publicado, igual que en la 009.
- **Aprendizaje (N-074):** después de exportar openapi, verificar que una ruta nueva responda en el servidor de desarrollo.
