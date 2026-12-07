# Verificación 001: Usuarios, acceso y auditoría

- **Fecha:** 2026-12-07 (quinta verificación, tras la Fase 9)
- **Resultado global:** ⚠️ Cumple, con dos defectos de T059 que conviene corregir antes de cerrar la feature.
  - Los 46 criterios de aceptación están implementados y probados (CA-8.3 sigue sin poder verificarse).
  - T001 a T059 están hechas. Se cerraron N13 y N14, y N15 casi entero.
  - Hay un hallazgo nuevo de severidad media en T059 (N17). Escribe registros de auditoría falsos que después no se pueden corregir.
  - Hay otro de severidad menor a media (N18).
  - Los dos se confirmaron con una prueba de sonda.
- **Repos verificados:** backend `ffbcfd0`, web `ceb3c84`, sdd `794a81b`, en la rama `001-usuarios-acceso-auditoria`. Ningún comando dejó cambios en los repos.
- **Verificaciones anteriores:**
  - Primera: ⚠️ (Fase 6).
  - Segunda: ✅ con observaciones (Fase 7).
  - Tercera: ✅ con observaciones (Fase 8).
  - Cuarta: ✅ con observaciones menores (Fase 9).

## Criterios de aceptación
"e2e" es `backend/test/e2e/` y "vis", `backend/test/visibilidad/`. Las líneas corresponden a `ffbcfd0`.

| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `usuarios.service.ts:100-144`; e2e `usuarios-alta:28,52,60,82,95`; Playwright `auth.spec.ts:57` |
| CA-1.2 | ✅ | e2e `usuarios-alta:127`; Playwright `auth.spec.ts:72` |
| CA-1.3 | ✅ (con doble) | e2e `usuarios-alta:145,155`. `LegajosPort` es nulo hasta la spec 010 |
| CA-1.4 | ✅ | e2e `usuarios-alta:165` |
| CA-1.5 | ✅ | `common/privacidad/enmascarar.ts`, `soporte.service.ts:39-51`; vis `enmascarado.spec.ts`; e2e `usuarios-privacidad`, `auditoria:65` |
| CA-2.1 | ✅ (dependencia documentada) | e2e `cuenta-cliente:32`. El destino es `/perfil` hasta la spec 004 |
| CA-2.2 | ✅ (con doble) | e2e `cuenta-cliente:149,164,216,245`; unit `crear-cliente.spec.ts`; vitest `errores.test.ts` |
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
| CA-6.1 | ✅ | `usuarios.service.ts:147-214` (también cierra el modo soporte), `jwt.strategy.ts:47-53`; e2e `usuarios-estado:28,51`, `soporte:326` |
| CA-6.2 | ✅ | e2e `usuarios-estado:61`, `soporte:350` |
| CA-6.3 | ✅ (con doble) | e2e `usuarios-estado:77,94`. `TareasAbiertasPort` devuelve `[]` |
| CA-6.4 | ✅ | `usuarios.service.ts:178-187`; e2e `usuarios-estado:99`, `modelo-usuarios:85` |
| CA-6.5 | ⚠️ (N18) | `usuarios.service.ts:220-320`; e2e `transferir-arquitecta:45,98,110-161,171,187,213`. Un token de soporte que observa a la nueva Arquitecta sigue valiendo y pasa a mostrar su vista |
| CA-7.1 | ✅ | e2e `mi-perfil:44,90` |
| CA-7.2 | ✅ | e2e `mi-perfil:101,119` |
| CA-7.3 | ✅ | e2e `mi-perfil:131,137,142,166,179` |
| CA-7.4 | ✅ | e2e `mi-perfil:194,211,234` |
| CA-8.1 | ✅ | e2e `contactos-acceso:79,83`; vis `contactos.spec.ts:25` |
| CA-8.2 | ✅ | e2e `contactos-acceso:97-112` (rutas de prueba, N5) |
| CA-8.3 | ➖ No verificable | Se cumple por estructura; todavía no hay acciones de negocio |
| CA-8.4 | ✅ (regla) | `contacto.ts:19`; vis `contactos.spec.ts:72` |
| CA-9.1 | ✅ | e2e `permisos:56,72,174,189,199` |
| CA-9.2 | ✅ | e2e `permisos:82`; unit `matriz-base.spec.ts` |
| CA-9.3 | ✅ (email; app y push son de la spec 018) | unit `plantillas.spec.ts`; e2e `permisos:105,125` |
| CA-10.1 | ✅ | `auditoria.service.ts:19`; e2e `auditoria:43-276`, `soporte:239-253,326` |
| CA-10.2 | ✅ | e2e `auditoria:301,315,334,364,370,381` |
| CA-10.3 | ✅ | Trigger; e2e `auditoria:395`, `modelo-usuarios:188`. Por eso N17 importa: un registro equivocado no se puede corregir |
| CA-11.1 | ✅ | e2e `soporte:52-100` |
| CA-11.2 | ⚠️ (N17, N18) | `soporte.service.ts:114-195`, `jwt.strategy.ts:64-112`, `soporte/expiracion.ts`; e2e `soporte:113,119,136,204,271,286,326,350,366` |
| CA-11.3 | ✅ | `jwt.strategy.ts:113-127`; e2e `soporte:217` |

**Por requisito:**
- Se cumplen RF-1 a RF-5 y RF-7 a RF-10.
- RF-6 (CA-6.5) y RF-11 (CA-11.2) se cumplen con los defectos N17 y N18.
- RF-2, RF-3, RF-8 y RF-9 tienen dependencias documentadas.

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Argon2id, mínimo 10 caracteres | ✅ | e2e `usuarios-alta:112`, `recuperar:111`, `cuenta-cliente:199` |
| Límite de requests en login, recuperación y 2FA | ✅ | e2e `seguridad:43-91`, `dosfa:272,283,298` |
| Login < 1 s en p95 | ✅ | `npm run bench:login`: **p95 381 ms** (p50 317, p99 535; 466 pedidos, 0 errores). Medición local, sin 2FA |
| Cabeceras y logs sin datos personales | ✅ con R2 abierto | e2e `seguridad:102,113`. `notificador.ts:82` sigue incluyendo el cuerpo de la respuesta de Resend en el error |
| Configuración de producción | ✅ | `config/entorno.ts`; respaldo a `JWT_ACCESS_SECRET` documentado en `plan.md:146` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad en backend | ⚠️ | N18: un consentimiento dado como Diseñador o Administración puede terminar mostrando la vista de la Arquitecta |
| IV Trazabilidad | ⚠️ | N17: se reescribe `fin` y se audita un `SOPORTE_EXPIRADA` que no ocurrió, en una tabla de solo agregado |
| V API primero | ✅ | openapi.json sin diferencias (29 rutas) |
| VI Mobile-first / PWA | ⚠️ | Sin manifest ni service worker (otra spec) |
| VIII Configurable | ✅ | |
| IX Almacenamiento intercambiable | ✅ | |
| X Identidad | ✅ | No hay test de las áreas táctiles de 44 px |
| XI Calidad | ⚠️ | El backend está bien cubierto; a T059 le faltan los casos de N17 y N18. La web sigue con N5 y N16 |

## Tareas pendientes / desviaciones

### Hallazgos anteriores
| # | Estado | Nota |
|---|---|---|
| N13 | ✅ Cerrado | T059 |
| N14 | ✅ Cerrado | `plan.md:146` |
| N15 | ✅ Casi cerrado | Falta un test de "una sola vez" que pase por la red de seguridad de `jwt.strategy.ts`, con requests en paralelo |
| N16, N5 | ❌ Abiertos | Tests de interfaz de la web; propuestos para la spec 002 |
| R2 | ❌ Abierto | `notificaciones-basicas/notificador.ts:82` |
| R3 | ⚠️ Parcial | La web no tiene CI |

### Hallazgos nuevos
1. **N17 (Constitución IV, CA-11.2; medio): T059 reescribe `fin` de solicitudes que ya vencieron por tiempo.**
   - El vencimiento a los 60 minutos es perezoso: la fila sigue `ACEPTADA` hasta que alguien la consulta o usa el token.
   - `expiracion.ts:28-41` no filtra `fin > ahora`.
   - Por eso, si se bloquea la cuenta días después, la solicitud pasa a `EXPIRADA` con `fin` en el momento del bloqueo y se audita un `SOPORTE_EXPIRADA` que no ocurrió.
   - Sonda, con el reloj 3 días adelante: `fin` pasó de `2026-12-07T17:08` a `2026-12-10T16:08`, con 1 registro de auditoría.
   - El historial muestra un acceso de casi 3 días y no se puede corregir.
2. **N18 (CA-6.5, CA-11.2, Constitución II; menor a medio): la transferencia no cierra el modo soporte sobre la nueva Arquitecta.**
   - `usuarios.service.ts:295` solo cierra las solicitudes de la saliente.
   - Con un token que observaba a un Diseñador, después de la transferencia `GET /yo` devuelve 200 con `perfil: ARQUITECTA` y la solicitud sigue `ACEPTADA` (confirmado con la sonda).
3. **N19 (a decidir): las solicitudes `PENDIENTE` sobreviven al bloqueo.** Si después se desbloquea la cuenta, se puede aceptar una solicitud vieja.

### Desvíos
- T059 coincide con tasks.md, con el plan §6.1 y con `estados.md`. No hay código fuera de alcance.
- Los desvíos anteriores siguen igual:
  - las rutas de T024, T025, T028, T029 y T037;
  - no hay evento `PermisoCambiado`;
  - la receptora de la transferencia solo puede ser DISENADOR o ADMINISTRACION.

### Propuestas
- **T060 (N17, N18, N15):**
  - En `expirarSolicitudesDe`, considerar solo las solicitudes con `fin > ahora`; las ya vencidas no se tocan.
  - En `transferirArquitecta`, cerrar también las solicitudes `ACEPTADA` en las que la nueva Arquitecta es la observada, con el motivo nuevo `PERFIL_CAMBIADO`.
    - Documentarlo en `estados.md` ("… o el usuario observado cambia de perfil") y en el plan §6.1.
  - e2e:
    - bloquear una cuenta con una solicitud vencida: `fin` no cambia y no hay `SOPORTE_EXPIRADA`;
    - transferir a una persona observada: el token deja de valer;
    - dos requests en paralelo por la red de seguridad: un solo `SOPORTE_EXPIRADA`.
- **N19, decisión:**
  - *Opción recomendada:* al dejar de estar activa la cuenta (observada o solicitante), sus solicitudes `PENDIENTE` pasan a `RECHAZADA`, en la misma transacción. Hay que agregar la transición en `estados.md`.
  - *Opción alternativa:* dejar explícito en `estados.md` que se mantienen.
- **Siguen abiertos sin tarea:**
  - R2 y R3;
  - N5 y N16, para la spec 002;
  - Constitución VI (PWA, otra spec).

## Ejecución de tests
```
backend  npm test                    136/136 OK (11 archivos)
backend  npm run test:e2e            268/268 OK (23 archivos, Testcontainers, 69 s)
backend  lint / typecheck / build / prettier --check   OK
backend  npm run openapi:exportar    OK (29 rutas), openapi.json sin diferencias
backend  npm run bench:login         OK: p50 317 ms · p95 381 ms · p99 535 ms (466 pedidos, 0 errores)
web      npx vitest run              48/48 OK (7 archivos)
web      lint / tsc --noEmit / build OK (16 rutas)
web      npx playwright test         7/7 OK (Pixel 7)
sonda    (fuera del repo)            confirma N17 y N18
```
