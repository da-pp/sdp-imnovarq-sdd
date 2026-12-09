# Spec 005: Obras, ficha técnica y checklist del cliente

- **Estado:** Aprobado
- **Fecha:** 2026-12-07
- **Rama sugerida:** `005-obras-ficha-checklist`

## 1. Resumen
Que cada obra tenga un lugar único (la "carpeta de obra") con su estado, ficha técnica, equipo asignado y checklist, y que el sistema haga cumplir las condiciones para iniciarla, suspenderla, cancelarla y cerrarla.

## 2. Contexto y motivación
- **Fuentes:** MVP §2 (etapas 3 y transversales), §3.1 Obra, §4 (reglas 1–3), §15.3, §15.6 (reglamento), maestro §5.2–5.4 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Todo |
| Diseñador | Obras asignadas: resumen, ficha técnica (fotos y reglamento), checklist en lectura |
| Cliente | Sus obras: resumen (estado, avance, fecha estimada, motivos visibles), checklist editable |
| Administración | Todas las obras en lectura (sin diseño) |
| Contratista | Dirección, horarios y reglamento de las obras donde tiene tareas |
| Sis | Solo el total del presupuesto de obras iniciadas |

## 4. Historias de usuario
- **HU-1:** Creación automática de la obra (→ RF-1)
- **HU-2:** Ficha técnica (Arquitecta) (→ RF-2)
- **HU-3:** Equipo de la obra (→ RF-3)
- **HU-4:** Checklist de datos del cliente (→ RF-4)
- **HU-5:** Iniciar la obra (Arquitecta) (→ RF-5)
- **HU-6:** Suspender y reanudar (→ RF-6)
- **HU-7:** Cancelar (→ RF-7)
- **HU-8:** Carpeta de obra y lista de obras (→ RF-8)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Solo la arquitecta da de alta (vía seña) e inicia obras (regla 1).
2. No se pasa a `En curso` sin diseño aprobado (cuando aplica) ni con tareas sin asignar (regla 3).
3. Transiciones según `.sdd/base/estados.md`.

### RF-1: Creación automática de la obra

**Criterios de aceptación**
- **CA-1.1** Al validarse la seña (004/RF-3) se crea la obra en `Pendiente de inicio` con: cliente, presupuesto aceptado, nombre (por defecto "<tipo> <barrio o calle>", editable, por ejemplo "Casa Belgrano"), dirección y datos del relevamiento.
- **CA-1.2** Se crean las carpetas fijas de Documentos (spec 017) y se archivan presupuesto, constancia de aceptación y comprobante de la seña.
- **CA-1.3** Se genera el checklist de datos del cliente (RF-4) y la propuesta de tareas y cronograma (specs 006 y 007).
- **CA-1.4** Solo la arquitecta puede iniciar, suspender o cancelar la obra (regla 1).

### RF-2: Ficha técnica (Arquitecta)

**Criterios de aceptación**
- **CA-2.1** Campos: dirección, superficie total y a intervenir, tipo de inmueble, piso y ascensor, tipo de estructura y estado previo, servicios (agua, luz, gas), zonas de acopio y descarga, horarios de trabajo permitidos, reglamento del edificio (horarios de ruido, carga y descarga, uso del ascensor), gremios requeridos, permisos municipales o del consorcio, meses de garantía (por defecto un parámetro), fotos del relevamiento y adjuntos.
- **CA-2.2** Se prellena desde el relevamiento (002/RF-5).
- **CA-2.3** Los horarios permitidos y el reglamento recortan los turnos del cronograma y las franjas de entrega (specs 006 y 009).
- **CA-2.4** Cada cambio queda en el historial.

### RF-3: Equipo de la obra

**Criterios de aceptación**
- **CA-3.1** Asigno un diseñador (opcional; si no hay, la obra se marca "sin diseño" y no exige diseño aprobado para iniciar).
- **CA-3.2** Los contratistas se asignan por tarea (spec 007); la obra muestra el equipo resultante.
- **CA-3.3** Al asignar, la persona recibe notificación y la obra aparece en su lista.

### RF-4: Checklist de datos del cliente

**Criterios de aceptación**
- **CA-4.1** Se genera con ítems por ambiente (heladera, lavarropas, horno, microondas, calefón, extractor y otros), cada uno con medidas, modelo y fecha límite. La arquitecta puede agregar, quitar y editar ítems.
- **CA-4.2** El cliente los completa desde su portal (con foto opcional).
- **CA-4.3** Se envían recordatorios automáticos antes de la fecha límite.
- **CA-4.4** Si falta un dato de un ambiente, la arquitecta no puede liberar la v1 del diseño de ese ambiente (spec 008).

### RF-5: Iniciar la obra (Arquitecta)

**Criterios de aceptación**
- **CA-5.1** El botón Iniciar muestra la lista de condiciones con su estado: diseño aprobado por el cliente (si la obra tiene diseño), todas las tareas asignadas y aceptadas, cronograma armado, seña validada.
- **CA-5.2** Si falta alguna, el botón está deshabilitado y cada condición pendiente lleva a la pantalla donde se resuelve.
- **CA-5.3** Al iniciar, la obra pasa a `En curso`, se congela la línea base del cronograma y se notifica al cliente, diseñador y contratistas.

### RF-6: Suspender y reanudar

**Criterios de aceptación**
- **CA-6.1** Suspendo con motivo (obligatorio); la obra pasa a `Suspendida`, las tareas en curso se pausan y se notifica a todos los participantes. El cliente ve el motivo que yo indique como visible.
- **CA-6.2** Una incidencia crítica me ofrece suspender con un clic (spec 015).
- **CA-6.3** Al reanudar, el cronograma se recalcula y se genera una nueva línea base con motivo.

### RF-7: Cancelar

**Criterios de aceptación**
- **CA-7.1** Puedo cancelar una obra en cualquier estado previo a `Finalizada`, con motivo obligatorio y confirmación reforzada (deslizar para confirmar).
- **CA-7.2** Las tareas abiertas se cierran como canceladas, se notifica a todos y el sistema calcula el saldo con el cliente, por moneda: lo cobrado contra lo ejecutado (tareas aprobadas valuadas a precio de presupuesto), las compras y encargos ya comprometidos y los gastos del cliente. Administración revisa el saldo propuesto y lo confirma. Al cancelar, las cuotas pendientes se anulan (las que están en validación esperan a Administración). Si el cliente debe, al confirmar se genera una cuota «Saldo por cancelación», ya habilitada, que el cliente paga como cualquier otra (comprobante, validación y recibo). Si el estudio devuelve, Administración registra la devolución (monto, medio, fecha y comprobante de su transferencia) y se emite una **constancia de devolución** numerada, que el cliente recibe por email y ve en Mis pagos. Al pagarse esa cuota o registrarse la devolución, la liquidación queda **saldada**; con saldo cero, queda saldada al confirmarla (N-017).

### RF-8: Carpeta de obra y lista de obras

**Criterios de aceptación**
- **CA-8.1** Cada obra tiene pestañas: Resumen, Presupuesto, Diseño, Cronograma, Tareas, Fotos, Pagos, Materiales, Incidencias, Documentos, Chat (según el perfil).
- **CA-8.2** El Resumen muestra estado, % de avance, ejecutado vs pagado, fecha estimada de fin, próximos hitos y pendientes.
- **CA-8.3** La lista de obras se filtra por estado y se ordena por fecha estimada de fin.
- **CA-8.4** La arquitecta ve un dashboard global: obras por estado, avance, atrasos, incidencias abiertas, cobros vencidos.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
Cronograma (006), tareas (007), diseño (008), cierre y garantía (019).

## 9. Dependencias y supuestos
- **Depende de:** 002, 003, 004
- **La usan:** 006 a 019

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Obra | id, nombre, cliente, presupuesto, adicionales, estado, fechas (creación, inicio, fin estimada, fin real), tiene diseño, diseñador, meses de garantía, motivo de suspensión o cancelación |
| FichaTecnica | obra, campos de RF-2, adjuntos |
| ItemChecklist | obra, ambiente, concepto, medidas, modelo, foto, fecha límite, estado |
| CambioEstadoObra | obra, de, a, motivo, visible para el cliente, usuario, fecha |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Obras sin diseñador? → **Sí**; la arquitecta marca la obra "sin diseño" y no se exige diseño aprobado para iniciar (CA-3.1).
- ¿Saldo al cancelar? → **Lo calcula el sistema** y lo confirma Administración (CA-7.2).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): obras sin diseñador, saldo al cancelar |
| 2026-12-07 | Aprobada por Dani |
