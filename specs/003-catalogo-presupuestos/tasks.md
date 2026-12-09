# Tareas 003: Catálogo y presupuestos

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados · rutas: `backend/`, `web/`

## Fase 1 — Preparación
- [x] T001 Modelo Prisma de catálogo, plantillas, cláusulas, presupuestos, ambientes, ítems, partidas, cuotas del plan, aperturas, aceptaciones y solicitudes de cambios; secuencia anual de numeración — archivos: `backend/prisma/schema.prisma` — cubre: RF-1, RF-5, RF-7, RF-10
- [x] T039 Elegir y registrar en `decisiones.md` las librerías del PDF (Chromium headless, plantillas HTML, snapshot visual), revisando antes los paquetes oficiales de Nest; cómo corre Chromium en el CI — archivos: `backend/package.json`, `backend/.github/workflows/` — cubre: RF-12
- [x] T002 [P] Worker de PDF con Chromium headless y plantilla HTML *Oscura* — archivos: `backend/src/workers/pdf/`, `backend/src/workers/pdf/plantillas/oscura.ts` — cubre: RF-12
- [x] T003 [P] Seed de rubros con etapa por defecto y de las 9 cláusulas iniciales — archivos: `backend/prisma/seed.ts` — cubre: RF-1, RF-4

## Fase 2 — Tests (primero deben fallar)
- [x] T004 [P] Tests tabulados de `CalculadoraPresupuesto`: subtotales, imprevistos, IVA apagado y encendido, margen, materiales a cargo del cliente, ejemplo real de $5.743.000 — archivos: `backend/src/modules/presupuestos/dominio/calculadora.spec.ts` — cubre: RF-6, RF-8, RF-9
- [x] T005 [P] Tests de reparto proporcional del plan con redondeo al centavo — archivos: `backend/src/modules/presupuestos/dominio/reparto-plan.spec.ts` — cubre: RF-10
- [x] T006 [P] e2e catálogo: CRUD, inactivación, margen — archivos: `backend/test/e2e/catalogo.e2e-spec.ts` — cubre: RF-1
- [x] T007 [P] e2e aumento masivo: vista previa, aplicación, borradores afectados ofrecidos, enviados y aceptados intactos — archivos: `backend/test/e2e/aumentos.e2e-spec.ts` — cubre: RF-2
- [x] T008 [P] e2e plantillas y cláusulas con variables — archivos: `backend/test/e2e/plantillas-clausulas.e2e-spec.ts` — cubre: RF-3, RF-4
- [x] T009 [P] e2e creación desde blanco, plantilla, duplicado y relevamiento; adicional vinculado; numeración `PRE-AAAA-NNNN vN` — archivos: `backend/test/e2e/presupuesto-crear.e2e-spec.ts` — cubre: RF-5, RF-11
- [x] T010 [P] e2e ítems de obra y partidas de encargo (ARS y USD) — archivos: `backend/test/e2e/presupuesto-items.e2e-spec.ts` — cubre: RF-6, RF-7
- [x] T011 [P] Tests de visibilidad: costo, margen y precio unitario ausentes según perfil; diseñador sin acceso — archivos: `backend/test/visibilidad/presupuestos.spec.ts`, `backend/test/e2e/presupuestos-visibilidad.e2e-spec.ts` — cubre: RF-9, RF-14
- [x] T012 [P] e2e plan de cuotas: seña obligatoria, suma igual al total, envío bloqueado si no suma — archivos: `backend/test/e2e/plan-cuotas.e2e-spec.ts` — cubre: RF-10
- [x] T013 [P] e2e envío: PDF generado y archivado, email con link, inmutabilidad, apertura registrada, recordatorios — archivos: `backend/test/e2e/presupuesto-envio.e2e-spec.ts` — cubre: RF-12, RF-13
- [x] T014 [P] e2e aceptación total y parcial: IP, User-Agent, constancia, evento `PresupuestoAceptado`, confirmación de plan, adicional sin cuenta nueva — archivos: `backend/test/e2e/presupuesto-aceptar.e2e-spec.ts` — cubre: RF-15, RF-10
- [x] T015 [P] e2e pedir cambios, nueva versión, vigencia reiniciada, link anterior avisa versión nueva; comparación de versiones — archivos: `backend/test/e2e/presupuesto-cambios.e2e-spec.ts` — cubre: RF-16, RF-11
- [x] T016 [P] e2e vencimiento, regeneración a precios actuales, anulación y partidas pendientes aceptadas después — archivos: `backend/test/e2e/presupuesto-vigencia.e2e-spec.ts` — cubre: RF-17, RF-18, RF-19
- [x] T017 [P] Snapshot visual del PDF con la vista Cliente — archivos: `backend/test/pdf/presupuesto.e2e-spec.ts` — cubre: RF-12, RF-14

## Fase 3 — Implementación núcleo
- [x] T018 `CalculadoraPresupuesto` pura con decimal exacto y reparto proporcional — archivos: `backend/src/modules/presupuestos/dominio/calculadora.ts` — cubre: RF-6, RF-8, RF-9, RF-10
- [x] T019 Módulo `catalogo`: rubros, ítems, inactivación — archivos: `backend/src/modules/catalogo/` — cubre: RF-1
- [x] T020 Aumentos masivos con vista previa y actualización de borradores seleccionados — archivos: `backend/src/modules/catalogo/aumentos/` — cubre: RF-2
- [x] T021 Plantillas y cláusulas con motor de variables — archivos: `backend/src/modules/catalogo/plantillas/` — cubre: RF-3, RF-4
- [x] T022 Módulo `presupuestos`: creación por origen, numeración, ambientes, ítems, partidas, máquina de estados; reemplaza el índice único de aceptaciones por versión (plan §6.1, migración nueva) y ajusta el test de modelo de T001 — archivos: `backend/src/modules/presupuestos/` — cubre: RF-5, RF-6, RF-7
- [x] T023 Serializadores por perfil (Arquitecta y Cliente; Contratista y Sis llegan con la 005/007 y hoy reciben 403, D-026) — archivos: `backend/src/modules/presupuestos/vistas/` — cubre: RF-9, RF-14
- [x] T024 Plan de cuotas con disparadores y validación de suma; confirmación tras aceptación parcial — archivos: `backend/src/modules/presupuestos/plan/` — cubre: RF-10
- [x] T025 Duplicar, guardar como plantilla y comparar versiones — archivos: `backend/src/modules/presupuestos/versiones/` — cubre: RF-11
- [x] T026 Envío: congelado de versión, PDF en worker, token, email, archivado — archivos: `backend/src/modules/presupuestos/envio/` — cubre: RF-12
- [x] T027 API pública por token: vista, apertura, aceptación con partidas y términos, pedir cambios, PDF — archivos: `backend/src/modules/publico/presupuestos/` — cubre: RF-13, RF-14, RF-15, RF-16
- [x] T028 Integración de la aceptación con la activación de cuenta (001/RF-2) y evento `PresupuestoAceptado` — archivos: `backend/src/modules/publico/presupuestos/aceptacion.service.ts` — cubre: RF-15
- [x] T029 Jobs de vencimiento, recordatorios y aviso de no abierto; regeneración y anulación — archivos: `backend/src/modules/presupuestos/jobs/` — cubre: RF-13, RF-17, RF-18
- [x] T030 Aceptación posterior de partidas pendientes desde el portal del cliente — archivos: `backend/src/modules/presupuestos/partidas/` — cubre: RF-19

## Fase 4 — Integración (web)
- [x] T031 [P] Catálogo: rubros, ítems, aumento masivo con vista previa y selección de borradores — archivos: `web/app/(estudio)/catalogo/` — cubre: RF-1, RF-2
- [x] T032 [P] Plantillas y biblioteca de cláusulas — archivos: `web/app/(estudio)/catalogo/plantillas/` — cubre: RF-3, RF-4
- [x] T033 Editor de presupuesto de obra y de encargo con totales y margen en vivo, arrastrar y soltar, plan de cuotas — archivos: `web/app/(estudio)/presupuestos/[id]/` — cubre: RF-5, RF-6, RF-7, RF-8, RF-9, RF-10
- [x] T034 [P] Seguimiento: estado, aperturas, días de vigencia, comparar versiones, anular, regenerar — archivos: `web/app/(estudio)/presupuestos/` — cubre: RF-11, RF-13, RF-17, RF-18
- [x] T035 Vista pública mobile-first del cliente con aceptación (deslizar para confirmar), selección de partidas y pedir cambios — archivos: `web/app/p/[token]/` — cubre: RF-14, RF-15, RF-16
- [x] T036 e2e Playwright: armar, enviar, aceptar parcialmente y confirmar plan — archivos: `web/tests/presupuestos.spec.ts` — cubre: RF-10, RF-12, RF-15

## Fase 5 — Pulido
- [x] T037 [P] Regla de arquitectura (oxlint o test, D-015) que prohíbe devolver entidades de presupuesto sin serializador — archivos: `backend/test/arquitectura/` — cubre: RF-9
- [x] T038 [P] Rendimiento: PDF en menos de 5 s p95 con concurrencia limitada — archivos: `backend/src/workers/pdf/` — cubre: RNF

## Fase 6 — Correcciones de la verificación
- [x] T040 Costos y márgenes solo para la Arquitecta aunque cambie la matriz (H1): `BLOQUEOS` deniega `presupuesto-costos` y `catalogo-trabajos-plantillas` a todo perfil que no sea Arquitecta, y la vista de la Arquitecta exige ese perfil; e2e que da EDITAR a Administración y no ve costos — archivos: `backend/src/modules/permisos/matriz-base.ts`, `backend/src/modules/presupuestos/`, `backend/test/e2e/presupuestos-visibilidad.e2e-spec.ts` — cubre: RF-9
- [x] T041 Una sola aceptación por número (H2): no se envía una versión nueva si el cliente aceptó la anterior después de crearla (la anterior sigue aceptable mientras la nueva está en Borrador; desde que la nueva se envía, el link viejo ya no permite aceptar) (salvo la regeneración de partidas, CA-19.2); e2e del caso — archivos: `backend/src/modules/publico/presupuestos/`, `backend/src/modules/presupuestos/envio/` — cubre: RF-15, RF-16
- [x] T042 La seña espera la confirmación del plan (H5): con aceptación parcial, `siguiente` avisa que falta la confirmación y el evento `presupuesto.aceptado` lleva `planPendiente`; la vista pública lo explica — archivos: `backend/src/modules/publico/presupuestos/aceptacion.service.ts`, `web/app/p/[token]/vista.tsx` — cubre: RF-10, RF-15
- [x] T043 Firma digitalizada en el PDF (H4): la imagen `firmaKey` de la Arquitecta embebida; sin imagen, el nombre; snapshot actualizado — archivos: `backend/src/modules/presupuestos/envio/documento.service.ts`, `backend/src/workers/pdf/plantillas/` — cubre: RF-12
- [x] T044 Aceptar partidas pendientes desde la web (H6): con sesión de cliente, la vista del presupuesto aceptado lista las partidas pendientes vigentes y las acepta; Playwright — archivos: `web/app/p/[token]/`, `web/tests/presupuestos.spec.ts` — cubre: RF-19
- [x] T045 [P] Web: duplicar para otro cliente y filtrar el buscador de ítems por rubro (H10) — archivos: `web/app/(estudio)/presupuestos/`, `web/components/presupuestos/buscador-items.tsx` — cubre: RF-6, RF-11
- [x] T046 [P] Vencimientos y límite del link (H12, H13): una versión ya reemplazada no avisa al vencer; límite de intentos propio para `/publico/presupuestos` con e2e de 429 — archivos: `backend/src/modules/presupuestos/jobs/vigencia.service.ts`, `backend/src/common/limite/` — cubre: RF-13, RF-17, RNF
- [x] T047 [P] Estados del presupuesto (H8): `.sdd/base/estados.md` con Enviado → Aceptado, Enviado → Cambios solicitados, nueva versión desde Enviado o Visto y regenerar desde Aceptado — archivos: `.sdd/base/estados.md` — cubre: Constitución IV
- [x] T048 Tests que faltan (H14): unit de `dominio/variables.ts`; e2e con IVA activo; Playwright del editor de obra, del seguimiento (anular, regenerar, comparar) y de la vista pública (pedir cambios, vencido, versión más nueva, ficha con cuenta); aviso al guardar como plantilla de lo que se omite (H16) — archivos: `backend/src/modules/presupuestos/dominio/`, `backend/test/e2e/`, `web/tests/` — cubre: RF-3, RF-4, RF-8, RF-13 a RF-18


## Fase 7 — Correcciones de la re-verificación
- [x] T049 El plan de cuotas solo lo edita y confirma la Arquitecta (H17): `BLOQUEOS` deniega `plan-cuotas` EDITAR a los demás perfiles (guardar y confirmar el plan devuelven la vista con costos y margen); e2e de 409 `PERMISO_NO_EDITABLE` al intentar dárselo a Administración y de 403 con la matriz forzada — archivos: `backend/src/modules/permisos/matriz-base.ts`, `backend/test/` — cubre: RF-9, RF-10, Constitución II y III
- [x] T050 [P] Ajustes menores (H18–H21): `.sdd/base/estados.md` con la condición correcta de `VERSION_ANTERIOR_ACEPTADA`, la aceptación de la anterior mientras la nueva está en Borrador y el silencio de recordatorio y vencimiento con una versión nueva en curso; Playwright de duplicar para otro cliente y del filtro por rubro; referencias corregidas en los títulos de `presupuestos-obra.spec.ts` — archivos: `.sdd/base/estados.md`, `web/tests/` — cubre: RF-6, RF-11, Constitución IV

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 | T001, T003, T019, T031 | T006 |
| RF-2 | T020, T031 | T007 |
| RF-3 | T021, T032, T048 | T008 |
| RF-4 | T003, T021, T032, T048 | T008 |
| RF-5 | T001, T022, T033 | T009 |
| RF-6 | T018, T022, T033, T045, T050 | T004, T010 |
| RF-7 | T001, T022, T033 | T010 |
| RF-8 | T018, T033, T048 | T004 |
| RF-9 | T018, T023, T033, T037, T040, T049 | T004, T011 |
| RF-10 | T001, T018, T024, T033, T036, T042, T049 | T005, T012, T014 |
| RF-11 | T025, T034, T045, T050 | T009, T015 |
| RF-12 | T039, T002, T026, T036, T043 | T013, T017 |
| RF-13 | T027, T029, T034, T046, T048 | T013 |
| RF-14 | T023, T027, T035, T048 | T011, T017 |
| RF-15 | T027, T028, T035, T036, T041, T042, T048 | T014 |
| RF-16 | T027, T035, T041, T048 | T015 |
| RF-17 | T029, T034, T046, T048 | T016 |
| RF-18 | T029, T034, T048 | T016 |
| RF-19 | T030, T044 | T016 |

## Dependencias
- Requiere 001 y 002. T002 y T003 dependen de T001; T002 depende de T039 (va antes, con otro número para no renumerar).
- T018 antes que T022–T024. T023 antes que T026–T027. T028 depende de 001/T028.
- Fase 4 depende de los endpoints de Fase 3.
- Fase 7: T049 y T050 son independientes.
- Fase 6: T040 y T041 primero (defectos); T042 y T044 tocan la vista pública, una después de la otra.
