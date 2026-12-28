# Tareas 010: Legajos, credencial QR y pagos a contratistas

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md) (aprobado por delegación, 28/12/2026)
- **Estado:** Aprobado (delegado por el usuario el 27/12/2026: modo automático, ver `AUTONOMIA.md`)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados
- **Rutas:** `leg/` = `src/modules/legajos/` y `pag/` = `src/modules/pagos-contratistas/` del backend. `web/` = `sdp-imnovarq-web`. Los e2e están en `test/e2e/` del backend.

## Fase 1 — Preparación (backend)
- [x] T001 Modelo Prisma y migración `legajos_credencial_pagos`:
  - enums y las tablas de plan §5, con CHECK, únicos parciales e índices;
  - INSERT de legajos vacíos para las cuentas de contratistas y diseñadores que ya existen;
  - aplicar en la base de desarrollo.
  — archivos: `prisma/schema.prisma`, `prisma/migrations/…` — cubre: RF-1–RF-10
- [x] T002 Base común:
  - códigos de error nuevos, `TipoMensaje` y plantillas de email, acciones de auditoría;
  - `enmascararCbu` y `common/validacion/cbu.ts` (CBU y alias), con tests de tabla;
  - variables `LEGAJOS_*` y `.env.example`.
  — archivos: `src/common/errores/codigos.ts`, `src/common/puertos.ts`, `notificaciones-basicas/plantillas.ts`, `auditoria/auditoria.service.ts`, `src/common/privacidad/enmascarar.ts`, `src/common/validacion/cbu.ts`, `src/config/entorno.ts` — cubre: CA-1.1b, regla 5
- [x] T003 `archivos`: hook opcional `carpeta(entidadId)` en la definición de entidad, usado por `registrar` y `miniaturas` (H22). Probar que 002–009 no cambian.
  — archivos: `archivos/registro.ts`, `archivos/archivos.service.ts`, `archivos/miniaturas.processor.ts` — cubre: CA-8.3
- [x] T004 Esqueletos:
  - `LegajosModule`, `LegajosPuertosModule` y `PagosContratistasModule`, con `eventos.ts` y `parametros.ts`;
  - registro en `app.module.ts`.
  — archivos: `leg/*.module.ts`, `pag/*.module.ts`, `src/app.module.ts` — cubre: RF-1–RF-10

## Fase 2 — Dominio y tests que fallan
- [x] T005 [P] Dominio puro de legajos con tests de tabla: `completitud.ts`, `habilitacion.ts` (incluye `habilitadoHoy` y ayudante), `vencimientos.ts`, `estados.ts`.
  — archivos: `leg/dominio/*` — cubre: RF-1, RF-3, RF-7
- [x] T006 [P] Dominio puro de pagos con tests de tabla: `descuentos.ts` (`proponer`, `validar`, `repartir`).
  — archivos: `pag/dominio/*` — cubre: RF-8, RF-9, RF-10
- [x] T007 Fixtures e2e y Playwright: los contratistas nacen con el legajo completo y vigente salvo `legajo: 'ninguno'` (H24). Apoyo `test/e2e/apoyo/legajos.ts`.
  — archivos: `test/e2e/apoyo/datos.ts`, `test/e2e/apoyo/legajos.ts`, `web/tests/e2e/crear-personal.mts` — cubre: —
- [x] T008 [P] e2e `legajos` y `legajos-migracion`:
  - Administración completa todo, CBU inválido 400 sin repetir el valor;
  - el diseñador completa sin documentos;
  - pendientes (incompleto, vencido, por vencer, ayudante);
  - alta con legajo vacío; las cuentas que ya existían tienen legajo.
  — archivos: `test/e2e/legajos.e2e-spec.ts`, `test/e2e/legajos-migracion.e2e-spec.ts` — cubre: CA-1.1, 1.1b, 1.4, 1.6, regla 4
- [x] T009 [P] e2e `legajos-documentos`: subir y reemplazar documentos (el anterior queda); ayudantes con su ART, sin cuenta propia; baja del ayudante.
  — archivos: `test/e2e/legajos-documentos.e2e-spec.ts` — cubre: CA-1.2, 2.1, 2.2
- [x] T010 [P] e2e `legajos-habilitacion`:
  - enviar y reasignar a un contratista no habilitado da `CONTRATISTA_NO_HABILITADO`;
  - candidatos filtrados por gremio;
  - una tarea ya aceptada sin legajo se inicia igual;
  - el Gantt marca el motivo.
  — archivos: `test/e2e/legajos-habilitacion.e2e-spec.ts` — cubre: CA-1.3, 1.5, regla 1
- [x] T011 [P] e2e `legajos-vencimientos` con `RelojFalso`:
  - avisos a 30 y 15 días y el día del vencimiento, idempotentes;
  - días perdidos;
  - vencido con tareas futuras avisa a la Arquitecta sin cambiar estados.
  — archivos: `test/e2e/legajos-vencimientos.e2e-spec.ts` — cubre: CA-3.1, 3.2
- [x] T012 [P] e2e `legajos-cbu` y `legajos-historial`:
  - el contratista edita solo el nombre de fantasía;
  - cambio de CBU pendiente → confirmar o rechazar, auditoría enmascarada, segundo pedido 409;
  - historial con los mismos números que los candidatos;
  - foto en la galería.
  — archivos: `test/e2e/legajos-cbu.e2e-spec.ts`, `test/e2e/legajos-historial.e2e-spec.ts` — cubre: CA-4.1, 4.2, 5.1, 5.3, regla 3
- [x] T013 [P] e2e `credenciales`:
  - mi credencial y las de los ayudantes;
  - la pública muestra solo las claves exactas;
  - habilitado hoy con y sin turno, y con la ART del ayudante vencida;
  - revocar, la baja revoca, reemitir;
  - el token no queda en texto plano.
  — archivos: `test/e2e/credenciales.e2e-spec.ts` — cubre: CA-6.1, 6.2, 7.1, 7.1b, 7.2
- [x] T014 [P] e2e `pagos-contratistas` y `mis-cobros`:
  - a pagar con la cuenta confirmada;
  - pago con descuentos y comprobante (falta comprobante 422);
  - pagar dos veces da 409; reintento idempotente; concurrencia;
  - contratista dado de baja se paga;
  - anticipo con su validación;
  - mis cobros por tarea.
  — archivos: `test/e2e/pagos-contratistas.e2e-spec.ts`, `test/e2e/mis-cobros.e2e-spec.ts` — cubre: RF-8, RF-9, RF-10, regla 2, regla 6
- [x] T015 [P] e2e `legajos-visibilidad`: seis perfiles y contacto; recorrido profundo del JSON buscando claves y valores sensibles; auditoría, outbox, notificador y log sin datos sensibles; la Arquitecta ve la calificación y los demás no.
  — archivos: `test/e2e/legajos-visibilidad.e2e-spec.ts` — cubre: CA-1.7, 5.2, regla 5

## Fase 3 — Núcleo (backend)
- [x] T016 Legajos:
  - `acceso.ts`, `vistas.ts`, `respuestas.ts`;
  - lista con pendientes, detalle, edición por Administración (teléfono en `usuarios`, cambio de CBU confirmado);
  - registros tus `legajo-foto` y `legajo-documento`, documentos, descargas.
  — archivos: `leg/acceso.ts`, `leg/vistas.ts`, `leg/respuestas.ts`, `leg/legajos/`, `leg/archivos/` — cubre: RF-1
- [x] T017 Ayudantes (alta, edición, baja, foto) y mi legajo (lectura, nombre de fantasía).
  — archivos: `leg/ayudantes/`, `leg/mi-legajo/` — cubre: RF-2, CA-4.1
- [x] T018 Cambios de CBU: solicitar, listar, confirmar, rechazar, con eventos.
  — archivos: `leg/cbu/` — cubre: CA-4.2, regla 3
- [x] T019 Puertos reales:
  - `HabilitacionContratistaReal` (`habilitado`, `delGremio`, `habilitados`) y `LegajosReal` (`crearVacio` también para diseñadores, `alDarDeBaja`);
  - asignación y candidatos con `metricasContratistas`;
  - Gantt con `habilitado` y `motivo`;
  - correr la suite de tareas y cronograma.
  — archivos: `leg/puertos/`, `leg/metricas.ts`, `tareas/puertos/puertos.ts`, `tareas/asignacion/asignacion.service.ts`, `cronograma/vistas/gantt.ts`, `usuarios/usuarios.service.ts`, `src/common/puertos.ts`, `infraestructura/infraestructura.module.ts` — cubre: CA-1.3, 1.5, 5.1, regla 1, regla 4
- [x] T020 Credenciales:
  - emitir con hash y cifrado, `asegurar`, revocar, reemitir;
  - mi credencial;
  - vista y foto públicas (`@Publico`, `no-store`).
  — archivos: `leg/credenciales/` — cubre: RF-6, RF-7
- [x] T021 Vencimientos: barrido diario en BullMQ con marcas condicionales; consumidor `legajos-avisos` para vencimiento y CBU.
  — archivos: `leg/vencimientos/`, `leg/avisos/` — cubre: RF-3, H17
- [x] T022 Galería: `tieneFoto` real y foto del legajo para el cliente.
  — archivos: `tareas/galeria/galeria.service.ts` — cubre: CA-5.3
- [x] T023 Pagos:
  - a pagar, propuesta, registrar (con `marcarPagadas`, `FOR UPDATE`, reparto, saldo de anticipos, idempotencia);
  - lista, detalle, comprobante (tus con carpeta);
  - `obraPermite('PAGAR')` acepta la obra cancelada;
  - aviso por email.
  — archivos: `pag/pagos/`, `pag/archivos/`, `pag/avisos/`, `tareas/dominio/estados.ts` — cubre: RF-8, H19
- [x] T024 Anticipos (alta, lista, comprobante) y mis cobros.
  — archivos: `pag/anticipos/`, `pag/mis-cobros/` — cubre: RF-9, RF-10
- [x] T025 Arquitectura y contrato: `serializadores.spec` suma los módulos nuevos; exportar `openapi.json`; e2e de openapi y permisos.
  — archivos: `test/arquitectura/serializadores.spec.ts`, `openapi.json` — cubre: Constitución II y V

## Fase 4 — Web
- [x] T026 Tipos y librerías puras con tests unit:
  - `npm run api:generar`;
  - `lib/legajos.ts` (`cbuValido`, `aliasValido`, textos de faltantes y motivos) y `lib/pagos-contratistas.ts` (centavos, armado del pedido);
  - destinos en `lib/subidas.ts`, mensajes de error.
  — archivos: `web/lib/*`, `web/tests/unit/legajos.test.ts` — cubre: CA-1.1b, RF-8
- [x] T027 `/legajos` y `/legajos/[id]`: lista con pendientes; ficha por secciones (documentos, ayudantes, credenciales, cambio de CBU con Deslizar); edición solo para Administración.
  — archivos: `web/app/(estudio)/legajos/`, `web/components/legajos/` — cubre: RF-1, RF-2, CA-1.6, 1.7, 4.2, 5.1, 5.2
- [x] T028 `/mi-legajo`, `/mi-credencial` (QR con `qrcode`, mobile-first) y la página pública `/c/[token]`.
  — archivos: `web/app/(estudio)/mi-legajo/`, `web/app/(estudio)/mi-credencial/`, `web/app/c/[token]/`, `web/components/legajos/credencial.tsx` — cubre: RF-4, RF-6, RF-7
- [x] T029 Pagos en la web:
  - `administracion/a-pagar` (elegir tareas, descuentos editables, comprobante, registrar);
  - `administracion/pagos-contratistas` (historial y "Registrar anticipo");
  - `/mis-cobros`.
  — archivos: `web/app/(estudio)/administracion/a-pagar/`, `web/app/(estudio)/administracion/pagos-contratistas/`, `web/app/(estudio)/mis-cobros/` — cubre: RF-8, RF-9, RF-10
- [x] T030 Integración: navegación (`cabecera.tsx`, `lib/perfiles.ts`); aviso de habilitación en `tarea-007.tsx` y `gantt.tsx` (sale "Habilitación sin verificar"); foto en la galería.
  — archivos: `web/components/cabecera.tsx`, `web/lib/perfiles.ts`, `web/app/(estudio)/obras/[id]/cronograma/*`, `web/components/obras/galeria.tsx` — cubre: CA-1.5, 5.3

## Fase 5 — Pulido y verificación
- [x] T031 Playwright `legajos.spec.ts` en celular: Administración completa un legajo y sube un documento; el contratista ve su credencial y la pública; Administración paga con anticipo; el contratista ve mis cobros; la Arquitecta ve el aviso de legajo incompleto.
  — archivos: `web/tests/legajos.spec.ts` — cubre: RF-1, RF-6, RF-7, RF-8, RF-10, CA-1.5
- [x] T032 Suite completa (backend unit y e2e, web unit, lint, build, Playwright) y `/sdd-verify`; notas en el plan §12.
  — archivos: `specs/010-…/verification.md`, `plan.md` — cubre: todo
- [x] T033 Riesgos de la verificación: límite propio para el QR público, tarea sin monto no se paga, aviso de vencido a todas las Arquitectas y con tareas sin turnos, fecha de nacimiento con el día de Argentina.
  — archivos: `infraestructura/limite.module.ts`, `leg/avisos/avisos.service.ts`, `leg/esquemas.ts`, `pag/pagos/pagos.service.ts`, `test/e2e/pagos-contratistas.e2e-spec.ts` — cubre: CA-3.2, CA-7.2, CA-8.2

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 (CA-1.1–1.7) | T001, T002, T005, T008, T010, T015, T016, T019, T027, T030, T031 | `legajos`, `legajos-migracion`, `legajos-habilitacion`, `legajos-visibilidad`, unit `completitud`, `habilitacion`, `cbu` |
| RF-2 (CA-2.1, 2.2) | T009, T017, T027 | `legajos-documentos` |
| RF-3 (CA-3.1, 3.2) | T005, T011, T021 | `legajos-vencimientos`, unit `vencimientos` |
| RF-4 (CA-4.1, 4.2) | T012, T017, T018, T028 | `legajos-cbu`, unit `estados` |
| RF-5 (CA-5.1–5.3) | T012, T015, T019, T022, T030 | `legajos-historial`, `legajos-visibilidad` |
| RF-6 (CA-6.1, 6.2) | T013, T020, T028, T031 | `credenciales`, Playwright |
| RF-7 (CA-7.1, 7.1b, 7.2) | T005, T013, T020, T028, T031 | `credenciales`, unit `habilitacion` |
| RF-8 (CA-8.1–8.5) | T003, T006, T014, T023, T026, T029, T031 | `pagos-contratistas`, unit `descuentos` |
| RF-9 (CA-9.1, 9.2) | T006, T014, T024, T029 | `pagos-contratistas`, unit `descuentos` |
| RF-10 (CA-10.1) | T006, T014, T024, T029, T031 | `mis-cobros`, Playwright |
| Reglas 1–7 | T010, T014, T015, T018, T019, T021 | ver plan §7 |

## Dependencias
- T002–T004 dependen de T001. T005–T006 dependen de T004. T007 depende de T001.
- T008–T015 dependen de T007 (fixtures).
- T016 depende de T003. T017 y T018 dependen de T016.
- T019 depende de T005 y T016. T020 depende de T016 y T019. T021 depende de T016.
- T022 depende de T016. T023 depende de T003 y T006. T024 depende de T023. T025 depende de T016–T024.
- T026 depende de T025. T027–T030 dependen de T026. T031 depende de T027–T030. T032 va al final.
- **Camino crítico:** T001 → T004 → T005 → T016 → T019 → T020 → T023 → T024 → T025 → T026 → T029 → T031 → T032.
