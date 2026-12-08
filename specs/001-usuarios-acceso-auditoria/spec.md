# Spec 001: Usuarios, acceso y auditoría

- **Estado:** Aprobado
- **Fecha:** 2026-12-07
- **Rama sugerida:** `001-usuarios-acceso-auditoria`

## 1. Resumen
Que cada persona entre al sistema con su perfil, vea solo lo que le corresponde y que toda acción sensible quede registrada, con un Administrador del sistema que gestiona cuentas sin ver datos del negocio.

## 2. Contexto y motivación
- **Fuentes:** MVP §3, §13, §19.2, §20.5 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Su perfil, firma y matrícula; ve la lista de usuarios; ve en la auditoría los cambios de permisos |
| Diseñador, Administración | Su perfil y preferencias |
| Contratista | Su perfil (campos limitados) |
| Cliente | Crea su cuenta; su perfil; ve a sus contactos adicionales |
| Administrador del sistema | Cuentas, 2FA, roles y permisos, auditoría, modo soporte |

## 4. Historias de usuario
- **HU-1:** Como Administrador del sistema, quiero dar de alta cuentas de Arquitecta, Administración, Diseñador y Contratista, para que puedan entrar al sistema. (→ RF-1)
- **HU-2:** Como Cliente, quiero crear mi cuenta al aceptar el presupuesto, para subir el comprobante de la seña y seguir mi obra. (→ RF-2)
- **HU-3:** Como usuario, quiero iniciar sesión con email y contraseña, para acceder a lo mío. (→ RF-3)
- **HU-4:** Como Arquitecta, Administración o Administrador del sistema, debo usar 2FA, para proteger datos sensibles. (→ RF-4)
- **HU-5:** Recuperar contraseña (→ RF-5)
- **HU-6:** Bloquear y dar de baja (Administrador del sistema) (→ RF-6)
- **HU-7:** Como usuario, quiero editar mis datos permitidos y mis preferencias de notificación. (→ RF-7)
- **HU-8:** Acceso de contactos adicionales del cliente (→ RF-8)
- **HU-9:** Como Administrador del sistema, quiero editar la matriz de permisos sin tocar código. (→ RF-9)
- **HU-10:** Como Administrador del sistema (y la Arquitecta, para cambios de permisos), quiero consultar la auditoría. (→ RF-10)
- **HU-11:** Como Administrador del sistema, quiero ver los datos de un usuario, para resolver un problema, solo con su consentimiento. (→ RF-11)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Solo el Administrador del sistema da altas, bajas y bloqueos, y pide el modo soporte; la excepción es el cliente (se crea solo) y sus contactos adicionales (los agrega la Arquitecta). Esta exclusividad no se delega desde la matriz de permisos.
2. Hay una sola Arquitecta activa.
3. Los filtros de visibilidad se aplican en la API (Constitución II).
4. Sis nunca ve montos, chats, fotos, documentos ni datos de clientes; solo el total del presupuesto de obras iniciadas.

### RF-1: Alta de cuentas internas y externas (Administrador del sistema)

Como Administrador del sistema, quiero dar de alta cuentas de Arquitecta, Administración, Diseñador y Contratista, para que puedan entrar al sistema.

**Criterios de aceptación**
- **CA-1.1** Dado que estoy en Usuarios, cuando cargo nombre, apellido, email y perfil y confirmo, entonces se crea la cuenta en estado `Invitada` y la persona recibe un email con un link de activación válido por 72 h.
- **CA-1.2** Dado un email ya registrado, cuando intento crear otra cuenta con él, entonces el sistema lo rechaza indicando que ya existe.
- **CA-1.3** Dado que creo una cuenta de Contratista, entonces se crea también su legajo vacío para que lo complete Administración (spec 010).
- **CA-1.4** El alta queda en la auditoría.
- **CA-1.5** En la lista de usuarios, el Administrador del sistema ve el email y el teléfono de clientes y contactos adicionales enmascarados (por ejemplo, `j***@gmail.com`, `***4521`). Para verlos completos necesita el modo soporte (RF-11).

### RF-2: Cuenta del cliente desde el presupuesto

Como Cliente, quiero crear mi cuenta al aceptar el presupuesto, para subir el comprobante de la seña y seguir mi obra.

**Criterios de aceptación**
- **CA-2.1** Dado que acepté un presupuesto desde el link, cuando completo nombre, apellido, email, teléfono y contraseña, entonces se crea mi cuenta vinculada a ese presupuesto y entro directo a subir el comprobante. *(La pantalla de subir el comprobante es de la spec 004; hasta entonces se entra a Mi perfil.)*
- **CA-2.2** Dado que ya tengo cuenta (por ejemplo, de una obra anterior), cuando acepto, entonces se me pide iniciar sesión y el presupuesto queda vinculado a mi cuenta existente.
- **CA-2.3** Los datos fiscales (DNI o CUIT, condición frente al IVA, razón social) se piden en este paso y pueden completarse después. El formulario incluye el DNI (o CUIT) con validación de formato. *(Su guardado en la ficha del cliente es de la spec 002.)*

### RF-3: Iniciar sesión

Como usuario, quiero iniciar sesión con email y contraseña, para acceder a lo mío.

**Criterios de aceptación**
- **CA-3.1** Con credenciales válidas entro a mi panel de pendientes (spec 018). *(Hasta la spec 018 se entra a Mi perfil.)*
- **CA-3.2** Con credenciales inválidas veo un mensaje genérico ("email o contraseña incorrectos"); tras 5 intentos fallidos en 15 minutos la cuenta se bloquea 15 minutos.
- **CA-3.3** Una cuenta `Bloqueada` o `Baja` no puede entrar y ve un mensaje que indica contactar al estudio.
- **CA-3.4** La sesión se mantiene con un token renovable válido para web y app (Constitución V).
- **CA-3.5** Dado que soy Cliente o contacto adicional, cuando elijo "Continuar con Google", entonces entro con mi cuenta de Google si su email coincide con el de mi cuenta; si no tengo cuenta y vengo del link de un presupuesto aceptado, se crea con los datos de Google (nombre, apellido, email, foto) y, antes de seguir, completo en una pantalla "Completar datos" los obligatorios que falten (teléfono). La foto se guarda en el almacenamiento propio; si no se puede descargar, la cuenta se crea igual sin foto.
- **CA-3.6** Una cuenta puede tener contraseña, Google o ambos; puedo vincular o desvincular Google desde Mi perfil siempre que me quede al menos un método de ingreso.

### RF-4: Doble factor

Como Arquitecta, Administración o Administrador del sistema, debo usar 2FA, para proteger datos sensibles.

**Criterios de aceptación**
- **CA-4.1** Para esos perfiles, en el primer ingreso se exige configurar 2FA (código por email o app autenticadora) antes de continuar.
- **CA-4.2** Para el resto de los perfiles el 2FA es opcional y se activa desde Mi perfil.
- **CA-4.3** El Administrador del sistema puede resetear el 2FA de un usuario; queda en la auditoría y se notifica al usuario por email.

### RF-5: Recuperar contraseña

**Criterios de aceptación**
- **CA-5.1** Dado que pido recuperar, siempre veo "si el email existe, te enviamos un link" (no revela si la cuenta existe).
- **CA-5.2** El link vale 1 hora y un solo uso. Al cambiarla se cierran las demás sesiones.

### RF-6: Bloquear y dar de baja (Administrador del sistema)

**Criterios de aceptación**
- **CA-6.1** Bloquear cierra todas las sesiones activas del usuario y le impide entrar; desbloquear lo revierte.
- **CA-6.2** La baja es lógica: el usuario no entra más, pero su historial (tareas, mensajes, aprobaciones) se conserva con su nombre.
- **CA-6.3** No se puede dar de baja a un contratista con tareas en `Asignada`, `Aceptada`, `En curso`, `Bloqueada`, `En revisión` o `Con correcciones`: el sistema lista las tareas a reasignar.
- **CA-6.4** No se puede bloquear ni dar de baja a la única Arquitecta activa.
- **CA-6.5** Para reemplazar a la Arquitecta, el Administrador del sistema usa "Transferir rol de Arquitecta": elige a un usuario interno activo, que pasa a ser la Arquitecta, y la anterior queda bloqueada o de baja, todo en una sola operación. Las sesiones de las dos se cierran; la nueva debe tener 2FA activo y, si no lo tiene, lo configura al entrar. Ambas reciben un email y queda en la auditoría.

### RF-7: Mi perfil

Como usuario, quiero editar mis datos permitidos y mis preferencias de notificación.

**Criterios de aceptación**
- **CA-7.1** Cada perfil edita solo sus campos (MVP §13): en Mi perfil el Contratista edita solo su teléfono. El nombre de fantasía y el CBU/alias se editan en su legajo (spec 010), donde el cambio de CBU queda `Pendiente de confirmación` de Administración.
- **CA-7.2** Cada cambio de datos guarda quién, qué (antes → después) y cuándo.
- **CA-7.3** La Arquitecta carga su matrícula y su firma digitalizada (imagen), que se usan en presupuestos y actas.
- **CA-7.4** Las notificaciones obligatorias aparecen tildadas y deshabilitadas.

### RF-8: Acceso de contactos adicionales del cliente

**Criterios de aceptación**
- **CA-8.1** Un contacto con permiso `Solo lectura` ve lo mismo que el cliente pero no puede aceptar, aprobar, pagar ni pedir cambios.
- **CA-8.2** Un contacto con permiso `Completo` puede además aprobar y subir comprobantes.
- **CA-8.3** Toda acción de un contacto queda registrada a su nombre, no al del cliente.
- **CA-8.4** Los contactos adicionales no usan el chat (spec 016).

### RF-9: Roles y permisos editables (Administrador del sistema)

Como Administrador del sistema, quiero editar la matriz de permisos sin tocar código.

**Criterios de aceptación**
- **CA-9.1** Puedo ver y modificar los permisos de cada perfil sobre cada recurso de `.sdd/base/permisos.md`.
- **CA-9.2** Las restricciones duras de la Constitución II no son editables y se muestran bloqueadas (por ejemplo, cliente ve costos, cliente escribe a contratista, Sis ve montos).
- **CA-9.3** Cada cambio aplica de inmediato y dispara una notificación obligatoria a la Arquitecta (app, push y email) con quién, qué perfil o permiso (antes → después) y cuándo, con link al detalle en la auditoría.

### RF-10: Auditoría

Como Administrador del sistema (y la Arquitecta, para cambios de permisos), quiero consultar la auditoría.

**Criterios de aceptación**
- **CA-10.1** Se registran: login (éxito y fallo), logout, 2FA, altas, bajas, bloqueos, cambios de CBU, aceptaciones de términos, cambios de permisos, plantillas y parámetros, accesos en modo soporte. Cada registro guarda fecha y hora, usuario, IP, User-Agent, acción y detalle.
- **CA-10.2** Se filtra por fecha, usuario, tipo de acción y obra.
- **CA-10.3** Los registros no se pueden editar ni borrar desde ningún perfil.

### RF-11: Modo soporte

Como Administrador del sistema, quiero ver los datos de un usuario, para resolver un problema, solo con su consentimiento.

**Criterios de aceptación**
- **CA-11.1** Pido acceso indicando el motivo; el usuario recibe la solicitud y la acepta o rechaza. Ningún otro perfil puede pedir acceso, aunque se edite la matriz de permisos.
- **CA-11.2** Si acepta, tengo acceso de solo lectura a lo que ese usuario ve, durante 60 minutos; para seguir, debo pedir un nuevo consentimiento.
- **CA-11.3** Todo lo que veo queda en la auditoría (quién, cuándo, qué pantallas y motivo).

## 6. Requisitos no funcionales
- Contraseñas con hash moderno (Argon2id o bcrypt); mínimo 10 caracteres.
- Rate limiting en login, recuperación y 2FA.
- Tiempos: login menor a 1 s en p95, medido con un script de carga reproducible en el repo del backend.

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
Legajos de contratistas y credencial QR (spec 010). Plantillas de comprobantes y parámetros del negocio (spec 020). Contactos adicionales del cliente: se crean en la spec 002, aquí solo se define su acceso.

## 9. Dependencias y supuestos
- **Depende de:** `.sdd/base/`
- **La usan:** todas las specs

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Usuario | id (UUID generado en el cliente o servidor), email (único, obligatorio, máx. 254), nombre, apellido, teléfono, foto, perfil, estado (`Invitada`, `Activa`, `Bloqueada`, `Baja`), 2FA activo y método, creado/modificado |
| ContactoAdicional | usuario, cliente, permiso (`Solo lectura` / `Completo`) |
| Sesión | usuario, token de refresco (hash), dispositivo, IP, expiración |
| Permiso | perfil, recurso, acción, editable (bool) |
| RegistroAuditoría | fecha, usuario, IP, User-Agent, acción, entidad, detalle (JSON antes/después), obra |
| SolicitudSoporte | solicitante, usuario, motivo, estado, inicio, fin |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Login con Google? → **Sí**, para el cliente y sus contactos adicionales (CA-3.5, CA-3.6). Decisión D-006.
- ¿Duración del modo soporte? → **60 minutos**, renovables con nuevo consentimiento (CA-11.2).

### Clarificaciones tras la verificación (2026-12-07)
- ¿Nombre de fantasía y CBU/alias del Contratista en Mi perfil? → **No**, van al legajo de la spec 010 (CA-7.1). D-016.
- ¿Foto de Google y paso de completar datos? → **Sí, ahora** (CA-3.5). D-017.
- ¿DNI en el registro del cliente? → **Sí, ahora**. El destino tras el registro y el login, y el guardado de los datos fiscales, se cierran en las specs 002, 004 y 018 (CA-2.1, CA-2.3, CA-3.1). D-018.
- ¿Cómo se reemplaza a la Arquitecta? → Acción atómica **"Transferir rol de Arquitecta"** (CA-6.5). D-019.
- ¿Sis ve teléfono y email de clientes y contactos? → **Enmascarados** (CA-1.5). D-020.
- ¿Cómo se verifica el login p95? → Script de carga con **autocannon** en el backend. D-021.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 1: login con Google para clientes; modo soporte de 60 minutos |
| 2026-12-07 | Clarificación ronda 2 (asistente): contactos adicionales sin chat |
| 2026-12-07 | Aprobada por Dani |
| 2026-12-07 | Tras la verificación: CA-1.5 y CA-6.5 nuevos; CA-2.1, 2.3, 3.1, 3.5 y 7.1 precisados; RNF de login medible (D-016 a D-021) |
| 2026-12-07 | Segunda verificación: CA-6.5 precisa que la nueva Arquitecta conserva su 2FA si ya lo tenía (N3) |
| 2026-12-07 | Tercera verificación: orden de CA-8.3 y CA-8.4 (sin cambio de contenido) |
| 2026-12-07 | Octava verificación (decisión de Dani): la gestión de cuentas y el modo soporte son exclusivos de Sis y no se delegan en la matriz (regla 1, CA-11.1; N26) |
