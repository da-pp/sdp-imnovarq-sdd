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
  - Publicación asíncrona por eventos de dominio; ocupados con `events.list` (ver plan).
  - Manejo de fallos.
  - Desconexión dentro de la transacción de `transferirArquitecta`.

  Archivos: `backend/src/modules/google-calendar/`, `backend/src/modules/usuarios/usuarios.service.ts` — cubre: RF-4
- [x] T021 Extender `almacenamiento`:
  - `AlmacenamientoPort` suma `descargar`, `borrar` y `mover`; `guardar` sigue igual para la foto de perfil de la 001.
  - Adaptador de Google Drive.
  - Subida reanudable y worker de miniaturas.
  - Descarga validada por la API.

  Archivos: `backend/src/common/puertos.ts`, `backend/src/infraestructura/almacenamiento.ts`, `backend/src/modules/archivos/` — cubre: RF-5
- [x] T022 Módulo `relevamientos` con los puertos `RelevamientoParaFicha` y `AmbientesParaPresupuesto` — archivos: `backend/src/modules/relevamientos/` — cubre: RF-5

## Fase 4 — Integración (web)
- [x] T023 [P] Lista y ficha de clientes: línea de tiempo, inactivar y reactivar, contactos adicionales y externos, aviso de duplicados — archivos: `web/app/(estudio)/clientes/` — cubre: RF-1, RF-2, RF-3, RF-6
- [x] T024 [P] Agenda en vistas de día, semana y mes, con citas y ocupados, y reprogramación; conexión con Google desde Mi perfil — archivos: `web/app/(estudio)/agenda/`, `web/app/perfil/` — cubre: RF-4
- [x] T025 [P] Relevamiento mobile-first con cámara, compresión y cola de subida visible — archivos: `web/app/(estudio)/relevamientos/` — cubre: RF-5
- [x] T026 Pantalla para que el cliente confirme sus datos prellenados al crear la cuenta — archivos: `web/app/(auth)/registro/` — cubre: RF-1
- [x] T027 Tests de interfaz de la web (N5/N16 de la 001):
  - Vitest de la lógica de las pantallas nuevas.
  - Playwright: alta de cliente, cita y reprogramación, relevamiento con fotos.
  - Administración no ve citas ni relevamientos.

  Archivos: `web/tests/unit/`, `web/tests/clientes.spec.ts`, `web/tests/agenda.spec.ts`, `web/tests/relevamientos.spec.ts` — cubre: RF-1, RF-2, RF-4, RF-5

## Fase 5 — Pulido
- [x] T028 [P] Estados vacíos y pistas de primer uso en clientes, agenda y relevamientos — archivos: `web/app/` — cubre: —
- [x] T029 [P] OpenAPI:
  - Documentar los endpoints y los errores nuevos.
  - Exportar `openapi.json`.
  - Regenerar los tipos de la web.

  Archivos: `backend/src/modules/**`, `backend/openapi.json`, `web/lib/api/schema.d.ts` — cubre: —


## Fase 6 — Ajustes tras la verificación (aprobada el 2026-12-08)
Cada tarea empieza por su test (debe fallar) y después la implementación. Hallazgos en [verification.md](./verification.md).
- [x] T030 [P] Duplicados con fichas inactivas (H1): el aviso incluye las `INACTIVO` con su estado y la web ofrece «Reactivar» en lugar de crear otra; el índice único sigue siendo parcial; e2e y Vitest — archivos: `backend/src/modules/clientes/clientes.service.ts`, `backend/test/e2e/clientes.e2e-spec.ts`, `web/app/(estudio)/clientes/formulario-cliente.tsx`, `web/lib/clientes.ts` — cubre: RF-1 (CA-1.2)
- [x] T031 Datos fiscales en el formulario web (H2): tipo y número de documento (DNI o CUIT) y condición IVA, con la validación fiscal de la 001 (`web/lib/fiscales.ts`); Playwright — archivos: `web/app/(estudio)/clientes/formulario-cliente.tsx`, `web/tests/clientes.spec.ts` — cubre: RF-1 (CA-1.3)
- [x] T032 [P] Reconexión con Google (H3): `prompt: 'consent'` en el pedido de código; al desconectar se revoca el token en Google (si falla, se desconecta igual y se loguea sin datos personales); unit del adaptador con `googleapis` simulado — archivos: `web/app/perfil/_componentes/google-calendar.tsx`, `backend/src/modules/google-calendar/`, `backend/src/modules/google-calendar/calendario-google.ts` — cubre: RF-4 (CA-4.6, CA-4.8)
- [x] T033 Altas idempotentes con id del cliente (H7, Constitución VI): `id` UUID opcional en `POST /clientes`, `/citas`, `/relevamientos` y `/relevamientos/{id}/ambientes`; repetir con el mismo id y el mismo cuerpo devuelve el recurso existente (200) y con otro cuerpo, 409 `ID_EN_USO`; `actualizadoEn` en las respuestas de cliente, cita y ambiente; la web genera el id; OpenAPI y tipos regenerados; e2e — archivos: `backend/src/modules/clientes/`, `backend/src/modules/agenda/`, `backend/src/modules/relevamientos/`, `backend/openapi.json`, `web/lib/api/schema.d.ts` — cubre: RF-1, RF-4, RF-5
- [x] T034 [P] Edición sin dejar la ficha sin contacto (H4): `PATCH /clientes/{id}` valida email o teléfono sobre los valores resultantes (400 `CONTACTO_REQUERIDO`); e2e — archivos: `backend/src/modules/clientes/`, `backend/test/e2e/clientes.e2e-spec.ts` — cubre: RF-1 (CA-1.1)
- [x] T035 [P] Reprogramación como el alta (H6): `POST /citas/{id}/reprogramar` devuelve `superposiciones` y acepta `enviarConfirmacion`; la web muestra el aviso y la opción; e2e — archivos: `backend/src/modules/agenda/`, `web/app/(estudio)/agenda/cita.tsx` — cubre: RF-4 (CA-4.2)
- [x] T036 [P] Áreas táctiles de 44 px (H8, Constitución X): `min-h-11` en `Boton` (todas las variantes) y en los botones de la cola de subidas; Playwright que mide `boundingBox` en el proyecto `movil` — archivos: `web/components/ui/boton.tsx`, `web/app/(estudio)/relevamientos/[id]/subidas.tsx`, `web/tests/accesibilidad.spec.ts` — cubre: Constitución X
- [x] T037 [P] Prellenado protegido (H12): límite de intentos de la 001 en `GET /auth/registro-cliente/prellenado`; respuesta vacía si la ficha ya tiene cuenta; e2e y Playwright de la confirmación de datos con el doble del presupuesto — archivos: `backend/src/modules/usuarios/cuenta-cliente.controller.ts`, `backend/test/e2e/prellenado.e2e-spec.ts`, `web/tests/registro-cliente.spec.ts` — cubre: RF-1 (CA-1.4)
- [x] T038 Reglas que fuerza el backend (H15, H16):
  - Citas, relevamientos y contactos externos de un cliente `Inactivo` → 409 `CLIENTE_INACTIVO`.
  - `fichaParaVincular` ignora las fichas `Inactivo` (nunca 500); se crea una ficha nueva como en CA-1.1.
  - La web no ofrece agregar contactos adicionales si el cliente no está `Activo`.
  - La migración copia el teléfono solo si no lo comparte otro cliente.

  Archivos: `backend/src/modules/clientes/`, `backend/src/modules/agenda/`, `backend/src/modules/relevamientos/`, `backend/prisma/migrations/`, `web/app/(estudio)/clientes/[id]/contactos.tsx` — cubre: RF-1, RF-3, RF-4, RF-5, RF-6, Constitución IV
- [x] T039 [P] Cobertura y carpeta de miniaturas (H9, H10, H11):
  - Las miniaturas se guardan en la carpeta de la entidad también en Drive; unit del adaptador de Drive con un doble de `googleapis`.
  - e2e: transferir el rol, conectar a la nueva Arquitecta y ver publicadas sus citas futuras.
  - Unit del filtro de ocupados del adaptador real (eventos propios y `transparent`).
  - Tests de los puertos `RelevamientoParaFicha` y `AmbientesParaPresupuesto` (decimales como texto, `archivoIds`, orden).

  Archivos: `backend/src/modules/archivos/`, `backend/src/infraestructura/`, `backend/src/modules/google-calendar/`, `backend/src/modules/relevamientos/`, `backend/test/e2e/` — cubre: RF-4 (CA-4.7, CA-4.9), RF-5 (CA-5.6, CA-5.7)


## Fase 7 — Ajustes de la re-verificación (aprobada el 2026-12-08)
Cada tarea empieza por su test (debe fallar) y después la implementación. Hallazgos H17–H22 en [verification.md](./verification.md).
- [x] T040 [P] `CORS_ORIGENES_EXTRA` solo con orígenes `http`/`https` válidos; rechaza el origen `null` y cualquier otro esquema (H18); unit en `entorno.spec.ts` — archivos: `backend/src/config/entorno.ts`, `backend/src/config/entorno.spec.ts` — cubre: Constitución II
- [x] T041 Ficha siempre con contacto ante ediciones simultáneas (H19): `CHECK (email IS NOT NULL OR telefono_e164 IS NOT NULL)` en una migración nueva; la violación responde 400 `CONTACTO_REQUERIDO`; e2e con dos PATCH simultáneos — archivos: `backend/prisma/migrations/`, `backend/src/modules/clientes/`, `backend/test/e2e/clientes.e2e-spec.ts` — cubre: RF-1 (CA-1.1)
- [x] T042 [P] Citas ante reintentos (H20):
  - El reintento idempotente del alta responde `confirmacionEnviada: false` (no envió nada).
  - Si el email de confirmación falla después del commit (alta o reprogramación), la operación responde bien con `confirmacionEnviada: false` y se loguea sin datos personales.
  - La web, ante 409 `TRANSICION_INVALIDA` al reprogramar, recarga la agenda y avisa que la cita ya había cambiado.

  Archivos: `backend/src/modules/agenda/`, `backend/test/e2e/citas.e2e-spec.ts`, `web/app/(estudio)/agenda/` — cubre: RF-4 (CA-4.2, CA-4.4)
- [x] T043 Revocación lógica de contactos adicionales (H21, Constitución IV): el vínculo pasa a `REVOCADO` con `revocadoEn` y quién revocó, en lugar de borrarse; los revocados no tienen acceso (sesiones cerradas, permisos y alcance los ignoran) y no se listan como activos; volver a invitar al mismo contacto crea un vínculo nuevo; migración nueva; e2e de acceso y de listado — archivos: `backend/prisma/`, `backend/src/modules/clientes/contactos-adicionales/`, `backend/src/modules/permisos/`, `backend/test/e2e/contactos-adicionales.e2e-spec.ts` — cubre: RF-3 (CA-3.3)
- [x] T044 [P] Documentación (H13, H17, H22):
  - Plan: ajuste de orígenes de desarrollo (`CORS_ORIGENES_EXTRA`, `DEV_HOSTS_EXTRA`, base de la API según el host); §6 con el `id` de las altas, `ID_EN_USO`, `CLIENTE_INACTIVO` y `CONTACTO_REQUERIDO`; nota de la migración editada en T038 y regla de migraciones nuevas en adelante.
  - `tasks.md`: T020 con `events.list` y rutas reales de T021 y T023–T026.
  - Base de desarrollo: checksum de la migración editada actualizado en `_prisma_migrations` (sin reset).

  Archivos: `specs/002-clientes-agenda-relevamiento/plan.md`, `specs/002-clientes-agenda-relevamiento/tasks.md` — cubre: —


## Fase 8 — Pendiente de la verificación final (aprobada el 2026-12-08)
- [x] T045 Vinculación sin 500 cuando el contacto ya está en otras fichas (H23):
  - Si la ficha del presupuesto no se puede usar, se busca como respaldo una ficha `Potencial` sin cuenta con el email de la cuenta y se vincula esa.
  - Si aun así no queda email ni teléfono libre para crear la ficha, no se crea ninguna: responde 409 `CLIENTE_DUPLICADO` (nunca 500) y queda en la auditoría (`CLIENTE_VINCULACION_PENDIENTE`, sin datos personales en el detalle) para que la Arquitecta lo resuelva; un login posterior con el token lo vuelve a intentar.
  - e2e de los dos escenarios, también con el alta con Google (sin teléfono).

  Archivos: `backend/src/modules/clientes/clientes.service.ts`, `backend/src/modules/auth/`, `backend/test/e2e/clientes.e2e-spec.ts` — cubre: RF-1 (CA-1.1, CA-1.4)

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 | T002, T004, T015, T023, T026, T027, T030, T031, T033, T034, T037, T038, T041 | T005, T006, T014, T027, T030, T031, T033, T034, T037, T038, T041 |
| RF-2 | T004, T016, T023, T027 | T007, T014, T027 |
| RF-3 | T002, T017, T023, T038, T043 | T006, T008, T043 |
| RF-4 | T002, T003, T019, T020, T024, T027, T032, T033, T035, T038, T039, T042 | T009, T010, T011, T014, T027, T032, T033, T035, T038, T039, T042 |
| RF-5 | T002, T003, T021, T022, T025, T027, T033, T036, T038, T039 | T012, T014, T027, T033, T036, T038, T039 |
| RF-6 | T002, T018, T023, T038 | T013, T038 |

## Dependencias
- **Requisito previo:** la spec 001 implementada (auth, permisos, auditoría, notificaciones básicas). Está cerrada y mergeada.
- **Fase 1:** T001 es independiente de todo. T003 y T004 se pueden hacer en paralelo con T002.
- **Fase 2:** depende de T002.
- **Fase 3:** cada tarea depende de sus tests. Además:
  - T017 depende de T015.
  - T020 depende de T019.
  - T022 depende de T021.
- **Fase 4:** depende de los endpoints de la Fase 3 y de T029, que regenera los tipos de la web.
- **Fase 6:** T030, T031, T034 y T038 tocan `clientes`: van en ese orden. T033 va al final porque cambia las altas de clientes, citas y relevamientos que tocan T030, T035 y T038. T032, T036, T037 y T039 son independientes.
- **Fase 7:** T041 y T043 crean migraciones y van en ese orden. T040, T042 y T044 son independientes.
