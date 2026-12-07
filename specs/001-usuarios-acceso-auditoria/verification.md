# Verificación 001: Usuarios, acceso y auditoría

- **Fecha:** 2026-12-07 (tercera verificación, tras la Fase 7)
- **Resultado global:** ✅ Cumple, con observaciones que no bloquean.
  - Todos los criterios de aceptación están implementados y tienen tests que pasan.
  - Las tareas T050 a T055 están hechas y probadas.
  - Se cierran R6, R7, N1, N3, N4, N6 y N7.
  - Hay tres hallazgos nuevos menores (N8 a N10) y dos detalles (N11, N12).
  - **Antes de producción** conviene resolver N8 y N9.
- **Repos verificados:** backend `ba745af` (T055) y web `e93810f` (T052), rama `001-usuarios-acceso-auditoria`. Ningún comando dejó cambios en los repos.
- **Verificaciones anteriores:**
  - Primera: ⚠️ Cumple parcialmente. Se resolvió con la Fase 6.
  - Segunda: ✅ Cumple, con observaciones. Se resolvió con la Fase 7.

## Criterios de aceptación
"e2e" es `backend/test/e2e/` y "vis", `backend/test/visibilidad/`. Las líneas corresponden a `ba745af`.

| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `usuarios.service.ts:97-140`; e2e `usuarios-alta:28,52,60,82,95`; Playwright `auth.spec.ts:57` |
| CA-1.2 | ✅ | `usuarios.service.ts:103,125-130`; e2e `usuarios-alta:127`; Playwright `auth.spec.ts:72` |
| CA-1.3 | ✅ (con doble) | `usuarios.service.ts:132-133`; e2e `usuarios-alta:145,155`. `LegajosPort` es nulo hasta la spec 010 |
| CA-1.4 | ✅ | `usuarios.service.ts:112-122`; e2e `usuarios-alta:165` |
| CA-1.5 | ✅ (ver N8) | `common/privacidad/enmascarar.ts`, `usuarios.controller.ts:16-23`, `soporte.controller.ts:42`; vis `enmascarado.spec.ts`; e2e `usuarios-privacidad`. En `LOGIN_FALLIDO` se guarda `emailHash` (T050; e2e `auditoria:65`) |
| CA-2.1 | ✅ (dependencia documentada) | `cuenta-cliente.controller.ts:53-95`, `auth.service.ts:275`; e2e `cuenta-cliente:32`. El destino es `/perfil` hasta la spec 004 (D-018) |
| CA-2.2 | ✅ (con doble; ver N10) | `cuenta-cliente.controller.ts:73-74`, P2002 en `auth.service.ts:305-309`; e2e `cuenta-cliente:149,164,216` |
| CA-2.3 | ✅ | `common/validacion/documento.ts`; e2e `cuenta-cliente:71,98,116,136`; unit `documento.spec.ts`; web vitest `fiscales.test.ts`. El guardado es de la spec 002 |
| CA-3.1 | ✅ (dependencia documentada) | e2e `login:27`. El destino es `/perfil` hasta la spec 018 |
| CA-3.2 | ✅ | `auth.service.ts:51-90`, `intentos.service.ts`; e2e `login:75,98,113,123`; Playwright `auth.spec.ts:27` |
| CA-3.3 | ✅ | `auth.service.ts:180-190`; e2e `login:136,146` |
| CA-3.4 | ✅ | `tokens.service.ts`, `jwt.strategy.ts:41-61`; e2e `login:27,63,169,179,187,212`; Playwright `auth.spec.ts:52` |
| CA-3.5 | ✅ (ver N5) | `auth.service.ts:95-178`, `fotos-externas.ts` (T055), `yo.service.ts:103-111` (T054); web `/completar-datos`. e2e `login-google:114,204,217,227,251`, `mi-perfil:59`; unit `fotos-externas.spec.ts`; Playwright `completar-datos.spec.ts:4` |
| CA-3.6 | ✅ | `auth.service.ts:314-370`; e2e `login-google:144,170` |
| CA-4.1 | ✅ | `politicas.ts`, `auth.service.ts:191-215`; e2e `dosfa:28,43,54,105`; Playwright `auth.spec.ts:35,83` |
| CA-4.2 | ✅ | `dosfa.service.ts`; e2e `dosfa:175,183,196` |
| CA-4.3 | ✅ | `dosfa.service.ts:172-200`; e2e `dosfa:209,241` |
| CA-5.1 | ✅ | `recuperacion.service.ts:63-77`; e2e `recuperar:38,48` |
| CA-5.2 | ✅ | `recuperacion.service.ts:81-97`; e2e `recuperar:74,84,90` |
| CA-6.1 | ✅ | `usuarios.service.ts:143-202`, `jwt.strategy.ts:46-53`; e2e `usuarios-estado:28,51` |
| CA-6.2 | ✅ | `usuarios.service.ts:50-54`; e2e `usuarios-estado:61` |
| CA-6.3 | ✅ (con doble) | `usuarios.service.ts:167-178`; e2e `usuarios-estado:77,94`. `TareasAbiertasPort` devuelve `[]` hasta la spec 007 |
| CA-6.4 | ✅ | `usuarios.service.ts:157-166`, índice `una_arquitecta_activa`; e2e `usuarios-estado:99`, `modelo-usuarios:85` |
| CA-6.5 | ✅ | `usuarios.service.ts:208-304` (`updateMany` con condición, `estadoAnterior`, 2FA conservado); e2e `transferir-arquitecta:45,98,110-161,171,187`. Solo se admite DISENADOR o ADMINISTRACION como receptora (desvío anotado en el plan) |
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
| CA-10.1 | ✅ (alcance de la 001) | `auditoria.service.ts:7-25` (18 acciones); e2e `auditoria:43-266` |
| CA-10.2 | ✅ | `auditoria.controller.ts:51-93`; e2e `auditoria:291,305,324,354` |
| CA-10.3 | ✅ | Trigger de la migración y ninguna ruta de escritura; e2e `auditoria:386`, `modelo-usuarios:188` |
| CA-11.1 | ✅ | `soporte.service.ts:122-158`; e2e `soporte:52-100` |
| CA-11.2 | ✅ (ver N9) | `soporte.service.ts:161-195`, `jwt.strategy.ts:63-92`; e2e `soporte:113,119,136,204,241,255,269` |
| CA-11.3 | ✅ | `jwt.strategy.ts:93-107`; e2e `soporte:217` |

**Por requisito:**
- Se cumplen RF-1 a RF-11.
- RF-2, RF-3, RF-8 y RF-9 tienen dependencias documentadas (specs 002, 004 y 018).

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Argon2id, mínimo 10 caracteres | ✅ | `contrasenas.ts`, `esquemas.ts`; e2e `usuarios-alta:112`, `recuperar:111`, `cuenta-cliente:199` |
| Límite de requests en login, recuperación y 2FA | ✅ | Por IP, por email y por desafío 2FA; e2e `seguridad:43-91`, `dosfa:272,283,298` |
| Login < 1 s en p95 | ✅ | `npm run bench:login`: **p95 374 ms** (p50 314, p99 466; 468 pedidos, 0 errores). Medición local, sin 2FA |
| Cabeceras y logs sin datos personales | ✅ con R2 abierto | e2e `seguridad:102,113`. `notificador.ts:82` sigue incluyendo el cuerpo de la respuesta de Resend en el error |
| Configuración de producción | ✅ | `config/entorno.ts`; unit `entorno.spec.ts` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad en backend | ✅ con observación | N1 resuelto (T050) y R7 resuelto (T051). Queda N8: el hash no tiene clave |
| IV Trazabilidad | ⚠️ | El cierre anticipado de una solicitud de soporte no figura en `estados.md` (N9) |
| V API primero | ✅ | Contrato sin diferencias. La API ya exige el teléfono |
| VI Mobile-first / PWA | ⚠️ | Playwright en Pixel 7, pero todavía sin manifest ni service worker |
| VIII Configurable | ✅ | Matriz editable |
| IX Almacenamiento intercambiable | ✅ | La foto pasa por `AlmacenamientoPort` |
| X Identidad | ✅ | No hay test de las áreas táctiles de 44 px |
| XI Calidad | ⚠️ | El backend está bien cubierto. La web no sumó tests en la Fase 7 y N5 sigue abierto |

## Tareas pendientes / desviaciones

### Hallazgos anteriores
| # | Estado | Nota |
|---|---|---|
| R6, R7, N1, N3, N4, N6, N7 | ✅ Resueltos | T050 a T055 |
| R2: el error de Resend incluye el cuerpo de la respuesta | ❌ Abierto | `notificaciones-basicas/notificador.ts:82` |
| R3: CI de la web | ⚠️ Parcial | Sin `.github/workflows` en la web |
| N5: tests más acotados que su nombre | ❌ Abierto | Sin cambios en la web |
| Plan §4: append-only con trigger | ❌ Sin anotar | `plan.md:44` sigue diciendo "el rol de base de la app solo tiene INSERT y SELECT" |

### Hallazgos nuevos
1. **N8 (Constitución II, CA-1.5): `emailHash` es un SHA-256 sin clave** (`auth.service.ts:79`).
   - Sis ve el hash en `/auditoria` y, en `/usuarios`, el email enmascarado (`j***@gmail.com`).
   - Con un diccionario de emails puede confirmar el email completo, y eso anula el enmascarado de D-020.
2. **N9 (Constitución IV): transición sin documentar.**
   - `jwt.strategy.ts:85-90` pasa la solicitud a `EXPIRADA` antes de los 60 minutos cuando el usuario observado o el Sis dejan de estar activos.
   - `estados.md:124` solo admite el vencimiento a los 60 minutos.
   - El cambio no se audita y ningún test comprueba el estado.
3. **N10 (CA-2.2): el `409 CUENTA_EXISTENTE` del alta con Google no está asegurado por un test.**
   - Si las peticiones se atienden en serie, la segunda recibe 401, así que el e2e `cuenta-cliente:245` puede no pasar nunca por el 409.
   - En la web, `formulario-registro.tsx:73-79` no muestra el link a "iniciar sesión" cuando el error viene del alta con Google.
4. **N11 (menor):** `fotos-externas.ts:85-87` no cancela el cuerpo de la respuesta cuando la descarta antes de leerla.
5. **N12 (cosmético):** en `spec.md`, el historial no está en orden cronológico y CA-8.4 aparece antes que CA-8.3.

### Desvíos
- T050 a T055 coinciden con el plan §6.1 y con tasks.md.
- Siguen igual que antes:
  - Las rutas de archivo de T024, T025, T028, T029 y T037 no coinciden con el código.
  - No hay evento `PermisoCambiado` (anotado en §6.1).
  - La transferencia solo admite DISENADOR o ADMINISTRACION como receptora.

### Propuestas
- **T056 (N8):**
  - Calcular `emailHash` con HMAC-SHA256 y una clave del servidor (una variable de entorno nueva, obligatoria en producción).
  - Ajustar el plan §6.1 y el e2e `auditoria:65`.
- **T057 (N9):**
  - Agregar a `estados.md` "Aceptada → Expirada (anticipada): el usuario observado o el Sis dejan de estar activos".
  - Guardar `SOPORTE_EXPIRADA` en la auditoría con el motivo.
  - En `soporte:255,269`, comprobar con e2e que la solicitud queda `EXPIRADA`.
- **T058 (N10, N11):**
  - Test unitario de `crearCliente` con un P2002 simulado.
  - En el e2e de altas con Google, exigir que cada respuesta que no sea 201 sea 409 `CUENTA_EXISTENTE` o 401.
  - En la web, mostrar el link a "iniciar sesión" también en el alta con Google.
  - Cancelar el cuerpo en las salidas tempranas de `FotosGoogle`.
- **Solo documentación, sin código:**
  - Anotar en el plan §6.1 el desvío del §4 (trigger append-only).
  - Ordenar el historial y los CA-8.3 y CA-8.4 de `spec.md` (N12).
- **Siguen abiertos sin tarea:** R2, R3, N5 y Constitución VI (PWA, que corresponde a otra spec).

## Ejecución de tests
```
backend  npm test                    128/128 OK (9 archivos)
backend  npm run test:e2e            264/264 OK (23 archivos, Testcontainers, 65 s)
backend  lint / typecheck / build / prettier --check   OK
backend  npm run openapi:exportar    OK (29 rutas), openapi.json sin diferencias
backend  npm run bench:login         OK: p50 314 ms · p95 374 ms · p99 466 ms (10 conexiones, 15 s, 0 errores)
web      npx vitest run              47/47 OK (7 archivos)
web      lint / tsc --noEmit / build OK (16 rutas)
web      npx playwright test         7/7 OK (Pixel 7)
```
