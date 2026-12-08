# Tareas 001: Usuarios, acceso y auditoría

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados · rutas: `backend/` = repo `sdp-imnovarq-backend`, `web/` = repo `sdp-imnovarq-web`

## Fase 1 — Preparación
- [x] T001 Crear repo backend NestJS (ESM) con TypeScript estricto, oxlint, Prettier, Vitest y estructura `src/modules/` — archivos: `backend/` — cubre: —
- [x] T002 [P] Docker Compose de desarrollo con PostgreSQL y Redis; Prisma inicializado y migración vacía — archivos: `backend/docker-compose.yml`, `backend/prisma/schema.prisma` — cubre: —
- [x] T003 [P] Configuración tipada por entorno (Postgres, Redis, Resend, Google OAuth, JWT) con validación al arrancar — archivos: `backend/src/config/` — cubre: —
- [x] T004 [P] Generación de OpenAPI y formato de errores RFC 9457 con códigos de negocio — archivos: `backend/src/common/` — cubre: —
- [x] T005 [P] CI en GitHub Actions: lint, tests unitarios y e2e con Testcontainers — archivos: `backend/.github/workflows/ci.yml` — cubre: —
- [x] T006 [P] Crear repo web Next.js con tokens del design system (paleta, Cormorant + Inter cargadas como fuentes web) y cliente de API generado desde OpenAPI — archivos: `web/` — cubre: —
- [x] T007 Modelo Prisma de usuarios, contactos, sesiones, códigos, permisos, auditoría, historial y soporte; migración con índice único parcial de Arquitecta activa y permisos de base sin UPDATE/DELETE en auditoría — archivos: `backend/prisma/` — cubre: RF-6, RF-10
- [x] T008 Seed de la matriz de permisos desde `.sdd/base/permisos.md` y de la cuenta inicial de Sis — archivos: `backend/prisma/seed.ts` — cubre: RF-9

## Fase 2 — Tests (primero deben fallar)
- [x] T009 [P] e2e alta de cuenta por Sis, email duplicado y email de activación encolado — archivos: `backend/test/e2e/usuarios-alta.e2e-spec.ts` — cubre: RF-1
- [x] T010 [P] e2e activación desde presupuesto: cuenta nueva y cuenta existente — archivos: `backend/test/e2e/cuenta-cliente.e2e-spec.ts` — cubre: RF-2
- [x] T011 [P] e2e login local: ok, mensaje genérico, bloqueo temporal, cuentas bloqueadas o de baja, refresh rotativo y reuso detectado — archivos: `backend/test/e2e/login.e2e-spec.ts` — cubre: RF-3
- [x] T012 [P] e2e login con Google para clientes (id_token simulado), rechazo para perfiles internos, vincular y desvincular sin quedar sin método — archivos: `backend/test/e2e/login-google.e2e-spec.ts` — cubre: RF-3
- [x] T013 [P] e2e 2FA obligatorio para Arq, Adm y Sis; opcional para el resto; reseteo por Sis con email — archivos: `backend/test/e2e/dosfa.e2e-spec.ts` — cubre: RF-4
- [x] T014 [P] e2e recuperación de contraseña: respuesta genérica, expiración, uso único, cierre de sesiones — archivos: `backend/test/e2e/recuperar.e2e-spec.ts` — cubre: RF-5
- [x] T015 [P] e2e bloqueo, desbloqueo, baja lógica, regla de última Arquitecta y contratista con tareas (puerto simulado) — archivos: `backend/test/e2e/usuarios-estado.e2e-spec.ts` — cubre: RF-6
- [x] T016 [P] e2e Mi perfil: campos editables por perfil, historial de cambios, firma y matrícula, notificaciones obligatorias no desactivables — archivos: `backend/test/e2e/mi-perfil.e2e-spec.ts` — cubre: RF-7
- [x] T017 [P] Tests de visibilidad de contactos adicionales (solo lectura vs completo) y de que no acceden al chat — archivos: `backend/test/visibilidad/contactos.spec.ts` — cubre: RF-8
- [x] T018 [P] e2e edición de permisos, restricciones duras no editables y notificación inmediata a la Arquitecta — archivos: `backend/test/e2e/permisos.e2e-spec.ts` — cubre: RF-9
- [x] T019 [P] e2e auditoría: registro de cada acción crítica, filtros, imposibilidad de editar o borrar — archivos: `backend/test/e2e/auditoria.e2e-spec.ts` — cubre: RF-10
- [x] T020 [P] e2e modo soporte: consentimiento, solo lectura, expiración a los 60 min, auditoría por request — archivos: `backend/test/e2e/soporte.e2e-spec.ts` — cubre: RF-11

## Fase 3 — Implementación núcleo
- [x] T021 Módulo `auditoria`: servicio de escritura, interceptor y suscriptor de eventos — archivos: `backend/src/modules/auditoria/` — cubre: RF-10
- [x] T022 Módulo `permisos`: `PermisosGuard`, decorador `@Requiere`, resolución de alcance, restricciones duras, caché con invalidación — archivos: `backend/src/modules/permisos/` — cubre: RF-8, RF-9
- [x] T023 Módulo `auth` local: login, throttling, JWT de acceso, refresh rotativo con familias, logout — archivos: `backend/src/modules/auth/` — cubre: RF-3
- [x] T024 Estrategia Google OAuth para Cliente y Contacto, vinculación por email verificado — archivos: `backend/src/modules/auth/google/` — cubre: RF-3
- [x] T025 2FA TOTP y por email, obligatoriedad por perfil, reseteo — archivos: `backend/src/modules/auth/dosfa/` — cubre: RF-4
- [x] T026 Recuperación de contraseña y activación de invitaciones — archivos: `backend/src/modules/auth/` — cubre: RF-1, RF-5
- [x] T027 Módulo `usuarios`: alta por Sis, bloqueo, baja lógica, `TareasAbiertasPort` con implementación vacía, legajo vacío para contratistas — archivos: `backend/src/modules/usuarios/` — cubre: RF-1, RF-6
- [x] T028 Activación de cuenta de cliente a partir de un token de presupuesto (interfaz consumida por spec 003) — archivos: `backend/src/modules/usuarios/cuenta-cliente/` — cubre: RF-2
- [x] T029 `/yo`: edición por perfil, historial de datos, firma y matrícula, preferencias con obligatorias bloqueadas — archivos: `backend/src/modules/usuarios/yo/` — cubre: RF-7
- [x] T030 Contactos adicionales: alcance y permisos de solo lectura o completo — archivos: `backend/src/modules/permisos/alcance/` — cubre: RF-8
- [x] T031 Módulo `soporte` con token temporal de solo lectura — archivos: `backend/src/modules/soporte/` — cubre: RF-11
- [x] T032 `NotificadorPort` con adaptador Resend y cola BullMQ (invitaciones, recuperación, 2FA, cambios de permisos) — archivos: `backend/src/modules/notificaciones-basicas/` — cubre: RF-1, RF-4, RF-5, RF-9

## Fase 4 — Integración (web)
- [x] T033 [P] Pantallas de login (email y Google), activación, recuperación y 2FA, mobile-first — archivos: `web/app/(auth)/` — cubre: RF-2, RF-3, RF-4, RF-5
- [x] T034 [P] Mi perfil: datos, firma, Google vinculado, 2FA y notificaciones — archivos: `web/app/perfil/` — cubre: RF-7
- [x] T035 [P] Administración del sistema: usuarios, permisos (con restricciones bloqueadas), auditoría, solicitudes de soporte — archivos: `web/app/sistema/` — cubre: RF-1, RF-6, RF-9, RF-10, RF-11
- [x] T036 e2e Playwright del flujo de login con 2FA y del alta por Sis — archivos: `web/tests/auth.spec.ts` — cubre: RF-1, RF-3, RF-4

## Fase 5 — Pulido
- [x] T037 [P] Rate limiting y cabeceras de seguridad; revisión de logs sin datos personales — archivos: `backend/src/main.ts` — cubre: RNF
- [x] T038 [P] Documentar endpoints y códigos de error en OpenAPI — archivos: `backend/src/modules/**` — cubre: —

## Fase 6 — Ajustes tras la verificación (aprobada el 2026-12-07)
Cada tarea empieza por su test (debe fallar) y después la implementación.
- [x] T039 [P] Email de cambio de permisos: link a `/sistema/auditoria?accion=PERMISO_CAMBIADO`, nombre de quien hizo el cambio y fecha de `RelojPort`; tests unitarios de `plantilla()` — archivos: `backend/src/modules/notificaciones-basicas/`, `backend/src/modules/permisos/` — cubre: RF-9
- [x] T040 Conectar `permisoEfectivoDeContacto` en `PermisosGuard` para CONTACTO; e2e: contacto `Solo lectura` → 403 al escribir, `Completo` puede aprobar — archivos: `backend/src/modules/permisos/`, `backend/test/e2e/contactos-acceso.e2e-spec.ts` — cubre: RF-8
- [x] T041 Auditar `CLIENTE_ALTA` (registro y Google), `GOOGLE_VINCULADO`, `GOOGLE_DESVINCULADO`, `DOSFA_DESACTIVADO`, `DOSFA_FALLIDO` y `CONTRASENA_RESTABLECIDA`, con sus e2e — archivos: `backend/src/modules/auth/`, `backend/src/modules/usuarios/`, `backend/test/e2e/auditoria.e2e-spec.ts` — cubre: RF-10
- [x] T042 [P] `TRUST_PROXY` obligatoria con `NODE_ENV=production`; `NEXT_PUBLIC_GOOGLE_CLIENT_ID` y `ALMACENAMIENTO_DIR` en `.env.example` y validados — archivos: `backend/src/config/`, `backend/.env.example`, `web/.env.example` — cubre: RNF
- [x] T043 [P] Tope de 5 códigos 2FA fallidos por desafío (el desafío se invalida) y bloqueo por usuario como en CA-3.2; e2e — archivos: `backend/src/modules/auth/`, `backend/test/e2e/dosfa.e2e-spec.ts` — cubre: RF-4, RNF
- [x] T044 [P] Máquinas de estado de Usuario y SolicitudSoporte en `.sdd/base/estados.md` — archivos: `.sdd/base/estados.md` — cubre: Constitución IV
- [x] T045 Alta con Google: foto a `AlmacenamientoPort` (hosts permitidos, tope y timeout), `datosPendientes` en la sesión; web `/completar-datos` con redirección; e2e y Playwright — archivos: `backend/src/modules/auth/`, `web/app/(auth)/completar-datos/`, `backend/test/e2e/login-google.e2e-spec.ts` — cubre: RF-3
- [x] T046 [P] `datosFiscales` tipado con DNI o CUIT validados en `registro-cliente`; campo DNI/CUIT en el formulario web; e2e y test de componente — archivos: `backend/src/modules/usuarios/cuenta-cliente.controller.ts`, `web/app/(auth)/registro/` — cubre: RF-2
- [x] T047 Transferir rol de Arquitecta: `POST /usuarios/transferir-arquitecta`, transaccional, auditado y con emails; botón en `/sistema/usuarios`; e2e — archivos: `backend/src/modules/usuarios/`, `web/app/sistema/usuarios/`, `backend/test/e2e/usuarios-estado.e2e-spec.ts` — cubre: RF-6
- [x] T048 [P] Enmascarar email y teléfono de CLIENTE y CONTACTO para Sis en `GET /usuarios` y en soporte; test de visibilidad — archivos: `backend/src/modules/usuarios/`, `backend/src/modules/soporte/`, `backend/test/visibilidad/` — cubre: RF-1
- [x] T049 [P] `npm run bench:login` con autocannon y Testcontainers; falla si p95 > 1 s; procedimiento en el README — archivos: `backend/test/bench/`, `backend/package.json` — cubre: RNF

## Fase 7 — Ajustes de la segunda verificación (aprobada el 2026-12-07)
Cada tarea empieza por su test (debe fallar) y después la implementación.
- [x] T050 [P] `LOGIN_FALLIDO` sin email en claro: guardar un hash del email (para correlacionar) y, para Sis, nada que identifique a un cliente; e2e — archivos: `backend/src/modules/auth/auth.service.ts`, `backend/test/e2e/auditoria.e2e-spec.ts` — cubre: RF-10, Constitución II
- [x] T051 [P] Token de soporte solo para el Sis que hizo la solicitud; con el token, rechazar si el usuario observado o el Sis ya no están activos; e2e — archivos: `backend/src/modules/soporte/`, `backend/src/modules/auth/jwt.strategy.ts`, `backend/test/e2e/soporte.e2e-spec.ts` — cubre: RF-11
- [x] T052 [P] Alta del cliente (registro y Google) con usuario y `CLIENTE_ALTA` en una transacción; email repetido en el alta con Google → `409 CUENTA_EXISTENTE`; e2e — archivos: `backend/src/modules/usuarios/cuenta-cliente.controller.ts`, `backend/src/modules/auth/auth.service.ts` — cubre: RF-2, RF-3
- [x] T053 Transferencia de Arquitecta: actualizar con condición de estado dentro de la transacción, `estadoAnterior` en el detalle, e2e con una cuenta de Administración que ya tiene 2FA — archivos: `backend/src/modules/usuarios/usuarios.service.ts`, `backend/test/e2e/transferir-arquitecta.e2e-spec.ts` — cubre: RF-6
- [x] T054 [P] `PATCH /yo`: clientes y contactos no pueden dejar el teléfono vacío; e2e — archivos: `backend/src/modules/usuarios/yo.service.ts`, `backend/test/e2e/mi-perfil.e2e-spec.ts` — cubre: RF-3, RF-7
- [x] T055 [P] `FotosGoogle`: leer en streaming con corte a los 2 MB y comprobar los bytes iniciales (JPEG, PNG o WebP); unit — archivos: `backend/src/infraestructura/fotos-externas.ts` — cubre: RF-3

## Fase 8 — Ajustes de la tercera verificación (aprobada el 2026-12-07)
Cada tarea empieza por su test (debe fallar) y después la implementación.
- [x] T056 [P] `emailHash` de `LOGIN_FALLIDO` con HMAC-SHA256 y una clave derivada de `CIFRADO_CLAVE` (no se puede confirmar por diccionario); e2e — archivos: `backend/src/modules/auth/`, `backend/test/e2e/auditoria.e2e-spec.ts` — cubre: RF-10, Constitución II
- [x] T057 [P] Cierre anticipado del modo soporte: `Aceptada → Expirada` cuando el usuario observado o el Sis dejan de estar activos, con `fin` actualizado y `SOPORTE_EXPIRADA` en la auditoría; e2e — archivos: `backend/src/modules/auth/jwt.strategy.ts`, `backend/test/e2e/soporte.e2e-spec.ts` — cubre: RF-11, Constitución IV
- [x] T058 [P] Email repetido en el alta con Google: unit de `crearCliente` con P2002, e2e más estricto y link a "iniciar sesión" en la web; `FotosGoogle` cancela el cuerpo que descarta — archivos: `backend/src/modules/auth/`, `backend/test/e2e/cuenta-cliente.e2e-spec.ts`, `backend/src/infraestructura/fotos-externas.ts`, `web/app/(auth)/registro/formulario-registro.tsx` — cubre: RF-2, RF-3

## Fase 9 — Ajustes de la cuarta verificación (aprobada el 2026-12-07)
- [x] T059 Cerrar las solicitudes de soporte `ACEPTADA` en la misma transacción que bloquea, da de baja o transfiere a la Arquitecta, cuando la cuenta afectada es la observada o la solicitante (`fin` = ahora, `SOPORTE_EXPIRADA` una sola vez); la comprobación de `jwt.strategy.ts` queda como red de seguridad; e2e por las rutas reales, sin volver a usar el token, y con requests repetidos — archivos: `backend/src/modules/soporte/expiracion.ts`, `backend/src/modules/usuarios/usuarios.service.ts`, `backend/src/modules/auth/jwt.strategy.ts`, `backend/test/e2e/soporte.e2e-spec.ts` — cubre: RF-6, RF-11, Constitución IV

## Fase 10 — Ajustes de la quinta verificación (aprobada el 2026-12-07)
Cada tarea empieza por su test (debe fallar) y después la implementación.
- [x] T060 Corregir la expiración anticipada (T059): solo cierra solicitudes con `fin` futuro (las ya vencidas pasan a `EXPIRADA` sin tocar `fin` ni auditar); la transferencia cierra también las solicitudes que observan a la nueva Arquitecta (`motivo: PERFIL_CAMBIADO`); e2e de solicitud vencida, de token sobre la nueva Arquitecta y de requests en paralelo por la red de seguridad — archivos: `backend/src/modules/soporte/expiracion.ts`, `backend/src/modules/usuarios/usuarios.service.ts`, `backend/test/e2e/soporte.e2e-spec.ts`, `backend/test/e2e/transferir-arquitecta.e2e-spec.ts` — cubre: RF-6, RF-11, Constitución II y IV
- [x] T061 Rechazar las solicitudes `PENDIENTE` de una cuenta (observada o solicitante) en la misma transacción que la bloquea, la da de baja o la saca como Arquitecta; `SOPORTE_RECHAZADA` automática con motivo; e2e — archivos: `backend/src/modules/soporte/expiracion.ts`, `backend/src/modules/usuarios/usuarios.service.ts`, `backend/test/e2e/soporte.e2e-spec.ts` — cubre: RF-6, RF-11, Constitución IV

## Fase 11 — Ajustes de la sexta verificación (aprobada el 2026-12-07)
Cada tarea empieza por su test (debe fallar) y después la implementación.
- [x] T062 Hacer atómico el cambio de estado de una cuenta (N20): `updateMany` condicionado por `estado` y `perfil` leídos, dentro de la transacción y con la guarda de última Arquitecta adentro; si no actualiza una fila → `409 TRANSICION_INVALIDA`; e2e de doble bloqueo simultáneo (un solo `USUARIO_BLOQUEO`) y de baja + desbloqueo simultáneos (nunca `ACTIVA` con baja auditada) — archivos: `backend/src/modules/usuarios/usuarios.service.ts`, `backend/test/e2e/usuarios-estado.e2e-spec.ts` — cubre: RF-6, Constitución IV
- [x] T063 Hacer atómicas las respuestas y los pedidos de soporte (N21): `responder` con `updateMany` condicionado a `PENDIENTE` (si no → `409 TRANSICION_INVALIDA`); `solicitar` crea la solicitud en una transacción que vuelve a leer la cuenta con bloqueo de fila; e2e — archivos: `backend/src/modules/soporte/soporte.service.ts`, `backend/test/e2e/soporte.e2e-spec.ts` — cubre: RF-11, Constitución IV
- [x] T064 Auditar todo el ciclo de la solicitud de soporte (N22): `SOPORTE_SOLICITADA` (Sis), `SOPORTE_ACEPTADA` y `SOPORTE_RECHAZADA` con `automatica: false` (usuario), en la misma transacción que el cambio; el test de transferencia comprueba `fin` = ahora con `PERFIL_CAMBIADO` — archivos: `backend/src/modules/soporte/soporte.service.ts`, `backend/src/modules/auditoria/auditoria.service.ts`, `backend/test/e2e/soporte.e2e-spec.ts`, `backend/test/e2e/transferir-arquitecta.e2e-spec.ts` — cubre: RF-10, RF-11, Constitución IV
- [x] T065 [P] Acotar Prettier (N23): `.prettierignore` (carpetas de agentes, `dist`, `src/generated`, `openapi.json`, `package-lock.json`) y formatear los archivos de la raíz; `npx prettier --check .` pasa — archivos: `backend/.prettierignore`, archivos de la raíz — cubre: Constitución XI
- [x] T066 [P] Quitar el cuerpo de la respuesta de Resend del error (R2): solo el status; unit — archivos: `backend/src/modules/notificaciones-basicas/notificador.ts`, `backend/src/modules/notificaciones-basicas/notificador.spec.ts` — cubre: RNF privacidad de logs

## Fase 12 — Ajustes de la séptima verificación (aprobada el 2026-12-07)
El test va primero y debe fallar; después, la implementación.
- [x] T067 Cerrar las carreras residuales del modo soporte (N24, N25): `solicitar` lee también al Sis solicitante con `FOR SHARE` dentro de la transacción y exige `ACTIVA` (si no → `401 NO_AUTENTICADO`); `responder` lee al usuario con `FOR SHARE` antes del `updateMany` y exige `ACTIVA` (si no → `409 TRANSICION_INVALIDA`), así una transferencia simultánea espera y cierra la aceptación con `PERFIL_CAMBIADO`; `token()` marca `EXPIRADA` con `updateMany` condicionado a `ACEPTADA`; e2e de pedido simultáneo con el bloqueo del Sis y de aceptación simultánea con la transferencia — archivos: `backend/src/modules/soporte/soporte.service.ts`, `backend/test/e2e/soporte.e2e-spec.ts`, `backend/test/e2e/transferir-arquitecta.e2e-spec.ts` — cubre: RF-6, RF-11, Constitución II y IV

## Fase 13 — Ajustes de la octava verificación (aprobada el 2026-12-07)
El test va primero y debe fallar; después, la implementación.
- [x] T068 Revocar las sesiones dentro de la transacción (N27): `TokensService.revocarTodas` acepta `tx`; la transferencia de Arquitecta (saliente y nueva) y el cambio de estado lo llaman dentro de su transacción; e2e: si la revocación falla, la transferencia y el bloqueo se deshacen enteros (test determinista; uno por timing no distingue un request ya autenticado antes de la confirmación) — archivos: `backend/src/modules/auth/tokens.service.ts`, `backend/src/modules/usuarios/usuarios.service.ts`, `backend/test/e2e/transferir-arquitecta.e2e-spec.ts`, `backend/test/e2e/usuarios-estado.e2e-spec.ts` — cubre: RF-4, RF-6, Constitución IV
- [x] T069 Hacer exclusivos de Sis la gestión de cuentas y el modo soporte (N26, decisión de Dani): restricción dura que deniega `cuentas-usuario` EDITAR y APROBAR a todo perfil que no sea Sis; la transferencia toma las dos filas con un solo `SELECT … ORDER BY id FOR UPDATE` antes de actualizarlas; el e2e de aceptación durante la transferencia también comprueba el caso no aceptado; unit de la matriz y e2e de permisos — archivos: `backend/src/modules/permisos/matriz-base.ts`, `backend/src/modules/permisos/matriz-base.spec.ts`, `backend/src/modules/usuarios/usuarios.service.ts`, `backend/test/e2e/permisos.e2e-spec.ts`, `backend/test/e2e/transferir-arquitecta.e2e-spec.ts` — cubre: RF-6, RF-9, RF-11, Constitución II

## Fase 14 — Ajustes de la novena verificación (aprobada el 2026-12-07)
El test va primero y debe fallar; después, la implementación.
- [ ] T070 Serializar la emisión de sesiones con los cambios de cuenta (N28) y restablecer la contraseña de forma atómica (N30): `TokensService.emitir` relee `perfil` y `estado` con `FOR SHARE` en la transacción que crea la sesión y responde `401 NO_AUTENTICADO` si cambiaron desde la lectura del login o del refresh; `restablecer` cambia la contraseña, revoca las sesiones y audita en una sola transacción; e2e deterministas: login y refresh de la receptora que se emiten después de la transferencia con el usuario leído antes, y revocación fallida al restablecer — archivos: `backend/src/modules/auth/tokens.service.ts`, `backend/src/modules/auth/recuperacion.service.ts`, `backend/test/e2e/transferir-arquitecta.e2e-spec.ts`, `backend/test/e2e/recuperar.e2e-spec.ts` — cubre: RF-3, RF-4, RF-5, RF-6

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 | T026, T027, T032, T035, T036, T048 | T009, T048 |
| RF-2 | T028, T033, T046, T052, T058 | T010, T046, T052, T058 |
| RF-3 | T023, T024, T033, T036, T045, T052, T054, T055, T058, T070 | T011, T012, T045, T052, T054, T055, T058, T070 |
| RF-4 | T025, T032, T033, T043, T068, T070 | T013, T043, T068, T070 |
| RF-5 | T026, T032, T033, T070 | T014, T070 |
| RF-6 | T007, T027, T035, T047, T053, T059, T060, T061, T062, T067, T068, T069, T070 | T015, T047, T053, T059, T060, T061, T062, T067, T068, T069, T070 |
| RF-7 | T029, T034 | T016 |
| RF-8 | T022, T030, T040 | T017, T040 |
| RF-9 | T008, T022, T032, T035, T039, T069 | T018, T039, T069 |
| RF-10 | T007, T021, T035, T041, T050, T056, T064 | T019, T041, T050, T056, T064 |
| RF-11 | T031, T035, T051, T057, T059, T060, T061, T063, T064, T067, T069 | T020, T051, T057, T059, T060, T061, T063, T064, T067, T069 |

## Dependencias
- T002–T006 dependen de T001. T007 depende de T002. T009–T020 dependen de T007.
- T021 y T022 antes que el resto de la Fase 3. Cada tarea de Fase 3 depende de su test de Fase 2.
- Fase 4 depende de T006 y de los endpoints de Fase 3.
- Fase 6: T041 antes que T045 y T047 (comparten acciones de auditoría). T045 depende de `AlmacenamientoPort` (ya existe).
