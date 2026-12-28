# Spec 009: Materiales y entregas

- **Estado:** Aprobado (27/12/2026, tras la clarificación con el usuario)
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
| Arquitecta | Aprueba, compra, agenda, ve todo; recibe en nombre de cualquiera; habilita "Puede iniciar igual" |
| Administración | Lectura de compras (para egresos) |
| Cliente | Sus compras directas y entregas donde él recibe |
| Diseñador, Sis | — |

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
2. Ninguna tarea inicia antes de recibir sus materiales: todos sus pedidos aprobados deben estar `Entregado` (los rechazados no cuentan). Una tarea aceptada con "No necesito materiales" no exige entrega.
3. Estados según `.sdd/base/estados.md`.
4. Los pedidos que el contratista cargó al aceptar con la spec 007 son pedidos de esta spec: quedan `Pedido` y aparecen como pendientes de la Arquitecta. No hay dos registros de pedidos.
5. Montos en decimal exacto con moneda (ARS o USD); ARS y USD nunca se suman.
6. Hasta la spec 018, los avisos de este módulo van solo por email, como en la 007.

### RF-1: Pedir materiales (Contratista)

**Criterios de aceptación**
- **CA-1.1** Al aceptar una tarea (o después, mientras no esté aprobada) cargo pedidos: material (texto libre, con sugerencias tomadas de los ítems de la tarea o, en un encargo, de su partida), cantidad, unidad, fecha en que lo necesito y nota.
- **CA-1.2** El pedido queda `Pedido` y se notifica a la arquitecta (por email hasta la 018, regla 6).
- **CA-1.3** Veo el estado de mis pedidos.
- **CA-1.4** Dado un pedido de texto libre cargado con la 007 antes de esta spec, cuando la 009 entra en vigor, entonces queda `Pedido`, sin unidad ni nota, y aparece en los pendientes de la Arquitecta como cualquier otro (regla 4).

### RF-2: Aprobar o rechazar (Arquitecta)

**Criterios de aceptación**
- **CA-2.1** Veo los pedidos por obra en mi panel de pendientes; puedo editar cantidades, aprobar o rechazar con motivo.
- **CA-2.2** Al aprobar, el pedido pasa a la lista de compras de la obra.

### RF-3: Registrar la compra (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Marco `Comprado` cargando proveedor, monto, moneda (ARS o USD), quién paga (estudio / cuenta del cliente), ticket o factura, fecha y franja de entrega, y quién recibe (contratista, encargado, cliente).
- **CA-3.2** Se crea la entrega `En tránsito` y se notifica al contratista.
- **CA-3.3** Puedo agrupar varios pedidos en una misma compra, siempre que sean de la misma obra.
- **CA-3.4** Dado que la compra la paga el cliente, cuando la registro, entonces el sistema deja constancia de que debe cargarse a la cuenta del cliente; el cargo lo hace la spec 012 cuando exista. Hasta entonces, la 009 no calcula saldos del cliente. Con la 012, si el monto supera su umbral, la compra no se registra sin la aprobación previa del cliente (012 CA-2.4).
- **CA-3.5** Administración ve las compras (proveedor, monto, moneda, quién paga, comprobante) en solo lectura; no las edita.
- **CA-3.6** El ticket o la factura se suben como las fotos de la 007: comprimidos si son imagen y con una subida que se retoma si se corta la conexión.

### RF-4: Recibir la entrega

**Criterios de aceptación**
- **CA-4.1** Quien recibe (el contratista, o la arquitecta en nombre de cualquiera) marca `Recibido` con foto, o `Con faltantes` indicando qué faltó o llegó mal. La foto se sube igual que las evidencias de la 007 (comprimida, con subida que se retoma) y su ubicación no se guarda en los registros del sistema.
- **CA-4.2** Al recibir, los pedidos asociados pasan a `Entregado`. Cuando todos los pedidos aprobados de la tarea están `Entregado`, la tarea queda habilitada para iniciar (regla 2).
- **CA-4.3** Con faltantes se genera una reposición o devolución vinculada.
- **CA-4.4** Dada una entrega `Con faltantes`, entonces la tarea sigue sin poder iniciar hasta que la reposición se reciba, salvo que la Arquitecta marque "Puede iniciar igual" con un motivo obligatorio; esa decisión queda en la auditoría.
- **CA-4.5** Dado un pedido `Rechazado`, entonces no cuenta para habilitar la tarea.

### RF-5: Atrasos de entrega

**Criterios de aceptación**
- **CA-5.1** Dado que cambio la fecha de entrega a una posterior a la fecha de necesidad, entonces la tarea no puede empezar antes del día de obra siguiente a la entrega (ese día se descarga, al otro se trabaja); el cronograma (006) recalcula y arrastra a sus dependientes.
- **CA-5.2** La tarea no cambia de estado por el atraso. Los contratistas afectados reciben el aviso de cambio de fechas de la 007 (CA-2.5) y el cliente, el de la 006 si cambia la fecha de fin.

### RF-6: Agenda de entregas

**Criterios de aceptación**
- **CA-6.1** La arquitecta ve todas las entregas por día en su calendario semanal, junto con sus citas (002) y sus obras (006).
- **CA-6.2** Las entregas pueden vincularse a contactos externos de la 002 asociados a la obra o al cliente (encargado, administración del edificio); el proveedor puede cargarse como texto libre.
- **CA-6.3** La franja de entrega se elige entre los horarios de carga y descarga de la ficha técnica (005). Dado que elijo una franja fuera de ellos, entonces el sistema muestra una advertencia visible y me pide un motivo para guardar; el motivo queda en la entrega.

### RF-7: Compras directas del cliente

**Criterios de aceptación**
- **CA-7.1** El cliente registra lo que compró él (dónde, factura, fecha y franja de entrega) para que la arquitecta sepa qué llega y cuándo; genera una entrega en la agenda, que se recibe igual que las demás (RF-4).
- **CA-7.2** La 009 no registra el gasto ni el monto de la compra directa: eso es de la spec 012.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- El cargo de compras a la cuenta del cliente y el gasto de las compras directas (spec 012).

## 9. Dependencias y supuestos
- **Depende de:** 002 (contactos externos, agenda), 005 (ficha técnica), 006 (cronograma), 007 (tareas y pedidos ya cargados)
- **La usan:** 006 (cronograma), 007 (habilitación del inicio), 012 (compras pagadas por el cliente y compras directas), 013
- **Supuesto:** hasta la 018, los avisos van por email (regla 6).

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| PedidoMaterial | tarea, contratista, material, cantidad, unidad, fecha de necesidad, nota, estado, motivo de rechazo |
| Compra | obra, proveedor, monto, moneda, paga (estudio / cliente), comprobante, pedidos (de esa obra) |
| Entrega | compra o compra directa, fecha, franja, motivo si está fuera del reglamento, quién recibe, contacto externo, estado, foto, faltantes |
| Habilitación manual | tarea, entrega con faltantes, motivo, quién y cuándo ("Puede iniciar igual") |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Catálogo de materiales o texto libre? → **Texto libre con sugerencias** de los materiales de la tarea (CA-1.1).

### Clarificaciones (2026-12-27, con el usuario)
- ¿Qué pasa con los pedidos que ya cargó la 007? → Son pedidos de esta spec: quedan `Pedido` y le llegan a la Arquitecta; un solo registro (regla 4, CA-1.4).
- ¿Cuándo se habilita el inicio? → Con todos los pedidos aprobados `Entregado`; los rechazados no cuentan; una entrega con faltantes bloquea salvo "Puede iniciar igual" con motivo auditado (regla 2, CA-4.2, CA-4.4, CA-4.5).
- Atraso de una entrega → la tarea no empieza antes del día de obra siguiente a la entrega; no cambia de estado; avisos de la 007 y la 006 (CA-5.1, CA-5.2).
- Franjas fuera del reglamento → se permiten con advertencia y motivo (CA-6.3).
- Plata de la compra → monto, moneda y quién paga; si paga el cliente, el cargo queda para la 012; Administración en lectura; de RF-7 solo la entrega; avisos por email (CA-3.4 a CA-3.6, CA-7.2, regla 6).
- Supuestos confirmados: sugerencias de ítems y partidas (CA-1.1); foto como las evidencias, sin ubicación en registros (CA-4.1); una obra por compra (CA-3.3); la Arquitecta recibe en nombre de cualquiera (CA-4.1); contactos externos de la 002 más proveedor libre (CA-6.2).

### Decisiones del plan (2026-12-27, modo automático delegado por el usuario)
Huecos que encontró el diseño y la opción tomada (detalle en el plan §8 y en DECISIONES.md N-029):
- Un pedido todavía sin revisar (`Pedido`) también bloquea el inicio; solo los `Rechazado` no cuentan (regla 2).
- Los faltantes se marcan por pedido: los completos quedan `Entregado` y los faltantes van a una reposición vinculada que la Arquitecta programa (CA-4.3).
- Una entrega `En tránsito` se puede cancelar con motivo (la Arquitecta, o el cliente en sus compras directas).
- Recibe un contratista, un encargado (contacto externo, lo marca la Arquitecta), el cliente o la Arquitecta; el contratista puede marcar recibidas las entregas de sus tareas. La foto es obligatoria al marcar Recibido.
- El comprobante de la compra es opcional al registrarla y se puede sumar después; monto, moneda y quién paga no se editan.
- Las franjas se validan contra los horarios permitidos de la ficha técnica; sin horarios cargados no se pide motivo.
- Al cancelar la obra, los pedidos sin comprar pasan a `Rechazado` con motivo "Obra cancelada".

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): texto libre con sugerencias |
| 2026-12-27 | Clarificación con el usuario: pedidos de la 007, habilitación del inicio, atrasos, franjas y alcance de la compra (reglas 2, 4-6; CA-1.1, 1.4, 3.1, 3.3-3.6, 4.1, 4.2, 4.4, 4.5, 5.1, 5.2, 6.1-6.3, 7.1, 7.2) |
| 2026-12-27 | Spec aprobada por el usuario |
| 2026-12-27 | Ajuste por la clarificación de la 012: compras que paga el cliente sobre el umbral exigen aprobación previa (CA-3.4) |
| 2026-12-27 | Decisiones del plan sobre huecos (bloqueo por pedidos sin revisar, faltantes por pedido, cancelación de entregas, receptores, comprobante, franjas, obra cancelada) |
