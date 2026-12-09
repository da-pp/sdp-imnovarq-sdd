# Revisión de la rama `night/2026-12-08` (specs 004 y 005)

- **Fecha:** 09/12/2026.
- **Estado de la rama:** está en los tres repos y no se subió nada. Decide el usuario cuándo hacer push, abrir los PR y mergear.

## 1. Orden de merge
En backend y web la rama nocturna sale de `003-catalogo-presupuestos`, que a su vez contiene la 002. Hoy `main` solo tiene la 001.

1. **002:** PR #2 (`002-clientes-agenda-relevamiento`, abierto).
2. **003:** `003-catalogo-presupuestos`. Todavía no tiene PR.
3. **004 + 005:** esta rama. Conviene publicarla con un nombre descriptivo, por ejemplo `004-005-cobros-obras`, y abrir el PR contra `main` cuando la 003 esté adentro. Si se abre antes, va contra `003-catalogo-presupuestos`.

En el repo SDD la rama sale de `main` y no depende de las otras.

## 2. Tamaño
| Repo | Commits | Cambios |
|---|---|---|
| SDD | 41 | 10 archivos, +659 −60 |
| Backend | 51 | 138 archivos, +26.740 −4.056 (buena parte es `openapi.json` regenerado) |
| Web | 22 | 42 archivos, +11.972 −2.870 (buena parte es `lib/api/schema.d.ts` generado) |

Hay un commit por tarea, con el ID en el mensaje. El detalle está en `PROGRESO.md`.

## 3. Migraciones (backend)
Todas agregan sin borrar nada:

| Migración | Qué hace | ¿Aplicada en desarrollo? |
|---|---|---|
| `20261209010000_cobros` | Cuotas, comprobantes, pagos, recibos, cambios del plan y cuentas del estudio | Sí |
| `20261209060000_obras` | Obras, ficha, historial, equipo, checklist, cambios de estado y liquidación | Sí |
| `20261209120000_checklist_recordatorios` | Marcas de recordatorio enviado en los ítems del checklist | Sí |
| `20261209180000_cuota_anulada` | Estado de cuota `ANULADA` | Sí (aprobada el 09/12) |
| `20261209200000_devoluciones` | Liquidación `SALDADA`, cuota de saldo, tabla `devoluciones` y checks de la liquidación ajustados (T036) | **No** (pendiente de aprobación) |

En producción, `npx prisma migrate deploy` y además `npx @nestjs/outbox migrate --url $DATABASE_URL` (D-022).

## 4. Pruebas al cierre
- **Backend:** unit 378/378; e2e 796/796 en 73 archivos, en la última corrida completa; lint, prettier y OpenAPI en verde.
  - Las suites que tocaron T035 y N-009 se corrieron después de esa corrida y pasan.
  - Antes de mergear conviene una corrida completa: `npx vitest run --config ./vitest.config.e2e.ts`.
- **Backend, después de T036:** unit 382/382; e2e de T036 y de las suites relacionadas (8 archivos, 65 tests) en verde.
- **Web:** Vitest 147/147; lint, typecheck y build en verde.
- **Playwright:** 55/55, archivo por archivo, con los límites de login limpios entre archivos. Si se corren todos juntos salta el límite de intentos de login de desarrollo.

## 5. Qué revisar a mano (por riesgo)
1. **Outbox:**
   - `presupuestos/eventos-sin-consumidor.ts` (N-022) arregla un bug de la 003: abrir el link trababa la aceptación.
   - `infraestructura/descartes.ts` (N-009) avisa a Sistema de los eventos descartados y permite reprocesarlos.
2. **Plata:**
   - `cobros/comprobantes/comprobantes.service.ts`: validación, rechazo y anulación.
   - `cobros/pagos/registro.ts`: recibo numerado y cierre de los comprobantes que quedan sin revisar.
   - `obras/cancelacion/`: saldo, cuotas anuladas, cuota de saldo y devolución (T036).
   - `workers/pdf/plantillas/oscura.ts`: `dia()` arregla la fecha de acreditación del recibo, que salía un día antes.
3. **Seguridad y visibilidad:**
   - auditoría de cuentas bancarias y CBU (`estado-de-cuenta.ts`);
   - la Arquitecta en cobros, en lectura (`web/lib/perfiles.ts`, `gestionaCobros`);
   - lo que ve el cliente de la obra (`obras/consultas`, `ficha.service.ts`);
   - la vista de Sis (`/totales-obras-iniciadas`).
4. **Decisiones:** `DECISIONES.md` (N-001 a N-022, todas revisadas el 09/12).

## 6. Pendiente después del merge
- Aplicar `20261209200000_devoluciones` en desarrollo y correr los Playwright (sin ella, la API de desarrollo falla en la liquidación).
- Spec 006: spec ajustada con las decisiones del 09/12; falta aprobarla y `/sdd-plan`.

---

## Anexo: textos para los PR

### Backend: «004 y 005: cobros, cuotas, recibos y obras»
Implementa las specs 004 (cobros, cuotas y recibos) y 005 (obras, ficha técnica y checklist) del repo SDD, con sus verificaciones y correcciones.

**004: cobros**
- Cuotas materializadas desde el presupuesto aceptado, con su máquina de estados y disparadores por fecha y por hito.
- Comprobantes del cliente, validación por suma y rechazo con motivo.
- Pago manual y recibos numerados en PDF, con anulación y reemisión.
- Plan en curso con historial.
- Recordatorios, vencimiento y morosos.
- Ejecutado contra pagado.
- Estado de cuenta por moneda.
- Cuentas bancarias del estudio, con auditoría.

**005: obras**
- Obra creada al validarse la seña.
- Ficha técnica con historial, equipo y checklist del cliente con recordatorios.
- Inicio con condiciones, suspensión y reanudación.
- Cancelación con liquidación por moneda y cuotas anuladas.
- Carpeta por perfil, lista, tablero y vista de Sis.

**Arreglos transversales**
- Eventos de la 003 sin consumidor que trababan la creación de cuotas (N-022).
- Aviso y reproceso de eventos descartados del outbox (N-009).

**Migraciones:** 5, todas aditivas (ver §3). Hace falta además la migración del outbox.

**Pruebas:** unit 378, e2e 796 (73 archivos), lint, prettier y OpenAPI.

Decisiones: `DECISIONES.md` del repo SDD (N-001 a N-022).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

### Web: «004 y 005: portal de pagos, panel de cobros y obras»
**004**
- Mis pagos del cliente: subir comprobantes, recibos, ejecutado contra pagado y selector de cliente para contactos.
- Panel de cobros de Administración: validar deslizando, pago manual, morosos, cuentas e hitos. La Arquitecta lo ve en lectura.
- Plan en curso de la Arquitecta.

**005**
- Estante y carpeta de obras por perfil.
- Ficha editable con historial.
- Checklist de la Arquitecta y del cliente, mobile-first.
- Panel de estado: inicio, suspensión, reanudación y cancelación.
- Historial de estados, tablero y resumen para el cliente.

**Pruebas:** Vitest 146, lint, typecheck y build. Playwright 55/55, archivo por archivo.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

### SDD: «Sesión 08-09/12: specs 004 y 005 implementadas y verificadas»
- `tasks.md` de la 004 y la 005 marcadas.
- `verification.md` de las dos.
- `DECISIONES.md` (N-001 a N-022, revisadas).
- `PROGRESO.md`.
- La propuesta de T036.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
