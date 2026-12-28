# Plan técnico 011: Caja chica

- **Estado:** Aprobado (delegado, modo automático 28/12/2026; ver `AUTONOMIA.md`)
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-28

## 1. Enfoque general
Un módulo nuevo `caja-chica` en el backend, con cuatro tablas: fondo, ampliaciones, gastos y reintegros. El módulo no depende de ningún puerto ni de otros módulos de negocio, solo de `archivos`, `auditoria`, el outbox y el `RELOJ`. Copia los patrones de la 010 (`pagos-contratistas`):
- altas idempotentes con el id del cliente (`common/idempotencia.ts`);
- montos en `numeric(14,2)`, tratados como texto con `presupuestos/dominio/decimal.ts`;
- comprobantes por tus con `idDelCliente`, `sinMetadatos` y carpeta según la entidad (hook `carpeta`, H22 de la 010);
- avisos solo por email, por el outbox.

El **saldo no se guarda**: una función pura lo calcula con la regla 4 (asignado + ampliaciones + reintegrado − todos los gastos). Para que la advertencia de CA-2.3 sea exacta con cargas simultáneas, toda operación que mueve plata del fondo (gasto, ampliación, reintegro) bloquea la fila del fondo con `FOR UPDATE`. El gasto guarda `saldo_tras_carga`, y de ahí sale la advertencia que ve la Arquitecta al aprobar.

Las transiciones del gasto (`CARGADO → APROBADO | RECHAZADO`, `APROBADO → REINTEGRADO`) siguen el patrón de `materiales/transiciones.ts`: `FOR UPDATE`, `version` y usuario, fecha y motivo en el propio gasto.

En la web:
- una sección nueva `/caja-chica` (lista de fondos y detalle por obra con la rendición);
- un bloque "Caja chica" en el tablero de la Arquitecta (CA-2.2), como `BloqueMateriales`;
- la descarga del CSV.

## 2. Contexto técnico
- **Lenguaje / versión:** TypeScript; NestJS 11 ESM + Prisma 7 (adapter-pg) en el backend, Next.js 16 + React 19 en la web.
- **Dependencias principales:** zod, `@nestjs/outbox`, tus y sharp vía `archivos/imagenes.ts` (`sinMetadatos`), `NOTIFICADOR`, `presupuestos/dominio/decimal.ts` (`dec`, `sumar`, `restar`, `esNegativo`, `texto`), `hoyEnArgentina` (`cobros/disparadores/fechas.ts`, vía `hoyDe` de `legajos/vistas.ts:40`). **Ninguna nueva.** El CSV se arma con una función propia: el backend no tiene CSV en ningún lado, y para un formato tan acotado no hace falta una librería.
- **Almacenamiento:** PostgreSQL (una migración aditiva `20261228050000_caja_chica`); archivos por `AlmacenamientoPort` en la carpeta `caja-chica-<obraId>` (H12).
- **Testing:** Vitest (unit al lado del código, `test/arquitectura/serializadores.spec.ts`), e2e con Testcontainers (`test/e2e`, `crearAppDePrueba`, apoyo nuevo `test/e2e/apoyo/caja-chica.ts`), Playwright en la web (proyecto `movil`, Pixel 7).
- **Código existente afectado:**
  - `prisma/schema.prisma`: modelos y enum nuevos; relaciones inversas en `Obra` (`schema.prisma:1105-1150`), `Usuario` y `Archivo` (`:512-518`, junto a `pagoContratista` y `anticipo`).
  - `src/app.module.ts`: importa `CajaChicaModule`.
  - `src/modules/auditoria/auditoria.service.ts:125-129`: acciones nuevas (§6.6).
  - `src/common/errores/codigos.ts:291-317`: códigos nuevos, en un bloque "Spec 011".
  - `src/common/puertos.ts:20-107` (`TipoMensaje`) y `src/modules/notificaciones-basicas/plantillas.ts` (después de `PAGO_CONTRATISTA_REGISTRADO`, `:894`): dos plantillas.
  - `src/config/entorno.ts`: `CAJA_CHICA_ARCHIVO_MAX_BYTES`.
  - `test/arquitectura/serializadores.spec.ts:33-47`: bloque nuevo para `src/modules/caja-chica`.
  - Web: `components/cabecera.tsx:5,38-47`, `lib/perfiles.ts:40`, `lib/subidas.ts:99-142`, `app/(estudio)/dashboard/tablero.tsx:99`, `lib/api/schema.d.ts` y `lib/api/tipos`.
  - **Sin cambios:** `permisos/matriz-base.ts:153-157` (ya está alineada, N-032), `obras/consultas/pestanas.ts` (no se agrega pestaña, H14), `.sdd/base/estados.md` (la máquina "Gasto de caja chica" ya está).

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|---|---|---|
| I. El flujo arranca con el pago | Sí | El fondo cuelga de una obra, que existe recién después de la seña. |
| II. Visibilidad en el backend | Sí | `acceso.ts` decide en el backend: Arquitecta y Administración ven todo; el responsable ve su fondo; el Diseñador que no es responsable recibe 404 en el detalle y lista vacía; Cliente, Contratista y Sis reciben 403 por la matriz. Al responsable que no es la Arquitecta ni Administración solo se le muestra el nombre de la obra. Las respuestas traen `puedo{…}` calculado en el backend: la web no decide permisos. El e2e de visibilidad recorre los seis perfiles y el contacto. |
| III. La Arquitecta aprueba | Sí | Solo ella aprueba o rechaza (`caja-chica/APROBAR` y perfil ARQUITECTA). Solo se reintegra lo `APROBADO` (regla 1, CA-4.1). |
| IV. Trazabilidad | Sí | Nada se borra ni se edita: fondo, ampliaciones, gastos y reintegros quedan como se registraron. Cada transición guarda usuario, fecha y motivo en el gasto. Se auditan asignación, ampliación, cambio de responsable, carga, aprobación, rechazo y reintegro. La máquina del gasto ya está en `estados.md`. |
| V. API primero | Sí | Todo queda en OpenAPI, incluido el CSV (`text/csv`). Las rutas tus quedan fuera, como hoy. |
| VI. Mobile-first e ids del cliente | Sí | Las cuatro altas aceptan el uuid del cliente (`idDelCliente`, idempotentes); todas las tablas tienen `updated_at`. La carga del gasto con foto (el responsable, en la obra) y la aprobación de la Arquitecta se diseñan primero para celular. |
| VII. Contexto argentino | Sí | Solo pesos (regla 5, sin columna de moneda), decimal exacto, transferencia o efectivo con comprobante, `hoyEnArgentina` para "no futura". El CSV se abre bien en un Excel en español: `;`, coma decimal y BOM. |
| VIII. Configurable | No (parcial) | El tamaño máximo de archivo va por variable de entorno hasta la 020, como en la 007 a la 010 (ver §11). |
| IX. Almacenamiento intercambiable | Sí | Todo pasa por `AlmacenamientoPort` vía tus; la carpeta la declara la entidad. |
| X. Simple e identidad | Sí | Una acción principal por pantalla: el responsable "Cargar gasto", la Arquitecta "Aprobar" con `Deslizar`, Administración "Reintegrar". Pendientes en el tablero por obra. `Aviso` para el saldo negativo, lenguaje llano, 44 px, sin border-radius. |
| XI. Calidad | Sí | Tests de tabla para el saldo (cálculo, Constitución XI), los estados y el CSV; un e2e por RF, más concurrencia y visibilidad; Playwright en celular. Nada fuera del MVP: sin USD, sin varios fondos, sin traslado al cliente. |

## 4. Arquitectura y componentes

```mermaid
flowchart LR
  ADM[Administración] -- asignar / ampliar / reintegrar / cambiar responsable --> CC[caja-chica]
  RESP[Responsable: Arq, Adm o Dis] -- cargar gasto + recibo --> CC
  ARQ[Arquitecta] -- aprobar / rechazar --> CC
  CC --> T[(fondos, ampliaciones, gastos, reintegros)]
  CC -- tus caja-chica-recibo / caja-chica-comprobante --> AR[archivos: carpeta caja-chica-obraId]
  CC -- outbox caja-chica.* --> AV[caja-chica-avisos: email al responsable]
  TB[tablero web] -- GET /caja-chica/pendientes --> CC
  R020[020 reportes] -. lee tablas .-> T
```

**`src/modules/caja-chica/`**
- `dominio/` (funciones puras, tests de tabla):
  - `saldo.ts`: `resumen({inicial, ampliaciones[], reintegros[], gastos[{monto, estado}]})` devuelve `{inicial, ampliado, asignado, gastado: {CARGADO, APROBADO, RECHAZADO, REINTEGRADO, total}, reintegrado, porReintegrar, saldo}`.
    - `asignado = inicial + Σ ampliaciones`.
    - `saldo = asignado + reintegrado − gastado.total` (regla 4; puede ser negativo).
    - `porReintegrar = gastado.APROBADO`.
    - Todo en decimal, sin float.
  - `estados.ts`: `transicion(estado, accion, rol)` con `APROBAR` y `RECHAZAR` (rol ARQ, desde CARGADO) y `REINTEGRAR` (rol ADM, desde APROBADO). Devuelve `Resultado` como `materiales/dominio/estados.ts`. `RECHAZADO` y `REINTEGRADO` son finales (CA-3.2).
  - `csv.ts`: `rendicionCsv(fondo, movimientos)`. Separador `;`, CRLF, BOM UTF-8, comillas cuando hace falta, coma decimal sin separador de miles. Neutraliza las celdas que empiezan con `= + - @`, tabulación o retorno de carro anteponiendo `'` (inyección de fórmulas).
  - `obra.ts`: `ESTADOS_CON_CARGA = ['PENDIENTE_DE_INICIO','EN_CURSO','SUSPENDIDA']` (CA-1.4, CA-2.4), igual que `materiales/acceso.ts:11`.
- `acceso.ts`:
  - `rolEn(u, fondo)` devuelve `'ARQ' | 'ADM' | 'RESPONSABLE' | null`; la Arquitecta o Administración responsables valen como su perfil y además como responsables.
  - `exigirLectura` (Arquitecta, Administración o responsable; si no, 404).
  - `exigirResponsable` (para cargar: `u.id === fondo.responsableId`; la Arquitecta o Administración que no lo son reciben 403 `SIN_PERMISO`, el resto 404).
  - `exigirAdministracion`, `exigirArquitecta`.
  - `responsableValido(tx, usuarioId)`: perfil ARQUITECTA, ADMINISTRACION o DISENADOR y estado ACTIVA; si no, 422 `RESPONSABLE_INVALIDO` (regla 6).
- `transiciones.ts`:
  - `bloquearFondo(tx, id, version?)`.
  - `bloquearGastos(tx, ids)` (ordenados por id, `FOR UPDATE`).
  - `bloquearObraCompartida(tx, obraId)`: `SELECT estado FROM obras … FOR SHARE`, para que una cancelación simultánea espere y el estado leído siga valiendo hasta el commit.
- `fondos/`: `fondos.controller.ts` y `fondos.service.ts` (asignar, ampliar, cambiar responsable, lista, detalle con la rendición, CSV, responsables posibles, comprobantes).
- `gastos/`: `gastos.controller.ts` y `gastos.service.ts` (cargar, aprobar, rechazar, pendientes, recibo).
- `reintegros/`: `reintegros.controller.ts` y `reintegros.service.ts` (registrar, comprobante).
- `vistas.ts` y `respuestas.ts`: proyecciones que copian los campos (regla de serializadores) y esquemas `strictObject` para OpenAPI.
- `esquemas.ts`: cuerpos zod; `monto` con la misma regex que `pagos-contratistas/esquemas.ts:8-12`.
- `archivos/registro.ts`: dos entidades tus (§6.2), `carpeta = caja-chica-<obraId>`, y las funciones `exigirRecibo(tx, obraId, archivoId, u)` y `exigirComprobante(tx, obraId, archivoId)`, al estilo de `pagos-contratistas/archivos/registro.ts:30-49`.
- `eventos.ts` y `avisos/avisos.service.ts` (consumidor `caja-chica-avisos`).
- `parametros.ts`: `CAJA_CHICA_ARCHIVO_MAX_BYTES` (10 MB), patrón de `legajos/parametros.ts`.
- `caja-chica.module.ts`: importa `ArchivosModule`; providers de lo de arriba.

**Cambios en módulos existentes:** solo el registro (auditoría, errores, plantillas, `app.module`). No se tocan servicios de otros módulos. La cancelación y el cierre de la obra no se enteran de la caja chica (H13).

## 5. Modelo de datos
Una migración `20261228050000_caja_chica`, solo aditiva:
- tablas y enum nuevos;
- FK `RESTRICT`, CHECK en SQL, `created_at` y `updated_at` en todas;
- ids que aceptan el uuid del cliente.

**Enum:** `estado_gasto_caja_chica` (CARGADO, APROBADO, RECHAZADO, REINTEGRADO). Se reutiliza `MedioPago` (`schema.prisma:912`).

| Tabla (modelo) | Campos clave | Notas |
|---|---|---|
| `fondos_caja_chica` (`FondoCajaChica`) | `obra_id` UNIQUE, `responsable_id` (usuarios), `monto_inicial numeric(14,2) CHECK > 0`, `fecha date`, `comprobante_archivo_id` UNIQUE NOT NULL, `asignado_por`, `version int` | UNIQUE `obra_id`: un fondo por obra (regla 5, CA-1.3). Sin columna `saldo` (H5) ni de moneda (pesos). `version` solo para cambiar el responsable. Índice `(responsable_id)`. |
| `ampliaciones_caja_chica` (`AmpliacionCajaChica`) | `fondo_id`, `monto numeric(14,2) CHECK > 0`, `fecha date`, `comprobante_archivo_id` UNIQUE NOT NULL, `nota varchar(300)?`, `registrada_por` | Historial (CA-1.2). No se modifica. Índice `(fondo_id, fecha)`. |
| `gastos_caja_chica` (`GastoCajaChica`) | `fondo_id`, `concepto varchar(200)`, `monto numeric(14,2) CHECK > 0`, `fecha date`, `proveedor varchar(200)`, `recibo_archivo_id` UNIQUE NOT NULL, `estado` DEFAULT CARGADO, `saldo_tras_carga numeric(14,2)`, `cargado_por`, `revisado_por?`, `revisado_en?`, `motivo text?`, `reintegro_id?` (FK), `version int` | NOT NULL en el recibo: sin recibo no hay gasto (regla 1). CHECK: `estado = 'CARGADO'` ⇔ `revisado_por IS NULL`; `estado = 'RECHAZADO'` ⇒ `motivo IS NOT NULL`; `estado = 'REINTEGRADO'` ⇔ `reintegro_id IS NOT NULL`. La advertencia de CA-2.3 es `saldo_tras_carga < 0`. Índices `(fondo_id, estado)` y `(estado)` (pendientes). |
| `reintegros_caja_chica` (`ReintegroCajaChica`) | `fondo_id`, `monto numeric(14,2) CHECK > 0`, `medio`, `fecha date`, `comprobante_archivo_id` UNIQUE NOT NULL, `registrado_por` | `monto` = suma de sus gastos (lo calcula el servicio; H6). No se modifica. Índice `(fondo_id, fecha)`. |

**Relaciones inversas:**
- `Obra.fondoCajaChica FondoCajaChica?`.
- `Usuario`: `fondosResponsable`, `fondosAsignados`, `ampliacionesCajaChica`, `gastosCargados`, `gastosRevisados`, `reintegrosCajaChica`, cada una con su nombre.
- `Archivo`: cuatro relaciones 1-1 con nombre (`fondo_caja_chica_comprobante`, `ampliacion_caja_chica_comprobante`, `gasto_caja_chica_recibo`, `reintegro_caja_chica_comprobante`), como `pago_contratista_comprobante`.

No hay datos para migrar.

## 6. Contratos / interfaces
Todo bajo `/api/v1`, con `version` en las ediciones.
- Versión vieja: 409 `FONDO_MODIFICADO` / `GASTO_MODIFICADO`.
- Transición no permitida u obra en un estado que no admite la acción: 409 `TRANSICION_INVALIDA`.
- Forma inválida: 400 `VALIDACION`.
- Fecha futura: 400 `VALIDACION` (`exigirFechaPasada`, `pagos-contratistas/acceso.ts:51`).

Los montos van y vuelven como texto con dos decimales.

### 6.1 Fondos y rendición
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `GET /caja-chica/responsables-posibles` | `caja-chica/EDITAR` (Adm) | `[{id, nombre, apellido, perfil}]`: usuarios ACTIVA con perfil ARQUITECTA, ADMINISTRACION o DISENADOR (regla 6). Endpoint propio para no abrir `GET /usuarios` (mismo criterio que N-041). |
| tus `entidad=caja-chica-comprobante`, `entidadId=obraId` | `caja-chica/EDITAR` (Adm) | Comprobante de entrega, ampliación o reintegro; imagen (recomprimida sin EXIF) o PDF. |
| `POST /caja-chica/fondos` `{id, obraId, responsableId, monto, fecha, comprobanteId}` | EDITAR (Adm) | CA-1.1. Obra en `ESTADOS_CON_CARGA`, leída con `FOR SHARE` (CA-1.4). Responsable válido (regla 6). Comprobante de esa obra, sin usar (422 `COMPROBANTE_INVALIDO`). Si la obra ya tiene fondo: 409 `FONDO_EXISTENTE` con `detalle: {fondoId}`, para que la web ofrezca ampliar (CA-1.3). Idempotente por `id`. Auditoría `CAJA_CHICA_FONDO_ASIGNADO`. |
| `POST /caja-chica/fondos/{id}/ampliaciones` `{id, monto, fecha, comprobanteId, nota?}` | EDITAR (Adm) | CA-1.2. Obra en `ESTADOS_CON_CARGA` (CA-1.4); `FOR UPDATE` del fondo. Idempotente. Auditoría `CAJA_CHICA_FONDO_AMPLIADO`. |
| `PATCH /caja-chica/fondos/{id}` `{version, responsableId}` | EDITAR (Adm) | H3: cambia el responsable (regla 6), en cualquier estado de la obra. Los gastos ya cargados conservan `cargado_por`. Auditoría `CAJA_CHICA_RESPONSABLE_CAMBIADO` (antes → después). |
| `GET /caja-chica` | LEER | Lista de fondos, cada uno con `{id, obra{id, nombre, estado}, responsable{id, nombre, apellido, perfil}, resumen (§5 saldo), pendientes{porAprobar, porReintegrar}}`. Arquitecta y Administración ven todos; el resto, solo los fondos de los que es responsable (lista vacía si no tiene ninguno). CA-4.2: saldo por obra. |
| `GET /obras/{obraId}/caja-chica` | LEER | Rendición (CA-5.1, CA-5.2): `{fondo{id, version, obra, responsable, montoInicial, fecha, tieneComprobante, asignadoPor}, resumen, ampliaciones[], gastos[], reintegros[], puedo{cargarGasto, aprobar, reintegrar, ampliar, cambiarResponsable}}`. Detalle de cada lista en §6.4. Obra sin fondo: 404 `NO_ENCONTRADO` para el que lee (la web muestra "Asignar fondo" si es Administración). Fuera de alcance: 404. |
| `GET /obras/{obraId}/caja-chica/rendicion.csv` | LEER, mismo alcance | `text/csv; charset=utf-8`, `Content-Disposition: attachment; filename="caja-chica-<obraId>-<hoy>.csv"`, `Cache-Control: no-store`. Columnas en §6.5. |
| `GET /caja-chica/fondos/{id}/comprobante` · `GET /caja-chica/ampliaciones/{id}/comprobante` · `GET /caja-chica/reintegros/{id}/comprobante` | LEER, mismo alcance | Descarga con `archivos.abrir`, como `anticipos.service.ts:194`. |

### 6.2 Gastos
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| tus `entidad=caja-chica-recibo`, `entidadId=obraId`, `archivoId` | `caja-chica/LEER` + responsable del fondo de la obra (H1) | Foto del recibo o ticket comprimida en el celular y recomprimida sin EXIF ni ubicación, con subida que se retoma (CA-2.1); también PDF (H4). Obra en `ESTADOS_CON_CARGA`. |
| `POST /caja-chica/fondos/{id}/gastos` `{id, concepto, monto, fecha, proveedor, reciboId}` | LEER + `exigirResponsable` | Detalle en el cuadro siguiente. |
| `POST /caja-chica/gastos/{id}/aprobar` `{version, motivo?}` | `caja-chica/APROBAR` + perfil ARQUITECTA | `CARGADO → APROBADO` (CA-3.1), en cualquier estado de la obra (CA-3.3). `FOR UPDATE` + `version`. Auditoría `CAJA_CHICA_GASTO_APROBADO`. |
| `POST /caja-chica/gastos/{id}/rechazar` `{version, motivo}` | APROBAR + ARQUITECTA | `CARGADO → RECHAZADO`, motivo obligatorio (CA-3.1, CA-3.2). Sigue descontado del saldo; no se reenvía. Auditoría `CAJA_CHICA_GASTO_RECHAZADO`; outbox `caja-chica.gasto-rechazado`. |
| `GET /caja-chica/pendientes` | LEER | Por obra, como `/materiales/pendientes`: `[{obra{id, nombre}, fondoId, saldo, gastos[{id, concepto, monto, fecha, proveedor, superaSaldo, saldoTrasCarga, cargadoPor}]}]`. La Arquitecta recibe los `CARGADO` (CA-2.2) y Administración los `APROBADO` por reintegrar (CA-4.1). El resto recibe `[]`. |
| `GET /caja-chica/gastos/{id}/recibo?miniatura` | LEER, alcance del fondo | Imagen o PDF del recibo. |

**`POST /caja-chica/fondos/{id}/gastos`, paso a paso** (una transacción):
1. Obra con `FOR SHARE`, en `ESTADOS_CON_CARGA` (CA-2.4); si no, 409 `TRANSICION_INVALIDA`.
2. `FOR UPDATE` del fondo; `u` es el responsable (H1).
3. `exigirRecibo`: archivo `caja-chica-recibo` de esa obra, subido por `u` y sin usar (422 `COMPROBANTE_INVALIDO`). La falta de `reciboId` la corta el esquema (400; regla 1).
4. Se calcula `saldo` con `resumen` y se guarda `saldo_tras_carga = saldo − monto`.
5. El gasto queda `CARGADO`.
6. Respuesta: el gasto con `superaSaldo` y el `resumen` del fondo. La web muestra el `Aviso` "Este gasto supera el saldo del fondo; queda en $ −X" (CA-2.3).
7. Auditoría `CAJA_CHICA_GASTO_CARGADO`. Es idempotente por `id`.

### 6.3 Reintegros
| Endpoint | Permiso / perfil | Qué hace |
|---|---|---|
| `POST /caja-chica/fondos/{id}/reintegros` `{id, gastoIds[1..100], medio, fecha, comprobanteId}` | EDITAR (Adm) | Detalle en el cuadro siguiente. |

**Reintegro, paso a paso** (una transacción, ids ordenados):
1. `FOR UPDATE` del fondo y después de los gastos.
2. Cada gasto es de ese fondo (422 `GASTOS_DE_OTRO_FONDO`) y está `APROBADO` (409 `TRANSICION_INVALIDA`). Tiene recibo por construcción (CA-4.1, regla 1).
3. `monto = Σ monto de los gastos` (H6). Comprobante de esa obra, sin usar.
4. Los gastos pasan a `REINTEGRADO` con `reintegro_id`.
5. Se permite en cualquier estado de la obra (CA-3.3).
6. Respuesta: el reintegro y el `resumen` actualizado (CA-4.2).
7. Auditoría `CAJA_CHICA_REINTEGRO_REGISTRADO`; outbox `caja-chica.reintegro-registrado`. Es idempotente por `id`.

### 6.4 Proyecciones
- **Gasto:** `{id, concepto, monto, fecha, proveedor, estado, superaSaldo, saldoTrasCarga, motivo, cargadoPor{id, nombre, apellido}, revisadoPor?, revisadoEn?, reintegroId?, tieneRecibo: true, version}`.
- **Ampliación:** `{id, monto, fecha, nota, registradaPor, tieneComprobante}`.
- **Reintegro:** `{id, monto, medio, fecha, gastoIds[], registradoPor, tieneComprobante}`.
- **Obra:** `{id, nombre, estado}`, sin cliente, presupuesto ni dirección, para cualquier perfil (el Diseñador responsable puede no estar asignado a esa obra, H11).
- Las fechas se devuelven como `aDia(...)`; nunca se devuelven `Decimal` ni modelos de Prisma (regla de serializadores).

### 6.5 CSV de la rendición (CA-5.1)
Cabecera:
`Fecha;Movimiento;Concepto;Proveedor;Estado;Motivo;Monto;Efecto en el saldo;Saldo acumulado;Cargado por;Reintegro`.

Filas por movimiento, ordenadas por `fecha` y `created_at`:
- `Asignación` y `Ampliación` (efecto +);
- `Gasto` con su estado, en cualquier estado (efecto −);
- `Reintegro` (efecto +, con la lista de gastos en "Concepto").

Al final, una fila `Saldo` igual a `resumen.saldo`, y filas `Total gastado <estado>`, `Total reintegrado` y `Asignado`, para que la rendición se lea sin fórmulas. El formato es el de `csv.ts` (§4).

### 6.6 Eventos (outbox), avisos, auditoría y errores
Clave `caja-chica-<fondoId>` (N-022). Payloads solo con ids.

| Tópico | Payload | Consumidor `caja-chica-avisos` |
|---|---|---|
| `caja-chica.gasto-rechazado` | `{gastoId}` | `GASTO_CAJA_CHICA_RECHAZADO` al responsable que lo cargó: obra, concepto, monto y motivo, con enlace a `/caja-chica/<obraId>`. |
| `caja-chica.reintegro-registrado` | `{reintegroId}` | `REINTEGRO_CAJA_CHICA_REGISTRADO` al responsable actual: obra, monto, medio, fecha y cantidad de gastos. Es un pago: aviso obligatorio (permisos.md §4). |

Si el destinatario es quien hizo la acción, no se manda email (H8). La carga y la aprobación no mandan email: se ven en el tablero (Arquitecta) y en "Por reintegrar" (Administración).

**Auditoría nueva:** `CAJA_CHICA_FONDO_ASIGNADO`, `CAJA_CHICA_FONDO_AMPLIADO`, `CAJA_CHICA_RESPONSABLE_CAMBIADO`, `CAJA_CHICA_GASTO_CARGADO`, `CAJA_CHICA_GASTO_APROBADO`, `CAJA_CHICA_GASTO_RECHAZADO`, `CAJA_CHICA_REINTEGRO_REGISTRADO`. Van con `entidad`, `entidadId` y `obraId`; el `detalle` lleva montos e ids.

**Errores nuevos:**
- `FONDO_EXISTENTE` 409: "Esta obra ya tiene un fondo; podés ampliarlo".
- `FONDO_MODIFICADO` 409.
- `GASTO_MODIFICADO` 409.
- `RESPONSABLE_INVALIDO` 422: "El responsable tiene que ser Arquitecta, Administración o Diseñador con cuenta activa".
- `GASTOS_DE_OTRO_FONDO` 422.

Se reutilizan `COMPROBANTE_INVALIDO`, `TRANSICION_INVALIDA`, `VALIDACION`, `NO_ENCONTRADO`, `SIN_PERMISO` e `ID_EN_USO`.

### 6.7 Visibilidad por perfil
- **Arquitecta:** todos los fondos, la rendición y los archivos. Aprueba y rechaza. Si es la responsable, también carga.
- **Administración:** todos los fondos, la rendición y los archivos, recibos incluidos: son comprobantes de gastos, no fotos de obra (H15). Asigna, amplía, cambia el responsable y reintegra. Si es la responsable, también carga.
- **Diseñador:** solo el fondo del que es responsable: rendición, archivos y carga. Otro fondo: 404. La lista y los pendientes vienen vacíos.
- **Cliente, contacto, Contratista y Sis:** 403 en todos los endpoints (matriz).
- **Fuera de las respuestas:** nada sensible en el outbox, que lleva solo ids. Los emails llevan montos internos y van solo a personal interno.

**Permisos:** la matriz ya tiene `caja-chica` con los niveles de `permisos.md` (`matriz-base.ts:153-157`, migración `20261228020000_permisos_base_27_12`, N-032): Arq A (LEER + APROBAR), Dis P (LEER), Adm E (LEER + EDITAR). **No hace falta migración de permisos.** Cargar gastos pide LEER y el servicio exige ser el responsable (H1, N-043).

### 6.8 Web
**Rutas nuevas**
- **`app/(estudio)/caja-chica/page.tsx`** (Arquitecta, Administración y Diseñador):
  - Tabla o tarjetas de fondos: obra, responsable, asignado, gastado, reintegrado y saldo. El saldo negativo va con `Aviso` y texto "El responsable puso plata propia".
  - Administración ve arriba "Por reintegrar" (de `GET /caja-chica/pendientes`) y la acción "Asignar fondo".
  - Diseñador sin fondos: `EstadoVacio` "No sos responsable de ningún fondo".
- **Asignar fondo** (Administración, en la misma página):
  - obra elegida de `GET /obras` (ya existe) entre las Pendiente de inicio, En curso o Suspendida que no tienen fondo;
  - responsable de `/caja-chica/responsables-posibles`;
  - monto, fecha y comprobante por tus.
  - Ante 409 `FONDO_EXISTENTE`, ofrece "Ampliar el fondo existente" con `detalle.fondoId` (CA-1.3).
- **`app/(estudio)/caja-chica/[obraId]/page.tsx`** (rendición, mobile-first). Las acciones se muestran según `puedo`:
  - Resumen (asignado, ampliado, gastado por estado, reintegrado, saldo), ampliaciones, gastos con estado y motivo, reintegros, y "Descargar CSV".
  - **Cargar gasto** (responsable): concepto, monto, fecha (hoy por defecto), proveedor y foto obligatoria con `comprimir` y la cola tus. Antes de enviar avisa si el monto supera el saldo; la API manda.
  - **Aprobar / Rechazar** (Arquitecta): aprobar con `Deslizar`, rechazar con motivo obligatorio. La advertencia "Al cargarlo superó el saldo (quedó en $ X)" se ve junto al gasto (CA-2.3).
  - **Reintegrar** (Administración): selección de gastos aprobados, total calculado de solo lectura, medio, fecha y comprobante.
  - **Ampliar** y **Cambiar responsable** (Administración).
- **Tablero** (`dashboard/tablero.tsx`): `components/caja-chica/bloque-tablero.tsx` como `BloqueMateriales`. Por obra, "N gastos por aprobar" (con marca si alguno superó el saldo), con enlace a `/caja-chica/<obraId>` (CA-2.2).

**Librerías y navegación**
- `lib/caja-chica.ts` (puro, con tests en `tests/unit/caja-chica.test.ts`): sumas en centavos para el reintegro, `superaSaldo(saldo, monto)`, textos de estado ("Cargado", "Aprobado", "Rechazado", "Reintegrado") y armado de pedidos.
- `lib/subidas.ts`: `DestinoCajaChica = {entidad: "caja-chica-recibo" | "caja-chica-comprobante"; entidadId}` se suma a `DestinoConId`; los dos admiten PDF (`admitidoEn`).
- `lib/perfiles.ts`: `PERFILES_CAJA_CHICA = ["ARQUITECTA","ADMINISTRACION","DISENADOR"]`; `components/cabecera.tsx` suma "Caja chica".
- CSV: `api.GET(..., { parseAs: "blob" })` y descarga con `URL.createObjectURL`.
- `lib/api/schema.d.ts` se regenera (`npm run openapi:exportar` en el backend).

**Variables de entorno** (pasan a la 020): `CAJA_CHICA_ARCHIVO_MAX_BYTES` (10485760).

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|---|---|---|
| CA-1.1 | `POST /caja-chica/fondos`, `responsableValido`, tus `caja-chica-comprobante`, `exigirComprobante` | e2e `caja-chica-fondos`: alta con comprobante; responsable Contratista, Cliente, Sis o Diseñador bloqueado: 422 `RESPONSABLE_INVALIDO`; sin comprobante: 400; comprobante de otra obra: 422; reintento con el mismo id: 200; fecha futura: 400 |
| CA-1.2 | `POST …/ampliaciones`, `ampliaciones_caja_chica` | e2e `caja-chica-fondos`: dos ampliaciones aparecen en el historial y suman al asignado |
| CA-1.3 | UNIQUE `obra_id`, 409 `FONDO_EXISTENTE` con `fondoId` | e2e: segundo fondo da 409 con `detalle.fondoId`; dos altas simultáneas dejan un fondo; Playwright: la web ofrece ampliar |
| CA-1.4 | `ESTADOS_CON_CARGA`, `FOR SHARE` de la obra | e2e `caja-chica-fondos`: asignar o ampliar con la obra Cancelada, Finalizada o Cerrada da 409; con Suspendida funciona |
| CA-2.1 | tus `caja-chica-recibo` (LEER + responsable, `sinMetadatos`), `POST …/gastos`, `exigirRecibo` | e2e `caja-chica-gastos`: el responsable Diseñador carga; sin `reciboId`: 400; recibo de otro usuario u obra: 422; la Arquitecta que no es responsable: 403; el Diseñador que no es responsable: 404; el JPEG guardado sin EXIF; Playwright (celular) con foto comprimida |
| CA-2.2 | estado `CARGADO`, `GET /caja-chica/pendientes`, bloque del tablero | e2e: el gasto aparece en los pendientes de la Arquitecta y no en los de Administración; Playwright: el tablero lo muestra |
| CA-2.3 | `FOR UPDATE` del fondo, `saldo_tras_carga`, `superaSaldo` | unit `saldo`; e2e: gasto mayor que el saldo se guarda con `superaSaldo: true` y saldo negativo; la Arquitecta lo ve en los pendientes y en el detalle; dos cargas simultáneas calculan saldos encadenados |
| CA-2.4 | `ESTADOS_CON_CARGA` en el POST y en la subida tus | e2e: cargar con la obra Cancelada o Cerrada da 409; la subida del recibo se rechaza |
| CA-3.1 | `aprobar` / `rechazar`, `estados.ts` | unit `estados` (tabla de transiciones y roles); e2e `caja-chica-aprobacion`: rechazar sin motivo da 400; versión vieja: 409 `GASTO_MODIFICADO`; Administración no aprueba (403) |
| CA-3.2 | `RECHAZADO` final, `resumen` cuenta el rechazado | unit `saldo`; e2e: rechazado no se aprueba ni se reintegra (409), sigue descontado, aparece en la rendición con su motivo; email al responsable |
| CA-3.3 | aprobar, rechazar y reintegrar sin guarda de estado de obra | e2e: con la obra Cancelada y Cerrada (forzada en la base) se aprueba, se rechaza y se reintegra |
| CA-4.1 | `POST …/reintegros`, solo `APROBADO`, `monto = Σ`, comprobante | e2e `caja-chica-reintegros`: varios gastos en un reintegro; un `CARGADO` o `RECHAZADO` da 409; gasto de otro fondo: 422; sin comprobante: 400; reintegrar dos veces: 409; dos reintegros simultáneos del mismo gasto dejan uno; idempotente por id |
| CA-4.2 | `resumen` en la respuesta y en `GET /caja-chica` | e2e: el saldo sube por el monto reintegrado y la lista lo muestra por obra |
| CA-5.1 | `GET /obras/{id}/caja-chica`, `rendicion.csv`, `csv.ts` | unit `csv` (BOM, `;`, coma decimal, comillas, `=SUMA()` neutralizado, fila Saldo); e2e `caja-chica-rendicion`: totales por estado y CSV con cabeceras, `Content-Type` y última fila = saldo; Playwright descarga el CSV |
| CA-5.2 | `exigirLectura` (responsable) | e2e `caja-chica-rendicion`: el responsable Diseñador ve su rendición y su CSV; otro Diseñador: 404 |
| Regla 1 | `recibo_archivo_id NOT NULL`, solo `APROBADO` se reintegra | e2e (CA-2.1, CA-4.1) |
| Regla 2 | carpeta `caja-chica-<obraId>`, sin vínculo con la 012 ni con la vista del cliente | e2e: el `storageKey` de los archivos no está en `cliente-<id>`; el cliente recibe 403 |
| Regla 3 | asignación, ampliación y reintegro suman; el gasto resta | unit `saldo` |
| Regla 4 | `dominio/saldo.ts` | unit `saldo` (tabla: sin movimientos, con rechazados, negativo, ampliaciones y reintegros); e2e: el saldo de la API coincide con el CSV |
| Regla 5 | UNIQUE `obra_id`, sin moneda | e2e (CA-1.3); `strictObject` rechaza `moneda` |
| Regla 6 | `responsableValido` en el alta y en el cambio | e2e (CA-1.1) y `PATCH` con un Contratista: 422 |
| H3 (cambio de responsable) | `PATCH /caja-chica/fondos/{id}` | e2e `caja-chica-fondos`: el nuevo responsable carga y el anterior pierde el acceso (Diseñador: 404) |
| RNF (constitución: visibilidad, auditoría, montos exactos) | `acceso.ts`, auditoría, `decimal.ts`, serializadores | e2e `caja-chica-visibilidad` (seis perfiles y contacto; recorrido de respuestas sin datos del cliente ni del presupuesto); e2e: una fila de `registro_auditoria` por acción; unit `saldo` con montos como `0.10 + 0.20`; `serializadores.spec.ts` con `src/modules/caja-chica` |

## 8. Decisiones de diseño sobre huecos de la spec
Registradas en `DECISIONES.md` (ver §13) y en la sección "Decisiones del plan" de la spec.
- **H1.** Solo el responsable carga gastos, y la Arquitecta y Administración también cuando son responsables. Como en la matriz la Arquitecta (A) y el Diseñador (P) no tienen EDITAR, la carga y la subida del recibo piden `caja-chica/LEER` y el servicio exige ser el responsable. No hace falta migración de permisos.
- **H2.** Rechazar exige motivo; aprobar lo acepta como opcional (CA-3.1 dice "con motivo" para los dos; un motivo obligatorio al aprobar no aporta).
- **H3.** Administración puede cambiar al responsable (regla 6, en cualquier estado de la obra). Si no, un responsable dado de baja deja el fondo sin nadie que cargue. Los gastos conservan quién los cargó. El Diseñador anterior deja de ver el fondo.
- **H4.** El recibo puede ser foto (comprimida y sin EXIF) o PDF (tickets electrónicos).
- **H5.** El saldo no se guarda: se calcula (regla 4). La advertencia queda en el gasto (`saldo_tras_carga`), con el saldo de ese momento.
- **H6.** El reintegro devuelve exactamente la suma de los gastos elegidos. No hay reintegros parciales ni montos tipeados: el gasto aprobado se repone entero (regla 3). Lleva medio de pago (transferencia o efectivo, Constitución VII).
- **H7.** Comprobante obligatorio en asignación, ampliación y reintegro (CA-1.1, CA-1.2, CA-4.1). Fechas de hoy o anteriores, con el día de Argentina.
- **H8.** Avisos por email solo al responsable: gasto rechazado (con motivo) y reintegro registrado (es un pago). No se manda si el responsable es quien hizo la acción. Carga y aprobación se ven en los pendientes, sin email.
- **H9.** Un gasto, una ampliación o un reintegro no se edita ni se borra (Constitución IV, CA-3.2). Un error de carga lo rechaza la Arquitecta con motivo.
- **H10.** Si la Arquitecta es la responsable, aprueba sus propios gastos: es la única que aprueba y queda auditado.
- **H11.** El Diseñador responsable no tiene que ser el diseñador de la obra. De la obra ve solo nombre y estado.
- **H12.** Los archivos van en la carpeta `caja-chica-<obraId>`, fuera de la carpeta del cliente: la caja chica es del estudio (regla 2).
- **H13.** Finalizada y En garantía no admiten asignar, ampliar ni cargar (solo los tres estados de CA-1.4 y CA-2.4). Aprobar, rechazar y reintegrar se permiten en cualquier estado (CA-3.3, extendido a Finalizada y En garantía). La caja chica no bloquea la finalización ni el cierre de la obra.
- **H14.** No hay pestaña nueva en la carpeta de la obra: la sección `/caja-chica` alcanza y evita tocar `pestanas.ts`, que es por perfil y no por responsable.
- **H15.** Administración ve los recibos: son comprobantes de gastos, no fotos de obra (Constitución II).
- **H16.** CSV en formato argentino: `;`, coma decimal, BOM y celdas con fórmulas neutralizadas. Una fila por movimiento, con saldo acumulado y totales al final.
- **H17.** Lista de responsables posibles en un endpoint propio de caja chica, sin abrir `GET /usuarios` (mismo criterio que N-041).

## 9. Alternativas consideradas
- **Columna `saldo` en el fondo, actualizada en cada operación:** descartada. Duplica lo calculable, se puede desincronizar, y igual hace falta bloquear el fondo.
- **Tabla única de movimientos (asignación, ampliación, gasto, reintegro):** descartada. Mezcla estados y campos de cosas distintas; las cuatro entidades de la spec mapean directo a tablas con CHECK claros.
- **Tabla de cambios de estado del gasto (como la 009):** descartada. Hay tres transiciones, y cada una ocurre una sola vez y queda en columnas del gasto (`revisado_*`, `reintegro_id`) más la auditoría.
- **Parcial EDITAR en la matriz para el Diseñador (migración de permisos):** descartada. No resuelve a la Arquitecta responsable (A no tiene EDITAR) y obliga a otra migración de datos de la matriz. LEER + control de responsable es el patrón de `diseno`.
- **Pestaña "Caja chica" en la carpeta de la obra:** descartada (H14).
- **Reintegro con monto libre o parcial:** descartada (H6).
- **Librería de CSV:** descartada. El formato es acotado y la función pura se testea mejor.
- **Reutilizar la entidad tus `pago-contratista-comprobante`:** descartada. Su `entidadId` es un contratista y su carpeta es otra.
- **Email a la Arquitecta por cada gasto cargado:** descartada. CA-2.2 pide el panel; sería ruido.
- **Exigir que el Diseñador responsable sea el de la obra:** descartada. La regla 6 no lo pide.

## 10. Riesgos y mitigaciones
- **Saldo y advertencia inconsistentes con cargas simultáneas** → `FOR UPDATE` del fondo en carga, ampliación y reintegro; e2e de concurrencia.
- **Doble reintegro de un gasto** → `FOR UPDATE` de los gastos en orden, transición `APROBADO → REINTEGRADO` con CHECK `reintegro_id`, alta idempotente.
- **Bloqueos cruzados** → orden fijo: obra `FOR SHARE`, después el fondo, después los gastos por id. Aprobar bloquea solo el gasto.
- **Carrera con la cancelación de la obra** → `FOR SHARE` sobre la obra en asignar, ampliar y cargar. La transición de la obra (`updateMany` por versión) espera el commit.
- **Fuga por perfil** (un Diseñador que ve el fondo de otro, el cliente que ve la caja chica) → `acceso.ts` en cada endpoint y descarga, 404 uniforme, carpeta fuera de la del cliente, e2e `caja-chica-visibilidad`.
- **Inyección de fórmulas en el CSV** (concepto o proveedor que empiezan con `=`) → neutralización en `csv.ts` con test.
- **Si Sis le quita LEER de `caja-chica` al Diseñador en la matriz**, el responsable Diseñador no puede cargar → comportamiento esperado de la matriz configurable; queda anotado en N-043.
- **Impacto en tests existentes:**
  - `test/e2e/openapi.e2e-spec.ts` y `contrato.e2e-spec.ts`: el OpenAPI cambia → se regenera con `npm run openapi:exportar` en la misma fase, y también `schema.d.ts` de la web.
  - `serializadores.spec.ts`: bloque nuevo, con mínimos de archivos y handlers ajustados a lo que exista.
  - Fixtures de e2e (`datos.ts`, `obras.ts`): no cambian. El apoyo nuevo `test/e2e/apoyo/caja-chica.ts` crea fondo, comprobante y recibo por la API y fuerza los estados de obra en la base, como `pagos-contratistas.ts`.
  - Relaciones nuevas en `Obra`, `Usuario` y `Archivo`: aditivas; no rompen consultas existentes.
  - Web: la cabecera suma un enlace y el tablero un pedido más (`/caja-chica/pendientes`) → revisar `tests/unit/perfiles.test.ts` y los Playwright que recorren el tablero (`obras.spec.ts`). El pedido extra cuenta para el límite de 300 pedidos por minuto.
  - `tests/e2e/crear-personal.mts` ya crea un Diseñador; si no, se agrega.
- **Throttle en Playwright** → un solo flujo encadenado (asignar, cargar, aprobar, rechazar, reintegrar, CSV), esperar la ventana del límite y limpiar `limite:*` en Redis (como en `AUTONOMIA.md`).
- **Consumidor nuevo del outbox** (`caja-chica-avisos`) que trabe los e2e si falla → plantillas implementadas en la misma tarea que los eventos (lección de N-031); el destinatario se valida antes de enviar.
- **La 020 (reportes) lee estas tablas** → nombres y estados estables; el saldo calculado está en `dominio/saldo.ts`, que la 020 puede reutilizar.

## 11. Excepciones a la constitución
- **VIII (parcial):** tamaño máximo de archivo por variable de entorno (`CAJA_CHICA_ARCHIVO_MAX_BYTES`) hasta la 020, como en la 007 a la 010.
- **Ninguna otra.** La migración es puramente aditiva (tablas y enum nuevos; sin cambios en tablas existentes ni en la matriz de permisos).

## 12. Notas de implementación
- **Respuestas:**
  - asignar y cambiar el responsable devuelven la rendición completa;
  - ampliar devuelve `{ampliacion, resumen}`, cargar `{gasto, resumen}` y reintegrar `{reintegro, resumen}`;
  - los pendientes traen `version` por gasto.
- **CSV:** las filas de totales van en el orden Asignado, gastado por estado, reintegrado y Saldo, que queda última. Las fechas salen como dd/mm/aaaa.
- **Subidas:** la subida del comprobante no mira el estado de la obra (el reintegro se permite siempre); el estado se valida al asignar o ampliar.
- **Recibo:** la miniatura sale sin Content-Length y da 404 si no existe.
- **Reintento idempotente del gasto:** quien ya lo cargó lo recibe aunque el fondo haya cambiado de responsable (T018).
- **Tests:** las e2e tienen `testTimeout` de 20 s (T018).
- **Web:**
  - ante el 409 `FONDO_EXISTENTE`, la ampliación reusa el monto, la fecha y el comprobante del alta;
  - el Playwright arma la obra directo en la base (`tests/e2e/obra-db.mts`) para no gastar el límite de pedidos.
- **Bug ajeno encontrado y corregido (N-048):** la búsqueda de clientes buscaba por teléfono con cualquier texto que tuviera dígitos.

## 13. Decisiones propuestas para `DECISIONES.md`
- **N-042** Spec 011, modo automático del 28/12: plan aprobado por delegación con H1–H17 (§8). Las más discutibles:
  - H3: Administración cambia al responsable.
  - H6: reintegro por la suma exacta, sin parciales.
  - H10: la Arquitecta aprueba sus propios gastos si es la responsable.
  - H13: Finalizada y En garantía no admiten cargas nuevas.

  Impacto bajo a medio; urgencia baja.
- **N-043** Carga de gastos con `caja-chica/LEER` más el control de responsable en el servicio (H1), sin migración de permisos. La matriz no da EDITAR a la Arquitecta ni al Diseñador, y los dos pueden ser responsables. Mismo patrón que `diseno` (008). Impacto bajo.
- **N-044** Saldo calculado y no guardado; la advertencia de saldo negativo queda en el gasto (`saldo_tras_carga`) (H5). Impacto bajo.
- **N-045** Avisos por email al responsable por gasto rechazado y reintegro registrado; sin email por carga ni aprobación (H8). Impacto bajo.
- **N-046** Archivos de caja chica en la carpeta `caja-chica-<obraId>`, fuera de la del cliente (H12). Administración ve los recibos (H15). Impacto bajo.
- **N-047** CSV de la rendición en formato argentino (`;`, coma decimal, BOM, fórmulas neutralizadas), con una fila por movimiento y saldo acumulado (H16). Impacto bajo.

## 14. Huecos de la spec y de la base a corregir
**En la spec** (anotar en "Decisiones del plan" y en el historial):
1. La matriz no da EDITAR a la Arquitecta ni al Diseñador, pero los dos pueden ser responsables y cargar gastos → H1.
2. CA-3.1 dice "con motivo" sin distinguir aprobar de rechazar → H2.
3. No se dice si se puede cambiar el responsable, ni qué pasa si su cuenta se bloquea o se da de baja → H3.
4. "Foto del recibo o ticket": no se dice si se acepta PDF → H4.
5. CA-4.1 dice "monto" sin aclarar si es libre, parcial o la suma de los gastos → H6. Tampoco se pide el medio de pago → H6.
6. No se dice si el comprobante es obligatorio en ampliación y reintegro, ni si se admiten fechas futuras → H7.
7. No se definen avisos → H8.
8. No se dice si un gasto `Cargado` se puede corregir o borrar antes de la revisión → H9.
9. No se dice si la Arquitecta responsable aprueba sus propios gastos → H10.
10. No se dice si el Diseñador responsable tiene que ser el de la obra → H11.
11. CA-3.3 nombra solo cancelada o cerrada; Finalizada y En garantía quedan sin definir → H13.
12. Formato del CSV → H16.
13. **Sin resolver, fuera del plan:** la spec no dice qué pasa con el saldo positivo que sobra al cerrar o cancelar la obra (devolución al estudio, cierre del fondo). No se implementa. Queda para una enmienda de la spec o para la 020; mientras tanto, el saldo queda visible en la rendición.

**En `.sdd/base/permisos.md`** (nota de "Caja chica"): "El responsable carga gastos con lectura del recurso; el sistema verifica que sea el responsable (N-043). Administración ve los recibos de los gastos para reintegrar; no son fotos de obra (N-046). Arquitecta y Administración ven todos los fondos; el Diseñador, solo el suyo."

**En `.sdd/base/estados.md`** (Gasto de caja chica): agregar "Cada transición guarda usuario y fecha en el gasto; `Rechazado` exige motivo; `Reintegrado` queda vinculado a su reintegro. Aprobar, rechazar y reintegrar se permiten en cualquier estado de la obra; cargar, solo con la obra Pendiente de inicio, En curso o Suspendida (spec 011, H13)." No hacen falta máquinas nuevas: fondo, ampliación y reintegro no tienen estados y no se modifican.

**En `.sdd/base/glosario.md`** (opcional): "**Responsable del fondo:** usuario interno (Arquitecta, Administración o Diseñador) que recibe el fondo de caja chica de una obra y carga sus gastos."
