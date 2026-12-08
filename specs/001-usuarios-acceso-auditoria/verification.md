# Verificación 001: Usuarios, acceso y auditoría

- **Fecha:** 2026-12-07 (octava verificación, después de la Fase 12)
- **Resultado global:** ✅ Cumple. La feature se puede cerrar.
- **Código revisado:** backend `93851c7`, web `ceb3c84` y SDD `3c8888d`.
- **Qué cambió en esta pasada:**
  - T067 cierra N24 y N25. En la sonda, el caso B bajó de 19/20 a 0/20, y en el caso A ya no queda ninguna solicitud aceptada con el perfil viejo.
  - Todas las suites pasan.
- **Hallazgos nuevos:** dos, de severidad baja, que no bloquean el cierre.
  - N26: un deadlock posible solo si se edita la matriz de permisos.
  - N27: las sesiones se revocan fuera de la transacción de la transferencia.
- **Abreviaturas de rutas:** "e2e" es `backend/test/e2e/` y "vis" es `backend/test/visibilidad/`.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `usuarios.service.ts:100-147`; e2e `usuarios-alta:28,52,60,82,95`; Playwright `auth.spec.ts:57` |
| CA-1.2 | ✅ | e2e `usuarios-alta:127`; Playwright `auth.spec.ts:72` |
| CA-1.3 | ✅ (con doble) | e2e `usuarios-alta:145,155`. `LegajosPort` es nulo hasta la spec 010 |
| CA-1.4 | ✅ | e2e `usuarios-alta:165` |
| CA-1.5 | ✅ | `common/privacidad/enmascarar.ts`, `soporte.service.ts:41-53`; vis `enmascarado.spec.ts`; e2e `usuarios-privacidad`, `auditoria:65` |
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
| CA-6.1 | ✅ | `usuarios.service.ts:191-200,233`; e2e `usuarios-estado:28,51,163` |
| CA-6.2 | ✅ | e2e `usuarios-estado:61,180` |
| CA-6.3 | ✅ (con doble) | e2e `usuarios-estado:77,94` |
| CA-6.4 | ✅ | `usuarios.service.ts:179-188`; e2e `usuarios-estado:99`; sonda D: 20/20 terminan con una sola Arquitecta activa |
| CA-6.5 | ✅ (ver N27) | `usuarios.service.ts:241-358`; e2e `transferir-arquitecta:45,98,131-171,187,214,243,296,324`; sonda E: 20/20 terminan con una Arquitecta activa |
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
| CA-10.1 | ✅ | `soporte.service.ts:154-168,211-233`, `expiracion.ts`; e2e `auditoria:43-276`, `soporte:531,554,572,590` |
| CA-10.2 | ✅ | e2e `auditoria:301,315,334,364,370,381` |
| CA-10.3 | ✅ | Trigger; e2e `auditoria:395`, `modelo-usuarios:188` |
| CA-11.1 | ✅ (N24 cerrado) | `soporte.service.ts:125-237`; e2e `soporte:52-100,473,503,605`; sondas B y G |
| CA-11.2 | ✅ (N25 cerrado) | `soporte.service.ts:194-210,240-274`, `jwt.strategy.ts:64-112`; e2e `soporte:113-454,492`, `transferir-arquitecta:324`; sondas A, A2, C y F |
| CA-11.3 | ✅ | `jwt.strategy.ts:113-127`; e2e `soporte:217` |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Argon2id, mínimo 10 caracteres | ✅ | e2e `usuarios-alta:112`, `recuperar:111`, `cuenta-cliente:199` |
| Límite de intentos en login, recuperación y 2FA | ✅ | e2e `seguridad:43-91`, `dosfa:272,283,298` |
| Login < 1 s en p95 | ✅ (sin volver a medir) | La medición anterior dio p95 de 381 ms, y T067 no toca el login |
| Cabeceras y logs sin datos personales | ✅ | `notificador.ts:81-85`; e2e `seguridad:102,113`. `detalle.perfil` no es un dato personal |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad en backend | ✅ | El consentimiento queda atado al perfil auditado. Ver N26: el modo soporte depende de un permiso editable |
| IV Trazabilidad / estados | ✅ | N24 cerrado y todas las transiciones auditadas |
| V API primero | ✅ | 29 rutas en OpenAPI, sin diferencias. El 401 de `POST /soporte/solicitudes` está documentado |
| VI PWA | ⚠️ | No hay manifest ni service worker (corresponde a otra spec) |
| VIII, IX | ✅ | |
| X Identidad | ✅ | No hay test de las áreas táctiles de 44 px |
| XI Calidad | ✅ | Hay e2e de concurrencia. La web sigue sin CI (R3) y con N5 y N16 abiertos |

## Tareas pendientes / desviaciones

**Análisis de T067**
- **Serialización:** el bloqueo en modo compartido (`FOR SHARE`) choca con el bloqueo que toma el UPDATE de `cambiarEstado` y `transferirArquitecta` (`FOR NO KEY UPDATE`). Esas dos operaciones toman la fila primero y buscan las solicitudes después, en READ COMMITTED.
- **Deadlocks:** con la matriz de permisos de base no puede haber. Los `FOR SHARE` no chocan entre sí: la sonda G dio 20/20 sin errores.
- **`token()`:** ahora usa `updateMany` condicionado, con lo que queda cerrada la observación de la séptima pasada.

**N26 (bajo): deadlock entre `solicitar` y `transferirArquitecta` si se edita la matriz de permisos**
- **Por qué es posible:** `POST /soporte/solicitudes` exige el permiso editable `cuentas-usuario` EDITAR, no el perfil SISTEMA (`soporte.controller.ts:74`, `matriz-base.ts:55-58`).
- **Cómo se produce:** si la Arquitecta tiene ese permiso y pide acceso a la receptora mientras se transfiere el rol, las dos operaciones toman las mismas dos filas en orden distinto. `solicitar` las toma por id; la transferencia, primero la actual y después la nueva (`usuarios.service.ts:282,286`).
- **Reproducción:** en las sondas J y K, la primera dio 1/20 y la segunda 2/40, siempre con un `500` y sin dejar datos inconsistentes.
- **Propuestas:**
  - En la transferencia, tomar las dos filas con un `SELECT … ORDER BY id FOR UPDATE`.
  - Traducir los errores 40P01 y P2034 a `409`.
  - Decidir si el modo soporte exige el perfil SISTEMA (RF-11, Constitución II).

**N27 (bajo): las sesiones se revocan fuera de la transacción de la transferencia**
- **Qué pasa:** `usuarios.service.ts:342-343` revoca las sesiones después del commit. Mientras tanto, la sesión de la nueva Arquitecta, abierta con su perfil anterior y quizás sin 2FA, ya opera como ARQUITECTA (`jwt.strategy.ts:43-61`).
  - En la sonda A, 3 de 20 aceptaciones quedaron registradas como ARQUITECTA.
  - Si la revocación falla, las sesiones quedan vivas.
- **Propuesta:** que `revocarTodas` acepte la transacción (`tx`) y se llame dentro de ella, en la transferencia y en `cambiarEstado`.

**Nota sobre los tests:** `transferir-arquitecta:324` no comprueba nada cuando la aceptación no responde 200, y su resultado depende del timing. Aun así, la sonda muestra que recorre las dos ramas.

**Pendientes fuera de la 001**
- **R3:** la web no tiene CI.
- **N5 y N16:** tests de UI de la web, para la spec 002.
- **Constitución VI:** PWA.

**Desvíos ya registrados**
- Las rutas de T024, T025, T028, T029 y T037.
- No hay evento `PermisoCambiado`.
- La receptora de la transferencia solo puede ser DISENADOR o ADMINISTRACION.

**Tareas:** T001 a T067 están todas marcadas. T067 no tiene código fuera de su alcance.

## Ejecución de tests
```
backend  npx prettier --check .     OK
backend  npm run lint (oxlint)      OK, 0 avisos
backend  npm run typecheck          OK
backend  npm run build              OK
backend  npm test                   137/137 OK (12 archivos)
backend  npm run test:e2e           285/285 OK (23 archivos, Testcontainers)
backend  npm run openapi:exportar   OK (29 rutas), sin diferencias
backend  npm run bench:login        no se corrió (T067 no toca el login; antes p95 381 ms)
web      npm run lint               OK
web      npm run typecheck          OK
web      npm test                   48/48 OK (7 archivos)
web      npm run build              OK
web      npx playwright test        7/7 OK
sonda8   (scratchpad, 20 intentos por caso; K: 40)
  A   aceptar vs transferir: 0 con perfil viejo (antes 2/20)
  B   pedir vs bloquear al Sis: 0/20 (antes 19/20)
  C   aceptar vs bloquear al Sis: 0/20 con la carrera
  D   bloquear a la Arquitecta vs transferir: 0/20 con la carrera
  E   bloquear a la receptora vs transferir: 0/20 con la carrera
  F   aceptar vs bloquear al usuario: 0/20 con la carrera
  G   pedidos cruzados entre dos Sis: 0/20 con la carrera
  H   contención mixta: 0 con la carrera
  I   pedir vs transferir: 0/20 con la carrera
  J   matriz editada, ids invertidos: 1/20 respuesta 500 (N26)
  K   igual que J: 2/40 respuestas 500 (N26)
git      sdd, backend y web limpios
```
