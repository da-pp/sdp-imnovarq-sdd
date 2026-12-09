# Verificación 004: Cobros, cuotas y recibos

- **Fecha:** 2026-12-09
- **Rama:** `night/2026-12-08` (backend y web)
- **Resultado global (antes de la fase 6):** ⚠️ Cumple con observaciones. Ningún criterio «no cumple». Bloqueaban el cierre un hallazgo alto (H1) y tres medios (H2–H4). Los desvíos N-002 a N-014 están documentados en `DECISIONES.md`.

## Criterios de aceptación

Recuento: ✅ 25 · ⚠️ 6 · ❔ 1 (no verificable) · ❌ 0.

| Criterio | Estado | Evidencia |
|---|---|---|
| CA-1.1 | ✅ | `comprobantes.service.ts:283-297`; e2e `comprobantes:86, 110`, `estado-de-cuenta:161-238` |
| CA-1.2 | ✅ | `comprobantes.service.ts:303-354`; e2e `comprobantes:134, 231, 249`; faltaba el test del tope de 10 MB (H12) |
| CA-1.3 | ⚠️ N-006 | Estado Subido y email a Administración (`comprobantes.service.ts:345, 390-425`); el aviso en la app llega con la 018 |
| CA-1.4 | ✅ | `acceso.ts:45-60`; e2e `comprobantes:194, 203` |
| CA-2.1 | ✅ | `comprobantes.service.ts:68-119`; web `por-validar.tsx`; e2e `validacion:67` |
| CA-2.2 | ✅ | `comprobantes.service.ts:127-226`, `pagos/registro.ts`; e2e `validacion:85, 167, 185, 308` |
| CA-2.3 | ✅ | `comprobantes.service.ts:229-280, 357-387`; e2e `validacion:203, 241` |
| CA-2.4 | ✅ | `MONTO_INSUFICIENTE` (`comprobantes.service.ts:181`); e2e `validacion:133` |
| CA-3.1 | ✅ | `sena/sena.ts:31-53`; e2e `sena:31`, `obra-creacion:71` |
| CA-3.2 | ✅ | e2e `sena:41, 52` |
| CA-3.3 | ⚠️ | Se emite `AdicionalValidado`, sin consumidor hasta la spec de adicionales (H5, N-021) |
| CA-3.4 | ⚠️ | Fechas relativas calculadas (`sena.ts:59-84`); el cronograma es de la 006 |
| CA-4.1, CA-4.2 | ✅ | `pagos.service.ts:56-148`, `registro.ts`; e2e `pago-manual:61-166` |
| CA-5.1 | ⚠️ | Numeración correlativa (`numeracion.ts`); formato y plantilla fijos, se configuran con la 020 (H6, N-021) |
| CA-5.2, CA-5.3, CA-5.4 | ✅ | `workers/pdf/plantillas/recibo-oscura.ts`, `recibos.service.ts:113-216`; e2e `recibos:70, 94, 111, 165` |
| CA-6.1 | ✅ (puerto 006) | `disparadores.service.ts:119-151`; e2e `cuotas-hito:148` |
| CA-6.2, CA-6.3 | ✅ | e2e `cuotas-hito:81-137`, `cuotas:102` |
| CA-7.1, CA-7.2, CA-7.3 | ✅ N-008 | `plan/plan-en-curso.service.ts`; e2e `plan-en-curso:92-228` |
| CA-8.1 | ✅ N-004 | `jobs/barrido.service.ts:83-128`; e2e `recordatorios-cuotas:57, 79` |
| CA-8.2, CA-8.3 | ✅ N-003 | `barrido.service.ts:131-224`, `jobs/morosos.ts`; e2e `recordatorios-cuotas:98-168` |
| CA-9.1 | ❔ | Avance certificado de la 007 (`AvanceCertificadoNulo`) |
| CA-9.2 | ⚠️ | El backend lo expone al cliente; la web del cliente no lo mostraba (H4) |
| CA-9.3 | ✅ N-010 | `avance/comparacion.ts`; e2e `ejecutado-pagado:90, 109`; texto invertido en la web (H3) |
| CA-10.1 | ✅ | Monedas separadas en cuotas, pagos y saldos; e2e `estado-de-cuenta:64, 124` |
| CA-11.1 | ✅ | `estado-de-cuenta.ts:60-119`, web `mis-pagos.tsx`; Playwright T029 |

## Constitución y RNF

- **II Visibilidad:** ✅ (`cobros-visibilidad.e2e-spec.ts`, `test/visibilidad/cobros.spec.ts`). Observación: el cliente recibe ids internos de quien revisó o registró (N-021).
- **IV Trazabilidad:** ⚠️ No se auditaban los cambios de cuentas bancarias y CBU (H1).
- **VI Idempotencia:** ✅ por `id` en el cuerpo (no el header `Idempotency-Key` del plan, N-021).
- **VIII Configurable:** ⚠️ umbral y días documentados (N-004, N-010); formato del recibo en N-021.
- **Montos exactos, OpenAPI, almacenamiento, calidad:** ✅

## Hallazgos

| Id | Severidad | Hallazgo | Resolución |
|---|---|---|---|
| H1 | Alta | Alta y edición de cuentas bancarias sin auditoría | T032 |
| H2 | Media | Comprobantes subidos huérfanos tras un pago manual o una validación parcial | T033 |
| H3 | Media | Texto invertido del indicador en la pantalla de la Arquitecta | T034 |
| H4 | Media | El cliente no ve ejecutado contra pagado | T034 |
| H5 | Baja | Sin consumidor de `adicional-validado` | N-021 |
| H6 | Baja | Formato y plantilla del recibo fijos | N-021 |
| H7 | Baja | Rechazar todo en una cuota vencida la volvía Habilitada | T035 |
| H8 | Baja | Año del recibo en hora del servidor | T035 |
| H9 | Baja | El rechazo no le llegaba al titular si subió un contacto | T035 |
| H10 | Baja | Archivo huérfano si la transición falla en carrera | N-021 |
| H11 | Baja | Contacto de varios clientes en Mis pagos recibe VALIDACION | N-021 |
| H12 | Baja | Sin test del tope de 10 MB | T036 |
| H13 | Baja | Desvíos menores del plan sin documentar | N-021 |
| H14 | Baja | La Arquitecta no tiene en la web la vista de morosos | N-021 |

## Re-verificación tras la fase 6 (2026-12-09)

| Tarea | Commits | Estado |
|---|---|---|
| T032 (H1) | B `ddd6e55` | ✅ e2e `estado-de-cuenta` (CUENTA_BANCARIA_CREADA/EDITADA con antes y después) |
| T033 (H2) | B `0d3b45f` | ✅ e2e `pago-manual` y `validacion` |
| T034 (H3, H4) | W `bd693e7` | ✅ texto corregido; Mis pagos muestra % ejecutado y % pagado por presupuesto |
| T035 (H7–H9) | B `ed23ce9` | ✅ e2e `validacion` (vencida y aviso al titular); H8 sin test propio |
| T036 (H12) | B `c459658` | ✅ e2e `comprobantes` (10 MB, +1 byte, 413) |

**Resultado tras la fase 6:** ✅ cumple en todo lo que depende de esta spec. Lo parcial que queda espera a otras specs (CA-1.3 → 018, CA-3.3 → adicionales, CA-3.4 → 006, CA-5.1 → 020, CA-9.1 → 007). T029 (Playwright) pasa con la base de desarrollo migrada (W `07e719b`). Al correrlo aparecieron dos bugs, ya corregidos:
- Las cuotas no se creaban si el cliente abría el link antes de aceptar (B `fc233e4`, N-022).
- El panel y morosos mostraban al cliente solo con el nombre de pila (B `a2a83b0`).
