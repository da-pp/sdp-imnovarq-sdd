# Spec 002: Clientes, agenda y relevamiento

- **Estado:** Aprobado
- **Fecha:** 2026-12-07
- **Rama sugerida:** `002-clientes-agenda-relevamiento`

## 1. Resumen
Que la arquitecta registre a cada cliente potencial, agende citas y releve el lugar con fotos y medidas, para tener todo listo al armar el presupuesto. No hay captación pública: el cliente contacta a la arquitecta por fuera del sistema (MVP §1).

## 2. Contexto y motivación
- **Fuentes:** MVP §2 (etapa 1), §3.1 Comercial, §13.2, §15.6 (contactos externos) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Todo: clientes, contactos, agenda, relevamientos, contactos externos |
| Administración | Solo la ficha del cliente en lectura (datos de contacto y fiscales) para cobros; no ve citas ni relevamientos |
| Cliente | Sus propios datos y contactos adicionales (lectura de contactos) |
| Diseñador | Fotos del relevamiento y reglamento, vía la ficha técnica de la obra asignada (spec 005) |
| Contratista, Sis | — |

## 4. Historias de usuario
- **HU-1:** Como Arquitecta, quiero cargar un cliente con sus datos de contacto, para agendarle una cita y presupuestarlo, aunque todavía no tenga cuenta. (→ RF-1)
- **HU-2:** Ficha del cliente con historial (→ RF-2)
- **HU-3:** Como Arquitecta, quiero sumar, a pedido del cliente, otras personas con acceso a su obra. (→ RF-3)
- **HU-4:** Como Arquitecta, quiero agendar citas con clientes, para organizar mis reuniones y visitas. (→ RF-4)
- **HU-5:** Como Arquitecta, quiero registrar el relevamiento desde el celular, en el lugar, para presupuestar con datos reales. (→ RF-5)
- **HU-6:** Como Arquitecta, quiero guardar contactos sin usuario vinculados a una obra o cliente (encargado, administración del edificio, vecinos, proveedores), para vincularlos luego a entregas e incidencias. (→ RF-6)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Solo la Arquitecta crea y edita clientes, citas y relevamientos.
2. Un cliente `Potencial` no tiene cuenta; no recibe notificaciones del sistema salvo emails que la arquitecta dispara (confirmación de cita, link de presupuesto).
3. No se borran clientes con presupuestos u obras; se marcan `Inactivo`.
4. Los estados del cliente y de la cita, y sus transiciones, están en `.sdd/base/estados.md`; toda transición queda en la auditoría.

### RF-1: Registrar un cliente potencial (Arquitecta)

Como Arquitecta, quiero cargar un cliente con sus datos de contacto, para agendarle una cita y presupuestarlo, aunque todavía no tenga cuenta.

**Criterios de aceptación**
- **CA-1.1** Dado que estoy en Clientes, cuando cargo nombre, apellido y al menos un medio de contacto (teléfono o email) y guardo, entonces el cliente queda en estado `Potencial`.
- **CA-1.2** Si el email o el teléfono ya existen en otro cliente, el sistema me avisa y me ofrece abrir esa ficha en lugar de duplicar.
- **CA-1.3** Puedo cargar opcionalmente: tipo (persona o empresa), razón social, DNI o CUIT, condición frente al IVA, cómo conoció al estudio, canal preferido y horario de contacto.
- **CA-1.4** Cuando el cliente crea su cuenta al aceptar un presupuesto (001/RF-2), la cuenta se vincula a esta ficha y el cliente pasa a `Activo`; los datos que él cargue completan los vacíos y nunca pisan los que ya cargó la arquitecta (los valores distintos quedan registrados en la auditoría del vínculo, sin notificación); al crear la cuenta se le muestran prellenados para que los confirme o corrija.
- **CA-1.5** Puedo marcar un cliente como `Inactivo` (con motivo opcional) y reactivarlo cuando quiera: vuelve a `Activo` si tiene cuenta y a `Potencial` si no. Un cliente inactivo no aparece en la búsqueda salvo que filtre por ese estado.
- **CA-1.6** Las cuentas de cliente creadas antes de esta spec (001/RF-2) tienen su ficha en estado `Activo`, con los datos que ya cargaron.

### RF-2: Ficha del cliente con historial

**Criterios de aceptación**
- **CA-2.1** La ficha muestra datos, contactos adicionales, citas, relevamientos, presupuestos (con estado y versión), obras y una línea de tiempo con todo lo anterior ordenado por fecha.
- **CA-2.2** Desde la ficha puedo agendar una cita, iniciar un relevamiento o crear un presupuesto.
- **CA-2.3** Puedo buscar clientes por nombre, email, teléfono o dirección de obra, y filtrar por estado (`Potencial`, `Activo`, `Inactivo`).

### RF-3: Contactos adicionales (Arquitecta)

Como Arquitecta, quiero sumar, a pedido del cliente, otras personas con acceso a su obra.

Qué ve y qué puede hacer cada permiso ya está definido en 001/RF-8; esta spec agrega su gestión desde la ficha del cliente.

**Criterios de aceptación**
- **CA-3.1** Cargo nombre, apellido, email, relación (pareja, socio, administrador del edificio, otro) y permiso (`Solo lectura` o `Completo`).
- **CA-3.2** El contacto recibe una invitación por email para crear su acceso (001/RF-8).
- **CA-3.3** Puedo cambiar el permiso o revocar el acceso en cualquier momento; queda registrado.
- **CA-3.4** Solo se pueden agregar a clientes con cuenta `Activa`.

### RF-4: Agendar una cita

Como Arquitecta, quiero agendar citas con clientes, para organizar mis reuniones y visitas.

**Criterios de aceptación**
- **CA-4.1** Cargo cliente, fecha, hora de inicio, duración, lugar (dirección o "virtual" con link) y motivo (primera reunión, relevamiento, presentación de presupuesto, otro).
- **CA-4.2** Si la cita se superpone con otra cita mía, el sistema me avisa pero me deja guardar.
- **CA-4.3** Si el cliente tiene email, puedo enviarle la confirmación con la fecha y la dirección, y le llega un recordatorio automático por email 24 h antes. El recordatorio sigue a la cita: si se reprograma, se envía 24 h antes de la nueva; si se cancela o ya se realizó, no se envía.
- **CA-4.4** Estados de la cita: `Agendada` → `Realizada` / `Cancelada` (motivo) / `Reprogramada`. Al reprogramar, la cita original queda `Reprogramada` y se crea una cita nueva `Agendada` con la nueva fecha, enlazada a la anterior; así el historial muestra cada horario. `Realizada`, `Cancelada` y `Reprogramada` son finales.
- **CA-4.5** Veo mis citas en una agenda con vista de día, semana y mes, junto con las demás actividades de mi calendario semanal (spec 006).
- **CA-4.6** Puedo conectar mi Google Calendar desde Mi perfil. Dado que está conectado, cuando creo, reprogramo o cancelo una cita, entonces el evento se crea, mueve o cancela en mi Google Calendar. Las entregas (spec 009) y las visitas de compras (spec 013) se suman en sus specs con el mismo mecanismo.
- **CA-4.7** Dado que está conectado, los eventos de mi Google Calendar se muestran en la agenda como "Ocupado" (sin detalle) y cuentan para el aviso de superposición de CA-4.2.
- **CA-4.8** Si la conexión con Google falla o se revoca, la agenda del sistema sigue funcionando y se me avisa para reconectar.
- **CA-4.9** La conexión con Google Calendar es de la persona, no del rol. Al transferir el rol de Arquitecta (001/CA-6.5) se desconecta la saliente; las citas futuras se publican en el calendario de la nueva Arquitecta cuando ella conecte el suyo.

### RF-5: Relevamiento con fotos y medidas

Como Arquitecta, quiero registrar el relevamiento desde el celular, en el lugar, para presupuestar con datos reales.

**Criterios de aceptación**
- **CA-5.1** Creo un relevamiento vinculado al cliente (y opcionalmente a una cita) con dirección, tipo de inmueble (departamento, casa, oficina, local), piso y ascensor, superficie total y a intervenir.
- **CA-5.2** Agrego ambientes (cocina, baño, dormitorio, living, oficina, otro); en cada uno cargo medidas (largo, ancho, alto), observaciones y varias fotos.
- **CA-5.3** Las fotos se pueden sacar con la cámara del celular o subir desde la galería; se comprimen antes de subir y la subida se reanuda si se corta la señal (MVP §20.5).
- **CA-5.4** Registro el estado previo y los datos de la ficha técnica que ya conozco: tipo de estructura, servicios disponibles (agua, luz, gas), zonas de acopio y descarga, reglamento del edificio (horarios de ruido, carga y descarga, uso del ascensor).
- **CA-5.5** Puedo adjuntar archivos (planos existentes, reglamento en PDF).
- **CA-5.6** Al crear la obra (spec 005), los datos del relevamiento prellenan la ficha técnica y las fotos se archivan en la carpeta Ficha técnica.
- **CA-5.7** Al crear el presupuesto (spec 003) puedo partir del relevamiento: los ambientes relevados se proponen como ambientes del presupuesto.

### RF-6: Contactos externos (Arquitecta)

Como Arquitecta, quiero guardar contactos sin usuario vinculados a una obra o cliente (encargado, administración del edificio, vecinos, proveedores), para vincularlos luego a entregas e incidencias.

**Criterios de aceptación**
- **CA-6.1** Cargo nombre, rol, teléfono, email y notas.
- **CA-6.2** Un contacto externo nunca recibe acceso al sistema.

## 6. Requisitos no funcionales
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría, montos exactos).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
Cuenta del cliente (la crea él al aceptar, spec 001). Presupuesto (spec 003). Pantalla del cliente para ver su ficha y sus contactos (portal del cliente; la API `GET /clientes/mios` ya existe). Anticipación configurable del recordatorio de cita (hoy 24 h fijas; spec 020). Visita de compras (spec 013). Landing o formulario público (fuera del MVP).

## 9. Dependencias y supuestos
- **Depende de:** 001
- **La usan:** 003, 005

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Cliente | id, tipo (persona/empresa), nombre, apellido, razón social, DNI/CUIT, condición IVA, email, teléfono, foto, cómo conoció al estudio, canal preferido, horario de contacto, estado, motivo de inactivación, usuario vinculado |
| Cita | id, cliente, fecha y hora, duración, lugar o link, motivo, estado, motivo de cancelación, cita anterior (si nace de una reprogramación) |
| Relevamiento | id, cliente, cita, dirección, tipo de inmueble, piso, ascensor, superficies, estructura, estado previo, servicios, acopio, reglamento, adjuntos |
| AmbienteRelevado | relevamiento, tipo, nombre, medidas, observaciones, fotos |
| ContactoExterno | id, obra o cliente, nombre, rol, teléfono, email, notas |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Sincronizar con Google Calendar? → **Sí, en el MVP** (CA-4.6 a CA-4.8): el sistema publica sus eventos en el calendario de la arquitecta y lee sus horarios ocupados. Decisión D-007.
- ¿Recordatorio automático de cita? → **Sí**, por email 24 h antes (CA-4.3).
- ¿Datos prellenados al crear la cuenta? → **Sí**, el cliente los confirma o corrige (CA-1.4).

### Clarificaciones, ronda 2 (2026-12-07, tras cerrar la 001)
- ¿Cómo pasa un cliente a `Inactivo`? → **Manual y reversible** por la Arquitecta (CA-1.5).
- ¿Qué pasa con la cita al reprogramar? → **La original queda `Reprogramada` y nace una nueva** enlazada (CA-4.4).
- ¿Qué sincroniza Google Calendar y qué pasa al transferir el rol? → **Solo citas** en esta spec; **la conexión es personal** (CA-4.6, CA-4.9).
- ¿Qué ve Administración? → **Solo la ficha** (contacto y fiscales); la celda de la matriz pasa a `P` (§3).
- Sin pregunta, por consecuencia directa: el recordatorio sigue a la cita (CA-4.3); las cuentas de cliente previas reciben ficha `Activo` (CA-1.6); los contactos adicionales reutilizan las reglas de 001/RF-8 (RF-3).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 1: sincronización con Google Calendar, recordatorio de cita, datos prellenados |
| 2026-12-07 | Aprobada por Dani |
| 2026-12-07 | Clarificación ronda 2 (tras cerrar la 001): estados de cliente y cita, reprogramación, alcance de Google Calendar y transferencia de la Arquitecta, visibilidad de Administración, recordatorio, fichas de cuentas previas, contactos sobre 001/RF-8 (CA-1.5, 1.6, 4.9 nuevos; CA-4.3, 4.4, 4.6 precisados) |
| 2026-12-07 | Aprobada por Dani tras la ronda 2 |
| 2026-12-08 | Ajustes tras la verificación: CA-1.4 precisado (los conflictos del prellenado quedan en la auditoría, sin notificación — H5); fuera de alcance la pantalla del cliente (H14) y el recordatorio configurable (spec 020) |
