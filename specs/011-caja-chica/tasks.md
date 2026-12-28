# Tareas 011: Caja chica

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md) (aprobado por delegación, 28/12/2026)
- **Estado:** Aprobado (delegado por el usuario el 27/12/2026: modo automático, ver `AUTONOMIA.md`)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados
- **Rutas:** `cc/` = `src/modules/caja-chica/` del backend. `web/` = `sdp-imnovarq-web`. Los e2e están en `test/e2e/` del backend.

## Fase 1 — Preparación (backend)
- [x] T001 Modelo Prisma y migración `20261228050000_caja_chica`:
  - enum y las 4 tablas del plan §5, con CHECK, UNIQUE e índices;
  - relaciones inversas en `Obra`, `Usuario` y `Archivo`;
  - aplicar en la base de desarrollo.
  — archivos: `prisma/schema.prisma`, `prisma/migrations/…` — cubre: RF-1–RF-5
- [x] T002 Base común y esqueleto:
  - códigos de error, `TipoMensaje` y las dos plantillas, acciones de auditoría, `CAJA_CHICA_ARCHIVO_MAX_BYTES`;
  - `CajaChicaModule` con `eventos.ts` y `parametros.ts`, registrado en `app.module.ts`.
  — archivos: `src/common/errores/codigos.ts`, `src/common/puertos.ts`, `notificaciones-basicas/plantillas.ts`, `auditoria/auditoria.service.ts`, `src/config/entorno.ts`, `cc/caja-chica.module.ts`, `src/app.module.ts` — cubre: RF-1–RF-5

## Fase 2 — Dominio y tests que fallan
- [x] T003 [P] Dominio puro con tests de tabla: `saldo.ts`, `estados.ts`, `csv.ts`, `obra.ts`.
  — archivos: `cc/dominio/*` — cubre: RF-3, RF-5, reglas 3 y 4
- [x] T004 [P] Apoyo e2e `test/e2e/apoyo/caja-chica.ts` y e2e `caja-chica-fondos`:
  - alta con comprobante;
  - responsable inválido 422;
  - segundo fondo 409 `FONDO_EXISTENTE` y alta simultánea;
  - ampliaciones;
  - estados de la obra;
  - cambio de responsable.
  — archivos: `test/e2e/apoyo/caja-chica.ts`, `test/e2e/caja-chica-fondos.e2e-spec.ts` — cubre: RF-1, regla 6, H3
- [x] T005 [P] e2e `caja-chica-gastos`:
  - el responsable Diseñador carga con recibo sin EXIF;
  - sin recibo 400 y recibo ajeno 422;
  - quien no es responsable recibe 403 o 404;
  - supera el saldo (advertencia y saldos encadenados con concurrencia);
  - obra cancelada o cerrada da 409;
  - pendientes de la Arquitecta.
  — archivos: `test/e2e/caja-chica-gastos.e2e-spec.ts` — cubre: RF-2, regla 1
- [x] T006 [P] e2e `caja-chica-aprobacion` y `caja-chica-reintegros`:
  - aprobar y rechazar (motivo, versión vieja, Administración 403, finales, obra cancelada);
  - email de rechazo;
  - reintegro por suma exacta, solo aprobados, otro fondo, doble, concurrencia, idempotencia;
  - email de reintegro y saldo actualizado.
  — archivos: `test/e2e/caja-chica-aprobacion.e2e-spec.ts`, `test/e2e/caja-chica-reintegros.e2e-spec.ts` — cubre: RF-3, RF-4
- [x] T007 [P] e2e `caja-chica-rendicion` y `caja-chica-visibilidad`:
  - totales por estado; CSV con cabeceras y última fila igual al saldo;
  - el responsable ve la suya y otro Diseñador recibe 404;
  - seis perfiles y contacto; carpeta fuera de la del cliente; auditoría por acción.
  — archivos: `test/e2e/caja-chica-rendicion.e2e-spec.ts`, `test/e2e/caja-chica-visibilidad.e2e-spec.ts` — cubre: RF-5, regla 2

## Fase 3 — Núcleo (backend)
- [x] T008 `acceso.ts`, `transiciones.ts` (obra `FOR SHARE`, fondo y gastos `FOR UPDATE`), `vistas.ts`, `respuestas.ts`, `esquemas.ts`, registros tus `caja-chica-recibo` y `caja-chica-comprobante` con carpeta propia.
  — archivos: `cc/acceso.ts`, `cc/transiciones.ts`, `cc/vistas.ts`, `cc/respuestas.ts`, `cc/esquemas.ts`, `cc/archivos/registro.ts` — cubre: RF-1–RF-5
- [x] T009 Fondos: asignar, ampliar, cambiar responsable, responsables posibles, lista, rendición, CSV, comprobantes.
  — archivos: `cc/fondos/` — cubre: RF-1, RF-5
- [x] T010 Gastos: cargar, aprobar, rechazar, pendientes, recibo.
  — archivos: `cc/gastos/` — cubre: RF-2, RF-3
- [x] T011 Reintegros y avisos: registrar reintegro; consumidor `caja-chica-avisos` (rechazo y reintegro).
  — archivos: `cc/reintegros/`, `cc/avisos/` — cubre: RF-4, H8
- [x] T012 Arquitectura y contrato: `serializadores.spec` suma `caja-chica`; exportar `openapi.json`; e2e de openapi y permisos.
  — archivos: `test/arquitectura/serializadores.spec.ts`, `openapi.json` — cubre: Constitución II y V

## Fase 4 — Web
- [x] T013 Tipos y librería pura con tests unit:
  - `npm run api:generar`;
  - `lib/caja-chica.ts` y su test unit;
  - destinos en `lib/subidas.ts`, mensajes de error, `PERFILES_CAJA_CHICA` y enlace en la cabecera.
  — archivos: `web/lib/*`, `web/components/cabecera.tsx`, `web/tests/unit/caja-chica.test.ts` — cubre: RF-1–RF-5
- [x] T014 `/caja-chica`: lista de fondos, "Por reintegrar" y asignar fondo (409 → ampliar).
  — archivos: `web/app/(estudio)/caja-chica/` — cubre: RF-1, RF-4, CA-4.2
- [x] T015 `/caja-chica/[obraId]`:
  - rendición con resumen, listas y CSV;
  - acciones según `puedo`: cargar gasto con foto, aprobar con Deslizar o rechazar con motivo, reintegrar, ampliar, cambiar responsable;
  - bloque "Caja chica" del tablero.
  — archivos: `web/app/(estudio)/caja-chica/[obraId]/`, `web/components/caja-chica/`, `web/app/(estudio)/dashboard/tablero.tsx` — cubre: RF-2, RF-3, RF-4, RF-5

## Fase 5 — Pulido y verificación
- [x] T016 Playwright `caja-chica.spec.ts` en celular: Administración asigna, el responsable carga con foto, la Arquitecta aprueba y rechaza desde el tablero, Administración reintegra, descarga del CSV.
  — archivos: `web/tests/caja-chica.spec.ts` — cubre: RF-1–RF-5
- [x] T017 Suite completa (backend unit y e2e, web unit, lint, build, Playwright) y `/sdd-verify`; notas en el plan §12.
  — archivos: `specs/011-caja-chica/verification.md`, `plan.md` — cubre: todo
- [x] T018 Ajustes de la verificación: timeout e2e de 20 s, reintento idempotente del gasto tras cambiar el responsable, estados Finalizada y En garantía en los e2e de aprobación y reintegro.
  — archivos: `vitest.config.e2e.ts`, `cc/gastos/gastos.service.ts`, `test/e2e/caja-chica-*.e2e-spec.ts` — cubre: CA-3.3, Constitución VI

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 (CA-1.1–1.4) | T001, T004, T008, T009, T014, T016 | `caja-chica-fondos` |
| RF-2 (CA-2.1–2.4) | T003, T005, T008, T010, T015, T016 | `caja-chica-gastos`, unit `saldo` |
| RF-3 (CA-3.1–3.3) | T003, T006, T010, T015, T016 | `caja-chica-aprobacion`, unit `estados` |
| RF-4 (CA-4.1, 4.2) | T006, T011, T014, T015, T016 | `caja-chica-reintegros` |
| RF-5 (CA-5.1, 5.2) | T003, T007, T009, T015, T016 | `caja-chica-rendicion`, unit `csv` |
| Reglas 1–6 | T003–T011 | ver plan §7 |

## Dependencias
- T002 depende de T001. T003 depende de T002. T004–T007 dependen de T002.
- T008 depende de T002. T009 depende de T008. T010 depende de T008. T011 depende de T010.
- T012 depende de T009–T011. T013 depende de T012. T014–T015 dependen de T013.
- T016 depende de T014–T015. T017 va al final.
- **Camino crítico:** T001 → T002 → T008 → T010 → T011 → T012 → T013 → T015 → T016 → T017.
