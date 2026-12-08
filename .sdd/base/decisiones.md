# Registro de decisiones

Decisiones tomadas con Dani cuando las fuentes se contradicen o no alcanzan. Cada una cita la sección de origen.

| # | Fecha | Tema | Decisión | Origen |
|---|---|---|---|---|
| D-001 | 07/12/2026 | Formato del SDD | Estilo Spec Kit: constitución, base transversal, specs numeradas por módulo con `spec.md`, `plan.md` y `tasks.md`, plan técnico global | — |
| D-002 | 07/12/2026 | Cantidad de perfiles | **6 perfiles**: Arquitecta, Diseñador, Cliente, Administración, Contratista y Administrador del sistema (perfil completo, con columna propia en la matriz) | MVP §1 (dice 5) vs §19.2 (agrega el 6.º) |
| D-003 | 07/12/2026 | Selección de terminaciones | **Entra en el MVP completa** (spec 013): opciones por ítem, catálogo del estudio con reventa y visita de compras | MVP §7.3 (fase 2) vs §15.2 (vuelve al MVP) |
| D-004 | 07/12/2026 | IVA en el presupuesto | **Sin IVA discriminado** en el MVP: un solo total. Se guarda la condición de IVA del cliente y la discriminación queda detrás de un parámetro apagado, lista para activarse con la facturación | MVP §14.3 vs §18.4 |
| D-005 | 07/12/2026 | Stack de backend | **NestJS + PostgreSQL** (TypeScript), API REST con OpenAPI, Prisma como ORM. Backend separado del frontend Next.js | MVP §20.4 (API primero); maestro §16 (backend sin definir) |
| D-006 | 07/12/2026 | Login con Google | **Entra en el MVP** para clientes y contactos adicionales, además de email y contraseña | Clarificación spec 001 |
| D-007 | 07/12/2026 | Google Calendar | **Entra en el MVP**: la agenda de la arquitecta publica citas, entregas y visitas en su Google Calendar y lee sus horarios ocupados | Clarificación spec 002 |
| D-008 | 07/12/2026 | Pagos parciales | **No** se aceptan: cada cuota se valida por su total (puede haber varios comprobantes) | Clarificación spec 004 |
| D-009 | 07/12/2026 | Sábados | Son días de obra con un único turno de **08:00 a 13:00**; domingos y feriados no | Clarificación spec 006 (amplía MVP §8.2.2) |
| D-010 | 07/12/2026 | Aprobación del diseño | **Por ambiente**; el diseño de la obra se cierra con todos los ambientes aprobados | Clarificación spec 008 |
| D-011 | 07/12/2026 | Almacenamiento MVP | **Google Drive** del estudio, detrás de la capa intercambiable | Clarificación spec 017 (MVP §11.1) |
| D-012 | 07/12/2026 | Alojamiento y email | **VPS propio** con Docker; emails con **Resend** | Plan técnico |
| D-013 | 07/12/2026 | Repo de la app web | La app web del MVP se construye desde cero en **`sdp-imnovarq-web`** (rutas `web/…`). El proyecto Next.js existente `devzapotech/innovarq-frontend` (sitio público/SEO) queda **fuera del alcance** del SDD | Decisión de Dani al arrancar la implementación |
| D-014 | 07/12/2026 | Tokens visuales de la web | La app (T006) toma sus tokens del sitio `innovarq-frontend` para verse igual: tinta `#111110`, salvia `#82866F` (hover `#A0A48C`), marfil `#F1EDE4`, blanco; opacidades de tinta y marfil (0.1–0.7); Cormorant Garamond para títulos e Inter para texto, pesos 300/400; tracking amplio en etiquetas (0.2–0.35em); bordes de 1px sin radio; selección salvia al 30%. Coincide con la Constitución. Solo se copian los valores, no el código; las fuentes se cargan con `next/font` (el sitio no las carga) | Decisión de Dani en T006 |
| D-015 | 07/12/2026 | Tests y lint del backend | El backend usa lo que trae **Nest 12**: proyecto ESM, **Vitest** (unit y e2e, con Supertest y Testcontainers) y **oxlint**, en lugar de Jest y ESLint. Se corrigieron los planes 001–005 y T001. Prisma en su última versión estable (7.x, no la RC de la 8) | Decisión de Dani en T001 |
| D-016 | 07/12/2026 | Datos del Contratista en Mi perfil | En `/yo` el Contratista edita solo el teléfono; nombre de fantasía y CBU/alias pasan al legajo (spec 010) | Verificación 001 (CA-7.1) |
| D-017 | 07/12/2026 | Alta con Google | Se guarda la foto de Google en el almacenamiento propio y se exige completar los datos obligatorios que falten antes de seguir | Verificación 001 (CA-3.5) |
| D-018 | 07/12/2026 | Registro del cliente | El formulario pide DNI o CUIT ya en la 001. El destino tras registro y login y el guardado fiscal se cierran en las specs 002, 004 y 018 | Verificación 001 (CA-2.1, 2.3, 3.1) |
| D-019 | 07/12/2026 | Reemplazo de la Arquitecta | Acción atómica y auditada "Transferir rol de Arquitecta" (Sis), que resuelve el choque entre el índice de una sola activa y CA-6.4 | Verificación 001 (R5) |
| D-020 | 07/12/2026 | Datos de contacto para Sis | Sis ve email y teléfono de CLIENTE y CONTACTO enmascarados; completos solo en modo soporte | Verificación 001; MVP §19.2 |
| D-021 | 07/12/2026 | Medición del login p95 | Script `bench:login` con autocannon y Testcontainers en el backend; se corre a mano o en CI nocturno, no en cada PR | Verificación 001 (RNF) |
| D-022 | 07/12/2026 | Librerías de la spec 002 | **Eventos de la cita → `@nestjs/outbox`** (store Postgres con `fromPrisma`, mensaje escrito en la misma transacción): sus handlers publican en Google Calendar con reintentos y backoff propios del outbox, y programan o quitan el recordatorio. **Recordatorio → `@nestjs/bullmq`** (ya instalado): job diferido con `jobId` derivado de la cita; al correr vuelve a comprobar estado y fecha. `@nestjs/schedule` no sirve: sus timers no sobreviven reinicios. **Archivos → `AlmacenamientoPort` propio** con adaptador local y de Google Drive (`googleapis`): `@nestjs/storage` no tiene driver de Drive (D-011) ni documenta drivers propios ni subida reanudable. **Subida reanudable → `@tus/server`** con `@tus/file-store` como área temporal; al completar, el archivo pasa al puerto. **Miniaturas → `sharp`**. **Google Calendar → `googleapis`** | Spec 002, T003 (AGENTS.md: paquetes oficiales primero) |
| D-023 | 08/12/2026 | Presupuestos y fichas inactivas | No se crean ni se envían presupuestos para una ficha `Inactivo` (409 `CLIENTE_INACTIVO`, como citas y relevamientos). Los ya enviados siguen vigentes y se pueden aceptar; aceptar reactiva la ficha | Revisión del plan 003 |
| D-024 | 08/12/2026 | Aceptar el presupuesto desde el link | Si la ficha no tiene cuenta, se acepta sin sesión y enseguida se crea la cuenta (CA-15.4). Si ya tiene cuenta, aceptar y pedir cambios exigen sesión: cliente de la ficha o contacto adicional activo con permiso `Completo` | Revisión del plan 003 (CA-15.4 vs. actores) |

## Pendientes de decidir
- (ninguno por ahora)
