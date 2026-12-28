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

## 11. Decisiones del plan (28/12/2026, delegadas)
Huecos que resolvió el plan (ver plan §8 y DECISIONES N-065 a N-073):
- **H1.** El `Encargo` nace al validarse el anticipo (Constitución I).
- **H2.** El proveedor se elige en el presupuesto (`presupuestos.proveedor_id`) y es opcional, para no romper la 003.
- **H3.** El plazo es fijo (`fecha_entrega`) o relativo (`dias_entrega`, la variable que ya existe), nunca los dos, y es opcional. Sin plazo, la fecha estimada queda "a confirmar" hasta que se programa la entrega.
- **H4.** Los "adicionales propios" (como el módulo de heladera) son partidas que el cliente acepta o no (003 CA-15.2). No hay entidad nueva.
- **H5.** La instalación son las tareas con partida del presupuesto del encargo (las genera la 006 en el principal) más las que la Arquitecta vincula a mano (adicional). En un adicional no se crean tareas automáticamente.
- **H6.** La Arquitecta o Administración programan y reprograman la entrega, siempre con motivo, y marcan la recepción (fecha de hoy o anterior).
- **H7.** El encargo tiene dos estados: En fabricación → Entregado. No hay "cancelado". Con la obra Cancelada se bloquean entrega, instalación y documentos; los pagos al proveedor y la consulta siguen.
- **H8.** Los hitos de evento se marcan con el endpoint de la 004, desde la vista del encargo. Recibir la entrega no habilita sola la cuota "contra entrega": la habilita Administración (CA-3.1).
- **H9.** Solo Administración registra y anula pagos al proveedor (CA-5.1); la Arquitecta los ve.
- **H10.** Margen presupuestado = Σ (precio − costo) de las partidas aceptadas. Margen real = cobrado (cuotas pagadas del presupuesto del encargo) − pagado vigente al proveedor, por moneda. No se guardan: se calculan (como N-044 y N-051).
- **H11.** Documentos: los sube solo la Arquitecta, con tipo Plano o Especificación.
- **H12.** Avisos: la activación avisa al titular. La reprogramación, al titular, a los contratistas de la instalación y a la Arquitecta y Administración. La recepción, a la Arquitecta y a los contratistas. Quien actúa no recibe su propio aviso.
- **H13.** Al activarse un adicional se verifica que la obra exista y sea del mismo cliente del presupuesto. Si no, no se crea el encargo y queda en el log (D-026 dejó el `obraId` sin validar).
- **H14.** Proveedor: el nombre es obligatorio. El CUIT es opcional, pero válido y único. Tiene teléfono y email, y un contacto externo opcional. Se borra solo si nunca se usó; si no, se inactiva, y un proveedor inactivo no se elige en presupuestos ni encargos nuevos.
- **H15.** Las partidas aceptadas después de la activación (003 CA-19.1, en la misma versión) suman solas al margen y al cobrado. Sus tareas no se crean; la Arquitecta las vincula a mano.
- **H16.** El Diseñador ve el encargo solo si es el de la obra, sin montos ni plan. El contratista ve solo planos (no especificaciones), y solo de los encargos cuya instalación tiene asignada.
- **H17.** No hay pestaña nueva: hay páginas `/obras/[id]/encargos` y `/mi-obra/encargos` con enlaces (como H15 de la 012 y H19 de la 013).
- **H18.** El hito de entrega no usa la tabla `hitos` de la 006, que va ligada a una tarea o etapa y a una cuota: sale del puerto `ENTREGAS_ENCARGO`.
- **Sin resolver:** los adicionales de tipo OBRA siguen sin sumar tareas; la liquidación de la 005 no cuenta las cuotas de adicionales; no está definido el caso de partidas regeneradas como versión nueva después de la activación; no hay vista global de pendientes; el proveedor no recibe avisos. Quedan para una enmienda.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): pagos a proveedores en el MVP |
| 2026-12-27 | Clarificación con el usuario: encargo principal o adicional, proveedores, margen real, hito de entrega y plazos (reglas 1, 3, 4; CA-1.1, 1.2, 2.2, 3.3, 3.4, 4.1, 5.1, 5.2; RF-6) |
| 2026-12-27 | Spec aprobada por el usuario |
| 2026-12-28 | Decisiones del plan (§11), delegadas en modo automático | Claude |
