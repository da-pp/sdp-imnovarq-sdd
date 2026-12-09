# Spec 006: Cronograma (Gantt)

- **Estado:** Aprobado (09/12/2026)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `006-cronograma-gantt`

## 1. Resumen
Generar el cronograma de cada obra desde el presupuesto, respetando días hábiles, turnos, dependencias, materiales y la disponibilidad de los contratistas entre obras, y mostrar a cada perfil la vista que necesita.

## 2. Contexto y motivación
- **Fuentes:** MVP §8 completo, §3.1, §12.4, §16.3 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | Vista |
|---|---|
| Arquitecta | Gantt editable + calendario semanal de todas las obras |
| Cliente | Línea de tiempo por etapas, % de avance, hitos, fecha estimada |
| Contratista | Agenda por día de sus tareas |
| Administración | Hitos de cobro y fechas de cuotas |
| Diseñador | Fecha estimada y etapas de sus obras (lectura) |

## 4. Historias de usuario
- **HU-1:** Generar el cronograma (→ RF-1)
- **HU-2:** Calendario y horarios (→ RF-2)
- **HU-3:** Dependencias (→ RF-3)
- **HU-4:** Materiales en el cronograma (→ RF-4)
- **HU-5:** Contratista en varias obras (→ RF-5)
- **HU-6:** Gantt editable (Arquitecta) (→ RF-6)
- **HU-7:** Línea base (→ RF-7)
- **HU-8:** Etapas para el cliente (→ RF-8)
- **HU-9:** Hitos ligados a cuotas (→ RF-9)
- **HU-10:** Agenda del contratista (→ RF-10)
- **HU-11:** Alertas (→ RF-11)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Duración = cantidad / rendimiento, en jornadas de 8 h, ajustable.
2. Dependencias fin a inicio con arrastre.
3. Días hábiles sin feriados; turnos fijos 08–12 y 14–18 de lunes a viernes, y un único turno de 08 a 13 los sábados (D-009).
4. Máximo 2 obras por contratista por día, una por turno.
5. Ninguna tarea inicia antes de sus materiales.
6. Línea base congelada al iniciar; nuevas líneas base solo con motivo.

### RF-1: Generar el cronograma

**Criterios de aceptación**
- **CA-1.1** Al crearse la obra, se propone una tarea por rubro y ambiente del presupuesto aceptado. Esta spec crea la **tarea** con lo necesario para planificar (rubro, ambiente, ítems, duración, modalidad, contratista previsto). La 007 le suma la ejecución (estados, evidencias, aprobación, fechas reales) y la agrupación fina.
- **CA-1.2** Duración en horas = Σ(cantidad / rendimiento) × 8. Si un ítem no tiene rendimiento, la tarea queda marcada "sin duración" y debo cargarla a mano.
- **CA-1.3** Puedo ajustar cada duración y elegir por tarea si ocupa un **turno** (4 h/día) o el **día completo** (8 h/día). Ejemplo, de lunes a viernes: 32 h en turno mañana = 8 días; en día completo = 4 días. Si hay un sábado en el medio, ese día suma 5 h (CA-1.6).
- **CA-1.4** Se propone un orden por etapa por defecto del rubro (Demolición → Instalaciones → Terminaciones…) que puedo cambiar.
- **CA-1.5** Cada tarea tiene una sola modalidad (turno mañana, turno tarde o día completo). Para combinar modalidades se divide en dos tareas.
- **CA-1.6** El sábado, las tareas de turno mañana y de día completo trabajan las 5 h del único turno (08 a 13). Las de turno tarde no trabajan ese día.
- **CA-1.7** Puedo marcar una tarea como **ruidosa**. Una tarea ruidosa solo ocupa los turnos que caen dentro de las franjas en que el reglamento del edificio permite ruido (ver CA-2.3).
- **CA-1.8** El cronograma está **armado**, condición para iniciar la obra (spec 005, CA-5.1), cuando toda tarea tiene fecha de inicio y duración. El contratista asignado lo controla la 007.

### RF-2: Calendario y horarios

**Criterios de aceptación**
- **CA-2.1** Días de obra: lunes a viernes y sábados por la mañana; se saltean domingos y feriados. Los feriados nacionales vienen cargados, y Sistema los mantiene en una pantalla simple (alta, edición y baja). La spec 020 la integra a su configuración.
- **CA-2.2** Turnos fijos de lunes a viernes: mañana 08:00–12:00 y tarde 14:00–18:00; el margen de 2 h no es configurable.
- **CA-2.3** Los horarios permitidos de la ficha técnica recortan los turnos disponibles de la obra. La ficha guarda además, en forma estructurada, las **franjas en que se permite ruido** según el reglamento del edificio; las tareas ruidosas solo van en esas franjas (por ejemplo, si no se permite ruido a la mañana, una demolición solo puede ir a la tarde).
- **CA-2.4** Los sábados hay un único turno de 08:00 a 13:00 (5 h). Ese día un contratista puede estar en una sola obra, y el reglamento del edificio puede excluir el sábado.

### RF-3: Dependencias

**Criterios de aceptación**
- **CA-3.1** Puedo crear dependencias fin a inicio entre tareas arrastrando de una barra a otra.
- **CA-3.2** Si una tarea se atrasa o se mueve, se mueven todas las que dependen de ella.
- **CA-3.3** El sistema impide dependencias circulares.

### RF-4: Materiales en el cronograma

**Criterios de aceptación**
- **CA-4.1** Una tarea no puede iniciar antes de la fecha de entrega de sus materiales (spec 009).
- **CA-4.2** Si una entrega se atrasa, la tarea se mueve y arrastra a sus dependientes; se notifica a los afectados.

### RF-5: Contratista en varias obras

**Criterios de aceptación**
- **CA-5.1** Un contratista puede tener como máximo 2 obras el mismo día, una por turno.
- **CA-5.2** Si su tarea ocupa el día completo o se extiende más allá de su turno, no se le habilita otra obra ese día.
- **CA-5.3** El sistema bloquea la asignación o el movimiento del Gantt que viole esta regla y muestra el conflicto (qué obra, qué tarea, qué día).

### RF-6: Gantt editable (Arquitecta)

**Criterios de aceptación**
- **CA-6.1** Veo barras por tarea agrupadas por etapa, con dependencias, contratista y estado.
- **CA-6.2** Puedo arrastrar barras para moverlas y estirarlas para cambiar duración; el sistema valida reglas (RF-2 a RF-5) en vivo.
- **CA-6.3** Se resalta la ruta crítica.
- **CA-6.4** Con la obra en curso veo línea base contra real y días de desvío por tarea y por obra.
- **CA-6.5** Tengo además un calendario semanal con todas mis obras, citas y entregas.

### RF-7: Línea base

**Criterios de aceptación**
- **CA-7.1** Se congela al iniciar la obra.
- **CA-7.2** Se genera una nueva ante un adicional aprobado o una suspensión, con motivo obligatorio; las anteriores quedan en el historial. En una suspensión, al reanudar la obra las tareas pendientes se corren tantos días hábiles como duró la suspensión, y la línea base nueva lleva el motivo de la reanudación.
- **CA-7.3** El cliente ve la nueva fecha estimada y la razón del cambio.

### RF-8: Etapas para el cliente

**Criterios de aceptación**
- **CA-8.1** Se generan agrupando rubros por su etapa por defecto.
- **CA-8.2** Puedo renombrar, reagrupar y mover inicio y fin de cada etapa.
- **CA-8.3** El cliente ve una línea de tiempo por etapas con % de avance, hitos y fecha estimada de fin, sin tareas internas.

### RF-9: Hitos ligados a cuotas

**Criterios de aceptación**
- **CA-9.1** Puedo marcar una tarea o etapa como hito y elegir cuál de las cuotas «por hito del cronograma» del plan habilita. El vínculo es con la cuota, no con el texto del hito.
- **CA-9.2** Al aprobarse el hito, se habilita la cuota (spec 004) y Administración lo ve.
- **CA-9.3** Administración ve los hitos de cobro y las fechas previstas de las cuotas.

### RF-10: Agenda del contratista

**Criterios de aceptación**
- **CA-10.1** El contratista ve una agenda o lista por día con sus tareas de todas sus obras (turno, dirección, horarios permitidos).

### RF-11: Alertas

**Criterios de aceptación**
- **CA-11.1** A la arquitecta: tarea que no inició en fecha o que está por vencer.
- **CA-11.2** Al contratista: el día anterior al inicio de cada tarea.
- **CA-11.3** A los contratistas afectados cuando se mueve su tarea; al cliente si cambia la fecha de fin.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
Ejecución de tareas (007). Partes diarios (fase 2).

## 9. Dependencias y supuestos
- **Depende de:** 003 (rendimientos), 004 (cuotas por hito), 005 (obra, ficha, inicio y suspensión). De la 007 (aprobación de tareas), la 009 (entregas) y la 010 (disponibilidad de contratistas) se consulta por puertos, con implementación nula hasta que existan.
- **La usan:** 004 (hitos), 018 (alertas)

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Tarea (planificación; la 007 le suma la ejecución) | obra, título, rubro, ambiente, ítems, inicio y fin planificados, duración en horas, modalidad (turno mañana / turno tarde / día completo), ruidosa, contratista previsto, es hito, cuota vinculada |
| Dependencia | tarea predecesora, tarea sucesora (fin a inicio) |
| LineaBase | obra, número, fecha, motivo, snapshot de fechas |
| Etapa | obra, nombre, orden, rubros, inicio, fin |
| Feriado | fecha, descripción |
| Franja de ruido (en la ficha técnica, 005) | día, desde, hasta |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Tarea partida en distintos turnos? → **No en el MVP**; se divide en dos tareas (CA-1.5).
- ¿Sábados? → **Sí, solo de 08:00 a 13:00** (CA-2.1, CA-2.4). Lectura de la respuesta "solo se trabaja de 8:00 a 13:00": el sábado es día de obra con un único turno de 5 h. Decisión D-009.

### Clarificaciones (2026-12-09, repaso contra 003-005)
- ¿Quién crea las tareas? → **La 006**, con los datos de planificación; la 007 les suma la ejecución (CA-1.1).
- ¿Reglamento de ruido? → **Franjas de ruido estructuradas en la ficha y tareas marcadas como ruidosas** (CA-1.7, CA-2.3).
- ¿Sábados? → Turno mañana y día completo trabajan 5 h; turno tarde no trabaja (CA-1.6).
- ¿Feriados? → **Tabla precargada con los nacionales y pantalla mínima para Sistema** (CA-2.1).
- ¿Cronograma armado? → Toda tarea con fecha de inicio y duración (CA-1.8).
- ¿Suspensión? → **Al reanudar se corren las pendientes** y queda una línea base nueva (CA-7.2).
- ¿Hitos y cuotas? → **Se elige la cuota** al marcar el hito (CA-9.1).
- ¿Diseñador? → Ve en lectura las etapas y la fecha estimada de sus obras.

### Clarificaciones (2026-12-09, plan)
- ¿Qué ve el contratista previsto antes de aceptar la tarea (007)? → **Solo sus turnos con nombre de obra y fecha**, sin ficha ni dirección.
- ¿Qué motivo ve el cliente cuando cambia la fecha de fin (CA-7.3)? → **Un texto por tipo** («Reprogramación por suspensión de la obra», «Adicional aprobado»); el motivo interno queda para el estudio.
- ¿«El día anterior» (CA-11.2)? → **El día de obra anterior**: el sábado para una tarea del lunes.
- ¿Hitos antes de la 007? → **La Arquitecta los aprueba a mano**; con la 007, aprobar la tarea hito lo dispara.
- ¿Encargos sin rubros? → **Una tarea por partida, sin duración** (se carga a mano).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): sin tareas partidas, sábados 08 a 13 |
| 2026-12-09 | Repaso contra 003-005 y decisiones del usuario (ver `repaso-previo.md`): tareas, ruido, sábados, feriados, armado, suspensión, hitos, diseñador; correcciones de texto |
| 2026-12-09 | Aprobada por el usuario |
| 2026-12-09 | Plan: el ejemplo de CA-1.3 aclara que vale de lunes a viernes |
| 2026-12-09 | Clarificaciones del plan: contratista previsto, motivo para el cliente, aviso del día anterior, hitos manuales, encargos |
