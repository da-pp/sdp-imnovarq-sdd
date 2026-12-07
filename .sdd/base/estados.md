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
  [*] --> Asignada
  Asignada --> Aceptada: Contratista (con pedidos de material o "no necesito")
  Asignada --> Rechazada: Contratista (motivo)
  Rechazada --> Asignada: Arquitecta reasigna
  Aceptada --> EnCurso: Contratista marca inicio
  EnCurso --> Bloqueada: incidencia de bloqueo
  Bloqueada --> EnCurso: incidencia resuelta
  EnCurso --> EnRevision: Contratista sube fotos + comentario
  EnRevision --> Aprobada: Arquitecta
  EnRevision --> ConCorrecciones: Arquitecta (comentario)
  ConCorrecciones --> EnRevision: Contratista corrige
  Aprobada --> Pagada: Administración registra pago
```
**Guardas:**
- `→ Asignada`: el contratista tiene ART y seguro vigentes y no viola la regla de turnos.
- `Aceptada → EnCurso`: obra `EnCurso`, materiales entregados.
- `EnCurso → EnRevision`: al menos una foto.
- El cliente nunca ve `Rechazada` ni `ConCorrecciones`.

## Presupuesto (MVP §2, §14, §16.2)
```mermaid
stateDiagram-v2
  [*] --> Borrador
  Borrador --> Enviado: Arquitecta envía link
  Enviado --> Visto: el cliente lo abre
  Visto --> Aceptado: Cliente acepta términos
  Visto --> CambiosSolicitados: Cliente (comentario)
  CambiosSolicitados --> Borrador: nueva versión
  Enviado --> Vencido: pasa la vigencia
  Visto --> Vencido: pasa la vigencia
  Vencido --> Borrador: regenerar a precios actuales (nueva versión)
  Borrador --> Anulado: Arquitecta (motivo)
  Enviado --> Anulado: Arquitecta (motivo)
  Visto --> Anulado: Arquitecta (motivo)
```
- **Aceptación parcial (encargos):** cada partida tiene su estado `Pendiente` / `Aceptada`. El presupuesto pasa a `Aceptado` con al menos una partida aceptada; las pendientes conservan vigencia propia **(propuesta)**.
- Un `Aceptado` no se edita; cambios posteriores son adicionales.

## Cuota (MVP §4, §14.6, §16.3) (propuesta)
`Programada` → `Habilitada` (llegó la fecha o se cumplió el hito) → `Comprobante subido` → `Pagada` / `Rechazada` (motivo, vuelve a `Habilitada`) · `Vencida` si pasa la fecha sin pago (entra en morosos).

## Comprobante de pago del cliente (MVP §2, §3.4)
`Subido` → `Validado` (se emite recibo) / `Rechazado` (motivo, se notifica al cliente).

## Pedido de material (MVP §2)
`Pedido` → `Aprobado` / `Rechazado` → `Comprado` → `Entregado`.

## Entrega (MVP §15.6)
`En tránsito` → `Recibido` / `Con faltantes` (genera reposición o devolución).

## Incidencia (MVP §9)
`Abierta` → `En gestión` (Arquitecta asigna responsable) → `Resuelta` (responsable, con foto) → `Cerrada` (Arquitecta). Desde `Resuelta` o `Cerrada` se puede **reabrir** a `En gestión`.

## Observación de diseño (MVP §3.2)
`Pendiente` → `En revisión` → `Corregido` → `Aprobado`.

## Versión de diseño (MVP §2, §3.2) (propuesta)
- v1: `Borrador` → `Por liberar` → `Publicada` (Arquitecta libera) → `Aprobada` (Cliente) / `Reemplazada` (sale otra versión).
- v2 en adelante: `Borrador` → `Publicada` (sin aprobación de la arquitecta) → `Aprobada` / `Reemplazada`.
- `Aprobada` cierra el diseño de la obra.

## Gasto del cliente (MVP §15.1) (propuesta)
`Por aprobar` (supera el umbral, antes de comprar) → `Aprobado` → `Cargado` · sin ticket: `Pendiente de aceptación` → `Aceptado` / `Rechazado` · `Pagado` al saldarse.

## Gasto de caja chica (MVP §3.4) (propuesta)
`Cargado` (con recibo) → `Aprobado` (Arquitecta) / `Rechazado` → `Reintegrado` (Administración).

## Cambio de CBU (MVP §13.4)
`Pendiente de confirmación` → `Confirmado` / `Rechazado` (Administración). Hasta confirmarse, los pagos usan el CBU anterior.
