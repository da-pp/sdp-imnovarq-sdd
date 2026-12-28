# Spec 011: Caja chica

- **Estado:** Aprobado (27/12/2026, tras la clarificación con el usuario)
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
| Arquitecta | Aprueba gastos; ve todo; puede ser responsable de un fondo |
| Administración | Asigna y amplía fondos, reintegra, reporta; puede ser responsable de un fondo |
| Diseñador | Solo si es el responsable del fondo: carga gastos y ve ese fondo |
| Cliente, Contratista, Sis | — |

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
3. El fondo es un **adelanto**: Administración entrega plata al responsable, que la va gastando; los gastos aprobados con recibo se **reintegran** (reponen) al fondo.
4. **Saldo del fondo** = monto asignado (con sus ampliaciones) + reintegrado − gastos cargados (en cualquier estado). Un saldo negativo indica que el responsable puso plata propia.
5. Un fondo por obra, en pesos.
6. Solo usuarios internos con cuenta activa (Arquitecta, Administración o Diseñador) pueden ser responsables; nunca un contratista.

### RF-1: Asignar el fondo (Administración)

**Criterios de aceptación**
- **CA-1.1** Asigno un fondo a una obra con monto, responsable (regla 6) y fecha, con comprobante de entrega.
- **CA-1.2** Puedo ampliar el fondo con un monto, fecha y comprobante; cada ampliación queda en el historial.
- **CA-1.3** Dado que la obra ya tiene un fondo, cuando intento asignar otro, entonces el sistema lo rechaza y me ofrece ampliar el existente (regla 5).
- **CA-1.4** Solo se asignan o amplían fondos con la obra `Pendiente de inicio`, `En curso` o `Suspendida`.

### RF-2: Cargar un gasto

**Criterios de aceptación**
- **CA-2.1** El responsable carga concepto, monto, fecha, proveedor y foto del recibo o ticket (obligatoria). La foto se sube como las de la 007 (comprimida, con subida que se retoma).
- **CA-2.2** El gasto queda `Cargado` y aparece en el panel de pendientes de la arquitecta.
- **CA-2.3** Dado que el monto supera el saldo del fondo, cuando cargo el gasto, entonces el sistema lo guarda con una advertencia visible y el saldo queda negativo; la arquitecta ve la advertencia al aprobar.
- **CA-2.4** Solo se cargan gastos con la obra `Pendiente de inicio`, `En curso` o `Suspendida`.

### RF-3: Aprobar gastos (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Apruebo o rechazo cada gasto con motivo.
- **CA-3.2** Un gasto `Rechazado` no se reintegra y sigue descontado del saldo (regla 4): el responsable lo resuelve por fuera del sistema. No se corrige ni se vuelve a enviar; queda visible en la rendición con su motivo.
- **CA-3.3** Con la obra cancelada o cerrada, los gastos ya cargados se pueden seguir aprobando, rechazando y reintegrando.

### RF-4: Reintegrar (Administración)

**Criterios de aceptación**
- **CA-4.1** Veo los gastos aprobados con recibo y registro el reintegro al fondo (monto, fecha, comprobante), de uno o varios gastos a la vez; sin recibo no se paga.
- **CA-4.2** El saldo del fondo se actualiza y se ve por obra.

### RF-5: Rendición

**Criterios de aceptación**
- **CA-5.1** La arquitecta y Administración ven por obra: fondo asignado, ampliaciones, gastado (por estado), reintegrado y saldo, con detalle exportable en CSV.
- **CA-5.2** El responsable ve la rendición de su fondo.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- Fondos en USD y varios fondos por obra.

## 9. Dependencias y supuestos
- **Depende de:** 005
- **La usan:** 020 (reportes)

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| FondoCajaChica | obra (única), responsable, monto asignado, saldo |
| AmpliacionFondo | fondo, monto, fecha, comprobante |
| GastoCajaChica | fondo, concepto, monto, fecha, proveedor, recibo, estado, motivo, aprobado por, reintegrado en |
| Reintegro | fondo, gastos, monto, fecha, comprobante |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Quién maneja la caja chica? → **Solo personas internas** del estudio (CA-1.1).

### Clarificaciones (2026-12-27, con el usuario)
- Cómo funciona el fondo → adelanto que se repone con los gastos aprobados con recibo (reglas 3 y 4).
- Gasto mayor que el saldo → se permite con advertencia; el saldo queda negativo (CA-2.3).
- Alcance → un fondo por obra, ampliable, en pesos; responsable Arquitecta, Administración o Diseñador (reglas 5 y 6, CA-1.2, CA-1.3).
- Gasto rechazado → no se reintegra, sigue descontado y no se reenvía (CA-3.2).
- Uso y exportación → con la obra Pendiente de inicio, En curso o Suspendida; cancelada o cerrada solo se cierran los gastos ya cargados; rendición en CSV (CA-1.4, CA-2.4, CA-3.3, CA-5.1).

## 11. Decisiones del plan (28/12/2026, delegadas)
Huecos que resolvió el plan (ver plan §8 y DECISIONES N-042 a N-047):
- **H1.** Solo el responsable carga gastos, también la Arquitecta o Administración cuando lo son. El sistema verifica que sea el responsable.
- **H2.** Rechazar exige motivo; aprobar lo acepta como opcional.
- **H3.** Administración puede cambiar al responsable. Los gastos conservan quién los cargó.
- **H4.** El recibo puede ser foto o PDF.
- **H6.** El reintegro devuelve exactamente la suma de los gastos elegidos, con medio de pago y comprobante.
- **H7.** El comprobante es obligatorio en la asignación, la ampliación y el reintegro. Las fechas son de hoy o anteriores.
- **H8.** Hay email al responsable por gasto rechazado y por reintegro registrado.
- **H9.** Los gastos, ampliaciones y reintegros no se editan ni se borran.
- **H10.** La Arquitecta responsable aprueba sus propios gastos.
- **H11.** El Diseñador responsable no tiene que ser el diseñador de la obra.
- **H13.** Finalizada y En garantía no admiten cargas nuevas. Aprobar, rechazar y reintegrar se permiten en cualquier estado de la obra.
- **H16.** CSV en formato argentino: `;`, coma decimal y BOM.
- **Sin resolver:** qué pasa con el saldo positivo al cerrar la obra. Queda visible en la rendición, para una enmienda o para la 020.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): solo internos |
| 2026-12-27 | Clarificación con el usuario: fondo como adelanto, saldo negativo, un fondo en pesos, responsables, rechazo, estados de la obra y CSV (reglas 3-6; CA-1.2-1.4, 2.1, 2.3, 2.4, 3.2, 3.3, 4.1, 5.1, 5.2) |
| 2026-12-27 | Spec aprobada por el usuario |
| 2026-12-28 | Decisiones del plan (§11), delegadas en modo automático | Claude |
