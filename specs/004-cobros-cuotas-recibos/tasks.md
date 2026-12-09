# Tareas 004: Cobros, cuotas y recibos

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados · rutas: `backend/`, `web/`

## Fase 1 — Preparación
- [x] T001 Modelo Prisma de cuotas, comprobantes, pagos, recibos, cambios del plan y cuentas bancarias del estudio — archivos: `backend/prisma/schema.prisma` — cubre: RF-1, RF-2, RF-5, RF-7, RF-10
- [x] T002 [P] Plantilla HTML de recibo y numeración `REC-AAAA-NNNN` sobre la secuencia común — archivos: `backend/templates/recibo-oscura.hbs`, `backend/src/modules/numeracion/` — cubre: RF-5
- [x] T003 [P] Puertos `HitosPort` y `AvanceCertificadoPort` con implementación nula — archivos: `backend/src/modules/cobros/puertos/` — cubre: RF-6, RF-9

## Fase 2 — Tests (primero deben fallar)
- [x] T004 [P] Tests de la máquina de estados de la cuota — archivos: `backend/test/unit/cuota-estados.spec.ts` — cubre: RF-1, RF-2, RF-8
- [x] T005 [P] e2e subida de comprobantes por cliente y contacto completo; datos bancarios por moneda — archivos: `backend/test/e2e/comprobantes.e2e-spec.ts` — cubre: RF-1
- [x] T006 [P] e2e validación: suma suficiente, insuficiente en espera, rechazo con motivo, recibo emitido — archivos: `backend/test/e2e/validacion.e2e-spec.ts` — cubre: RF-2, RF-5
- [x] T007 [P] e2e seña completa emite `SenaValidada`; adicional emite `AdicionalValidado`; fechas relativas calculadas — archivos: `backend/test/e2e/sena.e2e-spec.ts` — cubre: RF-3
- [x] T008 [P] e2e pago manual en efectivo y transferencia — archivos: `backend/test/e2e/pago-manual.e2e-spec.ts` — cubre: RF-4
- [x] T009 [P] e2e numeración correlativa, anulación con motivo y reemisión; snapshot del recibo — archivos: `backend/test/e2e/recibos.e2e-spec.ts` — cubre: RF-5
- [x] T010 [P] e2e cuotas por hito de evento y por fecha; unit con `HitosPort` simulado — archivos: `backend/test/e2e/cuotas-hito.e2e-spec.ts` — cubre: RF-6
- [x] T011 [P] e2e edición del plan en curso: suma, historial, notificación — archivos: `backend/test/e2e/plan-en-curso.e2e-spec.ts` — cubre: RF-7
- [x] T012 [P] Tests de recordatorios y morosos con reloj simulado — archivos: `backend/test/unit/recordatorios-cuotas.spec.ts` — cubre: RF-8
- [x] T013 [P] Tests de ejecutado contra pagado con avance simulado y alerta por umbral — archivos: `backend/test/unit/ejecutado-pagado.spec.ts` — cubre: RF-9
- [x] T014 [P] e2e cuotas y pagos en USD con saldos separados; estado de cuenta del cliente — archivos: `backend/test/e2e/estado-de-cuenta.e2e-spec.ts` — cubre: RF-10, RF-11
- [x] T015 [P] Tests de visibilidad: Sis, diseñador y contratista sin acceso; cliente solo lo suyo — archivos: `backend/test/visibilidad/cobros.spec.ts` — cubre: RF-1, RF-11

## Fase 3 — Implementación núcleo
- [x] T016 Materialización de cuotas desde `PresupuestoAceptado` y `PlanConfirmado`; máquina de estados — archivos: `backend/src/modules/cobros/cuotas/` — cubre: RF-1, RF-3
- [x] T017 Comprobantes: subida, rechazo, validación por suma con bloqueo optimista e idempotencia — archivos: `backend/src/modules/cobros/comprobantes/` — cubre: RF-1, RF-2
- [x] T018 Pagos manuales — archivos: `backend/src/modules/cobros/pagos/` — cubre: RF-4
- [x] T019 Recibos: emisión en worker, anulación y reemisión — archivos: `backend/src/modules/cobros/recibos/` — cubre: RF-5
- [x] T020 Evento `SenaValidada` / `AdicionalValidado` y cálculo de fechas relativas — archivos: `backend/src/modules/cobros/sena/` — cubre: RF-3
- [x] T021 Disparadores por fecha, hito de evento y hito de cronograma (vía puerto) — archivos: `backend/src/modules/cobros/disparadores/` — cubre: RF-6
- [x] T022 Edición del plan en curso con historial y notificaciones — archivos: `backend/src/modules/cobros/plan/` — cubre: RF-7
- [x] T023 Jobs de recordatorio, vencimiento y lista de morosos — archivos: `backend/src/modules/cobros/jobs/` — cubre: RF-8
- [x] T024 Indicador de ejecutado contra pagado con alerta — archivos: `backend/src/modules/cobros/avance/` — cubre: RF-9
- [x] T025 Estado de cuenta por moneda y cuentas bancarias del estudio — archivos: `backend/src/modules/cobros/estado-de-cuenta/` — cubre: RF-10, RF-11

## Fase 4 — Integración (web)
- [x] T026 [P] Portal del cliente: plan de cuotas, datos para transferir, subir comprobante, recibos — archivos: `web/app/mi-obra/pagos/` — cubre: RF-1, RF-10, RF-11
- [x] T027 [P] Administración: comprobantes por validar con visor, pagos manuales, recibos, hitos de evento, morosos — archivos: `web/app/administracion/cobros/` — cubre: RF-2, RF-4, RF-5, RF-6, RF-8
- [x] T028 [P] Arquitecta: edición del plan en curso e indicador ejecutado contra pagado — archivos: `web/app/obras/[id]/pagos/` — cubre: RF-7, RF-9
- [ ] T029 e2e Playwright: subir comprobante de la seña y validarlo — archivos: `web/tests/cobros.spec.ts` — cubre: RF-1, RF-2, RF-3

## Fase 5 — Pulido
- [x] T030 [P] Deslizar para confirmar en validar y registrar pago — archivos: `web/components/` — cubre: —
- [x] T031 [P] Documentar endpoints en OpenAPI — archivos: `backend/src/modules/cobros/` — cubre: —

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 | T001, T016, T017, T026, T029 | T004, T005, T015 |
| RF-2 | T001, T017, T027, T029 | T004, T006 |
| RF-3 | T016, T020, T029 | T007 |
| RF-4 | T018, T027 | T008 |
| RF-5 | T001, T002, T019, T027 | T006, T009 |
| RF-6 | T003, T021, T027 | T010 |
| RF-7 | T001, T022, T028 | T011 |
| RF-8 | T023, T027 | T004, T012 |
| RF-9 | T003, T024, T028 | T013 |
| RF-10 | T001, T025, T026 | T014 |
| RF-11 | T025, T026 | T014, T015 |

## Dependencias
- Requiere 001 y 003 (eventos de aceptación, worker de PDF).
- T002 y T003 dependen de T001. Cada tarea de Fase 3 depende de su test.
- `HitosPort` se completa en la spec 006 y `AvanceCertificadoPort` en la 007.
