# Plan técnico 015: Incidencias

- **Estado:** Aprobado (delegado, modo automático 28/12/2026; ver `AUTONOMIA.md`)
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-28

## 1. Enfoque general
Un módulo nuevo, **`incidencias`**, con la incidencia, su historial de eventos, sus fotos y sus contactos externos. Se enchufa a lo existente con cambios chicos en cinco módulos. No hay dependencias nuevas, colas nuevas ni barridos nuevos.

**Módulo nuevo `src/modules/incidencias/`:**
- **Máquina de estados** `Abierta → En gestión → Resuelta → Cerrada`, más **reabrir** (`Resuelta | Cerrada → En gestión`) y **reasignar** el responsable dentro de `En gestión` (H8). Se valida con `FOR UPDATE` + `version`, igual que las 010 a 014.
- **Dos puertas de entrada por perfil** (H1), porque la matriz ya separa los recursos:
- el estudio y el contratista usan `incidencias-internas` (`/obras/{id}/incidencias`, `/incidencias/...`);
- el cliente y sus contactos usan `reclamos-cliente` (`/obras/{id}/reclamos`, `/reclamos/...`) con la proyección reducida de CA-6.5. La matriz le niega `incidencias-internas` al cliente por una restricción dura (`matriz-base.ts:246-262`), así que el cliente no puede entrar por la otra ruta.
- **Fotos** por tus, como en la 007 (sin EXIF), y antes del alta (H3):
- dos entidades: `incidencia-foto` (estudio y contratista) y `reclamo-foto` (cliente);
- en las dos, `entidadId` es la obra y el id del archivo lo genera el cliente;
- después se referencian en el alta o en la resolución. Es el patrón de `gastos-cliente/archivos/registro.ts:35-80`.
- **Avisos** con el consumidor `incidencias-avisos`. Hasta la 018 van por email: Crítica y Alta salen en el momento y Media y Baja solo aparecen en el panel (regla 6).

**Bloqueo de tareas (regla 4, RF-4):**
- Se reemplaza el bloqueo manual de la 007:
- se borran `POST /tareas/{id}/bloquear` y `POST /tareas/{id}/desbloquear` (`tareas/ejecucion/ejecucion.controller.ts:134-173`, `ejecucion.service.ts:190-262`);
- entra un puerto nuevo de tareas, **`BLOQUEO_TAREAS`**. La incidencia lo llama dentro de su propia transacción y queda todo atómico.
- **Se reutiliza tal cual:**
- la tabla `bloqueos_tarea`, que ya tiene `incidencia_id` (`prisma/schema.prisma:1810`, todavía sin FK);
- `validarTransicion` y `aplicarTransicion` (`tareas/transiciones.ts`);
- los eventos `tareas.bloqueada` y `tareas.desbloqueada`, que ya recalculan el cronograma con el consumidor `cronograma` (`cronograma/cambios/recalculos.ts:51-59` y `:122-130`);
- el barrido horario de horas perdidas (`tareas/bloqueos.ts`, 007 CA-8.4).

O sea: "mueve el cronograma" y "recalcula" (regla 2) salen del motor de la 007 sin código nuevo en el cronograma.
- La migración convierte los bloqueos manuales abiertos en incidencias `En gestión` (CA-4.4), con SQL de datos en la misma migración (§5).

**Otros cambios en módulos existentes:**
- **`presupuestos`** (RF-5): el puerto `ADICIONAL_INCIDENCIA` crea un presupuesto adicional de tipo OBRA en BORRADOR con `crearEn` (`presupuestos.service.ts:162`), con `obraId` y el objeto prellenado.
- **`obras`:**
- el tablero llena `incidenciasAbiertas`, que hoy es `null` (`obras/consultas/consultas.service.ts:228-235`), con el puerto nuevo `INCIDENCIAS_OBRA`;
- la suspensión en un paso (CA-2.1, 005 CA-6.2) usa `POST /obras/{id}/suspender`, que ya existe (`obras/estado/estado.controller.ts:30-45`), desde un enlace autenticado del email (H13). No hay endpoint nuevo.
- **`permisos`:** el contacto Completo puede `reclamos-cliente/EDITAR` (`permisos/alcance/contacto.ts:25`). Los niveles de la matriz no cambian y no hace falta migrar permisos.

**Patrones que se copian:** altas idempotentes (`common/idempotencia.ts`), `FOR SHARE` de la obra, proyecciones por rol con `strictObject`, consumidores que no lanzan errores (N-031), nombres de controlador únicos (N-056), auditoría con IP en cada acción.

**En la web:**
- incidencias de la obra (lista, alta mobile-first y detalle con acciones);
- bandeja global `/incidencias` (el panel de pendientes);
- `/mi-obra/reclamos` para el cliente;
- en la tarea del contratista, "Reportar un problema" reemplaza "Avisar un bloqueo";
- en la revisión de la Arquitecta se quita "Desbloquear";
- el tablero muestra el número de incidencias abiertas.

## 2. Contexto técnico
- **Lenguaje / versión:** TypeScript; NestJS 11 ESM + Prisma 7 (adapter-pg) en el backend; Next.js 16 + React 19 en la web.
- **Dependencias principales (todas existentes):**
- zod y `@nestjs/outbox` (global);
- `RegistroEntidadesArchivo` (`archivos/registro.ts`), `sinMetadatos` (`archivos/imagenes.ts`), `carpetaDeCliente` (`archivos/archivos.service.ts:21`) y `ArchivoInvalido422`;
- `AccesoObras` (`obras/acceso.ts:22-70`, con alcance por perfil; el contratista sale de `TAREAS_ASIGNADAS.obrasDeContratista`);
- `AuditoriaService` (global, `auditoria.service.ts:203`), `NOTIFICADOR` y `RELOJ` (`common/puertos.ts`);
- `PresupuestosService.crearEn` (módulo global, `presupuestos.module.ts:44` y `:83`);
- `validarTransicion` y `aplicarTransicion` (`tareas/transiciones.ts:26-80`).
- **Almacenamiento:**
- PostgreSQL: una migración aditiva `20261228090000_incidencias` (§5), con tablas y enums nuevos, una FK nueva sobre `bloqueos_tarea.incidencia_id` y la conversión de datos de CA-4.4;
- archivos por `AlmacenamientoPort`, en la carpeta del cliente de la obra (`cliente-<clienteId>`).
- **Testing:**
- Vitest: unit al lado del código; `test/arquitectura/serializadores.spec.ts`, `openapi-ids.spec.ts` y uno nuevo, `incidencias-dependencias.spec.ts`;
- e2e con Testcontainers (`crearAppDePrueba`, apoyo nuevo `test/e2e/apoyo/incidencias.ts`);
- Playwright en la web (proyecto `movil`), con el script nuevo `tests/e2e/incidencia-db.mts`, derivado de `obra-db.mts`: obra en curso, tarea en curso con contratista y titular con cuenta.
- **Código existente afectado:**
- `prisma/schema.prisma`:
  - modelos y enums nuevos;
  - `BloqueoTarea` (`:1801-1820`): relación `incidencia` con el `incidenciaId` que ya existe;
  - relaciones inversas en `Obra`, `Tarea`, `Usuario` (con nombre por columna), `Archivo` (`:539-580`, bloque "Spec 015"), `ContactoExterno` (`:441`) y `Presupuesto` (`:740`).
- `src/modules/tareas/`:
  - `ejecucion/ejecucion.controller.ts:134-173` y `ejecucion.service.ts:190-262`: se borran `bloquear` y `desbloquear`. Se borran también los esquemas `ConMotivo` y `Desbloqueo` de `esquemas.ts` si nadie más los usa;
  - `puertos/puertos.ts`:
    - nuevo `BLOQUEO_TAREAS` con su interfaz;
    - se borra `INCIDENCIAS_TAREA` (`:18`, `:45-63`, `:70-72`), un puerto nulo que nunca se consumió (lo reemplaza `bloqueos_tarea.incidencia_id`), junto con su caso en `puertos.spec.ts`;
  - `puertos/bloqueo-tareas.real.ts` (nuevo) y `tareas-puertos.module.ts` (lo provee y lo exporta);
  - `eventos.ts:28-34`: `EventoTarea` suma `incidenciaId?: string | null`;
  - `avisos/avisos.service.ts:137-151`: `alBloquear` no avisa si el evento trae `incidenciaId`, porque el aviso es el de la incidencia (H12);
  - `consultas/consultas.service.ts:90-95` y `respuestas.ts:189`: `bloqueo` suma `incidenciaId`;
  - `dominio/estados.ts:91-92`: `BLOQUEAR` y `DESBLOQUEAR` quedan; solo los dispara el puerto. Se actualiza el comentario de `:125`.
- `src/modules/permisos/`:
  - `alcance/contacto.ts:25`: suma `reclamos-cliente`;
  - `matriz-base.ts:186-192`: comentario "Adm resuelve las asignadas; no abre (spec 015). Cont abre sobre su tarea y resuelve las asignadas". Los niveles y el `parcial` no cambian.
- `src/modules/obras/`:
  - `puertos/puertos.ts`: `INCIDENCIAS_OBRA` con su implementación nula;
  - `consultas/consultas.service.ts:228-235`: `incidenciasAbiertas` sale del puerto;
  - `respuestas.ts:301`: se quita la descripción "Con la 012".
- `src/modules/presupuestos/`: `puertos/adicional-incidencia.real.ts` (nuevo), registrado y exportado en `presupuestos.module.ts:83`.
- `src/app.module.ts:72-73`: importa `IncidenciasModule`.
- Registros comunes:
  - `auditoria/auditoria.service.ts:168-182`: bloque "Spec 015";
  - `common/errores/codigos.ts:407`: bloque "Spec 015";
  - `common/puertos.ts` (`TipoMensaje`) y `notificaciones-basicas/plantillas.ts`: seis plantillas;
  - `config/entorno.ts` (junto a `:139`): `INCIDENCIAS_FOTO_MAX_BYTES`.
- Tests:
  - `test/e2e/tareas-respuesta.e2e-spec.ts:178-215` y `test/e2e/tareas-bloqueo-reasignacion.e2e-spec.ts:35-160` se reescriben con incidencias (§10);
  - `test/visibilidad/contactos.spec.ts:51-60`: el contacto Completo puede `reclamos-cliente/EDITAR`;
  - `test/e2e/openapi.e2e-spec.ts`, `openapi.json` y `serializadores.spec.ts`.
- Web:
  - `app/(estudio)/mis-tareas/[id]/mi-tarea.tsx:49`, `:85-86` y `:192-200`;
  - `app/(estudio)/obras/[id]/tareas/[tareaId]/revision.tsx:28` y `:312-340` (se quita desbloquear);
  - `app/(estudio)/obras/[id]/carpeta.tsx` (pestaña INCIDENCIAS);
  - `app/(estudio)/dashboard/tablero.tsx:90-96`;
  - `components/cabecera.tsx`;
  - `lib/tareas.ts:51-57` (sin la acción "bloquear"), `lib/perfiles.ts`, `lib/subidas.ts`, `lib/api/schema.d.ts`;
  - `tests/unit/tareas.test.ts:26`.
- **Sin cambios:**
  - el motor y los recálculos del cronograma (`computarBloqueos` y `porBloqueos` se usan tal cual);
  - `asignacion.service.ts:284-292` y `cancelacion.ts:41-47`: siguen cerrando el bloqueo abierto al reasignar o cancelar (H6);
  - `google-calendar`, `materiales`, `encargos` y `cobros`.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|---|---|---|
| I. El flujo arranca con el pago | Sí | Solo hay incidencias en obras que existen, es decir, ya validado el pago. La regla 5 permite abrirlas en `Pendiente de inicio`, `En curso` o `Suspendida`. |
| II. Visibilidad en el backend | Sí, con una excepción acotada (§11) | Proyecciones por rol (§6.6): <br>- **Arquitecta:** todo; <br>- **Contratista:** las que abrió o tiene asignadas; <br>- **Administración:** las asignadas; <br>- **cliente y contacto:** los reclamos de su lado y las visibles, solo con tipo, descripción, fotos, estado y fechas (CA-6.5); <br>- **Diseñador y Sis:** 403. <br>La restricción dura `incidencias-internas` sigue negada al cliente. Una obra o incidencia fuera del alcance da 404. **Excepción:** Administración ve las fotos de las incidencias que tiene asignadas (las necesita para resolver con foto, CA-3.2). |
| III. La arquitecta aprueba | Sí | La Arquitecta asigna, ajusta la criticidad, decide la visibilidad, cierra, reabre y genera el adicional. El responsable solo resuelve, y la resolución queda pendiente del cierre de la Arquitecta. |
| IV. Trazabilidad | Sí | Cada transición deja una fila en `eventos_incidencia`; las fotos y los eventos no se borran. Hay auditoría de alta, asignación, resolución, cierre, reapertura, edición y adicional, y la migración se audita. La máquina explícita va a `estados.md` (§14). Las transiciones no permitidas dan 409. |
| V. API primero | Sí | Todo en OpenAPI, con las etiquetas `incidencias` y `reclamos`. La suspensión usa el endpoint de la 005. |
| VI. Mobile-first e ids del cliente | Sí | La incidencia, el reclamo, las fotos (`archivoId`) y el presupuesto adicional usan id generado en el cliente, con alta idempotente. Todas las tablas tienen `updated_at`. El alta del contratista y del cliente se diseña primero para celular. |
| VII. Contexto argentino | Sí | Sin montos. Las fechas se muestran en día de Argentina (`aDia`). |
| VIII. Configurable | No (parcial) | El tamaño máximo de foto va por variable de entorno hasta la 020 (N-063). La cantidad máxima de fotos (10) va fija en el código hasta la 020. |
| IX. Almacenamiento intercambiable | Sí | Todo por `AlmacenamientoPort` vía tus. |
| X. Simple e identidad | Sí | Una acción principal por pantalla: <br>- contratista: "Reportar un problema"; <br>- responsable: "Marcar resuelta"; <br>- Arquitecta: "Asignar" o "Cerrar", según el estado; <br>- cliente: "Hacer un reclamo". <br>Lenguaje llano ("La tarea quedó frenada hasta que se resuelva"). Bordes de 1px, sin radio, áreas de 44 px. |
| XI. Calidad | Sí | Tests de tabla para la máquina de la incidencia, los tipos por perfil y la guarda de obra. Un e2e por RF, más visibilidad con recorrido profundo de claves, concurrencia, migración CA-4.4 y Playwright en celular. Nada fuera del MVP: la garantía es de la 019, y la app y el push de la 018. |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
CONT[Contratista] -- foto tus + alta sobre su tarea --> INC[incidencias]
ARQ[Arquitecta] -- alta / asignar / cerrar / reabrir / editar / adicional --> INC
ADM[Administración] -- resolver asignadas --> INC
CLI[Cliente y contacto Completo] -- reclamo-foto + alta --> REC[ReclamosClienteController]
REC --> INC
INC -- BLOQUEO_TAREAS en la misma tx --> TP[TareasPuertosModule]
TP -- outbox tareas.bloqueada / desbloqueada --> CR[cronograma: porBloqueos]
TP -- outbox --> TAV[tareas-avisos]
INC -- ADICIONAL_INCIDENCIA --> PRE[presupuestos 003]
INC -- outbox incidencias.* --> AV[incidencias-avisos: email]
OB[obras 005] -- INCIDENCIAS_OBRA --> IPM[IncidenciasPuertosModule]
AV -- enlace autenticado --> WEB[web: confirmar suspensión] -- POST /obras/id/suspender --> OB
```

**`src/modules/incidencias/`**
- `dominio/` (puro, con tests de tabla):
- **`estados.ts`:**
  - `ASIGNAR`: `ABIERTA | EN_GESTION → EN_GESTION`;
  - `RESOLVER`: `EN_GESTION → RESUELTA`;
  - `CERRAR`: `RESUELTA → CERRADA`;
  - `REABRIR`: `RESUELTA | CERRADA → EN_GESTION`;
  - `siguiente(estado, accion)` devuelve el destino o `null`.
- **`reglas.ts`:**
  - `tiposPermitidos(perfil)` (CA-1.3): ARQ todos; CONT `BLOQUEO_TAREA`, `PROBLEMA_TECNICO` y `SEGURIDAD_VECINOS`; CLI y CONTACTO solo `RECLAMO_CLIENTE`; el resto, ninguno;
  - `criticidadInicial(perfil, pedida)` (CA-1.5): el cliente siempre MEDIA;
  - `obraAdmiteApertura(estadoObra)` (regla 5, CA-1.6): PENDIENTE_DE_INICIO, EN_CURSO o SUSPENDIDA;
  - `obraAdmiteGestion(estadoObra)` (H9): todo salvo CERRADA;
  - `avisoPorCriticidad(c)` (RF-2): CRITICA o ALTA → `'INMEDIATO'`, MEDIA o BAJA → `'PANEL'`.
- **`acceso.ts`:**
- `incidenciaConObra(u, id)`: `AccesoObras.obra` más la regla de alcance del rol, y si no alcanza, 404;
- `rol(u, inc)`: `'ARQ' | 'RESP' | 'AUTOR' | 'CLI' | null`;
- `exigirArquitecta`, `exigirResponsable`;
- `tareaDelContratista(tx, u, tareaId, obraId)`: asignación vigente sin cerrar del contratista, tarea de la obra y no CANCELADA ni PAGADA;
- `filtroLista(u)`:
  - ARQ: todas;
  - ADM: `responsable_id = u.id`;
  - CONT: `abierta_por = u.id OR responsable_id = u.id`;
  - CLI y CONTACTO: `de_cliente OR visible_cliente`, en obras de su alcance.
- **`responsables.ts`:** `candidatos(tx, obraId)` y `exigirCandidato(tx, obraId, usuarioId)` (CA-3.1). Son candidatos:
- los contratistas con una asignación (vigente o pasada, no cancelada) en una tarea de la obra;
- Administración activa;
- la Arquitecta activa.

Si no es candidato: 422 `RESPONSABLE_INVALIDO`.
- **`transiciones.ts`:**
- `bloquearObraCompartida` (`FOR SHARE`);
- `bloquearIncidencia` (`FOR UPDATE` + `version`; si la versión es vieja, 409 `INCIDENCIA_MODIFICADA`);
- `registrarEvento(tx, …)`.
- **`fotos.ts`:**
- `exigirFotos(tx, {obraId, ids, u, entidad})`: entre 1 y 10 archivos de esa entidad, con `entidadId = obraId`, subidos por `u` y sin usar. Si no hay ninguno: 422 `FOTO_REQUERIDA` (reutilizado, `codigos.ts:240`). Si alguno no cumple: 422 `ARCHIVO_INVALIDO`.
- `vincular(tx, incidenciaId, eventoId, momento, ids)`.
- **`archivos/registro.ts`:** entidades `incidencia-foto` y `reclamo-foto` (§6.2).
- **`incidencias/incidencias-obra.controller.ts`** (`IncidenciasObraController`): lista y alta por obra, más los candidatos a responsable.
- **`incidencias/incidencias.controller.ts`** (`IncidenciasController`): bandeja global, detalle, edición, transiciones, adicional y fotos.
- **`incidencias/incidencias.service.ts`:** alta, transiciones y edición.
- **`reclamos/reclamos-cliente.controller.ts`** (`ReclamosClienteController`) y **`reclamos/reclamos.service.ts`:** alta del cliente y lecturas reducidas. Delega el alta en `IncidenciasService.abrir` con `tipo = RECLAMO_CLIENTE` y `criticidad = MEDIA`.
- `vistas.ts` (proyecciones, §6.6), `respuestas.ts`, `esquemas.ts` y `eventos.ts`.
- **`avisos/avisos.service.ts`** (consumidor `incidencias-avisos`, §6.7).
- `parametros.ts` (`ParametrosIncidencias`: bytes por foto y fotos por evento).
- **`puertos/puertos.ts`** (`ADICIONAL_INCIDENCIA`, interfaz).
- **`puertos/incidencias-obra.real.ts`** y **`puertos/incidencias-puertos.module.ts`** (`IncidenciasPuertosModule`): proveen `INCIDENCIAS_OBRA` y solo dependen de Prisma, así `ObrasModule` lo importa sin ciclos.
- **`incidencias.module.ts`:** importa `TareasPuertosModule`, `ObrasModule`, `ArchivosModule` e `IncidenciasPuertosModule`. `PresupuestosModule` es global.

**`src/modules/tareas/puertos/bloqueo-tareas.real.ts`** (`BloqueoTareasReal`; solo Prisma, el `Outbox` global y `AuditoriaService` global)
- `bloquear(tx, {tareaId, incidenciaId, motivo, usuarioId})`:
1. `validarTransicion(tx, tareaId, 'BLOQUEAR')`: tarea EN_CURSO y obra EN_CURSO (`estados.ts:125`); si no, 409 `TRANSICION_INVALIDA`;
2. `bloqueoTarea.create({…, incidenciaId})` y `aplicarTransicion`;
3. auditoría `TAREA_BLOQUEADA` con `detalle.incidenciaId`;
4. outbox `tareas.bloqueada` con `incidenciaId`, clave `tarea-<id>`.
- `desbloquear(tx, {incidenciaId, usuarioId, comentario})`:
- busca el bloqueo abierto con esa `incidencia_id`;
- si no hay, o la tarea no está BLOQUEADA (porque se reasignó o se canceló, H6), devuelve `false` sin error;
- si hay, sigue con `validarTransicion(…, 'DESBLOQUEAR')`, cierre del bloqueo, `aplicarTransicion`, auditoría `TAREA_DESBLOQUEADA` y outbox `tareas.desbloqueada`, y devuelve `true`.

**`src/modules/presupuestos/puertos/adicional-incidencia.real.ts`**
- `crear(tx, {id, clienteId, obraId, objeto, direccion}, u)` llama a `PresupuestosService.crearEn(tx, {id, clienteId, tipo: 'OBRA', objeto, direccion, obraId, origen: {tipo: 'BLANCO'}}, u)` y devuelve `{id, numero}`.

## 5. Modelo de datos
Una migración `20261228090000_incidencias`, aditiva:
- tablas y enums nuevos;
- FK `RESTRICT`, CHECK en SQL, `created_at` y `updated_at`;
- ids que aceptan el uuid del cliente.

**Enums:**
- `tipo_incidencia` (BLOQUEO_TAREA, PROBLEMA_TECNICO, RECLAMO_CLIENTE, SEGURIDAD_VECINOS);
- `criticidad_incidencia` (BAJA, MEDIA, ALTA, CRITICA);
- `estado_incidencia` (ABIERTA, EN_GESTION, RESUELTA, CERRADA);
- `accion_incidencia` (ABRIR, ASIGNAR, RESOLVER, CERRAR, REABRIR, EDITAR, MIGRAR);
- `momento_foto_incidencia` (APERTURA, RESOLUCION).

| Tabla (modelo) | Campos clave | Notas |
|---|---|---|
| `incidencias` (`Incidencia`) | `obra_id` FK, `tipo`, `criticidad`, `descripcion varchar(2000)`, `estado` DEFAULT ABIERTA, `abierta_por` FK `usuarios`, `de_cliente bool`, `tarea_id?` FK `tareas` RESTRICT, `responsable_id?` FK `usuarios`, `visible_cliente bool` DEFAULT false, `en_garantia bool` DEFAULT false (lo usa la 019), `presupuesto_adicional_id?` UNIQUE FK `presupuestos`, `migrada bool` DEFAULT false, `resuelta_en timestamptz?`, `cerrada_en timestamptz?`, `version int` | CHECK: <br>- `tipo <> 'BLOQUEO_TAREA' OR tarea_id IS NOT NULL`; <br>- `estado = 'ABIERTA' OR responsable_id IS NOT NULL`; <br>- `NOT de_cliente OR tipo = 'RECLAMO_CLIENTE'`; <br>- `presupuesto_adicional_id IS NULL OR tipo = 'PROBLEMA_TECNICO'`. <br>Índices: `(obra_id, estado)`, `(responsable_id, estado)`, `(abierta_por)` y `(estado, criticidad)`. La tarea nunca es PLANIFICADA (H4), así que el RESTRICT no traba el borrado de tareas de la 006. |
| `eventos_incidencia` (`EventoIncidencia`) | `incidencia_id` FK, `accion`, `de estado_incidencia?`, `a estado_incidencia`, `comentario varchar(2000)?`, `comentario_visible bool` DEFAULT false, `responsable_id?` FK `usuarios` (en ASIGNAR), `detalle jsonb?` (cambios de EDITAR), `usuario_id?` FK `usuarios` (nulo en MIGRAR) | Historial (Constitución IV). CHECK `NOT comentario_visible OR comentario IS NOT NULL`. Índice `(incidencia_id, created_at)`. |
| `fotos_incidencia` (`FotoIncidencia`) | `incidencia_id` FK, `evento_id` FK `eventos_incidencia`, `archivo_id` UNIQUE FK `archivos`, `momento`, `subida_por` FK `usuarios` | Fotos de apertura y de resolución (regla 1, CA-6.5). Índice `(incidencia_id, momento)`. |
| `incidencia_contactos_externos` (`IncidenciaContactoExterno`) | `incidencia_id` FK, `contacto_externo_id` FK; PK `(incidencia_id, contacto_externo_id)`, más `vinculado_por` | CA-1.2 y H16. |

**Sobre una tabla existente** (la columna ya existe, nullable):

```sql
ALTER TABLE "bloqueos_tarea" ADD CONSTRAINT "bloqueos_tarea_incidencia_id_fkey"
FOREIGN KEY ("incidencia_id") REFERENCES "incidencias"("id") ON DELETE RESTRICT;
CREATE INDEX "bloqueos_tarea_incidencia_id_idx" ON "bloqueos_tarea"("incidencia_id");
```

**Conversión de datos (CA-4.4)**, al final de la migración y en el mismo archivo:

```sql
-- Spec 015 CA-4.4: cada bloqueo manual abierto queda como incidencia Bloqueo de tarea En gestión,
-- sin foto (única excepción a la regla 1), con la Arquitecta como responsable.
WITH abiertos AS (
SELECT b.id AS bloqueo_id, b.tarea_id, b.motivo, b.bloqueada_por, b.bloqueada_en, t.obra_id,
       gen_random_uuid() AS incidencia_id
FROM bloqueos_tarea b JOIN tareas t ON t.id = b.tarea_id
WHERE b.desbloqueada_en IS NULL AND b.incidencia_id IS NULL AND t.estado = 'BLOQUEADA'
), arq AS (
SELECT id FROM usuarios WHERE perfil = 'ARQUITECTA' AND estado = 'ACTIVO' ORDER BY created_at LIMIT 1
)
-- INSERT incidencias (tipo BLOQUEO_TAREA, criticidad MEDIA, estado EN_GESTION, descripcion = motivo,
--   abierta_por = bloqueada_por, responsable = COALESCE(bloqueada_por si es ARQUITECTA, arq.id, bloqueada_por),
--   migrada = true, created_at = bloqueada_en);
-- INSERT eventos_incidencia (accion MIGRAR, de NULL, a EN_GESTION, comentario 'Convertida del bloqueo manual (spec 015)');
-- UPDATE bloqueos_tarea SET incidencia_id = …;
-- INSERT registro_auditoria (accion 'INCIDENCIA_MIGRADA', usuario NULL, entidad 'incidencia', obra_id, detalle {bloqueoId}).
```

No toca `horas_perdidas` ni `computado_hasta`: el barrido sigue sumando igual.

**Relaciones inversas:**
- `Obra.incidencias` y `Tarea.incidencias`;
- `BloqueoTarea.incidencia` e `Incidencia.bloqueos`;
- `Presupuesto.incidenciaOrigen` (1-1);
- `Archivo.fotoIncidencia` (1-1 con nombre);
- `ContactoExterno.incidencias`;
- `Usuario`: una relación con nombre por cada columna de usuario.

## 6. Contratos / interfaces
Todo bajo `/api/v1`, con `version` en las transiciones. Etiquetas OpenAPI: `incidencias` y `reclamos`.

Errores comunes:
- versión vieja: 409 `INCIDENCIA_MODIFICADA`;
- transición no permitida, u obra en un estado que no la admite: 409 `TRANSICION_INVALIDA`;
- forma inválida: 400 `VALIDACION`.

### 6.1 Estudio y contratista (`incidencias-internas`)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `GET /obras/{obraId}/incidencias?estado&tipo&criticidad` | LEER; ARQ, ADM o CONT, con el filtro del rol | `{obra{id, nombre, estado}, incidencias[]}` (resumen, §6.6), ordenadas por criticidad descendente y fecha de alta. Obra ajena: 404. |
| `GET /incidencias?pendientes&obraId&estado&criticidad` | LEER; ARQ, ADM o CONT | **Panel de pendientes** (RF-2, H14). Con `pendientes=true`: <br>- ARQ: ABIERTA y RESUELTA (lo que espera su acción), más EN_GESTION aparte; <br>- ADM y CONT: EN_GESTION asignadas. <br>Hasta 200 resultados. |
| `POST /obras/{obraId}/incidencias` `{id, tipo, criticidad, descripcion, fotoIds[1..10], tareaId?, contactoExternoIds?[0..10]}` | EDITAR; ARQ o CONT (ADM: 403, H2) | RF-1. Paso a paso, debajo de esta tabla. |
| `GET /obras/{obraId}/incidencias/responsables` | EDITAR + ARQ | Candidatos de CA-3.1: `[{usuarioId, nombre, perfil}]`. |
| `GET /incidencias/{id}` | LEER, con alcance | Detalle por rol (§6.6). |
| `PATCH /incidencias/{id}` `{version, criticidad?, visibleCliente?, contactoExternoIds?}` | EDITAR + ARQ | CA-6.2 y CA-1.5. Evento EDITAR con `detalle` (antes y después). Auditoría `INCIDENCIA_EDITADA`. Sin aviso. |
| `POST /incidencias/{id}/asignar` `{version, responsableId, comentario?}` | EDITAR + ARQ | CA-3.1. `ABIERTA | EN_GESTION → EN_GESTION`. Exige un candidato. Auditoría `INCIDENCIA_ASIGNADA`. Outbox `incidencias.asignada {anteriorId}`. |
| `POST /incidencias/{id}/resolver` `{version, comentario (1..2000), fotoIds[1..10]}` | EDITAR; solo el responsable (si no, 404 o 403) | CA-3.2. `EN_GESTION → RESUELTA`, con fotos de RESOLUCION. En un bloqueo, `BLOQUEO_TAREAS.desbloquear` (CA-4.2). Comentario interno. Auditoría `INCIDENCIA_RESUELTA`. Outbox `incidencias.resuelta`. |
| `POST /incidencias/{id}/cerrar` `{version, comentario?, comentarioVisible?}` | EDITAR + ARQ | CA-3.3. `RESUELTA → CERRADA`. Auditoría `INCIDENCIA_CERRADA`. Outbox `incidencias.cerrada`. |
| `POST /incidencias/{id}/reabrir` `{version, motivo, comentarioVisible?}` | EDITAR + ARQ | CA-3.3 y CA-4.3. `RESUELTA | CERRADA → EN_GESTION`, con el mismo responsable. En un bloqueo, `BLOQUEO_TAREAS.bloquear`: exige la tarea EN_CURSO y la obra EN_CURSO; si no, 409 "La tarea ya no está en curso: abrí una incidencia nueva" (H7). Auditoría `INCIDENCIA_REABIERTA`. Outbox `incidencias.reabierta`. |
| `POST /incidencias/{id}/adicional` `{presupuestoId}` | `adicionales/EDITAR` + ARQ | CA-5.1. Paso a paso, debajo de esta tabla. |
| `GET /incidencias/{id}/fotos/{fotoId}?miniatura` | LEER, con alcance (ADM solo las asignadas) | Archivo inline. Una foto de otra incidencia da 404. |

**Alta, paso a paso:**
1. Obra con `FOR SHARE` y `obraAdmiteApertura` (regla 5, CA-1.6). Si no, 409 `TRANSICION_INVALIDA`: "La obra no admite incidencias en su estado".
2. El tipo tiene que estar en `tiposPermitidos(perfil)` (CA-1.3). Si no, 422 `TIPO_INCIDENCIA_NO_PERMITIDO`.
3. La tarea:
 - es obligatoria en un bloqueo (400 `VALIDACION`, con refine de zod);
 - el contratista también la necesita siempre y tiene que ser suya (H4); si no, 400, o 404 si no es suya;
 - la tarea de la Arquitecta tiene que ser de la obra y no estar PLANIFICADA ni CANCELADA (si no, 422 `TAREA_INVALIDA`).
4. Fotos con `exigirFotos(entidad: 'incidencia-foto')` (regla 1).
5. Contactos externos: solo la Arquitecta los vincula. Cada uno tiene que ser del cliente o de la obra; si no, 422 `VALIDACION`.
6. Se crea la incidencia ABIERTA (CA-1.4), con el evento ABRIR y las fotos de APERTURA.
7. En un bloqueo, `BLOQUEO_TAREAS.bloquear` en la misma transacción (CA-4.1). Si la tarea no está EN_CURSO, todo vuelve atrás con 409.
8. Auditoría `INCIDENCIA_ABIERTA`. Outbox `incidencias.abierta`.
9. Es idempotente (`altaIdempotente`). Responde 201 con la proyección del rol.

**Adicional, paso a paso:**
1. Solo con `tipo = PROBLEMA_TECNICO`; si no, 409 `TRANSICION_INVALIDA`.
2. Obra en un estado de apertura.
3. Incidencia con `FOR UPDATE`. Si ya tiene adicional, devuelve el existente (200, idempotente, H15).
4. Llama a `ADICIONAL_INCIDENCIA.crear` con:
 - `objeto` = "Adicional: " + descripción, recortado a 300 caracteres con "…";
 - `direccion` de la ficha técnica (o del presupuesto de origen de la obra).
5. Guarda `presupuesto_adicional_id`.
6. Auditoría `INCIDENCIA_ADICIONAL_GENERADO`.
7. Responde `{presupuesto{id, numero}}`. La web abre el editor del presupuesto.

### 6.2 Archivos (tus, `idDelCliente`, `entidadId` = obra)
| Entidad | `requiere` | Quién (`autorizar`) | Qué |
|---|---|---|---|
| `incidencia-foto` | `incidencias-internas/EDITAR` | Cualquiera de estos: <br>- la Arquitecta; <br>- un contratista con obra en su alcance; <br>- Administración con al menos una incidencia EN_GESTION asignada en la obra. <br>Obra no CERRADA. Hasta 20 fotos sin usar por usuario y obra. | JPEG, PNG o WebP, recomprimida sin EXIF (`sinMetadatos`), como en la 007. Carpeta del cliente de la obra. Tope `INCIDENCIAS_FOTO_MAX_BYTES`. |
| `reclamo-foto` | `reclamos-cliente/EDITAR` (el contacto Solo lectura queda afuera por `contacto.ts`) | Titular o contacto Completo de la obra, con la obra en un estado de apertura | Lo mismo. |

### 6.3 Cliente y contacto (`reclamos-cliente`)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `GET /obras/{obraId}/reclamos` | LEER; solo CLI o CONTACTO (otro perfil: 403) | `{obra{id, nombre, estado}, puedo{abrir}, reclamos[]}`: las incidencias con `de_cliente` (CA-6.3) o `visible_cliente` (CA-6.2) de esa obra, con la proyección reducida. |
| `POST /obras/{obraId}/reclamos` `{id, descripcion, fotoIds[1..10]}` | EDITAR (titular o contacto Completo) | CA-1.1, CA-1.3 y CA-1.5. Crea `RECLAMO_CLIENTE` MEDIA con `de_cliente = true`. El cuerpo no acepta tipo ni criticidad (`strictObject`). Fotos `reclamo-foto`. Mismas guardas de obra. Idempotente. |
| `GET /reclamos/{id}` | LEER | Proyección reducida. Si no es suyo ni visible: 404. |
| `GET /reclamos/{id}/fotos/{fotoId}` | LEER | Fotos de apertura y de resolución (CA-6.5). |

### 6.4 Puertos
```ts
// tareas/puertos/puertos.ts (lo implementa BloqueoTareasReal en TareasPuertosModule)
export const BLOQUEO_TAREAS = 'BloqueoTareasPort';
export interface BloqueoTareasPort {
/** 015 CA-4.1 y CA-4.3: EN_CURSO → BLOQUEADA (obra EN_CURSO); 409 TRANSICION_INVALIDA si no. */
bloquear(tx: Prisma.TransactionClient, d: { tareaId: string; incidenciaId: string; motivo: string; usuarioId: string | null }): Promise<void>;
/** 015 CA-4.2: cierra el bloqueo de esa incidencia; false si ya no estaba (reasignada o cancelada). */
desbloquear(tx: Prisma.TransactionClient, d: { incidenciaId: string; usuarioId: string; comentario: string | null }): Promise<boolean>;
}

// incidencias/puertos/puertos.ts (lo implementa AdicionalIncidenciaReal en PresupuestosModule)
export const ADICIONAL_INCIDENCIA = 'AdicionalIncidenciaPort';
export interface AdicionalIncidenciaPort {
crear(tx: Prisma.TransactionClient, d: { id: string; clienteId: string; obraId: string; objeto: string; direccion: string }, u: UsuarioActual): Promise<{ id: string; numero: string }>;
}

// obras/puertos/puertos.ts (nulo por defecto; real en IncidenciasPuertosModule)
export const INCIDENCIAS_OBRA = 'IncidenciasObraPort';
export interface IncidenciasObraPort {
/** Tablero (005 CA-8.4): incidencias no cerradas, en total. */
abiertas(): Promise<number>;
}
```

Orden de bloqueo: obra (`FOR SHARE`) → incidencia (`FOR UPDATE`) → tarea (`FOR UPDATE`, dentro de `validarTransicion`). Los flujos de tareas (reasignar, cancelar) nunca bloquean incidencias, así que no hay ciclos.

### 6.5 Cronograma
No hay código nuevo:
- `tareas.bloqueada` y `tareas.desbloqueada` → `RecalculosExternos.porBloqueos` (`recalculos.ts:51-59`) → `computarBloqueos` + `recalcular(MOTIVOS_CLIENTE.BLOQUEO)` → `avisarConflictos`;
- el barrido horario sigue sumando horas perdidas mientras el bloqueo esté abierto (007 CA-8.4 y N-027);
- reabrir crea otra fila en `bloqueos_tarea` con la misma `incidencia_id`, y las horas se suman por fila;
- el texto al cliente sigue siendo genérico ("Reprogramación por un imprevisto en la obra"), sin detalles internos.

### 6.6 Proyecciones y visibilidad por perfil
- **Resumen (listas del estudio):** `{id, tipo, criticidad, descripcion (recortada a 200), estado, obra{id, nombre}, tarea{id, titulo}?, responsable{id, nombre, perfil}?, visibleCliente, deCliente, creadaEn, actualizadaEn}`.
- **Detalle para ARQ:** el resumen más:
- `descripcion` completa, `abiertaPor{id, nombre, perfil}` y `contactosExternos[{id, nombre, rol, telefono, email}]`;
- `fotos[{id, momento, subidaEn}]` e `historial[{accion, de, a, comentario, comentarioVisible, responsable?, usuario?{nombre}, fecha}]`;
- `presupuestoAdicional{id, numero, estado}?`, `migrada` y `version`;
- `puedo{asignar, resolver, cerrar, reabrir, editar, generarAdicional, suspenderObra}`. `suspenderObra` es verdadero si es CRITICA y la obra está EN_CURSO.
- **Para RESP o AUTOR (contratista o Administración):** lo mismo, sin `visibleCliente`, `presupuestoAdicional` ni `puedo` de la Arquitecta. `puedo{resolver}`. El AUTOR que no es responsable solo lee.
- **Para CLI y CONTACTO (CA-6.5):** `{id, tipo, descripcion, estado, creadaEn, resueltaEn?, cerradaEn?, propio: bool, fotos[{id, momento}], comentarios[{texto, fecha}]}`.
- `comentarios` trae solo los que la Arquitecta marcó como visibles (H11).
- **Nunca:** responsable, tarea, criticidad, abierta por (más allá de `propio`), contactos externos, comentarios internos, historial de usuarios ni presupuesto.
- **DIS y Sis:** 403 en los dos recursos (la matriz da —).
- Fechas con `aDia` o ISO; nunca modelos de Prisma.

**Permisos:**
- sin cambios de nivel: `incidencias-internas` Arq E, Cli P (negado por la restricción dura), Adm P (+EDITAR), Cont P (+EDITAR); `reclamos-cliente` Arq A, Cli E, Adm P, Cont P;
- el contacto Completo suma `reclamos-cliente/EDITAR` en `contacto.ts`;
- ADM no abre: lo controla el servicio (H2).

### 6.7 Eventos (outbox), avisos, auditoría y errores
Clave: `incidencia-<id>`. Payload: `{obraId, incidenciaId, tipo, criticidad, usuarioId, responsableId?, anteriorId?}`, solo ids y enums.

| Tópico | Consumidores | Aviso (email hasta la 018; quien hizo la acción no lo recibe) |
|---|---|---|
| `incidencias.abierta` | `incidencias-avisos` | <br>- **CRITICA** → `INCIDENCIA_CRITICA` a cada Arquitecta activa: obra, tipo, descripción corta y enlace `/obras/<obraId>/incidencias/<id>`. Con la obra EN_CURSO suma "Suspender la obra" → `/obras/<obraId>/incidencias/<id>?suspender=1` (CA-2.1, H13). <br>- **ALTA** → `INCIDENCIA_ALTA` a la Arquitecta (CA-2.2). <br>- **MEDIA y BAJA:** sin email; quedan en el panel (CA-2.3). <br>Tipo `INCIDENCIAS_CRITICAS` (obligatorio, `usuarios/notificaciones.ts:8`). Hoy no hay franja de silencio, así que sale siempre (regla 6). |
| `incidencias.asignada` | `incidencias-avisos` | `INCIDENCIA_ASIGNADA` al responsable (CA-3.1), con el enlace a su detalle. |
| `incidencias.resuelta` | `incidencias-avisos` | `INCIDENCIA_RESUELTA` a la Arquitecta ("revisala y cerrala"). Si había bloqueo, además sale `TAREA_DESBLOQUEADA` (007) al contratista de la tarea por `tareas-avisos`. |
| `incidencias.reabierta` | `incidencias-avisos` | `INCIDENCIA_REABIERTA` al responsable, con el motivo. |
| `incidencias.cerrada` | `incidencias-avisos` | `RECLAMO_CERRADO` al titular, solo si `de_cliente` y su preferencia de email no está apagada. Lleva el comentario visible, si lo hay. Si no es un reclamo del cliente, no hay aviso. |

Los tópicos de tareas que se reutilizan (`tareas.bloqueada` y `tareas.desbloqueada`) ya tienen consumidores (`cronograma` y `tareas-avisos`). `tareas-avisos.alBloquear` ignora los eventos con `incidenciaId` para que no salgan dos avisos.

**Auditoría nueva:** `INCIDENCIA_ABIERTA`, `INCIDENCIA_ASIGNADA`, `INCIDENCIA_RESUELTA`, `INCIDENCIA_CERRADA`, `INCIDENCIA_REABIERTA`, `INCIDENCIA_EDITADA` (antes y después), `INCIDENCIA_ADICIONAL_GENERADO` e `INCIDENCIA_MIGRADA` (por SQL). Todas llevan `entidad: 'incidencia'`, `entidadId`, `obraId` y `contexto`. `TAREA_BLOQUEADA` y `TAREA_DESBLOQUEADA` se reutilizan, con `detalle.incidenciaId`.

**Errores nuevos:**
- `INCIDENCIA_MODIFICADA` 409: "La incidencia cambió mientras la mirabas; recargala";
- `TIPO_INCIDENCIA_NO_PERMITIDO` 422: "No podés abrir una incidencia de ese tipo";
- `RESPONSABLE_INVALIDO` 422: "Solo puede ser responsable un contratista de la obra, Administración o la Arquitecta";
- `TAREA_INVALIDA` 422: "La tarea no es de esta obra o todavía no se asignó".

Se reutilizan `FOTO_REQUERIDA` (422), `ARCHIVO_INVALIDO` (422), `TRANSICION_INVALIDA`, `VALIDACION`, `NO_ENCONTRADO`, `SIN_PERMISO` e `ID_EN_USO`.

### 6.8 Web
**Rutas nuevas**
- **`app/(estudio)/obras/[id]/incidencias/page.tsx` + `incidencias.tsx`** (ARQ, ADM y CONT): lista con filtros de estado y criticidad, y el botón "Nueva incidencia" (ARQ y CONT). Se enlaza desde la pestaña INCIDENCIAS de `carpeta.tsx`.
- **`…/incidencias/nueva/page.tsx`** (mobile-first):
- tipo, limitado por perfil con `lib/incidencias.ts`;
- criticidad;
- descripción;
- fotos con cámara: compresión y cola tus de `lib/subidas.ts`, como las fotos de la 007;
- tarea (con `?tarea=` preseleccionada; para el contratista, sus tareas);
- contactos externos (solo ARQ).
- **`…/incidencias/[incidenciaId]/page.tsx`:** detalle con fotos e historial. Acción principal según `puedo`:
- **Asignar** (selector de candidatos);
- **Marcar resuelta** (fotos + comentario);
- **Cerrar** o **Reabrir** (comentario, "Que lo vea el cliente");
- **Visible para el cliente**, **Criticidad** y **Generar adicional** (abre `/presupuestos/<id>`);
- con `?suspender=1` y `puedo.suspenderObra`, el diálogo **Suspender la obra** con el motivo prellenado ("Incidencia crítica: …") y "el cliente ve el motivo" apagado. Confirma con `POST /obras/{id}/suspender` (un paso, CA-2.1).
- **`app/(estudio)/incidencias/page.tsx`** (ARQ, ADM y CONT): bandeja `GET /incidencias?pendientes=true` agrupada por obra. Es el panel de pendientes de CA-2.3 y "mis incidencias" del responsable. En la cabecera: "Incidencias" (`PERFILES_INCIDENCIAS`).
- **`app/(estudio)/mi-obra/reclamos/page.tsx` + `mis-reclamos.tsx`** (cliente y contacto, mobile-first): lista, detalle reducido y "Hacer un reclamo" si `puedo.abrir`, con descripción y fotos. `mi-obra.tsx` y la cabecera del portal suman "Reclamos".

**Cambios**
- `mis-tareas/[id]/mi-tarea.tsx`:
- "Reportar un problema" (enlace a `nueva?tarea=<id>`) reemplaza "Avisar un bloqueo";
- la tarea bloqueada muestra "Frenada por una incidencia: se destraba cuando se resuelva", con enlace.
- `obras/[id]/tareas/[tareaId]/revision.tsx`: sin "Desbloquear"; enlace a la incidencia del bloqueo.
- `dashboard/tablero.tsx`: `incidenciasAbiertas` numérico, con enlace a `/incidencias`.
- `lib/tareas.ts`: `EN_CURSO: ["entregar"]`.

**Librerías**
- `lib/incidencias.ts` (puro, con tests en `tests/unit/incidencias.test.ts`): textos de tipo, criticidad y estado; `tiposParaPerfil`; acción principal según `puedo`; recorte del objeto del adicional.
- `lib/subidas.ts`: `DestinoIncidencias = {entidad: 'incidencia-foto' | 'reclamo-foto'; entidadId: obraId}`.
- `lib/perfiles.ts` y `lib/api/schema.d.ts`, regenerado con `npm run openapi:exportar` + `touch src/main.ts`. Después se comprueba que una ruta nueva responda 401 y no 404 (N-056, N-074).

**Variable de entorno** (pasa a la 020): `INCIDENCIAS_FOTO_MAX_BYTES`, con el mismo valor por defecto que `TAREAS_FOTO_MAX_BYTES` (`entorno.ts:139`).

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|---|---|---|
| CA-1.1 | `POST /obras/{id}/incidencias`, `POST /obras/{id}/reclamos`, `tiposPermitidos` | e2e `incidencias-alta`: <br>- la Arquitecta abre los cuatro tipos; <br>- el contratista abre sobre su tarea; <br>- el titular y el contacto Completo abren reclamos: 201; <br>- el contacto Solo lectura: 403; <br>- Administración, Diseñador y Sis: 403. |
| CA-1.2 | `esquemas.ts`, `fotos.ts`, `incidencia_contactos_externos` | e2e: <br>- campos obligatorios; <br>- criticidad fuera del enum: 400; <br>- dos fotos sin EXIF (se verifica el buffer); <br>- foto de otra obra o ya usada: 422 `ARCHIVO_INVALIDO`; <br>- contacto externo de otro cliente: 422; <br>- un bloqueo sin tarea: 400. |
| CA-1.3 | `reglas.tiposPermitidos`, `acceso.tareaDelContratista` | unit de tabla (perfil × tipo). <br>e2e: <br>- el contratista abre un `RECLAMO_CLIENTE`: 422 `TIPO_INCIDENCIA_NO_PERMITIDO`; <br>- sin tarea: 400; <br>- con la tarea de otro contratista: 404; <br>- el cliente manda `tipo` o `criticidad`: 400 (`strictObject`). |
| CA-1.4 | `IncidenciasService.abrir` | e2e: nace ABIERTA con el evento ABRIR y las fotos de APERTURA; el reintento con el mismo id da 200 y no duplica; el mismo id con otro cuerpo da 409. |
| CA-1.5 | `criticidadInicial`, `PATCH /incidencias/{id}` | e2e: el reclamo entra MEDIA; la Arquitecta lo pasa a ALTA con evento EDITAR y auditoría con antes y después; el responsable no puede editar (403). |
| CA-1.6 | `obraAdmiteApertura` | unit (los siete estados de obra). <br>e2e: obra CANCELADA o FINALIZADA (escrita en la base): 409 en las dos rutas; la subida tus a esa obra da 409. |
| CA-2.1 | consumidor `incidencias-avisos`, `INCIDENCIA_CRITICA`, `puedo.suspenderObra`, `POST /obras/{id}/suspender` (005) | e2e `incidencias-avisos`: <br>- un contratista abre una CRITICA → email a la Arquitecta (doble `NOTIFICADOR`) con el enlace `?suspender=1`, también a las 3 de la mañana (`RELOJ` doble); <br>- con la obra suspendida, el email no lleva el enlace; <br>- `puedo.suspenderObra` sale verdadero. <br>Playwright: desde el enlace, confirmar suspende la obra. |
| CA-2.2 | ídem, `INCIDENCIA_ALTA` | e2e: ALTA → un email a la Arquitecta; la Arquitecta que abre su propia ALTA no recibe aviso. |
| CA-2.3 | `GET /incidencias?pendientes=true`, `INCIDENCIAS_OBRA` | e2e: <br>- MEDIA y BAJA no mandan email y aparecen en el panel de la Arquitecta; <br>- `GET /obras/dashboard` trae `incidenciasAbiertas` igual a las no cerradas; <br>- el panel del contratista trae solo las suyas EN_GESTION. |
| CA-3.1 | `asignar`, `responsables.ts` | e2e `incidencias-gestion`: <br>- asignar a un contratista con tareas en la obra, a Administración y a sí misma: EN_GESTION y `INCIDENCIA_ASIGNADA` al responsable; <br>- un contratista sin tareas en la obra, el Diseñador o el cliente: 422 `RESPONSABLE_INVALIDO`; <br>- reasignar en EN_GESTION avisa al nuevo. |
| CA-3.2 | `resolver` | e2e: <br>- el responsable resuelve con foto y comentario; <br>- sin foto: 422 `FOTO_REQUERIDA`; <br>- sin comentario: 400; <br>- otro usuario: 404 o 403; <br>- desde ABIERTA: 409. |
| CA-3.3 | `cerrar`, `reabrir` | unit de tabla (`dominio/estados.ts`, todas las combinaciones). <br>e2e: <br>- cerrar desde RESUELTA; <br>- reabrir desde RESUELTA y desde CERRADA vuelve a EN_GESTION con el mismo responsable; <br>- cerrar desde ABIERTA: 409; <br>- dos cierres a la vez: uno solo; <br>- versión vieja: 409. |
| CA-4.1 | alta + `BLOQUEO_TAREAS.bloquear`, `porBloqueos` | e2e `incidencias-bloqueo` (patrón de `tareas-bloqueo-reasignacion.e2e-spec.ts:35-135`): <br>- el bloqueo deja la tarea BLOQUEADA con `bloqueos_tarea.incidencia_id`; <br>- tras el barrido, las horas perdidas alargan la tarea y corren la sucesora; <br>- con la tarea ACEPTADA o la obra suspendida: 409 y no se crea la incidencia (rollback); <br>- un segundo bloqueo sobre la misma tarea: 409. |
| CA-4.2 | `resolver` + `desbloquear` | e2e: <br>- al resolver, la tarea vuelve a EN_CURSO, el bloqueo queda cerrado, se recalcula y el contratista recibe `TAREA_DESBLOQUEADA`; <br>- si la tarea se reasignó antes, resolver no falla y la tarea queda como estaba (H6). |
| CA-4.3 | `reabrir` + `bloquear` | e2e: <br>- reabrir un bloqueo resuelto vuelve a dejar la tarea BLOQUEADA, con una fila nueva en `bloqueos_tarea` y recálculo; <br>- con la tarea ya EN_REVISION: 409 y la incidencia sigue RESUELTA (H7). |
| CA-4.4 | SQL de la migración | e2e `incidencias-migracion` (patrón de `materiales-migracion.e2e-spec.ts`): <br>- se aplica hasta la 014, con un bloqueo manual abierto (contratista) y uno cerrado; <br>- se aplica la 015: un solo `BLOQUEO_TAREA` EN_GESTION, descripción = motivo, sin fotos, `migrada`, responsable la Arquitecta, evento MIGRAR y auditoría; <br>- el cerrado no cambia; la tarea sigue BLOQUEADA; <br>- resolver la migrada (con foto) desbloquea. |
| CA-5.1 | `POST /incidencias/{id}/adicional`, `ADICIONAL_INCIDENCIA` | e2e `incidencias-adicional`: <br>- en un PROBLEMA_TECNICO crea un presupuesto OBRA en BORRADOR con `obraId` y objeto prellenado (recortado a 300); <br>- el segundo clic devuelve el mismo; <br>- en otro tipo: 409; <br>- el contratista: 403; <br>- `GET /presupuestos/{id}` lo muestra como adicional. |
| CA-6.1 | `visible_cliente` DEFAULT false, `filtroLista` | e2e `incidencias-visibilidad`: una incidencia interna no aparece en `/obras/{id}/reclamos` y `GET /reclamos/{id}` da 404. |
| CA-6.2 | `PATCH visibleCliente` | e2e: la Arquitecta la marca visible → el cliente la ve con la vista reducida; al desmarcarla deja de verla. |
| CA-6.3 | `de_cliente` | e2e: el titular ve el reclamo que abrió el contacto y viceversa (H10); un reclamo que cargó la Arquitecta en nombre del cliente no se ve hasta marcarlo visible. |
| CA-6.4 | `filtroLista`, `incidenciaConObra` | e2e: <br>- el contratista ve las que abrió y las asignadas, y no otras de la misma obra (404 en el detalle); <br>- Administración ve solo las asignadas; <br>- otro contratista: 404. |
| CA-6.5 | `vistas.ts` (CLI) | e2e: recorrido profundo de claves sin `responsable`, `tarea`, `criticidad`, `abiertaPor`, `contactosExternos`, `historial` ni `usuario`. Ve fotos de apertura y de resolución y solo los comentarios visibles. <br>Playwright: el cliente en el celular ve el reclamo resuelto con la foto. |
| Regla 1 | `exigirFotos` | e2e (CA-1.2 y CA-3.2), más la excepción de la migración (CA-4.4). |
| Regla 2 | `BLOQUEO_TAREAS` + `porBloqueos` | e2e (CA-4.1 a CA-4.3). |
| Regla 3 | proyecciones + restricción dura de la matriz | e2e de visibilidad; `GET /obras/{id}/incidencias` como cliente: 403. |
| Regla 4 | rutas borradas, `BLOQUEO_TAREAS` | e2e: `POST /tareas/{id}/bloquear` y `/desbloquear` dan 404. `openapi.e2e-spec` no las lista. Se reescriben `tareas-respuesta.e2e-spec.ts:178-215` y `tareas-bloqueo-reasignacion.e2e-spec.ts`. |
| Regla 5 | `obraAdmiteApertura`, `en_garantia` | unit y e2e (CA-1.6); `en_garantia` siempre false en la 015. |
| Regla 6 | consumidor de avisos, sin push | e2e (CA-2.1 a CA-2.3). |
| RNF (visibilidad en el backend, auditoría, montos exactos) | `acceso.ts`, `vistas.ts`, auditoría, serializadores | e2e `incidencias-visibilidad`: <br>- seis perfiles y los dos permisos de contacto; <br>- obra ajena: 404; <br>- Administración descarga la foto de una asignada y no la de otra (404, §11). <br>Además: <br>- una fila de `registro_auditoria` por acción, con IP; <br>- `serializadores.spec.ts` con el bloque `incidencias`; <br>- `openapi-ids.spec.ts` sin repetidos; <br>- `incidencias-dependencias.spec.ts`: `incidencias` importa de `tareas` solo `puertos/` y `transiciones`, nada de `presupuestos` salvo el puerto, y `obras` solo usa `IncidenciasPuertosModule`; <br>- `test/visibilidad/contactos.spec.ts` (Completo con `reclamos-cliente/EDITAR`). <br>No hay montos. |
| Máquina de estados (Constitución IV y XI) | `dominio/estados.ts` | unit de tabla; e2e de las transiciones inválidas (resolver una CERRADA, reabrir una ABIERTA, asignar una RESUELTA: 409). |

## 8. Decisiones de diseño sobre huecos de la spec
Van a `DECISIONES.md` (§13) y a la sección "Decisiones del plan" de la spec.
- **H1. Recurso por perfil.** El estudio y el contratista usan `incidencias-internas`, y el cliente y sus contactos `reclamos-cliente`, con rutas propias (`/reclamos`). La matriz ya niega `incidencias-internas` al cliente como restricción dura. El contacto Completo abre reclamos (`reclamos-cliente/EDITAR`, en `contacto.ts`); el Solo lectura solo mira.
- **H2. Administración no abre incidencias** (CA-1.1 no la nombra). Usa su `EDITAR` parcial solo para resolver las asignadas.
- **H3. Fotos.** Se suben por tus antes del alta o de la resolución, con `entidadId` = obra y el id del archivo generado en el cliente, y después se referencian por id. Van de 1 a 10 imágenes, recomprimidas sin EXIF y sin guardar ubicación. Son inmutables.
- **H4. Tarea vinculada.**
- En un bloqueo es obligatoria.
- El contratista la manda siempre ("sobre su tarea"), y tiene que ser una tarea con su asignación vigente sin cerrar.
- La Arquitecta la elige opcional, de la obra y nunca PLANIFICADA ni CANCELADA.
- **H5. Bloqueo al abrir.** La tarea pasa a Bloqueada en el momento del alta, aunque la incidencia esté Abierta y sin responsable. Exige la tarea En curso y la obra En curso (007 CA-8.4); si no, se rechaza todo.
- **H6. Resolver desbloquea** solo si el bloqueo de esa incidencia sigue abierto. Reasignar o cancelar la tarea (007) cierra el bloqueo como hasta ahora, y la incidencia sigue su curso sin error.
- **H7. Reabrir un bloqueo** exige la tarea En curso y la obra En curso, para volver a bloquear (CA-4.3). Si la tarea avanzó (en revisión, aprobada) o la obra está suspendida, da 409: hay que abrir otra incidencia.
- **H8. Responsable.**
- Se puede reasignar dentro de En gestión, con aviso al nuevo.
- Solo el responsable resuelve; la Arquitecta puede asignarse a sí misma.
- Reabrir conserva el responsable.
- **H9. Estado de la obra.** Abrir solo con la obra Pendiente de inicio, En curso o Suspendida (regla 5). Gestionar (asignar, resolver, cerrar, reabrir, editar) se permite en cualquier estado salvo Cerrada, para no dejar incidencias trabadas en una obra cancelada o finalizada.
- **H10. "Los suyos" para el cliente.** Son los reclamos que abrió cualquier persona del lado del cliente de esa obra, titular o contacto (`de_cliente`). Un "Reclamo del cliente" que carga la Arquitecta es interno hasta que lo haga visible.
- **H11. Comentarios.** Van con cada transición (asignar, resolver, cerrar y reabrir).
- Resolver exige comentario y es interno.
- La Arquitecta puede marcar como visible para el cliente el comentario de cerrar o de reabrir.
- No hay "comentar" sin cambiar de estado.
- **H12. Avisos.**
- Crítica y Alta: a la Arquitecta.
- Asignar y reabrir: al responsable.
- Resolver: a la Arquitecta, más `TAREA_DESBLOQUEADA` al contratista si había bloqueo.
- Cerrar un reclamo del cliente: al titular.
- Quien hizo la acción no recibe su propio aviso.
- El aviso de la 007 "tarea bloqueada" no sale cuando el bloqueo viene de una incidencia.
- **H13. Suspender en un paso.** El email de una Crítica lleva un enlace autenticado a la incidencia con el diálogo de suspensión listo (motivo prellenado). Se confirma con un clic y llama al endpoint de la 005. No hay tokens de acción sin sesión: el perfil usa 2FA.
- **H14. Panel de pendientes.** Hasta la 018 no hay un panel global: es la bandeja `/incidencias` (`GET /incidencias?pendientes=true`) más el contador del tablero de la Arquitecta.
- **H15. Adicional.** Un solo presupuesto por incidencia, idempotente:
- tipo OBRA en BORRADOR, del cliente de la obra, con `obraId`;
- objeto "Adicional: <descripción>" recortado a 300 caracteres y la dirección de la ficha;
- la Arquitecta lo completa en el editor de la 003.
- Se puede generar en cualquier estado de la incidencia, con la obra en un estado de apertura.
- **H16. Contactos externos.** Solo los vincula la Arquitecta, del cliente o de la obra. Los ven la Arquitecta, el responsable y quien abrió la incidencia; el cliente nunca.
- **H17. Migración CA-4.4.** Criticidad Media, quien bloqueó como "abierta por", la Arquitecta como responsable (la que bloqueó, o la primera activa) y la fecha original. No suma horas ni toca el cronograma.
- **H18. Fotos y Administración.** Administración ve las fotos solo de las incidencias que tiene asignadas: las necesita para resolver con foto. La galería "Fotos de obra" sigue sin acceso para ella (§11).
- **H19. Bandeja y páginas.** No hay pestaña nueva con contenido propio. La pestaña INCIDENCIAS de la carpeta enlaza a `/obras/[id]/incidencias` (como H17 de la 014). El cliente usa `/mi-obra/reclamos`.

## 9. Alternativas consideradas
- **Mantener el bloqueo manual junto con el de incidencia:** descartada. La regla 4 lo elimina.
- **Bloquear la tarea desde un consumidor de `incidencias.abierta` (asíncrono):** descartada. Si la tarea no está en curso, la incidencia quedaría creada con un bloqueo imposible, y la atomicidad se pierde. El puerto dentro de la misma transacción rechaza todo junto.
- **Que el puerto lo implemente `incidencias` y lo llame `tareas` (el `INCIDENCIAS_TAREA` actual):** descartada. La dirección de la dependencia es la contraria: la incidencia gobierna el bloqueo. El puerto nulo nunca se usó, y `bloqueos_tarea.incidencia_id` ya da el vínculo.
- **Un solo controlador con el recurso elegido en tiempo de ejecución:** descartada. El `PermisosGuard` exige un recurso por ruta, la restricción dura niega `incidencias-internas` al cliente y los esquemas OpenAPI difieren por perfil. Dos controladores son más claros.
- **Subir las fotos con `entidadId` = incidencia (crear antes una incidencia "borrador"):** descartada. Inventa un estado que no está en `estados.md`. El patrón de la 012 (entidad = obra, se referencia en el alta) ya está probado.
- **Reutilizar `fotos_tarea` para las fotos de incidencias:** descartada. Las fotos de tarea son evidencia de entrega con publicación al cliente (007), y una incidencia puede no tener tarea.
- **Token de un solo uso en el email para suspender sin sesión:** descartada. Es una acción crítica de un perfil con 2FA: un enlace autenticado con el diálogo listo cumple "un paso" sin abrir una superficie de ataque.
- **Panel de pendientes global ahora:** descartada. Es de la 018. La bandeja por módulo sigue el patrón de `materiales/pendientes` y `caja-chica/pendientes`.
- **Estado "Descartada" para reclamos infundados:** descartada. No está en la spec ni en `estados.md`; queda como hueco (§14).
- **Leer la tabla `incidencias` desde `obras` para el tablero:** descartada. Se usa el puerto `INCIDENCIAS_OBRA` (lección 013 T019).
- **Crear el adicional con `PresupuestosService` inyectado directo:** descartada. El puerto mantiene a `presupuestos` como dueño y lo fija el test de arquitectura.
- **Migrar los bloqueos manuales con un script de Node aparte:** descartada. El SQL dentro de la migración corre una vez, en orden y en los e2e de migración.

## 10. Riesgos y mitigaciones
- **Que el bloqueo trabe el alta o deje datos a medias** → todo en una transacción. Si `validarTransicion` falla, no queda incidencia ni fotos vinculadas, y el archivo tus queda sin usar y se puede reintentar. Hay un e2e con la tarea no en curso.
- **Deadlocks entre incidencias y tareas** → orden fijo obra → incidencia → tarea. Los flujos de tareas no tocan incidencias. Un e2e de concurrencia: resolver mientras se reasigna la tarea.
- **Doble aviso al bloquear** → `tareas-avisos.alBloquear` ignora eventos con `incidenciaId`, con unit y e2e.
- **Fuga al cliente de datos internos o de incidencias privadas** → proyección CLI con `strictObject`, recorrido profundo de claves y rutas separadas. La restricción dura de la matriz sigue negando `incidencias-internas`.
- **Que Administración vea fotos de obra fuera de lo necesario** → la descarga exige que la incidencia esté asignada a ella. Un e2e con una incidencia no asignada da 404.
- **La migración CA-4.4 sin Arquitecta activa** (bases de prueba) → `COALESCE` con quien bloqueó, porque el CHECK exige responsable. El e2e de migración cubre los dos casos.
- **Consumidores nuevos que traben los e2e** → cada tópico `incidencias.*` nace con su consumidor y su plantilla en la misma tarea (N-031). Los consumidores no lanzan errores de negocio: registran un `warn` y devuelven.
- **Impacto en tests existentes:**
- `test/e2e/tareas-respuesta.e2e-spec.ts:178-215` (bloquear y desbloquear manual): se reemplaza por "las rutas manuales dan 404".
- `test/e2e/tareas-bloqueo-reasignacion.e2e-spec.ts:35-160`: se reescribe abriendo una incidencia de bloqueo (apoyo `incidencias.ts`). Las aserciones de horas perdidas, sucesoras y reasignación se conservan.
- `src/modules/tareas/puertos/puertos.spec.ts:18`: se borra el caso de `IncidenciasTareaNulas`.
- `test/visibilidad/contactos.spec.ts:51-60`: Completo suma `reclamos-cliente/EDITAR`; el caso Solo lectura (`:42`) sigue.
- `src/modules/permisos/matriz-base.spec.ts:68`: no cambia (los niveles siguen).
- `test/e2e/openapi.e2e-spec.ts`: sale `/tareas/{id}/bloquear` y `/desbloquear`. Se suma un `it` con las etiquetas `incidencias` y `reclamos`, 403 y códigos (lección 011 T009). Se regenera `openapi.json`; `contrato.e2e-spec.ts` lo compara.
- `test/arquitectura/openapi-ids.spec.ts`: `IncidenciasObraController`, `IncidenciasController` y `ReclamosClienteController`.
- `test/arquitectura/serializadores.spec.ts`: bloque nuevo.
- E2e de obras que comparan el tablero (`obras-consultas*`): `incidenciasAbiertas` pasa de `null` a `0`.
- Tareas (consultas): `bloqueo` suma `incidenciaId`. Las comparaciones exactas se ajustan.
- Web:
  - `tests/unit/tareas.test.ts:26` (`EN_CURSO` → `["entregar"]`);
  - `tests/tareas.spec.ts` si usa "Avisar un bloqueo" o "Desbloquear";
  - `tests/obras.spec.ts` (pestaña INCIDENCIAS);
  - `tests/unit/perfiles.test.ts` (cabecera nueva);
  - `tests/accesibilidad.spec.ts` si recorre el portal.
- **Throttle en Playwright** → un solo flujo encadenado en `tests/incidencias.spec.ts`:
1. `tests/e2e/incidencia-db.mts` escribe la obra en curso con la tarea en curso del contratista y un titular con cuenta;
2. el contratista, en el celular, reporta un bloqueo con foto;
3. la Arquitecta lo ve en `/incidencias`, lo asigna al contratista y marca visible otra incidencia;
4. el contratista resuelve con foto y la tarea vuelve a En curso;
5. la Arquitecta cierra con un comentario visible;
6. el cliente, en el celular, hace un reclamo con foto y ve la incidencia visible sin responsable ni tarea;
7. la Arquitecta abre una Crítica y suspende desde `?suspender=1`.

Se espera la ventana del límite, se limpia `limite:*` en Redis y se restauran las credenciales de la Arquitecta de prueba (`AUTONOMIA.md`).
- **El servidor de desarrollo con código viejo después de exportar openapi** → comprobar 401 en una ruta nueva (N-074).

## 11. Excepciones a la constitución
- **II (acotada):** Administración ve las fotos de las incidencias que tiene asignadas, y solo esas. Lo exige la spec aprobada: Administración puede ser responsable (CA-3.1) y resolver exige foto (CA-3.2). La galería y la carpeta "Fotos de obra" siguen sin acceso para ella. Se registra en N-079 y en la nota de `permisos.md`.
- **VIII (parcial):** el tamaño máximo de foto va por variable de entorno, y el tope de 10 fotos por evento queda fijo en el código hasta la 020 (N-063, como las specs 007 a 014).
- **Regla 1 (de la spec, no de la constitución):** las incidencias migradas (CA-4.4) no tienen foto de apertura, como dice la spec.
- **Ninguna otra.** La migración es aditiva: tablas y enums nuevos, una FK sobre una columna que ya existía y una conversión de datos que solo inserta y enlaza. No hay cambios de permisos en la base.

## 12. Notas de implementación
- **T001–T003:**
  - El SQL de CA-4.4 usa `ACTIVA` (no `ACTIVO`) y una tabla temporal para compartir los uuid.
  - Se reutiliza `RESPONSABLE_INVALIDO`, que ya existía, con el texto del plan como detalle.
  - Hay índices extra en `incidencias.tarea_id` y `fotos_incidencia.evento_id`.
  - En el email de la Crítica, el enlace para suspender va como texto, porque `email()` admite un solo enlace.
  - `transicionIncidencia` recibe una lista de roles (la Arquitecta responsable es ARQ y RESP).
  - Hay un `dominio/visibilidad.ts` nuevo, con `alcanceLista`.
- **T004–T006 (contratos que fijan los e2e):**
  - Las transiciones responden 200 con la proyección del rol.
  - El alta es idempotente.
  - `fotos[].id` es el archivoId.
  - `fotoIds: []` da 422 `FOTO_REQUERIDA`.
  - La bandeja responde `{incidencias, enGestion?}`.
  - El adicional da 201 la primera vez y 200 después.
  - Para resolver, el rol se evalúa antes que el estado.
  - `incidencia-foto` se admite en cualquier estado salvo Cerrada; `reclamo-foto` no, con la obra cancelada o finalizada (corrige el §7).
  - **T008 adaptó** `tareas-bloqueo-reasignacion` (71–158) y `tareas-respuesta` (178–230).
- **T007 y T008:**
  - Las transiciones leen la obra sin FOR SHARE (evita un deadlock con el recálculo del cronograma); el alta lo mantiene.
  - Los contactos externos se adelantaron a T007.
  - El consumidor `incidencias-avisos` nace vacío en T008.
  - `INCIDENCIAS_OBRA` está en `obras/puertos`.
  - Reabrir limpia `resueltaEn` y `cerradaEn`.
  - Hay un tope de 20 fotos sin usar por usuario, obra y entidad.
  - Se borraron las rutas `bloquear` y `desbloquear` de tareas.
- **T009 y T010:**
  - El aviso de reclamo cerrado respeta la preferencia `AVANCES_OBRA` del titular.
  - El adicional no sube la `version` de la incidencia; la dirección sale de la ficha, o del presupuesto de origen si no hay ficha.
  - El consumidor de avisos no reintenta un email fallido (solo deja un warn), como en las specs anteriores.
  - El test de independencia admite, como excepciones explícitas, `obras/acceso`, `obras.module` y `tareas-puertos.module`.
  - `openapi.json` regenerado.
  - E2e del área: 297/297.
- **T011–T013 (web):**
  - El contratista reporta desde los estados ACEPTADA, EN_CURSO, BLOQUEADA, EN_REVISION y CON_CORRECCIONES; el bloqueo solo con la tarea EN_CURSO.
  - Las asignadas al contratista se resuelven desde la bandeja.
  - `mensajeIncidencia()` reescribe los códigos que ya existían.
  - Las fotos reutilizan `subirArchivoMateriales`.
  - Tests unit: 437.
- **Verificación (R8):** en la migración, si quien bloqueó era una Arquitecta que ya no está activa, igual queda como responsable; sin Arquitecta activa, queda quien bloqueó. Se acepta: no hay datos de producción y la Arquitecta puede reasignar.
- **Verificación (R6):** si la Arquitecta abre un bloqueo sobre la tarea de un contratista, el contratista no recibe aviso. Queda para una enmienda.
- **T016:**
  - El contratista accede a una incidencia por su rol en ella, sin alcance de obra.
  - El detalle de la tarea trae `bloqueo.incidenciaVisible`.
  - Con la obra Finalizada o En garantía, resolver cierra el bloqueo sin mover la tarea, que queda Bloqueada (queda para enmienda).
  - Un PATCH sin cambios no escribe.
- **T014:** Playwright `incidencias.spec.ts` pasó 2/2 seguidas: bloqueo → asignación → resolución con foto (la tarea vuelve a En curso) → visible y cierre → reclamo del cliente con la vista reducida. Los datos se arman con `tests/e2e/tarea-db.mts`.
## 13. Decisiones propuestas para `DECISIONES.md`
- **N-076** Spec 015, modo automático del 28/12: plan aprobado por delegación con H1–H19 (§8). Las más discutibles:
- H2: Administración no abre;
- H5: el bloqueo es inmediato al abrir;
- H7: reabrir un bloqueo exige la tarea en curso;
- H9: la gestión sigue con la obra cancelada;
- H13: suspender en un paso = enlace autenticado;
- H18: Administración ve las fotos de sus incidencias.

Impacto medio; urgencia baja.
- **N-077** Fin del bloqueo manual (regla 4):
- se borran `POST /tareas/{id}/bloquear` y `/desbloquear`;
- la incidencia bloquea y desbloquea con el puerto `BLOQUEO_TAREAS` de tareas, en su misma transacción, y reutiliza `bloqueos_tarea` (con FK a `incidencias`), los eventos `tareas.bloqueada` y `tareas.desbloqueada` y el barrido de horas perdidas;
- se borra el puerto nulo `INCIDENCIAS_TAREA`;
- los bloqueos manuales abiertos se convierten en incidencias En gestión por SQL en la migración (CA-4.4).

Impacto medio.
- **N-078** Permisos de la 015 sin migración:
- el estudio y el contratista usan `incidencias-internas`, y el cliente `reclamos-cliente`, con rutas y controladores propios;
- el contacto Completo suma `reclamos-cliente/EDITAR` en `contacto.ts`;
- Administración no abre incidencias.

Impacto bajo.
- **N-079** Fotos de incidencias:
- tus `incidencia-foto` y `reclamo-foto` con `entidadId` = obra, id del cliente y sin EXIF; se referencian en el alta o en la resolución (de 1 a 10);
- Administración ve solo las fotos de las incidencias asignadas (excepción acotada a la Constitución II).

Impacto bajo.
- **N-080** Resolver desbloquea solo si el bloqueo de esa incidencia sigue abierto (no falla si la tarea se reasignó o se canceló). Reabrir un bloqueo exige la tarea En curso y la obra En curso; si no, 409. Impacto bajo.
- **N-081** Avisos de la 015 (hasta la 018, por email):
- Crítica y Alta a la Arquitecta; la Crítica con enlace autenticado para suspender en un paso;
- asignar y reabrir, al responsable; resolver, a la Arquitecta; cerrar un reclamo del cliente, al titular;
- Media y Baja, solo en la bandeja `/incidencias` y en el contador del tablero;
- el aviso de la 007 "tarea bloqueada" no sale para bloqueos por incidencia.

Impacto bajo.
- **N-082** Adicional desde una incidencia (CA-5.1): un presupuesto OBRA en BORRADOR por incidencia, idempotente, con `obraId`, objeto prellenado y la dirección de la ficha, creado por el puerto `ADICIONAL_INCIDENCIA` de presupuestos. Impacto bajo.
- **N-083** Parámetros de la 015 hasta la 020: `INCIDENCIAS_FOTO_MAX_BYTES` por variable de entorno y 10 fotos por evento en el código. Impacto bajo.

## 14. Huecos de la spec y de la base a corregir
**En la spec** (anotar en "Decisiones del plan" y en el historial):
1. Recurso de permisos por perfil y contacto Completo → H1.
2. Si Administración abre incidencias → H2.
3. Cómo y cuándo se suben las fotos → H3.
4. Tarea vinculada para cada perfil y tipo → H4.
5. Cuándo se bloquea la tarea y con qué guardas → H5.
6. Resolver cuando la tarea ya no está bloqueada → H6; reabrir cuando la tarea avanzó → H7.
7. Reasignar el responsable y quién resuelve → H8.
8. Gestión con la obra cancelada, finalizada o en garantía → H9.
9. Qué son "los reclamos que abrió" el cliente → H10.
10. Comentarios internos y visibles → H11.
11. Destinatarios de los avisos → H12; el enlace para suspender → H13; el panel de pendientes → H14.
12. Detalle del adicional → H15; contactos externos → H16; detalles de la migración → H17.
13. **Sin resolver, fuera del plan:**
  - no hay forma de **descartar** un reclamo infundado ni una incidencia duplicada sin pasar por resolver con foto (falta un estado o una transición "Descartada" en `estados.md`);
  - no hay comentarios sin cambio de estado (hilo de la incidencia): puede llegar con el chat (016);
  - hoy no hay franja de silencio: "incluso fuera de horario" (CA-2.1) se cumple solo. Cuando la 018 sume horarios, `INCIDENCIAS_CRITICAS` tiene que saltarlos;
  - el presupuesto adicional no muestra en su vista desde qué incidencia salió (solo la incidencia enlaza al presupuesto);
  - los reclamos en garantía (`en_garantia`) y su circuito son de la 019;
  - si se rechaza o se anula el adicional, no se puede generar otro desde la misma incidencia.

  Quedan para una enmienda de la spec.

**En `.sdd/base/estados.md`:**
- **Tarea:** reemplazar `EnCurso --> Bloqueada: incidencia de bloqueo (o bloqueo manual hasta la 015)` por `EnCurso --> Bloqueada: incidencia Bloqueo de tarea (spec 015)`, y `Bloqueada --> EnCurso: incidencia resuelta (o la Arquitecta desbloquea hasta la 015)` por `Bloqueada --> EnCurso: la incidencia de bloqueo queda Resuelta`. En las guardas, reemplazar la línea de `→ Bloqueada` por: "`→ Bloqueada`: solo desde `EnCurso`, con la obra `EnCurso`, al abrir o reabrir una incidencia `Bloqueo de tarea`. `Bloqueada → EnCurso` cuando esa incidencia queda `Resuelta`. No hay bloqueo ni desbloqueo manual (015 regla 4). Reasignar o cancelar la tarea cierra el bloqueo; la incidencia sigue su curso."
- **Incidencia (spec 015):** reemplazar por: "Nace `Abierta` (con foto, salvo las migradas de bloqueos manuales). `Abierta` → `En gestión` (Arquitecta asigna responsable: contratista con tareas en la obra, Administración o ella misma). `En gestión` → `En gestión` (Arquitecta reasigna). `En gestión` → `Resuelta` (el responsable, con foto y comentario). `Resuelta` → `Cerrada` (Arquitecta). `Resuelta` o `Cerrada` → `En gestión` (Arquitecta reabre, con motivo; conserva el responsable). Se abre solo con la obra `Pendiente de inicio`, `En curso` o `Suspendida`; se gestiona en cualquier estado salvo `Cerrada`. En un `Bloqueo de tarea`, abrir bloquea la tarea (en curso), `Resuelta` la desbloquea y reabrir la vuelve a bloquear (exige la tarea y la obra en curso)."

**En `.sdd/base/permisos.md`:**
- Fila "Tareas": reemplazar "EDITAR parcial para aceptar, rechazar, iniciar y bloquear (spec 007)" por "EDITAR parcial para aceptar, rechazar e iniciar (spec 007); el bloqueo es por incidencia (spec 015)".
- Fila "Incidencias internas", nota: "Arq abre de cualquier tipo, asigna, cierra, reabre, ajusta la criticidad, decide la visibilidad y genera el adicional. Cont abre sobre su tarea (bloqueo, problema técnico, seguridad) y ve y resuelve las que abrió o tiene asignadas. Adm no abre: ve y resuelve las asignadas, con sus fotos (N-079). Cli no accede a este recurso (restricción dura): ve las visibles por Reclamos del cliente, con la vista reducida (spec 015)." La celda Cli pasa de P a —, para que coincida con la restricción dura de la matriz. Hay que revisar que `matriz-base.spec.ts` siga coincidiendo, o dejar P con la nota "solo por Reclamos del cliente" si el test compara niveles antes de aplicar las restricciones.
- Fila "Reclamos del cliente", nota: "Cli (y el contacto Completo) abre reclamos durante la obra (criticidad Media) y ve los de su lado y las incidencias visibles, solo con tipo, descripción, fotos, estado, fechas y los comentarios que la Arq marcó visibles. El contacto Solo lectura solo mira. Adm y Cont: los asignados (spec 015)."
- §2, fila "Fotos de obra": aclarar "Adm: solo las fotos de las incidencias que tiene asignadas (spec 015)".

**En `.sdd/base/glosario.md`** (opcional):
- "**Bloqueo de tarea:** incidencia que frena una tarea en curso y mueve el cronograma hasta que se resuelve (spec 015); no hay bloqueo manual."
- "**Incidencia visible:** incidencia interna que la Arquitecta habilitó para el cliente, que la ve con la vista reducida."

**En `DECISIONES.md`:** N-076 a N-083 (§13). Además, marcar que la parte de D-026 "crear adicionales desde una incidencia (015)" queda resuelta con N-082.
