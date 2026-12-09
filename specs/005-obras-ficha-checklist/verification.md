# Verificación 005: Obras, ficha técnica y checklist

- **Fecha:** 2026-12-09
- **Rama:** `night/2026-12-08` (backend y web)
- **Resultado global:** ⚠️ Cumple parcialmente. Ningún criterio «no cumple». Hay tres hallazgos de severidad media (M1–M3) que deciden si se puede mergear. Los desvíos N-014 a N-018 están documentados en `DECISIONES.md`.

## Criterios de aceptación

Recuento: ✅ 15 · ⚠️ 10 · ❔ 2 (no verificables) · ❌ 0.

| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `obras/creacion/creacion.service.ts:41-52, 76-117`, `creacion/reglas.ts:16-29`; e2e `obra-creacion.e2e-spec.ts:64, 144, 161`; `obra-equipo.e2e-spec.ts:112` |
| CA-1.2 | ⚠️ N-014 | Puerto llamado en `creacion.service.ts:46-50`, implementación nula hasta la 017 (`puertos/puertos.ts:69-75`); sin test de invocación |
| CA-1.3 | ⚠️ | Checklist generado (`obra-creacion.e2e-spec.ts:116-128`); `GeneradorTareasPort` nulo hasta 006/007, sin test de invocación |
| CA-1.4 | ✅ | `inicio.service.ts:77`, `estado.service.ts:32`, `cancelacion.service.ts:102`; e2e `obra-inicio:188`, `obra-suspension:159`, `obra-cancelacion:168` |
| CA-2.1 | ✅ | `ficha/esquemas.ts:44-64`, `ficha.service.ts:113-148, 209-227`; e2e `ficha-tecnica.e2e-spec.ts:69, 133` |
| CA-2.2 | ✅ | `creacion.service.ts:86-100`; e2e `obra-creacion:104-115`, `ficha-tecnica:47` |
| CA-2.3 | ❔ | Se guardan y se exponen (`ficha.service.ts:84-90`, e2e `ficha-tecnica:177`); el recorte de turnos y entregas es de 006/009 |
| CA-2.4 | ⚠️ | Historial por campo (`ficha.service.ts:150-190`, e2e `ficha-tecnica:69`); los adjuntos no dejan registro (B1) |
| CA-3.1 | ✅ | `equipo.service.ts:57-61`, `inicio/condiciones.ts:52-58`; e2e `obra-equipo:38, 48`, `obra-inicio:105` |
| CA-3.2 | ✅ (puerto 007) | `equipo.service.ts:79-98`; e2e `obra-equipo:118` |
| CA-3.3 | ✅ diseñador | `equipo.service.ts:65-75`, `acceso.ts:41-43, 59-60`; e2e `obra-equipo:48`. Para contratistas, depende de la 007 |
| CA-4.1 | ✅ N-015 | `reglas.ts:47-73`, `checklist.service.ts:82-156`; e2e `checklist:78, 100` |
| CA-4.2 | ✅ N-016 | `checklist.service.ts:159-210`; e2e `checklist:156, 189, 200`; web `mi-obra/checklist/mis-datos.tsx` |
| CA-4.3 | ✅ | `checklist.service.ts:242-327`; e2e `checklist:232` (ver B4) |
| CA-4.4 | ⚠️ | Puerto `ChecklistCompleto` exportado (`checklist.service.ts:223-232`, e2e `checklist:281`); la regla la aplica la 008 |
| CA-5.1 | ✅ | `inicio/condiciones.ts:26-63`, `inicio.service.ts:39-72`; unit `condiciones.spec.ts`; e2e `obra-inicio:71, 105` |
| CA-5.2 | ✅ (Playwright sin correr) | `inicio.service.ts:81-84`; web `panel-estado.tsx:82, 91`, `lib/obras.ts:126-131`; unit web `obras.test.ts:98` |
| CA-5.3 | ✅ | `inicio.service.ts:85-104`; e2e `obra-inicio:130`. La congelación de la línea base es de la 006 |
| CA-6.1 | ⚠️ | `estado.service.ts:37-62`; e2e `obra-suspension:51, 85`. El cliente ve el motivo solo por email (M1) |
| CA-6.2 | ❔ | Depende de la 015 (incidencias) |
| CA-6.3 | ⚠️ | Motivo y `obra.reanudada` (`estado.service.ts:64-86`, e2e `obra-suspension:102`); el recálculo es de la 006 |
| CA-7.1 | ✅ | `estados.ts:14-18`, `cancelacion.service.ts:96-143`, `panel-estado.tsx:166`; e2e `obra-cancelacion:131, 168` |
| CA-7.2 | ⚠️ N-017 | `cancelacion/saldo.ts:21-27` (unit), `cancelacion.service.ts:80-94, 157-173`; e2e `obra-cancelacion:56`. Falta registrar el movimiento final con recibo; sin e2e en USD |
| CA-8.1 | ✅ N-018 | `consultas/pestanas.ts:23-70`; `test/visibilidad/obras.spec.ts:60-108`; e2e `obras-consultas:87` |
| CA-8.2 | ⚠️ N-018 | `consultas.service.ts:73-136`; avance en null hasta la 007; los hitos son cuotas |
| CA-8.3 | ✅ | `consultas.service.ts:45-70`; e2e `obras-consultas:56, 75` |
| CA-8.4 | ⚠️ N-018 | `consultas.service.ts:139-176`; avance e incidencias en null hasta 007 y 012; e2e `obras-consultas:125` |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Visibilidad en backend | ⚠️ | `acceso.ts` (404 fuera de alcance), `@Requiere`, recortes por perfil; `test/visibilidad/obras.spec.ts`. Excepciones: M2 y M3 |
| Auditoría | ⚠️ | `cambios.ts:22-58`, `historial_ficha`; faltan B1 y B8 |
| Montos exactos | ✅ | Decimal(14,2); `saldo.spec.ts:26` |
| Transiciones válidas | ✅ | `estados.ts:40-48`; `test/unit/obra-estados.spec.ts:49` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I. El flujo arranca con el pago | ✅ | Solo `senaValidada` crea obras |
| II. Visibilidad por perfil | ⚠️ | M2 (Administración ve las fotos del relevamiento) y M3 (falta la vista de Sis) |
| III. La arquitecta aprueba | ✅ | |
| IV. Trazabilidad | ⚠️ | B1, B8 y M1 (no se puede consultar el historial de estados) |
| V. API primero | ✅ | T028; prueba del contrato |
| VI. PWA y mobile-first | ✅ | id del cliente en el alta de ítems; checklist del cliente mobile-first |
| VII. Estudio argentino | ✅ | Por moneda; fecha y cron en hora de Argentina |
| VIII. Configurable | ⚠️ | Los 3 días de aviso del checklist están fijos en el código |
| IX. Almacenamiento | ✅ | `ArchivosService` |
| X. Simple, sin jerga | ✅ (sin verificación visual) | `lib/obras.ts`, `mi-obra.tsx` |
| XI. Calidad | ✅ | Unit de estados, visibilidad, saldo y condiciones |

## Tareas pendientes / desviaciones

**Media**
- **M1.** El motivo visible de una suspensión solo llega por email. Ninguna API ni pantalla muestra los cambios de estado al cliente, y la Arquitecta tampoco tiene el historial en la app.
- **M2.** Administración ve y descarga las fotos del relevamiento en la ficha técnica (`ficha.service.ts:91, 106-107, 230-236`). Contradice `permisos.md` (filas 18 y 30) y la Constitución II.
- **M3.** Falta la vista de Sis («total del presupuesto de obras iniciadas»): no tiene endpoint ni desvío documentado.

**Baja**
- **B1.** Los adjuntos no dejan registro en el historial, y la ficha se puede editar con la obra cancelada o cerrada.
- **B2.** `PATCH /obras/{id}` no incrementa `version`: hay una carrera posible entre asignar el diseñador e iniciar.
- **B3.** Los puertos de documentos y de tareas se llaman fuera de la transacción y no se reintentan.
- **B4.** Los recordatorios del checklist no registran el envío; si el trabajo se reejecuta el mismo día, se duplican los emails.
- **B5.** En la web, «El cliente ve el motivo» viene marcado por defecto.
- **B6.** Hay desvíos menores del plan sin documentar: `TRANSICION_INVALIDA`, `OBRA_YA_CREADA` y `?orden`.
- **B7.** El cobrado solo suma las cuotas del presupuesto; los adicionales no entran.
- **B8.** `DELETE` de un ítem del checklist borra datos que ya cargó el cliente.
- **B9.** Faltan tests:
  - invocación de los puertos de documentos y de tareas;
  - garantía tomada de las variables del presupuesto;
  - liquidación en USD.
- **T026** (Playwright): escrita y sin correr, por N-013.

## Ejecución de tests
```
backend: npx vitest run test/unit/obra-estados.spec.ts test/visibilidad/obras.spec.ts src/modules/obras → 81/81 (7 archivos)
web: npx vitest run tests/unit/obras.test.ts → 12/12
Suites completas del mismo día (sin repetir): backend unit 374/374, e2e 778/778 (72 archivos); web 144/144, lint, typecheck y build ok.
Playwright: no ejecutado (N-013).
```

## Re-verificación tras la fase 6 (2026-12-09)

| Hallazgo | Tarea | Commits | Estado |
|---|---|---|---|
| M1: el cliente no ve los motivos visibles | T029 | B `c7f6988`, W `78ea15c` | ✅ `GET /obras/{id}/cambios-estado`; e2e `obra-suspension` (historial) |
| M2: Administración ve las fotos del relevamiento | T030 | B `6130905` | ✅ e2e `ficha-tecnica` (fotos vacías y descarga 404) |
| M3: falta la vista de Sis | T031 | B `48e7958` | ✅ `GET /totales-obras-iniciadas` (N-019); e2e `obras-sistema` |
| B1, B2, B8 | T032 | B `5f5a1ed`, W `3c1d475` | ✅ e2e en `ficha-tecnica`, `obra-equipo` y `checklist` |
| B4, B5 | T033 | B `3c8ad48` (migración aditiva), W `a2b3dc3` | ✅ e2e `checklist` (barrido repetido) |
| B9 | T034 | B `0849720` | ✅ puertos invocados, garantía del presupuesto, liquidación en USD |
| B3, B6, B7 | — | — | Documentados en N-020 |

**Resultado tras la fase 6:** ✅ cumple en todo lo que depende de esta spec. Los criterios parciales que quedan dependen de specs posteriores, porque esta spec solo deja el puerto:
- CA-1.2: carpetas de documentos (017).
- CA-1.3: propuesta de tareas (006 y 007).
- CA-2.3: recorte de turnos y entregas (006 y 009).
- CA-4.4: regla de la v1 del diseño (008).
- CA-6.3: recálculo del cronograma (006).
- CA-8.2 y CA-8.4: avance e incidencias (007 y 012).
- CA-7.2: movimiento final con recibo (N-017).

T026 (Playwright) pasa con la base de desarrollo migrada (W `07e719b`).
