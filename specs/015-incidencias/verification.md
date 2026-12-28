# Verificación 015: Incidencias

- **Fecha:** 2026-12-28 (modo automático)
- **Resultado global:** ✅ Cumple.
  - El verificador dio "cumple con observaciones": 22 de 22 CA con código y e2e. CA-3.1, CA-3.2 y CA-6.4 quedaron parciales por R1 (acceso del contratista responsable o autor).
  - R1–R7 se corrigieron en T016. R8 se aceptó y quedó documentado en el plan §12.

## Criterios de aceptación
| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| CA-1.1 | ✅ | Alta por perfil; `reglas.tiposPermitidos`; el cliente abre por `/reclamos`. e2e `incidencias-alta` |
| CA-1.2 | ✅ | Campos obligatorios; de 1 a 10 fotos sin EXIF; contactos externos. e2e `incidencias-alta` |
| CA-1.3 | ✅ | Contratista sobre su tarea. Unit `reglas` y e2e |
| CA-1.4 | ✅ | Nace Abierta, con alta idempotente. e2e |
| CA-1.5 | ✅ | El reclamo entra Media y la Arquitecta ajusta la criticidad. e2e |
| CA-1.6 | ✅ | `obraAdmiteApertura` (los siete estados). Unit y e2e |
| CA-2.1 | ✅ | La Crítica va por email a la Arquitecta, incluso a las 3 AM, con suspender en un paso (`?suspender=1`). e2e `incidencias-avisos` y Playwright |
| CA-2.2 | ✅ | La Alta va por email, sin autoaviso. e2e |
| CA-2.3 | ✅ | Media y Baja van a la bandeja y al contador del tablero. e2e |
| CA-3.1 | ✅ | Asignar y reasignar; el contratista responsable accede aunque su tarea siga Asignada (T016 R1). e2e `incidencias-gestion` y `incidencias-visibilidad` |
| CA-3.2 | ✅ | Resolver con foto y comentario (T016 R1). e2e |
| CA-3.3 | ✅ | Cerrar y reabrir; versión optimista. Unit `estados` y e2e |
| CA-4.1 | ✅ | Abrir bloquea la tarea en la misma transacción. e2e `incidencias-bloqueo` |
| CA-4.2 | ✅ | Resolver desbloquea y la tarea vuelve a En curso; sin autoaviso (T016 R2); no falla por el estado de la obra (T016 R4). e2e y Playwright |
| CA-4.3 | ✅ | Reabrir vuelve a bloquear la tarea, o da 409 si ya no está en curso. e2e |
| CA-4.4 | ✅ | SQL de la migración: los bloqueos manuales abiertos pasan a incidencias En gestión. e2e `incidencias-migracion` |
| CA-5.1 | ✅ | Adicional OBRA en BORRADOR, idempotente. e2e `incidencias-adicional` |
| CA-6.1 | ✅ | `visible_cliente` arranca en false. e2e `incidencias-visibilidad` |
| CA-6.2 | ✅ | La Arquitecta marca visible y el cliente ve la vista reducida. e2e y Playwright |
| CA-6.3 | ✅ | Los reclamos son de todo el lado del cliente (`de_cliente`). e2e |
| CA-6.4 | ✅ | El contratista ve lo que abrió y lo asignado, también con la tarea reasignada (T016 R1); Administración solo lo asignado. e2e |
| CA-6.5 | ✅ | Vista del cliente sin responsable, tarea, criticidad ni comentarios internos (recorrido profundo de claves). e2e y Playwright |

## Reglas, RNF y constitución
- **Reglas 1–6:** se cumplen.
  - Foto obligatoria, salvo en la migración.
  - El bloqueo reutiliza `tareas.bloqueada` y `tareas.desbloqueada` con el recálculo.
  - El cliente queda fuera de `/incidencias` por la restricción dura.
  - No hay bloqueo manual: las rutas dan 404 y no queda código muerto.
  - Avisos solo por email.
- **Visibilidad (II):** proyecciones por rol en `vistas.ts`. La excepción acotada es N-079: Administración ve las fotos de sus asignadas.
- **Auditoría (IV):** cada acción queda auditada con IP, y la migración lo hace por SQL. Historial en `eventos_incidencia`.
- **Concurrencia:** FOR UPDATE más versión; el alta toma la obra con FOR SHARE. Las altas y el adicional son idempotentes.
- **N-031:** el consumidor `incidencias-avisos` nunca lanza errores. Los avisos van al responsable del evento (T016 R3).
- **API primero (V):** openapi regenerado; las rutas borradas no figuran. Los e2e de `openapi` y `contrato` pasan.

## Tests
- **Backend unit:** 1499/1499.
- **Backend e2e:**
  - suite completa antes de T016: 1395/1396, y la falla era un ENOBUFS de Windows (el archivo solo da 13/13);
  - después de T016: incidencias, tareas, openapi y contrato 165/165, y suite completa **1404/1404** (158 archivos).
- **Web unit:** 437/437; build sin errores.
- **Playwright** `incidencias.spec.ts` (celular): 2/2 seguidas antes de T016 y 1/1 después.

## Observaciones que quedan (enmienda de la spec)
- No se puede descartar un reclamo infundado o duplicado; tampoco hay comentarios sin cambio de estado (posible con la 016).
- La franja de silencio llega con la 018; los reclamos en garantía, con la 019.
- No se puede generar un segundo adicional si el primero se rechaza.
- Si la Arquitecta abre un bloqueo sobre la tarea de un contratista, el contratista no recibe aviso.
- **R4:** con la obra Finalizada o En garantía, resolver cierra el bloqueo pero la tarea queda Bloqueada sin forma de destrabarla a mano.
- **R8:** en la migración, el responsable puede ser una Arquitecta inactiva.
