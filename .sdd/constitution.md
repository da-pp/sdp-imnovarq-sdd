# Constitución del proyecto Innovarq

> Principios no negociables. Todo plan e implementación debe cumplirlos o justificar la excepción.
> Versión: 1.0 · Fecha: 2026-12-07 · Estado: Borrador
**Fuentes:** `docs/fuentes/INNOVARQ_MVP_DEFINICION.md` (manda) y `docs/fuentes/INNOVARQ_DOCUMENTO_MAESTRO.md` (solo donde el MVP no dice nada). Base transversal en `.sdd/base/`.

Estos principios valen para todas las specs, planes y tareas. Una spec que contradiga un principio no se implementa hasta corregir la spec o enmendar la constitución (con versión y motivo).

## I. El flujo arranca con el pago, no con la aceptación
La obra existe recién cuando Administración valida el pago inicial (cuota 1 o seña). Antes de eso solo hay cliente, cita, relevamiento y presupuesto. No hay simulador ni cotizador público.

## II. La visibilidad por perfil es una regla de negocio, no un detalle de interfaz
- Seis perfiles: Arquitecta, Diseñador, Cliente, Administración, Contratista y Administrador del sistema.
- El cliente **nunca** ve costos, márgenes, tareas rechazadas, correcciones ni incidencias internas, y nunca escribe a contratistas.
- El diseñador nunca ve el presupuesto. Administración nunca ve el diseño ni las fotos de obra. El Administrador del sistema no ve montos, chats, fotos, documentos ni datos de clientes (salvo soporte con consentimiento y auditado).
- Los filtros de visibilidad se aplican **en el backend**. La interfaz solo refleja lo que la API ya filtró.
- Toda spec incluye una sección "Qué ve y qué hace cada perfil".

## III. La arquitecta aprueba; el sistema lo registra
Las decisiones clave pasan por la arquitecta: iniciar obra, aprobar tareas (con foto), liberar la v1 del diseño, aprobar y comprar materiales. Una tarea solo se notifica al cliente y queda "a pagar" después de esa aprobación.

## IV. Trazabilidad completa
- No se borra lo que tiene valor de respaldo: versiones de presupuesto y diseño, mensajes de chat (edición solo 5 minutos), documentos (versionados), cambios de estado.
- Aceptación de términos: fecha, hora, IP y User-Agent.
- Auditoría de acciones críticas: logins, cambios de CBU, permisos, plantillas, parámetros, accesos de soporte.
- Cada entidad con ciclo de vida tiene una máquina de estados explícita en `.sdd/base/estados.md`. Las transiciones no permitidas se rechazan en el backend.

## V. API primero
Toda la lógica de negocio vive en un backend con API documentada (OpenAPI). La web Next.js es un cliente más; la futura app React Native + Expo usa la misma API sin cambios. Autenticación con tokens apta para web y app, 2FA obligatorio para Arquitecta, Administración y Administrador del sistema.

## VI. Web y PWA ahora, mobile-first donde importa
El MVP es web + PWA instalable con push. Las pantallas de contratista, cliente y aprobaciones de la arquitecta se diseñan primero para celular. Los registros llevan identificador generado en el cliente y fecha de modificación, para habilitar el modo sin conexión de la app futura.

## VII. Pensado para un estudio argentino
Pesos con precio fijo en el presupuesto de obra; USD admitido en encargos y cuenta corriente. Transferencia con comprobante y efectivo con recibo. Sin facturación fiscal en el MVP: solo recibos internos numerados, preparados para sumar ARCA después. Días hábiles con feriados nacionales.

## VIII. Configurable sin tocar código
Parámetros del negocio (vigencias, umbrales, horarios, turnos, feriados, recordatorios), roles y permisos, plantillas de comprobantes y datos de marca se configuran desde el sistema. Los cambios aplican hacia adelante: no alteran documentos ya emitidos ni presupuestos ya enviados.

## IX. Almacenamiento intercambiable
Los archivos se guardan detrás de una capa de almacenamiento abstracta (Drive o VPS en el MVP, NAS después) para migrar sin cambiar funcionalidad.

## X. Simple, con identidad propia
- Una acción principal por pantalla; el inicio de cada perfil es su árbol de pendientes por obra.
- Lenguaje sin jerga para cliente y contratista.
- Estética Innovarq: tinta `#111110`, salvia `#82866F`, marfil `#F1EDE4`, Cormorant Garamond + Inter, bordes de 1px, sin border-radius. Inspiración material sutil; si una metáfora confunde, gana la versión simple.
- Accesibilidad: contraste suficiente, áreas táctiles de 44 px o más, respeto por "reducir movimiento".

## XI. Calidad
- Cada spec define criterios de aceptación verificables (Dado / Cuando / Entonces).
- Las reglas de visibilidad, las máquinas de estado y los cálculos (cronograma, cuotas, saldos, avance) tienen tests automatizados.
- Nada fuera del MVP (sección 6 del MVP) entra sin enmendar el alcance.

## Stack y restricciones técnicas
- Backend: NestJS (TypeScript) + PostgreSQL con Prisma, API REST documentada con OpenAPI (D-005).
- Frontend: Next.js + PWA. App futura: React Native + Expo.
- Detalle en `docs/plan-tecnico/`.

## Gobierno
- Ante contradicción entre fuentes manda el documento MVP; si el propio MVP se contradice, se decide con Dani y se registra en `.sdd/base/decisiones.md`.
- Enmiendas: se sube la versión, se anota el motivo y se revisan las specs afectadas.

### Historial
| Versión | Fecha | Cambio |
|---------|-------|--------|
| 1.0 | 2026-12-07 | Versión inicial a partir de los documentos MVP y maestro |
