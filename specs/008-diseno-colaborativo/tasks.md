# Tareas 008: Diseño colaborativo

- **Plan:** [plan.md](./plan.md) (Borrador; se implementa a pedido del usuario del 16/12, ver plan §0)
- **Rutas:** `dis/` = `src/modules/diseno/` del backend; `web/` = `sdp-imnovarq-web`. Los e2e están en `test/e2e/`.

## Fase 1 — Preparación (backend)
- [ ] T001 Modelo Prisma y migración `20261217010000_diseno_colaborativo`: enums, `obras.diseno_cerrado_en`, tablas de plan §5, CHECKs, UNIQUE parciales e índices — archivos: `prisma/schema.prisma`, `prisma/migrations/…` — cubre: RF-1–RF-8
- [ ] T002 Códigos de error nuevos, `TipoMensaje` y plantillas de email, acciones de auditoría, variables de entorno `DISENO_*` con su test — archivos: `src/common/errores/codigos.ts`, `src/common/puertos.ts`, `notificaciones-basicas/plantillas.ts`, `src/config/entorno.ts`, `.env.example` — cubre: RF-1, RF-6
- [ ] T003 Puertos: `CHAT_DISENO` nulo, `DOCUMENTOS.alAprobarDiseno`, `CHECKLIST_COMPLETO.pendientes` con su test — archivos: `dis/puertos/`, `obras/puertos/puertos.ts`, `obras/checklist/checklist.service.ts` — cubre: RF-2, RF-6, RF-7
- [ ] T004 Esqueleto `DisenoModule` y `DisenoPuertosModule` con `eventos.ts`, registro en `app.module.ts` — archivos: `dis/diseno.module.ts`, `dis/diseno-puertos.module.ts`, `dis/eventos.ts`, `src/app.module.ts` — cubre: —

## Fase 2 — Dominio y tests que fallan
- [ ] T005 [P] Dominio puro con tests de tabla: máquinas de versión, observación y ambiente (`estados.ts`); cierre (`cierre.ts`); recordatorio (`recordatorio.ts`); tipos y límites de archivo (`archivos.ts`) — archivos: `dis/dominio/*` — cubre: RF-1, RF-4, RF-6
- [ ] T006 [P] e2e `diseno-publicacion` (fallan hasta T011–T013) — archivos: `test/e2e/diseno-publicacion.e2e-spec.ts`, `test/e2e/apoyo/diseno.ts` — cubre: RF-1
- [ ] T007 [P] e2e `diseno-liberacion` y `diseno-observaciones` — archivos: `test/e2e/diseno-liberacion.e2e-spec.ts`, `test/e2e/diseno-observaciones.e2e-spec.ts` — cubre: RF-2, RF-3, RF-4
- [ ] T008 [P] e2e `diseno-aprobacion` (incluye cierre, chat, reapertura) y `diseno-recordatorios` — archivos: `test/e2e/diseno-aprobacion.e2e-spec.ts`, `test/e2e/diseno-recordatorios.e2e-spec.ts` — cubre: RF-6, RF-7, RF-8
- [ ] T009 [P] e2e `diseno-visibilidad` (perfiles, contacto, recorrido profundo, galería del Diseñador de otra obra) — archivos: `test/e2e/diseno-visibilidad.e2e-spec.ts` — cubre: RF-5, RF-9, transversales

## Fase 3 — Núcleo (backend)
- [ ] T010 Streaming en `AlmacenamientoPort` (`guardarDesdeRuta`, `abrir`) local y Drive; tus con `maxSize` dinámico, `tamanoMaximoPara` y `porStreaming`; firmas DWG/DXF/SKP; `sinMetadatos` a `archivos/imagenes.ts` — archivos: `src/common/puertos.ts`, `src/infraestructura/almacenamiento.ts`, `archivos/subidas.ts`, `archivos/registro.ts`, `archivos/tipos.ts`, `archivos/imagenes.ts` — cubre: RF-1 (CA-1.1b)
- [ ] T011 `AccesoDiseno` y `transiciones.ts` (FOR UPDATE + version, tablas de cambios) — archivos: `dis/acceso.ts`, `dis/transiciones.ts` — cubre: RF-1–RF-8
- [ ] T012 Versiones: borrador, edición, descarte, publicar (con `resuelve`), liberar, devolver, lista para aprobar; listas y detalle por perfil — archivos: `dis/versiones/` — cubre: RF-1, RF-2, RF-4, RF-6
- [ ] T013 Archivos: registro tus `diseno-version` y `diseno-adjunto`, páginas de PDF, orientación EXIF, descarga inline/attachment y miniatura — archivos: `dis/archivos/`, `archivos/archivos.service.ts` — cubre: RF-1, RF-3, RF-5
- [ ] T014 Observaciones: marcador, mensajes, transiciones, listas por versión y por ambiente — archivos: `dis/observaciones/` — cubre: RF-3, RF-4
- [ ] T015 Aprobación: aprobar con constancia (IP, UA) y cierre bajo candado; excluir, incluir y reabrir por adicional — archivos: `dis/aprobacion/` — cubre: RF-6, RF-8
- [ ] T016 Avisos: consumidores `diseno-avisos`, `diseno-documentos`, `diseno-chat`; barrido horario del recordatorio — archivos: `dis/avisos/` — cubre: RF-1–RF-4, RF-6, RF-7, RF-8
- [ ] T017 `DisenoCerradoReal` en `ObrasModule` (deja de simularse); quitar el diseñador con versiones da 409 — archivos: `dis/puertos/implementaciones.ts`, `obras/obras.module.ts`, `obras/puertos/puertos.ts`, `obras/equipo/equipo.service.ts` — cubre: RF-6 (CA-6.3)
- [ ] T018 OpenAPI exportado y e2e de OpenAPI — archivos: `openapi.json` — cubre: Const. V

## Fase 4 — Web
- [ ] T019 Tipos generados, `lib/diseno.ts` con tests (coordenadas, rótulos, estados) y dependencia `pdfjs-dist` — archivos: `web/lib/api/schema.d.ts`, `web/lib/api/tipos.ts`, `web/lib/diseno.ts`, `web/tests/unit/diseno.test.ts` — cubre: RF-3, RF-5
- [ ] T020 Sello extraído a `components/ui/sello.tsx` (la 007 lo reutiliza) — archivos: `web/components/ui/sello.tsx`, `web/app/(estudio)/obras/[id]/tareas/[tareaId]/revision.tsx` — cubre: RF-6
- [ ] T021 Visor con marcadores (imagen y PDF) e hilo — archivos: `web/components/diseno/` — cubre: RF-3, RF-4
- [ ] T022 Pestaña Diseño de la carpeta (Arq y Dis): ambientes, subir y publicar con "resuelve", liberar con Deslizar, devolver, lista, excluir, reabrir — archivos: `web/app/(estudio)/obras/[id]/diseno/`, `web/app/(estudio)/obras/[id]/carpeta.tsx`, `web/lib/subidas.ts` — cubre: RF-1, RF-2, RF-4, RF-6, RF-8
- [ ] T023 Mi obra › Diseño para el cliente en celular: ver, marcar, hilo, aprobar o devolver observaciones, aprobar el ambiente con Deslizar y sello — archivos: `web/app/(estudio)/mi-obra/diseno/` — cubre: RF-3, RF-4, RF-6
- [ ] T024 Comparar lado a lado y con deslizador — archivos: `web/components/diseno/comparar.tsx` — cubre: RF-5
- [ ] T025 Playwright `tests/diseno.spec.ts` en serie (Dis publica, Arq libera con el checklist, el cliente marca, Dis publica la v2 resolviendo, el cliente compara y aprueba con sello) — archivos: `web/tests/diseno.spec.ts` — cubre: RF-1–RF-6

## Fase 5 — Pulido
- [ ] T026 `.sdd/base/estados.md` (H2) y `permisos.md` (internos, contacto); notas de implementación en el plan; DECISIONES — archivos: `.sdd/base/*`, `plan.md`, `DECISIONES.md` — cubre: —
- [ ] T027 Suite completa (unit, e2e, lint, prettier, web, build, Playwright) y `/sdd-verify` — archivos: — — cubre: todos

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 (CA-1.1–1.4, 1.1b) | T001, T002, T005, T006, T010, T012, T013, T022, T025 | `dis/dominio/archivos.spec.ts`, `archivos/tipos.spec.ts`, `diseno-publicacion.e2e-spec.ts` |
| RF-2 (CA-2.1–2.3) | T003, T007, T012, T022, T025 | `diseno-liberacion.e2e-spec.ts` |
| RF-3 (CA-3.1–3.3) | T007, T013, T014, T019, T021, T023, T025 | `diseno-observaciones.e2e-spec.ts`, `web/tests/unit/diseno.test.ts` |
| RF-4 (CA-4.1–4.3) | T005, T007, T012, T014, T021, T023 | `dis/dominio/estados.spec.ts`, `diseno-observaciones.e2e-spec.ts` |
| RF-5 (CA-5.1) | T009, T013, T019, T024, T025 | `diseno-visibilidad.e2e-spec.ts`, `web/tests/unit/diseno.test.ts`, `web/tests/diseno.spec.ts` |
| RF-6 (CA-6.1–6.5) | T002, T003, T005, T008, T012, T015, T016, T017, T020, T023, T025 | `dis/dominio/cierre.spec.ts`, `recordatorio.spec.ts`, `diseno-aprobacion.e2e-spec.ts`, `diseno-recordatorios.e2e-spec.ts` |
| RF-7 (CA-7.1–7.3) | T003, T008, T016 | `diseno-aprobacion.e2e-spec.ts` |
| RF-8 (CA-8.1, 8.2) | T008, T015, T022 | `diseno-aprobacion.e2e-spec.ts` |
| RF-9 (CA-9.1) | T009 | `tareas-visibilidad.e2e-spec.ts`, `diseno-visibilidad.e2e-spec.ts` |

## Dependencias
- T001 antes de todo. T002–T004 después de T001.
- Fase 2 después de la fase 1; T005–T009 son paralelas entre sí. Los e2e fallan hasta su implementación.
- T010 antes de T013. T011 antes de T012–T015. T012 antes de T013–T015. T014 antes de T015. T016 después de T012–T015. T017 después de T015. T018 al final de la fase 3.
- Fase 4 después de T018. T019 primero; T020 y T021 antes de T022–T024; T025 al final.
- **Camino crítico:** T001 → T004 → T005 → T010 → T011 → T012 → T013 → T014 → T015 → T016 → T017 → T018 → T019 → T021 → T022 → T023 → T025 → T027.
