# Verificación 001: Usuarios, acceso y auditoría

- **Fecha:** 2026-12-07 (séptima verificación, después de la Fase 11)
- **Resultado global:** ✅ Cumple. La feature se puede cerrar, con dos observaciones de severidad baja (N24 y N25).
- **Qué se verificó:**
  - Los 46 criterios de aceptación están implementados y probados. CA-8.3 no se puede verificar porque todavía no hay acciones de negocio.
  - T062 a T066 cierran N20, N21, N22, N23 y R2, y todas las suites pasan.
  - Una sonda de concurrencia encontró dos carreras residuales, N24 y N25, ambas en el modo soporte. En las dos, el token sigue protegido porque `jwt.strategy.ts` comprueba el estado de las cuentas en cada request.
- **Código revisado:** backend `af9e574`, web `ceb3c84`.
- **Abreviaturas:** "e2e" es `backend/test/e2e/` y "vis" es `backend/test/visibilidad/`.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `usuarios.service.ts:100-147`; e2e `usuarios-alta:28,52,60,82,95`; Playwright `auth.spec.ts:57` |
| CA-1.2 | ✅ | e2e `usuarios-alta:127`; Playwright `auth.spec.ts:72` |
| CA-1.3 | ✅ (con doble) | e2e `usuarios-alta:145,155`. `LegajosPort` es nulo hasta la spec 010 |
| CA-1.4 | ✅ | e2e `usuarios-alta:165` |
| CA-1.5 | ✅ | `common/privacidad/enmascarar.ts`; vis `enmascarado.spec.ts`; e2e `usuarios-privacidad`, `auditoria:65` |
| CA-2.1 | ✅ (dependencia documentada) | e2e `cuenta-cliente:32` |
| CA-2.2 | ✅ (con doble) | e2e `cuenta-cliente:149,164,216,245`; unit `crear-cliente.spec.ts` |
| CA-2.3 | ✅ | `common/validacion/documento.ts`; e2e `cuenta-cliente:71,98,116,136`; web `fiscales.test.ts` |
| CA-3.1 | ✅ (dependencia documentada) | e2e `login:27` |
| CA-3.2 | ✅ | e2e `login:75,98,113,123`; Playwright `auth.spec.ts:27` |
| CA-3.3 | ✅ | e2e `login:136,146` |
| CA-3.4 | ✅ | `jwt.strategy.ts:42-62`; e2e `login:27,63,169,179,187,212`; Playwright `auth.spec.ts:52` |
| CA-3.5 | ✅ | e2e `login-google:114,204,217,227,251`, `mi-perfil:59`; unit `fotos-externas.spec.ts`; Playwright `completar-datos.spec.ts:4` |
| CA-3.6 | ✅ | e2e `login-google:144,170` |
| CA-4.1 | ✅ | e2e `dosfa:28,43,54,105`; Playwright `auth.spec.ts:35,83` |
| CA-4.2 | ✅ | e2e `dosfa:175,183,196` |
| CA-4.3 | ✅ | e2e `dosfa:209,241` |
| CA-5.1 | ✅ | e2e `recuperar:38,48` |
| CA-5.2 | ✅ | e2e `recuperar:74,84,90` |
| CA-6.1 | ✅ (N20 cerrado) | `usuarios.service.ts:191-200` (`updateMany` condicionado, 409), `:233`; e2e `usuarios-estado:28,51,163` |
| CA-6.2 | ✅ (N20 cerrado) | e2e `usuarios-estado:61,180` (con una baja y un desbloqueo simultáneos, la cuenta nunca queda `ACTIVA` con la baja auditada) |
| CA-6.3 | ✅ (con doble) | e2e `usuarios-estado:77,94` |
| CA-6.4 | ✅ | Guarda dentro de la transacción en `usuarios.service.ts:179-188`; e2e `usuarios-estado:99`; sonda D: 20 de 20 terminan con una sola Arquitecta activa |
| CA-6.5 | ✅ | `usuarios.service.ts:241-358`; e2e `transferir-arquitecta:45,98,131-171,187,214,243,286` (`fin` = ahora); sonda E: 20 de 20 responden 409 si bloquean a la receptora |
| CA-7.1 | ✅ | e2e `mi-perfil:44,90` |
| CA-7.2 | ✅ | e2e `mi-perfil:101,119` |
| CA-7.3 | ✅ | e2e `mi-perfil:131,137,142,166,179` |
| CA-7.4 | ✅ | e2e `mi-perfil:194,211,234` |
| CA-8.1 | ✅ | e2e `contactos-acceso:79,83`; vis `contactos.spec.ts:25` |
| CA-8.2 | ✅ | e2e `contactos-acceso:97-112` (rutas de prueba, N5) |
| CA-8.3 | No verificable | Se cumple por estructura, pero todavía no hay acciones de negocio |
| CA-8.4 | ✅ (regla) | `contacto.ts:19`; vis `contactos.spec.ts:72` |
| CA-9.1 | ✅ | e2e `permisos:56,72,174,189,199` |
| CA-9.2 | ✅ | e2e `permisos:82`; unit `matriz-base.spec.ts` |
| CA-9.3 | ✅ (email; app y push son de la spec 018) | unit `plantillas.spec.ts`; e2e `permisos:105,125` |
| CA-10.1 | ✅ (N22 cerrado) | `auditoria.service.ts:19-22`, `soporte.service.ts:149,198-215`; e2e `auditoria:43-276`, `soporte:531,554,572,590` |
| CA-10.2 | ✅ | e2e `auditoria:301,315,334,364,370,381` |
| CA-10.3 | ✅ | Trigger; e2e `auditoria:395`, `modelo-usuarios:188` |
| CA-11.1 | ✅ | e2e `soporte:52-100,473` (aceptar y rechazar a la vez: un 200 y un 409) |
| CA-11.2 | ✅ (ver N25) | `soporte.service.ts:174-220`, `jwt.strategy.ts:64-112`, `expiracion.ts:16-127`; e2e `soporte:113-454,492` |
| CA-11.3 | ✅ | `jwt.strategy.ts:113-127`; e2e `soporte:217` |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Argon2id, mínimo 10 caracteres | ✅ | e2e `usuarios-alta:112`, `recuperar:111`, `cuenta-cliente:199` |
| Límite de intentos en login, recuperación y 2FA | ✅ | e2e `seguridad:43-91`, `dosfa:272,283,298` |
| Login < 1 s en p95 | ✅ (sin volver a medir) | `npm run bench:login`: la medición anterior dio 381 ms, y la Fase 11 no toca el login |
| Cabeceras y logs sin datos personales | ✅ (R2 cerrado) | `notificador.ts:81-85`: el error lleva solo el status y el cuerpo se cancela; unit `notificador.spec.ts`; e2e `seguridad:102,113` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad en backend | ✅ | La auditoría nueva guarda solo ids y el motivo, sin emails. Ver N25 |
| IV Trazabilidad / estados | ✅ con N24 | N20 y N22 cerrados. N24 deja viva una solicitud `Pendiente` de un Sis bloqueado (`estados.md:124`) |
| V API primero | ✅ | 29 rutas, sin diferencias |
| VI PWA | ⚠️ | Sin manifest ni service worker (otra spec) |
| VIII, IX | ✅ | |
| X Identidad | ✅ | No hay test de las áreas táctiles de 44 px |
| XI Calidad | ✅ | Hay tests de concurrencia y Prettier revisa todo el repo. La web sigue con N5, N16 y sin CI |

## Tareas pendientes / desviaciones

### Cerrados en esta pasada
| Hallazgo | Tarea | Evidencia |
|----------|-------|-----------|
| N20 | T062 | e2e `usuarios-estado:163,180` |
| N21 | T063 | `soporte.service.ts:137,189-195`; orden "rechazar, después expirar" en `usuarios.service.ts:217-229,316-327`; e2e `soporte:473,492,503`; sonda C: 20 de 20 |
| N22 | T064 | e2e `soporte:531-590` |
| N23 | T065 | `.prettierignore`; `ci.yml:35` revisa todo el repo con `prettier --check .` |
| R2 | T066 | `notificador.ts:81-85`; unit `notificador.spec.ts` |

### Hallazgos nuevos

**N24 (bajo, reproducido 19 de 20): `solicitar` no serializa contra el bloqueo del Sis solicitante.**
- `soporte.service.ts:137` bloquea solo la fila del usuario observado.
- Si el Sis se bloquea mientras pide acceso, la solicitud `PENDIENTE` queda viva. Eso contradice `estados.md:124,132`.
- Mientras siga bloqueado, el Sis no puede usar el token. Si lo desbloquean dentro de los 60 minutos, recupera un acceso que el usuario aceptó sobre una solicitud que debía estar rechazada.
- **Propuesta:** dentro de la transacción, leer al solicitante con `FOR SHARE` y exigir que esté `ACTIVA`. Agregar un e2e.

**N25 (bajo, reproducido 2 de 20): aceptar una solicitud pendiente sobre la nueva Arquitecta mientras ocurre la transferencia.**
- La solicitud puede quedar `ACEPTADA` sobre la cuenta, que ya es ARQUITECTA. Es el mismo riesgo que motivó N18.
- **Propuesta:** en `responder`, leer al usuario con `FOR SHARE` y exigir que esté `ACTIVA` antes del `updateMany`. Así la transferencia espera y cierra la solicitud con `PERFIL_CAMBIADO`, o la aceptación ocurre con el perfil nuevo.

**Observación sin número:** `token()` (`soporte.service.ts:234`) marca `EXPIRADA` con un `update` sin condición. El cambio es idempotente, pero conviene pasarlo a `updateMany` condicionado, por consistencia con el resto del módulo.

### Siguen abiertos (fuera de la 001)
- **R3:** la web no tiene CI.
- **N5 y N16:** tests de UI de la web, para la spec 002.
- **Constitución VI:** PWA, de otra spec.

### Estado de las tareas y desvíos
- Las tareas T001 a T066 están todas marcadas. El código de la Fase 11 no se sale del alcance de esas tareas.
- Siguen los desvíos ya conocidos:
  - las rutas de T024, T025, T028, T029 y T037;
  - no hay evento `PermisoCambiado`;
  - la receptora de la transferencia solo puede ser DISENADOR o ADMINISTRACION.

## Ejecución de tests
```
backend  npx prettier --check .     OK
backend  npm run lint (oxlint)      OK, 0 avisos
backend  npm run typecheck          OK
backend  npm run build              OK
backend  npm test                   137/137 OK (12 archivos)
backend  npm run test:e2e           283/283 OK (23 archivos, Testcontainers)
backend  npm run openapi:exportar   OK (29 rutas), sin diferencias
backend  npm run bench:login        no se corrió (la fase no toca el login; antes p95 381 ms)
web      npm run lint               OK
web      npm run typecheck          OK
web      npm test                   48/48 OK (7 archivos)
web      npm run build              OK
web      npx playwright test        7/7 OK (Pixel 7)
sonda    scratchpad (fuera del repo, 20 intentos por caso)
         A  2/20 aceptada sobre la nueva Arquitecta (N25)
         B  19/20 pendiente con el Sis bloqueado (N24)
         C  0/20 con la carrera
         D  0/20 con la carrera
         E  0/20 con la carrera
git      backend y web              limpios
```
