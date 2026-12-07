# Spec 018: Notificaciones y panel de pendientes

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `018-notificaciones-pendientes`

## 1. Resumen
Que cada persona se entere a tiempo de lo que requiere su acción, por el canal adecuado, sin saturar, y que su inicio sea un árbol de pendientes por obra.

## 2. Contexto y motivación
- **Fuentes:** MVP §12 completo, §13.4.4, §10.4.3, §21.4.4 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

—

## 4. Historias de usuario
- **HU-1:** Canales (→ RF-1)
- **HU-2:** Panel de pendientes (→ RF-2)
- **HU-3:** Eventos (→ RF-3)
- **HU-4:** Recordatorios automáticos (→ RF-4)
- **HU-5:** Horario (→ RF-5)
- **HU-6:** Preferencias (→ RF-6)

## 5. Requisitos funcionales
### RF-1: Canales

**Criterios de aceptación**
- **CA-1.1** App (campanita): todo.
- **CA-1.2** Web push (PWA instalable): lo que requiere acción y lo crítico.
- **CA-1.3** Email: solo lo que requiere acción o es crítico.
- **CA-1.4** WhatsApp queda fuera del MVP.

### RF-2: Panel de pendientes

**Criterios de aceptación**
- **CA-2.1** El inicio de cada usuario es un árbol desplegable por obra con contadores, agrupado por tipo de acción (MVP §12.2).
- **CA-2.2** Cada ítem abre directo la pantalla de acción; al resolverse, desaparece.
- **CA-2.3** Grupos por perfil:
  - Arquitecta: tareas por aprobar, incidencias abiertas (por criticidad), pedidos de materiales, tareas atrasadas, versiones v1 por liberar, adicionales solicitados, gastos de caja chica, cambios de parámetros.
  - Administración: pagos por validar, tareas por pagar, documentos por vencer, cambios de CBU.
  - Contratista: tareas por aceptar, correcciones, entregas por recibir.
  - Cliente: pagos, diseño por aprobar, selecciones, checklist, gastos por aceptar.
  - Diseñador: observaciones pendientes, versiones devueltas.
**Criterios de aceptación**
- **CA-2.4** Los estados vacíos explican qué hacer.

### RF-3: Eventos

**Criterios de aceptación**
- **CA-3.1** Se emiten los eventos de la tabla del MVP §12.3 con sus destinatarios y canales; cada spec referencia los suyos.

### RF-4: Recordatorios automáticos

**Criterios de aceptación**
- **CA-4.1** Presupuesto por vencer: al cliente 2 días antes; a la arquitecta si no lo abrió.
- **CA-4.2** Cuotas: al cliente 3 días antes y el día del vencimiento; a Administración si venció.
- **CA-4.3** Sin respuesta: contratista que no acepta en 24 h; cliente que no responde una versión de diseño en 3 días (recordatorio + aviso a la arquitecta).
- **CA-4.4** Documentos por vencer: 15 días antes, a Administración y arquitecta.

### RF-5: Horario

**Criterios de aceptación**
- **CA-5.1** Fuera del horario de atención no se envían emails, salvo incidencias críticas y notificaciones obligatorias de seguridad.

### RF-6: Preferencias

**Criterios de aceptación**
- **CA-6.1** Cada usuario elige qué recibe por email y push, salvo las obligatorias: pagos, incidencias críticas, tareas asignadas, cambios de roles o permisos (para la arquitecta).

## 6. Requisitos no funcionales
- Servicio de push común para web (PWA) y la futura app (Expo Push, FCM, APNs).
- Envío de emails con reintentos y registro de fallidos visible para Sis.

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 001
- **La usan:** todas

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Notificacion | usuario, evento, obra, entidad, título, link, leída, canales enviados |
| Pendiente | usuario, obra, grupo, entidad, creado, resuelto |
| PreferenciaNotificacion | usuario, evento, email, push |
| SuscripcionPush | usuario, dispositivo, endpoint |

## 10. Preguntas abiertas
- Ninguna.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
