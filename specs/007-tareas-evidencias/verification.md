# Verificación 007: Tareas y evidencias

- **Fecha:** 2026-12-16 (tercera verificación, después de T046–T049)
- **Resultado global:** ✅ Cumple, sin bloqueantes funcionales.
  - Los puntos que dejó abiertos la segunda verificación están cerrados: N1 (avance y ejecutado en obras canceladas), N2 (filtro por etapa de la galería) y CA-10.2 (dependencia de la 010 declarada en spec §9).
  - O1 (un e2e que rozaba el timeout de 5 s) se resolvió con T050, y la suite completa quedó en verde: T039 cerrada (ver "Cierre" al final).

Rutas: backend `B/` = `sdp-imnovarq-backend`, web `W/` = `sdp-imnovarq-web`, `tar/` = `B/src/modules/tareas/`. Los e2e del backend están en `B/test/e2e/`.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ (encargos según N-027) | `tar/armado/armado.ts`, `tar/dominio/reparto.ts`; `reparto.spec.ts`; `tareas-armado:51,89,107` |
| CA-1.2 | ✅ | `armado.ts:188-205`, `tar/planos/planos.service.ts:54,86`; `tareas-armado:42,140,159,249,283` |
| CA-1.3 | ✅ | `tar/consultas/consultas.service.ts`; `tareas-visibilidad:150-169` |
| CA-2.0 | ✅ | `tar/asignacion/asignacion.service.ts:90`; `tareas-asignacion:33,46` |
| CA-2.1 | ✅ (gremio y disponibilidad por puerto nulo) | `asignacion.service.ts:362`, `tar/dominio/metricas.ts`; `tareas-asignacion:187` |
| CA-2.2 | ✅ | `asignacion.service.ts:150-167`; `tareas-asignacion:119` |
| CA-2.3 | ✅ | `asignacion.service.ts:209`, `tar/avisos/avisos.service.ts`; `tareas-asignacion:46,96,119` |
| CA-2.4 | ✅ | `tareas-armado:197`, `tareas-asignacion:223` |
| CA-2.5 | ✅ | `cronograma-alertas:124,154,202-234` (edición, suspensión y turno; los tres afirman el estado); `tareas-bloqueo-reasignacion:97-107` |
| CA-3.1 | ✅ | `consultas.service.ts:40`; `tareas-respuesta:25`; `tareas-armado:249` |
| CA-3.2 | ✅ | `tar/ejecucion/ejecucion.service.ts:104`; `tareas-respuesta:25,85` |
| CA-3.3 | ✅ | `ejecucion.service.ts:139`; `tareas-respuesta:125`, `tareas-asignacion:277` |
| CA-3.4 | ✅ | `tar/avisos/trabajos.ts:55`; `tareas-respuesta:245` |
| CA-3.5 | ✅ | `tareas-respuesta:25`, `tareas-avance:262` |
| CA-4.1 | ✅ (009 por puerto nulo) | `ejecucion.service.ts:161`; `tareas-evidencias:266` |
| CA-4.2 | ✅ | `ejecucion.service.ts:169`; `tareas-respuesta:156`, `tareas-avance:55` |
| CA-5.1 | ✅ (ver O4) | `B/src/modules/archivos/subidas.ts`, `tar/evidencias/registro.ts`; `tareas-evidencias:52,149,183,220,295`; `W/tests/unit/fotos.test.ts` |
| CA-5.2 | ✅ | `tar/evidencias/evidencias.service.ts:151`; `tareas-evidencias:295` |
| CA-5.3 | ✅ | `tar/evidencias/metadatos.ts`; `metadatos.spec.ts`; `W/tests/unit/exif.test.ts` |
| CA-6.1 | ✅ | Playwright `W/tests/tareas.spec.ts:182-192` (visor con teclado) |
| CA-6.2 | ✅ | `tar/revision/revision.service.ts:59`; `tareas-revision:26`; Playwright `:173-208` (sello con movimiento reducido) |
| CA-6.3 | ✅ | `tareas-revision:26,174`, `tareas-visibilidad:191-213` |
| CA-6.4 | ✅ | `revision.service.ts:171`; `tareas-revision:209` |
| CA-6.5 | ✅ | `tareas-revision:26,174`; Playwright `:194-197` |
| CA-6.6 | ✅ | `tareas-visibilidad:150-169,191-199`, `tareas-evidencias:52,87` |
| CA-7.1 | ✅ | `tareas-evidencias:391`, `tareas-revision:209` |
| CA-7.2 | ✅ | `metricas.ts`; `metricas.spec.ts`; `tareas-revision:209` |
| CA-8.1, CA-8.2 | ✅ (015 por puerto nulo) | `tar/puertos/puertos.ts`; `puertos.spec.ts` |
| CA-8.3 | ✅ | `ejecucion.service.ts:177`; `tareas-bloqueo-reasignacion:35,138` |
| CA-8.4 | ✅ | `tar/bloqueos.ts`; `bloqueos.spec.ts`; `tareas-bloqueo-reasignacion:35` |
| CA-9.1 | ✅ | `asignacion.service.ts:237`; `tareas-bloqueo-reasignacion:183` |
| CA-9.2 | ✅ (ver O1) | `tareas-asignacion:223`, `tareas-bloqueo-reasignacion:213` |
| CA-10.1 | ✅ (antes ⚠️ en la web) | `tar/galeria/galeria.service.ts:38-125`, `galeria.controller.ts:31-71` (`GET …/galeria/etapas`; orden, cursor y `LIMIT` en SQL); `tareas-visibilidad:252-308`; web `W/components/obras/galeria.tsx:22-110` (`?etapaId`, `key={etapa}` reinicia el cursor) |
| CA-10.2 | ✅ según spec §9 (hasta la 010, iniciales) | `spec.md:140`; `galeria.service.ts:101-107,143-153`; `galeria.tsx:115-119`; `tareas-visibilidad:171-189` |
| CA-10.3 | ✅ | `tareas-visibilidad:87-121,150-189`; Playwright `:210-221` |
| CA-11.1 | ✅ (antes ⚠️ en canceladas) | `tar/dominio/avance.ts:47-65`; `avance.spec.ts:56-62`; `tareas-avance:55-118` y `:175-260` (90.00 antes de cancelar, después de cancelar y después de confirmar la liquidación) |
| CA-11.2 | ✅ | `cronograma/vistas/gantt.ts`; `tar/puertos/implementaciones.ts:48-61`; `tareas-avance:104-117` |
| CA-11.3 | ✅ | `avance.ts:40-45`; `tareas-avance:120-161` |
| CA-11.4 | ✅ (antes ⚠️ en canceladas) | `avance.ts:71-84`, `implementaciones.ts:110-142` (sin la cuota de `liquidaciones_cancelacion.cuota_id`); `tareas-avance:89-102` (fracción 1), `:162-172` (75 %), `:244-258` (después de la liquidación con saldo a cobrar) |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Visibilidad en el backend, auditoría y montos exactos | ✅ | Recorrido profundo de JSON en `tareas-visibilidad`; decimal de la 003, sin float, y ejecutado con tope en el total (`avance.ts:75-83`) |
| Fotos: 20 por entrega, 10 MB, JPEG/PNG/WebP, configurables | ✅ | `tar/parametros.ts`; `tareas-evidencias:183,220` |
| La ubicación de la foto no va a los logs | ✅ | `tareas-evidencias:87` espía Logger, console, stdout y stderr. Los cambios nuevos no agregan logs; el módulo no exporta telemetría |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I. Flujo desde el pago | ✅ | Sin cambios |
| II. Visibilidad en el backend | ✅ | `/galeria/etapas` usa los mismos perfiles y `AccesoObras` (`galeria.service.ts:18,33-36`); 403 a Administración y contratista (`tareas-visibilidad:118-121`) |
| III. La arquitecta aprueba | ✅ | Sin cambios |
| IV. Trazabilidad y estados | ✅ | Sin cambios |
| V. API primero | ✅ | `B/openapi.json` documenta `/galeria/etapas`; e2e `openapi` pasa; tipos de la web regenerados (`W/lib/api/tipos.ts:146`) |
| VI. Mobile-first e ids del cliente | ✅ | Sin cambios |
| VII. Contexto argentino | ✅ | Sin cambios |
| VIII. Configurable | ⚠️ excepción justificada (plan §10) | Variables de entorno hasta la 020 |
| IX. Almacenamiento intercambiable | ✅ | Sin cambios |
| X. Simple e identidad | ✅ | El selector de etapas aparece solo con más de una |
| XI. Calidad | ⚠️ por O1 | Falta que la suite sea estable |

## Estado de los puntos de la segunda verificación
| Punto | Estado |
|-------|--------|
| N1, avance en obras canceladas (CA-11.1) | Cerrado (T046) |
| N1, base del ejecutado con la cuota del saldo (CA-11.4) | Cerrado (T046). Las otras cuotas que se crean son las del plan, que suman el total aceptado |
| N2, filtro por etapa con paginación (CA-10.1) | Cerrado (T047) |
| CA-10.2, foto de perfil del contratista | Cerrado según spec §9 (T048) |
| CA-2.5 con cambio de turno; CA-11.4 con fracción parcial; galería ordenada en memoria | Cerrados (T049) |
| Ningún e2e recarga la página y retoma una subida | Abierto, no bloquea (O4) |
| Entregar exige la obra en curso (N-027) | Decisión del usuario pendiente (O6) |

## Tareas pendientes / desviaciones
- **Bloqueantes funcionales:** ninguno.
- **Antes de cerrar T039:**
  - **O1:** `tareas-bloqueo-reasignacion.e2e-spec.ts:213` tarda 4,9–5,0 s con un timeout de 5 s (`vitest.config.e2e.ts` solo sube `hookTimeout`). Falló 2 de 3 veces en esta verificación; con `--testTimeout=30000` pasa. El test crea tres obras en un solo `it` y no cambió en T046–T049.
  - Correr Playwright de nuevo.
- **Observaciones menores, que no bloquean:**
  - **O2:** el filtro por etapa de la web y "Ver más fotos" no tienen test automatizado; el e2e del backend usa una sola etapa real.
  - **O3:** el e2e de CA-11.4 parcial compara con tolerancia de medio centavo, y el de la obra cancelada no afirma el 90 % absoluto, solo que no cambia.
  - **O4:** ningún e2e recarga la página y retoma una subida.
  - **O5:** si falla la carga de etapas, el selector se oculta sin avisar (`galeria.tsx:29,34`).
  - **O6:** sigue pendiente la decisión de N-027 sobre entregar con la obra suspendida.
- **Documentación:**
  - T047 dice "las etapas de la obra"; el endpoint devuelve las que tienen fotos publicadas.
  - La última fila del historial de la spec está fuera de orden cronológico.

## Ejecución de tests
```
B  npx vitest run                                    → 56 archivos, 508/508
B  npm run typecheck · npx prettier --check src test → limpios
B  npm run lint                                      → 0 errores; 1 warning previo (validacion.e2e-spec.ts:198)
B  npx vitest run --config ./vitest.config.e2e.ts test/e2e/tareas- test/e2e/cronograma- test/e2e/openapi \
     test/e2e/obra-cancelacion test/e2e/obra-liquidacion test/e2e/ejecutado-pagado \
     test/e2e/obras-consultas test/e2e/cobros-visibilidad
                                                     → 22 archivos, 133/134 (277 s); falla por timeout
                                                       tareas-bloqueo-reasignacion:213 (O1)
B  tareas-bloqueo-reasignacion solo, 3 veces         → 8/8, 7/8 y 7/8 (timeout en 5002 ms); con
                                                       --testTimeout=30000 pasa en 4965 ms
W  npx vitest run                                    → 21 archivos, 173/173
W  npx tsc --noEmit · npx eslint                     → limpios
Playwright: no se ejecutó en esta verificación; en la implementación de T046–T049 pasó 48/48 por lotes.
```

## Cierre (T050, T051 y T039, 16/12)
- **O1:** T050 separó el e2e de CA-9.2 en tres casos de alrededor de 1 s cada uno. En la suite completa con tiempos, el test más lento tarda 3,1 s (`transferir-arquitecta`), y ningún otro pasa de 3 s.
- **O2:** T051 agregó un e2e de la galería con dos etapas reales: el filtro deja solo la elegida y las etapas salen en el orden de la obra. También agregó un unit de la lógica de páginas de la web (`W/lib/galeria.ts`, `W/tests/unit/galeria.test.ts`). La web no tiene tests de componentes.
- **O3:** los e2e afirman los valores exactos del ejecutado (75 % del encargo y 90 % de la obra cancelada), al centavo y con redondeo mitad hacia arriba, como `decimal.ts`.
- **O5:** si falla la carga de etapas, la galería avisa y muestra todas las fotos.
- **O4:** T052 agrega un Playwright que corta la subida (PATCH bloqueado), recarga y vuelve a elegir el mismo archivo. Se crean 2 subidas en vez de 3, porque la de la foto cortada se retoma. Con el retomar desactivado, el test falla (3).
- **Sigue abierta, sin bloquear:** O6 (decisión de N-027 sobre entregar con la obra suspendida).

```
B  npx vitest run                         → 56 archivos, 508/508
B  npx vitest run --config ./vitest.config.e2e.ts --reporter=verbose
                                          → 91 archivos, 910/910; el test más lento, 3,1 s
B  typecheck · prettier                   → limpios; lint: 0 errores, 1 warning previo
W  npx vitest run                         → 22 archivos, 175/175
W  lint · tsc · build                     → limpios; build compilado
W  Playwright, los 13 archivos por lotes  → 70/70
```
