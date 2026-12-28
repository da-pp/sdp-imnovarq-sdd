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

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): catálogo solo por ofrecimiento |
| 2026-12-27 | Clarificación con el usuario: opciones fuera del catálogo, cobro de la venta, lista única, diseñador y visitas (reglas 3-6; CA-2.4, 2.5, 4.2, 5.1, 5.1b, 6.1) |
| 2026-12-27 | Spec aprobada por el usuario |
