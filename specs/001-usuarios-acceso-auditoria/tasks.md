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
- [ ] T037 [P] Rate limiting y cabeceras de seguridad; revisión de logs sin datos personales — archivos: `backend/src/main.ts` — cubre: RNF
- [ ] T038 [P] Documentar endpoints y códigos de error en OpenAPI — archivos: `backend/src/modules/**` — cubre: —

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 | T026, T027, T032, T035, T036 | T009 |
| RF-2 | T028, T033 | T010 |
| RF-3 | T023, T024, T033, T036 | T011, T012 |
| RF-4 | T025, T032, T033 | T013 |
| RF-5 | T026, T032, T033 | T014 |
| RF-6 | T007, T027, T035 | T015 |
| RF-7 | T029, T034 | T016 |
| RF-8 | T022, T030 | T017 |
| RF-9 | T008, T022, T032, T035 | T018 |
| RF-10 | T007, T021, T035 | T019 |
| RF-11 | T031, T035 | T020 |

## Dependencias
- T002–T006 dependen de T001. T007 depende de T002. T009–T020 dependen de T007.
- T021 y T022 antes que el resto de la Fase 3. Cada tarea de Fase 3 depende de su test de Fase 2.
- Fase 4 depende de T006 y de los endpoints de Fase 3.
