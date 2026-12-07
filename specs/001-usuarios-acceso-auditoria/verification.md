# Verificación 001: Usuarios, acceso y auditoría

- **Fecha:** 2026-12-07 (segunda verificación, después de la Fase 6)
- **Resultado global:** ✅ Cumple, con observaciones que no bloquean.
  - Todos los criterios de aceptación están implementados y cubiertos por tests que pasan.
  - Los que dependen de specs posteriores (002, 003, 004, 018) están documentados (D-018, plan §6.1).
  - Quedan abiertos los riesgos R6 y R7 de la verificación anterior y hay hallazgos nuevos menores (N1 a N7). Ninguno impide integrar.
  - **Antes de producción** conviene resolver R7 y N1.
- **Repos verificados:** backend (`6049144`, T049) y web (`48e8004`, T048) en la rama `001-usuarios-acceso-auditoria`.
- **Verificación anterior:** ⚠️ Cumple parcialmente. Sus hallazgos T039 a T044 y sus decisiones pendientes se resolvieron en la Fase 6 (ver "Hallazgos de la verificación anterior").

## Criterios de aceptación
Las rutas son relativas a cada repo de código. "e2e" quiere decir `backend/test/e2e/` y "vis", `backend/test/visibilidad/`.

| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `usuarios.service.ts:97-140`; e2e `usuarios-alta:28,52,60,82,95`; Playwright `auth.spec.ts:57` |
| CA-1.2 | ✅ | `usuarios.service.ts:103,125-130`; e2e `usuarios-alta:127`; Playwright `auth.spec.ts:72` |
| CA-1.3 | ✅ (con doble) | `usuarios.service.ts:132-133`; e2e `usuarios-alta:145,155`. `LegajosPort` es nulo hasta la spec 010 |
| CA-1.4 | ✅ | `usuarios.service.ts:112-122`; e2e `usuarios-alta:165` |
| CA-1.5 | ✅ (ver N1) | `common/privacidad/enmascarar.ts:7-37`, `usuarios.controller.ts:20-23` (todas las respuestas), `soporte.service.ts:38-51`. vis `enmascarado.spec.ts`; e2e `usuarios-privacidad:38,52,61,72,82` |
| CA-2.1 | ✅ (dependencia documentada) | `cuenta-cliente.controller.ts:60-104`; e2e `cuenta-cliente:32`. El destino es `/perfil` hasta la spec 004 (D-018) |
| CA-2.2 | ✅ (con doble) | `auth.service.ts:225-229`; e2e `cuenta-cliente:149,164` |
| CA-2.3 | ✅ | `common/validacion/documento.ts` (DNI de 7 u 8 dígitos; CUIT con módulo 11); e2e `cuenta-cliente:71,98,115,136`; unit `documento.spec.ts`; web `formulario-registro.tsx:112-126`, vitest `fiscales.test.ts`. El guardado es de la spec 002 |
| CA-3.1 | ✅ (dependencia documentada) | e2e `login:27`. El destino es `/perfil` hasta la spec 018 (D-018) |
| CA-3.2 | ✅ | `intentos.service.ts`, `auth.service.ts:55-80`; e2e `login:75,98,113,123`; Playwright `auth.spec.ts:27` |
| CA-3.3 | ✅ | `auth.service.ts:184-189`; e2e `login:136,146` |
| CA-3.4 | ✅ | `tokens.service.ts`, `jwt.strategy.ts`; e2e `login:27,63,169,179,187,212`; Playwright `auth.spec.ts:52` |
| CA-3.5 | ✅ (ver N4, N5, N6) | `auth.service.ts:132-173`, `infraestructura/fotos-externas.ts:12-57`, `tokens.service.ts:52-57`; web `requiere-sesion.tsx:39-44`, `app/(auth)/completar-datos/`. e2e `login-google:204,217,227,251`; unit `fotos-externas.spec.ts`; Playwright `completar-datos.spec.ts:4` |
| CA-3.6 | ✅ | `auth.service.ts:285-337`; e2e `login-google:144,170` |
| CA-4.1 | ✅ | `politicas.ts`, `auth.service.ts:190-215`; e2e `dosfa:28,43,54,105`; Playwright `auth.spec.ts:35,83` |
| CA-4.2 | ✅ | `dosfa.service.ts:106-131,147-169`; e2e `dosfa:175,183,196` |
| CA-4.3 | ✅ | `dosfa.service.ts:172-200`; e2e `dosfa:209,241` |
| CA-5.1 | ✅ | `recuperacion.service.ts:63-77`; e2e `recuperar:38,48` |
| CA-5.2 | ✅ | `recuperacion.service.ts:81-97`; e2e `recuperar:74,84,90` |
| CA-6.1 | ✅ | `usuarios.service.ts:180-200`, `jwt.strategy.ts`; e2e `usuarios-estado:28,51` |
| CA-6.2 | ✅ | `usuarios.service.ts:50-54`; e2e `usuarios-estado:61` |
| CA-6.3 | ✅ (con doble) | `usuarios.service.ts:167-178`; e2e `usuarios-estado:77,94`. `TareasAbiertasPort` devuelve `[]` hasta la spec 007 |
| CA-6.4 | ✅ | `usuarios.service.ts:157-166`, índice parcial `una_arquitecta_activa`; e2e `usuarios-estado:99`, `modelo-usuarios:85` |
| CA-6.5 | ⚠️ (ver N3) | `usuarios.service.ts:208-285`, `usuarios.controller.ts:152-172`; web `usuarios.tsx:95-140`. e2e `transferir-arquitecta:45,97,110-160`. Si la nueva Arquitecta ya tenía 2FA, no lo configura de nuevo; la spec dice que lo configura al entrar |
| CA-7.1 | ✅ | `yo.service.ts:36-44` (D-016); e2e `mi-perfil:44,58,69` |
| CA-7.2 | ✅ | `yo.service.ts:118-132,162-173`; e2e `mi-perfil:80,98` |
| CA-7.3 | ✅ | `yo.service.ts:137-175`; e2e `mi-perfil:110,121,145,158` |
| CA-7.4 | ✅ | `yo.service.ts:197-219`; e2e `mi-perfil:173,190,213` |
| CA-8.1 | ✅ | `permisos.guard.ts:36-51`, `alcance/contacto.ts:13-25`; e2e `contactos-acceso:79,83`; vis `contactos.spec.ts:25` |
| CA-8.2 | ✅ | Mismo código; e2e `contactos-acceso:97,102,107,112`. Prueba con rutas de prueba; el recorte por cliente (`permisoDeContactoPara`) es de la spec 002 |
| CA-8.3 | ➖ No verificable | Se cumple por estructura: el contacto es su propio usuario y la auditoría guarda su id. Todavía no hay acciones de negocio |
| CA-8.4 | ✅ (regla) | `contacto.ts:19`; vis `contactos.spec.ts:72`. El chat es de la spec 016 |
| CA-9.1 | ✅ | `permisos.service.ts`; e2e `permisos:56,72,174,189,199` |
| CA-9.2 | ✅ | `matriz-base.ts` (`BLOQUEOS`); e2e `permisos:82`; unit `matriz-base.spec.ts` |
| CA-9.3 | ✅ (email; app y push son de la spec 018) | `plantillas.ts:92-116`, `permisos.service.ts` (`porNombre`, `RelojPort`); unit `plantillas.spec.ts`; e2e `permisos:105,125`; web vitest `filtros-auditoria.test.ts` |
| CA-10.1 | ✅ (alcance de la 001) | `auditoria.service.ts:7-25` (18 acciones); e2e `auditoria:43-262`. CBU, términos, plantillas y parámetros son de las specs 010, 003 y 020 |
| CA-10.2 | ✅ | `auditoria.controller.ts:51-93`; e2e `auditoria:287-372` |
| CA-10.3 | ✅ | Trigger de la migración y ninguna ruta de escritura; e2e `auditoria:382`, `modelo-usuarios:188` |
| CA-11.1 | ✅ | `soporte.service.ts:122-158`; e2e `soporte:52-100` |
| CA-11.2 | ✅ (ver R7) | `soporte.service.ts:19,161-192`, `jwt.strategy.ts`; e2e `soporte:113,119,136,204` |
| CA-11.3 | ✅ | `jwt.strategy.ts` (`SOPORTE_ACCESO` por request); e2e `soporte:217` |

**Por requisito:**
- Se cumplen RF-1 a RF-11.
- RF-2, RF-3, RF-8 y RF-9 tienen dependencias documentadas en las specs 002, 004 y 018.
- RF-6 tiene la observación N3 sobre CA-6.5.

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Argon2id, mínimo 10 caracteres | ✅ | `contrasenas.ts`, `esquemas.ts`; e2e `usuarios-alta:112`, `recuperar:111`, `cuenta-cliente:199` |
| Límite de requests en login, recuperación y 2FA | ✅ | Por IP en `limite.module.ts`; por email (CA-3.2); por desafío 2FA (`intentos.service.ts`, `dosfa.service.ts:81-97`); e2e `seguridad:43-91`, `dosfa:272,283,298` |
| Login < 1 s en p95 | ✅ | `npm run bench:login` (`test/bench/login.ts`): **p95 379 ms** (p50 315, p99 539; 10 conexiones, 15 s, 0 errores). Medición local, sin 2FA. No hay CI nocturno (D-021 lo admite) |
| Cabeceras y logs sin datos personales | ✅ | e2e `seguridad:102,113`; unit `filtro-problema.spec.ts`; `fotos-externas.ts` no registra la URL. Ver R2 |
| Configuración de producción (T042) | ✅ | `config/entorno.ts:8-18,55-73`; unit `entorno.spec.ts:81,95,101,105`; los dos `.env.example` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad en backend | ✅ con observación | Alcance de contacto en el guard (T040) y enmascarado para Sis (T048). Falta el email de `LOGIN_FALLIDO` en la auditoría (N1) |
| IV Trazabilidad | ✅ | Máquinas de Usuario y SolicitudSoporte en `.sdd/base/estados.md`; acciones de CA-10.1 completas para la 001 |
| V API primero | ✅ con observación | Contrato sin diferencias. "Completar datos" solo lo exige la web (N4) |
| VI Mobile-first / PWA | ⚠️ | Playwright corre en Pixel 7; todavía no hay manifest ni service worker |
| VIII Configurable | ✅ | Matriz editable |
| IX Almacenamiento intercambiable | ✅ | La foto de Google pasa por `AlmacenamientoPort` |
| X Identidad | ✅ | No hay test de las áreas táctiles de 44 px |
| XI Calidad | ⚠️ | Web: 47 vitest y 7 Playwright. La transferencia de Arquitecta y el enmascarado no tienen test de UI (N5) |

## Tareas pendientes / desviaciones

### Hallazgos de la verificación anterior
| # | Estado | Nota |
|---|---|---|
| T039 a T044, R1, R4, R5, R8 y las 6 decisiones (D-016 a D-021) | ✅ Resueltos | Fase 6 |
| R2: integraciones solo con dobles; el error de Resend incluye el cuerpo de la respuesta | ❌ Abierto | `notificaciones-basicas/notificador.ts:82` |
| R3: CI de la web | ⚠️ Parcial | `.env.example` resuelto; la web sigue sin `.github/workflows` |
| R6: alta de cliente fuera de una transacción | ❌ Abierto | `cuenta-cliente.controller.ts:76-97`. El alta con Google (`auth.service.ts:137-151`) repite el patrón y no captura P2002: dos altas simultáneas con el mismo email dan 500 |
| R7: token de soporte | ❌ Abierto | `soporte.service.ts:161-192` no compara `solicitanteId` con quien pide el token, así que cualquier Sis obtiene el de una solicitud ajena. `jwt.strategy.ts` no comprueba que el usuario observado ni el Sis sigan activos: un Sis dado de baja conserva hasta 60 minutos de acceso |

### Hallazgos nuevos
1. **N1. Constitución II y CA-1.5:** `GET /auditoria` muestra a Sis el email de `LOGIN_FALLIDO` (`auth.service.ts:77`) también de clientes y contactos, y contradice D-020.
2. **N3. CA-6.5:**
   - La transferencia solo cambia el perfil y conserva el 2FA que ya tenía la nueva (`usuarios.service.ts:243-246`). Una persona de Administración, por ejemplo, entra con su segundo factor de siempre.
   - Además, el estado de la nueva y la Arquitecta actual se leen fuera de la transacción (`:214-234`). Si en paralelo bloquean a la nueva, puede quedar una Arquitecta bloqueada y ninguna activa.
3. **N4. Completar datos:** `datosPendientes` es informativo, la API no frena nada, y `PATCH /yo` acepta `telefono: null` también para clientes y contactos (`yo.service.ts:23`).
4. **N5. Tests más acotados que su nombre:**
   - El Playwright de `/completar-datos` usa un cliente con contraseña, no el flujo de Google.
   - El "test de componente" de T046 prueba el helper `armarDatosFiscales`, no el formulario.
   - `contactos-acceso` usa rutas de prueba.
5. **N6. Foto de Google:** sin `content-length`, `arrayBuffer()` lee el cuerpo entero antes de comprobar el tope de 2 MB. Además, el tipo se toma de la cabecera, sin mirar los bytes. El riesgo es bajo porque el host es de Google.
6. **N7. Detalle de la transferencia:** `ARQUITECTA_TRANSFERIDA` no guarda el estado anterior de la Arquitecta saliente (`estados.md` pide antes → después). Es cosmético.

### Desvíos del plan y de las tareas
- **T047:**
  - El e2e está en `transferir-arquitecta.e2e-spec.ts` y no en `usuarios-estado.e2e-spec.ts`.
  - El rol solo se puede pasar a DISENADOR o ADMINISTRACION (plan §6.1), mientras la spec dice "usuario interno activo".
- **T048:** se sumó el e2e `usuarios-privacidad.e2e-spec.ts`. **T049:** se sumó `percentil.spec.ts`.
- **Plan §4:** la auditoría append-only se hizo con un trigger, no con permisos del rol de la base. Sigue sin anotarse.
- **Sin cambios desde la verificación anterior:**
  - La auditoría se escribe desde los servicios.
  - No hay evento `PermisoCambiado` ni caché de permisos (los dos anotados en §6.1).
  - Las rutas de archivo de T024, T025, T028, T029 y T037 no coinciden con el código.

### Propuestas
- **T050 (N1):** guardar el email de `LOGIN_FALLIDO` como hash, o enmascararlo para Sis en `/auditoria`; e2e en `auditoria.e2e-spec.ts`.
- **T051 (R7):**
  - El token de soporte solo lo obtiene el Sis que hizo la solicitud.
  - Con el token de soporte, se rechaza el acceso si el usuario observado o el Sis ya no están activos.
  - e2e en `soporte.e2e-spec.ts`.
- **T052 (R6):** alta del cliente (registro y Google) y `CLIENTE_ALTA` en una transacción; P2002 → `CUENTA_EXISTENTE` en el alta con Google.
- **T053 (N3):**
  - Releer y actualizar los estados con condición dentro de la transacción de la transferencia.
  - Guardar el estado anterior en el detalle (N7).
  - Probar la transferencia a una persona de Administración que ya tiene 2FA.
  - Cambio de spec en CA-6.5: "la nueva debe tener 2FA activo; si no lo tiene, lo configura al entrar".
- **T054 (N4):** en `PATCH /yo`, `telefono` no puede quedar vacío para clientes y contactos; anotar en el plan que la app debe respetar `datosPendientes`.
- **T055 (N6):** en `FotosGoogle`, leer en streaming con corte a los 2 MB y comprobar los bytes iniciales de la imagen.
- **Riesgos que siguen abiertos sin tarea:** R2 (Resend), R3 (CI de la web) y Constitución VI (PWA, que corresponde a otra spec).

## Ejecución de tests
```
backend  npm test                    122/122 OK (9 archivos)
backend  npm run test:e2e            254/254 OK (23 archivos, Testcontainers, 66 s)
backend  lint / typecheck / build / prettier --check   OK
backend  npm run openapi:exportar    OK (29 rutas), openapi.json sin diferencias
backend  npm run bench:login         OK: p50 315 ms · p95 379 ms · p99 539 ms (10 conexiones, 15 s, 0 errores)
web      npx vitest run              47/47 OK (7 archivos)
web      lint / tsc --noEmit / build OK (16 rutas)
web      npx playwright test         7/7 OK (Pixel 7)
```
