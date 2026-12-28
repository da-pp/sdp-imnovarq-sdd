# Plan técnico 009: Materiales y entregas

- **Estado:** Aprobado (delegado por el usuario, 27/12/2026: modo automático, ver `AUTONOMIA.md`)
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-27

## 1. Enfoque general
Un módulo nuevo `materiales` en el backend reutiliza la tabla de pedidos que creó la 007 (ampliada con estado, nota, obra y versión) y agrega compras, entregas, fotos de recepción y habilitaciones manuales del inicio. Reemplaza dos puertos nulos que ya existen: `MATERIALES_TAREA` (007, guarda del inicio de la tarea) y `ENTREGAS_TAREA` (006, restricción del motor del cronograma y entregas en la semana de la Arquitecta). Los atrasos no escriben fechas en las tareas: el cronograma recalcula al consumir los eventos `materiales.entrega-*` por el outbox, y los avisos al contratista (007 CA-2.5) y al cliente (006) salen de los eventos `cronograma.tareas-movidas` y `cronograma.fin-cambiado` que ya existen. Fotos y comprobantes usan la subida tus del módulo `archivos` con `sinMetadatos`. Lo que es de la 012 (cargo en la cuenta del cliente, aprobación previa sobre el umbral) queda detrás de un evento con consumidor nulo y un puerto nulo.

## 2. Contexto técnico
- Lenguaje / versión: TypeScript; NestJS 11 + Prisma 6 (backend), Next.js 16 + React 19 (web).
- Dependencias principales: las del proyecto (zod, tus, sharp vía `archivos/imagenes.ts`, outbox propio, `NOTIFICADOR`). Ninguna nueva.
- Almacenamiento: PostgreSQL (una migración), archivos por `AlmacenamientoPort`.
- Testing: Vitest (unit al lado del código), e2e con Testcontainers (`test/e2e`), Playwright (web).
- Código existente afectado:
  - `prisma/schema.prisma` (`PedidoMaterialTarea`, `AsignacionTarea.sinMateriales`)
  - `src/modules/tareas/{puertos/puertos.ts, ejecucion/ejecucion.service.ts, esquemas.ts, tareas.module.ts}`
  - `src/modules/cronograma/{puertos/puertos.ts, cambios/recalculos.ts, cambios/cambios.service.ts, motor/programar.ts (comentario), vistas/perfiles.service.ts}`
  - `src/modules/permisos/matriz-base.ts`, `src/modules/archivos/archivos.service.ts`, `src/modules/google-calendar/google-calendar.service.ts`
  - `src/common/{puertos.ts, errores/codigos.ts}`, `src/modules/notificaciones-basicas/plantillas.ts`, `src/modules/auditoria/auditoria.service.ts`, `src/modules/obras/consultas/pestanas.ts`
  - Web: `app/(estudio)/mis-tareas/[id]/mi-tarea.tsx`, `obras/[id]/carpeta.tsx`, `dashboard/tablero.tsx`, `cronograma/semana/semana.tsx`, `mi-obra/*`, `administracion/*`, `lib/subidas.ts`, `lib/api/schema.d.ts`

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| I. El flujo arranca con el pago | Sí | Todo cuelga de obra y tarea, que existen solo después de la seña. |
| II. Visibilidad en el backend | Sí | Proyección por perfil en cada respuesta (§6.4); fuera de alcance responde 404; e2e de visibilidad recorre el JSON en profundidad. |
| III. La Arquitecta aprueba | Sí | Solo ella aprueba, rechaza, compra, reprograma, cancela y habilita "Puede iniciar igual"; el servicio exige el perfil además del permiso. |
| IV. Trazabilidad | Sí | Tablas de cambios de estado que no se modifican; motivos en reprogramación, rechazo, habilitación, cancelación y fuera de reglamento; cantidad original conservada; auditoría de las acciones críticas. |
| V. API primero | Sí | Todo en OpenAPI; las rutas tus quedan fuera, como hoy. |
| VI. Mobile-first e ids del cliente | Sí | Altas idempotentes con uuid del cliente y `updated_at`; pantallas del contratista, del cliente y de recepción pensadas para celular. |
| VII. Contexto argentino | Sí | ARS y USD en decimal exacto, nunca sumados entre sí; `hoyEnArgentina`; días de obra con feriados y sábado los resuelve el motor de la 006. |
| VIII. Configurable | No (parcial) | Límites de archivos por variable de entorno hasta la 020 (ver Excepciones). Las franjas salen de la ficha técnica, que ya es configurable. |
| IX. Almacenamiento intercambiable | Sí | Todo pasa por `AlmacenamientoPort` vía tus. |
| X. Simple e identidad | Sí | Pendientes por obra en el tablero; una acción principal por pantalla; `Deslizar` y `Aviso` del design system; lenguaje llano; áreas táctiles de 44 px. |
| XI. Calidad | Sí | Unit de tabla para el dominio, un e2e por RF más visibilidad y migración, Playwright en celular. Nada fuera del MVP. |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
  T[tareas: aceptar / iniciar] -- pedidos + nota --> P[(pedidos_material_tarea)]
  T -- MATERIALES_TAREA.entregados --> M[materiales]
  M --> P
  M --> C[(compras_material)]
  M --> E[(entregas_material)]
  M -- outbox materiales.entrega-* --> CR[cronograma: recalcular]
  CR -- ENTREGAS_TAREA.fechaEntrega --> M
  CR -- tareas-movidas / fin-cambiado --> AV[avisos 006/007]
  M -- outbox --> MA[materiales-avisos: email]
  M -- compra-cliente-registrada --> NULO[materiales-registro nulo hasta 012]
  M -- tus --> AR[archivos]
```

`src/modules/materiales/`:
- `dominio/` (funciones puras, tests de tabla):
  - `estados.ts`: máquinas del pedido (`PEDIDO→APROBADO|RECHAZADO`, `APROBADO→COMPRADO`, `COMPRADO→ENTREGADO`) y de la entrega (`EN_TRANSITO→RECIBIDO|CON_FALTANTES|CANCELADA`), con el actor de cada transición.
  - `habilitacion.ts`: `puedeIniciar(pedidos, habilitaciones)`. Excluye RECHAZADO; cada pedido restante está ENTREGADO o tiene un faltante cubierto por un "Puede iniciar igual" de esa tarea sobre esa entrega. Sin pedidos → true. Un pedido en PEDIDO, APROBADO o COMPRADO bloquea.
  - `restriccion.ts`: `primerDiaDeTrabajo(entregas, pedidos)`. Por tarea, la entrega vigente de cada pedido no rechazado (fecha real si se recibió, programada si no); si es posterior a la `fechaNecesaria`, restricción = fecha + 1 día calendario (el motor salta al siguiente día de obra). Máximo por tarea. Solo tareas en PLANIFICADA, ASIGNADA o ACEPTADA.
  - `franjas.ts`: `dentroDelReglamento(fecha, desde, hasta, horariosPermitidos)` con el día de la semana en hora argentina; sin franjas cargadas no restringe.
- `acceso.ts`: alcance por perfil sobre `AccesoObras` y `AccesoTareas`; escribir exige la obra en PENDIENTE_DE_INICIO, EN_CURSO o SUSPENDIDA.
- `transiciones.ts`: `FOR UPDATE` + `version` (patrón de `tareas/transiciones.ts`), con registro en las tablas de cambios.
- `pedidos/`, `compras/`, `entregas/`: controladores y servicios (§6).
- `archivos/`: registros tus `entrega-foto`, `compra-comprobante`, `compra-directa-factura` (patrón de `tareas/evidencias/registro.ts`).
- `avisos/`: consumidores `materiales-avisos` (emails), `materiales-registro` (nulo, tópico para la 012) y `materiales` de `obra.cancelada`.
- `puertos/`: `MaterialesTareaReal`, `EntregasTareaReal`, y el puerto nuevo `APROBACION_COMPRA_CLIENTE` (nulo hasta la 012).
- `materiales-puertos.module.ts` (solo Prisma, patrón de `cronograma-puertos.module.ts`): exporta `MATERIALES_TAREA` y `ENTREGAS_TAREA`; `TareasModule` y `CronogramaModule` lo importan en lugar de sus nulos.

Cambios en módulos existentes:
- `tareas/ejecucion/ejecucion.service.ts`: `iniciar` evalúa la guarda dentro de la transacción (`entregados(tareaId, tx)`) para cerrar la carrera con una recepción o un rechazo; `aceptar` guarda `nota`, `obraId`, `cargadoPor` y emite `materiales.pedidos-cargados` (solo importa la constante del tópico, sin ciclo de módulos).
- `cronograma/cambios/recalculos.ts`: consumidor `cronograma` de `materiales.entrega-programada|reprogramada|recibida|cancelada` → `recalcular(obraId, MOTIVOS_CLIENTE.ENTREGA)`.
- `cronograma/puertos/puertos.ts`: `entregasEntre` amplía su tipo con `{entregaId, obraId, fecha, franja, estado, descripcion, recibe}`; la semana de la web se ajusta.
- `google-calendar`: publica, mueve y cancela las entregas en el calendario de la Arquitecta con `google_event_id` en la entrega (D-007).
- `permisos/matriz-base.ts`: `entregas` con `parcial: { CLIENTE: ['EDITAR'], CONTRATISTA: ['EDITAR'] }` y migración de datos de la matriz (patrón N-023).

## 5. Modelo de datos
Una migración `materiales_entregas`. FK `RESTRICT`, CHECK en SQL, `created_at`/`updated_at` en todas, ids aceptan el uuid del cliente.

Enums: `estado_pedido_material` (PEDIDO, APROBADO, RECHAZADO, COMPRADO, ENTREGADO); `estado_entrega` (EN_TRANSITO, RECIBIDO, CON_FALTANTES, CANCELADA); `tipo_entrega` (COMPRA, REPOSICION, DIRECTA); `paga_compra` (ESTUDIO, CLIENTE); `receptor_entrega` (CONTRATISTA, ENCARGADO, CLIENTE, ARQUITECTA). Moneda: enum `Moneda` existente.

**`pedidos_material_tarea`** (se amplía; el modelo Prisma pasa a `PedidoMaterial` con el mismo `@@map`):
- Nuevas: `obra_id uuid NOT NULL` (se completa desde `tareas` antes del NOT NULL), `estado` (DEFAULT PEDIDO), `nota varchar(500)?`, `motivo_rechazo text?`, `cantidad_original numeric(12,3)?`, `revisado_por?`, `revisado_en?`, `compra_id?` (FK), `cargado_por uuid NOT NULL` (se completa con el contratista de la asignación), `version int DEFAULT 0`.
- Se borra `migrado_a_009`. Índices `(obra_id, estado)` y `(tarea_id, estado)`.
- CA-1.4: los existentes quedan PEDIDO; la `unidad` que la 007 haya guardado se conserva.

**Tablas nuevas**
| Tabla | Campos clave | Notas |
|---|---|---|
| `compras_material` | `obra_id`, `proveedor varchar(200)`, `monto numeric(14,2) CHECK > 0`, `moneda`, `paga`, `comprobante_archivo_id?` UNIQUE, `registrada_por`, `registrada_en`, `version` | Monto, moneda, quién paga y pedidos no se editan. |
| `entregas_material` | `obra_id`, `tipo`, `compra_id?`, `origen_entrega_id?`, `fecha date?`, `franja_desde time?`, `franja_hasta time?`, `fuera_reglamento bool`, `motivo_fuera_reglamento?`, `recibe`, `receptor_usuario_id?`, `contacto_externo_id?`, `proveedor?`, `descripcion?`, `factura_archivo_id?`, `estado`, `recibida_por?`, `recibida_en?`, `motivo_cancelacion?`, `google_event_id?`, `registrada_por`, `version` | CHECK: COMPRA ⇒ compra; REPOSICION ⇒ origen; DIRECTA ⇒ proveedor y descripción, sin compra; `fecha` nula solo en REPOSICION sin programar; fuera de reglamento ⇒ motivo; `desde < hasta`. Índices `(fecha)`, `(obra_id, estado)`, `(receptor_usuario_id)`. |
| `entregas_material_pedidos` | `entrega_id`, `pedido_id`, `faltante text?`, `devolver bool` | PK compuesta; un pedido puede estar en su entrega y en una reposición. |
| `fotos_entrega` | `entrega_id`, `archivo_id` UNIQUE, `subida_por` | Sin ubicación. |
| `habilitaciones_inicio_tarea` | `tarea_id`, `entrega_id`, `motivo`, `usuario_id`, `fecha` | UNIQUE `(tarea_id, entrega_id)`; no se borra. |
| `cambios_estado_pedido` | `pedido_id`, `de?`, `a`, `motivo?`, `usuario_id?`, `fecha` | Constitución IV. |
| `cambios_estado_entrega` | `entrega_id`, `de?`, `a`, `motivo?`, `usuario_id?`, `fecha`, `fecha_anterior?`, `fecha_nueva?` | Las reprogramaciones se registran con `de = a`. |

## 6. Contratos / interfaces
Bajo `/api/v1`, con `version` en toda escritura. Versión vieja → 409 `PEDIDO_MODIFICADO` / `ENTREGA_MODIFICADA`; transición no permitida → 409 `TRANSICION_INVALIDA`; forma → 400 `VALIDACION`. Las acciones de la Arquitecta sobre pedidos piden `pedidos-material/APROBAR` (nivel A = LEER + APROBAR, como en la 008).

### 6.1 Pedidos
| Endpoint | Perfil | Qué hace |
|---|---|---|
| `POST /tareas/{id}/aceptar` (existe) | Cont | Además guarda `nota` por pedido, los deja en PEDIDO y avisa a la Arquitecta (CA-1.1, 1.2). |
| `GET /tareas/{id}/sugerencias-material` | Cont asignado, Arq | Descripción y unidad de los ítems de la tarea; en un encargo, título e "incluye" de la partida (CA-1.1). |
| `POST /tareas/{id}/pedidos-material` | Cont con asignación vigente | Pedidos posteriores con la tarea entre Aceptada y Con correcciones; idempotente por id; aviso (CA-1.1, 1.2). |
| `GET /mis-pedidos-material?tareaId` | Cont | Sus pedidos con estado, motivo de rechazo y entrega; sin montos (CA-1.3). |
| `GET /materiales/pendientes` | Arq | Por obra: pedidos PEDIDO, lista de compras (APROBADO), reposiciones sin fecha, entregas con faltantes (CA-2.1). |
| `GET /obras/{id}/materiales` | Arq (todo); Adm (compras y entregas, sin fotos) | Vista de la pestaña Materiales. |
| `PATCH /materiales/pedidos/{id}` `{version, cantidad}` | Arq | Edita la cantidad en PEDIDO, guarda la original, audita (CA-2.1). |
| `POST /materiales/pedidos/{id}/aprobar` `{version, cantidad?}` | Arq | PEDIDO → APROBADO (CA-2.2). |
| `POST /materiales/pedidos/{id}/rechazar` `{version, motivo}` | Arq | PEDIDO → RECHAZADO, aviso al contratista. |

### 6.2 Compras
| Endpoint | Perfil | Qué hace |
|---|---|---|
| tus `entidad=compra-comprobante`, `entidadId=obraId` | Arq | Ticket o factura: imagen sin EXIF o PDF (CA-3.6). |
| `POST /obras/{id}/compras` `{id, pedidoIds[], proveedor, monto, moneda, paga, comprobanteId?, entrega:{fecha, desde, hasta, motivoFueraReglamento?, recibe, receptorUsuarioId?, contactoExternoId?}}` | Arq | Valida pedidos APROBADO de esa obra (422 `PEDIDOS_DE_OTRA_OBRA`, CA-3.3); si paga el cliente llama a `APROBACION_COMPRA_CLIENTE.exigirAprobacion` (CA-3.4); valida la franja (422 `FRANJA_FUERA_DE_REGLAMENTO` con `franjasPermitidas` si falta motivo); crea compra y entrega EN_TRANSITO, pedidos a COMPRADO; emite `entrega-programada` y, si paga el cliente, `compra-cliente-registrada` (CA-3.1, 3.2). |
| `PUT /materiales/compras/{id}/comprobante` `{version, comprobanteId}` | Arq | Suma o reemplaza el comprobante. |
| `GET /compras?obraId&moneda&desde&hasta` | Adm, Arq | Lectura: proveedor, monto, moneda, quién paga, comprobante, obra (CA-3.5). |
| `GET /materiales/compras/{id}/comprobante` | Arq, Adm | Descarga. |

### 6.3 Entregas
| Endpoint | Perfil | Qué hace |
|---|---|---|
| `GET /materiales/entregas/{id}` | según perfil | Detalle proyectado. |
| `GET /mis-entregas` | Cont, Cli, contacto | Las de sus tareas o donde recibe; sus directas (cliente); sin montos. |
| `PATCH /materiales/entregas/{id}/programacion` `{version, fecha, desde, hasta, motivoFueraReglamento?, recibe?, receptorUsuarioId?, contactoExternoId?}` | Arq; Cli en sus DIRECTA | Reprograma o programa una reposición; emite `entrega-reprogramada` (CA-5.1, 6.2, 6.3). |
| tus `entidad=entrega-foto`, `entidadId=entregaId` | receptor, Arq | Foto sin EXIF ni ubicación (CA-4.1). |
| `POST /materiales/entregas/{id}/recibir` `{version, resultado, fotoIds[], faltantes?[{pedidoId, detalle, devolver}]}` | receptor con usuario, Arq | RECIBIDO exige ≥1 foto (422 `FOTO_REQUERIDA`) y pasa los pedidos a ENTREGADO (CA-4.2). CON_FALTANTES exige ≥1 faltante: los pedidos sin faltante pasan a ENTREGADO; los demás siguen COMPRADO y van a una REPOSICION vinculada, sin fecha (CA-4.3). Emite `entrega-recibida`. |
| `POST /materiales/entregas/{id}/puede-iniciar-igual` `{tareaId, motivo}` | Arq | Sobre una entrega CON_FALTANTES con pedidos de esa tarea; auditado (CA-4.4). |
| `POST /materiales/entregas/{id}/cancelar` `{version, motivo}` | Arq; Cli en sus DIRECTA | EN_TRANSITO → CANCELADA. |
| tus `entidad=compra-directa-factura`, `entidadId=obraId` | Cli, contacto Completo | Factura de la compra directa (CA-7.1). |
| `POST /obras/{id}/compras-directas` `{id, proveedor, descripcion, facturaId?, fecha, desde, hasta, motivoFueraReglamento?, contactoExternoId?}` | Cli, contacto Completo | Entrega DIRECTA EN_TRANSITO, sin monto (`strictObject`); aviso a la Arquitecta (CA-7.1, 7.2). |
| `GET /obras/{id}/contactos-entrega` | Arq; Cli | `ContactoExterno` de la obra o de su cliente (CA-6.2). |
| `GET /cronograma/semana` (existe) | Arq | Turnos, citas y ahora entregas reales con franja y estado (CA-6.1). |

Errores nuevos: `PEDIDO_MODIFICADO` 409, `ENTREGA_MODIFICADA` 409, `PEDIDOS_DE_OTRA_OBRA` 422, `FRANJA_FUERA_DE_REGLAMENTO` 422, `COMPROBANTE_INVALIDO` 422. Se reutilizan `FOTO_REQUERIDA`, `MATERIALES_NO_ENTREGADOS`, `TRANSICION_INVALIDA`.

Auditoría: `MATERIALES_CANTIDAD_EDITADA`, `MATERIALES_PEDIDO_APROBADO`, `MATERIALES_PEDIDO_RECHAZADO`, `MATERIALES_COMPRA_REGISTRADA`, `MATERIALES_ENTREGA_REPROGRAMADA`, `MATERIALES_ENTREGA_FUERA_REGLAMENTO`, `MATERIALES_INICIO_HABILITADO`, `MATERIALES_ENTREGA_CANCELADA`.

### 6.4 Visibilidad por perfil
- Cliente y contacto: sus DIRECTA y las entregas donde recibe; fecha, franja, estado y descripción. Nunca monto, quién paga, proveedor de la compra, tareas ni pedidos.
- Contratista: pedidos y entregas de sus tareas (asignación vigente) o donde recibe; sin monto, moneda, quién paga ni comprobante.
- Administración: compras y entregas en lectura, con comprobante; sin fotos de recepción (no ve fotos de obra).
- Diseñador y Sis: 403.

### 6.5 Eventos (outbox)
Clave `materiales-obra-<obraId>` (orden por obra), salvo `compra-cliente-registrada` con clave `compra-<id>` (N-022).

| Tópico | Consumidores | Efecto |
|---|---|---|
| `materiales.pedidos-cargados` | `materiales-avisos` | Email PEDIDOS_MATERIAL_NUEVOS a la Arquitecta, uno por lote (CA-1.2). |
| `materiales.pedido-rechazado` | `materiales-avisos` | Email al contratista con el motivo. |
| `materiales.entrega-programada` / `-reprogramada` | `cronograma`, `materiales-avisos`, `google-calendar` | Recálculo (avisos 006/007 por sus eventos), email al receptor y a los contratistas, evento en el calendario. |
| `materiales.entrega-recibida` | `cronograma`, `materiales-avisos` | Recálculo con la fecha real; email ENTREGA_CON_FALTANTES a la Arquitecta. |
| `materiales.entrega-cancelada` | `cronograma`, `materiales-avisos`, `google-calendar` | Recálculo, aviso al receptor, cancela el evento. |
| `materiales.compra-directa-registrada` | `materiales-avisos`, `google-calendar` | Email a la Arquitecta. |
| `materiales.compra-cliente-registrada` `{compraId, obraId, monto, moneda, comprobanteId}` | `materiales-registro` (nulo) | Constancia para la 012 (CA-3.4). |
| `obra.cancelada` (existe) | `materiales` | Pedidos PEDIDO y APROBADO → RECHAZADO con motivo "Obra cancelada". |

### 6.6 Puertos
| Puerto | Hoy | Con la 009 |
|---|---|---|
| `MATERIALES_TAREA.entregados(tareaId, tx?)` (007) | `true` | `habilitacion.ts` sobre los pedidos de la tarea. |
| `ENTREGAS_TAREA.fechaEntrega(tareaIds)` (006) | vacío | `restriccion.ts`. |
| `ENTREGAS_TAREA.entregasEntre(desde, hasta)` (006) | `[]` | Entregas no canceladas de obras abiertas. |
| `APROBACION_COMPRA_CLIENTE.exigirAprobacion(obraId, monto, moneda)` (nuevo) | — | Nulo hasta la 012. |
| `COMPROMETIDO.comprometido` (005) | `0.00` | Sin cambios (ver §8). |

### 6.7 Web
- Contratista (`mis-tareas/[id]`): al aceptar, unidad, nota y sugerencias (`<datalist>`); sección Materiales con pedidos y estado, "Pedir más", entregas con fecha y franja, "Recibir" (foto o faltantes); Iniciar explica "Faltan materiales".
- Arquitecta: bloque Materiales del tablero por obra; pestaña Materiales de la obra (pedidos con editar, aprobar o rechazar con `Deslizar`; lista de compras y "Registrar compra" con advertencia de franja y motivo; entregas con reprogramar, recibir en nombre de otro, "Puede iniciar igual", cancelar; reposiciones a programar); semana con entregas.
- Cliente y contacto (`mi-obra/entregas`): "Registré una compra" y "Recibir", lenguaje llano y sin montos.
- Administración (`administracion/compras`): tabla de lectura por obra y moneda, con descarga del comprobante; nunca suma ARS con USD.
- `lib/materiales.ts` (puro, con tests) y destinos nuevos en `lib/subidas.ts`. La web no lee ni manda la ubicación.

Variables de entorno (pasan a la 020): `MATERIALES_ARCHIVO_MAX_BYTES` (10 MB), `MATERIALES_FOTOS_POR_RECEPCION` (10).

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 (CA-1.1 a 1.4) | Ampliación de `pedidos_material_tarea`; `aceptar` con nota; `POST /tareas/{id}/pedidos-material`; `sugerencias-material`; `/mis-pedidos-material`; evento `pedidos-cargados`; migración a PEDIDO | e2e `materiales-pedidos`, `materiales-migracion`; Playwright contratista |
| RF-2 (CA-2.1, 2.2) | `/materiales/pendientes`; `PATCH` de cantidad; aprobar y rechazar; lista de compras | unit `estados`; e2e `materiales-pedidos`; Playwright Arquitecta |
| RF-3 (CA-3.1 a 3.6) | `compras_material`; `POST /obras/{id}/compras`; evento `compra-cliente-registrada`; puerto `APROBACION_COMPRA_CLIENTE`; `GET /compras`; tus `compra-comprobante` | e2e `materiales-compras`; Playwright Arquitecta y Administración |
| RF-4 (CA-4.1 a 4.5) | `recibir`; tus `entrega-foto`; reposición; `habilitaciones_inicio_tarea`; `MaterialesTareaReal` | unit `habilitacion`; e2e `materiales-recepcion`; Playwright recepción |
| RF-5 (CA-5.1, 5.2) | `PATCH …/programacion`; `restriccion.ts`; `EntregasTareaReal.fechaEntrega`; consumidor `cronograma` | unit `restriccion`; e2e `materiales-atrasos` |
| RF-6 (CA-6.1 a 6.3) | `entregasEntre` y semana; contactos externos; `franjas.ts`; Google Calendar | unit `franjas`; e2e `materiales-agenda`; Playwright semana |
| RF-7 (CA-7.1, 7.2) | `POST /obras/{id}/compras-directas`; tus `compra-directa-factura`; mismo `recibir` | e2e `materiales-directas`; Playwright cliente |
| Reglas 1 a 6 | Permisos y perfil en servicio; `habilitacion.ts`; `estados.ts`; una sola tabla; decimal con moneda; solo email | e2e `materiales-visibilidad`; unit |

## 8. Decisiones de diseño sobre huecos de la spec
Registradas también en la spec (historial) y en `DECISIONES.md` (N-029).
- **H1.** El contratista recibe: `entregas` gana EDITAR parcial para el contratista (sus tareas o donde recibe).
- **H2.** Un pedido sin revisar (PEDIDO) bloquea el inicio; solo los RECHAZADO no cuentan.
- **H3.** Tras una reasignación, los pedidos siguen siendo de la tarea; la Arquitecta rechaza los que ya no sirvan. "No necesito materiales" del nuevo contratista no anula pedidos aprobados.
- **H4.** Los faltantes se marcan por pedido. Siempre se crea una reposición vinculada, sin fecha, que la Arquitecta programa; la devolución es una marca `devolver` por línea.
- **H5.** Una entrega en tránsito se puede cancelar con motivo (Arquitecta, o el cliente en sus directas); sus pedidos siguen bloqueando salvo "Puede iniciar igual". Se agrega a `estados.md`.
- **H6.** Las franjas se validan contra `horariosPermitidos` de la ficha; el texto de carga y descarga se muestra como referencia. Sin franjas cargadas no se pide motivo.
- **H7.** El comprobante es opcional al registrar y se puede agregar después; monto, moneda, quién paga y pedidos no se editan.
- **H8.** Recibe un contratista concreto, un encargado (contacto externo, lo marca la Arquitecta), el cliente o la Arquitecta. Foto obligatoria en Recibido, opcional con faltantes.
- **H9.** Las entregas se publican en Google Calendar de la Arquitecta (D-007).
- **H10.** Al cancelar la obra, los pedidos PEDIDO y APROBADO pasan a RECHAZADO; las entregas en tránsito quedan para recibir o cancelar.
- **H11.** "Comprometido" de la liquidación de la 005 sigue en 0: restar compras duplicaría lo ya valuado en el ejecutado. Queda para la 014 o una enmienda.
- **H12.** La unidad de los pedidos viejos se conserva si existe.
- **H13.** Avisos extra por email: rechazo de pedido, reprogramación, faltantes y compra directa.
- **H14.** Contactos vinculables: los de la obra o del cliente de la obra; otro da 400.
- **H15.** Contacto adicional con permiso Completo registra compras directas y recibe; Solo lectura solo ve.
- **H16.** Pedidos posteriores con la tarea entre Aceptada y Con correcciones y la obra abierta; uno cargado con la tarea en curso no la bloquea.

## 9. Alternativas consideradas
- **Tabla de pedidos nueva y migrar los de la 007:** descartada; deja dos modelos y la regla 4 pide uno.
- **Escribir `tareas.no_antes_de` al reprogramar:** descartada; esa columna es la restricción manual del Gantt y `desplazadaPor` dejaría de decir MATERIALES. Se usa la entrada `entrega` del motor, que ya existe.
- **Recalcular dentro de la transacción de la reprogramación:** descartada; el consumidor por outbox es el patrón de los bloqueos, desacopla módulos y usa el candado propio de la 006.
- **Restricción el mismo día de la entrega:** descartada por la clarificación.
- **Faltantes que bloquean la tarea entera:** descartada; una compra agrupa varias tareas y un faltante no debe frenar a las demás.
- **Recurso de permisos "Compras":** descartado; la matriz ya tiene "Pedidos de material" y "Entregas".
- **Calcular ya el cargo en la cuenta del cliente:** descartado; es de la 012.
- **Comprobante obligatorio:** descartado; el ticket a veces llega después.
- **Pedidos editables por el contratista:** descartado; rompe la trazabilidad.

## 10. Riesgos y mitigaciones
- Carrera entre inicio y recepción o rechazo → guarda dentro de la transacción, tarea con `FOR UPDATE`.
- Recálculos que adelantan tareas al recibir antes de lo previsto → aceptado y documentado; tareas iniciadas excluidas.
- `recalcular` devuelve null (obra suspendida) → se registra en el log y la entrega se guarda igual; e2e con obra suspendida.
- Migración sobre datos reales de la 007 → `obra_id` y `cargado_por` se completan antes del NOT NULL; e2e de migración.
- Fuga de montos o fotos por perfil → proyecciones explícitas y e2e de visibilidad sobre cada endpoint y descarga.
- Ubicación en fotos → `sinMetadatos`, la web no manda GPS, logs solo con ids.
- Cambio de tipo en `entregasEntre` → regenerar `schema.d.ts` y ajustar `semana.tsx` en la misma fase.
- Google Calendar falla → reintento y `marcarError` como las citas; clave propia para no trabar a otros.
- Throttle en Playwright → lotes y limpieza de `limite:*` en Redis.

## 11. Excepciones a la constitución
- **VIII (parcial):** límites de archivos por variable de entorno hasta la 020, como la 007 y la 008.
- **Migración no puramente aditiva:** borra `migrado_a_009` y agrega columnas NOT NULL completadas en la misma migración; cubierta por un e2e de migración.

## 12. Notas de implementación (28/12/2026, modo automático)
- **Modelo:** el modelo Prisma conserva el nombre `PedidoMaterialTarea` (tabla `pedidos_material_tarea`). Renombrarlo no aportaba y obligaba a tocar la 007.
- **Permisos:** la matriz quedó alineada con `permisos.md` del 27/12 en una migración de datos aparte (`20261228020000_permisos_base_27_12`), porque la de la 009 ya estaba aplicada en desarrollo. El contacto Completo puede editar `entregas` para registrar y recibir compras directas (N-030).
- **Avisos:** los de faltantes, cancelación y compra directa se implementaron en T015 junto con la recepción, para no trabar el outbox en los e2e (N-031). Los de entrega programada y reprogramada van al receptor y a quienes cargaron los pedidos, con el enlace según el perfil.
- **Pedido:** la respuesta incluye `cargadoPor`. La web lo usa para proponer al contratista como receptor al registrar la compra.
- **Contratista en la carpeta:** `GET /obras/{id}/materiales` le devuelve los pedidos y las entregas de sus tareas, sin compras ni dinero. Si no tiene tareas en la obra, recibe 404.
- **Cliente:** ve el proveedor solo en sus compras directas. Si la franja queda fuera del reglamento, la web le pide el motivo recién cuando la API responde 422 (el cliente no lee la ficha).
- **Google Calendar:** entregas publicadas, movidas y canceladas en el calendario de la Arquitecta con `google_event_id`. Al conectar se publican las futuras; al transferir la conexión se liberan.
- **Playwright:** la franja fuera de reglamento no se recorre en el navegador porque la obra de prueba no tiene horarios en la ficha. Queda cubierta por `materiales-agenda` (e2e) y por `tests/unit/materiales.test.ts`.
