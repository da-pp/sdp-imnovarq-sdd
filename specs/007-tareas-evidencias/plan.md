# Plan técnico 007: Tareas y evidencias

- **Estado:** Aprobado (15/12/2026)
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-15

## 1. Enfoque general
Un módulo nuevo `tareas` en el backend lleva el ciclo de ejecución: envío de asignaciones, aceptación, inicio, entrega con fotos, revisión, bloqueo, reasignación, galería, avance y la lista "a pagar". Las tareas siguen en la tabla `tareas` de la 006, que se amplía con columnas y tablas nuevas. La 007 reemplaza los puertos nulos que dejaron la 001, la 004, la 005 y la 006 con un `TareasPuertosModule` que solo depende de Prisma, igual que `CronogramaPuertosModule`, para no crear ciclos. Lo que es edición del plan (unir, dividir, monto, reparto de ítems) entra como tipos nuevos del **lote de cambios** de la 006, que ya recalcula, valida, simula y avisa en una transacción. Las fotos usan la subida reanudable tus que ya existe; para eso se generaliza con un registro de entidades. De la 009, la 010 y la 015 se consulta por puertos con implementación nula (spec §9).

## 2. Contexto técnico
- **Lenguaje / versión:** TypeScript, NestJS (ESM) en el backend; Next.js en la web.
- **Dependencias principales:** Prisma, outbox propio (N-009, N-022), BullMQ (colas y jobs), `@tus/server` + `@tus/file-store`, sharp. En la web: compresión en canvas (`lib/subidas.ts`), `Deslizar`, `FotoProtegida`.
- **Almacenamiento:** PostgreSQL; archivos por `AlmacenamientoPort` (local o Drive), carpeta por obra.
- **Testing:** Vitest (unit al lado del código y e2e en `test/e2e/`); Playwright en la web, archivo por archivo (N-013).
- **Código existente afectado:** solo backend, salvo lo que dice "W" (web). Rutas relativas a `src/modules/` cuando no se aclara otra cosa.
  - **Cronograma:**
    - `cronograma/puertos/{puertos,implementaciones}.ts` y `cronograma/cronograma-puertos.module.ts`.
    - `cronograma/cambios/{cambios.service,esquemas,estado}.ts`.
    - `cronograma/alertas/alertas.service.ts`, `cronograma/vistas/gantt.ts`, `cronograma/hitos/hitos.service.ts`.
  - **Obras:**
    - `obras/puertos/puertos.ts`, `obras/acceso.ts`, `obras/consultas/consultas.service.ts`.
    - `obras/cancelacion/cancelacion.service.ts`.
  - **Cobros:** `cobros/puertos/puertos.ts`, `cobros/avance/avance.service.ts`.
  - **Archivos:** `archivos/{subidas,archivos.service,archivos.controller}.ts`.
  - **Permisos:** `permisos/matriz-base.ts`.
  - **Comunes:**
    - `src/common/puertos.ts`, `src/common/errores/codigos.ts`.
    - `src/infraestructura/infraestructura.module.ts`.
    - `auditoria`, `notificaciones-basicas/plantillas.ts`.
  - **Esquema:** `prisma/schema.prisma` (Tarea, TareaItem, Archivo).
  - **Web:**
    - W `lib/subidas.ts`.
    - W `app/(estudio)/obras/[id]/cronograma/*`.
    - W `app/(estudio)/mi-agenda/*`.
    - W `components/ui/deslizar.tsx`.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| I. El flujo arranca con el pago | Sí | Las tareas nacen con la obra, que nace de la seña. |
| II. Visibilidad en el backend | Sí | Cada perfil recibe una proyección distinta, y lo que queda fuera de su alcance responde 404. **Cliente, contacto y Diseñador:** solo fotos publicadas, sin montos, tareas, correcciones ni ubicación. **Administración:** sin fotos ni calificación. **Ubicación:** solo la Arquitecta. En la matriz, el contratista gana EDITAR parcial sobre `tareas`. |
| III. La arquitecta aprueba | Sí | Solo la aprobación con foto notifica al cliente y deja la tarea "a pagar", y solo la Arquitecta desbloquea. |
| IV. Trazabilidad | Sí | Asignaciones, rondas, revisiones, bloqueos y cambios de estado no se modifican después de escritos. Quedan auditados aprobaciones, montos, reasignaciones, uniones y divisiones. La máquina de estados de `estados.md` vive en el backend. |
| V. API primero | Sí | Todo pasa por la API y queda en OpenAPI. Las rutas de tus quedan fuera de OpenAPI, como hoy. |
| VI. Mobile-first e ids del cliente | Sí | Las pantallas del contratista, del cliente y de la aprobación son para celular. Tarea, evidencia, foto y pedido aceptan el id que manda el cliente, y todas las tablas llevan `updated_at`. |
| VII. Contexto argentino | Sí | Fechas con `hoyEnArgentina`; atraso y bloqueo en días de obra, con feriados y sábado de 5 h; pesos exactos. |
| VIII. Configurable | No (parcial) | El plazo de 24 h y los límites de fotos (20 por entrega, 10 MB) van por variable de entorno hasta la 020. Ver §10. |
| IX. Almacenamiento intercambiable | Sí | Todo pasa por `AlmacenamientoPort`, sin URLs firmadas ni enlaces de Drive. |
| X. Simple e identidad | Sí | Una acción principal por pantalla. El sello no tiene esquinas redondeadas y respeta "reducir movimiento". Áreas táctiles de 44 px. Lenguaje llano. |
| XI. Calidad | Sí | Unit de tabla para estados, avance, reparto y métricas; e2e por cada RF; un e2e dedicado a la visibilidad. |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
  subgraph T7[007 tareas]
    TP[TareasPuertosModule<br/>solo Prisma]
    ASG[asignacion: enviar, reasignar, candidatos]
    EJE[ejecucion: aceptar, rechazar, iniciar, bloquear]
    EVI[evidencias: fotos tus y entregas]
    REV[revision: aprobar, correcciones, calificar]
    GAL[galeria]
    PAG[a-pagar]
    JOB[job horario: recordatorio 24 h<br/>y horas de bloqueo]
    DOM[dominio puro]
  end
  subgraph C6[006 cronograma]
    LOTE[lote de cambios + unir/dividir/monto]
    ALE[alertas diarias]
    VIS[Gantt, línea de tiempo, mi-agenda]
  end
  TP -- EJECUCION_TAREAS --> VIS & ALE
  TP -- TAREAS_ASIGNADAS --> OBR[005 acceso, inicio, cancelación]
  TP -- AVANCE_CERTIFICADO --> COB[004]
  TP -- COMPROMETIDO.ejecutado --> OBR
  TP -- TAREAS_ABIERTAS --> USU[001 baja de contratista]
  EJE & REV -- outbox tareas.* --> AV[consumidor tareas-avisos]
  EJE -- tareas.bloqueada/desbloqueada --> LOTE
  REV -- en la transacción --> HITO[hito → cronograma.hito-aprobado]
  EVI --> ARCH[archivos: tus + registro de entidades]
  P9[(009 nulo)] -.-> EJE
  P10[(010 nulo)] -.-> ASG
  P15[(015 nulo)] -.-> EJE
```

**Backend, `src/modules/tareas/`:**
- **`dominio/`:** funciones puras, con tests de tabla.
  - `estados.ts`: transiciones y guardas de `estados.md`.
  - `avance.ts`: % ponderado y ejecutado.
  - `reparto.ts`: unir y dividir.
  - `montos.ts`: monto por defecto = Σ centavos(cantidad × costo de mano de obra).
  - `metricas.ts`: calificación promedio, % de correcciones y días de atraso.
- **`asignacion/`:**
  - Enviar asignaciones, una o todas.
  - Reasignar.
  - Candidatos con métricas (CA-2.1).
- **`ejecucion/`:**
  - Aceptar, con pedidos o "No necesito materiales"; rechazar.
  - Iniciar.
  - Bloquear y desbloquear.
- **`evidencias/`:**
  - Registra la entidad `tarea` en tus.
  - Fotos cargadas y todavía sin entregar.
  - Entregas por ronda.
  - Descarga según quién pide.
- **`revision/`:** aprobar (publica fotos, califica, aprueba el hito) y pedir correcciones.
- **`galeria/`:** cliente, contacto y Diseñador.
- **`pagos/`:** lista "a pagar" para Administración. Exporta `marcarPagadas(tx, tareaIds)` para la 010.
- **`avisos/`:** consumidores del outbox `tareas.*` y job horario de la cola `tareas`.
- **`puertos/`:** puertos nuevos con implementación nula.
  - `HABILITACION_CONTRATISTA` (010): `habilitado(usuarioId, fecha) → {ok, verificado: false}`.
  - `MATERIALES_TAREA` (009): `entregados(tareaId) → true`.
  - `INCIDENCIAS_TAREA` (015).
- **`tareas-puertos.module.ts`:** implementaciones reales de los puertos de otros módulos.

**Cómo se reemplazan los puertos:**

| Puerto | Hoy | Con la 007 |
|---|---|---|
| `EJECUCION_TAREAS` (006) | Nulo. | Real. El tipo `EstadoEjecucion` pasa al enum `EstadoTarea`. Además, `fechasReales` (inicio real y aprobación), `avance` ponderado y `aceptadas`. |
| `TAREAS_ASIGNADAS` (005) | `contratistas` real; lo demás, nulo. | `todasAsignadasYAceptadas`: ninguna tarea en Planificada, Asignada ni Rechazada. `obrasDeContratista`: obras donde tiene una tarea Aceptada o posterior (CA-3.5). `cancelarAbiertas` → Cancelada. |
| `AVANCE_CERTIFICADO` (004) | Nulo. | Real (CA-11.1). |
| `COMPROMETIDO.montos().ejecutado` (005) | Ceros. | Ejecutado según CA-11.4. `comprometido` y `gastos` siguen en cero (009 y 012). |
| `TAREAS_ABIERTAS` (001) | Nulo. | Tareas del contratista en estados de Asignada a Con correcciones. |
| `GENERADOR_TAREAS` (005) | Nulo y sin uso (N-024). | Se elimina: la propuesta inicial es de la 006 (CA-1.1). |
| `ENTREGAS_TAREA` y `DISPONIBILIDAD_CONTRATISTA` (006) | Nulos. | Sin cambios; los implementan la 009 y la 010. La 007 consulta la disponibilidad en candidatos. |

**Cambios en código existente:**
- **Lote de la 006** (`cambios/esquemas.ts`, `cambios.service.ts`):
  - Tipos nuevos: `unir`, `dividir` y `monto`.
  - `asignarItems` pasa a recibir `{itemId, cantidad?}`.
  - `contratista` solo sobre una tarea Planificada; si ya fue enviada, responde 409 `REASIGNACION_REQUERIDA` (CA-2.4).
  - `eliminar` solo una tarea Planificada y sin asignaciones (las FK nuevas son `RESTRICT`).
  - `persistir` avisa también a las tareas Asignada y Aceptada aunque no haya línea base, y avisa los cambios de turno con las mismas fechas (CA-2.5).
- **Motor** (`cambios/estado.ts`): horas de la tarea = duración + horas perdidas por bloqueo (CA-8.4).
- **Alertas y Gantt:**
  - Atrasada: inicio planificado anterior a hoy y la tarea en Planificada, Asignada o Aceptada.
  - Por vencer: tarea En curso, Bloqueada o Con correcciones.
  - El Gantt suma estado real, `inicioReal`, `aprobadaEn` y `desvioRealDias`. Esto cierra el H3 de la 006 (N-026).
- **Hitos:** la aprobación del hito se extrae para usarla dentro de la transacción de aprobación de la tarea (006 S1). La aprobación manual se rechaza si el hito es de una tarea todavía no aprobada.
- **Obras:**
  - `avancePct` y `avancePromedioPct` dejan de ser `null`.
  - La cancelación de la obra pasa a ser un consumidor `tareas` de `obra.cancelada` (como recomendó N-020), con `cancelarAbiertas` idempotente.
- **Cobros:** un consumidor nuevo `cobros-avance` de `tareas.aprobada` reevalúa `ALERTA_EJECUTADO`.
- **Archivos:** `RegistroEntidadesArchivo` (§5.3). El relevamiento se registra sin cambiar su comportamiento.
- **Web:**
  - "Enviar asignaciones" y "Reasignar" en el Gantt.
  - Unir y dividir desde el panel.
  - Mis tareas, detalle, aceptar, entregar y corregir: para celular.
  - Revisión con visor, sello y Deslizar.
  - Galería del cliente.
  - "A pagar" en Administración.
  - Lector EXIF mínimo, W `lib/exif.ts`.

## 5. Modelo de datos
Una migración, `20261216xxxxxx_tareas_evidencias`.

### 5.1 Enums
- `estado_tarea`: PLANIFICADA, ASIGNADA, ACEPTADA, RECHAZADA, EN_CURSO, BLOQUEADA, EN_REVISION, CON_CORRECCIONES, APROBADA, PAGADA, CANCELADA.
- `respuesta_asignacion`: ACEPTADA, RECHAZADA, REASIGNADA, CANCELADA.
- `resultado_revision`: APROBADA, CON_CORRECCIONES.
- `origen_metadato_foto`: EXIF, DISPOSITIVO, SERVIDOR.

### 5.2 Cambios en tablas de la 006
- **`tareas`**: columnas nuevas.
  - `estado estado_tarea NOT NULL DEFAULT 'PLANIFICADA'`.
  - `monto_contratista numeric(14,2)?` y `monto_editado bool DEFAULT false`. Mientras no esté editado, el monto se recalcula cuando cambian los ítems.
  - `partida_id uuid?`: tareas de encargo (CA-11.3).
  - `asignacion_vigente_id uuid?`.
  - `inicio_real timestamptz?`, `aprobada_en timestamptz?`, `pagada_en timestamptz?` (este último lo escribe la 010).
  - `version int` para el bloqueo optimista.
  - Índices: `(estado)` y `(contratista_previsto_id, estado)`.
  - `contratista_previsto_id` sigue siendo "el contratista de la tarea" (supuesto S1). Así el motor y las ocupaciones de la 006 no cambian.
- **`tareas_items`**:
  - Se agrega `cantidad numeric(12,3)`, completada con la cantidad del ítem, y después pasa a `NOT NULL` con `CHECK > 0`.
  - Se quita el UNIQUE sobre `item_presupuesto_id`; la PK `(tarea_id, item_presupuesto_id)` no cambia.
  - El servicio valida, bajo el candado del cronograma, que la suma de las cantidades por ítem no supere la cantidad del ítem. Es la excepción del §10.

### 5.3 Tablas nuevas
Todas llevan `created_at` y `updated_at`, y su id acepta el uuid del cliente.

| Tabla | Campos clave | Notas |
|---|---|---|
| `asignaciones_tarea` | tarea, contratista, `enviada_en`, `enviada_por`, `respuesta?`, `respondida_en?`, `motivo_rechazo?`, `sin_materiales?`, `recordatorio_enviado_en?`, `cerrada_en?`, `motivo_cierre?` | Una fila por envío; guarda el historial de reasignaciones (CA-9.2). Índices `(tarea_id, enviada_en)` y `(respuesta, enviada_en)` para el barrido de 24 h. |
| `pedidos_material_tarea` | asignación, tarea, `material varchar(200)`, `cantidad numeric(12,3)`, `unidad?`, `fecha_necesaria date`, `migrado_a_009 bool` | Texto libre hasta la 009 (CA-3.2). |
| `evidencias_tarea` | tarea, asignación, contratista, `ronda int` (UNIQUE con la tarea), `tipo ENTREGA/CORRECCION`, `comentario`, `entregada_en` | Una fila por ronda; no se modifica después de escrita. |
| `fotos_tarea` | tarea, `evidencia_id?` (null mientras no se entrega), `archivo_id` UNIQUE, `subida_por`, `tomada_en?`, `origen_fecha`, `latitud?`, `longitud?`, `precision_m?`, `origen_ubicacion?`, `recibida_en`, `publicada bool`, `publicada_en?` | Índice parcial sobre `publicada` para la galería. Las fotos sin entregar se pueden borrar; las entregadas no. |
| `revisiones_tarea` | tarea, `evidencia_id` UNIQUE, `resultado`, `comentario?` (obligatorio en correcciones), usuario, fecha | |
| `calificaciones_contratista` | `tarea_id` PK, contratista, `calidad`, `puntualidad`, `limpieza` (`smallint CHECK 1..5`), `atraso_dias`, usuario, fecha | Solo la ve la Arquitecta (recurso `calificacion-contratistas`). |
| `bloqueos_tarea` | tarea, `motivo`, `bloqueada_por`, `bloqueada_en`, `desbloqueada_por?`, `desbloqueada_en?`, `comentario_desbloqueo?`, `incidencia_id?` (015), `horas_perdidas numeric(8,2)`, `computado_hasta date?` | Índice parcial sobre los bloqueos abiertos; el job diario usa `computado_hasta` para no contar dos veces. |
| `cambios_estado_tarea` | tarea, `de?`, `a`, `motivo?`, contratista, `usuario_id?` (null = sistema), fecha | Igual que `CambioEstadoObra`. |

- **Planos (CA-1.2):** no tienen tabla propia; son `archivos` con `entidad = 'tarea-plano'`.
- **Permiso:** la migración de datos da `CONTRATISTA / tareas / EDITAR`, como hizo N-023 con el Diseñador.

### 5.4 Reglas de unir y dividir (S5)
Solo sobre tareas Planificada de la misma obra.

- **Unir:**
  - Suma las cantidades por ítem.
  - La tarea nueva hereda las dependencias con tareas de afuera; las dependencias entre las tareas unidas se quitan.
  - Si una sola de las tareas era hito, el hito se conserva; si eran hito dos o más, responde 409.
  - Duración: la suma, o el recálculo con `horasDe` si ninguna había sido ajustada a mano.
  - Monto: la suma de los montos.
- **Dividir:**
  - Al menos dos partes.
  - Por cada ítem, las partes tienen que sumar exactamente la cantidad que tenía la tarea; si no, 422 `CANTIDADES_NO_CUADRAN` con el detalle por ítem.
  - Las partes heredan predecesoras, sucesoras y contratista previsto, y el hito queda en la última.
  - Duración y monto se recalculan por parte. Si el monto estaba editado, se reparte en proporción al costo de mano de obra y la diferencia de redondeo va a la última parte, como en `repartirPlan`.

### 5.5 Avance y ejecutado
- **Peso de cada tarea** (CA-11.1, CA-11.3): Σ `precioDeItem(ítem) × cantidad asignada / cantidad del ítem`.
  - En las tareas de encargo, el precio de su partida.
  - Los ítems con material a cargo del cliente pesan solo por la mano de obra (como `precioDeItem`).
- **% de avance:** Σ peso de las tareas Aprobada y Pagada / Σ peso de todas las tareas, canceladas incluidas (CA-11.1: así no salta a 100 % al cancelar la obra; T046). Se redondea a 2 decimales; es `null` si no hay peso.
- **Base del ejecutado:** suma de las cuotas de la moneda sin la cuota «Saldo por cancelación» de la liquidación (T046).
- **Ejecutado** (CA-11.4): total aceptado del presupuesto, con imprevistos e IVA, × la fracción de avance, en centavos exactos con `decimal.ts`. Así queda en la misma base que el pagado.
- No se guarda en una columna: se calcula al leer.

## 6. Contratos / interfaces
Todos los endpoints van bajo el prefijo `/api/v1`.

- **Cada acción de estado:**
  - Lleva la `version` de la tarea; si no coincide, 409 `TAREA_MODIFICADA`.
  - Bloquea la fila con `SELECT … FOR UPDATE`.
  - Una transición no permitida responde 409 `TRANSICION_INVALIDA`.
  - Queda en `cambios_estado_tarea`.

| Endpoint | Perfil | Qué hace | Errores |
|---|---|---|---|
| `POST /obras/{id}/cronograma/cambios` (existe) con `unir`, `dividir`, `monto` y `asignarItems` con cantidad | Arq | RF-1, dentro del lote y con simulación. | CANTIDADES_NO_CUADRAN 422, REASIGNACION_REQUERIDA 409, más los de la 006. |
| `GET /obras/{id}/tareas?estado` | Arq; Adm (solo aprobadas o pagadas, sin fotos ni calificación) | Lista con estado, contratista, monto, fechas y ronda (T041). | NO_ENCONTRADO, SIN_PERMISO |
| `GET /tareas/{id}` | Arq; Cont asignado (CA-3.1: sin precios del presupuesto, con dirección y horarios); Adm (solo Aprobada o Pagada) | Detalle según quién pide. | 404 fuera de alcance |
| `POST/GET/DELETE /tareas/{id}/planos[/{archivoId}]` | Arq (GET también el Cont asignado) | Planos de la tarea (CA-1.2); hasta 10 MB, PDF o imagen. | ARCHIVO_INVALIDO, 413 |
| `GET /tareas/{id}/candidatos` | Arq | CA-2.1: métricas, disponibilidad y aviso de habilitación sin verificar. | |
| `POST /obras/{id}/tareas/enviar` `{tareaIds?}` | Arq | CA-2.0, 2.2 y 2.3. Responde `{enviadas[], noEnviadas[{tareaId, motivo, detalle}]}`. | TRANSICION_INVALIDA |
| `POST /tareas/{id}/reasignar` `{contratistaId, motivo, version}` | Arq | RF-9 y CA-2.4. | CONTRATISTA_NO_HABILITADO 422, CONFLICTO_CONTRATISTA 409 |
| `GET /mis-tareas?estado` | Cont | Sus tareas; arriba las que esperan respuesta. | |
| `POST /tareas/{id}/aceptar` `{version, sinMateriales}` o `{version, pedidos[]}` | Cont | CA-3.2 y 3.5. | VALIDACION, TRANSICION_INVALIDA |
| `POST /tareas/{id}/rechazar` `{version, motivo}` | Cont | CA-3.3. | VALIDACION |
| `POST /tareas/{id}/iniciar` `{version}` | Cont | CA-4.1 y 4.2. | TRANSICION_INVALIDA, MATERIALES_NO_ENTREGADOS 409 (con la 009) |
| tus `/archivos/subidas` con `entidad = tarea` | Cont (su tarea En curso o Con correcciones) | CA-5.1 y 5.3. La foto lleva metadatos en tus. | 413, 415, 403 |
| `GET /tareas/{id}/fotos` · `GET …/{fotoId}[/miniatura]` · `DELETE …/{fotoId}` | Arq (todas, con ubicación); Cont (las suyas, sin ubicación) | Fotos por ronda. Solo se borran las sin entregar. | NO_ENCONTRADO |
| `POST /tareas/{id}/entregas` `{id, version, comentario, fotoIds[]}` | Cont | CA-5.2 y 7.1: ronda n; idempotente por id. | FOTO_REQUERIDA 422, VALIDACION |
| `POST /tareas/{id}/aprobar` `{version, publicar[], calificacion}` | Arq | CA-6.2, 6.3 y 6.5, y el hito. | VALIDACION |
| `POST /tareas/{id}/pedir-correcciones` `{version, comentario}` | Arq | CA-6.4. | VALIDACION |
| `POST /tareas/{id}/bloquear` `{version, motivo}` | Cont (su tarea) o Arq | CA-8.3 y 8.4. | VALIDACION, TRANSICION_INVALIDA |
| `POST /tareas/{id}/desbloquear` `{version, comentario?}` | Solo Arq | CA-8.3. | SIN_PERMISO |
| `GET /obras/{id}/galeria?etapaId&limite&antesDe` · `GET …/galeria/etapas` · `GET …/galeria/{fotoId}[/miniatura]` · `GET …/galeria/contratistas/{usuarioId}/foto` | Cli, contacto, Dis, Arq | RF-10. | NO_ENCONTRADO |
| `GET /tareas/a-pagar?contratistaId` | Adm, Arq | Tareas Aprobada con monto, obra, contratista y fecha de aprobación; sin fotos. | |

**Errores nuevos:**
- CONTRATISTA_NO_HABILITADO 422
- REASIGNACION_REQUERIDA 409
- TAREA_MODIFICADA 409
- FOTO_REQUERIDA 422
- MATERIALES_NO_ENTREGADOS 409
- CANTIDADES_NO_CUADRAN 422

**Eventos del outbox.** Todos tienen consumidor (N-022).

| Tópico | Clave | Consumidor | Efecto |
|---|---|---|---|
| `tareas.asignaciones-enviadas` | `envio-<id>` | `tareas-avisos` | Un email por contratista con todas sus tareas (TAREA_ASIGNADA). |
| `tareas.aceptada` · `tareas.rechazada` | `tarea-<id>` | `tareas-avisos` | Aviso a la Arquitecta. |
| `tareas.entregada` | `tarea-<id>` | `tareas-avisos` | TAREA_EN_REVISION a la Arquitecta. |
| `tareas.aprobada` | `tarea-<id>` | `tareas-avisos`, `cobros-avance` | AVANCE_OBRA al cliente (respeta su preferencia), TAREA_A_PAGAR a Administración, TAREA_APROBADA al contratista; además, la alerta de ejecutado. |
| `tareas.con-correcciones` | `tarea-<id>` | `tareas-avisos` | Aviso al contratista. |
| `tareas.bloqueada` · `tareas.desbloqueada` | `tarea-<id>` | `cronograma` (recalcula), `tareas-avisos` | CA-8.1 a 8.3. |
| `tareas.reasignada` | `tarea-<id>` | `tareas-avisos` | TAREA_REASIGNADA al nuevo contratista y TAREA_RETIRADA al anterior (cierra el H13 de la 006). |
| `cronograma.tareas-movidas` (existe) | `cronograma-<obraId>` | `cronograma-avisos` | Ahora también avisa a Asignada y Aceptada sin línea base (CA-2.5). |
| `obra.cancelada` (existe) | `obra-<id>` | `tareas` (nuevo) | Pasa a Cancelada las tareas abiertas. |
| `cronograma.hito-aprobado` (existe) | `hito-<cuotaId>` | `cobros-hitos` | Lo emite ahora la aprobación de la tarea hito. |

**Job horario de la cola `tareas`:**
- **Recordatorio de 24 h:** marca condicional `UPDATE … WHERE recordatorio_enviado_en IS NULL`, así sale una sola vez por asignación. Manda TAREA_RECORDATORIO al contratista y TAREA_SIN_RESPUESTA a la Arquitecta.
- **Bloqueos:** una vez por día de obra suma las horas perdidas de los bloqueos abiertos y recalcula.

**Notificaciones:** solo email (`NOTIFICADOR`) hasta la 018. Los TipoMensaje nuevos van en `common/puertos.ts` y las plantillas en `notificaciones-basicas`.

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 (CA-1.1 a 1.3) | `dominio/reparto.ts` (también los montos); `unir`, `dividir`, `monto` y `asignarItems` en el lote; planos | **Unit de tabla:** reparto exacto con 3 decimales, faltante o sobrante da error; monto por defecto. **E2e `tareas-armado`:** unir y dividir dentro del lote y en la simulación; 422 con detalle; rechazo sobre tareas ya enviadas; planos (413, visibles para el contratista asignado y no para otro). **E2e `tareas-visibilidad`:** ningún JSON que reciba el cliente tiene `monto`. |
| RF-2 (CA-2.0 a 2.5) | `asignacion/`, `HABILITACION_CONTRATISTA`, `dominio/metricas.ts`, `persistir` ampliado | **Unit:** métricas; habilitación simulada en false con su motivo. **E2e:** el previsto no notifica; enviar todas; envío parcial con detalle del conflicto de turnos; un email por contratista; cambiar el previsto de una tarea enviada da 409; un cambio de fecha o de modalidad avisa sin cambiar el estado. |
| RF-3 (CA-3.1 a 3.5) | `ejecucion/aceptar` y `rechazar`, `pedidos_material_tarea`, `TAREAS_ASIGNADAS`, job horario | **E2e:** el contratista ve el detalle con dirección pero la carpeta da 404 hasta aceptar; aceptar sin pedidos ni "no necesito" da 400 VALIDACION; rechazar con motivo avisa. Con `RelojFalso`: a las 23:59 h no pasa nada, a las 24 h sale un recordatorio y en la segunda corrida ninguno; una reasignación vuelve a contar desde cero. |
| RF-4 (CA-4.1, 4.2) | `ejecucion/iniciar`, `MATERIALES_TAREA` | **Unit** de la guarda. **E2e:** obra pendiente de inicio da 409; con la obra en curso, la tarea pasa a En curso y guarda `inicio_real`; con el puerto simulado en false, MATERIALES_NO_ENTREGADOS. |
| RF-5 (CA-5.1 a 5.3) | registro tus `tarea`, sharp sin EXIF, `fotos_tarea`, W `lib/exif.ts` | **E2e tus:** cortar y retomar la subida; 413, 415 y 403. Entrega sin fotos da 422. Los metadatos quedan guardados y el archivo servido no tiene EXIF. **Unit W:** lector EXIF con JPEG de prueba, con y sin GPS. |
| RF-6 (CA-6.1 a 6.6) | `revision/`, `calificaciones_contratista`, hito dentro de la transacción | **E2e:** aprobar publica solo las fotos elegidas, avisa a cliente, Administración y contratista, la tarea aparece en "a pagar" y el hito y la cuota quedan habilitados; una calificación de 0 o 6 da 400 VALIDACION; nadie más que la Arquitecta ve calificación ni ubicación; las correcciones no le llegan al cliente. **Playwright:** visor, destildar una foto, Deslizar y sello con reduced motion. |
| RF-7 (CA-7.1, 7.2) | `entregas` desde Con correcciones (ronda n+1) | **E2e:** ciclo de dos rondas. **Unit y e2e:** el % de correcciones sube en candidatos. |
| RF-8 (CA-8.1 a 8.4) | `bloquear` y `desbloquear`, `bloqueos_tarea`, job, consumidor `cronograma`, `INCIDENCIAS_TAREA` | **Unit:** horas perdidas por día de obra, con feriados y sábado de 5 h. **E2e:** el contratista bloquea con motivo; si intenta desbloquear, 403; al día siguiente las sucesoras se corren; al desbloquear vuelve a En curso y recalcula. |
| RF-9 (CA-9.1, 9.2) | `reasignar`, `asignaciones_tarea` | **E2e:** reasignar desde cada estado permitido y con la obra suspendida; los dos contratistas reciben aviso; el anterior pierde el acceso; el nuevo no ve las rondas anteriores; desde Aprobada da 409. |
| RF-10 (CA-10.1 a 10.3) | `galeria/` | **E2e:** orden y filtro por etapa; del contratista solo nombre, apellido y foto; sin ubicación; el Diseñador ve lo mismo; Administración recibe 403. **Playwright** en celular. |
| RF-11 (CA-11.1 a 11.4) | `dominio/avance.ts`, puertos de avance y ejecutado, Gantt y alertas | **Unit de tabla:** ítems repartidos, material a cargo del cliente, encargos, sin peso da `null`, ejecutado con imprevistos e IVA. **E2e:** el mismo valor en ejecutado vs. pagado, en el resumen, en `GET /obras` y en la línea de tiempo; desvío real en el Gantt; la alerta de atrasadas no se repite. |
| Transversales | `dominio/estados.ts`, outbox, tus del relevamiento | **Unit:** toda transición fuera de `estados.md` se rechaza. **E2e `tareas-visibilidad`:** los 6 perfiles y el contacto contra cada endpoint. Los eventos de una misma tarea llegan en orden. El e2e del relevamiento (002) sigue en verde. |

## 8. Alternativas consideradas
- **Todo dentro del módulo `cronograma`:** descartada. Lo vuelve un módulo gigante, y la 009, la 010 y la 015 dependen de la ejecución, no del Gantt.
- **Una columna `contratista_id` aparte de `contratista_previsto_id`:** descartada. Duplica la lógica de ocupaciones y conflictos del motor; la spec ya trata el cambio de previsto sobre una tarea enviada como reasignación (CA-2.4).
- **Una tabla `alcance_tarea` para dejar intacta `tareas_items`:** descartada. Habría dos fuentes de verdad del alcance; es mejor quitar el UNIQUE.
- **La asignación como columnas de la tarea:** descartada. Se pierde el historial de reasignaciones (CA-9.2) y "una vez por asignación" (CA-3.4) queda frágil.
- **Multipart de 10 MB, como el checklist:** descartada. CA-5.1 exige que la subida se pueda retomar, y tus ya existe.
- **Leer el EXIF en el servidor:** descartada. La compresión del celular lo borra antes de que llegue. La alternativa es `exifr` en la web si no queremos mantener un lector propio.
- **URLs firmadas o enlaces de Drive:** descartada. No existen hoy y saltearían el control por perfil y la constitución IX.
- **Un job diferido de 24 h por asignación (delay de BullMQ):** descartada. Hay que cancelarlo al responder o reasignar y es más difícil de probar; el barrido horario idempotente se equivoca como mucho en 59 minutos.
- **Sumar las horas del bloqueo recién al desbloquear:** descartada. No cumple "el cronograma se mueve" mientras la tarea está bloqueada (CA-8.1).
- **Guardar el % de avance en una columna:** descartada. Calcularlo al leer es barato y nunca queda desincronizado.
- **Ejecutado = suma de los precios de los ítems, sin imprevistos ni IVA:** descartada por el usuario (CA-11.4).

## 9. Riesgos y mitigaciones
- **La regla 7 no se verifica hasta la 010.** La pantalla muestra "Habilitación sin verificar" y el puerto ya queda listo para la 010.
- **Generalizar tus toca la 002.** El relevamiento se registra con su lógica actual y su e2e tiene que seguir en verde.
- **iOS: HEIC y GPS.**
  - Con `capture=environment`, iOS entrega JPEG; si llega un HEIC, la API responde 415 con un mensaje claro.
  - Si no hay GPS en el EXIF, se usa la ubicación del dispositivo.
- **La fecha de la foto se puede falsificar.** Se guarda también `recibida_en` del servidor, y la Arquitecta ve las dos.
- **Carga sobre la API con Drive en la galería.** Miniaturas WebP, paginación y `Cache-Control: private`.
- **Concurrencia** (por ejemplo, el contratista entrega mientras la Arquitecta reasigna). `version` más `FOR UPDATE`, y el candado de la 006 en los recálculos.
- **Una tarea en curso atrasada no empuja a sus sucesoras** (solo los bloqueos lo hacen). Las alertas de CA-11.2 y el desvío real en el Gantt la hacen visible. Es el supuesto S7.
- **Borrado en cascada del `eliminar` de la 006.** Solo se elimina una tarea Planificada y sin asignaciones; las FK nuevas son `RESTRICT`.
- **Privacidad de la ubicación.** Nunca va a logs ni a telemetría (en los logs, solo ids), solo la ve la Arquitecta y el archivo servido no lleva EXIF.
- **Ruido de emails en un envío masivo.** Un solo email por contratista en cada envío.

## 10. Excepciones a la constitución
- **VIII (configurable):** las 24 h del recordatorio y los límites de fotos (20 por entrega, 10 MB) van por variable de entorno hasta que la 020 los integre a la configuración. Es el mismo precedente que N-010 y la 006.
- **Migración no puramente aditiva:** quitar el UNIQUE de `tareas_items.item_presupuesto_id` y agregar `cantidad NOT NULL`, completada antes, no rompe datos. Sin ese cambio no se puede dividir un ítem entre tareas (CA-1.1).

## 11. Supuestos de diseño
- **S1. Contratista único por tarea.** `contratista_previsto_id` es el previsto mientras la tarea está Planificada y el contratista asignado desde el envío.
- **S2. Envío y estado de la obra.**
  - Se envía y se reasigna con la obra pendiente de inicio, en curso o suspendida (CA-9.1).
  - Con la obra suspendida el contratista igual puede aceptar o rechazar, y la Arquitecta revisar y aprobar.
  - El hito que dispara una tarea no exige obra en curso.
- **S3. Rechazo y reenvío.** Después de un rechazo se puede volver a enviar al mismo contratista, como una asignación nueva (CA-3.3).
- **S4. Fecha de los pedidos.** No se valida contra el cronograma.
- **S5. Unir y dividir.** Las reglas del §5.4.
- **S6. Galería.** Cliente, contacto y Diseñador ven lo mismo (CA-10.3).
- **S7. Bloqueo.** El job diario suma las horas de cada día de obra bloqueado y recalcula (CA-8.4). Una tarea en curso atrasada no se reprograma sola.
- **S8. Métricas.**
  - % de correcciones y días de atraso según CA-7.2.
  - El atraso se fija al aprobar y va con la calificación.
- **S9. Límites de fotos.** Los del §6 de la spec.
- **S10. Notificaciones.** Solo email hasta la 018.
- **S11. De Aprobada a Pagada.** Lo hace la 010; la 007 solo lista "a pagar" y exporta `marcarPagadas`.
- **S12. Hitos.** Al aprobar la tarea se aprueba su hito. La aprobación manual de la 006 sigue para los hitos de etapa.
- **S13. Avance sin peso.** El avance cuenta solo ítems vinculados a alguna tarea; si no hay peso, es `null`.

## 12. Notas de implementación (T038)
- **Eventos nuevos:** `tareas.asignaciones-enviadas`, `tareas.aceptada`, `tareas.rechazada`, `tareas.bloqueada`, `tareas.desbloqueada`, `tareas.entregada`, `tareas.aprobada`, `tareas.con-correcciones` y `tareas.reasignada`. Los consume `tareas-avisos` (emails). Además: `cronograma` consume `tareas.bloqueada` y `tareas.desbloqueada` para recalcular; `cobros-avance` consume `tareas.aprobada` para revisar la alerta de ejecutado; `tareas` consume `obra.cancelada` y pasa las abiertas a Cancelada (la cancelación ya no llama al puerto, N-020).
- **Cola y barrido:** cola BullMQ `tareas` con un repetible `5 * * * *` que manda los recordatorios sin respuesta (CA-3.4) y suma las horas de los días bloqueados (CA-8.4).
- **Variables de entorno:** `TAREAS_HORAS_RECORDATORIO` (24), `TAREAS_FOTOS_POR_ENTREGA` (20) y `TAREAS_FOTO_MAX_BYTES` (10 MB). Pasan a parámetros del estudio con la 020.
- **Puertos:** `TareasPuertosModule` (solo Prisma) da EJECUCION_TAREAS, AVANCE_CERTIFICADO y COMPROMETIDO; TAREAS_ASIGNADAS sigue en CronogramaPuertosModule y TAREAS_ABIERTAS en la infraestructura. Se quitó GENERADOR_TAREAS.
- **Fotos:** suben por tus (`entidad = tarea`); la web genera el `fotoId`, lee fecha y GPS del original antes de comprimir y los manda como metadatos. El servidor reencoda sin EXIF y guarda una miniatura. La ubicación no va a logs.
- **Web:** el contratista entra por `/mis-tareas`; la Arquitecta revisa en `/obras/{id}/tareas` y opera envíos, reasignación, monto, planos, unir y dividir desde el panel del Gantt; el cliente ve `/mi-obra/galeria` (Dis y Arq, la pestaña Fotos de la carpeta); Administración, `/administracion/a-pagar`.
- **Ajustes de la verificación (T040–T044):** monto e ítems solo se editan en Planificada o Rechazada (los planos, hasta Aprobada); `GET /obras/{id}/tareas` alimenta la lista de la web; la galería se pagina con `?limite` (60 por defecto, hasta 200) y `?antesDe=<fotoId>`; la web retoma una subida a medias con una huella del original (tarea, nombre, tamaño y fecha del archivo) y el mismo `fotoId`.
- **Ajustes de la segunda verificación (T046–T049):** las tareas canceladas cuentan en el denominador del avance y la base del ejecutado excluye la cuota «Saldo por cancelación» (§5.5); `GET /obras/{id}/galeria/etapas` da las etapas con fotos publicadas y la web filtra con `?etapaId`; el orden y el corte de la galería van en SQL.
- **Playwright:** la suite completa supera el límite de 20 ingresos por ventana de `THROTTLE_LIMITE_AUTH`; correrla por lotes limpiando `limite:*` en Redis.
