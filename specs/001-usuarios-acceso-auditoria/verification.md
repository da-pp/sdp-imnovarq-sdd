# Verificación 001: Usuarios, acceso y auditoría

- **Fecha:** 2026-12-07 (sexta verificación, después de la Fase 10)
- **Resultado global:** ⚠️ Cumple con observaciones.
  - Los 46 criterios de aceptación están implementados y probados. CA-8.3 sigue sin poder verificarse.
  - Quedaron cerrados N15, N17 y N18 (T060) y N19, con la decisión de rechazo automático (T061).
  - Hay un defecto medio anterior a estas fases, N20, que conviene corregir antes de cerrar: `cambiarEstado` no actualiza con condición. Una sonda lo reprodujo 15 de 15 veces.
  - Hay tres hallazgos menores: N21, N22 y N23.
- **Código revisado:**
  - backend `b8c5a3c`
  - web `ceb3c84`
  - sdd `d25e72a`

"e2e" es `backend/test/e2e/` y "vis" es `backend/test/visibilidad/`. Las líneas corresponden a `b8c5a3c`.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `usuarios.service.ts:100-147`; e2e `usuarios-alta:28,52,60,82,95`; Playwright `auth.spec.ts:57` |
| CA-1.2 | ✅ | e2e `usuarios-alta:127`; Playwright `auth.spec.ts:72` |
| CA-1.3 | ✅ (con doble) | e2e `usuarios-alta:145,155`; `LegajosPort` es nulo hasta la spec 010 |
| CA-1.4 | ✅ | e2e `usuarios-alta:165` |
| CA-1.5 | ✅ | `common/privacidad/enmascarar.ts`, `soporte.service.ts:38-51`; vis `enmascarado.spec.ts`; e2e `usuarios-privacidad`, `auditoria:65` |
| CA-2.1 | ✅ (dependencia documentada) | e2e `cuenta-cliente:32` |
| CA-2.2 | ✅ (con doble) | e2e `cuenta-cliente:149,164,216,245`; unit `crear-cliente.spec.ts`; web `errores.test.ts` |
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
| CA-6.1 | ⚠️ (N20) | `usuarios.service.ts:150-224`, `jwt.strategy.ts:47-53`; e2e `usuarios-estado:28,51`, `soporte:326,395`. Funciona en uso secuencial. Con dos bloqueos simultáneos, la auditoría registra dos `USUARIO_BLOQUEO` |
| CA-6.2 | ⚠️ (N20) | e2e `usuarios-estado:61`, `soporte:350,414`. Una baja y un desbloqueo simultáneos dejan la cuenta `ACTIVA` con `USUARIO_BAJA` auditado (sonda: 15 de 15) |
| CA-6.3 | ✅ (con doble) | e2e `usuarios-estado:77,94`; `TareasAbiertasPort` devuelve `[]` |
| CA-6.4 | ✅ (riesgo teórico, N20) | `usuarios.service.ts:164-173`; e2e `usuarios-estado:99`, `modelo-usuarios:85`. Transferir y bloquear a la receptora al mismo tiempo no se reprodujo (0 de 10) |
| CA-6.5 | ✅ | `usuarios.service.ts:230-347`: saliente `:306-316`, nueva con `PERFIL_CAMBIADO` `:318-324`; e2e `transferir-arquitecta:45,98,131-171,187,214,243,286` |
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
| CA-10.1 | ✅ (ver N22) | `auditoria.service.ts:7-27`; e2e `auditoria:43-276`, `soporte:217,326,395,430,454` |
| CA-10.2 | ✅ | e2e `auditoria:301,315,334,364,370,381` |
| CA-10.3 | ✅ | Trigger; e2e `auditoria:395`, `modelo-usuarios:188`. Por eso importa la duplicación de N20: un registro duplicado no se puede borrar |
| CA-11.1 | ✅ | e2e `soporte:52-100` |
| CA-11.2 | ✅ | `soporte.service.ts:140-195`, `jwt.strategy.ts:64-112`, `soporte/expiracion.ts:16-80`; e2e `soporte:113,119,136,204,271,286,326,350,430,454`, `transferir-arquitecta:243` |
| CA-11.3 | ✅ | `jwt.strategy.ts:113-127`; e2e `soporte:217` |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Argon2id, mínimo 10 caracteres | ✅ | e2e `usuarios-alta:112`, `recuperar:111`, `cuenta-cliente:199` |
| Límite de intentos en login, recuperación y 2FA | ✅ | e2e `seguridad:43-91`, `dosfa:272,283,298` |
| Login < 1 s en p95 | ✅ (no se volvió a medir) | `npm run bench:login`. La medición anterior dio p95 = 381 ms y esta fase no toca el login |
| Cabeceras y logs sin datos personales | ✅, con R2 abierto | e2e `seguridad:102,113`. `notificador.ts:82` todavía incluye el cuerpo de la respuesta de Resend en el error |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad en backend | ✅ | N18 cerrado |
| IV Trazabilidad / estados | ⚠️ | N17 cerrado. Abiertos: N20 (auditoría duplicada y `Baja → Activa` con requests simultáneos, aunque `estados.md:114` dice que `Baja` es final) y N22 (el rechazo manual no se audita) |
| V API primero | ✅ | `openapi:exportar`: 29 rutas, sin diferencias |
| VI PWA | ⚠️ | Sin manifest ni service worker (otra spec) |
| VIII, IX | ✅ | |
| X Identidad | ✅ | No hay test de las áreas táctiles de 44 px |
| XI Calidad | ⚠️ | Falta un test de concurrencia de `cambiarEstado` (N20). La web sigue con N5 y N16 |

## Tareas pendientes / desviaciones

**Cerrados en esta pasada**

| Hallazgo | Cómo se cerró | Evidencia |
|---|---|---|
| N15 | Una sola auditoría con requests en paralelo | e2e `soporte:454` |
| N17 | Las solicitudes ya vencidas conservan su `fin` y no se auditan | `expiracion.ts:44-47`; e2e `soporte:430` |
| N18 | La transferencia cierra el soporte sobre la nueva Arquitecta | `usuarios.service.ts:318-324`; e2e `transferir-arquitecta:243` |
| N19 | Rechazo automático de las pendientes, coherente con `estados.md:124,132` | `expiracion.ts:87-127`; e2e `soporte:395,414`, `transferir-arquitecta:286` |

**Hallazgos nuevos**

**N20 (medio, anterior a esta fase): `cambiarEstado` actualiza sin condición de estado.**
- **Evidencia:**
  - El estado se lee fuera de la transacción (`usuarios.service.ts:156-163`).
  - El update no tiene condición: `tx.usuario.update({ where: { id } })` (`:189-192`).
- **Sonda** (desde el scratchpad, con los helpers e2e y Testcontainers):
  - Dos bloqueos simultáneos dejaron dos `USUARIO_BLOQUEO` en 15 de 15 intentos.
  - Una baja y un desbloqueo simultáneos dejaron la cuenta `ACTIVA` con `USUARIO_BAJA` auditado en 15 de 15.
  - Transferir y bloquear a la receptora al mismo tiempo no se reprodujo (0 de 10).
- **Propuesta (T062):**
  - Cambiar a un `updateMany` condicionado por `estado` y `perfil` dentro de la transacción; si no actualiza exactamente una fila, devolver `409 TRANSICION_INVALIDA`.
  - Mover la guarda de `ULTIMA_ARQUITECTA` adentro de la transacción.
  - Agregar tests de concurrencia.

**N21 (bajo, teórico): `SoporteService.responder` y `solicitar` también leen y después escriben sin condición.**
- **Evidencia:**
  - `responder` (`soporte.service.ts:141-156`) puede pasar una solicitud de `RECHAZADA` a `ACEPTADA` si coincide con un rechazo automático.
  - `solicitar` (`:123-130`) puede crear una `PENDIENTE` sobre una cuenta que se acaba de bloquear.
- **Impacto acotado:** la sonda dio 0 de 15, y la red de seguridad de `jwt.strategy.ts` impide usar el token.
- **Propuesta:**
  - En `responder`: `updateMany` condicionado a `PENDIENTE`; si no actualiza nada, devolver 409.
  - En `solicitar`: crear dentro de una transacción que vuelva a leer el estado de la cuenta.

**N22 (menor): auditoría asimétrica del soporte.**
- **Evidencia:**
  - Solo se audita el rechazo automático (`expiracion.ts:108-124`).
  - La creación, la aceptación y el rechazo manual no se auditan (`soporte.service.ts:122-158`).
  - El plan lo deja explícito (`plan.md:148`), pero no cumple "cada cambio de estado guarda usuario, fecha" (`estados.md:3`).
- **Propuesta:** auditar `SOPORTE_SOLICITADA`, `SOPORTE_ACEPTADA` y `SOPORTE_RECHAZADA` (con `automatica: false`), o documentar la exclusión en `estados.md`.

**N23 (menor, herramientas): `npx prettier --check .` falla con 113 archivos.**
- **Evidencia:**
  - 98 están en `.agents/` y `.claude/`, porque no hay `.prettierignore`.
  - Unos 13 son archivos de la raíz: tablas Markdown y CRLF en la copia de trabajo.
  - `src`, `test` y `prisma`, que es el alcance que revisa la CI, pasan.
- **Propuesta:** agregar un `.prettierignore` y formatear los archivos de la raíz.

**Observaciones sin número**
- `transferir-arquitecta:243` no comprueba que `fin` = ahora en la solicitud que se cierra por `PERFIL_CAMBIADO`.
- Las solicitudes `PENDIENTE` sobre la nueva Arquitecta sobreviven a la transferencia. Es coherente con `estados.md:132`, pero conviene decidirlo explícitamente.

**Siguen abiertos**

| Pendiente | Estado | Detalle |
|---|---|---|
| R2 | ❌ Abierto | `notificaciones-basicas/notificador.ts:82` incluye el cuerpo de la respuesta de Resend en el error |
| R3 | ⚠️ Parcial | La web no tiene CI |
| N5, N16 | ❌ Abiertos | Tests de UI de la web, propuestos para la spec 002 |
| Constitución VI | ⚠️ | PWA, otra spec |

**Desvíos ya conocidos** (sin cambios)
- Rutas de T024, T025, T028, T029 y T037.
- No hay evento `PermisoCambiado`.
- La receptora de la transferencia solo puede ser DISENADOR o ADMINISTRACION.

Las tareas T001 a T061 están todas marcadas.

## Ejecución de tests
```
backend  npx prettier --check .        FALLA: 113 archivos (N23); el alcance de la CI (src, test) pasa
backend  npm run lint (oxlint)         OK, 0 avisos
backend  npm run typecheck             OK
backend  npm run build                 OK
backend  npm test                      136/136 OK (11 archivos)
backend  npm run test:e2e              274/274 OK (23 archivos, Testcontainers)
backend  npm run openapi:exportar      OK (29 rutas), sin diferencias
backend  npm run bench:login           no se corrió (la fase no toca el login; antes p95 381 ms)
web      npm run lint                  OK
web      npm run typecheck             OK
web      npm test (vitest)             48/48 OK (7 archivos)
web      npm run build                 OK
web      npx playwright test           7/7 OK (Pixel 7)
sonda    scratchpad, fuera del repo    A 15/15 doble USUARIO_BLOQUEO · B 15/15 ACTIVA tras BAJA · C 0/15 · D 0/10
git      backend y web                 limpios después de todos los comandos
```
