# Spec 019: Cierre y garantía

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `019-cierre-garantia`

## 1. Resumen
Cerrar la obra formalmente con acta y conformidad del cliente, y gestionar los reclamos de garantía con el mismo circuito de evidencia y aprobación.

## 2. Contexto y motivación
- **Fuentes:** MVP §2 (etapas 5 y 6), §3.1, §3.3, §18.2 (resumen final) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

—

## 4. Historias de usuario
- **HU-1:** Condiciones de cierre (→ RF-1)
- **HU-2:** Imprevistos no usados (→ RF-2)
- **HU-3:** Acta de entrega (Arquitecta) (→ RF-3)
- **HU-4:** Conformidad y calificación (Cliente) (→ RF-4)
- **HU-5:** Reclamo de garantía (Cliente) (→ RF-5)
- **HU-6:** Fin de la garantía (→ RF-6)

## 5. Requisitos funcionales
### RF-1: Condiciones de cierre

**Criterios de aceptación**
- **CA-1.1** La arquitecta puede generar el acta solo si: todas las tareas están `Aprobada` o `Pagada`, el saldo del plan de cuotas está pagado, la cuenta corriente del cliente está liquidada y no hay incidencias abiertas.
- **CA-1.2** El sistema lista lo que falta.

### RF-2: Imprevistos no usados

**Criterios de aceptación**
- **CA-2.1** Al cierre, la arquitecta indica cuánto de los imprevistos se usó; lo no utilizado se descuenta del saldo final (MVP §14.3).

### RF-3: Acta de entrega (Arquitecta)

**Criterios de aceptación**
- **CA-3.1** Se genera el acta (PDF) con datos de la obra, trabajos realizados, garantía (meses) y firma digitalizada de la arquitecta, con la plantilla elegida.
- **CA-3.2** Se genera el resumen final de cuenta (PDF): presupuesto aceptado, adicionales, encargos, cuenta corriente, total cobrado y saldo.
- **CA-3.3** Se notifica al cliente.

### RF-4: Conformidad y calificación (Cliente)

**Criterios de aceptación**
- **CA-4.1** El cliente da conformidad (deslizar para confirmar o firma con el dedo; fecha, hora, IP y User-Agent) y califica al estudio (1 a 5 y comentario).
- **CA-4.2** La obra pasa a `Finalizada` y luego a `En garantía`; empieza a contar la garantía.
- **CA-4.3** Acta y resumen se archivan en Entrega y garantía.
- **CA-4.4** El cliente puede dar conformidad con observaciones menores: cada observación queda como reclamo de garantía abierto y vinculado al acta.

### RF-5: Reclamo de garantía (Cliente)

**Criterios de aceptación**
- **CA-5.1** Durante la garantía abro un reclamo con descripción y foto (incidencia de tipo reclamo marcada "en garantía", spec 015).
- **CA-5.2** La arquitecta lo asigna a un contratista, que lo resuelve con fotos; la arquitecta aprueba y se me notifica.

### RF-6: Fin de la garantía

**Criterios de aceptación**
- **CA-6.1** Al vencer la garantía, la obra pasa a `Cerrada`: chats y documentos quedan en solo lectura.
- **CA-6.2** Si hay reclamos abiertos al vencer, la obra no se cierra hasta resolverlos.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 004, 007, 012, 015
- **La usan:** 016, 017 (solo lectura)

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| ActaEntrega | obra, PDF, generada por, fecha, conformidad (usuario, fecha, IP, User-Agent) |
| ResumenFinal | obra, PDF, totales por concepto y moneda |
| CalificacionEstudio | obra, cliente, puntaje, comentario |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Condiciones del acta? → **Todo cerrado** (CA-1.1).
- ¿Conformidad con observaciones? → **Sí**, quedan como reclamos de garantía (CA-4.4).
- ¿Reclamos abiertos al vencer? → **La obra no se cierra** (CA-6.2).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): condiciones del acta, conformidad con observaciones |
