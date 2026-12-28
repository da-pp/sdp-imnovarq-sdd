# Spec 018: Notificaciones y panel de pendientes

- **Estado:** Aprobado (28/12/2026, tras la clarificación con el usuario)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `018-notificaciones-pendientes`

## 1. Resumen
Que cada persona se entere a tiempo de lo que requiere su acción, por el canal adecuado, sin saturar, y que su inicio sea un árbol de pendientes por obra.

## 2. Contexto y motivación
- **Fuentes:** MVP §12 completo, §13.4.4, §10.4.3, §21.4.4 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`). Cada uno recibe solo avisos de lo que puede ver.

| Perfil | En este módulo |
|---|---|
| Arquitecta | Su inicio es su árbol de pendientes (CA-2.3); recibe además los cambios de roles o permisos y de parámetros; elige sus preferencias |
| Administración | Su inicio es su árbol de pendientes; elige sus preferencias |
| Contratista | Su inicio es su árbol de pendientes; el celular es su canal principal en obra; elige sus preferencias |
| Cliente | Su inicio es su árbol de pendientes; elige sus preferencias |
| Diseñador | Su inicio es su árbol de pendientes; elige sus preferencias |
| Sis | Recibe los avisos de seguridad de su cuenta; ve los emails fallidos en el panel de estado (020) |

## 4. Historias de usuario
- **HU-1:** Canales (→ RF-1)
- **HU-2:** Panel de pendientes (→ RF-2)
- **HU-3:** Eventos (→ RF-3)
- **HU-4:** Recordatorios automáticos (→ RF-4)
- **HU-5:** Horario de silencio (→ RF-5)
- **HU-6:** Preferencias (→ RF-6)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Canales: campanita (en la app), celular (push) y email. Cada evento es **informativo**, **requiere acción** o **crítico**.
2. Es crítico: una incidencia `Crítica` y la seguridad de la cuenta (invitación, recuperación de contraseña, 2FA, cambio de roles o permisos). Lo crítico sale siempre, a cualquier hora, por todos los canales, y no se puede desactivar.
3. Horario de silencio: fuera del horario de atención (el mismo de la 016: lunes a viernes de 9 a 19 h, feriados no hábiles, parámetro de la 020). Solo afecta al **email**, igual para todos los perfiles.
4. El celular (push) sale siempre, también en horario de silencio, **excepto** las menciones del chat fuera de horario, que esperan al día hábil siguiente (016 regla 7).
5. Quien hace la acción no recibe su propio aviso.
6. Las notificaciones obligatorias no se desactivan: pagos, incidencias críticas, tareas asignadas, cambios de roles o permisos y seguridad de la cuenta.

### RF-1: Canales

**Criterios de aceptación**
- **CA-1.1** Campanita: todo.
- **CA-1.2** Celular (push, PWA instalable): lo que requiere acción y lo crítico (regla 4).
- **CA-1.3** Email: solo lo que requiere acción o es crítico. Lo informativo va solo a la campanita; el usuario puede reactivarle el email en sus preferencias (RF-6).
- **CA-1.4** WhatsApp queda fuera del MVP.
- **CA-1.5** Dado un usuario sin el push activado en ningún dispositivo, entonces su inicio muestra un cartel para activarlo; mientras tanto recibe campanita y email según sus preferencias.

### RF-2: Panel de pendientes

**Criterios de aceptación**
- **CA-2.1** El inicio de todos los perfiles es un árbol desplegable por obra con contadores, agrupado por tipo de acción (MVP §12.2). El tablero y las bandejas que ya existen (por ejemplo, la bandeja de incidencias o el tablero de la Arquitecta) quedan como páginas de detalle, a las que se llega desde el árbol.
- **CA-2.2** Cada ítem abre directo la pantalla de acción; al resolverse, desaparece y el contador baja.
- **CA-2.3** Grupos por perfil (se suman todos los módulos):
  - Arquitecta: tareas por aprobar, incidencias abiertas (por criticidad), pedidos de materiales, tareas atrasadas, versiones v1 por liberar, adicionales solicitados, gastos de caja chica, cambios de parámetros, entregas de encargos, visitas de terminaciones.
  - Administración: pagos por validar (cuotas, comprobantes de la cuenta del cliente y ventas del catálogo), tareas por pagar, pagos al proveedor de encargos, entregas de encargos, documentos por vencer, cambios de CBU, incidencias asignadas.
  - Contratista: tareas por aceptar, correcciones, entregas por recibir, incidencias asignadas.
  - Cliente: pagos, diseño por aprobar, selecciones, checklist, gastos por aceptar.
  - Diseñador: observaciones pendientes, versiones devueltas.
- **CA-2.4** Los estados vacíos explican qué hacer.
- **CA-2.5** El árbol muestra solo lo que el usuario puede ver según la matriz de permisos.

### RF-3: Eventos

**Criterios de aceptación**
- **CA-3.1** Se emiten los eventos de la tabla del MVP §12.3 con sus destinatarios y canales; cada spec referencia los suyos.
- **CA-3.2** Los avisos que otras specs mandan "por email hasta la 018" (por ejemplo, 010, 012, 015) pasan a estos canales según su clasificación (regla 1).
- **CA-3.3** Chat (016): un mensaje va a la campanita y una mención al celular, con la regla de horario de la 016. Si la 016 todavía no está, se conecta cuando llegue.

### RF-4: Recordatorios automáticos

**Criterios de aceptación**
- **CA-4.1** Presupuesto por vencer: al cliente 2 días antes; a la Arquitecta si no lo abrió.
- **CA-4.2** Cuotas: al cliente 3 días antes y el día del vencimiento; a Administración si venció.
- **CA-4.3** Sin respuesta: contratista que no acepta en 24 h; cliente que no responde una versión de diseño en 3 días (recordatorio + aviso a la Arquitecta).
- **CA-4.4** Documentos por vencer (legajos de la 010 y documentos de obra de la 017): 30 días antes, 15 días antes y el día del vencimiento, a Administración y a la Arquitecta.
- **CA-4.5** Los plazos de este RF pasan a Parámetros con la 020; hasta entonces son los de arriba.

### RF-5: Horario de silencio

**Criterios de aceptación**
- **CA-5.1** Dado un email que no es crítico y se genera en horario de silencio, entonces no sale en ese momento: se guarda.
- **CA-5.2** A las 9 h del día hábil siguiente, cada persona con emails guardados recibe **un solo** email resumen con todos ellos.
- **CA-5.3** Dado un evento crítico (regla 2) en horario de silencio, entonces su email sale enseguida.
- **CA-5.4** El push y la campanita no esperan al horario, salvo las menciones del chat fuera de horario (regla 4).

### RF-6: Preferencias

**Criterios de aceptación**
- **CA-6.1** Las preferencias usan los 8 grupos que ya existen en Mi perfil (001 CA-7.4): Pagos, Incidencias críticas, Tareas asignadas, Cambios de permisos, Mensajes, Avances de obra, Aprobaciones y Recordatorios. Cada grupo tiene email y celular por separado; la campanita no se apaga.
- **CA-6.2** Los grupos obligatorios (regla 6) aparecen tildados y deshabilitados en los dos canales.
- **CA-6.3** El grupo Mensajes no tiene email (el chat nunca manda email, 016).
- **CA-6.4** Por defecto, lo informativo tiene el email apagado (CA-1.3).

## 6. Requisitos no funcionales
- Los emails se reintentan y los que fallan quedan visibles para Sis (panel de estado de la 020).
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- WhatsApp (CA-1.4).

## 9. Dependencias y supuestos
- **Depende de:** 001 (cuentas, Mi perfil); conecta los eventos de 002 a 017
- **La usan:** todas; 016 (menciones), 019 (recordatorios del acta y de fin de garantía), 020 (horario y plazos como parámetros)

**Supuestos (los detalla el plan)**
- Un servicio de push común para la web (PWA) y la futura app (por ejemplo, Expo Push, FCM, APNs).
- La clasificación de cada evento de la tabla del MVP §12.3 (informativo, requiere acción, crítico) y su grupo de preferencias los fija el plan con estas reglas.
- Qué reciben los contactos adicionales del cliente lo define el plan, según su permiso (001 RF-8).

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Notificacion | usuario, evento, clasificación, obra, entidad, título, link, leída, canales enviados |
| EmailRetenido | usuario, notificación, sale en (día hábil siguiente), enviado en resumen |
| Pendiente | usuario, obra, grupo, entidad, creado, resuelto |
| PreferenciaNotificacion | usuario, grupo, email, celular |
| SuscripcionPush | usuario, dispositivo, endpoint |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-28)
- ¿Qué pasa con los emails fuera de horario? → Se guardan y salen a primera hora del día hábil, en un solo email resumen por persona (RF-5).
- ¿A quién y a qué afecta el silencio? → Solo a los emails, para todos los perfiles; el push sale siempre; lo crítico sale siempre (reglas 2 a 4).
- ¿Emails de lo informativo? → Pasa a solo campanita, reactivable por el usuario; email para lo que requiere acción o es crítico (CA-1.3, CA-6.4).
- ¿Preferencias? → Los 8 grupos existentes, cada uno con email y celular por separado (RF-6).
- ¿Inicio de cada perfil? → El árbol de pendientes para todos; tablero y bandejas quedan como detalle (CA-2.1).
- ¿Qué entra en el árbol? → Todo: entregas y pagos al proveedor de encargos, visitas de terminaciones, incidencias asignadas a Administración y contratistas, comprobantes de la cuenta del cliente y ventas del catálogo (CA-2.3).
- ¿Vencimientos? → Se mantienen 30, 15 y el día (010); pasan a Parámetros con la 020 (CA-4.4, CA-4.5).
- ¿Usuario sin push activado? → Cartel para activarlo; mientras, campanita y email según preferencias (CA-1.5).
- Resueltos sin preguntar (supuestos): lo crítico (incidencia crítica y seguridad de la cuenta) saltea el silencio; quien actúa no recibe su propio aviso; el chat se conecta cuando llegue la 016.
- Regla: el push sale siempre aunque haya silencio, excepto las menciones del chat de la 016 fuera de horario, que esperan al día hábil siguiente (regla 4).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-28 | Clarificación con el usuario (8 preguntas) y aprobación | Claude |
