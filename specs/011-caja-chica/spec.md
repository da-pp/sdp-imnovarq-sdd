# Spec 011: Caja chica

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `011-caja-chica`

## 1. Resumen
Dar a cada obra un fondo para gastos menores con control: la arquitecta aprueba los gastos y Administración reintegra solo lo que tiene recibo.

## 2. Contexto y motivación
- **Fuentes:** MVP §3.1 Control, §3.4 Pagos, §4 regla 8, maestro §12.1 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Aprueba gastos; ve todo |
| Administración | Asigna fondos, reintegra, reporta |
| Resto | — |

## 4. Historias de usuario
- **HU-1:** Asignar el fondo (Administración) (→ RF-1)
- **HU-2:** Cargar un gasto (→ RF-2)
- **HU-3:** Aprobar gastos (Arquitecta) (→ RF-3)
- **HU-4:** Reintegrar (Administración) (→ RF-4)
- **HU-5:** Rendición (→ RF-5)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Sin recibo no se paga (regla 8).
2. La caja chica es del estudio; no se traslada al cliente (para eso existe la spec 012).

### RF-1: Asignar el fondo (Administración)

**Criterios de aceptación**
- **CA-1.1** Asigno un fondo a una obra con monto, responsable (la arquitecta u otra persona interna) y fecha, con comprobante de entrega.

### RF-2: Cargar un gasto

**Criterios de aceptación**
- **CA-2.1** El responsable carga concepto, monto, fecha, proveedor y foto del recibo o ticket (obligatoria).
- **CA-2.2** El gasto queda `Cargado` y aparece en el panel de pendientes de la arquitecta.

### RF-3: Aprobar gastos (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Apruebo o rechazo cada gasto con motivo.

### RF-4: Reintegrar (Administración)

**Criterios de aceptación**
- **CA-4.1** Veo los gastos aprobados con recibo y registro el reintegro al fondo; sin recibo no se paga.
- **CA-4.2** El saldo del fondo se actualiza y se ve por obra.

### RF-5: Rendición

**Criterios de aceptación**
- **CA-5.1** La arquitecta y Administración ven por obra: fondo asignado, gastado, reintegrado y saldo, con detalle exportable.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 005
- **La usan:** 020 (reportes)

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| FondoCajaChica | obra, responsable, monto asignado, saldo |
| GastoCajaChica | fondo, concepto, monto, fecha, proveedor, recibo, estado, aprobado por, reintegrado en |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Quién maneja la caja chica? → **Solo personas internas** del estudio (CA-1.1).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): solo internos |
