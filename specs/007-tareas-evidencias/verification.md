# Verificación 007: Tareas y evidencias

- **Fecha:** 2026-12-15 (segunda verificación, después de T040–T045)
- **Resultado global:** ⚠️ Cumple parcialmente. Los huecos de la primera verificación están cerrados. Quedan tres puntos:
  - **N1 (nuevo):** CA-11.1 y CA-11.4 no se cumplen en obras canceladas.
  - **N2 (nuevo):** en la web, el filtro por etapa de la galería no funciona bien con la paginación (CA-10.1).
  - **CA-10.2:** la foto de perfil del contratista depende de la 010.

Rutas: backend `B/` = `sdp-imnovarq-backend`, web `W/` = `sdp-imnovarq-web`, `tar/` = `B/src/modules/tareas/`. Los e2e del backend están en `B/test/e2e/`.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ (encargos según N-027) | `tar/armado/armado.ts`, `tar/dominio/reparto.ts`; `reparto.spec.ts`; `tareas-armado:51,89,107` |
| CA-1.2 | ✅ | `armado.ts:188-205`, `tar/planos/planos.service.ts:54,86`; `tareas-armado:42,140,159,249,283` |
| CA-1.3 | ✅ | `tar/consultas/consultas.service.ts`; `tareas-visibilidad:146` |
| CA-2.0 | ✅ | `tar/asignacion/asignacion.service.ts:90`; `tareas-asignacion:33,46` |
| CA-2.1 | ✅ (gremio y disponibilidad por puerto nulo) | `asignacion.service.ts:362`, `tar/dominio/metricas.ts`; `metricas.spec.ts`; `tareas-asignacion:187` |
| CA-2.2 | ✅ | `asignacion.service.ts:150-167`; `tareas-asignacion:119` |
| CA-2.3 | ✅ | `asignacion.service.ts:209`, `tar/avisos/avisos.service.ts`; `tareas-asignacion:46,96,119` |
| CA-2.4 | ✅ | `tareas-armado:197`, `tareas-asignacion:223` |
| CA-2.5 | ✅ (antes ⚠️) | `cronograma-alertas:124` (edición), `:154` (suspensión y reanudación), `:202` (cambio de turno); `tareas-bloqueo-reasignacion:97-107` (recálculo por bloqueo). Todos afirman ACEPTADA salvo el cambio de turno |
| CA-3.1 | ✅ | `consultas.service.ts:40`; `tareas-respuesta:25`; el monto no cambia después de aceptar (`tareas-armado:249`) |
| CA-3.2 | ✅ | `tar/ejecucion/ejecucion.service.ts:104`; `tareas-respuesta:25,85` (400 VALIDACION) |
| CA-3.3 | ✅ | `ejecucion.service.ts:139`; `tareas-respuesta:125`, `tareas-asignacion:277` |
| CA-3.4 | ✅ | `tar/avisos/trabajos.ts:55`; `tareas-respuesta:245` |
| CA-3.5 | ✅ | `tareas-respuesta:25`, `tareas-avance:164` |
| CA-4.1 | ✅ | `ejecucion.service.ts:161`; `tareas-evidencias:266` |
| CA-4.2 | ✅ | `ejecucion.service.ts:169`; `tareas-respuesta:156`, `tareas-avance:55` |
| CA-5.1 | ✅ (antes ⚠️ en la web) | `B/src/modules/archivos/subidas.ts`, `tar/evidencias/registro.ts`; `tareas-evidencias:52,149,183,220,295`. Web: `W/app/(estudio)/mis-tareas/[id]/fotos.ts` (`huellaFoto`, `findPreviousUploads`); `W/tests/unit/fotos.test.ts`. Ningún test recarga la página y retoma la subida |
| CA-5.2 | ✅ | `tar/evidencias/evidencias.service.ts:151`; `tareas-evidencias:295` |
| CA-5.3 | ✅ | `tar/evidencias/metadatos.ts`; `metadatos.spec.ts`; `W/tests/unit/exif.test.ts`; `tareas-evidencias:52` |
| CA-6.1 | ✅ | `W/.../obras/[id]/tareas/[tareaId]/revision.tsx`; Playwright `W/tests/tareas.spec.ts:182-192` |
| CA-6.2 | ✅ (antes ⚠️ en el sello) | `tar/revision/revision.service.ts:59`; `tareas-revision:26`; Playwright `:173-208` (movimiento reducido); `W/app/globals.css:96-109` |
| CA-6.3 | ✅ | `tareas-revision:26,174`, `tareas-visibilidad:187` |
| CA-6.4 | ✅ | `revision.service.ts:171`; `tareas-revision:209` |
| CA-6.5 | ✅ | `tareas-revision:26,174`; Playwright `:194` |
| CA-6.6 | ✅ | `tareas-visibilidad:146,187`, `tareas-evidencias:52,87` |
| CA-7.1 | ✅ | `tareas-evidencias:391`, `tareas-revision:209` |
| CA-7.2 | ✅ | `metricas.ts`; `metricas.spec.ts`; `tareas-revision:209` |
| CA-8.1, CA-8.2 | ✅ (puerto nulo hasta la 015) | `tar/puertos/puertos.ts`; `puertos.spec.ts` |
| CA-8.3 | ✅ | `ejecucion.service.ts:177,212`; `tareas-bloqueo-reasignacion:35,138` |
| CA-8.4 | ✅ | `tar/bloqueos.ts`, `trabajos.ts:116`; `bloqueos.spec.ts`; `tareas-bloqueo-reasignacion:35` |
| CA-9.1 | ✅ | `asignacion.service.ts:237`; `tareas-bloqueo-reasignacion:183` |
| CA-9.2 | ✅ | `tareas-asignacion:223`, `tareas-bloqueo-reasignacion:213` |
| CA-10.1 | ✅ backend / ⚠️ web | Backend: `tar/galeria/galeria.service.ts:34-108`, `galeria.controller.ts:18-58`; `tareas-visibilidad:248` (orden, desempate y cursor). Web: N2 |
| CA-10.2 | ⚠️ (depende de la 010) | `galeria.service.ts:101-102` devuelve `tieneFoto: false`; `:126-135` responde 404 |
| CA-10.3 | ✅ | `tareas-visibilidad:87,146,167`; Playwright `:211` |
| CA-11.1 | ✅ / ⚠️ en obras canceladas | `tareas-avance:55,74-87,120`. Ver N1 |
| CA-11.2 | ✅ | `cronograma/vistas/gantt.ts`; `tareas-avance:55`, `cronograma-alertas:231` |
| CA-11.3 | ✅ (antes sin e2e) | `tareas-avance:120` (encargo: 75.00); `avance.spec.ts` |
| CA-11.4 | ✅ / ⚠️ en obras canceladas | Sin dobles: `tareas-avance:88-102` (solo con la fracción 1). Ver N1 |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Visibilidad, auditoría y montos exactos | ✅ | `decimal.ts`, `tar/dominio/avance.ts:76-82`; ver la tabla de la constitución |
| Fotos: 20 por entrega, 10 MB, JPEG/PNG/WebP, configurables | ✅ | `tar/parametros.ts`; `tareas-evidencias:183,220` |
| La ubicación de la foto no va a los logs | ✅ (antes solo por inspección) | `tareas-evidencias:87` espía Logger, console, stdout y stderr, también en base64. El módulo no exporta telemetría |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I. Flujo desde el pago | ✅ | Las tareas nacen con la obra |
| II. Visibilidad en el backend | ✅ | `tar/acceso.ts`, `tar/consultas/lista.ts:24-37`, `galeria.service.ts:14,30`; `tareas-visibilidad` |
| III. La arquitecta aprueba | ✅ | Los avisos al cliente y el "a pagar" solo salen al aprobar |
| IV. Trazabilidad y estados | ✅ | `estados.ts`, `estados.spec.ts`, `cambios_estado_tarea` |
| V. API primero | ✅ (antes ⚠️) | `GET /obras/{id}/tareas` y la paginación están en `B/openapi.json` |
| VI. Mobile-first e ids del cliente | ✅ | El cliente genera `fotoId` y lo reutiliza al retomar |
| VII. Contexto argentino | ✅ | Días de obra con feriados |
| VIII. Configurable | ⚠️ excepción justificada (plan §10) | Variables de entorno hasta la 020 |
| IX. Almacenamiento intercambiable | ✅ | ArchivosService |
| X. Simple e identidad | ✅ | Sello con `prefers-reduced-motion` |
| XI. Calidad | ✅ | Tests de tabla; e2e por RF |

## Estado de los huecos de la primera verificación
| Hueco | Estado |
|-------|--------|
| Monto e ítems editables en tareas enviadas (T040) | Cerrado: `tar/dominio/estados.ts:136-145`; `tareas-armado:249` |
| Faltaba `GET /obras/{id}/tareas` (T041) | Cerrado: `tar/consultas/lista.ts`; `tareas-visibilidad:211` |
| Galería sin paginación (T042) | Cerrado en el backend; parcial en la web (N2) |
| CA-2.5, CA-11.1, CA-11.3, CA-11.4 y la ubicación en logs sin test (T043) | Cerrados. La liquidación de `obra-cancelacion.e2e-spec.ts:132,227` sigue con COMPROMETIDO mockeado (N1) |
| La subida no se retomaba al recargar; visor y sello sin test (T044) | Cerrado, con la observación de CA-5.1 |
| Nombres de test y "422" en la documentación (T045) | Cerrado |

## Tareas pendientes / desviaciones
- **N1: CA-11.1 y CA-11.4 en obras canceladas.**
  - `tar/dominio/avance.ts:51` saca las tareas CANCELADA del denominador. Una obra cancelada con alguna tarea aprobada pasa a mostrar 100 % de avance, y el ejecutado pasa a ser el total. La liquidación en sí es correcta: calcula antes de cancelar.
  - `tar/puertos/implementaciones.ts:114-123` toma como base la suma de todas las cuotas. Al confirmar un saldo a cobrar, `obras/cancelacion/liquidacion.service.ts:147-165` crea la cuota `CONCEPTO_SALDO`, y desde ahí la base supera el total aceptado. Así deja de valer la premisa de N-027 ("la suma de cuotas es, por construcción, el total aceptado").
- **N2: CA-10.1 en la web.** `W/components/obras/galeria.tsx:52-53` arma el selector de etapas y filtra solo con las fotos ya cargadas. No usa el `?etapaId` del backend.
- **CA-10.2:** la foto de perfil del contratista no existe hasta la 010, y la spec §9 no la lista como dependencia.
- **Observaciones menores, que no bloquean:**
  - Ningún test end-to-end recarga la página y retoma una subida, y retomar depende de que la compresión en canvas dé siempre los mismos bytes.
  - La galería lee y ordena en memoria todos los ids de la obra en cada página.
  - El caso de cambio de turno de CA-2.5 no afirma el estado.
  - El e2e real de CA-11.4 solo prueba la fracción 1.
- **Decisión pendiente (N-027):** como entregar exige la obra en curso, las tareas Con correcciones quedan trabadas mientras la obra está suspendida.
- T039 queda abierta hasta resolver N1, N2 y CA-10.2.

## Ejecución de tests
```
B  npx vitest run                                            → 56 archivos, 508/508
B  npx vitest run --config ./vitest.config.e2e.ts test/e2e/tareas- test/e2e/cronograma- \
     test/e2e/openapi test/e2e/obra-cancelacion             → 18 archivos, 117/117 (150 s)
B  npm run typecheck                                         → limpio
B  npm run lint                                              → 0 errores; 1 warning previo (validacion.e2e-spec.ts:198)
B  npx prettier --check src test                             → limpio
W  npx vitest run                                            → 21 archivos, 173/173
W  npx tsc --noEmit · npx eslint                             → limpios
Playwright: no se ejecutó en esta verificación. En la corrida de T040–T045 pasó por lotes;
            cronograma falló una vez y pasó 8/8 al repetirlo.
```
