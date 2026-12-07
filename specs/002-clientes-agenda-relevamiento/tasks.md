# Tareas 002: Clientes, agenda y relevamiento

- **Spec:** [spec.md](./spec.md) · **Plan:** [plan.md](./plan.md)
- **Leyenda:** `[P]` paralelizable · `cubre:` requisitos trazados · rutas: `backend/`, `web/`

## Fase 1 — Preparación
- [ ] T001 Modelo Prisma de clientes, contactos externos, citas, relevamientos, ambientes, archivos y conexiones de Google; migración — archivos: `backend/prisma/schema.prisma` — cubre: RF-1, RF-4, RF-5, RF-6
- [ ] T002 [P] Módulo común `almacenamiento`: `AlmacenamientoPort`, adaptador Google Drive, adaptador en memoria para tests, servidor tus y worker de miniaturas — archivos: `backend/src/modules/almacenamiento/` — cubre: RF-5
- [ ] T003 [P] Credenciales de Google (OAuth de usuario y cuenta de servicio de Drive) en configuración — archivos: `backend/src/config/` — cubre: RF-4, RF-5

## Fase 2 — Tests (primero deben fallar)
- [ ] T004 [P] e2e alta de cliente potencial, detección de duplicados, vinculación con cuenta y datos prellenados — archivos: `backend/test/e2e/clientes.e2e-spec.ts` — cubre: RF-1
- [ ] T005 [P] e2e ficha con línea de tiempo, búsqueda y filtros por estado — archivos: `backend/test/e2e/clientes-ficha.e2e-spec.ts` — cubre: RF-2
- [ ] T006 [P] e2e contactos adicionales: invitación, permisos, revocación, cliente no activo rechazado — archivos: `backend/test/e2e/contactos-adicionales.e2e-spec.ts` — cubre: RF-3
- [ ] T007 [P] e2e citas: estados, reprogramación con historial, aviso de superposición, email de confirmación — archivos: `backend/test/e2e/citas.e2e-spec.ts` — cubre: RF-4
- [ ] T008 [P] Test del job de recordatorio 24 h antes — archivos: `backend/test/unit/recordatorio-cita.spec.ts` — cubre: RF-4
- [ ] T009 [P] Integración con Google Calendar simulado: publicar, mover y cancelar eventos; ocupados en la agenda; fallo de conexión no bloquea — archivos: `backend/test/integracion/google-calendar.spec.ts` — cubre: RF-4
- [ ] T010 [P] e2e relevamiento con ambientes, medidas, fotos y adjuntos; subida interrumpida y retomada — archivos: `backend/test/e2e/relevamientos.e2e-spec.ts` — cubre: RF-5
- [ ] T011 [P] e2e contactos externos y verificación de que no obtienen acceso — archivos: `backend/test/e2e/contactos-externos.e2e-spec.ts` — cubre: RF-6
- [ ] T012 [P] Tests de visibilidad: solo Arquitecta escribe; Administración lee contacto y fiscales; cliente ve lo suyo — archivos: `backend/test/visibilidad/clientes.spec.ts` — cubre: RF-1, RF-2

## Fase 3 — Implementación núcleo
- [ ] T013 Módulo `clientes`: CRUD, normalización de teléfono, duplicados, estados, vinculación con cuenta — archivos: `backend/src/modules/clientes/` — cubre: RF-1
- [ ] T014 Línea de tiempo y búsqueda — archivos: `backend/src/modules/clientes/linea-de-tiempo/` — cubre: RF-2
- [ ] T015 Contactos adicionales sobre la activación de la spec 001 — archivos: `backend/src/modules/clientes/contactos-adicionales/` — cubre: RF-3
- [ ] T016 Contactos externos — archivos: `backend/src/modules/clientes/contactos-externos/` — cubre: RF-6
- [ ] T017 Módulo `agenda`: citas, máquina de estados, superposición, emails y job de recordatorio — archivos: `backend/src/modules/agenda/` — cubre: RF-4
- [ ] T018 Módulo `google-calendar`: OAuth, publicación por eventos de dominio, free/busy, manejo de fallos — archivos: `backend/src/modules/google-calendar/` — cubre: RF-4
- [ ] T019 Módulo `relevamientos` con puertos `RelevamientoParaFicha` y `AmbientesParaPresupuesto` — archivos: `backend/src/modules/relevamientos/` — cubre: RF-5

## Fase 4 — Integración (web)
- [ ] T020 [P] Lista y ficha de clientes con línea de tiempo y contactos — archivos: `web/app/clientes/` — cubre: RF-1, RF-2, RF-3, RF-6
- [ ] T021 [P] Agenda día, semana y mes con citas y ocupados; conexión con Google desde Mi perfil — archivos: `web/app/agenda/`, `web/app/perfil/` — cubre: RF-4
- [ ] T022 [P] Relevamiento mobile-first con cámara, compresión y cola de subida visible — archivos: `web/app/relevamientos/` — cubre: RF-5
- [ ] T023 Pantalla del cliente para confirmar sus datos prellenados al crear la cuenta — archivos: `web/app/(auth)/cuenta-cliente/` — cubre: RF-1
- [ ] T024 e2e Playwright: alta de cliente, cita y relevamiento con fotos — archivos: `web/tests/clientes.spec.ts` — cubre: RF-1, RF-4, RF-5

## Fase 5 — Pulido
- [ ] T025 [P] Estados vacíos y pistas de primer uso en clientes, agenda y relevamientos — archivos: `web/app/` — cubre: —
- [ ] T026 [P] Documentar endpoints en OpenAPI — archivos: `backend/src/modules/**` — cubre: —

## Matriz de trazabilidad
| Requisito | Tareas | Tests |
|-----------|--------|-------|
| RF-1 | T001, T013, T020, T023, T024 | T004, T012 |
| RF-2 | T014, T020 | T005, T012 |
| RF-3 | T015, T020 | T006 |
| RF-4 | T001, T003, T017, T018, T021, T024 | T007, T008, T009 |
| RF-5 | T001, T002, T003, T019, T022, T024 | T010 |
| RF-6 | T001, T016, T020 | T011 |

## Dependencias
- Requiere la spec 001 implementada (auth, permisos, auditoría, notificaciones básicas).
- T002 y T003 dependen de T001. Fase 2 depende de Fase 1; cada tarea de Fase 3 depende de su test.
- T018 depende de T017. Fase 4 depende de los endpoints de Fase 3.
