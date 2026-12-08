# Verificación 001: Usuarios, acceso y auditoría

- **Fecha:** 2026-12-07 (novena verificación, después de la Fase 13; verificación de cierre acotada a T070 al final)
- **Resultado global:** ✅ Cumple. **La feature queda cerrada.** T070 cerró N28 y N30 (ver "Verificación de cierre").
  - T068 (N27) y T069 (N26) están correctas, y todas las suites pasan.
  - Queda un hallazgo real de severidad baja: **N28**. Si la receptora inicia sesión o refresca su sesión en el mismo instante en que se transfiere el rol, puede quedarle una sesión viva como ARQUITECTA sin 2FA.
  - Hay además dos hallazgos marginales (N29, N30) que se pueden anotar como deuda.
- **Código revisado:**
  - backend `d35eff6`
  - web `ceb3c84`
  - SDD `675220f`

En las tablas, "e2e" es `backend/test/e2e/` y "vis" es `backend/test/visibilidad/`.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 | ✅ | `usuarios.service.ts:100-147`; e2e `usuarios-alta:28,52,60,82,95`; Playwright `auth.spec.ts:57` |
| CA-1.2 | ✅ | e2e `usuarios-alta:127`; Playwright `auth.spec.ts:72` |
| CA-1.3 | ✅ (con doble) | e2e `usuarios-alta:145,155` |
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
| CA-4.1 | ✅ (ver N28) | e2e `dosfa:28,43,54,105`, `transferir-arquitecta:99`; Playwright `auth.spec.ts:35,83` |
| CA-4.2 | ✅ | e2e `dosfa:175,183,196` |
| CA-4.3 | ✅ | e2e `dosfa:209,241` |
| CA-5.1 | ✅ | e2e `recuperar:38,48` |
| CA-5.2 | ✅ (ver N30) | e2e `recuperar:74,84,90` |
| CA-6.1 | ✅ | `usuarios.service.ts:177-235` (revoca dentro de la transacción en 229-230); e2e `usuarios-estado:29,52,164,181,208` |
| CA-6.2 | ✅ | e2e `usuarios-estado:62,181` |
| CA-6.3 | ✅ (con doble) | e2e `usuarios-estado:78,95` |
| CA-6.4 | ✅ | `usuarios.service.ts:179-188`; e2e `usuarios-estado:100`; sonda N: 30/30 con una sola Arquitecta activa |
| CA-6.5 | ✅ (ver N28) | `usuarios.service.ts:242-364` (`FOR UPDATE` en 274, revocación dentro de la transacción en 343-344); e2e `transferir-arquitecta:46,99,111,132-172,188,215,244,297,325,379` |
| CA-7.1 | ✅ | e2e `mi-perfil:44,90` |
| CA-7.2 | ✅ | e2e `mi-perfil:101,119` |
| CA-7.3 | ✅ | e2e `mi-perfil:131,137,142,166,179` |
| CA-7.4 | ✅ | e2e `mi-perfil:194,211,234` |
| CA-8.1 | ✅ | e2e `contactos-acceso:79,83`; vis `contactos.spec.ts:25` |
| CA-8.2 | ✅ | e2e `contactos-acceso:97-112` (rutas de prueba, N5) |
| CA-8.3 | No verificable | Se cumple por estructura, pero todavía no hay acciones de negocio |
| CA-8.4 | ✅ (regla) | `alcance/contacto.ts:19`; vis `contactos.spec.ts:72` |
| CA-9.1 | ✅ | e2e `permisos:56,72,175,189,201` |
| CA-9.2 | ✅ | `matriz-base.ts:284-291`; `permisos.service.ts:101-103,120-128`; e2e `permisos:82,106`; unit `matriz-base.spec.ts:102,139` (transcripción celda por celda); web `permisos.tsx:110` |
| CA-9.3 | ✅ (email; app y push son de la spec 018) | e2e `permisos:132,152`; unit `plantillas.spec.ts` |
| CA-10.1 | ✅ | `soporte.service.ts:154-168,211-233`, `expiracion.ts`; e2e `auditoria:43-276`, `soporte:531,554,572,590` |
| CA-10.2 | ✅ | e2e `auditoria:301,315,334,364,370,381` |
| CA-10.3 | ✅ | Trigger; e2e `auditoria:395`, `modelo-usuarios:188` |
| CA-11.1 | ✅ (N26 cerrado) | `soporte.controller.ts:74` + restricción dura `matriz-base.ts:284-291`; e2e `permisos:106`; sonda O |
| CA-11.2 | ✅ | `soporte.service.ts:194-210,240-274`, `jwt.strategy.ts:64-112`; e2e `soporte:113-454,492`, `transferir-arquitecta:325` |
| CA-11.3 | ✅ | `jwt.strategy.ts:113-127`; e2e `soporte:217` |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Argon2id, mínimo 10 caracteres | ✅ | e2e `usuarios-alta:112`, `recuperar:111`, `cuenta-cliente:199` |
| Límite de intentos en login, recuperación y 2FA | ✅ | e2e `seguridad:43-91`, `dosfa:272,283,298` |
| Login < 1 s en p95 | ✅ (sin volver a medir) | La medición anterior dio un p95 de 381 ms. La Fase 13 no toca el login |
| Cabeceras y logs sin datos personales | ✅ | `notificador.ts:81-85`; e2e `seguridad:102,113` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I, III, VII | No aplica | |
| II Visibilidad en backend | ✅ | La exclusividad de Sis es una restricción dura en código. `permite()` ignora la tabla para las filas no editables y la siembra las restablece (sonda O) |
| IV Trazabilidad / estados | ✅ | El estado y la revocación de sesiones se cambian juntos, de forma atómica (T068) |
| V API primero | ✅ | 29 rutas, sin diferencias |
| VI PWA | ⚠️ | Sin manifest ni service worker (otra spec) |
| VIII, IX | ✅ | |
| X Identidad | ✅ | No hay test de áreas táctiles de 44 px |
| XI Calidad | ✅ | La web sigue sin CI (R3) y con N5 y N16 abiertos |

## Tareas pendientes / desviaciones

### Cerrados en esta pasada
**N26 (T069).**
- Restricción dura sobre `cuentas-usuario` EDITAR y APROBAR.
- La transferencia toma las dos filas en orden fijo. En la sonda N: 0 deadlocks y ningún 500.

**N27 (T068).**
- Las sesiones se revocan dentro de la transacción.
- Si la revocación falla, todo se deshace (e2e `usuarios-estado:208` y `transferir-arquitecta:379`).

### Hallazgos nuevos

**N28 (baja, real): una sesión de la receptora emitida durante la transferencia sobrevive a la revocación.**
- **Evidencia:**
  - El login (`auth.service.ts:79-104`) y el refresh (`tokens.service.ts:120-144`) leen el usuario, deciden el 2FA y recién después insertan la sesión.
  - Si la lectura es anterior al commit de la transferencia y el INSERT es posterior a la revocación, la sesión nueva no se revoca.
  - El `FOR UPDATE` de T069 agranda la ventana: el INSERT espera el commit por la clave foránea.
- **Sonda:** con login simultáneo, 9/30; con refresh simultáneo, 15/30. En esos casos, `/yo` responde ARQUITECTA sin 2FA configurado.
- **Impacto:** solo la receptora legítima, con su contraseña, puede saltearse el 2FA obligatorio (CA-4.1, CA-6.5). Hace falta que su login coincida con la transferencia.
- **Propuesta (T070):** que `emitir` relea `perfil` y `estado` con `FOR SHARE` dentro de una transacción y responda `401 NO_AUTENTICADO` si cambiaron desde la lectura. Así queda serializado con transferir, bloquear y dar de baja.

**N29 (marginal, deuda).** `SISTEMA · cuentas-usuario · APROBAR` sigue siendo editable. Hoy no tiene efecto porque ninguna ruta lo usa.

**N30 (marginal, anterior a la fase).** `restablecer` (`recuperacion.service.ts:86-91`) cambia la contraseña y revoca las sesiones en dos sentencias separadas. Si la revocación falla, la contraseña queda cambiada y las sesiones siguen vivas. Se puede pasar `tx`, como en T068.

**Nota sobre los tests.** `transferir-arquitecta:379` solo hace fallar la revocación de la saliente.

### Siguen abiertos (fuera de la 001)
- R3: la web no tiene CI.
- N5 y N16: tests de UI de la web, para la spec 002.
- Constitución VI: PWA.
- Desvíos ya registrados:
  - las rutas de T024, T025, T028, T029 y T037;
  - no hay evento `PermisoCambiado`;
  - la receptora solo puede ser DISENADOR o ADMINISTRACION.

Las tareas T001 a T069 están marcadas. La Fase 13 no tiene código fuera de su alcance.

## Verificación de cierre (T070, backend `f708e76`)

Alcance: solo el cambio de T070, a pedido de Dani. La web no cambió desde `ceb3c84`.

- **N28 cerrado.** `tokens.service.ts:84-104`: la sesión se crea en una transacción que relee `perfil` y `estado` con `FOR SHARE` y responde 401 si cambiaron.
  - Todos los llamadores pasan por `refrescar` (`tokens.service.ts:159`) o `AuthService.sesion` (`auth.service.ts:251`): login, Google (cuenta existente y alta), 2FA y alta de cliente. Ninguno pasa un usuario desactualizado, así que no hay falsos 401.
  - No hay deadlocks nuevos: es una sola fila bloqueada, sin anidamiento.
  - Tests: e2e `transferir-arquitecta:405-453` (login y refresh).
  - Sonda 10, 30 rondas: login 0 sesiones vivas (antes 9/30); refresh 0 (antes 15/30); N, 0 deadlocks.
- **N30 cerrado.** `recuperacion.service.ts:87-105`: el cambio de contraseña, la revocación y la auditoría van en una sola transacción. Test: e2e `recuperar:121-137`.
- **Comandos (backend):**
  - `prettier`, `lint`, `typecheck` y `build`: OK.
  - Tests: 138/138 unitarios y 291/291 e2e.
  - `openapi:exportar`: 29 rutas, sin diferencias.
  - `bench:login`: p95 380 ms.
  - git limpio.
- **Deuda marginal anotada (sin impacto real):**
  - N29: `SISTEMA · cuentas-usuario · APROBAR` editable.
  - El link de recuperación se consume fuera de la transacción: si falla, hay que pedir otro.
  - Una cuenta bloqueada durante su propio login recibe `NO_AUTENTICADO` en lugar de `CUENTA_INHABILITADA`.
  - Un refresh que pierde la carrera obliga a volver a entrar, sin un aviso específico.
  - `LOGIN` se audita fuera de la transacción de `emitir` (previo a T070).

## Ejecución de tests
```
backend  npx prettier --check .     OK
backend  npm run lint (oxlint)      OK, 0 avisos
backend  npm run typecheck          OK
backend  npm run build              OK
backend  npm test                   138/138 OK (12 archivos)
backend  npm run test:e2e           288/288 OK (23 archivos, Testcontainers)
backend  npm run openapi:exportar   OK (29 rutas), sin diferencias
backend  npm run bench:login        no se corrió (la fase no toca el login; antes p95 381 ms)
web      npm run lint               OK
web      npm run typecheck          OK
web      npm test                   48/48 OK (7 archivos)
web      npm run build              OK
web      npx playwright test        7/7 OK
sonda9   (30 rondas por caso)
         L  login de la receptora durante la transferencia: 9/30 sesión viva como ARQUITECTA sin 2FA (N28)
         M  refresh durante la transferencia: 15/30 sesión viva (N28)
         N  transferir + pedir ×2 + bloquear: 0 deadlocks, 0 × 500
         O  matriz editada a mano: 403, 409 y restablecida por la siembra
git      sdd, backend y web limpios
```
