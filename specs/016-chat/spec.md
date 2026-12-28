# Spec 016: Chat

- **Estado:** Aprobado (28/12/2026, tras la clarificación con el usuario)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `016-chat`

## 1. Resumen
Reemplazar el WhatsApp de obra por un chat con reglas: quién puede hablar con quién, sin borrar mensajes, con referencias a elementos de la obra y respeto del horario de atención.

## 2. Contexto y motivación
- **Fuentes:** MVP §10 completo, §3 (chat por perfil), §8 (diseño cerrado) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md` §3):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Escribe 1 a 1 a todos; crea los grupos de cada obra y define sus miembros; lee todas las conversaciones de la obra, aunque no participe (regla 3) |
| Diseñador | Escribe a la Arquitecta y, mientras el diseño de la obra esté abierto, al cliente; después, solo lectura con el cliente (RF-6) |
| Cliente | El titular escribe a la Arquitecta, a Administración y, mientras el diseño esté abierto, al diseñador. Nunca a contratistas. Los contactos adicionales no usan el chat |
| Administración | Escribe al cliente, a los contratistas y a la Arquitecta |
| Contratista | Escribe a la Arquitecta, a Administración y a otros contratistas de la obra (regla 4). Nunca al cliente |
| Sis | No ve chats |

## 4. Historias de usuario
- **HU-1:** Mensajes directos (→ RF-1)
- **HU-2:** Grupos (Arquitecta) (→ RF-2)
- **HU-3:** Contenido (→ RF-3)
- **HU-4:** Reglas de mensajes (→ RF-4)
- **HU-5:** Horario de atención (→ RF-5)
- **HU-6:** Diseño cerrado (→ RF-6)
- **HU-7:** Cierre y cancelación de obra (→ RF-7)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Quién escribe a quién lo define la matriz de `.sdd/base/permisos.md` §3. Cliente ↔ contratista es una restricción dura: nunca, ni 1 a 1 ni en un grupo.
2. Todas las conversaciones pertenecen a una obra. No hay canal ni grupo automático: los grupos los arma la Arquitecta.
3. La Arquitecta puede leer todas las conversaciones de la obra, también las 1 a 1 entre otros. Cada conversación en la que ella no participa muestra a sus miembros el aviso "La Arquitecta puede ver esta conversación".
4. Un contratista es "de la obra" desde que acepta una tarea en ella hasta que la obra se cierra. Si lo reemplazan en todas sus tareas de la obra, sus conversaciones de esa obra pasan a solo lectura para él.
5. Los mensajes no se borran: el historial es el respaldo de lo acordado.
6. Horario de atención: lunes a viernes de 9 a 19 h; los feriados (006) no son hábiles. Es un parámetro (020). El chat **nunca** envía emails.
7. Las menciones fuera de horario no mandan push en el momento: esperan al día hábil siguiente. Esta regla prevalece sobre la de la 018, que manda el push siempre.

### RF-1: Mensajes directos

**Criterios de aceptación**
- **CA-1.1** Puedo escribir 1 a 1 solo a quienes permite la matriz de chat (regla 1); el resto no aparece como opción.
- **CA-1.2** Dado un cliente y un contratista, cuando uno intenta escribirle al otro por cualquier vía, entonces se rechaza.
- **CA-1.3** Los mensajes directos son por obra: si dos personas comparten dos obras, tienen una conversación en cada una.
- **CA-1.4** Los contactos adicionales del cliente no usan el chat.
- **CA-1.5** Un contratista solo puede escribir 1 a 1 a otro contratista si los dos son de la obra (regla 4).
- **CA-1.6** Dado un contratista reemplazado en todas sus tareas de la obra, entonces ve sus conversaciones de esa obra en solo lectura y no puede escribir en ellas ni abrir nuevas.

### RF-2: Grupos (Arquitecta)

**Criterios de aceptación**
- **CA-2.1** No hay grupos por defecto. Solo la Arquitecta crea grupos por obra, les pone nombre, y suma y saca miembros.
- **CA-2.2** Un grupo con el cliente no puede incluir contratistas, y viceversa: el sistema no permite agregarlos.
- **CA-2.3** Dado que alguien se suma a un grupo, entonces ve solo los mensajes enviados desde que entró.
- **CA-2.4** Dado que alguien sale de un grupo, entonces conserva en solo lectura lo que vio hasta su salida y no ve lo que se escribe después.

### RF-3: Contenido

**Criterios de aceptación**
- **CA-3.1** Texto, fotos, archivos y audios.
- **CA-3.2** Referencias con `#` a una tarea, incidencia o presupuesto de la obra, que se muestran como tarjeta. Al escribir `#` se ofrecen solo los elementos que **todos** los miembros de la conversación pueden ver.
- **CA-3.3** Dado un lector que no tiene permiso para ver el elemento referido (por ejemplo, porque dejó de ser visible), entonces la tarjeta dice "Elemento no disponible" y no muestra ningún dato del elemento.
- **CA-3.4** Las menciones `@` generan una notificación prioritaria (push, con la 018) al mencionado, con la regla de horario de CA-5.3.
- **CA-3.5** Los archivos enviados se guardan en Documentos > Chat de la obra (017), con la visibilidad de la conversación: los ven solo quienes pueden ver ese mensaje.
- **CA-3.6** Los comentarios sobre una incidencia que no cambian su estado van por el chat, con la referencia `#incidencia`: la 015 no suma comentarios sueltos.

### RF-4: Reglas de mensajes

**Criterios de aceptación**
- **CA-4.1** No se borran mensajes. El autor puede editar el **texto** de su mensaje durante 5 minutos desde el envío; queda la marca "editado". Los adjuntos no se editan.
- **CA-4.2** Indicador de leído / no leído. En un grupo, el autor ve "visto por" con la lista de miembros que lo leyeron.
- **CA-4.3** Dada una conversación en la que la Arquitecta no participa, cuando la abre, entonces la lee sin escribir en ella y su lectura no cuenta en "leído" ni en "visto por".

### RF-5: Horario de atención

**Criterios de aceptación**
- **CA-5.1** Dado que el cliente escribe fuera de horario (antes de las 9, después de las 19, sábados, domingos o feriados), entonces ve un aviso de que se responde el siguiente día hábil. El mensaje se envía igual.
- **CA-5.2** El chat no envía emails, ni dentro ni fuera de horario.
- **CA-5.3** Dada una mención fuera de horario, entonces el push al mencionado no sale en ese momento: sale a las 9 h del día hábil siguiente (regla 7). El mensaje se ve en el chat enseguida.
- **CA-5.4** Dado que Sis cambia el horario de atención o los feriados (020), entonces el aviso de CA-5.1 y la espera de CA-5.3 usan los valores nuevos desde ese momento.

### RF-6: Diseño cerrado

**Criterios de aceptación**
- **CA-6.1** Cuando el diseño de la obra queda cerrado (cada ambiente aprobado o marcado «Sin diseño» y al menos uno aprobado, evento de la 008 CA-6.3), entonces el chat 1 a 1 cliente-diseñador pasa a solo lectura y el diseñador sale de los grupos con el cliente, conservando su historial en solo lectura.
- **CA-6.2** Dado que el diseño se reabre por un adicional (008 RF-8), entonces el chat 1 a 1 cliente-diseñador vuelve a habilitarse y la Arquitecta puede volver a sumar al diseñador a los grupos con el cliente.

### RF-7: Cierre y cancelación de obra

**Criterios de aceptación**
- **CA-7.1** Cuando la obra pasa a `Cerrada` (019), entonces todas sus conversaciones quedan en solo lectura.
- **CA-7.2** Cuando la obra pasa a `Cancelada`, entonces todas sus conversaciones quedan en solo lectura, salvo el 1 a 1 cliente ↔ Administración, que sigue abierto hasta que Administración confirma la liquidación (005 CA-7.2).

## 6. Requisitos no funcionales
- Un mensaje aparece en las conversaciones abiertas de los demás miembros en menos de 2 s en p95.
- Mensajes paginados; búsqueda por texto dentro de una conversación.
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).
- Escribir en una conversación en solo lectura, editar pasados los 5 minutos o editar un mensaje ajeno: se rechaza.

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- Emails de chat (regla 6).
- Comentarios sueltos dentro de las incidencias (CA-3.6).

## 9. Dependencias y supuestos
- **Depende de:** 001, 003 (presupuestos referidos), 005 (estados de la obra, liquidación), 006 (feriados), 007 (tareas, reemplazo de contratista), 008 (diseño cerrado), 015 (incidencias referidas)
- **La usan:** 015 (comentarios por chat), 017 (archivos del chat), 018 (avisos de mensajes y menciones), 019 (solo lectura al cerrar), 020 (horario de atención)

**Supuestos (los detalla el plan)**
- El id de cada mensaje lo genera el cliente (Constitución VI), para que un reintento no lo duplique.
- El mecanismo de entrega en tiempo real (por ejemplo, WebSocket) lo elige el plan.
- El push de las menciones llega con la 018; hasta entonces, la mención se ve destacada como no leída en el chat.
- Solo se puede mencionar a miembros de la conversación.
- El texto anterior a una edición queda en la auditoría.
- Hasta la 020, el horario de atención usa el valor por defecto de la regla 6.

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Conversacion | obra, tipo (directo/grupo), nombre, solo lectura |
| Miembro | conversación, usuario, desde, hasta, solo lectura |
| Mensaje | id (generado por el cliente), conversación, autor, texto, adjuntos, referencias, menciones, editado en, fecha |
| Lectura | mensaje, usuario, fecha |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Directos por obra o generales? → **Por obra** (CA-1.3).
- ¿Contactos adicionales en el chat? → **No** (CA-1.4).

### Clarificaciones (2026-12-28)
- ¿La Arquitecta ve las conversaciones ajenas? → Lee todas las de la obra; los participantes ven "La Arquitecta puede ver esta conversación" (regla 3, CA-4.3).
- ¿Canal automático de obra y quién es contratista "de la obra"? → Sin canal: la Arquitecta arma grupos. De la obra desde que acepta una tarea hasta el cierre; reemplazado en todas, solo lectura (reglas 2 y 4, CA-1.5, CA-1.6).
- ¿Horario y emails? → L a V 9–19, feriados no hábiles, configurable; el chat nunca manda email; la mención fuera de horario espera al día hábil siguiente y prevalece sobre la 018 (reglas 6 y 7, RF-5).
- ¿Qué ve quien entra o sale de un grupo? → Solo desde que entró; al salir conserva en lectura lo que vio (CA-2.3, CA-2.4).
- ¿Referencias `#` a algo que no todos ven? → Se ofrecen solo elementos visibles para todos; si no, "Elemento no disponible" (CA-3.2, CA-3.3).
- ¿Comentarios sueltos en incidencias? → Alcanza con el chat y `#incidencia` (CA-3.6).
- ¿Chat de una obra cancelada? (compartida con la 017) → Solo lectura al cancelar, salvo cliente ↔ Administración hasta confirmar la liquidación (CA-7.2).
- Resueltos sin preguntar (supuestos): id del mensaje del cliente, edición solo del texto, "visto por" en grupos, cierre del diseño por el evento de la 008, push de menciones con la 018.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): directos por obra, sin contactos adicionales |
| 2026-12-28 | Clarificación con el usuario (7 preguntas) y aprobación | Claude |
