# Spec 013: Selección de terminaciones y catálogo del estudio

- **Estado:** En revisión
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
| Cliente | Opciones, catálogo (precio de venta), elige, comenta, paga |
| Administración | Ventas para cobro y reporte |
| Diseñador | Selecciones elegidas (lectura) **(propuesta)** |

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

<!-- Grupo A: Opciones por ítem -->
### RF-1: Cargar opciones (Arquitecta)

**Criterios de aceptación**
- **CA-1.1** Para un ítem o ambiente creo una selección (por ejemplo, "Grifería baño principal") con fecha límite y de 2 a 4 opciones, cada una con foto, link, precio, medidas y notas; marco la recomendada.
- **CA-1.2** Se notifica al cliente.

### RF-2: Elegir (Cliente)

**Criterios de aceptación**
- **CA-2.1** Veo las opciones como un muestrario (fichas) y elijo una o comento.
- **CA-2.2** Se recuerda antes de la fecha límite; si vence sin respuesta, se avisa a la arquitecta.
- **CA-2.3** Mi elección pasa a la lista de compras de la obra.

<!-- Grupo B: Catálogo del estudio (reventa) -->
### RF-3: Gestionar el catálogo (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Productos con fotos, medidas, precio de venta, costo (oculto), proveedor, categoría (baño, cocina, iluminación, accesorios, revestimientos) y estado.
- **CA-3.2** Veo el margen de cada producto; el cliente nunca ve costo ni margen.

### RF-4: Ofrecer y vender

**Criterios de aceptación**
- **CA-4.1** Ofrezco productos del catálogo como opciones de una selección; el cliente ve solo lo que le ofrezco, no navega el catálogo completo.
- **CA-4.2** Cuando el cliente elige un producto del catálogo, se genera una venta del estudio: el cliente paga al estudio (circuito de spec 004) y recibe recibo.
- **CA-4.3** La venta se registra con costo, precio y margen para el reporte del contador.

<!-- Grupo C: Visita de compras -->
### RF-5: Agendar visita

**Criterios de aceptación**
- **CA-5.1** Agendo una visita (fecha, lugar, lista a comprar) que aparece en mi agenda y la del cliente.
- **CA-5.2** Las compras resultantes se cargan como compra directa del cliente o en la cuenta corriente (spec 012).

<!-- Grupo D: Lista de compras -->
### RF-6: Lista de compras de la obra

**Criterios de aceptación**
- **CA-6.1** Consolida elecciones, ventas del catálogo, pedidos de materiales aprobados y compras directas, con estado (por comprar, comprado, entregado).

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 003, 004, 005
- **La usan:** 009 (lista de compras), 020

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Seleccion | obra, ítem o ambiente, título, fecha límite, estado, opción elegida |
| OpcionSeleccion | selección, foto, link, precio, medidas, recomendada, producto del catálogo (opcional) |
| ProductoCatalogo | id, nombre, categoría, fotos, medidas, precio, costo, proveedor, estado |
| Venta | obra, cliente, productos, total, costo, margen, estado de cobro |
| VisitaCompras | obra, fecha, lugar, lista |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿El cliente navega el catálogo? → **No**, solo ve lo que le ofrece la arquitecta (CA-4.1).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): catálogo solo por ofrecimiento |
