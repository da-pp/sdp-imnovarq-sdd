# Verificación 007: Tareas y evidencias

- **Fecha:** 2026-12-16
- **Resultado global:** ⚠️ Cumple parcialmente. Ningún CA queda en "No cumple". Hay 4 en Parcial: CA-2.5, CA-10.1, CA-10.2 (depende de la 010) y CA-11.4. CA-5.1, CA-6.2 y CA-11.1 están implementados, pero su cobertura de test es parcial. Además hay 4 divergencias con el plan que no estaban registradas.

Rutas: backend `B/` = `sdp-imnovarq-backend`, web `W/` = `sdp-imnovarq-web`. Los e2e del backend están en `B/test/e2e/`.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ (con la restricción de N-027 para encargos) | `B/src/modules/tareas/armado/armado.ts`, `dominio/reparto.ts`; `reparto.spec.ts:5-67`; `tareas-armado.e2e-spec.ts:51,89,107` |
| CA-1.2 | ✅ | `armado.ts:188`, `planos/planos.service.ts:48`; `reparto.spec.ts:73-93`; `tareas-armado:42,140,159,249` |
| CA-1.3 | ✅ | proyección en `consultas/consultas.service.ts`; `tareas-visibilidad:146` (recorrido profundo); `tareas-revision:94` |
| CA-2.0 | ✅ | `asignacion/asignacion.service.ts:90`; `tareas-asignacion:33,46`; Playwright `W/tests/tareas.spec.ts:121` |
| CA-2.1 | ✅ (disponibilidad y gremio por puerto nulo) | `asignacion.service.ts:362`, `dominio/metricas.ts`; `metricas.spec.ts:16-36`; `tareas-asignacion:187` |
| CA-2.2 | ✅ | `asignacion.service.ts:150-167,264,313`; `W/.../cronograma/tarea-007.tsx`; `tareas-asignacion:119`; Playwright `:135` |
| CA-2.3 | ✅ | `asignacion.service.ts:209`; `avisos/avisos.service.ts:78`; `tareas-asignacion:46,96,119` |
| CA-2.4 | ✅ | `cronograma/cambios/cambios.service.ts:480-482`; `tareas-armado:197`; `tareas-asignacion:223` |
| CA-2.5 | ⚠️ | `cambios.service.ts:345-351`; `cronograma-alertas:124,149` cubre la edición y el cambio de turno. Faltan los casos de suspensión y de recálculo por bloqueo, y ningún test afirma que el estado no cambia |
| CA-3.1 | ✅ | `consultas.service.ts:30,68,81`; `tareas-respuesta:25`; `tareas-armado:249` |
| CA-3.2 | ✅ | `esquemas.ts:32-50`, `ejecucion.service.ts:104`; `tareas-respuesta:25,85` (VALIDACION es 400; ver N-027) |
| CA-3.3 | ✅ | `ejecucion.service.ts:139`; `tareas-respuesta:125`; `tareas-asignacion:277` |
| CA-3.4 | ✅ | `avisos/trabajos.ts:55-114`; `tareas-respuesta:245` (RelojFalso: 23:59, 24 h, sin repetir) |
| CA-3.5 | ✅ | `estados.ts` (ACEPTADAS); `tareas-respuesta:25` |
| CA-4.1 | ✅ | `ejecucion.service.ts:164`; `estados.spec.ts:104`; `tareas-evidencias:203` |
| CA-4.2 | ✅ | `ejecucion.service.ts:171`; `tareas-respuesta:156`; `tareas-avance:53` |
| CA-5.1 | ✅ backend / ⚠️ web | `evidencias/registro.ts`, `archivos/subidas.ts:97-155`; `tareas-evidencias:51,86,120,143,157,232`; Playwright `:150`. En la web la subida se reintenta dentro de la sesión, pero no se retoma después de recargar la página (`W/.../mis-tareas/[id]/fotos.ts`) |
| CA-5.2 | ✅ | `evidencias.service.ts:151`; `tareas-evidencias:232` |
| CA-5.3 | ✅ | `evidencias/metadatos.ts`, `registro.ts:82`, `W/lib/exif.ts`; `metadatos.spec.ts`; `W/tests/unit/exif.test.ts`; `tareas-evidencias:51` |
| CA-6.1 | ✅ (sin test automatizado del visor) | `W/.../obras/[id]/tareas/[tareaId]/revision.tsx` (visor con teclado) |
| CA-6.2 | ✅ backend / ⚠️ sello | `revision/revision.service.ts:59-168`; `tareas-revision:26`; Playwright `:173,204`. El sello con movimiento reducido no tiene test |
| CA-6.3 | ✅ | `revision.service.ts`; `tareas-revision:26,174`; `tareas-visibilidad:187` |
| CA-6.4 | ✅ | `revision.service.ts:171`; `tareas-revision:209` |
| CA-6.5 | ✅ | `revision.tsx`; `tareas-revision:26,174`; Playwright `:173` |
| CA-6.6 | ✅ | `evidencias.service.ts:31`; `tareas-visibilidad:146,187`; `tareas-evidencias:51` |
| CA-7.1 | ✅ | `estados.ts`; `tareas-evidencias:328`; `tareas-revision:209` |
| CA-7.2 | ✅ | `dominio/metricas.ts`; `metricas.spec.ts:16-49`; `tareas-revision:209` |
| CA-8.1, CA-8.2 | ✅ (puerto nulo hasta la 015) | `puertos/puertos.ts`; `puertos.spec.ts:26` |
| CA-8.3 | ✅ | `ejecucion.service.ts:177,212`; `tareas-respuesta:178`; `tareas-bloqueo-reasignacion:35,121` |
| CA-8.4 | ✅ | `cronograma/cambios/estado.ts`, `tareas/bloqueos.ts`, `trabajos.ts:116`; `bloqueos.spec.ts`; `tareas-bloqueo-reasignacion:35` |
| CA-9.1 | ✅ | `asignacion.service.ts:237`; `tareas-bloqueo-reasignacion:166` (5 estados × estados de obra) |
| CA-9.2 | ✅ | `tareas-asignacion:223`; `tareas-bloqueo-reasignacion:196` |
| CA-10.1 | ⚠️ | `galeria/galeria.service.ts:29-80`; el filtro está probado (`tareas-revision:139-152`); el orden por fecha no tiene test |
| CA-10.2 | ⚠️ (depende de la 010) | `galeria.service.ts:66` devuelve `tieneFoto: false`; `tareas-visibilidad:167` |
| CA-10.3 | ✅ | `tareas-visibilidad:87,146,167`; `tareas-revision:131-160`; Playwright `:191` |
| CA-11.1 | ✅ (la línea de tiempo solo con mock) | `dominio/avance.ts`, `obras/consultas/consultas.service.ts`; `avance.spec.ts`; `tareas-avance:53` (004, lista y carpeta iguales); la 006 se prueba con un spy (`cronograma-visibilidad:101`) |
| CA-11.2 | ✅ | `cronograma/vistas/gantt.ts:121`; `tareas-avance:53`; `cronograma-alertas` |
| CA-11.3 | ✅ unit, sin e2e | `avance.spec.ts:47` |
| CA-11.4 | ⚠️ | `B/src/modules/tareas/puertos/implementaciones.ts:105-129` usa como base la suma de todas las cuotas de la moneda; no hay e2e con el valor real (`obra-cancelacion:131` mockea COMPROMETIDO) |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Generales de la constitución | ✅ | Ver la tabla siguiente; montos exactos (`decimal.ts`, `avance.spec.ts:78`) |
| Fotos: 20 por entrega, 10 MB, JPEG/PNG/WebP, configurables | ✅ | `tareas/parametros.ts`, `.env.example`; `tareas-evidencias:120,157` |
| La ubicación no va a logs | ✅ por inspección | Los logs de `trabajos.ts:126`, `subidas.ts:159` y `miniaturas.processor.ts:65` no llevan metadatos; no hay test automático |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I. El flujo arranca con el pago | ✅ | Las tareas nacen con la obra |
| II. Visibilidad en el backend | ✅ | `tareas/acceso.ts`; `tareas-visibilidad` (6 perfiles y el contacto) |
| III. La arquitecta aprueba | ✅ | Los avisos de avance y de "a pagar" solo salen al aprobar |
| IV. Trazabilidad y estados | ✅ | `dominio/estados.ts` igual a `estados.md`; `estados.spec.ts:73`; auditoría |
| V. API primero | ⚠️ | OpenAPI exportado; falta `GET /obras/{id}/tareas` del plan §6 |
| VI. Mobile-first e ids del cliente | ✅ | `fotoId` y la ronda los genera el cliente. `cambios_estado_tarea` sin `updated_at`, como en la 005 |
| VII. Contexto argentino | ✅ | Días de obra con feriados, `hoyEnArgentina` |
| VIII. Configurable | ⚠️ (excepción del plan §10) | Variables de entorno hasta la 020 |
| IX. Almacenamiento intercambiable | ✅ | Todo pasa por ArchivosService |
| X. Simple e identidad | ✅ (observación) | El sello usa `border-4`, más grueso que el borde de 1px de la marca |
| XI. Calidad | ✅ | Tests de tabla para estados, avance, reparto y métricas |

## Tareas pendientes / desviaciones
Divergencias con el plan que no figuraban en N-027:
1. Monto e ítems editables en tareas ya enviadas (`dominio/estados.ts:137`, `armado.ts:96,195`); T009 decía que solo en tareas planificadas. El contratista no recibe aviso si cambia el monto que aceptó.
2. No existe `GET /obras/{id}/tareas?estado` (plan §6). La web lista las tareas desde el cronograma.
3. CA-11.4: la base del ejecutado es la suma de las cuotas de la moneda, no el total del presupuesto aceptado. Sin e2e.
4. La galería no tiene paginación (plan §9).
5. Nombres de archivos de test distintos de los de `tasks.md` (`montos.spec.ts`, `bloqueo.spec.ts`; los tres Playwright están en un solo `tests/tareas.spec.ts`).
6. Hay tests con "→ 422" en el nombre que afirman 400 VALIDACION (`tareas-respuesta:85`); el plan §6 y `tasks.md` también dicen 422.

Cobertura incompleta: orden de la galería (CA-10.1); suspensión y bloqueo en CA-2.5; encargo en e2e (CA-11.3); línea de tiempo con el valor real (CA-11.1); visor y sello con movimiento reducido en Playwright (CA-6.1, CA-6.2); subida retomada después de recargar (CA-5.1, web); espía del logger para la ubicación.

Decisiones de N-027 que estrechan la spec y conviene confirmar: no dividir encargos; base del ejecutado; entregar exige obra en curso (una tarea con correcciones queda trabada mientras la obra está suspendida).

## Ejecución de tests
```
B  npx vitest run                                         → 508/508
B  npx vitest run --config ./vitest.config.e2e.ts         → 91 archivos, 900/900
B  npm run typecheck · npm run lint · prettier --check     → limpios (1 warning previo en validacion.e2e-spec.ts)
W  npm test                                               → 171/171
W  npm run lint · npm run build                           → limpios
W  npx playwright test tests/tareas.spec.ts               → 7/7
W  npx playwright test (por lotes, limpiando limite:* en Redis) → todo en verde
```
