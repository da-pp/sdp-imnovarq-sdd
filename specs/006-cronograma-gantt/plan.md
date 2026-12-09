# Plan técnico 006: Cronograma (Gantt)

- **Estado:** Aprobado (09/12/2026)
- **Spec:** [spec.md](./spec.md) (aprobada el 09/12/2026)
- **Fecha:** 2026-12-09

## 1. Enfoque general
Un módulo nuevo `cronograma` en el backend con un **motor de cálculo puro** (sin Nest ni Prisma, con tests de tabla) que programa las tareas por **turno**: días hábiles, feriados, sábados de 5 h, franjas permitidas y de ruido de la ficha, dependencias fin a inicio, entregas de materiales y conflictos de contratista entre obras. Todo cambio de la Arquitecta entra como un **lote de cambios** que se simula o se guarda en una transacción: recalcula la obra completa, valida, persiste las fechas y los turnos ocupados, actualiza la fecha estimada de fin de la obra y emite los avisos. Los eventos de la obra (005) alimentan la generación, la línea base y la suspensión. Los hitos se vinculan por `cuotaId` y habilitan la cuota en cobros por el outbox. La 007, la 009 y la 010 entran por puertos con implementación nula. En la web, un Gantt propio (sin librería) para la Arquitecta y vistas por perfil.

## 2. Contexto técnico
- **Lenguaje / versión:** TypeScript; backend NestJS 12 ESM + Prisma 7 + Zod; web Next 16 + React 19 + openapi-fetch.
- **Dependencias principales:** las existentes. `@nestjs/outbox` (eventos), `@nestjs/bullmq` (job diario de alertas). **Ninguna dependencia nueva** (el Gantt es propio, ver §8).
- **Almacenamiento:** PostgreSQL; una migración aditiva `…_cronograma` (tablas nuevas, una columna en la ficha, datos de feriados y de permisos).
- **Testing:** Vitest unit (motor con tablas de casos), Vitest e2e con Testcontainers (`test/e2e/cronograma-*.e2e-spec.ts`), Playwright archivo por archivo (N-013).
- **Código existente afectado:**
  - `backend/src/modules/obras/puertos/puertos.ts` (CRONOGRAMA_ARMADO real; TAREAS_ASIGNADAS compuesto; GENERADOR_TAREAS queda nulo), `obras/creacion/creacion.service.ts` (deja de llamar al generador), `obras/ficha/esquemas.ts` y `ficha.service.ts` (`franjasRuido`, evento de horarios), `obras/consultas/pestanas.ts` (CRONOGRAMA para Diseñador y Administración), `obras/obras.module.ts` (exporta `AccesoObras`).
  - `backend/src/modules/cobros/puertos/puertos.ts` y `cobros/disparadores/disparadores.service.ts` (hito por `cuotaId`; consumidor de `cronograma.hito-aprobado`).
  - `backend/src/modules/permisos/matriz-base.ts` (Diseñador L en `cronograma-etapas-hitos`) y `.sdd/base/permisos.md`.
  - `backend/src/common/puertos.ts` (TipoMensaje), `common/errores/codigos.ts`, `notificaciones-basicas/plantillas.ts`, `app.module.ts`.
  - `web/app/(estudio)/obras/[id]/` (pestaña Cronograma), `web/app/(estudio)/mi-obra/`, `web/app/sistema/`, ficha.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| I. El flujo arranca con el pago | Sí | El cronograma nace con la obra, que nace de la seña validada |
| II. Visibilidad en el backend | Sí | Proyección por perfil en el backend: el cliente ve etapas, hitos y fechas, sin tareas ni costos; el diseñador, etapas y fecha; Administración, cuotas e hitos. Cambia la matriz (Diseñador L en etapas e hitos) y `pestanas.ts` |
| III. La arquitecta aprueba | Sí | Solo ella edita, aprueba hitos y crea líneas base |
| IV. Trazabilidad y auditoría | Sí | Líneas base inmutables con historial; auditoría de feriados, hitos, líneas base y generación manual |
| V. API primero | Sí | El motor vive en el backend; la web valida en vivo con `simular` y no duplica reglas |
| VI. Mobile-first, ids del cliente | Sí | Agenda del contratista y línea de tiempo del cliente pensadas para celular; las tareas aceptan uuid del cliente |
| VII. Contexto argentino | Sí | Feriados nacionales, zona horaria de Argentina (`hoyEnArgentina`) |
| VIII. Configurable | **No (parcial)** | Turnos fijos no configurables por decisión de la spec (CA-2.2, D-009). Ver §10 |
| IX. Almacenamiento | N/A | Sin archivos |
| X. Simple e identidad | Sí | Gantt propio con los tokens de la marca, sin radio, con «reducir movimiento» y edición por teclado |
| XI. Calidad | Sí | Motor con tests unitarios exhaustivos; e2e por RF; test de visibilidad por perfil |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
  subgraph Obras[005 obras]
    EV[obra.creada / iniciada / suspendida / reanudada / cancelada]
    FICHA[ficha: horarios y franjas de ruido]
  end
  subgraph Cron[006 cronograma]
    GEN[Generación] --> CAM[Cambios: lote + simular]
    CAM --> MOT[Motor puro]
    LB[Línea base] --> CAM
    VIS[Vistas por perfil]
    ALE[Alertas diarias + avisos]
    FER[Feriados ABM]
  end
  EV --> GEN & LB
  FICHA --> CAM
  FER --> CAM
  CAM -- cronograma.hito-aprobado --> COB[004 cobros: habilita cuota]
  CAM -- tareas-movidas / fin-cambiado --> ALE
  P7[(007 ejecución)] -.puerto.-> VIS & ALE
  P9[(009 entregas)] -.puerto.-> MOT
  P10[(010 disponibilidad)] -.puerto.-> CAM
```

**Backend `src/modules/cronograma/`:**
- `motor/` — `calendario.ts` (turnos del día), `programar.ts` (orden topológico y asignación de turnos), `ruta-critica.ts`, `dias-habiles.ts`. Funciones puras.
- `generacion/` — `reglas.ts` (agrupación por rubro y ambiente, duración Σq/r×8, etapas por defecto; puras) y el consumidor de `obra.creada`.
- `cambios/` — `CambiosCronograma`: lote de cambios (unión discriminada Zod), candado consultivo, recálculo, validación, persistencia, diff para avisos, `fechaFinEstimada`. Expone `RecalculoCronograma.recalcular(obraId, causa)` para orígenes externos (ficha, feriados, reanudación, 009).
- `linea-base/` — consumidores de `obra.iniciada` y `obra.reanudada`; alta manual con motivo.
- `hitos/` — marcar, aprobar, vista de hitos de cobro.
- `vistas/` — Gantt, línea de tiempo (cliente y diseñador), semana de la Arquitecta, agenda del contratista.
- `alertas/` — cola `cronograma`, job diario 07:00 (AR) y consumidores de avisos.
- `feriados/` — ABM para Sistema.
- `puertos/` — `ENTREGAS_TAREA` (009), `DISPONIBILIDAD_CONTRATISTA` (010), `EJECUCION_TAREAS` (007), con implementación nula.
- `CronogramaPuertosModule` (solo depende de Prisma): implementa CRONOGRAMA_ARMADO, HITOS y la parte de TAREAS_ASIGNADAS que ya se puede (contratistas previstos). Lo importan Obras y Cobros, sin ciclos.

**Consumo de los eventos de obra.** Hoy los cinco tópicos `obra.*` comparten la clave `obra-<id>` y no tienen consumidor: por N-022, uno sin consumidor retiene a los siguientes de la misma obra. La 006 consume los cinco (ver §6) y lo prueba con un e2e específico.

## 5. Modelo de datos
Una migración aditiva `2026121000xxxx_cronograma`:

- **`cronogramas`** — `obra_id` (PK, FK), `inicio_previsto` date (ancla antes de iniciar), `version` int (bloqueo optimista), `generado_en`, `recalculado_en`, `updated_at`.
- **`etapas`** — `id`, `obra_id`, `nombre`, `orden`, `inicio_manual` date?, `fin_manual` date?. Los rubros de la etapa se derivan de sus tareas.
- **`tareas`** — `id` uuid (acepta el del cliente), `obra_id`, `titulo`, `rubro_id`?, `ambiente_presupuesto_id`?, `ambiente` (texto copiado), `etapa_id`, `orden`, `duracion_horas` numeric(8,2)? (null = sin duración), `duracion_calculada` numeric(8,2)?, `duracion_ajustada` bool, `modalidad` enum `TURNO_MANANA | TURNO_TARDE | DIA_COMPLETO`, `ruidosa` bool, `contratista_previsto_id`? (FK usuarios), `no_antes_de` date? (restricción al arrastrar), `inicio` date?, `fin` date? (calculadas), `aviso_inicio_para` date?, `aviso_vence_para` date? (idempotencia de alertas), `version`, `created_at`, `updated_at`. Índices `(obra_id, orden)`, `(contratista_previsto_id, inicio)`. La 007 suma estado, evidencias y fechas reales.
- **`tareas_items`** — `tarea_id` (FK cascade), `item_presupuesto_id` (FK, **único**: un ítem en una sola tarea).
- **`dependencias_tarea`** — PK (`predecesora_id`, `sucesora_id`), CHECK distintas; índice en `sucesora_id`. Misma obra y sin ciclos: lo controla el servicio.
- **`ocupaciones_tarea`** — turnos materializados: `tarea_id`, `fecha`, `turno` (`M | T | S`), `horas`, `obra_id`, `contratista_id`?. PK (`tarea_id`, `fecha`, `turno`); índice (`contratista_id`, `fecha`). Sirven para conflictos entre obras, agenda, semana y alertas.
- **`hitos`** — `id`, `obra_id`, `tarea_id`? único, `etapa_id`? único (CHECK exactamente uno), `nombre`, `cuota_id` FK **único** `ON DELETE SET NULL`, `aprobado_en`?, `aprobado_por`?.
- **`lineas_base`** — `id`, `obra_id`, `numero` (único por obra), `tipo` (`INICIO | SUSPENSION | ADICIONAL`), `motivo`, `fecha`, `fin_estimado` date, `usuario_id`?, `origen` texto **único** (`INICIO`, `REANUDACION:<cambioEstadoId>`, `MANUAL:<uuid>`: idempotencia de consumidores), `snapshot` jsonb `{tareas:[{id,titulo,inicio,fin,horas}], etapas:[{id,nombre,inicio,fin}]}`.
- **`feriados`** — `fecha` date PK, `descripcion`, `created_at`, `updated_at`. Precarga de los nacionales 2026 y 2027 (`ON CONFLICT DO NOTHING`).
- **`fichas_tecnicas.franjas_ruido`** jsonb? — mismo esquema que `horariosPermitidos` (`{dias[], desde, hasta}`, hasta 14). `null` = sin restricción; `[]` = no se permite ruido.
- **Permisos** — migración de datos: Diseñador LEER en `cronograma-etapas-hitos` si no existe (no pisa lo editado por Sistema).
- `obras.fecha_fin_estimada` (existente) la actualiza cada recálculo, sin incrementar `obras.version`.

## 6. Contratos / interfaces

**Motor (puro).**
- `turnosDelDia(fecha, calendario, modalidad, ruidosa) → Turno[]`: lunes a viernes M (08–12) y T (14–18); sábado S (08–13, 5 h); domingos, feriados y días bloqueados, ninguno. Un turno queda si está **totalmente contenido** en una franja permitida del día (sin franjas, todos); si es ruidosa, además en una franja de ruido. Modalidad: turno mañana = M o S; turno tarde = solo T; día completo = M+T, o S el sábado. Si a un día completo solo le queda un turno, trabaja ese y bloquea al contratista todo el día.
- `programar({ancla, calendario, tareas[{id, horas, modalidad, ruidosa, noAntesDe?, entrega?, contratistaId?}], dependencias, ocupacionAjena}) → {tareas[{id, inicio, fin, turnos[], desplazadaPor}], fin, rutaCritica[], conflictos[]}`. Orden topológico (Kahn); ciclo → `DEPENDENCIA_CIRCULAR`. Cada tarea toma el turno más temprano ≥ max(ancla, noAntesDe, entrega) y posterior al último turno de sus predecesoras (granularidad de turno). Horas en centésimas enteras; el último turno puede quedar parcial pero se ocupa. Tarea sin duración y sus sucesoras quedan sin fechas. Horizonte de 3 años → `TAREA_SIN_TURNOS`. Conflicto = mismo contratista, misma fecha y turno, otra obra (el sábado, una sola obra). El motor informa, no nivela.
- `rutaCritica`: ruta conductora desde las tareas que terminan al final, hacia atrás por predecesoras sin hueco.
- `diasHabilesEntre`, `sumarDiasHabiles`.

**Endpoints** (prefijo `/api/v1`):

| Método y ruta | Perfil (permiso) | Qué hace | Errores |
|---|---|---|---|
| `GET /obras/{id}/cronograma` | Arquitecta (`cronograma-gantt` L) | Tareas por etapa, dependencias, contratista, estado (puerto 007), conflictos, ruta crítica, armado, versión, línea base vigente y desvíos | NO_ENCONTRADO |
| `POST /obras/{id}/cronograma/cambios` `{version, cambios[], simular?}` | Arquitecta (E) | Lote: `mover`, `duracion`, `modalidad`, `ruidosa`, `contratista`, `crear`, `eliminar`, `asignarItems`, `dependencia+/-`, `etapa` (renombrar, mover tarea, fechas), `marcarHito`, `quitarHito`, `inicioPrevisto`. Con `simular` no persiste | CRONOGRAMA_MODIFICADO, DEPENDENCIA_CIRCULAR, DEPENDENCIA_ENTRE_OBRAS, CONFLICTO_CONTRATISTA (409 con `{obra, tarea, fecha, turno}`), TAREA_SIN_TURNOS, CUOTA_NO_VINCULABLE, TRANSICION_INVALIDA |
| `POST /obras/{id}/cronograma/generar` | Arquitecta (E) | Genera si la obra no tiene tareas (obras previas a la 006) | CRONOGRAMA_YA_GENERADO |
| `GET /obras/{id}/cronograma/lineas-base` · `POST …` `{motivo}` | Arquitecta | Historial; alta manual por adicional (obra en curso) | TRANSICION_INVALIDA |
| `POST /obras/{id}/cronograma/hitos/{hitoId}/aprobar` | Arquitecta | Aprueba, audita, emite `cronograma.hito-aprobado` | HITO_YA_APROBADO, TRANSICION_INVALIDA |
| `GET /obras/{id}/cronograma/hitos-cobro` | Administración, Arquitecta | Cuotas por hito con fecha prevista (fin planificado), estado y monto como texto | |
| `GET /obras/{id}/cronograma/linea-de-tiempo` | Cliente, Contacto, Diseñador, personal (`cronograma-etapas-hitos` L) | Etapas, % de avance (puerto 007), hitos (no al diseñador), fin estimado y cambios con motivo | |
| `GET /cronograma/semana?desde` | Arquitecta | Ocupaciones de todas las obras y entregas (puerto 009); las citas siguen en `GET /agenda` | |
| `GET /mi-agenda?desde&hasta` | Contratista | Sus turnos por día: obra, dirección, turno, horarios permitidos | |
| `GET /feriados` · `POST` · `PATCH /feriados/{fecha}` · `DELETE …` | Sistema E (`configuracion`), personal L | ABM auditado; emite `cronograma.feriados-cambiados` | FERIADO_DUPLICADO |

**Eventos (todos con consumidor, regla N-022):**

| Tópico | Clave | Consumidor | Efecto |
|---|---|---|---|
| `obra.creada` | `obra-<id>` | `cronograma` | Genera tareas, etapas y dependencias por defecto (idempotente por `cronogramas`) |
| `obra.iniciada` | `obra-<id>` | `cronograma` | Ancla en la fecha de inicio, recalcula y crea la línea base 1 (`origen INICIO`) |
| `obra.suspendida` | `obra-<id>` | `cronograma` | Lo da por recibido (el corrimiento se hace al reanudar) |
| `obra.reanudada` | `obra-<id>` | `cronograma` | Bloquea el tramo suspendido; corre las pendientes N días hábiles; línea base `SUSPENSION` con el motivo |
| `obra.cancelada` | `obra-<id>` | `cronograma` | Borra las ocupaciones futuras (libera contratistas) |
| `obras.ficha-horarios-cambiados` (nuevo) | `ficha-<id>` | `cronograma` | Recalcula la obra |
| `cronograma.hito-aprobado` | `hito-<cuotaId>` | `cobros-hitos` | `Disparadores.alAprobarHitoCuota(cuotaId)` → habilita y avisa como en la 004 |
| `cronograma.tareas-movidas` | `cronograma-<obraId>` | `cronograma-avisos` | Email a los contratistas afectados |
| `cronograma.fin-cambiado` | `cronograma-<obraId>` | `cronograma-avisos` | Email al cliente con fecha nueva y motivo |
| `cronograma.feriados-cambiados` | `feriados` | `cronograma` | Recalcula las obras activas con ocupaciones en esas fechas |

**Puertos nuevos (implementación nula):** `ENTREGAS_TAREA.fechaEntrega(tareaIds)` → sin restricción; `DISPONIBILIDAD_CONTRATISTA.disponible(usuarioId, fecha)` → true; `EJECUCION_TAREAS.estados/fechasReales/avance` → vacío y `null`.
**Puertos que implementa:** `CRONOGRAMA_ARMADO` (hay tareas y todas tienen duración > 0 e inicio), `HITOS.aprobado(cuotaId)` (cambia la firma; el barrido de la 004 queda como red de seguridad), `TAREAS_ASIGNADAS.contratistas/obrasDeContratista` desde el contratista previsto.
**TipoMensaje nuevos:** `TAREA_POR_INICIAR`, `TAREA_ATRASADA`, `TAREA_POR_VENCER`, `TAREAS_REPROGRAMADAS`, `FIN_ESTIMADO_CAMBIADO`, `CONFLICTO_CRONOGRAMA`.
**Parámetros** (variables de entorno hasta la 020, como N-010): `CRONOGRAMA_DIAS_POR_VENCER` (2), hora del job.

**Web.**
- `obras/[id]/cronograma/`: Gantt de la Arquitecta (grilla CSS por día, barras con Pointer Events para mover y estirar, flechas de dependencias en SVG, tirador para crear dependencias, ruta crítica resaltada, panel lateral de edición y teclado). Al soltar, `simular` con debounce y se muestra el resultado o el conflicto; luego se confirma. Hitos de cobro en la pestaña de Administración. Línea de tiempo para el diseñador.
- `mi-obra/`: línea de tiempo por etapas, hitos, fecha estimada y motivo de los cambios.
- `mi-agenda/` (contratista, celular), `cronograma/semana/` (Arquitecta), `sistema/feriados/`, editor de franjas de ruido en la ficha.
- `lib/cronograma.ts`: textos y helpers puros con tests.

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 (CA-1.1–1.5) | `generacion/reglas`, consumidor `obra.creada`, cambios (modalidad, crear, eliminar, asignarItems, etapas), `generar` | Unit de reglas (agrupación, Σq/r×8, sin rendimiento → null, orden por etapa); e2e: seña → obra → tareas, idempotencia, `generar` en obra previa |
| RF-1 (CA-1.6–1.7) | motor `turnosDelDia`, ficha `franjasRuido` | Unit: sábado 5 h para mañana y día completo, la tarde lo saltea; ruidosa sin ruido a la mañana → solo tarde |
| RF-1 (CA-1.8) | `CronogramaArmadoReal` | Unit y e2e: inicio bloqueado sin armado, permitido armado |
| RF-2 | motor, `feriados`, ficha | Unit: turnos fijos, feriado saltado, sábado excluido por la ficha, franjas parciales; e2e: ABM de Sistema auditado, 403 al resto, PATCH de la ficha recalcula |
| RF-3 | cambios (dependencias), motor topológico | Unit: cascada y ciclo; e2e: 422 por ciclo y entre obras |
| RF-4 | puerto `ENTREGAS_TAREA`, `RecalculoCronograma`, diff y avisos | Unit con puerto simulado; e2e de recálculo externo con aviso |
| RF-5 | motor (conflictos), `ocupaciones_tarea`, candado consultivo | Unit: matriz de turnos (2 obras por día, día completo, sábado); e2e: 409 con detalle entre dos obras; dos lotes concurrentes |
| RF-6 | vista Gantt, cambios con `simular`, `ruta-critica`, desvíos, semana | e2e: forma de la vista, simular no persiste, versión 409, semana con varias obras; unit de ruta crítica y desvíos; Playwright: arrastrar y estirar |
| RF-7 | consumidores `obra.iniciada` y `obra.reanudada`, alta manual, `fechaFinEstimada` | Unit del corrimiento por días hábiles; e2e: línea base 1 una sola vez (reintento), suspender y reanudar → línea base 2 con motivo, el cliente ve fecha y motivo |
| RF-8 | etapas, línea de tiempo | e2e de visibilidad: el cliente sin tareas ni costos; el diseñador con etapas y sin hitos; renombrar y mover etapas |
| RF-9 | hitos, `HitosPort`, consumidor en cobros, hitos-cobro | e2e: cuota no vinculable → 422; aprobar → cuota HABILITADA y aviso; barrido de respaldo; vista de Administración |
| RF-10 | `GET /mi-agenda` | e2e: solo sus turnos; Playwright en viewport de celular |
| RF-11 | job diario, consumidores de avisos | Unit con RELOJ y puerto 007 simulados; e2e: aviso del día anterior idempotente; reprogramación avisa a contratistas y cliente |
| Outbox (N-022) | consumidores de los cinco `obra.*` | e2e: `obra.creada` e `obra.iniciada` de la misma obra se procesan sin descartes |
| RNF visibilidad / auditoría | `@Requiere`, `AccesoObras`, proyección por perfil, `AuditoriaService` | Archivo e2e de visibilidad por perfil; auditoría de feriados, hitos y líneas base |

## 8. Alternativas consideradas
- **Librería de Gantt** (frappe-gantt, SVAR, dhtmlx, gantt-task-react): descartadas. DOM imperativo o motor de fechas propio que choca con turnos y feriados, licencia GPL/comercial, sin mantenimiento o sin teclado. Un componente propio con cero lógica en el cliente es más simple y respeta la marca.
- **Motor en SQL o en el cliente:** descartado; no se testea en forma pura y duplica reglas (V, XI).
- **Granularidad de día:** descartada; impide encadenar mañana y tarde el mismo día (caso típico de las ruidosas).
- **Nivelar solo por contratista:** descartado; CA-5.3 pide bloquear y mostrar el conflicto.
- **Calcular las fechas al leer:** descartado; conflictos entre obras, agenda y alertas necesitan turnos consultables.
- **Guardar el `hitoId` en `cuotas.disparador_valor`:** descartado; acopla cobros al cronograma. Tabla `hitos` con `cuota_id` único.
- **Generar por llamada directa desde la creación de la obra:** descartado; sin reintentos (N-020) y `obra.creada` necesita consumidor igual.
- **Restricción única por turno de contratista en la base:** descartada; varias tareas de la misma obra pueden compartir turno. Candado consultivo + chequeo.
- **Un endpoint REST por edición:** descartado; el lote da una transacción, una validación, un diff de avisos y la simulación.

## 9. Riesgos y mitigaciones
- **Clave `obra-<id>` compartida sin consumidores** → la 006 consume los cinco tópicos; e2e específico. Las obras ya creadas tienen `obra.creada` descartado: `POST …/generar` (o `outbox:reprocesar`, N-009).
- **Recálculos externos que generan conflictos** → se guardan, se marcan en el Gantt y se alerta a la Arquitecta (no hay a quién devolver un 409).
- **Carrera entre obras sobre un contratista** → `pg_advisory_xact_lock` en las escrituras del cronograma + `version` optimista.
- **Zona horaria** → fechas `date` y strings ISO en el motor; el hoy siempre con `hoyEnArgentina` (lección del recibo, 004).
- **Traspaso de `tareas` a la 007** → columnas de ejecución aditivas; la 007 reemplaza `EJECUCION_TAREAS` y `TAREAS_ASIGNADAS`.
- **Visibilidad del contratista previsto** → ver supuesto S3.
- **Feriados futuros sin cargar** → aviso a Sistema desde el 1/11 si falta el año siguiente.
- **Arrastre en Playwright** → `page.mouse`; edición alternativa por panel para celular y accesibilidad.
- **Avisos duplicados** (el outbox entrega al menos una vez) → aceptable; las alertas diarias son idempotentes por columna.

## 10. Excepciones a la constitución
- **VIII (configurable):** los turnos (08–12, 14–18, sábado 08–13) son fijos por decisión explícita de la spec (CA-2.2, D-009). Los feriados sí son configurables y los umbrales de alertas van por variables de entorno hasta la 020.

## 11. Supuestos de diseño
S1, S2, S3, S4 y S8 los confirmó el usuario el 09/12 (clarificaciones del plan en la spec); el resto son reglas técnicas del diseño:
- **S1. Aprobación de hitos antes de la 007:** la Arquitecta aprueba a mano (tarea o etapa); con la 007, aprobar la tarea hito lo dispara solo.
- **S2. Encargos** (presupuestos sin rubros ni ítems): una tarea por partida, sin rubro y sin duración (se carga a mano).
- **S3. Contratista previsto:** no le abre la obra; `obrasDeContratista` y la agenda lo muestran recién cuando la 007 registre la aceptación. Hasta entonces la agenda muestra sus turnos previstos solo con nombre de obra y fecha, sin ficha ni dirección.
- **S4. Motivo visible al cliente (CA-7.3):** el cliente ve un texto por tipo («Reprogramación por suspensión de la obra», «Adicional aprobado») y no el motivo interno de la reanudación, que hoy se guarda no visible.
- **S5. Reglas finas del motor:** franja parcial no habilita el turno; `franjasRuido` null = sin restricción y [] = nunca; fin a inicio por turno; tareas de la misma obra pueden compartir turno con el mismo contratista; inicio permitido el mismo día de la entrega; duraciones en horas con 2 decimales sin redondeo a turnos.
- **S6. Ancla antes del inicio:** `inicio_previsto` editable por la Arquitecta; por defecto, el próximo día hábil desde la creación.
- **S7. Suspensión:** el tramo suspendido se bloquea en el calendario de la obra (las tareas en curso se estiran) y las pendientes se corren N días hábiles. Sin la 007, todas cuentan como pendientes.
- **S8. Alertas:** «el día anterior» (CA-11.2) = el día hábil de obra anterior (una tarea del lunes avisa el sábado); «por vencer» = 2 días hábiles; los avisos de CA-11.3 solo con línea base vigente (no durante la planificación). CA-11.1 y el % de avance quedan inactivos hasta la 007.
- **S9. Línea base por adicional:** alta manual con motivo, hasta que exista la spec de adicionales.
- **S10. Feriados que cambian:** se recalcula el plan vigente; las líneas base no se tocan.
- **Corrección de la spec:** el ejemplo de CA-1.3 vale de lunes a viernes; con sábado en el medio, el día completo usa 5 h ese día.

## 12. Notas de implementación (T039)
- **Obras previas a la 006:** su `obra.creada` se descartó sin consumidor. Se generan desde la pestaña Cronograma de la carpeta → «Abrir el Gantt» → «Generar desde el presupuesto» (`POST /obras/{id}/cronograma/generar`, devuelve CRONOGRAMA_YA_GENERADO si ya tiene tareas) o, en lote, con `outbox:reprocesar` (N-009).
- **Eventos nuevos:** `obras.ficha-horarios-cambiados` (clave `ficha-<id>`, lo emite la ficha al cambiar horarios o `franjasRuido`), `cronograma.tareas-movidas`, `cronograma.fin-cambiado`, `cronograma.feriados-cambiados` y `cronograma.hito-aprobado` (lo consume Cobros con `cobros-hitos` para habilitar la cuota). Los cinco `obra.*` tienen consumidor `cronograma`.
- **Permisos:** el Diseñador lee etapas y fecha estimada (sin hitos) desde la pestaña Cronograma; Administración, además, las cuotas por hito. Feriados: nota bajo la tabla de `.sdd/base/permisos.md` (no son un recurso propio de la matriz, que el backend contrasta celda por celda).
- **Web:** el Gantt simula cada cambio (`simular: true`) antes de confirmar; si la versión cambió entre medio (CRONOGRAMA_MODIFICADO), trae la nueva y vuelve a simular una vez. El Contratista entra a `/mi-agenda`; la Arquitecta tiene `/cronograma/semana`.
