# Spec 008: Diseño colaborativo

- **Estado:** Aprobado (17/12/2026, tras la clarificación con el usuario).
- **Fecha:** 2026-12-07
- **Rama sugerida:** `008-diseno-colaborativo`

## 1. Resumen
Que el diseñador publique versiones de renders, planos y modelos, que el cliente comente con marcadores sobre la imagen y apruebe, y que la aprobación cierre formalmente el diseño.

## 2. Contexto y motivación
- **Fuentes:** MVP §2 (etapa 3), §3.2, §3.3, §4 (reglas 3 y 4), §10.2 (diseño cerrado), §15.3, §21.2 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Diseñador | Publica, responde, compara, marca lista para aprobar; ve fotos aprobadas |
| Arquitecta | Libera v1, deja notas internas, ve todo, marca ambientes «Sin diseño», reabre por adicional |
| Cliente | Ve versiones publicadas, comenta con marcadores, aprueba. El contacto adicional `Completo` hace lo mismo; el `Solo lectura` solo mira |
| Administración, Contratista | — (el contratista solo ve planos adjuntos a su tarea, spec 007) |

## 4. Historias de usuario
- **HU-1:** Publicar una versión (Diseñador) (→ RF-1)
- **HU-2:** Liberar la v1 (Arquitecta) (→ RF-2)
- **HU-3:** Comentar con marcadores (Cliente) (→ RF-3)
- **HU-4:** Gestionar observaciones (Diseñador) (→ RF-4)
- **HU-5:** Comparar versiones (→ RF-5)
- **HU-6:** Lista para aprobar y aprobación (Cliente) (→ RF-6)
- **HU-7:** Efectos del cierre en el chat (→ RF-7)
- **HU-8:** Reabrir por adicional (→ RF-8)
- **HU-9:** Fotos de obra para el diseñador (→ RF-9)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. La v1 requiere liberación de la arquitecta; las siguientes, no.
2. La obra con diseño no inicia sin diseño aprobado (regla 3).
3. El diseño aprobado queda cerrado; cambios posteriores, solo con adicional y nueva versión (regla 4).
4. El cliente no modifica el diseño una vez aprobado.
5. El diseñador nunca ve el presupuesto; de encargos ve solo planos y especificaciones.
6. Una obra con versiones de diseño no puede quedarse sin Diseñador: se lo puede reemplazar por otro, pero no quitar.

### RF-1: Publicar una versión (Diseñador)

**Criterios de aceptación**
- **CA-1.1** Subo archivos de una versión (imágenes de renders, PDF de planos, archivos de modelo) agrupados por ambiente, con título y notas. Los ambientes son los del checklist de la obra (005); el Diseñador no los crea: si falta uno, lo agrega la Arquitecta en el checklist.
- **CA-1.1b** Límites: imágenes (JPEG, PNG, WebP) y PDF hasta 25 MB; modelos (DWG, DXF, SKP) hasta 200 MB; hasta 30 archivos por versión. Las subidas se retoman si se corta la conexión. Los límites son parámetros (hasta la 020).
- **CA-1.2** Las versiones se numeran solas por ambiente (Cocina v1, v2…; Baño v1…). La regla de la v1 (liberación de la arquitecta) aplica a la v1 de cada ambiente.
- **CA-1.3** La **v1** queda `Por liberar` y se notifica a la arquitecta. De la v2 en adelante se publican directo al cliente.
- **CA-1.4** AutoCAD y SketchUp solo se descargan; imágenes y PDF se ven en el visor.

### RF-2: Liberar la v1 (Arquitecta)

**Criterios de aceptación**
- **CA-2.1** Veo la v1, puedo comentarla internamente y liberarla o devolverla al diseñador con comentario. Mis marcadores son siempre **internos**, en la v1 y en las siguientes: los ven solo la Arquitecta y el Diseñador, nunca el cliente, y la corrección la apruebo o la devuelvo yo.
- **CA-2.2** No puedo liberar la v1 de un ambiente si falta algún dato del checklist del cliente de ese ambiente (005/RF-4); el sistema lista qué falta.
- **CA-2.3** Al liberar, se publica al cliente y se le notifica.

### RF-3: Comentar con marcadores (Cliente)

**Criterios de aceptación**
- **CA-3.1** Sobre una imagen o una página de un PDF publicado toco un punto y escribo un comentario; queda un marcador numerado (estilo chinche o post-it).
- **CA-3.2** Puedo adjuntar una foto de referencia al comentario.
- **CA-3.3** El diseñador es notificado.

### RF-4: Gestionar observaciones (Diseñador)

**Criterios de aceptación**
- **CA-4.1** Cada marcador es una observación con estado `Pendiente` → `En revisión` → `Corregido` → `Aprobado`.
- **CA-4.2** Respondo en el hilo del marcador y cambio el estado; al publicar una nueva versión puedo marcar qué observaciones resuelve.
- **CA-4.3** El cliente marca `Aprobado` cada observación resuelta a su gusto, o la devuelve de `Corregido` a `Pendiente` con un comentario.

### RF-5: Comparar versiones

**Criterios de aceptación**
- **CA-5.1** Diseñador, arquitecta y cliente pueden comparar dos versiones lado a lado o con deslizador superpuesto.

### RF-6: Lista para aprobar y aprobación (Cliente)

**Criterios de aceptación**
- **CA-6.1** El diseñador marca una versión como "lista para aprobar" y se notifica al cliente.
- **CA-6.2** El cliente aprueba cada ambiente por separado; la aprobación (sello "Aprobado", deslizar para confirmar); se registran fecha, hora, IP y User-Agent.
- **CA-6.2b** Las observaciones abiertas no impiden aprobar el ambiente: el cliente las ve en el ambiente y, si aprueba, quedan en el estado en que estaban.
- **CA-6.3** El ambiente aprobado queda **cerrado**: no se publican más versiones de ese ambiente salvo por un adicional (RF-8). El diseño de la obra queda cerrado cuando cada ambiente está aprobado o marcado «Sin diseño» y al menos uno está aprobado; recién ahí se cumple la condición de inicio de la obra.
- **CA-6.3b** «Sin diseño»: la Arquitecta marca, con un motivo, un ambiente del checklist que no lleva diseño, solo si todavía no tiene versiones. El cliente no lo ve. Mientras el diseño no esté cerrado, puede volver a incluirlo; después, solo reabriéndolo por un adicional (RF-8).
- **CA-6.4** Se notifica a la arquitecta y al diseñador; los planos y renders aprobados se archivan en Documentos. Hasta que exista la 017, la aprobación se publica como evento y el archivado usa un puerto con implementación nula.
- **CA-6.5** Si el cliente no responde una versión en 3 días corridos desde que quedó publicada o lista para aprobar, se le recuerda una sola vez por versión y se avisa a la arquitecta. Cuenta como respuesta cualquier acción del cliente en el ambiente (marcar, responder, aprobar o devolver una observación), aunque sea sobre una versión anterior. Los 3 días son un parámetro (hasta la 020).

### RF-7: Efectos del cierre en el chat

**Criterios de aceptación**
- **CA-7.1** Cuando el diseño de la obra queda cerrado (todos los ambientes aprobados), el chat 1 a 1 cliente-diseñador pasa a solo lectura.
- **CA-7.2** El diseñador sale de todos los grupos donde está el cliente y conserva el historial en solo lectura.
- **CA-7.3** Hasta que exista el chat (016), el cierre y la reapertura del diseño se publican como eventos que la 016 consume; la 008 no implementa el chat.

### RF-8: Reabrir por adicional

**Criterios de aceptación**
- **CA-8.1** Si un adicional aceptado requiere nueva versión de diseño, la arquitecta reabre el diseño del ambiente afectado y vuelve a sumar al diseñador a los chats. Reabrir exige elegir un adicional **aceptado de esa obra** y un motivo; sin adicional no se reabre.
- **CA-8.2** La nueva versión sigue el mismo circuito; la aprobación anterior queda en el historial.

### RF-9: Fotos de obra para el diseñador

**Criterios de aceptación**
- **CA-9.1** El diseñador ve las fotos de tareas aprobadas para controlar la ejecución contra el diseño.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 005
- **La usan:** 005 (condición de inicio), 016 (chat), 017

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| VersionDiseno | obra, número, ambiente(s), estado, archivos, notas, publicada en, lista para aprobar |
| Marcador | versión, archivo, coordenadas (x, y relativas), autor, estado |
| MensajeMarcador | marcador, autor, texto, adjunto, fecha |
| AprobacionDiseno | obra, versión, usuario, fecha, IP, User-Agent |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Aprobación completa o por ambiente? → **Por ambiente**; el diseño se cierra con todos aprobados (CA-6.2, CA-6.3, CA-7.1). Decisión D-010.
- ¿Marcadores en PDF? → **Sí** (CA-3.1).
- ¿Numeración? → Por ambiente (CA-1.2).

### Clarificaciones (2026-12-16, respuestas recomendadas; confirmadas el 17/12)
- ¿De dónde salen los ambientes? → **Del checklist de la obra** (005); el Diseñador no los crea (CA-1.1).
- ¿Tamaños y formatos? → Imágenes y PDF hasta 25 MB, modelos hasta 200 MB, 30 archivos por versión, subida que se retoma (CA-1.1b).
- ¿Recordatorio de 3 días? → **Corridos**, desde publicada o lista para aprobar, uno por versión, con aviso a la Arquitecta (CA-6.5).
- ¿Comentarios internos y observaciones? → Los internos de la v1 sin liberar, solo Arquitecta y Diseñador; el cliente puede devolver una observación `Corregido` a `Pendiente` (CA-2.1, CA-4.3).
- ¿Chat y Documentos sin la 016 y la 017? → **Eventos** por el outbox y puerto nulo para el archivado (CA-6.4, CA-7.3).
- Por defecto: el sello y el deslizar reutilizan los de la 004 y la 007; la comparación con deslizador es para imágenes y PDF de a una página; las fotos de RF-9 son las de la galería de la 007.

### Clarificaciones (2026-12-17, con el usuario)
- ¿Se confirman las respuestas del 16/12? → **Sí**, todas.
- ¿Ambientes que no llevan diseño? → **«Sin diseño»** con motivo, solo sin versiones; el diseño cierra con todos aprobados o sin diseño y al menos uno aprobado (CA-6.3, CA-6.3b).
- ¿Marcadores de la Arquitecta? → **Siempre internos**; ella aprueba o devuelve la corrección (CA-2.1).
- ¿Contactos adicionales? → El `Completo` actúa como el cliente; el `Solo lectura` solo mira (§3).
- ¿Reabrir? → **Exige un adicional aceptado de la obra** (CA-8.1).
- ¿Quitar al Diseñador? → **No**, si hay versiones; reemplazarlo sí (regla 6).
- ¿Observaciones abiertas al aprobar? → **No bloquean** y quedan como estaban (CA-6.2b).
- ¿Qué corta el recordatorio? → **Cualquier respuesta del cliente en el ambiente** (CA-6.5).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): aprobación y numeración por ambiente, marcadores en PDF |
| 2026-12-16 | Respuestas recomendadas de `aclaraciones-pendientes.md` aplicadas para avanzar con el plan (pedido del usuario); pendientes de su confirmación: ambientes del checklist, límites de archivos, recordatorio, comentarios internos y devolución de observaciones, eventos para chat y Documentos |
| 2026-12-17 | Clarificación con el usuario: confirma las respuestas del 16/12; suma «Sin diseño» (CA-6.3b), marcadores de la Arquitecta siempre internos, contactos, reabrir con adicional, Diseñador no removible con versiones, observaciones abiertas no bloquean y qué corta el recordatorio |
| 2026-12-17 | Aprobada por el usuario |
