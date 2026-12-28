# Plan técnico 014: Encargos a terceros

- **Estado:** Aprobado (delegado, modo automático 28/12/2026; ver `AUTONOMIA.md`)
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-28

## 1. Enfoque general
Hasta que se valida el anticipo, el encargo es **un presupuesto de tipo ENCARGO de la 003** (regla 1, Constitución I). Ese presupuesto ya tiene:
- moneda ARS o USD;
- partidas con costo y precio, aceptación por partida y vigencia propia;
- plan propio con cuotas `AL_ACEPTAR`, `FECHA`, `HITO_EVENTO`, `RELATIVO`, etc.

El plan suma lo que falta y lo enchufa a lo existente con dos módulos nuevos y cambios chicos en cuatro módulos.

**Módulos nuevos:**
- **`proveedores`** (RF-6):
  - lista del estudio con nombre, CUIT, teléfono, email, contacto externo opcional (002) y estado;
  - es independiente y reutilizable: los demás lo usan por el puerto `PROVEEDORES`, y un test de arquitectura lo fija (lección 013 T019);
  - la 009 sigue con proveedor en texto libre (CA-6.3): `materiales` no cambia.
- **`encargos`** (RF-1 a RF-5):
  - la entidad `Encargo` nace **cuando se valida el anticipo**, por consumidores del outbox:
    - principal: `obra.creada`, si el presupuesto de la obra es ENCARGO;
    - adicional: `cobros.adicional-validado`, el primer consumidor de este tópico (N-021 H5);
  - al nacer copia proveedor, moneda, título y plazo, y calcula la **fecha estimada de entrega** (regla 4: días corridos desde la acreditación, o fecha fija);
  - después gestiona:
    - la entrega: reprogramar y recibir;
    - las tareas de instalación;
    - los documentos (planos y especificaciones);
    - los **pagos al proveedor**;
    - el **margen real por moneda**, solo para la Arquitecta.

**Lo que se reutiliza sin código nuevo:**
- aceptación por partida y plan sobre lo aceptado (003 RF-15 y RF-19, CA-2.1);
- hitos de evento que habilitan cuotas (`POST /cuotas/{id}/hito-cumplido`, 004 CA-6.2; CA-3.1);
- cobro de cuotas en USD con comprobante, validación y recibo `REC`;
- saldo por moneda del portal (`GET /estado-de-cuenta`). CA-2.3 además lo muestra dentro del encargo.

**Cambios chicos en módulos existentes:**
- **`presupuestos`:**
  - `presupuestos.proveedor_id` (nullable, solo ENCARGO), que se copia en versiones, regeneraciones y duplicados;
  - la variable `fecha_entrega` (plazo fijo), junto a la `dias_entrega` que ya existe (plazo relativo);
  - el **plano de referencia de cada partida** por tus, en la columna `plano_key`, que ya existe (CA-4.1, D-026).
- **`cronograma`:**
  - puerto `ENTREGAS_ENCARGO`, con el mismo patrón que `ENTREGAS_TAREA` de la 009. El motor toma como primer día posible de cada tarea de instalación el máximo entre la entrega de materiales y el día siguiente a la entrega del encargo (CA-3.3);
  - el Gantt, la línea de tiempo del cliente y la semana de la Arquitecta muestran el hito de entrega (CA-2.2, CA-3.2, CA-3.3);
  - los eventos `encargos.*` recalculan con el consumidor `cronograma` y avisan por `tareas-movidas` y `fin-cambiado`, como la 009 (CA-3.4).
- **`cobros`:** puerto de solo lectura `CUOTAS_PRESUPUESTO` (cuotas, cobrado por moneda y fecha de acreditación del anticipo), así `encargos` no lee tablas de la 004.
- **`google-calendar`:** consumidores de la entrega del encargo, como las entregas de la 009 y las visitas de la 013.

**Patrones que se copian de la 010 a la 013:**
- altas idempotentes con el id del cliente (`common/idempotencia.ts`);
- montos `numeric(14,2)` como texto, con `presupuestos/dominio/decimal.ts`;
- `FOR SHARE` de la obra y `FOR UPDATE` + `version` en las transiciones;
- archivos tus con `idDelCliente` y `sinMetadatos`;
- outbox con su consumidor desde el primer evento (N-031);
- proyecciones por rol con `strictObject`, nunca objetos de Prisma;
- clases de controlador con nombre único (N-056).

**En la web:**
- `/proveedores` (Arquitecta y Administración);
- proveedor, plazo y plano de partida en el editor del presupuesto;
- `/obras/[id]/encargos` (Arquitecta y Administración; Diseñador en lectura);
- `/mi-obra/encargos` (cliente, mobile-first);
- el hito en el Gantt, en el cronograma del portal y en la semana;
- "Planos del encargo" en la tarea del contratista.

## 2. Contexto técnico
- **Lenguaje / versión:** TypeScript; NestJS 11 ESM + Prisma 7 (adapter-pg) en el backend; Next.js 16 + React 19 en la web.
- **Dependencias principales:**
  - zod, `@nestjs/outbox` (global), tus y sharp vía `archivos/imagenes.ts` (`sinMetadatos`);
  - `RegistroEntidadesArchivo` (`archivos/registro.ts`), `carpetaDeCliente` (`archivos/archivos.service.ts:21`) y `ArchivoInvalido422` (`common/errores/archivo-invalido-422.ts`);
  - `AccesoObras` (`obras/acceso.ts:29`), `NOTIFICADOR` y `RELOJ`;
  - `presupuestos/dominio/decimal.ts` y `hoyEnArgentina` (`cobros/disparadores/fechas.ts`);
  - `sumarDias` (`cronograma/motor/calendario.ts`) y `CambiosCronograma.recalcular` (`cronograma/cambios/cambios.service.ts`).

  **Ninguna nueva.**
- **Almacenamiento:**
  - PostgreSQL: una migración aditiva `20261228080000_encargos_terceros` (§5): tablas y enums nuevos, una columna nullable en `presupuestos` y un `UPDATE` de permisos;
  - archivos por `AlmacenamientoPort`, todos en la carpeta del cliente (`cliente-<clienteId>`, carpeta "Encargos a terceros" de `permisos.md` §2; las subcarpetas llegan con la 017): planos de partida, documentos y comprobantes de pagos al proveedor.
- **Testing:**
  - Vitest: unit al lado del código, más `test/arquitectura/serializadores.spec.ts`, `openapi-ids.spec.ts` y uno nuevo, `encargos-proveedores-independiente.spec.ts`;
  - e2e con Testcontainers (`crearAppDePrueba`, apoyo nuevo `test/e2e/apoyo/encargos.ts`);
  - Playwright en la web (proyecto `movil`, Pixel 7), con la obra del encargo escrita en la base (script nuevo `tests/e2e/encargo-db.mts`, derivado de `obra-db.mts`).
- **Código existente afectado:**
  - `prisma/schema.prisma`:
    - modelos y enums nuevos;
    - `Presupuesto` (`:727`) gana `proveedorId` y su relación;
    - relaciones inversas en `Obra` (`:1150`, junto a `selecciones`), `Usuario` (`:86`), `Archivo` (`:529-567`, bloque "Spec 014"), `Tarea` (`:1403`) y `ContactoExterno` (`:433`).
  - `prisma/migrations/20261228080000_encargos_terceros/migration.sql`: nueva.
  - `src/modules/permisos/matriz-base.ts:170-174`: `parcial: { ADMINISTRACION: ['EDITAR'] }` en `encargos-terceros`, con comentario (N-070).
  - `src/app.module.ts:68-69`: importa `ProveedoresModule` y `EncargosModule`.
  - `src/modules/presupuestos/`:
    - `esquemas.ts:20-34`: `proveedorId` opcional, solo con `tipo = 'ENCARGO'`;
    - `esquemas.ts:44-60`: `proveedorId` nullable en la edición, más `variables.fecha_entrega` (fecha ISO nullable), excluyente con `dias_entrega`;
    - `presupuestos.service.ts:~170-180` (alta y duplicado) y `:246-260` (edición, con `PROVEEDORES.exigirActivo`);
    - `versiones/versiones.service.ts:~52` y `:~105` (copia `proveedorId`);
    - `vistas/arquitecta.ts:172` (`proveedor{id, nombre}` y `plano` por partida);
    - `vistas/cliente.ts:55` (`plano` por partida, sin proveedor);
    - `contenido.service.ts:65` (`partidaPublica` + `plano`);
    - registro tus nuevo `presupuestos/archivos/registro.ts` (`partida-plano`);
    - rutas `GET` y `DELETE …/partidas/{partidaId}/plano`;
    - `presupuestos.module.ts`: importa `ProveedoresPuertosModule`.
  - `src/modules/publico/presupuestos/`: `GET /publico/presupuestos/{token}/partidas/{partidaId}/plano` y `plano` en la vista pública de la partida.
  - `src/modules/cronograma/`:
    - `puertos/puertos.ts`: `ENTREGAS_ENCARGO`, tipos y nulo;
    - `cambios/estado.ts:50-115`: toma el máximo con `entregas.fechaEntrega`;
    - `vistas/gantt.ts:~190` (`entregasEncargo`);
    - `vistas/perfiles.service.ts:37-108` (`entregasEncargo` en la línea de tiempo, salvo para el Diseñador) y `:112-160` (`entregasEncargo` en la semana);
    - `cambios/recalculos.ts:56` (consumidor de `EVENTOS_ENCARGO_QUE_RECALCULAN`);
    - `cambios/cambios.service.ts:44-53` (`MOTIVOS_CLIENTE.ENCARGO`);
    - `respuestas.ts` (esquemas);
    - `cronograma.module.ts:35-40` (importa `EncargosPuertosModule`).
  - `src/modules/cobros/`: `puertos/cuotas-presupuesto.ts` (interfaz), `puertos/cuotas-presupuesto.real.ts` y `cobros-puertos.module.ts`, nuevos. Solo dependen de Prisma.
  - `src/modules/google-calendar/google-calendar.service.ts`:
    - consumidores `encargos.activado`, `entrega-reprogramada` y `entrega-recibida` (después de `:536`), con el esquema de `:436-480`;
    - `alConectar` (`:371`) también publica las entregas de encargo futuras.
  - Registros comunes:
    - `src/modules/auditoria/auditoria.service.ts:150`: bloque "Spec 014";
    - `src/common/errores/codigos.ts:374`: bloque "Spec 014";
    - `src/common/puertos.ts:120` (`TipoMensaje`) y `src/modules/notificaciones-basicas/plantillas.ts:1031`: plantillas;
    - `src/config/entorno.ts:226`: una variable.
  - Tests de arquitectura y contrato:
    - `test/arquitectura/serializadores.spec.ts`: dos bloques;
    - `test/e2e/openapi.e2e-spec.ts:248-266`: exclusiones e `it` de la 014;
    - `openapi.json`.
  - Web:
    - `app/(estudio)/presupuestos/[id]/datos-generales.tsx` y `partidas.tsx`;
    - `app/(estudio)/obras/[id]/carpeta.tsx` (enlace);
    - `app/(estudio)/obras/[id]/cronograma/gantt.tsx` y `app/(estudio)/mi-obra/cronograma/*` (hito);
    - `app/(estudio)/cronograma/semana/*` (entregas de encargo);
    - `app/(estudio)/mis-tareas/[id]` (planos);
    - `app/(estudio)/mi-obra/mi-obra.tsx`;
    - `components/cabecera.tsx:20-41` ("Proveedores" y, en el portal, "Encargos");
    - `lib/subidas.ts`, `lib/perfiles.ts`, `lib/api/schema.d.ts`, `lib/api/tipos.ts`.
  - **Sin cambios:**
    - `materiales` (CA-6.3);
    - `cobros/*`, salvo el puerto nuevo: cuotas, hitos, comprobantes y recibos se usan tal cual;
    - `obras/creacion`;
    - `tareas`;
    - el catálogo de trabajos;
    - `gastos-cliente`;
    - `terminaciones` y `catalogo-estudio`.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|---|---|---|
| I. El flujo arranca con el pago | Sí | El `Encargo` nace recién al validarse el anticipo: con `obra.creada` (principal) o `cobros.adicional-validado` (adicional). Antes solo existe el presupuesto. |
| II. Visibilidad en el backend | Sí | Cada perfil recibe una proyección armada en el backend (§6.8): <br>- **Arquitecta:** todo, también costo, margen presupuestado y margen real por moneda; <br>- **Administración:** proveedor, precio, plan, cobrado y pagos al proveedor, **sin** costo ni margen (CA-1.2, CA-5.1); <br>- **cliente:** partidas aceptadas con precio, plan, pagado, saldo, fecha de entrega y documentos; sin proveedor, costo, margen ni pagos al proveedor; <br>- **Diseñador** de la obra: partidas sin montos y documentos; <br>- **Contratista:** solo los planos de los encargos en cuya instalación tiene una tarea asignada; <br>- **Sis:** 403. <br>Una obra ajena da 404. Las respuestas traen `puedo{…}`. |
| III. La arquitecta aprueba | Sí | La Arquitecta arma el presupuesto, elige el proveedor, sube planos, vincula la instalación y es la única que ve el margen. Administración opera lo suyo (pagos al proveedor, hitos, entrega), con registro de usuario y fecha. |
| IV. Trazabilidad | Sí | Los pagos al proveedor no se borran: se anulan con motivo. Los documentos son inmutables y se versionan por reemplazo. Cada transición y cada reprogramación de la entrega queda en `cambios_encargo`, con fecha anterior y nueva y motivo. Hay auditoría de proveedores (alta, edición, inactivación), activación, entrega, instalaciones, documentos y pagos. El proveedor usado no se borra (CA-6.2). Máquinas explícitas en `estados.md` (§14). |
| V. API primero | Sí | Todo en OpenAPI, también descargas y planos públicos. Etiquetas `encargos` y `proveedores`. |
| VI. Mobile-first e ids del cliente | Sí | Altas idempotentes con uuid del cliente: proveedor, documento y pago al proveedor. Todas las tablas tienen `updated_at`. `/mi-obra/encargos` se diseña primero para celular. |
| VII. Contexto argentino | Sí | USD admitido en encargos (Constitución VII). Saldos y márgenes por moneda, sin conversión. CUIT de 11 dígitos. Decimal exacto. Día de Argentina. Plazos en días corridos (regla 4). |
| VIII. Configurable | No (parcial) | El tamaño máximo de archivo va por variable de entorno hasta la 020 (como N-063). El plazo y el proveedor quedan en el presupuesto: una versión enviada no cambia. Al activarse, el encargo **copia** el plazo y el proveedor, y editar el proveedor después no altera lo enviado. |
| IX. Almacenamiento intercambiable | Sí | Todo por `AlmacenamientoPort` vía tus. La carpeta la declara la entidad. |
| X. Simple e identidad | Sí | Una acción principal por pantalla: <br>- Administración: "Registrar pago al proveedor"; <br>- Arquitecta: "Subir plano"; <br>- cliente: solo lectura, con "Pagar" que lleva a Mis pagos. <br>Sin pestaña nueva en la carpeta (H17). Lenguaje llano ("Llega el 15/3"). Bordes de 1px, sin radio. Áreas de 44 px. |
| XI. Calidad | Sí | Tests de tabla para la máquina del encargo y del pago, la fecha estimada (fijo y relativo, bordes de mes y de año), la restricción de instalación, el margen presupuestado y el real por moneda. Un e2e por RF, más visibilidad con recorrido profundo de claves, concurrencia y migración de permisos. Playwright en celular. Nada fuera del MVP. |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
  ARQ[Arquitecta] -- presupuesto ENCARGO + proveedorId + plazo + plano de partida --> PRE[presupuestos 003]
  PRE -- PROVEEDORES.exigirActivo --> PVP[ProveedoresPuertosModule]
  ARQ & ADM[Administración] -- CRUD --> PV[proveedores]
  CLI[Cliente] -- acepta partidas / paga anticipo --> COB[cobros 004]
  COB -- cobros.adicional-validado --> EN[encargos]
  OB[obras 005] -- obra.creada --> EN
  EN -- CUOTAS_PRESUPUESTO --> CBP[CobrosPuertosModule]
  EN -- PROVEEDORES --> PVP
  ADM -- hito-cumplido sin cambios --> COB
  ADM -- pagos al proveedor / reprogramar / recibir --> EN
  ARQ -- documentos tus / instalaciones / proveedor --> EN
  EN -- outbox encargos.* --> CR[cronograma: recalcula]
  CR -- ENTREGAS_ENCARGO --> ENP[EncargosPuertosModule]
  EN -- outbox --> AV[encargos-avisos: email]
  EN -- outbox --> GC[google-calendar]
  CR -- tareas-movidas / fin-cambiado --> AVC[avisos 006 y 007]
```

**`src/modules/proveedores/`** (independiente; no importa de `encargos` ni de `presupuestos`)
- `dominio/cuit.ts`: `normalizarCuit` (11 dígitos, sin guiones) y `cuitValido` (dígito verificador módulo 11). Tests de tabla.
- `proveedores.controller.ts` (clase **`ProveedoresEstudioController`**, nombre único) y `proveedores.service.ts`:
  - lista, alta idempotente, edición con versión, inactivar o activar y borrar;
  - borrar solo si nunca se usó: sin presupuestos ni encargos que lo referencien. Si no, 409 `PROVEEDOR_EN_USO`.
- `acceso.ts`: `exigirEstudio(u)`, solo ARQUITECTA o ADMINISTRACION.
- `vistas.ts`, `respuestas.ts`, `esquemas.ts`.
- **`puertos/proveedores.ts`** (interfaz), **`puertos/proveedores.real.ts`** y **`puertos/proveedores-puertos.module.ts`**. Este último solo depende de Prisma, como `CatalogoEstudioPuertosModule`.
- `proveedores.module.ts`.

**`src/modules/encargos/`**
- `dominio/` (funciones puras, tests de tabla):
  - **`plazo.ts`:** `fechaEstimada({plazoDias, plazoFecha}, fechaAcreditacion)` devuelve `Dia | null`:
    - plazo fijo: devuelve `plazoFecha`;
    - plazo relativo: `sumarDias(acreditación, plazoDias)`, en días corridos (regla 4);
    - sin plazo: `null`.
  - **`restriccion.ts`:** `primerDiaInstalacion(tareas, encargos)` devuelve `Map<tareaId, Dia>`:
    - fecha vigente: el día de recepción si está ENTREGADO; si no, `fecha_entrega`;
    - primer día: `sumarDias(vigente, 1)`; el motor salta al siguiente día de obra;
    - solo tareas no empezadas (PLANIFICADA, ASIGNADA, ACEPTADA, RECHAZADA, como `materiales/dominio/restriccion.ts:36`; la lista se copia, no se importa);
    - si una tarea está en dos encargos, gana el máximo.
  - **`margen.ts`:**
    - `margenPresupuestado(partidasAceptadas)` devuelve `{moneda, precio, costo, margen, porcentaje}`;
    - `margenReal(cobradoPorMoneda, pagosVigentes)` devuelve `[{moneda, cobrado, pagado, margen}]`, ordenado por moneda, con las dos monedas si aparecen.
  - **`estados.ts`:**
    - encargo: `RECIBIR` (ARQ o ADM, desde EN_FABRICACION, con la obra no CANCELADA) y `REPROGRAMAR` (desde EN_FABRICACION; queda en EN_FABRICACION);
    - pago al proveedor: `ANULAR` (ADM, desde REGISTRADO, con motivo).
- **`acceso.ts`:**
  - `encargoConObra(u, encargoId)`: `AccesoObras.obra`, así una obra ajena da 404;
  - `rol(u, encargo)`: `'ARQ' | 'ADM' | 'DIS' | 'CLI' | 'CONT' | null`;
  - `exigirArquitecta`, `exigirAdministracion`, `exigirOperador` (ARQ o ADM);
  - `esInstaladorDe(u, encargo)`.
- **`instalaciones.ts`:** `tareasDeInstalacion(tx, encargo)` devuelve las tareas con `partida_id` entre las partidas del presupuesto del encargo (las genera la 006 en el principal) más las de `encargo_instalaciones`.
- **`transiciones.ts`:**
  - `bloquearObraCompartida` (`FOR SHARE`);
  - `bloquearEncargo` y `bloquearPago` (`FOR UPDATE` + `version`);
  - `registrarCambio(tx, encargoId, …)`.
- **`activacion/activacion.service.ts`** (consumidor **`encargos`**, más detalle en §6.4):
  - `@OnOutboxMessage(EVENTOS_OBRAS.creada)` y `@OnOutboxMessage(EVENTOS_COBROS.adicionalValidado)`;
  - idempotente por `presupuesto_id` UNIQUE;
  - si el presupuesto no es ENCARGO o la obra no es del mismo cliente, lo registra en el log y devuelve sin error (no traba la clave `obra-<id>` ni manda a `dead_letters`).
- `encargos/`:
  - `encargos-obra.controller.ts` (`EncargosObraController`): lista por obra;
  - `encargos.controller.ts` (`EncargosTercerosController`): detalle, proveedor, entrega, recibir e instalaciones;
  - `encargos.service.ts`.
- `documentos/`:
  - `documentos-encargo.controller.ts` (`DocumentosEncargoController`): alta, lista y descarga;
  - `planos-tarea.controller.ts` (`PlanosEncargoTareaController`): `GET /tareas/{id}/planos-encargo`;
  - `documentos.service.ts`.
- `pagos/`: `pagos-proveedor.controller.ts` (`PagosProveedorEncargoController`) y `pagos.service.ts`.
- `archivos/registro.ts` (§6.2): `encargo-documento`, `encargo-pago-proveedor`, `exigirArchivoDocumento` y `exigirComprobantePago`.
- `vistas.ts`, `respuestas.ts`, `esquemas.ts` y `eventos.ts`.
- `avisos/avisos.service.ts` (consumidor `encargos-avisos`).
- `parametros.ts` (`ParametrosEncargos`, bytes por archivo).
- **`puertos/entregas-encargo.real.ts`:** implementa `EntregasEncargoPort` del cronograma.
- **`puertos/encargos-puertos.module.ts`** (`EncargosPuertosModule`): provee `ENTREGAS_ENCARGO`. Solo depende de Prisma, así lo importa `CronogramaModule` sin ciclos (como `MaterialesPuertosModule`).
- **`encargos.module.ts`:** importa `ProveedoresPuertosModule`, `CobrosPuertosModule`, `ObrasModule` y `ArchivosModule`.

**`src/modules/cobros/`**
- `puertos/cuotas-presupuesto.ts`, `.real.ts` y `cobros-puertos.module.ts` (§6.6).
- Solo lectura; no cambia flujos.

**`src/modules/presupuestos/`**
- `archivos/registro.ts`: `partida-plano` (§6.2).
- Cambios de esquema, copia y vistas (§2).

**`src/modules/cronograma/`**
- puerto, lector, vistas y recálculo (§2, §6.7).

## 5. Modelo de datos
Una migración `20261228080000_encargos_terceros`, aditiva:
- tablas y enums nuevos;
- FK `RESTRICT`, CHECK en SQL, `created_at` y `updated_at`;
- ids que aceptan el uuid del cliente.

Hay un solo cambio sobre una tabla existente, una columna nullable:

```sql
ALTER TABLE "presupuestos" ADD COLUMN "proveedor_id" uuid
  REFERENCES "proveedores"("id") ON DELETE RESTRICT;
ALTER TABLE "presupuestos" ADD CONSTRAINT "presupuestos_proveedor_encargo"
  CHECK ("proveedor_id" IS NULL OR "tipo" = 'ENCARGO');
CREATE INDEX "presupuestos_proveedor_id_idx" ON "presupuestos"("proveedor_id");
```

Al final va la migración de datos de permisos, con el patrón de `20261228070000_terminaciones_catalogo`:

```sql
-- Spec 014 (N-070): Administración registra pagos al proveedor y la entrega (EDITAR parcial); respeta lo que Sis editó.
UPDATE "permisos" SET "permitido" = true, "updated_at" = now()
  WHERE "recurso" = 'encargos-terceros' AND "accion" = 'EDITAR'
    AND "perfil" = 'ADMINISTRACION' AND "editable" = true;
```

**Enums:**
- `estado_proveedor` (ACTIVO, INACTIVO);
- `estado_encargo` (EN_FABRICACION, ENTREGADO);
- `tipo_documento_encargo` (PLANO, ESPECIFICACION);
- `estado_pago_proveedor` (REGISTRADO, ANULADO).

Se reutilizan `Moneda` y `MedioPago`.

| Tabla (modelo) | Campos clave | Notas |
|---|---|---|
| `proveedores` (`Proveedor`) | `nombre varchar(200)`, `cuit char(11)?`, `telefono varchar(40)?`, `email citext?`, `contacto_externo_id?` FK `contactos_externos`, `notas varchar(1000)?`, `estado` DEFAULT ACTIVO, `creado_por`, `version` | CA-6.1 y CA-6.2. Índice único parcial `(cuit) WHERE cuit IS NOT NULL`. Índices `(estado)` y `lower(nombre)`. |
| `encargos` (`Encargo`) | `obra_id` FK, `presupuesto_id` UNIQUE FK, `es_adicional bool`, `proveedor_id?` FK, `moneda`, `titulo varchar(300)` (copia de `objeto`), `plazo_dias int? CHECK 1..3650`, `plazo_fecha date?`, `fecha_anticipo date`, `fecha_estimada date?`, `fecha_entrega date?`, `franja_desde varchar(5)?`, `franja_hasta varchar(5)?`, `estado` DEFAULT EN_FABRICACION, `entregado_en timestamptz?`, `entregado_dia date?`, `recibido_por?`, `google_event_id?`, `version` | Reglas 1 y 2, CA-2.2, CA-3.2 y CA-3.3. CHECK: <br>- `NOT (plazo_dias IS NOT NULL AND plazo_fecha IS NOT NULL)`; <br>- `ENTREGADO` ⇔ `entregado_en IS NOT NULL AND entregado_dia IS NOT NULL`; <br>- franjas las dos o ninguna. <br>`fecha_estimada` es la calculada al activarse y no cambia. `fecha_entrega` es la vigente: arranca igual y se reprograma. Índices `(obra_id)` y `(fecha_entrega)` para la semana. |
| `encargo_instalaciones` (`EncargoInstalacion`) | `encargo_id` FK, `tarea_id` FK **UNIQUE**, `vinculada_por` | CA-3.2 y CA-3.3. Vínculo manual (adicionales); el servicio verifica que la tarea sea de la misma obra. Las tareas de partida se calculan, no se guardan (H5). |
| `cambios_encargo` (`CambioEncargo`) | `encargo_id`, `de estado_encargo?`, `a estado_encargo`, `fecha_anterior date?`, `fecha_nueva date?`, `motivo?`, `usuario_id?` | Historial: activación (`de: null`, usuario nulo), reprogramaciones (`de = a`) y recepción. Índice `(encargo_id, created_at)`. |
| `documentos_encargo` (`DocumentoEncargo`) | `encargo_id` FK, `tipo`, `titulo varchar(200)`, `archivo_id` UNIQUE FK, `reemplaza_id?` UNIQUE FK `documentos_encargo`, `subido_por` | CA-4.1. Inmutable. Si un documento tiene un sucesor, la vista lo marca "Reemplazado" (H11). Índice `(encargo_id, tipo)`. |
| `pagos_proveedor` (`PagoProveedor`) | `encargo_id` FK, `monto numeric(14,2) CHECK > 0`, `moneda`, `fecha date`, `medio`, `comprobante_archivo_id` UNIQUE NOT NULL FK, `notas varchar(500)?`, `estado` DEFAULT REGISTRADO, `registrado_por`, `anulado_por?`, `anulado_en?`, `motivo_anulacion?`, `version` | CA-5.1. CHECK `ANULADO` ⇔ `anulado_en IS NOT NULL AND motivo_anulacion IS NOT NULL`. Índice `(encargo_id, estado)`. |

**Relaciones inversas:**
- `Obra.encargos`, `Presupuesto.encargo` (1-1) y `Presupuesto.proveedor`;
- `Proveedor.presupuestos` y `Proveedor.encargos`;
- `Tarea.instalacionEncargo` (1-1);
- `ContactoExterno.proveedores`;
- `Usuario`: una relación con nombre por cada columna de usuario;
- `Archivo`: `documentoEncargo` y `pagoProveedorComprobante`, 1-1 con nombre.

**Plano de la partida:**
- `partidas.plano_key` guarda el `storage_key` del archivo `partida-plano` (columna de la 003; D-026);
- `copia.ts:51` ya la copia a versiones nuevas: el archivo inmutable se comparte entre versiones;
- la descarga busca el archivo por `storage_key` (UNIQUE).

No hay datos para migrar, salvo el `UPDATE` de permisos.

## 6. Contratos / interfaces
Todo bajo `/api/v1`, con `version` en las transiciones. Montos en texto con dos decimales. Etiquetas OpenAPI: `proveedores` y `encargos`.

Errores comunes:
- versión vieja: 409 `PROVEEDOR_MODIFICADO`, `ENCARGO_MODIFICADO` o `PAGO_PROVEEDOR_MODIFICADO`;
- transición no permitida u obra en un estado que no admite la acción: 409 `TRANSICION_INVALIDA`;
- forma inválida: 400 `VALIDACION`.

### 6.1 Proveedores (RF-6)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `GET /proveedores?estado&q` | `proveedores/LEER` + ARQ o ADM | `[{id, nombre, cuit, telefono, email, contactoExterno?{id, nombre, telefono, email}, notas, estado, enUso, version}]`. Los demás perfiles reciben 403. |
| `POST /proveedores` `{id, nombre, cuit?, telefono?, email?, contactoExternoId?, notas?}` | `proveedores/EDITAR` | Alta ACTIVO, idempotente. El CUIT se valida (dígito verificador) y no se repite (409 `PROVEEDOR_DUPLICADO`). El contacto externo tiene que existir (si no, 422 `VALIDACION`). Auditoría `PROVEEDOR_CREADO`. |
| `PATCH /proveedores/{id}` `{version, …campos?, estado?}` | EDITAR | Edita, inactiva o activa. Auditoría `PROVEEDOR_EDITADO` con antes y después. Inactivar no toca presupuestos ni encargos existentes. |
| `DELETE /proveedores/{id}` | EDITAR | Solo si `enUso = false`; si no, 409 `PROVEEDOR_EN_USO`: "Ya se usó en un encargo: inactivalo" (CA-6.2). Auditoría `PROVEEDOR_BORRADO`. |

### 6.2 Archivos (tus, `idDelCliente`)
| Entidad | `entidadId` | Quién | Qué |
|---|---|---|---|
| `partida-plano` (módulo `presupuestos`) | partida | `presupuesto-costos/EDITAR` + ARQ. El presupuesto tiene que estar en BORRADOR y ser de tipo ENCARGO. | Imagen (sin EXIF) o PDF. Carpeta del cliente. `alTerminar` escribe `partidas.plano_key = storageKey` y reemplaza el anterior, que no se borra. |
| `encargo-documento` | encargo | `encargos-terceros/EDITAR` + ARQ; obra no CANCELADA | Imagen (sin EXIF) o PDF. Carpeta del cliente. Se referencia en `POST /encargos/{id}/documentos` (`exigirArchivoDocumento`: entidad, encargo, subido por `u` y sin usar; si no, 422 `ARCHIVO_INVALIDO`). |
| `encargo-pago-proveedor` | encargo | `encargos-terceros/EDITAR` + ADM | Comprobante: imagen o PDF. Carpeta del cliente. Lo descargan solo la Arquitecta y Administración. |

### 6.3 Presupuesto de encargo (RF-1, RF-4: plano de partida)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `POST /presupuestos` `{…, tipo: 'ENCARGO', moneda, proveedorId?, obraId?}` | sin cambios (`presupuesto-costos/EDITAR`) | CA-1.1. `proveedorId` solo con ENCARGO (si no, 400) y con proveedor ACTIVO (`PROVEEDORES.exigirActivo` con `FOR SHARE`; si no, 422 `PROVEEDOR_INACTIVO`). |
| `PATCH /presupuestos/{id}` `{…, proveedorId?: uuid\|null, variables?: {dias_entrega?, fecha_entrega?}}` | sin cambios | Solo en BORRADOR. Plazo relativo (`dias_entrega`) o fijo (`fecha_entrega`): con los dos, 400 `VALIDACION`. Un plazo fijo pasado también da 400. |
| `GET /presupuestos/{id}` | sin cambios | La Arquitecta recibe además `proveedor{id, nombre}\|null`. Todas las vistas suman `plano{nombre, mime}\|null` por partida. Al cliente y a Administración no les llega el proveedor. |
| `GET /presupuestos/{id}/partidas/{partidaId}/plano` | `presupuesto-cliente/LEER`, con el alcance del `GET` | Descarga el plano (Content-Disposition inline). |
| `DELETE /presupuestos/{id}/partidas/{partidaId}/plano` | `presupuesto-costos/EDITAR`; BORRADOR | Vuelve nulo `plano_key`. |
| `GET /publico/presupuestos/{token}/partidas/{partidaId}/plano` | público con token vigente | El cliente sin cuenta lo ve desde el link (003 CA-7.1). |

La nueva versión, la regeneración y el duplicado copian `proveedorId` y `variables`: `variables` ya se copia y `plano_key` también (`copia.ts`).

### 6.4 Activación del encargo (CA-2.2)
La hace el consumidor `encargos`, en una transacción e idempotente:

1. **Entrada:**
   - `obra.creada {obraId, presupuestoId}` (principal; `es_adicional = false`);
   - `cobros.adicional-validado {presupuestoId, obraId, cuotaId}` (adicional; `es_adicional = true`).
2. Lee el presupuesto. Si no es ENCARGO, termina. En el adicional, si la obra no existe o es de otro cliente, registra un `warn` y termina (H13).
3. Si ya hay un encargo con ese `presupuesto_id`, termina (reintento).
4. `fecha_anticipo = CUOTAS_PRESUPUESTO.anticipo(presupuestoId).fechaAcreditacion`.
5. Copia `moneda`, `objeto → titulo`, `proveedor_id`, `variables.dias_entrega → plazo_dias` y `variables.fecha_entrega → plazo_fecha`. Calcula `fecha_estimada = fechaEstimada(...)` y deja `fecha_entrega = fecha_estimada`.
6. Crea el encargo EN_FABRICACION y un `cambios_encargo` (`de: null`).
7. Auditoría `ENCARGO_ACTIVADO` (sistema). Outbox `encargos.activado` con clave `encargos-obra-<obraId>`.

### 6.5 Encargos (RF-2, RF-3, RF-5)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `GET /obras/{obraId}/encargos` | `encargos-terceros/LEER`; ARQ, ADM, DIS o CLI (CONT 403) | `{obra{id, nombre, estado}, encargos[]}` con la proyección del rol (§6.8). Obra ajena: 404. |
| `GET /encargos/{id}` | LEER, alcance de la obra; CONT 403 | Detalle por rol (§6.8). |
| `PATCH /encargos/{id}/proveedor` `{version, proveedorId}` | EDITAR + ARQ | H2. Proveedor ACTIVO. No toca el presupuesto enviado. Auditoría `ENCARGO_PROVEEDOR_CAMBIADO`. |
| `PATCH /encargos/{id}/entrega` `{version, fecha, desde?, hasta?, motivo}` | EDITAR + ARQ o ADM | CA-3.2 y CA-3.4. Detalle en el cuadro siguiente. |
| `POST /encargos/{id}/recibir` `{version, fecha?}` | EDITAR + ARQ o ADM | EN_FABRICACION → ENTREGADO. `fecha` es ≤ hoy en Argentina; por defecto, hoy. `entregado_dia` es el día que manda en la restricción. Requiere obra no CANCELADA. Auditoría `ENCARGO_ENTREGADO`. Outbox `encargos.entrega-recibida`. No habilita cuotas "contra entrega" sola (H8). |
| `PUT /encargos/{id}/instalaciones` `{version, tareaIds: uuid[] (0..50)}` | EDITAR + ARQ | CA-3.2. Reemplaza los vínculos manuales. Cada tarea es de la misma obra y no está CANCELADA; si no, 422 `INSTALACION_INVALIDA`. Si está vinculada a otro encargo: 409 `INSTALACION_EN_OTRO_ENCARGO`. Auditoría `ENCARGO_INSTALACIONES`. Outbox `encargos.instalaciones-cambiadas`. |

**`PATCH …/entrega`, paso a paso:**
1. Obra con `FOR SHARE`, en PENDIENTE_DE_INICIO, EN_CURSO o SUSPENDIDA.
2. Encargo con `FOR UPDATE` + versión. Tiene que estar EN_FABRICACION; si no, 409.
3. Franjas las dos o ninguna, con `desde < hasta`.
4. Guarda la nueva `fecha_entrega`, más un `cambios_encargo` con fecha anterior, fecha nueva y motivo.
5. Auditoría `ENCARGO_ENTREGA_REPROGRAMADA`.
6. Outbox `encargos.entrega-reprogramada {obraId, encargoId, fechaAnterior, fechaNueva, usuarioId}`. Si la entrega se atrasa, el cronograma mueve la instalación y sus dependientes y avisa (CA-3.4). La primera programación de un encargo sin plazo usa el mismo endpoint.

**Hitos de evento (CA-3.1):** no hay endpoint nuevo. La vista del encargo trae las cuotas con `disparadorTipo = HITO_EVENTO` y `puedo.marcarHito`. La web llama a `POST /cuotas/{id}/hito-cumplido` (004, `comprobantes-recibos/APROBAR`), que la habilita y avisa al cliente.

**Pagos al proveedor (RF-5):**

| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `POST /encargos/{id}/pagos-proveedor` `{id, monto, moneda, fecha, medio, comprobanteId, notas?}` | EDITAR + ADM | CA-5.1. Encargo con `FOR SHARE`. Exige proveedor (409 `ENCARGO_SIN_PROVEEDOR`). Fecha no futura. Comprobante con `exigirComprobantePago`. Se permite en cualquier estado de la obra (la plata salió, como N-017). Idempotente. Auditoría `ENCARGO_PAGO_PROVEEDOR`. Responde `{pago, resumen{cobrado[], pagado[]}}`. |
| `POST /pagos-proveedor/{id}/anular` `{version, motivo}` | EDITAR + ADM | REGISTRADO → ANULADO. Deja de sumar. Auditoría `ENCARGO_PAGO_PROVEEDOR_ANULADO`. |
| `GET /pagos-proveedor/{id}/comprobante` | LEER + ARQ o ADM, alcance de la obra | Archivo. Los demás perfiles: 404. |

### 6.6 Puertos
```ts
// proveedores/puertos/proveedores.ts
export const PROVEEDORES = 'ProveedoresPort';
export interface ProveedoresPort {
  /** FOR SHARE; 404 si no existe, 422 PROVEEDOR_INACTIVO si está inactivo. */
  exigirActivo(tx: Prisma.TransactionClient, id: string): Promise<{ id: string; nombre: string }>;
  nombres(ids: string[]): Promise<Map<string, { nombre: string; cuit: string | null; estado: 'ACTIVO' | 'INACTIVO' }>>;
}

// cobros/puertos/cuotas-presupuesto.ts
export const CUOTAS_PRESUPUESTO = 'CuotasPresupuestoPort';
export interface CuotasPresupuestoPort {
  /** Acreditación de la seña pagada (Pago de la cuota esSena); null si no está paga. */
  anticipo(presupuestoId: string, tx?: Prisma.TransactionClient): Promise<{ cuotaId: string; fechaAcreditacion: string } | null>;
  /** Cuotas (sin ANULADA), total y cobrado por moneda: CA-2.3, CA-5.1 y CA-5.2. */
  resumen(presupuestoIds: string[]): Promise<Map<string, {
    cuotas: { id: string; numero: number; concepto: string; monto: string; moneda: Moneda;
      estado: EstadoCuota; disparadorTipo: DisparadorCuota; hito: string | null;
      fechaPrevista: string | null; version: number }[];
    total: { moneda: Moneda; monto: string }[];
    cobrado: { moneda: Moneda; monto: string }[] }>>;
}

// cronograma/puertos/puertos.ts (nulo por defecto: EntregasEncargoNulo)
export const ENTREGAS_ENCARGO = 'EntregasEncargoPort';
export interface EntregasEncargoPort {
  /** CA-3.3: primer día posible de cada tarea de instalación (día siguiente a la entrega vigente). */
  primerDia(tareaIds: string[]): Promise<Map<string, Dia>>;
  /** CA-2.2 y CA-3.3: hitos de entrega de la obra. */
  hitos(obraId: string): Promise<{ encargoId: string; titulo: string; fecha: Dia; entregado: boolean; tareaIds: string[] }[]>;
  /** CA-3.2: entregas de encargo de la semana de la Arquitecta. */
  entregasEntre(desde: Dia, hasta: Dia): Promise<{ encargoId: string; obraId: string; obra: string;
    titulo: string; fecha: Dia; desde: string | null; hasta: string | null; entregado: boolean }[]>;
}
```

Orden de bloqueo: obra (`FOR SHARE`) → encargo (`FOR UPDATE`) → pago. El proveedor va siempre con `FOR SHARE` y nunca bloquea encargos.

### 6.7 Cronograma
- **`LectorCronograma.leer`:** `entrega = max(entregas009.get(id), encargos.primerDia.get(id))`. El motor ya hace `max(ancla, noAntesDe, entrega)` y salta al día de obra siguiente (`motor/programar.ts:183`).
- **`GET /obras/{id}/cronograma`** (Arquitecta) suma `entregasEncargo[{encargoId, titulo, fecha, entregado, tareaIds}]`.
- **`GET /obras/{id}/cronograma/linea-de-tiempo`** suma `entregasEncargo[{titulo, fecha, entregado}]` para ARQ, ADM y CLI. El Diseñador no lo recibe, igual que los hitos (`perfiles.service.ts:44`).
- **`GET /cronograma/semana`** suma `entregasEncargo[]`.
- **`RecalculosExternos`:** `@OnOutboxMessage([...EVENTOS_ENCARGO_QUE_RECALCULAN], { consumer: 'cronograma' })` → `recalcular(obraId, MOTIVOS_CLIENTE.ENCARGO)` → `avisarConflictos`.
  - Tópicos: `activado`, `entrega-reprogramada`, `entrega-recibida` e `instalaciones-cambiadas`.
  - Con la obra suspendida o sin cronograma, registra un `warn` y no recalcula (como `:58-63`).
  - Al generarse el cronograma después, el lector ya ve la restricción.
- **`MOTIVOS_CLIENTE.ENCARGO`:** "Reprogramación por la entrega de un encargo." El cliente no ve proveedores.

### 6.8 Proyecciones y visibilidad por perfil
- **Encargo para ARQ:**
  `{id, titulo, esAdicional, presupuesto{id, codigo}, moneda, estado, proveedor{id, nombre, cuit, estado}?, plazo{dias?, fecha?}, fechaAnticipo, fechaEstimada, entrega{fecha, desde, hasta, entregadoEn?, entregadoDia?}, partidas[{id, numero, titulo, vinietas, incluye, noIncluye, precio, costo, plano?}], cuotas[{…, puedoMarcarHito}], totales{precio, cobrado[], saldo[]}, pagosProveedor[], pagado[], margen{presupuestado{precio, costo, monto, porcentaje}, real[{moneda, cobrado, pagado, margen}]}, instalaciones[{tareaId, titulo, inicio, fin, contratista?, origen: 'PARTIDA'|'MANUAL'}], documentos[], historial[], puedo{…}, version}`.
- **Para ADM:** lo mismo sin `costo` en las partidas y sin `margen` (CA-1.2, CA-5.1). Con proveedor, cobrado, pagado y pagos al proveedor. `puedo{reprogramar, recibir, registrarPago, anularPago, marcarHito}`.
- **Para CLI:**
  `{id, titulo, moneda, estado, fechaEstimada, entrega{fecha, entregado}, partidas[{numero, titulo, vinietas, incluye, noIncluye, precio, plano?}], cuotas[{numero, concepto, monto, estado, disparador (texto), fechaPrevista}], pagado[], saldo[], documentos[]}` (CA-2.3).
  - Las partidas son solo las ACEPTADAS; las pendientes se ven en el presupuesto.
  - Sin proveedor, costo, margen, pagos al proveedor, historial interno ni ids de usuarios internos.
- **Para DIS** (obra con `disenadorId = u.id`): `{id, titulo, estado, fechaEstimada, entrega{fecha}, partidas[{numero, titulo, vinietas, incluye, noIncluye, plano?}], documentos[]}`. Sin ningún monto, cuota ni proveedor (CA-4.2).
- **Para CONT:** `GET /tareas/{tareaId}/planos-encargo`, solo si `u` tiene la asignación vigente de una tarea de instalación (si no, 404). Devuelve `[{encargoId, titulo, planos[{archivoId, titulo, origen: 'DOCUMENTO'|'PARTIDA'}]}]`, solo de tipo PLANO más los planos de partida, sin especificaciones ni montos (CA-4.2).
- **Documento:** `{id, tipo, titulo, archivo{nombre, mime}, subidoEn, reemplazado: bool, reemplazaId?}`.
- **Descarga:** `GET /encargos/{id}/archivos/{archivoId}` sirve un documento del encargo o el plano de una partida aceptada, con el alcance del rol. El contratista entra por la ruta de la tarea (`GET /tareas/{tareaId}/planos-encargo/{archivoId}`). Cualquier otro archivo da 404.
- **Sis:** 403 en todo (la matriz da —). El contacto Solo lectura ve lo del cliente; no hay acciones del cliente en este módulo.
- Fechas con `aDia(...)`; nunca `Decimal` ni modelos de Prisma.

**Permisos:**
- `encargos-terceros` queda Arq E, Dis P (LEER), Cli A (LEER + APROBAR; la aceptación sigue en `presupuesto-cliente`), Adm P (LEER + **EDITAR**, nuevo, N-070), Cont P (LEER) y Sis —;
- `proveedores` queda Arq E y Adm E;
- marcar hitos sigue en `comprobantes-recibos/APROBAR` (004).

### 6.9 Eventos (outbox), avisos, auditoría y errores
Clave: `encargos-obra-<obraId>` (N-022). Payloads solo con ids y fechas.

| Tópico | Consumidores | Aviso (email hasta la 018) |
|---|---|---|
| `encargos.activado` | `cronograma`, `encargos-avisos`, `google-calendar` | `ENCARGO_EN_FABRICACION` al titular: título, fecha estimada (o "a confirmar") y enlace a `/mi-obra/encargos`. Google crea el evento "Entrega de encargo: <título> – <obra>" si hay fecha. |
| `encargos.entrega-reprogramada` | `cronograma`, `encargos-avisos`, `google-calendar` | `ENTREGA_ENCARGO_REPROGRAMADA` al titular, a los contratistas con instalación asignada y a la Arquitecta y Administración activas, salvo a quien hizo la acción. Lleva fecha anterior y nueva. Google mueve el evento. Además salen `tareas-movidas` y `fin-cambiado` del cronograma (CA-3.4). |
| `encargos.entrega-recibida` | `cronograma`, `encargos-avisos`, `google-calendar` | `ENCARGO_ENTREGADO` a la Arquitecta y a los contratistas de la instalación ("ya podés instalar"). Google marca el evento como "(entregado)". |
| `encargos.instalaciones-cambiadas` | `cronograma` | sin aviso propio: los de `tareas-movidas`. |

**Auditoría nueva:**
- `PROVEEDOR_CREADO`, `PROVEEDOR_EDITADO`, `PROVEEDOR_BORRADO`;
- `PARTIDA_PLANO_CARGADO`, `PARTIDA_PLANO_QUITADO`;
- `ENCARGO_ACTIVADO`, `ENCARGO_PROVEEDOR_CAMBIADO`, `ENCARGO_ENTREGA_REPROGRAMADA`, `ENCARGO_ENTREGADO`, `ENCARGO_INSTALACIONES`, `ENCARGO_DOCUMENTO_SUBIDO`, `ENCARGO_PAGO_PROVEEDOR`, `ENCARGO_PAGO_PROVEEDOR_ANULADO`.

Todas llevan `entidad`, `entidadId`, `obraId` (salvo el proveedor y el plano en borrador) y `contexto`.

**Errores nuevos:**
- `PROVEEDOR_MODIFICADO` 409, `ENCARGO_MODIFICADO` 409, `PAGO_PROVEEDOR_MODIFICADO` 409;
- `PROVEEDOR_DUPLICADO` 409: "Ya hay un proveedor con ese CUIT";
- `PROVEEDOR_EN_USO` 409: "Ya se usó en un encargo: inactivalo";
- `PROVEEDOR_INACTIVO` 422: "Ese proveedor está inactivo";
- `ENCARGO_SIN_PROVEEDOR` 409: "Elegí el proveedor del encargo antes de registrar pagos";
- `INSTALACION_INVALIDA` 422: "La tarea no es de esta obra o está cancelada";
- `INSTALACION_EN_OTRO_ENCARGO` 409.

Se reutilizan `ARCHIVO_INVALIDO` (422, `ArchivoInvalido422`), `TRANSICION_INVALIDA`, `VALIDACION`, `NO_ENCONTRADO`, `SIN_PERMISO`, `PERMISO_INSUFICIENTE`, `ID_EN_USO` y `PRESUPUESTO_NO_EDITABLE`.

### 6.10 Web
**Rutas nuevas**
- **`app/(estudio)/proveedores/page.tsx` + `proveedores.tsx`** (ARQ y ADM):
  - lista con buscador y estado;
  - formulario con nombre, CUIT (validado en `lib/proveedores.ts`), teléfono, email, contacto externo opcional y notas;
  - Inactivar y Activar; Borrar solo si no está en uso.
  - Cabecera: "Proveedores" (`PERFILES_PROVEEDORES = ['ARQUITECTA', 'ADMINISTRACION']`).
- **`app/(estudio)/obras/[id]/encargos/page.tsx` + `encargos.tsx`** (ARQ y ADM; DIS en lectura):
  - tarjetas por encargo con estado, moneda, proveedor y "Llega el …";
  - detalle con:
    - partidas (y plano);
    - plan de cuotas, con **Marcar hito cumplido** para ADM en las de hito de evento;
    - cobrado y saldo;
    - **Reprogramar entrega** (fecha, franja, motivo) y **Recibido**;
    - **Instalación** (ARQ: elegir tareas de la obra);
    - **Documentos** (ARQ: subir plano o especificación por tus, reemplazar);
    - **Pagos al proveedor** (ADM: **Registrar pago** con comprobante y Anular; ARQ en lectura);
    - **Margen** (solo ARQ: presupuestado y real por moneda).
  - Enlace desde `carpeta.tsx` (Resumen para ARQ y ADM; pestaña Diseño para el Diseñador).
- **`app/(estudio)/mi-obra/encargos/page.tsx` + `mis-encargos.tsx`** (cliente y contacto, mobile-first):
  - por encargo: partidas con precio, "Pagado" y "Saldo" en su moneda, plan con estado de cada cuota y enlace "Pagar" a `/mi-obra/pagos`;
  - "Llega el 15/3" o "Fecha de entrega a confirmar";
  - planos y especificaciones.
  - `mi-obra.tsx` suma "Encargos" y la cabecera del portal también.

**Cambios**
- Editor de presupuesto (`presupuestos/[id]/datos-generales.tsx`), si es ENCARGO:
  - selector de proveedor activo, con alta rápida que enlaza a `/proveedores`;
  - plazo "Fijo (fecha)" o "A N días corridos del anticipo".
- `partidas.tsx`: **Subir plano** por partida (tus), Ver y Quitar.
- Gantt (`obras/[id]/cronograma/gantt.tsx`): un rombo "Entrega: <título>" en la fecha, con línea a sus tareas de instalación.
- Cronograma del portal (`mi-obra/cronograma`): hito "Entrega de <título>".
- Semana (`cronograma/semana`): bloques "Entrega de encargo".
- Tarea del contratista (`mis-tareas/[id]`): bloque "Planos del encargo" si `GET /tareas/{id}/planos-encargo` trae algo.

**Librerías**
- `lib/encargos.ts` (puro, con tests en `tests/unit/encargos.test.ts`): textos de estado, "Llega el …", saldo por moneda y armado del plazo.
- `lib/proveedores.ts`: CUIT.
- `lib/subidas.ts`: `DestinoEncargos = {entidad: 'partida-plano' | 'encargo-documento' | 'encargo-pago-proveedor'; entidadId}`.
- `lib/perfiles.ts`.
- `lib/api/schema.d.ts` se regenera (`npm run openapi:exportar`, después `touch src/main.ts`, N-056).

**Variable de entorno** (pasa a la 020): `ENCARGOS_ARCHIVO_MAX_BYTES` (26214400, 25 MB: planos en PDF). La usan los dos registros tus de encargos y el de `partida-plano`.

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|---|---|---|
| CA-1.1 | `presupuestos` (tipo ENCARGO ya existente, `proveedorId`, `variables.fecha_entrega`/`dias_entrega`), `PROVEEDORES.exigirActivo`, copia en versiones | unit `plazo` (fijo; relativo con cruce de mes y de año, 29/2; sin plazo). <br>e2e `encargos-presupuesto`: <br>- ENCARGO en USD con proveedor, partidas (una opcional, "módulo de heladera"), plan 70/30 (AL_ACEPTAR y HITO_EVENTO) y plazo relativo: 201; <br>- desde la obra (`obraId`) y desde el cliente; <br>- `proveedorId` en un OBRA: 400; proveedor inactivo: 422; <br>- los dos plazos: 400; <br>- la nueva versión y el regenerado copian proveedor y plazo; <br>- los tests de la 003 sin proveedor siguen pasando. |
| CA-1.2 | `Partida.costo` (003), vistas | e2e `encargos-visibilidad`: el costo y el proveedor no aparecen en ninguna respuesta al cliente; el costo no aparece en ninguna respuesta a Administración (recorrido profundo de claves en presupuesto, encargo y lista). |
| CA-2.1 | aceptación por partida de la 003, sin cambios | e2e `encargos-activacion`: el cliente acepta 2 de 3 partidas; el plan se reparte sobre lo aceptado (planPendiente de la 003); el encargo muestra solo las aceptadas y el margen presupuestado de esas. |
| CA-2.2 | `ActivacionEncargos` (obra.creada y adicional-validado), `fechaEstimada`, puerto `ENTREGAS_ENCARGO.hitos`, `entregasEncargo` del Gantt y de la línea de tiempo | e2e `encargos-activacion`: <br>- principal: al validar la seña nace la obra y el encargo EN_FABRICACION con fecha = acreditación + N días corridos; <br>- adicional: lo mismo con `es_adicional`; <br>- plazo fijo; sin plazo, fecha nula; <br>- reintento del evento: un solo encargo; <br>- presupuesto OBRA o adicional con obra de otro cliente: sin encargo y sin `dead_letters`. <br>e2e `encargos-cronograma`: el Gantt y la línea de tiempo del cliente traen el hito; la del Diseñador no. |
| CA-2.3 | `CUOTAS_PRESUPUESTO.resumen`, proyección CLI | e2e: después de pagar la seña en USD, el cliente ve `pagado` y `saldo` en USD, exactos (`0.10 + 0.20`), iguales al bloque de ese presupuesto en `/estado-de-cuenta`. Playwright (celular). |
| CA-3.1 | `POST /cuotas/{id}/hito-cumplido` (004) y `puedo.marcarHito` en la vista | e2e `encargos-hitos`: <br>- Administración marca "fin de fabricación" desde la cuota del encargo y la cuota queda HABILITADA, con aviso al cliente; <br>- el Diseñador y el cliente no pueden (403); <br>- recibir la entrega no habilita "contra entrega" (H8). |
| CA-3.2 | `PATCH /encargos/{id}/entrega`, `PUT …/instalaciones`, `entregasEntre`, consumidores en `google-calendar` | e2e: <br>- la entrega aparece en `GET /cronograma/semana`; <br>- con Google conectado (doble `CALENDARIO_GOOGLE`) se crea, se mueve y se marca el evento; <br>- `alConectar` publica las futuras; <br>- vincular una tarea de otra obra: 422; una ya vinculada a otro encargo: 409. <br>Playwright: la entrega en la semana. |
| CA-3.3 | `primerDiaInstalacion`, `LectorCronograma` (máximo con la 009), `instalaciones.ts` | unit `restriccion` (recibido antes o después de la programada; tarea EN_CURSO no se mueve; máximo entre dos encargos). <br>e2e `encargos-cronograma`: <br>- en el principal, la tarea de partida generada por la 006 no empieza antes del día de obra siguiente a la entrega (entrega un viernes: la tarea va el lunes; con feriado, el siguiente hábil); <br>- en el adicional, la tarea vinculada a mano queda restringida; <br>- con un pedido de material atrasado de la 009, gana la fecha mayor. |
| CA-3.4 | `encargos.entrega-reprogramada` → `RecalculosExternos` → `tareas-movidas` y `fin-cambiado`; `ENTREGA_ENCARGO_REPROGRAMADA` | e2e: <br>- atrasar la entrega 5 días mueve la instalación y su sucesora; <br>- el contratista recibe el aviso de tareas movidas; <br>- el cliente, `fin-cambiado` con el motivo del encargo, sin proveedor; <br>- el titular y el contratista reciben `ENTREGA_ENCARGO_REPROGRAMADA`; quien reprogramó no; <br>- versión vieja: 409; <br>- obra suspendida: sin recálculo y sin error. |
| CA-4.1 | `partida-plano` (presupuestos), `documentos_encargo`, `GET /encargos/{id}/archivos/{archivoId}` | e2e `encargos-documentos`: <br>- plano JPEG de partida sin EXIF en borrador; con el presupuesto enviado: 409; <br>- visible en el link público y en el portal; <br>- la versión nueva conserva el plano; <br>- documento PLANO y ESPECIFICACION; el reemplazo marca el anterior como reemplazado y no lo borra; <br>- archivo de otro encargo: 422. |
| CA-4.2 | proyecciones DIS y CONT, `PlanosEncargoTareaController` | e2e: <br>- el Diseñador de la obra ve partidas y documentos sin ninguna clave de monto; un Diseñador ajeno: 404; <br>- el contratista con la instalación asignada ve solo los planos (no las especificaciones); <br>- otro contratista: 404; <br>- `GET /encargos/{id}` como contratista: 403. |
| CA-5.1 | `pagos_proveedor`, `encargo-pago-proveedor`, proyección ADM | e2e `encargos-pagos-proveedor`: <br>- Administración registra un pago en USD con comprobante, idempotente (reintento: 200; mismo id con otro cuerpo: 409); <br>- fecha futura: 400; <br>- sin proveedor: 409; <br>- anular con motivo; <br>- la Arquitecta no registra (403); el cliente y el Diseñador no ven pagos ni el comprobante; <br>- Administración ve pagado y cobrado y no ve costo ni margen; <br>- dos anulaciones simultáneas: una sola. |
| CA-5.2 | `margen.ts`, proyección ARQ | unit `margen` (por moneda: cobro en USD y pago en ARS dan dos filas; anulados excluidos; precio 0). <br>e2e: margen real = cobrado − pagado por moneda, junto al presupuestado, exacto, solo para la Arquitecta. |
| CA-6.1 | módulo `proveedores` | unit `cuit`. <br>e2e `encargos-proveedores`: <br>- alta con contacto externo; <br>- CUIT inválido: 400; duplicado: 409; <br>- la lista para la Arquitecta y Administración; <br>- el cliente, el Diseñador, el contratista y Sis: 403; <br>- el mismo proveedor en dos presupuestos de obras distintas. |
| CA-6.2 | `DELETE` con `enUso`, inactivar | e2e: <br>- borrar uno sin uso: 204; usado: 409 `PROVEEDOR_EN_USO`; <br>- inactivar: no se puede elegir (422), pero el encargo existente lo sigue mostrando. |
| CA-6.3 | sin cambios en `materiales` | e2e: `POST /obras/{id}/compras` sigue aceptando `proveedor` en texto (los tests de la 009 siguen verdes). |
| Regla 1 | dos disparadores de activación | e2e (CA-2.2): principal y adicional. |
| Regla 2 | `moneda` copiada; saldos por moneda | e2e (CA-2.3, CA-5.2). |
| Regla 3 | proyecciones por rol | e2e de visibilidad. |
| Regla 4 | `plazo.ts` (días corridos desde la acreditación) | unit y e2e (CA-2.2): acreditación el 28/12 + 10 = 7/1, sin saltar feriados. |
| RNF (constitución: visibilidad, auditoría, montos exactos) | `acceso.ts`, auditoría, `decimal.ts`, serializadores | e2e `encargos-visibilidad`: <br>- seis perfiles y los dos permisos de contacto; <br>- obra ajena: 404; <br>- recorrido de claves sin `costo`, `margen`, `proveedor` ni `pagosProveedor` para el cliente, y sin `costo` ni `margen` para Administración. <br>Además: <br>- una fila de `registro_auditoria` por acción, con IP; <br>- `serializadores.spec.ts` con los dos módulos; <br>- `openapi-ids.spec.ts` sin repetidos; <br>- `encargos-proveedores-independiente.spec.ts` (proveedores no importa de encargos ni de presupuestos; encargos solo importa de proveedores `puertos/` y de cobros solo `puertos/cuotas-presupuesto*`). |
| N-070 (migración de permisos) | `UPDATE` de la migración, `matriz-base.ts` | e2e `encargos-migracion` (patrón de `materiales-migracion.e2e-spec.ts`): <br>- aplica hasta la 013, simula una fila EDITAR de Administración editada por Sis (`editable = false`) y aplica la 014; <br>- la editable queda en true y la otra no cambia. <br>Los e2e que tocan permisos usan upsert y restauran la fila (`semilla.e2e-spec` las borra). `matriz-base.spec.ts` sigue coincidiendo con `permisos.md`. |
| Máquinas de estado (Constitución IV y XI) | `dominio/estados.ts` | unit de tabla (encargo y pago); e2e: recibir dos veces da 409; reprogramar un entregado da 409; anular un anulado da 409. |

## 8. Decisiones de diseño sobre huecos de la spec
Registradas en `DECISIONES.md` (§13) y en la sección "Decisiones del plan" de la spec.
- **H1.** El `Encargo` nace al validarse el anticipo (Constitución I). Antes es el presupuesto ENCARGO de la 003, que ya tiene moneda, partidas, plan y aceptación. Los disparadores son `obra.creada` (principal) y `cobros.adicional-validado` (adicional).
- **H2.** El proveedor se elige en el presupuesto (`presupuestos.proveedor_id`) y es opcional, para no romper la 003. El encargo lo copia al activarse, y la Arquitecta lo puede elegir o cambiar después. Registrar pagos al proveedor lo exige. El cliente nunca lo ve.
- **H3.** El plazo es fijo (`fecha_entrega`) o relativo (`dias_entrega`, la variable que ya existe), nunca los dos, y es opcional. Sin plazo, la fecha estimada queda "a confirmar" hasta que se programa la entrega.
- **H4.** Los "adicionales propios" (como el módulo de heladera) son partidas que el cliente acepta o no (003 CA-15.2). No hay entidad nueva.
- **H5.** La instalación son las tareas con partida del presupuesto del encargo (las genera la 006 en el principal) más las que la Arquitecta vincula a mano (adicional). En un adicional no se crean tareas automáticamente.
- **H6.** La Arquitecta o Administración programan y reprograman la entrega, siempre con motivo, y marcan la recepción (fecha de hoy o anterior). La restricción usa el día de recepción si llegó o la fecha vigente si no, y solo mueve tareas que no empezaron (como la 009).
- **H7.** El encargo tiene dos estados: En fabricación → Entregado. No hay "cancelado". Con la obra Cancelada se bloquean entrega, instalación y documentos; los pagos al proveedor y la consulta siguen.
- **H8.** Los hitos de evento se marcan con el endpoint de la 004, desde la vista del encargo. Recibir la entrega no habilita sola la cuota "contra entrega": la habilita Administración (CA-3.1).
- **H9.** Solo Administración registra y anula pagos al proveedor (CA-5.1); la Arquitecta los ve. El comprobante es obligatorio. La moneda es libre (ARS o USD), así el margen se calcula por moneda. La fecha no puede ser futura. Se permite en cualquier estado de la obra.
- **H10.** Margen presupuestado = Σ (precio − costo) de las partidas aceptadas. Margen real = cobrado (cuotas pagadas del presupuesto del encargo) − pagado vigente al proveedor, por moneda. No se guardan: se calculan (como N-044 y N-051).
- **H11.** Documentos: los sube solo la Arquitecta, con tipo Plano o Especificación. Son inmutables y se versionan por reemplazo. El plano de referencia de la partida va en la 003 (`plano_key`), se comparte entre versiones y se ve en el link público.
- **H12.** Avisos:
  - activación: al titular;
  - reprogramación: al titular, a los contratistas de la instalación y a la Arquitecta y Administración;
  - recepción: a la Arquitecta y a los contratistas de la instalación;
  - quien hizo la acción no recibe su propio aviso;
  - además salen los avisos del cronograma (tareas movidas y fin cambiado).
- **H13.** Al activarse un adicional se verifica que la obra exista y sea del mismo cliente del presupuesto. Si no, no se crea el encargo y queda en el log (D-026 dejó el `obraId` sin validar).
- **H14.** Proveedor:
  - nombre obligatorio; CUIT opcional, válido y único;
  - teléfono y email propios, y un contacto externo de la 002 opcional;
  - se borra solo si nunca se usó; si no, se inactiva;
  - inactivo no se elige en presupuestos ni encargos nuevos.
- **H15.** Las partidas aceptadas después de la activación (003 CA-19.1, en la misma versión) suman solas al margen y al cobrado. Sus tareas no se crean; la Arquitecta las vincula a mano.
- **H16.** El Diseñador ve el encargo solo si es el de la obra, sin montos ni plan. El contratista ve solo planos (no especificaciones), y solo de los encargos cuya instalación tiene asignada.
- **H17.** No hay pestaña nueva: hay páginas `/obras/[id]/encargos` y `/mi-obra/encargos` con enlaces (como H15 de la 012 y H19 de la 013).
- **H18.** El hito de entrega no usa la tabla `hitos` de la 006, que va ligada a una tarea o etapa y a una cuota: sale del puerto `ENTREGAS_ENCARGO`.

## 9. Alternativas consideradas
- **Entidad Encargo desde el alta del presupuesto:** descartada. El presupuesto tiene versiones y regeneraciones (filas distintas). Habría que copiar o enlazar el encargo en cada una, y existiría "algo" antes del pago (Constitución I).
- **Proveedor en las variables JSON del presupuesto:** descartada. Sin FK, no se puede proteger que un proveedor usado no se borre (CA-6.2). La columna nullable es aditiva y la copia es de una línea.
- **Proveedor por partida (como decía 003 CA-7.3):** descartada. La spec 014 pone un proveedor por encargo y el margen real se calcula por encargo.
- **Plazo en una tabla propia:** descartada. `variables.dias_entrega` ya existe, se copia entre versiones y se congela en las cláusulas al enviar.
- **Reutilizar `entregas_material` de la 009 con un tipo ENCARGO:** descartada. Obliga a tocar el enum, las transiciones, la restricción por pedidos, la recepción con faltantes y la web de la 009. La regla de la 009 (pedido con fecha necesaria) no aplica a un encargo. El puerto nuevo copia la regla sin acoplar los módulos.
- **Hito de entrega como fila de `hitos` (006):** descartada. La tabla exige tarea o etapa y su fecha sale de la tarea; además se aprueba y habilita cuotas, que no es el caso.
- **Endpoint propio para marcar hitos desde el encargo:** descartada. Duplicaría `POST /cuotas/{id}/hito-cumplido`, que ya habilita la cuota, audita y avisa.
- **Crear tareas de instalación automáticamente en los adicionales:** descartada para el MVP. Exige que la 014 escriba en el cronograma y decida etapa, duración y dependencias. Además, los adicionales de obra tampoco suman tareas todavía (N-021 H5). Se vincula a mano.
- **Leer las tablas de cuotas de la 004 desde `encargos`:** descartada (lección 013 T019). El puerto de solo lectura `CUOTAS_PRESUPUESTO` mantiene a cobros como dueño.
- **Permitir que la Arquitecta registre pagos al proveedor:** descartada. CA-5.1 se lo da a Administración, como N-055 en la 012.
- **Margen por Administración con LEER más control de perfil, sin migración (como N-043):** descartada. Sis no podría configurarlo. El `UPDATE` es una sentencia aditiva sobre filas editables (como N-060).
- **Guardar el margen:** descartada. Se calcula exacto.
- **Un solo módulo con proveedores adentro:** descartada. CA-6.1 los reutiliza "entre obras y encargos", y los usan `presupuestos` y `encargos`.

## 10. Riesgos y mitigaciones
- **El consumidor de `obra.creada` comparte la clave `obra-<id>` con los demás `obra.*`:** un error retendría `iniciada`, `cancelada`, etc. → el consumidor no lanza errores de negocio: los casos "no aplica" devuelven sin error y es idempotente por `presupuesto_id` UNIQUE. Un e2e crea una obra OBRA y verifica que `obra.iniciada` se procesa.
- **Primer consumidor de `cobros.adicional-validado`:** hay mensajes viejos en `dead_letters` (N-022) que no se reprocesan solos. En la base de desarrollo no importa. El consumidor tolera `obraId` inexistentes (`sena.e2e-spec.ts:62` usa un uuid aleatorio).
- **Carrera entre la generación del cronograma y la activación** (los dos consumen `obra.creada`) → la restricción se lee al calcular. Si el cronograma no existe todavía, el recálculo de `encargos.activado` registra un `warn` y la generación posterior ya ve el puerto. e2e en los dos órdenes (forzando el orden con el apoyo).
- **Pagos simultáneos o anulación doble** → altas idempotentes por id y `FOR UPDATE` + versión del pago; e2e de concurrencia.
- **Reprogramar y recibir a la vez** → los dos bloquean el encargo con versión: uno gana y el otro da 409.
- **Fuga de costo o margen a Administración y al cliente, o de montos al Diseñador** → proyecciones por rol con `strictObject` y recorrido profundo de claves en el e2e de visibilidad. Lo mismo para la vista del presupuesto: `proveedor` solo para la Arquitecta.
- **Que `encargos` lea tablas ajenas** → lee `obras`, `tareas` y `partidas` solo para alcance e instalación (como `google-calendar`) y las cuotas por el puerto. El test de arquitectura fija los imports permitidos.
- **Impacto en tests existentes:**
  - `test/e2e/sena.e2e-spec.ts:62-72`: el adicional ahora tiene consumidor. Hay que verificar que `eventosOutbox` siga encontrando el payload (lee `messages`, `dead_letters` y `ctx.publicados`); si el relay borra los procesados, el apoyo tiene que mirar `ctx.publicados`.
  - `test/e2e/openapi.e2e-spec.ts:248-266`: hay que excluir `/obras/{id}/encargos` de las rutas de la 005. Se suma un `it` con las etiquetas `encargos` y `proveedores`, 403 y códigos (lección 011 T009). Se regenera `openapi.json`; `contrato.e2e-spec.ts` lo compara.
  - `test/arquitectura/openapi-ids.spec.ts`: nombres de controlador únicos (`ProveedoresEstudioController`, `EncargosObraController`, `EncargosTercerosController`, `DocumentosEncargoController`, `PlanosEncargoTareaController`, `PagosProveedorEncargoController`).
  - `test/arquitectura/serializadores.spec.ts`: dos bloques nuevos.
  - Cronograma (`cronograma-*.e2e-spec.ts`, `materiales-atrasos.e2e-spec.ts`, `materiales-agenda.e2e-spec.ts`): el Gantt, la línea de tiempo y la semana suman `entregasEncargo` (vacío sin encargos). Si algún test compara la respuesta entera con `toEqual`, se ajusta. Sin encargos, el lector da el mismo resultado.
  - Presupuestos (`presupuestos*.e2e-spec.ts`, `modelo-presupuestos.e2e-spec.ts`, `publico*`): la vista de la Arquitecta suma `proveedor` y las partidas suman `plano`. Las comparaciones exactas se ajustan.
  - `src/modules/permisos/matriz-base.spec.ts`: compara niveles con `permisos.md`; sigue en P. Hay que verificar que ningún caso afirme que P es solo LEER para este recurso.
  - `google-calendar.e2e-spec.ts`: `alConectar` publica además las entregas de encargo. Con cero encargos no cambia.
  - `obra-creacion.e2e-spec.ts` y `obra-cancelacion.e2e-spec.ts`: hay un consumidor más de `obra.creada`. Se verifica que nada quede retenido.
  - Web:
    - `tests/presupuestos.spec.ts` (datos generales y partidas);
    - `tests/cronograma.spec.ts` (hito);
    - `tests/obras.spec.ts` (enlaces de la carpeta);
    - `tests/unit/perfiles.test.ts` (perfiles nuevos de la cabecera);
    - `tests/accesibilidad.spec.ts` si recorre el portal.

    Cada pedido nuevo cuenta para el límite de 300 por minuto.
- **Throttle en Playwright** → un solo flujo encadenado en `tests/encargos.spec.ts`:
  1. la Arquitecta crea un proveedor;
  2. el script `tests/e2e/encargo-db.mts <backend> <nombre> <email> <password>` escribe en la base una obra con presupuesto ENCARGO en USD aceptado, seña pagada y encargo activo, más un titular con cuenta;
  3. la Arquitecta sube un plano y vincula la instalación;
  4. Administración marca "fin de fabricación", registra un pago al proveedor y reprograma la entrega;
  5. la Arquitecta ve el margen y el hito en el Gantt;
  6. el cliente, en el celular, ve pagado, saldo y "Llega el …".

  Se espera la ventana del límite y se limpia `limite:*` en Redis; después se restauran las credenciales de la Arquitecta de prueba (`AUTONOMIA.md`).
- **Consumidores nuevos que traben los e2e** (`encargos`, `encargos-avisos`, `cronograma` de `encargos.*` y `google-calendar`) → cada tópico nace con su consumidor y su plantilla en la misma tarea (N-031).
- **La liquidación de la 005 no cuenta cuotas de adicionales** (N-020): un encargo adicional cobrado en una obra cancelada no entra en la liquidación. Es un hueco existente (§14); la vista muestra lo cobrado igual.

## 11. Excepciones a la constitución
- **VIII (parcial):** el tamaño máximo de archivo va por variable de entorno hasta la 020, como N-063 y las specs 007 a 013.
- **Ninguna otra.** La migración es aditiva: tablas y enums nuevos, una columna nullable con FK en `presupuestos` y un `UPDATE` de permisos que solo habilita una acción sobre filas editables y respeta lo que Sis cambió.

## 12. Notas de implementación
- **T001–T003:**
  - `encargo_instalaciones.tarea_id` borra en cascada (no RESTRICT), porque la 006 borra tareas.
  - El CUIT es único con `@unique` común y CHECK de 11 dígitos.
  - `ParametrosEncargos` vive en `EncargosPuertosModule`.
  - Las plantillas reciben `datos.destino` (CLIENTE, ESTUDIO o CONTRATISTA) para elegir el enlace.
  - El margen se expresa como `{moneda, precio, costo, monto, porcentaje}`.
  - Sin fecha de entrega no hay restricción.
  - Se evalúa el rol antes que el estado.
- **T004–T007 (contratos que fijan los e2e):**
  - Las transiciones responden 200.
  - Los montos por moneda van como `[{moneda, monto}]`, y el margen real como `[{moneda, cobrado, pagado, margen}]`.
  - Los documentos llevan `{id, tipo, titulo, archivoId, reemplazaId?}` y son idempotentes.
  - El Diseñador no recibe `cuotas` ni `entregasEncargo`.
  - Al recibir, el evento de Google no se cancela (el puerto no renombra).
  - **Quedan sin e2e:** la copia del proveedor y el plazo en versiones y regeneraciones, el PATCH de plazos (400 con los dos, 400 con fecha fija pasada), el máximo con un pedido de la 009 y la carrera entre generación y activación. Se suman en T008–T010.
- **T008 y T009:**
  - Puertos `PROVEEDORES` (`exigirActivo`, `nombres`) y `CUOTAS_PRESUPUESTO` (`anticipo`, `resumen`, con el texto `disparador` para el cliente).
  - El consumidor `encargos` es idempotente por presupuesto, usa un advisory lock y nunca lanza errores.
  - El consumidor `encargos-avisos` nace en T009.
  - El duplicado copia el proveedor solo si sigue activo; la versión nueva y la regeneración lo copian siempre.
  - Cargar `fecha_entrega` borra `dias_entrega` y viceversa.
  - El plano de partida tiene una ruta pública: `/publico/presupuestos/{token}/partidas/{id}/plano`.
  - El documento trae `archivo{id, nombre, mime}`.
  - Agregué el e2e `encargos-presupuesto`.
- **T010–T012:**
  - El día de instalación es hábil (lunes a viernes, sin feriados), ajustado en `EntregasEncargoReal.primerDia`.
  - Con la obra suspendida, la restricción queda congelada.
  - Google Calendar sin franja va de 9 a 10, y no hay consumidor de `entrega-recibida` (el puerto no renombra eventos).
  - Sin línea base no se emite el fin cambiado (regla 006 S8): el e2e escribe su propia línea base.
  - `GET /tareas/{id}/planos-encargo` es solo para el contratista asignado.
  - `encargos/fechas.ts` tiene su propia función de día argentino (N-067).
  - E2e `encargos-cronograma` (máximo con la 009).
  - `openapi.json` regenerado.
  - E2e del área: 340/340.
- **T013–T016 (web):**
  - El contacto externo del proveedor no se elige en el formulario, porque no hay lista global; solo se muestra si ya lo tiene.
  - El proveedor inactivo sigue visible como "(inactivo)".
  - El detalle usa la proyección de `GET /obras/{id}/encargos?encargo=`.
  - mi-obra hace un pedido más por obra.
  - Tests unit: 399.
- **T017:**
  - Playwright `encargos.spec.ts` pasó 2/2 seguidas; arma los datos con `tests/e2e/encargo-db.mts` (adicional ENCARGO activado por outbox).
  - **Verificación (R4):** la regla del día siguiente salta sábado y domingo fijos, no el turno S del motor. Se mantiene, como dice el §7: viernes → lunes. Ver N-075.
  - **Verificación (R5):** no hay consumidor google de `entrega-recibida` (el puerto no renombra eventos); corrige la tabla del §6.9. Con la obra cancelada, el evento de Google queda publicado, igual que en la 009.
  - El cliente ve la fecha de entrega sin franja horaria (`vistaCliente` manda solo `entregaBase`). La spec no lo define; queda para enmienda.
## 13. Decisiones propuestas para `DECISIONES.md`
- **N-065** Spec 014, modo automático del 28/12: plan aprobado por delegación con H1–H18 (§8). Las más discutibles:
  - H1: el encargo nace al validarse el anticipo;
  - H2: proveedor opcional en el presupuesto y editable en el encargo;
  - H5: en un adicional, la instalación se vincula a mano;
  - H7: no hay estado cancelado;
  - H8: recibir no habilita "contra entrega".

  Impacto medio; urgencia baja.
- **N-066** El `Encargo` se materializa al validarse el anticipo, por consumidores de `obra.creada` (principal) y `cobros.adicional-validado` (adicional). Este último recibe su primer consumidor: solo actúa en presupuestos ENCARGO, y los adicionales de obra siguen sin sumar tareas (N-021 H5). El proveedor va en `presupuestos.proveedor_id` (columna nullable con FK, solo ENCARGO). El plazo va en `variables.dias_entrega` (relativo, días corridos desde la acreditación) o en la nueva `variables.fecha_entrega` (fijo). Impacto medio.
- **N-067** Dos módulos: `proveedores` (independiente; puerto `PROVEEDORES`, que usan `presupuestos` y `encargos`) y `encargos`. Las cuotas se leen por el puerto `CUOTAS_PRESUPUESTO` de cobros. Lo fija el test `encargos-proveedores-independiente.spec.ts`. Impacto bajo.
- **N-068** El hito de entrega y la restricción de la instalación salen del puerto `ENTREGAS_ENCARGO` del cronograma. El lector toma el máximo con la 009, y el Gantt, la línea de tiempo y la semana suman `entregasEncargo`. Los eventos `encargos.*` recalculan con el consumidor `cronograma` y avisan por `tareas-movidas` y `fin-cambiado`, como un atraso de la 009. No se usa la tabla `hitos`. Impacto bajo.
- **N-069** Los hitos de evento del encargo se marcan con `POST /cuotas/{id}/hito-cumplido` (004), sin endpoint nuevo; la recepción de la entrega no habilita cuotas sola. Impacto bajo.
- **N-070** Administración registra pagos al proveedor y opera la entrega con `encargos-terceros/EDITAR`: `parcial: { ADMINISTRACION: ['EDITAR'] }` en la matriz y un `UPDATE` sobre filas editables. Impacto bajo.
- **N-071** Pagos al proveedor: inmutables con anulación y motivo, comprobante obligatorio, moneda libre, solo Administración los registra. Margen real por moneda = cobrado (cuotas pagadas del presupuesto del encargo) − pagado vigente. Margen presupuestado = Σ (precio − costo) de las partidas aceptadas. Los ve solo la Arquitecta; nada se guarda. Impacto bajo.
- **N-072** El plano de referencia de la partida (003 CA-7.1, D-026) se sube por tus (`partida-plano`) y guarda el `storage_key` en `partidas.plano_key`. Se comparte entre versiones y se ve en el link público y en el portal. Impacto bajo.
- **N-073** Parámetro de la 014 por variable de entorno hasta la 020: `ENCARGOS_ARCHIVO_MAX_BYTES` (25 MB). Impacto bajo.

## 14. Huecos de la spec y de la base a corregir
**En la spec** (anotar en "Decisiones del plan" y en el historial):
1. Cuándo existe el encargo como entidad → H1.
2. Dónde se elige el proveedor y si es obligatorio → H2.
3. Plazo fijo o relativo, y sin plazo → H3.
4. Qué son los "adicionales propios" → H4.
5. Qué es la tarea de instalación en el principal y en el adicional → H5.
6. Quién programa, reprograma y recibe la entrega, y qué fecha manda → H6.
7. Estados del encargo y obra cancelada → H7.
8. Si la recepción habilita la cuota "contra entrega" → H8.
9. Quién registra pagos al proveedor, moneda y anulación → H9; fórmula del margen → H10.
10. Documentos: quién sube, tipos y versiones → H11.
11. Destinatarios de los avisos → H12.
12. Validación de la obra del adicional → H13.
13. Datos del proveedor, borrado y CUIT → H14.
14. **Sin resolver, fuera del plan:**
    - los adicionales de tipo OBRA siguen sin sumar tareas e ítems a la obra (N-021 H5, D-026);
    - la liquidación de la 005 no cuenta las cuotas de adicionales, encargos incluidos (N-020);
    - partidas pendientes regeneradas como versión nueva (003 CA-19.2) y aceptadas después de la activación: no queda definido si se suman al mismo encargo, porque la versión nueva es otro presupuesto;
    - no hay árbol de pendientes global de encargos (entregas próximas, pagos al proveedor) para la Arquitecta ni para Administración: se ven por obra y en la semana;
    - el proveedor no recibe avisos (no tiene usuario).

    Quedan para una enmienda de la spec.

**En `.sdd/base/estados.md`:** agregar:
- **Encargo a terceros (spec 014):** nace `En fabricación` al validarse el anticipo (fecha estimada calculada). `En fabricación` → `En fabricación` al **reprogramar** la entrega (Arquitecta o Administración, motivo; queda en el historial con fecha anterior y nueva). `En fabricación` → `Entregado` (Arquitecta o Administración; fecha de recepción ≤ hoy). Con la obra Cancelada no se reprograma ni se recibe.
- **Pago al proveedor (spec 014):** `Registrado` → `Anulado` (Administración, motivo). No se borra.
- **Proveedor (spec 014):** `Activo` ↔ `Inactivo` (Arquitecta o Administración). Se borra solo si nunca se usó.

**En `.sdd/base/permisos.md`:**
- nota de "Encargos a terceros": "Adm registra pagos al proveedor y opera la entrega (EDITAR parcial, N-070); marca hitos de evento con Comprobantes y recibos del cliente (004). Ve proveedor, precio, cobrado y pagado, sin costo presupuestado ni margen. Cli ve partidas aceptadas, precio, plan, pagado, saldo, fecha de entrega y documentos, sin proveedor ni pagos al proveedor. Dis (de la obra) ve partidas y documentos sin montos. Cont ve solo los planos de los encargos cuya instalación tiene asignada (spec 014)." En la tabla, la celda de Adm sigue en P;
- §2, fila "Encargos a terceros": aclarar que Cli no ve los comprobantes de pagos al proveedor.

**En `.sdd/base/glosario.md`** (opcional):
- "**Fecha estimada de entrega:** la del plazo del encargo, fija o en días corridos desde la acreditación del anticipo; se reprograma como fecha de entrega vigente."
- "**Margen real (encargo):** lo cobrado al cliente menos lo pagado al proveedor, por moneda; solo lo ve la Arquitecta."

**En `DECISIONES.md`:** N-065 a N-073 (§13). Marcar que N-021 H5 queda resuelto en parte: `cobros.adicional-validado` tiene consumidor, solo para encargos.

