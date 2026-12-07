# Spec 014: Encargos a terceros

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `014-encargos-a-terceros`

## 1. Resumen
Gestionar muebles, mesada, mampara, ventanas y similares como adicionales vinculados a la obra, con proveedor, moneda y plan de pagos propios.

## 2. Contexto y motivación
- **Fuentes:** MVP §15.4, §16.1–16.3, §11.2 (carpeta Encargos) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Todo, con costo y margen |
| Cliente | Partidas, precio, plan, pagado y saldo; acepta |
| Administración | Cobros, hitos, pagos a proveedor |
| Diseñador | Planos y especificaciones, sin montos |
| Contratista | Planos del encargo que instala |

## 4. Historias de usuario
- **HU-1:** Crear un encargo (→ RF-1)
- **HU-2:** Aceptación y cobro (→ RF-2)
- **HU-3:** Hitos de fabricación y entrega (→ RF-3)
- **HU-4:** Planos del encargo (→ RF-4)
- **HU-5:** Pagos al proveedor (→ RF-5)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Un encargo es siempre un adicional vinculado a una obra.
2. Moneda propia; saldos en su moneda.
3. Visibilidad de montos según `.sdd/base/permisos.md`.

### RF-1: Crear un encargo

**Criterios de aceptación**
- **CA-1.1** Desde la obra creo un presupuesto de tipo Encargo (spec 003) con proveedor, moneda (ARS o USD), partidas, plan propio (por ejemplo, 70/30, 50/50), plazo de entrega (fijo o relativo al anticipo) y adicionales propios (por ejemplo, módulo de heladera).
- **CA-1.2** Registro el costo del proveedor (oculto para el cliente) y el precio al cliente.

### RF-2: Aceptación y cobro

**Criterios de aceptación**
- **CA-2.1** El cliente acepta por partida (003/RF-15); el plan se aplica sobre lo aceptado.
- **CA-2.2** Al validarse el anticipo, se calcula la fecha estimada de entrega y se lleva al cronograma.
- **CA-2.3** El cliente ve lo pagado y el saldo en la moneda del encargo.

### RF-3: Hitos de fabricación y entrega

**Criterios de aceptación**
- **CA-3.1** Administración marca hitos de evento ("fin de fabricación", "contra entrega") y se habilitan las cuotas correspondientes.
- **CA-3.2** La entrega se programa en la agenda (spec 009) y la instalación puede ser una tarea asignada a un contratista.

### RF-4: Planos del encargo

**Criterios de aceptación**
- **CA-4.1** Los planos y especificaciones del encargo se archivan en Encargos a terceros.
- **CA-4.2** El diseñador ve planos y especificaciones sin montos; el contratista que instala ve solo los planos de ese encargo.

### RF-5: Pagos al proveedor

**Criterios de aceptación**
- **CA-5.1** Administración registra los pagos al proveedor del encargo con comprobante, para ver el margen real.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 003 (presupuesto de encargo), 004
- **La usan:** 006, 007, 019

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Encargo | obra, presupuesto (tipo Encargo), proveedor, moneda, plazo, fecha estimada de entrega, estado |
| Proveedor | nombre, CUIT, contacto (contacto externo) |
| PagoProveedor | encargo, monto, moneda, fecha, comprobante |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Pagos a proveedores en el MVP? → **Sí** (RF-5).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): pagos a proveedores en el MVP |
