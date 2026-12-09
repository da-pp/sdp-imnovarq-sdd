# Tareas 006: Cronograma (Gantt)

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados · rutas: `backend/` = `../sdp-imnovarq-backend/`, `web/` = `../sdp-imnovarq-web/`
- **Módulo:** `backend/src/modules/cronograma/` (abreviado `cron/`)

## Fase 1 — Preparación
- [x] T001 Modelo Prisma y migración aditiva `…_cronograma`: `cronogramas`, `etapas`, `tareas`, `tareas_items`, `dependencias_tarea`, `ocupaciones_tarea`, `hitos`, `lineas_base`, `feriados` (precarga 2026–2027), `fichas_tecnicas.franjas_ruido`, Diseñador LEER en `cronograma-etapas-hitos` (solo si no existe) — archivos: `backend/prisma/schema.prisma`, `backend/prisma/migrations/…_cronograma/` — cubre: RF-1, RF-2, RF-3, RF-5, RF-7, RF-8, RF-9
- [x] T002 [P] Puertos nuevos con implementación nula: `ENTREGAS_TAREA` (009), `DISPONIBILIDAD_CONTRATISTA` (010), `EJECUCION_TAREAS` (007) — archivos: `backend/src/modules/cronograma/puertos/` — cubre: RF-4, RF-5, RF-6, RF-8, RF-11
- [x] T003 [P] Códigos de error, `TipoMensaje` y plantillas de email nuevos; parámetros por entorno (`CRONOGRAMA_DIAS_POR_VENCER`) — archivos: `backend/src/common/errores/codigos.ts`, `backend/src/common/puertos.ts`, `backend/src/modules/notificaciones-basicas/plantillas.ts`, `backend/test/e2e/apoyo/dobles.ts`, `cron/parametros.ts` — cubre: RF-3, RF-5, RF-9, RF-11
- [x] T004 Esqueleto de módulos: `CronogramaModule`, `CronogramaPuertosModule` (importado por Obras y Cobros, sin ciclos), `ObrasModule` exporta `AccesoObras`, registro en `app.module.ts`, eventos `cron/eventos.ts` — archivos: `cron/*.module.ts`, `backend/src/modules/obras/obras.module.ts`, `backend/src/app.module.ts` — cubre: —

## Fase 2 — Tests (primero deben fallar)
- [x] T005 [P] Unit del calendario: turnos de lunes a viernes, sábado de 5 h por modalidad, domingos y feriados, días bloqueados, franjas permitidas (contención total), franjas de ruido (null y []), sábado excluido por la ficha, día completo con un solo turno — archivos: `cron/motor/calendario.spec.ts` — cubre: RF-1 (CA-1.3, 1.6, 1.7), RF-2 (CA-2.1–2.4)
- [x] T006 [P] Unit de `programar`: ejemplo de 32 h, cascada fin a inicio por turno, ciclo → `DEPENDENCIA_CIRCULAR`, tarea sin duración y sus sucesoras, `noAntesDe`, entrega de materiales, horizonte → `TAREA_SIN_TURNOS`, conflictos de contratista (2 obras por día, día completo, sábado) — archivos: `cron/motor/programar.spec.ts` — cubre: RF-1, RF-3, RF-4, RF-5
- [x] T007 [P] Unit de ruta crítica, días hábiles entre fechas y suma de días hábiles — archivos: `cron/motor/ruta-critica.spec.ts`, `cron/motor/dias-habiles.spec.ts` — cubre: RF-6 (CA-6.3, 6.4), RF-7
- [x] T008 [P] Unit de reglas de generación: agrupación por rubro y ambiente, Σ(cantidad/rendimiento)×8, sin rendimiento → sin duración, etapas por `etapaDefecto` ordenadas, dependencias por defecto entre etapas, encargos (una tarea por partida) — archivos: `cron/generacion/reglas.spec.ts` — cubre: RF-1 (CA-1.1, 1.2, 1.4), RF-8 (CA-8.1)
- [x] T009 [P] e2e generación y eventos de obra: seña validada → obra → tareas y etapas; idempotencia; `POST …/generar` para obra previa y `CRONOGRAMA_YA_GENERADO`; `obra.creada` e `obra.iniciada` de la misma obra se procesan sin descartes; armado bloquea y permite iniciar — archivos: `backend/test/e2e/cronograma-generacion.e2e-spec.ts` — cubre: RF-1 (CA-1.1, 1.8), RF-7 (CA-7.1)
- [x] T010 [P] e2e cambios del Gantt: vista, `simular` no persiste, versión → `CRONOGRAMA_MODIFICADO`, mover y estirar con cascada, modalidad y ruidosa, dependencias (ciclo y entre obras → 422), crear, eliminar y asignar ítems, etapas (renombrar, mover tarea, fechas), `fechaFinEstimada` actualizada, estados de obra no editables — archivos: `backend/test/e2e/cronograma-cambios.e2e-spec.ts` — cubre: RF-1 (CA-1.3–1.5), RF-3, RF-6 (CA-6.1, 6.2), RF-8 (CA-8.2)
- [x] T011 [P] e2e contratista en varias obras: 409 `CONFLICTO_CONTRATISTA` con obra, tarea, fecha y turno; dos lotes concurrentes sobre el mismo contratista; recálculo externo guarda y marca el conflicto — archivos: `backend/test/e2e/cronograma-contratistas.e2e-spec.ts` — cubre: RF-5
- [x] T012 [P] e2e calendario: ABM de feriados por Sistema con auditoría, lectura del personal, 403 al resto, `FERIADO_DUPLICADO`, feriado nuevo recalcula; PATCH de horarios o franjas de ruido de la ficha recalcula; entrega simulada (puerto) mueve y arrastra — archivos: `backend/test/e2e/cronograma-calendario.e2e-spec.ts` — cubre: RF-2, RF-4
- [x] T013 [P] e2e línea base: iniciar crea la 1 una sola vez (reintento); suspender y reanudar corre las pendientes y crea la 2 con texto por tipo; alta manual con motivo; historial; el cliente ve fecha y texto — archivos: `backend/test/e2e/cronograma-linea-base.e2e-spec.ts` — cubre: RF-7, RF-6 (CA-6.4)
- [x] T014 [P] e2e hitos y cuotas: cuota no vinculable → 422; cuota única por hito; aprobar → `cronograma.hito-aprobado` → cuota HABILITADA y aviso; `HITO_YA_APROBADO`; barrido de respaldo; hitos de cobro para Administración — archivos: `backend/test/e2e/cronograma-hitos.e2e-spec.ts` — cubre: RF-9
- [x] T015 [P] e2e visibilidad por perfil: línea de tiempo del cliente (etapas, hitos, fin, sin tareas ni costos), diseñador (etapas y fin, sin hitos), contratista previsto (solo fecha y nombre de obra), semana de la Arquitecta, agenda del contratista, 403 a los demás — archivos: `backend/test/e2e/cronograma-visibilidad.e2e-spec.ts` — cubre: RF-6 (CA-6.5), RF-8 (CA-8.3), RF-10
- [x] T016 [P] e2e alertas: aviso al contratista el día de obra anterior (sábado para el lunes), idempotente; reprogramar con línea base avisa a contratistas afectados y al cliente si cambia el fin; sin línea base no avisa; CA-11.1 con puerto 007 simulado — archivos: `backend/test/e2e/cronograma-alertas.e2e-spec.ts` — cubre: RF-11, RF-4 (CA-4.2)

## Fase 3 — Implementación núcleo
- [x] T017 Motor: calendario y días hábiles — archivos: `cron/motor/calendario.ts`, `cron/motor/dias-habiles.ts` — cubre: RF-1, RF-2
- [x] T018 Motor: `programar` (orden topológico, asignación por turno, conflictos) y ruta crítica — archivos: `cron/motor/programar.ts`, `cron/motor/ruta-critica.ts` — cubre: RF-1, RF-3, RF-4, RF-5, RF-6
- [x] T019 Reglas de generación y consumidor de `obra.creada`; `POST …/generar`; `GENERADOR_TAREAS` queda nulo y la creación deja de llamarlo — archivos: `cron/generacion/`, `backend/src/modules/obras/creacion/creacion.service.ts` — cubre: RF-1, RF-8
- [x] T020 Servicio de cambios: lote con unión discriminada Zod, candado consultivo, `version`, recálculo, persistencia de fechas y ocupaciones, `fechaFinEstimada`, diff y eventos de avisos, `simular`; `RecalculoCronograma` para orígenes externos — archivos: `cron/cambios/` — cubre: RF-1, RF-3, RF-4, RF-5, RF-6, RF-8
- [x] T021 Vista Gantt y endpoints `GET /obras/{id}/cronograma` y `POST …/cambios` — archivos: `cron/vistas/gantt.ts`, `cron/cronograma.controller.ts`, `cron/respuestas.ts` — cubre: RF-6
- [x] T022 `CRONOGRAMA_ARMADO` real y `TAREAS_ASIGNADAS` compuesto (contratistas previstos, sin abrirles la obra) en `CronogramaPuertosModule` — archivos: `cron/puertos/implementaciones.ts`, `backend/src/modules/obras/puertos/puertos.ts` — cubre: RF-1 (CA-1.8), RF-10
- [x] T023 Línea base: consumidores de `obra.iniciada`, `obra.suspendida`, `obra.reanudada` y `obra.cancelada`; alta manual e historial — archivos: `cron/linea-base/` — cubre: RF-7
- [x] T024 Feriados: ABM auditado para Sistema y evento `cronograma.feriados-cambiados` con su consumidor — archivos: `cron/feriados/` — cubre: RF-2
- [x] T025 Ficha: `franjasRuido` en esquema, servicio e historial; evento `obras.ficha-horarios-cambiados` con su consumidor — archivos: `backend/src/modules/obras/ficha/`, `cron/cambios/` — cubre: RF-2 (CA-2.3), RF-1 (CA-1.7)
- [x] T026 Hitos: marcar y quitar en el lote, aprobar con auditoría y evento; `HitosPort.aprobado(cuotaId)`; consumidor `cobros-hitos` en `Disparadores`; vista de hitos de cobro — archivos: `cron/hitos/`, `backend/src/modules/cobros/puertos/puertos.ts`, `backend/src/modules/cobros/disparadores/disparadores.service.ts` — cubre: RF-9
- [x] T027 Vistas por perfil: línea de tiempo (cliente, contacto, diseñador), semana de la Arquitecta, agenda del contratista; matriz de permisos y pestaña CRONOGRAMA para Diseñador y Administración — archivos: `cron/vistas/`, `backend/src/modules/obras/consultas/pestanas.ts`, `backend/src/modules/permisos/matriz-base.ts` — cubre: RF-6 (CA-6.5), RF-8, RF-10
- [x] T028 Alertas: cola `cronograma`, job diario 07:00 con `RELOJ`, consumidores `cronograma-avisos` de `tareas-movidas` y `fin-cambiado` — archivos: `cron/alertas/` — cubre: RF-11, RF-4 (CA-4.2)
- [x] T029 Exportar OpenAPI con summary y respuestas de cada ruta nueva — archivos: `backend/openapi.json` — cubre: —

## Fase 4 — Integración (web)
- [x] T030 Tipos y helpers: `npm run api:generar`; `lib/cronograma.ts` (modalidades, turnos, textos, desvíos) con tests — archivos: `web/lib/api/`, `web/lib/cronograma.ts`, `web/tests/unit/cronograma.test.ts` — cubre: RF-6, RF-8
- [x] T031 Gantt de la Arquitecta: grilla por día, barras por etapa, contratista y estado, dependencias en SVG, ruta crítica, desvío contra línea base — archivos: `web/app/(estudio)/obras/[id]/cronograma/gantt.tsx` — cubre: RF-6 (CA-6.1, 6.3, 6.4)
- [x] T032 Edición del Gantt: arrastrar y estirar con Pointer Events, crear dependencias, teclado, panel lateral (duración, modalidad, ruidosa, contratista, hito con cuota, etapa), `simular` con debounce y conflictos — archivos: `web/app/(estudio)/obras/[id]/cronograma/` — cubre: RF-1, RF-3, RF-5, RF-6 (CA-6.2), RF-8 (CA-8.2), RF-9 (CA-9.1)
- [x] T033 [P] Línea base e hitos en la carpeta: historial, alta manual con motivo, aprobar hito; hitos de cobro para Administración; línea de tiempo para el diseñador — archivos: `web/app/(estudio)/obras/[id]/cronograma/` — cubre: RF-7, RF-9 (CA-9.2, 9.3)
- [x] T034 [P] Portal del cliente: línea de tiempo por etapas, hitos, fecha estimada y motivo del cambio — archivos: `web/app/(estudio)/mi-obra/cronograma/` — cubre: RF-7 (CA-7.3), RF-8 (CA-8.3)
- [x] T035 [P] Agenda del contratista, mobile-first — archivos: `web/app/(estudio)/mi-agenda/` — cubre: RF-10
- [x] T036 [P] Semana de la Arquitecta con obras y citas — archivos: `web/app/(estudio)/cronograma/semana/` — cubre: RF-6 (CA-6.5)
- [x] T037 [P] Feriados para Sistema y franjas de ruido en la ficha — archivos: `web/app/sistema/feriados/`, `web/app/(estudio)/obras/[id]/ficha/` — cubre: RF-2
- [x] T038 e2e Playwright: la Arquitecta mueve una tarea en el Gantt y ve la cascada; el cliente ve su línea de tiempo; el contratista ve su agenda en celular — archivos: `web/tests/cronograma.spec.ts` — cubre: RF-6, RF-8, RF-10

## Fase 5 — Pulido
- [x] T039 [P] Documentación: `.sdd/base/permisos.md` (Diseñador L en etapas e hitos), eventos nuevos y uso de `POST …/generar` para obras previas — archivos: `.sdd/base/permisos.md`, `specs/006-cronograma-gantt/plan.md` — cubre: —
## Fase 6 — Correcciones de la verificación (09/12/2026)
- [ ] T041 Hitos y reanudación (H1, H2): `eliminar` rechaza una tarea con hito aprobado o con cuota vinculada; la reanudación corre las pendientes desde el inicio de la línea base vigente, sin sumar sobre lo ya corrido; e2e de ambos casos — archivos: `backend/src/modules/cronograma/cambios/cambios.service.ts`, `backend/src/modules/cronograma/linea-base/linea-base.service.ts`, `backend/test/e2e/cronograma-hitos.e2e-spec.ts`, `backend/test/e2e/cronograma-linea-base.e2e-spec.ts` — cubre: RF-7, RF-9
- [ ] T042 [P] Hito de etapa en la web (H4): nombre del hito y cuota en el editor de etapa — archivos: `web/app/(estudio)/obras/[id]/cronograma/panel.tsx` — cubre: RF-9
- [ ] T043 Playwright con puntero (H5): arrastrar una barra, estirarla y crear una dependencia con `page.mouse` — archivos: `web/tests/cronograma.spec.ts` — cubre: RF-3, RF-6
- [ ] T044 [P] Correcciones menores (H7, H8, H11, H17): auditar líneas base y generación manual; sin `rounded-full`; inicio previsto con la fecha de Argentina; e2e de `obra.iniciada` y títulos con su CA — archivos: `backend/src/modules/cronograma/linea-base/`, `backend/src/modules/cronograma/generacion/`, `backend/test/e2e/cronograma-*.e2e-spec.ts`, `web/app/(estudio)/obras/[id]/cronograma/gantt.tsx`, `web/components/obras/linea-de-tiempo.tsx` — cubre: RF-1, RF-7
- [ ] T040 Suite completa (unit, e2e, lint, prettier, web, build) y `/sdd-verify` — archivos: — — cubre: todos

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 | T001, T008, T017–T022, T025, T032 | `calendario.spec.ts`, `programar.spec.ts`, `reglas.spec.ts`, `cronograma-generacion.e2e-spec.ts`, `cronograma-cambios.e2e-spec.ts` |
| RF-2 | T001, T017, T024, T025, T037 | `calendario.spec.ts`, `cronograma-calendario.e2e-spec.ts` |
| RF-3 | T018, T020, T032 | `programar.spec.ts`, `cronograma-cambios.e2e-spec.ts` |
| RF-4 | T002, T018, T020, T028 | `programar.spec.ts`, `cronograma-calendario.e2e-spec.ts`, `cronograma-alertas.e2e-spec.ts` |
| RF-5 | T018, T020, T032 | `programar.spec.ts`, `cronograma-contratistas.e2e-spec.ts` |
| RF-6 | T018, T020, T021, T027, T031, T032, T036 | `ruta-critica.spec.ts`, `dias-habiles.spec.ts`, `cronograma-cambios.e2e-spec.ts`, `cronograma-linea-base.e2e-spec.ts`, `cronograma-visibilidad.e2e-spec.ts`, `web/tests/cronograma.spec.ts` |
| RF-7 | T023, T033, T034 | `dias-habiles.spec.ts`, `cronograma-generacion.e2e-spec.ts`, `cronograma-linea-base.e2e-spec.ts` |
| RF-8 | T008, T019, T020, T027, T034 | `reglas.spec.ts`, `cronograma-cambios.e2e-spec.ts`, `cronograma-visibilidad.e2e-spec.ts`, `web/tests/cronograma.spec.ts` |
| RF-9 | T026, T032, T033 | `cronograma-hitos.e2e-spec.ts` |
| RF-10 | T022, T027, T035 | `cronograma-visibilidad.e2e-spec.ts`, `web/tests/cronograma.spec.ts` |
| RF-11 | T028 | `cronograma-alertas.e2e-spec.ts` |

**Cobertura por criterio:** CA-1.1 T008/T009 · CA-1.2 T008 · CA-1.3 T005/T010 · CA-1.4 T008 · CA-1.5 T010 · CA-1.6 T005 · CA-1.7 T005/T012 · CA-1.8 T009 · CA-2.1 T005/T012 · CA-2.2 T005 · CA-2.3 T005/T012 · CA-2.4 T005 · CA-3.1–3.3 T006/T010 · CA-4.1 T006/T012 · CA-4.2 T012/T016 · CA-5.1–5.3 T006/T011 · CA-6.1–6.2 T010/T038 · CA-6.3 T007 · CA-6.4 T007/T013 · CA-6.5 T015 · CA-7.1 T009/T013 · CA-7.2–7.3 T013 · CA-8.1 T008 · CA-8.2 T010 · CA-8.3 T015 · CA-9.1–9.3 T014 · CA-10.1 T015/T038 · CA-11.1–11.3 T016.

## Dependencias
- T001 antes que todo lo demás; T002–T004 dependen de T001.
- Tests (T005–T016) antes que su implementación: T005 → T017; T006, T007 → T018; T008 → T019; T009 → T019, T022, T023; T010 → T020, T021; T011 → T020; T012 → T024, T025; T013 → T023; T014 → T026; T015 → T027; T016 → T028.
- T017 → T018 → T020 → (T021, T023, T024, T025, T026, T027, T028). T019 depende de T020 (usa el recálculo). T022 depende de T020.
- T029 después de T021–T028. T030 depende de T029. T031 → T032. T033–T037 dependen de T030. T038 depende de T031–T035.
- T041–T044 después de la verificación; T043 depende de T042 solo por compartir la pantalla.
- T040 al final.
- **Camino crítico:** T001 → T005/T006 → T017 → T018 → T020 → T021 → T029 → T030 → T031 → T032 → T038 → T040.
