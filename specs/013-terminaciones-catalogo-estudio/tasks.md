# Tareas 013: Selección de terminaciones y catálogo del estudio

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md) (aprobado por delegación, 28/12/2026)
- **Estado:** Aprobado (delegado por el usuario el 27/12/2026: modo automático, ver `AUTONOMIA.md`)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados
- **Rutas:** `ce/` = `src/modules/catalogo-estudio/` y `te/` = `src/modules/terminaciones/` del backend. `web/` = `sdp-imnovarq-web`. Los e2e están en `test/e2e/` del backend.

## Fase 1 — Preparación (backend)
- [x] T001 Modelo Prisma y migración de la 013 (plan §5):
  - tablas, enums, CHECK, UNIQUE, índice parcial de la opción recomendada y relaciones inversas;
  - `UPDATE` de permisos de N-060, con `parcial: { CLIENTE: ['APROBAR'] }` en `matriz-base.ts`;
  - aplicar en la base de desarrollo con `migrate deploy` (el diff tiene que quedar vacío).
  — archivos: `prisma/schema.prisma`, `prisma/migrations/…`, `src/modules/permisos/matriz-base.ts` — cubre: RF-1–RF-6, N-060
- [x] T002 Base común y esqueleto de los dos módulos:
  - códigos de error, `TipoMensaje` y plantillas, acciones de auditoría, variables de entorno de N-063;
  - `CatalogoEstudioPuertosModule`, `CatalogoEstudioModule` y `TerminacionesModule`, con `eventos.ts` y `parametros.ts`, registrados en `app.module.ts`;
  - nombres de controladores únicos (N-056).
  — archivos: `src/common/*`, `notificaciones-basicas/plantillas.ts`, `auditoria/auditoria.service.ts`, `src/config/entorno.ts`, `ce/*.module.ts`, `te/*.module.ts`, `src/app.module.ts` — cubre: RF-1–RF-6

## Fase 2 — Dominio y tests que fallan
- [x] T003 [P] Dominio puro con tests de tabla:
  - opciones, margen, recordatorio, lista y estados (de selección, compra, venta, pago y visita);
  - estados de la obra.
  — archivos: `ce/dominio/*`, `te/dominio/*` — cubre: RF-1–RF-6
- [x] T004 [P] Apoyo e2e más `catalogo-estudio-productos` y `catalogo-estudio-ventas`:
  - **productos:** alta con fotos, margen solo para la Arquitecta, edición hacia adelante;
  - **ventas:** se crean al elegir un producto, con pago único, validación con REC, pago manual, anulación al reabrir;
  - lista de ventas con resumen, sin tocar la 004 ni la 012.
  — archivos: `test/e2e/apoyo/terminaciones.ts`, `test/e2e/catalogo-estudio-*.e2e-spec.ts` — cubre: RF-3, RF-4, reglas 1, 2 y 4
- [x] T005 [P] e2e `terminaciones-selecciones` y `terminaciones-eleccion`:
  - crear con 2 a 4 opciones y una recomendada como máximo; email al titular; prórroga y cancelación;
  - el cliente elige (también vencida); comentarios; reabrir con motivo y sus condiciones; contacto Solo lectura 403;
  - estados de la obra.
  — archivos: `test/e2e/terminaciones-selecciones.e2e-spec.ts`, `test/e2e/terminaciones-eleccion.e2e-spec.ts` — cubre: RF-1, RF-2
- [x] T006 [P] e2e `terminaciones-visitas` y `terminaciones-recordatorios`:
  - **visitas:** agendar, modificar y cancelar; evento en Google Calendar por outbox; aviso al cliente;
  - **recordatorios:** barrido de la fecha límite y de la vencida (una vez cada uno), visita 24 h antes.
  — archivos: `test/e2e/terminaciones-visitas.e2e-spec.ts`, `test/e2e/terminaciones-recordatorios.e2e-spec.ts` — cubre: RF-2 (CA-2.2), RF-5
- [x] T007 [P] e2e `terminaciones-lista-compras`, `terminaciones-visibilidad` y `terminaciones-migracion`:
  - **lista de compras:** cuatro orígenes con su mapeo de estados; marcar la compra con la vía; la lista de la 009 no cambia;
  - **visibilidad:** seis perfiles, más un contacto Completo y uno Solo lectura; el Diseñador no ve precios, comentarios ni visitas; Administración solo ve ventas; auditoría;
  - **migración:** APROBAR para el cliente.
  — archivos: `test/e2e/terminaciones-lista-compras.e2e-spec.ts`, `test/e2e/terminaciones-visibilidad.e2e-spec.ts`, `test/e2e/terminaciones-migracion.e2e-spec.ts` — cubre: RF-2 (CA-2.3–CA-2.5), RF-6, regla 5, N-060

## Fase 3 — Núcleo (backend)
- [x] T008 Catálogo del estudio: `acceso.ts`, `vistas.ts`, `respuestas.ts`, `esquemas.ts`, registro tus de fotos de producto y `productos/`.
  — archivos: `ce/` — cubre: RF-3
- [x] T009 Ventas y pagos:
  - `ventas/`, con pago, validación con REC, rechazo y pago manual;
  - recibo PDF por outbox con su consumidor, y avisos;
  - puerto `VENTAS_CATALOGO` real.
  — archivos: `ce/ventas/`, `ce/avisos/`, `ce/puertos/` — cubre: RF-4
- [x] T010 Terminaciones: `acceso.ts`, `transiciones.ts`, vistas, registro de fotos de opción y `selecciones/` (crear, vista, prórroga, cancelar, elegir con la venta en la transacción, reabrir, comentarios, compra).
  — archivos: `te/` — cubre: RF-1, RF-2
- [x] T011 Visitas y avisos:
  - `visitas/`, con sus consumidores en `google-calendar`;
  - consumidor `terminaciones-avisos` y barrido BullMQ de los recordatorios.
  — archivos: `te/visitas/`, `te/avisos/`, `src/modules/google-calendar/google-calendar.service.ts` — cubre: RF-2 (CA-2.2), RF-5
- [x] T012 Lista de compras, arquitectura y contrato:
  - `lista/`;
  - `serializadores.spec` y el test de arquitectura de la regla 2;
  - exclusiones en `openapi.e2e`, exportar `openapi.json` y después ejecutar `touch src/main.ts` y comprobar la salud (N-056);
  - e2e de openapi, contrato y permisos.
  — archivos: `te/lista/`, `test/arquitectura/*`, `openapi.json`, `test/e2e/openapi.e2e-spec.ts` — cubre: RF-6, regla 2, Constitución II y V

## Fase 4 — Web
- [x] T013 Tipos y librerías puras con tests unit:
  - `npm run api:generar`;
  - `lib/terminaciones.ts` y `lib/catalogo-estudio.ts`;
  - destinos tus, mensajes de error y perfiles.
  — archivos: `web/lib/*`, `web/tests/unit/terminaciones.test.ts`, `web/tests/unit/catalogo-estudio.test.ts` — cubre: RF-1–RF-6
- [x] T014 Catálogo y ventas en el estudio: productos con fotos y margen (Arquitecta), ventas y validación de sus pagos (Administración, en el panel de cobros).
  — archivos: `web/app/(estudio)/catalogo-estudio/`, `web/app/(estudio)/administracion/cobros/`, `web/components/catalogo-estudio/` — cubre: RF-3, RF-4
- [x] T015 Terminaciones en el estudio:
  - `/obras/[id]/terminaciones`: crear la selección con sus opciones, prórroga, cancelar, reabrir, comentarios y marcar la compra;
  - lista de compras;
  - visitas en la agenda;
  - enlace desde la carpeta.
  — archivos: `web/app/(estudio)/obras/[id]/terminaciones/`, `web/components/terminaciones/`, agenda — cubre: RF-1, RF-2, RF-5, RF-6
- [x] T016 Portal del cliente `/mi-obra/terminaciones`:
  - fichas de opciones, elegir con Deslizar y comentar;
  - pagar la venta con comprobante;
  - visitas agendadas;
  - enlace desde `mi-obra`.
  — archivos: `web/app/(estudio)/mi-obra/terminaciones/` — cubre: RF-2, RF-4, RF-5

## Fase 5 — Pulido y verificación
- [ ] T017 Playwright `terminaciones.spec.ts` en celular, como un solo flujo encadenado:
  1. la Arquitecta da de alta un producto y crea una selección con una opción libre y una del catálogo;
  2. el cliente elige el producto;
  3. paga con comprobante y Administración lo valida;
  4. la Arquitecta agenda una visita y marca la compra.

  Revisar también `tests/agenda.spec.ts` y `tests/materiales.spec.ts`.
  — archivos: `web/tests/terminaciones.spec.ts` — cubre: RF-1–RF-6
- [ ] T018 Suite completa (backend unit y e2e, web unit, lint, build, Playwright) y `/sdd-verify`; notas en el plan §12.
  — archivos: `specs/013-terminaciones-catalogo-estudio/verification.md`, `plan.md` — cubre: todo
- [ ] T019 Ajustes de la verificación:
  - **M1:** la lista consolidada también en la pestaña Materiales para la Arquitecta.
  - **M2:** comentar exige `catalogo-estudio-ventas/APROBAR` para el cliente.
  - **M3:** terminaciones lee el catálogo solo por el puerto (productos y fotos). `ArchivoInvalido422` pasa a `common`. Un test de arquitectura permite importar del catálogo solo `puertos/` y `dominio/`.
  - **L1:** reabrir con la venta cobrada da `VENTA_CON_COBRO`.
  - **L2:** e2e de reabrir y pagar a la vez.
  - **L5:** `alConectar` no publica visitas de obras canceladas.
  - **L7:** reabrir exige obra con movimiento.
  - **L8:** la agenda avisa si fallan las visitas.
  — archivos: `te/`, `ce/puertos/`, `ce/dominio/estados.ts`, `src/common/`, `google-calendar`, `test/arquitectura/`, `test/e2e/terminaciones-*`, `test/e2e/catalogo-estudio-ventas`, `web/components/materiales/materiales-obra.tsx`, `web/app/(estudio)/agenda/agenda.tsx` — cubre: CA-6.1, regla 2, N-060, H5, H11

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|---|---|---|
| RF-1 (CA-1.1, CA-1.2) | T003, T010, T015 | unit `opciones`; e2e `terminaciones-selecciones` |
| RF-2 (CA-2.1–CA-2.5) | T003, T010, T011, T015, T016 | unit `recordatorio`; e2e `terminaciones-eleccion`, `-recordatorios`, `-lista-compras`, `-visibilidad` |
| RF-3 (CA-3.1, CA-3.2) | T003, T008, T014 | unit `margen`; e2e `catalogo-estudio-productos` |
| RF-4 (CA-4.1–CA-4.3) | T009, T014, T016 | e2e `catalogo-estudio-ventas` |
| RF-5 (CA-5.1, CA-5.2) | T011, T015, T016 | unit `recordatorio`; e2e `terminaciones-visitas` |
| RF-6 (CA-6.1) | T003, T012, T015 | unit `lista`; e2e `terminaciones-lista-compras` |
| Reglas 1–6, N-060 | T001, T003–T012 | según el plan §7 |

## Dependencias
- Lo primero es T001, después T002.
- T003–T007 son paralelas entre sí y dependen de T002.
- La cadena del backend es T008 → T009 → T010 → T011 → T012.
- T013 depende de T012; T014, T015 y T016 dependen de T013; T017 depende de T014–T016; T018 va al final.
- **Camino crítico:** T001 → T002 → T008 → T009 → T010 → T011 → T012 → T013 → T015 → T017 → T018.
