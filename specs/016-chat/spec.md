# Spec 016: Chat

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `016-chat`

## 1. Resumen
Reemplazar el WhatsApp de obra por un chat con reglas: quién puede hablar con quién, sin borrar mensajes, con referencias a elementos de la obra y respeto del horario de atención.

## 2. Contexto y motivación
- **Fuentes:** MVP §10 completo, §3 (chat por perfil), §8 (diseño cerrado) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

—

## 4. Historias de usuario
- **HU-1:** Mensajes directos (→ RF-1)
- **HU-2:** Grupos (Arquitecta) (→ RF-2)
- **HU-3:** Contenido (→ RF-3)
- **HU-4:** Reglas de mensajes (→ RF-4)
- **HU-5:** Horario de atención (→ RF-5)
- **HU-6:** Diseño cerrado (→ RF-6)
- **HU-7:** Cierre de obra (→ RF-7)

## 5. Requisitos funcionales
### RF-1: Mensajes directos

**Criterios de aceptación**
- **CA-1.1** Puedo escribir 1 a 1 solo a quienes permite la matriz de chat de `.sdd/base/permisos.md` §3; el resto no aparece como opción.
- **CA-1.2** El cliente nunca puede escribir a un contratista ni viceversa; la API lo rechaza.
- **CA-1.3** Los mensajes directos son por obra: si dos personas comparten dos obras, tienen una conversación en cada una.
- **CA-1.4** Los contactos adicionales del cliente no usan el chat.

### RF-2: Grupos (Arquitecta)

**Criterios de aceptación**
- **CA-2.1** No hay grupos por defecto. Solo la arquitecta crea grupos por obra, define y modifica miembros.
- **CA-2.2** Un grupo con el cliente no puede incluir contratistas, y viceversa: el sistema no permite agregarlos.

### RF-3: Contenido

**Criterios de aceptación**
- **CA-3.1** Texto, fotos, archivos, audios.
- **CA-3.2** Referencias a elementos con `#` (tarea, incidencia, presupuesto), que se muestran como tarjeta y abren el elemento si el lector tiene permiso.
- **CA-3.3** Menciones `@` que generan notificación prioritaria (push).
- **CA-3.4** Los archivos enviados se guardan en Documentos > Chat de la obra, con la visibilidad del grupo.

### RF-4: Reglas de mensajes

**Criterios de aceptación**
- **CA-4.1** No se borran mensajes; se pueden editar durante 5 minutos y queda la marca "editado".
- **CA-4.2** Indicador de leído / no leído.

### RF-5: Horario de atención

**Criterios de aceptación**
- **CA-5.1** Fuera de horario (después de las 19 h y fines de semana, parámetro), el cliente ve un aviso de que se responde el siguiente día hábil.
- **CA-5.2** Fuera de horario no se envían emails de chat.

### RF-6: Diseño cerrado

**Criterios de aceptación**
- **CA-6.1** Al aprobarse el diseño, el chat cliente-diseñador pasa a solo lectura y el diseñador sale de los grupos con cliente (conserva historial en solo lectura). Si se reabre por adicional, la arquitecta lo vuelve a sumar.

### RF-7: Cierre de obra

**Criterios de aceptación**
- **CA-7.1** Al cerrar la garantía, todos los chats de la obra quedan en solo lectura.

## 6. Requisitos no funcionales
- Entrega de mensajes en tiempo real (WebSocket o similar), menos de 2 s en p95.
- Mensajes paginados; búsqueda por texto dentro de una conversación.

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 001, 005, 008
- **La usan:** 017 (archivos), 018

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Conversacion | obra, tipo (directo/grupo), nombre, miembros, solo lectura |
| Miembro | conversación, usuario, desde, hasta, solo lectura |
| Mensaje | conversación, autor, texto, adjuntos, referencias, menciones, editado en, fecha |
| Lectura | mensaje, usuario, fecha |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Directos por obra o generales? → **Por obra** (CA-1.3).
- ¿Contactos adicionales en el chat? → **No** (CA-1.4).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): directos por obra, sin contactos adicionales |
