# Tareas 012: Gastos del cliente

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md) (aprobado por delegación, 28/12/2026)
- **Estado:** Aprobado (delegado por el usuario el 27/12/2026: modo automático, ver `AUTONOMIA.md`)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados
- **Rutas:** `gc/` = `src/modules/gastos-cliente/` del backend. `web/` = `sdp-imnovarq-web`. Los e2e están en `test/e2e/` del backend.

## Fase 1 — Preparación (backend)
- [x] T001 Modelo Prisma y migración `20261228060000_gastos_cliente`:
  - enums y las 5 tablas del plan §5, con CHECK, UNIQUE e índices;
  - relaciones inversas en `Obra`, `CompraMaterial`, `Usuario` y `Archivo`;
  - aplicar en la base de desarrollo con `migrate deploy` (el diff tiene que quedar vacío).
  — archivos: `prisma/schema.prisma`, `prisma/migrations/…` — cubre: RF-1–RF-7
- [x] T002 Base común y esqueleto:
  - códigos de error, `TipoMensaje` y plantillas, acciones de auditoría, variables de entorno (N-054);
  - `GastosClientePuertosModule` (con `ParametrosGastosCliente`) y `GastosClienteModule` con `eventos.ts`, registrados en `app.module.ts`.
  — archivos: `src/common/errores/codigos.ts`, `src/common/puertos.ts`, `notificaciones-basicas/plantillas.ts`, `auditoria/auditoria.service.ts`, `src/config/entorno.ts`, `gc/*.module.ts`, `gc/parametros.ts`, `src/app.module.ts` — cubre: RF-1–RF-7, regla 6

## Fase 2 — Dominio y tests que fallan
- [x] T003 [P] Dominio puro con tests de tabla:
  - `saldo.ts`: `resumen`, `imputar` y `aLiquidar`;
  - `parametros.ts`: umbral, mínimo, `superaUmbral` estricto y `cruzoMinimo`;
  - `estados.ts`: las tres máquinas;
  - `obra.ts`.
  — archivos: `gc/dominio/*` — cubre: RF-2–RF-5, RF-7, reglas 3 y 6
- [x] T004 [P] Apoyo e2e `test/e2e/apoyo/gastos-cliente.ts`, más los e2e `gastos-cliente-cuentas` y `gastos-cliente-gastos`:
  - **cuentas:** configurar ARS y USD; cambio solo con saldo cero, con historial; cuenta no configurada da 422;
  - **gastos:** ticket JPEG y PDF; sin ticket queda Pendiente de aceptación; aceptar y rechazar con motivo; estados de la obra; concurrencia; compra directa de la 009 visible.
  — archivos: `test/e2e/apoyo/gastos-cliente.ts`, `test/e2e/gastos-cliente-cuentas.e2e-spec.ts`, `test/e2e/gastos-cliente-gastos.e2e-spec.ts` — cubre: RF-1, RF-2, RF-6, regla 1
- [x] T005 [P] e2e `gastos-cliente-solicitudes` y `gastos-cliente-compras`:
  - **solicitudes:** igual al umbral no exige; arriba sí; aprobar o rechazar (motivo) por el titular o un contacto Completo; un solo uso; monto estimado distinto del real.
  - **compras:** reemplaza el bloque de `materiales-compras.e2e-spec.ts:153-212`. Una compra que paga el cliente sin cuenta da 422; sobre el umbral sin solicitud da 422; con solicitud aprobada carga el gasto en la misma transacción.
  — archivos: `test/e2e/gastos-cliente-solicitudes.e2e-spec.ts`, `test/e2e/gastos-cliente-compras.e2e-spec.ts` — cubre: RF-3, RF-2 (CA-2.4), regla 2
- [x] T006 [P] e2e `gastos-cliente-pagos` (pagos, depósitos y fondo):
  - pago parcial, exacto y de más, con imputación del más viejo al más nuevo;
  - validar con recibo `REC`, o rechazar con motivo;
  - pago manual y devolución;
  - en fondo anticipado, el gasto cubierto queda Pagado al instante;
  - aviso de reposición una vez por cruce;
  - la 004 no cambia (cuotas, pagos, recibos);
  - concurrencia e idempotencia.
  — archivos: `test/e2e/gastos-cliente-pagos.e2e-spec.ts` — cubre: RF-4, RF-5, regla 5
- [x] T007 [P] e2e `gastos-cliente-liquidacion` y `gastos-cliente-visibilidad`:
  - **liquidación:**
    - `liquidada` con deuda, con un comprobante por validar y en cero;
    - cancelar la obra suma el saldo por moneda, incluida una moneda que solo tiene cuenta;
    - devolución de un saldo a favor.
  - **visibilidad:**
    - seis perfiles, más un contacto Completo y uno Solo lectura;
    - el cliente no ve los datos internos de la compra;
    - auditoría por acción.
  — archivos: `test/e2e/gastos-cliente-liquidacion.e2e-spec.ts`, `test/e2e/gastos-cliente-visibilidad.e2e-spec.ts` — cubre: RF-7, regla 4, Constitución II

## Fase 3 — Núcleo (backend)
- [x] T008 `acceso.ts`, `transiciones.ts` (bloqueos y `reimputar`), `vistas.ts`, `respuestas.ts`, `esquemas.ts`, registros tus (ticket, comprobante y recibo interno) en la carpeta del cliente.
  — archivos: `gc/acceso.ts`, `gc/transiciones.ts`, `gc/vistas.ts`, `gc/respuestas.ts`, `gc/esquemas.ts`, `gc/archivos/registro.ts` — cubre: RF-1–RF-7
- [x] T009 Cuentas: configurar con historial, vista por obra y lista del estudio.
  — archivos: `gc/cuentas/` — cubre: RF-1, RF-4 (CA-4.1)
- [x] T010 Solicitudes y gastos: enviar, aprobar y rechazar solicitudes; cargar, aceptar y rechazar gastos; ticket.
  — archivos: `gc/solicitudes/`, `gc/gastos/` — cubre: RF-2, RF-3
- [x] T011 Movimientos:
  - pagar o depositar, validar o rechazar, pago manual, devolución;
  - comprobante y recibo PDF con su consumidor `gastos-cliente-recibos`;
  - avisos con su consumidor `gastos-cliente-avisos`.
  — archivos: `gc/movimientos/`, `gc/avisos/` — cubre: RF-4, RF-5, H8, H10, H13
- [x] T012 Puertos (N-052, N-053):
  - `CuentaClienteReal`, que implementa `APROBACION_COMPRA_CLIENTE` transaccional, dentro de la compra de la 009, y `CUENTA_CLIENTE`, que la cancelación de la 005 usa por moneda;
  - borrar la clase nula y su unit;
  - ajustar `obraConCompra` y el e2e de materiales.
  — archivos: `gc/puertos/`, `src/modules/materiales/puertos/`, `src/modules/materiales/compras/compras.service.ts`, `src/modules/obras/puertos/`, `src/modules/obras/cancelacion/cancelacion.service.ts`, `test/e2e/apoyo/materiales.ts`, `test/e2e/materiales-compras.e2e-spec.ts` — cubre: RF-2 (CA-2.4), RF-7 (CA-7.2)
- [x] T013 Arquitectura y contrato: `serializadores.spec` suma `gastos-cliente`; exportar `openapi.json`; e2e de openapi, contrato y permisos.
  — archivos: `test/arquitectura/serializadores.spec.ts`, `openapi.json` — cubre: Constitución II y V

## Fase 4 — Web
- [x] T014 Tipos y librería pura con tests unit:
  - `npm run api:generar`;
  - `lib/gastos-cliente.ts` y su test unit;
  - destinos en `lib/subidas.ts` y mensajes de error.
  — archivos: `web/lib/*`, `web/tests/unit/gastos-cliente.test.ts` — cubre: RF-1–RF-7
- [x] T015 Estudio:
  - `/obras/[id]/gastos`: configurar la cuenta, cargar un gasto con ticket, pedir aprobación, saldo e historial;
  - enlace desde la carpeta de la obra;
  - en el panel de cobros, validar o rechazar comprobantes, pago manual y devolución;
  - "Paga el cliente" con solicitud en el formulario de compra de la 009.
  — archivos: `web/app/(estudio)/obras/[id]/gastos/`, `web/components/gastos-cliente/`, panel de cobros, formulario de compra — cubre: RF-1, RF-2, RF-3, RF-4, RF-5, RF-7
- [x] T016 Portal del cliente `/mi-obra/gastos`:
  - saldo por moneda con su sentido;
  - gastos con ticket;
  - aceptar o rechazar y aprobar solicitudes con Deslizar;
  - pagar o depositar con comprobante;
  - enlace desde `mi-obra`.
  — archivos: `web/app/(estudio)/mi-obra/gastos/`, `web/app/(estudio)/mi-obra/` — cubre: RF-4, RF-5, RF-6

## Fase 5 — Pulido y verificación
- [x] T017 Playwright `gastos-cliente.spec.ts` en celular, como un solo flujo encadenado:
  1. la Arquitecta configura la cuenta y carga un gasto sin ticket;
  2. el cliente lo acepta;
  3. la Arquitecta pide aprobación y el cliente aprueba;
  4. el cliente paga con comprobante;
  5. Administración valida y se ve el recibo.

  Revisar también `tests/materiales.spec.ts` por el cambio en el formulario de compra.
  — archivos: `web/tests/gastos-cliente.spec.ts` — cubre: RF-1–RF-5
- [ ] T018 Suite completa (backend unit y e2e, web unit, lint, build, Playwright) y `/sdd-verify`; notas en el plan §12.
  — archivos: `specs/012-gastos-del-cliente/verification.md`, `plan.md` — cubre: todo
- [ ] T019 Ajustes de la verificación:
  - **R1:** la cancelación bloquea la obra y calcula la liquidación dentro de la transacción (`aLiquidar(obraId, tx)`). `cargarCompra` bloquea la obra y revisa su estado. Lleva un e2e de un gasto en paralelo a la cancelación.
  - **R2:** no se cambia la modalidad con comprobantes por validar.
  - **R3:** leyenda "El saldo se liquidó en la cancelación" en una obra cancelada (web).
  - **R4:** e2e de una compra y un gasto que usan a la vez la misma solicitud.
  - **R5:** `claves()` también en las respuestas de aceptar, aprobar y pagar.
  - Regenerar los tipos de la web después del renombre de controladores.
  — archivos: `src/modules/obras/cancelacion/`, `src/modules/obras/puertos/`, `gc/puertos/`, `gc/cuentas/`, `test/e2e/gastos-cliente-*`, `web/app/(estudio)/obras/[id]/gastos/`, `web/app/(estudio)/mi-obra/gastos/`, `web/lib/api/schema.d.ts` — cubre: CA-7.2, CA-1.2, H16, Constitución II

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|---|---|---|
| RF-1 (CA-1.1, CA-1.2) | T001, T009, T015 | e2e `gastos-cliente-cuentas` |
| RF-2 (CA-2.1–CA-2.5) | T003, T010, T012, T015 | unit `estados`; e2e `gastos-cliente-gastos`, `gastos-cliente-compras` |
| RF-3 (CA-3.1, CA-3.2) | T003, T010, T015, T016 | unit `parametros`; e2e `gastos-cliente-solicitudes` |
| RF-4 (CA-4.1–CA-4.3) | T003, T009, T011, T016 | unit `saldo`; e2e `gastos-cliente-pagos`, `gastos-cliente-visibilidad` |
| RF-5 (CA-5.1, CA-5.2) | T003, T011, T016 | unit `parametros`; e2e `gastos-cliente-pagos` |
| RF-6 (CA-6.1) | T016 | e2e `gastos-cliente-gastos` |
| RF-7 (CA-7.1, CA-7.2) | T003, T011, T012 | unit `saldo`; e2e `gastos-cliente-liquidacion` |
| Reglas 1–6 | T003–T012 | según el plan §7 |

## Dependencias
- Lo primero es T001, después T002.
- T003–T007 son paralelas entre sí y dependen de T002.
- La cadena es T008 → T009 → T010 → T011 → T012 → T013.
- T014 depende de T013; T015 y T016 dependen de T014; T017 depende de T015 y T016; T018 va al final.
- **Camino crítico:** T001 → T002 → T008 → T010 → T011 → T012 → T013 → T014 → T015 → T017 → T018.
