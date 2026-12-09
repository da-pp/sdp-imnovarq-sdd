# Verificación 003: Catálogo y presupuestos

- **Fecha:** 2026-12-08 (re-verificación tras la Fase 6, T040–T048)
- **Código revisado:** backend `9fd3d69`, web `07d86dd`, SDD `73e88c8` (rama `003-catalogo-presupuestos`)
- **Resultado global:** ⚠️ Cumple parcialmente. De 62 criterios, 58 se cumplen (algunos con una parte diferida por D-026), 3 en parte (CA-5.2, CA-9.2, CA-15.5) y 1 diferido (CA-7.3). Ninguno incumplido. Antes: 49/62. Lo que impide «Cumple»: H17 (vía de costo y margen por `plan-cuotas`) y H11 (sin diferimiento escrito).

Abreviaturas: "e2e/x" = `backend/test/e2e/x.e2e-spec.ts`; "PW" = `web/tests/presupuestos.spec.ts`; "PW-obra" = `web/tests/presupuestos-obra.spec.ts`. Las rutas `src/`, `prisma/` y `test/` son del backend; `W/` es la web.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 a CA-1.4 | ✅ | Sin cambios desde la verificación anterior; e2e/catalogo:61,159,175,193,208 |
| CA-2.1 a CA-2.4 | ✅ | e2e/aumentos:56,89,128,172,184,231 |
| CA-3.1 | ✅ (H16 resuelto) | `plantillas.service.ts:243-286`; e2e/plantillas-clausulas:247; aviso en `W/lib/presupuestos.ts` (`omitidoEnPlantilla`) y `W/app/(estudio)/presupuestos/[id]/seguimiento.tsx:281,305`; Vitest `W/tests/unit/presupuestos.test.ts`; PW-obra:99 |
| CA-3.2 | ✅ | e2e/plantillas-clausulas:184,280 |
| CA-4.1 | ✅ | Unit nuevo `src/modules/presupuestos/dominio/variables.spec.ts` (7 casos); e2e/plantillas-clausulas:34,57 |
| CA-4.2, CA-4.3 | ✅ | e2e/semilla:161; e2e/plantillas-clausulas:140,171 |
| CA-5.1 | ✅ | e2e/presupuesto-crear:30,136,160,172; PW:29 |
| CA-5.2 | ⚠️ H11 | `obraId` sin validar (`src/modules/presupuestos/esquemas.ts:28`, `presupuestos.service.ts:170`); no se crea desde incidencia ni pedido de adicional. No está en D-026 |
| CA-5.3 | ✅ (vigencia configurable diferida, D-026) | e2e/presupuesto-crear:30 |
| CA-5.4 | ✅ | e2e/presupuesto-crear:120; e2e/modelo-presupuestos:110,290 |
| CA-6.1 | ✅ (H10 resuelto) | Filtro por rubro en `W/components/presupuestos/buscador-items.tsx` y `ambientes.tsx:268`; backend e2e/presupuesto-items:27. Sin test web del selector (H19) |
| CA-6.2 a CA-6.5 | ✅ | Sin cambios; ahora también PW-obra:57 (ítem del catálogo y libre) |
| CA-7.1 | ✅ (plano diferido a la 014, D-026) | e2e/presupuesto-items:286,314 |
| CA-7.2 | ✅ | `calculadora.spec.ts:261` |
| CA-7.3 | Diferido | Proveedor a la 014 (D-026, spec:126) |
| CA-8.1, CA-8.2, CA-8.4, CA-8.5 | ✅ | `calculadora.spec.ts:141,198`; e2e/presupuesto-items:340 |
| CA-8.3 | ✅ (parámetro diferido a la 020) | e2e nuevo `test/e2e/presupuesto-iva.e2e-spec.ts:36,49,64` |
| CA-9.1 | ✅ | e2e/presupuestos-visibilidad:50 |
| CA-9.2 | ⚠️ H17 | H1 resuelto: `matriz-base.ts:278-286` bloquea `presupuesto-costos` y `catalogo-trabajos-plantillas`; `permisos.service.ts:105`; `test/visibilidad/presupuestos.spec.ts:65`, e2e/permisos:106. Queda la vía de `plan-cuotas` (H17) |
| CA-10.1 a CA-10.3 | ✅ | e2e/plan-cuotas:44,84,104,128,137,147 |
| CA-10.4 | ✅ (H5 resuelto) | `aceptacion.service.ts:86-93,152`; `W/app/p/[token]/vista.tsx` (`Despues`); e2e/presupuesto-aceptar:329; PW:99 |
| CA-11.1 | ✅ (H10 resuelto) | `seguimiento.tsx:213-237`; e2e/presupuesto-crear:136. PW-obra:171 duplica solo para el mismo cliente (H19) |
| CA-11.2 | ✅ | e2e/presupuesto-cambios:189,243; PW-obra:124 |
| CA-12.1 | ✅ (H4 resuelto) | `envio/documento.service.ts:47-63,83`; `workers/pdf/plantillas/oscura.ts:73,322-326`; `oscura.spec.ts`; `test/pdf/presupuesto.e2e-spec.ts:157` |
| CA-12.2, CA-12.3 | ✅ | e2e/presupuesto-envio:46,86,92,157,170; e2e/presupuesto-items:354,382 |
| CA-12.4 | ✅ (subcarpeta con la 017, D-026) | e2e/presupuesto-envio |
| CA-13.1, CA-13.2 | ✅ | e2e/presupuesto-envio:182-299 |
| CA-14.1 a CA-14.4 | ✅ | e2e/presupuestos-visibilidad:64,78,88,124,157; `test/pdf/presupuesto.e2e-spec.ts`; PW (Pixel 7) |
| CA-15.1, CA-15.2 | ✅ | e2e/presupuesto-aceptar:45,75,259,360; PW:73,87 |
| CA-15.3 | ✅ (subcarpeta diferida) | e2e/presupuesto-aceptar:85 |
| CA-15.4 | ✅ | e2e/presupuesto-aceptar:116,143; PW:108 |
| CA-15.5 | ⚠️ H11 | Sin cuenta y evento con `esAdicional` (e2e/presupuesto-aceptar:235); sumar tareas a la obra depende de 004/005, sin diferimiento escrito |
| CA-16.1 a CA-16.4 | ✅ | e2e/presupuesto-cambios:29,67,86,130,162; PW-obra:113,138 |
| CA-17.1, CA-17.2 | ✅ | e2e/presupuesto-vigencia:45-164; PW-obra:145 |
| CA-18.1 | ✅ | e2e/presupuesto-vigencia:175-228; PW-obra:158 |
| CA-19.1 | ✅ (H6 resuelto) | `publico.controller.ts:79-103`; `publico.service.ts:117`; `vista.tsx` (`despues`); e2e/presupuesto-vigencia:366; PW:117 |
| CA-19.2 | ✅ | e2e/presupuesto-vigencia:309 |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Token de 128 bits sin ids expuestos | ✅ (H13 resuelto) | `randomBytes(16)` + SHA-256; límite propio `src/infraestructura/limite.module.ts:15,52-55` (`THROTTLE_LIMITE_LINK`, 60/min); e2e nuevo `test/e2e/presupuesto-limite.e2e-spec.ts` |
| PDF < 5 s p95 | ✅ (medición manual) | `bench:pdf` p95 618 ms (4 simultáneos). No re-medido tras embeber la firma; costo esperado menor |
| Montos en decimal exacto | ✅ | `Decimal(14,2)`; e2e/modelo-presupuestos:144 |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I. El flujo arranca con el pago | ✅ | Aceptar no crea la obra; la seña espera la confirmación del plan |
| II. Visibilidad en el backend | ⚠️ H17 | Costos y catálogo con bloqueo fijo; queda `plan-cuotas` |
| III. La arquitecta aprueba | ⚠️ H17 | Con `plan-cuotas` EDITAR editable, otro perfil podría confirmar el plan |
| IV. Trazabilidad | ✅ (H8 resuelto) | `.sdd/base/estados.md:47-70`; error de redacción (H18) |
| V. API primero | ✅ | `@Devuelve`/`@Errores` en el endpoint nuevo; OpenAPI reexportado |
| VI. Mobile-first | ✅ | Sin cambios |
| VII. Contexto argentino | ✅ | Sin cambios |
| VIII. Configurable | Parcial aceptado | Plan §3 y D-026 |
| IX. Almacenamiento intercambiable | ✅ | La firma se lee por `AlmacenamientoPort` |
| X. Simple, con identidad | ✅ | Controles de 44 px en la vista pública nueva |
| XI. Calidad | ✅ (H14 resuelto) | Huecos menores en la web (H19) |

## Tareas pendientes / desviaciones

**Estado de los hallazgos anteriores:** H2, H4, H5, H6, H8, H10, H12, H13, H14 y H16 resueltos. H1 resuelto en parte (queda H17). H3, H7, H9 y H15 diferidos (D-026). **H11 sigue abierto** y no está en D-026.

**Hallazgos nuevos:**
- **H17 (media-alta).** `PUT /presupuestos/:id/cuotas` y `POST /presupuestos/:id/confirmar-plan` exigen `plan-cuotas` EDITAR (`plan/plan.controller.ts:19,35`) y devuelven la vista de la Arquitecta con costos y margen (`plan/plan.service.ts:77,156`). `plan-cuotas` (`matriz-base.ts:98-101`) no está en `BLOQUEOS`: si Sis le da EDITAR a Administración, ese perfil ve costos y márgenes (CA-9.2, Constitución II) y puede confirmar el plan (CA-10.4, Constitución III). Sin test.
- **H18 (baja, documentación).** `.sdd/base/estados.md:66` invierte la condición: el código rechaza el envío cuando la aceptación de la anterior es *posterior* a la creación de la nueva (`envio.service.ts:92-96`). La línea 64 solo vale con la versión nueva ya enviada: con la nueva en Borrador, la anterior se sigue aceptando (`publico.service.ts:60-66`).
- **H19 (baja).** Sin test web de «Duplicar para otro cliente» ni del selector de rubro del buscador.
- **H20 (trivial).** Referencias en títulos de PW-obra: :113 cita CA-15.3 (corresponde CA-16.1/16.2); :57 cita RF-3/RF-8 (corresponde RF-6).
- **H21 (observación).** Con una v2 en Borrador, la v1 sigue abierta pero no salen el recordatorio al cliente (`vigencia.service.ts:119-123`) ni el aviso de vencimiento (`:187`): `siguiente` cuenta aunque sea un borrador.
- Sin cambios: la vista previa de la web no replica el ajuste anti cuotas negativas del backend (plan §8).

## Ejecución de tests
```
backend  npx vitest run                                   26 archivos, 263/263 ✓
backend  npx vitest run --config ./vitest.config.e2e.ts   51 archivos, 642/642 ✓ (191 s)
web      npx vitest run                                   15 archivos, 121/121 ✓
web      lint, typecheck, build                           ✓
web      Playwright                                       presupuestos-obra 9/9, presupuestos 9/9, resto ✓
                                                          (no re-ejecutado en la verificación: cambia credenciales)
backend  npm run bench:pdf                                p95 618 ms (corrida anterior)
```
