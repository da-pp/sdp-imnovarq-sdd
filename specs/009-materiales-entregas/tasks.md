# Tareas 009: Materiales y entregas

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md) (Aprobado por delegación, 27/12/2026)
- **Estado:** Aprobado (delegado por el usuario, 27/12/2026: modo automático, ver `AUTONOMIA.md`)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados
- **Rutas:** `mat/` = `src/modules/materiales/` del backend; `web/` = `sdp-imnovarq-web`. Los e2e están en `test/e2e/` del backend.

## Fase 1 — Preparación (backend)
- [x] T001 Modelo Prisma y migración `materiales_entregas`: enums, ampliación de `pedidos_material_tarea` (completar `obra_id` y `cargado_por` antes del NOT NULL, borrar `migrado_a_009`), tablas nuevas del plan §5 con CHECK e índices, permiso `CONTRATISTA/entregas/EDITAR` en la matriz guardada; aplicar en desarrollo — archivos: `prisma/schema.prisma`, `prisma/migrations/…`, `permisos/matriz-base.ts` — cubre: RF-1–RF-7
- [x] T002 Códigos de error nuevos, `TipoMensaje` y plantillas de email, acciones de auditoría, variables `MATERIALES_*` con su test — archivos: `src/common/errores/codigos.ts`, `src/common/puertos.ts`, `notificaciones-basicas/plantillas.ts`, `auditoria/auditoria.service.ts`, `src/config/entorno.ts`, `.env.example` — cubre: RF-1–RF-7
- [x] T003 Esqueleto `MaterialesModule` y `MaterialesPuertosModule` con `eventos.ts` (tópicos), puerto nulo `APROBACION_COMPRA_CLIENTE`, registro en `app.module.ts`; `MATERIALES_TAREA` y `ENTREGAS_TAREA` salen de los nulos de tareas y cronograma — archivos: `mat/materiales.module.ts`, `mat/materiales-puertos.module.ts`, `mat/eventos.ts`, `mat/puertos/`, `tareas/puertos/puertos.ts`, `cronograma/puertos/puertos.ts`, `src/app.module.ts` — cubre: RF-3, RF-4, RF-5

## Fase 2 — Dominio y tests que fallan
- [x] T004 [P] Dominio puro con tests de tabla: `estados.ts`, `habilitacion.ts`, `restriccion.ts`, `franjas.ts` — archivos: `mat/dominio/*` — cubre: RF-2, RF-4, RF-5, RF-6
- [x] T005 [P] e2e `materiales-migracion` (pedido como lo dejaba la 007 → PEDIDO, `obra_id`, unidad conservada, visible en pendientes) — archivos: `test/e2e/materiales-migracion.e2e-spec.ts` — cubre: CA-1.4
- [x] T006 [P] e2e `materiales-pedidos` (aceptar con nota y aviso, pedir después, sugerencias, editar cantidad, aprobar, rechazar con motivo y aviso, versión vieja, otro contratista 404) y apoyo — archivos: `test/e2e/materiales-pedidos.e2e-spec.ts`, `test/e2e/apoyo/materiales.ts` — cubre: RF-1, RF-2
- [x] T007 [P] e2e `materiales-compras` (otra obra 422, no aprobado 409, entrega EN_TRANSITO y aviso, paga el cliente emite el evento y el puerto se llama, comprobante tus, Administración lee y no escribe) — archivos: `test/e2e/materiales-compras.e2e-spec.ts` — cubre: RF-3
- [x] T008 [P] e2e `materiales-recepcion` (sin foto 422, EXIF quitado, ENTREGADO e iniciar, faltantes → reposición y 409, "Puede iniciar igual", rechazado no cuenta, sin materiales, la Arquitecta recibe por otro, cancelar) — archivos: `test/e2e/materiales-recepcion.e2e-spec.ts` — cubre: RF-4
- [x] T009 [P] e2e `materiales-atrasos` y `materiales-agenda` (día de obra siguiente con viernes y feriado, arrastre, avisos 006/007, estado sin cambio; semana con entregas, contactos, franja fuera de reglamento) — archivos: `test/e2e/materiales-atrasos.e2e-spec.ts`, `test/e2e/materiales-agenda.e2e-spec.ts` — cubre: RF-5, RF-6
- [x] T010 [P] e2e `materiales-directas` y `materiales-visibilidad` (cliente sin monto, contacto Solo lectura 403; seis perfiles y contacto, recorrido profundo del JSON, descargas) — archivos: `test/e2e/materiales-directas.e2e-spec.ts`, `test/e2e/materiales-visibilidad.e2e-spec.ts` — cubre: RF-7, regla 1

## Fase 3 — Núcleo (backend)
- [x] T011 `acceso.ts` (alcance por perfil, obra abierta) y `transiciones.ts` (FOR UPDATE + version, tablas de cambios) — archivos: `mat/acceso.ts`, `mat/transiciones.ts` — cubre: RF-1–RF-7
- [x] T012 Pedidos: `aceptar` con nota y evento, guarda del inicio dentro de la transacción con `MaterialesTareaReal`, pedidos posteriores, sugerencias, mis pedidos, pendientes, editar, aprobar, rechazar — archivos: `mat/pedidos/`, `mat/puertos/implementaciones.ts`, `tareas/ejecucion/ejecucion.service.ts`, `tareas/esquemas.ts` — cubre: RF-1, RF-2, RF-4 (CA-4.2, 4.5)
- [x] T013 Archivos: registros tus `entrega-foto`, `compra-comprobante`, `compra-directa-factura`; `clienteDe` para las entidades nuevas; descargas — archivos: `mat/archivos/`, `archivos/archivos.service.ts` — cubre: CA-3.6, CA-4.1, CA-7.1
- [x] T014 Compras: registrar (valida obra, franja, puerto 012; crea entrega; eventos), comprobante posterior, lista de compras para Administración, vista de obra — archivos: `mat/compras/` — cubre: RF-3, CA-6.3
- [x] T015 Entregas: detalle y listas por perfil, reprogramar, recibir (foto, faltantes, reposición), "Puede iniciar igual", cancelar, compras directas, contactos de entrega — archivos: `mat/entregas/` — cubre: RF-4, RF-5, RF-6, RF-7
- [x] T016 Cronograma: `EntregasTareaReal` (`fechaEntrega`, `entregasEntre` con tipo ampliado), consumidor `cronograma` de `materiales.entrega-*`, motivo `ENTREGA`, semana con entregas reales — archivos: `mat/puertos/implementaciones.ts`, `cronograma/cambios/recalculos.ts`, `cronograma/cambios/cambios.service.ts`, `cronograma/vistas/perfiles.service.ts`, `cronograma/motor/programar.ts` — cubre: RF-5, CA-6.1
- [x] T017 Avisos: consumidores `materiales-avisos` (emails), `materiales-registro` (nulo, 012), `materiales` de `obra.cancelada`; Google Calendar de entregas — archivos: `mat/avisos/`, `google-calendar/google-calendar.service.ts` — cubre: CA-1.2, CA-3.2, CA-3.4, CA-5.2, CA-7.2
- [x] T018 Pestaña `MATERIALES` para contratista y cliente donde corresponda; OpenAPI exportado y e2e de OpenAPI y permisos en verde — archivos: `obras/consultas/pestanas.ts`, `openapi.json` — cubre: Const. V

## Fase 4 — Web
- [x] T019 Tipos generados, `lib/materiales.ts` con tests (estados, franja contra la ficha, faltantes) y destinos en `lib/subidas.ts` — archivos: `web/lib/api/schema.d.ts`, `web/lib/materiales.ts`, `web/tests/unit/materiales.test.ts`, `web/lib/subidas.ts` — cubre: RF-4, RF-6
- [x] T020 Contratista: aceptar con unidad, nota y sugerencias; sección Materiales (pedidos, pedir más, entregas, recibir con foto o faltantes); Iniciar explica "Faltan materiales" — archivos: `web/app/(estudio)/mis-tareas/[id]/` — cubre: RF-1, RF-4
- [x] T021 Arquitecta: pestaña Materiales (pedidos, lista de compras y registrar compra con advertencia de franja, entregas, reposiciones, puede iniciar igual, cancelar) y bloque del tablero — archivos: `web/components/materiales/materiales-obra.tsx`, `web/app/(estudio)/obras/[id]/carpeta.tsx`, `web/app/(estudio)/dashboard/tablero.tsx` — cubre: RF-2, RF-3, RF-4, RF-5
- [x] T022 Semana con entregas (tipo ampliado), cliente `mi-obra/entregas` (compra directa y recibir) y Administración `administracion/compras` — archivos: `web/app/(estudio)/cronograma/semana/semana.tsx`, `web/app/(estudio)/mi-obra/entregas/`, `web/app/(estudio)/administracion/compras/` — cubre: RF-3, RF-6, RF-7
- [x] T023 Playwright `tests/materiales.spec.ts` en serie (contratista pide en celular, Arquitecta aprueba y compra fuera de reglamento, contratista recibe e inicia, faltantes y puede iniciar igual, cliente compra directa, Administración lee, semana) — archivos: `web/tests/materiales.spec.ts`, `web/tests/e2e/*.mts` — cubre: RF-1–RF-7

## Fase 5 — Pulido
- [x] T024 Notas de implementación en el plan, DECISIONES y `PROGRESO.md` — archivos: `plan.md`, `DECISIONES.md`, `PROGRESO.md` — cubre: —
- [ ] T025 Suite completa (backend unit, e2e, lint, typecheck; web unit, lint, typecheck, build; Playwright por lotes) y `/sdd-verify` — archivos: — — cubre: todos


## Fase 6 — Correcciones de la verificación (28/12, delegado)
- [ ] T026 Cancelar una entrega COMPRA o REPOSICION pasa sus pedidos COMPRADO a una reposición sin fecha (la tarea no queda frenada) y suma su e2e — archivos: `backend/src/modules/materiales/entregas/entregas.service.ts`, `backend/test/e2e/materiales-recepcion.e2e-spec.ts` — cubre: RF-4, regla 2
- [ ] T027 Reciben también el contratista con tareas en la entrega y el contacto Completo cuando recibe el cliente (servicio, subida de fotos y web); suma sus e2e — archivos: `backend/src/modules/materiales/entregas/entregas.service.ts`, `backend/src/modules/materiales/archivos/registro.ts`, `web/lib/materiales.ts` — cubre: CA-4.1
- [ ] T028 Sugerencias de la partida en los encargos — archivos: `backend/src/modules/materiales/pedidos/pedidos.service.ts`, `backend/test/e2e/materiales-pedidos.e2e-spec.ts` — cubre: CA-1.1
- [ ] T029 Una compra directa se recibe "Con faltantes" con detalle libre, sin reposición — archivos: `backend/src/modules/materiales/esquemas.ts`, `backend/src/modules/materiales/entregas/entregas.service.ts`, `web/components/materiales/entrega.tsx` — cubre: CA-7.1
- [ ] T030 Ajustes menores: timeout del e2e de comprobante, log si el recálculo no corre, la directa reprogramada conserva quién recibe, e2e de los avisos de CA-5.2 — archivos: varios — cubre: CA-3.6, CA-5.2

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 (CA-1.1–1.4) | T001, T002, T005, T006, T012, T017, T020, T023 | `materiales-migracion`, `materiales-pedidos`, `web/tests/materiales.spec.ts` |
| RF-2 (CA-2.1, 2.2) | T004, T006, T012, T021, T023 | `mat/dominio/estados.spec.ts`, `materiales-pedidos` |
| RF-3 (CA-3.1–3.6) | T001, T003, T007, T013, T014, T017, T021, T022, T023 | `materiales-compras` |
| RF-4 (CA-4.1–4.5) | T004, T008, T012, T013, T015, T019, T020, T021, T023 | `mat/dominio/habilitacion.spec.ts`, `materiales-recepcion` |
| RF-5 (CA-5.1, 5.2) | T004, T009, T015, T016, T017, T021 | `mat/dominio/restriccion.spec.ts`, `materiales-atrasos` |
| RF-6 (CA-6.1–6.3) | T004, T009, T014, T015, T016, T019, T022, T023 | `mat/dominio/franjas.spec.ts`, `materiales-agenda` |
| RF-7 (CA-7.1, 7.2) | T010, T013, T015, T017, T022, T023 | `materiales-directas` |
| Reglas 1–6 / Const. II | T010, T011, T018 | `materiales-visibilidad`, `openapi`, `permisos` |

## Dependencias
- T002–T003 dependen de T001. T004–T010 dependen de T003 (los e2e fallan hasta la fase 3).
- T011 antes de T012–T015. T013 antes de T014 y T015. T016 depende de T015. T017 depende de T014–T015. T018 al cierre de la fase 3.
- T019 depende de T018. T020–T022 dependen de T019. T023 depende de T020–T022.
- T024–T025 al final.
- Camino crítico: T001 → T003 → T011 → T012 → T015 → T016 → T018 → T019 → T021 → T023 → T025.
