# Verificación 006: Cronograma (Gantt)

- **Fecha:** 2026-12-09
- **Rama:** `006-cronograma-gantt` (SDD, backend y web)
- **Resultado global (tras T041–T044):** ✅ Cumple. Los criterios restantes en ⚠️/⏸ dependen de la 007 o la 009 por decisión (N-026).
- **Resultado de la primera pasada:** ⚠️ Cumple parcialmente. Ningún criterio «no cumple». Dos defectos de severidad media (H1 y H2, confirmados en el código) y dos huecos de alcance (H3, H4) deciden el cierre. Los diferidos a la 007 están decididos en plan §11 (S3, S8) y N-024.

B = `sdp-imnovarq-backend`, W = `sdp-imnovarq-web`, `cron` = `B/src/modules/cronograma`, e2e = `B/test/e2e`.

## Criterios de aceptación

Recuento: ✅ 30 · ⚠️ 5 · ⏸ 3 (diferidos por decisión) · ❌ 0.

| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `cron/generacion/reglas.ts:62-132`, `generacion.service.ts:36-145`; `reglas.spec.ts:33-59`, e2e `cronograma-generacion:31-65` |
| CA-1.2 | ✅ | `reglas.ts:52-60`; `reglas.spec.ts:61-90`, e2e generación `:67-94` |
| CA-1.3 | ✅ | `motor/calendario.ts:85-109`, `programar.ts:194-212`, W `panel.tsx:105-118`; `programar.spec.ts:39-64`, e2e cambios `:82-106` |
| CA-1.4 | ✅ | `reglas.ts:85-130`; el orden se cambia por dependencias (W `panel.tsx:196-209`); `reglas.spec.ts:92-129` |
| CA-1.5 | ✅ | `cambios/esquemas.ts:10,27`; `calendario.spec.ts:95-121` |
| CA-1.6 | ✅ | `calendario.ts:85-89`; `calendario.spec.ts:96-112`, `programar.spec.ts:47-73` |
| CA-1.7 | ✅ | `calendario.ts:96-109`, ficha `ficha.service.ts:191-217`; e2e calendario `:115-160` |
| CA-1.8 | ✅ | `puertos/implementaciones.ts:28-36`, `vistas/gantt.ts:18-22`; e2e generación `:111-128` |
| CA-2.1 | ✅ | `calendario.ts:76-79`, feriados precargados en la migración, `feriados.service.ts:58-168`, W `app/sistema/feriados/feriados.tsx`; e2e calendario `:40-113` |
| CA-2.2 | ✅ | `calendario.ts:29-36`; `calendario.spec.ts:38-43` |
| CA-2.3 | ✅ | `calendario.ts:63-83`, `cambios/estado.ts:95-106`, W `ficha.tsx` (horarios de ruido); e2e calendario `:115-160` |
| CA-2.4 | ✅ | `calendario.ts:80`, `programar.ts:237-268`; `programar.spec.ts:249-258` |
| CA-3.1 | ⚠️ | Backend `cambios.service.ts:464-492` probado (e2e cambios `:26-51`, `:128-155`). El gesto de arrastrar el punto (W `gantt.tsx:73-78`) no tiene test: Playwright crea la dependencia por el panel (H5) |
| CA-3.2 | ✅ | `programar.ts:173-212`; `programar.spec.ts:101-146`, W `tests/cronograma.spec.ts:147-158` (cascada) |
| CA-3.3 | ✅ | `programar.ts:96-137`; `programar.spec.ts:148-167`, e2e cambios `:128-143` |
| CA-4.1 | ✅ | `programar.ts:183-191`, puerto 009 en `estado.ts:81`; e2e calendario `:162-182` |
| CA-4.2 | ⚠️ | El motor respeta la entrega y persistir avisa (`cambios.service.ts:293-329`), pero nada recalcula cuando una entrega se atrasa: depende de la 009 (H6) |
| CA-5.1 | ✅ | `programar.ts:237-268`; e2e `cronograma-contratistas:28-57` |
| CA-5.2 | ✅ | `programar.ts:253-256`; e2e contratistas `:59-84` |
| CA-5.3 | ✅ | `cambios.service.ts:132-136,200-224`, W `cronograma.tsx`; e2e contratistas `:28-57,86-107`. Obs.: conflictos de recálculos externos sin nombres (H9) |
| CA-6.1 | ✅ | W `gantt.tsx:144-177,221,229`, `vistas/gantt.ts:83-114`; W `tests/cronograma.spec.ts:120-145` |
| CA-6.2 | ⚠️ | Simulación probada (e2e cambios `:53-65`), y mover con teclado en Playwright. Arrastrar y estirar con puntero sin test (plan §7 pedía `page.mouse`; H5) |
| CA-6.3 | ✅ | `motor/ruta-critica.ts:14-31`, W `gantt.tsx`; `ruta-critica.spec.ts:23-51` |
| CA-6.4 | ⚠️ | El desvío compara el plan vigente con la línea base (`vistas/gantt.ts:69-70,149-157`), no lo real; `fechasReales` de la 007 no se consume y no hay decisión escrita (H3) |
| CA-6.5 | ✅ | `perfiles.service.ts:112-161`, W `cronograma/semana/semana.tsx`; e2e visibilidad `:127-153` |
| CA-7.1 | ✅ | `linea-base.service.ts:47-78`; e2e línea base `:63-119` |
| CA-7.2 | ✅ (riesgo H2) | `linea-base.service.ts:87-123,180-210`; e2e línea base `:121-204` |
| CA-7.3 | ✅ | `perfiles.service.ts:103-107`, W `components/obras/linea-de-tiempo.tsx`; e2e visibilidad `:66-99` |
| CA-8.1 | ✅ | `reglas.ts:85-95`; `reglas.spec.ts:101-117` |
| CA-8.2 | ✅ | `cambios.service.ts:493-535`, W `panel.tsx` (etapas); e2e cambios `:196-219` |
| CA-8.3 | ✅ / ⏸ % de avance | `perfiles.service.ts:37-109`, W `linea-de-tiempo.tsx`; e2e visibilidad `:66-113`, W Playwright `:160-166`. El % depende de la 007 (S8) |
| CA-9.1 | ⚠️ | Backend acepta hito en tarea o etapa (`hitos/marcar.ts:182-269`; e2e hitos `:58-112`); la web solo deja marcarlo en tareas (H4) |
| CA-9.2 | ✅ | `hitos.service.ts:58-108`, `cobros/disparadores/disparadores.service.ts:147-160`, W `lineas-base.tsx`; e2e hitos `:114-172` |
| CA-9.3 | ✅ | `hitos.service.ts:114-163`, W `components/obras/hitos-cobro.tsx`; e2e hitos `:183-207` |
| CA-10.1 | ⏸ detalle | Sin aceptación (007) solo obra y fecha (S3); con la aceptación simulada cumple. `perfiles.service.ts:167-231`, W `mi-agenda.tsx`; e2e visibilidad `:155-215`, Playwright `:168-180` |
| CA-11.1 | ⏸ | Inactivo con el puerto 007 nulo (S8, N-024); `alertas.service.ts:162-230`; e2e alertas `:138-169` con el puerto simulado |
| CA-11.2 | ✅ | `alertas.service.ts:95-156`; e2e alertas `:64-87` |
| CA-11.3 | ✅ | `cambios.service.ts:292-329`, `alertas.service.ts:233-300`; e2e alertas `:89-136`. Obs.: el contratista reemplazado no recibe aviso (H13) |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Visibilidad en el backend | ✅ | `@Requiere` + perfil en servicio (`perfiles.service.ts:39,46,113,168`, `hitos.service.ts:116`); e2e `cronograma-visibilidad` (claves prohibidas `:95`), 403 en e2e cambios `:221-243` |
| Auditoría | ⚠️ | Feriados y aprobación de hitos auditados; líneas base y generación manual no, aunque el plan §3-IV lo promete (H7) |
| Montos exactos | ✅ | Montos como texto (`hitos.service.ts:150`), horas en Decimal (`programar.ts:194`) |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I. El flujo arranca con el pago | ✅ | Genera con `obra.creada` |
| II. Visibilidad | ✅ | Ver RNF |
| III. La arquitecta aprueba | ✅ | Solo Arquitecta edita y aprueba hitos |
| IV. Trazabilidad | ⚠️ | H1 (se puede perder un hito aprobado), H7 (auditoría), H16 (Hito sin entrada en `estados.md`) |
| V. API primero | ✅ | OpenAPI (T029); la web simula en la API |
| VI. Mobile-first, ids del cliente | ✅ | uuid del cliente en crear, crearEtapa y marcarHito; agenda y portal en columna angosta |
| VII. Contexto argentino | ✅ obs. | Fecha de inicio por defecto toma el día UTC de creación (H11) |
| VIII. Configurable | Excepción | Plan §10 (turnos fijos). Chequeos de perfil fijos en servicios (H14) |
| IX. Almacenamiento | N/A | |
| X. Simple e identidad | ⚠️ | `rounded-full` en W `gantt.tsx` y `linea-de-tiempo.tsx` (H8); tiradores del Gantt < 44 px, con alternativa por panel y teclado |
| XI. Calidad | ✅ obs. | Faltan los unit de alertas y `tramosSuspendidos` del plan §7 (H18); títulos de e2e con CA equivocado (H17) |

## Tareas pendientes / desviaciones

**Media**
- **H1 — Eliminar una tarea borra su hito aprobado.** `cambios.service.ts:439-442` borra la tarea y `Hito.tarea` tiene `onDelete: Cascade` (`schema.prisma:1417`); la cuota pierde su hito. Propuesta: rechazar `eliminar` si la tarea tiene un hito aprobado o una cuota vinculada; e2e en `cronograma-hitos`.
- **H2 — Doble corrimiento al reanudar.** Con la obra suspendida se puede editar y recalcular (el tramo bloqueado llega hasta hoy); al reanudar, `correrPendientes` (`linea-base.service.ts:197-209`) suma N días hábiles sobre el `inicio` ya corrido. Propuesta: correr desde el inicio de la línea base vigente; e2e del caso suspender → editar → reanudar.
- **H3 — CA-6.4 compara contra el plan, no contra lo real.** Registrar el diferimiento a la 007 (N-026 y nota en spec/plan S8).
- **H4 — CA-9.1: hito de etapa sin UI.** Agregar nombre de hito y cuota al editor de etapa (`marcarHito` con `etapaId`, `quitarHito`).

**Baja**
- H5 — Playwright con `page.mouse` para arrastrar, estirar y crear dependencia (CA-3.1, CA-6.2).
- H6 — CA-4.2 sin disparador por entrega atrasada: anotarlo como dependiente de la 009.
- H7 — Auditar `LINEA_BASE_CREADA` y `CRONOGRAMA_GENERADO`, o corregir el plan.
- H8 — Quitar `rounded-full` (constitución X).
- H9 — `GET /cronograma` debería detallar los conflictos guardados con nombres.
- H10 — Puerto `DISPONIBILIDAD_CONTRATISTA` (010) declarado sin uso: consultarlo o anotarlo.
- H11 — `primerDia` con la fecha de Argentina, no UTC.
- H12 — Aviso a Sistema por feriados del año siguiente (plan §9) sin implementar.
- H13 — Avisar también al contratista reemplazado (CA-11.3).
- H14 — Documentar los chequeos de perfil fijos como restricción no editable en `permisos.md`.
- H15 — Correos al contratista previsto muestran título de tarea y turno, más que S3.
- H16 — Máquina de estados de Hito en `.sdd/base/estados.md`.
- H17 — e2e «obra.creada y obra.iniciada» no inicia la obra; títulos con CA equivocado.
- H18 — Unit de alertas y de `tramosSuspendidos`.
- H19 — Texto de ayuda cuando las franjas de ruido quedan vacías (= nunca).

## Ejecución de tests
```
backend  npx vitest run                                  439/439 (48 archivos)
backend  npx vitest run --config ./vitest.config.e2e.ts  848/848 (83 archivos)
backend  npm run lint · prettier --check · tsc --noEmit   ok (1 warning preexistente en test/e2e/validacion.e2e-spec.ts)
backend  npx vitest run src/modules/cronograma           52/52 (repetido en la verificación)
web      npm test                                        158/158 (18 archivos)
web      npm run lint · typecheck · build                 ok
web      npx playwright test (archivo por archivo)        60/60 en 12 archivos; cronograma.spec.ts 5/5
```


## Correcciones posteriores (T041–T044, 09/12/2026)
| Hallazgo | Corrección | Evidencia |
|----------|------------|-----------|
| H1 | Eliminar una tarea con hito aprobado responde HITO_YA_APROBADO | B `40c6c86`; e2e `cronograma-hitos` (CA-9.2) |
| H2 | Con la obra suspendida el cronograma se congela (no se edita ni recalcula); al reanudar se corre una sola vez. La web lo muestra de solo lectura | B `40c6c86`, W `0daaab5`; e2e `cronograma-cambios` (409 «congelado»), `cronograma-linea-base` (CA-7.2) |
| H3, H6 | Diferidos a la 007 y la 009 | N-026 |
| H4 | Hito y cuota en el editor de etapa → CA-9.1 ✅ | W `525b1c5`; Playwright «la etapa lleva su hito» |
| H5 | Playwright con `page.mouse`: mover, estirar y enlazar → CA-3.1 y CA-6.2 ✅ | W `05fec3b` |
| H7 | Auditoría `LINEA_BASE_CREADA` y `CRONOGRAMA_GENERADO` → RNF auditoría ✅ | B `ef9ac44`; e2e línea base y generación |
| H8 | Rombos sin radio | W `5d9f9d1` |
| H11 | Inicio previsto con el día de Argentina | B `ef9ac44` |
| H17 | `obra.iniciada` sin descartes en el e2e de CA-7.1; títulos corregidos | B `ef9ac44` |

Suite final: backend unit 439/439, e2e 848/848 (83 archivos), lint/prettier/tsc ok; web 158/158, lint/typecheck/build ok; Playwright 63/63 en 12 archivos (cronograma 8/8).
