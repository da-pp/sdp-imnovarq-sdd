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

### 6.1 Detalle de contratos y puntos de prueba (aprobado el 2026-12-07)
Agregado al empezar la Fase 2: los tests e2e (T009–T020) necesitan el contrato exacto. Rutas relativas a `/api/v1`; errores RFC 9457 con `codigo`.

**Tokens (CA-3.4, Constitución V)**
- Respuesta de sesión: `200 { accessToken, expiraEn, usuario: { id, nombre, apellido, perfil, dosfaConfigurado } }`.
- Web: el refresh va en cookie `refresh` httpOnly, Secure, SameSite=Lax, Path `/api/v1/auth`. App: con cabecera `X-Cliente: app` el refresh viaja en el cuerpo (`refreshToken`) y no hay cookie.
- `POST /auth/refresh` rota el token. Si se presenta uno ya rotado, se revoca toda la familia y responde `401 NO_AUTENTICADO`.
- `POST /auth/logout` → `204`, revoca la sesión.

**Login y 2FA (RF-3, RF-4)**
- `POST /auth/login { email, password, tokenPresupuesto? }`.
- Credenciales malas o email inexistente → `401 CREDENCIALES_INVALIDAS`, con el mismo tiempo de respuesta en los dos casos.
- 5 fallos en 15 min por email → `423 CUENTA_BLOQUEADA { bloqueadaHasta }` durante 15 min, exista o no la cuenta (no revela si existe).
- Cuenta `BLOQUEADA` o `BAJA` con contraseña correcta → `403 CUENTA_INHABILITADA` ("contactá al estudio").
- Si el perfil requiere 2FA o lo tiene activo → `401 DOSFA_REQUERIDO { desafio, metodo | configurar: true }`. El desafío dura 5 min.
- `POST /auth/2fa/configurar { desafio, metodo }`: TOTP → `{ secreto, otpauthUrl }`; EMAIL → envía el código.
- `POST /auth/2fa/verificar { desafio, codigo }` → sesión. Código malo → `401 CODIGO_INVALIDO`.
- Con sesión: `POST /yo/2fa` (activar, opcional para el resto) y `DELETE /yo/2fa` (solo perfiles sin 2FA obligatorio).

**Altas, activación, recuperación (RF-1, RF-2, RF-5)**
- `POST /usuarios { nombre, apellido, email, perfil }` (Sis; perfiles ARQUITECTA, ADMINISTRACION, DISENADOR, CONTRATISTA) → `201` usuario `INVITADA`; email existente → `409 EMAIL_DUPLICADO`.
- `POST /auth/activar { token, password }` → `204`. Token vencido (72 h), usado o inexistente → `400 TOKEN_INVALIDO`. Contraseña de menos de 10 → `400 VALIDACION`.
- `POST /auth/registro-cliente { tokenPresupuesto, nombre, apellido, email, telefono, password, datosFiscales? }` → `201` + sesión. Email ya registrado → `409 CUENTA_EXISTENTE` (la web pide iniciar sesión; el login con `tokenPresupuesto` vincula).
- `POST /auth/recuperar { email }` → siempre `202`. `POST /auth/restablecer { token, password }` → `204` y cierra las demás sesiones; token vencido (1 h) o usado → `400 TOKEN_INVALIDO`.

**Google (CA-3.5, CA-3.6)**
- `POST /auth/google { idToken, tokenPresupuesto? }` → sesión. Perfil que no es CLIENTE ni CONTACTO → `403 SIN_PERMISO`. Sin cuenta y sin `tokenPresupuesto` → `401 CREDENCIALES_INVALIDAS`. Email no verificado por Google → `401 CREDENCIALES_INVALIDAS`.
- `DELETE /yo/vincular-google` sin contraseña propia → `409 METODO_INGRESO_UNICO`.

**Cuentas (RF-6, RF-7)**
- `POST /usuarios/{id}/bloquear|desbloquear|baja|resetear-2fa` → `200` usuario. Única Arquitecta activa → `409 ULTIMA_ARQUITECTA`. Contratista con tareas abiertas → `409 CONTRATISTA_CON_TAREAS { tareas }`. Transición no permitida → `409 TRANSICION_INVALIDA`.
- `PATCH /yo` con un campo que el perfil no edita → `400 VALIDACION` (con el campo). Cada cambio guarda historial.
- `PUT /yo/firma` (solo Arquitecta; imagen PNG o JPG, multipart, campo `archivo`) → `200`; otro perfil → `403 SIN_PERMISO`; otro tipo de archivo → `400 VALIDACION`. *(Complemento al escribir T016.)*
- `GET /yo/notificaciones` → `[{ tipo, email, push, obligatoria }]`; `PUT /yo/notificaciones` con los mismos campos. Desactivar una obligatoria (pagos, incidencias críticas, tareas asignadas, cambios de permisos) → `409 NOTIFICACION_OBLIGATORIA`. *(Complemento al escribir T016.)*

**Permisos, auditoría, soporte (RF-8 a RF-11)**
- `PUT /permisos [{ perfil, recurso, accion, permitido }]` → `200`; fila no editable → `409 PERMISO_NO_EDITABLE` y no aplica nada del lote.
- `GET /auditoria?desde&hasta&usuarioId&accion&obraId&cursor&limit` → página por cursor.
- `POST /soporte/solicitudes { usuarioId, motivo }` → `201`. El usuario acepta o rechaza. Con la solicitud aceptada, `POST /soporte/solicitudes/{id}/token` → token de soporte de solo lectura que vence a los 60 min desde la aceptación; cualquier escritura con ese token → `403 SOPORTE_SOLO_LECTURA`.

**Puertos para dependencias de specs posteriores** (implementación nula o mínima hasta su spec; los tests usan dobles)
- `NotificadorPort` (emails: invitación, recuperación, código 2FA, reseteo de 2FA, cambio de permisos). Doble en memoria que guarda los mensajes con su link o código.
- `RelojPort` (hora actual). Doble controlable para probar vencimientos.
- `VerificadorGooglePort` (valida el id_token). Doble que acepta tokens de prueba.
- `PresupuestoAceptadoPort` (spec 003: token de presupuesto → presupuesto y cliente), `ClientesPort` (spec 002: crear o vincular el cliente con sus datos fiscales), `LegajosPort` (spec 010: legajo vacío del contratista), `TareasAbiertasPort` (spec 007).
- `AlmacenamientoPort` (spec 002, módulo común `almacenamiento`): `guardar(archivo) → { key }`. Doble en memoria. *(Complemento al escribir T016.)*
- Contratos de los dobles: `backend/test/e2e/apoyo/dobles.ts`. El token de inyección de cada puerto es su nombre (por ejemplo, `'NotificadorPort'`).

**Códigos nuevos** además de los de §6: `CUENTA_INHABILITADA`, `CODIGO_INVALIDO`, `TOKEN_INVALIDO`, `CUENTA_EXISTENTE`, `TRANSICION_INVALIDA`, `SOPORTE_SOLO_LECTURA`, `NOTIFICACION_OBLIGATORIA`.

**Ajustes al implementar (Fase 3, 2026-12-07):**
- Tabla `preferencias_notificacion` (usuario, tipo, email, push; sin fila = todo activo) para `/yo/notificaciones`; migración `preferencias_notificacion`. Tipos: PAGOS, INCIDENCIAS_CRITICAS, TAREAS_ASIGNADAS y CAMBIOS_PERMISOS (obligatorios); MENSAJES, AVANCES_OBRA, APROBACIONES y RECORDATORIOS.
- Permisos sin caché en memoria: `PermisosGuard` lee la fila por su clave única en cada request, así un cambio aplica de inmediato en todas las instancias (CA-9.3). Las restricciones duras salen siempre del código.
- La auditoría se escribe desde los servicios, dentro de la misma transacción que el cambio, en vez de un interceptor genérico; el modo soporte audita cada request en la estrategia JWT.
- Variable nueva `CIFRADO_CLAVE` (32+ caracteres, obligatoria en producción) para el secreto TOTP con AES-256-GCM.
- Lectura de soporte (aprobado el 2026-12-07, al empezar T035): `GET /soporte/solicitudes` (Sis ve todas; el usuario, las suyas; paginación por cursor; cada una con `usuario {id, nombre, apellido, email}`) y `GET /soporte/solicitudes/:id` (Sis o el destinatario; ajena → `404 NO_ENCONTRADO`). Las aceptadas vencidas se muestran como `EXPIRADA`.
- El throttling de login es el bloqueo por email en Redis (CA-3.2); el límite general por IP (`@nestjs/throttler`) queda para T037.

**Ajustes al implementar (Fase 5, 2026-12-07):**
- Límite por IP con `@nestjs/throttler` y contador en Redis (compartido entre instancias), por minuto: `general` para toda la API (`THROTTLE_LIMITE_GENERAL`, 300 por defecto) y `acceso` para login, Google, 2FA, activación, recuperación y registro juntos (`THROTTLE_LIMITE_AUTH`, 20; al superarlo bloquea 5 minutos). Responde `429 DEMASIADOS_INTENTOS` con `Retry-After`. `/salud` no tiene límite. Convive con el bloqueo por email de CA-3.2.
- IP real detrás del proxy inverso con `TRUST_PROXY` (cantidad de saltos o IPs); la usan el límite y la auditoría.
- Cabeceras con `helmet`: la API (solo JSON) con CSP `default-src 'none'; frame-ancestors 'none'`; `/api/docs` con la CSP por defecto de helmet. Sin `X-Powered-By`.
- Logs sin datos personales: los errores de Prisma se registran solo con código, modelo y campos; sin `RESEND_API_KEY`, el contenido de los emails (con sus links) solo se escribe en desarrollo.
- OpenAPI (T038): cada ruta documenta su respuesta con un esquema con nombre en `components.schemas` (escrito en Zod, estricto) y sus errores agrupados por status con la lista de códigos (`x-codigos-error`); las rutas con sesión llevan `security: bearer` y las de la matriz, el permiso que piden. La web toma sus tipos de `schema.d.ts` generado.

**Acciones de auditoría** (`accion`): `LOGIN`, `LOGIN_FALLIDO`, `LOGOUT`, `DOSFA_CONFIGURADO`, `DOSFA_RESETEADO`, `USUARIO_ALTA`, `USUARIO_BLOQUEO`, `USUARIO_DESBLOQUEO`, `USUARIO_BAJA`, `PERMISO_CAMBIADO`, `SOPORTE_ACCESO`. *(Complemento al escribir T019.)*

**Ajustes tras la verificación (2026-12-07, D-016 a D-021):**
- *Dependencias explícitas:* el destino después del registro (CA-2.1) y del login (CA-3.1) es `/perfil` hasta las specs 004 y 018; los datos fiscales viajan a `ClientesPort` y se guardan recién con la spec 002.
- *Registro con DNI (T046):* `datosFiscales` deja de ser libre: `{ tipoDocumento: 'DNI' | 'CUIT', numero, condicionIva?, razonSocial? }`, todo opcional como bloque. DNI de 7 u 8 dígitos; CUIT de 11 con dígito verificador. `condicionIva`: `CONSUMIDOR_FINAL`, `MONOTRIBUTO`, `RESPONSABLE_INSCRIPTO` o `EXENTO` (la spec 002 reutiliza estos valores y el validador `common/validacion/documento.ts`). El número viaja solo con dígitos; si viene, viene su tipo. En la web el documento se ve siempre (opcional) y la condición de IVA y la razón social, al tildar "datos para facturar". Formato malo → `400 VALIDACION`. La web agrega el campo al formulario de registro.
- *Alta con Google (T045):* si la cuenta se crea con Google, se descarga `picture` solo desde `*.googleusercontent.com` (lista de hosts permitidos, tope de 2 MB, timeout de 5 s), se guarda con `AlmacenamientoPort` en `fotoKey`, y una falla no corta el alta. La descarga va detrás de un puerto nuevo, `FotosExternasPort` (`descargar(url) → { contenido, tipo } | null`; implementación `FotosGoogle`, sin seguir redirecciones, solo JPEG, PNG o WebP; doble en los e2e). La respuesta de sesión suma `usuario.datosPendientes: string[]` (por ahora `telefono`); la web redirige a `/completar-datos` mientras no esté vacío y lo resuelve con `PATCH /yo`.
- *Transferir Arquitecta (T047):* `POST /usuarios/transferir-arquitecta { nuevaId, saliente: 'BLOQUEADA' | 'BAJA' }` (Sis). La nueva debe ser DISENADOR o ADMINISTRACION en `ACTIVA` (no la actual) y tiene que haber una Arquitecta activa → si no, `409 TRANSICION_INVALIDA`. Responde `200 { anterior, nueva }` (esquema `TransferenciaArquitecta`); el email es el tipo `ARQUITECTA_TRANSFERIDA` (`datos.rol`: `ENTRANTE` o `SALIENTE`). La anterior conserva el perfil ARQUITECTA en su estado nuevo. En una transacción: la actual pasa a `saliente`, la nueva pasa a perfil ARQUITECTA con 2FA pendiente de configurar, se revocan las sesiones de las dos y se audita `ARQUITECTA_TRANSFERIDA { anterior, nueva, saliente }`. Emails a las dos por `NotificadorPort`.
- *Enmascarado para Sis (T048):* en `GET /usuarios` y en las solicitudes de soporte, para usuarios CLIENTE y CONTACTO: email `primera letra + *** + @dominio`, teléfono `*** + últimos 4`. Se aplica en las respuestas según el perfil de quien pide (`common/privacidad/enmascarar.ts`): todas las de `/usuarios` y las de `/soporte/solicitudes`. La Arquitecta (lectura de cuentas) y el destinatario de una solicitud ven los datos completos. En el contrato, `email` y `telefono` pasan a texto (ya no formato email). Queda fuera: el `detalle.email` de `LOGIN_FALLIDO` en la auditoría.
- *Benchmark (T049):* `npm run bench:login` levanta Postgres y Redis con Testcontainers y la app compilada (`dist/main.js`, en otro proceso), hace logins concurrentes con autocannon (sin 2FA, sin límite por IP) y falla si el p95 supera 1 s.
- *Contactos en el guard (T040):* para el perfil CONTACTO, `PermisosGuard` toma la matriz (columna CONTACTO, igual a la del cliente) y la recorta con `permisoEfectivoDeContacto`. Si el contacto tiene varios clientes, en el guard rige el permiso más amplio; cada módulo de negocio (spec 002 en adelante) recorta por cliente con `PermisosService.permisoDeContactoPara(usuarioId, clienteId)`. Sin cliente vinculado no accede a nada.
- *Tope del código 2FA (T043):* 5 códigos fallidos invalidan el desafío (`401 CODIGO_INVALIDO` aunque después llegue el correcto; hay que volver a iniciar sesión). Cada código fallido suma también al bloqueo por email de CA-3.2 (5 en 15 min → `423 CUENTA_BLOQUEADA` 15 min), que se limpia recién con el ingreso completo y no al validar solo la contraseña.
- *Ajustes de la segunda verificación (T050 a T055):* `LOGIN_FALLIDO` guarda `detalle.emailHash` (HMAC-SHA256 del email en minúsculas desde T056; ver abajo) en vez del email. El token de soporte exige `solicitanteId` igual a quien lo pide (si no, `404 NO_ENCONTRADO`, como una solicitud ajena) y cada request en modo soporte comprueba que el usuario observado y el Sis estén `ACTIVA` (si no, `401 NO_AUTENTICADO`). El alta del cliente crea el usuario y `CLIENTE_ALTA` en una transacción, y el email repetido da `409 CUENTA_EXISTENTE` también con Google. La transferencia de Arquitecta actualiza con `where: { estado: 'ACTIVA' }` dentro de la transacción (si otra operación cambió el estado → `409 TRANSICION_INVALIDA`) y la nueva conserva su 2FA (CA-6.5). `PATCH /yo` rechaza `telefono` vacío para CLIENTE y CONTACTO (`400 VALIDACION`); la app debe respetar `datosPendientes` igual que la web. `FotosGoogle` lee en streaming con corte a 2 MB y valida los bytes iniciales.
- *Ajustes de la tercera verificación (T056 a T058):* `emailHash` es un HMAC-SHA256 con una clave derivada de `CIFRADO_CLAVE` (HKDF, etiqueta propia), así nadie con acceso a la auditoría puede confirmar un email probando candidatos; no hace falta otra variable de entorno. Fuera de producción, sin `CIFRADO_CLAVE`, la clave sale de `JWT_ACCESS_SECRET` (igual que el cifrado de los secretos TOTP). Rotar `CIFRADO_CLAVE` no es gratis: además de perder la correlación con intentos anteriores, invalida los secretos TOTP cifrados con ella (hay que re-cifrarlos o pedir que se reconfigure el 2FA). En modo soporte, si el usuario observado o el Sis dejan de estar `ACTIVA`, la solicitud pasa a `EXPIRADA` con `fin` = ahora y se audita `SOPORTE_EXPIRADA` con `motivo: USUARIO_INACTIVO | SIS_INACTIVO` (transición anotada en `.sdd/base/estados.md`). En el alta con Google, la web ofrece "iniciar sesión" ante `CUENTA_EXISTENTE` igual que en el registro.
- *Ajustes de la cuarta verificación (T059):* la expiración anticipada del modo soporte ocurre en la misma transacción que el bloqueo, la baja o la transferencia de la Arquitecta (`soporte/expiracion.ts`, sin dependencia entre módulos), con `SOPORTE_EXPIRADA` a nombre de quien hizo el cambio y `detalle: { motivo, usuarioObservado, solicitante }`. `jwt.strategy.ts` mantiene la comprobación por si una cuenta cambia de estado por otra vía (a nombre del Sis que usaba el token).
- *Ajustes de la quinta verificación (T060, T061):* `expirarSolicitudesDe` solo cierra solicitudes con `fin > ahora`; las `ACEPTADA` ya vencidas (el vencimiento es perezoso) pasan a `EXPIRADA` conservando su `fin` y sin `SOPORTE_EXPIRADA`, igual que `expirarVencidas`. La transferencia de Arquitecta cierra también las solicitudes que observan a la nueva (`motivo: PERFIL_CAMBIADO`): el consentimiento se dio con otro perfil. Las solicitudes `PENDIENTE` de una cuenta que deja de estar activa pasan a `RECHAZADA` en la misma transacción y se audita `SOPORTE_RECHAZADA` con `detalle: { motivo, usuarioObservado, solicitante, automatica: true }`; el rechazo del propio usuario (CA-11.1) no cambia.
- *Ajustes de la sexta verificación (T062 a T066):* los cambios de estado leen y escriben de forma atómica: `cambiarEstado` actualiza con `updateMany` condicionado por el `estado` y el `perfil` leídos, y la guarda de última Arquitecta se evalúa dentro de la transacción; si otra operación cambió la cuenta → `409 TRANSICION_INVALIDA` (así una baja no se revierte y un doble clic no duplica la auditoría). `responder` solo cambia una solicitud `PENDIENTE` (condicionado, 409 si no) y `solicitar` vuelve a leer la cuenta con `SELECT … FOR UPDATE` dentro de la transacción que crea la solicitud. Al dejar de estar activa una cuenta, primero se rechazan sus pendientes y después se cierran las aceptadas: así una aceptación confirmada en el medio también se cierra. Todo el ciclo de la solicitud se audita: `SOPORTE_SOLICITADA`, `SOPORTE_ACEPTADA` y `SOPORTE_RECHAZADA` (`automatica: false` si rechaza el usuario). Las `PENDIENTE` sobre la nueva Arquitecta siguen pendientes tras la transferencia: el consentimiento todavía no se dio y se daría con el perfil nuevo. El error de Resend lleva solo el status (el cuerpo puede repetir el destinatario). Prettier y la CI revisan todo el repo del backend, salvo lo listado en `.prettierignore` (skills de agentes y generados).
- *Ajustes de la séptima verificación (T067):* pedir y responder una solicitud de soporte toman con `FOR SHARE` las filas de las cuentas que intervienen, las mismas que bloquear, dar de baja o transferir toman con `UPDATE`. Así las dos operaciones se serializan. `solicitar` exige que el Sis solicitante siga `ACTIVA` (si no → `401 NO_AUTENTICADO`, como en cualquier request de una cuenta inactiva). `responder` exige que el usuario siga `ACTIVA`, y una aceptación simultánea con la transferencia queda antes (y la transferencia la cierra con `PERFIL_CAMBIADO`) o después (con el perfil nuevo, como cualquier pendiente que sobrevive). `SOPORTE_ACEPTADA` guarda en `detalle.perfil` el perfil que cubre el consentimiento. Las dos filas se toman con un solo SELECT ordenado por id, en modo compartido, para que dos pedidos cruzados no se traben.
- *Ajustes de la octava verificación (T068, T069):* las sesiones se revocan dentro de la transacción que bloquea, da de baja o transfiere (`revocarTodas(usuarioId, tx)`); así no hay un instante en que la nueva Arquitecta opere con una sesión abierta con su perfil anterior (y quizás sin 2FA), y si la revocación falla se deshace todo. `cuentas-usuario` EDITAR y APROBAR son una restricción dura exclusiva de Sis (decisión de Dani; regla 1 y CA-11.1): ningún otro perfil gestiona cuentas ni pide el modo soporte, aunque se edite la matriz. La transferencia toma la Arquitecta actual y la nueva con un solo `SELECT … ORDER BY id FOR UPDATE` antes de actualizarlas, el mismo orden que usa `solicitar`.
- *Ajustes de la novena verificación (T070):* `emitir` crea la sesión en una transacción que relee `perfil` y `estado` con `FOR SHARE`; si cambiaron desde que el login o el refresh leyeron al usuario → `401 NO_AUTENTICADO` (hay que volver a entrar, y el 2FA se decide con el perfil nuevo). Así una sesión nunca nace con un perfil que ya no es el de la cuenta ni sobrevive a la revocación de una transferencia, un bloqueo o una baja simultáneos. `restablecer` cambia la contraseña, revoca las sesiones y audita en una sola transacción. Deuda anotada: `SISTEMA · cuentas-usuario · APROBAR` sigue editable (N29), sin efecto porque ninguna ruta lo usa.
- *Desvío del §4 (registrado en la tercera verificación):* la auditoría append-only se garantiza con un trigger de PostgreSQL que rechaza UPDATE y DELETE, no con permisos del rol de la base; protege igual aunque la app use un rol con más permisos.
- *Acciones de auditoría nuevas (T041, T047):* `CLIENTE_ALTA`, `GOOGLE_VINCULADO`, `GOOGLE_DESVINCULADO`, `DOSFA_DESACTIVADO`, `DOSFA_FALLIDO`, `CONTRASENA_RESTABLECIDA`, `ARQUITECTA_TRANSFERIDA`; desde T057, `SOPORTE_EXPIRADA` (`detalle.motivo`: `USUARIO_INACTIVO`, `SIS_INACTIVO` o, desde T060, `PERFIL_CAMBIADO`); desde T061, `SOPORTE_RECHAZADA` (rechazo automático; desde T064 también el manual, con `automatica: false`); y desde T064, `SOPORTE_SOLICITADA` y `SOPORTE_ACEPTADA`. `GOOGLE_VINCULADO` lleva `detalle.origen` (`LOGIN` si se vincula al entrar con Google por email verificado, `PERFIL` si es desde Mi perfil); `CLIENTE_ALTA`, `detalle.metodo` (`PASSWORD` o `GOOGLE`); `DOSFA_FALLIDO`, `detalle.etapa` (`INGRESO` o `PERFIL`), nunca el código.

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
- Descarga de la foto de Google como vector de SSRF → solo hosts de Google, tamaño y tiempo acotados (T045).
- Sin `TRUST_PROXY` en producción el límite por IP es global y la auditoría guarda la IP del proxy → obligatoria al arrancar en producción (T042).

## 10. Excepciones a la constitución
- Ninguna.
