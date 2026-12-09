# Verificación 003: Catálogo y presupuestos

- **Fecha:** 2026-12-08 (segunda re-verificación, tras las fases 6 y 7: T040–T050)
- **Código revisado:** backend `7fa095c`, web `dbcae8f`, SDD `c899556` (rama `003-catalogo-presupuestos`)
- **Resultado global:** ✅ Cumple. De 62 criterios, 61 se cumplen (algunos con una parte diferida en D-026 y anotada en la spec) y 1 está diferido entero (CA-7.3). Ninguno parcial ni incumplido. Historial: 49/62 → 58/62 → 61/62 + 1 diferido.

Abreviaturas: "e2e/x" = `backend/test/e2e/x.e2e-spec.ts`; "PW" = `web/tests/presupuestos.spec.ts`; "PW-obra" = `web/tests/presupuestos-obra.spec.ts`. Las rutas `src/` y `test/` son del backend; `W/` es la web.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 a CA-1.4 | ✅ | e2e/catalogo:61,159,175,193,208 |
| CA-2.1 a CA-2.4 | ✅ | e2e/aumentos:56,89,128,172,184,231 |
| CA-3.1 | ✅ | `plantillas.service.ts:243-286`; e2e/plantillas-clausulas:247; aviso de lo omitido en PW-obra:110 |
| CA-3.2 | ✅ | e2e/plantillas-clausulas:184,280 |
| CA-4.1 a CA-4.3 | ✅ | `src/modules/presupuestos/dominio/variables.spec.ts`; e2e/plantillas-clausulas:34,57,140,171; e2e/semilla:161 |
| CA-5.1 | ✅ | e2e/presupuesto-crear:30,136,160,172 |
| CA-5.2 | ✅ (parte diferida a 004/005, D-026) | Vinculación con `obraId` y `esAdicional`: e2e/presupuesto-crear:230-232; diferimiento en `.sdd/base/decisiones.md:32` y spec.md:108 |
| CA-5.3 | ✅ (vigencia configurable diferida a la 020) | e2e/presupuesto-crear:30 |
| CA-5.4 | ✅ | e2e/presupuesto-crear:120; e2e/modelo-presupuestos:110,290 |
| CA-6.1 | ✅ | e2e/presupuesto-items:27; filtro por rubro en PW-obra:86-91; `W/components/presupuestos/buscador-items.tsx:23,36,56` |
| CA-6.2 a CA-6.5 | ✅ | PW-obra:61 |
| CA-7.1 | ✅ (plano diferido a la 014) | e2e/presupuesto-items:286,314 |
| CA-7.2 | ✅ | `calculadora.spec.ts:261` |
| CA-7.3 | Diferido | Proveedor a la 014 (D-026, spec.md:126) |
| CA-8.1, 8.2, 8.4, 8.5 | ✅ | `calculadora.spec.ts:141,198`; e2e/presupuesto-items:340 |
| CA-8.3 | ✅ (parámetro diferido a la 020) | e2e/presupuesto-iva:36,49,64 |
| CA-9.1 | ✅ | e2e/presupuestos-visibilidad:50 |
| CA-9.2 | ✅ | `src/modules/permisos/matriz-base.ts:278-296` (costos, catálogo y `plan-cuotas` EDITAR fijos para la Arquitecta); `permisos.service.ts:105`; `test/visibilidad/presupuestos.spec.ts:65,82-90`; e2e/permisos:106,111; e2e/plan-cuotas:240-267. Revisadas todas las rutas de presupuestos, catálogo y público: no queda otra vía a la vista de la Arquitecta |
| CA-10.1 a CA-10.3 | ✅ | e2e/plan-cuotas:44,84,104,128,137,147 |
| CA-10.4 | ✅ | `aceptacion.service.ts:86-93`; e2e/presupuesto-aceptar:329; confirmar exige `plan-cuotas` EDITAR (`plan.controller.ts:35`), solo de la Arquitecta |
| CA-11.1 | ✅ | e2e/presupuesto-crear:136; duplicar para otro cliente en PW-obra:180-192 |
| CA-11.2 | ✅ | e2e/presupuesto-cambios:189,243; PW-obra:135 |
| CA-12.1 | ✅ | `envio/documento.service.ts:47-63,83`; `oscura.spec.ts`; `test/pdf/presupuesto.e2e-spec.ts:157` |
| CA-12.2, CA-12.3 | ✅ | e2e/presupuesto-envio:46,86,92,157,170; e2e/presupuesto-items:354,382 |
| CA-12.4 | ✅ (subcarpeta con la 017) | e2e/presupuesto-envio |
| CA-13.1, CA-13.2 | ✅ | e2e/presupuesto-envio:182-299 |
| CA-14.1 a CA-14.4 | ✅ | e2e/presupuestos-visibilidad:64,78,88,124,157; PDF e2e; PW (Pixel 7) |
| CA-15.1, CA-15.2 | ✅ | e2e/presupuesto-aceptar:45,75,259,360; PW:73,87 |
| CA-15.3 | ✅ (subcarpeta diferida) | e2e/presupuesto-aceptar:85 |
| CA-15.4 | ✅ | e2e/presupuesto-aceptar:116,143; PW:108 |
| CA-15.5 | ✅ (sumar tareas a la obra diferido a 004/005, D-026) | e2e/presupuesto-aceptar:240-254; spec.md:192 |
| CA-16.1 a CA-16.4 | ✅ | e2e/presupuesto-cambios:29,67,86,130-150,152-182,184; PW-obra:124,149 |
| CA-17.1, CA-17.2 | ✅ | e2e/presupuesto-vigencia:45-164; PW-obra:156 |
| CA-18.1 | ✅ | e2e/presupuesto-vigencia:175-228; PW-obra:169 |
| CA-19.1, CA-19.2 | ✅ | `publico.controller.ts:79-103`; e2e/presupuesto-vigencia:309,366; PW:117 |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Token de 128 bits, sin ids internos | ✅ | `randomBytes(16)` + SHA-256; límite propio `src/infraestructura/limite.module.ts:15,52-55`; e2e/presupuesto-limite |
| PDF < 5 s p95 | ✅ (medición manual) | `bench:pdf` p95 618 ms (4 simultáneos), 2311 ms (16). Falta medirlo en el VPS |
| Montos en decimal exacto | ✅ | `Decimal(14,2)`; e2e/modelo-presupuestos:144 |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I. El flujo arranca con el pago | ✅ | Aceptar no crea la obra; la seña espera la confirmación del plan |
| II. Visibilidad en el backend | ✅ | Costos, catálogo y edición del plan fijos para la Arquitecta en el código |
| III. La arquitecta aprueba | ✅ | Solo ella confirma el plan (e2e/plan-cuotas:240) |
| IV. Trazabilidad | ✅ | `.sdd/base/estados.md:47-67` coincide con `envio.service.ts:92-97`, `publico.service.ts:60-66`, `vigencia.service.ts:119-123,187` |
| V. API primero | ✅ | `@Devuelve`/`@Errores` en todos los endpoints; OpenAPI exportado |
| VI. Mobile-first | ✅ | Playwright como Pixel 7; controles de 44 px |
| VII. Contexto argentino | ✅ | Pesos, IVA 21 %, formato es-AR |
| VIII. Configurable | Parcial aceptado | Plan §3 y D-026 (parámetros con la 020) |
| IX. Almacenamiento intercambiable | ✅ | `AlmacenamientoPort` (PDF y firma) |
| X. Simple, con identidad | ✅ | Sin cambios |
| XI. Calidad | ✅ | Unit, e2e y Playwright de cada RF |

## Tareas pendientes / desviaciones
- **Tareas:** 50/50 marcadas (T001–T050). Sin código fuera de alcance.
- **Hallazgos:** H1, H2, H4, H5, H6, H8, H10, H12, H13, H14, H16, H17, H18, H19 y H21 resueltos. H3, H7, H9, H11 y H15 diferidos en D-026. H20 resuelto salvo lo que queda en H22.
- **H22 (trivial).** El título de PW-obra:61 cita «(RF-6, RF-7)»; corresponde solo RF-6 (RF-7 son las partidas de encargo).
- **H23 (baja, documentación).** El texto de T041 (`tasks.md:57`) dice que no se acepta una versión con otra más nueva en Borrador; el código y `estados.md:64` permiten aceptarla y rechazan el envío de la nueva (e2e/presupuesto-cambios:131-150).
- **H24 (trivial, documentación).** El historial de cambios de spec.md no registra las anotaciones de CA-5.2 y CA-15.5 (commit `29acb59`).
- **Pendientes operativos:** imagen de referencia del PDF en Linux; `bench:pdf` en el VPS.
- La vista previa de la web sigue sin el ajuste anti cuotas negativas del backend (plan §8, riesgo bajo, aceptado).

## Ejecución de tests
```
backend  npx vitest run                                   26 archivos, 264/264 ✓
backend  npx vitest run --config ./vitest.config.e2e.ts   51 archivos, 643/643 ✓ (195 s)
         (una corrida anterior tuvo 3 fallos intermitentes en clientes-ficha, spec 002; pasa solo y en la siguiente)
web      npx vitest run                                   15 archivos, 121/121 ✓
web      lint, typecheck, build                           ✓
web      Playwright                                       presupuestos-obra 10/10, presupuestos 9/9, resto ✓
                                                          (no re-ejecutado en la verificación: cambia credenciales)
backend  npm run bench:pdf                                p95 618 ms (corrida anterior)
```
