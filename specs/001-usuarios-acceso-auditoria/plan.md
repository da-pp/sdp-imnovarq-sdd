# Plan técnico 001: Usuarios, acceso y auditoría

- **Estado:** Aprobado
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-07

## 1. Enfoque general
Es la primera feature y monta la base del backend: repositorio NestJS, PostgreSQL con Prisma, configuración, CI y los módulos transversales `auth`, `permisos` y `auditoria` que usan todas las demás specs. Se implementa autenticación con email y contraseña y con Google (solo clientes y contactos), tokens de acceso cortos con refresh rotativo, 2FA (TOTP o código por email), una matriz de permisos editable en base con restricciones duras en código, auditoría append-only y modo soporte con consentimiento. En la web se construyen login, recuperación, activación, 2FA, Mi perfil y las pantallas del Administrador del sistema.

## 2. Contexto técnico
- Lenguaje / versión: TypeScript (Node LTS vigente al iniciar).
- Dependencias principales: NestJS, Prisma, `@nestjs/passport` (estrategias local, JWT y Google OAuth 2.0), `argon2`, `otplib` (TOTP), `class-validator`, `@nestjs/throttler`, BullMQ + Redis (emails), Resend (D-012).
- Almacenamiento: PostgreSQL (`usuarios`, `sesiones`, `permisos`, `registro_auditoria`, `solicitudes_soporte`, `contactos_adicionales`, `codigos_verificacion`).
- Testing: Vitest (unit), Supertest + Testcontainers (Postgres y Redis reales) para e2e; Playwright para la web.
- Código existente afectado: ninguno; se crean `sdp-imnovarq-backend` y `sdp-imnovarq-web` (el repo `sdp-imnovarq-frontend` es el plugin SDD, no la app).

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| II. Visibilidad en backend | Sí | Guarda global + serializadores por perfil; Sis sin acceso a datos de negocio |
| IV. Trazabilidad | Sí | `registro_auditoria` append-only; historial de cambios de datos |
| V. API primero | Sí | OpenAPI generado; tokens aptos para web y app |
| VI. Mobile-first | Sí | Login, 2FA y Mi perfil diseñados primero para celular |
| VIII. Configurable | Sí | Matriz de permisos editable por Sis |
| XI. Calidad | Sí | Tests de visibilidad y de máquinas de estado de la cuenta |

## 4. Arquitectura y componentes
```mermaid
flowchart LR
  Web[Next.js] -->|REST| Auth[auth]
  Web --> Usuarios[usuarios]
  Web --> Perm[permisos]
  Web --> Aud[auditoria]
  Web --> Sop[soporte]
  Auth --> Usuarios
  Auth -.evento.-> Aud
  Usuarios -.evento.-> Aud
  Perm -.evento PermisoCambiado.-> Notif[notificaciones: email inmediato a Arq]
  Auth --> Cola[(BullMQ: emails)]
```
- **auth:** login local, Google (solo perfiles Cliente y Contacto), refresh rotativo con detección de reuso, 2FA, recuperación, activación de invitaciones. Throttling por IP y por cuenta (5 fallos en 15 min → bloqueo temporal de 15 min).
- **usuarios:** alta por Sis (crea legajo vacío para contratistas, interfaz hacia spec 010), bloqueo, baja lógica con validación de tareas abiertas (interfaz `TareasAbiertasPort`, implementada en spec 007; hasta entonces devuelve vacío), Mi perfil con campos editables por perfil, firma y matrícula de la Arquitecta.
- **permisos:** `PermisosGuard` global + decorador `@Requiere(recurso, accion)`; resuelve alcance (obras asignadas, propias, contactos). Matriz cargada en memoria con invalidación por evento. Restricciones duras como lista en código, no editables.
- **auditoria:** interceptor y suscriptor de eventos que escriben en `registro_auditoria`; el rol de base de la app solo tiene INSERT y SELECT en esa tabla.
- **soporte:** solicitudes de acceso con consentimiento; token de soporte de solo lectura por 60 min que impersona la vista del usuario y audita cada request.
- **Notificación mínima:** hasta que exista la spec 018, un servicio `NotificadorPort` envía emails por Resend (cambios de permisos a la Arquitecta, 2FA reseteado, invitaciones).

## 5. Modelo de datos
- `usuarios`: id uuid v7, email único (citext, máx. 254), nombre, apellido, telefono, foto_key, perfil enum (`ARQUITECTA`, `DISENADOR`, `CLIENTE`, `CONTACTO`, `ADMINISTRACION`, `CONTRATISTA`, `SISTEMA`), estado enum (`INVITADA`, `ACTIVA`, `BLOQUEADA`, `BAJA`), password_hash nullable, google_sub nullable único, totp_secret cifrado nullable, dosfa_metodo, matricula, firma_key, created/updated.
- Restricción: índice único parcial que permite una sola `ARQUITECTA` en estado `ACTIVA`.
- `contactos_adicionales`: usuario_id, cliente_id, relacion, permiso (`SOLO_LECTURA`, `COMPLETO`).
- `sesiones`: usuario_id, refresh_hash, familia, dispositivo, ip, user_agent, expira, revocada.
- `codigos_verificacion`: usuario_id, tipo (`ACTIVACION`, `RECUPERACION`, `DOSFA_EMAIL`), hash, expira, usado.
- `permisos`: perfil, recurso, accion, permitido, editable.
- `registro_auditoria`: id, fecha, usuario_id, ip, user_agent, accion, entidad, entidad_id, obra_id, detalle jsonb (antes/después). Sin UPDATE/DELETE.
- `historial_datos_usuario`: usuario_id, campo, antes, despues, por, fecha.
- `solicitudes_soporte`: solicitante_id, usuario_id, motivo, estado (`PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `EXPIRADA`), inicio, fin.

## 6. Contratos / interfaces
- `POST /api/v1/auth/login` · `POST /auth/google` (id_token de Google) · `POST /auth/refresh` · `POST /auth/logout` · `POST /auth/2fa/configurar` · `POST /auth/2fa/verificar` · `POST /auth/recuperar` · `POST /auth/restablecer` · `POST /auth/activar`.
- `GET/POST /usuarios` (Sis) · `POST /usuarios/{id}/bloquear` · `/desbloquear` · `/baja` · `/resetear-2fa`.
- `GET/PATCH /yo` · `POST /yo/vincular-google` · `DELETE /yo/vincular-google` · `PUT /yo/firma`.
- `GET /permisos` · `PUT /permisos` (Sis).
- `GET /auditoria?desde&hasta&usuario&accion&obra` (Sis; Arquitecta solo `accion=PERMISO_*`).
- `POST /soporte/solicitudes` · `POST /soporte/solicitudes/{id}/aceptar|rechazar`.
- Errores con códigos estables: `CREDENCIALES_INVALIDAS`, `CUENTA_BLOQUEADA`, `DOSFA_REQUERIDO`, `EMAIL_DUPLICADO`, `ULTIMA_ARQUITECTA`, `CONTRATISTA_CON_TAREAS`, `PERMISO_NO_EDITABLE`, `METODO_INGRESO_UNICO`.
- Evento de dominio `PermisoCambiado { por, perfil, recurso, antes, despues }`.

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 | usuarios, cola de emails | e2e alta + email de activación; unit email duplicado |
| RF-2 | auth (activación desde presupuesto), usuarios | e2e: cuenta nueva y cuenta existente vinculada (el link de presupuesto se simula hasta la spec 003) |
| RF-3 | auth local + Google, throttler | e2e login ok/fallido/bloqueo; Google con id_token simulado |
| RF-4 | auth 2FA | e2e obligatoriedad por perfil; reseteo por Sis |
| RF-5 | auth recuperación | e2e respuesta genérica, expiración 1 h, uso único, cierre de sesiones |
| RF-6 | usuarios | e2e bloqueo cierra sesiones; baja lógica; regla última Arquitecta |
| RF-7 | usuarios (/yo), historial | e2e campos permitidos por perfil; historial |
| RF-8 | permisos (alcance contacto) | tests de visibilidad solo lectura vs completo |
| RF-9 | permisos | e2e edición, restricciones duras, notificación a Arquitecta |
| RF-10 | auditoria | e2e registros por acción; intento de UPDATE falla |
| RF-11 | soporte | e2e consentimiento, expiración 60 min, auditoría por request |

## 8. Alternativas consideradas
- **Sesiones en servidor con cookie única:** descartada; la app móvil necesita tokens (Constitución V).
- **Auth gestionada (Auth0, Clerk):** descartada por costo y por la necesidad de reglas propias (perfiles, soporte, auditoría).
- **Permisos solo en código:** descartada; la spec exige matriz editable por Sis.

## 9. Riesgos y mitigaciones
- Fuga de datos por serializador mal configurado → tests de visibilidad obligatorios por recurso y perfil en CI.
- Login con Google para un email ya registrado con contraseña → vinculación solo si el email está verificado por Google y coincide; se registra en auditoría.
- Bloqueo de cuenta usado para molestar → bloqueo temporal (15 min) y no permanente.

## 10. Excepciones a la constitución
- Ninguna.
