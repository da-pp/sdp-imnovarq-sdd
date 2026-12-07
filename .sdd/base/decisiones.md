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

## Pendientes de decidir
- (ninguno por ahora)
