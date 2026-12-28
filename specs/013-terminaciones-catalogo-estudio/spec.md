# Spec 013: Selección de terminaciones y catálogo del estudio

- **Estado:** Aprobado (27/12/2026, tras la clarificación con el usuario)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `013-terminaciones-catalogo-estudio`

## 1. Resumen
Que el cliente elija terminaciones con fecha límite por tres vías (opciones por ítem, catálogo del estudio, visita de compras), alimentando la lista de compras de la obra. El catálogo se modela como módulo independiente para evolucionar a e-commerce.

## 2. Contexto y motivación
- **Fuentes:** MVP §15.2, §21.2 (muestrario); decisión D-003 (entra completa en el MVP) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Todo, con margen |
| Cliente | Opciones, catálogo (precio de venta), elige, comenta, paga, ve sus visitas de compras. El contacto `Completo` puede elegir y pagar; el `Solo lectura`, solo mirar |
| Administración | Ventas para cobro y reporte |
| Diseñador | Selecciones de sus obras y la opción elegida, en lectura y **sin precios** |
| Contratista, Sis | — |

## 4. Historias de usuario
- **HU-1:** Cargar opciones (Arquitecta) (→ RF-1)
- **HU-2:** Elegir (Cliente) (→ RF-2)
- **HU-3:** Gestionar el catálogo (Arquitecta) (→ RF-3)
- **HU-4:** Ofrecer y vender (→ RF-4)
- **HU-5:** Agendar visita (→ RF-5)
- **HU-6:** Lista de compras de la obra (→ RF-6)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. El cliente nunca ve costo ni margen de productos del catálogo.
2. El catálogo y las ventas son un módulo independiente (preparado para e-commerce con clientes sin obra, carrito y stock en el futuro).
3. El precio de una opción que no es del catálogo es **orientativo**: elegirla no cambia el presupuesto ni genera un cobro. Solo los productos del catálogo generan una venta del estudio.
4. La venta del catálogo es en pesos, se cobra aparte (no es una cuota del plan ni un gasto de la 012) y no lleva control de stock.
5. La lista de compras de la obra es una sola: la crea la 009 con los pedidos de material aprobados y esta spec le suma elecciones, ventas del catálogo y compras directas.
6. Hasta la spec 018, los avisos de este módulo van solo por email.

<!-- Grupo A: Opciones por ítem -->
### RF-1: Cargar opciones (Arquitecta)

**Criterios de aceptación**
- **CA-1.1** Para un ítem o ambiente creo una selección (por ejemplo, "Grifería baño principal") con fecha límite y de 2 a 4 opciones, cada una con foto, link, precio, medidas y notas; marco la recomendada.
- **CA-1.2** Se notifica al cliente.

### RF-2: Elegir (Cliente)

**Criterios de aceptación**
- **CA-2.1** Veo las opciones como un muestrario (fichas) y elijo una o comento.
- **CA-2.2** Se recuerda antes de la fecha límite; si vence sin respuesta, se avisa a la arquitecta.
- **CA-2.3** Mi elección pasa a la lista de compras de la obra (regla 5).
- **CA-2.4** Dada una opción que no es del catálogo, cuando la elijo, entonces se compra por las vías existentes (compra de la 009, gasto del cliente de la 012 o compra directa) y su precio no cambia el presupuesto (regla 3).
- **CA-2.5** El Diseñador de la obra ve la selección y la opción elegida, sin precios.

<!-- Grupo B: Catálogo del estudio (reventa) -->
### RF-3: Gestionar el catálogo (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Productos con fotos, medidas, precio de venta, costo (oculto), proveedor, categoría (baño, cocina, iluminación, accesorios, revestimientos) y estado.
- **CA-3.2** Veo el margen de cada producto; el cliente nunca ve costo ni margen.

### RF-4: Ofrecer y vender

**Criterios de aceptación**
- **CA-4.1** Ofrezco productos del catálogo como opciones de una selección; el cliente ve solo lo que le ofrezco, no navega el catálogo completo.
- **CA-4.2** Cuando el cliente elige un producto del catálogo, se genera una venta del estudio con un cobro propio en pesos: el cliente paga al estudio con el circuito de comprobante, validación y recibo de la 004, y recibe el recibo. No toca el plan de cuotas ni la cuenta del cliente (regla 4).
- **CA-4.3** La venta se registra con costo, precio y margen para el reporte del contador.

<!-- Grupo C: Visita de compras -->
### RF-5: Agendar visita

**Criterios de aceptación**
- **CA-5.1** Agendo una visita (fecha, lugar, lista a comprar), que aparece en mi agenda y, si lo conecté, en mi Google Calendar (002 CA-4.6).
- **CA-5.1b** El cliente ve la visita en su portal, en la obra, y recibe un email con la fecha, el lugar y la lista, más un recordatorio 24 h antes, como las citas de la 002.
- **CA-5.2** Las compras resultantes se cargan como compra directa del cliente o en la cuenta corriente (spec 012).

<!-- Grupo D: Lista de compras -->
### RF-6: Lista de compras de la obra

**Criterios de aceptación**
- **CA-6.1** Consolida elecciones, ventas del catálogo, pedidos de materiales aprobados (009) y compras directas, con estado (por comprar, comprado, entregado), en la misma lista de la 009 (regla 5).

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- Stock, carrito, ventas a clientes sin obra y ventas en USD.

## 9. Dependencias y supuestos
- **Depende de:** 002 (agenda, recordatorios), 003, 004 (circuito de cobro), 005, 009 (lista de compras), 012
- **La usan:** 009 (lista de compras), 020

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Seleccion | obra, ítem o ambiente, título, fecha límite, estado, opción elegida |
| OpcionSeleccion | selección, foto, link, precio orientativo, medidas, recomendada, producto del catálogo (opcional) |
| ProductoCatalogo | id, nombre, categoría, fotos, medidas, precio, costo, proveedor, estado |
| Venta | obra, cliente, productos, total (ARS), costo, margen, estado de cobro |
| VisitaCompras | obra, fecha, lugar, lista |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿El cliente navega el catálogo? → **No**, solo ve lo que le ofrece la arquitecta (CA-4.1).

### Clarificaciones (2026-12-27, con el usuario)
- Opción que no es del catálogo → precio orientativo; se compra por las vías existentes (regla 3, CA-2.4).
- Cobro de la venta → cobro propio en pesos con el circuito de la 004, sin stock (regla 4, CA-4.2).
- Lista de compras → una sola, compartida con la 009 (regla 5, CA-6.1).
- Diseñador → ve selecciones y elección, sin precios (CA-2.5).
- Visita de compras → en el portal del cliente, con email y recordatorio 24 h antes (CA-5.1b).

## 11. Decisiones del plan (28/12/2026, delegadas)
Huecos que resolvió el plan (ver plan §8 y DECISIONES N-057 a N-064):
- **H1.** "Ítem o ambiente" es un texto libre (`ubicacion`, hasta 120 caracteres), con sugerencias de los ambientes del diseño en la web. No se enlaza a ítems del presupuesto: el Diseñador ve selecciones y no puede ver el presupuesto.
- **H2.** Cada opción lleva un título. La opción libre necesita foto o link; precio orientativo, medidas y notas son opcionales. Puede no haber recomendada, pero nunca más de una.
- **H3.** Una vez creada, la selección no cambia sus opciones. Solo se prorroga la fecha límite o se cancela con motivo y se crea otra. Así lo que vio el cliente no se mueve.
- **H4.** El cliente puede elegir mientras la selección esté Abierta, aunque haya vencido. Al vencer se avisa a la Arquitecta, que decide si prorroga o cancela.
- **H5.** La elección es final para el cliente. La Arquitecta la reabre con motivo solo si la compra sigue Por comprar y la venta del catálogo no tiene pagos subidos ni validados. Reabrir anula la venta.
- **H6.** La opción del catálogo lleva cantidad y congela el precio unitario al ofrecerla. La venta toma ese precio y el costo del producto al momento de elegir. Un producto inactivado después de ofrecerlo igual se puede elegir.
- **H7.** La venta se cobra con un pago único por el total y hay un solo pago vivo por vez (como D-008). Administración registra pagos en efectivo con recibo firmado. Recibo `REC` con la serie compartida.
- **H8.** La lista consolidada la ve la Arquitecta (incluye pedidos de contratistas, que la 009 solo muestra a ella). El cliente ve el estado de compra en cada elección. Administración ve las ventas.
- **H9.** La Arquitecta marca el estado de compra de la elección, con la vía de CA-2.4. No se crea una compra de la 009 ni un gasto de la 012 automáticamente: se cargan por sus flujos.
- **H10.** Los avisos al cliente van al titular; los de pago, también a quien lo subió (como la 012, H10).
- **H11.** Crear selecciones, elegir, pagar y agendar visitas solo con la obra Pendiente de inicio, En curso o Suspendida. Validar y rechazar pagos se permiten en cualquier estado. Marcar compra, en cualquier estado salvo Cancelada.
- **H12.** El recordatorio sale N días antes de la fecha límite (por defecto 2, regla de la 020), una vez. La vencida se avisa una vez. Prorrogar rearma los dos.
- **H13.** La visita de compras es una entidad propia (Agendada o Cancelada; las pasadas se muestran como realizadas).
- **H14.** El Diseñador no ve comentarios, links de compra, ventas ni visitas: solo la selección y la opción elegida (CA-2.5).
- **H15.** Administración no ve selecciones ni productos: solo ventas y sus cobros, aunque la matriz le dé lectura del recurso.
- **H16.** Los comentarios son inmutables. Los escriben la Arquitecta y el titular o un contacto Completo. Cada comentario avisa por email a la otra parte.
- **H17.** Hasta 8 fotos por producto, en la carpeta `catalogo-estudio`. Quitar una foto borra el vínculo, no el archivo.
- **H18.** Una obra cancelada con una venta Por cobrar o cobrada: la venta no entra en la liquidación de la 005. Queda como hueco (§14).
- **H19.** No hay pestaña nueva: hay páginas `/obras/[id]/terminaciones` y `/mi-obra/terminaciones` con enlaces, como H15 de la 012.
- **Sin resolver:** una venta en una obra cancelada no entra en la liquidación; los recibos de venta no se anulan; la Arquitecta no elige en nombre del cliente; no hay una vista global de pendientes. Quedan para una enmienda.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): catálogo solo por ofrecimiento |
| 2026-12-27 | Clarificación con el usuario: opciones fuera del catálogo, cobro de la venta, lista única, diseñador y visitas (reglas 3-6; CA-2.4, 2.5, 4.2, 5.1, 5.1b, 6.1) |
| 2026-12-27 | Spec aprobada por el usuario |
| 2026-12-28 | Decisiones del plan (§11), delegadas en modo automático | Claude |
