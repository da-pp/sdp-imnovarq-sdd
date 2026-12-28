# Spec 020: Configuración, plantillas de comprobantes y reportes

- **Estado:** Aprobado (28/12/2026, tras la clarificación con el usuario)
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
| Sis | Configuración completa: datos del estudio, parámetros de negocio, plantillas, integraciones, panel de estado (sin ver montos ni datos del negocio) |
| Arquitecta | Parámetros y plantillas en lectura; elige la variante de plantilla al enviar un presupuesto o generar un acta; dashboard; reportes y resultado por obra en lectura |
| Administración | Reportes y exportaciones; resultado por obra; registra los pagos a diseñadores |
| Diseñador | Ve sus pagos en "Mis cobros" |
| Cliente, Contratista | — (el QR del recibo lo verifica cualquiera, RF-3) |

## 4. Historias de usuario
- **HU-1:** Datos del estudio y marca (→ RF-1)
- **HU-2:** Parámetros del negocio (→ RF-2)
- **HU-3:** Plantillas de documentos (→ RF-3)
- **HU-4:** Integraciones y almacenamiento (→ RF-4)
- **HU-5:** Panel de estado (→ RF-5)
- **HU-6:** Reporte para el contador (Administración) (→ RF-6)
- **HU-7:** Resultado por obra (→ RF-7)
- **HU-8:** Dashboard global (Arquitecta) (→ RF-8)
- **HU-9:** Pagos a diseñadores (Administración) (→ RF-9)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. A la pantalla de Parámetros van solo los parámetros de negocio. Los técnicos (tamaños máximos y cantidades de archivos, por ejemplo) los fija el equipo técnico, fuera de la pantalla.
2. Un cambio de parámetro vale para lo nuevo; los plazos y umbrales rigen enseguida también para lo que está abierto, sin pisar los ajustes hechos en una obra.
3. Los montos van siempre por moneda: ARS y USD no se suman.
4. Los cambios de plantilla aplican solo a documentos nuevos.

<!-- Grupo A: Configuración (Administrador del sistema) -->
### RF-1: Datos del estudio y marca

**Criterios de aceptación**
- **CA-1.1** Razón social, condición fiscal, CUIT, dirección, contacto, redes, logos (claro y oscuro), colores, tipografías, datos bancarios para cobros y email del contador (destino del envío del reporte, RF-6).

### RF-2: Parámetros del negocio

**Criterios de aceptación**
- **CA-2.1** Parámetros de negocio editables, con el valor que el sistema usa hoy como valor inicial:
  - vigencia por defecto de presupuestos (003);
  - umbral de alerta ejecutado vs pagado (15 puntos, 004);
  - meses de garantía por defecto (12) y días para completar el checklist del cliente (14) (005);
  - umbral de aprobación de gastos del cliente ($ 100.000 y USD 100) y mínimo de reposición del fondo (20 % del último depósito) (012);
  - horario de atención (lunes a viernes de 9 a 19 h, 016 y 018) y feriados (006);
  - plazos de recordatorios: presupuesto por vencer (2 días), cuotas (3 días antes y el día), tarea sin aceptar (24 h), versión de diseño sin respuesta (3 días, 008), terminaciones (2 días, 013), vencimientos de documentos (30, 15 y el día, 010 y 017), acta sin firmar (3 y 7 días) y aviso de fin de garantía (30 días) (019);
  - discriminar IVA (apagado, D-004).
- **CA-2.2** Los parámetros técnicos que hoy están por variable de entorno "hasta la 020" (tamaños máximos de archivos y fotos de la 008, 013, 014 y 015; archivos por versión de la 008) no aparecen en la pantalla (regla 1).
- **CA-2.3** Los turnos (lunes a viernes 08–12 y 14–18; sábados 08–13) se muestran fijos y no editables (MVP §8.2.4, D-009).
- **CA-2.4** Cada cambio queda en la auditoría y se notifica a la Arquitecta en su panel de pendientes.
- **CA-2.5** Dado un cambio de un plazo o umbral, entonces rige desde ese momento para lo nuevo y para lo abierto (por ejemplo, un recordatorio que todavía no salió usa el plazo nuevo). Dada una obra con el umbral o el mínimo ajustados a mano (012), entonces su ajuste se mantiene.
- **CA-2.6** Dado que no están cargados los feriados del año siguiente, entonces desde el 1 de noviembre se avisa a Sis y a la Arquitecta en su panel hasta que se carguen.

### RF-3: Plantillas de documentos

**Criterios de aceptación**
- **CA-3.1** Hay dos diseños base, *Oscura* (formato actual del presupuesto) y *Clara* (estética de la web). Para cada tipo de documento (recibo, comprobante de pago a contratista, resumen final, presupuesto, acta) se crean variantes con nombre sobre uno de esos diseños; cada tipo tiene una por defecto.
- **CA-3.2** Configurables: marca, encabezado y pie, campos visibles (obra, concepto, medio de pago, saldo, cuotas, QR de verificación), numeración (prefijo, número inicial, formato).
- **CA-3.3** Edición con vista previa en vivo; los cambios aplican solo a documentos nuevos (regla 4).
- **CA-3.4** Al enviar un presupuesto o generar un acta, la Arquitecta puede elegir otra variante de ese tipo; si no elige, va la por defecto. Los recibos salen siempre con la por defecto.
- **CA-3.5** El QR del recibo abre una página pública que muestra si es válido o anulado, su número y su fecha; nunca el monto ni el cliente.

### RF-4: Integraciones y almacenamiento

**Criterios de aceptación**
- **CA-4.1** Configuración de email, push, almacenamiento y copias de seguridad.
- **CA-4.2** Dado un cambio de almacenamiento, entonces solo los archivos nuevos van al lugar nuevo; los anteriores se siguen leyendo de donde estaban.

### RF-5: Panel de estado

**Criterios de aceptación**
- **CA-5.1** Errores, emails fallidos, uso de almacenamiento, usuarios activos, última copia de seguridad.
- **CA-5.2** Copias automáticas diarias con restauración probada.

<!-- Grupo B: Reportes -->
### RF-6: Reporte para el contador (Administración)

**Criterios de aceptación**
- **CA-6.1** Exportación mensual en Excel o CSV (descarga o envío al email del contador, RF-1), filtrable por obra, con las cuatro secciones del MVP: cobros a clientes, pagos a contratistas, ventas del catálogo (costo, precio, margen) y gastos de cuenta corriente.
- **CA-6.2** Suma todos los pagos y devoluciones: pagos a proveedores de encargos (014), compras del estudio (009), caja chica (011), devoluciones al cliente (005, 012, 019) y pagos a diseñadores (RF-9).
- **CA-6.3** Los recibos anulados aparecen marcados como anulados.
- **CA-6.4** ARS y USD van en hojas distintas (en CSV, en archivos distintos).

### RF-7: Resultado por obra

**Criterios de aceptación**
- **CA-7.1** Por obra y por moneda: resultado = cobrado (cuotas, adicionales, encargos, ventas del catálogo) − pagado (contratistas, diseñadores, proveedores de encargos, compras del estudio, caja chica).
- **CA-7.2** La cuenta corriente del cliente se muestra aparte y no entra en el resultado.
- **CA-7.3** Lo ven la Arquitecta y Administración.

### RF-8: Dashboard global (Arquitecta)

**Criterios de aceptación**
- **CA-8.1** Obras por estado, avance, atrasos, incidencias abiertas, cobros vencidos, ejecutado vs pagado, margen por obra.

### RF-9: Pagos a diseñadores (Administración)

**Criterios de aceptación**
- **CA-9.1** Por obra se registra el monto acordado con su diseñador, en una moneda.
- **CA-9.2** Administración registra los pagos en partes: monto, medio, fecha y comprobante obligatorio. Se muestra lo pagado y lo pendiente.
- **CA-9.3** El diseñador ve sus pagos en "Mis cobros": por obra, lo acordado, lo pagado, lo pendiente y los comprobantes.
- **CA-9.4** Los pagos a diseñadores entran en el reporte del contador (CA-6.2) y en el resultado por obra (CA-7.1).

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- Migrar los archivos viejos al cambiar de almacenamiento (CA-4.2).

## 9. Dependencias y supuestos
- **Depende de:** 001, 003, 004, 007, 009, 010, 011, 012, 013, 014, 015, 019
- **La usan:** las specs con parámetros (003 a 019), que dejan de leerlos de variables de entorno

**Supuestos (los detalla el plan)**
- Al entrar en vigor, los parámetros de negocio toman los valores que hoy están en variables de entorno (DECISIONES N-010, N-015, N-054, N-063 y otras "hasta la 020"), sin cambiar el comportamiento.
- Quién carga el monto acordado con el diseñador (Arquitecta o Administración), si un pago puede superar lo acordado y en qué carpeta se archiva su comprobante los define el plan.
- El email del contador es uno solo.

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-28)
- ¿Cómo se registran los pagos a diseñadores? → Monto acordado por obra + pagos en partes que registra Administración con comprobante obligatorio; pagado y pendiente; el diseñador los ve en "Mis cobros"; entran en reportes (RF-9).
- ¿Qué lleva el reporte del contador? → Las 4 secciones del MVP + todos los pagos y devoluciones; recibos anulados marcados; ARS y USD en hojas distintas (RF-6).
- ¿Resultado por obra? → Cobrado − pagado, por moneda; la cuenta corriente aparte; lo ven Arquitecta y Administración (RF-7).
- ¿Plantillas? → Dos diseños base, variantes con nombre, una por defecto por tipo; la Arquitecta elige al enviar presupuesto o acta; recibos siempre la por defecto (RF-3).
- ¿Qué parámetros van a la pantalla y cuándo rigen? → Solo los de negocio; los técnicos los fija el equipo técnico; vale para lo nuevo, y plazos y umbrales rigen ya para lo abierto sin pisar ajustes por obra (reglas 1 y 2, CA-2.1, CA-2.2, CA-2.5).
- ¿Qué muestra el QR del recibo? → Página pública con válido o anulado, número y fecha, sin monto ni cliente (CA-3.5).
- ¿Cambio de almacenamiento? → Solo los archivos nuevos van al lugar nuevo; los viejos se leen de donde estaban (CA-4.2).
- Resueltos sin preguntar (supuestos): lista de parámetros de negocio desde las variables de entorno "hasta la 020", dependencias reales, aviso de feriados del año siguiente, email del contador en los datos del estudio.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): turnos de sábado |
| 2026-12-28 | Clarificación con el usuario (7 preguntas) y aprobación | Claude |
