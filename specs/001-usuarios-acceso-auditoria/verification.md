# Verificación 001: Usuarios, acceso y auditoría

- **Fecha:** 2026-12-07
- **Resultado global:** ⚠️ Cumple parcialmente. Sirve como base para integrar, pero hay hallazgos a resolver antes de producción (ver "Tareas pendientes / desviaciones").
- **Repos verificados:** backend y web en la rama `001-usuarios-acceso-auditoria`, después de T001 a T038.

## Criterios de aceptación
Las rutas de evidencia son relativas a cada repo de código. "e2e" quiere decir `backend/test/e2e/`.

| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `usuarios.service.ts:91-134`, `recuperacion.service.ts:20`; e2e `usuarios-alta:28,52,60,82,95`; Playwright `auth.spec.ts:57` |
| CA-1.2 | ✅ | `usuarios.service.ts:97,121`; e2e `usuarios-alta:127`; Playwright `auth.spec.ts:72` |
| CA-1.3 | ✅ (con doble) | `usuarios.service.ts:126`; e2e `usuarios-alta:145,155`. En producción `LegajosNulos` no hace nada hasta la spec 010 |
| CA-1.4 | ✅ | `usuarios.service.ts:106`; e2e `usuarios-alta:165`, `semilla:49` |
| CA-2.1 | ⚠️ | `cuenta-cliente.controller.ts:52-102`; e2e `cuenta-cliente:32`. Probado solo con dobles: `PresupuestosNulos` siempre da `TOKEN_INVALIDO` hasta la spec 003. La web manda a `/perfil`, no a "subir comprobante" |
| CA-2.2 | ✅ (con doble) | `auth.service.ts:179-183`; e2e `cuenta-cliente:108,123` |
| CA-2.3 | ⚠️ | e2e `cuenta-cliente:71,95` verifica solo que el doble reciba los datos. `ClientesNulos` los descarta hasta la spec 002. Al formulario le falta el DNI |
| CA-3.1 | ⚠️ | El login funciona (e2e `login:27`). El panel de pendientes es de la spec 018: hoy la web manda a `/perfil` |
| CA-3.2 | ✅ | `intentos.service.ts:6-46`, `auth.service.ts:48-73`; e2e `login:75,98,113,123`; Playwright `auth.spec.ts:27` |
| CA-3.3 | ✅ | `auth.service.ts:138`; e2e `login:136,146` |
| CA-3.4 | ✅ | `tokens.service.ts:100-130`; e2e `login:27,63,169,179,187,212`; Playwright `auth.spec.ts:52` |
| CA-3.5 | ⚠️ | `auth.service.ts:79-127`; e2e `login-google:39-114`. No guarda la foto de Google ni lleva a completar los datos que faltan. Probado solo con un doble del verificador |
| CA-3.6 | ✅ | `auth.service.ts:223-256`; e2e `login-google:144,170` |
| CA-4.1 | ✅ | `politicas.ts:4`, `auth.service.ts:144-169`; e2e `dosfa:28,54,105`; Playwright `auth.spec.ts:35,83` |
| CA-4.2 | ✅ | `dosfa.service.ts:88-128`; e2e `dosfa:175,183,196`. Desactivar no queda auditado |
| CA-4.3 | ✅ | `dosfa.service.ts:131-159`; e2e `dosfa:209,241` |
| CA-5.1 | ✅ | `recuperacion.service.ts:59-75`; e2e `recuperar:38,48` |
| CA-5.2 | ✅ | `recuperacion.service.ts:21,78-124`; e2e `recuperar:74,84,90` |
| CA-6.1 | ✅ | `usuarios.service.ts:194`, `jwt.strategy.ts:46-53`; e2e `usuarios-estado:28,51` |
| CA-6.2 | ✅ | `usuarios.service.ts:44-48`; e2e `usuarios-estado:61` |
| CA-6.3 | ✅ (con doble) | `usuarios.service.ts:161-172`; e2e `usuarios-estado:77,94`. En producción `SinTareasAbiertas` devuelve `[]` |
| CA-6.4 | ✅ | `usuarios.service.ts:151-160` y el índice parcial de la migración; e2e `usuarios-estado:99`, `modelo-usuarios:85` |
| CA-7.1 | ⚠️ | `yo.service.ts:36-44`. El Contratista no edita nombre de fantasía ni CBU/alias, y no está escrito que pasen a la spec 010 |
| CA-7.2 | ✅ | `yo.service.ts:118-132,162-173`; e2e `mi-perfil:80,98` |
| CA-7.3 | ✅ | `yo.service.ts:137-175`; e2e `mi-perfil:110-158` |
| CA-7.4 | ✅ | `yo.service.ts:197-219`; web `notificaciones.tsx:73`; e2e `mi-perfil:173,190,213` |
| CA-8.1 | ⚠️ | La regla `permisos/alcance/contacto.ts` está probada (`contactos.spec.ts:26-47`), pero **nada la usa**: `PermisosGuard` decide solo por perfil |
| CA-8.2 | ⚠️ | Igual que CA-8.1 |
| CA-8.3 | ➖ No verificable | Se cumple por estructura: el contacto es su propio usuario y la auditoría guarda su id. Todavía no hay acciones de negocio de contacto |
| CA-8.4 | ⚠️ | `contacto.ts:7`, `contactos.spec.ts:72`. El chat con el estudio es de la spec 016 |
| CA-9.1 | ✅ | `permisos.service.ts:80-208`; e2e `permisos:56,72,162,177,187`; unit `matriz-base.spec.ts` |
| CA-9.2 | ✅ | `matriz-base.ts` (`BLOQUEOS`), `permisos.service.ts:123-131`; e2e `permisos:82`; unit `matriz-base.spec.ts:47-99` |
| CA-9.3 | ⚠️ | El cambio se aplica de inmediato (e2e `permisos:105`). El email: no dice **quién** hizo el cambio (`plantillas.ts:77-100`), lleva a `/auditoria`, que no existe en la web (es `/sistema/auditoria`), y toma la fecha de `new Date()` en vez de `RelojPort`. La notificación en la app y push son de la spec 018 |
| CA-10.1 | ⚠️ | Se registran login, logout, 2FA, alta, estados, permisos y soporte (e2e `auditoria:43-104`). **Faltan:** alta del cliente (registro y Google), vincular y desvincular Google (lo exige el plan §9), desactivar 2FA, código 2FA fallido y restablecimiento de contraseña |
| CA-10.2 | ✅ | `auditoria.controller.ts:65-146`; e2e `auditoria:152-221` |
| CA-10.3 | ✅ | Trigger en la migración; sin rutas de escritura; e2e `modelo-usuarios:188`, `auditoria:247` |
| CA-11.1 | ✅ | `soporte.service.ts:96-132`; e2e `soporte:52-100` |
| CA-11.2 | ✅ | `soporte.service.ts:17,135-166`, `jwt.strategy.ts:63-110`; e2e `soporte:113-203` |
| CA-11.3 | ✅ | `jwt.strategy.ts:83-97` (registra la ruta de la API); e2e `soporte:216` |

**Por requisito:**
- **Se cumplen:** RF-1, RF-4, RF-5, RF-6 y RF-11.
- **Se cumplen parcialmente:**
  - RF-2 y RF-3: dependen de las specs 002, 003 y 018, y no se guarda la foto de Google.
  - RF-7: Contratista.
  - RF-8: la regla no está conectada al guard.
  - RF-9: email de CA-9.3.
  - RF-10: CA-10.1.

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Argon2id, mínimo 10 caracteres | ✅ | `contrasenas.ts:6-13`, `esquemas.ts:24`; e2e `usuarios-alta:112`, `recuperar:111`, `cuenta-cliente:158` |
| Límite de requests en login, recuperación y 2FA | ✅ | `limite.module.ts` (por IP, en Redis) y el bloqueo por email; e2e `seguridad:43-91`. El código 2FA no tiene tope por desafío (R4) |
| Login < 1 s p95 | ➖ No verificable | No hay benchmark |
| Cabeceras y logs sin datos personales (T037) | ✅ | e2e `seguridad` (helmet), unit `filtro-problema.spec.ts` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad en backend | ⚠️ | Hay guard global con la matriz. Falta conectar el alcance del contacto (RF-8) y decidir si Sis ve el teléfono y el email de los clientes (MVP §19.2) |
| IV Trazabilidad | ⚠️ | La auditoría solo admite agregar registros y las transiciones se validan. Pero las máquinas de estado de Usuario y SolicitudSoporte no están en `.sdd/base/estados.md`, y faltan registros de CA-10.1 |
| V API primero | ✅ | Contrato OpenAPI completo (e2e `openapi`, `contrato`); refresh en cookie o en el cuerpo según el cliente |
| VI Mobile-first / PWA | ⚠️ | Playwright corre en Pixel 7. Todavía no hay manifest ni service worker |
| VIII Configurable | ✅ | Matriz editable |
| IX Almacenamiento intercambiable | ✅ | `AlmacenamientoPort` |
| X Identidad | ✅ | Tokens de diseño probados; no hay test de las áreas táctiles de 44 px |
| XI Calidad | ⚠️ | En la web, la mayoría de las pantallas no tiene test propio: solo hay 6 de Playwright |

## Tareas pendientes / desviaciones
**Hallazgos con propuesta.** Se recomienda aprobarlos como tareas nuevas antes de producción.
1. **CA-9.3 (T039):** el email de cambio de permisos debe llevar a `/sistema/auditoria?accion=PERMISO_CAMBIADO`, mostrar el nombre de quien hizo el cambio y tomar la fecha de `RelojPort`. Sumar tests unitarios de `plantilla()`.
2. **RF-8 (T040):** conectar `permisoEfectivoDeContacto` en `PermisosGuard` para CONTACTO, con un e2e: Solo lectura → 403 al escribir. La alternativa es dejarlo como dependencia explícita de la spec 002.
3. **CA-10.1 (T041):** registrar `CLIENTE_ALTA`, `GOOGLE_VINCULADO`, `GOOGLE_DESVINCULADO`, `DOSFA_DESACTIVADO`, `DOSFA_FALLIDO` y `CONTRASENA_RESTABLECIDA`, con sus e2e, y actualizar la lista del plan.
4. **R1 (T042):** que `TRUST_PROXY` sea obligatoria en producción. Sin ella, el límite de acceso queda global para todos los usuarios y la auditoría guarda la IP del proxy.
5. **R4 (T043):** tope de intentos de código 2FA por desafío o por usuario.
6. **Constitución IV (T044):** agregar las máquinas de Usuario y SolicitudSoporte a `.sdd/base/estados.md`.

**Decisiones pendientes del usuario:**
- **CA-7.1:** el nombre de fantasía y el CBU/alias del Contratista, ¿se editan en la spec 010 o ya en `/yo`?
- **CA-3.5:** ¿guardar ahora la foto de Google y agregar el paso de "completar datos"?
- **CA-2.1, 2.3 y 3.1:** dejar escrito en el plan que el destino después del registro y del login, y la persistencia de los datos fiscales, se cierran en las specs 002, 004 y 018. ¿Se agrega el DNI al formulario?
- **R5, reemplazo de la Arquitecta:** el índice de "una sola activa" y CA-6.4 se bloquean entre sí, así que no hay forma de reemplazarla sin tocar la base. Propuesta: una acción "transferir rol de Arquitecta" atómica y auditada (decisión y cambio en la spec).
- **Constitución II:** ¿Sis debe ver el teléfono y el email de CLIENTE y CONTACTO en `GET /usuarios`?
- **Login p95:** ¿benchmark con k6 o autocannon, o verificación en staging con el procedimiento escrito?

**Desvíos del plan y de las tareas** (documentados o menores):
- La auditoría se escribe desde los servicios y no hay evento `PermisoCambiado`. Lo primero está en §6.1.
- Los permisos no usan caché (§6.1).
- La auditoría append-only se hizo con un trigger y no con permisos del rol de la base. Esto no está anotado en §6.1.
- Varias rutas de archivo no coinciden con tasks.md (T024, T025, T028, T029 y T037): el código vive en `auth.service.ts`, `dosfa.service.ts`, `cuenta-cliente.controller.ts`, `yo.*.ts` y `configurar-app.ts`.
- Hay alcance extra, razonable, que no figura en ninguna tarea: `/salud`, `/soporte/[id]` y la exportación de OpenAPI.

**Otros riesgos:**
- **R2:** Google, Resend, BullMQ y las plantillas de email se probaron solo con dobles. Además, `EnvioEmails` registra el cuerpo de la respuesta de Resend cuando falla.
- **R3:** la web no tiene CI, y falta `NEXT_PUBLIC_GOOGLE_CLIENT_ID` en `.env.example`.
- **R6:** `registro-cliente` crea el usuario y lo vincula al presupuesto fuera de una transacción.
- **R7:** el token de soporte no comprueba que el usuario siga activo, y cualquier Sis puede pedir el de una solicitud ajena.
- **R8:** `ALMACENAMIENTO_DIR` no se valida ni figura en `.env.example`.

## Ejecución de tests
```
backend  npm test                    65/65 OK (4 archivos)
backend  npm run test:e2e           213/213 OK (20 archivos, Testcontainers, 59 s)
backend  lint / typecheck / build / prettier --check   OK
web      npx vitest run              31/31 OK (5 archivos)
web      lint / tsc --noEmit / build OK (15 rutas)
web      npx playwright test         6/6 OK (Pixel 7; Postgres y Redis de docker compose)
```
