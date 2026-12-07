# Plan técnico 003: Catálogo y presupuestos

- **Estado:** Aprobado
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-07

## 1. Enfoque general
Dos módulos: `catalogo` (rubros, ítems, aumentos masivos, plantillas, cláusulas) y `presupuestos` (armado de obra y encargo, cálculo de totales y margen, plan de cuotas, versiones, PDF, link público, aceptación por partida, cambios, vencimiento y anulación). El cálculo de totales vive en un servicio puro y determinista (`CalculadoraPresupuesto`) con aritmética decimal exacta, que usan la API, los PDF y los tests. Las vistas de salida son tres serializadores distintos (Arquitecta, Cliente, Contratista) para que costo y margen no existan fuera de la vista de la Arquitecta. El link público usa un token aleatorio y su propia superficie de API sin sesión.

## 2. Contexto técnico
- Lenguaje / versión: TypeScript; NestJS + Prisma.
- Dependencias principales: `decimal.js` (montos), Puppeteer/Chromium headless en worker para PDF, Handlebars para plantillas HTML de PDF, BullMQ (PDF, vencimientos, recordatorios), Resend.
- Almacenamiento: PostgreSQL; PDF en `AlmacenamientoPort` (Drive).
- Testing: Vitest con casos de cálculo tabulados (incluido el ejemplo real de $5.743.000), Supertest + Testcontainers, tests de visibilidad por perfil, snapshot visual del PDF.
- Código existente afectado: `clientes` y `relevamientos` (002), activación de cuenta de cliente (001/RF-2), `almacenamiento`.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| I. El flujo arranca con el pago | Sí | Aceptar no crea la obra; emite `PresupuestoAceptado` y la obra la crea la spec 004/005 al validarse la seña |
| II. Visibilidad en backend | Sí | Serializadores por perfil; tests que verifican ausencia de `costo` y `margen` en vistas no permitidas |
| IV. Trazabilidad | Sí | Versiones inmutables tras enviar; aceptación con IP y User-Agent; aperturas registradas |
| VII. Contexto argentino | Sí | ARS a precio fijo en obra; ARS o USD en encargos; IVA apagado por parámetro (D-004) |
| VIII. Configurable | Sí | Vigencia, numeración y discriminación de IVA por parámetro |

## 4. Arquitectura y componentes
```mermaid
flowchart LR
  Arq[Web Arquitecta] --> Cat[catalogo]
  Arq --> Pre[presupuestos]
  Pre --> Calc[CalculadoraPresupuesto]
  Pre --> PDF[(worker PDF)]
  Pre --> Pub[publico/presupuestos]
  Cli[Cliente sin sesión] --> Pub
  Pub --> Acc[aceptación]
  Acc -.PresupuestoAceptado.-> Cob[cobros 004]
  Acc --> Cuenta[activación cuenta 001]
  Pre -.jobs.-> Venc[(vencimientos y recordatorios)]
```
- **catalogo:** CRUD de rubros (con etapa por defecto) e ítems; inactivación en lugar de borrado; `AumentoMasivo` con vista previa y aplicación transaccional; al aplicar, lista de borradores afectados y acción "actualizar seleccionados". Plantillas (estructura JSON versionada) y biblioteca de cláusulas con variables.
- **presupuestos:** agregados `Presupuesto` (con `numero`, `version`, `versionAnteriorId`), `Ambiente`, `ItemPresupuesto` (copia de valores del catálogo), `Partida`, `CuotaPlan`. Una versión enviada es inmutable; "nueva versión" clona a borrador. Máquina de estados según `.sdd/base/estados.md`.
- **CalculadoraPresupuesto:** subtotales por ambiente y rubro, imprevistos, IVA solo si el parámetro está activo, total, costo, margen; reparto proporcional del plan ante aceptación parcial (redondeo al centavo con ajuste en la última cuota).
- **numeración:** secuencia anual en Postgres → `PRE-2026-0001`; la versión se muestra como sufijo `v2`.
- **PDF:** plantilla *Oscura* por defecto (MVP §16.5) como HTML + CSS; el worker la renderiza con la vista Cliente (nunca con costos) y la firma de la Arquitecta; el resultado se archiva en la carpeta Presupuestos.
- **publico/presupuestos:** `GET` por token (registra apertura con IP), aceptar (términos, partidas tildadas, IP, User-Agent), pedir cambios; si hay una versión más nueva, la respuesta lo indica.
- **jobs:** vencimiento a la hora exacta de fin de vigencia; recordatorio al cliente 2 días antes; aviso a la Arquitecta si no lo abrió.

## 5. Modelo de datos
- `rubros`(id, nombre, etapa_defecto, orden) · `items_catalogo`(id, rubro_id, descripcion ≤300, unidad, costo_mo, precio_mo, costo_mat, precio_mat numeric(14,2), rendimiento numeric nullable, estado).
- `aumentos_masivos`(id, fecha, rubros uuid[], porcentaje, campos text[], usuario_id).
- `plantillas`(id, nombre, tipo, estructura jsonb, clausulas uuid[], plan_tipo jsonb) · `clausulas`(id, titulo, texto, orden).
- `presupuestos`(id, numero, version, version_anterior_id, cliente_id, obra_id nullable, tipo `OBRA|ENCARGO`, objeto, direccion, moneda, estado, vigencia_dias, vence_en, pct_imprevistos, discrimina_iva, token_hash único, pdf_key, motivo_anulacion, enviado_en).
- `ambientes_presupuesto`(id, presupuesto_id, nombre, orden) · `items_presupuesto`(id, ambiente_id, item_catalogo_id, rubro_id, descripcion, unidad, cantidad numeric(12,3), costos y precios, rendimiento, mat_a_cargo_cliente bool, orden).
- `partidas`(id, presupuesto_id, numero, titulo, vinietas text[], incluye text[], no_incluye text[], plano_key, costo, precio, estado `PENDIENTE|ACEPTADA`, vence_en).
- `cuotas_plan`(id, presupuesto_id, numero, monto, porcentaje, disparador_tipo `AL_ACEPTAR|FECHA|HITO_CRONOGRAMA|HITO_EVENTO|RELATIVO`, disparador_valor jsonb).
- `clausulas_presupuesto`(presupuesto_id, orden, titulo, texto_final).
- `aperturas`(presupuesto_id, fecha, ip) · `aceptaciones`(id, presupuesto_id, version, partidas uuid[], usuario_id nullable, fecha, ip, user_agent, terminos_texto, pdf_key) · `solicitudes_cambios`(presupuesto_id, version, comentario, fecha).

## 6. Contratos / interfaces
- Catálogo: `GET/POST/PATCH /rubros`, `/items-catalogo`; `POST /aumentos-masivos/vista-previa`; `POST /aumentos-masivos` → `{ borradoresAfectados[] }`; `POST /presupuestos/actualizar-precios {ids[]}`; `/plantillas`; `/clausulas`.
- Presupuestos: `POST /presupuestos` (desde blanco, plantilla, duplicado o relevamiento); `PATCH /presupuestos/{id}`; `POST /presupuestos/{id}/ambientes|items|partidas|cuotas`; `GET /presupuestos/{id}/comparar/{otroId}`; acciones `POST /presupuestos/{id}/enviar|nueva-version|regenerar|anular|duplicar|guardar-como-plantilla`; `POST /presupuestos/{id}/confirmar-plan` (tras aceptación parcial).
- Público: `GET /publico/presupuestos/{token}`; `POST /publico/presupuestos/{token}/aceptar {partidas[], aceptaTerminos}`; `POST /publico/presupuestos/{token}/pedir-cambios {comentario}`; `GET /publico/presupuestos/{token}/pdf`.
- Eventos: `PresupuestoEnviado`, `PresupuestoVisto`, `PresupuestoAceptado {presupuestoId, version, partidas, esAdicional}`, `CambiosSolicitados`, `PresupuestoVencido`, `PlanConfirmado`.
- Errores: `PLAN_NO_SUMA_TOTAL`, `PRESUPUESTO_NO_EDITABLE`, `PRESUPUESTO_VENCIDO`, `VERSION_REEMPLAZADA`, `SIN_PARTIDAS_ACEPTADAS`.

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 | catalogo | e2e CRUD, inactivación, margen calculado |
| RF-2 | catalogo (aumentos) | unit del aumento; e2e vista previa y borradores afectados; enviados intactos |
| RF-3 | plantillas | e2e crear y usar plantilla con precios vigentes |
| RF-4 | cláusulas | unit de reemplazo de variables; e2e edición por presupuesto sin tocar biblioteca |
| RF-5 | presupuestos | e2e creación desde cada origen; adicional vinculado; numeración |
| RF-6 | presupuestos, calculadora | unit de subtotales; e2e ítems libres y materiales a cargo del cliente |
| RF-7 | presupuestos (partidas) | e2e partidas en ARS y USD |
| RF-8 | calculadora | unit imprevistos, IVA apagado y encendido, sin honorarios |
| RF-9 | serializadores | tests de visibilidad: costo y margen ausentes para Cliente, Adm, Contratista, Sis |
| RF-10 | cuotas, calculadora | unit reparto proporcional con redondeo; e2e plan que no suma bloquea el envío; confirmación de plan |
| RF-11 | presupuestos (duplicar, comparar) | e2e diff de versiones |
| RF-12 | worker PDF, público | e2e envío con email y token; snapshot del PDF; inmutabilidad tras enviar |
| RF-13 | aperturas, jobs | e2e estado Visto; unit de recordatorios |
| RF-14 | serializador Cliente, público | e2e vista sin precios unitarios en obra; precio global en encargos |
| RF-15 | aceptación, activación de cuenta | e2e aceptación total y parcial con IP y User-Agent; constancia PDF; adicional sin crear cuenta |
| RF-16 | solicitudes de cambios | e2e nueva versión, vigencia reiniciada, link anterior avisa |
| RF-17 | jobs de vencimiento | e2e vencido y regeneración a precios actuales |
| RF-18 | presupuestos | e2e anulación con motivo bloquea la aceptación |
| RF-19 | partidas pendientes | e2e aceptación posterior y vencimiento propio |

## 8. Alternativas consideradas
- **Calcular totales en el frontend:** descartada; los totales deben ser idénticos en API, PDF y tests (una sola fuente).
- **Guardar solo referencias al catálogo en los ítems:** descartada; un aumento cambiaría presupuestos enviados. Se copian los valores.
- **Generar PDF con una librería de dibujo (pdfkit):** descartada; replicar el formato actual es más simple con HTML y CSS.

## 9. Riesgos y mitigaciones
- Errores de redondeo en el reparto de cuotas → decimal exacto, ajuste en la última cuota y tests tabulados.
- Fuga de costo por un endpoint nuevo que reutiliza la vista de Arquitecta → lint de arquitectura que prohíbe devolver entidades crudas; solo serializadores.
- Token del link filtrado → token de 128 bits guardado hasheado; la aceptación crea o exige una cuenta del cliente; las acciones quedan auditadas.
- Chromium pesado en el VPS → worker separado con concurrencia limitada.

## 10. Excepciones a la constitución
- Ninguna.
