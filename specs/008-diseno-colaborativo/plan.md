# Plan técnico 008: Diseño colaborativo

- **Estado:** Aprobado (17/12/2026; se implementó a pedido del usuario el 16/12, ver §0)
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-16

## 0. Cómo se llegó a este plan
- **La spec** está En revisión. El 16/12, a pedido del usuario ("seguí desarrollando con la siguiente spec"), se aplicaron las respuestas recomendadas de `aclaraciones-pendientes.md`:
  - ambientes del checklist;
  - límites de archivos;
  - recordatorio en días corridos;
  - comentarios internos y devolución de observaciones;
  - eventos y puertos para el chat y Documentos.
- **Este plan** toma esas respuestas y sus propias propuestas (§11, H1 a H7) como supuestos. Ni la spec ni el plan están aprobados: se implementa en la rama `008-diseno-colaborativo`, sin push, para que el usuario lo revise.
- **Si alguna respuesta cambia,** la §9 (R1) dice qué partes se tocan.
- **17/12:** el usuario confirmó en la clarificación todas las respuestas y los huecos H1 a H7 tal como están (H1 entra en la spec como CA-6.3b) y aprobó la spec y este plan.

## 1. Enfoque general
Un módulo nuevo, `diseno`, en el backend lleva el ciclo de cada ambiente:
- **Versiones:** borrador, publicación, liberación de la v1, "lista para aprobar" y aprobación.
- **Observaciones:** marcadores con hilo y estado.
- **Cierre:** el diseño de la obra se cierra cuando todos sus ambientes están aprobados (o excluidos) y se reabre por adicional.

**Qué se reutiliza:**
- Las subidas tus de `archivos/`, con dos entidades nuevas en `RegistroEntidadesArchivo`.
- El alcance de `AccesoObras` y la matriz de permisos (`diseno` ya existe).
- La constancia con IP y User-Agent de la aceptación del presupuesto.
- El outbox con un consumidor por tópico (N-022).
- El barrido horario de BullMQ con reloj inyectable, como en la 007.
- La galería de la 007 para RF-9.

**Puertos:**
- La 008 reemplaza el puerto nulo `DISENO_CERRADO` de la 005 con un `DisenoPuertosModule` que solo depende de Prisma, como `TareasPuertosModule`.
- Lo que depende de specs futuras va por puertos nulos: el chat (016) por `CHAT_DISENO` y el archivado en Documentos (017) por un método nuevo del `DocumentosPort`.

**Web:**
- El visor con marcadores, sobre imágenes y páginas de PDF con `pdfjs-dist`.
- La comparación lado a lado y con deslizador.
- La aprobación con `Deslizar` y sello.
- Las pantallas del cliente se diseñan primero para celular.

## 2. Contexto técnico
- **Lenguaje / versión:** TypeScript. Backend NestJS 12 (ESM), Node ≥ 24. Web Next.js 16 con React 19.
- **Dependencias principales:**
  - Backend: Prisma 7 + PostgreSQL, `@nestjs/outbox`, `@nestjs/bullmq`, `@tus/server` + `@tus/file-store`, sharp y zod 4.
  - `unpdf` pasa de devDependency a dependencia de runtime, para contar las páginas de un PDF.
  - Web: `tus-js-client`, `openapi-fetch` y, nueva, `pdfjs-dist`.
- **Almacenamiento:** PostgreSQL. Los archivos van detrás de `AlmacenamientoPort` (local o Drive).
- **Testing:**
  - Vitest: unit al lado del código; e2e en `test/e2e/` con Testcontainers.
  - Dobles en `test/e2e/apoyo/dobles.ts` (`RelojFalso`, notificador).
  - Playwright en la web.
- **Código existente afectado.** Rutas relativas a `src/modules/` del backend; "W" = web.
  - **Obras (005):**
    - `obras/puertos/puertos.ts`: `DISENO_CERRADO` sale de `PUERTOS_OBRAS` y `DocumentosPort` gana `alAprobarDiseno`.
    - `obras/obras.module.ts`: importa `DisenoPuertosModule` y exporta `DOCUMENTOS`.
    - `obras/checklist/checklist.service.ts`: `ChecklistCompletoPort` gana `pendientes(obraId, ambiente)`.
    - `obras/equipo/equipo.service.ts`: quitar el diseñador de una obra con versiones de diseño responde 409.
    - Sin cambios: `obras/acceso.ts` e `inicio/` (la condición `DISENO_APROBADO` ya existe).
  - **Archivos:**
    - `archivos/subidas.ts`: `maxSize` pasa a ser una función; las entidades con streaming no leen el archivo entero a memoria.
    - `archivos/registro.ts`: `DefinicionEntidadArchivo` gana `tamanoMaximoPara?(mime)` y `porStreaming?`.
    - `archivos/tipos.ts`: firmas de DWG, DXF y SKP.
    - `archivos/archivos.service.ts`: `clienteDe` resuelve las entidades nuevas.
  - **Infraestructura:**
    - `src/common/puertos.ts`: `AlmacenamientoPort` gana `guardarDesdeRuta` y `abrir` (stream).
    - `src/infraestructura/almacenamiento.ts`: las implementaciones local y Drive.
  - **Reutilizados:**
    - `src/common/contexto.ts` (`@Contexto()`, IP y UA).
    - El patrón de la constancia de `publico/presupuestos/aceptacion.service.ts`.
    - `sinMetadatos` de `tareas/evidencias/registro.ts`, que se mueve a `archivos/imagenes.ts` para compartirlo.
    - El patrón `FOR UPDATE` + `version` de `tareas/transiciones.ts` y el barrido de `tareas/avisos/trabajos.ts`.
    - La galería de la 007, que ya incluye al Diseñador.
  - **Permisos:** sin cambios en la matriz. `diseno` ya existe: Arq A, Dis E, Cli A; Administración, denegado.
  - **Comunes:**
    - `src/common/errores/codigos.ts` y `src/common/puertos.ts` (`TipoMensaje`).
    - `notificaciones-basicas/plantillas.ts` y las acciones de auditoría.
    - `src/config/entorno.ts` y `.env.example`.
  - **Esquema:** `prisma/schema.prisma` y una migración nueva.
  - **Web:**
    - W `lib/subidas.ts`: los destinos nuevos; los modelos no se comprimen.
    - W `components/ui/deslizar.tsx`.
    - El sello de W `revision.tsx` se extrae a `components/ui/sello.tsx`.
    - W `obras/[id]/carpeta.tsx`: pestaña Diseño.
    - W `mi-obra/`: entrada Diseño.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| I. El flujo arranca con el pago | Sí | El diseño cuelga de la obra, que nace de la seña. |
| II. Visibilidad en el backend | Sí | Cada perfil recibe su proyección; fuera de su alcance, 404. **Cliente y contacto:** solo lo publicado; nunca borradores, la v1 por liberar, marcadores internos, sus mensajes ni el motivo de una devolución. **Diseñador:** solo sus obras, sin datos del adicional (regla 5). **Administración, Contratista y Sis:** 403. Un e2e recorre todos los JSON. |
| III. La arquitecta aprueba | Sí | Solo la Arquitecta libera la v1, devuelve, excluye ambientes y reabre por adicional. |
| IV. Trazabilidad | Sí | Versiones, mensajes, aprobaciones, reaperturas y cambios de estado no se modifican después de escritos. La aprobación guarda fecha, hora, IP y UA. Las máquinas de estado pasan a `estados.md`. |
| V. API primero | Sí | Todo queda en OpenAPI salvo las rutas tus, como hoy. |
| VI. Mobile-first e ids del cliente | Sí | Versión, marcador y mensaje aceptan el uuid del cliente (alta idempotente). |
| VII. Contexto argentino | Sí | `hoyEnArgentina`. Los 3 días son corridos (aclaración). |
| VIII. Configurable | No (parcial) | Variables de entorno hasta la 020 (§10). |
| IX. Almacenamiento intercambiable | Sí | Todo pasa por `AlmacenamientoPort`, con streaming en sus dos implementaciones. |
| X. Simple e identidad | Sí | Chinches numeradas de 44 px; el sello respeta "reducir movimiento"; lenguaje llano. |
| XI. Calidad | Sí | Unit de tabla para estados, cierre, recordatorio y tipos de archivo; un e2e por RF y uno de visibilidad; Playwright en celular. |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
  subgraph D8[008 diseno]
    DP[DisenoPuertosModule<br/>solo Prisma]
    VER[versiones]
    ARC[archivos: tus diseno-version<br/>y diseno-adjunto, descarga]
    OBS[observaciones]
    APR[aprobacion: aprobar, excluir,<br/>incluir, reabrir]
    AV[avisos y consumidores]
    JOB[barrido horario: recordatorio]
    DOM[dominio puro]
  end
  DP -- DISENO_CERRADO --> INI[005 inicio de obra]
  VER -- CHECKLIST_COMPLETO.pendientes --> CHK[005 checklist]
  APR -- presupuestos con obraId ACEPTADO --> PRE[003 adicionales]
  VER & OBS & APR -- outbox diseno.* --> AV
  AV -- DOCUMENTOS.alAprobarDiseno --> P17[(017 nulo)]
  AV -- CHAT_DISENO --> P16[(016 nulo)]
  ARC --> TUS[archivos: tus + streaming]
  GAL[007 galería] -. RF-9 .-> DIS((Diseñador))
```

**Backend, `src/modules/diseno/`:**
- **`dominio/`:** funciones puras, con tests de tabla.
  - `estados.ts`: las máquinas de la versión, la observación y el ambiente, con quién puede cada acción.
  - `cierre.ts`: es cerrable cuando todo ambiente (del checklist o con fila) está APROBADO o EXCLUIDO y hay al menos uno APROBADO.
  - `recordatorio.ts`.
  - `archivos.ts`: tipo por mime y límite por tipo.
- **`acceso.ts`:** `AccesoObras.obra()`; una obra sin diseño responde 404. Exige la obra en Pendiente de inicio, En curso o Suspendida para escribir. El contacto necesita APROBAR para escribir.
- **`transiciones.ts`:** `FOR UPDATE` + `version`, con las tablas de cambios.
- **`versiones/`:** borrador, edición, descarte, publicar, liberar, devolver, lista para aprobar; listas y detalle por perfil.
- **`archivos/`:**
  - El registro tus de `diseno-version` (Dis, versión en BORRADOR, 30 archivos, límite por tipo, cuenta páginas de PDF y endereza la orientación EXIF).
  - El de `diseno-adjunto` (foto de referencia sin EXIF).
  - La descarga en stream: `inline` para imagen y PDF, `attachment` para modelos (CA-1.4).
- **`observaciones/`:** marcador (su primer mensaje), respuestas, transiciones y listas.
- **`aprobacion/`:** aprobar con constancia y cierre; excluir e incluir un ambiente ("Sin diseño"); reabrir por adicional.
- **`avisos/`:** consumidores `diseno-avisos`, `diseno-documentos` y `diseno-chat`; cola `diseno` con un repetible horario.
- **`puertos/`:** `CHAT_DISENO` nulo (`alCerrar`, `alReabrir`) y `DisenoCerradoReal`.

**Cómo se reemplazan los puertos:**

| Puerto | Hoy | Con la 008 |
|---|---|---|
| `DISENO_CERRADO` (005) | Nulo (`OBRAS_SIMULAR_CONDICIONES`) | `DisenoCerradoReal`: `obras.diseno_cerrado_en IS NOT NULL`. La simulación deja de cubrir el diseño. |
| `CHECKLIST_COMPLETO` (005) | `completo` | Suma `pendientes(obraId, ambiente)`. |
| `DOCUMENTOS` (005) | `alCrearObra` | Suma `alAprobarDiseno`, que sigue nulo hasta la 017. |
| `CHAT_DISENO` (nuevo) | — | Nulo hasta la 016. |

**Cambios en código existente:**
- **tus:** `maxSize` toma el máximo de las entidades registradas (200 MB). El límite por entidad y tipo se valida al crear y al terminar. Las entidades con streaming leen solo los primeros bytes para detectar el tipo y se guardan con `guardarDesdeRuta`.
- **Firmas:**
  - DWG: `AC10xx`.
  - DXF ASCII: `0` / `SECTION` al principio.
  - DXF binario: `AutoCAD Binary DXF`.
  - SKP: `FF FE FF 0E` o ZIP (`PK`) con extensión `.skp`.
- **Equipo:** quitar el diseñador de una obra con versiones responde 409. Cambiarlo por otro se permite.

## 5. Modelo de datos
Una migración, `20261217010000_diseno_colaborativo`. Las FK nuevas son `RESTRICT`. Los CHECK y los índices parciales van en SQL.

**Enums:**
- `estado_version_diseno`: BORRADOR, POR_LIBERAR, PUBLICADA, APROBADA, REEMPLAZADA.
- `estado_ambiente_diseno`: ABIERTO, APROBADO, EXCLUIDO.
- `estado_observacion`: PENDIENTE, EN_REVISION, CORREGIDO, APROBADO.
- `tipo_archivo_diseno`: IMAGEN, PDF, MODELO.

**`obras`:** `diseno_cerrado_en timestamptz NULL`. La 008 lo escribe en la misma transacción que la aprobación que cierra y lo pone en NULL al reabrir. Con cada cambio incrementa `obras.version`.

| Tabla | Campos clave | Notas |
|---|---|---|
| `ambientes_diseno` | `obra_id`, `nombre` (texto exacto de `ItemChecklist.ambiente`), `estado`, `version_aprobada_id?`, `aprobado_en?`, `motivo_exclusion?`, `version` | UNIQUE `(obra_id, nombre)`; se crea la primera vez que se usa. |
| `versiones_diseno` | `obra_id`, `ambiente_id`, `numero?` (al publicar por primera vez), `titulo`, `notas?`, `estado`, `creada_por`, `publicada_en?`, `liberada_por?`, `liberada_en?`, `lista_para_aprobar_en?`, `respuesta_cliente_en?`, `recordatorio_enviado_en?`, `version` | UNIQUE `(ambiente_id, numero)`. UNIQUE parcial: una versión en curso (BORRADOR o POR_LIBERAR) y una PUBLICADA por ambiente. |
| `archivos_version_diseno` | `version_id`, `archivo_id` UNIQUE, `tipo`, `paginas?`, `orden` | Se borran solo en BORRADOR. |
| `marcadores_diseno` | `version_id`, `ambiente_id`, `archivo_version_id`, `pagina?`, `x`, `y` (numeric 7,6), `numero`, `interno`, `autor_id`, `estado`, `resuelto_en_version_id?`, `version` | CHECK de rango de x, y y página. UNIQUE `(version_id, interno, numero)`. |
| `mensajes_marcador` | `marcador_id`, `autor_id`, `texto` (2000), `adjunto_archivo_id?` | No se modifican. |
| `cambios_estado_version_diseno` | `version_id`, `de?`, `a`, `usuario_id?`, `motivo?` | El motivo de una devolución solo lo ven Arq y Dis. |
| `cambios_estado_observacion` | `marcador_id`, `de`, `a`, `usuario_id`, `comentario?`, `version_resolvente_id?` | |
| `aprobaciones_diseno` | `obra_id`, `ambiente_id`, `version_id` UNIQUE, `usuario_id`, `ip`, `user_agent`, `texto` | La constancia de CA-6.2. Nunca se borra (CA-8.2). |
| `reaperturas_diseno` | `ambiente_id`, `presupuesto_adicional_id`, `motivo`, `usuario_id` | RF-8. |

**Coordenadas de los marcadores:**
- **Imagen:** x e y relativas (0 a 1, origen arriba a la izquierda) a la imagen ya orientada. Si el EXIF trae una orientación distinta de 1, se endereza al subir.
- **PDF:** `pagina` (1..`paginas`) y x, y relativas al viewport de la página con escala 1.
- **Modelos:** no admiten marcadores.

## 6. Contratos / interfaces
Toda escritura de estado lleva la `version` de la entidad. Si no coincide, responde 409 `DISENO_MODIFICADO`. Bloquea con `FOR UPDATE` la fila del ambiente; aprobar, excluir y reabrir bloquean también la obra. Una transición no permitida responde 409 `TRANSICION_INVALIDA`.

### 6.1 Máquinas de estado (se agregan a `.sdd/base/estados.md`)
**Versión de diseño:**
- `Borrador → PorLiberar`: el Diseñador publica la v1.
- `Borrador → Publicada`: el Diseñador publica la v ≥ 2. La publicada anterior pasa a `Reemplazada`.
- `PorLiberar → Publicada`: la Arquitecta libera. Exige el checklist del ambiente completo (CA-2.2).
- `PorLiberar → Borrador`: la Arquitecta devuelve con comentario. Sigue siendo v1.
- "Lista para aprobar" es una marca sobre la `Publicada`, no un estado.
- `Publicada → Aprobada`: el cliente aprueba. Exige que esté marcada lista y el ambiente ABIERTO.
- `Aprobada` es final. Solo un borrador que nunca se publicó se puede descartar.

**Observación:**
- `Pendiente → EnRevision` y `EnRevision → Corregido`: el Diseñador.
- `Pendiente → Corregido`: el Diseñador, a mano o al publicar una versión que la resuelve.
- `Corregido → Aprobado` y `Corregido → Pendiente` (con comentario): el cliente. En un marcador interno, la Arquitecta.

**Ambiente:**
- `Abierto → Aprobado`: el cliente.
- `Aprobado → Abierto`: la Arquitecta, por adicional.
- `Abierto → Excluido`: la Arquitecta, sin versiones.
- `Excluido → Abierto`: la Arquitecta. Si el diseño está cerrado, por adicional.

### 6.2 Endpoints (bajo `/api/v1`)
Abreviaturas: **Arq**, **Dis** (solo sus obras), **Cli** (titular), **Cto** (contacto: lee; escribe y aprueba solo con permiso Completo).

| Endpoint | Perfil | Qué hace | Errores |
|---|---|---|---|
| `GET /obras/{id}/diseno` | Arq, Dis, Cli, Cto | Resumen: cerrado y, por ambiente, estado, versión vigente, última y observaciones abiertas. El cliente no ve ambientes sin nada publicado ni las exclusiones. | NO_ENCONTRADO, SIN_PERMISO |
| `GET /obras/{id}/diseno/versiones?ambienteId&estado` | Arq y Dis: todas; Cli y Cto: las publicadas alguna vez | Lista según el perfil. | NO_ENCONTRADO |
| `POST /obras/{id}/diseno/versiones` `{id, ambiente, titulo, notas?}` | Dis | Crea el BORRADOR. | VALIDACION (ambiente fuera del checklist), AMBIENTE_CERRADO, VERSION_EN_CURSO, TRANSICION_INVALIDA |
| `GET /diseno/versiones/{vid}` | Según el perfil | Detalle con archivos (`tipo`, `paginas`, `miniatura`, `enVisor`). | NO_ENCONTRADO |
| `PATCH /diseno/versiones/{vid}` `{version, titulo?, notas?}` | Dis | Solo en BORRADOR. | DISENO_MODIFICADO, TRANSICION_INVALIDA |
| `DELETE /diseno/versiones/{vid}` | Dis | Descarta un borrador que nunca se publicó. | TRANSICION_INVALIDA |
| tus `entidad = diseno-version` | Dis | CA-1.1b. | 413, 415, 403, 404, 400 |
| `DELETE /diseno/versiones/{vid}/archivos/{archivoId}` | Dis | Solo en BORRADOR. | TRANSICION_INVALIDA |
| `GET /diseno/versiones/{vid}/archivos/{archivoId}[/miniatura]` | Según el perfil | Stream, `inline` o `attachment` (CA-1.4). | NO_ENCONTRADO |
| `POST /diseno/versiones/{vid}/publicar` `{version, resuelve?}` | Dis | Numera y publica (v1 Por liberar; v ≥ 2 Publicada); las observaciones de `resuelve` pasan a Corregido. | VERSION_SIN_ARCHIVOS 422, VALIDACION, DISENO_MODIFICADO, AMBIENTE_CERRADO |
| `POST /diseno/versiones/{vid}/liberar` `{version}` | Arq | CA-2.2, CA-2.3. | CHECKLIST_INCOMPLETO 409 con `faltantes`, TRANSICION_INVALIDA |
| `POST /diseno/versiones/{vid}/devolver` `{version, comentario}` | Arq | CA-2.1. | VALIDACION |
| `POST /diseno/versiones/{vid}/lista-para-aprobar` `{version}` | Dis | CA-6.1. | TRANSICION_INVALIDA |
| `POST /diseno/versiones/{vid}/aprobar` `{version, confirmo: true}` | Cli, Cto Completo | CA-6.2 a 6.4. | TRANSICION_INVALIDA, AMBIENTE_CERRADO, DISENO_MODIFICADO |
| tus `entidad = diseno-adjunto` | Cli, Cto Completo, Arq, Dis | CA-3.2: foto de referencia sin EXIF. | 413, 415, 403 |
| `GET /diseno/versiones/{vid}/marcadores` | Según el perfil (Cli y Cto, sin internos) | Marcadores con hilo. | NO_ENCONTRADO |
| `GET /obras/{id}/diseno/observaciones?ambienteId&estado` | Arq, Dis; Cli y Cto (sin internos) | Observaciones del ambiente. | |
| `POST /diseno/versiones/{vid}/marcadores` `{id, archivoId, pagina?, x, y, texto, adjuntoId?}` | Cli y Cto Completo (versión Publicada); Arq (interno) | CA-3.1 a 3.3. | VALIDACION, AMBIENTE_CERRADO, TRANSICION_INVALIDA |
| `POST /diseno/marcadores/{mid}/mensajes` `{id, texto, adjuntoId?}` | Del cliente: Cli, Cto, Dis, Arq. Interno: Arq y Dis | CA-4.2. | NO_ENCONTRADO, AMBIENTE_CERRADO |
| `POST /diseno/marcadores/{mid}/transiciones` `{version, accion, comentario?}` | Dis: REVISAR y CORREGIR. Cli y Cto (Arq en internos): APROBAR y DEVOLVER | CA-4.1, CA-4.3. | TRANSICION_INVALIDA, VALIDACION, DISENO_MODIFICADO |
| `POST /obras/{id}/diseno/ambientes/excluir` `{ambiente, motivo, version?}` | Arq | "Sin diseño" (H1). | TRANSICION_INVALIDA |
| `POST /obras/{id}/diseno/ambientes/incluir` `{ambienteId, version}` | Arq | EXCLUIDO → ABIERTO con el diseño abierto. | TRANSICION_INVALIDA |
| `POST /obras/{id}/diseno/ambientes/reabrir` `{ambiente, presupuestoAdicionalId, motivo}` | Arq | RF-8. | VALIDACION, TRANSICION_INVALIDA |

- **Errores nuevos:** DISENO_MODIFICADO 409, CHECKLIST_INCOMPLETO 409, AMBIENTE_CERRADO 409, VERSION_EN_CURSO 409, VERSION_SIN_ARCHIVOS 422.
- **Auditoría:** DISENO_V1_LIBERADA, DISENO_V1_DEVUELTA, DISENO_AMBIENTE_APROBADO, DISENO_AMBIENTE_EXCLUIDO, DISENO_AMBIENTE_REABIERTO.

### 6.3 Eventos del outbox
Claves: `diseno-amb-<ambienteId>` para versiones, observaciones y ambientes; `diseno-obra-<obraId>` para `diseno.cerrado` y `diseno.reabierto`.

| Tópico | Consumidor | Efecto |
|---|---|---|
| `diseno.version-por-liberar` | `diseno-avisos` | Aviso a la Arquitecta (CA-1.3) |
| `diseno.version-devuelta` | `diseno-avisos` | Aviso al Diseñador, con el comentario |
| `diseno.version-publicada` | `diseno-avisos` | Aviso al cliente (CA-1.3, CA-2.3) |
| `diseno.lista-para-aprobar` | `diseno-avisos` | Aviso al cliente (CA-6.1) |
| `diseno.observacion-creada` | `diseno-avisos` | Aviso al Diseñador (CA-3.3) |
| `diseno.observacion-devuelta` | `diseno-avisos` | Aviso al Diseñador (CA-4.3) |
| `diseno.ambiente-aprobado` | `diseno-avisos`, `diseno-documentos` | Aviso a Arq y Dis; `DOCUMENTOS.alAprobarDiseno` (CA-6.4) |
| `diseno.ambiente-reabierto` | `diseno-avisos` | Aviso al Diseñador y al cliente (CA-8.1), sin datos del adicional |
| `diseno.cerrado` | `diseno-chat`, `diseno-avisos` | `CHAT_DISENO.alCerrar` y aviso a Arq y Dis (CA-6.3, CA-7.1 a 7.3) |
| `diseno.reabierto` | `diseno-chat` | `CHAT_DISENO.alReabrir` (CA-8.1) |

**Barrido horario (CA-6.5):**
- **Busca** versiones PUBLICADA sin recordatorio, cuya referencia (`max(publicada_en, lista_para_aprobar_en)`) tenga 3 días o más y sin respuesta del cliente posterior a esa referencia.
- **Marca** con un UPDATE condicional, así sale una sola vez por versión.
- **Avisa** al cliente y a la Arquitecta.
- **"Responder"** es crear un marcador o un mensaje, aprobar o devolver una observación de esa versión, o aprobarla (H3).

**Notificaciones:** solo email hasta la 018; las respuestas en hilos no notifican.

### 6.4 Web
- **`lib/diseno.ts`:** puro y con tests. Conversión de coordenadas relativas, rótulos de marcadores (1..n e I-n) y textos de estados.
- **Visor:** imagen con una capa de chinches; PDF con `pdfjs-dist` en un canvas y la misma capa.
- **Comparar:** lado a lado (apiladas en el celular) y superpuesto con `clip-path` controlado por un `range` accesible. Los modelos no se comparan.

### 6.5 Parámetros de entorno (pasan a la 020)
| Variable | Defecto | Uso |
|---|---|---|
| `DISENO_IMAGEN_MAX_BYTES` | 26214400 (25 MB) | Imágenes, PDF y adjuntos |
| `DISENO_MODELO_MAX_BYTES` | 209715200 (200 MB) | DWG, DXF y SKP |
| `DISENO_ARCHIVOS_POR_VERSION` | 30 | CA-1.1b |
| `DISENO_DIAS_RECORDATORIO` | 3 | CA-6.5 (días corridos) |

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 (CA-1.1 a 1.4, 1.1b) | `versiones/`, `archivos/` (`diseno-version`), tus con `maxSize` dinámico y streaming, firmas nuevas | **Unit:** tipos y límites; firmas; almacenamiento con stream. **E2e `diseno-publicacion`:** ambiente fuera del checklist da 400; imagen, PDF y modelo; 413 y 415; el archivo 31 da 400; numeración por ambiente; la v1 queda Por liberar y avisa; la v2 se publica directo y la v1 queda Reemplazada; descarga `inline` o `attachment`; sin archivos da 422; versión vieja da 409; borrador idempotente. |
| RF-2 (CA-2.1 a 2.3) | liberar, devolver, `CHECKLIST_COMPLETO.pendientes`, marcadores internos | **E2e `diseno-liberacion`:** el cliente no ve la v1 ni los internos; checklist pendiente da 409 con `faltantes`; liberar avisa al cliente; devolver sin comentario da 400; devuelta sigue siendo v1; Dis o Cli que liberan reciben 403. |
| RF-3 (CA-3.1 a 3.3) | `observaciones/`, `diseno-adjunto` | **E2e `diseno-observaciones`:** marcador en una imagen y en la página 2 de un PDF; página o coordenadas inválidas o un modelo dan 400; numeración separada de los internos; adjunto sin EXIF; aviso al Diseñador; contacto Solo lectura 403. **W unit:** coordenadas. |
| RF-4 (CA-4.1 a 4.3) | `dominio/estados.ts`, transiciones, `publicar.resuelve` | **Unit de tabla** de cada transición y actor. **E2e:** el circuito completo, incluida la devolución con comentario. |
| RF-5 (CA-5.1) | W `comparar.tsx`, `lib/diseno.ts` | **E2e:** el cliente baja archivos de versiones Publicada y Reemplazada. **W unit:** encuadre. **Playwright:** el deslizador. |
| RF-6 (CA-6.1 a 6.5) | lista para aprobar, aprobar con constancia, `cierre.ts`, `DisenoCerradoReal`, barrido | **Unit:** `cierre.spec.ts`, `recordatorio.spec.ts`. **E2e `diseno-aprobacion`:** aprobar sin marcar lista da 409; IP y UA; ambiente cerrado da 409; el último ambiente (o una exclusión) cierra; la condición de inicio queda cumplida; un solo `diseno.cerrado` aun con aprobaciones concurrentes; DOCUMENTOS llamado. **E2e `diseno-recordatorios`** con `RelojFalso`. **Playwright:** aprobar con Deslizar y el sello. |
| RF-7 (CA-7.1 a 7.3) | `diseno.cerrado` y `diseno.reabierto`, `CHAT_DISENO` nulo | **E2e:** con un doble del chat, `alCerrar` se llama una vez y `alReabrir` al reabrir; un ambiente que no cierra no lo llama. |
| RF-8 (CA-8.1, 8.2) | `aprobacion/reabrir`, `reaperturas_diseno` | **E2e:** un adicional ajeno o no aceptado da 400; reabrir borra el cierre y la condición de inicio vuelve a no cumplida; la siguiente es v(n+1) y se publica directo; la aprobación anterior queda; el Diseñador no ve el adicional. |
| RF-9 (CA-9.1) | La galería de la 007 | Ya cubierto por `tareas-visibilidad`; se suma el Diseñador de otra obra en `diseno-visibilidad`. |
| Transversales | `acceso.ts`, `transiciones.ts`, `equipo.service.ts` | **E2e `diseno-visibilidad`:** todos los perfiles y el contacto contra cada endpoint y archivo; recorrido profundo del JSON del cliente y del Diseñador; quitar el diseñador con versiones da 409. Los e2e del relevamiento y de evidencias siguen en verde con tus modificado. |

## 8. Alternativas consideradas
- **Ambiente libre escrito por el Diseñador:** descartada. Rompe CA-2.2.
- **Cierre cuando todos los ambientes con versión están aprobados:** descartada. Cerraría antes de que exista la v1 de otro ambiente.
- **Alcance del diseño elegido a mano por la Arquitecta:** descartada a favor de "todos los del checklist, salvo los excluidos". Queda como alternativa (H1).
- **Calcular el cierre al leer, sin `diseno_cerrado_en`:** descartada. Un ambiente nuevo en el checklist reabriría el diseño sin adicional ni evento.
- **Una versión con varios ambientes:** descartada. La numeración y la aprobación son por ambiente (D-010).
- **"Lista para aprobar" como estado:** descartada. Alcanza con una marca de tiempo.
- **Rasterizar el PDF en el servidor:** descartada. Pierde nitidez y suma CPU; `pdfjs-dist` en la web lo resuelve.
- **Leer los archivos a memoria y bajar el límite:** descartada. La spec pide 200 MB.
- **URLs firmadas:** descartada, como en la 007.
- **Reabrir sin adicional:** descartada. Los adicionales existen y la regla 3 exige uno (H5).
- **Notas internas en otra tabla:** descartada. `interno = true` reutiliza el hilo.
- **Un job diferido por versión para el recordatorio:** descartada. Se usa un barrido horario idempotente.

## 9. Riesgos y mitigaciones
- **R1. La spec y el plan no están confirmados.** Si cambia alguna respuesta, se tocan:
  - ambientes libres: el cierre y la validación;
  - límites: solo variables;
  - días hábiles: `recordatorio.ts`;
  - internos visibles: un `WHERE`;
  - RF-7 y CA-6.4: dos consumidores.
- **R2. Subidas de 200 MB.** Cambian tus, el puerto de almacenamiento y la terminación de la subida. Se cubre con tests del puerto y con los e2e existentes de relevamiento y evidencias.
- **R3. Firmas de DXF y SKP.** El SKP moderno es ZIP. Se cubre con muestras mínimas en los tests y, si falla, se relaja a extensión + tamaño, documentado.
- **R4. Coordenadas.** Las imágenes se enderezan al subir; unit de los bordes.
- **R5. Carreras en el cierre.** Candado de la obra y un e2e concurrente.
- **R6. `OBRAS_SIMULAR_CONDICIONES` deja de cubrir el diseño.** Revisar las semillas y los Playwright que inician obras con diseñador.
- **R7. Celular y PDF pesados.** Render por página a pedido.
- **R8. Ruido de emails.** Los hilos no notifican; un recordatorio por versión.
- **R9. Privacidad.** Los adjuntos pierden el EXIF; los logs llevan solo ids.
- **R10. Contacto que aprueba.** Sigue la regla de la 001 (H4).

## 10. Excepciones a la constitución
- **VIII:** variables de entorno hasta la 020 (precedente N-010, 006 y 007).
- **Cambio transversal en `archivos` e infraestructura:** el streaming y el `maxSize` dinámico tocan código de la 002, la 005 y la 007. Se justifica por CA-1.1b y se cubre con sus tests existentes.

## 11. Supuestos y huecos (confirmados por el usuario el 17/12)
**Supuestos:**
- **S1.** Una versión es de un solo ambiente, con el texto exacto del checklist.
- **S2.** El número se asigna al publicar por primera vez; una v1 devuelta sigue siendo v1.
- **S3.** Una sola versión en curso por ambiente.
- **S4.** El cliente aprueba solo una versión marcada lista. Las observaciones abiertas no bloquean: la web avisa.
- **S5.** Los marcadores de la Arquitecta son siempre internos.
- **S6.** Con el ambiente aprobado, nada cambia (regla 4).
- **S7.** El diseño se trabaja con la obra en Pendiente de inicio, En curso o Suspendida. Sin diseñador, 404.
- **S8.** Solo email hasta la 018.
- **S9.** RF-9 lo resuelve la galería de la 007.

**Huecos, con su respuesta por defecto:**
- **H1.** El checklist inicial solo crea ítems en cocina y lavadero (N-015). Para diseñar otro ambiente, la Arquitecta agrega un ítem. Un ambiente que no lleva diseño se marca "Sin diseño".
- **H2.** `estados.md` se completa con la devolución de la v1, la marca "lista", el estado del ambiente y los actores de la observación.
- **H3.** Qué cuenta como "responder", según §6.3.
- **H4.** El contacto Completo puede aprobar (regla de la 001).
- **H5.** Reabrir exige un adicional.
- **H6.** No se puede quitar el diseñador de una obra con versiones; sí cambiarlo.
- **H7.** Las observaciones abiertas al aprobar quedan en su estado.

## 12. Notas de implementación
- **Permisos de la matriz:** el nivel A es LEER + APROBAR, no EDITAR. Por eso las rutas solo de la Arquitecta (liberar, devolver, marcadores, excluir, incluir, reabrir) y la aprobación del cliente piden `diseno/APROBAR`; las del Diseñador, `diseno/EDITAR`. Lo que hacen varios roles (mensajes del hilo, cambios de estado de una observación, foto de referencia) pide `diseno/LEER` en la ruta, y el servicio exige escribir según el rol (`AccesoDiseno.exigirEscribir`). El contacto Solo lectura queda afuera ahí.
- **Errores de forma:** VALIDACION es 400, como en el resto del proyecto.
- **Archivos:** las imágenes RASTER pierden el EXIF al registrarse (`archivos/imagenes.ts`, compartido con la 007). Solo los modelos (DWG, DXF, SKP) se guardan por streaming, sin cargarlos en memoria (`guardarDesdeRuta`); los PDF (hasta 25 MB) se leen enteros para contar sus páginas. Los PDF y los modelos conservan sus metadatos. El tamaño máximo depende del tipo (`DISENO_IMAGEN_MAX_BYTES`, `DISENO_MODELO_MAX_BYTES`). Las páginas de un PDF se cuentan con `unpdf`.
- **Foto de referencia de un hilo:** el cliente genera el id del archivo y lo manda en los metadatos tus (Constitución VI), como el `fotoId` de la 007; sin id, 400.
- **Cierre:** `DisenoCerradoReal` reemplaza al nulo de la 005. Quitar el Diseñador de una obra con versiones da 409 (H6).
- **Eventos:** el e2e espera a que el evento del outbox figure publicado: se marca cuando terminaron todos sus consumidores.
- **Después de la verificación (T028–T034):** el resumen devuelve `puedeEscribir` (permiso y obra que admite cambios) y la web oculta marcar, responder y aprobar al contacto Solo lectura. Liberar revisa el checklist dentro de la transacción. El recordatorio sigue contando cualquier respuesta del cliente en el ambiente para la versión publicada vigente (H3): una respuesta sobre la versión anterior también muestra que el cliente está mirando. El barrido no recuerda en obras suspendidas. Comparar usa la primera imagen o, si no hay, la página 1 del primer PDF, contra cualquier versión publicada del ambiente. Un borrador va a la Arquitecta solo si ninguna versión del ambiente se publicó todavía. Descartar un borrador que nunca se publicó borra también sus cambios de estado.
- **Web:** no hay todavía pantalla para asignar el equipo de la obra (spec 005 lo expone solo por la API). El Playwright asigna el Diseñador con un script sobre la base (`tests/e2e/obra-con-diseno.mts`). El aviso de una acción vive en el componente de arriba, porque el panel del ambiente se vuelve a montar cuando cambia su versión.
