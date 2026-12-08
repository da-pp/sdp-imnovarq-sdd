# Verificación 002: Clientes, agenda y relevamiento

- **Fecha:** 2026-12-08
- **Código revisado:** backend `916152f`, web `987256c`, SDD `cfaa9ad` (re-verificación tras la Fase 6; la primera verificación revisó backend `1c2b3f1`, web `e857066`, SDD `0b9e848`)
- **Resultado global:** ✅ Cumple (verificación final del 2026-12-08, tras la Fase 7; H23 resuelto en T045). Las secciones siguientes son el historial de las verificaciones.

Abreviaturas: "e2e" = `backend/test/e2e/`, "vis" = `backend/test/visibilidad/`, "PW" = Playwright de la web (`web/tests/`). Las rutas `src/` son del backend.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ (ver H4) | `src/modules/clientes/esquemas.ts:74-80`, `clientes.service.ts:99-122`; e2e `clientes:42,60,72`; PW `clientes.spec.ts:24` |
| CA-1.2 | ⚠️ H1 | `clientes.controller.ts:77-88`, `clientes.service.ts:78-97`, índices parciales en `migration.sql:217-223`; e2e `clientes:140,162,173,187,197`; PW `clientes.spec.ts:32`. No avisa de fichas inactivas |
| CA-1.3 | ⚠️ H2 | Backend `esquemas.ts:14-27`; e2e `clientes:85,112`. La web no carga DNI/CUIT ni condición IVA (`web/app/(estudio)/clientes/formulario-cliente.tsx:13-23,94-104`) |
| CA-1.4 | ⚠️ H5, H12 | `clientes.service.ts:254-378`, `usuarios/cuenta-cliente.controller.ts:67-80`; e2e `clientes:316,349,360,397`. La pantalla web no tiene test; el presupuesto es un doble (spec 003) |
| CA-1.5 | ✅ | `clientes.service.ts:173-250`, `linea-de-tiempo/ficha.service.ts:60`; e2e `clientes:231,255,273,280,290`, `clientes-ficha:177,183`; PW `clientes.spec.ts:56` |
| CA-1.6 | ✅ (ver H16) | `migration.sql:235-248`; e2e `clientes-migracion:67,86,100` |
| CA-2.1 | ✅ (presupuestos y obras dependen de 003/005) | `ficha.service.ts:87-183`; e2e `clientes-ficha:32,88`; web `ficha.tsx:211-254` |
| CA-2.2 | ⚠️ dependencia | `ficha.tsx:101-106`; PW `agenda.spec.ts:26`, `relevamientos.spec.ts:28`. «Crear presupuesto» llega con la 003 |
| CA-2.3 | ✅ | `ficha.service.ts:34-73`; e2e `clientes-ficha:177,183,192,202`; PW `clientes.spec.ts:48` |
| CA-3.1 | ✅ | `contactos-adicionales.controller.ts:24-37`; e2e `contactos-adicionales:68` |
| CA-3.2 | ✅ | `contactos-adicionales.service.ts:86-127`; e2e `contactos-adicionales:68,98` |
| CA-3.3 | ✅ | `contactos-adicionales.service.ts:132-205` (`revocarTodas` en la transacción, l. 188); e2e `contactos-adicionales:153,173,200,225` |
| CA-3.4 | ✅ | `contactos-adicionales.service.ts:57-61`; e2e `contactos-adicionales:132` |
| CA-4.1 | ✅ | `agenda.controller.ts:28-41`; e2e `citas:72,93,102,107,115`; PW `agenda.spec.ts:26` |
| CA-4.2 | ⚠️ H6 | `citas.service.ts:62-87,159-168`; e2e `citas:133,145`, `google-calendar:177`. La reprogramación no avisa superposiciones |
| CA-4.3 | ✅ | `citas.service.ts:144-158`, `recordatorio.processor.ts:37-115`; e2e `citas:160,178,343,356,371,383`; unit `agenda/recordatorio.spec.ts:42,67,75` |
| CA-4.4 | ✅ | `citas.service.ts:175-295`; e2e `citas:190,212,217,248,276,297`; PW `agenda.spec.ts:42,56` |
| CA-4.5 | ✅ | `citas.service.ts:298-313`; e2e `citas:315`; web `tests/unit/agenda.test.ts:20-67`; PW `agenda.spec.ts:63` |
| CA-4.6 | ✅ con doble (ver H3) | `google-calendar.service.ts:68-112,232-301`; e2e `google-calendar:73,98,138,148` |
| CA-4.7 | ✅ con doble (ver H10) | `google-calendar.service.ts:158-174`, `calendario-google.ts:108-133`; e2e `google-calendar:177` |
| CA-4.8 | ✅ con doble (ver H3) | `google-calendar.service.ts:195-230`; web `agenda.tsx`, `perfil/_componentes/google-calendar.tsx:70`; e2e `google-calendar:209,244` |
| CA-4.9 | ⚠️ H10 | `usuarios.service.ts:321-327`, `google-calendar.service.ts:119-154`; e2e `google-calendar:268`. La republicación al conectar la nueva Arquitecta no tiene test |
| CA-5.1 | ✅ | `relevamientos.service.ts:108-134`; e2e `relevamientos:109,156,167,184`; PW `relevamientos.spec.ts:28,67` |
| CA-5.2 | ✅ | `relevamientos.service.ts:158-165`; e2e `relevamientos:191,216,223`; PW `relevamientos.spec.ts:38,50` |
| CA-5.3 | ✅ | `src/modules/archivos/subidas.ts:46-128`; web `relevamientos/[id]/subidas.tsx:40-71`; e2e `relevamientos:223,264,328`; web `subidas.test.ts`; PW `relevamientos.spec.ts:50` |
| CA-5.4 | ✅ | `relevamientos/esquemas.ts:24-47`; e2e `relevamientos:109`; PW `relevamientos.spec.ts:67` |
| CA-5.5 | ✅ | e2e `relevamientos:298`; PW `relevamientos.spec.ts:58` |
| CA-5.6 | ⚠️ H11 | Puerto `relevamientos.service.ts:169-198`, sin test (lo consume la 005) |
| CA-5.7 | ⚠️ H11 | Puerto `relevamientos.service.ts:200-214`, sin test (lo consume la 003) |
| CA-6.1 | ✅ | `contactos-externos.controller.ts:15-72`; e2e `contactos-externos:28,60,67,76,84`; PW `clientes.spec.ts:69` |
| CA-6.2 | ✅ | e2e `contactos-externos:96` |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Visibilidad en el backend | ✅ | `clientes/alcance.ts:42-66`; 403 para Administración en `clientes.controller.ts:119`, `agenda.controller.ts:85`, `relevamientos.service.ts:48-51`, `archivos.service.ts:63-66`; vis `clientes.spec.ts:14-37`; e2e `clientes-visibilidad:52,71,80,99,121`; PW `clientes.spec.ts:78` |
| Auditoría | ✅ | Las 14 acciones del plan §4.1 se auditan dentro de la transacción y sin valores personales (`clientes.service.ts:150-158`; e2e `clientes:394`); las transiciones simultáneas dejan una sola auditoría (e2e `clientes:290`, `citas:276`) |
| Decimales exactos | ✅ | `Decimal` en el schema; `relevamientos/esquemas.ts:8-21`; e2e `relevamientos:109,191` |
| Concurrencia (plan §9) | ✅ | Índices parciales, `updateMany` condicionado, `FOR SHARE` y `FOR UPDATE`; e2e `clientes:173,290`, `citas:276,297`, `contactos-adicionales:225` |
| Logs sin datos personales | ✅ | `google-calendar.service.ts:220`, `miniaturas.processor.ts:46` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad | ✅ | Restricción dura para Sis; Administración en `P` (`matriz-base.ts:77-81`), recortada por módulo |
| IV Trazabilidad | ✅ | Cliente y Cita según `estados.md`, con 409 para las transiciones no permitidas. Ver H15 |
| V API primero | ✅ | OpenAPI regenerado sin diferencias (52 rutas); los tipos de la web están al día. Ver H13 (tus fuera de OpenAPI) |
| VI Mobile-first, id del cliente | ⚠️ H7 | Mobile-first cumple. No hay ids generados en el cliente ni idempotencia; `updatedAt` solo está en el relevamiento |
| VIII Configurable | ⚠️ marginal | Las 24 h del recordatorio son una constante (`recordatorio.processor.ts:22`); se puede pasar a la spec 020 |
| IX Almacenamiento | ✅ (ver H9) | `AlmacenamientoPort` con adaptadores local y Drive |
| X Estética y accesibilidad | ⚠️ H8 | La paleta, las fuentes y los bordes sin radio cumplen. Las áreas táctiles quedan por debajo de 44 px |
| XI Calidad | ✅ (huecos en H10–H12) | CI de la web; visibilidad y estados con tests |

## Tareas pendientes / desviaciones
- T001–T029 marcadas y commiteadas con su ID.
- Rutas distintas de las de `tasks.md`: T021 (`src/modules/archivos/` + `src/infraestructura/almacenamiento.ts`), T023–T025 (`web/app/(estudio)/…`), T026 (`web/app/(auth)/registro/`).
- Desvío del plan: los ocupados se leen con `events.list` y scope `calendar.events`, no con free/busy (`calendario-google.ts:113-114`); no está registrado.

### Hallazgos
- **H1 (media):** el aviso de duplicados excluye las fichas inactivas (`clientes.service.ts:68`). Se puede duplicar una ficha inactiva y después la reactivación da 409.
- **H2 (media):** el formulario web no carga DNI/CUIT ni condición IVA.
- **H3 (media, probable):** reconectar Google puede devolver 400: falta `prompt: 'consent'` (`perfil/_componentes/google-calendar.tsx:33-38`) y al desconectar no se revoca el token (`google-calendar.service.ts:126-153`).
- **H4 (baja-media):** al editar se puede dejar la ficha sin email ni teléfono (`esquemas.ts:85-88`).
- **H5 (baja):** en CA-1.4 los conflictos solo quedan en la auditoría y no se avisa a la Arquitecta; hay que aclararlo en la spec.
- **H6 (baja):** la reprogramación no devuelve superposiciones ni permite enviar la confirmación.
- **H7 (media):** Constitución VI: no hay `id` del cliente ni idempotencia en las altas; un reintento con mala señal duplica el ambiente.
- **H8 (baja):** `Boton` mide unos 40 px y la variante texto unos 24 px; los botones de la cola de subidas son más chicos que 44 px.
- **H9 (baja):** en Drive las miniaturas quedan en la carpeta raíz (`miniaturas.processor.ts:50-53`), y el adaptador no tiene tests.
- **H10 (baja):** falta testear la republicación al conectar la nueva Arquitecta y el filtro de ocupados del adaptador real.
- **H11 (baja):** los puertos de CA-5.6 y CA-5.7 no tienen tests.
- **H12 (baja):** el prellenado es público y sin límite de intentos, y sigue respondiendo con la ficha ya vinculada. T026 no tiene PW.
- **H13 (baja, documental):** desvíos de plan y rutas sin registrar; el protocolo tus no está en OpenAPI.
- **H14 (baja):** no hay pantalla web para que el cliente vea su ficha (`GET /clientes/mios` existe).
- **H15 (marginal):** el backend permite citas, relevamientos y contactos externos para clientes inactivos. Vincular una ficha inactiva la pasa a Activo, una transición que no está en `estados.md` y que puede terminar en 500. Revocar un contacto borra la fila.
- **H16 (marginal):** la migración falla si dos clientes de la 001 comparten teléfono.

## Ejecución de tests
```
backend  npm test                          17 archivos, 167/167
backend  npm run test:e2e                  32 archivos, 387/387
web      npx vitest run                    79/79
web      npm run lint / typecheck / build  ok
web      npx playwright test               22/22 (proyecto movil)
OpenAPI regenerado vs backend/openapi.json y web/lib/api/schema.d.ts: sin diferencias
```

## Re-verificación (2026-12-08, tras la Fase 6)

### Ejecución de tests
```
backend  npm test                          20 archivos, 188/188
backend  npm run test:e2e                  35 archivos, 424/424
backend  npm run lint / npx tsc --noEmit   ok
web      npx vitest run                    13 archivos, 86/86
web      npm run lint / typecheck          ok
web      npx playwright test               28/28 (proyecto movil)
OpenAPI regenerado vs backend/openapi.json (52 rutas) y web/lib/api/schema.d.ts: sin diferencias
```

### Hallazgos de la primera verificación
| H | Estado | Evidencia |
|---|--------|-----------|
| H1 | ✅ Resuelto | `clientes.service.ts:67,75`; web `lib/clientes.ts` (`accionDuplicado`); e2e `clientes:251`; Vitest `clientes.test.ts:36` |
| H2 | ✅ Resuelto | `formulario-cliente.tsx:21-23,36-38`; PW `clientes.spec.ts:48` |
| H3 | ✅ Resuelto | `perfil/_componentes/google-calendar.tsx:39`; `google-calendar.service.ts:172-197` (revocación, outbox en la transferencia); unit `calendario-google.spec.ts:52,58`; e2e `google-calendar:130,141` |
| H4 | ✅ Resuelto (ver H19) | `clientes.service.ts:172-176`; e2e `clientes:316` |
| H5 | ✅ Por cambio de spec | CA-1.4 precisado |
| H6 | ✅ Resuelto | `citas.service.ts:319,356-364`; e2e `citas:244,300` |
| H7 | ✅ Resuelto | `src/common/idempotencia.ts`; web `lib/ids.ts`; e2e `clientes:147,163,178`, `citas:139,162,177`, `relevamientos:237,264,283,310` |
| H8 | ✅ Resuelto | `components/ui/boton.tsx:21`, `subidas.tsx:117,132`, enlaces de la ficha; PW `accesibilidad.spec.ts` |
| H9 | ✅ Resuelto | `miniaturas.processor.ts:46,72`; unit `miniaturas.processor.spec.ts`, `almacenamiento-drive.spec.ts` |
| H10 | ✅ Resuelto | e2e `google-calendar:325`; unit `calendario-google.spec.ts:90,119` |
| H11 | ✅ Resuelto | e2e `relevamientos-puertos` |
| H12 | ✅ Resuelto | `cuenta-cliente.controller.ts:76-87`; límite en `limite.module.ts:11-12`; e2e `prellenado`; PW `registro-cliente.spec.ts` |
| H13 | ⚠️ Parcial | Plan actualizado; quedan textos viejos en `tasks.md` (T020 «free/busy», rutas de T021 y T023–T026) y el §6 del plan sin el `id` de las altas ni los errores nuevos → H22 |
| H14 | ✅ Por cambio de spec | §8 Fuera de alcance |
| H15 | ⚠️ Parcial | `CLIENTE_INACTIVO` (`clientes/vigente.ts`) en citas, relevamientos y contactos externos; `fichaParaVincular` filtra inactivas. Abierto: revocar un contacto adicional borra la fila → H21 |
| H16 | ✅ Resuelto (ver H17) | `migration.sql:231-253`; e2e `clientes-migracion:72` |
| Const. VIII | ✅ Por cambio de spec | Recordatorio configurable pasa a la spec 020 |

### Criterios, RNF y constitución
- **Criterios:** todos cumplen. Los que estaban parciales (CA-1.1, 1.2, 1.3, 1.4, 4.2, 4.7, 4.9, 5.6, 5.7) pasan a ✅; CA-2.2 cumple en lo que toca a esta spec («Crear presupuesto» llega con la 003). Los que ya cumplían no tuvieron regresiones.
- **RNF:** visibilidad, auditoría, decimales y logs cumplen. Concurrencia cumple salvo H19.
- **Constitución:** II, V, VI, VIII, IX, X y XI cumplen; IV con la salvedad de H21.

### Hallazgos nuevos
- **H17 (baja):** T038 editó una migración ya aplicada; la base de desarrollo tiene otro checksum y el próximo `prisma migrate dev` pedirá reset. Propuesta: anotarlo y, en desarrollo, `prisma migrate reset` o actualizar el checksum; en adelante, migraciones nuevas.
- **H18 (media, solo desarrollo):** `CORS_ORIGENES_EXTRA` acepta cualquier esquema (`z.url()`), y `new URL('localhost:3000').origin` da `"null"`: CORS y tus aceptarían `Origin: null` con credenciales. Propuesta: solo `http`/`https` y rechazar el origen `null`, con tests en `entorno.spec.ts`.
- **H19 (baja):** dos PATCH simultáneos (uno borra el email, otro el teléfono) pueden dejar la ficha sin contacto. Propuesta: `CHECK (email IS NOT NULL OR telefono_e164 IS NOT NULL)` en una migración nueva, mapeado a `CONTACTO_REQUERIDO`, con e2e concurrente.
- **H20 (baja):** (a) el reintento idempotente de una cita responde `confirmacionEnviada` según el flag del reintento, sin haber enviado nada; (b) reprogramar no es idempotente (el reintento da 409) y el email va después del commit (si falla, 500 con la reprogramación hecha). Propuesta: (a) responder `false` en el reintento; (b) que la web trate ese 409 recargando la cita y que la falla del email no convierta el resultado en 500.
- **H21 (baja):** revocar un contacto adicional borra la fila (`contactos-adicionales.service.ts:184`). Propuesta: estado `REVOCADO` con fecha, o registrar en spec y plan la decisión de borrar y confiar en la auditoría.
- **H22 (baja, documental):** el ajuste de CORS de desarrollo (`CORS_ORIGENES_EXTRA`, `DEV_HOSTS_EXTRA`) no tiene nota en el plan; `tasks.md` y el §6 del plan tienen textos desactualizados (ver H13).

## Verificación final (2026-12-08, tras la Fase 7)

**Resultado:** ✅ Cumple. Código revisado: backend `b556898`, web `740734d`, SDD `a65c7e3`.

### Ejecución de tests
```
backend  npm test                          195/195
backend  npm run test:e2e                  35 archivos, 433/433
backend  lint / tsc / build                ok
web      npx vitest run                    89/89
web      lint / typecheck / build          ok
web      npx playwright test               28/28 (proyecto movil)
OpenAPI y tipos de la web regenerados: sin diferencias (52 rutas)
prisma migrate diff contra una base con las 6 migraciones: sin deriva
```

### Hallazgos de la re-verificación
| H | Estado | Evidencia |
|---|--------|-----------|
| H13 | ✅ Cerrado (T044) | `tasks.md` T020, T021, T023–T026; plan §6 |
| H15 | ✅ Cerrado (T043) | Revocación lógica |
| H17 | ✅ Resuelto | Nota en el historial del plan; T041 y T043 con migraciones nuevas; checksum de la base de desarrollo actualizado sin reset |
| H18 | ✅ Resuelto | `entorno.ts` (`origenHttp`: solo http/https, nunca `null`); `entorno.spec.ts` |
| H19 | ✅ Resuelto | Migración `20261208120000_clientes_contacto_check`; `clientes.service.ts` (`esSinContacto`); e2e `clientes:358,377` |
| H20 | ✅ Resuelto | `citas.service.ts` (`confirmar`); e2e `citas:153,352,378`; web `lib/agenda.ts` (`citaYaCambio`), `cita.tsx`, `agenda.tsx`; Vitest `agenda.test.ts` |
| H21 | ✅ Resuelto | Revisadas todas las consultas a `contactoAdicional`: alcance, guard, ficha, archivos, relevamientos y `GET /clientes/mios` solo consideran vínculos `ACTIVO`; e2e `contactos-adicionales`; `estados.md` |
| H22 | ✅ Resuelto | Historial del plan y §6 |
| H24 | ✅ Resuelto | Plan §5 (CHECK y revocación) y matriz de trazabilidad con las Fases 6 y 7 |

### Pendientes
- **H23 (baja hoy, media cuando se conecte la 003; decisión de producto):** en `crearOVincular` (`clientes.service.ts`), si el email y el teléfono de quien se registra ya están en otras fichas vigentes, el CHECK de T041 hace fallar el alta de la ficha con 500, y la cuenta queda creada sin ficha (la vinculación corre después de crear la cuenta). Hoy no se alcanza en producción porque `PresupuestosNulos.resolver` devuelve null. Propuesta: buscar como respaldo una ficha Potencial sin cuenta con el mismo email; si aun así no queda contacto, decidir entre crear la ficha igual o un error de negocio con aviso a la Arquitecta, y nunca 500; e2e del escenario. Registrarla como tarea previa de la spec 003.
- **H25 (marginal):** el reintento idempotente de una cita responde `confirmacionEnviada: false` aunque el pedido original la haya enviado, y la web dice que no salió. Propuesta: guardar en la cita si se envió la confirmación, o un texto neutral para el reintento.

### Cierre de H23 (T045)
- **H23 ✅ Resuelto:** si la ficha del presupuesto no se puede usar, se vincula una ficha `Potencial` sin cuenta con el email de la cuenta; si aun así no queda email ni teléfono libre, no se crea ficha: 409 `CLIENTE_DUPLICADO` (nunca 500), sin `clienteId`, y auditoría `CLIENTE_VINCULACION_PENDIENTE` sin datos personales. La cuenta queda creada y un login posterior con el token reintenta. La web explica en el ingreso que la cuenta quedó creada (`lib/api/errores.ts` `mensajeDeIngreso`). Evidencia: backend `5d794df` (e2e `clientes`, «cuando el contacto ya está en otras fichas (H23)»: 3 escenarios, también Google sin teléfono), web `4c81f3f` y `3ebe739` (Vitest `errores.test.ts`). Suites: backend 195/195 y e2e 436/436; web 91/91, lint, typecheck, build y Playwright 28/28.
- **Decisión de producto anotada:** mientras el dato siga ocupado, el login con el token del presupuesto responde 409 y no abre sesión; el login sin token entra. Si se prefiere abrir la sesión igual, es un cambio chico.
- **H25 (marginal)** sigue abierto.
