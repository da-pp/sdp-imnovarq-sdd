# Plan técnico 005: Obras, ficha técnica y checklist del cliente

- **Estado:** Aprobado
- **Spec:** [spec.md](./spec.md)
- **Fecha:** 2026-12-07

## 1. Enfoque general
Módulo `obras` como agregado central: se crea al consumir `SenaValidada`, con ficha técnica prellenada desde el relevamiento, carpetas de documentos y checklist del cliente. Implementa la máquina de estados de la obra con guardas explícitas (inicio, suspensión, reanudación, cancelación con cálculo de saldo), el equipo asignado, la carpeta de obra con su resumen y el dashboard global de la Arquitecta. Las condiciones que dependen de módulos posteriores (tareas asignadas, diseño aprobado, línea base, generación de tareas) se consultan por puertos que se completan en 006, 007 y 008.

## 2. Contexto técnico
- Lenguaje / versión: TypeScript; NestJS + Prisma.
- Dependencias principales: BullMQ (recordatorios del checklist), Resend, worker de PDF (no se usa aún).
- Almacenamiento: PostgreSQL; adjuntos en `AlmacenamientoPort`; carpetas fijas en el módulo mínimo de documentos.
- Testing: Vitest, Supertest + Testcontainers, tests de la máquina de estados con todas las transiciones prohibidas.
- Código existente afectado: `SenaValidada` (004), `RelevamientoParaFicha` (002), presupuestos (003), estado de cuenta y pagos (004) para el saldo al cancelar.

## 3. Comprobación de la constitución
| Principio | ¿Cumple? | Nota |
|-----------|----------|------|
| I. El flujo arranca con el pago | Sí | La obra solo se crea por `SenaValidada` |
| II. Visibilidad en backend | Sí | Vistas por perfil de la carpeta de obra; Administración sin diseño; Sis solo total de obras iniciadas |
| III. La arquitecta aprueba | Sí | Solo la Arquitecta inicia, suspende, reanuda y cancela |
| IV. Trazabilidad | Sí | `cambios_estado_obra` con motivo y visibilidad para el cliente; historial de la ficha |

## 4. Arquitectura y componentes
```mermaid
stateDiagram-v2
  [*] --> PENDIENTE_DE_INICIO: SenaValidada
  PENDIENTE_DE_INICIO --> EN_CURSO: iniciar (guardas)
  EN_CURSO --> SUSPENDIDA: suspender (motivo)
  SUSPENDIDA --> EN_CURSO: reanudar
  PENDIENTE_DE_INICIO --> CANCELADA: cancelar
  EN_CURSO --> CANCELADA: cancelar
  SUSPENDIDA --> CANCELADA: cancelar
  EN_CURSO --> FINALIZADA: conformidad (spec 019)
```
- **creación:** suscriptor de `SenaValidada` (idempotente por presupuesto) crea obra, ficha prellenada, carpetas fijas (puerto `DocumentosPort`, mínimo en esta spec y completo en 017), checklist por ambiente y solicita la generación de tareas (puerto `GeneradorTareasPort`, 007).
- **ficha técnica:** entidad 1 a 1 con historial de cambios; expone horarios y reglamento para el cronograma (006) y entregas (009).
- **equipo:** diseñador opcional (obra "sin diseño" si no hay); los contratistas se derivan de las tareas.
- **checklist:** ítems por ambiente con fecha límite; el cliente completa; job de recordatorios; expone `ChecklistCompletoPort` para la liberación de v1 por ambiente (008).
- **inicio:** servicio `CondicionesInicio` que devuelve la lista de condiciones con estado y link: seña validada, cronograma armado (006), tareas asignadas y aceptadas (007), diseño cerrado si la obra tiene diseño (008). Al iniciar emite `ObraIniciada` (006 congela la línea base).
- **suspender / reanudar:** con motivo y flag de visibilidad para el cliente; emite eventos para pausar tareas y recalcular el cronograma.
- **cancelar:** confirmación reforzada; cierra tareas abiertas (puerto) y calcula el saldo por moneda: cobrado − (tareas aprobadas a precio de presupuesto + compras y encargos comprometidos + gastos del cliente). Los sumandos de módulos aún no implementados se consultan por puertos que devuelven cero. Las cuotas Programadas, Habilitadas y Vencidas pasan a `ANULADA` (T035). Administración confirma: si el cliente debe, se crea en la misma transacción la cuota «Saldo por cancelación» (con `obraId`, habilitada; si se rechazan sus comprobantes vuelve a Habilitada, no se anula); si el estudio devuelve, queda Confirmada hasta registrar la devolución; con saldo cero, Saldada. El consumidor de `cobros.cuota-pagada` salda la liquidación de esa cuota. La devolución (`POST …/liquidacion-cancelacion/devolucion`, multipart, Administración) se numera `DEV-AAAA-NNNN`, deja la liquidación Saldada, audita `DEVOLUCION_REGISTRADA` y emite `obras.devolucion-registrada` (clave propia); su consumidor archiva la constancia en PDF (plantilla del recibo) y la manda al titular (T036, N-017).
- **carpeta y dashboard:** consultas de lectura por perfil (resumen, lista filtrada, dashboard global).

## 5. Modelo de datos
- `obras`(id, nombre, cliente_id, presupuesto_id único, estado, tiene_diseno bool, disenador_id nullable, meses_garantia, fecha_inicio, fecha_fin_estimada, fecha_fin_real, created_at).
- `fichas_tecnicas`(obra_id PK, direccion, superficie_total, superficie_intervenir, tipo_inmueble, piso, ascensor, estructura, estado_previo, servicios jsonb, acopio, horarios_permitidos jsonb, reglamento jsonb, gremios text[], permisos jsonb).
- `historial_ficha`(obra_id, campo, antes, despues, usuario_id, fecha).
- `items_checklist`(id, obra_id, ambiente, concepto, medidas, modelo, foto_key, fecha_limite, estado `PENDIENTE|COMPLETO`).
- `cambios_estado_obra`(id, obra_id, de, a, motivo, visible_cliente bool, usuario_id, fecha).
- `liquidaciones_cancelacion`(id, obra_id, moneda, cobrado, ejecutado, comprometido, gastos, saldo, estado `PROPUESTA|CONFIRMADA|SALDADA`, confirmado_por, cuota_id, saldada_en).
- `devoluciones`(id, liquidacion_id único, monto, moneda, medio, fecha, adjunto_id, numero `DEV-AAAA-NNNN`, pdf_key, registrada_por, created_at).

## 6. Contratos / interfaces
- `GET /obras?estado&orden` · `GET /obras/{id}` (vista por perfil) · `PATCH /obras/{id}` (nombre, diseñador, garantía).
- `GET/PATCH /obras/{id}/ficha-tecnica` · `GET /obras/{id}/ficha-tecnica/historial`.
- `GET /obras/{id}/checklist` · `POST|PATCH|DELETE /obras/{id}/checklist/{item}` (Arquitecta) · `PATCH /obras/{id}/checklist/{item}/completar` (Cliente).
- `GET /obras/{id}/condiciones-inicio` · `POST /obras/{id}/iniciar` · `/suspender {motivo, visibleCliente}` · `/reanudar {motivo}` · `/cancelar {motivo}`.
- `GET /obras/{id}/liquidacion-cancelacion` · `POST /obras/{id}/liquidacion-cancelacion/confirmar` · `POST /obras/{id}/liquidacion-cancelacion/devolucion` (Administración) · `GET /devoluciones/{id}/pdf` (estudio y cliente dueño); `GET /estado-de-cuenta` suma `devoluciones`.
- `GET /dashboard` (Arquitecta).
- Eventos: `ObraCreada`, `ObraIniciada`, `ObraSuspendida`, `ObraReanudada`, `ObraCancelada`.
- Errores: `CONDICIONES_INICIO_INCUMPLIDAS {condiciones[]}`, `TRANSICION_NO_PERMITIDA`, `OBRA_YA_CREADA`.

## 7. Mapeo requisitos → diseño
| Requisito | Componente(s) | Estrategia de test |
|-----------|---------------|--------------------|
| RF-1 | creación | e2e `SenaValidada` crea obra, ficha, carpetas y checklist; idempotencia |
| RF-2 | ficha técnica | e2e prellenado desde relevamiento; historial |
| RF-3 | equipo | e2e diseñador opcional y obra sin diseño; notificación |
| RF-4 | checklist | e2e carga, completado por cliente, recordatorios; puerto para 008 |
| RF-5 | condiciones de inicio | unit por condición con puertos simulados; e2e inicio bloqueado y exitoso |
| RF-6 | suspender / reanudar | e2e con motivo y visibilidad al cliente |
| RF-7 | cancelar, liquidación | unit del cálculo de saldo por moneda; e2e propuesta y confirmación por Administración |
| RF-8 | carpeta, lista, dashboard | e2e vistas por perfil; tests de visibilidad |

## 8. Alternativas consideradas
- **Crear la obra al aceptar el presupuesto:** descartada por la Constitución I.
- **Resolver el saldo de cancelación fuera del sistema:** descartada por clarificación (lo calcula el sistema).

## 9. Riesgos y mitigaciones
- Guardas de inicio incompletas hasta tener 006, 007 y 008 → los puertos devuelven "no cumplido" por defecto (seguro), y un flag de entorno de desarrollo permite simularlos.
- Doble creación por reintento del evento → restricción única en `presupuesto_id` e idempotencia del suscriptor.

## 10. Excepciones a la constitución
- Ninguna.
