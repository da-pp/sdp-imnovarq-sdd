# Tareas 005: Obras, ficha técnica y checklist del cliente

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados · rutas: `backend/`, `web/`

## Fase 1 — Preparación
- [x] T001 Modelo Prisma de obras, fichas técnicas, historial, checklist, cambios de estado y liquidaciones de cancelación — archivos: `backend/prisma/schema.prisma` — cubre: RF-1, RF-2, RF-4, RF-6, RF-7
- [x] T002 [P] Puertos con implementación segura por defecto: `DocumentosPort`, `GeneradorTareasPort`, `CronogramaArmadoPort`, `TareasAsignadasPort`, `DisenoCerradoPort`, `ComprometidoPort` — archivos: `backend/src/modules/obras/puertos/` — cubre: RF-1, RF-5, RF-7

## Fase 2 — Tests (primero deben fallar)
- [x] T003 [P] Tests de la máquina de estados de la obra, incluidas todas las transiciones prohibidas — archivos: `backend/test/unit/obra-estados.spec.ts` — cubre: RF-5, RF-6, RF-7
- [x] T004 [P] e2e creación por `SenaValidada`: obra, ficha prellenada, carpetas, checklist; idempotencia — archivos: `backend/test/e2e/obra-creacion.e2e-spec.ts` — cubre: RF-1, RF-2
- [x] T005 [P] e2e ficha técnica: edición e historial — archivos: `backend/test/e2e/ficha-tecnica.e2e-spec.ts` — cubre: RF-2
- [x] T006 [P] e2e equipo: diseñador opcional y obra sin diseño — archivos: `backend/test/e2e/obra-equipo.e2e-spec.ts` — cubre: RF-3
- [x] T007 [P] e2e checklist: carga, completado por el cliente, recordatorios — archivos: `backend/test/e2e/checklist.e2e-spec.ts` — cubre: RF-4
- [x] T008 [P] Tests de condiciones de inicio con puertos simulados; e2e inicio bloqueado y exitoso con evento `ObraIniciada` — archivos: `backend/test/e2e/obra-inicio.e2e-spec.ts` — cubre: RF-5
- [x] T009 [P] e2e suspender y reanudar con motivo visible u oculto para el cliente — archivos: `backend/test/e2e/obra-suspension.e2e-spec.ts` — cubre: RF-6
- [x] T010 [P] Tests del cálculo de saldo de cancelación por moneda; e2e propuesta y confirmación por Administración — archivos: `backend/test/e2e/obra-cancelacion.e2e-spec.ts` — cubre: RF-7
- [x] T011 [P] Tests de visibilidad de la carpeta de obra por perfil y del dashboard — archivos: `backend/test/visibilidad/obras.spec.ts` — cubre: RF-8

## Fase 3 — Implementación núcleo
- [x] T012 Módulo `obras`: máquina de estados y registro de cambios — archivos: `backend/src/modules/obras/` — cubre: RF-5, RF-6, RF-7
- [x] T013 Suscriptor de `SenaValidada`: creación idempotente, ficha prellenada, carpetas fijas mínimas y checklist — archivos: `backend/src/modules/obras/creacion/` — cubre: RF-1
- [x] T014 Ficha técnica con historial y exposición de horarios y reglamento — archivos: `backend/src/modules/obras/ficha/` — cubre: RF-2
- [x] T015 Equipo de la obra y notificaciones de asignación — archivos: `backend/src/modules/obras/equipo/` — cubre: RF-3
- [x] T016 Checklist con recordatorios y `ChecklistCompletoPort` — archivos: `backend/src/modules/obras/checklist/` — cubre: RF-4
- [x] T017 `CondicionesInicio` e inicio con evento `ObraIniciada` — archivos: `backend/src/modules/obras/inicio/` — cubre: RF-5
- [x] T018 Suspender y reanudar con eventos — archivos: `backend/src/modules/obras/suspension/` — cubre: RF-6
- [x] T019 Cancelación con liquidación por moneda y confirmación por Administración (recibo vía 004) — archivos: `backend/src/modules/obras/cancelacion/` — cubre: RF-7
- [x] T020 Consultas de carpeta de obra, lista y dashboard por perfil — archivos: `backend/src/modules/obras/consultas/` — cubre: RF-8

## Fase 4 — Integración (web)
- [x] T021 [P] Lista de obras como carpetas en un estante y carpeta de obra con pestañas por perfil — archivos: `web/app/obras/` — cubre: RF-8
- [x] T022 [P] Ficha técnica editable con historial — archivos: `web/app/obras/[id]/ficha/` — cubre: RF-2
- [x] T023 [P] Checklist: edición de la Arquitecta y carga mobile-first del cliente — archivos: `web/app/obras/[id]/checklist/`, `web/app/mi-obra/checklist/` — cubre: RF-4
- [x] T024 Panel de inicio con condiciones y links; suspender, reanudar y cancelar con deslizar para confirmar — archivos: `web/app/obras/[id]/estado/` — cubre: RF-5, RF-6, RF-7
- [x] T025 [P] Dashboard global de la Arquitecta — archivos: `web/app/dashboard/` — cubre: RF-8
- [x] T026 e2e Playwright: seña validada crea la obra y la Arquitecta ve las condiciones de inicio — archivos: `web/tests/obras.spec.ts` — cubre: RF-1, RF-5 — escrita (W `64e0444`), sin correr: falta migrar la base de desarrollo (N-013)

## Fase 5 — Pulido
- [x] T027 [P] Estados vacíos y lenguaje sin jerga para el cliente en el resumen ("Tu obra va al 62%") — archivos: `web/app/mi-obra/` — cubre: RF-8
- [x] T028 [P] Documentar endpoints en OpenAPI — archivos: `backend/src/modules/obras/` — cubre: —

## Fase 6 — Correcciones de la verificación (verification.md del 2026-12-09)
- [x] T029 Historial de estados de la obra: `GET /obras/{id}/cambios-estado` (el cliente ve solo los cambios con motivo visible; el resto, todos) y su vista en la carpeta y en «Mi obra» — archivos: `backend/src/modules/obras/estado/`, `web/app/(estudio)/obras/[id]/`, `web/app/(estudio)/mi-obra/` — cubre: CA-6.1, Constitución IV (M1)
- [x] T030 Administración no ve ni descarga las fotos del relevamiento en la ficha técnica — archivos: `backend/src/modules/obras/ficha/` — cubre: Constitución II, permisos.md (M2)
- [x] T031 Vista de Sis: total por moneda de los presupuestos de obras iniciadas — archivos: `backend/src/modules/obras/consultas/` — cubre: spec §3, permisos.md (M3)
- [x] T032 Trazabilidad y concurrencia: adjunto de la ficha en el historial; ficha no editable con la obra cancelada o cerrada; `PATCH /obras/{id}` incrementa `version`; quitar un ítem completado por el cliente se rechaza — archivos: `backend/src/modules/obras/` — cubre: CA-2.4, Constitución IV (B1, B2, B8)
- [x] T033 Recordatorios del checklist idempotentes por ítem y momento; «el cliente ve el motivo» desmarcado por defecto — archivos: `backend/src/modules/obras/checklist/`, `web/app/(estudio)/obras/[id]/estado/` — cubre: CA-4.3, Constitución II (B4, B5)
- [x] T034 Tests faltantes: invocación de los puertos de documentos y tareas al crear la obra, garantía desde las variables del presupuesto, liquidación en USD — archivos: `backend/test/e2e/` — cubre: CA-1.2, CA-1.3, CA-7.2 (B9)

## Fase 7 — Pedidos de la revisión (N-017, 09/12/2026)
- [x] T035 Al cancelar una obra, sus cuotas pendientes se anulan (dejan de recordarse y de figurar en morosos) — archivos: `backend/src/modules/obras/cancelacion/`, `backend/src/modules/cobros/` — cubre: CA-7.2
- [ ] T036 Cobro final como cuota «Saldo por cancelación» y devolución con constancia numerada; liquidación Saldada (plan §cancelar) — archivos: `backend/src/modules/obras/cancelacion/`, `backend/src/modules/cobros/`, `web/app/(estudio)/obras/[id]/estado/` — cubre: CA-7.2

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 | T001, T002, T013, T026 | T004 |
| RF-2 | T001, T014, T022 | T004, T005 |
| RF-3 | T015 | T006 |
| RF-4 | T001, T016, T023 | T007 |
| RF-5 | T002, T012, T017, T024, T026 | T003, T008 |
| RF-6 | T001, T012, T018, T024 | T003, T009 |
| RF-7 | T001, T002, T012, T019, T024 | T003, T010 |
| RF-8 | T020, T021, T025, T027 | T011 |

## Dependencias
- Requiere 001 a 004. T002 depende de T001. Cada tarea de Fase 3 depende de su test.
- Los puertos de T002 se completan en 006 (cronograma), 007 (tareas), 008 (diseño), 009 y 014 (comprometido) y 017 (documentos).
