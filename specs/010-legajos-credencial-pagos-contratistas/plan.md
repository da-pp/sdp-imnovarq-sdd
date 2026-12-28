# Plan técnico 010: Legajos, credencial QR y pagos a contratistas

- **Estado:** Aprobado (delegado, modo automático 28/12/2026; ver `AUTONOMIA.md`)
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-28

## 1. Enfoque general
Se crean dos módulos en el backend: `legajos` (grupos A y B de la spec: legajo, documentación, ayudantes, cambios de CBU, vencimientos y credenciales con su página pública) y `pagos-contratistas` (grupo C: pagos, anticipos y mis cobros). Los dos reemplazan puertos nulos que ya existen:
- `HABILITACION_CONTRATISTA` (007): guarda del envío y de la reasignación, más el filtro por gremio de los candidatos.
- `LEGAJOS` (001): legajo vacío al dar el alta y revocación de credenciales con la baja.

La habilitación **no se guarda**: una función pura la calcula con el legajo, los documentos vigentes y la fecha. Así la usan la asignación, el Gantt (aviso "Legajo incompleto"), la credencial y el QR. El pago reutiliza `PagosTareas.marcarPagadas` (007), que ya hace la transición `APROBADA → PAGADA` con `FOR UPDATE` dentro de la transacción del pago.

Archivos (foto, documentos, comprobantes) por tus con el registro de entidades y `sinMetadatos`, como en la 007 y la 009. Los avisos son solo por email (regla 7), por el outbox, y los vencimientos los recorre un barrido diario en BullMQ como el de cobros.

Datos sensibles (DNI, CUIT, CBU/alias, fecha de nacimiento): se proyectan por perfil en cada respuesta y nunca van en el outbox, en los datos de los emails ni en los logs. En la auditoría, el CBU queda enmascarado.

## 2. Contexto técnico
- **Lenguaje / versión:** TypeScript; NestJS 11 ESM + Prisma 7 (adapter-pg) en el backend, Next.js 16 + React 19 en la web.
- **Dependencias principales:** zod, `@nestjs/outbox`, BullMQ (`upsertJobScheduler`), tus y sharp vía `archivos/imagenes.ts`, `Cifrador` (`auth/cifrado.ts`), `hashDeToken` (`presupuestos/envio/enlace.ts:8`), `qrcode` (ya está en la web: `app/(auth)/_componentes/codigo-qr.tsx`). **Ninguna nueva.**
- **Almacenamiento:** PostgreSQL (una migración aditiva `legajos_credencial_pagos`); archivos por `AlmacenamientoPort` en las carpetas `legajo-<id>` y `pagos-contratistas`.
- **Testing:** Vitest (unit al lado del código, `test/visibilidad`, `test/arquitectura/serializadores.spec.ts`), e2e con Testcontainers (`test/e2e`, `crearAppDePrueba`), Playwright (web).
- **Código existente afectado:**
  - `prisma/schema.prisma`: modelos nuevos; relaciones inversas en `Usuario`, `Rubro`, `Archivo`, `Tarea`, `Obra`.
  - `src/common/puertos.ts:186-190`: `LegajosPort` suma `alDarDeBaja(usuarioId, tx)`; `TipoMensaje` suma los tipos de §6.6.
  - `src/infraestructura/infraestructura.module.ts:30`: `LEGAJOS` pasa de `LegajosNulos` a `LegajosReal`, igual que `TareasAbiertasReal`.
  - `src/modules/usuarios/usuarios.service.ts:141` (alta: `crearVacio` también para DISENADOR) y `:179-233` (baja: `legajos.alDarDeBaja(id, tx)` en la transacción).
  - `src/modules/tareas/puertos/puertos.ts`: tipo `Habilitacion` con más motivos, método `habilitados()` en lote; se quita el nulo de `PUERTOS_TAREAS`.
  - `src/modules/tareas/tareas.module.ts`: importa `LegajosPuertosModule`.
  - `src/modules/tareas/asignacion/asignacion.service.ts:150,264,364,422`: usa el puerto real; `candidatos` pasa a usar `metricasContratistas` compartida.
  - `src/modules/tareas/dominio/estados.ts:143`: `obraPermite('PAGAR')` acepta la obra cancelada (H19).
  - `src/modules/tareas/galeria/galeria.service.ts:106,143-153`: `tieneFoto` real y ruta de la foto.
  - `src/modules/cronograma/vistas/gantt.ts:100-106` y `cronograma.module.ts`: habilitación del contratista en el Gantt (CA-1.5).
  - `src/modules/archivos/{registro.ts, archivos.service.ts:150-175, miniaturas.processor.ts:43-72}`: carpeta según la entidad (H22).
  - `src/modules/auditoria/auditoria.service.ts`, `src/common/errores/codigos.ts`, `src/common/privacidad/enmascarar.ts`, `src/common/validacion/` (`cbu.ts` nuevo), `src/modules/notificaciones-basicas/plantillas.ts`, `src/config/entorno.ts`.
  - Tests: `test/e2e/apoyo/datos.ts:52` (`crearUsuario`), `test/e2e/apoyo/dobles.ts:213`, `test/e2e/tareas-asignacion.e2e-spec.ts:71,200`, `test/arquitectura/serializadores.spec.ts`.
  - Web: `components/cabecera.tsx`, `lib/perfiles.ts`, `lib/subidas.ts`, `lib/api/schema.d.ts`, `app/(estudio)/administracion/a-pagar/a-pagar.tsx`, `app/(estudio)/obras/[id]/cronograma/{tarea-007.tsx:137,215,224,516, gantt.tsx:222}`, `components/obras/galeria.tsx:119-127`, `tests/e2e/crear-personal.mts`.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|---|---|---|
| I. El flujo arranca con el pago | Sí | Pagos y anticipos cuelgan de tareas y obras, que existen recién después de la seña. |
| II. Visibilidad en el backend | Sí | Hay proyecciones explícitas por perfil (§6.5) con esquemas `strictObject`. La Arquitecta nunca recibe DNI, CUIT, CBU, alias ni fecha de nacimiento; al cliente solo le llegan nombre, apellido y foto por la galería. Lo de otro titular o fuera de alcance responde 404; Sis recibe 403. El e2e de visibilidad recorre el JSON en profundidad buscando claves y valores sensibles. |
| III. La Arquitecta aprueba | Sí | Solo se paga lo que la Arquitecta aprobó (`APROBADA`, regla 2); Administración no ve fotos. |
| IV. Trazabilidad | Sí | Los documentos se versionan y no se borran (`actual`). Hay tabla `cambios_cbu` con estados; pagos y descuentos no se modifican; credenciales revocadas con fecha, autor y motivo. Se auditan cambios de CBU (enmascarado), pagos, anticipos, credenciales y ediciones del legajo (solo nombres de campos). Las máquinas de estado nuevas van a `estados.md`. |
| V. API primero | Sí | Todo queda en OpenAPI. El QR lo arma el cliente con la URL que da la API, así la app futura no necesita cambios. Las rutas tus quedan fuera, como hoy. |
| VI. Mobile-first e ids del cliente | Sí | Las altas (ayudante, documento, cambio de CBU, anticipo, pago) aceptan el uuid del cliente con `idDelCliente`; todas las tablas tienen `updated_at`. La credencial, la página del QR, mi legajo y mis cobros se diseñan primero para celular. |
| VII. Contexto argentino | Sí | Pesos con decimal exacto (`presupuestos/dominio/decimal.ts`), transferencia con comprobante o efectivo con recibo firmado, sin factura. Validación de CBU con dígitos verificadores, CUIT módulo 11 (`cuitValido`), `hoyEnArgentina`. |
| VIII. Configurable | No (parcial) | Los días de aviso (30, 15) y el tamaño máximo de archivo van por variable de entorno hasta la 020 (ver §11). |
| IX. Almacenamiento intercambiable | Sí | Todo pasa por `AlmacenamientoPort` vía tus; la carpeta la decide la entidad (H22). |
| X. Simple e identidad | Sí | Una acción principal por pantalla: Administración completa pendientes, paga lo aprobado; el contratista muestra su credencial. Lenguaje llano ("Credencial no válida", "Habilitado hoy: Sí/No"), `Aviso`, `Deslizar`, áreas táctiles de 44 px, sin border-radius. |
| XI. Calidad | Sí | Tests de tabla para CBU, completitud, habilitación, vencimientos y descuentos; un e2e por RF, más visibilidad y migración; Playwright en celular. Nada fuera del MVP: sin pagos parciales, sin USD, sin pagos a diseñadores. |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
  U[usuarios: alta / baja] -- LEGAJOS.crearVacio / alDarDeBaja --> L[legajos]
  L --> LG[(legajos, documentos, ayudantes, credenciales, cambios_cbu)]
  T[tareas: enviar / reasignar / candidatos] -- HABILITACION_CONTRATISTA --> LP[legajos-puertos]
  CR[cronograma: Gantt] -- habilitados --> LP
  LP --> LG
  Q[GET /publico/credenciales/:token] --> L
  L -- outbox legajos.* --> AV[legajos-avisos: email]
  B[barrido diario 8 h] --> L
  P[pagos-contratistas] -- PagosTareas.marcarPagadas --> T
  P --> PG[(pagos, pagos_tareas, anticipos, descuentos)]
  P -- outbox pagos-contratistas.pago-registrado --> AV
  L -- tus --> AR[archivos]
  P -- tus --> AR
  G[galería 007] -- foto del legajo --> LG
```

**`src/modules/legajos/`**
- `dominio/` (funciones puras, tests de tabla):
  - `completitud.ts`: `faltantes(legajo, perfil)` devuelve la lista de campos que faltan.
    - Contratista: DNI, fecha de nacimiento, foto, teléfono (de la cuenta), CUIT, condición IVA, banco, CBU o alias, al menos un gremio, zona, cantidad de ayudantes y los tres documentos cargados.
    - Diseñador: identidad, fiscal y bancario, sin documentos ni gremios (CA-1.4).
    - El nombre de fantasía es opcional.
  - `habilitacion.ts`: `habilitacion(legajo, documentosActuales, fecha, hoy)` devuelve `{ok, motivos[]}`.
    - Motivos: `LEGAJO_INCOMPLETO`, `ART_VENCIDA`, `SEGURO_VENCIDO`, `ANTECEDENTES_VENCIDOS`.
    - Un documento está vigente si `vencimiento ≥ max(fecha, hoy)`; el día del vencimiento cuenta como vigente (H6).
    - `habilitadoHoy(...)` = habilitado hoy + cuenta ACTIVA + al menos una ocupación hoy en una tarea suya en `ABIERTAS` (CA-7.1b).
    - Ayudante: activo, ART vigente hoy y su contratista habilitado hoy.
  - `vencimientos.ts`: `avisoQueCorresponde(vencimiento, hoy, marcas, dias=[30,15])` devuelve `'D30' | 'D15' | 'DIA' | 'VENCIDO' | null`. Si se perdió un día, manda solo el más cercano y marca los anteriores.
  - `estados.ts`: cambio de CBU (`PENDIENTE → CONFIRMADO | RECHAZADO`), credencial (`ACTIVA → REVOCADA`) y ayudante (activo → baja).
- `acceso.ts`: quién ve qué legajo. Administración: todos. Arquitecta: todos, en lectura. Titular: el suyo. El resto recibe 404.
- `vistas.ts`: `legajoCompleto` (Administración y titular), `legajoParaArquitecta` (sin sensibles, con calificación), `resumenLegajo`. Esquemas en `respuestas.ts`.
- `legajos/`: `legajos.controller.ts` y `legajos.service.ts` (lista con pendientes, detalle, edición por Administración, foto, documentos, historial).
- `mi-legajo/`: controlador y servicio del titular (lectura; el contratista edita nombre de fantasía y pide cambio de CBU).
- `ayudantes/`: alta, edición, baja y foto.
- `cbu/`: `cambios-cbu.controller.ts` y `cambios-cbu.service.ts` (solicitar, confirmar, rechazar; `FOR UPDATE` sobre el cambio y el legajo).
- `credenciales/`:
  - `credenciales.service.ts`: `asegurar(persona)` crea la credencial si no hay una activa; también emitir, revocar y armar la vista.
  - `mi-credencial.controller.ts`.
  - `publico.controller.ts` (`@Publico()`, ruta `publico/credenciales`).
  - El token son 16 bytes aleatorios en base64url; se guarda `token_hash` (sha256, para buscar) y `token_cifrado` (para mostrarle el QR al titular).
- `vencimientos/barrido.ts`: cola `legajos`, `upsertJobScheduler('barrido-legajos', {pattern: '0 8 * * *', tz: 'America/Argentina/Buenos_Aires'})`. Marca la columna del aviso de forma condicional y agrega `legajos.vencimiento` al outbox en la misma transacción.
- `avisos/avisos.service.ts`: consumidor `legajos-avisos` (emails de §6.6).
- `archivos/registro.ts`: entidades tus `legajo-foto` y `legajo-documento`, con `idDelCliente`, `normalizar` (`sinMetadatos` en imágenes, PDF tal cual) y `carpeta` = `legajo-<id>`.
- `metricas.ts`: `metricasContratistas(prisma, ids)` (obras, tareas realizadas, % de correcciones, días de atraso, calificación), con la misma consulta que hoy hace `candidatos` (`asignacion.service.ts:375-398`). La asignación pasa a usarla (CA-5.1).
- `puertos/implementaciones.ts`: `HabilitacionContratistaReal` y `LegajosReal`.
- `legajos-puertos.module.ts`: solo Prisma y el reloj, patrón de `materiales-puertos.module.ts`; exporta `HABILITACION_CONTRATISTA`. Lo importan `TareasModule` y `CronogramaModule`.
- `parametros.ts`: `LEGAJOS_ARCHIVO_MAX_BYTES` (10 MB) y `LEGAJOS_DIAS_AVISO` ("30,15").

**`src/modules/pagos-contratistas/`**
- `dominio/descuentos.ts` (puro):
  - `proponer(anticipos, tareas)`: primero los anticipos de las tareas elegidas, después los de sus obras, después el resto, del más viejo al más nuevo, hasta el total.
  - `validar(descuentos, anticipos, total)`: cada descuento es mayor que 0 y no supera el saldo; la suma no supera el total.
  - `repartir(tareas, descuentos)`: reparto por tarea (H18). Cada anticipo se aplica primero a su tarea, después a las tareas de su obra y después al resto, en el orden de aprobación.
- `pagos/`: a pagar (Administración, con la cuenta confirmada), propuesta, registrar, lista, detalle, comprobante.
- `anticipos/`: alta, lista, comprobante.
- `mis-cobros/`: vista del contratista.
- `archivos/registro.ts`: entidad tus `pago-contratista-comprobante` (`entidadId` = contratista, carpeta `pagos-contratistas`, CA-8.3), imagen o PDF.
- `eventos.ts`: `pagos-contratistas.pago-registrado`.

**Cambios en módulos existentes**
- **`archivos`:** `DefinicionEntidadArchivo` suma `carpeta?(entidadId): Promise<string>`. `ArchivosService.registrar` y `miniaturas.processor` la usan si existe; si no, siguen con `carpetaDeCliente(clienteDe(...))`, sin cambios para 002–009.
- **`tareas/asignacion`:** el texto "Habilitación sin verificar" desaparece (`verificado` siempre `true`). `detalle.motivo` pasa a ser `MotivoNoHabilitado` y se suma `motivos[]`.
- **`cronograma/vistas/gantt.ts`:** `contratista` suma `habilitado: boolean` y `motivo: MotivoNoHabilitado | null`, calculados para hoy con `habilitados(ids, hoy)` (CA-1.5).
- **`tareas/galeria`:** `tieneFoto = legajo.fotoArchivoId != null`. La foto se sirve si el contratista tiene una foto publicada en esa obra (miniatura si existe).

## 5. Modelo de datos
Una migración `legajos_credencial_pagos`, solo aditiva:
- Claves foráneas `RESTRICT`, CHECK en SQL, `created_at` y `updated_at` en todas las tablas; los ids aceptan el uuid del cliente.
- Al final, `INSERT INTO legajos (id, usuario_id) SELECT gen_random_uuid(), id FROM usuarios WHERE perfil IN ('CONTRATISTA','DISENADOR') ON CONFLICT DO NOTHING` (arranque, CA-1.5).
- No se emiten credenciales en la migración: el token se cifra con la clave de la app, así que se crea al primer uso (`asegurar`).

**Enums:**
- `tipo_documento_legajo` (ART, SEGURO_RC, ANTECEDENTES).
- `estado_credencial` (ACTIVA, REVOCADA).
- `estado_cambio_cbu` (PENDIENTE, CONFIRMADO, RECHAZADO).
- Se reutilizan `CondicionIva` (CHECK: solo MONOTRIBUTO o RESPONSABLE_INSCRIPTO) y `MedioPago` (TRANSFERENCIA, EFECTIVO).

| Tabla | Campos clave | Notas |
|---|---|---|
| `legajos` | `usuario_id` UNIQUE, `dni varchar(8)?`, `fecha_nacimiento date?`, `foto_archivo_id?` UNIQUE, `nombre_fantasia varchar(100)?`, `cuit char(11)?`, `condicion_iva?`, `banco varchar(100)?`, `cbu char(22)?`, `alias_cbu varchar(20)?`, `zona varchar(200)?`, `cantidad_ayudantes smallint?`, `version int` | CHECK: `dni ~ '^\d{7,8}$'`, `cbu ~ '^\d{22}$'`, alias de 6 a 20 caracteres `[A-Za-z0-9.-]`, `cantidad_ayudantes >= 0`. Nombre, apellido, email y teléfono se leen de `usuarios` (H1). Sin columna `habilitado`: se calcula (H5). |
| `legajo_gremios` | `legajo_id`, `rubro_id` | PK compuesta. Gremio = rubro del catálogo (H3). |
| `ayudantes` | `contratista_legajo_id`, `nombre varchar(120)`, `dni varchar(8)`, `foto_archivo_id?` UNIQUE, `baja_en?`, `baja_por?`, `version` | Sin usuario ni login (CA-2.2). Índice `(contratista_legajo_id)`. |
| `documentos_legajo` | `legajo_id`, `ayudante_id?`, `tipo`, `archivo_id` UNIQUE, `vencimiento date`, `actual bool`, `cargado_por`, `aviso_30_en?`, `aviso_15_en?`, `aviso_dia_en?`, `aviso_vencido_en?` | Único parcial `(legajo_id, coalesce(ayudante_id), tipo) WHERE actual`. CHECK: ayudante ⇒ `tipo = 'ART'`. Uno nuevo pasa el anterior a `actual = false`; no se borra (Constitución IV). Índice `(actual, vencimiento)`. |
| `credenciales` | `usuario_id?`, `ayudante_id?`, `token_hash char(64)` UNIQUE, `token_cifrado text`, `estado`, `emitida_por?`, `revocada_en?`, `revocada_por?`, `motivo_revocacion?` | CHECK: exactamente uno de `usuario_id` y `ayudante_id`; REVOCADA ⇔ `revocada_en`. Único parcial por persona `WHERE estado = 'ACTIVA'` (CA-7.2). |
| `cambios_cbu` | `legajo_id`, `cbu_anterior?`, `alias_anterior?`, `cbu_nuevo?`, `alias_nuevo?`, `estado`, `solicitado_por`, `resuelto_por?`, `resuelto_en?`, `motivo_rechazo?` | CHECK: `cbu_nuevo` o `alias_nuevo`. Único parcial `(legajo_id) WHERE estado = 'PENDIENTE'` (H9). Los cambios que hace Administración quedan CONFIRMADO en el acto. |
| `pagos_contratista` | `contratista_id` (usuarios), `total_tareas numeric(14,2)`, `total_descontado numeric(14,2)`, `monto numeric(14,2)`, `medio`, `fecha date`, `comprobante_archivo_id?` UNIQUE, `cbu_destino?`, `alias_destino?`, `registrado_por` | CHECK: `monto = total_tareas - total_descontado`, `monto >= 0`, `monto = 0 OR comprobante NOT NULL`. Solo pesos, sin columna de moneda (regla 6). No se modifica (H20). Índice `(contratista_id, fecha)`. |
| `pagos_contratista_tareas` | `pago_id`, `tarea_id` UNIQUE, `monto numeric(14,2)` | UNIQUE en `tarea_id`: una tarea entera en un solo pago (CA-8.4). `monto` = copia de `monto_contratista`. |
| `anticipos` | `contratista_id`, `obra_id`, `tarea_id?`, `monto numeric(14,2) CHECK > 0`, `saldo numeric(14,2)`, `medio`, `fecha date`, `comprobante_archivo_id` UNIQUE, `nota varchar(300)?`, `registrado_por`, `version` | CHECK `0 <= saldo <= monto`. La tarea, si está, es de esa obra (lo valida el servicio). Índice `(contratista_id, saldo)`. |
| `descuentos_anticipo` | `pago_id`, `anticipo_id`, `tarea_id`, `monto CHECK > 0` | PK `(pago_id, anticipo_id, tarea_id)`. Da "anticipos por tarea" (CA-10.1). |

`tareas.pagada_en` ya existe (lo escribe `marcarPagadas`).

## 6. Contratos / interfaces
Todo bajo `/api/v1`, con `version` en las ediciones.
- Versión vieja: 409 `LEGAJO_MODIFICADO` / `AYUDANTE_MODIFICADO`.
- Transición no permitida: 409 `TRANSICION_INVALIDA`.
- Forma inválida: 400 `VALIDACION`. Los mensajes nombran el campo y el motivo sin repetir el valor; por ejemplo, `cbu: los dígitos verificadores no coinciden` (CA-1.1b).

### 6.1 Legajos
| Endpoint | Perfil | Qué hace |
|---|---|---|
| `GET /legajos?perfil&pendientes&q` | Adm, Arq | Resumen: cuenta (nombre, apellido, perfil, estado), gremios, `habilitado` y `motivos` para hoy, `faltantes[]`, documentos vencidos o por vencer (≤ 30 días, también de ayudantes). `pendientes=true` es el listado de CA-1.6 y Administración lo ve por defecto. |
| `GET /legajos/{id}` | Adm (completo); Arq (sin sensibles + calificación) | CA-1.1, 1.7, 5.1, 5.2. Incluye documentos actuales (tipo y vencimiento), ayudantes, cambio de CBU pendiente (solo Administración) e historial. |
| `PATCH /legajos/{id}` `{version, dni?, fechaNacimiento?, fotoId?, nombreFantasia?, telefono?, cuit?, condicionIva?, banco?, cbu?, alias?, gremioIds?, zona?, cantidadAyudantes?}` | Adm | El teléfono se escribe en `usuarios` con `HistorialDatoUsuario`. Un cambio de CBU o alias crea un `cambios_cbu` CONFIRMADO; si hay uno pendiente, 409 `CAMBIO_CBU_PENDIENTE`. Gremios, zona y ayudantes en un diseñador dan 400. Auditoría `LEGAJO_EDITADO` con los nombres de campos, y `CBU_EDITADO` enmascarado. |
| tus `entidad=legajo-foto`, `entidadId=legajoId` | Adm | Imagen comprimida en el celular y recomprimida sin EXIF. |
| tus `entidad=legajo-documento`, `entidadId=legajoId` | Adm | Imagen o PDF (CA-1.2). |
| `POST /legajos/{id}/documentos` `{id, tipo, archivoId, vencimiento, ayudanteId?}` | Adm | Pasa a ser el documento actual de esa persona y ese tipo. Archivo de otra entidad: 422 `COMPROBANTE_INVALIDO`. |
| `GET /legajos/{id}/foto`, `GET /legajos/{id}/documentos/{docId}/archivo` | Foto: Adm, Arq, titular. Documento: Adm, titular | H11. |
| `POST /legajos/{id}/ayudantes` `{id, nombre, dni, fotoId?}` | Adm | Solo en legajos de contratista (CA-2.1). |
| `PATCH /legajos/{id}/ayudantes/{aid}` `{version, ...}` / `POST .../{aid}/baja` | Adm | La baja revoca la credencial del ayudante en la misma transacción (CA-7.2). |
| `GET /legajos/{id}/ayudantes/{aid}/foto` | Adm, Arq, titular | |
| `GET /mi-legajo` | Cont, Dis | Su legajo completo, sensibles incluidos; sin calificación (CA-5.2). |
| `PATCH /mi-legajo` `{version, nombreFantasia}` | Cont | CA-4.1. El teléfono se sigue editando con `PATCH /yo`, que ya existe (H2). |
| `POST /mi-legajo/cambios-cbu` `{id, cbu?, alias?}` | Cont | Crea el cambio PENDIENTE; el legajo no cambia (CA-4.2). Si ya hay uno pendiente, 409 `CAMBIO_CBU_PENDIENTE`. Emite `legajos.cbu-solicitado`. |
| `GET /cambios-cbu?estado=PENDIENTE` | Adm | Con el CBU anterior y el nuevo completos. |
| `POST /cambios-cbu/{id}/confirmar` · `POST /cambios-cbu/{id}/rechazar` `{motivo}` | Adm | Confirmar aplica el cambio al legajo. Auditoría enmascarada; emite `legajos.cbu-resuelto`. |

### 6.2 Credenciales
| Endpoint | Perfil | Qué hace |
|---|---|---|
| `GET /mi-credencial` | Cont | `{titular, ayudantes[]}`. Cada credencial: `{id, persona: 'CONTRATISTA' \| 'AYUDANTE', nombre, dni, gremios[], obrasHoy[{id, nombre}], artVence, habilitadoHoy, estado, url}`. `url` = `${WEB_URL}/c/<token>`; no hay `url` si está revocada (CA-6.1, 6.2). |
| `GET /legajos/{id}/credenciales` | Adm (todo); Arq (sin DNI ni `url`) | |
| `POST /legajos/{id}/credenciales` `{ayudanteId?}` | Adm | Emite una nueva: revoca la activa con motivo "Reemitida" (H14). A una persona dada de baja: 409 `TRANSICION_INVALIDA`. |
| `POST /credenciales/{id}/revocar` `{motivo}` | Adm | `ACTIVA → REVOCADA` (CA-7.2). |
| `GET /publico/credenciales/{token}` | Público | `{nombre, gremios[], habilitadoHoy, tieneFoto}`, y nada más (CA-7.1). Token con formato inválido, desconocido o revocado: 404 (la web muestra "Credencial no válida"). `Cache-Control: no-store`; limitador global. |
| `GET /publico/credenciales/{token}/foto` | Público | Miniatura de la foto del legajo o del ayudante. |

### 6.3 Pagos y anticipos
| Endpoint | Perfil | Qué hace |
|---|---|---|
| `GET /pagos-contratistas/a-pagar` | Adm | Por contratista, también los dados de baja (CA-8.5): `{contratista{id, nombre, apellido, estado}, cuenta{banco, cbu, alias, cambioPendiente}, tareas[{tareaId, titulo, obra, monto, aprobadaEn}], total, anticipos[{id, obra, tarea, monto, saldo, fecha}]}`. La cuenta es la confirmada (CA-4.2, CA-8.1). La Arquitecta sigue con `GET /tareas/a-pagar`, que ya existe. |
| `POST /pagos-contratistas/propuesta` `{contratistaId, tareaIds[]}` | Adm | `{totalTareas, descuentos[{anticipoId, monto, saldo}], monto}` con `proponer` (CA-9.2). |
| tus `entidad=pago-contratista-comprobante`, `entidadId=contratistaId` | Adm | Transferencia o recibo firmado; imagen o PDF. |
| `POST /pagos-contratistas` `{id, contratistaId, tareaIds[], descuentos[{anticipoId, monto}], medio, fecha, comprobanteId?}` | Adm | Detalle en el cuadro siguiente. |
| `GET /pagos-contratistas?contratistaId&desde&hasta` · `GET /pagos-contratistas/{id}` | Adm; Arq (sin CBU) | Lectura. |
| `GET /pagos-contratistas/{id}/comprobante` | Adm, Arq, titular | |
| `POST /anticipos` `{id, contratistaId, obraId, tareaId?, monto, medio, fecha, comprobanteId, nota?}` | Adm | La obra tiene que tener alguna tarea del contratista que no esté cancelada. La tarea, si viene, es de esa obra y del contratista, y no está Pagada ni Cancelada (422 `VALIDACION`). Comprobante obligatorio. `saldo = monto` (CA-9.1). |
| `GET /anticipos?contratistaId&pendientes` · `GET /anticipos/{id}/comprobante` | Adm, Arq; comprobante también el titular | |
| `GET /mis-cobros` | Cont | Detalle abajo. |

**`POST /pagos-contratistas`, paso a paso** (una sola transacción, ids ordenados):
1. `marcarPagadas` bloquea y valida cada tarea `APROBADA` (409 `TRANSICION_INVALIDA`).
2. Todas las tareas tienen que ser de ese contratista (`contratistaPrevistoId` = contratista de la asignación vigente; si no, 422 `TAREAS_DE_OTRO_CONTRATISTA`).
3. Los anticipos van con `FOR UPDATE`; se valida cada descuento (422 `DESCUENTO_INVALIDO` con `detalle: {anticipoId, motivo: 'EXCEDE_SALDO' | 'EXCEDE_TOTAL' | 'DE_OTRO_CONTRATISTA'}`).
4. `monto = total - descontado`. Si es mayor que 0 y no hay comprobante, 422 `COMPROBANTE_REQUERIDO` (CA-8.2). Si la fecha es futura, 400.
5. Se guarda la copia de la cuenta confirmada si el medio es transferencia, se reparte el descuento por tarea y se descuenta el saldo de cada anticipo.
6. Auditoría `PAGO_CONTRATISTA_REGISTRADO` y outbox `pagos-contratistas.pago-registrado`.
7. Es idempotente por `id` (`common/idempotencia.ts`). No exige que el contratista esté ACTIVA (CA-8.5).

**`GET /mis-cobros`** (CA-10.1):
- `tareas[]`: sus tareas `APROBADA` o `PAGADA` y las que tienen anticipos, cada una con `{aprobado, anticipos, pagado, saldo, pagoId?}`.
  - `anticipos` = descontado en su pago o, si todavía no se pagó, saldo de los anticipos de esa tarea.
  - `saldo` = `aprobado - anticipos - pagado`, nunca menos que 0.
- `anticipos[]` con su saldo.
- `pagos[]` con `tieneComprobante`.
- Sin CBU de otros ni datos de otras personas.

### 6.4 Puertos
| Puerto | Hoy | Con la 010 |
|---|---|---|
| `HABILITACION_CONTRATISTA.habilitado(usuarioId, fecha)` (007) | `{ok: true, verificado: false}` | `habilitacion.ts` con la fecha de inicio de la tarea y hoy; `verificado: true` siempre. |
| `HABILITACION_CONTRATISTA.delGremio(rubroId)` (007) | `null` | `null` si la tarea no tiene rubro; si tiene, los contratistas con ese rubro entre sus gremios **más los que todavía no tienen gremios cargados**, que aparecen marcados como no habilitados (H4). |
| `HABILITACION_CONTRATISTA.habilitados(ids, fecha)` (nuevo) | — | En lote, para el Gantt y los candidatos. |
| `LEGAJOS.crearVacio(usuarioId)` (001) | no hace nada | Upsert del legajo (contratista y diseñador). |
| `LEGAJOS.alDarDeBaja(usuarioId, tx)` (nuevo) | — | Revoca la credencial del contratista y las de sus ayudantes (CA-7.2). |
| `DISPONIBILIDAD_CONTRATISTA` (006) | `true` | Sin cambios: la 010 no define disponibilidad (H23). |

Firmas:
```ts
export type MotivoNoHabilitado = 'LEGAJO_INCOMPLETO' | 'ART_VENCIDA' | 'SEGURO_VENCIDO' | 'ANTECEDENTES_VENCIDOS';
export type Habilitacion =
  | { ok: true; verificado: boolean }
  | { ok: false; verificado: true; motivo: MotivoNoHabilitado; motivos: MotivoNoHabilitado[] };
habilitados(usuarioIds: string[], fecha: string): Promise<Map<string, Habilitacion>>;
alDarDeBaja(usuarioId: string, tx: Prisma.TransactionClient): Promise<void>;
```

### 6.5 Visibilidad por perfil
- **Administración:** todo, incluidos DNI, CUIT, CBU, alias, fecha de nacimiento, archivos de documentos y comprobantes. Sin calificación ni fotos de obra.
- **Arquitecta:** legajos sin `dni`, `cuit`, `cbu`, `alias`, `fechaNacimiento`, ni DNI de ayudantes. Las claves **no se mandan** (no van en null). Ve tipo y vencimiento de los documentos, sin archivo. Calificación (CA-5.2). Credenciales sin DNI ni URL. Pagos y anticipos en lectura, sin CBU de destino. Comprobantes sí.
- **Contratista:** su legajo y su historial, sin calificación. Su credencial y las de sus ayudantes con DNI. Sus pagos, anticipos y comprobantes. Lo de otro titular: 404.
- **Diseñador:** su legajo en lectura.
- **Cliente y contacto:** nada de estos endpoints (403). En la galería, del contratista solo nombre, apellido y foto.
- **Sis:** 403.
- **Público:** lo de §6.2.
- **Fuera de las respuestas:** ningún dato sensible va en el outbox (payloads solo con ids), en los `datos` de los emails (que pasan por Redis y por el log de desarrollo), en `registro_auditoria.detalle` (CBU y alias enmascarados como `****1234`) ni en los logs. `paraElLog` ya recorta los errores de Prisma; las validaciones se hacen antes de llegar a los CHECK.

### 6.6 Eventos (outbox) y avisos (email, regla 7)
Clave `legajo-<legajoId>`, salvo los pagos: `pago-contratista-<id>` (N-022).

| Tópico | Payload | Consumidor `legajos-avisos` |
|---|---|---|
| `legajos.vencimiento` | `{documentoId, cuando: 'D30' \| 'D15' \| 'DIA' \| 'VENCIDO'}` | D30, D15: `DOCUMENTO_POR_VENCER` a Administración y a la Arquitecta. DIA: `DOCUMENTO_VENCE_HOY` a las dos (CA-3.1). VENCIDO de un contratista con tareas futuras (en `ABIERTAS` con ocupación ≥ hoy): `CONTRATISTA_NO_HABILITADO` a la Arquitecta con obra, tarea e inicio; no se reasigna ni cambia el estado de nada (CA-3.2). VENCIDO de un ayudante: sin email. |
| `legajos.cbu-solicitado` | `{cambioId, legajoId}` | `CAMBIO_CBU_PENDIENTE` a Administración, con el CBU enmascarado. |
| `legajos.cbu-resuelto` | `{cambioId, legajoId, resultado}` | `CAMBIO_CBU_CONFIRMADO` / `CAMBIO_CBU_RECHAZADO` (con motivo) al titular. |
| `pagos-contratistas.pago-registrado` | `{pagoId, contratistaId}` | `PAGO_CONTRATISTA_REGISTRADO` al contratista, aunque esté dado de baja: monto, fecha, medio, tareas y enlace a `/mis-cobros`, sin CBU (CA-8.3). |

**Auditoría nueva:** `LEGAJO_EDITADO`, `LEGAJO_DOCUMENTO_CARGADO`, `AYUDANTE_ALTA`, `AYUDANTE_EDITADO`, `AYUDANTE_BAJA`, `CBU_EDITADO`, `CBU_CAMBIO_SOLICITADO`, `CBU_CAMBIO_CONFIRMADO`, `CBU_CAMBIO_RECHAZADO`, `CREDENCIAL_EMITIDA`, `CREDENCIAL_REVOCADA`, `PAGO_CONTRATISTA_REGISTRADO`, `ANTICIPO_REGISTRADO`.

**Errores nuevos:** `LEGAJO_MODIFICADO` 409, `AYUDANTE_MODIFICADO` 409, `CAMBIO_CBU_PENDIENTE` 409, `TAREAS_DE_OTRO_CONTRATISTA` 422, `DESCUENTO_INVALIDO` 422, `COMPROBANTE_REQUERIDO` 422. Se reutilizan `CONTRATISTA_NO_HABILITADO`, `COMPROBANTE_INVALIDO`, `TRANSICION_INVALIDA`, `VALIDACION`, `NO_ENCONTRADO`, `SIN_PERMISO`.

**Permisos:** la matriz ya tiene los recursos con los niveles de `permisos.md` del 27/12 (`matriz-base.ts:63-77,149-152`, migración `20261228020000_permisos_base_27_12`, N-032); **no hace falta migración de permisos**.
- `legajos`: LEER para Arquitecta, Diseñador y titular; EDITAR para Administración y parcial del contratista.
- `calificacion-contratistas`: LEER, solo Arquitecta.
- `credencial-qr`: Arquitecta L, Administración E, contratista P.
- `pagos-contratistas`: Arquitecta L, Administración E, contratista P.
- El servicio exige además el perfil y la titularidad.

### 6.7 Web
**Rutas nuevas**
- **`/legajos` y `/legajos/[id]`** (Administración y Arquitecta, una sola ruta; los campos los decide la API):
  - Lista con filtro "Pendientes" (por defecto para Administración) y motivos en lenguaje llano.
  - Ficha por secciones: Identidad, Fiscal y bancario, Gremios y zona, Documentación (subir y vencimiento), Ayudantes, Credenciales, Cambio de CBU pendiente (Confirmar con `Deslizar` / Rechazar con motivo).
  - Solo Administración ve los controles de edición.
- **`/mi-legajo`** (Contratista y Diseñador): lectura. El contratista edita nombre de fantasía y teléfono (este último con `PATCH /yo`) y tiene "Cambiar CBU", que muestra el pedido pendiente.
- **`/mi-credencial`** (Contratista, mobile-first): tarjeta con foto, nombre, DNI, gremio, obra de hoy, vencimiento de la ART y QR, generado con `qrcode` a partir de `url` como en `codigo-qr.tsx`. Pestañas para sus ayudantes. Componente `components/legajos/credencial.tsx`.
- **`/c/[token]`** (público, layout como `app/p/layout.tsx`, `robots: noindex`): foto, nombre, gremio y "Habilitado hoy: Sí/No"; 404 muestra "Credencial no válida".
- **`/mis-cobros`** (Contratista): tabla por tarea (aprobado, anticipos, pagado, saldo), anticipos y pagos con descarga de comprobantes.
- **`administracion/pagos-contratistas`** (Administración; la Arquitecta en lectura): historial de pagos y anticipos, más "Registrar anticipo".

**Pantallas que cambian**
- **`administracion/a-pagar`:** Administración usa `/pagos-contratistas/a-pagar`, elige tareas por contratista, ve la propuesta de descuentos editable (no puede superar saldo ni total), monto calculado de solo lectura, medio, fecha, comprobante por tus, y "Registrar pago". La Arquitecta la sigue viendo en lectura.
- **`obras/[id]/cronograma/tarea-007.tsx` y `gantt.tsx`:** sale "Habilitación sin verificar"; entra el `Aviso` "Legajo incompleto" (o "ART vencida", etc.) junto al contratista (CA-1.5).
- **`components/obras/galeria.tsx`:** si `tieneFoto`, carga la foto con el mismo cargador de miniaturas en lugar de las iniciales (CA-5.3).

**Librerías y navegación**
- `lib/legajos.ts` (puro): `cbuValido` y `aliasValido` espejo del backend, textos de faltantes y motivos.
- `lib/pagos-contratistas.ts` (puro): sumas en centavos, armado del pedido.
- `lib/subidas.ts`: destinos nuevos.
- `lib/perfiles.ts` y `components/cabecera.tsx`: Legajos (Administración y Arquitecta); Pagos a contratistas (Administración y Arquitecta); Mi credencial, Mis cobros y Mi legajo (Contratista); Mi legajo (Diseñador).
- `lib/api/schema.d.ts` se regenera (`npm run openapi:exportar` en el backend).

**Variables de entorno** (pasan a la 020): `LEGAJOS_ARCHIVO_MAX_BYTES` (10485760), `LEGAJOS_DIAS_AVISO` ("30,15").

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|---|---|---|
| CA-1.1 | `legajos`, `PATCH /legajos/{id}`, `legajo_gremios`, teléfono en `usuarios` | e2e `legajos`: Administración completa todo; `faltantes` queda vacío |
| CA-1.1b | `common/validacion/cbu.ts` (bloques de 8 y 14 dígitos con pesos 7-1-3-9 y 3-9-7-1), alias de 6 a 20; espejo en `lib/legajos.ts` | unit `cbu.spec` con CBU reales válidos e inválidos; e2e 400 con el motivo sin el valor; unit web |
| CA-1.2 | tus `legajo-documento`, `POST …/documentos`, `actual` | e2e `legajos-documentos` (subir, reemplazar, el anterior sigue); Playwright `legajos` (subida comprimida) |
| CA-1.3 | `HabilitacionContratistaReal`, `delGremio`, `asignacion.service` | unit `habilitacion`, `completitud`; e2e `legajos-habilitacion`: enviar y reasignar a un contratista no habilitado da `CONTRATISTA_NO_HABILITADO`; candidatos filtrados por gremio |
| CA-1.4 | `completitud` del diseñador, `crearVacio` del diseñador | e2e `legajos`: el diseñador completa sin documentos; sin credencial (404) ni gremios (400) |
| CA-1.5 | Gantt `contratista.habilitado` y `motivo`; candidatos; `iniciar` no consulta la habilitación | e2e `legajos-habilitacion`: una tarea aceptada sin legajo se inicia y entrega; el Gantt marca "Legajo incompleto"; Playwright Arquitecta ve el aviso |
| CA-1.6 | `GET /legajos?pendientes=true` | e2e `legajos`: incompleto, vencido y por vencer (incluye ayudante); el completo y vigente no aparece |
| CA-1.7 | `legajoParaArquitecta` | e2e `legajos-visibilidad`: recorrido profundo sin claves ni valores sensibles |
| CA-2.1, CA-2.2 | `ayudantes`, ART del ayudante | e2e `legajos-documentos`; no hay usuario creado para el ayudante |
| CA-3.1 | `vencimientos/barrido.ts`, `avisoQueCorresponde`, `legajos-avisos` | unit `vencimientos` (30, 15, día, días perdidos, renovación); e2e `legajos-vencimientos` con `RelojFalso`: un email por destinatario y momento, idempotente |
| CA-3.2 | evento VENCIDO, aviso a la Arquitecta | e2e `legajos-vencimientos`: email con las tareas futuras; el estado de las tareas no cambia; el contratista queda no habilitado |
| CA-4.1 | `PATCH /mi-legajo`, `PATCH /yo` | e2e `legajos-cbu`: cualquier otro campo da 400 (`strictObject`) |
| CA-4.2 | `cambios_cbu`, confirmar o rechazar, a pagar con la cuenta confirmada | unit `estados`; e2e `legajos-cbu`: pendiente → a pagar muestra el CBU anterior → confirmar lo cambia; auditoría con `****1234`; segundo pedido da 409 |
| CA-5.1 | `metricasContratistas` compartida con candidatos | e2e `legajos-historial`: mismos números que `/candidatos` |
| CA-5.2 | `calificacion` solo en la vista de la Arquitecta | e2e `legajos-visibilidad` (Administración y titular no la reciben) |
| CA-5.3 | `galeria.service` `tieneFoto` y foto | e2e `legajos-historial` (cliente obtiene la foto; foto de un contratista ajeno a la obra da 404); Playwright galería |
| CA-6.1, CA-6.2 | `GET /mi-credencial`, `asegurar` | e2e `credenciales`; Playwright `credencial` en viewport de celular |
| CA-7.1 | `publico.controller`, vista mínima | e2e `credenciales`: claves exactas de la respuesta, sin DNI ni obra |
| CA-7.1b | `habilitadoHoy` (ocupaciones de hoy, ayudante según ART y contratista) | unit `habilitacion`; e2e `credenciales` con y sin turno hoy, ART del ayudante vencida |
| CA-7.2 | `credenciales` (hash + cifrado), revocar, emitir, `alDarDeBaja`, baja del ayudante | e2e `credenciales`: revocada da 404, baja revoca, reemitir invalida el token viejo; el token no aparece en la base en texto plano |
| CA-8.1 | `GET /pagos-contratistas/a-pagar` | e2e `pagos-contratistas` |
| CA-8.2 | `POST /pagos-contratistas`, `descuentos.validar`, comprobante | unit `descuentos`; e2e: monto = total - descuentos, comprobante obligatorio, sin factura |
| CA-8.3 | `marcarPagadas`, evento, email, carpeta `pagos-contratistas` | e2e: tareas `PAGADA` con `pagada_en`, email al contratista, carpeta del archivo |
| CA-8.4 | UNIQUE `tarea_id`, `FOR UPDATE`, idempotencia | e2e: pagar dos veces la misma tarea da 409; dos pagos simultáneos dejan uno solo; reintento con el mismo id da 200 |
| CA-8.5 | sin exigir ACTIVA | e2e: contratista dado de baja con una tarea Aprobada se paga |
| CA-9.1 | `POST /anticipos` | e2e `pagos-contratistas`: anticipo con obra o tarea; tarea de otra obra da 400 |
| CA-9.2 | `propuesta`, `validar`, `saldo` | unit `descuentos` (proponer, excede saldo, excede total, reparto); e2e: saldo restante tras el pago |
| CA-10.1 | `GET /mis-cobros`, `repartir` | e2e `mis-cobros`: aprobado, anticipos, pagado y saldo por tarea, comprobantes; no ve lo de otro; Playwright `pagos-contratistas` (contratista) |
| Regla 1 | puerto real en enviar y reasignar | e2e `legajos-habilitacion` |
| Regla 2 | solo `APROBADA` se paga | e2e (tarea En revisión da 409) |
| Regla 3 | `cambios_cbu` | e2e `legajos-cbu` |
| Regla 4 | `crearVacio` en el alta de Sis | e2e `legajos` (alta de contratista y diseñador con `reales: ['legajos']`) |
| Regla 5 / RNF 2 | proyecciones, `enmascararCbu`, payloads con ids | e2e `legajos-visibilidad`: respuestas por perfil, `registro_auditoria`, outbox, `NotificadorEnMemoria`, espía del `Logger`; unit `enmascarar` |
| Regla 6 | sin moneda, pago por tarea entera | e2e (sin campo moneda; `strictObject` rechaza montos parciales) |
| Regla 7 | solo `NOTIFICADOR` (email) | e2e de avisos |
| RNF 1 (constitución) | guardas en el backend, decimal exacto, auditoría | `test/arquitectura/serializadores.spec.ts` suma `src/modules/legajos` y `src/modules/pagos-contratistas`; e2e `legajos-migracion` (legajos vacíos para cuentas que ya existen) |

## 8. Decisiones de diseño sobre huecos de la spec
Registradas en `DECISIONES.md` (ver §13) y, las que tocan la base, en `estados.md` y `permisos.md`.
- **H1.** Nombre, apellido y email del legajo son los de la cuenta (los da Sis, regla 4). El legajo los muestra y no los edita. El teléfono lo edita Administración en el legajo y el titular en Mi perfil; es un solo dato, en `usuarios`.
- **H2.** El contratista edita el teléfono con `PATCH /yo`, que ya existe (CA-4.1). `PATCH /mi-legajo` solo acepta el nombre de fantasía.
- **H3.** Gremio = rubro del catálogo; no hay tabla de gremios aparte. La credencial muestra los nombres de los rubros; la del ayudante, los gremios de su contratista.
- **H4.** `delGremio` incluye a los contratistas sin gremios cargados, marcados como no habilitados, para que el arranque no deje la lista vacía.
- **H5.** La habilitación se calcula, no se guarda: depende de la fecha.
- **H6.** El documento vale hasta el día del vencimiento inclusive. Al asignar, tiene que estar vigente hoy y el día de inicio de la tarea.
- **H7.** Los tres documentos (ART o accidentes personales, seguro de RC, antecedentes) son obligatorios para el contratista; para el ayudante, solo la ART.
- **H8.** "Tarea con turno hoy" = ocupación del cronograma hoy en una tarea suya en estado abierto (Asignada a Con correcciones, sin Rechazada). También se exige la cuenta ACTIVA.
- **H9.** Hay a lo sumo un cambio de CBU pendiente por legajo; un segundo pedido da 409 hasta que Administración resuelva. El contratista no puede anular su pedido.
- **H10.** El cambio de CBU que hace Administración se confirma en el acto, y queda registrado y auditado como cambio CONFIRMADO. Alias y CBU se enmascaran a los últimos 4 caracteres.
- **H11.** La Arquitecta ve tipo y vencimiento de los documentos, pero no el archivo (puede tener DNI o CUIT), ni el DNI de los ayudantes.
- **H12.** Token: 128 bits, guardado como hash (para buscar) y cifrado con `Cifrador` (para mostrar el QR). La URL del QR es `WEB_URL/c/<token>`. Desconocido y revocado responden igual (404).
- **H13.** Las credenciales se emiten al primer uso (titular o Administración), no en la migración.
- **H14.** Administración puede reemitir una credencial (celular perdido): revoca la anterior y crea otra.
- **H15.** La credencial muestra todas las obras con turno hoy.
- **H16.** El barrido corre todos los días a las 8 h de Argentina. Si se pierde un día, manda solo el aviso más cercano. Renovar un documento corta los avisos del anterior. El aviso de vencido va a la Arquitecta solo si el contratista tiene tareas futuras; el de un ayudante vencido no genera email.
- **H17.** Avisos extra por email: cambio de CBU pendiente (a Administración) y su resultado (al titular).
- **H18.** El descuento de anticipos se reparte por tarea dentro del pago: primero la tarea del anticipo, después las de su obra, después el resto. Así "Mis cobros" muestra los anticipos tarea por tarea.
- **H19.** Las tareas aprobadas de una obra cancelada se pueden pagar (`obraPermite('PAGAR')`): el trabajo está aprobado (regla 2). Cambia la 007.
- **H20.** Pagos y anticipos no se editan ni se anulan en el MVP (la spec no lo pide). Un error se corrige con un anticipo o se registra en la 020.
- **H21.** Un pago con monto 0 (todo cubierto por anticipos) no exige comprobante.
- **H22.** `archivos`: cada entidad puede declarar su carpeta. La 010 usa `legajo-<id>` y `pagos-contratistas`; las demás siguen en la carpeta del cliente.
- **H23.** `DISPONIBILIDAD_CONTRATISTA` (006, N-026 H10) sigue nulo: la 010 no define disponibilidad (vacaciones, licencias).
- **H24.** En los e2e, `crearUsuario` con perfil CONTRATISTA crea el legajo completo y vigente salvo `legajo: 'ninguno'`. El Playwright (`crear-personal.mts`) hace lo mismo.

## 9. Alternativas consideradas
- **Campos del legajo en `usuarios`:** descartada. Mezcla la cuenta (de Sis, que no ve datos de personas) con datos sensibles.
- **Columna `habilitado` actualizada por un job:** descartada. Depende de la fecha y de la tarea; se desincroniza.
- **Token en texto plano o solo hash:** descartada. Texto plano expone el token si se filtra la base; solo hash no deja volver a mostrar el QR. HMAC del id obliga a otro esquema para revocar. Hash + cifrado reutiliza lo que ya existe.
- **QR como PNG generado en el backend:** descartada. La web ya tiene `qrcode`, y la API devuelve la URL para cualquier cliente.
- **Mostrar la obra en la página pública:** descartada por la clarificación (el nombre lleva el barrio).
- **Descuentos solo a nivel del pago:** descartada. CA-10.1 pide anticipos por tarea.
- **Pagos parciales o en USD:** fuera de alcance (§8 de la spec).
- **Tabla propia de gremios:** descartada. Las tareas ya tienen `rubroId` y el catálogo define los oficios.
- **Cifrar DNI, CUIT y CBU en la base:** descartada para el MVP. La regla 5 habla de respuestas y registros técnicos; cifrar complica búsquedas y migraciones. Queda como mejora para la 020.
- **Tres módulos (uno por grupo):** descartada. Legajo y credencial comparten datos y habilitación; pagos sí va aparte.
- **Extender `GET /tareas/a-pagar` con el CBU:** descartada. La Arquitecta también lo usa y no puede ver el CBU.
- **Bloquear el inicio de tareas ya aceptadas sin legajo:** descartada por la clarificación (CA-1.5).

## 10. Riesgos y mitigaciones
- **Activar la habilitación real deja no habilitados a todos los contratistas actuales y rompe los e2e y Playwright de la 006 a la 009** → H24 (fixture con legajo completo), migración con legajos vacíos, listado de pendientes, aviso y CA-1.5. Se corre la suite completa de tareas y cronograma en la fase de puertos.
- **Datos sensibles que se filtran** (respuestas, auditoría, outbox, datos de emails en Redis y en el log de desarrollo, mensajes de validación, CHECK de Postgres) → proyecciones `strictObject`, payloads con ids, `enmascararCbu`, validación previa a los CHECK, `paraElLog` ya recorta Prisma, y el e2e `legajos-visibilidad` que revisa todos esos lugares.
- **Doble pago o saldo negativo por concurrencia** → `FOR UPDATE` ordenado en tareas y anticipos, UNIQUE `tarea_id`, CHECK de saldo y monto, alta idempotente.
- **Cambio de CBU en medio de un pago** → la cuenta se lee y se copia dentro de la transacción; solo la confirmada.
- **Cambiar `archivos` afecta las subidas de 002 a 009** → hook opcional con el comportamiento de siempre por defecto; los e2e existentes de archivos y materiales lo cubren.
- **El barrido falla o corre dos veces** → marcas condicionales (`updateMany` donde la marca es null) y lógica de días perdidos.
- **Enumeración o scraping del QR** → 128 bits, 404 uniforme, limitador global, `no-store`, `noindex`; el token no se registra en logs.
- **H19 cambia una guarda de la 007** → e2e nuevo; se revisan los de `obra-cancelacion`.
- **`habilitacionVerificada` cambia a `true`** → se ajustan `tareas-asignacion.e2e-spec.ts:71,200` y los textos de `tarea-007.tsx`.
- **Zona horaria en "hoy"** → `hoyEnArgentina` en el backend; la web no calcula la habilitación.
- **Throttle en Playwright** → lotes y limpieza de `limite:*` en Redis (como en `AUTONOMIA.md`).

## 11. Excepciones a la constitución
- **VIII (parcial):** días de aviso (30, 15) y tamaño máximo de archivo por variable de entorno hasta la 020, como en la 007, la 008 y la 009.
- **Ninguna otra.** La migración es puramente aditiva (tablas nuevas, más el INSERT de legajos vacíos).

## 12. Notas de implementación
Lo que salió distinto del plan:
- **Fixtures:** `crearUsuario` acepta `legajo: completo | vacio | ninguno`, con un gremio de pruebas compartido. Los e2e de asignación suman el rubro de la tarea con `sumarGremio`.
- **Credencial revocada:** queda revocada hasta que Administración la reemite. `asegurar` solo emite si la persona nunca tuvo una.
- **Baja:** `alDarDeBaja` revoca y audita a nombre de quien da la baja (parámetro `autorId`).
- **Gremios:** `GET /legajos/gremios` para Administración y la Arquitecta, porque `/rubros` es solo de la Arquitecta (N-041).
- **Archivo ausente:** `ArchivoAusente` en el almacenamiento responde 404 en todas las lecturas (N-041).
- **Pagos:**
  - el `id` es obligatorio en pagos y anticipos;
  - los errores de validación de anticipos son 400 `VALIDACION`;
  - una tarea sin `montoContratista` (o en 0) no se paga (T033).
- **Avisos de vencimiento:**
  - los días y el "hoy" salen de la marca del barrido;
  - el aviso de vencido va a todas las Arquitectas activas e incluye tareas con inicio futuro sin turnos (T033).
- **QR público:** `/publico/credenciales` usa el limitador de links públicos (T033).
- **Fecha de nacimiento:** se valida contra el día de Argentina (T033).
- **Serializadores:** pagos y CBU copian los campos de forma explícita para cumplir la regla.
- **Web:**
  - Registrar anticipo solo ofrece tareas aprobadas: `/obras/{id}/tareas` para Administración trae solo aprobadas o pagadas.
  - Playwright espera la ventana del límite de 300 pedidos por minuto.

## 13. Decisiones propuestas para `DECISIONES.md`
- **N-033** Spec 010, modo automático del 28/12: plan aprobado por delegación con H1–H24 (§8). Las más discutibles: H4 (contratistas sin gremios en la lista de candidatos), H18 (reparto del descuento por tarea) y H20 (pagos sin anulación). Impacto bajo a medio; urgencia baja.
- **N-034** Habilitación calculada con vencimiento inclusive (H5, H6, H8) y nuevos motivos en el puerto `HABILITACION_CONTRATISTA`; `habilitacionVerificada` pasa a `true`. Impacto medio (asignación 007, Gantt 006).
- **N-035** Se pueden pagar las tareas aprobadas de una obra cancelada (H19): cambia `obraPermite('PAGAR')` de la 007. Impacto bajo.
- **N-036** Archivos con carpeta según la entidad (H22): `legajo-<id>` y `pagos-contratistas`. Impacto bajo.
- **N-037** `LegajosPort` suma `alDarDeBaja` (revoca credenciales en la transacción de la baja de la 001) y el legajo vacío se crea también para diseñadores. Impacto bajo.
- **N-038** Fixtures: los contratistas de e2e y Playwright nacen con legajo completo y vigente (H24). Impacto ninguno en producción.
- **N-039** Datos de cuenta en el legajo (H1, H2): nombre, apellido y email de la cuenta, de solo lectura; teléfono único en `usuarios`. Impacto bajo.
- **N-040** `DISPONIBILIDAD_CONTRATISTA` (006) sigue nulo (H23). Impacto bajo.

## 14. Huecos de la spec y de la base a corregir
**En la spec** (anotar en "Decisiones del plan" y en el historial):
1. CA-1.1 dice que Administración completa nombre, apellido y email, pero son datos de la cuenta que crea Sis (regla 4) → H1.
2. CA-1.7 y §3 no dicen si la Arquitecta ve los archivos de los documentos ni el DNI de los ayudantes → H11.
3. No hay anulación ni corrección de pagos y anticipos → H20.
4. No se dice si se pagan las tareas aprobadas de una obra cancelada → H19.
5. CA-6.1 habla de "obra asignada hoy" en singular → H15.
6. CA-10.1 pide "anticipos por tarea" sin regla de reparto → H18.
7. No se define si el día del vencimiento cuenta como vigente → H6.
8. No se dice qué gremio muestra la credencial del ayudante → H3.
9. No se dice si el contratista puede anular un cambio de CBU pendiente, ni qué pasa con un segundo pedido → H9.
10. Pago con monto 0 → H21.

**En `.sdd/base/estados.md`:**
- La guarda de Tarea "`→ Asignada`: el contratista tiene ART y seguro vigentes" pasa a "legajo completo y ART, seguro de RC y antecedentes vigentes (spec 010)".
- Máquinas nuevas:
  - **Credencial:** `[*] → Activa → Revocada` (Administración, baja o reemisión), final.
  - **Ayudante:** `Activo → Baja` (Administración), final, revoca su credencial.
- Nota: el pago a contratista no tiene estados y no se modifica.

**En `.sdd/base/permisos.md`:**
- Credencial QR: la Arquitecta lee estado y habilitación, sin DNI.
- Legajos: los archivos de documentos solo los ven Administración y el titular.
