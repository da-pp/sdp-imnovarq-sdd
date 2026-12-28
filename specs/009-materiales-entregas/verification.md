# Verificación 009: Materiales y entregas

- **Fecha:** 2026-12-28 (modo automático)
- **Resultado global:** ✅ Cumple. La primera pasada dio ⚠️ (25 de 29 CA) con un riesgo alto (H1). Las correcciones T026–T030 cerraron los cuatro CA parciales y el riesgo; cada una tiene su test.

## Criterios de aceptación
| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| CA-1.1 | ✅ (T028) | `materiales/pedidos/pedidos.service.ts` (cargar, sugerencias); `<datalist>` en `web/app/(estudio)/mis-tareas/[id]/materiales.tsx`; e2e `materiales-pedidos`. **Falta:** sugerencias de la partida en los encargos (→ T028). |
| CA-1.2 | ✅ | Evento de pedidos cargados y consumidor `materiales-avisos`; e2e `materiales-pedidos`, `materiales-avisos`. |
| CA-1.3 | ✅ | `PedidosMaterial.mios`; e2e `materiales-pedidos` (el contratista ve el rechazo). |
| CA-1.4 | ✅ | Migración `20261228010000_materiales_entregas`; e2e `materiales-migracion`. |
| CA-2.1 | ✅ | Pendientes por obra; bloque del tablero `web/components/materiales/bloque-tablero.tsx`; e2e `materiales-pedidos`. |
| CA-2.2 | ✅ | Aprobar y rechazar; unit `estados.spec.ts`; e2e `materiales-pedidos`. |
| CA-3.1 | ✅ | `materiales/compras/compras.service.ts` (registrar); e2e `materiales-compras`. |
| CA-3.2 | ✅ | Entrega EN_TRANSITO con aviso al receptor; e2e `materiales-compras`. |
| CA-3.3 | ✅ | 422 `PEDIDOS_DE_OTRA_OBRA`, 409 si el pedido no está aprobado; e2e `materiales-compras`. |
| CA-3.4 | ✅ | Puerto `APROBACION_COMPRA_CLIENTE` nulo y evento para la 012; e2e `materiales-compras`. |
| CA-3.5 | ✅ | `GET /compras`; la web no suma monedas distintas; e2e `materiales-compras`, `materiales-visibilidad`. |
| CA-3.6 | ✅ | Subida tus con `sinMetadatos`; comprobante posterior; e2e `materiales-compras` (inestable con carga → T030). |
| CA-4.1 | ✅ (T027) | Foto obligatoria y sin EXIF; e2e `materiales-recepcion`. **Falta:** que reciban el contratista de la tarea (no solo el designado) y el contacto Completo (→ T027). |
| CA-4.2 | ✅ | Guarda del inicio dentro de la transacción; e2e `materiales-recepcion`; unit `habilitacion.spec.ts`. |
| CA-4.3 | ✅ | Reposición vinculada; e2e `materiales-recepcion`. |
| CA-4.4 | ✅ | "Puede iniciar igual", auditado; e2e `materiales-recepcion`; Playwright. |
| CA-4.5 | ✅ | El pedido rechazado no cuenta; e2e `materiales-recepcion`. |
| CA-5.1 | ✅ | `EntregasTareaReal` y consumidor `cronograma`; e2e `materiales-atrasos`; unit `restriccion.spec.ts`. |
| CA-5.2 | ✅ (T030) | La tarea no cambia de estado y el motivo es genérico. **Falta:** un e2e propio de los avisos de tareas movidas y fin cambiado (→ T030). |
| CA-6.1 | ✅ | Semana con entregas; e2e `materiales-agenda`; Playwright. |
| CA-6.2 | ✅ | Contactos de la obra o del cliente; e2e `materiales-agenda`. |
| CA-6.3 | ✅ | Franjas contra la ficha y motivo auditado; e2e `materiales-agenda`; unit `franjas`. |
| CA-7.1 | ✅ (T029) | Compra directa con factura; e2e `materiales-directas`. **Falta:** recibir una directa "Con faltantes" (→ T029). |
| CA-7.2 | ✅ | `strictObject` sin monto; e2e `materiales-directas`. |

## Reglas de negocio
| Regla | Estado | Nota |
|-------|--------|------|
| 1. El contratista pide, la Arquitecta aprueba y compra | ✅ | `dominio/estados.ts`; e2e. |
| 2. Ninguna tarea inicia sin sus materiales | ✅ (T026) | Se cumple, pero con H1: cancelar una entrega de compra deja la tarea sin salida (→ T026). |
| 3. Estados | ✅ | Coinciden con `estados.md`; unit `estados.spec.ts`. |
| 4. Un solo registro de pedidos | ✅ | e2e `materiales-migracion`. |
| 5. Decimal y moneda, sin sumar | ✅ | `numeric(14,2)`; la web suma en centavos por moneda. |
| 6. Avisos solo por email | ✅ | NOTIFICADOR. |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Visibilidad en el backend | ✅ | `vistas.ts`; e2e `materiales-visibilidad` (recorre el JSON en profundidad). |
| Auditoría | ✅ | Registrada dentro de la transacción en cada acción crítica. |
| Montos exactos | ✅ | Decimal y string validado. |
| Concurrencia | ✅ | `FOR UPDATE` más `version`. |
| Offline (ids del cliente) | ✅ | Compras, directas y pedidos idempotentes. |
| Rendimiento y accesibilidad | ➖ | Sin prueba automática; Playwright en celular. |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I–VII, IX–XI | ✅ | Ver el informe del verificador. |
| VIII | ⚠️ justificado | Límites por variable de entorno hasta la 020 (plan §11). |

## Tareas pendientes y desviaciones
Todas las correcciones quedaron hechas (T026–T030 marcadas). Ninguna tarea queda pendiente.

- **T026 (H1, alto):** al cancelar una entrega COMPRA o REPOSICION, sus pedidos pasan a una reposición sin fecha.
- **T027 (H2 y H3):** reciben también el contratista con tareas en la entrega y el contacto Completo cuando recibe el cliente.
- **T028 (H4):** sugerencias de la partida en los encargos.
- **T029 (H5):** una compra directa se puede recibir "Con faltantes", con detalle en texto libre.
- **T030 (H6–H9):** timeout del e2e inestable; log si el recálculo no corre; la directa reprogramada conserva quién recibe; e2e de los avisos de CA-5.2.
- **H10:** la migración `permisos_base_27_12` alinea permisos de otras specs (010, 011, 013, 015) con `permisos.md`. Queda registrado en DECISIONES (N-032).
- **H11:** la pestaña vive en `web/components/materiales/materiales-obra.tsx`, montada desde `carpeta.tsx` (la ruta de T021 se corrigió).

## Ejecución de tests
```
backend  npx vitest run (unit)                 663/663
backend  npx vitest run src/modules/materiales  60/60
backend  e2e test/e2e/materiales*               41/42 con la suite completa en paralelo (timeout); solo: OK
web      npx vitest run                         198/198; lint y build OK
web      playwright materiales.spec.ts          7/7; tareas 7/7; cronograma 8/8

Después de T026–T030:
backend  unit 663/663; lint sin errores (3 avisos previos, de otros archivos); prettier limpio
backend  e2e materiales-recepcion, -pedidos, -directas, -visibilidad, -atrasos, -compras: todos pasan
backend  suite e2e completa (antes de las correcciones): 980/982; los 2 fallos (clientes-ficha, más timeouts
         de hooks en outbox-descartes y sena) pasan corridos solos (carga de la suite en paralelo)
web      unit materiales 14/14; lint y build OK; playwright materiales.spec.ts 7/7
```
