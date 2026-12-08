# Plan técnico 002: Clientes, agenda y relevamiento

- **Estado:** Aprobado
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-07 (revisado tras cerrar la 001 y la clarificación ronda 2)

## 1. Enfoque general
El backend tiene tres módulos:
- **`clientes`:** ficha, estados, contactos adicionales, contactos externos y línea de tiempo.
- **`agenda`:** citas con estados, recordatorios y sincronización con Google Calendar.
- **`relevamientos`:** ambientes, medidas, fotos y datos de ficha técnica.

Las fotos usan el módulo común `almacenamiento`, que **ya existe** desde la 001 con el adaptador local, y suma el adaptador de Google Drive (D-011) y la subida reanudable.

En la web, la Arquitecta tiene la lista y la ficha de clientes, la agenda (día, semana y mes) y un relevamiento mobile-first pensado para cargar en el lugar.

Este plan aplica de entrada lo que costó varias pasadas de verificación en la 001:
- concurrencia segura;
- auditoría completa;
- tests deterministas;
- CI también en la web.

## 2. Contexto técnico
- **Lenguaje:** TypeScript. Backend NestJS 12 (ESM) con Prisma 7 y PostgreSQL 17. Web Next.js 16.
- **Dependencias.** Antes de sumar una librería se revisa el paquete oficial de Nest (`AGENTS.md`). Se usa la librería externa solo si el oficial no alcanza, y la decisión se anota en `decisiones.md`.
  - **Archivos:** `@nestjs/storage` frente a un servidor tus (`@tus/server`) para la subida reanudable.
  - **Recordatorios:** `@nestjs/bullmq` (BullMQ ya está en el proyecto para los emails) o `@nestjs/schedule`.
  - **Publicación a Google sin perder eventos:** `@nestjs/outbox`.
  - **Google:** `googleapis` (Calendar API v3 y Drive).
  - **Miniaturas:** `sharp`.
- **Almacenamiento:** PostgreSQL, y archivos en Google Drive vía `AlmacenamientoPort`.
- **Testing:**
  - Unitarios con Vitest, junto al código (`src/**/*.spec.ts`).
  - e2e con Supertest y Testcontainers en `test/e2e/`.
  - Visibilidad en `test/visibilidad/`.
  - Google se simula con dobles inyectados por token, como en la 001 (`test/e2e/apoyo/dobles.ts`).
  - Web: Vitest en `tests/unit/` y Playwright en `tests/*.spec.ts`.
- **Código existente afectado:**
  - `common/puertos.ts`: `AlmacenamientoPort`, `ClientesPort` y su implementación nula `ClientesNulos`.
  - `infraestructura/implementaciones.ts`: `AlmacenamientoLocal`.
  - `permisos/matriz-base.ts`: la celda de Administración pasa a `P`.
  - `contactos_adicionales`: la clave foránea a clientes estaba pendiente "para la 002".
  - `usuarios.service.ts`: la transferencia de Arquitecta desconecta Google.
  - `auditoria.service.ts`: acciones nuevas.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| II. Visibilidad en backend | Sí | Solo la Arquitecta escribe. Administración lee solo la ficha (contacto y fiscales). El cliente ve lo suyo. Sis no ve datos de clientes (restricción dura de la 001) |
| IV. Trazabilidad | Sí | Toda transición de cliente, cita y contacto adicional se audita (§4.1). La reprogramación crea una cita nueva y la original queda como historial |
| VI. Mobile-first | Sí | Relevamiento diseñado para el celular, con cámara y subida reanudable |
| IX. Almacenamiento intercambiable | Sí | Fotos y adjuntos solo vía `AlmacenamientoPort`, que se extiende sin romper el uso de la 001 |
| XI. Calidad | Sí | Tests de concurrencia en las transiciones; CI de la web (R3); tests de interfaz (N5/N16) |

## 4. Arquitectura y componentes

### `clientes`
- **CRUD.** El teléfono se normaliza a E.164.
- **Duplicados (CA-1.2).**
  - Para el aviso, se consulta antes de guardar.
  - Para la garantía, hay índices únicos parciales sobre `email` (citext) y `telefono_e164` entre los clientes no inactivos. Si dos altas simultáneas chocan, la segunda recibe `409 CLIENTE_DUPLICADO` con el id de la ficha existente.
- **Estados.** `POTENCIAL`, `ACTIVO` e `INACTIVO`, según `estados.md`.
  - Cada transición es un `updateMany` condicionado al estado leído. Si otra operación lo cambió, responde `409 TRANSICION_INVALIDA`.
  - Al reactivar, el estado se deriva de `usuario_id`: `ACTIVO` si tiene cuenta, `POTENCIAL` si no.
- **Vinculación con la cuenta.** `ClientesPort.crearOVincular` deja de ser nulo:
  - Si hay una ficha `POTENCIAL` coincidente, la vincula y la pasa a `ACTIVO`. Completa los campos vacíos sin pisar los que cargó la Arquitecta, y devuelve los datos prellenados.
  - Si no hay, crea la ficha `ACTIVO`.
  - En los dos casos todo ocurre en una transacción.
- **Migración de datos (CA-1.6).**
  - Crea una ficha `ACTIVO` para cada usuario CLIENTE existente.
  - Remapea `contactos_adicionales.cliente_id`, que hasta ahora guardaba el id del usuario cliente, al id de la ficha nueva, y agrega la clave foránea.
  - Es idempotente.
- **Línea de tiempo.** Consulta agregada de citas, relevamientos, presupuestos y obras. Presupuestos y obras entran por puertos que devuelven `[]` hasta las specs 003 y 005.

### Contactos adicionales
- Se reutilizan la tabla y el alcance de 001/RF-8; no se duplican reglas.
- La 002 agrega el alta con invitación (la activación de la 001), el cambio de permiso y la revocación. Todo se audita y solo se permite con el cliente `ACTIVO`.
- La revocación cierra las sesiones del contacto en la misma transacción (T068 de la 001).

### Contactos externos
Entidad simple ligada a un cliente o a una obra, sin usuario. Ninguna ruta de autenticación los acepta.

### `agenda`
- **Citas.** Siguen la máquina de estados de `estados.md`.
  - Las transiciones van condicionadas por estado.
  - Reprogramar, en una transacción: la original pasa a `REPROGRAMADA` y se crea la nueva `AGENDADA` con `cita_anterior_id`.
  - Superposición (CA-4.2): aviso sin bloqueo. Cuentan las citas propias `AGENDADA` y los bloques "Ocupado" de Google.
- **Recordatorio a 24 h (CA-4.3).**
  - Es un job diferido con id derivado de la cita, que se cancela o reprograma junto con ella.
  - Al ejecutarse, vuelve a comprobar que la cita siga `AGENDADA` y que su fecha coincida. Si no, no envía nada.
- **Exporta** sus citas como actividades del calendario semanal de la spec 006.

### `google-calendar`
- **Conexión.** OAuth de la persona, con scope `calendar.events`. Los tokens se cifran con la misma clave derivada de `CIFRADO_CLAVE` que los secretos TOTP de la 001.
- **Publicación.** Al crear, mover o cancelar un evento se publica de forma asíncrona, a partir de los eventos de dominio de la cita. Así una caída de Google nunca hace fallar la operación de la agenda (CA-4.8).
- **Ocupados.** Se leen con `events.list` por rango, descartando los eventos que publica Innovarq y los marcados como libres (`transparent`): free/busy no permite distinguirlos y contaría las citas dos veces.
- **Fallas.** Una falla marca la conexión como `CON_ERROR` y avisa para reconectar.
- **Transferencia de la Arquitecta (CA-4.9).** `transferirArquitecta` (001) desconecta en su transacción la conexión de la saliente. Las citas futuras se publican en el calendario de la nueva cuando ella conecte el suyo.

### `relevamientos`
- Relevamiento con ambientes, medidas, observaciones, fotos y datos de ficha técnica.
- Expone `RelevamientoParaFicha` (lo consume la spec 005) y `AmbientesParaPresupuesto` (la spec 003).

### `almacenamiento` (común, extiende el de la 001)
- `AlmacenamientoPort` agrega `descargar`, `borrar` y `mover` (arquitectura §7), y mantiene `guardar` para no romper la foto de perfil de la 001.
- Adaptadores:
  - `AlmacenamientoLocal` (desarrollo y tests);
  - Google Drive (cuenta de servicio, una carpeta por cliente u obra).
- Subida reanudable y miniaturas en un worker.
- Las descargas pasan por la API, que valida el permiso, y no exponen enlaces de Drive.

### 4.1 Acciones de auditoría nuevas
Cada una lleva `detalle` con antes → después cuando aplica, nunca con el email ni el teléfono en claro:
- `CLIENTE_ALTA`, `CLIENTE_EDITADO`, `CLIENTE_INACTIVADO`, `CLIENTE_REACTIVADO`, `CLIENTE_VINCULADO`;
- `CONTACTO_ADICIONAL_ALTA`, `CONTACTO_ADICIONAL_PERMISO`, `CONTACTO_ADICIONAL_REVOCADO`;
- `CITA_AGENDADA`, `CITA_REALIZADA`, `CITA_CANCELADA`, `CITA_REPROGRAMADA`;
- `GOOGLE_CALENDAR_CONECTADO`, `GOOGLE_CALENDAR_DESCONECTADO`.

## 5. Modelo de datos
- **`clientes`:**
  - **Campos:** id, tipo (`PERSONA`, `EMPRESA`), nombre, apellido, razon_social, dni_cuit, condicion_iva, email (citext), telefono_e164, foto_key, como_conocio, canal_preferido, horario_contacto, estado, motivo_inactivacion, usuario_id (nullable).
  - **Índices únicos:**
    - `usuario_id`, parcial donde no es nulo;
    - `email`, parcial donde `estado <> 'INACTIVO'`;
    - `telefono_e164`, parcial donde `estado <> 'INACTIVO'`.
  - **CHECK `clientes_contacto_check` (T041):** `email IS NOT NULL OR telefono_e164 IS NOT NULL`.
- **`contactos_adicionales`:** se agrega la clave foránea de `cliente_id` a `clientes(id)`, con la migración de datos de §4. Revocación lógica (T043): `estado` (`ACTIVO`, `REVOCADO`), `revocado_en` y `revocado_por_id` (FK a `usuarios`, RESTRICT), con CHECK de coherencia; el único de (`usuario_id`, `cliente_id`) pasa a ser parcial donde `estado = 'ACTIVO'` para poder volver a invitar.
- **`contactos_externos`:** id, cliente_id (nullable), obra_id (nullable), nombre, rol, telefono, email, notas.
- **`citas`:** id, cliente_id, inicio (timestamptz), duracion_min, lugar, link, motivo (enum), estado, motivo_cancelacion, cita_anterior_id (única: una cita se reprograma una sola vez), google_event_id.
- **`relevamientos`:** id, cliente_id, cita_id, direccion, tipo_inmueble, piso, ascensor (bool), superficie_total, superficie_intervenir, estructura, estado_previo, servicios (jsonb), acopio, reglamento (jsonb).
- **`ambientes_relevados`:** id, relevamiento_id, tipo, nombre, largo, ancho, alto (numeric), observaciones.
- **`archivos`:** id, entidad, entidad_id, storage_key, nombre, mime, bytes, miniatura_key, subido_por. Es una tabla común que reutilizan otras specs.
- **`conexiones_google`:** usuario_id (pk), refresh_token cifrado, estado (`CONECTADA` o `CON_ERROR`), ultimo_error.

## 6. Contratos / interfaces
- **Clientes:**
  - `GET/POST /clientes` (lista paginada con cursor; `q` busca por nombre, email, teléfono o dirección de relevamiento; sin `estado` excluye los inactivos)
  - `GET /clientes/mios`: las fichas que ve el cliente (la suya) o el contacto (las de sus clientes)
  - `GET/PATCH /clientes/{id}`
  - `POST /clientes/{id}/inactivar` y `POST /clientes/{id}/reactivar`
  - `GET /clientes/{id}/linea-de-tiempo`
  - `GET /clientes/duplicados?email&telefono`
  - `GET /auth/registro-cliente/prellenado?token`: datos de la ficha del presupuesto para que el cliente los confirme (CA-1.4). `PresupuestoAceptadoPort.resolver` devuelve además el `clienteId` de la ficha
- **Contactos adicionales:** `POST /clientes/{id}/contactos-adicionales` y `PATCH|DELETE /contactos-adicionales/{id}`.
- **Contactos externos:** `GET/POST /contactos-externos`.
- **Agenda:**
  - `GET /agenda?desde&hasta`: citas más ocupados de Google.
  - `POST /citas`
  - `POST /citas/{id}/realizar`, `POST /citas/{id}/cancelar` y `POST /citas/{id}/reprogramar`; la última devuelve la cita nueva.
- **Integración con Google Calendar:** `GET /integraciones/google-calendar` (estado para Mi perfil), `POST /integraciones/google-calendar/conectar` y `DELETE /integraciones/google-calendar`. El puerto `CalendarioGooglePort` (conectar, crear, mover y cancelar eventos, ocupados) se reemplaza por un doble en los tests.
- **Relevamientos y archivos:**
  - `POST /relevamientos` y `PATCH /relevamientos/{id}`
  - `POST /relevamientos/{id}/ambientes`
  - subida reanudable tus en `/archivos/subidas` (metadatos: entidad `ambiente` o `relevamiento`, entidadId, nombre, tipo; imágenes y PDF, hasta 25 MB)
  - `GET /archivos/{id}` (descarga validada).
- **Eventos de dominio:** `CitaAgendada`, `CitaReprogramada`, `CitaCancelada` y `CitaRealizada`, por outbox (D-022). Los consumen google-calendar y los recordatorios (cola `recordatorios`, trabajo `recordatorio-{citaId}`).
- **Altas idempotentes (T033):** `POST /clientes`, `/citas`, `/relevamientos` y `/relevamientos/{id}/ambientes` aceptan un `id` UUID opcional generado por la app. Mismo `id` y mismo cuerpo → 200 con el recurso existente (sin repetir auditoría ni emails); otro cuerpo → 409 `ID_EN_USO`. Las respuestas de cliente, cita y ambiente incluyen `actualizadoEn`.
- **Respuestas:** `POST /citas` y `POST /citas/{id}/reprogramar` devuelven la cita con `superposiciones` (`CITA` u `OCUPADO`) y `confirmacionEnviada`; reprogramar acepta `enviarConfirmacion`. Los decimales (superficies, medidas) viajan como texto con dos decimales.
- **Contactos adicionales revocados (T043):** `DELETE /contactos-adicionales/{id}` no borra el vínculo: lo pasa a `REVOCADO` con fecha y autor, cierra sus sesiones y deja de dar acceso.
- **Errores nuevos (RFC 9457):** `CLIENTE_DUPLICADO` (409), `CLIENTE_NO_ACTIVO` (409, para contactos adicionales), `CLIENTE_INACTIVO` (409, citas, relevamientos y contactos externos de una ficha inactiva), `CONTACTO_REQUERIDO` (400, la ficha quedaría sin email ni teléfono) e `ID_EN_USO` (409).

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 | clientes | e2e: alta, duplicados (incluidas dos altas simultáneas), inactivar y reactivar (con transiciones simultáneas), vinculación y prellenado con un doble del link de presupuesto (la 003 todavía no existe), migración de cuentas previas |
| RF-2 | clientes (línea de tiempo, búsqueda) | e2e: búsqueda y filtros; línea de tiempo ordenada |
| RF-3 | contactos adicionales | e2e: invitación, cambio de permiso, revocación que cierra sesiones, rechazo con cliente no activo; CA-8.2 de la 001 sobre una ruta real |
| RF-4 | agenda, google-calendar | e2e: estados, reprogramación que crea una cita nueva, transiciones simultáneas y superposición; recordatorio determinista con el reloj falso (reprogramada, cancelada); Google con un doble: publicar, mover, cancelar, caída que no bloquea, desconexión al transferir la Arquitecta |
| RF-5 | relevamientos, almacenamiento | e2e: alta con ambientes y fotos; subida interrumpida y retomada; descarga con permiso |
| RF-6 | contactos externos | e2e: alta, y que nunca obtengan acceso |

## 8. Alternativas consideradas
- **Sincronización bidireccional completa con Google (importar eventos con detalle):** descartada. La spec pide solo publicar eventos y leer ocupados.
- **Subida directa del navegador a Drive:** descartada. Expondría credenciales o permisos de Drive y salteaba los controles de la API.
- **Reprogramar cambiando la fecha de la misma cita:** descartada en la clarificación ronda 2. Una cita nueva da un historial explícito y un horario por cita.
- **Detectar duplicados solo con una consulta previa:** insuficiente con altas simultáneas (lección N20 de la 001). Se suman índices únicos.

## 9. Riesgos y mitigaciones
- **Cuotas de las APIs de Google:** reintentos con backoff en el worker. La agenda propia nunca depende de Google.
- **Fotos pesadas con mala señal:** compresión en el cliente y subida reanudable.
- **Duplicados con datos distintos:** detección por email y teléfono normalizado, con la opción de abrir la ficha existente.
- **Migración de `contactos_adicionales.cliente_id`:** es idempotente y tiene un e2e sobre una base con datos de la 001.
- **Carreras en las transiciones:** `updateMany` condicionado y tests de concurrencia desde el principio, no en verificaciones posteriores.

## 10. Excepciones a la constitución
- Ninguna.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación |
| 2026-12-07 | Revisión tras cerrar la 001 y la clarificación ronda 2: concurrencia desde el diseño (índices únicos, transiciones condicionadas), lista de acciones auditadas, puertos existentes (`AlmacenamientoPort`, `ClientesPort`), migración de `contactos_adicionales`, recordatorio que sigue a la cita, desconexión de Google al transferir la Arquitecta, Administración solo con la ficha, paquetes oficiales de Nest, convenciones de tests |
| 2026-12-07 | Aprobado por Dani |
| 2026-12-08 | Fase 2 (tests): contratos precisados por los tests (lista y `mios` de clientes, prellenado, estado de Google, subida tus en `/archivos/subidas`, cola de recordatorios, formato de decimales) |
| 2026-12-08 | Ajustes tras la verificación (H13): ocupados con `events.list` y scope único `calendar.events`; rutas reales de T021 (`src/modules/archivos/` y `src/infraestructura/almacenamiento.ts`), T023–T025 (`web/app/(estudio)/…`) y T026 (`web/app/(auth)/registro/`); la subida tus (`/archivos/subidas`) sigue el protocolo tus 1.0 con metadatos `entidad`, `entidadId`, `nombre` y `tipo` (MIME, que se comprueba con los bytes reales al terminar), y queda fuera de OpenAPI porque no es REST; Fase 6 (T030–T039) |
| 2026-12-08 | Re-verificación (H13, H17, H22): §6 con altas idempotentes, reprogramación con avisos, revocación lógica de contactos y errores nuevos. Orígenes de desarrollo: `CORS_ORIGENES_EXTRA` en el backend (solo http/https, rechazado en producción) y `DEV_HOSTS_EXTRA` en la web, que llama a la API en el host desde el que se abrió la página. La migración `20261207120000_clientes_agenda_relevamiento` se editó en T038 antes de llegar a `main`; desde ahora los cambios de esquema van siempre en migraciones nuevas. Fase 7 (T040–T044) |
