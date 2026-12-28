# Spec 020: Configuración, plantillas de comprobantes y reportes

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `020-configuracion-reportes`

## 1. Resumen
Que el negocio se ajuste sin tocar código (parámetros, marca, plantillas de documentos, integraciones) y que Administración tenga los reportes que necesita el contador.

## 2. Contexto y motivación
- **Fuentes:** MVP §18.3, §19.1, §19.2, §17 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Sis | Configuración completa (sin ver montos ni datos del negocio) |
| Arquitecta | Parámetros y plantillas en lectura, dashboard, reportes |
| Administración | Reportes y exportaciones |

## 4. Historias de usuario
- **HU-1:** Datos del estudio y marca (→ RF-1)
- **HU-2:** Parámetros del negocio (→ RF-2)
- **HU-3:** Plantillas de documentos (→ RF-3)
- **HU-4:** Integraciones y almacenamiento (→ RF-4)
- **HU-5:** Panel de estado (→ RF-5)
- **HU-6:** Reporte para el contador (Administración) (→ RF-6)
- **HU-7:** Ingresos y egresos por obra (→ RF-7)
- **HU-8:** Dashboard global (Arquitecta) (→ RF-8)

## 5. Requisitos funcionales
<!-- Grupo A: Configuración (Administrador del sistema) -->
### RF-1: Datos del estudio y marca

**Criterios de aceptación**
- **CA-1.1** Razón social, condición fiscal, CUIT, dirección, contacto, redes, logos (claro y oscuro), colores, tipografías, datos bancarios para cobros.

### RF-2: Parámetros del negocio

**Criterios de aceptación**
- **CA-2.1** Vigencia por defecto de presupuestos, umbral de aprobación de gastos del cliente, horario de atención, feriados, recordatorios (plazos), umbral de alerta ejecutado vs pagado, meses de garantía por defecto, mínimo de reposición del fondo, discriminar IVA (apagado, D-004).
- **CA-2.2** Los turnos (lunes a viernes 08–12 y 14–18; sábados 08–13) se muestran fijos y no editables (MVP §8.2.4, D-009).
- **CA-2.3** Cada cambio aplica de inmediato, queda en la auditoría y se notifica a la arquitecta en su panel de pendientes.

### RF-3: Plantillas de documentos

**Criterios de aceptación**
- **CA-3.1** Varias plantillas por tipo de documento (recibo, comprobante de pago a contratista, resumen final, presupuesto, acta): por ejemplo *Oscura* (formato actual del presupuesto) y *Clara* (estética de la web). Cada tipo tiene una por defecto.
- **CA-3.2** Configurables: marca, encabezado y pie, campos visibles (obra, concepto, medio de pago, saldo, cuotas, QR de verificación), numeración (prefijo, número inicial, formato).
- **CA-3.3** Edición con vista previa en vivo; los cambios aplican solo a documentos nuevos.

### RF-4: Integraciones y almacenamiento

**Criterios de aceptación**
- **CA-4.1** Configuración de email, push, almacenamiento (Drive o VPS, luego NAS) y copias de seguridad.

### RF-5: Panel de estado

**Criterios de aceptación**
- **CA-5.1** Errores, emails fallidos, uso de almacenamiento, usuarios activos, última copia de seguridad.
- **CA-5.2** Copias automáticas diarias con restauración probada.

<!-- Grupo B: Reportes -->
### RF-6: Reporte para el contador (Administración)

**Criterios de aceptación**
- **CA-6.1** Exportación mensual en Excel/CSV (descarga o envío por email), filtrable por obra: cobros a clientes, pagos a contratistas, ventas del catálogo (costo, precio, margen), gastos de cuenta corriente.

### RF-7: Ingresos y egresos por obra

**Criterios de aceptación**
- **CA-7.1** Administración y la arquitecta ven por obra: cobrado (por moneda), pagado a contratistas, compras del estudio, caja chica, ventas, y resultado.

### RF-8: Dashboard global (Arquitecta)

**Criterios de aceptación**
- **CA-8.1** Obras por estado, avance, atrasos, incidencias abiertas, cobros vencidos, ejecutado vs pagado, margen por obra.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 001
- **La usan:** todas

## 10. Preguntas abiertas
- [NECESITA ACLARACIÓN: ¿cómo se registran los pagos a diseñadores? La 010 hace su legajo pero deja fuera sus pagos (clarificación del 27/12/2026).]

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): turnos de sábado |
