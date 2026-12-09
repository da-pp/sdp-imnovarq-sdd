# Verificación 003: Catálogo y presupuestos

- **Fecha:** 2026-12-08
- **Código revisado:** backend `59cf2fc`, web `6640d65`, SDD `c59552f` (rama `003-catalogo-presupuestos`)
- **Resultado global:** ⚠️ Cumple parcialmente. De 62 criterios, 49 se cumplen, 12 en parte y 1 no se cumple (CA-7.3). Los casos felices están cubiertos y en verde. Quedan dos defectos (R1, posible fuga de costo y margen si se cambia la matriz de permisos; R2, posible doble aceptación entre versiones) y requisitos sin implementar ni diferidos por escrito.

Abreviaturas: "e2e/x" = `backend/test/e2e/x.e2e-spec.ts`; "PW" = `web/tests/presupuestos.spec.ts`. Las rutas `src/` y `prisma/` son del backend; `W/` es la web.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `prisma/schema.prisma:586-597`, `catalogo/esquemas.ts`; e2e/catalogo:61 |
| CA-1.2 | ✅ | `schema.prisma:570-575`, seed; e2e/catalogo:27,35, e2e/semilla:144 |
| CA-1.3 | ✅ | `presupuestos/dominio/calculadora.ts:330-337`, `catalogo.service.ts:49`; e2e/catalogo:61,159; `W/tests/unit/presupuestos.test.ts:135` |
| CA-1.4 | ✅ | Sin DELETE (`catalogo.controller.ts:125-141`), FK Restrict (`schema.prisma:743`); e2e/catalogo:175,193,208, e2e/modelo-presupuestos:199 |
| CA-2.1 | ✅ | `aumentos.service.ts:67-83`; e2e/aumentos:89 |
| CA-2.2 | ✅ | `aumentos.service.ts:58-64`; e2e/aumentos:56 |
| CA-2.3 | ✅ | `aumentos.service.ts:84-105`; e2e/aumentos:89,231 |
| CA-2.4 | ✅ | `aumentos.service.ts:106-153`; e2e/aumentos:128,172,184. Pantalla `W/app/(estudio)/catalogo/aumento/aumento.tsx` sin test de front |
| CA-3.1 | ✅ (H16) | `plantillas.service.ts:243-286`; e2e/plantillas-clausulas:247 |
| CA-3.2 | ✅ | `plantillas.service.ts:293-345`; e2e/plantillas-clausulas:184,280 |
| CA-4.1 | ✅ | `plantillas.service.ts:39`; e2e/plantillas-clausulas:34,57. Falta el unit de `dominio/variables.ts` (plan §7, H14) |
| CA-4.2 | ✅ | `prisma/seed.ts`; e2e/semilla:161 |
| CA-4.3 | ✅ | `presupuestos/clausulas.service.ts`; e2e/plantillas-clausulas:140,171 |
| CA-5.1 | ✅ | `presupuestos.service.ts:137-212`; e2e/presupuesto-crear:30,136,160,172; PW:29 |
| CA-5.2 | ⚠️ H11 | `obraId` sin validar (`esquemas.ts:28`, `presupuestos.service.ts:170`); no se crea desde incidencia ni pedido de adicional (dependen de 005); e2e/presupuesto-crear:229 |
| CA-5.3 | ⚠️ H7 | Nace en Borrador v1 (e2e/presupuesto-crear:30), pero la vigencia de 7 días está fija en `carga.ts:31` |
| CA-5.4 | ✅ | `carga.ts:86-99`; e2e/presupuesto-crear:120, e2e/modelo-presupuestos:110,290. Formato configurable: spec 020 |
| CA-6.1 | ⚠️ H10 | Backend completo (`contenido.service.ts:184-205,254-273`, `catalogo.service.ts:142-154`); e2e/presupuesto-items:27. El buscador web no filtra por rubro (`W/components/presupuestos/buscador-items.tsx:26`) |
| CA-6.2 | ✅ | `contenido.service.ts:206-242`; e2e/presupuesto-items:65 |
| CA-6.3 | ✅ | `calculadora.ts:340-355`; `calculadora.spec.ts:59`, e2e/presupuesto-items:103 |
| CA-6.4 | ✅ | `calculadora.ts:365-383`, `contenido.service.ts:351-390`; e2e/presupuesto-items:120,154,188; web `ambientes.tsx:145,196`, unit `moverItem`. Arrastre sin e2e |
| CA-6.5 | ✅ | `vistas/arquitecta.ts:109`; e2e/presupuesto-items:120 |
| CA-7.1 | ⚠️ H3 | Falta el plano adjunto: columna `planoKey` (`schema.prisma:760`) sin endpoint ni pantalla; el resto en e2e/presupuesto-items:286,314 |
| CA-7.2 | ✅ | `calculadora.spec.ts:261` |
| CA-7.3 | ❌ H3 | No hay proveedor en `Partida` (`schema.prisma:752-768`); depende de la 014 sin decisión registrada |
| CA-8.1 | ✅ | `calculadora.ts:357-398`; `calculadora.spec.ts:141` |
| CA-8.2 | ✅ | `calculadora.ts:400-404`, `vistas/cliente.ts:168-171`; e2e/presupuesto-items:340 |
| CA-8.3 | ⚠️ H7 | IVA apagado por defecto (`calculadora.spec.ts:166`), pero es una casilla por presupuesto y el 21 % está fijo (`carga.ts:29`); sin e2e con IVA activo |
| CA-8.4 | ✅ | `calculadora.spec.ts:198` |
| CA-8.5 | ✅ | `calculadora.ts:405-422`; `calculadora.spec.ts:141` |
| CA-9.1 | ✅ | `vistas/arquitecta.ts:192-203`; e2e/presupuestos-visibilidad:50; web `totales.tsx`, `ambientes.tsx` |
| CA-9.2 | ⚠️ H1 (R1) | Con la matriz por defecto se cumple (`permisos/matriz-base.ts:86-89,228-252`; e2e/presupuestos-visibilidad:64-166; `test/visibilidad/presupuestos.spec.ts`; `test/arquitectura/serializadores.spec.ts`). Administración y Contratista no tienen bloqueo y los endpoints de escritura devuelven la vista de la Arquitecta sin mirar el perfil |
| CA-10.1 | ✅ | `plan/esquemas.ts:168-192`; e2e/plan-cuotas:44,84 |
| CA-10.2 | ✅ | `plan.service.ts:29-35`; e2e/plan-cuotas:147, `reparto-plan.spec.ts:25` |
| CA-10.3 | ✅ | `envio.service.ts:47-70`; e2e/plan-cuotas:104,128,137 |
| CA-10.4 | ⚠️ H5 | Reparto y confirmación ok (`calculadora.ts:474-507`, `plan.service.ts:85-160`; e2e/presupuesto-aceptar:295,328; PW:99). Con aceptación parcial y cuenta, responde `SUBIR_SENA` antes de que se confirme el plan (`aceptacion.service.ts:85-87`); el evento no lleva `planPendiente` |
| CA-11.1 | ⚠️ H10 | Backend completo (`versiones.service.ts:44-61`; e2e/presupuesto-crear:136). La web no permite duplicar para otro cliente (`seguimiento.tsx:163`) |
| CA-11.2 | ✅ | `versiones/comparar.ts:221-257`; e2e/presupuesto-cambios:189,243; web `versiones.tsx` |
| CA-12.1 | ⚠️ H4 | PDF Oscura con vista Cliente (`envio/documento.service.ts:41-63`; `test/pdf/presupuesto.e2e-spec.ts:90`). La firma es el nombre en texto, no la imagen `firmaKey` de la 001 |
| CA-12.2 | ✅ | `envio/enlace.ts:269-277`, `envio.service.ts:120-157`; e2e/presupuesto-envio:46,86,92,157; PW:65 |
| CA-12.3 | ✅ | `carga.ts:106-128`; e2e/presupuesto-items:354,382, e2e/presupuesto-envio:170 |
| CA-12.4 | ⚠️ H9 | Se archiva en la carpeta del cliente, no en «Presupuestos» (el plan §2 lo aceptó; spec y plan se contradicen) |
| CA-13.1 | ✅ | `publico.service.ts:257-277`; e2e/presupuesto-envio:182,208,226 |
| CA-13.2 | ✅ | `jobs/vigencia.service.ts:82-139`; e2e/presupuesto-envio:241,252,275,299 |
| CA-14.1 | ✅ | `vistas/cliente.ts:125-187`; e2e/presupuestos-visibilidad:64; `test/pdf/presupuesto.e2e-spec.ts:156` |
| CA-14.2 | ✅ | `cliente.ts:155-165`; e2e/presupuestos-visibilidad:78 |
| CA-14.3 | ✅ | e2e/presupuestos-visibilidad:64,78,88,124,157 (claves prohibidas); PW:78 |
| CA-14.4 | ✅ | `W/app/p/[token]/vista.tsx:229-248`, `publico.controller.ts:114-125`; `test/pdf/presupuesto.e2e-spec.ts:144-185`; PW como Pixel 7 |
| CA-15.1 | ✅ | `aceptacion.service.ts:42-89,113-123`; e2e/presupuesto-aceptar:45,75; `W/components/ui/deslizar.tsx`; PW:87 |
| CA-15.2 | ✅ | `aceptacion.service.ts:55-65,92-103`; e2e/presupuesto-aceptar:259,360; PW:73; unit `previaDeAceptacion` |
| CA-15.3 | ✅ (H9) | `trabajos.processor.ts:216-238`, `documento.service.ts:66-97`; e2e/presupuesto-aceptar:85 |
| CA-15.4 | ✅ | `aceptado.port.ts`; e2e/presupuesto-aceptar:116,143; PW:95 |
| CA-15.5 | ⚠️ H11 | Sin cuenta nueva y evento con `esAdicional` (e2e/presupuesto-aceptar:235); la suma de tareas depende de 004/005 |
| CA-16.1 | ✅ | e2e/presupuesto-cambios:29,67; web `vista.tsx` |
| CA-16.2 | ✅ | `publico.service.ts:356-384`; e2e/presupuesto-cambios:29 |
| CA-16.3 | ✅ | `versiones.service.ts:67-116`, `publico.service.ts:239-254`; e2e/presupuesto-cambios:86,130 |
| CA-16.4 | ✅ | `versiones.service.ts:132-144`; e2e/presupuesto-cambios:162 |
| CA-17.1 | ✅ | `vigencia.service.ts:145-183`; e2e/presupuesto-vigencia:45,62,93,104 |
| CA-17.2 | ✅ | `vigencia.service.ts:221-259`, `precios.ts`; e2e/presupuesto-vigencia:131,164 |
| CA-18.1 | ✅ | `vigencia.service.ts:188-214`; e2e/presupuesto-vigencia:175-228 |
| CA-19.1 | ⚠️ H6 | Backend completo (`partidas/partidas-pendientes.service.ts:33-82`; e2e/presupuesto-vigencia:267,299,332); sin pantalla en la web |
| CA-19.2 | ✅ | `vigencia.service.ts:230-244`; e2e/presupuesto-vigencia:309 |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Token de al menos 128 bits, sin ids internos | ✅ (H13) | `randomBytes(16)` (`enlace.ts:270`), hash SHA-256 único (e2e/modelo-presupuestos:128); e2e/presupuestos-visibilidad:157. Solo aplica el límite de intentos general; el plan §4.7 pedía uno propio |
| PDF en menos de 5 s en p95 | ✅ (medición manual) | `npm run bench:pdf` (`test/bench/pdf.ts`), presupuesto de 16 páginas, concurrencia 2: p95 618 ms con 4 pedidos simultáneos y 2311 ms con 16 |
| Montos con decimales exactos | ✅ | `Decimal(14,2)`, aritmética BigInt (`dominio/decimal.ts`), montos como texto (`catalogo/esquemas.ts:8-14`); e2e/modelo-presupuestos:144; web con BigInt (`W/lib/presupuestos.ts`) |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I. El flujo arranca con el pago | ✅ | Aceptar no crea la obra (`aceptacion.service.ts:52-80`) |
| II. Visibilidad en el backend | ⚠️ H1 | Serializadores y tests en verde; la matriz editable deja abierto R1 |
| III. La arquitecta aprueba | ✅ | Enviar, regenerar, anular y confirmar plan exigen `presupuesto-costos` EDITAR |
| IV. Trazabilidad | ⚠️ H8 | El código permite transiciones que no están en `.sdd/base/estados.md` (Enviado→Aceptado, Enviado→Cambios solicitados, nueva versión desde Enviado/Visto, regenerar desde Aceptado) |
| V. API primero | ✅ | `@Devuelve`/`@Errores` en todos los endpoints; e2e/openapi |
| VI. Mobile-first e id del cliente | ✅ | Altas idempotentes, `actualizadoEn`, Playwright como Pixel 7 |
| VII. Contexto argentino | ✅ | Obra solo en ARS (e2e/presupuesto-crear:55) |
| VIII. Configurable | ⚠️ H7 | Vigencia, IVA del 21 % y plantilla de PDF fijos en el código; el plan §3 dice «Sí» |
| IX. Almacenamiento intercambiable | ✅ | `AlmacenamientoPort` |
| X. Simple, con identidad | ✅ | Plantilla Oscura con snapshot; controles de 44 px o más |
| XI. Calidad | ⚠️ H14 | Cálculos, estados y visibilidad con tests; poca cobertura de front y sin unit de variables |

## Tareas pendientes / desviaciones
Las 39 tareas están marcadas. Hallazgos, por prioridad:

- **H1 (alto, R1): fuga de costo y margen si Sis cambia la matriz.** `BLOQUEOS` (`matriz-base.ts:228-252`) no deniega `presupuesto-costos` ni `catalogo-trabajos-plantillas` a Administración ni a Contratista, y los endpoints de escritura devuelven `presupuestos.vista()` (vista Arquitecta, `presupuestos.service.ts:83`) sin mirar el perfil. Ningún test lo cubre.
- **H2 (medio, R2): doble aceptación del mismo número.** Una versión nueva en Borrador no reemplaza a la anterior en el link (`publico.service.ts:240-246`), y `enviar` no mira si la anterior fue aceptada (`envio.service.ts:81-83`). El cliente puede aceptar la v1 y después la v2. Sin test.
- **H3: proveedor de la partida (CA-7.3) y plano adjunto (CA-7.1)** sin implementar ni diferir por escrito.
- **H4: firma digitalizada (CA-12.1).** El PDF usa el nombre en texto, no la imagen `firmaKey`.
- **H5: seña antes de confirmar el plan (CA-10.4).** Aceptación parcial con cuenta → `SUBIR_SENA` antes de la confirmación; el evento no lleva `planPendiente`.
- **H6: aceptar partidas pendientes (CA-19.1)** sin pantalla en la web.
- **H7: parámetros (Constitución VIII, CA-5.3, CA-8.3).** Vigencia, IVA y plantilla fijos en el código.
- **H8: `estados.md` desactualizado** frente a las transiciones del código (Constitución IV).
- **H9: carpetas «Presupuestos» y «Términos y aceptaciones» (CA-12.4, CA-15.3).** Se archiva en la carpeta del cliente; spec y plan se contradicen.
- **H10: web.** Duplicar para otro cliente (CA-11.1) y filtro por rubro en el buscador (CA-6.1).
- **H11: adicionales (CA-5.2, CA-15.5).** `obraId` sin validar; el resto depende de la 004 y la 005.
- **H12 (bajo, R3).** `vencerSiCorresponde` vence y avisa versiones ya reemplazadas (`vigencia.service.ts:148-155`).
- **H13 (bajo).** Sin límite de intentos propio para `/publico/presupuestos` (plan §4.7).
- **H14: tests.** Unit de `dominio/variables.ts`; Playwright del editor de obra, del seguimiento y de la vista pública (pedir cambios, vencido, versión más nueva, ficha con cuenta); e2e con IVA activo.
- **H15.** El texto de T023 promete serializadores de Contratista y Sis que no existen (llegan con la 005/007; hoy reciben 403, como dice el plan §4.4).
- **H16 (observación).** Guardar como plantilla omite ítems libres y partidas de encargo sin avisar.
- **Otros riesgos bajos:** con un solo ítem en un ambiente, el precio unitario se deduce del subtotal (propio de la spec). La web repite el cálculo de la vista previa sin el ajuste anti cuotas negativas del backend (plan §8).

## Ejecución de tests
```
backend  npm test                    25 archivos, 253/253 ✓ (incluye test/arquitectura, T037)
backend  npm run test:e2e            49 archivos, 629/629 ✓
backend  npx vitest run src/modules/presupuestos/dominio test/visibilidad/presupuestos.spec.ts src/workers/pdf/plantillas/oscura.spec.ts
                                     4 archivos, 55/55 ✓ (verificador)
backend  npm run bench:pdf           p95 618 ms (4 simultáneos), 2311 ms (16 simultáneos)
web      npm run lint · tsc · build  ✓
web      npx vitest run              118/118 ✓
web      npx playwright test         35/35 ✓ (corrido antes de la verificación; se restauraron las credenciales)
```
