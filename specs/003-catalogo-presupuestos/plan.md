# Plan técnico 003: Catálogo y presupuestos

- **Estado:** Aprobado
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-07 (revisado el 2026-12-08 tras cerrar la 002)

## 1. Enfoque general
Dos módulos: `catalogo` (rubros, ítems, aumentos masivos, plantillas, cláusulas) y `presupuestos` (armado de obra y encargo, cálculo de totales y margen, plan de cuotas, versiones, PDF, link público, aceptación por partida, cambios, vencimiento y anulación). El cálculo de totales vive en un servicio puro y determinista (`CalculadoraPresupuesto`) con aritmética decimal exacta, que usan la API, los PDF y los tests. Las vistas de salida son serializadores distintos por perfil para que costo y margen no existan fuera de la vista de la Arquitecta. El link público usa un token aleatorio y su propia superficie de API sin sesión.

La 003 **reemplaza los puertos nulos** que dejaron la 001 y la 002 (§4.1): con ella el registro del cliente desde el link, la ficha y la línea de tiempo del cliente y el «Crear presupuesto» de la ficha pasan a funcionar de verdad.

## 2. Contexto técnico
- Lenguaje / versión: TypeScript; NestJS 12 (ESM) + Prisma, como la 001 y la 002.
- Dependencias principales:
  - Decimal exacto: `Prisma.Decimal` (decimal.js), igual que la 002; los montos viajan como texto con dos decimales.
  - PDF: Chromium headless en un worker de BullMQ con concurrencia limitada; plantillas HTML. `playwright-core`, plantillas como funciones TypeScript y snapshot con `pixelmatch` (D-025, T039).
  - Colas y eventos: BullMQ (PDF, vencimientos, recordatorios) y `@nestjs/outbox` para los eventos de dominio (D-022).
  - Email: Resend, por el `NotificadorPort` existente.
- Almacenamiento: PostgreSQL; PDF de presupuestos y constancias en `AlmacenamientoPort` (Drive en el MVP, carpeta del cliente como en la 002).
- Código existente afectado: `clientes` y `relevamientos` (002), registro y login del cliente (001/RF-2), `permisos`, `auditoria`, `archivos`, `infraestructura` (puertos).

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| I. El flujo arranca con el pago | Sí | Aceptar no crea la obra; emite `PresupuestoAceptado` y la obra la crea la spec 004/005 al validarse la seña |
| II. Visibilidad en backend | Sí | Serializadores por perfil (§4.4); tests que verifican la ausencia de `costo`, `margen` y precios unitarios donde no corresponde; Diseñador sin acceso |
| III. La arquitecta aprueba | Sí | Solo la Arquitecta envía, regenera, anula y confirma el plan tras una aceptación parcial |
| IV. Trazabilidad | Sí | Versiones inmutables tras enviar; aceptación con IP y User-Agent; aperturas registradas; acciones auditadas (§4.6); transiciones según `estados.md`, las demás → 409 |
| V. API primero | Sí | Endpoints documentados en OpenAPI; la vista pública también |
| VI. Mobile-first e id del cliente | Sí | Vista pública mobile-first; altas idempotentes con id generado en la app (`api.md`) y `actualizadoEn` |
| VII. Contexto argentino | Sí | ARS a precio fijo en obra; ARS o USD en encargos; IVA apagado por parámetro (D-004) |
| VIII. Configurable | Parcial (D-026) | Vigencia, plantilla de PDF y discriminación de IVA con valores por defecto en el código hasta la spec 020; cada presupuesto guarda los suyos, así que los cambios no alteran los ya enviados |
| X. Simple, con identidad | Sí | Plantilla *Oscura* con la paleta y tipografías de la marca |
| XI. Calidad | Sí | Cálculos con tests tabulados; visibilidad y estados con tests |

## 4. Arquitectura y componentes
```mermaid
flowchart LR
  Arq[Web Arquitecta] --> Cat[catalogo]
  Arq --> Pre[presupuestos]
  Pre --> Calc[CalculadoraPresupuesto]
  Pre --> PDF[(worker PDF)]
  Pre --> Pub[publico/presupuestos]
  Cli[Cliente] --> Pub
  Pub --> Acc[aceptación]
  Acc -.outbox: PresupuestoAceptado.-> Cob[cobros 004]
  Acc --> Cuenta[registro 001 / ClientesPort 002]
  Pre --> Fic[ficha del cliente 002]
  Pre --> Rel[relevamientos 002]
  Pre -.jobs.-> Venc[(vencimientos y recordatorios)]
```
- **catalogo:** CRUD de rubros (con etapa por defecto) e ítems; inactivación en lugar de borrado; `AumentoMasivo` con vista previa y aplicación transaccional; al aplicar, lista de borradores afectados y acción «actualizar seleccionados». Plantillas (estructura JSON versionada) y biblioteca de cláusulas con variables.
- **presupuestos:** agregados `Presupuesto` (con `numero`, `version`, `versionAnteriorId`), `Ambiente`, `ItemPresupuesto` (copia de valores del catálogo), `Partida`, `CuotaPlan`. Una versión enviada es inmutable; «nueva versión» clona a borrador. Máquina de estados según `.sdd/base/estados.md`.
- **CalculadoraPresupuesto:** subtotales por ambiente y rubro, imprevistos, IVA solo si el parámetro está activo, total, costo, margen; reparto proporcional del plan ante aceptación parcial (redondeo al centavo con ajuste en la última cuota).
- **numeración:** contador anual en una tabla (`numeracion_presupuestos(anio, ultimo)`) incrementado con `UPDATE … RETURNING` dentro de la transacción del alta → `PRE-2026-0001`; la versión se muestra como sufijo `v2`. Las versiones nuevas conservan el número.
- **PDF:** plantilla *Oscura* por defecto (MVP §16.5) como HTML + CSS; el worker la renderiza con la vista Cliente (nunca con costos) y la firma de la Arquitecta; el resultado se archiva en la carpeta del cliente.
- **publico/presupuestos:** `GET` por token (registra apertura con IP), aceptar (términos, partidas tildadas, IP, User-Agent), pedir cambios; si hay una versión más nueva, la respuesta lo indica.
- **jobs:** vencimiento a la hora exacta de fin de vigencia; recordatorio al cliente 2 días antes; aviso a la Arquitecta si no lo abrió. Cada job vuelve a comprobar el estado al ejecutarse (como el recordatorio de citas de la 002).

### 4.1 Integración con la 001 y la 002 (puertos existentes)
| Puerto (`backend/src/common/puertos.ts` o `relevamientos/puertos.ts`) | Hoy | Con la 003 |
|---|---|---|
| `PresupuestoAceptadoPort` (`resolver(token)`, `vincularCuenta`) | `PresupuestosNulos` | Implementación real: `resolver` devuelve `{presupuestoId, clienteId}` solo si el token es de un presupuesto **aceptado** cuya ficha todavía no tiene cuenta; `vincularCuenta` asocia la aceptación anónima con la cuenta nueva. Activa el registro desde el link (001/RF-2, 002/CA-1.4) y la vinculación de T045 |
| `PresupuestosDeClientePort.deCliente` | `SinHitosDeCliente` | Versión vigente de cada presupuesto del cliente para la ficha y la línea de tiempo (002/CA-2.1); habilita «Crear presupuesto» en la ficha (002/CA-2.2) |
| `AmbientesParaPresupuestoPort` | Implementado y testeado en la 002 | Lo consume la creación «desde relevamiento» (RF-5) |
| `ClientesPort.crearOVincular` | Implementado (002, T045) | Lo llama el registro después de aceptar; sin cambios |

### 4.2 Aceptación e identidad (decisión del 2026-12-08)
- **Ficha sin cuenta:** se acepta desde el link sin sesión (CA-15.1); la aceptación queda anónima (IP, User-Agent) y enseguida el cliente crea su cuenta (CA-15.4), que se vincula con `vincularCuenta`.
- **Ficha con cuenta (cliente o contactos adicionales):** el link muestra el presupuesto, pero aceptar y pedir cambios exigen sesión. El backend verifica que el usuario sea el cliente de la ficha o un contacto adicional **activo** con permiso `Completo` (002/T043; cierra 002/CA-8.2). La aceptación guarda el usuario.
- **Adicional de una obra existente (CA-15.5):** la ficha ya tiene cuenta, así que siempre con sesión; no se crea cuenta.

### 4.3 Fichas inactivas (decisión del 2026-12-08)
- No se crean ni se envían presupuestos para una ficha `Inactivo`: 409 `CLIENTE_INACTIVO`, con `exigirClienteVigente` de la 002 (`FOR SHARE` en la transacción).
- Los presupuestos ya enviados siguen vigentes y se pueden aceptar. Aceptar uno reactiva la ficha en la misma transacción (`Inactivo → Potencial` sin cuenta, `Inactivo → Activo` con cuenta), auditado; así la vinculación de la cuenta (que ignora fichas inactivas) encuentra la ficha. Se agrega la transición a `estados.md`.

### 4.4 Visibilidad por perfil (serializadores)
| Perfil | Vista |
|---|---|
| Arquitecta | Completa: costos, precios unitarios, margen |
| Cliente y contacto adicional activo | Versión cliente de sus presupuestos (obra sin precios unitarios; encargos con precio por partida) |
| Administración | Versión cliente en lectura y plan de cuotas, de todos los clientes |
| Contratista | Sin precios, solo ítems de su rubro o tareas: llega con las specs 005/007 (sin endpoint en la 003) |
| Sis | Solo el total de obras iniciadas: llega con la 005 (sin endpoint en la 003) |
| Diseñador | Sin acceso (403) |
- Los endpoints nunca devuelven entidades de Prisma: solo serializadores. Se controla con tests de visibilidad (sin campos sensibles) y con una regla de lint (§9).

### 4.5 Concurrencia
- Transiciones condicionadas (`updateMany … where estado IN (…)`, 0 filas → 409 `TRANSICION_INVALIDA`): enviar, aceptar, vencer, anular, pedir cambios, regenerar. Aceptar contra vencer o anular simultáneos: gana uno, el otro recibe 409 (o el job no hace nada).
- Una sola aceptación por versión: índice único en `aceptaciones(presupuesto_id, version)`; una partida se acepta una sola vez (actualización condicionada a `PENDIENTE`).
- Una sola versión nueva por versión: `version_anterior_id` único.
- Numeración sin huecos ni duplicados por el contador con `UPDATE … RETURNING` en la transacción.
- Edición de un borrador: `actualizadoEn` como control optimista (409 si cambió).
- Altas idempotentes con id del cliente (presupuesto, ambiente, ítem, partida, cuota), con el helper `altaIdempotente` de la 002.

### 4.6 Auditoría
Dentro de la transacción y sin datos personales en el detalle: `PRESUPUESTO_CREADO`, `PRESUPUESTO_ENVIADO`, `PRESUPUESTO_ACEPTADO` (partidas, si fue con sesión), `PRESUPUESTO_CAMBIOS_SOLICITADOS`, `PRESUPUESTO_VERSION_NUEVA`, `PRESUPUESTO_REGENERADO`, `PRESUPUESTO_ANULADO` (motivo), `PRESUPUESTO_VENCIDO`, `PLAN_CONFIRMADO`, `AUMENTO_MASIVO_APLICADO`, `PLANTILLA_CREADA`/`EDITADA`, `CLAUSULA_CREADA`/`EDITADA`, `CLIENTE_REACTIVADO` (por aceptación). Las aperturas van en su propia tabla.

### 4.7 Link público
- Token de 128 bits, guardado hasheado (SHA-256); el link nunca expone ids internos.
- Límite de intentos por IP en `/publico/presupuestos/*`, con el limitador de la 001 (`limite.module.ts`).
- Si hay una versión más nueva, la respuesta lo indica (`VERSION_REEMPLAZADA` al aceptar una vieja).

## 5. Modelo de datos
- `rubros`(id, nombre, etapa_defecto, orden) · `items_catalogo`(id, rubro_id, descripcion ≤300, unidad, costo_mo, precio_mo, costo_mat, precio_mat numeric(14,2), rendimiento numeric nullable, estado).
- `aumentos_masivos`(id, fecha, rubros uuid[], porcentaje, campos text[], usuario_id).
- `plantillas`(id, nombre, tipo, estructura jsonb, clausulas uuid[], plan_tipo jsonb) · `clausulas`(id, titulo, texto, orden).
- `numeracion_presupuestos`(anio pk, ultimo).
- `presupuestos`(id, numero, version, version_anterior_id único, cliente_id, obra_id nullable, tipo `OBRA|ENCARGO`, objeto, direccion, moneda, estado, vigencia_dias, vence_en, pct_imprevistos, discrimina_iva, token_hash único, pdf_key, motivo_anulacion, enviado_en, created_at, updated_at).
- `ambientes_presupuesto`(id, presupuesto_id, nombre, orden) · `items_presupuesto`(id, ambiente_id, item_catalogo_id, rubro_id, descripcion, unidad, cantidad numeric(12,3), costos y precios, rendimiento, mat_a_cargo_cliente bool, orden).
- `partidas`(id, presupuesto_id, numero, titulo, vinietas text[], incluye text[], no_incluye text[], plano_key, costo, precio, estado `PENDIENTE|ACEPTADA`, vence_en).
- `cuotas_plan`(id, presupuesto_id, numero, monto, porcentaje, disparador_tipo `AL_ACEPTAR|FECHA|HITO_CRONOGRAMA|HITO_EVENTO|RELATIVO`, disparador_valor jsonb).
- `clausulas_presupuesto`(presupuesto_id, orden, titulo, texto_final).
- `aperturas`(presupuesto_id, fecha, ip) · `aceptaciones`(id, presupuesto_id, version, partidas uuid[], usuario_id nullable, fecha, ip, user_agent, terminos_texto, pdf_key; único (presupuesto_id, version)) · `solicitudes_cambios`(presupuesto_id, version, comentario, usuario_id nullable, fecha).
- Migraciones siempre nuevas (regla de la 002).

## 6. Contratos / interfaces
- **Catálogo:** `GET/POST/PATCH /rubros`, `/items-catalogo`; `POST /aumentos-masivos/vista-previa`; `POST /aumentos-masivos` → `{ borradoresAfectados[] }`; `POST /presupuestos/actualizar-precios {ids[]}`; `/plantillas`; `/clausulas`.
- **Presupuestos:** `POST /presupuestos` (desde blanco, plantilla, duplicado o relevamiento; `id` opcional del cliente); `GET /presupuestos?clienteId&estado`; `GET/PATCH /presupuestos/{id}`; `POST /presupuestos/{id}/ambientes|items|partidas|cuotas`; `GET /presupuestos/{id}/comparar/{otroId}`; acciones `POST /presupuestos/{id}/enviar|nueva-version|regenerar|anular|duplicar|guardar-como-plantilla`; `POST /presupuestos/{id}/confirmar-plan` (tras aceptación parcial).
- **Público:** `GET /publico/presupuestos/{token}` (indica si aceptar requiere sesión); `POST /publico/presupuestos/{token}/aceptar {partidas[], aceptaTerminos}`; `POST /publico/presupuestos/{token}/pedir-cambios {comentario}`; `GET /publico/presupuestos/{token}/pdf`.
- **Eventos (outbox):** `PresupuestoEnviado`, `PresupuestoVisto`, `PresupuestoAceptado {presupuestoId, version, partidas, esAdicional}`, `CambiosSolicitados`, `PresupuestoVencido`, `PlanConfirmado`.
- **Errores:** `PLAN_NO_SUMA_TOTAL`, `PRESUPUESTO_NO_EDITABLE`, `PRESUPUESTO_VENCIDO`, `VERSION_REEMPLAZADA`, `SIN_PARTIDAS_ACEPTADAS`, `SESION_REQUERIDA` (401, aceptar o pedir cambios en una ficha con cuenta), `PERMISO_INSUFICIENTE` (403, contacto sin permiso `Completo`); reutilizados: `CLIENTE_INACTIVO`, `TRANSICION_INVALIDA`, `ID_EN_USO`.

### 6.1 Contrato detallado (fijado por los tests de la Fase 2, 2026-12-08)
- **Montos** como texto con 2 decimales (cantidades con 3); un número JSON en un monto es 400 `VALIDACION`. Cada renglón se redondea al centavo, mitad hacia arriba.
- **Margen:** precio − costo; **el % es sobre el precio** (margen bruto). Los imprevistos son precio; el IVA no es margen. Un margen negativo se muestra.
- **Catálogo:** `POST /items-catalogo/{id}/inactivar|reactivar` (sin DELETE); `GET /items-catalogo?q&rubroId&incluirInactivos` ofrece solo activos por defecto. Errores `RUBRO_DUPLICADO`, `ITEM_INACTIVO`.
- **Aumentos:** `campos` ⊂ {costoMo, precioMo, costoMat, precioMat}; porcentaje > 0. `POST /presupuestos/actualizar-precios` actualiza solo los ítems con `itemCatalogoId` de borradores (otro estado → 409 `PRESUPUESTO_NO_EDITABLE`).
- **Cláusulas y variables:** `{N}` = vigencia en días, `{plan}` = texto del plan, `{dias_entrega}` y `{meses_garantia}` en `presupuestos.variables` (jsonb nuevo); otra variable → 400 `VARIABLE_DESCONOCIDA`. La respuesta trae `texto` y `textoFinal`; enviar con variables sin valor → 409 `VARIABLES_SIN_VALOR`. `PUT /presupuestos/{id}/clausulas` reemplaza la lista (desde la biblioteca con `clausulaId`, editada o propia).
- **Plantillas:** estructura con ítems del catálogo y cantidades; un ítem inactivo se omite con aviso (`avisos[]`, `ITEM_INACTIVO_OMITIDO`); tipo distinto → 409 `PLANTILLA_INCOMPATIBLE`.
- **Presupuesto:** `origen` = BLANCO | PLANTILLA | DUPLICADO | RELEVAMIENTO (guarda `relevamientoId`; otro cliente → 409 `RELEVAMIENTO_DE_OTRO_CLIENTE`). Vista de la Arquitecta: `codigo`, `esAdicional`, `totales` (con `porAmbiente`, `porRubro` y `totalAceptado`), `planValido`, `erroresPlan`, `link`, `aperturas {primera, ultima, cantidad}`, `diasRestantes`, `versionSiguienteId`, `planPendienteDeConfirmar`, `planPropuesto`. Edición con `actualizadoEn` viejo → 409 `PRESUPUESTO_MODIFICADO`. `PUT /presupuestos/{id}/orden` reordena ambientes e ítems (y mueve ítems de ambiente). `GET /presupuestos/{id}/versiones`, `GET /presupuestos/{id}/pdf`. Un encargo no lleva ambientes ni una obra partidas → 409 `TIPO_INCOMPATIBLE`.
- **Plan:** `PUT /presupuestos/{id}/cuotas` reemplaza el plan (en lugar de `POST …/cuotas`); cada cuota con monto **o** porcentaje (los porcentajes siguen al total). Se guarda aunque no sume y lo informa; el envío lo exige. Cuota 1 sin AL_ACEPTAR → 400 `SENA_REQUERIDA`.
- **Envío:** link `{WEB_URL}/p/{token}`; el token se guarda hasheado para buscarlo y **cifrado** (`CIFRADO_CLAVE`) para que la Arquitecta lo vuelva a copiar (CA-12.2). Sin email del cliente se envía igual (`emailEnviado: false`). Vacío → 409 `PRESUPUESTO_VACIO`.
- **Vencimiento:** además del job, una lectura o acción posterior a `venceEn` lo pasa a Vencido (el reloj manda, también en tests). Cola `presupuestos` con jobs `recordatorio-{id}` (2 días antes) y `vencimiento-{id}`; cada job vuelve a comprobar estado y hora.
- **Público:** la vista trae `requiereSesion`, `versionMasNueva {codigo, link}` y `acciones {puedeAceptar, puedePedirCambios, puedePedirActualizacion}`; `POST …/pedir-actualizacion` desde un vencido. Aceptar responde `siguiente` = CREAR_CUENTA | SUBIR_SENA. Errores `TERMINOS_REQUERIDOS`, `PRESUPUESTO_ANULADO`, `PARTIDA_VENCIDA`.
- **RF-19:** `POST /presupuestos/{id}/partidas/aceptar` desde el portal (cliente o contacto con permiso Completo) crea **otra** aceptación de la misma versión: el índice único `aceptaciones(presupuesto_id, version)` de T001 se reemplaza (migración nueva en T022); la exclusión la dan las actualizaciones condicionadas de estado (presupuesto y partida). `regenerar` también desde un Aceptado con partidas pendientes vencidas (versión nueva con esas partidas).
- **Eventos (tópicos del outbox):** `presupuesto.enviado`, `presupuesto.visto`, `presupuesto.aceptado {presupuestoId, version, partidas, esAdicional}`, `presupuesto.cambios-solicitados`, `presupuesto.vencido`, `presupuesto.plan-confirmado`.
- **Mensajes:** PRESUPUESTO_ENVIADO y PRESUPUESTO_RECORDATORIO al cliente; PRESUPUESTO_NO_ABIERTO, _ACEPTADO, _CAMBIOS_SOLICITADOS, _PEDIDO_ACTUALIZACION y _VENCIDO a la Arquitecta.

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 | catalogo | e2e CRUD, inactivación, margen calculado |
| RF-2 | catalogo (aumentos) | unit del aumento; e2e vista previa y borradores afectados; enviados intactos |
| RF-3 | plantillas | e2e crear y usar plantilla con precios vigentes |
| RF-4 | cláusulas | unit de reemplazo de variables; e2e edición por presupuesto sin tocar biblioteca |
| RF-5 | presupuestos, puertos de la 002 | e2e creación desde cada origen (relevamiento con `AmbientesParaPresupuestoPort`); adicional vinculado; numeración concurrente; ficha inactiva → 409 |
| RF-6 | presupuestos, calculadora | unit de subtotales; e2e ítems libres y materiales a cargo del cliente |
| RF-7 | presupuestos (partidas) | e2e partidas en ARS y USD |
| RF-8 | calculadora | unit imprevistos, IVA apagado y encendido, sin honorarios |
| RF-9 | serializadores | tests de visibilidad por perfil (§4.4) |
| RF-10 | cuotas, calculadora | unit reparto proporcional con redondeo; e2e plan que no suma bloquea el envío; confirmación de plan |
| RF-11 | presupuestos (duplicar, comparar) | e2e diff de versiones |
| RF-12 | worker PDF, público | e2e envío con email y token; snapshot del PDF; inmutabilidad tras enviar |
| RF-13 | aperturas, jobs | e2e estado Visto; unit de recordatorios con reloj falso |
| RF-14 | serializador Cliente, público | e2e vista sin precios unitarios en obra; precio global en encargos |
| RF-15 | aceptación, `PresupuestoAceptadoPort`, registro 001 | e2e aceptación total y parcial con IP y User-Agent; sin sesión con ficha sin cuenta y registro posterior vinculado; con sesión y permiso del contacto; reactivación de ficha inactiva; aceptación y vencimiento simultáneos; constancia PDF; adicional sin crear cuenta |
| RF-16 | solicitudes de cambios | e2e nueva versión, vigencia reiniciada, link anterior avisa |
| RF-17 | jobs de vencimiento | e2e vencido y regeneración a precios actuales |
| RF-18 | presupuestos | e2e anulación con motivo bloquea la aceptación |
| RF-19 | partidas pendientes | e2e aceptación posterior y vencimiento propio |

## 8. Alternativas consideradas
- **Calcular totales en el frontend:** descartada; los totales deben ser idénticos en API, PDF y tests (una sola fuente).
- **Guardar solo referencias al catálogo en los ítems:** descartada; un aumento cambiaría presupuestos enviados. Se copian los valores.
- **Generar PDF con una librería de dibujo (pdfkit):** descartada; replicar el formato actual es más simple con HTML y CSS.
- **Secuencia de Postgres para la numeración:** descartada; deja huecos si la transacción se deshace y no reinicia por año. Se usa un contador por año en una tabla.

## 9. Riesgos y mitigaciones
- Errores de redondeo en el reparto de cuotas → decimal exacto, ajuste en la última cuota y tests tabulados.
- Fuga de costo por un endpoint nuevo que reutiliza la vista de Arquitecta → solo serializadores, tests de visibilidad y una regla de lint (oxlint o test de arquitectura, D-015) que prohíbe devolver entidades crudas desde los controladores de presupuestos.
- Token del link filtrado → token de 128 bits guardado hasheado; límite de intentos; con la ficha con cuenta, aceptar exige sesión (§4.2); acciones auditadas.
- Chromium pesado en el VPS y en el CI → worker separado con concurrencia limitada; en el CI, el navegador que ya instala Playwright (T039).
- Activar el registro desde el link (antes nulo) puede destapar casos de la 001/002 → e2e del recorrido completo aceptar → registrarse → ficha vinculada, incluida la vinculación pendiente de T045.

## 10. Excepciones a la constitución
- Ninguna.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación |
| 2026-12-07 | Aprobado por Dani |
| 2026-12-08 | Revisión tras cerrar la 002 (D-023, D-024, T039 nueva): integración con los puertos de la 001 y la 002 (§4.1), aceptación según la ficha tenga cuenta (§4.2) y fichas inactivas (§4.3) decididas con Dani, visibilidad por perfil (§4.4), concurrencia (§4.5), auditoría (§4.6), link público con límite de intentos (§4.7), numeración con contador anual, outbox, altas idempotentes, migraciones nuevas, elección de librerías en T003 |
| 2026-12-08 | Revisión aprobada por Dani |
| 2026-12-08 | §6.1: contrato detallado fijado por los tests de la Fase 2 (margen sobre el precio, PUT de plan, orden y cláusulas, variables, token cifrado, vencimiento por reloj, aceptación posterior de partidas sin índice único por versión) |
| 2026-12-08 | Verificación: §3 VIII pasa a Parcial con D-026 |
