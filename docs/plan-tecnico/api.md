# Plan técnico — Convenciones de la API

**Estado:** borrador · El contrato completo se genera desde el código (`openapi.json`) y se versiona en el repo del backend.

## Convenciones
- Base: `/api/v1`. JSON en `camelCase`. Fechas ISO 8601 con zona; fechas sin hora como `YYYY-MM-DD`.
- Recursos en plural y en español, alineados con el glosario: `/obras`, `/obras/{id}/tareas`, `/presupuestos/{id}/versiones`.
- **Transiciones de estado como acciones explícitas**, no como PATCH del campo estado: `POST /tareas/{id}/aceptar`, `POST /tareas/{id}/aprobar`, `POST /presupuestos/{id}/enviar`, `POST /comprobantes/{id}/validar`. Cada una valida la guarda y registra el historial.
- Montos como objeto `{ "monto": "125000.00", "moneda": "ARS" }` (string decimal).
- Paginación por cursor: `?cursor=&limit=`. Filtros por query string.
- Errores con formato RFC 9457 (`application/problem+json`) y códigos de negocio estables (por ejemplo, `TAREA_SIN_FOTOS`, `CONTRATISTA_ART_VENCIDA`, `CONFLICTO_TURNO`).
- Idempotencia de las altas: la app genera el `id` (UUID) del recurso y lo manda en el cuerpo del POST. Repetir con el mismo `id` y el mismo cuerpo devuelve el recurso existente (200); con otro cuerpo, `409 ID_EN_USO`. La clave primaria garantiza un solo registro aun con pedidos simultáneos (decidido en la spec 002, T033; habilita el modo sin conexión). Los POST que no crean un recurso propio, como el registro de pagos, podrán usar `Idempotency-Key` cuando su spec lo pida.
- Las respuestas ya vienen filtradas por perfil; el front nunca oculta campos sensibles por su cuenta.

## Endpoints públicos (sin sesión)
- `GET /publico/presupuestos/{token}` y acciones `aceptar` / `pedir-cambios`.
- `GET /publico/credenciales/{token}` (verificación QR).
- Invitaciones y recuperación de contraseña.

## Tiempo real
- Canal WebSocket autenticado: eventos `mensaje.nuevo`, `notificacion.nueva`, `pendiente.actualizado`.
