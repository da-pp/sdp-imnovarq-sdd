# Verificación 001: Usuarios, acceso y auditoría

- **Fecha:** 2026-12-07 (cuarta verificación, tras la Fase 8)
- **Resultado global:** ✅ Cumple, con observaciones menores que no bloquean.
  - Los 46 criterios de aceptación están implementados y probados; CA-8.3 sigue sin poder verificarse hasta que haya acciones de negocio.
  - T001 a T058 están hechas.
  - Se cierran N8 a N12 y el desvío del plan §4.
  - Hay un hallazgo nuevo de comportamiento (N13) y tres de documentación o tests (N14 a N16). Ninguno bloquea.
- **Repos verificados:** backend `95ba89d` y web `ceb3c84` (T058), rama `001-usuarios-acceso-auditoria`. Ningún comando dejó cambios en los repos.
- **Verificaciones anteriores:**
  - Primera: ⚠️ Cumple parcialmente. La resolvió la Fase 6.
  - Segunda: ✅ Cumple, con observaciones. La resolvió la Fase 7.
  - Tercera: ✅ Cumple, con observaciones. La resolvió la Fase 8.

## Criterios de aceptación
"e2e" es `backend/test/e2e/` y "vis", `backend/test/visibilidad/`. Las líneas corresponden a `95ba89d`.

| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `usuarios.service.ts:97-140`; e2e `usuarios-alta:28,52,60,82,95`; Playwright `auth.spec.ts:57` |
| CA-1.2 | ✅ | `usuarios.service.ts:103,125-130`; e2e `usuarios-alta:127`; Playwright `auth.spec.ts:72` |
| CA-1.3 | ✅ (con doble) | `usuarios.service.ts:132-133`; e2e `usuarios-alta:145,155`. `LegajosPort` es nulo hasta la spec 010 |
| CA-1.4 | ✅ | `usuarios.service.ts:112-122`; e2e `usuarios-alta:165` |
| CA-1.5 | ✅ | `common/privacidad/enmascarar.ts`, `usuarios.controller.ts:16-23`, `soporte.controller.ts:42`; vis `enmascarado.spec.ts`; e2e `usuarios-privacidad`. `emailHash` con HMAC (`hash.ts:20-25`, `auth.service.ts:92`); e2e `auditoria:65`; unit `seudonimo.spec.ts` |
| CA-2.1 | ✅ (dependencia documentada) | `cuenta-cliente.controller.ts:53-95`; e2e `cuenta-cliente:32`. El destino es `/perfil` hasta la spec 004 |
| CA-2.2 | ✅ (con doble) | `cuenta-cliente.controller.ts:73-74`, `auth.service.ts:319-323`; e2e `cuenta-cliente:149,164,216,245`; unit `crear-cliente.spec.ts`; web `formulario-registro.tsx:67,80,150-157`, vitest `errores.test.ts` |
| CA-2.3 | ✅ | `common/validacion/documento.ts`; e2e `cuenta-cliente:71,98,116,136`; unit `documento.spec.ts`; web `fiscales.test.ts` |
| CA-3.1 | ✅ (dependencia documentada) | e2e `login:27`. El destino es `/perfil` hasta la spec 018 |
| CA-3.2 | ✅ | `auth.service.ts:63-105`, `intentos.service.ts`; e2e `login:75,98,113,123`; Playwright `auth.spec.ts:27` |
| CA-3.3 | ✅ | `auth.service.ts:198-203`; e2e `login:136,146` |
| CA-3.4 | ✅ | `tokens.service.ts`, `jwt.strategy.ts:41-61`; e2e `login:27,63,169,179,187,212`; Playwright `auth.spec.ts:52` |
| CA-3.5 | ✅ | `auth.service.ts:108-187`, `fotos-externas.ts:72-100`, `yo.service.ts:103-111`; e2e `login-google:114,204,217,227,251`, `mi-perfil:59`; unit `fotos-externas.spec.ts`; Playwright `completar-datos.spec.ts:4` |
| CA-3.6 | ✅ | `auth.service.ts:327-375`; e2e `login-google:144,170` |
| CA-4.1 | ✅ | `politicas.ts`, `auth.service.ts:204-229`; e2e `dosfa:28,43,54,105`; Playwright `auth.spec.ts:35,83` |
| CA-4.2 | ✅ | `dosfa.service.ts`; e2e `dosfa:175,183,196` |
| CA-4.3 | ✅ | `dosfa.service.ts:172-200`; e2e `dosfa:209,241` |
| CA-5.1 | ✅ | `recuperacion.service.ts:63-77`; e2e `recuperar:38,48` |
| CA-5.2 | ✅ | `recuperacion.service.ts:81-97`; e2e `recuperar:74,84,90` |
| CA-6.1 | ✅ | `usuarios.service.ts:143-202`, `jwt.strategy.ts:46-53`; e2e `usuarios-estado:28,51` |
| CA-6.2 | ✅ | `usuarios.service.ts:50-54`; e2e `usuarios-estado:61` |
| CA-6.3 | ✅ (con doble) | `usuarios.service.ts:167-178`; e2e `usuarios-estado:77,94`. `TareasAbiertasPort` devuelve `[]` hasta la spec 007 |
| CA-6.4 | ✅ | `usuarios.service.ts:157-166`, índice `una_arquitecta_activa`; e2e `usuarios-estado:99`, `modelo-usuarios:85` |
| CA-6.5 | ✅ | `usuarios.service.ts:208-304`; e2e `transferir-arquitecta:45,98,110-161,171,187`. Solo DISENADOR o ADMINISTRACION como receptora (desvío anotado en el plan) |
| CA-7.1 | ✅ | `yo.service.ts:39-47`; e2e `mi-perfil:44,90` |
| CA-7.2 | ✅ | `yo.service.ts:122-145`; e2e `mi-perfil:101,119` |
| CA-7.3 | ✅ | `yo.service.ts:149-185`; e2e `mi-perfil:131,137,142,166,179` |
| CA-7.4 | ✅ | `yo.service.ts:189-230`; e2e `mi-perfil:194,211,234` |
| CA-8.1 | ✅ | `permisos.guard.ts:36-51`, `alcance/contacto.ts:13-25`; e2e `contactos-acceso:79,83`; vis `contactos.spec.ts:25` |
| CA-8.2 | ✅ | e2e `contactos-acceso:97,102,107,112`, con rutas de prueba (N5). El recorte por cliente es de la spec 002 |
| CA-8.3 | ➖ No verificable | Se cumple por estructura: el contacto es su propio usuario y la auditoría guarda su id. Todavía no hay acciones de negocio |
| CA-8.4 | ✅ (regla) | `contacto.ts:19`; vis `contactos.spec.ts:72` |
| CA-9.1 | ✅ | `permisos.service.ts`; e2e `permisos:56,72,174,189,199` |
| CA-9.2 | ✅ | `matriz-base.ts`; e2e `permisos:82`; unit `matriz-base.spec.ts` |
| CA-9.3 | ✅ (email; app y push son de la spec 018) | `plantillas.ts`, `permisos.service.ts:150-175`; unit `plantillas.spec.ts`; e2e `permisos:105,125` |
| CA-10.1 | ✅ (alcance de la 001) | `auditoria.service.ts:7-26` (19 acciones, con `SOPORTE_EXPIRADA`); e2e `auditoria:43-276`, `soporte:239` |
| CA-10.2 | ✅ | `auditoria.controller.ts:51-93`; e2e `auditoria:301,315,334,364,370,381` |
| CA-10.3 | ✅ | Trigger de la migración y ninguna ruta de escritura; e2e `auditoria:395`, `modelo-usuarios:188` |
| CA-11.1 | ✅ | `soporte.service.ts:122-158`; e2e `soporte:52-100` |
| CA-11.2 | ✅ (ver N13) | `soporte.service.ts:114-120,161-195`, `jwt.strategy.ts:63-108,143-169`; e2e `soporte:113,119,136,204,257,271,286` |
| CA-11.3 | ✅ | `jwt.strategy.ts:109-123`; e2e `soporte:217` |

**Por requisito:**
- Se cumplen RF-1 a RF-11.
- RF-2, RF-3, RF-8 y RF-9 tienen dependencias documentadas (specs 002, 004 y 018).

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Argon2id, mínimo 10 caracteres | ✅ | `contrasenas.ts`, `esquemas.ts`; e2e `usuarios-alta:112`, `recuperar:111`, `cuenta-cliente:199` |
| Límite de requests en login, recuperación y 2FA | ✅ | Por IP, por email y por desafío 2FA; e2e `seguridad:43-91`, `dosfa:272,283,298` |
| Login < 1 s en p95 | ✅ | `npm run bench:login`: **p95 376 ms** (p50 319, p99 488; 463 pedidos, 0 errores). Medición local, sin 2FA |
| Cabeceras y logs sin datos personales | ✅ con R2 abierto | e2e `seguridad:102,113`. `notificador.ts:82` sigue incluyendo el cuerpo de la respuesta de Resend en el error |
| Configuración de producción | ✅ | `config/entorno.ts:8-18`: `CIFRADO_CLAVE` es obligatoria y de ella sale la clave del HMAC; unit `entorno.spec.ts` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad en backend | ✅ | N8 cerrado (HMAC con clave del servidor) |
| IV Trazabilidad | ✅ con observación | N9 cerrado (`estados.md:125,130`, auditado). Ver N13 |
| V API primero | ✅ | openapi.json sin diferencias (29 rutas) |
| VI Mobile-first / PWA | ⚠️ | Playwright en Pixel 7, pero todavía sin manifest ni service worker (otra spec) |
| VIII Configurable | ✅ | Matriz editable |
| IX Almacenamiento intercambiable | ✅ | La foto pasa por `AlmacenamientoPort` |
| X Identidad | ✅ | No hay test de las áreas táctiles de 44 px |
| XI Calidad | ⚠️ | El backend está bien cubierto. La web sumó un solo test unitario; N5 y N16 siguen abiertos |

## Tareas pendientes / desviaciones

### Hallazgos anteriores
| # | Estado | Nota |
|---|---|---|
| N8, N9, N10, N11, N12 | ✅ Cerrados | T056 a T058 y documentación |
| Desvío del plan §4 (trigger append-only) | ✅ Anotado | `plan.md:147` |
| R2: el error de Resend incluye el cuerpo de la respuesta | ❌ Abierto | `notificaciones-basicas/notificador.ts:82` |
| R3: CI de la web | ⚠️ Parcial | El backend tiene CI; la web no tiene `.github/` |
| N5: tests más acotados que su nombre | ❌ Abierto | |

### Hallazgos nuevos
1. **N13 (Constitución IV, CA-11.2; menor): la expiración anticipada se aplica recién cuando el Sis vuelve a usar el token.**
   - Bloquear, dar de baja o transferir (`usuarios.service.ts:143-304`) no cierra las solicitudes de soporte. Solo lo hace `jwt.strategy.ts:92-107`, en el siguiente acceso.
   - El acceso queda cortado de inmediato, así que no hay fuga de datos.
   - Pero si el Sis no vuelve a entrar:
     - la solicitud sigue `ACEPTADA` hasta los 60 minutos;
     - después vence sin `SOPORTE_EXPIRADA`;
     - `fin` no refleja el momento del bloqueo.
   - Esto no coincide con lo que dice `estados.md:125,130`.
   - Los e2e cambian el estado directamente con Prisma, sin pasar por las rutas reales.
2. **N14 (documentación, `plan.md:146`).**
   - El plan no dice que, fuera de producción, la clave del HMAC sale de `JWT_ACCESS_SECRET`.
   - "Si se rota `CIFRADO_CLAVE` solo se pierde la correlación" no es exacto: también invalida los secretos TOTP cifrados con esa clave.
3. **N15 (cosmético).**
   - `SOPORTE_EXPIRADA` no figura en la lista de acciones del plan (`plan.md:134,148`).
   - El nombre del test `cuenta-cliente:245` ya no describe lo que comprueba.
   - Falta un test de que `SOPORTE_EXPIRADA` se registra una sola vez con requests repetidos.
   - La matriz de trazabilidad (`tasks.md:96`) no lista T058 en RF-3.
4. **N16 (Constitución XI, web):** el link "Iniciar sesión" del alta con Google no tiene test de componente; solo está probado `esCuentaExistente`.

### Desvíos
- T056 a T058 coinciden con tasks.md, con el plan §6.1 y con `estados.md`. No hay código fuera de alcance.
- Siguen igual que antes:
  - las rutas de T024, T025, T028, T029 y T037 no coinciden con el código;
  - no hay evento `PermisoCambiado` (anotado en §6.1);
  - la transferencia solo admite DISENADOR o ADMINISTRACION.

### Propuestas
- **T059 (N13):**
  - Mover la expiración anticipada a `SoporteService`.
  - Invocarla en la misma transacción que bloquear, dar de baja y transferir, para las solicitudes `ACEPTADA` de la cuenta afectada, sea la observada o la solicitante.
  - Mantener la comprobación de `jwt.strategy.ts` como red de seguridad.
  - Probarlo con un e2e por la ruta real, sin volver a usar el token.
  - Agregar un test de que se registra una sola vez (N15).
  - *Alternativa, solo documentación:* precisar en `estados.md` que se detecta en el siguiente acceso.
- **Solo documentación:**
  - Precisar §6.1 (N14).
  - Sumar `SOPORTE_EXPIRADA` a la lista de acciones del plan.
  - Agregar T058 a RF-3 en la matriz.
  - Renombrar el test `cuenta-cliente:245` (N15).
- **Para una tarea de tests de la web (N5 + N16):** tests de componente de `FormularioRegistro` (link ante 409 con Google y validación del documento) y Playwright del flujo Google → completar datos.
- **Siguen abiertos sin tarea:** R2, R3 y la Constitución VI (PWA, otra spec).

## Ejecución de tests
```
backend  npm test                    136/136 OK (11 archivos)
backend  npm run test:e2e            264/264 OK (23 archivos, Testcontainers, 70 s)
backend  lint / typecheck / build / prettier --check   OK
backend  npm run openapi:exportar    OK (29 rutas), openapi.json sin diferencias
backend  npm run bench:login         OK: p50 319 ms · p95 376 ms · p99 488 ms (463 pedidos, 0 errores)
web      npx vitest run              48/48 OK (7 archivos)
web      lint / tsc --noEmit / build OK (16 rutas)
web      npx playwright test         7/7 OK (Pixel 7)
```
