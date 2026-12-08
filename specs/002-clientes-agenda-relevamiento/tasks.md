# Tareas 002: Clientes, agenda y relevamiento

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md)
- **Leyenda:**
  - `[P]`: la tarea se puede hacer en paralelo con otras.
  - `cubre:`: requisitos que la tarea cubre.
  - Rutas: `backend/` y `web/`.
- **Convenciones de la 001:**
  - Tests unitarios junto al código.
  - e2e en `backend/test/e2e/` y tests de visibilidad en `backend/test/visibilidad/`.
  - Web: Vitest en `web/tests/unit/` y Playwright en `web/tests/*.spec.ts`.
  - Un commit por tarea, con su ID en el mensaje.

## Fase 1 — Preparación
- [x] T001 [P] CI de la web (R3 de la 001): lint, typecheck, Vitest, build y Playwright en cada push y PR — archivos: `web/.github/workflows/ci.yml` — cubre: Constitución XI
- [x] T002 Modelo Prisma y migración del modelo de clientes:
  - Tablas: `clientes`, `contactos_externos`, `citas`, `relevamientos`, `ambientes_relevados`, `archivos` y `conexiones_google`.
  - Índices únicos parciales de `clientes`.
  - `cita_anterior_id` único.
  - Migración de datos idempotente: fichas `ACTIVO` para los usuarios CLIENTE existentes y remapeo de `contactos_adicionales.cliente_id` con su clave foránea.

  Archivos: `backend/prisma/schema.prisma`, `backend/prisma/migrations/` — cubre: RF-1, RF-3, RF-4, RF-5, RF-6
- [x] T003 [P] Elegir las librerías:
  - Comparar los paquetes oficiales de Nest con las librerías externas para la subida reanudable, los jobs diferidos y la publicación confiable a Google (plan §2).
  - Registrar la elección en `decisiones.md`.

  Archivos: `.sdd/base/decisiones.md` — cubre: RF-4, RF-5
- [x] T004 Matriz de permisos:
  - La celda Administración · Clientes, citas, relevamiento pasa a `P`, con acción parcial de solo lectura de la ficha.
  - El test de transcripción vuelve a coincidir con `permisos.md`.

  Archivos: `backend/src/modules/permisos/matriz-base.ts`, `backend/src/modules/permisos/matriz-base.spec.ts` — cubre: RF-1, RF-2

## Fase 2 — Tests (primero deben fallar)
- [x] T005 [P] e2e de clientes:
  - Alta de cliente potencial.
  - Aviso de duplicados, y dos altas simultáneas con el mismo email: una 201 y otra 409 `CLIENTE_DUPLICADO`.
  - Inactivar y reactivar: el estado sale de la cuenta; transiciones simultáneas.
  - Vinculación con la cuenta y prellenado, con un doble del link de presupuesto.
  - Cada transición auditada.

  Archivos: `backend/test/e2e/clientes.e2e-spec.ts` — cubre: RF-1
- [x] T006 [P] e2e de la migración: una base con un cliente y un contacto adicional creados como en la 001 termina con su ficha `ACTIVO` y el contacto apuntando a ella; correr la migración dos veces no cambia nada — archivos: `backend/test/e2e/clientes-migracion.e2e-spec.ts` — cubre: RF-1, RF-3
- [x] T007 [P] e2e de la ficha: línea de tiempo, búsqueda y filtros por estado (los inactivos solo aparecen al filtrarlos) — archivos: `backend/test/e2e/clientes-ficha.e2e-spec.ts` — cubre: RF-2
- [x] T008 [P] e2e de contactos adicionales:
  - Invitación, cambio de permiso y revocación que cierra las sesiones en la misma transacción.
  - Cliente no activo rechazado con 409 `CLIENTE_NO_ACTIVO`.
  - Todo auditado.
  - 001/RF-8 probado sobre una ruta real de la ficha (N5): CA-8.1, el contacto ve la ficha de su cliente como el cliente. CA-8.2 (aprobar y subir comprobantes) no tiene ruta en la 002; se prueba con las de las specs 003 y 004.

  Archivos: `backend/test/e2e/contactos-adicionales.e2e-spec.ts` — cubre: RF-3
- [x] T009 [P] e2e de citas:
  - Estados.
  - Reprogramación: la original queda `REPROGRAMADA` y se crea una nueva enlazada.
  - Transiciones simultáneas: un 200 y un 409, una sola auditoría.
  - Aviso de superposición y email de confirmación.

  Archivos: `backend/test/e2e/citas.e2e-spec.ts` — cubre: RF-4
- [x] T010 [P] Test del recordatorio a 24 h con el reloj falso:
  - Se envía para una cita `AGENDADA`.
  - Al reprogramar, sale 24 h antes de la nueva.
  - No sale si la cita se canceló o se realizó.

  Archivos: `backend/src/modules/agenda/recordatorio.spec.ts`, `backend/test/e2e/citas.e2e-spec.ts` — cubre: RF-4
- [x] T011 [P] e2e de Google Calendar con un doble:
  - Publicar, mover y cancelar eventos.
  - Ocupados en la agenda, que cuentan para la superposición.
  - Una caída de Google no hace fallar la agenda y marca `CON_ERROR`.
  - Al transferir el rol de Arquitecta se desconecta la saliente.

  Archivos: `backend/test/e2e/google-calendar.e2e-spec.ts` — cubre: RF-4
- [x] T012 [P] e2e de relevamientos:
  - Ambientes, medidas, fotos y adjuntos.
  - Subida interrumpida y retomada.
  - La descarga valida el permiso.

  Archivos: `backend/test/e2e/relevamientos.e2e-spec.ts` — cubre: RF-5
- [x] T013 [P] e2e de contactos externos, y que nunca obtengan acceso — archivos: `backend/test/e2e/contactos-externos.e2e-spec.ts` — cubre: RF-6
- [x] T014 [P] Tests de visibilidad:
  - Solo la Arquitecta escribe.
  - Administración lee la ficha (contacto y fiscales) pero no las citas ni los relevamientos.
  - El cliente ve lo suyo.
  - Sis no ve datos de clientes.

  Archivos: `backend/test/visibilidad/clientes.spec.ts` (matriz), `backend/test/e2e/clientes-visibilidad.e2e-spec.ts` (recorte por módulo) — cubre: RF-1, RF-2, RF-4, RF-5

## Fase 3 — Implementación núcleo
- [x] T015 Módulo `clientes`:
  - CRUD con normalización de teléfono.
  - Duplicados: aviso, y 409 por índice.
  - Estados con transiciones condicionadas.
  - `ClientesPort.crearOVincular` real, que reemplaza a `ClientesNulos`.
  - Auditoría.

  Archivos: `backend/src/modules/clientes/`, `backend/src/common/puertos.ts`, `backend/src/infraestructura/implementaciones.ts` — cubre: RF-1
- [x] T016 Línea de tiempo y búsqueda; presupuestos y obras por puertos nulos hasta las specs 003 y 005 — archivos: `backend/src/modules/clientes/linea-de-tiempo/` — cubre: RF-2
- [x] T017 Contactos adicionales sobre la tabla y el alcance de la 001: alta con invitación, cambio de permiso, revocación con `revocarTodas(id, tx)` y auditoría — archivos: `backend/src/modules/clientes/contactos-adicionales/` — cubre: RF-3
- [x] T018 Contactos externos — archivos: `backend/src/modules/clientes/contactos-externos/` — cubre: RF-6
- [x] T019 Módulo `agenda`:
  - Citas con máquina de estados condicionada.
  - Reprogramación transaccional.
  - Superposición.
  - Emails.
  - Recordatorio diferido que sigue a la cita.
  - Auditoría.

  Archivos: `backend/src/modules/agenda/` — cubre: RF-4
- [x] T020 Módulo `google-calendar`:
  - OAuth con tokens cifrados con `CIFRADO_CLAVE`.
  - Publicación asíncrona por eventos de dominio y free/busy.
  - Manejo de fallos.
  - Desconexión dentro de la transacción de `transferirArquitecta`.

  Archivos: `backend/src/modules/google-calendar/`, `backend/src/modules/usuarios/usuarios.service.ts` — cubre: RF-4
- [x] T021 Extender `almacenamiento`:
  - `AlmacenamientoPort` suma `descargar`, `borrar` y `mover`; `guardar` sigue igual para la foto de perfil de la 001.
  - Adaptador de Google Drive.
  - Subida reanudable y worker de miniaturas.
  - Descarga validada por la API.

  Archivos: `backend/src/common/puertos.ts`, `backend/src/infraestructura/`, `backend/src/modules/almacenamiento/` — cubre: RF-5
- [x] T022 Módulo `relevamientos` con los puertos `RelevamientoParaFicha` y `AmbientesParaPresupuesto` — archivos: `backend/src/modules/relevamientos/` — cubre: RF-5

## Fase 4 — Integración (web)
- [ ] T023 [P] Lista y ficha de clientes: línea de tiempo, inactivar y reactivar, contactos adicionales y externos, aviso de duplicados — archivos: `web/app/clientes/` — cubre: RF-1, RF-2, RF-3, RF-6
- [ ] T024 [P] Agenda en vistas de día, semana y mes, con citas y ocupados, y reprogramación; conexión con Google desde Mi perfil — archivos: `web/app/agenda/`, `web/app/perfil/` — cubre: RF-4
- [ ] T025 [P] Relevamiento mobile-first con cámara, compresión y cola de subida visible — archivos: `web/app/relevamientos/` — cubre: RF-5
- [ ] T026 Pantalla para que el cliente confirme sus datos prellenados al crear la cuenta — archivos: `web/app/(auth)/` — cubre: RF-1
- [ ] T027 Tests de interfaz de la web (N5/N16 de la 001):
  - Vitest de la lógica de las pantallas nuevas.
  - Playwright: alta de cliente, cita y reprogramación, relevamiento con fotos.
  - Administración no ve citas ni relevamientos.

  Archivos: `web/tests/unit/`, `web/tests/clientes.spec.ts`, `web/tests/agenda.spec.ts`, `web/tests/relevamientos.spec.ts` — cubre: RF-1, RF-2, RF-4, RF-5

## Fase 5 — Pulido
- [ ] T028 [P] Estados vacíos y pistas de primer uso en clientes, agenda y relevamientos — archivos: `web/app/` — cubre: —
- [x] T029 [P] OpenAPI:
  - Documentar los endpoints y los errores nuevos.
  - Exportar `openapi.json`.
  - Regenerar los tipos de la web.

  Archivos: `backend/src/modules/**`, `backend/openapi.json`, `web/lib/api/schema.d.ts` — cubre: —

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 | T002, T004, T015, T023, T026, T027 | T005, T006, T014, T027 |
| RF-2 | T004, T016, T023, T027 | T007, T014, T027 |
| RF-3 | T002, T017, T023 | T006, T008 |
| RF-4 | T002, T003, T019, T020, T024, T027 | T009, T010, T011, T014, T027 |
| RF-5 | T002, T003, T021, T022, T025, T027 | T012, T014, T027 |
| RF-6 | T002, T018, T023 | T013 |

## Dependencias
- **Requisito previo:** la spec 001 implementada (auth, permisos, auditoría, notificaciones básicas). Está cerrada y mergeada.
- **Fase 1:** T001 es independiente de todo. T003 y T004 se pueden hacer en paralelo con T002.
- **Fase 2:** depende de T002.
- **Fase 3:** cada tarea depende de sus tests. Además:
  - T017 depende de T015.
  - T020 depende de T019.
  - T022 depende de T021.
- **Fase 4:** depende de los endpoints de la Fase 3 y de T029, que regenera los tipos de la web.
