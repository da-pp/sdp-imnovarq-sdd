# Tareas 015: Incidencias

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md) (aprobado por delegación, 28/12/2026)
- **Estado:** Aprobado (delegado por el usuario el 27/12/2026: modo automático, ver `AUTONOMIA.md`)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados
- **Rutas:** `in/` = `src/modules/incidencias/` del backend. `web/` = `sdp-imnovarq-web`. Los e2e están en `test/e2e/` del backend.

## Fase 1 — Preparación (backend)
- [x] T001 Modelo Prisma y migración de la 015 (plan §5):
  - incidencias, eventos, fotos y contactos externos;
  - FK de `bloqueos_tarea` a incidencias;
  - SQL de CA-4.4, que convierte los bloqueos manuales abiertos en incidencias En gestión;
  - aplicar en la base de desarrollo con `migrate deploy` (el diff tiene que quedar vacío);
  - en `contacto.ts`, el contacto Completo suma `reclamos-cliente/EDITAR` (N-078).
  — archivos: `prisma/schema.prisma`, `prisma/migrations/…`, `src/modules/permisos/contacto.ts` — cubre: RF-1, RF-3, RF-4 (CA-4.4), RF-6
- [x] T002 Base común y esqueleto:
  - códigos de error, `TipoMensaje` y plantillas, auditoría, `INCIDENCIAS_FOTO_MAX_BYTES`;
  - `IncidenciasModule` con `IncidenciasPuertosModule`, `eventos.ts` y `parametros.ts`, registrado en `app.module.ts`;
  - interfaces de los puertos `BLOQUEO_TAREAS` y `ADICIONAL_INCIDENCIA`;
  - nombres de controladores únicos (N-056).
  — archivos: `src/common/*`, `notificaciones-basicas/plantillas.ts`, `auditoria/auditoria.service.ts`, `src/config/entorno.ts`, `in/*.module.ts`, `in/puertos/`, `src/app.module.ts` — cubre: RF-1–RF-6

## Fase 2 — Dominio y tests que fallan
- [x] T003 [P] Dominio puro con tests de tabla: estados y transiciones por rol, `tiposPermitidos` (perfil × tipo), `criticidadInicial`, `obraAdmiteApertura` (los siete estados de la obra), visibilidad.
  — archivos: `in/dominio/*` — cubre: RF-1, RF-3, RF-6, reglas 1 y 5
- [x] T004 [P] Apoyo e2e, más `incidencias-alta` y `incidencias-avisos`:
  - **alta:** por perfil y tipo, fotos obligatorias, criticidad inicial, estado de la obra, idempotencia;
  - **avisos:** Crítica y Alta por email, Media y Baja en la bandeja, sin autoaviso.
  — archivos: `test/e2e/apoyo/incidencias.ts`, `test/e2e/incidencias-alta.e2e-spec.ts`, `test/e2e/incidencias-avisos.e2e-spec.ts` — cubre: RF-1, RF-2
- [x] T005 [P] e2e `incidencias-gestion` y `incidencias-bloqueo`:
  - **gestión:** asignar, reasignar, resolver con foto y comentario, cerrar y reabrir;
  - **bloqueo:**
    - abrir bloquea la tarea, resolver la desbloquea y reabrir la vuelve a bloquear;
    - reasignar o cancelar la tarea no rompe la incidencia;
    - `POST /tareas/{id}/bloquear` y `/desbloquear` dan 404.
  — archivos: `test/e2e/incidencias-gestion.e2e-spec.ts`, `test/e2e/incidencias-bloqueo.e2e-spec.ts` — cubre: RF-3, RF-4, regla 4
- [x] T006 [P] e2e `incidencias-adicional`, `incidencias-visibilidad` y `incidencias-migracion`:
  - adicional idempotente desde un problema técnico;
  - visibilidad por rol y vista reducida del cliente;
  - migración de los bloqueos manuales (CA-4.4).
  — archivos: `test/e2e/incidencias-adicional.e2e-spec.ts`, `test/e2e/incidencias-visibilidad.e2e-spec.ts`, `test/e2e/incidencias-migracion.e2e-spec.ts` — cubre: RF-5, RF-6, CA-4.4

## Fase 3 — Núcleo (backend)
- [x] T007 Alta y lecturas:
  - `acceso.ts`, `responsables.ts`, `fotos.ts`;
  - tus `incidencia-foto` y `reclamo-foto`;
  - controladores de obra, de incidencias y de reclamos del cliente;
  - vistas por rol y bandeja con `?pendientes=true`;
  - puerto `INCIDENCIAS_OBRA`.
  — archivos: `in/` — cubre: RF-1, RF-6
- [x] T008 Transiciones y bloqueo:
  - asignar, reasignar, resolver, cerrar, reabrir y editar (criticidad y visibilidad);
  - `BloqueoTareasReal` en tareas;
  - borrar el bloqueo manual de la 007 y el puerto nulo `INCIDENCIAS_TAREA`;
  - sin el aviso de "tarea bloqueada" para bloqueos por incidencia.
  — archivos: `in/incidencias/`, `in/transiciones.ts`, `src/modules/tareas/` — cubre: RF-3, RF-4, regla 4
- [x] T009 Avisos y adicional:
  - consumidor `incidencias-avisos`, con el enlace de suspensión en un paso;
  - `POST /incidencias/{id}/adicional` con el puerto `ADICIONAL_INCIDENCIA` de presupuestos;
  - contactos externos.
  — archivos: `in/avisos/`, `src/modules/presupuestos/puertos/` — cubre: RF-2, RF-5
- [x] T010 Arquitectura y contrato:
  - `serializadores.spec`, test de independencia de módulos y exclusiones en `openapi.e2e` (rutas borradas);
  - exportar `openapi.json`, `touch src/main.ts`, y comprobar la salud y una ruta nueva (N-056, N-074);
  - e2e de openapi, contrato, permisos y tareas.
  — archivos: `test/arquitectura/*`, `openapi.json`, `test/e2e/openapi.e2e-spec.ts` — cubre: Constitución II y V

## Fase 4 — Web
- [x] T011 Tipos y librerías puras con tests unit:
  - `npm run api:generar`;
  - `lib/incidencias.ts` (estados, criticidad, tipos por perfil, validaciones, errores);
  - destinos tus;
  - quitar el bloqueo manual de la vista de tarea.
  — archivos: `web/lib/*`, `web/tests/unit/incidencias.test.ts` — cubre: RF-1–RF-6
- [x] T012 Estudio:
  - bandeja `/incidencias` y contador en el tablero;
  - `/obras/[id]/incidencias` (alta con fotos, detalle, transiciones, adicional, contactos), enlazada desde la pestaña Incidencias;
  - suspender en un paso desde el enlace de la Crítica.
  — archivos: `web/app/(estudio)/incidencias/`, `web/app/(estudio)/obras/[id]/incidencias/`, `web/components/incidencias/` — cubre: RF-1–RF-5
- [x] T013 Contratista y cliente:
  - el contratista abre una incidencia desde su tarea y resuelve las asignadas;
  - `/mi-obra/reclamos` para el cliente y el contacto Completo, con la vista reducida.
  — archivos: la vista de tarea del contratista, `web/app/(estudio)/mi-obra/reclamos/` — cubre: RF-1, RF-3, RF-4, RF-6

## Fase 5 — Pulido y verificación
- [x] T014 Playwright `incidencias.spec.ts` en celular: el contratista bloquea su tarea con foto; la Arquitecta asigna y el responsable resuelve (la tarea se desbloquea); el cliente abre un reclamo y ve la vista reducida.
  — archivos: `web/tests/incidencias.spec.ts` — cubre: RF-1–RF-6
- [x] T015 Suite completa (backend unit y e2e, web unit, lint, build, Playwright) y `/sdd-verify`; notas en el plan §12.
  — archivos: `specs/015-incidencias/verification.md`, `plan.md` — cubre: todo
- [x] T016 Correcciones de la verificación:
  - **R1:** el rol en la incidencia alcanza al contratista aunque no tenga alcance de obra (bandeja y fotos incluidas).
  - **R2:** sin autoaviso de `TAREA_DESBLOQUEADA`.
  - **R3:** el aviso va al responsable del evento.
  - **R4:** desbloquear no falla por el estado de la obra.
  - **R5:** comentario de `matriz-base`.
  - **R6 (web):** el enlace "Ver la incidencia" solo para el autor o el responsable.
  - **R7:** un PATCH sin cambios no escribe.
  — archivos: `in/acceso.ts`, `in/incidencias/`, `in/avisos/`, `in/archivos/`, `src/modules/tareas/`, `src/modules/permisos/matriz-base.ts`, `test/e2e/incidencias-*`, `web/app/(estudio)/mis-tareas/[id]/mi-tarea.tsx` — cubre: RF-2, RF-3, RF-4, RF-6

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|---|---|---|
| RF-1 (CA-1.1–CA-1.6) | T001, T003, T004, T007, T011–T013 | unit `reglas`; e2e `incidencias-alta` |
| RF-2 (CA-2.1–CA-2.3) | T004, T009, T012 | e2e `incidencias-avisos` |
| RF-3 (CA-3.1–CA-3.3) | T003, T005, T008, T012 | unit `estados`; e2e `incidencias-gestion` |
| RF-4 (CA-4.1–CA-4.4) | T001, T005, T006, T008 | e2e `incidencias-bloqueo`, `incidencias-migracion` |
| RF-5 (CA-5.1) | T006, T009, T012 | e2e `incidencias-adicional` |
| RF-6 (CA-6.1–CA-6.5) | T003, T006, T007, T013 | e2e `incidencias-visibilidad` |
| Reglas 1–6 | T003–T010 | según el plan §7 |

## Dependencias
- Lo primero es T001, después T002.
- T003–T006 son paralelas entre sí y dependen de T002.
- La cadena del backend es T007 → T008 → T009 → T010.
- T011 depende de T010; T012 y T013 dependen de T011; T014 depende de T012 y T013; T015 va al final.
- **Camino crítico:** T001 → T002 → T007 → T008 → T009 → T010 → T011 → T012 → T014 → T015.
