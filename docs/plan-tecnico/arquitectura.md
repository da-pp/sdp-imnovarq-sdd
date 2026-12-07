# Plan técnico — Arquitectura

**Estado:** borrador · **Decisión base:** D-005 (NestJS + PostgreSQL) · **Constitución:** V, VI, IX

## 1. Vista general
```
┌───────────────────────┐   ┌──────────────────────────┐
│ Web Next.js + PWA     │   │ App React Native + Expo  │  (fase 2)
│ (sdp-imnovarq-web)    │   │                          │
└──────────┬────────────┘   └────────────┬─────────────┘
           │ HTTPS REST (OpenAPI) + WebSocket (chat, campanita)
┌──────────▼─────────────────────────────▼─────────────┐
│ API NestJS (sdp-imnovarq-backend)                     │
│  módulos por spec · guardas de permisos · auditoría   │
├──────────────┬───────────────┬───────────────────────┤
│ PostgreSQL   │ Redis (colas, │ Almacenamiento         │
│ (Prisma)     │ caché, pub/sub)│ (adaptador: Drive/VPS │
│              │               │  → NAS)                │
└──────────────┴───────┬───────┴───────────────────────┘
                       │ workers (BullMQ)
          emails · push · PDF · recordatorios · vencimientos
```

## 2. Repositorios
- `sdp-imnovarq-web` (nuevo): Next.js, consume solo la API. Sin lógica de negocio ni acceso directo a la base. (El repo `sdp-imnovarq-frontend` existente contiene el plugin `sdd-assistant`, no la app.)
- `sdp-imnovarq-backend` (nuevo): NestJS. Publica `openapi.json`; el frontend genera su cliente tipado desde ahí.
- Sin monorepo por ahora (MVP §20.4.4); se puede adoptar al iniciar la app.

## 3. Backend (NestJS)
- **Un módulo Nest por spec** (`usuarios`, `clientes`, `presupuestos`, `cobros`, `obras`, `cronograma`, `tareas`, `diseno`, `materiales`, `contratistas`, `caja-chica`, `gastos-cliente`, `terminaciones`, `encargos`, `incidencias`, `chat`, `documentos`, `notificaciones`, `cierre`, `configuracion`) más módulos comunes: `auth`, `auditoria`, `permisos`, `almacenamiento`, `pdf`, `calendario`.
- **Capas por módulo:** controller (HTTP, DTOs validados con class-validator) → service (reglas de negocio) → repositorio Prisma. Las máquinas de estado de `.sdd/base/estados.md` viven en el service como tablas de transición explícitas, con tests.
- **Eventos de dominio** internos (por ejemplo, `TareaAprobada`, `SenaValidada`) para desacoplar módulos: notificaciones, documentos, cronograma y auditoría se suscriben.
- **Workers** con BullMQ sobre Redis para: emails, push, generación de PDF, recordatorios programados, vencimientos, recálculo de cronogramas grandes.

## 4. Permisos y visibilidad (Constitución II)
- Guarda global que resuelve usuario, perfil y alcance (obras asignadas, obras propias del cliente, contactos adicionales).
- **Matriz de permisos en base de datos** (editable por Sis, spec 001) + **restricciones duras en código** (no editables).
- **Serializadores por perfil**: cada recurso tiene vistas de salida distintas (por ejemplo, `PresupuestoVistaArquitecta`, `PresupuestoVistaCliente`, `PresupuestoVistaContratista`). Los campos sensibles (costo, margen, monto de tarea) no existen en las vistas que no los permiten.
- **Tests de visibilidad obligatorios** por recurso y perfil (Constitución XI).

## 5. Autenticación
- Email + contraseña (Argon2id), access token JWT de vida corta (15 min) + refresh token rotativo guardado hasheado. Web: refresh en cookie httpOnly; app: almacenamiento seguro.
- 2FA TOTP o código por email; obligatorio para Arquitecta, Administración y Sis.
- Links de presupuesto y QR: tokens aleatorios o firmados, independientes de la sesión.

## 6. Datos
- PostgreSQL. Montos como `numeric(14,2)` + columna de moneda (`ARS`/`USD`). Nunca `float`.
- IDs UUID (v7) generables en el cliente (MVP §20.5) y `updated_at` en todo registro.
- Borrado lógico donde haya valor de respaldo; tablas de historial para cambios de estado.
- Auditoría en tabla append-only (sin UPDATE/DELETE para el rol de la aplicación).
- Detalle en `modelo-datos.md`.

## 7. Archivos
- Interfaz `AlmacenamientoPort` (`subir`, `descargarUrlFirmada`, `borrar`, `mover`). Adaptador del MVP: **Google Drive** del estudio (cuenta de servicio, D-011); la API hace de proxy de descargas para no exponer enlaces de Drive. NAS después.
- Subidas reanudables (protocolo tus) y compresión de imágenes en el cliente antes de subir.
- Miniaturas generadas por worker.

## 8. Tiempo real y notificaciones
- WebSocket (Socket.IO o ws nativo de Nest) para chat, campanita y panel de pendientes.
- Web push con VAPID en el MVP; servicio de push común preparado para Expo/FCM/APNs.
- Email transaccional con **Resend** (D-012), detrás de una interfaz propia; respeta horario de atención.

## 9. PDF
- Plantillas HTML (spec 020) renderizadas con Chromium headless en un worker. Numeración correlativa con secuencias por tipo en Postgres.

## 10. Calendario y cronograma
- Servicio `calendario` con días hábiles, feriados y turnos.
- Motor de cronograma en el backend (no en el front): cálculo de fechas, arrastre por dependencias, ruta crítica (CPM) y validación de la regla de 2 obras por día por contratista. El Gantt del front solo propone cambios y muestra el resultado validado.

## 11. Calidad
- Tests unitarios de services y máquinas de estado; tests e2e de API con base real (Testcontainers); tests de visibilidad por perfil.
- Lint y formato compartidos; CI en GitHub Actions con tests y verificación del contrato OpenAPI.

## 12. Despliegue (D-012)
- **VPS propio** con Docker Compose: API, worker, PostgreSQL, Redis, frontend Next.js y proxy inverso con HTTPS.
- Backups diarios de Postgres con restauración probada (spec 020).
- Entornos: desarrollo, staging, producción.

## Preguntas abiertas
- Ninguna.
