# Máquinas de estado

Toda transición no listada se rechaza en el backend. Cada cambio de estado guarda usuario, fecha y, cuando se indica, motivo. Las marcadas **(propuesta)** no están explícitas en las fuentes y hay que validarlas.

## Obra (MVP §2)
```mermaid
stateDiagram-v2
  [*] --> PendienteDeInicio: Administración valida la seña
  PendienteDeInicio --> EnCurso: Arquitecta inicia
  EnCurso --> Suspendida: Arquitecta (motivo)
  Suspendida --> EnCurso: Arquitecta reanuda
  EnCurso --> Finalizada: Cliente da conformidad al acta
  Finalizada --> EnGarantia: automático
  EnGarantia --> Cerrada: vence la garantía
  PendienteDeInicio --> Cancelada: Arquitecta (motivo)
  EnCurso --> Cancelada: Arquitecta (motivo)
  Suspendida --> Cancelada: Arquitecta (motivo)
```
**Guardas:**
- `PendienteDeInicio → EnCurso`: diseño aprobado por el cliente (cuando aplica) y todas las tareas asignadas y aceptadas. Congela la línea base.
- `EnCurso → Finalizada`: todas las tareas aprobadas, saldo pagado, cuenta corriente liquidada, acta generada.
- `Suspendida` genera nueva línea base al reanudar.
- `Cerrada`: chats y documentos en solo lectura.

## Tarea (MVP §2, §8.2)
```mermaid
stateDiagram-v2
  [*] --> Planificada: la 006 la crea (contratista previsto opcional)
  Planificada --> Asignada: Arquitecta envía la asignación (spec 007)
  Asignada --> Aceptada: Contratista (con pedidos de material o "no necesito")
  Asignada --> Rechazada: Contratista (motivo)
  Rechazada --> Asignada: Arquitecta reasigna
  Asignada --> Asignada: Arquitecta reasigna (otro contratista)
  Aceptada --> Asignada: Arquitecta reasigna (otro contratista)
  EnCurso --> Asignada: Arquitecta reasigna (otro contratista)
  ConCorrecciones --> Asignada: Arquitecta reasigna (otro contratista)
  Aceptada --> EnCurso: Contratista marca inicio
  EnCurso --> Bloqueada: incidencia Bloqueo de tarea (spec 015)
  Bloqueada --> EnCurso: la incidencia de bloqueo queda Resuelta
  EnCurso --> EnRevision: Contratista sube fotos + comentario
  EnRevision --> Aprobada: Arquitecta
  EnRevision --> ConCorrecciones: Arquitecta (comentario)
  ConCorrecciones --> EnRevision: Contratista corrige
  Bloqueada --> Asignada: Arquitecta reasigna (otro contratista)
  EnRevision --> Asignada: Arquitecta reasigna (otro contratista)
  Aprobada --> Pagada: Administración registra pago
  Planificada --> [*]: Arquitecta la elimina (sin asignaciones)
  Planificada --> Cancelada: la obra se cancela
  Asignada --> Cancelada: la obra se cancela
  Aceptada --> Cancelada: la obra se cancela
  EnCurso --> Cancelada: la obra se cancela
  Bloqueada --> Cancelada: la obra se cancela
  EnRevision --> Cancelada: la obra se cancela
  ConCorrecciones --> Cancelada: la obra se cancela
  Rechazada --> Cancelada: la obra se cancela
```
**Guardas:**
- `→ Asignada`: el contratista tiene el legajo completo y ART, seguro de RC y antecedentes vigentes (spec 010), y no viola la regla de turnos.
- Un cambio de fechas o de turno de una tarea `Aceptada` no cambia su estado: se avisa al contratista (spec 007, CA-2.5).
- `Aceptada → EnCurso`: obra `EnCurso` y materiales entregados según la 009: todos los pedidos aprobados `Entregado` (los rechazados no cuentan; sin pedidos por "No necesito materiales" no se exige), o la Arquitecta marcó "Puede iniciar igual" con motivo ante una entrega con faltantes (009 regla 2, CA-4.4).
- `EnCurso → EnRevision`: al menos una foto.
- El cliente nunca ve `Rechazada` ni `ConCorrecciones`.
- `→ Bloqueada`: solo desde `EnCurso`, con la obra `EnCurso`, al abrir o reabrir una incidencia `Bloqueo de tarea`. `Bloqueada → EnCurso` cuando esa incidencia queda `Resuelta`. No hay bloqueo ni desbloqueo manual (015 regla 4). Reasignar o cancelar la tarea cierra el bloqueo; la incidencia sigue su curso.
- Reasignar: desde cualquier estado entre `Asignada` y `ConCorrecciones`, con la obra `PendienteDeInicio`, `EnCurso` o `Suspendida`.
- `Cancelada` es final. Las `Aprobada` y `Pagada` no se cancelan.

## Presupuesto (MVP §2, §14, §16.2; spec 003)
```mermaid
stateDiagram-v2
  [*] --> Borrador
  Borrador --> Enviado: Arquitecta envía link
  Enviado --> Visto: el cliente lo abre
  Enviado --> Aceptado: Cliente acepta términos
  Visto --> Aceptado: Cliente acepta términos
  Enviado --> CambiosSolicitados: Cliente (comentario)
  Visto --> CambiosSolicitados: Cliente (comentario)
  Enviado --> Vencido: pasa la vigencia
  Visto --> Vencido: pasa la vigencia
  Borrador --> Anulado: Arquitecta (motivo)
  Enviado --> Anulado: Arquitecta (motivo)
  Visto --> Anulado: Arquitecta (motivo)
```
**Versiones** (la versión vieja conserva su estado; la nueva nace en `Borrador` y se envía con un link nuevo):
- **Nueva versión** desde `Enviado`, `Visto` o `Cambios solicitados`, una sola por versión (CA-12.3, CA-16.3). Mientras la nueva está en `Borrador`, la anterior sigue abierta y el cliente puede aceptarla; desde que la nueva se envía, el link viejo avisa que hay una versión más nueva y ya no permite aceptar ni pedir cambios.
- **Regenerar a precios actuales** desde `Vencido`, o desde `Aceptado` cuando hay partidas pendientes vencidas: la versión nueva lleva solo esas partidas (CA-17.2, CA-19.2).
- Enviar una versión nueva se rechaza (`VERSION_ANTERIOR_ACEPTADA`) si el cliente aceptó la anterior **después** de crearse la nueva: hay una sola aceptación por número. Si la aceptación es anterior a la nueva versión, es una regeneración desde un `Aceptado` y sí se envía.
- Con una versión nueva ya creada (aunque esté en `Borrador`), la anterior no manda el recordatorio al cliente y, al llegar a su vigencia, pasa a `Vencido` sin avisar a la Arquitecta: ella ya está trabajando en la nueva.

- **Aceptación parcial (encargos):** cada partida tiene su estado `Pendiente` / `Aceptada`. El presupuesto pasa a `Aceptado` con al menos una partida aceptada; las pendientes conservan la vigencia de la versión y el cliente las acepta después desde su portal o desde el link, con sesión (CA-19.1). Pasada esa vigencia, solo se regeneran.
- Un `Aceptado` no se edita ni se anula; cambios posteriores son adicionales.

## Cuota (MVP §4, §14.6, §16.3) (propuesta)
`Programada` → `Habilitada` (llegó la fecha o se cumplió el hito) → `Comprobante subido` → `Pagada` / `Rechazada` (motivo, vuelve a `Habilitada`) · `Vencida` si pasa la fecha sin pago (entra en morosos).

## Comprobante de pago del cliente (MVP §2, §3.4)
`Subido` → `Validado` (se emite recibo) / `Rechazado` (motivo, se notifica al cliente).

## Pedido de material (MVP §2)
`Pedido` → `Aprobado` / `Rechazado` → `Comprado` → `Entregado`.

## Entrega (MVP §15.6)
`En tránsito` → `Recibido` / `Con faltantes` (los pedidos completos quedan `Entregado`; los faltantes van a una entrega de reposición vinculada, con marca de devolución por línea) / `Cancelada` (con motivo: Arquitecta, o el cliente en sus compras directas; spec 009).

## Incidencia (MVP §9)
Nace `Abierta` (con foto, salvo las migradas de bloqueos manuales). `Abierta` → `En gestión` (Arquitecta asigna responsable: contratista con tareas en la obra, Administración o ella misma). `En gestión` → `En gestión` (Arquitecta reasigna). `En gestión` → `Resuelta` (el responsable, con foto y comentario). `Resuelta` → `Cerrada` (Arquitecta). `Resuelta` o `Cerrada` → `En gestión` (Arquitecta reabre, con motivo; conserva el responsable). Se abre solo con la obra `Pendiente de inicio`, `En curso` o `Suspendida`; se gestiona en cualquier estado salvo `Cerrada`. En un `Bloqueo de tarea`, abrir bloquea la tarea (en curso), `Resuelta` la desbloquea y reabrir la vuelve a bloquear (exige la tarea y la obra en curso) (spec 015).

## Observación de diseño (MVP §3.2; spec 008)
`Pendiente` → `En revisión` (Diseñador) → `Corregido` (Diseñador, también directo desde `Pendiente`, o al publicar una versión que dice resolverla) → `Aprobado` (cliente). Desde `Corregido`, el cliente puede devolverla a `Pendiente` con un comentario (CA-4.3). En un marcador **interno** de la Arquitecta, aprobar y devolver los hace la Arquitecta y el cliente no lo ve. Las observaciones abiertas no impiden aprobar el ambiente y quedan como estaban (H7).

## Versión de diseño (MVP §2, §3.2; spec 008)
Cada versión es de **un ambiente** del checklist y hay una sola en curso (`Borrador` o `Por liberar`) por ambiente. El número se asigna al publicar por primera vez.
- v1: `Borrador` → `Por liberar` (Diseñador publica) → `Publicada` (Arquitecta libera, con el checklist del ambiente completo). La Arquitecta puede **devolverla** a `Borrador` con un comentario; sigue siendo v1.
- v2 en adelante: `Borrador` → `Publicada` (sin pasar por la Arquitecta).
- `Publicada` → `Reemplazada` cuando sale otra versión del ambiente; → `Aprobada` cuando el cliente la aprueba, solo si el Diseñador la marcó **lista para aprobar** (marca, no estado).
- Un borrador que nunca se publicó se puede descartar.

## Ambiente de diseño (spec 008, D-010)
`Abierto` → `Aprobado` (cliente, al aprobar una versión). `Abierto` → `Excluido` («Sin diseño», Arquitecta, solo sin versiones) → `Abierto` (volver a incluir). `Aprobado` o `Excluido` → `Abierto` al **reabrir** con un adicional aceptado de la obra (Arquitecta, RF-8). El diseño de la obra queda **cerrado** cuando todos los ambientes están aprobados o excluidos y al menos uno aprobado; eso cumple la condición de inicio de la 005 y cierra el chat de diseño.

## Gasto del cliente (MVP §15.1; spec 012)
- **Solicitud de aprobación de gasto:** `Por aprobar` → `Aprobada` / `Rechazada` (cliente, motivo; final). Una `Aprobada` se usa una sola vez, al cargar el gasto comprado (por la Arquitecta o por la compra de la 009).
- **Gasto del cliente:** `Cargado` (con ticket, o compra de la 009) · sin ticket: `Pendiente de aceptación` → `Aceptado` / `Rechazado` (cliente, motivo; final) · `Cargado` / `Aceptado` → `Pagado` cuando los créditos de la cuenta lo cubren (imputación del más viejo al más nuevo). Cada transición guarda usuario y fecha. Se carga, se decide y se paga solo con la obra Pendiente de inicio, En curso o Suspendida.
- **Movimiento de la cuenta del cliente:** pago o depósito `Subido` → `Validado` (Administración; recibo `REC`) / `Rechazado` (motivo). El pago manual y la devolución nacen `Validado`.

## Gasto de caja chica (MVP §3.4; spec 011)
`Cargado` (con recibo) → `Aprobado` (Arquitecta) / `Rechazado` (Arquitecta, motivo; final, no se reenvía) · `Aprobado` → `Reintegrado` (Administración). Todo gasto cargado descuenta del saldo del fondo, también el rechazado. Cada transición guarda usuario y fecha en el gasto; `Rechazado` exige motivo; `Reintegrado` queda vinculado a su reintegro. Aprobar, rechazar y reintegrar se permiten en cualquier estado de la obra; cargar, solo con la obra Pendiente de inicio, En curso o Suspendida (spec 011, H13).

## Cambio de CBU (MVP §13.4)
`Pendiente de confirmación` → `Confirmado` / `Rechazado` (Administración). Hasta confirmarse, los pagos usan el CBU anterior.

## Cliente (spec 002, RF-1)
```mermaid
stateDiagram-v2
  [*] --> Potencial: la Arquitecta lo carga
  [*] --> Activo: el cliente crea su cuenta sin ficha previa
  Potencial --> Activo: el cliente crea su cuenta y se vincula (CA-1.4)
  Potencial --> Inactivo: Arquitecta (motivo opcional)
  Activo --> Inactivo: Arquitecta (motivo opcional)
  Inactivo --> Potencial: Arquitecta reactiva (sin cuenta)
  Inactivo --> Activo: Arquitecta reactiva (con cuenta)
  Inactivo --> Potencial: se acepta un presupuesto enviado (sin cuenta, spec 003)
  Inactivo --> Activo: se acepta un presupuesto enviado (con cuenta, spec 003)
```
**Guardas:**
- Un cliente con presupuestos u obras no se borra; se inactiva (regla 3).
- Al reactivar, el estado sale de si tiene cuenta vinculada, no lo elige la Arquitecta.
- Aceptar un presupuesto enviado antes de la inactivación reactiva la ficha en la misma transacción (D-023).
- Cada transición queda en la auditoría con antes → después.

## Cita (spec 002, RF-4)
```mermaid
stateDiagram-v2
  [*] --> Agendada: la Arquitecta la crea
  Agendada --> Realizada: Arquitecta
  Agendada --> Cancelada: Arquitecta (motivo)
  Agendada --> Reprogramada: Arquitecta (nueva fecha)
```
**Guardas:**
- Reprogramar crea, en la misma operación, una cita nueva `Agendada` enlazada a la original.
- `Realizada`, `Cancelada` y `Reprogramada` son finales.
- El recordatorio de 24 h solo se envía para una cita `Agendada`.
- Cada transición queda en la auditoría.

## Contacto adicional (spec 002, RF-3; 001/RF-8)
Estado del vínculo entre un contacto y un cliente (no de su cuenta de usuario).
```mermaid
stateDiagram-v2
  [*] --> Activo: la Arquitecta lo agrega a un cliente Activo (CA-3.1, CA-3.4)
  Activo --> Activo: Arquitecta cambia el permiso (CA-3.3)
  Activo --> Revocado: Arquitecta revoca (CA-3.3)
```
**Guardas:**
- `Revocado` es final y lógico: el vínculo no se borra, guarda la fecha y quién lo revocó (Constitución IV). No se le cambia el permiso ni se revoca otra vez (404).
- `Activo → Revocado` cierra todas las sesiones del contacto en la misma transacción; si no se pueden cerrar, no se revoca.
- Solo un vínculo `Activo` da acceso: los `Revocado` no cuentan para el permiso del contacto, el alcance de sus fichas ni la lista de contactos de la ficha.
- Hay a lo sumo un vínculo `Activo` por contacto y cliente; volver a invitar a un contacto revocado crea un vínculo nuevo.
- Cada transición queda en la auditoría (`CONTACTO_ADICIONAL_ALTA`, `CONTACTO_ADICIONAL_PERMISO`, `CONTACTO_ADICIONAL_REVOCADO`).

## Usuario (spec 001, RF-1, RF-6)
```mermaid
stateDiagram-v2
  [*] --> Invitada: Sis da el alta (interno)
  [*] --> Activa: el cliente crea su cuenta (registro o Google)
  Invitada --> Activa: el usuario elige su contraseña con el link (72 h)
  Invitada --> Bloqueada: Sis
  Activa --> Bloqueada: Sis
  Bloqueada --> Activa: Sis desbloquea
  Invitada --> Baja: Sis
  Activa --> Baja: Sis
  Bloqueada --> Baja: Sis
```
**Guardas:**
- `Activa → Bloqueada` y `Activa → Baja`: no se aplican a la única Arquitecta activa (CA-6.4); para reemplazarla se usa "Transferir rol de Arquitecta" (CA-6.5), que en una sola operación pasa a la anterior a `Bloqueada` o `Baja` y da el perfil a otro usuario interno `Activa`.
- `→ Baja` de un Contratista: sin tareas abiertas (CA-6.3).
- `→ Bloqueada` y `→ Baja` cierran todas las sesiones (CA-6.1). `Baja` es final y lógica: el historial se conserva (CA-6.2).
- El bloqueo temporal por intentos fallidos (CA-3.2) no es un estado: dura 15 minutos y no cambia `estado`.
- Cada transición queda en la auditoría con antes → después.

## Solicitud de soporte (spec 001, RF-11)
```mermaid
stateDiagram-v2
  [*] --> Pendiente: Sis pide acceso (motivo)
  Pendiente --> Aceptada: el usuario acepta
  Pendiente --> Rechazada: el usuario rechaza
  Pendiente --> Rechazada: automático, el usuario observado o el Sis dejan de estar Activa
  Aceptada --> Expirada: automático, a los 60 min de aceptada
  Aceptada --> Expirada: anticipada, el usuario observado o el Sis dejan de estar Activa, o el usuario observado cambia de perfil
```
**Guardas:**
- Solo se pide sobre un usuario `Activa`. Solo el destinatario acepta o rechaza, y solo desde `Pendiente`.
- Con `Aceptada` y dentro del plazo, Sis obtiene un token de solo lectura; para seguir después de `Expirada` hace falta una solicitud nueva (CA-11.2).
- La expiración anticipada ocurre en la misma operación que bloquea o da de baja la cuenta, o que transfiere el rol de Arquitecta (a la saliente y a la nueva, porque su consentimiento se dio con otro perfil). Fija `fin` en ese momento y queda una vez en la auditoría (`SOPORTE_EXPIRADA` con el motivo). Una solicitud cuyo plazo ya pasó solo se marca `Expirada`, sin cambiar `fin` ni auditar.
- El rechazo automático de las `Pendiente` ocurre en la misma operación que bloquea o da de baja la cuenta y queda en la auditoría (`SOPORTE_RECHAZADA` con el motivo). Las `Pendiente` sobre la nueva Arquitecta siguen pendientes tras la transferencia: el consentimiento se daría ya con el perfil nuevo.
- Cada transición queda en la auditoría: `SOPORTE_SOLICITADA`, `SOPORTE_ACEPTADA`, `SOPORTE_RECHAZADA` (manual o automática), `SOPORTE_EXPIRADA` (solo la anticipada).
- `Rechazada` y `Expirada` son finales.

## Credencial QR (spec 010)
`[*] → Activa → Revocada`. Revoca Administración, la baja del titular o del ayudante, o la reemisión. Revocada es final.

## Ayudante (spec 010)
`Activo → Baja`. La da Administración. Es final y revoca la credencial del ayudante.

El pago a un contratista no tiene estados y no se modifica.

## Terminaciones y catálogo del estudio (spec 013)
- **Selección de terminaciones (spec 013):** `Abierta` → `Elegida` (cliente o contacto Completo; también vencida) / `Cancelada` (Arquitecta, motivo; final). `Elegida` → `Abierta` al **reabrir** (Arquitecta, motivo; solo con la compra Por comprar y la venta sin pagos; anula la venta). Cada transición queda en el historial.
- **Compra de la elección (spec 013):** `Por comprar` → `Comprado` → `Entregado` (Arquitecta, con la vía: estudio, cuenta del cliente, compra directa o catálogo). Solo hacia adelante.
- **Venta del catálogo (spec 013):** `Por cobrar` → `Cobrada` (al validarse su pago) / `Anulada` (al reabrir la selección, sin pagos).
- **Pago de una venta (spec 013):** `Subido` → `Validado` (Administración; recibo `REC`) / `Rechazado` (motivo). Hay un solo pago vivo por venta. El pago manual nace `Validado`.
- **Visita de compras (spec 013):** `Agendada` → `Cancelada` (Arquitecta, motivo). Modificarla la mantiene `Agendada` y rearma el recordatorio.

## Encargos a terceros (spec 014)
- **Encargo a terceros (spec 014):** nace `En fabricación` al validarse el anticipo (fecha estimada calculada). `En fabricación` → `En fabricación` al **reprogramar** la entrega (Arquitecta o Administración, motivo; queda en el historial con fecha anterior y nueva). `En fabricación` → `Entregado` (Arquitecta o Administración; fecha de recepción ≤ hoy). Solo se reprograma con la obra Pendiente de inicio, En curso o Suspendida. Con la obra Cancelada no se recibe.
- **Pago al proveedor (spec 014):** `Registrado` → `Anulado` (Administración, motivo). No se borra.
- **Proveedor (spec 014):** `Activo` ↔ `Inactivo` (Arquitecta o Administración). Se borra solo si nunca se usó.
