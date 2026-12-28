# Spec 014: Encargos a terceros

- **Estado:** Aprobado (27/12/2026, tras la clarificación con el usuario)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `014-encargos-a-terceros`

## 1. Resumen
Gestionar muebles, mesada, mampara, ventanas y similares como encargos vinculados a una obra, con proveedor, moneda y plan de pagos propios.

## 2. Contexto y motivación
- **Fuentes:** MVP §15.4, §16.1–16.3, §11.2 (carpeta Encargos) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Todo, con costo, margen presupuestado y margen real; lista de proveedores |
| Cliente | Partidas, precio, plan, pagado y saldo; acepta |
| Administración | Cobros, hitos, pagos a proveedor (ve lo pagado y lo cobrado, **sin** costo presupuestado ni margen) |
| Diseñador | Planos y especificaciones, sin montos |
| Contratista | Planos del encargo que instala |
| Sis | — |

## 4. Historias de usuario
- **HU-1:** Crear un encargo (→ RF-1)
- **HU-2:** Aceptación y cobro (→ RF-2)
- **HU-3:** Hitos de fabricación y entrega (→ RF-3)
- **HU-4:** Planos del encargo (→ RF-4)
- **HU-5:** Pagos al proveedor (→ RF-5)
- **HU-6:** Proveedores (→ RF-6)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Un encargo está siempre vinculado a una obra: como **adicional** de una obra existente, o como **presupuesto principal** de tipo Encargo que crea su obra al validarse la seña (003, 004, 005). Esta spec aplica igual a los dos casos.
2. Moneda propia; saldos en su moneda.
3. Visibilidad de montos según `.sdd/base/permisos.md`. El margen (presupuestado y real) solo lo ve la Arquitecta (003 CA-9.2).
4. Los plazos relativos al anticipo se cuentan en días corridos desde la fecha de acreditación, como en la 004 (CA-3.4).

### RF-1: Crear un encargo

**Criterios de aceptación**
- **CA-1.1** Creo un presupuesto de tipo Encargo (spec 003), desde la obra si es un adicional o desde el cliente si es el principal, con proveedor (RF-6), moneda (ARS o USD), partidas, plan propio (por ejemplo, 70/30, 50/50), plazo de entrega (fijo o relativo al anticipo, regla 4) y adicionales propios (por ejemplo, módulo de heladera).
- **CA-1.2** Registro el costo del proveedor (oculto para el cliente y para Administración) y el precio al cliente.

### RF-2: Aceptación y cobro

**Criterios de aceptación**
- **CA-2.1** El cliente acepta por partida (003/RF-15); el plan se aplica sobre lo aceptado.
- **CA-2.2** Al validarse el anticipo, se calcula la fecha estimada de entrega y se lleva al cronograma como hito de entrega (RF-3).
- **CA-2.3** El cliente ve lo pagado y el saldo en la moneda del encargo.

### RF-3: Hitos de fabricación y entrega

**Criterios de aceptación**
- **CA-3.1** Administración marca hitos de evento ("fin de fabricación", "contra entrega") y se habilitan las cuotas correspondientes.
- **CA-3.2** La entrega se programa en la agenda (spec 009) y la instalación puede ser una tarea asignada a un contratista.
- **CA-3.3** La fecha estimada de entrega aparece en el cronograma como un hito. Dada una tarea de instalación del encargo, entonces no puede empezar antes del día de obra siguiente a la entrega.
- **CA-3.4** Dado que la fecha de entrega se atrasa, entonces la instalación y sus dependientes se mueven y se avisa a los afectados, igual que un atraso de entrega de la 009 (RF-5).

### RF-4: Planos del encargo

**Criterios de aceptación**
- **CA-4.1** Los planos y especificaciones del encargo se archivan en Encargos a terceros. Esto incluye el plano de referencia de cada partida, que la 003 dejó para esta spec (003 CA-7.1, D-026).
- **CA-4.2** El diseñador ve planos y especificaciones sin montos; el contratista que instala ve solo los planos de ese encargo.

### RF-5: Pagos al proveedor

**Criterios de aceptación**
- **CA-5.1** Administración registra los pagos al proveedor del encargo (monto, moneda, fecha, comprobante); ve lo pagado y lo cobrado al cliente, sin el costo presupuestado ni el margen.
- **CA-5.2** La Arquitecta ve el margen real de cada encargo, por moneda: lo cobrado al cliente menos lo pagado al proveedor, junto al margen presupuestado.

### RF-6: Proveedores

**Criterios de aceptación**
- **CA-6.1** Hay una lista de proveedores del estudio (nombre, CUIT, contacto) que se reutiliza entre obras y encargos; el contacto puede ser un contacto externo de la 002. La gestionan la Arquitecta y Administración.
- **CA-6.2** Un proveedor usado en un encargo no se borra: se inactiva.
- **CA-6.3** Las compras de la 009 siguen con proveedor en texto libre.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 002 (contactos externos), 003 (presupuesto de encargo), 004, 005, 006 (hitos y dependencias), 009 (agenda de entregas, atrasos)
- **La usan:** 006, 007, 019

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Encargo | obra, presupuesto (tipo Encargo), adicional o principal, proveedor, moneda, plazo, fecha estimada de entrega, estado |
| Proveedor | nombre, CUIT, contacto (contacto externo, opcional), estado |
| PagoProveedor | encargo, monto, moneda, fecha, comprobante |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Pagos a proveedores en el MVP? → **Sí** (RF-5).

### Clarificaciones (2026-12-27, con el usuario)
- ¿Encargo siempre adicional? → No: adicional o presupuesto principal que crea su obra, como ya hace el sistema (regla 1, CA-1.1).
- Proveedor → lista reutilizable del estudio; la 009 sigue con texto libre (RF-6).
- Margen real → solo la Arquitecta; Administración registra pagos sin ver costo ni margen (regla 3, CA-1.2, CA-5.1, CA-5.2).
- Cronograma → la entrega es un hito; la instalación no empieza antes del día de obra siguiente; los atrasos arrastran como en la 009 (CA-3.3, CA-3.4).
- Plazo relativo → días corridos desde la acreditación, como la 004 (regla 4).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): pagos a proveedores en el MVP |
| 2026-12-27 | Clarificación con el usuario: encargo principal o adicional, proveedores, margen real, hito de entrega y plazos (reglas 1, 3, 4; CA-1.1, 1.2, 2.2, 3.3, 3.4, 4.1, 5.1, 5.2; RF-6) |
| 2026-12-27 | Spec aprobada por el usuario |
