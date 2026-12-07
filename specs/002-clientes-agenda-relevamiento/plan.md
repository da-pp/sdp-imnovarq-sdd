# Plan técnico 002: Clientes, agenda y relevamiento

- **Estado:** Aprobado
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-07

## 1. Enfoque general
Tres módulos del backend: `clientes` (ficha, contactos adicionales, contactos externos y línea de tiempo), `agenda` (citas con estados, recordatorios y sincronización con Google Calendar) y `relevamientos` (ambientes, medidas, fotos y datos de ficha técnica). Las fotos usan el módulo común `almacenamiento` (adaptador Google Drive, D-011) con subida reanudable. En la web, la Arquitecta tiene lista y ficha de clientes, agenda (día, semana, mes) y un relevamiento mobile-first pensado para cargar en el lugar.

## 2. Contexto técnico
- Lenguaje / versión: TypeScript; NestJS + Prisma.
- Dependencias principales: `googleapis` (Calendar API v3 y Drive), servidor tus (`@tus/server`) para subidas reanudables, `sharp` para miniaturas, BullMQ para recordatorios y sincronización.
- Almacenamiento: PostgreSQL; archivos en Google Drive vía `AlmacenamientoPort`.
- Testing: Vitest, Supertest + Testcontainers; Google simulado con un adaptador falso en tests.
- Código existente afectado: módulos `auth`, `permisos`, `auditoria`, `notificaciones-basicas` de la spec 001.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| II. Visibilidad en backend | Sí | Solo Arquitecta escribe; Administración lee datos de contacto y fiscales; cliente ve lo suyo |
| IV. Trazabilidad | Sí | Reprogramaciones conservan la cita anterior; cambios de permisos de contactos auditados |
| VI. Mobile-first | Sí | Relevamiento diseñado para celular con cámara y subida reanudable |
| IX. Almacenamiento intercambiable | Sí | Fotos y adjuntos solo vía `AlmacenamientoPort` |

## 4. Arquitectura y componentes
- **clientes:** CRUD con detección de duplicados por email o teléfono normalizado (E.164); estados `POTENCIAL`, `ACTIVO`, `INACTIVO`; vinculación con la cuenta creada en 001/RF-2 (los datos de la ficha se devuelven prellenados para que el cliente confirme); línea de tiempo como consulta agregada de citas, relevamientos, presupuestos y obras.
- **contactos adicionales:** alta con invitación (usa la activación de 001), cambio de permiso y revocación; solo con cliente `ACTIVO`.
- **contactos externos:** entidad simple ligada a cliente u obra, sin usuario.
- **agenda:** citas con máquina de estados (`AGENDADA` → `REALIZADA` / `CANCELADA` / `REPROGRAMADA`), aviso de superposición (citas propias + bloques "Ocupado" de Google), email de confirmación y recordatorio 24 h antes (job programado). Exporta su calendario también como eventos del calendario semanal (spec 006).
- **google-calendar:** conexión OAuth de la Arquitecta (scopes `calendar.events` y `calendar.freebusy`), tokens cifrados; publica, mueve o cancela eventos por evento de dominio; consulta free/busy por rango para la vista de agenda; si la conexión falla, marca el estado y avisa sin bloquear la agenda.
- **relevamientos:** relevamiento con ambientes, medidas, observaciones, fotos y datos de ficha técnica; expone `RelevamientoParaFicha` (consumido por spec 005) y `AmbientesParaPresupuesto` (spec 003).
- **almacenamiento (común):** `AlmacenamientoPort` + adaptador Drive (cuenta de servicio, carpeta por cliente u obra), subida tus, miniaturas en worker, descargas por URL firmada propia de la API.

## 5. Modelo de datos
- `clientes`: id, tipo (`PERSONA`, `EMPRESA`), nombre, apellido, razon_social, dni_cuit, condicion_iva, email (citext), telefono_e164, foto_key, como_conocio, canal_preferido, horario_contacto, estado, usuario_id nullable único.
- `contactos_externos`: id, cliente_id nullable, obra_id nullable, nombre, rol, telefono, email, notas.
- `citas`: id, cliente_id, inicio timestamptz, duracion_min, lugar, link, motivo enum, estado, motivo_cancelacion, cita_anterior_id, google_event_id.
- `relevamientos`: id, cliente_id, cita_id, direccion, tipo_inmueble, piso, ascensor bool, superficie_total, superficie_intervenir, estructura, estado_previo, servicios jsonb, acopio, reglamento jsonb.
- `ambientes_relevados`: id, relevamiento_id, tipo, nombre, largo, ancho, alto (numeric), observaciones.
- `archivos`: id, entidad, entidad_id, storage_key, nombre, mime, bytes, miniatura_key, subido_por (tabla común reutilizada por otras specs).
- `conexiones_google`: usuario_id, refresh_token cifrado, estado, ultimo_error.

## 6. Contratos / interfaces
- `GET/POST /clientes` · `GET/PATCH /clientes/{id}` · `GET /clientes/{id}/linea-de-tiempo` · `GET /clientes/duplicados?email&telefono`.
- `POST /clientes/{id}/contactos-adicionales` · `PATCH|DELETE /contactos-adicionales/{id}`.
- `GET/POST /contactos-externos`.
- `GET /agenda?desde&hasta` (citas + ocupados de Google) · `POST /citas` · `POST /citas/{id}/realizar|cancelar|reprogramar`.
- `POST /integraciones/google-calendar/conectar` · `DELETE /integraciones/google-calendar`.
- `POST /relevamientos` · `PATCH /relevamientos/{id}` · `POST /relevamientos/{id}/ambientes` · subida `POST /archivos` (tus).
- Eventos: `CitaCreada`, `CitaReprogramada`, `CitaCancelada` (consumidos por google-calendar y recordatorios).

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 | clientes | e2e alta, duplicados, vinculación con cuenta y prellenado |
| RF-2 | clientes (línea de tiempo, búsqueda) | e2e búsqueda y filtros; línea de tiempo ordenada |
| RF-3 | contactos adicionales | e2e invitación, cambio de permiso, revocación, requisito de cliente activo |
| RF-4 | agenda, google-calendar | e2e estados y superposición; unit del job de recordatorio; integración con adaptador falso de Google |
| RF-5 | relevamientos, almacenamiento | e2e alta con ambientes y fotos; subida reanudable interrumpida y retomada |
| RF-6 | contactos externos | e2e alta y que nunca tengan acceso |

## 8. Alternativas consideradas
- **Sincronización bidireccional completa con Google (importar eventos con detalle):** descartada; la spec pide solo publicar eventos y leer ocupados.
- **Subida directa del navegador a Drive:** descartada; expondría credenciales o permisos de Drive y saltearía los controles de la API.

## 9. Riesgos y mitigaciones
- Límites de cuota de las APIs de Google → reintentos con backoff en worker; la agenda propia nunca depende de Google.
- Fotos pesadas con mala señal → compresión en el cliente y subida tus reanudable.
- Duplicados de clientes con datos distintos → detección por email y teléfono normalizado, y opción de abrir la ficha existente.

## 10. Excepciones a la constitución
- Ninguna.
