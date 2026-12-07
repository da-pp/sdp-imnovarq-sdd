# Spec 009: Materiales y entregas

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `009-materiales-entregas`

## 1. Resumen
Que el contratista pida los materiales de su tarea con fecha de necesidad, la arquitecta apruebe y compre, y que cada entrega se programe y registre al recibirse, moviendo el cronograma si se atrasa.

## 2. Contexto y motivación
- **Fuentes:** MVP §1 (compras), §2, §3.1, §3.5, §8.2.3, §15.6 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Contratista | Pide, ve sus pedidos, recibe entregas de su tarea |
| Arquitecta | Aprueba, compra, agenda, ve todo |
| Administración | Lectura de compras (para egresos) |
| Cliente | Sus compras directas y entregas donde él recibe |

## 4. Historias de usuario
- **HU-1:** Pedir materiales (Contratista) (→ RF-1)
- **HU-2:** Aprobar o rechazar (Arquitecta) (→ RF-2)
- **HU-3:** Registrar la compra (Arquitecta) (→ RF-3)
- **HU-4:** Recibir la entrega (→ RF-4)
- **HU-5:** Atrasos de entrega (→ RF-5)
- **HU-6:** Agenda de entregas (→ RF-6)
- **HU-7:** Compras directas del cliente (→ RF-7)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. El contratista pide; la arquitecta aprueba y compra (MVP §1).
2. Ninguna tarea inicia antes de recibir sus materiales.
3. Estados según `.sdd/base/estados.md`.

### RF-1: Pedir materiales (Contratista)

**Criterios de aceptación**
- **CA-1.1** Al aceptar una tarea (o después, mientras no esté aprobada) cargo pedidos: material (texto libre, con sugerencias de los materiales de los ítems de la tarea), cantidad, unidad, fecha en que lo necesito y nota.
- **CA-1.2** El pedido queda `Pedido` y se notifica a la arquitecta (app).
- **CA-1.3** Veo el estado de mis pedidos.

### RF-2: Aprobar o rechazar (Arquitecta)

**Criterios de aceptación**
- **CA-2.1** Veo los pedidos por obra en mi panel de pendientes; puedo editar cantidades, aprobar o rechazar con motivo.
- **CA-2.2** Al aprobar, el pedido pasa a la lista de compras de la obra.

### RF-3: Registrar la compra (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Marco `Comprado` cargando proveedor, monto, quién paga (estudio / cuenta del cliente, spec 012), ticket o factura, fecha y franja de entrega, y quién recibe (contratista, encargado, cliente).
- **CA-3.2** Se crea la entrega `En tránsito` y se notifica al contratista.
- **CA-3.3** Puedo agrupar varios pedidos en una misma compra.

### RF-4: Recibir la entrega

**Criterios de aceptación**
- **CA-4.1** Quien recibe (contratista o arquitecta en su nombre) marca `Recibido` con foto, o `Con faltantes` indicando qué faltó o llegó mal.
- **CA-4.2** Al recibir, los pedidos asociados pasan a `Entregado` y la tarea queda habilitada para iniciar.
- **CA-4.3** Con faltantes se genera una reposición o devolución vinculada.

### RF-5: Atrasos de entrega

**Criterios de aceptación**
- **CA-5.1** Si cambio la fecha de entrega a una posterior a la necesidad, la tarea se mueve y arrastra a sus dependientes (spec 006); se notifica a los afectados.

### RF-6: Agenda de entregas

**Criterios de aceptación**
- **CA-6.1** La arquitecta ve todas las entregas por día en su calendario semanal; las franjas respetan los horarios de carga y descarga del reglamento.
- **CA-6.2** Las entregas pueden vincularse a contactos externos (encargado, proveedor).

### RF-7: Compras directas del cliente

**Criterios de aceptación**
- **CA-7.1** El cliente registra lo que compró él (dónde, factura, fecha de entrega) para que la arquitecta sepa qué llega y cuándo (detalle en spec 012); genera una entrega en la agenda.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 005, 007
- **La usan:** 006 (cronograma), 012, 013

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| PedidoMaterial | tarea, contratista, material, cantidad, unidad, fecha de necesidad, nota, estado, motivo de rechazo |
| Compra | obra, proveedor, monto, moneda, paga (estudio / cliente), comprobante, pedidos |
| Entrega | compra o compra directa, fecha, franja, quién recibe, estado, foto, faltantes |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Catálogo de materiales o texto libre? → **Texto libre con sugerencias** de los materiales de la tarea (CA-1.1).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): texto libre con sugerencias |
