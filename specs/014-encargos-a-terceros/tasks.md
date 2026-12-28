# Tareas 014: Encargos a terceros

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md) (aprobado por delegación, 28/12/2026)
- **Estado:** Aprobado (delegado por el usuario el 27/12/2026: modo automático, ver `AUTONOMIA.md`)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados
- **Rutas:** `pr/` = `src/modules/proveedores/` y `en/` = `src/modules/encargos/` del backend. `web/` = `sdp-imnovarq-web`. Los e2e están en `test/e2e/` del backend.

## Fase 1 — Preparación (backend)
- [x] T001 Modelo Prisma y migración de la 014 (plan §5):
  - proveedores, encargos, documentos y pagos al proveedor;
  - `presupuestos.proveedor_id`;
  - `UPDATE` de permisos de N-070, con `parcial: { ADMINISTRACION: ['EDITAR'] }` en `matriz-base.ts`;
  - aplicar en la base de desarrollo con `migrate deploy` (el diff tiene que quedar vacío).
  — archivos: `prisma/schema.prisma`, `prisma/migrations/…`, `src/modules/permisos/matriz-base.ts` — cubre: RF-1–RF-6, N-070
- [x] T002 Base común y esqueleto:
  - códigos de error, `TipoMensaje` y plantillas, auditoría, `ENCARGOS_ARCHIVO_MAX_BYTES`;
  - `ProveedoresModule` con su módulo de puertos y `EncargosModule` con `EncargosPuertosModule`, `eventos.ts` y `parametros.ts`, registrados en `app.module.ts`;
  - nombres de controladores únicos (N-056).
  — archivos: `src/common/*`, `notificaciones-basicas/plantillas.ts`, `auditoria/auditoria.service.ts`, `src/config/entorno.ts`, `pr/`, `en/*.module.ts`, `src/app.module.ts` — cubre: RF-1–RF-6

## Fase 2 — Dominio y tests que fallan
- [x] T003 [P] Dominio puro con tests de tabla: `cuit`, `plazo` (días corridos), `restriccion` (primer día de instalación), `margen` por moneda, estados del encargo y del pago, estados de la obra.
  — archivos: `pr/dominio/*`, `en/dominio/*` — cubre: RF-2, RF-3, RF-5, RF-6, regla 4
- [x] T004 [P] Apoyo e2e más `encargos-proveedores` y `encargos-activacion`:
  - **proveedores:** CUIT válido y único, borrar o inactivar, las compras de la 009 sin cambios;
  - **activación:**
    - el encargo nace con `obra.creada` (principal) y con `adicional-validado` (adicional, con la obra del mismo cliente);
    - fecha estimada;
    - `sena.e2e-spec` sin romperse.
  — archivos: `test/e2e/apoyo/encargos.ts`, `test/e2e/encargos-proveedores.e2e-spec.ts`, `test/e2e/encargos-activacion.e2e-spec.ts` — cubre: RF-1, RF-2, RF-6, regla 1
- [x] T005 [P] e2e `encargos-entrega` y `encargos-hitos`:
  - **entrega:**
    - programar, reprogramar con motivo y recibir;
    - restricción de la instalación y recálculo del cronograma con avisos;
    - Google Calendar;
    - obra cancelada;
  - **hitos:** se marcan con el endpoint de la 004, y recibir no habilita la cuota sola.
  — archivos: `test/e2e/encargos-entrega.e2e-spec.ts`, `test/e2e/encargos-hitos.e2e-spec.ts` — cubre: RF-3
- [x] T006 [P] e2e `encargos-documentos` y `encargos-pagos-proveedor`:
  - **documentos:** plano de la partida por tus en la 003; planos y especificaciones con versiones; el contratista ve solo planos de lo que instala;
  - **pagos al proveedor:** solo Administración; anulación con motivo; margen por moneda solo para la Arquitecta.
  — archivos: `test/e2e/encargos-documentos.e2e-spec.ts`, `test/e2e/encargos-pagos-proveedor.e2e-spec.ts` — cubre: RF-4, RF-5
- [x] T007 [P] e2e `encargos-visibilidad` y `encargos-migracion`:
  - el cliente no ve costo, proveedor ni pagos; el Diseñador no ve montos;
  - auditoría por acción;
  - EDITAR para Administración, con upsert y restauración de la fila de permiso.
  — archivos: `test/e2e/encargos-visibilidad.e2e-spec.ts`, `test/e2e/encargos-migracion.e2e-spec.ts` — cubre: RF-1 (CA-1.2), RF-4 (CA-4.2), regla 3, N-070

## Fase 3 — Núcleo (backend)
- [x] T008 Proveedores: `pr/` completo (alta, edición, lista, borrar o inactivar, puerto `PROVEEDORES`); en presupuestos, `proveedorId`, `fecha_entrega` y el plano de la partida por tus.
  — archivos: `pr/`, `src/modules/presupuestos/` — cubre: RF-1, RF-6, RF-4 (CA-4.1)
- [x] T009 Encargos:
  - `acceso.ts`, `transiciones.ts`, vistas por rol;
  - activación con sus consumidores de `obra.creada` y `cobros.adicional-validado` (sin errores, N-031), con el puerto `CUOTAS_PRESUPUESTO` en cobros;
  - vista del encargo con su resumen.
  — archivos: `en/`, `src/modules/cobros/puertos/` — cubre: RF-2, regla 1, regla 2
- [x] T010 Entrega e instalación:
  - programar, reprogramar y recibir; vincular la instalación;
  - puerto `ENTREGAS_ENCARGO` en el cronograma (lector, Gantt, línea de tiempo, semana), recálculo y avisos;
  - consumidores en `google-calendar`.
  — archivos: `en/encargos/`, `en/puertos/`, `src/modules/cronograma/`, `src/modules/google-calendar/` — cubre: RF-3
- [x] T011 Documentos y pagos al proveedor, más el consumidor `encargos-avisos`.
  — archivos: `en/documentos/`, `en/pagos/`, `en/avisos/`, `en/archivos/` — cubre: RF-4, RF-5
- [x] T012 Arquitectura y contrato:
  - `serializadores.spec` y el test de independencia de proveedores y encargos;
  - exclusiones en `openapi.e2e`;
  - exportar `openapi.json` y después ejecutar `touch src/main.ts` y comprobar la salud (N-056);
  - e2e de openapi, contrato y permisos.
  — archivos: `test/arquitectura/*`, `openapi.json`, `test/e2e/openapi.e2e-spec.ts` — cubre: Constitución II y V

## Fase 4 — Web
- [x] T013 Tipos y librerías puras con tests unit:
  - `npm run api:generar`;
  - `lib/encargos.ts` y `lib/proveedores.ts`;
  - destinos tus, mensajes de error y perfiles.
  — archivos: `web/lib/*`, `web/tests/unit/encargos.test.ts` — cubre: RF-1–RF-6
- [x] T014 Proveedores (`/proveedores`) y, en el presupuesto ENCARGO, el proveedor, el plazo y el plano por partida.
  — archivos: `web/app/(estudio)/proveedores/`, el editor de presupuestos — cubre: RF-1, RF-6, CA-4.1
- [x] T015 `/obras/[id]/encargos`:
  - entrega (programar, reprogramar, recibir), instalación, hitos, documentos, pagos al proveedor y margen;
  - entregas en el Gantt y en la semana;
  - enlace desde la carpeta.
  — archivos: `web/app/(estudio)/obras/[id]/encargos/`, `web/components/encargos/` — cubre: RF-2–RF-5
- [x] T016 Portal `/mi-obra/encargos` (partidas aceptadas, plan, pagado y saldo por moneda, fecha de entrega, documentos) y planos para el contratista en su tarea.
  — archivos: `web/app/(estudio)/mi-obra/encargos/`, la vista de tarea del contratista — cubre: RF-2 (CA-2.3), RF-4 (CA-4.2)

## Fase 5 — Pulido y verificación
- [x] T017 Playwright `encargos.spec.ts` en celular: la Arquitecta crea un proveedor y ve el encargo activado; programa y reprograma la entrega; Administración registra un pago al proveedor y marca un hito; el cliente ve su encargo.
  — archivos: `web/tests/encargos.spec.ts` — cubre: RF-1–RF-6
- [x] T018 Suite completa (backend unit y e2e, web unit, lint, build, Playwright) y `/sdd-verify`; notas en el plan §12.
  — archivos: `specs/014-encargos-a-terceros/verification.md`, `plan.md` — cubre: todo
- [x] T019 Correcciones de la verificación (R1–R3, R6–R8):
  - **R1:** reconciliación periódica de encargos no activados.
  - **R2:** las carreras sobre índices únicos responden 409/422, no 500; no se vincula a mano una tarea de partida de otro encargo.
  - **R3:** e2e con feriado y con la activación antes de generar el cronograma.
  - **R6:** no se activa con la obra cancelada, y una fecha fija pasada queda "a confirmar".
  - **R7:** esquema `EncargoAdministracion`.
  - **R8 (web):** error visible en mis encargos.
  — archivos: `en/activacion/`, `en/encargos/`, `en/documentos/`, `en/pagos/`, `en/respuestas.ts`, `test/e2e/encargos-*`, `web/app/(estudio)/mi-obra/encargos/` — cubre: RF-2, RF-3, RF-4, RF-5, Constitución II

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|---|---|---|
| RF-1 (CA-1.1, CA-1.2) | T001, T008, T014 | e2e `encargos-activacion`, `encargos-visibilidad` |
| RF-2 (CA-2.1–CA-2.3) | T003, T009, T016 | unit `plazo`; e2e `encargos-activacion` |
| RF-3 (CA-3.1–CA-3.4) | T003, T010, T015 | unit `restriccion`; e2e `encargos-entrega`, `encargos-hitos` |
| RF-4 (CA-4.1, CA-4.2) | T008, T011, T015, T016 | e2e `encargos-documentos` |
| RF-5 (CA-5.1, CA-5.2) | T003, T011, T015 | unit `margen`; e2e `encargos-pagos-proveedor` |
| RF-6 (CA-6.1–CA-6.3) | T003, T008, T014 | unit `cuit`; e2e `encargos-proveedores` |
| Reglas 1–4, N-070 | T001, T003–T012 | según el plan §7 |

## Dependencias
- Lo primero es T001, después T002.
- T003–T007 son paralelas entre sí y dependen de T002.
- La cadena del backend es T008 → T009 → T010 → T011 → T012.
- T013 depende de T012; T014, T015 y T016 dependen de T013; T017 depende de T014–T016; T018 va al final.
- **Camino crítico:** T001 → T002 → T008 → T009 → T010 → T011 → T012 → T013 → T015 → T017 → T018.
