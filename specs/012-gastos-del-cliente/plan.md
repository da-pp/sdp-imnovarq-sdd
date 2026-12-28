# Plan técnico 012: Gastos del cliente

- **Estado:** Aprobado (delegado, modo automático 28/12/2026; ver `AUTONOMIA.md`)
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-28

## 1. Enfoque general
Un módulo nuevo `gastos-cliente` en el backend, con cinco tablas: cuenta por obra y moneda, historial de la cuenta, solicitudes de aprobación, gastos y movimientos (pagos, depósitos y devoluciones). Copia los patrones de la 010 y la 011:
- altas idempotentes con el id del cliente (`common/idempotencia.ts`);
- montos `numeric(14,2)` tratados como texto con `presupuestos/dominio/decimal.ts`;
- archivos por tus con `idDelCliente`, `sinMetadatos` y carpeta según la entidad;
- transiciones con `FOR UPDATE` y `version`;
- avisos por email por el outbox.

**Saldo y estado `Pagado`.** El saldo no se guarda: una función pura lo calcula como créditos validados − devoluciones − gastos computables (`Cargado`, `Aceptado`, `Pagado`). Positivo es a favor del cliente; negativo, en contra. Toda operación que mueve el saldo bloquea la fila de la cuenta (`FOR UPDATE`), recalcula y en la misma transacción hace dos cosas:
- **imputa:** los gastos computables, ordenados por el momento en que empezaron a contar, pasan a `Pagado` mientras los créditos los cubran;
- **evalúa el aviso de reposición** del fondo (CA-5.2).

**El cobro de la cuenta** (regla 5) es un **cobro propio**. No crea cuotas: tiene su propia tabla de movimientos con el mismo circuito de la 004:
- el cliente o el contacto Completo sube el comprobante;
- Administración valida con monto y fecha de acreditación, o rechaza con motivo;
- al validar se emite un recibo de la serie `REC` (misma secuencia que la 004) con el concepto "Gastos del cliente", y su PDF se archiva por el outbox como la devolución de la 005.

Se usan los permisos de `comprobantes-recibos`. Administración también registra pagos en efectivo con recibo firmado (Constitución VII) y la devolución de un saldo a favor.

**Integraciones:**
- La compra de la 009 que paga el cliente entra por el puerto `APROBACION_COMPRA_CLIENTE`. La implementación nueva es transaccional y crea el gasto en la transacción de la compra.
- La cancelación de la 005 recibe el saldo por moneda por un puerto nuevo, `CUENTA_CLIENTE`.
- La compra directa (RF-6) es la de la 009 sin cambios: no toca la cuenta.

**En la web:**
- `/obras/[id]/gastos` para la Arquitecta y Administración;
- `/mi-obra/gastos` para el cliente, mobile-first;
- la vista "Gastos del cliente" en el panel de cobros de Administración;
- el selector de solicitud aprobada en la compra de materiales.

## 2. Contexto técnico
- **Lenguaje / versión:** TypeScript; NestJS 11 ESM + Prisma 7 (adapter-pg) en el backend, Next.js 16 + React 19 en la web.
- **Dependencias principales:**
  - zod y `@nestjs/outbox` (global);
  - tus y sharp vía `archivos/imagenes.ts` (`sinMetadatos`);
  - `NOTIFICADOR`, `RELOJ`;
  - `presupuestos/dominio/decimal.ts`;
  - `numeracion/numeracion.ts` (`siguienteNumeroDe`, tipo `REC`);
  - `GeneradorPdf` y `workers/pdf/plantillas/recibo-oscura.ts` (`plantillaRecibo`, con `concepto`);
  - `DocumentoService.firmante()`, `hoyEnArgentina`;
  - `AccesoObras` (`obras/acceso.ts:29`), `AlcanceClientes` (`clientes/alcance.ts`) y `AccesoCobros.exigirTitularOCompleto` (`cobros/acceso.ts:44-60`).

  **Ninguna nueva.**
- **Almacenamiento:**
  - PostgreSQL: una migración aditiva `20261228060000_gastos_cliente`;
  - archivos por `AlmacenamientoPort` en la carpeta del cliente de la obra (`cliente-<clienteId>`, `archivos.service.ts:21`), que es la carpeta "Gastos del cliente" de `permisos.md` §2.
- **Testing:**
  - Vitest: unit al lado del código y `test/arquitectura/serializadores.spec.ts`;
  - e2e con Testcontainers (`crearAppDePrueba`, apoyo nuevo `test/e2e/apoyo/gastos-cliente.ts`);
  - Playwright en la web (proyecto `movil`, Pixel 7).
- **Código existente afectado:**
  - `prisma/schema.prisma`: modelos y enums nuevos; relaciones inversas en `Obra` (`:1117-1166`), `Usuario`, `Archivo` (`:503`) y `CompraMaterial` (`:2054-2075`).
  - `src/app.module.ts:63`: importa `GastosClienteModule`.
  - `src/modules/materiales/`:
    - `puertos/puertos.ts`: la interfaz cambia a `cargarCompra(tx, …)` y la clase nula desaparece de `PUERTOS_MATERIALES`;
    - `materiales.module.ts:22,49`: importa `GastosClientePuertosModule` en lugar de `...PUERTOS_MATERIALES`;
    - `compras/compras.service.ts:101-103`: la llamada sale de antes de la transacción y entra después de `tx.compraMaterial.create` (`:121`);
    - `esquemas.ts:83-93`: `nuevaCompra` suma `solicitudId?`;
    - `avisos/sin-consumidor.ts`: solo cambia el comentario (constancia).
  - `src/modules/obras/`:
    - `puertos/puertos.ts`: puerto nuevo `CUENTA_CLIENTE`;
    - `cancelacion/cancelacion.service.ts:41-71`: `monedas()` y `partes()` suman las monedas de la cuenta y su saldo en `gastos`;
    - `obras.module.ts:42-49`: importa `GastosClientePuertosModule`.
  - `src/modules/auditoria/auditoria.service.ts:130-136`: acciones nuevas.
  - `src/common/errores/codigos.ts:317-339`: códigos nuevos, en un bloque "Spec 012".
  - `src/common/puertos.ts:109-110` (`TipoMensaje`) y `src/modules/notificaciones-basicas/plantillas.ts` (después de `REINTEGRO_CAJA_CHICA_REGISTRADO`, `:918`): plantillas nuevas.
  - `src/config/entorno.ts` (junto a `CAJA_CHICA_ARCHIVO_MAX_BYTES`, `:196`): cuatro variables.
  - `test/arquitectura/serializadores.spec.ts:49-61`: bloque nuevo.
  - Tests que cambian: `test/e2e/materiales-compras.e2e-spec.ts:153-212`, `test/e2e/apoyo/materiales.ts:89-110`, `src/modules/materiales/puertos/puertos.spec.ts`.
  - Web:
    - `app/(estudio)/obras/[id]/carpeta.tsx:157` (enlace);
    - `app/(estudio)/mi-obra/mi-obra.tsx` (enlace con pendientes);
    - `app/(estudio)/administracion/cobros/panel.tsx:10-14` (vista nueva);
    - `components/materiales/materiales-obra.tsx:194-303` (selector de solicitud);
    - `lib/subidas.ts:118-121`, `lib/api/schema.d.ts`, `lib/api/tipos`.
  - **Sin cambios:**
    - `permisos/matriz-base.ts:158-161`: la fila `gastos-cliente` E/—/A/E/—/— ya está alineada con `permisos.md` y sembrada desde la 001. **No hace falta migración de permisos**;
    - `obras/consultas/pestanas.ts`: no hay pestaña nueva (H15);
    - `cobros/*`: no se tocan cuotas, comprobantes, pagos ni recibos de la 004.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|---|---|---|
| I. El flujo arranca con el pago | Sí | La cuenta cuelga de una obra, que existe recién después de la seña. |
| II. Visibilidad en el backend | Sí | `acceso.ts` decide en el backend: <br>- la Arquitecta y Administración ven todas las cuentas; <br>- el cliente y sus contactos, solo las de sus obras (`AccesoObras.obra`, 404 si es ajena); <br>- Diseñador, Contratista y Sis reciben 403 por la matriz; <br>- el contacto Solo lectura recibe 403 al aceptar, aprobar o pagar (recorte de RF-8 en el guard, más `exigirTitularOCompleto`). <br>El cliente nunca ve pedidos, tareas ni contratistas de la compra de la 009: el gasto de compra muestra proveedor, materiales y monto. Las respuestas traen `puedo{…}` calculado en el backend. |
| III. La Arquitecta aprueba | Sí | Solo la Arquitecta configura, carga y solicita (perfil ARQUITECTA, además de `gastos-cliente/EDITAR`). Las decisiones del cliente (aceptar, aprobar) quedan registradas con usuario, fecha y contexto. |
| IV. Trazabilidad | Sí | Nada se borra ni se edita: cuentas con historial (CA-1.2), solicitudes, gastos y movimientos inmutables salvo sus transiciones, que guardan usuario, fecha y motivo. Auditoría de configuración (parámetros por obra), cargas, respuestas, validaciones, pagos manuales y devoluciones, con IP y User-Agent del contexto. Hay máquinas explícitas en `estados.md` (§14). |
| V. API primero | Sí | Todo en OpenAPI, incluido el PDF del recibo. Las rutas tus quedan fuera, como hoy. |
| VI. Mobile-first e ids del cliente | Sí | Las altas (solicitud, gasto, pago, pago manual, devolución) aceptan el uuid del cliente y son idempotentes; todas las tablas tienen `updated_at`. El portal del cliente (aceptar, aprobar, pagar) y la carga del gasto con foto se diseñan primero para celular. |
| VII. Contexto argentino | Sí | ARS y USD con saldos separados y sin conversión (regla 3). Transferencia con comprobante y efectivo con recibo firmado. Recibo interno numerado `REC`. Decimal exacto. Día de Argentina para "no futura". |
| VIII. Configurable | No (parcial) | Umbral por defecto, porcentaje de reposición y tamaño de archivo van por variable de entorno hasta la 020 (regla 6, como N-010). El umbral y el mínimo **por obra** se guardan en la cuenta y la Arquitecta los edita. Los cambios aplican hacia adelante: no tocan gastos ya cargados (§11). |
| IX. Almacenamiento intercambiable | Sí | Todo por `AlmacenamientoPort` vía tus; la carpeta la declara la entidad. |
| X. Simple e identidad | Sí | Una acción principal por pantalla: <br>- cliente: "Revisar" (aceptar o aprobar) y "Pagar" o "Depositar"; <br>- Arquitecta: "Cargar gasto"; <br>- Administración: "Validar". <br>Lenguaje llano ("A tu favor", "Para pagar"), 44 px, sin border-radius. |
| XI. Calidad | Sí | Tests de tabla para saldo, imputación, mínimo y umbral (cálculos) y para las tres máquinas de estado; un e2e por RF, más concurrencia y visibilidad; Playwright en celular. Nada fuera del MVP: sin conversión ARS/USD (spec §8), sin Mercado Pago. |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
  ARQ[Arquitecta] -- configurar / solicitar / cargar gasto + ticket --> GC[gastos-cliente]
  CLI[Cliente o contacto Completo] -- aceptar / rechazar / aprobar --> GC
  CLI -- comprobante tus + pago o depósito --> GC
  ADM[Administración] -- validar / rechazar / pago manual / devolución --> GC
  MAT[materiales 009: registrar compra] -- APROBACION_COMPRA_CLIENTE.cargarCompra(tx) --> GCP[GastosClientePuertosModule]
  OBR[obras 005: cancelar] -- CUENTA_CLIENTE.aLiquidar --> GCP
  GCP --> T[(cuentas, cambios, solicitudes, gastos, movimientos)]
  GC --> T
  GC -- REC + outbox pago-validado --> RE[gastos-cliente-recibos: PDF]
  GC -- outbox gastos-cliente.* --> AV[gastos-cliente-avisos: email]
  CLI -. compra directa 009 sin cambios .-> MAT
```

**`src/modules/gastos-cliente/`**
- `dominio/` (funciones puras, tests de tabla):
  - **`saldo.ts`:**
    - `resumen({movimientos[{tipo, estado, monto}], gastos[{estado, monto}], solicitudes[{estado}]})` devuelve `{acreditado, devuelto, gastado, saldo, sentido: 'A_FAVOR'|'EN_CONTRA'|'CERO', porAceptar, porAprobar, porValidar}`, todo en decimal:
      - `acreditado` = Σ PAGO_SALDO y DEPOSITO en estado VALIDADO;
      - `devuelto` = Σ DEVOLUCION;
      - `gastado` = Σ gastos CARGADO, ACEPTADO y PAGADO;
      - `saldo = acreditado − devuelto − gastado`.
    - `imputar(creditosNetos, gastos[{id, monto, estado, computableEn}])` devuelve los ids que pasan a PAGADO. Recorre por `(computableEn, id)` y marca mientras el acumulado sea ≤ `creditosNetos`. Es monótona (H5).
    - `aLiquidar(saldo) = −saldo` (CA-7.2: positivo suma a lo que el cliente paga; negativo, a lo que el estudio devuelve).
  - **`parametros.ts`** (puro):
    - `umbralDe(cuenta, porDefecto)`;
    - `minimoDe(cuenta, ultimoDeposito, pct)`: `cuenta.minimoReposicion ?? pct% de ultimoDeposito`, y 0 sin depósitos;
    - `superaUmbral(monto, umbral)` (estricto, `>`);
    - `cruzoMinimo(antes, despues, minimo)` (`antes ≥ minimo && despues < minimo`).
  - **`estados.ts`:** tres máquinas con `Resultado`, como `caja-chica/dominio/estados.ts`:
    - solicitud: `APROBAR` y `RECHAZAR` (cliente, desde POR_APROBAR); `USAR` (Arquitecta o compra, solo APROBADA y sin gasto);
    - gasto: `ACEPTAR` y `RECHAZAR` (cliente, desde PENDIENTE_ACEPTACION); `PAGAR` (sistema, desde CARGADO o ACEPTADO);
    - movimiento: `VALIDAR` y `RECHAZAR` (Administración, desde SUBIDO).
  - **`obra.ts`:** `ESTADOS_CON_MOVIMIENTO = ['PENDIENTE_DE_INICIO','EN_CURSO','SUSPENDIDA']` (H11).
- **`acceso.ts`:**
  - `obraConCuentas(u, obraId)`: `AccesoObras.obra` da 404 si la obra es ajena al cliente;
  - `exigirArquitecta`, `exigirAdministracion`;
  - `exigirClienteQueDecide(u, clienteId)`: perfil CLIENTE o CONTACTO, más `AccesoCobros.exigirTitularOCompleto`; si no, 403 `PERMISO_INSUFICIENTE`;
  - `rol(u)`: `'ARQ' | 'ADM' | 'CLI' | null`.
- **`transiciones.ts`:**
  - `bloquearObraCompartida(tx, obraId)` (`FOR SHARE`);
  - `bloquearCuenta(tx, id)` (`FOR UPDATE`);
  - `bloquearSolicitud`, `bloquearGasto`, `bloquearMovimiento` (`FOR UPDATE` + `version`);
  - **`reimputar(tx, cuenta, outbox)`**, el corazón del saldo:
    1. lee movimientos y gastos;
    2. calcula `resumen` antes y después;
    3. pasa a PAGADO los ids de `imputar` (`pagado_en = ahora`);
    4. si la cuenta es FONDO_ANTICIPADO y `cruzoMinimo`, encola `gastos-cliente.reposicion`.

    La llaman todas las operaciones que mueven el saldo, con la cuenta ya bloqueada.
- `cuentas/`: `cuentas.controller.ts` y `cuentas.service.ts` (configurar, ver por obra, lista para el estudio).
- `solicitudes/`: controlador y servicio (enviar, aprobar, rechazar).
- `gastos/`: controlador y servicio (cargar, aceptar, rechazar, ticket).
- `movimientos/`: controlador y servicio:
  - pagar o depositar (cliente), validar y rechazar (Administración), pago manual, devolución, comprobante;
  - recibo PDF, con su consumidor `gastos-cliente-recibos`, que copia `obras/cancelacion/liquidacion.service.ts:330-350`.
- `vistas.ts` y `respuestas.ts`: proyecciones que copian campos (regla de serializadores) y esquemas `strictObject`.
- `esquemas.ts`: cuerpos zod; `monto` con la regex de `cobros/comprobantes/esquemas.ts:5-9`.
- **`archivos/registro.ts`:** entidades tus (§6.2) con `carpeta = cliente-<clienteId de la obra>`, más:
  - `exigirTicket(tx, obraId, archivoId, u)`;
  - `exigirComprobante(tx, obraId, archivoId, u)`;
  - `gastos-cliente-recibo`, solo interna, para el PDF (`autorizar` siempre 403).
- `eventos.ts` y `avisos/avisos.service.ts` (consumidor `gastos-cliente-avisos`).
- `parametros.ts`: `ParametrosGastosCliente` (umbral ARS y USD, porcentaje de reposición, bytes por archivo), patrón de `caja-chica/parametros.ts`.
- **`puertos/cuenta-cliente.real.ts`:** `CuentaClienteReal` implementa `AprobacionCompraClientePort` (009) y `CuentaClientePort` (005).
- **`gastos-cliente-puertos.module.ts`:** provee `CuentaClienteReal` y `ParametrosGastosCliente`, y exporta `APROBACION_COMPRA_CLIENTE` y `CUENTA_CLIENTE` (`useExisting`). Solo depende de Prisma, la configuración, el outbox y la auditoría (globales): lo importan `MaterialesModule` y `ObrasModule` sin ciclos, como `TareasPuertosModule`.
- **`gastos-cliente.module.ts`:** importa `GastosClientePuertosModule`, `ObrasModule` (`AccesoObras`, como la 009), `ArchivosModule`, `ClientesModule` y `PdfModule`. Provee lo de arriba, más `AccesoCobros` y `DocumentoService` como en la 005.

**Cambios en módulos existentes:**
- materiales: el puerto se vuelve transaccional (§6.6);
- obras: puerto nuevo en la cancelación (§6.6);
- el registro de auditoría, errores, plantillas, entorno y `app.module`.

No se tocan cuotas, comprobantes, pagos ni recibos de la 004.

## 5. Modelo de datos
Una migración `20261228060000_gastos_cliente`, solo aditiva:
- tablas y enums nuevos;
- FK `RESTRICT`, CHECK en SQL, `created_at` y `updated_at`;
- ids que aceptan el uuid del cliente.

No cambia ninguna tabla existente; las relaciones inversas son solo de Prisma.

**Enums:**
- `modalidad_cuenta_cliente` (CUENTA_CORRIENTE, FONDO_ANTICIPADO);
- `estado_solicitud_gasto` (POR_APROBAR, APROBADA, RECHAZADA);
- `estado_gasto_cliente` (CARGADO, PENDIENTE_ACEPTACION, ACEPTADO, RECHAZADO, PAGADO);
- `origen_gasto_cliente` (MANUAL, COMPRA_MATERIAL);
- `a_nombre_de` (CLIENTE, ESTUDIO);
- `tipo_movimiento_cuenta` (PAGO_SALDO, DEPOSITO, DEVOLUCION);
- `estado_movimiento_cuenta` (SUBIDO, VALIDADO, RECHAZADO).

Se reutilizan `Moneda` (`schema.prisma:568`) y `MedioPago` (`:924`).

| Tabla (modelo) | Campos clave | Notas |
|---|---|---|
| `cuentas_cliente` (`CuentaCliente`) | `obra_id`, `moneda`, `modalidad`, `umbral numeric(14,2)? CHECK > 0`, `minimo_reposicion numeric(14,2)? CHECK ≥ 0`, `creada_por`, `version` | UNIQUE `(obra_id, moneda)`: una cuenta por obra y moneda (CA-1.1). `umbral` nulo usa el valor global (regla 6). `minimo_reposicion` nulo usa el 20 % del último depósito validado (H7). Sin columna de saldo (H5). |
| `cambios_cuenta_cliente` (`CambioCuentaCliente`) | `cuenta_id`, `detalle jsonb` (`{modalidad?, umbral?, minimoReposicion?}`, cada uno `{de, a}`), `usuario_id` | Historial de CA-1.2, como `CambioPlan`. Se inserta también al crear la cuenta (`de: null`). Índice `(cuenta_id, created_at)`. |
| `solicitudes_gasto_cliente` (`SolicitudGastoCliente`) | `cuenta_id`, `concepto varchar(200)`, `proveedor varchar(200)?`, `monto_estimado numeric(14,2) CHECK > 0`, `nota varchar(500)?`, `estado` DEFAULT POR_APROBAR, `solicitada_por`, `respondida_por?`, `respondida_en?`, `motivo?`, `version` | CHECK: `estado = 'POR_APROBAR'` ⇔ `respondida_por IS NULL`; `RECHAZADA` ⇒ `motivo IS NOT NULL`. Que ya se usó se sabe por el gasto que la referencia (UNIQUE allá). Índice `(cuenta_id, estado)`. |
| `gastos_cliente` (`GastoCliente`) | `cuenta_id`, `origen`, `solicitud_id?` UNIQUE FK, `compra_id?` UNIQUE FK `compras_material`, `concepto varchar(200)`, `proveedor varchar(200)`, `monto numeric(14,2) CHECK > 0`, `fecha date`, `a_nombre_de?`, `ticket_archivo_id?` UNIQUE, `estado`, `computable_en timestamptz?`, `cargado_por`, `aceptado_por?`, `aceptado_en?`, `rechazado_por?`, `rechazado_en?`, `motivo_rechazo?`, `pagado_en?`, `version` | CHECK: <br>- `origen = 'MANUAL'` ⇔ `compra_id IS NULL`; <br>- `MANUAL` ⇒ `a_nombre_de IS NOT NULL`; <br>- `PENDIENTE_ACEPTACION` ⇒ `origen = 'MANUAL' AND ticket_archivo_id IS NULL`; <br>- `estado IN ('CARGADO','ACEPTADO','PAGADO')` ⇔ `computable_en IS NOT NULL`; <br>- `PAGADO` ⇔ `pagado_en IS NOT NULL`; <br>- `RECHAZADO` ⇒ `motivo_rechazo IS NOT NULL`. <br>El gasto de compra no copia el comprobante: lo lee de la compra, que puede cambiarlo después (009 H7). Índices `(cuenta_id, estado)` y `(cuenta_id, computable_en, id)`. |
| `movimientos_cuenta_cliente` (`MovimientoCuentaCliente`) | `cuenta_id`, `tipo`, `estado`, `monto_declarado numeric(14,2) CHECK > 0`, `monto numeric(14,2)?` (acreditado), `fecha date`, `fecha_acreditacion date?`, `medio`, `comprobante_archivo_id` UNIQUE NOT NULL, `subido_por`, `revisado_por?`, `revisado_en?`, `motivo_rechazo?`, `recibo_numero?` UNIQUE, `recibo_pdf_key?`, `recibo_emitido_en?`, `version` | CHECK: <br>- `VALIDADO` ⇔ `monto IS NOT NULL AND fecha_acreditacion IS NOT NULL`; <br>- `tipo <> 'DEVOLUCION' AND estado = 'VALIDADO'` ⇔ `recibo_numero IS NOT NULL`; <br>- `DEVOLUCION` ⇒ `estado = 'VALIDADO' AND recibo_numero IS NULL`; <br>- `RECHAZADO` ⇒ `motivo_rechazo IS NOT NULL`. <br>El pago manual y la devolución nacen VALIDADO. Índices `(cuenta_id, estado)` y `(estado)` para el panel. |

**Relaciones inversas:**
- `Obra.cuentasCliente CuentaCliente[]`;
- `CompraMaterial.gastoCliente GastoCliente?`;
- `Usuario`: una relación con nombre por cada columna de usuario;
- `Archivo`: `gasto_cliente_ticket` y `movimiento_cuenta_comprobante`, 1-1 con nombre, como `pago_contratista_comprobante`.

No hay datos para migrar.

## 6. Contratos / interfaces
Todo bajo `/api/v1`, con `version` en las transiciones. Errores comunes:
- versión vieja: 409 `CUENTA_MODIFICADA`, `SOLICITUD_MODIFICADA`, `GASTO_MODIFICADO` (ya existe) o `MOVIMIENTO_MODIFICADO`;
- transición no permitida u obra en un estado que no admite la acción: 409 `TRANSICION_INVALIDA`;
- forma inválida o fecha futura: 400 `VALIDACION`.

Los montos van y vuelven como texto con dos decimales.

### 6.1 Cuentas
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `PUT /obras/{obraId}/cuenta-cliente/{moneda}` `{modalidad, umbral: string\|null, minimoReposicion: string\|null, version?}` | `gastos-cliente/EDITAR` + ARQUITECTA | CA-1.1 y CA-1.2. Crea la cuenta (201) o la actualiza (200, `version` obligatoria). Obra en `ESTADOS_CON_MOVIMIENTO` con `FOR SHARE`; cuenta con `FOR UPDATE`. Si cambia la modalidad y `saldo ≠ 0`: 409 `SALDO_NO_CERO` con `detalle: {saldo, moneda}`. Toda diferencia va a `cambios_cuenta_cliente` y a la auditoría `GASTOS_CLIENTE_CUENTA_CONFIGURADA` (parámetros, Constitución IV). Bajar el mínimo o el umbral no cambia nada ya cargado. |
| `GET /obras/{obraId}/cuenta-cliente` | `gastos-cliente/LEER` | Vista de la cuenta (CA-4.1): `{obra{id, nombre, estado}, cuentas[{id, version, moneda, modalidad, umbral, umbralPorDefecto: bool, minimoReposicion, minimoPorDefecto: bool, bajoMinimo, resumen}], solicitudes[], gastos[], movimientos[], historial[], liquidada, puedo{configurar, solicitar, cargarGasto, decidir, pagar, validar, registrarPago, devolver}}`. Sin cuentas: `cuentas: []` (la web ofrece "Configurar" a la Arquitecta). El cliente con una obra ajena recibe 404. |
| `GET /gastos-cliente/cuentas` | LEER + ARQUITECTA o ADMINISTRACION | Lista del estudio: `[{obra{id, nombre, estado}, cliente{nombre}, moneda, modalidad, resumen}]`, para Administración (reportes, perfil de la spec). Al cliente: 403. |

### 6.2 Archivos (tus, `entidadId = obraId`, `idDelCliente`)
| Entidad | Quién | Qué |
|---|---|---|
| `gastos-cliente-ticket` | `gastos-cliente/EDITAR` + ARQUITECTA; obra en `ESTADOS_CON_MOVIMIENTO` | Ticket o foto del gasto: imagen comprimida en el celular y recomprimida sin EXIF ni ubicación (como la 007), o PDF (CA-2.1, H12). |
| `gastos-cliente-comprobante` | `comprobantes-recibos/EDITAR` (cliente, más `exigirTitularOCompleto` sobre el cliente de la obra) o `comprobantes-recibos/APROBAR` (Administración) | Comprobante de transferencia del pago o depósito; recibo firmado o comprobante del pago manual y de la devolución. Imagen o PDF. |
| `gastos-cliente-recibo` | interna (`autorizar` siempre 403) | PDF del recibo, solo para declarar la carpeta del cliente. |

### 6.3 Solicitudes de aprobación (RF-3)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `POST /cuentas-cliente/{cuentaId}/solicitudes` `{id, concepto, montoEstimado, proveedor?, nota?}` | EDITAR + ARQUITECTA | CA-3.1. Obra en `ESTADOS_CON_MOVIMIENTO`. Queda POR_APROBAR. Idempotente. Auditoría `GASTOS_CLIENTE_SOLICITUD_ENVIADA`; outbox `solicitud-enviada`. Se puede pedir aunque el monto no supere el umbral. |
| `POST /solicitudes-gasto/{id}/aprobar` `{version}` | `gastos-cliente/APROBAR` + `exigirClienteQueDecide` | POR_APROBAR → APROBADA (CA-4.2). Auditoría con contexto (IP y User-Agent); outbox `respuesta-cliente`. |
| `POST /solicitudes-gasto/{id}/rechazar` `{version, motivo}` | ídem | POR_APROBAR → RECHAZADA, final; motivo obligatorio (H3). |

### 6.4 Gastos (RF-2, RF-4)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `POST /cuentas-cliente/{cuentaId}/gastos` `{id, concepto, proveedor, monto, fecha, aNombreDe, ticketId?, solicitudId?}` | EDITAR + ARQUITECTA | Detalle en el cuadro siguiente. |
| `POST /gastos-cliente/{id}/aceptar` `{version}` | APROBAR + `exigirClienteQueDecide` | PENDIENTE_ACEPTACION → ACEPTADO (CA-2.3, CA-4.2), con `computable_en = ahora`; después, `reimputar`. Auditoría con contexto; outbox `respuesta-cliente`. |
| `POST /gastos-cliente/{id}/rechazar` `{version, motivo}` | ídem | PENDIENTE_ACEPTACION → RECHAZADO con motivo; final, no suma (CA-2.5). |
| `GET /gastos-cliente/{id}/ticket?miniatura` | LEER, alcance de la obra | El ticket del gasto o, si es de compra, el comprobante de la compra; 404 si no tiene. |

**`POST …/gastos`, paso a paso** (una transacción):
1. Obra con `FOR SHARE`, en `ESTADOS_CON_MOVIMIENTO` (H11); cuenta con `FOR UPDATE`.
2. Si viene `solicitudId`: tiene que ser de esa cuenta, estar APROBADA y no tener gasto (422 `SOLICITUD_GASTO_INVALIDA`). Si no viene y `superaUmbral(monto, umbralDe(cuenta))`: 409 `APROBACION_PREVIA_REQUERIDA` con `detalle: {umbral, moneda}` (CA-3.1). El monto puede diferir del estimado (CA-3.2).
3. Con `ticketId` (`exigirTicket`: entidad, obra y subido por `u`, sin usar; si no, 422 `COMPROBANTE_INVALIDO`): queda CARGADO con `computable_en = ahora` (CA-2.2).
4. Sin `ticketId`: queda PENDIENTE_ACEPTACION, sin sumar (CA-2.3), con outbox `gasto-por-aceptar`. Si vino de una solicitud aprobada sin ticket, igual queda pendiente (H2).
5. `reimputar` (imputación y aviso de reposición).
6. Auditoría `GASTOS_CLIENTE_GASTO_CARGADO`. Idempotente por `id`.
7. Respuesta: `{gasto, resumen}`.

### 6.5 Movimientos: pago, depósito, validación, recibo y devolución (RF-4, RF-5)
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `POST /cuentas-cliente/{cuentaId}/pagos` `{id, monto, fecha, comprobanteId}` | `comprobantes-recibos/EDITAR` + `exigirClienteQueDecide` | CA-4.3 y CA-5.1. Obra en `ESTADOS_CON_MOVIMIENTO`. `tipo` según la modalidad actual: PAGO_SALDO en cuenta corriente, DEPOSITO en fondo. Medio TRANSFERENCIA. Queda SUBIDO. Cualquier monto positivo (H4). Idempotente. Auditoría `GASTOS_CLIENTE_COMPROBANTE_SUBIDO`; outbox `comprobante-subido`. |
| `GET /gastos-cliente/comprobantes?estado=SUBIDO` | `comprobantes-recibos/APROBAR` (Administración) | Panel: `[{movimiento, cuenta{id, moneda, modalidad}, obra{id, nombre}, cliente{nombre}, resumen}]`. |
| `POST /movimientos-cuenta/{id}/validar` `{version, montoAcreditado, fechaAcreditacion}` | `comprobantes-recibos/APROBAR` + ADMINISTRACION | Detalle en el cuadro siguiente. |
| `POST /movimientos-cuenta/{id}/rechazar` `{version, motivo}` | ídem | SUBIDO → RECHAZADO con motivo. Auditoría `GASTOS_CLIENTE_COMPROBANTE_RECHAZADO`; outbox `comprobante-rechazado`. Se permite en cualquier estado de la obra. Ya revisado: 409 `COMPROBANTE_YA_REVISADO`. |
| `POST /cuentas-cliente/{cuentaId}/pagos-manuales` `{id, monto, medio, fechaAcreditacion, adjuntoId}` | APROBAR + ADMINISTRACION | Efectivo con recibo firmado o transferencia recibida sin comprobante del cliente (Constitución VII, H13). Nace VALIDADO, con recibo `REC` y el mismo flujo de validar. Obra en `ESTADOS_CON_MOVIMIENTO`. Auditoría `GASTOS_CLIENTE_PAGO_MANUAL`. |
| `POST /cuentas-cliente/{cuentaId}/devoluciones` `{id, monto, medio, fecha, comprobanteId}` | APROBAR + ADMINISTRACION | H8: el estudio devuelve un saldo a favor para liquidar la cuenta (CA-7.1). `monto ≤ saldo a favor`; si no, 422 `DEVOLUCION_SUPERA_SALDO`. Nace VALIDADO, sin recibo. Obra en `ESTADOS_CON_MOVIMIENTO` o FINALIZADA (no en CANCELADA: la devolución la hace la 005). Auditoría `GASTOS_CLIENTE_DEVOLUCION`; outbox `devolucion-registrada`. |
| `GET /movimientos-cuenta/{id}/comprobante` · `GET /movimientos-cuenta/{id}/recibo` | LEER (`comprobantes-recibos` o `gastos-cliente`), alcance de la obra | Archivo; PDF archivado o armado en el momento si el worker todavía no terminó (como `recibos.service.ts:152-169`). |

**Validar, paso a paso** (una transacción, ids en orden):
1. Cuenta con `FOR UPDATE`, después el movimiento, que tiene que seguir SUBIDO (409 `COMPROBANTE_YA_REVISADO`).
2. Pasa a VALIDADO con `monto = montoAcreditado`, `fecha_acreditacion`, quién revisó y cuándo.
3. `recibo_numero = siguienteNumeroDe(tx, 'REC', año argentino)`: misma serie que la 004 (MVP §18.2).
4. `reimputar`: los gastos cubiertos pasan a PAGADO (CA-4.3).
5. Outbox `pago-validado`. Lo consumen dos:
   - `gastos-cliente-recibos`: arma el PDF con `plantillaRecibo` (concepto "Gastos del cliente", o "Gastos del cliente: depósito al fondo"; obra; medio; moneda) y guarda `recibo_pdf_key`;
   - `gastos-cliente-avisos`: email al cliente.
6. Se permite en cualquier estado de la obra: la plata ya llegó. Mismo criterio que N-017 para la cuota en validación (riesgo en §10).
7. Auditoría `GASTOS_CLIENTE_PAGO_VALIDADO`. Idempotente: repetir con la misma versión ya consumida da 409.

### 6.6 Puertos
| Puerto | Hoy | Con la 012 |
|---|---|---|
| `APROBACION_COMPRA_CLIENTE` (009) | `exigirAprobacion(obraId, monto, moneda)`, nulo, llamado **antes** de la transacción (`compras.service.ts:101-103`) | `cargarCompra(tx, c)`, llamado **dentro** de la transacción de la compra, después de `tx.compraMaterial.create` (`:121`). Detalle debajo del cuadro. |
| Evento `materiales.compra-cliente-registrada` (009) | consumidor nulo `materiales-registro` | Sin cambios de código: queda como constancia (N-022). El cargo ya no depende de él. Se actualiza el comentario de `avisos/sin-consumidor.ts` y de `eventos.ts`. |
| `CUENTA_CLIENTE.aLiquidar(obraId)` (005, nuevo) | — | `{[moneda]: string}` con `−saldo` de cada cuenta. `cancelacion.service.ts` suma esas monedas a `monedas()` y pone `gastos = sumar(m.gastos, aLiquidar[moneda] ?? 0)` en `partes()`. Los gastos `PENDIENTE_ACEPTACION` y las solicitudes no cuentan por construcción (CA-7.2). |
| `CUENTA_CLIENTE.liquidada(obraId)` (nuevo, para la 019) | — | `true` si cada cuenta tiene saldo 0, sin movimientos SUBIDO ni gastos PENDIENTE_ACEPTACION (CA-7.1, H9). La 019 lo conecta a la guarda del acta; hoy lo usa la vista (`liquidada`). |

**`cargarCompra`, paso a paso.** Se llama solo si `paga = CLIENTE`:
1. Cuenta `(obraId, moneda)` con `FOR UPDATE`; si no existe, 422 `CUENTA_CLIENTE_SIN_CONFIGURAR` (H1).
2. Si viene `solicitudId`, la valida (422 `SOLICITUD_GASTO_INVALIDA`). Si no viene y el monto supera el umbral, 409 `APROBACION_PREVIA_REQUERIDA`.
3. Crea el gasto CARGADO con `origen = COMPRA_MATERIAL`, `compra_id`, `concepto = "Materiales: " + materiales de los pedidos` (truncado a 200; sin tareas ni contratistas), `proveedor` y `fecha` de hoy, y `a_nombre_de = null` (H14).
4. `reimputar`.
5. Auditoría `GASTOS_CLIENTE_GASTO_CARGADO` con `origen`.

Firmas:
```ts
// materiales/puertos/puertos.ts (reemplaza a exigirAprobacion y a la clase nula)
export interface AprobacionCompraClientePort {
  cargarCompra(
    tx: Prisma.TransactionClient,
    c: { compraId: string; obraId: string; monto: string; moneda: 'ARS' | 'USD';
         solicitudId: string | null; materiales: string[]; usuarioId: string },
  ): Promise<void>;
}
// obras/puertos/puertos.ts
export const CUENTA_CLIENTE = 'CuentaClientePort';
export interface CuentaClientePort {
  /** CA-7.2: positivo, el cliente debe; negativo, el estudio devuelve. */
  aLiquidar(obraId: string): Promise<Partial<Record<Moneda, string>>>;
  /** CA-7.1 (019): saldo cero y nada pendiente en todas las monedas. */
  liquidada(obraId: string): Promise<boolean>;
}
```
`nuevaCompra` (`materiales/esquemas.ts:83`) suma `solicitudId: id.optional()`. Con `paga = ESTUDIO` y `solicitudId` responde 400.

### 6.7 Proyecciones
- **Gasto:** `{id, origen, concepto, proveedor, monto, montoEstimado (de la solicitud, o null), fecha, aNombreDe, estado, tieneTicket, motivo, aceptadoEn?, rechazadoEn?, pagadoEn?, cargadoEn, version}`. Al cliente no se le devuelven ids de usuarios internos ni `compraId`.
- **Solicitud:** `{id, concepto, proveedor, montoEstimado, nota, estado, motivo, respondidaEn?, gastoId?, version}`.
- **Movimiento:** `{id, tipo, estado, montoDeclarado, monto, fecha, fechaAcreditacion, medio, motivo, recibo{numero, emitidoEn}?, tieneComprobante, version}`.
- **Resumen:** `{acreditado, devuelto, gastado, saldo, sentido, porAceptar, porAprobar, porValidar, minimo?, bajoMinimo}`.
- Las fechas van con `aDia(...)`. Nunca se devuelven `Decimal` ni modelos de Prisma.

### 6.8 Eventos (outbox), avisos, auditoría y errores
Clave `cuenta-cliente-<cuentaId>` (N-022). Payloads solo con ids (salvo la reposición, que lleva montos para el email). Consumidor `gastos-cliente-avisos`; el PDF lo hace `gastos-cliente-recibos`.

| Tópico | Payload | Aviso (email hasta la 018) |
|---|---|---|
| `gastos-cliente.solicitud-enviada` | `{solicitudId}` | `SOLICITUD_GASTO_CLIENTE` al titular: concepto, monto estimado, enlace a `/mi-obra/gastos`. |
| `gastos-cliente.gasto-por-aceptar` | `{gastoId}` | `GASTO_CLIENTE_POR_ACEPTAR` al titular. |
| `gastos-cliente.respuesta-cliente` | `{tipo: 'SOLICITUD'\|'GASTO', id}` | `RESPUESTA_GASTO_CLIENTE` a la Arquitecta que solicitó o cargó: aprobada o rechazada, aceptado o rechazado, con motivo. |
| `gastos-cliente.comprobante-subido` | `{movimientoId}` | `COMPROBANTE_CUENTA_SUBIDO` a Administración activa (como `comprobantes.service.ts:440-470`). |
| `gastos-cliente.comprobante-rechazado` | `{movimientoId}` | `COMPROBANTE_CUENTA_RECHAZADO` a quien lo subió y al titular. |
| `gastos-cliente.pago-validado` | `{movimientoId}` | PDF del recibo (`gastos-cliente-recibos`) y `PAGO_CUENTA_VALIDADO` a quien lo subió y al titular, con número de recibo (aviso de pago obligatorio). |
| `gastos-cliente.devolucion-registrada` | `{movimientoId}` | `DEVOLUCION_CUENTA_REGISTRADA` al titular. |
| `gastos-cliente.reposicion` | `{cuentaId, saldo, minimo}` | `REPOSICION_FONDO_CLIENTE` al titular (CA-5.2). |

Los destinatarios del cliente se arman con H10. Si quien recibe el aviso es quien hizo la acción, no se le manda.

**Auditoría nueva:** `GASTOS_CLIENTE_CUENTA_CONFIGURADA`, `GASTOS_CLIENTE_SOLICITUD_ENVIADA`, `GASTOS_CLIENTE_SOLICITUD_APROBADA`, `GASTOS_CLIENTE_SOLICITUD_RECHAZADA`, `GASTOS_CLIENTE_GASTO_CARGADO`, `GASTOS_CLIENTE_GASTO_ACEPTADO`, `GASTOS_CLIENTE_GASTO_RECHAZADO`, `GASTOS_CLIENTE_COMPROBANTE_SUBIDO`, `GASTOS_CLIENTE_PAGO_VALIDADO`, `GASTOS_CLIENTE_COMPROBANTE_RECHAZADO`, `GASTOS_CLIENTE_PAGO_MANUAL`, `GASTOS_CLIENTE_DEVOLUCION`. Van con `entidad`, `entidadId`, `obraId` y `contexto`.

**Errores nuevos:**
- `SALDO_NO_CERO` 409: "Para cambiar la modalidad, el saldo tiene que estar en cero".
- `CUENTA_CLIENTE_SIN_CONFIGURAR` 422: "Configurá la cuenta del cliente en esa moneda".
- `APROBACION_PREVIA_REQUERIDA` 409: "Supera el umbral: hace falta la aprobación previa del cliente".
- `SOLICITUD_GASTO_INVALIDA` 422.
- `CUENTA_MODIFICADA` 409, `SOLICITUD_MODIFICADA` 409, `MOVIMIENTO_MODIFICADO` 409.
- `DEVOLUCION_SUPERA_SALDO` 422.

Se reutilizan `GASTO_MODIFICADO`, `COMPROBANTE_INVALIDO`, `COMPROBANTE_YA_REVISADO`, `PERMISO_INSUFICIENTE`, `TRANSICION_INVALIDA`, `VALIDACION`, `NO_ENCONTRADO`, `SIN_PERMISO` e `ID_EN_USO`.

### 6.9 Visibilidad por perfil
- **Arquitecta:** todas las cuentas, tickets, comprobantes y recibos. Configura, solicita y carga. No valida.
- **Administración:** todas las cuentas y archivos, tickets incluidos: son comprobantes de gastos, no fotos de obra (como N-046). Valida, rechaza, registra pagos manuales y devoluciones. Ve la lista del estudio. No configura ni carga (H6).
- **Cliente y contacto Completo:** solo las cuentas de sus obras. Ven gastos (todos los estados, con motivo), montos estimado y real, tickets, saldos, movimientos y recibos. Aceptan, rechazan, aprueban y pagan. Las compras directas siguen en `/mi-obra/entregas` (009).
- **Contacto Solo lectura:** mira; aceptar, aprobar, rechazar y pagar dan 403.
- **Diseñador, Contratista y Sis:** 403 en todo (matriz).
- **Fuera de las respuestas al cliente:** pedidos, tareas y contratistas de la compra; ids de usuarios internos.

**Permisos:**
- `gastos-cliente` ya tiene Arq E (LEER + EDITAR), Cli A (LEER + APROBAR) y Adm E. El contacto toma la columna del cliente y el guard aplica el recorte de RF-8 (`permisos.guard.ts:42`).
- Pagar y validar usan `comprobantes-recibos` (Cli E, Adm A, Arq L), que es el circuito de la 004 (regla 5, N-050).
- **No hace falta migración de permisos.** Las dos filas existen desde la semilla de la 001, y `permisos_base_27_12` no las tocó porque no cambiaban.

### 6.10 Web
**Rutas nuevas**
- **`app/(estudio)/obras/[id]/gastos/page.tsx` + `gastos.tsx`** (Arquitecta y Administración). Una tarjeta por moneda con modalidad, saldo ("A favor del cliente" o "Debe el cliente"), umbral y mínimo. Debajo, solicitudes, gastos y movimientos con estado, motivo y recibo. Acciones según `puedo`:
  - **Configurar** (Arquitecta): modalidad, umbral y mínimo, con "usar el valor por defecto". Ante 409 `SALDO_NO_CERO`, muestra el saldo.
  - **Cargar gasto** (Arquitecta, mobile-first): concepto, proveedor, monto, fecha, a nombre de, ticket con `comprimir` y la cola tus, y solicitud aprobada (opcional). Ante 409 `APROBACION_PREVIA_REQUERIDA`, ofrece "Pedir aprobación" con los mismos datos.
  - **Pedir aprobación** (Arquitecta).
  - **Registrar pago en efectivo** y **Devolver saldo a favor** (Administración).
  - Enlace desde la carpeta (`carpeta.tsx`, pestaña Pagos y resumen) para la Arquitecta y Administración.
- **`app/(estudio)/mi-obra/gastos/page.tsx` + `mis-gastos.tsx`** (cliente y contacto, mobile-first):
  - saldo por moneda en lenguaje llano ("Tenés $ X a tu favor" o "Para pagar: $ X"), con `Aviso` si el fondo bajó del mínimo;
  - "Para revisar": solicitudes y gastos sin ticket, con **Aprobar** o **Aceptar** con `Deslizar` y **Rechazar** con motivo;
  - lista de gastos con ticket y los dos montos si vienen de una solicitud;
  - **Pagar** (cuenta corriente, monto sugerido = deuda) o **Depositar** (fondo), con comprobante por tus;
  - recibos y "¿Compraste algo vos?", que lleva a `/mi-obra/entregas` (RF-6).
  - Sin acciones para el contacto Solo lectura (según `puedo`).
  - `mi-obra.tsx` suma "Gastos (N para revisar)".
- **`administracion/cobros/panel.tsx`:** vista nueva "Gastos del cliente" (`gastos-cliente.tsx`): comprobantes por validar (validar con monto y fecha prellenados, rechazar con motivo) y la lista de cuentas con saldo.
- **`components/materiales/materiales-obra.tsx`:** con "Paga el cliente", selector de solicitudes aprobadas sin usar en esa moneda (de `GET /obras/{id}/cuenta-cliente`) y el umbral como pista. La API decide.

**Librerías**
- `lib/gastos-cliente.ts` (puro, con tests en `tests/unit/gastos-cliente.test.ts`): textos de estado y modalidad, sentido del saldo para el cliente, centavos y armado de pedidos.
- `lib/subidas.ts`: `DestinoGastosCliente = {entidad: "gastos-cliente-ticket" | "gastos-cliente-comprobante"; entidadId}` se suma a `DestinoConId`; los dos admiten PDF.
- `lib/api/schema.d.ts` se regenera (`npm run openapi:exportar` en el backend).

**Variables de entorno** (pasan a la 020): `GASTOS_CLIENTE_UMBRAL_ARS` (100000), `GASTOS_CLIENTE_UMBRAL_USD` (100), `GASTOS_CLIENTE_REPOSICION_PCT` (20), `GASTOS_CLIENTE_ARCHIVO_MAX_BYTES` (10485760).

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|---|---|---|
| CA-1.1 | `PUT /obras/{id}/cuenta-cliente/{moneda}`, UNIQUE `(obra_id, moneda)` | e2e `gastos-cliente-cuentas`: <br>- ARS en cuenta corriente y USD en fondo en la misma obra; <br>- el cliente, Administración y el Diseñador no configuran (403); <br>- obra Cancelada o Cerrada: 409; <br>- la vista devuelve las dos cuentas. |
| CA-1.2 | `SALDO_NO_CERO`, `cambios_cuenta_cliente`, auditoría | e2e: <br>- con saldo 0 cambia y aparece en `historial`; <br>- con un gasto cargado da 409 con `detalle.saldo`; <br>- versión vieja: 409 `CUENTA_MODIFICADA`. |
| CA-2.1 | tus `gastos-cliente-ticket`, `POST …/gastos`, `exigirTicket` | e2e `gastos-cliente-gastos`: <br>- carga con todos los campos y ticket JPEG guardado sin EXIF, o PDF; <br>- ticket de otra obra u otro usuario: 422; <br>- sin `aNombreDe`: 400; <br>- fecha futura: 400; <br>- reintento con el mismo id: 200. <br>Playwright (celular) con foto. |
| CA-2.2 | CARGADO con `computable_en`, `reimputar` | unit `saldo`; e2e: el saldo baja por el monto. |
| CA-2.3 | PENDIENTE_ACEPTACION, `aceptar` | unit `estados`; e2e: <br>- sin ticket no suma; <br>- el cliente acepta y suma; <br>- email `GASTO_CLIENTE_POR_ACEPTAR`; <br>- aceptar dos veces: 409. |
| CA-2.4 | `CuentaClienteReal.cargarCompra` en la transacción de la compra, `solicitudId` en `nuevaCompra` | e2e `gastos-cliente-compras` (reemplaza a `materiales-compras.e2e-spec.ts:153-212`): <br>- compra bajo el umbral: gasto CARGADO con el comprobante de la compra; <br>- sobre el umbral sin solicitud: 409 y ninguna compra; <br>- con solicitud aprobada: 201 y gasto vinculado; <br>- solicitud usada o rechazada: 422; <br>- sin cuenta: 422 y ninguna compra; <br>- dos compras simultáneas con la misma solicitud: una sola; <br>- cambiar el comprobante de la compra cambia el ticket del gasto. |
| CA-2.5 | RECHAZADO final con motivo | unit `estados`; e2e: <br>- sin motivo: 400; <br>- rechazado no suma, no se acepta ni se paga (409); <br>- email a la Arquitecta. |
| CA-3.1 | solicitudes, `APROBACION_PREVIA_REQUERIDA`, `superaUmbral` | unit `parametros` (borde: igual al umbral no supera; umbral por obra y por defecto, ARS y USD); e2e `gastos-cliente-solicitudes`: <br>- cargar sobre el umbral sin solicitud: 409; <br>- con la solicitud POR_APROBAR: 422; <br>- aprobada: 201; <br>- rechazar sin motivo: 400; <br>- el contacto Completo aprueba; <br>- el Solo lectura, 403. |
| CA-3.2 | `montoEstimado` en el gasto | e2e: gasto de $ 130.000 desde una solicitud de $ 120.000; el cliente ve los dos. |
| CA-4.1 | `GET /obras/{id}/cuenta-cliente`, `GET …/ticket` | e2e: <br>- el cliente ve gastos, tickets y saldo por moneda con signo y `sentido`; <br>- otra obra: 404. <br>Playwright portal. |
| CA-4.2 | `aceptar`, `rechazar`, `aprobar` con `exigirClienteQueDecide` | e2e (CA-2.3, CA-3.1) más visibilidad de contactos. |
| CA-4.3 | `POST …/pagos`, `validar`, recibo `REC`, `reimputar` → PAGADO | unit `imputar` (FIFO, parcial, exacto, de más); e2e `gastos-cliente-pagos`: <br>- comprobante → Administración valida → recibo `REC-AAAA-NNNN` correlativo con los de la 004; <br>- el PDF dice "Gastos del cliente"; <br>- los gastos cubiertos quedan `PAGADO`; <br>- el pago parcial deja el resto sin pagar; <br>- la cuota y el % pagado de la obra no cambian (004 CA-9.2); <br>- rechazar con motivo manda email; <br>- dos validaciones simultáneas: una. <br>Playwright: Administración valida. |
| CA-5.1 | DEPOSITO según la modalidad, el mismo circuito | e2e: un depósito validado sube el saldo; los gastos siguientes se descuentan y quedan PAGADO mientras haya fondo. |
| CA-5.2 | `minimoDe`, `cruzoMinimo`, outbox `reposicion` | unit `parametros`; e2e: <br>- con un depósito de 100.000 y un mínimo del 20 %, un gasto que deja el saldo en 15.000 manda un solo email; <br>- otro gasto debajo no repite; <br>- tras reponer, vuelve a avisar al cruzar; <br>- el mínimo por obra pisa el 20 %. |
| CA-6.1 | compra directa de la 009 sin cambios, enlace en el portal | e2e `gastos-cliente-gastos`: una compra directa del cliente (`POST /obras/{id}/compras-directas`) crea la entrega y no cambia el saldo ni crea gastos. Playwright: el enlace lleva a entregas. |
| CA-7.1 | `CUENTA_CLIENTE.liquidada`, devolución (H8), `liquidada` en la vista | e2e `gastos-cliente-liquidacion`: <br>- liquidada = false con deuda, con un comprobante SUBIDO o con un gasto pendiente; <br>- true tras pagar; <br>- un fondo a favor queda true tras la devolución; <br>- devolución de más: 422. |
| CA-7.2 | `CUENTA_CLIENTE.aLiquidar`, `cancelacion.service.ts` (`monedas`, `partes`) | unit `aLiquidar`; e2e: <br>- cancelar con deuda en cuenta corriente suma `gastos` y lo que el cliente paga; <br>- un fondo con saldo a favor resta en `gastos` y suma a lo que el estudio devuelve; <br>- una cuenta USD en una obra ARS crea la liquidación USD; <br>- pendientes y solicitudes no cuentan; <br>- obra sin cuentas: liquidación igual que hoy. |
| Regla 1 | PENDIENTE_ACEPTACION sin ticket | e2e (CA-2.3) |
| Regla 2 | umbral en gastos y en la compra de la 009 | e2e (CA-3.1, CA-2.4) |
| Regla 3 | UNIQUE `(obra_id, moneda)`, `resumen` por cuenta | unit `saldo`; e2e: un pago en USD no cambia el saldo en ARS |
| Regla 4 | `liquidada` | e2e (CA-7.1) |
| Regla 5 | movimientos propios, `comprobantes-recibos`, serie `REC` sin cuota | e2e (CA-4.3): `cuotas`, `pagos` y `recibos` de la 004 no cambian; `ejecutado-vs-pagado` igual |
| Regla 6 | `ParametrosGastosCliente`, `umbral` y `minimo_reposicion` por cuenta | unit `parametros`; e2e (CA-3.1, CA-5.2) |
| RNF (constitución: visibilidad, auditoría, montos exactos) | `acceso.ts`, auditoría, `decimal.ts`, serializadores | e2e `gastos-cliente-visibilidad`: <br>- seis perfiles y los dos permisos de contacto; <br>- el cliente de otra obra recibe 404; <br>- recorrido de las respuestas al cliente sin `compraId`, pedidos, tareas ni ids internos. <br>Además: <br>- e2e: una fila de `registro_auditoria` por acción, con IP; <br>- unit `saldo` con `0.10 + 0.20`; <br>- `serializadores.spec.ts` con `src/modules/gastos-cliente`. |
| Máquinas de estado (Constitución IV y XI) | `dominio/estados.ts` | unit de tabla de las tres máquinas; e2e: transiciones no listadas dan 409 |

## 8. Decisiones de diseño sobre huecos de la spec
Registradas en `DECISIONES.md` (§13) y en la sección "Decisiones del plan" de la spec.
- **H1.** No hay cuenta implícita. Antes del primer gasto, solicitud, pago o compra que paga el cliente, la Arquitecta configura la cuenta de esa moneda (modalidad elegida por el cliente, CA-1.1). Si no está configurada: 422 `CUENTA_CLIENTE_SIN_CONFIGURAR`, también en la compra de la 009.
- **H2.** Un gasto cargado desde una solicitud aprobada pero sin ticket igual queda `Pendiente de aceptación` (regla 1). La aprobación previa no reemplaza al ticket.
- **H3.** "Supera el umbral" es estricto (`>`). Rechazar una solicitud exige motivo, igual que rechazar un gasto sin ticket (CA-2.5). La Arquitecta puede pedir aprobación aunque el monto no supere el umbral.
- **H4.** Pagos y depósitos de cualquier monto. No hay cuota que cubrir (D-008 aplica a cuotas). Se imputan de más viejo a más nuevo, según cuándo empezó a contar cada gasto. El excedente queda a favor del cliente.
- **H5.** Saldo calculado, no guardado. Un gasto pasa a `Pagado` cuando los créditos lo cubren: en fondo anticipado, al cargarse si el fondo alcanza; en cuenta corriente, al validarse el pago. La imputación es monótona: un `Pagado` no vuelve atrás.
- **H6.** Solo la Arquitecta configura, solicita y carga, aunque la matriz dé EDITAR también a Administración. Administración valida, registra pagos manuales y devoluciones y mira la lista (tabla de actores de la spec).
- **H7.** El ajuste por obra es un umbral y un mínimo **absolutos** por cuenta; nulo usa el global (umbral por moneda; mínimo = 20 % del último depósito validado). El aviso de reposición se manda una vez por cruce (de ≥ mínimo a < mínimo).
- **H8.** El saldo a favor se devuelve con una **devolución** registrada por Administración: comprobante obligatorio, `monto ≤ saldo a favor`, sin recibo `REC` porque no es un cobro. Así la cuenta se puede liquidar antes del acta (CA-7.1). Con la obra cancelada no se usa: devuelve la 005.
- **H9.** "Liquidada" (para la 019): saldo cero en todas las monedas, sin comprobantes por validar y sin gastos pendientes de aceptación. Las solicitudes sin comprar no cuentan.
- **H10.** Los avisos al cliente van al titular. Los de comprobante rechazado y pago validado, también a quien lo subió (como la 004, H9). No se manda email por un gasto con ticket ni por una compra de la 009: el cliente los ve en su portal.
- **H11.** Configurar, solicitar, cargar, decidir y pagar solo con la obra Pendiente de inicio, En curso o Suspendida. Validar y rechazar comprobantes, en cualquier estado (la plata ya llegó). Devolver, también en Finalizada.
- **H12.** El ticket puede ser foto (comprimida y sin EXIF) o PDF. Los archivos van en la carpeta del cliente: `permisos.md` §2 da "Gastos del cliente" a Arq, Cli y Adm.
- **H13.** Administración registra pagos en efectivo con recibo firmado, o transferencias sin comprobante del cliente (Constitución VII, como 004 RF-4). Llevan recibo `REC`.
- **H14.** El gasto de una compra de la 009 no tiene "a nombre de" (la compra no lo registra) y muestra el comprobante vigente de la compra. Su concepto lista los materiales, nunca tareas ni contratistas.
- **H15.** No hay pestaña nueva en la carpeta: hay una página `/obras/[id]/gastos` enlazada desde Pagos y el resumen, `/mi-obra/gastos` para el cliente y una vista en el panel de cobros. Evita tocar `pestanas.ts` y sus tests.
- **H16.** Un pago validado después de la cancelación no rehace la liquidación ya propuesta. Es el mismo criterio que N-017 para la cuota en validación (riesgo en §10).

## 9. Alternativas consideradas
- **Crear una cuota de la 004 por cada pago o depósito:** descartada. Las cuotas exigen `presupuesto_id`, número y pago único (D-008), y entran en el % pagado, el plan, los morosos, el total de `ComprometidoReal` y el `cobrado` de la cancelación. Habría que excluirlas en cada lugar, contra la regla 5.
- **Volver nulo `cuota_id` en comprobantes, pagos y recibos:** descartada. Altera tablas e invariantes de la 004 (`@@unique([cuotaId])` en pagos, recibos que siempre tienen cuota) y todos sus consumidores. La numeración compartida `REC` alcanza para la serie única del MVP §18.2.
- **Cargo asíncrono por el consumidor de `compraClienteRegistrada`:** descartada. No puede impedir registrar la compra sin aprobación (CA-2.4) y tiene carrera sobre la solicitud. El puerto transaccional es atómico.
- **Una sola tabla para solicitud y gasto (como el diagrama de `estados.md`):** descartada. Mezcla filas sin monto real ni proveedor y complica los CHECK. Dos tablas mapean directo a las entidades de la spec.
- **Columna de saldo en la cuenta:** descartada (como N-044). Duplica lo calculable e igual hace falta bloquear la cuenta.
- **Crear la cuenta sola, en cuenta corriente, con la primera compra:** descartada. La modalidad la elige el cliente (CA-1.1).
- **Pago que tiene que cubrir toda la deuda (como D-008):** descartada. La deuda cambia con cada gasto y forzaría montos exactos al centavo.
- **Copiar el comprobante de la compra en el gasto:** descartada. La 009 permite cambiarlo después (H7 de la 009).
- **Pagar y depositar con `gastos-cliente/APROBAR`:** descartada. La regla 5 manda el circuito de la 004, y su recurso es `comprobantes-recibos`.
- **Subida multipart como la 004:** descartada en favor de tus, con id del cliente y reanudable (Constitución VI, patrón de la 009 a la 011).
- **Pestaña "Gastos" en la carpeta:** descartada (H15).
- **Migración de permisos:** no hace falta; la matriz ya está alineada.

## 10. Riesgos y mitigaciones
- **Saldo, imputación o aviso de reposición inconsistentes con operaciones simultáneas** → toda escritura bloquea la cuenta con `FOR UPDATE` antes de leer; e2e de concurrencia (dos gastos, dos validaciones, compra contra gasto).
- **Bloqueos cruzados con la compra de la 009** → orden fijo:
  - compra: pedidos → cuenta → solicitud;
  - 012: obra (`FOR SHARE`) → cuenta → solicitud, gasto o movimiento.

  La 012 nunca bloquea pedidos; la cancelación no bloquea cuentas.
- **Doble uso de una solicitud** → `solicitud_id` UNIQUE en el gasto, más `FOR UPDATE` de la solicitud y de la cuenta.
- **Pago validado después de la cancelación** (H16): el saldo de la cuenta deja de coincidir con la liquidación ya propuesta. Es el mismo hueco que N-017 en la 004 → queda en §14 como hueco y en la vista de la obra cancelada se muestra "El saldo se liquidó en la cancelación".
- **Cancelación que lee los montos fuera de la transacción** (`cancelacion.service.ts:57-71`, como hoy) → igual que la 005; la carga de gastos con la obra cancelándose espera por el `FOR SHARE`.
- **`ComprometidoReal` con una moneda que solo tiene cuenta** (USD en una obra ARS): el `ejecutado` debería dar 0 → e2e específico de CA-7.2.
- **Fuga al cliente de datos internos de la compra** (pedidos, tareas, contratistas) → vista propia del gasto sin `compraId` y recorrido de respuestas en el e2e de visibilidad.
- **Sin corrección de un gasto con ticket mal cargado** (la spec no lo prevé, §14): mientras tanto, un exceso a favor del cliente se compensa con una devolución → hueco anotado para enmienda.
- **Impacto en tests existentes:**
  - `test/e2e/materiales-compras.e2e-spec.ts:153-212` espía `exigirAprobacion` y `EventosMaterialesSinConsumidor.recibir`, y registra USD 300, que supera el umbral, sin cuenta → se reescribe en la misma tarea que el puerto. La parte de la constancia (el evento sigue saliendo) queda en materiales; la de aprobación pasa a `gastos-cliente-compras`.
  - `test/e2e/apoyo/materiales.ts:89-110` (`obraConCompra`) → con `paga: 'CLIENTE'` configura antes la cuenta por la API.
  - `src/modules/materiales/puertos/puertos.spec.ts` prueba la clase nula, que desaparece → se borra y lo cubre el e2e.
  - `test/e2e/openapi.e2e-spec.ts` y `contrato.e2e-spec.ts` → se regenera `openapi.json` en la misma fase, y también `schema.d.ts` de la web. Las rutas nuevas llevan su etiqueta para no mezclarse con las de obras de la 005 (lección de la 011, T009).
  - Los e2e de cancelación de la 005 (`obras-cancelacion*`) no cambian sin cuentas: `aLiquidar` devuelve `{}`. Se verifica.
  - `serializadores.spec.ts` suma un bloque, con mínimos ajustados a lo que exista.
  - Relaciones nuevas en `Obra`, `Usuario`, `Archivo` y `CompraMaterial`: aditivas.
  - Web: `mi-obra.tsx` suma un pedido por obra y la carpeta un enlace → revisar `tests/obras.spec.ts`, `tests/materiales.spec.ts` (el formulario de compra cambia con "Paga el cliente") y `tests/unit/perfiles.test.ts`. Cada pedido cuenta para el límite de 300 por minuto.
- **Throttle en Playwright** → un solo flujo encadenado:
  1. la Arquitecta configura y carga un gasto sin ticket;
  2. el cliente lo acepta en el celular;
  3. la Arquitecta pide aprobación y el cliente aprueba;
  4. el cliente paga con comprobante;
  5. Administración valida y se ve el recibo.

  La obra se arma directo en la base (`tests/e2e/obra-db.mts`), se espera la ventana del límite y se limpia `limite:*` en Redis (`AUTONOMIA.md`).
- **Consumidores nuevos del outbox que traben los e2e** (`gastos-cliente-avisos`, `gastos-cliente-recibos`) → plantillas y consumidores en la misma tarea que sus eventos (N-031); el PDF se arma igual a pedido si el worker no terminó.
- **La 019 y la 020 dependen de estas tablas** → `liquidada` y `aLiquidar` están en el puerto, y el saldo en `dominio/saldo.ts`, reutilizable por los reportes.

## 11. Excepciones a la constitución
- **VIII (parcial):** umbral por defecto (ARS y USD), porcentaje de reposición y tamaño máximo de archivo por variable de entorno hasta la 020, como N-010 y la 007 a la 011. El ajuste por obra sí se guarda y se edita en el sistema.
- **Ninguna otra.** La migración es puramente aditiva (tablas y enums nuevos; sin cambios en tablas existentes ni en la matriz de permisos).

## 12. Notas de implementación
- **T001–T003:** el error 422 de solicitud se llama `SOLICITUD_GASTO_INVALIDA` (`SOLICITUD_INVALIDA` ya era el 400 genérico). En el resumen, `porAceptar`, `porAprobar` y `porValidar` son cantidades. `imputar` corta en el primer gasto que no entra, sin saltear. `cruzoMinimo` con mínimo 0 avisa al pasar a negativo. `obra.ts` suma `admiteDevolucion` (incluye Finalizada).
- **T004–T007 (contratos que fijan los e2e):**
  - Las altas y transiciones responden `{gasto|solicitud|movimiento, resumen}`.
  - Sobre el umbral sin solicitud aprobada es 409 `APROBACION_PREVIA_REQUERIDA` (no 422). Se revisa también sin ticket.
  - Un movimiento ya revisado da 409 `COMPROBANTE_YA_REVISADO`, y uno con la versión vieja 409 `MOVIMIENTO_MODIFICADO`.
  - La cuenta trae el umbral y el mínimo efectivos, con `umbralPorDefecto` y `minimoPorDefecto`.
  - Ninguna respuesta al cliente trae ids internos (usuarios, compra, pedidos, tareas).
- **T008–T010:**
  - El consumidor `gastos-cliente-avisos` nace en T008 porque `reimputar` ya encola la reposición (N-031).
  - Las proyecciones traen `cuentaId`. El historial no trae el id de quien hizo el cambio.
  - El "último depósito" es el DEPOSITO validado más reciente por `revisadoEn`.
  - El PUT de una cuenta existente sin `version` da 400. Un PUT sin cambios no sube la versión. Dos altas simultáneas: la segunda recibe 409 `CUENTA_MODIFICADA`.
- **T011–T013:**
  - Validar o rechazar revisa primero la versión (`MOVIMIENTO_MODIFICADO`) y después el estado (`COMPROBANTE_YA_REVISADO`). No bloquea la obra.
  - El pago manual sigue la modalidad: en fondo anticipado es DEPOSITO. Nace Validado, con recibo REC, y avisa al titular.
  - La devolución nace Validada y sin recibo. Si supera el saldo a favor: 422 `DEVOLUCION_SUPERA_SALDO`.
  - El recibo PDF se archiva en la carpeta del cliente. Si todavía no está, la descarga lo arma en el momento.
  - `cargarCompra` recibe además `proveedor` y `contexto`, para registrar la IP en la auditoría.
  - El concepto del gasto de una compra es "Materiales: " más la lista, cortada a 200 caracteres.
  - El e2e de materiales que espiaba el puerto nulo quedó como constancia del evento. La aprobación la cubre `gastos-cliente-compras`.
- **Web (T014–T017):**
  - Las páginas son `/obras/[id]/gastos` y `/mi-obra/gastos` (el portal está en `app/(estudio)/mi-obra`), más la pestaña "Gastos del cliente" en el panel de cobros.
  - Las acciones salen solo de `puedo`. La pantalla de pago no muestra datos bancarios.
  - `scripts/generar-api.mjs` desambigua los `operationId` repetidos.
  - El Playwright crea el cliente titular con `obra-db.mts <email> <password>`.
- **T018 y T019:**
  - Los controladores se renombraron para no repetir `operationId` con caja chica, con test de arquitectura (N-056).
  - **Cambia lo dicho en §10:**
    - la cancelación bloquea la obra con `FOR NO KEY UPDATE` dentro de su transacción y recién entonces calcula la liquidación, con `aLiquidar(obraId, tx)`; `comprometido.montos` sigue leyendo fuera de la transacción;
    - la compra de la 009 bloquea en el orden pedidos → obra (`FOR SHARE`) → cuenta → solicitud.
  - No se cambia la modalidad con comprobantes por validar (`SALDO_NO_CERO`, con `porValidar` en el detalle).
  - Una obra cancelada muestra la leyenda de liquidación y oculta las acciones de pago.

## 13. Decisiones propuestas para `DECISIONES.md`
- **N-049** Spec 012, modo automático del 28/12: plan aprobado por delegación con H1–H16 (§8). Las más discutibles:
  - H1: la cuenta se configura antes de cualquier gasto o compra que paga el cliente.
  - H4 y H5: pagos de cualquier monto con imputación de más viejo a más nuevo; en fondo, el gasto cubierto queda `Pagado` al instante.
  - H8: devolución del saldo a favor por Administración.
  - H16: un pago validado después de la cancelación no rehace la liquidación.

  Impacto medio; urgencia baja.
- **N-050** El pago del saldo y el depósito son un **cobro propio de la cuenta**: tabla de movimientos de la 012 con el circuito y los permisos de `comprobantes-recibos` (004) y recibo de la serie `REC` compartida, sin crear cuotas ni tocar comprobantes, pagos o recibos de la 004 (regla 5). Incluye el pago manual en efectivo (H13). Impacto medio (reportes de la 020: los cobros al cliente están en dos tablas).
- **N-051** Saldo calculado y no guardado, positivo a favor del cliente. Imputación monótona que pasa a `Pagado` los gastos cubiertos (H4, H5). Impacto bajo.
- **N-052** `APROBACION_COMPRA_CLIENTE` pasa a ser transaccional (`cargarCompra(tx, …)`, dentro de la transacción de la compra de la 009) y la compra suma `solicitudId`. El evento `materiales.compra-cliente-registrada` queda como constancia con su consumidor nulo. La 012 lo provee desde `GastosClientePuertosModule`. Impacto bajo; obliga a reescribir el e2e de materiales que espiaba el puerto nulo.
- **N-053** Puerto `CUENTA_CLIENTE` en obras: `aLiquidar` suma al campo `gastos` de la liquidación de la cancelación, por moneda, también en monedas que solo tienen cuenta (CA-7.2). `liquidada` queda listo para la guarda del acta de la 019 (H9). Impacto bajo.
- **N-054** Parámetros de la 012 por variable de entorno hasta la 020 ($ 100.000, USD 100, 20 %). Ajuste por obra con umbral y mínimo absolutos en la cuenta. Aviso de reposición una vez por cruce, al titular (H7, H10). Impacto bajo.
- **N-055** Solo la Arquitecta configura, solicita y carga; Administración valida, registra pagos manuales y devoluciones, aunque la matriz le dé EDITAR (H6). Sin migración de permisos. Impacto bajo.

## 14. Huecos de la spec y de la base a corregir
**En la spec** (anotar en "Decisiones del plan" y en el historial):
1. No se dice qué pasa si llega un gasto o una compra de la 009 antes de configurar la cuenta → H1.
2. Un gasto desde una solicitud aprobada pero sin ticket → H2.
3. "Supera el umbral" (estricto o no) y el motivo al rechazar una solicitud → H3.
4. Montos de pago (parciales o exactos) y qué gastos pasan a `Pagado` → H4, H5.
5. "La Arquitecta ajusta" el mínimo: si es un porcentaje o un monto; cuántas veces se avisa → H7.
6. Cómo se liquida antes del acta un saldo a favor de un fondo (devolución) → H8; qué es "liquidada" → H9.
7. Destinatarios de los avisos al cliente (titular o contactos) → H10.
8. Estados de la obra que admiten cada acción → H11.
9. Formato del ticket (PDF) y carpeta → H12.
10. Efectivo y pagos registrados por Administración → H13.
11. "A nombre de" en el gasto de una compra de la 009 → H14.
12. **Sin resolver, fuera del plan:**
    - un gasto `Cargado` con ticket mal cargado no tiene corrección (ni anulación ni ajuste negativo);
    - un recibo de la cuenta no se anula ni se reemite (la 004 lo permite para sus recibos);
    - un pago validado después de la cancelación no entra en la liquidación ya propuesta (H16, mismo hueco que N-017).

    Quedan para una enmienda de la spec. Mientras tanto, un exceso a favor se compensa con una devolución.

**En `.sdd/base/estados.md`:** reemplazar "Gasto del cliente" por:
- **Solicitud de aprobación de gasto (spec 012):** `Por aprobar` → `Aprobada` / `Rechazada` (cliente, motivo; final). Una `Aprobada` se usa una sola vez, al cargar el gasto comprado (por la Arquitecta o por la compra de la 009).
- **Gasto del cliente (spec 012):** `Cargado` (con ticket, o compra de la 009) · sin ticket: `Pendiente de aceptación` → `Aceptado` / `Rechazado` (cliente, motivo; final) · `Cargado` / `Aceptado` → `Pagado` cuando los créditos de la cuenta lo cubren (imputación de más viejo a más nuevo). Cada transición guarda usuario y fecha. Se carga, se decide y se paga solo con la obra Pendiente de inicio, En curso o Suspendida.
- **Movimiento de la cuenta del cliente (spec 012):** pago o depósito `Subido` → `Validado` (Administración; recibo `REC`) / `Rechazado` (motivo). El pago manual y la devolución nacen `Validado`.

**En `.sdd/base/permisos.md`** (nota de "Gastos del cliente"): "Arq configura, solicita y carga. Cli (y contacto Completo) acepta gastos sin ticket y aprueba los que superan el umbral. Pagar y validar usan el recurso Comprobantes y recibos del cliente (circuito de la 004, N-050). Adm valida, registra efectivo y devuelve saldos a favor (N-055). Adm ve los tickets: no son fotos de obra."

**En `.sdd/base/glosario.md`** (opcional): "**Imputación:** asignación de los pagos y depósitos validados de la cuenta del cliente a sus gastos, del más viejo al más nuevo; el gasto cubierto pasa a `Pagado`."
