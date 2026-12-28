# Spec 019: Cierre y garantía

- **Estado:** Aprobado (28/12/2026, tras la clarificación con el usuario)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `019-cierre-garantia`

## 1. Resumen
Cerrar la obra formalmente con acta y conformidad del cliente, y gestionar los reclamos de garantía con el mismo circuito de evidencia y aprobación.

## 2. Contexto y motivación
- **Fuentes:** MVP §2 (etapas 5 y 6), §3.1, §3.3, §14.3 (imprevistos), §18.2 (resumen final) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`, recurso "Acta de entrega y garantía"):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Carga los imprevistos usados, genera el acta y el resumen final (elige la plantilla), registra la conformidad en papel, asigna, cierra o descarta reclamos de garantía y ofrece adicionales; es la única que ve la calificación |
| Cliente | El titular firma la conformidad, califica o rechaza el acta. El titular y el contacto `Completo` abren reclamos de garantía; el `Solo lectura`, solo mira |
| Administración | Lee el acta y el resumen; registra la devolución de imprevistos no usados (CA-2.3); ve y resuelve los reclamos que tiene asignados |
| Contratista | Ve y resuelve, sin cobrar, los reclamos de garantía que tiene asignados |
| Diseñador, Sis | — |

## 4. Historias de usuario
- **HU-1:** Condiciones de cierre (→ RF-1)
- **HU-2:** Imprevistos no usados (→ RF-2)
- **HU-3:** Acta de entrega (Arquitecta) (→ RF-3)
- **HU-4:** Conformidad y calificación (Cliente) (→ RF-4)
- **HU-5:** Reclamo de garantía (Cliente) (→ RF-5)
- **HU-6:** Fin de la garantía (→ RF-6)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. La garantía corre desde la fecha de conformidad por los meses de la ficha de la obra (005) y vence en una fecha fija. Con 0 meses, la obra queda `Cerrada` al dar la conformidad.
2. Hay **una sola** acta vigente por obra: generar otra anula la anterior. Al firmar se vuelven a comprobar las condiciones de RF-1.
3. Los montos van siempre por moneda: ARS y USD no se suman.
4. Los encargos (014) siguen el mismo circuito. Si la obra no tiene tareas, la condición de tareas se da por cumplida.
5. Con esta spec, la 015 admite reclamos con la obra `En garantía` y asignarlos a un contratista habilitado (010) aunque ya no tenga tareas en la obra (enmienda a la 015, regla 5 y CA-1.6).

### RF-1: Condiciones de cierre

**Criterios de aceptación**
- **CA-1.1** La Arquitecta puede generar el acta solo si se cumple todo lo que depende del cliente:
  - todas las tareas están `Aprobada` o `Pagada` (o la obra no tiene tareas, regla 4);
  - no hay cobros al cliente sin pagar de ningún tipo (cuotas del presupuesto y de adicionales, encargos, ventas del catálogo);
  - la cuenta corriente del cliente está liquidada (012);
  - no hay encargos sin entregar;
  - no hay incidencias ni reclamos que no estén `Cerrada`;
  - los imprevistos no usados están resueltos (RF-2).
- **CA-1.2** Lo interno no frena el acta: pagos a contratistas pendientes y caja chica sin reintegrar aparecen como aviso para la Arquitecta.
- **CA-1.3** El sistema lista lo que falta, con un enlace a cada cosa.

### RF-2: Imprevistos no usados

**Criterios de aceptación**
- **CA-2.1** Antes de generar el acta, la Arquitecta carga cuánto se usó de los imprevistos de cada presupuesto, por moneda, entre 0 y el monto de imprevistos del presupuesto.
- **CA-2.2** Lo no usado se descuenta de las cuotas pendientes, empezando por la última y siguiendo hacia atrás hasta agotarlo.
- **CA-2.3** Dado que lo no usado supera lo que queda en cuotas pendientes (por ejemplo, porque todo estaba pagado), entonces Administración registra la devolución del resto (monto, medio, fecha y comprobante obligatorio) y recién ahí se habilita el acta.
- **CA-2.4** Un presupuesto sin imprevistos no pide este paso.

### RF-3: Acta de entrega (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Se genera el acta (PDF) con datos de la obra, trabajos realizados, garantía (meses) y la firma digitalizada de la Arquitecta, con la plantilla que ella elige (020; por defecto, la del tipo).
- **CA-3.2** Se genera el resumen final de cuenta (PDF), por moneda: presupuesto aceptado, adicionales, encargos, ventas del catálogo, cuenta corriente, imprevistos descontados o devueltos, total cobrado y saldo.
- **CA-3.3** Se notifica al cliente.
- **CA-3.4** Dado que ya hay un acta vigente sin firmar, cuando la Arquitecta genera otra, entonces la anterior queda anulada y deja de poder firmarse (regla 2).

### RF-4: Conformidad y calificación (Cliente)

**Criterios de aceptación**
- **CA-4.1** Solo el titular da la conformidad (deslizar para confirmar o firma con el dedo; se guarda fecha, hora, IP y User-Agent); los contactos adicionales no firman.
- **CA-4.2** Al firmar, el cliente califica al estudio: puntaje de 1 a 5 obligatorio y comentario opcional. La calificación la ve solo la Arquitecta.
- **CA-4.3** Al firmar se vuelven a comprobar las condiciones de RF-1; si alguna dejó de cumplirse, no se puede firmar y se muestra lo que falta.
- **CA-4.4** Con la conformidad, la obra pasa a `Finalizada` y luego a `En garantía`; la garantía corre desde ese día (regla 1). Con 0 meses de garantía, queda `Cerrada`.
- **CA-4.5** Acta, resumen y conformidad se archivan en Entrega y garantía (017).
- **CA-4.6** El cliente puede dar conformidad con observaciones menores: cada observación queda como reclamo de garantía abierto y vinculado al acta.
- **CA-4.7** El cliente puede rechazar el acta con motivo obligatorio: el acta queda anulada, la obra sigue `En curso` y se avisa a la Arquitecta.
- **CA-4.8** Dada un acta sin firmar ni rechazar, entonces se le recuerda al cliente a los 3 y a los 7 días de notificada.
- **CA-4.9** Como último recurso, la Arquitecta registra una conformidad en papel con el escaneo firmado (obligatorio) y su fecha; tiene el mismo efecto que CA-4.4, también comprueba las condiciones (CA-4.3) y queda sin calificación.

### RF-5: Reclamo de garantía (Cliente)

**Criterios de aceptación**
- **CA-5.1** Con la obra `En garantía`, el cliente abre un reclamo con descripción y foto: es una incidencia `Reclamo del cliente` marcada "en garantía", con el circuito de la 015.
- **CA-5.2** La Arquitecta lo asigna a un contratista habilitado (010), aunque ya no tenga tareas en la obra, a Administración o a sí misma (regla 5). El responsable lo resuelve con fotos y **sin cobrar**: no genera pago al contratista. La Arquitecta lo cierra y se notifica al cliente.
- **CA-5.3** La Arquitecta puede descartar un reclamo con motivo obligatorio, visible para el cliente; el reclamo queda `Cerrada` como descartado. Puede ofrecerle un adicional (003) desde el reclamo.
- **CA-5.4** Dada la fecha de vencimiento de la garantía cumplida, cuando el cliente intenta abrir un reclamo nuevo, entonces se rechaza.
- **CA-5.5** Se avisa al cliente 30 días antes del vencimiento de la garantía.

### RF-6: Fin de la garantía

**Criterios de aceptación**
- **CA-6.1** Al vencer la garantía sin reclamos abiertos, la obra pasa a `Cerrada`: chats (016) y documentos (017) quedan en solo lectura.
- **CA-6.2** Dados reclamos que no están `Cerrada` al vencer, entonces la obra sigue `En garantía` sin aceptar reclamos nuevos y pasa a `Cerrada` sola cuando se cierra el último.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).
- Firmar un acta anulada o rechazada, o firmar quien no es el titular: se rechaza.

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 003 (imprevistos, adicional), 004 (cuotas, devoluciones), 005 (ficha y estados de la obra), 007 (tareas), 010 (habilitación), 012 (cuenta corriente), 013 (ventas), 014 (encargos), 015 (incidencias, con la enmienda de la regla 5), 017 (archivo), 018 (avisos y recordatorios), 020 (plantillas)
- **La usan:** 016, 017 (solo lectura), 020 (reportes)

**Supuestos (los detalla el plan)**
- Los plazos de los recordatorios (3 y 7 días) y del aviso de fin de garantía (30 días) son parámetros de la 020; hasta entonces, estos valores.
- Hasta la 018, los avisos van por email y al panel.

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| ActaEntrega | obra, PDF, plantilla, generada por, fecha, estado (vigente, firmada, rechazada, anulada), motivo, conformidad (usuario, fecha, IP, User-Agent, o en papel con escaneo) |
| ImprevistosCierre | obra, presupuesto, moneda, presupuestado, usado, descontado de cuotas, devuelto |
| ResumenFinal | obra, PDF, totales por concepto y moneda |
| CalificacionEstudio | obra, cliente, puntaje, comentario |
| Garantía (en la obra) | desde, vence |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Condiciones del acta? → **Todo cerrado** (CA-1.1).
- ¿Conformidad con observaciones? → **Sí**, quedan como reclamos de garantía (CA-4.6).
- ¿Reclamos abiertos al vencer? → **La obra no se cierra** (CA-6.2).

### Clarificaciones (2026-12-28)
- ¿Imprevistos no usados? → La Arquitecta carga lo usado antes del acta; lo no usado se descuenta de las cuotas pendientes desde la última; si no alcanza, Administración devuelve con comprobante y recién ahí se habilita el acta (RF-2).
- ¿Qué frena el acta? → Todo lo del cliente (cobros, encargos sin entregar, incidencias y reclamos no cerrados); lo interno es un aviso (CA-1.1, CA-1.2).
- ¿Cliente que no firma? → Recordatorios a 3 y 7 días; puede rechazar con motivo (acta anulada, obra En curso); último recurso, conformidad en papel con escaneo (CA-4.7 a CA-4.9).
- ¿Garantía con costo? → El contratista arregla sin cobrar; la Arquitecta puede descartar con motivo visible y ofrecer un adicional (CA-5.2, CA-5.3).
- ¿Vencimiento? → Fecha fija; después no hay reclamos nuevos; la obra cierra con el último; aviso 30 días antes (regla 1, CA-5.4, CA-5.5, CA-6.2).
- ¿Encargos? → Mismo circuito; sin tareas, la condición se da por cumplida (regla 4).
- ¿Quién firma y califica? → Solo el titular; puntaje 1–5 obligatorio, comentario opcional; la calificación solo la ve la Arquitecta (CA-4.1, CA-4.2).
- Resueltos sin preguntar (supuestos): garantía desde la conformidad con los meses de la ficha (0 meses → Cerrada), una sola acta vigente y nueva comprobación al firmar, resumen final por moneda, enmienda a la 015 para reclamos en garantía.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): condiciones del acta, conformidad con observaciones |
| 2026-12-28 | Clarificación con el usuario (7 preguntas) y aprobación | Claude |
