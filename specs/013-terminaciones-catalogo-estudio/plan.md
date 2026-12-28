# Plan técnico 013: Selección de terminaciones y catálogo del estudio

- **Estado:** Aprobado (delegado, modo automático 28/12/2026; ver `AUTONOMIA.md`)
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-28

## 1. Enfoque general
Son dos módulos nuevos en el backend. La regla 2 pide que el catálogo y las ventas sean independientes:

- **`catalogo-estudio`** (productos, ventas y su cobro):
  - productos con fotos, precio de venta, costo oculto, proveedor, categoría y estado;
  - ventas con líneas, para que evolucione a carrito sin cambiar el modelo;
  - pagos de la venta con el circuito de la 004.

  No depende de obras salvo por la FK y el acceso. Tampoco conoce las selecciones.
- **`terminaciones`** (selecciones, comentarios, elección, estado de compra, visitas de compras y lista consolidada):
  - usa el catálogo por el puerto `VENTAS_CATALOGO`;
  - congela el precio del producto al ofrecerlo;
  - crea la venta en la misma transacción de la elección;
  - la anula al reabrir.

Copia los patrones de la 010 a la 012:
- altas idempotentes con el id del cliente (`common/idempotencia.ts`);
- montos `numeric(14,2)` como texto con `presupuestos/dominio/decimal.ts`;
- archivos por tus con `idDelCliente`, `sinMetadatos` y carpeta declarada por la entidad;
- transiciones con `FOR UPDATE` y `version`;
- avisos por email por el outbox, con su consumidor desde el primer evento (N-031);
- proyecciones que copian campos, nunca objetos de Prisma.

**Opciones y precio (reglas 1, 3 y 4).** Hay dos tipos de opción:
- **Libre:** foto o link, precio orientativo opcional, medidas y notas. Elegirla no cambia el presupuesto ni genera un cobro (CA-2.4).
- **Del catálogo:** producto, cantidad y precio de venta unitario congelado al ofrecerla. Elegirla crea una **venta** en ARS, con un pago único por el total. Ese pago usa el circuito de la 004: comprobante, validación de Administración y recibo de la serie `REC` compartida (N-050). No toca cuotas, el plan ni la cuenta de la 012.

  La venta guarda el costo unitario del producto al momento de la elección. El margen es `total − costo` y se calcula con decimal exacto.

**Lista de compras (regla 5).** No se guarda: una función pura consolida cuatro orígenes, cada uno con un estado `POR_COMPRAR`, `COMPRADO` o `ENTREGADO`:
- los pedidos aprobados, comprados y entregados de la 009;
- las selecciones elegidas, con su estado de compra (lo marca la Arquitecta, con la vía de CA-2.4);
- las ventas del catálogo, que van dentro de su elección;
- las compras directas del cliente, que son entregas `DIRECTA` de la 009.

**Visitas de compras (RF-5):**
- es una entidad propia, con fecha, duración, lugar y lista;
- la Arquitecta la ve en su agenda (`GET /visitas-compras?desde&hasta`, que la web combina con `/agenda`) y en Google Calendar, por outbox, igual que las entregas de la 009;
- el cliente la ve en su portal y recibe un email con la lista;
- un barrido horario manda el recordatorio de 24 h.

**Avisos:** solo por email hasta la 018 (regla 6), con dos consumidores:
- `terminaciones-avisos`: selección enviada, recordatorio, vencida, elección, comentario y visitas;
- `catalogo-estudio-avisos`: venta para pagar, comprobante subido o rechazado y pago validado.

El PDF del recibo lo arma `catalogo-estudio-recibos`.

**En la web:**
- `/catalogo-estudio` para la Arquitecta;
- `/obras/[id]/terminaciones` para la Arquitecta, y en lectura sin precios para el Diseñador;
- `/mi-obra/terminaciones` para el cliente: muestrario mobile-first, elegir, comentar, pagar y ver visitas;
- la vista "Ventas del catálogo" en el panel de cobros de Administración;
- la lista consolidada en la pestaña Materiales;
- las visitas en `/agenda`.

## 2. Contexto técnico
- **Lenguaje / versión:** TypeScript; NestJS 11 ESM + Prisma 7 (adapter-pg) en el backend, Next.js 16 + React 19 en la web.
- **Dependencias principales:**
  - zod y `@nestjs/outbox` (global);
  - BullMQ (`upsertJobScheduler`, como `diseno/avisos/barrido.ts`);
  - tus y sharp vía `archivos/imagenes.ts` (`sinMetadatos`) y la miniatura automática de `archivos.service.ts:175-215`; `ArchivosService.abrir` (`:262`);
  - `NOTIFICADOR`, `RELOJ`;
  - `presupuestos/dominio/decimal.ts` (`multiplicar`, `restar`, `centavos`, `texto`);
  - `numeracion/numeracion.ts` (`siguienteNumeroDe`, tipo `REC`);
  - `GeneradorPdf` y `workers/pdf/plantillas/recibo-oscura.ts` (`plantillaRecibo` con `concepto`, como `gastos-cliente/movimientos/recibos.service.ts`);
  - `AccesoObras` (`obras/acceso.ts:29`) y `AccesoCobros.exigirTitularOCompleto` (`cobros/acceso.ts:44-60`);
  - `carpetaDeCliente` (`archivos/archivos.service.ts:21`).

  **Ninguna nueva.**
- **Almacenamiento:**
  - PostgreSQL: una migración aditiva `20261228070000_terminaciones_catalogo`, con tablas y enums nuevos más un `UPDATE` de permisos (§5);
  - archivos por `AlmacenamientoPort`:
    - fotos de opciones, comprobantes y recibos de ventas en la carpeta del cliente (`cliente-<clienteId>`, "Comprobantes y recibos" de `permisos.md` §2);
    - fotos de productos en la carpeta `catalogo-estudio`, porque no son de ningún cliente (hook `carpeta`, como `legajos` H22).
- **Testing:**
  - Vitest: unit al lado del código, más `test/arquitectura/serializadores.spec.ts` y `openapi-ids.spec.ts`;
  - e2e con Testcontainers (`crearAppDePrueba`, apoyo nuevo `test/e2e/apoyo/terminaciones.ts`);
  - Playwright en la web (proyecto `movil`, Pixel 7).
- **Código existente afectado:**
  - `prisma/schema.prisma`: modelos y enums nuevos. Relaciones inversas en `Obra` (`:1130`, junto a `cuentasCliente` `:1173`), `Cliente` (`:381`), `Usuario` (`:86`) y `Archivo` (`:513-547`). Se reutilizan `MedioPago` (`:937`) y la numeración `REC`.
  - `prisma/migrations/20261228070000_terminaciones_catalogo/migration.sql`: nueva.
  - `src/modules/permisos/matriz-base.ts:162-166`: `parcial: { CLIENTE: ['APROBAR'] }` en `catalogo-estudio-ventas`, con un comentario (N-060).
  - `src/app.module.ts:33,63`: importa `CatalogoEstudioModule` y `TerminacionesModule`.
  - `src/modules/google-calendar/google-calendar.service.ts`:
    - consumidores nuevos de `terminaciones.visita-*` (después de `:458`), con el mismo esquema que las entregas (`:389-458`);
    - `alConectar` (`:365-387`) también publica las visitas futuras.
  - `src/modules/auditoria/auditoria.service.ts:149`: acciones nuevas en un bloque "Spec 013".
  - `src/common/errores/codigos.ts:339-396`: códigos nuevos en un bloque "Spec 013".
  - `src/common/puertos.ts:119` (`TipoMensaje`) y `src/modules/notificaciones-basicas/plantillas.ts` (después de `REPOSICION_FONDO_CLIENTE`, `:1017`): plantillas nuevas.
  - `src/config/entorno.ts` (después de `GASTOS_CLIENTE_ARCHIVO_MAX_BYTES`, `:220-225`): dos variables.
  - `test/arquitectura/serializadores.spec.ts:64`: dos bloques nuevos.
  - `test/e2e/openapi.e2e-spec.ts:251-262` (exclusiones de rutas de obras) y `openapi.json`.
  - Web:
    - `app/(estudio)/obras/[id]/carpeta.tsx:40-44,155` (enlaces);
    - `app/(estudio)/mi-obra/mi-obra.tsx` (enlace con pendientes);
    - `components/cabecera.tsx:31-37` (portal: "Terminaciones");
    - `app/(estudio)/agenda/agenda.tsx:103,133` (suma las visitas);
    - `app/(estudio)/administracion/cobros/panel.tsx` (vista nueva);
    - `components/materiales/materiales-obra.tsx` (bloque de lista consolidada);
    - `lib/subidas.ts:121-153`, `lib/perfiles.ts`, `lib/api/schema.d.ts`, `lib/api/tipos.ts`.
  - **Sin cambios:**
    - el módulo `materiales` de la 009 (la lista lee sus tablas, sin tocar su API ni su `listaCompras`);
    - `gastos-cliente` (CA-5.2 usa sus flujos tal cual);
    - `cobros/*` de la 004 (no se tocan cuotas, comprobantes, pagos ni recibos);
    - `agenda/*` de la 002 (no se agrega un `MotivoCita`);
    - `obras/consultas/pestanas.ts` (no hay pestaña nueva, H19);
    - `src/modules/catalogo` (catálogo de trabajos de la 003).

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|---|---|---|
| I. El flujo arranca con el pago | Sí | Selecciones, ventas y visitas cuelgan de una obra, que existe recién después de la seña. Las ventas sin obra quedan fuera (spec §8). |
| II. Visibilidad en el backend | Sí | Cada perfil recibe una proyección distinta, armada en el backend (§6.9): <br>- **cliente:** precio de venta y precio orientativo, nunca costo, margen, proveedor ni id del producto; solo lo que se le ofreció (CA-4.1: no hay endpoint de catálogo para el cliente); <br>- **Diseñador:** selecciones de sus obras (`AccesoObras`: `disenadorId`) sin ningún precio ni venta; <br>- **Administración:** ventas y cobros; <br>- **Contratista y Sis:** 403 por la matriz. <br>Una obra ajena da 404. El contacto Solo lectura recibe 403 al elegir, comentar o pagar (guard, más `exigirTitularOCompleto`). Las respuestas traen `puedo{…}` calculado en el backend. |
| III. La arquitecta aprueba | Sí | Solo la Arquitecta crea selecciones, ofrece productos, gestiona el catálogo, reabre, marca compras y agenda visitas. La elección del cliente queda registrada con usuario, fecha y contexto. |
| IV. Trazabilidad | Sí | Selecciones y opciones no se borran (las opciones son inmutables, H3). Cada transición de la selección queda en `cambios_seleccion`. Ventas y pagos no se borran: solo cambian de estado, con motivo. Los comentarios son inmutables. Auditoría de alta y edición de productos (precio y costo, antes y después), elección, reapertura, cancelación, compra, pagos, validaciones y visitas, con IP y User-Agent. Máquinas explícitas en `estados.md` (§14). |
| V. API primero | Sí | Todo en OpenAPI, también fotos, comprobantes y el PDF del recibo. La agenda combinada se arma con dos endpoints documentados (N-062). |
| VI. Mobile-first e ids del cliente | Sí | Las altas aceptan uuid del cliente y son idempotentes: producto, selección y opciones, comentario, pago, pago manual y visita. Todas las tablas tienen `updated_at`. El muestrario, elegir y pagar del cliente se diseñan primero para celular. |
| VII. Contexto argentino | Sí | Venta en pesos (regla 4). Transferencia con comprobante o efectivo con recibo firmado. Recibo interno `REC`, misma serie que la 004 (MVP §18.2). Decimal exacto. Día de Argentina para fechas límite y "no futura". |
| VIII. Configurable | No (parcial) | Días de anticipación del recordatorio y tamaño de archivo van por variable de entorno hasta la 020, como N-010 y N-054. Los cambios de precio o costo de un producto aplican hacia adelante: no tocan opciones ya ofrecidas ni ventas creadas (N-064). |
| IX. Almacenamiento intercambiable | Sí | Todo por `AlmacenamientoPort` vía tus; la carpeta la declara la entidad. |
| X. Simple e identidad | Sí | Una acción principal por pantalla: <br>- cliente: "Elegir" con `Deslizar` y "Pagar"; <br>- Arquitecta: "Nueva selección" y "Agendar visita"; <br>- Administración: "Validar". <br>Muestrario de fichas (MVP §21.2) con bordes de 1px y sin radio. Lenguaje llano ("Elegí antes del 15/1", "Para pagar"). Áreas de 44 px. |
| XI. Calidad | Sí | Tests de tabla para las máquinas (selección, compra, venta, pago, visita), margen y total, consolidación de la lista y recordatorios. Un e2e por RF, más visibilidad, concurrencia y migración de permisos. Playwright en celular. Nada fuera del MVP: sin stock, carrito, clientes sin obra ni USD (spec §8). |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
  ARQ[Arquitecta] -- productos + fotos tus --> CE[catalogo-estudio]
  ARQ -- selecciones 2-4 opciones / prórroga / cancelar / reabrir / compra --> TE[terminaciones]
  ARQ -- visitas de compras --> TE
  CLI[Cliente o contacto Completo] -- elegir / comentar --> TE
  TE -- VENTAS_CATALOGO.ofrecer / crearVenta / anular (tx) --> CEP[CatalogoEstudioPuertosModule]
  CEP --> TC[(productos, ventas, líneas, pagos)]
  CLI -- comprobante tus + pago --> CE
  ADM[Administración] -- validar / rechazar / pago manual --> CE
  CE -- REC + outbox pago-validado --> RE[catalogo-estudio-recibos: PDF]
  CE -- outbox catalogo-estudio.* --> AVC[catalogo-estudio-avisos: email]
  TE -- outbox terminaciones.* --> AVT[terminaciones-avisos: email]
  TE -- outbox visita-* --> GC[google-calendar]
  TE -. lee pedidos y entregas DIRECTA .-> MAT[(tablas de la 009)]
  BAR[barrido horario] -- recordatorios y vencidas --> TE
```

**`src/modules/catalogo-estudio/`**
- `dominio/` (funciones puras, tests de tabla):
  - **`margen.ts`:**
    - `margen(precio, costo)` devuelve `{monto, porcentaje}`; porcentaje = `(precio − costo) / precio`, con 2 decimales, y `null` si el precio es 0;
    - `totalLinea(cantidad, precioUnitario)` = `centavos(multiplicar)`, con redondeo como los subtotales de la 003;
    - `totales(lineas)` devuelve `{total, costo, margen}`.
  - **`estados.ts`** (máquinas con `Resultado`, como `gastos-cliente/dominio/estados.ts`):
    - venta: `COBRAR` (sistema, al validar un pago, desde POR_COBRAR) y `ANULAR` (Arquitecta vía reapertura, desde POR_COBRAR y sin pago SUBIDO o VALIDADO);
    - pago: `VALIDAR` y `RECHAZAR` (Administración, desde SUBIDO).
- **`acceso.ts`:**
  - `exigirArquitecta`, `exigirAdministracion`, `exigirEstudio`;
  - `ventaConObra(u, ventaId)`: `AccesoObras.obra` da 404 si la obra es ajena;
  - `exigirClienteQueDecide(u, clienteId)` (copia de `gastos-cliente/acceso.ts`);
  - `rol(u)`: `'ARQ' | 'ADM' | 'CLI' | null`.
- `productos/`: `productos-catalogo-estudio.controller.ts` (clase `ProductosCatalogoEstudioController`) y `productos.service.ts` (alta, edición con versión, lista y foto).
- `ventas/`:
  - `ventas-catalogo-estudio.controller.ts` (`VentasCatalogoEstudioController`): lista del estudio, detalle, pagar y pago manual;
  - `pagos-venta-catalogo.controller.ts` (`PagosVentaCatalogoController`): panel, validar, rechazar, comprobante y recibo;
  - `ventas.service.ts` y `pagos.service.ts`;
  - `recibos.service.ts` (consumidor `catalogo-estudio-recibos`, copia de `gastos-cliente/movimientos/recibos.service.ts`).
- `vistas.ts` y `respuestas.ts`: proyecciones por rol y esquemas `strictObject`.
- `esquemas.ts`: cuerpos zod; montos con la regex de `cobros/comprobantes/esquemas.ts:5-9`.
- **`archivos/registro.ts`** (§6.2):
  - `exigirFotoProducto`, `exigirComprobanteVenta`;
  - `catalogo-venta-recibo`, solo interna.
- `eventos.ts` y `avisos/avisos.service.ts` (consumidor `catalogo-estudio-avisos`).
- `parametros.ts`: `ParametrosCatalogoEstudio` (bytes por archivo).
- **`puertos/ventas-catalogo.real.ts`:** implementa `VentasCatalogoPort` (§6.6).
- **`catalogo-estudio-puertos.module.ts`:** provee `VentasCatalogoReal` y exporta `VENTAS_CATALOGO` (`useExisting`). Solo depende de Prisma, la configuración, el outbox y la auditoría (globales), como `GastosClientePuertosModule`.
- **`catalogo-estudio.module.ts`:** importa `CatalogoEstudioPuertosModule`, `ObrasModule`, `ArchivosModule`, `ClientesModule` y `PdfModule`. Provee `AccesoCobros` y `DocumentoService`, como la 012.

**`src/modules/terminaciones/`**
- `dominio/`:
  - **`estados.ts`:**
    - selección: `ELEGIR` (cliente, desde ABIERTA, también vencida, H4), `CANCELAR` (Arquitecta, desde ABIERTA, con motivo; final) y `REABRIR` (Arquitecta, desde ELEGIDA con compra POR_COMPRAR, con motivo, H5);
    - compra de la elección: POR_COMPRAR → COMPRADO → ENTREGADO, solo hacia adelante y con salto permitido;
    - visita: `MODIFICAR` y `CANCELAR` (desde AGENDADA).
  - **`opciones.ts`:** `validarOpciones(opciones)`:
    - de 2 a 4;
    - a lo sumo una recomendada;
    - libre: `titulo` y (`fotoId` o `link`), sin `cantidad`;
    - del catálogo: `productoId` y `cantidad > 0`, sin foto, link ni precio orientativo (H2, H6).
  - **`lista.ts`:** `consolidar({pedidos, elecciones, directas})` devuelve `{items, resumen{porComprar, comprado, entregado}}` con este mapeo (N-061):
    - pedido: APROBADO → POR_COMPRAR, COMPRADO → COMPRADO, ENTREGADO → ENTREGADO (PEDIDO y RECHAZADO quedan fuera);
    - entrega DIRECTA: EN_TRANSITO y CON_FALTANTES → COMPRADO, RECIBIDO → ENTREGADO (CANCELADA queda fuera);
    - elección: su `estado_compra`.
    - Orden: estado, después fecha.
  - **`recordatorio.ts`:**
    - `debeRecordarSeleccion(s, hoy, dias)`: ABIERTA, sin marca, `fecha_limite − dias ≤ hoy ≤ fecha_limite`;
    - `debeAvisarVencida(s, hoy)`: ABIERTA, sin marca, `hoy > fecha_limite`;
    - `debeRecordarVisita(v, ahora)`: AGENDADA, sin marca, `inicio − 24 h ≤ ahora < inicio` y `inicio − programada_en > 24 h`, como `recordatorio.processor.ts` de la 002, que no recuerda si falta menos de un día.
  - **`obra.ts`:** reexporta `ESTADOS_CON_MOVIMIENTO` de `gastos-cliente/dominio/obra.ts` (H11).
- **`acceso.ts`:**
  - `obraConTerminaciones(u, obraId)`: `AccesoObras.obra`; ADMINISTRACION recibe 403 (H15);
  - `rol(u)`: `'ARQ' | 'DIS' | 'CLI' | null`;
  - `exigirClienteQueDecide`.
- **`transiciones.ts`:**
  - `bloquearObraCompartida` (`FOR SHARE`);
  - `bloquearSeleccion` y `bloquearVisita` (`FOR UPDATE` + `version`);
  - `registrarCambio(tx, seleccionId, de, a, …)`.
- `selecciones/`: `selecciones-terminaciones.controller.ts` (`SeleccionesTerminacionesController`) y `selecciones.service.ts` (crear, vista por obra, detalle, prórroga, cancelar, elegir, reabrir, comentar, compra, foto de opción).
- `visitas/`: `visitas-compras.controller.ts` (`VisitasComprasController`) y `visitas.service.ts`.
- `lista/`: `lista-compras-obra.controller.ts` (`ListaComprasObraController`) y `lista.service.ts`. Lee `pedidoMaterialTarea` y `entregaMaterial` (tipo DIRECTA) en solo lectura, como `google-calendar` lee entregas.
- `avisos/avisos.service.ts` (consumidor `terminaciones-avisos`) y **`avisos/barrido.ts`**:
  - `BarridoTerminaciones` y `TrabajosTerminaciones`, en la cola `terminaciones`, patrón `'20 * * * *'` en `America/Argentina/Buenos_Aires`;
  - copia de `diseno/avisos/barrido.ts`, con marcas condicionales (`updateMany … WHERE marca IS NULL`).
- `archivos/registro.ts`: `terminaciones-opcion-foto` (§6.2) y `exigirFotoOpcion`.
- `vistas.ts`, `respuestas.ts`, `esquemas.ts`, `eventos.ts`, `parametros.ts` (`ParametrosTerminaciones`: días de recordatorio y bytes).
- **`terminaciones.module.ts`:** importa `CatalogoEstudioPuertosModule`, `ObrasModule`, `ArchivosModule`, `ClientesModule` y `BullModule.registerQueue({ name: 'terminaciones' })`. Provee `AccesoCobros`.

**Cambios en módulos existentes:**
- `google-calendar`: consumidores de visitas;
- `permisos/matriz-base.ts`: parcial del cliente;
- registro de auditoría, errores, plantillas, entorno y `app.module`.

## 5. Modelo de datos
Una migración `20261228070000_terminaciones_catalogo`, solo aditiva:
- tablas y enums nuevos;
- FK `RESTRICT`, CHECK en SQL, `created_at` y `updated_at`;
- ids que aceptan el uuid del cliente.

No cambia ninguna tabla existente; las relaciones inversas son solo de Prisma. Al final, la migración de datos de permisos, con el patrón de `20261228020000_permisos_base_27_12`:

```sql
-- Spec 013 (N-060): el cliente y sus contactos eligen terminaciones (APROBAR); respeta lo que Sis editó.
UPDATE "permisos" SET "permitido" = true, "updated_at" = now()
  WHERE "recurso" = 'catalogo-estudio-ventas' AND "accion" = 'APROBAR'
    AND "perfil" IN ('CLIENTE', 'CONTACTO') AND "editable" = true;
```

**Enums:**
- `categoria_producto` (BANO, COCINA, ILUMINACION, ACCESORIOS, REVESTIMIENTOS);
- `estado_producto` (ACTIVO, INACTIVO);
- `estado_venta` (POR_COBRAR, COBRADA, ANULADA);
- `estado_pago_venta` (SUBIDO, VALIDADO, RECHAZADO);
- `estado_seleccion` (ABIERTA, ELEGIDA, CANCELADA);
- `estado_compra_eleccion` (POR_COMPRAR, COMPRADO, ENTREGADO);
- `via_compra_eleccion` (ESTUDIO, CUENTA_CLIENTE, COMPRA_DIRECTA, CATALOGO);
- `estado_visita_compras` (AGENDADA, CANCELADA).

Se reutiliza `MedioPago`.

| Tabla (modelo) | Campos clave | Notas |
|---|---|---|
| `productos_catalogo` (`ProductoCatalogo`) | `nombre varchar(200)`, `descripcion varchar(1000)?`, `categoria`, `medidas varchar(200)?`, `precio_venta numeric(14,2) CHECK > 0`, `costo numeric(14,2) CHECK ≥ 0`, `proveedor varchar(200)`, `estado` DEFAULT ACTIVO, `creado_por`, `version` | CA-3.1. Solo en ARS (regla 4). Índices `(estado, categoria)` y `lower(nombre)`. |
| `fotos_producto_catalogo` (`FotoProductoCatalogo`) | `producto_id` FK, `archivo_id` UNIQUE FK, `orden smallint` | Hasta 8 por producto (H17), controlado en `alTerminar`. Quitar una foto borra la fila, no el archivo. Índice `(producto_id, orden)`. |
| `ventas` (`Venta`) | `obra_id` FK, `cliente_id` FK, `total numeric(14,2) CHECK > 0`, `costo numeric(14,2) CHECK ≥ 0`, `estado` DEFAULT POR_COBRAR, `creada_por` (quien eligió), `cobrada_en?`, `anulada_por?`, `anulada_en?`, `motivo_anulacion?`, `version` | CA-4.2 y CA-4.3. CHECK: <br>- `COBRADA` ⇔ `cobrada_en IS NOT NULL`; <br>- `ANULADA` ⇔ `anulada_en IS NOT NULL AND motivo_anulacion IS NOT NULL`. <br>El margen se calcula (`total − costo`). `cliente_id` y las líneas dejan lista la evolución a e-commerce (regla 2); `obra_id` es NOT NULL en el MVP. Índices `(obra_id)`, `(estado, created_at)`. |
| `lineas_venta` (`LineaVenta`) | `venta_id` FK, `producto_id` FK, `descripcion varchar(200)` (copia del nombre), `cantidad numeric(10,2) CHECK > 0`, `precio_unitario numeric(14,2)`, `costo_unitario numeric(14,2)` | Hoy, una línea por venta. El precio unitario es el congelado de la opción y el costo, el del producto al momento de elegir (N-064). |
| `pagos_venta` (`PagoVenta`) | `venta_id` FK, `estado`, `monto numeric(14,2) CHECK > 0`, `fecha date`, `fecha_acreditacion date?`, `medio`, `comprobante_archivo_id` UNIQUE NOT NULL, `subido_por`, `revisado_por?`, `revisado_en?`, `motivo_rechazo?`, `recibo_numero?` UNIQUE, `recibo_pdf_key?`, `recibo_emitido_en?`, `version` | CHECK: <br>- `VALIDADO` ⇔ `fecha_acreditacion IS NOT NULL AND recibo_numero IS NOT NULL`; <br>- `RECHAZADO` ⇒ `motivo_rechazo IS NOT NULL`. <br>**Índice único parcial `(venta_id) WHERE estado IN ('SUBIDO','VALIDADO')`**: un solo pago vivo por venta (H7). `monto` = total de la venta. Índice `(estado)` para el panel. |
| `selecciones` (`Seleccion`) | `obra_id` FK, `ubicacion varchar(120)` (ítem o ambiente, H1), `titulo varchar(200)`, `descripcion varchar(1000)?`, `fecha_limite date`, `estado` DEFAULT ABIERTA, `opcion_elegida_id?`, `elegida_por?`, `elegida_en?`, `estado_compra?`, `via_compra?`, `compra_actualizada_por?`, `compra_actualizada_en?`, `venta_id?` UNIQUE FK `ventas`, `cancelada_por?`, `cancelada_en?`, `motivo_cancelacion?`, `recordatorio_enviado_en?`, `vencimiento_avisado_en?`, `creada_por`, `version` | FK compuesta `(id, opcion_elegida_id)` → `opciones_seleccion(seleccion_id, id)`: la opción elegida es de la misma selección. CHECK: <br>- `ELEGIDA` ⇔ `opcion_elegida_id IS NOT NULL AND estado_compra IS NOT NULL`; <br>- `CANCELADA` ⇒ `motivo_cancelacion IS NOT NULL`; <br>- `estado_compra <> 'POR_COMPRAR'` ⇒ `via_compra IS NOT NULL`. <br>Índices `(obra_id, estado)` y `(estado, fecha_limite)` para el barrido. |
| `opciones_seleccion` (`OpcionSeleccion`) | `seleccion_id` FK, `orden smallint CHECK 1..4`, `titulo varchar(200)`, `foto_archivo_id?` UNIQUE FK, `link varchar(500)?`, `precio_orientativo numeric(14,2)? CHECK > 0`, `medidas varchar(200)?`, `notas varchar(1000)?`, `recomendada bool`, `producto_id?` FK, `cantidad numeric(10,2)?`, `precio_venta numeric(14,2)?` | UNIQUE `(seleccion_id, orden)` y `(seleccion_id, id)` (para la FK compuesta). Índice único parcial `(seleccion_id) WHERE recomendada`. CHECK: <br>- `producto_id IS NULL` ⇔ `cantidad IS NULL AND precio_venta IS NULL`; <br>- `producto_id IS NOT NULL` ⇒ `foto_archivo_id`, `link` y `precio_orientativo` NULL; <br>- `producto_id IS NULL` ⇒ `foto_archivo_id IS NOT NULL OR link IS NOT NULL`. <br>Inmutable (H3). |
| `cambios_seleccion` (`CambioSeleccion`) | `seleccion_id`, `de estado_seleccion?`, `a estado_seleccion`, `opcion_id?`, `estado_compra?`, `motivo?`, `usuario_id` | Historial de transiciones (Constitución IV), como `CambioEstadoPedido`. Índice `(seleccion_id, created_at)`. |
| `comentarios_seleccion` (`ComentarioSeleccion`) | `seleccion_id`, `autor_id`, `texto varchar(1000)` | Inmutable (H16). Índice `(seleccion_id, created_at)`. |
| `visitas_compras` (`VisitaCompras`) | `obra_id` FK, `inicio timestamptz`, `duracion_min int CHECK 15..480` DEFAULT 120, `lugar varchar(300)`, `lista varchar(200)[] CHECK cardinality 1..30`, `estado` DEFAULT AGENDADA, `programada_en timestamptz`, `recordatorio_enviado_en?`, `cancelada_por?`, `cancelada_en?`, `motivo_cancelacion?`, `google_event_id?`, `creada_por`, `version` | CHECK `CANCELADA` ⇒ `motivo_cancelacion IS NOT NULL`. `programada_en` cambia en cada modificación y vuelve nulo `recordatorio_enviado_en`. Índices `(obra_id, inicio)` y `(estado, inicio)`. |

**Relaciones inversas:**
- `Obra.selecciones`, `Obra.ventas`, `Obra.visitasCompras`;
- `Cliente.ventas`;
- `Usuario`: una relación con nombre por cada columna de usuario;
- `Archivo`: `foto_producto_catalogo`, `opcion_seleccion_foto` y `pago_venta_comprobante`, 1-1 con nombre.

No hay datos para migrar, salvo el `UPDATE` de permisos.

## 6. Contratos / interfaces
Todo bajo `/api/v1`, con `version` en las transiciones. Errores comunes:
- versión vieja: 409 `SELECCION_MODIFICADA`, `PRODUCTO_MODIFICADO`, `PAGO_VENTA_MODIFICADO` o `VISITA_MODIFICADA`;
- transición no permitida u obra en un estado que no admite la acción: 409 `TRANSICION_INVALIDA`;
- forma inválida: 400 `VALIDACION`.

Montos en texto con dos decimales. Etiquetas OpenAPI: `catalogo-estudio` y `terminaciones`.

### 6.1 Catálogo (RF-3)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `GET /catalogo-estudio/productos?categoria&estado&q` | `catalogo-estudio-ventas/LEER` + ARQUITECTA | `[{id, nombre, descripcion, categoria, medidas, precioVenta, costo, margen{monto, porcentaje}, proveedor, estado, fotos[{archivoId, miniatura}], version}]` (CA-3.1, CA-3.2). Los demás perfiles reciben 403 (H15). |
| `POST /catalogo-estudio/productos` `{id, nombre, descripcion?, categoria, medidas?, precioVenta, costo, proveedor}` | EDITAR + ARQUITECTA | Alta ACTIVO, idempotente. Auditoría `CATALOGO_PRODUCTO_CREADO`. |
| `PATCH /catalogo-estudio/productos/{id}` `{version, …campos?, estado?}` | EDITAR + ARQUITECTA | Edita, activa o inactiva. Auditoría `CATALOGO_PRODUCTO_EDITADO` con antes y después de precio y costo. No toca opciones ofrecidas ni ventas (N-064). |
| `DELETE /catalogo-estudio/productos/{id}/fotos/{archivoId}` | EDITAR + ARQUITECTA | Quita la foto (H17). |
| `GET /catalogo-estudio/productos/{id}/fotos/{archivoId}?miniatura` | LEER + ARQUITECTA | Archivo o miniatura WebP (sin Content-Length, como `gastos.controller.ts:141`). |

### 6.2 Archivos (tus, `idDelCliente`)
| Entidad | `entidadId` | Quién | Qué |
|---|---|---|---|
| `catalogo-producto-foto` | producto | `catalogo-estudio-ventas/EDITAR` + ARQUITECTA | Imagen sin EXIF. Carpeta `catalogo-estudio`. `alTerminar` la suma al producto con el siguiente `orden`; si ya tiene 8: 422 `ARCHIVO_INVALIDO`. |
| `terminaciones-opcion-foto` | obra | EDITAR + ARQUITECTA; obra en `ESTADOS_CON_MOVIMIENTO` | Foto de una opción libre (imagen sin EXIF). Carpeta del cliente. Se referencia al crear la selección (`exigirFotoOpcion`: entidad, obra, subida por `u` y sin usar; si no, 422 `ARCHIVO_INVALIDO`). |
| `catalogo-venta-comprobante` | obra | `comprobantes-recibos/EDITAR` (cliente, más `exigirTitularOCompleto`) o `comprobantes-recibos/APROBAR` (Administración, pago manual) | Comprobante de transferencia o recibo firmado. Imagen o PDF. Carpeta del cliente. |
| `catalogo-venta-recibo` | obra | interna (`autorizar` siempre 403) | PDF del recibo. |

### 6.3 Selecciones (RF-1, RF-2, RF-4)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `GET /obras/{obraId}/terminaciones` | LEER; ARQ, DIS o CLI (Administración 403) | `{obra{id, nombre, estado}, selecciones[], visitas[] (sin la clave para DIS), puedo{crear, agendar}}`, con la proyección del rol (§6.7). Obra ajena: 404. |
| `POST /obras/{obraId}/selecciones` `{id, ubicacion, titulo, descripcion?, fechaLimite, opciones[{id?, titulo, fotoId?, link?, precioOrientativo?, medidas?, notas?, recomendada, productoId?, cantidad?}]}` | EDITAR + ARQUITECTA | Detalle en el cuadro siguiente. |
| `GET /selecciones/{id}` | LEER, con el alcance de la obra | Selección con opciones y `comentarios[]` (sin comentarios para DIS, H14). |
| `PATCH /selecciones/{id}/fecha-limite` `{version, fechaLimite}` | EDITAR + ARQUITECTA | Prórroga, solo en ABIERTA y con fecha ≥ hoy. Vuelve nulas las marcas de recordatorio y vencida. Auditoría. |
| `POST /selecciones/{id}/cancelar` `{version, motivo}` | EDITAR + ARQUITECTA | ABIERTA → CANCELADA, final. |
| `POST /selecciones/{id}/elegir` `{version, opcionId}` | `catalogo-estudio-ventas/APROBAR` + `exigirClienteQueDecide` | Detalle en el cuadro siguiente. |
| `POST /selecciones/{id}/reabrir` `{version, motivo}` | EDITAR + ARQUITECTA | ELEGIDA con `estado_compra = POR_COMPRAR` → ABIERTA (H5). Si tiene venta, `VENTAS_CATALOGO.anular`; si la venta tiene un pago SUBIDO o VALIDADO: 409 `VENTA_CON_COBRO`. Limpia la elección y `venta_id`, y registra en `cambios_seleccion`. Outbox `seleccion-reabierta` (email al titular). |
| `POST /selecciones/{id}/comentarios` `{id, texto}` | LEER; ARQUITECTA o `exigirClienteQueDecide` | CA-2.1. En ABIERTA o ELEGIDA. Idempotente. Outbox `comentario` (email a la otra parte, H16). |
| `POST /selecciones/{id}/compra` `{version, estado: 'COMPRADO'\|'ENTREGADO', via?}` | EDITAR + ARQUITECTA | CA-2.3, CA-2.4 y CA-6.1. Solo ELEGIDA y hacia adelante. `via` es obligatoria al salir de POR_COMPRAR en una opción libre (ESTUDIO, CUENTA_CLIENTE o COMPRA_DIRECTA); en una del catálogo es CATALOGO. No crea compras de la 009 ni gastos de la 012 (H9). Obra en cualquier estado salvo CANCELADA. Auditoría. |
| `GET /opciones-seleccion/{id}/fotos/{archivoId}?miniatura` | LEER, con el alcance de la obra | La foto propia de la opción o una foto del producto ofrecido. Cualquier otra: 404. El cliente nunca llega a productos que no se le ofrecieron (CA-4.1). |

**`POST …/selecciones`, paso a paso** (una transacción):
1. Obra con `FOR SHARE`, en `ESTADOS_CON_MOVIMIENTO`.
2. `fechaLimite` ≥ hoy en Argentina (si no, 400).
3. `validarOpciones` (400 `VALIDACION`).
4. Fotos con `exigirFotoOpcion`.
5. Para cada opción del catálogo, `VENTAS_CATALOGO.ofrecer(tx, productoId)`: el producto con `FOR SHARE` y ACTIVO (si no, 422 `PRODUCTO_INACTIVO`). Copia `titulo = nombre`, `medidas` y `precio_venta`.
6. Crea la selección ABIERTA, las opciones con `orden` según el arreglo y un `cambios_seleccion` (`de: null`).
7. Auditoría `TERMINACIONES_SELECCION_CREADA`; outbox `terminaciones.seleccion-enviada` (CA-1.2). Idempotente por `id`.

**`POST …/elegir`, paso a paso** (una transacción):
1. Obra con `FOR SHARE`, en `ESTADOS_CON_MOVIMIENTO`.
2. Selección con `FOR UPDATE` + versión. Tiene que estar ABIERTA, aunque esté vencida (H4); si no, 409.
3. La opción tiene que ser de esa selección (422 `OPCION_INVALIDA`).
4. Pasa a ELEGIDA, con `estado_compra = POR_COMPRAR`, `elegida_por/en` y `cambios_seleccion`.
5. Si la opción es del catálogo: `ventaId = VENTAS_CATALOGO.crearVenta(tx, {obraId, clienteId, productoId, descripcion, cantidad, precioUnitario: opcion.precio_venta, usuarioId})`. El costo unitario lo lee del producto, aunque esté INACTIVO: la oferta vale (H6). La venta encola `catalogo-estudio.venta-creada`. Se guarda `venta_id` y `via_compra = CATALOGO` (CA-4.2).
6. Auditoría `TERMINACIONES_ELECCION` con contexto; outbox `terminaciones.eleccion` (email a la Arquitecta).
7. Respuesta: la selección con la proyección del cliente (incluye `venta{id, total, estado}` si corresponde).

### 6.4 Ventas y cobro (RF-4)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `GET /catalogo-estudio/ventas?obraId&estado&desde&hasta` | LEER + ARQUITECTA o ADMINISTRACION | CA-4.3: `{ventas[{id, obra{id, nombre}, cliente{nombre}, lineas[{descripcion, cantidad, precioUnitario, costoUnitario}], total, costo, margen, estado, creadaEn, cobradaEn, recibo?}], resumen{total, costo, margen}}`, solo de ventas COBRADAS, para el contador. Al cliente: 403. |
| `GET /catalogo-estudio/ventas/{id}` | LEER, alcance de la obra | Proyección por rol: el cliente no ve costo ni margen (§6.7). |
| `POST /catalogo-estudio/ventas/{id}/pagos` `{id, fecha, comprobanteId}` | `comprobantes-recibos/EDITAR` + `exigirClienteQueDecide` | Venta POR_COBRAR con `FOR UPDATE`, obra en `ESTADOS_CON_MOVIMIENTO`, sin pago vivo (409 `PAGO_VENTA_EN_CURSO`, respaldado por el índice parcial). Crea un pago SUBIDO con `monto = total`, medio TRANSFERENCIA y fecha no futura. Idempotente. Auditoría `CATALOGO_COMPROBANTE_SUBIDO`; outbox `comprobante-subido`. |
| `GET /catalogo-estudio/pagos?estado=SUBIDO` | `comprobantes-recibos/APROBAR` | Panel de Administración: `[{pago, venta{id, total, descripcion}, obra{id, nombre}, cliente{nombre}}]`. |
| `POST /catalogo-estudio/pagos/{id}/validar` `{version, fechaAcreditacion}` | APROBAR + ADMINISTRACION | Detalle en el cuadro siguiente. |
| `POST /catalogo-estudio/pagos/{id}/rechazar` `{version, motivo}` | ídem | SUBIDO → RECHAZADO con motivo. La venta sigue POR_COBRAR y el cliente puede volver a subir. Outbox `comprobante-rechazado`. |
| `POST /catalogo-estudio/ventas/{id}/pagos-manuales` `{id, medio, fechaAcreditacion, adjuntoId}` | APROBAR + ADMINISTRACION | Efectivo con recibo firmado o transferencia sin comprobante del cliente (Constitución VII, H7). Nace VALIDADO con `REC`, con el mismo flujo que validar. |
| `GET /catalogo-estudio/pagos/{id}/comprobante` · `GET /catalogo-estudio/pagos/{id}/recibo` | LEER (`comprobantes-recibos` o `catalogo-estudio-ventas`), alcance de la obra; el Diseñador no | Archivo; PDF archivado o armado en el momento si el worker todavía no terminó (como `recibos.service.ts:152-169`). |

**Validar, paso a paso** (una transacción; orden de bloqueo venta → pago):
1. Venta con `FOR UPDATE`, después el pago: primero la versión (`PAGO_VENTA_MODIFICADO`), después el estado (409 `COMPROBANTE_YA_REVISADO`).
2. El pago pasa a VALIDADO con `fecha_acreditacion`, `revisado_por/en` y `recibo_numero = siguienteNumeroDe(tx, 'REC', año argentino)`.
3. La venta pasa a COBRADA (`cobrada_en`).
4. Auditoría `CATALOGO_PAGO_VALIDADO`.
5. Outbox `catalogo-estudio.pago-validado`, que consumen dos:
   - `catalogo-estudio-recibos`: PDF con `plantillaRecibo` (concepto "Venta del estudio: <descripción>", obra, medio, ARS) y guarda `recibo_pdf_key`;
   - `catalogo-estudio-avisos`: email `PAGO_VENTA_VALIDADO` con número de recibo.
6. Se permite en cualquier estado de la obra: la plata ya llegó (como N-017).

### 6.5 Visitas de compras (RF-5) y lista de compras (RF-6)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `POST /obras/{obraId}/visitas-compras` `{id, inicio, duracionMin?, lugar, lista: string[]}` | EDITAR + ARQUITECTA | CA-5.1. Obra con `FOR SHARE`, en `ESTADOS_CON_MOVIMIENTO`. `inicio` futuro. Lista de 1 a 30 líneas de hasta 200 caracteres. La web la precarga con las elecciones POR_COMPRAR. Queda AGENDADA, con `programada_en = ahora`. Idempotente. Auditoría `TERMINACIONES_VISITA_AGENDADA`. Outbox `terminaciones.visita-agendada`, que consumen: <br>- `terminaciones-avisos`: email `VISITA_COMPRAS_AGENDADA` con fecha, lugar y lista (CA-5.1b); <br>- `google-calendar`: evento "Visita de compras: <obra>". |
| `PATCH /visitas-compras/{id}` `{version, inicio?, duracionMin?, lugar?, lista?}` | EDITAR + ARQUITECTA | Solo AGENDADA. Renueva `programada_en`, vuelve nulo el recordatorio y encola `visita-modificada`: email `VISITA_COMPRAS_MODIFICADA` y Google mueve el evento. |
| `POST /visitas-compras/{id}/cancelar` `{version, motivo}` | EDITAR + ARQUITECTA | AGENDADA → CANCELADA. Outbox `visita-cancelada`: email al cliente y Google cancela el evento. |
| `GET /visitas-compras?desde&hasta` | LEER + ARQUITECTA | Agenda de la Arquitecta (N-062): `[{id, obra{id, nombre}, inicio, fin, lugar, lista, estado}]` sin canceladas, con el rango de `/agenda` (≤ 62 días). |
| `GET /obras/{obraId}/lista-compras` | LEER + ARQUITECTA | CA-6.1: `{items[{origen: 'PEDIDO'\|'ELECCION'\|'COMPRA_DIRECTA', id, descripcion, detalle, estado, via?, fecha?, venta?{id, total, estado}, enlace{pedidoId?\|seleccionId?\|entregaId?}}], resumen}` (`dominio/lista.ts`). Los demás perfiles reciben 403 (H8). |

CA-5.2 no lleva endpoint nuevo. Desde la visita, la web enlaza:
- para la Arquitecta, "Cargar gasto del cliente" (`/obras/[id]/gastos`, 012);
- para el cliente, "Registrar compra directa" (`/mi-obra/entregas`, 009).

### 6.6 Puerto `VENTAS_CATALOGO` (terminaciones → catálogo)
```ts
// catalogo-estudio/puertos/ventas-catalogo.ts
export const VENTAS_CATALOGO = 'VentasCatalogoPort';
export interface VentasCatalogoPort {
  /** Al ofrecer (CA-4.1): producto ACTIVO con FOR SHARE, o 422 PRODUCTO_INACTIVO. */
  ofrecer(tx: Prisma.TransactionClient, productoId: string):
    Promise<{ nombre: string; medidas: string | null; precioVenta: string }>;
  /** Al elegir (CA-4.2): venta POR_COBRAR con una línea; encola venta-creada. */
  crearVenta(tx: Prisma.TransactionClient, v: { obraId: string; clienteId: string;
    productoId: string; descripcion: string; cantidad: string; precioUnitario: string;
    usuarioId: string; contexto?: ContextoPeticion }): Promise<string>;
  /** Al reabrir (H5): ANULADA con motivo; 409 VENTA_CON_COBRO si hay pago SUBIDO o VALIDADO. */
  anular(tx: Prisma.TransactionClient, ventaId: string, motivo: string,
    usuarioId: string): Promise<void>;
  /** Para las vistas y la lista: estado, total y recibo por venta. */
  resumen(ventaIds: string[]): Promise<Map<string, { estado: EstadoVenta;
    total: string; pagoVivo: EstadoPagoVenta | null; recibo: string | null }>>;
}
```
Orden de bloqueo: obra (`FOR SHARE`) → selección → producto (`FOR SHARE`) o venta (`FOR UPDATE`) → pago. El catálogo nunca bloquea selecciones.

### 6.7 Proyecciones
- **Opción:**
  - para ARQ: `{id, orden, titulo, medidas, notas, recomendada, link, precioOrientativo, fotos[{archivoId, miniatura}], delCatalogo, cantidad, precioVenta, total, producto{id, nombre, costo, margen, estado}?}`;
  - para CLI, lo mismo sin `producto`;
  - para DIS, sin `link` de compra y sin ningún precio (`precioOrientativo`, `precioVenta`, `total`).
- **Selección:** `{id, ubicacion, titulo, descripcion, fechaLimite, vencida, estado, opciones[], opcionElegidaId, elegidaEn, estadoCompra, via, venta?{id, total, estado, pago?{id, estado, motivo, recibo?{numero, emitidoEn}}}, motivoCancelacion, comentarios?[{id, autor{nombre, rol}, texto, creadoEn}], puedo{elegir, comentar, pagar, prorrogar, cancelar, reabrir, marcarCompra}, version}`. DIS no recibe `venta`, `via` ni `comentarios`.
- **Venta:** para ARQ y ADM con `costo` y `margen`; para CLI, `{id, descripcion, cantidad, total, estado, pagos[]}`.
- **Visita:** `{id, inicio, fin, lugar, lista, estado, pasada, motivo, version}`.
- En ninguna respuesta al cliente van ids de usuarios internos, proveedor, costo, margen ni `productoId`.
- Fechas con `aDia(...)`; nunca `Decimal` ni modelos de Prisma.

### 6.8 Eventos (outbox), avisos, auditoría y errores
Claves: `terminaciones-obra-<obraId>` y `venta-<ventaId>` (N-022). Payloads solo con ids.

| Tópico | Consumidores | Aviso (email hasta la 018) |
|---|---|---|
| `terminaciones.seleccion-enviada` | `terminaciones-avisos` | `SELECCION_ENVIADA` al titular: título, fecha límite, enlace a `/mi-obra/terminaciones` (CA-1.2). |
| `terminaciones.eleccion` | `terminaciones-avisos` | `SELECCION_ELEGIDA` a la Arquitecta que la creó. |
| `terminaciones.seleccion-reabierta` | `terminaciones-avisos` | `SELECCION_REABIERTA` al titular, con motivo. |
| `terminaciones.comentario` | `terminaciones-avisos` | `COMENTARIO_SELECCION` a la Arquitecta (si comenta el cliente) o al titular (si comenta la Arquitecta). |
| `terminaciones.visita-agendada` / `-modificada` / `-cancelada` | `terminaciones-avisos`, `google-calendar` | `VISITA_COMPRAS_AGENDADA`, `VISITA_COMPRAS_MODIFICADA` y `VISITA_COMPRAS_CANCELADA` al titular, con fecha, lugar y lista. |
| `catalogo-estudio.venta-creada` | `catalogo-estudio-avisos` | `VENTA_PARA_PAGAR` al titular: producto, total y enlace para pagar. |
| `catalogo-estudio.comprobante-subido` | `catalogo-estudio-avisos` | `COMPROBANTE_VENTA_SUBIDO` a Administración activa. |
| `catalogo-estudio.comprobante-rechazado` | `catalogo-estudio-avisos` | `COMPROBANTE_VENTA_RECHAZADO` a quien lo subió y al titular. |
| `catalogo-estudio.pago-validado` | `catalogo-estudio-recibos`, `catalogo-estudio-avisos` | PDF y `PAGO_VENTA_VALIDADO` a quien lo subió y al titular. |

**Barrido horario** (`terminaciones`, sin outbox, marcas condicionales; obras en PENDIENTE_DE_INICIO o EN_CURSO):
- `SELECCION_RECORDATORIO` al titular, `TERMINACIONES_DIAS_RECORDATORIO` días antes de la fecha límite (CA-2.2);
- `SELECCION_VENCIDA` a la Arquitecta al pasar la fecha sin respuesta (CA-2.2);
- `VISITA_COMPRAS_RECORDATORIO` al titular 24 h antes (CA-5.1b).

Si quien recibe el aviso es quien hizo la acción, no se le manda (H10).

**Auditoría nueva:**
- catálogo: `CATALOGO_PRODUCTO_CREADO`, `CATALOGO_PRODUCTO_EDITADO`, `CATALOGO_VENTA_CREADA`, `CATALOGO_VENTA_ANULADA`, `CATALOGO_COMPROBANTE_SUBIDO`, `CATALOGO_PAGO_VALIDADO`, `CATALOGO_COMPROBANTE_RECHAZADO`, `CATALOGO_PAGO_MANUAL`;
- terminaciones: `TERMINACIONES_SELECCION_CREADA`, `TERMINACIONES_SELECCION_PRORROGADA`, `TERMINACIONES_SELECCION_CANCELADA`, `TERMINACIONES_ELECCION`, `TERMINACIONES_SELECCION_REABIERTA`, `TERMINACIONES_COMPRA_ACTUALIZADA`, `TERMINACIONES_VISITA_AGENDADA`, `TERMINACIONES_VISITA_MODIFICADA`, `TERMINACIONES_VISITA_CANCELADA`.

Todas con `entidad`, `entidadId`, `obraId` (salvo el producto) y `contexto`.

**Errores nuevos:**
- `SELECCION_MODIFICADA` 409, `PRODUCTO_MODIFICADO` 409, `PAGO_VENTA_MODIFICADO` 409, `VISITA_MODIFICADA` 409;
- `OPCION_INVALIDA` 422: "La opción no es de esta selección";
- `PRODUCTO_INACTIVO` 422: "Ese producto no está disponible en el catálogo";
- `PAGO_VENTA_EN_CURSO` 409: "Ya hay un pago de esta compra en revisión o validado";
- `VENTA_CON_COBRO` 409: "No se puede reabrir: la compra del catálogo ya tiene un pago".

Se reutilizan `ARCHIVO_INVALIDO`, `COMPROBANTE_INVALIDO`, `COMPROBANTE_YA_REVISADO`, `PERMISO_INSUFICIENTE`, `TRANSICION_INVALIDA`, `VALIDACION`, `NO_ENCONTRADO`, `SIN_PERMISO` e `ID_EN_USO`.

### 6.9 Visibilidad por perfil
- **Arquitecta:** todo. Catálogo con costo y margen, selecciones, comentarios, ventas con margen, lista de compras y visitas.
- **Cliente y contacto Completo** (solo sus obras):
  - ven opciones como fichas, con precio orientativo o precio de venta, y solo los productos que se les ofrecieron;
  - eligen, comentan y pagan;
  - ven sus ventas, recibos y visitas;
  - ven el estado de compra de sus elecciones, pero no la lista consolidada (pedidos de contratistas, H8).
- **Contacto Solo lectura:** mira; elegir, comentar y pagar dan 403.
- **Diseñador:** selecciones de sus obras y la opción elegida, sin precios, link de compra, ventas, comentarios ni visitas (CA-2.5, H14).
- **Administración:** ventas con costo y margen para el reporte (CA-4.3), panel de comprobantes, validación y pago manual. No ve selecciones, productos ni la lista (H15).
- **Contratista y Sis:** 403 en todo (la matriz da —).

**Permisos:**
- `catalogo-estudio-ventas` queda Arq E (LEER + EDITAR), Dis P (LEER, migrado el 27/12), Cli P (LEER + APROBAR, nuevo, N-060) y Adm L.
- El contacto toma la columna del cliente y el guard recorta a Solo lectura (`permisos.guard.ts:42`, `contacto.ts`).
- Pagar y validar usan `comprobantes-recibos` (Cli E, Adm A), que es el circuito de la 004.

### 6.10 Web
**Rutas nuevas**
- **`app/(estudio)/catalogo-estudio/page.tsx` + `catalogo.tsx`** (Arquitecta):
  - productos por categoría y estado, con buscador;
  - formulario con nombre, categoría, medidas, precio de venta, costo (con el margen al lado, calculado por la API al guardar y por `lib` como pista), proveedor y fotos (tus con `comprimir`);
  - activar o inactivar.
  - La cabecera suma "Catálogo del estudio" (`PERFILES_CATALOGO_ESTUDIO = ['ARQUITECTA']`), distinto de "Catálogo" (trabajos).
- **`app/(estudio)/obras/[id]/terminaciones/page.tsx` + `terminaciones.tsx`** (Arquitecta; Diseñador en lectura):
  - selecciones con estado, fecha límite y "Vencida";
  - **Nueva selección**: de 2 a 4 opciones, libres (foto con tus o link, precio orientativo, medidas, notas) o del catálogo (buscador de productos ACTIVO, cantidad), y "Recomendada";
  - Prorrogar, Cancelar y Reabrir;
  - **Marcar comprado o entregado**, con la vía;
  - comentarios;
  - visitas: **Agendar visita**, con lista precargada desde las elecciones por comprar; Modificar; Cancelar.
  - Enlaces desde `carpeta.tsx`: en el Resumen para la Arquitecta y en la pestaña Diseño para el Diseñador.
- **`app/(estudio)/mi-obra/terminaciones/page.tsx` + `mis-terminaciones.tsx`** (cliente y contacto, mobile-first):
  - muestrario de fichas por selección (foto, título, medidas, precio orientativo como "Precio de referencia", o precio de venta y total), con la recomendada destacada y la fecha límite en lenguaje llano;
  - **Elegir** con `Deslizar`; **Comentar**;
  - si eligió un producto del catálogo, "Para pagar: $ X" con **Pagar** (comprobante por tus) y después el recibo;
  - "Tus visitas de compras": fecha, lugar y lista, con el enlace "Registrar compra directa" a `/mi-obra/entregas`;
  - sin acciones para Solo lectura (según `puedo`).
  - `mi-obra.tsx` suma "Terminaciones (N para elegir)" y la cabecera del portal, "Terminaciones".
- **`administracion/cobros/panel.tsx`:** vista nueva "Ventas del catálogo" (`ventas-catalogo.tsx`) con comprobantes por validar (validar con la fecha, rechazar con motivo), pago en efectivo y la lista de ventas cobradas con total, costo y margen.
- **`components/materiales/materiales-obra.tsx`** (Arquitecta): bloque nuevo "Lista de compras de la obra" (`components/terminaciones/lista-compras.tsx`), con los cuatro orígenes, filtro por estado y enlaces. El bloque actual de pedidos aprobados, que sirve para registrar la compra, queda igual.
- **`app/(estudio)/agenda/agenda.tsx`:** pide además `GET /visitas-compras` con el mismo rango y las pinta como bloques "Visita de compras".

**Librerías**
- `lib/terminaciones.ts` (puro, con tests en `tests/unit/terminaciones.test.ts`): textos de estado, "vence en N días", armado de opciones, validación local de 2 a 4 opciones y una recomendada, centavos.
- `lib/subidas.ts`: `DestinoTerminaciones = {entidad: "catalogo-producto-foto" | "terminaciones-opcion-foto" | "catalogo-venta-comprobante"; entidadId}` se suma a `DestinoConId`. Las dos primeras son solo imágenes (`soloImagenes`).
- `lib/agenda.ts`: combina citas y visitas.
- `lib/api/schema.d.ts` se regenera (`npm run openapi:exportar`, después `touch src/main.ts`, N-056).

**Variables de entorno** (pasan a la 020): `TERMINACIONES_DIAS_RECORDATORIO` (2) y `TERMINACIONES_ARCHIVO_MAX_BYTES` (10485760). Las usan los dos módulos.

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|---|---|---|
| CA-1.1 | `POST /obras/{id}/selecciones`, `validarOpciones`, `exigirFotoOpcion`, índice parcial de recomendada | unit `opciones`: 1 o 5 opciones, dos recomendadas, libre sin foto ni link, catálogo con foto. <br>e2e `terminaciones-selecciones`: <br>- 3 opciones con foto JPEG sin EXIF, link, precio, medidas y notas, una recomendada: 201; <br>- reintento con el mismo id: 200; <br>- fecha pasada: 400; <br>- foto de otra obra: 422; <br>- el cliente, Administración y el Diseñador no crean (403); <br>- obra Cancelada: 409. |
| CA-1.2 | outbox `seleccion-enviada`, `SELECCION_ENVIADA` | e2e: email al titular con título y fecha límite (notificador de prueba). |
| CA-2.1 | vista del cliente, `elegir`, `comentarios` | e2e `terminaciones-eleccion`: <br>- el cliente ve las fichas y elige; <br>- opción de otra selección: 422; <br>- elegir dos veces: 409; <br>- versión vieja: 409 `SELECCION_MODIFICADA`; <br>- contacto Completo elige; Solo lectura: 403; <br>- comentario del cliente con email a la Arquitecta. <br>Playwright (celular). |
| CA-2.2 | `BarridoTerminaciones`, `debeRecordarSeleccion`, `debeAvisarVencida`, prórroga | unit `recordatorio` (bordes: el día exacto, después de la prórroga). <br>e2e `terminaciones-recordatorios` con `RELOJ` de prueba: <br>- un recordatorio al titular N días antes, una sola vez; <br>- al vencer, un aviso a la Arquitecta, una vez; <br>- prorrogar rearma ambos; <br>- elegida o cancelada no avisa; <br>- vencida se puede elegir igual (H4). |
| CA-2.3 | `estado_compra = POR_COMPRAR` al elegir, `lista.ts` | e2e `terminaciones-lista-compras`: la elección aparece POR_COMPRAR en la lista. |
| CA-2.4 | opción libre sin venta; `compra` con `via` | e2e: <br>- elegir una opción libre no crea venta, ni cuota, ni gasto de la 012; <br>- el presupuesto y el plan no cambian (`GET` del presupuesto y del estado de cuenta, iguales); <br>- marcar COMPRADO sin vía: 400; con `CUENTA_CLIENTE`: 200. |
| CA-2.5 | proyección DIS | e2e `terminaciones-visibilidad`: <br>- el Diseñador asignado ve selección y elegida sin ninguna clave de precio, venta, comentarios ni visitas (recorrido profundo de claves); <br>- un Diseñador no asignado recibe 404. |
| CA-3.1 | `productos_catalogo`, `fotos_producto_catalogo`, tus `catalogo-producto-foto` | e2e `catalogo-estudio-productos`: <br>- alta con todos los campos y categoría; <br>- foto sin EXIF; <br>- la novena foto: 422; <br>- editar con versión vieja: 409; <br>- inactivar; <br>- Administración, cliente y Diseñador: 403. |
| CA-3.2 | `margen.ts`, proyección ARQ | unit `margen` (precio 0, costo mayor que el precio, `0.10 + 0.20`). <br>e2e: la Arquitecta ve el margen; ninguna respuesta al cliente contiene `costo` ni `margen` (recorrido de claves en todas sus rutas). |
| CA-4.1 | `ofrecer` en el alta, sin endpoint de catálogo para el cliente, `GET /opciones-seleccion/{id}/fotos/{archivoId}` | e2e: <br>- producto INACTIVO al ofrecer: 422; <br>- el cliente pide `/catalogo-estudio/productos`: 403; <br>- foto de un producto no ofrecido por la ruta de la opción: 404; <br>- cambiar el precio del producto no cambia la opción ofrecida (N-064). |
| CA-4.2 | `crearVenta` en la transacción de `elegir`, `pagos_venta`, validar con `REC` | e2e `catalogo-estudio-ventas`: <br>- elegir el producto crea la venta POR_COBRAR con total = cantidad × precio y email `VENTA_PARA_PAGAR`; <br>- comprobante → Administración valida → `REC-AAAA-NNNN` correlativo con los de la 004 y la 012, venta COBRADA, PDF "Venta del estudio"; <br>- segundo pago con uno vivo: 409; <br>- rechazar con motivo permite volver a subir; <br>- pago manual en efectivo; <br>- cuotas, plan, % pagado y cuenta de la 012 no cambian; <br>- dos validaciones simultáneas: una. <br>Playwright: el cliente paga y Administración valida. |
| CA-4.3 | `lineas_venta` (costo y precio unitarios), `GET /catalogo-estudio/ventas` con `resumen` | e2e: <br>- la venta guarda el costo del producto al elegir; editar el costo después no la cambia; <br>- `resumen` de cobradas = Σ total, Σ costo y margen exactos; <br>- Administración la ve; el cliente, 403. |
| CA-5.1 | `POST /obras/{id}/visitas-compras`, `GET /visitas-compras`, consumidores en `google-calendar` | e2e `terminaciones-visitas`: <br>- agenda, aparece en `GET /visitas-compras` del rango y no aparece cancelada; <br>- con Google conectado (doble de `CALENDARIO_GOOGLE`, como `google-calendar.e2e-spec.ts`) crea, mueve y cancela el evento; <br>- `alConectar` publica las visitas futuras. <br>Playwright: la visita aparece en `/agenda`. |
| CA-5.1b | vista del cliente, `VISITA_COMPRAS_AGENDADA`, barrido `debeRecordarVisita` | unit `recordatorio` (visita a menos de 24 h no recuerda; modificada rearma). <br>e2e: <br>- el cliente la ve en su obra; <br>- email con fecha, lugar y lista; <br>- recordatorio una vez a las 24 h (`RELOJ`); <br>- modificar manda email y rearma; cancelar avisa. |
| CA-5.2 | sin código nuevo: enlaces a la 012 y a la 009 | e2e: después de una visita, un gasto de la 012 (`POST /cuentas-cliente/{id}/gastos`) y una compra directa (`POST /obras/{id}/compras-directas`) funcionan sin cambios, y la compra directa aparece en la lista como COMPRA_DIRECTA. Playwright: el enlace del portal lleva a entregas. |
| CA-6.1 | `GET /obras/{id}/lista-compras`, `consolidar` | unit `lista` (mapeo de los cuatro orígenes; excluidos PEDIDO, RECHAZADO y CANCELADA). <br>e2e: <br>- un pedido aprobado (apoyo de materiales) más una elección libre, una venta y una compra directa dan 4 ítems con su estado; <br>- registrar la compra de la 009 pasa el pedido a COMPRADO; <br>- marcar ENTREGADO la elección; <br>- Administración, cliente y Diseñador: 403. |
| Regla 1 | proyecciones CLI | e2e de visibilidad (CA-3.2). |
| Regla 2 | dos módulos y puerto en un solo sentido; `lineas_venta` y `cliente_id` | `test/arquitectura`: ningún archivo de `src/modules/catalogo-estudio` importa de `terminaciones` (test nuevo en `serializadores.spec.ts` o en uno propio). |
| Regla 3 | opción libre sin venta | e2e (CA-2.4). |
| Regla 4 | ARS, pago propio, sin stock | e2e (CA-4.2): no hay columna de stock; el producto se ofrece en varias obras a la vez sin límite. |
| Regla 5 | `lista.ts` lee los pedidos de la 009 | e2e (CA-6.1). El `listaCompras` de `GET /obras/{id}/materiales` no cambia (`materiales-pedidos.e2e-spec.ts:219` sigue verde). |
| Regla 6 | solo `NOTIFICADOR` email | e2e: todos los avisos salen por el notificador de email. |
| RNF (constitución: visibilidad, auditoría, montos exactos) | `acceso.ts` de los dos módulos, auditoría, `decimal.ts`, serializadores | e2e `terminaciones-visibilidad`: <br>- seis perfiles y los dos permisos de contacto; <br>- obra ajena: 404; <br>- recorrido de respuestas al cliente sin `costo`, `margen`, `proveedor`, `productoId` ni ids internos. <br>Además: <br>- una fila de `registro_auditoria` por acción, con IP; <br>- unit `margen` y `totalLinea` exactos; <br>- `serializadores.spec.ts` con los dos módulos; <br>- `openapi-ids.spec.ts` sin repetidos. |
| N-060 (migración de permisos) | `UPDATE` de la migración, `matriz-base.ts` | e2e `terminaciones-migracion` (patrón de `materiales-migracion.e2e-spec.ts`): <br>- aplica hasta la 012, simula una fila APROBAR del cliente editada por Sis (`editable = false`) y aplica la 013; <br>- la editable queda en true y la otra no cambia. <br>Además, `matriz-base.spec.ts` sigue coincidiendo con `permisos.md`. |
| Máquinas de estado (Constitución IV y XI) | `dominio/estados.ts` de los dos módulos | unit de tabla (selección, compra, venta, pago, visita); e2e: las transiciones no listadas dan 409. |

## 8. Decisiones de diseño sobre huecos de la spec
Registradas en `DECISIONES.md` (§13) y en la sección "Decisiones del plan" de la spec.
- **H1.** "Ítem o ambiente" es un texto libre (`ubicacion`, hasta 120 caracteres), con sugerencias de los ambientes del diseño en la web. No se enlaza a ítems del presupuesto: el Diseñador ve selecciones y no puede ver el presupuesto.
- **H2.** Cada opción lleva un título. La opción libre necesita foto o link; precio orientativo, medidas y notas son opcionales. Puede no haber recomendada, pero nunca más de una.
- **H3.** Una vez creada, la selección no cambia sus opciones. Solo se prorroga la fecha límite o se cancela con motivo y se crea otra. Así lo que vio el cliente no se mueve.
- **H4.** El cliente puede elegir mientras la selección esté Abierta, aunque haya vencido. Al vencer se avisa a la Arquitecta, que decide si prorroga o cancela.
- **H5.** La elección es final para el cliente. La Arquitecta la reabre con motivo solo si la compra sigue Por comprar y la venta del catálogo no tiene pagos subidos ni validados. Reabrir anula la venta.
- **H6.** La opción del catálogo lleva cantidad y congela el precio unitario al ofrecerla. La venta toma ese precio y el costo del producto al momento de elegir. Un producto inactivado después de ofrecerlo igual se puede elegir.
- **H7.** La venta se cobra con un pago único por el total y hay un solo pago vivo por vez (como D-008). Administración registra pagos en efectivo con recibo firmado. Recibo `REC` con la serie compartida.
- **H8.** La lista consolidada la ve la Arquitecta (incluye pedidos de contratistas, que la 009 solo muestra a ella). El cliente ve el estado de compra en cada elección. Administración ve las ventas.
- **H9.** La Arquitecta marca el estado de compra de la elección, con la vía de CA-2.4. No se crea una compra de la 009 ni un gasto de la 012 automáticamente: se cargan por sus flujos.
- **H10.** Los avisos al cliente van al titular; los de pago, también a quien lo subió (como la 012, H10). Las elecciones y los comentarios del cliente van a la Arquitecta que creó la selección. Los comprobantes, a Administración activa. Quien hizo la acción no recibe su propio aviso.
- **H11.** Crear selecciones, elegir, pagar y agendar visitas solo con la obra Pendiente de inicio, En curso o Suspendida. Validar y rechazar pagos se permiten en cualquier estado. Marcar compra, en cualquier estado salvo Cancelada.
- **H12.** El recordatorio sale N días antes de la fecha límite (por defecto 2, regla de la 020), una vez. La vencida se avisa una vez. Prorrogar rearma los dos.
- **H13.** La visita de compras es una entidad propia (Agendada o Cancelada; las pasadas se muestran como realizadas). Lugar obligatorio, lista de 1 a 30 líneas, duración por defecto de 120 minutos. Se puede modificar o cancelar. El recordatorio sale 24 h antes por barrido. No se controlan superposiciones con citas.
- **H14.** El Diseñador no ve comentarios, links de compra, ventas ni visitas: solo la selección y la opción elegida (CA-2.5).
- **H15.** Administración no ve selecciones ni productos: solo ventas y sus cobros, aunque la matriz le dé lectura del recurso.
- **H16.** Los comentarios son inmutables. Los escriben la Arquitecta y el titular o un contacto Completo. Cada comentario avisa por email a la otra parte.
- **H17.** Hasta 8 fotos por producto, en la carpeta `catalogo-estudio`. Quitar una foto borra el vínculo, no el archivo.
- **H18.** Una obra cancelada con una venta Por cobrar o cobrada: la venta no entra en la liquidación de la 005. Queda como hueco (§14).
- **H19.** No hay pestaña nueva: hay páginas `/obras/[id]/terminaciones` y `/mi-obra/terminaciones` con enlaces, como H15 de la 012.

## 9. Alternativas consideradas
- **Un solo módulo `terminaciones` con el catálogo adentro:** descartada. La regla 2 pide un módulo independiente para el futuro e-commerce.
- **Llamar al módulo `catalogo`:** imposible. Ya existe el catálogo de trabajos de la 003, con su ruta.
- **La visita como `Cita` de la 002 (motivo nuevo):** descartada. La cita cuelga del cliente y no de la obra, la reprogramación crea otra fila, la confirmación no lleva la lista, y habría que tocar `agenda` y sus tests. La entidad propia copia el patrón de las entregas de la 009 en Google Calendar.
- **Sumar las visitas a la respuesta de `GET /agenda`:** descartada. Cambia el esquema `Agenda` y el módulo de la 002. Un endpoint propio con el mismo rango alcanza, como `/cronograma/semana` para las entregas.
- **Recordatorio de la visita con trabajo diferido de BullMQ (como las citas):** descartada. El barrido horario, que ya hace falta para las selecciones, cubre modificaciones y cancelaciones sin borrar trabajos.
- **Tabla de lista de compras:** descartada. Duplicaría los estados de pedidos y entregas de la 009. La vista calculada mantiene una sola lista (regla 5).
- **Agregar las elecciones al `listaCompras` de `GET /obras/{id}/materiales`:** descartada. Ese campo es de pedidos (`pedidoBase` estricto) y se usa para registrar la compra. Cambiarlo rompe a la 009 y a su web.
- **Crear una compra de la 009 o un gasto de la 012 al marcar la vía:** descartada. Exige montos y comprobantes que la elección no tiene. CA-2.4 dice que se compra "por las vías existentes".
- **Cobrar la venta como cuota de la 004 o como gasto de la 012:** descartada por la regla 4 (como N-050).
- **Pagos parciales de la venta:** descartada. Es un ítem cerrado: pago único (H7).
- **Elegir con `LEER` más control de perfil (como N-043), sin migración:** descartada. El recorte del contacto Solo lectura quedaría en código y Sis no podría configurarlo. La migración es una sola sentencia aditiva sobre filas editables.
- **Guardar el margen:** descartada. Se calcula exacto de total y costo (como N-044 y N-051).
- **Editar opciones de una selección ya enviada:** descartada (H3).
- **Pestaña "Terminaciones" en la carpeta:** descartada (H19).

## 10. Riesgos y mitigaciones
- **Venta duplicada o elección doble con pedidos simultáneos** → `FOR UPDATE` de la selección con versión; `venta_id` UNIQUE; e2e de dos elecciones simultáneas.
- **Dos pagos vivos o doble validación** → índice único parcial en `pagos_venta` más `FOR UPDATE` de la venta antes del pago; e2e de concurrencia.
- **Reabrir mientras el cliente sube el comprobante** → los dos bloquean la venta. Si gana el pago, reabrir da 409 `VENTA_CON_COBRO`; si gana reabrir, el pago da 409 (venta ANULADA). Orden fijo: selección → venta → pago. El catálogo nunca bloquea selecciones.
- **Fuga de costo o margen al cliente, o de precios al Diseñador** → proyecciones por rol en `vistas.ts`, esquemas `strictObject` por rol y recorrido profundo de claves en el e2e de visibilidad.
- **Lectura cruzada de tablas de la 009 desde `terminaciones`** → solo lectura, sin bloqueos, como `google-calendar`. Si la 009 cambia sus estados, el unit de `lista.ts` lo detecta.
- **Barrido que manda dos veces con dos instancias** → marcas condicionales (`updateMany … WHERE marca IS NULL`), como la 008.
- **Venta pendiente en una obra cancelada** (H18) → hueco en §14. La vista de la obra cancelada muestra la venta y oculta "Pagar".
- **Impacto en tests existentes:**
  - `test/e2e/openapi.e2e-spec.ts:251-262`: las rutas `/obras/{id}/selecciones`, `/terminaciones`, `/lista-compras` y `/visitas-compras` hay que excluirlas de las rutas de la 005; ninguna cae en la exclusión `/compras`. Se suman aserciones con las etiquetas `terminaciones` y `catalogo-estudio` (lección de la 011, T009). Se regenera `openapi.json`; `contrato.e2e-spec.ts` lo compara.
  - `test/arquitectura/openapi-ids.spec.ts`: nombres de controladores únicos (§4, N-056).
  - `test/arquitectura/serializadores.spec.ts`: dos bloques nuevos, con mínimos ajustados a lo que exista.
  - `src/modules/permisos/matriz-base.spec.ts`: compara niveles con `permisos.md` y no cambia (sigue P), pero hay que verificar que ningún caso afirme que P es solo LEER para este recurso. `permisos.e2e-spec.ts` y `semilla.e2e-spec.ts` no cuentan filas permitidas; se verifican igual.
  - `google-calendar.e2e-spec.ts`: `alConectar` publica además las visitas. Con cero visitas no cambia; se verifica.
  - `materiales-pedidos.e2e-spec.ts:219` y el resto de la 009: sin cambios de API.
  - Relaciones nuevas en `Obra`, `Cliente`, `Usuario` y `Archivo`: aditivas.
  - Web:
    - `tests/materiales.spec.ts` (la pestaña Materiales suma un bloque y un pedido);
    - `tests/agenda.spec.ts` (la agenda pide `/visitas-compras`);
    - `tests/obras.spec.ts` (enlaces de la carpeta);
    - `tests/unit/perfiles.test.ts` (perfiles nuevos de la cabecera);
    - `tests/accesibilidad.spec.ts` si recorre las rutas del portal.

    Cada pedido nuevo cuenta para el límite de 300 por minuto.
- **Throttle en Playwright** → un solo flujo encadenado en `tests/terminaciones.spec.ts`:
  1. la Arquitecta crea un producto con foto y una selección con una opción libre y una del catálogo;
  2. el cliente, en el celular, mira las fichas y elige la del catálogo;
  3. el cliente paga con comprobante;
  4. Administración valida y se ve el recibo;
  5. la Arquitecta agenda una visita, que aparece en `/agenda`;
  6. el cliente la ve en su portal.

  La obra y el titular se arman directo en la base (`tests/e2e/obra-db.mts <backend> <nombre> <email> <password>`). Se espera la ventana del límite y se limpia `limite:*` en Redis (`AUTONOMIA.md`); después se restauran las credenciales de la Arquitecta de prueba.
- **Consumidores nuevos del outbox que traben los e2e** (`terminaciones-avisos`, `catalogo-estudio-avisos`, `catalogo-estudio-recibos` y los de `google-calendar`) → cada tópico nace con su consumidor y su plantilla en la misma tarea (N-031). El PDF se arma a pedido si el worker no terminó.
- **Las specs 009, 019 y 020 dependen de estas tablas** → `dominio/lista.ts` y `margen.ts` son reutilizables, y el resumen de ventas cobradas está listo para los reportes de la 020 (los cobros al cliente quedan en tres tablas, como anticipa N-050).

## 11. Excepciones a la constitución
- **VIII (parcial):** días del recordatorio y tamaño máximo de archivo por variable de entorno hasta la 020, como N-010 y las specs 007 a 012. Los límites de forma (de 2 a 4 opciones, 8 fotos, 30 líneas de lista) salen de la spec o son validaciones, no parámetros del negocio.
- **Ninguna otra.** La migración es aditiva: tablas y enums nuevos, más un `UPDATE` de permisos que solo habilita una acción sobre filas editables y respeta lo que Sis cambió.

## 12. Notas de implementación
- **T001–T003:**
  - El margen se expresa en por ciento con 2 decimales ("40.00"). Es null si el precio es 0.
  - Anular una venta con un pago vivo da `VENTA_CON_COBRO`. Reabrir con la compra avanzada da `TRANSICION_INVALIDA`.
  - Una opción del catálogo siempre se compra por la vía CATALOGO. Una libre exige vía al salir de Por comprar.
  - La lista de la visita es `String[]` con NOT NULL dentro del CHECK.
  - La lista consolidada se ordena por estado, fecha e id.
- **T004–T007 (contratos que fijan los e2e):**
  - Producto, selección y visita se responden como el objeto mismo. Los pagos responden `{pago, venta{id, estado}}`.
  - La venta trae `margen` como monto. La lista de ventas filtra con `?estado=COBRADA`.
  - Al Diseñador se le revisa el rol antes que la obra (403).
  - El barrido es `BarridoTerminaciones.recordatorios()` y usa el RELOJ.
  - El e2e de migración ya pasa desde T001.
- **T008 y T009:**
  - `ARCHIVO_INVALIDO` va con 422 en la 013 (clase `ArchivoInvalido422`). En la 004 ese código es 400.
  - El puerto `VENTAS_CATALOGO` tiene `ofrecer`, `crearVenta`, `anular(…, contexto?)` y `resumen(ids, tx?)`, con el último pago. Quien crea la venta hace `outbox.notify()` después del commit.
  - El resumen de la lista de ventas suma solo las COBRADAS. `VENTA_PARA_PAGAR` va siempre al titular.
  - Un e2e extra, `catalogo-estudio-puerto`, cubre el puerto sin depender de las selecciones.
- **T010–T012:**
  - El consumidor `terminaciones-avisos` nace en T010 (N-031).
  - Los controles van en este orden: rol, después la forma (400), después el estado de la obra (409), y la versión antes que el estado.
  - El margen de una opción del catálogo usa el precio congelado y el costo actual.
  - El barrido corre en la cola `terminaciones` (`20 * * * *`) y solo avisa con la obra Pendiente de inicio o En curso.
  - Google Calendar publica las visitas, y `alConectar` publica las visitas futuras.
  - Un test de arquitectura verifica que el catálogo no importa de terminaciones.
  - **Para revisar:** el apoyo `obraConCliente()` espera a que el presupuesto quede quieto. `actualizadoEn` cambia unos cientos de ms después de `obraCreada`, por un efecto asíncrono de la 004 o la 005 que no se identificó.
- **Web (T013–T017):**
  - Las páginas son `/catalogo-estudio`, `/obras/[id]/terminaciones` y `/mi-obra/terminaciones`, más la pestaña "Ventas del catálogo" en cobros. La agenda suma las visitas.
  - Las fotos de un producto se suben después de guardarlo.
  - En el Playwright, el aviso se filtra porque la lista que se vuelve a montar muestra un "Cargando…" con role=status.
- **T019:**
  - El puerto suma `productos(ids, tx?)` y `esFotoDeProducto`. `CatalogoEstudioPuertosModule` vive en `catalogo-estudio/puertos/`.
  - `ArchivoInvalido422` está en `src/common/errores`.
  - Comentar exige APROBAR para el cliente (`PermisosGuard.permite`).
  - Anular una venta cobrada o con pago vivo da `VENTA_CON_COBRO`.
  - Reabrir exige la obra con movimiento.
  - `alConectar` no publica visitas de obras canceladas.
  - La lista consolidada también aparece en Materiales, para la Arquitecta.
  - La agenda avisa si fallan las visitas.
## 13. Decisiones propuestas para `DECISIONES.md`
- **N-057** Spec 013, modo automático del 28/12: plan aprobado por delegación con H1–H19 (§8). Las más discutibles:
  - H3: las opciones son inmutables; se cancela y se crea otra selección.
  - H4: se puede elegir después de vencida.
  - H5: solo la Arquitecta reabre, y solo sin compra ni cobro.
  - H9: el estado de compra es manual, con la vía.
  - H18: una venta en una obra cancelada queda fuera de la liquidación.

  Impacto medio; urgencia baja.
- **N-058** Dos módulos: `catalogo-estudio` (productos, ventas con líneas, pagos; independiente, regla 2) y `terminaciones` (selecciones, visitas, lista). La dependencia va en un solo sentido, por el puerto transaccional `VENTAS_CATALOGO`, y `selecciones.venta_id` apunta a la venta. El nombre evita el choque con `src/modules/catalogo` (003). Impacto bajo.
- **N-059** La venta del catálogo se cobra con un pago propio (`pagos_venta`): pago único por el total, circuito y permisos de `comprobantes-recibos`, recibo `REC` de la serie compartida y pago manual en efectivo. No toca la 004 ni la 012 (regla 4, como N-050). Impacto medio: los reportes de la 020 suman una tercera tabla de cobros.
- **N-060** El cliente y el contacto Completo eligen y comentan con `catalogo-estudio-ventas/APROBAR`: `parcial: { CLIENTE: ['APROBAR'] }` en `matriz-base.ts` y un `UPDATE` en la migración sobre filas editables. El contacto Solo lectura queda en 403 por el guard. Pagar usa `comprobantes-recibos/EDITAR`. Impacto bajo.
- **N-061** La lista de compras de la obra es una vista calculada (`GET /obras/{id}/lista-compras`, solo la Arquitecta). Consolida pedidos de la 009, elecciones con su estado de compra (que marca la Arquitecta con la vía), ventas y compras directas. Mapeo: Por comprar = pedido Aprobado; Comprado = pedido Comprado o directa En tránsito o Con faltantes; Entregado = pedido Entregado o directa Recibida. El `listaCompras` de la 009 no cambia. Impacto bajo.
- **N-062** La visita de compras es una entidad propia, no una cita. Va a Google Calendar por outbox como las entregas de la 009; el recordatorio sale por barrido horario 24 h antes. La agenda web combina `GET /agenda` con `GET /visitas-compras`. Impacto bajo.
- **N-063** Parámetros de la 013 por variable de entorno hasta la 020: `TERMINACIONES_DIAS_RECORDATORIO` (2) y `TERMINACIONES_ARCHIVO_MAX_BYTES` (10 MB). Impacto bajo.
- **N-064** Precios hacia adelante: la opción del catálogo congela el precio unitario al ofrecerla y la venta toma el costo al elegir. Editar el producto no cambia ofertas ni ventas existentes (Constitución VIII). Impacto bajo.

## 14. Huecos de la spec y de la base a corregir
**En la spec** (anotar en "Decisiones del plan" y en el historial):
1. Qué es "ítem o ambiente" → H1.
2. Qué campos de la opción son obligatorios y cuántas recomendadas → H2.
3. Si se editan las opciones después de enviarlas → H3.
4. Qué pasa al vencer la fecha límite (se puede elegir, prórroga) y cuándo se recuerda → H4, H12.
5. Si el cliente cambia de opinión → H5.
6. Cantidad y precio de la opción del catálogo, y qué costo registra la venta → H6, N-064.
7. Pago parcial o total de la venta y efectivo → H7.
8. Quién ve la lista consolidada → H8.
9. Cómo pasa una elección a Comprado o Entregado → H9.
10. Destinatarios de los avisos → H10; estados de la obra que admiten cada acción → H11.
11. Estados, duración, modificación y recordatorio de la visita → H13.
12. Qué no ve el Diseñador (comentarios, visitas) y qué ve Administración → H14, H15.
13. **Sin resolver, fuera del plan:**
    - una venta Por cobrar o cobrada en una obra que se cancela no entra en la liquidación de la 005 (H18);
    - un recibo de venta no se anula ni se reemite (la 004 lo permite);
    - la Arquitecta no puede elegir en nombre del cliente (por ejemplo, en la visita);
    - no hay árbol de pendientes global de terminaciones para la Arquitecta: los ve por obra.

    Quedan para una enmienda de la spec.

**En `.sdd/base/estados.md`:** agregar:
- **Selección de terminaciones (spec 013):** `Abierta` → `Elegida` (cliente o contacto Completo; también vencida) / `Cancelada` (Arquitecta, motivo; final). `Elegida` → `Abierta` al **reabrir** (Arquitecta, motivo; solo con la compra Por comprar y la venta sin pagos; anula la venta). Cada transición queda en el historial.
- **Compra de la elección (spec 013):** `Por comprar` → `Comprado` → `Entregado` (Arquitecta, con la vía: estudio, cuenta del cliente, compra directa o catálogo). Solo hacia adelante.
- **Venta del catálogo (spec 013):** `Por cobrar` → `Cobrada` (al validarse su pago) / `Anulada` (al reabrir la selección, sin pagos).
- **Pago de una venta (spec 013):** `Subido` → `Validado` (Administración; recibo `REC`) / `Rechazado` (motivo). Hay un solo pago vivo por venta. El pago manual nace `Validado`.
- **Visita de compras (spec 013):** `Agendada` → `Cancelada` (Arquitecta, motivo). Modificarla la mantiene `Agendada` y rearma el recordatorio.

**En `.sdd/base/permisos.md`** (nota de "Catálogo del estudio y ventas"): "Cli ve precio de venta, nunca costo ni margen, y solo los productos que se le ofrecen. Cli (y contacto Completo) elige y comenta (APROBAR, N-060); pagar usa Comprobantes y recibos del cliente (N-059). Dis ve las selecciones de sus obras y la opción elegida, sin precios, comentarios ni visitas (spec 013). Adm ve ventas con costo y margen para el reporte y valida sus pagos; no ve selecciones ni productos (H15)." En la tabla, la celda de Cli sigue en P.

**En `.sdd/base/glosario.md`** (opcional):
- "**Selección (de terminaciones):** pedido de elección al cliente para un ítem o ambiente, con fecha límite y de 2 a 4 opciones."
- "**Lista de compras de la obra:** vista única con pedidos aprobados de la 009, elecciones, ventas del catálogo y compras directas, cada uno Por comprar, Comprado o Entregado."
