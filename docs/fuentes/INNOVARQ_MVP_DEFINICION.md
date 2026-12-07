# INNOVARQ — Definición funcional del MVP

**Fecha:** 3 de diciembre de 2026
**Estado:** definición acordada en sesión de análisis funcional. Reemplaza al documento maestro donde haya diferencias.

## 1. Cambios respecto al documento maestro

| Tema | Antes | MVP |
|---|---|---|
| Captación | Simulador/cotizador público (CU01–CU05) | **Eliminado.** El cliente contacta a la arquitecta, se pacta una cita y ella arma el presupuesto en el sistema |
| Inicio del flujo | Aceptación del presupuesto | **Pago inicial validado por Administración** |
| Roles | 13 roles | **5 roles:** Arquitecta, Diseñador, Cliente, Administración, Contratista |
| Compras | Órdenes de compra con aprobación de Director | El contratista pide materiales; la arquitecta aprueba y compra |
| Notificaciones | Email, app, WhatsApp | App + email (WhatsApp en una etapa posterior) |

## 2. Flujo de punta a punta

```
1. COMERCIAL
   Agenda de cita → Relevamiento con fotos → Arq arma presupuesto (catálogo, plantillas,
   mano de obra + materiales, imprevistos) → Envía link al cliente
   Cliente: [Aceptar] (acepta términos: fecha, hora e IP) o [Pedir cambios] (→ nueva versión, se reinicia la vigencia)
   Vigencia configurable (7 días por defecto). Vencido → hay que regenerarlo. Arq ve si el cliente lo abrió.

2. PAGO INICIAL  ← DISPARADOR
   Al aceptar, el cliente crea su cuenta → adjunta el comprobante → Administración valida
   ✔ OK → se crea la obra en estado "Pendiente de inicio"   ✘ Rechazo con motivo → se notifica al cliente

3. PREPARACIÓN (Pendiente de inicio)
   Arq: ficha técnica, plan de cuotas (fechas y montos), tareas generadas desde el presupuesto, Gantt,
        asignación de contratistas y diseñador, caja chica
   Diseñador: v1 → la aprueba la ARQ → se publica al cliente → marcadores + chat →
              v2, v3... (se publican sin aprobación de la Arq) → el cliente APRUEBA → diseño CERRADO
   Contratistas: aceptan o rechazan sus tareas (si rechazan, la Arq reasigna)
   ▶ La Arq inicia la obra → "En curso". Bloqueado sin diseño aprobado (cuando aplica) ni tareas asignadas.

4. EJECUCIÓN (En curso)
   Contratista: marca inicio → trabaja → sube fotos + comentario al terminar
   → notifica a la ARQ → la Arq aprueba → notifica al CLIENTE + la tarea queda "a pagar" para Administración
                     → la Arq rechaza con comentario → la tarea vuelve al contratista (el cliente no lo ve)
   En paralelo: chats, incidencias, pedidos de materiales, cuotas, caja chica, documentos, adicionales

5. CIERRE
   Todas las tareas aprobadas + saldo pagado → Arq genera el acta de entrega (PDF)
   → Cliente da su conformidad y califica → "Finalizada" → empieza la garantía (meses configurables por obra)

6. GARANTÍA
   Cliente abre un reclamo con foto → Arq lo asigna a un contratista → mismo circuito de foto y aprobación
```

### Estados de la obra
`Pendiente de inicio` → `En curso` ⇄ `Suspendida` → `Finalizada` → `En garantía` → `Cerrada` · (`Cancelada` desde cualquier estado previo a Finalizada)

### Estados de la tarea
`Asignada` → `Aceptada` / `Rechazada` → `En curso` ⇄ `Bloqueada` → `En revisión` → `Aprobada` / `Con correcciones` → `Pagada`

### Estados del presupuesto
`Borrador` → `Enviado` → `Visto` → `Aceptado` / `Cambios solicitados` (→ nueva versión) / `Vencido` / `Anulado`

### Estados del pedido de material
`Pedido` → `Aprobado` / `Rechazado` → `Comprado` → `Entregado`

## 3. Matriz de perfiles

### 3.1 Arquitecta (una sola; ve todo)
**Comercial:** ficha de cliente + historial, agenda de citas, relevamiento con fotos, seguimiento del envío (visto / por vencer).
**Presupuesto:** catálogo de trabajos y materiales con aumentos masivos por rubro, plantillas por tipo (baño, cocina, oficina...), mano de obra y materiales por separado, imprevistos (%), costo vs precio (margen, nunca visible para el cliente), duplicar y comparar versiones, anular con motivo, plan de cuotas configurable.
**Obra:** alta y ficha técnica, tareas desde el presupuesto, Gantt, asignar contratistas y diseñador, aprobar la v1 del diseño, aprobar o rechazar tareas, aprobar y comprar los materiales pedidos, adjuntar planos a cada tarea, gestionar incidencias, presupuestar adicionales, acta de entrega y garantía.
**Con la obra en curso:** mover el cronograma, reasignar contratistas, suspender o cancelar con motivo, editar el plan de cuotas (se notifica a los afectados).
**Control:** ve los pagos del cliente y los pagos a contratistas, aprueba la caja chica, tiene un dashboard global.
**Chat:** cliente, diseñador, contratistas (canal de obra).

### 3.2 Diseñador (solo obras asignadas; empieza tras la validación del pago)
- Publica renders, planos y modelos versionados (v1, v2, v3) y compara versiones.
- La v1 requiere aprobación de la arquitecta; las siguientes se publican directo al cliente.
- Responde los marcadores sobre la imagen, marca observaciones (Pendiente → En revisión → Corregido → Aprobado).
- Envía la versión "lista para aprobar" al cliente.
- Ve las fotos de obra aprobadas para controlar la ejecución.
- **No ve el presupuesto** (ni con ni sin precios). De los encargos a terceros ve solo planos y especificaciones, sin montos.
- Chat: cliente y arquitecta.

### 3.3 Cliente (cuenta creada al aceptar el presupuesto)
**Ve:** avance y cronograma por etapa, fecha estimada de fin; galería de fotos aprobadas; plan de cuotas, pagos, comprobantes y recibos; documentos (presupuesto, términos, planos y renders aprobados, acta, garantía). De los contratistas ve solo **nombre, apellido y foto de perfil**.
**Hace:** acepta o pide cambios al presupuesto, sube comprobantes, comenta con marcadores y aprueba el diseño, pide adicionales, reporta problemas con foto, da conformidad de entrega y califica, abre reclamos de garantía.
**Chat:** solo con la arquitecta, Administración y el diseñador.
**No puede:** ver costos o márgenes, ver tareas rechazadas o correcciones, ver incidencias internas ni escribir a contratistas. No modifica el diseño una vez aprobado (los cambios se resuelven con un adicional).

### 3.4 Administración
**Cobros:** valida o rechaza comprobantes (con motivo), registra pagos manuales, emite recibos PDF (no fiscales), envía recordatorios de cuotas y lleva la lista de morosos.
**Pagos:** paga tareas aprobadas (con comprobante y notificación), registra anticipos que se descuentan, gestiona la caja chica (asigna el fondo, reintegra lo aprobado; sin recibo no se paga), reporte de ingresos y egresos por obra.
**Legajos:** completa y mantiene los datos de contratistas y diseñadores (gremio, datos fiscales, CBU/alias, ART y seguro, ayudantes), alertas de vencimiento de documentación (no se asignan tareas con la documentación vencida), **credencial digital QR** por contratista y ayudante. *Las cuentas de usuario (alta, baja, bloqueo) las crea el Administrador del sistema (sección 19.2).*
**Ve:** todas las obras en lectura. **No ve:** el diseño.
**Chat:** clientes y contratistas.

### 3.5 Contratista
**Credencial digital:** foto, nombre, DNI, gremio, obra asignada, vigencia de la ART y un QR. Al escanearlo se ve si está habilitado hoy en esa obra.
**Ve:** solo sus tareas (alcance, fechas, monto, dirección, horarios permitidos), los planos adjuntos a su tarea, sus cobros (aprobado, pagado, anticipos, saldo) y sus pedidos de materiales.
**Hace:** acepta o rechaza tareas, marca el inicio, sube varias fotos con comentario al terminar, corrige lo rechazado, reporta incidencias (la tarea pasa a Bloqueada), pide materiales para su tarea (por ejemplo, el electricista pide tomacorrientes) y edita su teléfono, nombre de fantasía y CBU/alias.
**Chat:** arquitecta, Administración, canal de obra con otros contratistas (la arquitecta participa).

## 4. Reglas de negocio

1. Solo la arquitecta da de alta e inicia obras.
2. El flujo se inicia con el pago inicial validado por Administración.
3. La obra no pasa a En curso sin el diseño aprobado por el cliente (cuando aplica) ni con tareas sin asignar.
4. El diseño aprobado queda cerrado; los cambios posteriores requieren un presupuesto adicional vinculado y una nueva versión.
5. "Pedir cambios" genera una nueva versión del presupuesto y reinicia la vigencia; las anteriores quedan en el historial.
6. La finalización de una tarea requiere foto y aprobación de la arquitecta; recién entonces se notifica al cliente y la tarea queda a pagar.
7. No se asignan tareas a contratistas con la ART o el seguro vencidos.
8. Caja chica: sin recibo no se paga.
9. El cliente nunca ve costos internos, márgenes, tareas rechazadas ni incidencias internas.
10. La aceptación de términos registra fecha, hora, IP y User-Agent.
11. Notificaciones: dentro de la app y por email.

## 5. Módulos del MVP

Clientes y agenda · Presupuestos (catálogo, plantillas, versiones) · Cobros y cuotas · Obras · Planificación (Gantt) · Tareas y evidencias · Diseño (renders con marcadores) · Materiales (pedidos) · Pagos a contratistas · Caja chica · Incidencias · Chat · Documentos · Usuarios, legajos y credenciales QR · Cierre y garantía · Notificaciones.

## 6. Fuera del MVP

Simulador público, WhatsApp, pasarela de pago online, facturación fiscal, roles Ventas, Compras, Director, Legales, Contador y Marketing, proveedores como usuarios, NAS (reemplazado por documentos dentro del sistema).

## 7. Benchmark y propuestas de valor (borrador, 3/12/2026)

### 7.1 Referentes del mercado
| Producto | Enfoque | Qué ofrece al cliente final | Limitaciones para Innovarq |
|---|---|---|---|
| Buildertrend | Constructoras y reformas (EE.UU.) | Portal: avance desde el celular, actualizaciones, aprobación de cambios, selecciones | Precio a cotizar, caro para equipos chicos; en inglés y en USD |
| Houzz Pro | Reformas y diseño | Modelos 3D, aprobación de selecciones, partes diarios, presupuesto en tiempo real, firma de cambios, pago online | Ecosistema EE.UU.; no está pensado para el flujo argentino |
| JobTread / CoConstruct | Constructoras residenciales | Portal con fotos, selecciones, órdenes de cambio, pagos (Stripe) | Igual que los anteriores |
| Softland, Foco en Obra | ERP o gestión de obra (Argentina/LatAm) | Foco interno: costos, compras, certificaciones | Sin experiencia de cliente destacada; orientado a constructoras grandes |

### 7.2 Diferenciales de Innovarq
1. Pensado para un estudio llave en mano argentino: pesos, CBU/alias, aumentos masivos por inflación, transferencia con comprobante.
2. Diseño colaborativo con marcadores dentro de la misma obra (cierre formal + adicionales).
3. Fotos curadas: el cliente solo ve el trabajo aprobado por la arquitecta.
4. Credencial QR del contratista por obra, con ART vigente.
5. Circuito completo de contratistas: aceptan tareas, piden materiales, cobran por tarea aprobada.
6. Garantía con reclamos trazables.
7. Estética de marca propia (no parece un software genérico).

### 7.3 Brechas frente al mercado (candidatas a la fase 2)
Pago online, firma digital de adicionales, elección de terminaciones (selecciones) con fecha límite, partes diarios de obra, app móvil con modo sin conexión, WhatsApp.

## 8. Cronograma de obra

### 8.1 Generación
- Las tareas se generan desde los ítems y rubros del presupuesto aceptado.
- **Duración = cantidad / rendimiento del catálogo** (por ejemplo, pintura 12 m²/jornada), en jornadas de 8 h. La arquitecta puede ajustar cada duración.
- Se arma en estado `Pendiente de inicio`; al iniciar la obra se congela la **línea base**.

### 8.2 Reglas de cálculo
1. **Dependencias fin a inicio:** si una tarea se atrasa, mueve todas las que dependen de ella.
2. **Calendario:** solo días hábiles; se saltean fines de semana y feriados nacionales; se respetan los horarios permitidos de la ficha técnica.
3. **Materiales:** al aceptar la tarea, el contratista está **obligado** a cargar sus pedidos de materiales (con la fecha en que los necesita) o a marcar "No necesito materiales"; sin eso no puede confirmar la aceptación. La tarea no puede iniciar antes de la entrega; si la entrega se atrasa, la tarea se mueve (y arrastra a sus dependientes).
4. **Contratista en varias obras:** cada día se divide en dos **turnos fijos: mañana 08:00–12:00 y tarde 14:00–18:00** (2 h de margen **fijo**, no configurable). Cada tarea ocupa un turno (4 h/día) o el **día completo** (8 h/día). Un contratista puede tener como máximo **2 obras el mismo día, una por turno**. Si su tarea ocupa el día completo, o se extiende más allá de su turno, **no se le habilita otra obra ese día**. El sistema bloquea la asignación o el movimiento del Gantt que viole esta regla e indica el conflicto. La duración se calcula en horas: por ejemplo, 32 h en turno mañana son 8 días; en día completo, 4 días.

### 8.3 Control de avance
- **Línea base vs real:** Gantt con plan contra real y días de desvío por tarea y obra.
- **Ruta crítica:** se resaltan las tareas que, si se atrasan, atrasan la fecha de fin.
- **Alertas:** a la arquitecta cuando una tarea no inició en fecha o está por vencer; al contratista, el día anterior al inicio.
- **Hitos ligados a cuotas:** al aprobarse el hito, se habilita el cobro de la cuota correspondiente (Administración lo ve).
- **Nueva línea base** ante un adicional aprobado o una suspensión, con motivo e historial; el cliente ve la nueva fecha estimada y la razón del cambio.

### 8.4 Etapas para el cliente
Se generan solas agrupando rubros (Demolición, Instalaciones, Terminaciones...). La arquitecta puede renombrarlas, reagruparlas y mover el inicio y fin de cada etapa.

### 8.5 Vistas por perfil
| Perfil | Vista |
|---|---|
| Arquitecta | Gantt editable (arrastrar barras, dependencias, ruta crítica, línea base) + calendario semanal de todas las obras |
| Cliente | Línea de tiempo por etapas con % de avance, hitos y fecha estimada de fin; sin tareas internas |
| Contratista | Agenda o lista por día con sus tareas de todas sus obras |
| Administración | Hitos de cobro y fechas previstas de cuotas |

## 9. Incidencias

**Quién abre:** la arquitecta, el contratista (sobre su tarea) y el cliente (reclamo, durante la obra o en garantía).

| Tipo | Ejemplo | Efecto |
|---|---|---|
| Bloqueo de tarea | Falta material, otra tarea sin terminar, sin acceso | La tarea pasa a `Bloqueada` y mueve el Gantt |
| Problema técnico | Cañería rota, humedad, estructura distinta a la relevada | Puede generar un adicional |
| Reclamo del cliente | Algo mal ejecutado o que no le gusta | Visible para el cliente que lo abrió |
| Seguridad / vecinos | Accidente, queja del consorcio, daño a terceros | Normalmente crítica |

**Criticidad:** Baja / Media / Alta / Crítica. Crítica: aviso inmediato a la arquitecta (app + email) y opción de suspender la obra. Alta: aviso inmediato. Media y Baja: van al resumen diario.

**Ciclo de vida:** `Abierta` → `En gestión` (la arquitecta asigna un responsable: contratista o Administración) → `Resuelta` (el responsable, con foto) → `Cerrada` (la arquitecta), o se reabre.

**Reglas:**
1. Foto obligatoria para abrir y para resolver.
2. Desde un problema técnico, la arquitecta genera con un clic un presupuesto adicional vinculado.
3. Una incidencia que bloquea una tarea mueve el cronograma; al resolverla, se recalcula.
4. Son privadas por defecto; la arquitecta puede marcarlas como visibles para el cliente. Los reclamos del cliente siempre los ve quien los abrió.

## 10. Chat

### 10.1 Grupos
- **No hay grupos por defecto.** La arquitecta es la única que crea grupos, define sus miembros y los modifica, por obra.
- **Restricción dura:** un grupo con el cliente no puede incluir contratistas, y viceversa. El sistema no permite agregarlos.

### 10.2 Mensajes directos (1 a 1), según el perfil
| Perfil | Puede escribir a |
|---|---|
| Cliente | Arquitecta, Administración y diseñador (**solo mientras el diseño no esté cerrado**). Nunca a contratistas |
| Diseñador | Arquitecta, y cliente mientras el diseño esté abierto |
| Arquitecta | Todos |
| Administración | Cliente, contratistas y arquitecta |
| Contratista | Arquitecta, Administración y otros contratistas de su obra |

**Diseño cerrado:** al aprobar el cliente el diseño, el chat 1 a 1 cliente-diseñador pasa a solo lectura y **el diseñador sale de todos los grupos donde está el cliente** (conserva el historial en solo lectura). Si se abre un adicional con nueva versión de diseño, la arquitecta lo vuelve a sumar.

### 10.3 Contenido
Texto, fotos y archivos (se guardan en Documentos de la obra), audios, referencias enlazadas a elementos (#tarea, #incidencia, #presupuesto) y menciones @ (notificación prioritaria).

### 10.4 Reglas
1. No se borran mensajes; se pueden editar solo durante 5 minutos. El historial sirve como respaldo de lo acordado.
2. Indicador de leído / no leído.
3. Horario de atención: fuera de horario (después de las 19 h y los fines de semana), el cliente ve un aviso de que se responde el siguiente día hábil, y no se envían emails.
4. Al cerrar la garantía, todos los chats de la obra quedan en solo lectura.

## 11. Documentos

### 11.1 Almacenamiento
- **MVP 1:** Google Drive o VPS (nube). **MVP 2:** migración al NAS del estudio.
- El sistema guarda los archivos detrás de una capa de almacenamiento intercambiable, para migrar sin cambiar funcionalidad.

### 11.2 Estructura por obra (carpetas fijas)
La arquitecta puede crear subcarpetas. Los documentos que genera el sistema se archivan solos.

| Carpeta | Contenido automático | Arq | Dis | Cli | Adm | Cont |
|---|---|:-:|:-:|:-:|:-:|:-:|
| Presupuestos | PDF de cada versión y adicionales | ✔ | — | ✔ versión cliente | ✔ | ✔ sin precios, solo los ítems de su rubro o tareas |
| Términos y aceptaciones | Constancia de aceptación (fecha, hora, IP) | ✔ | — | ✔ | ✔ | — |
| Ficha técnica | Ficha, fotos del relevamiento, reglamento del edificio | ✔ | ✔ | — | ✔ | ✔ |
| Planos | Planos de la arquitecta o el diseñador | ✔ | ✔ todos | ✔ aprobados | — | solo los adjuntos a su tarea |
| Renders / Diseño | Versiones v1, v2... | ✔ | ✔ | ✔ publicadas | — | — |
| Fotos de obra | Evidencias de tareas | ✔ todas | ✔ aprobadas | ✔ aprobadas | — | las propias |
| Comprobantes y recibos | Pagos del cliente, recibos | ✔ | — | ✔ los suyos | ✔ | — |
| Pagos a contratistas | Comprobantes de pago | ✔ | — | — | ✔ | los suyos |
| Permisos | Municipales, del consorcio, certificados (por ejemplo, del gasista) | ✔ | — | ✔ | ✔ | — |
| Gastos del cliente | Tickets y facturas de la cuenta corriente | ✔ | — | ✔ | ✔ | — |
| Encargos a terceros | Presupuestos y planos de muebles, mesada, mampara | ✔ | solo planos y especificaciones, sin montos | ✔ | ✔ | solo los planos del encargo que tenga que instalar |
| Entrega y garantía | Acta, resumen final de cuenta, reclamos | ✔ | — | ✔ | ✔ | solo los reclamos asignados |
| Chat | Archivos enviados por chat | según el grupo donde se enviaron | | | | |

- El **Administrador del sistema** no ve ninguna carpeta (solo en soporte puntual auditado).
- **Administración no ve fotos de obra:** el pago a contratistas se habilita por la aprobación de la arquitecta, no por las fotos.
- La arquitecta puede compartir un archivo puntual con otro perfil (con trazabilidad).
*Matriz validada el 04/12/2026.*

### 11.3 Funcionalidades
1. **Versiones:** subir un archivo con el mismo nombre crea v2; la v1 queda consultable.
2. **Visor integrado** para PDF e imágenes; AutoCAD y SketchUp solo se descargan.
3. **Vencimientos:** permisos, pólizas y ART con fecha de vencimiento y alerta previa.
4. Los documentos de una obra cerrada (garantía vencida) quedan en solo lectura.

## 12. Notificaciones

### 12.1 Canales
| Canal | Qué llega |
|---|---|
| **App (campanita)** | Todo |
| **Web push** (PWA instalable, sin tiendas) | Lo que requiere acción y lo crítico; clave para contratistas en obra |
| **Email** | Solo lo que requiere acción o es crítico |

### 12.2 Panel de pendientes por obra (en lugar del resumen por email)
En el inicio de cada usuario (sobre todo la arquitecta), un **árbol desplegable por obra** con lo que espera una acción suya:

```
▾ Obra Casa Belgrano (3)
   ▾ Tareas por aprobar (2)
       · Instalación eléctrica cocina — J. Pérez — hace 3 h
       · Revoque baño — M. Gómez — ayer
   ▸ Pedidos de materiales (1)
▸ Obra Oficina Palermo (5)
▸ Obra Depto. Núñez (0)
```

Grupos posibles: tareas por aprobar, incidencias abiertas (por criticidad), pedidos de materiales, tareas atrasadas, versiones de diseño por liberar (v1), adicionales solicitados, gastos de caja chica por aprobar. Cada ítem abre directo la pantalla de acción; al resolverlo, desaparece. Cada perfil tiene su propio árbol (Administración: pagos por validar, tareas por pagar, documentos por vencer; contratista: tareas por aceptar, correcciones; cliente: pagos, diseño por aprobar).

### 12.3 Eventos principales
| Evento | Destinatario | Email/push |
|---|---|:-:|
| Presupuesto enviado / nueva versión | Cliente | ✔ |
| Presupuesto aceptado o con cambios solicitados | Arquitecta | ✔ |
| Comprobante subido | Administración | ✔ |
| Pago validado / rechazado | Cliente, arquitecta | ✔ |
| Tarea asignada | Contratista | ✔ |
| Tarea aceptada / rechazada | Arquitecta | ✔ |
| Tarea terminada (fotos) | Arquitecta | ✔ |
| Tarea aprobada | Cliente + Administración (a pagar) + contratista | ✔ |
| Tarea con correcciones | Contratista | ✔ |
| Pago a contratista registrado | Contratista | ✔ |
| Pedido de material / aprobado / comprado | Arquitecta / contratista | app |
| Versión de diseño publicada | Cliente (la v1, luego de que la arquitecta la libera) | ✔ |
| Diseño aprobado | Arquitecta, diseñador | ✔ |
| Incidencia crítica o alta | Arquitecta | ✔ inmediato |
| Incidencia media o baja | Arquitecta | app + panel |
| Cronograma modificado | Contratistas afectados; cliente si cambia la fecha de fin | ✔ |
| Mensaje de chat / mención @ | Miembros / mencionado | app (mención: push) |
| Cambio de roles o permisos (admin del sistema) | Arquitecta | ✔ inmediato, obligatoria |
| Cambio de parámetros del negocio | Arquitecta | app + panel |

### 12.4 Recordatorios automáticos
1. **Presupuesto por vencer:** al cliente 2 días antes; a la arquitecta si el cliente no lo abrió.
2. **Cuotas:** al cliente 3 días antes y el día del vencimiento; a Administración si está vencida.
3. **Acciones sin respuesta:** contratista que no acepta una tarea en 24 h; cliente que no responde una versión de diseño en 3 días. Se recuerda y se avisa a la arquitecta.
4. **Documentos por vencer:** ART, seguros y permisos, 15 días antes, a Administración y a la arquitecta.
5. Fuera del horario de atención no se envían emails (regla del chat); las incidencias críticas sí se notifican.

## 13. Perfiles de usuario (fichas)

### 13.1 Contratista
La **cuenta** la crea el **Administrador del sistema**; los **datos del legajo** los carga **Administración**. El contratista edita solo teléfono, nombre de fantasía y CBU/alias.

| Bloque | Datos |
|---|---|
| Identidad | Nombre, apellido, DNI, fecha de nacimiento, **foto de perfil** (la ve el cliente y va en la credencial QR), nombre de fantasía, teléfono, email |
| Fiscal y bancario | CUIT, condición frente al IVA (monotributo / RI), banco, CBU/alias |
| Gremio y equipo | Uno o más gremios, zona de trabajo, cantidad de ayudantes |
| Documentación | ART o accidentes personales, seguro de RC, certificado de antecedentes, cada uno con archivo y **vencimiento** |
| Ayudantes | Nombre, DNI, foto, ART propia y **credencial QR propia** vinculada al contratista. **No son usuarios del sistema** (sin login). Los registra **Administración** (legajo y credencial); fotos y avances los sube el contratista |
| Calificación interna | Por cada tarea aprobada, la arquitecta puntúa calidad, puntualidad y limpieza (1–5). Promedio visible **solo para la arquitecta** (y en la asignación de tareas) |
| Historial | Obras y tareas realizadas, % de tareas con correcciones, días de atraso acumulados |

### 13.2 Cliente
Completa sus datos al crear la cuenta desde el link del presupuesto.

| Bloque | Datos |
|---|---|
| Contacto | Nombre, apellido, email, teléfono, foto opcional |
| Fiscal | DNI o CUIT, condición frente al IVA, razón social (empresas) |
| Contactos adicionales | Los agrega **solo la arquitecta** (a pedido del cliente). Otras personas con acceso a la obra (pareja, socio, administrador del edificio), con permiso **solo lectura** o **completo** (completo = puede aprobar y pagar) |
| Preferencias | Canal preferido, horario de contacto, cómo conoció al estudio |

### 13.3 Perfiles internos (arquitecta, diseñador, Administración)
Nombre, foto, teléfono, email. La arquitecta además tiene matrícula y **firma digitalizada**, que se estampa en presupuestos y actas de entrega.

### 13.4 Seguridad y preferencias (todos)
1. **2FA** (código por email o app): obligatorio para la arquitecta y Administración; opcional para el resto.
2. **Historial de cambios** de datos: quién, qué y cuándo.
3. **Cambio de CBU:** si el contratista lo modifica, queda pendiente y Administración debe confirmarlo antes del próximo pago (protección contra fraude).
4. **Notificaciones configurables:** cada usuario elige qué recibe por email y push, salvo las obligatorias (pagos, incidencias críticas, tareas asignadas).

## 14. Cotización (detalle)

### 14.1 Flujo
```
Cita (agenda) → Relevamiento con fotos y medidas → Arq arma presupuesto
  → elige plantilla por tipo (o duplica uno anterior) → ajusta ítems desde el catálogo
  → define imprevistos, condición de IVA del cliente y plan de cuotas
  → revisa margen (costo vs precio, solo visible para ella) → genera PDF → envía link
→ Cliente abre (Visto) → [Aceptar + términos] o [Pedir cambios con comentario → nueva versión, sin límite]
→ Vigencia configurable (7 días por defecto); vencido = regenerar con precios actuales del catálogo
→ Al aceptar: crea cuenta → paga la seña (cuota 1 del plan) → Adm valida → Obra "Pendiente de inicio"
```

### 14.2 Estructura
**Ambiente → Rubro → Ítem.** Ejemplo: Cocina → Electricidad → "Colocación de toma doble", 6 un.
Cada ítem tiene: descripción, unidad, cantidad, **costo y precio de mano de obra**, **costo y precio de materiales**, rendimiento (para el cronograma) y la marca "materiales a cargo del cliente" (excluye ese costo).
Subtotales por ambiente y por rubro.

### 14.3 Renglones de cierre
**No hay honorarios** como renglón en el presupuesto.
| Renglón | Regla |
|---|---|
| Subtotal de obra | Suma de ítems (mano de obra + materiales) |
| **Imprevistos (x%)** | % configurable, **visible para el cliente**. Lo no utilizado se descuenta del saldo final |
| IVA | Según el cliente: consumidor final, precio final; responsable inscripto, IVA discriminado |
| **Total** | |

### 14.4 Moneda y precios
- **Pesos argentinos, precio fijo** (sin ajuste por índice). El riesgo de inflación se controla con la **vigencia corta** y los **aumentos masivos del catálogo**.
- Un aumento masivo del catálogo **no** modifica presupuestos ya enviados o aceptados; solo afecta los nuevos o regenerados.

### 14.5 Qué ve el cliente
Todos los ítems con cantidad y unidad, **sin precio unitario**; subtotales por ambiente o rubro, imprevistos, IVA (si corresponde), total, **plan de cuotas completo** (la seña es la cuota 1), vigencia y términos. Nunca ve costos ni márgenes.

### 14.6 Plan de cuotas
Lo arma la arquitecta en el presupuesto (fechas y montos, o vinculado a hitos del cronograma). **La cuota 1 es la seña** que dispara el flujo. Se puede editar con la obra en curso, con notificación al cliente.

## 15. Lecciones del caso real (obra Entre Ríos, dic 2025 – 2026)

Análisis del chat de WhatsApp entre cliente y arquitecta. Se incorporan al MVP los siguientes módulos.

### 15.1 Gastos del cliente fuera del presupuesto
El presupuesto cubre la obra; **materiales, volquetes, corralón y compras puntuales los paga el cliente aparte**. Dos modalidades, a elección del cliente por obra:
- **Cuenta corriente:** la arquitecta carga cada gasto (concepto, proveedor, monto, ticket o foto); el cliente lo ve y lo paga. El sistema lleva el saldo a favor o en contra.
- **Fondo anticipado:** el cliente deposita un fondo; los gastos se descuentan y se avisa cuando hay que reponer.

**Reglas:**
1. **Gasto sin ticket:** queda `Pendiente de aceptación` hasta que el cliente lo acepta explícitamente.
2. **Aprobación previa por monto:** por encima de un umbral configurable (por ejemplo, $100.000), el cliente aprueba antes de la compra.
3. **Compra directa del cliente:** el cliente registra lo que compró él (Mercado Libre, Tucson) con factura y fecha de entrega, para que la arquitecta sepa qué llega y cuándo.
4. **Saldo en el cierre:** la cuenta corriente se liquida antes del acta de entrega.

### 15.2 Selección de terminaciones (vuelve al MVP)
Tres vías, que alimentan la **lista de compras** de la obra:
1. **Opciones por ítem:** la arquitecta carga de 2 a 4 opciones (foto, link, precio, medidas) y marca la recomendada; el cliente elige o comenta antes de una fecha límite.
2. **Catálogo del estudio:** productos con fotos, medidas, precio de venta, costo (oculto) y proveedor, por categoría o ambiente (baño, cocina, iluminación, accesorios, revestimientos). **El estudio compra y revende con margen**: el cliente paga al estudio, se emite recibo y la arquitecta ve el margen.
3. **Visita de compras:** servicio agendado (fecha, lugar, lista a comprar) en el que la arquitecta acompaña al cliente; las compras resultantes se cargan como compra directa o en la cuenta corriente.

**Preparado para el futuro:** el catálogo y las ventas se modelan como un módulo independiente para evolucionar a un **e-commerce propio del estudio** (clientes sin obra, carrito, stock).

### 15.3 Checklist de datos del cliente
Al pasar la obra a `Pendiente de inicio` se genera un checklist (heladera, lavarropas, horno, microondas, calefón, extractor y otros datos), con medidas, modelo y fecha límite. **Si falta un dato, la arquitecta no puede liberar la v1 del diseño del ambiente afectado.** Hay recordatorios automáticos.

### 15.4 Encargos a terceros
Muebles, mesada, mampara, ventanas: cada encargo es un **adicional vinculado a la obra** con proveedor, monto, **moneda (ARS o USD)**, plan propio (por ejemplo, 50/50 o 70/30), fecha de entrega y adicionales propios (por ejemplo, el módulo de heladera). El cliente lo acepta y ve lo pagado y el saldo en su moneda.

### 15.5 Avance certificado vs pagado
1. **Avance certificado por rubro:** tareas aprobadas ponderadas por su monto en el presupuesto.
2. **Indicador permanente** de % ejecutado vs % pagado, visible para la arquitecta y el cliente, con alerta a la arquitecta si lo pagado supera lo ejecutado más allá de un umbral configurable.
3. **Comprobantes de pago** asociados a cada cobro y pago (ver sección 18; en el MVP no hay facturación).

### 15.6 Entregas, proveedores y terceros
- **Agenda de entregas:** cada compra tiene fecha y franja, quién recibe (contratista, encargado, cliente), estado (`En tránsito` → `Recibido` / `Con faltantes`) y foto al recibir.
- **Faltantes y devoluciones:** se registra lo que llegó mal o faltó y se genera la reposición o devolución.
- **Contactos externos por obra** (sin usuario): encargado, administración del edificio, vecinos, proveedores, vinculables a incidencias y entregas.
- **Reglamento del edificio** en la ficha técnica: horarios de ruido, horarios de carga y descarga, uso del ascensor. Recortan los turnos del cronograma y las franjas de entrega.

### 15.7 Medios de pago
Transferencia (con comprobante), efectivo (con recibo firmado) y **pagos en USD** (con saldo en USD). Mercado Pago (link o QR) y los descuentos o retenciones quedan fuera del MVP.

**Impacto en definiciones previas:** la regla "pesos, precio fijo" (sección 14.4) aplica al presupuesto de obra; los encargos a terceros y la cuenta corriente admiten USD.

## 16. Presupuesto: ajustes según el ejemplo real (muebles de cocina y placard, 22/01/2026)

### 16.1 Dos tipos de presupuesto
| Tipo | Estructura | Ítems | Uso |
|---|---|---|---|
| **Obra** | Ambiente → Rubro → Ítem | Por unidad (cantidad × precio, mano de obra y materiales, rendimiento para el cronograma) | Reforma integral |
| **Encargo** | **Partidas numeradas** | **Precio global** por partida, con viñetas de especificación | Muebles, mesada, mampara, ventanas (terceros o reventa del estudio) |

**Partida de encargo:** título ("Provisión de muebles para cocina, modelo según plano"), viñetas de especificación (herrajes, materiales, colores, medidas), bloque **Incluye / No incluye**, plano de referencia adjunto y subtotal. La instalación puede ir como partida separada ("Traslado e instalación").
Imprevistos e IVA son **opcionales** por presupuesto.

### 16.2 Aceptación por partida
- Al aceptar, el cliente **tilda las partidas que acepta**. Total, plan de pagos y tareas se recalculan con lo aceptado.
- Lo no aceptado queda `Pendiente` y puede aceptarse después (con vigencia propia; si venció, se regenera a precios actuales).
- Ejemplo real: se aceptaron Cocina + Traslado e instalación ($5.743.000); los placares quedaron pendientes.

### 16.3 Plan de pagos por hito
Además de fechas, una cuota puede atarse a un **hito de evento**: "70% de anticipo", "30% al finalizar la fabricación", "saldo contra entrega". Administración marca el hito cumplido y se habilita el cobro.
Plazo de entrega relativo: "25/30 días desde el anticipo"; el sistema calcula la fecha estimada al validarse el anticipo y la lleva al cronograma.

### 16.4 Biblioteca de cláusulas
Cláusulas guardadas, reutilizables y editables por presupuesto; cada plantilla trae las suyas.
Cláusulas iniciales (tomadas del ejemplo):
1. Validez del presupuesto: {N} días o a convenir.
2. Plazo de ejecución: según el avance de la obra.
3. Plazo de entrega: {N} días después de realizado el anticipo.
4. Forma de pago: {plan}.
5. Previo a la instalación se solicitan planos de cañerías del área de trabajo; para instalaciones fuera de planta baja se requiere montacargas o ascensor.
6. Garantía por defectos de fabricación: {N} meses.
7. Cualquier trabajo adicional no expresado deberá cotizarse por separado.
8. El personal afectado no está autorizado a realizar tareas ajenas a este presupuesto.
9. Demoras de acceso atribuibles al cliente o a terceros podrán generar cargos por horas no operativas.

### 16.5 PDF
Se **replica el formato actual**: fondo gris oscuro, texto claro, logo Innovarq arriba a la derecha y al pie, título "PRESUPUESTO." + objeto + cliente + ubicación, fecha en formato largo ("Lunes, 22 de enero 2026"), partidas numeradas en negrita, **subtotales y total resaltados**, bloque de condiciones al final.
En los presupuestos de obra el PDF muestra ítems con cantidad y unidad, sin precio unitario (sección 14.5).

## 17. Identidad visual (extraída de studioinnovarq.com, 04/12/2026)

Sitio hecho en **Next.js + Tailwind**; los estilos están en línea en cada elemento. Los valores son exactos, tomados del HTML y el CSS publicados. **Reemplaza a la guía visual del 13/10/2026** donde difiere.

### 17.1 Paleta
| Rol | HEX | Uso en el sitio | Guía anterior |
|---|---|---|---|
| **Negro tinta** | `#111110` | Texto principal, fondos oscuros, bordes con opacidad | `#151514` / `#161615` |
| **Verde salvia** | `#82866F` | Etiquetas, acentos, fondos de sección, degradés | `#838770` |
| **Marfil** | `#F1EDE4` | Fondos claros, texto sobre oscuro | `#ECE8DF` / `#EEEAE2` |
| Blanco | `#FFFFFF` | Navegación sobre imagen (85% de opacidad) | — |
| WhatsApp | `#25D366` | Botón flotante | — |

**Las transparencias son el sistema**, no colores nuevos: tinta al 10–15% para bordes y divisores, al 40–70% para texto secundario; marfil al 45–60% para texto secundario sobre oscuro; salvia al 20–30% para bordes y fondos suaves.
Degradados sobre fotos: `linear-gradient(to top, rgba(17,17,16,.5) 0%, transparent 60%)`.

### 17.2 Tipografía
| Familia | Uso | Pesos | Detalle |
|---|---|---|---|
| **Cormorant Garamond** (serif) | Títulos, nombres de proyectos, cifras, citas (cursiva) | 300 y 400 | Hero `clamp(2.8rem, 7vw, 7rem)`; secciones `clamp(2.5rem, 5vw, 5rem)`; tarjetas 1.3–1.8rem; interlineado 1.05–1.2 |
| **Inter** (sans) | Texto, navegación, botones, etiquetas | 300 (cuerpo) y 400 | Cuerpo 0.8–0.85rem peso 300, interlineado 1.7–1.9; etiquetas **0.55–0.7rem, MAYÚSCULAS, tracking 0.2–0.35em** |

Cambio respecto de la guía anterior: **Montserrat → Inter**.
⚠️ El sitio declara Inter y Cormorant por nombre pero **no las carga** como fuente web (solo precarga Geist): quien no las tenga instaladas ve la serif o sans del sistema. La app debe cargarlas desde Google Fonts.

### 17.3 Componentes y estilo
- **Bordes finos de 1px** con tinta al 10–40%; **sin border-radius** (salvo avatares circulares); sin sombras.
- Navegación: Inter 0.7rem, mayúsculas, tracking 0.2em, sin fondo, subrayado animado al pasar el mouse.
- Botones: rectos, de texto o con contorno de 1px `#111110`, en mayúsculas espaciadas.
- Numeración editorial (01, 02, 03), fotos a sangre con degradado inferior, mucho espacio en blanco, cuerpo de texto liviano (300).
- Scrollbar de 4px.

### 17.4 Logo
Wordmark **"INNOVARQ / STUDIO"**, sans geométrica de trazo fino con la A sin barra (Λ). Archivo: `logo_transparente_blanco.webp` (1083×273, blanco con transparencia), copiado en `assets/logo_innovarq_blanco.webp`. Falta la versión oscura para fondos claros.

### 17.5 Contenido y voz
- Título: "Innovarq Studio | Arquitectura y Reformas Integrales en Buenos Aires". Lema: "Diseñamos espacios que transforman la forma de vivir". Firma: "Diseño & Arquitectura de Alto Estándar".
- Servicios: Diseño Arquitectónico · Remodelaciones · Dirección de Obra · Proyectos Llave en Mano.
- Proceso: Concepto → Diseño → Planificación → Ejecución.
- Equipo: Arq. Jennyfer Simone (Directora Creativa y Fundadora), Arq. Breiner Joves (Diseñador Principal).
- Contacto: WhatsApp +54 9 11 5598 1705 · arquitectura@studioinnovarq.com · Instagram @studio_innovarq · LinkedIn. Horario: lunes a viernes de 9 a 18 h; sábados de 9 a 12 h.

### 17.6 Inconsistencias detectadas en el sitio (para corregir)
1. Años de experiencia: "10+" y "12+" en distintas secciones, y "Desde 2018" (8 años).
2. Proyectos: "100+" y "180+".
3. Email: `consultas.innovarquitectos@gmail.com` en Contacto y `arquitectura@studioinnovarq.com` en el pie.
4. Las fuentes Inter y Cormorant no se cargan como fuente web (ver 17.2).

## 18. Facturación y comprobantes

### 18.1 Alcance del MVP
- **No hay facturación** (ni emisión ni registro de facturas fiscales). Solo **comprobantes de pago**.
- **Medios de pago:** efectivo y transferencia (más USD donde aplique: encargos y cuenta corriente).
- La **condición fiscal del estudio** (responsable inscripto o monotributo) queda como dato configurable, preparado para una facturación futura.

### 18.2 Comprobantes
| Movimiento | Comprobante |
|---|---|
| Cobro al cliente (seña, cuotas, encargos, reventa del catálogo, cuenta corriente) | **Recibo interno PDF** del estudio (número correlativo, fecha, cliente, obra, concepto, monto, moneda, medio de pago) + comprobante de transferencia subido por el cliente, si existe. El cliente lo ve en su portal |
| Pago a contratista | **Comprobante de pago** que sube Administración (transferencia, o recibo firmado si es efectivo). El contratista lo ve en sus cobros. **No se exige factura** |
| Gasto de la cuenta corriente | Ticket o factura del proveedor, marcando en cada gasto si fue **a nombre del cliente o del estudio** |
| Al cierre de obra | **Resumen final de cuenta** (PDF): presupuesto aceptado, adicionales, encargos, cuenta corriente, total cobrado y saldo. Reemplaza a la factura final |

### 18.3 Reporte para el contador
Exportación mensual en **Excel/CSV** (descarga o envío por email), filtrable por obra:
1. **Cobros a clientes:** recibos, obra, concepto, medio de pago, moneda.
2. **Pagos a contratistas:** comprobante, contratista (CUIT), obra, tarea, monto.
3. **Ventas del catálogo:** producto, costo, precio y margen.
4. **Gastos de cuenta corriente:** proveedor, a nombre de quién, monto.

### 18.4 Impacto y riesgos a validar
- La discriminación de IVA en el presupuesto (sección 14.3) queda **desactivada** mientras no haya facturación.
- ⚠️ **Validar con el contador**: cobrar sin factura y pagar a contratistas sin factura tiene implicancias fiscales. El caso real terminó con un reclamo de facturas por lo devengado. El sistema queda preparado (condición fiscal, recibos numerados, reporte) para sumar facturación electrónica (ARCA) en una etapa posterior.

## 19. Comprobantes configurables y Administrador del sistema

### 19.1 Diseño configurable de comprobantes y documentos
Aplica a recibos de cobro, comprobantes de pago a contratistas, resumen final de cuenta, presupuestos y actas de entrega.
- **Varias plantillas a elegir:** se guardan varios diseños (por ejemplo, *Oscuro*, como el presupuesto actual, y *Claro*, con la estética de la web) y se elige cuál usar al generar cada documento. Cada tipo de documento tiene una plantilla por defecto.
- **Qué se configura:**
  1. **Marca:** logo (claro u oscuro), colores de fondo, texto y resaltado, tipografías.
  2. **Encabezado y pie:** razón social, CUIT, dirección, contacto, redes, leyendas al pie, firma digitalizada.
  3. **Campos visibles:** obra, concepto, medio de pago, saldo pendiente, detalle de cuotas, QR de verificación.
  4. **Numeración:** prefijo, número inicial y formato (por ejemplo, `REC-2026-0001`), por tipo de documento.
- Edición con **vista previa en vivo**. Los cambios aplican solo a los documentos nuevos; los ya emitidos no se modifican.
- Lo configura el **Administrador del sistema**.

### 19.2 Perfil: Administrador del sistema (6.º perfil)
**Quién:** equipo técnico (desarrollo o soporte). No es Administración (operativo).

**Visibilidad:**
- **No ve** montos, chats, fotos, documentos ni datos de clientes.
- **Única excepción de negocio:** ve el **total del presupuesto de cada obra**, solo de obras **iniciadas** (En curso o posteriores).
- **Soporte puntual:** puede acceder a datos de un usuario para resolver un problema, con su consentimiento; queda registrado en la auditoría (quién, cuándo, qué vio y el motivo).

**Configura** (confirmado):
1. Plantillas de comprobantes y documentos (19.1).
2. Datos del estudio y marca: razón social, condición fiscal, CUIT, logos, colores, tipografías, contacto.
3. Parámetros del negocio: vigencia por defecto, umbral de aprobación de gastos, horario de atención, turnos, feriados, recordatorios, umbral de alerta de avance contra pagado.
4. Roles y permisos: matriz editable sin tocar código.
5. Integraciones y almacenamiento: email, push, Drive o VPS (y luego el NAS), copias de seguridad.

**Usuarios** (confirmado): el admin del sistema hace **todas las altas, bajas y bloqueos de cuentas internas y externas** (arquitecta, Administración, diseñadores, contratistas) y el reseteo de doble factor. Administración completa los legajos y la documentación. **Excepción:** el cliente crea su propia cuenta al aceptar el presupuesto, y los contactos adicionales del cliente los agrega la arquitecta.

**Control** (confirmado): auditoría de acciones críticas (logins, cambios de CBU, aceptaciones de términos, permisos, plantillas, con fecha, usuario e IP), modo soporte con consentimiento, copias de seguridad automáticas diarias con restauración y panel de estado (errores, emails fallidos, almacenamiento, usuarios activos).

**Cambios sensibles:** permisos y parámetros del negocio **aplican directo**, sin aprobación de la arquitecta; quedan registrados en la auditoría.
Cada cambio en **roles y permisos** dispara una **notificación inmediata a la arquitecta** (app, push y email, obligatoria y no desactivable) con quién hizo el cambio, qué perfil o permiso cambió (antes → después) y cuándo. Desde la notificación puede ver el detalle en la auditoría. Los cambios de parámetros del negocio también se notifican, en el panel de pendientes.

**Seguridad:** doble factor obligatorio.

## 20. Plataformas: web ahora, apps Android e iOS después

### 20.1 Etapas
| Etapa | Plataforma | Notas |
|---|---|---|
| **MVP** | **Web** (Next.js) + **PWA** instalable | Push web ya definido; es la puerta de entrada del contratista desde el celular |
| **Posterior** | **App Android + iOS** con **React Native + Expo** | Una sola base de código para las dos plataformas, en React como la web |

### 20.2 Una sola app para todos los perfiles
Una app única; al iniciar sesión cada usuario ve lo suyo según su rol (mismas reglas de permisos que la web). *Propuesta: el Administrador del sistema sigue solo en la web (configuración, auditoría y plantillas no tienen sentido en el celular).*

### 20.3 Capacidades nativas de la app
1. **Modo sin conexión:** el contratista ve sus tareas, saca fotos, marca inicio y fin y reporta incidencias sin señal; se sincroniza al recuperar la conexión, con cola de envío visible y resolución de conflictos (la versión del servidor manda en aprobaciones).
2. **Cámara integrada:** fotos con fecha, hora y ubicación estampadas como evidencia, varias por tarea, compresión automática antes de subir.
3. **Credencial QR sin conexión:** se guarda en el dispositivo y se muestra sin datos móviles; la app permite **escanear** credenciales (arquitecta, encargado). La validez se verifica en línea cuando hay conexión.
4. **Geocerca (llegada y salida de la obra):** registra ingreso y egreso por ubicación.
   - Requiere **consentimiento explícito** del contratista; se puede revocar.
   - Solo activa **dentro de los turnos asignados** y solo en el radio de la obra; no hay rastreo continuo.
   - Los datos los ve la arquitecta (asistencia por obra); el cliente no.

### 20.4 Decisiones que se toman desde el MVP web
1. **API primero:** toda la lógica de negocio en un backend con **API documentada** (REST u OpenAPI); la web es un cliente más y la app reusa la misma API sin cambios.
2. **PWA en el MVP:** instalable, con push y caché básica de las pantallas del contratista.
3. **Diseño mobile-first** para las pantallas de **contratista y cliente** (y las de aprobación de la arquitecta), para que el pasaje a la app sea directo.
4. *No elegido por ahora:* monorepo compartido entre web y app. Se puede adoptar al iniciar la app; con la API primero no es bloqueante.

### 20.5 Impacto en el backend
- Autenticación con tokens apta para web y app (sesiones renovables y doble factor).
- Subida de archivos reanudable (fotos grandes con mala señal).
- Notificaciones push por un servicio común para web (PWA) y app (Expo Push, FCM y APNs).
- Sincronización: los registros llevan identificador generado en el cliente y fecha de modificación para el modo sin conexión.

## 21. Experiencia de usuario: inspiración en el primer iOS

**Referencia:** iPhone OS 1 a iOS 6 (era Jobs). Metáforas del mundo real, manipulación directa, respuesta inmediata, consistencia, control del usuario y simplicidad radical. Se toma **el espíritu, no la copia**: no se reproducen íconos ni elementos de Apple. Se evita el exceso de texturas que motivó la crítica y el cambio de iOS 7.

### 21.1 Nivel: sutil y material
Objetos reconocibles con **luz, sombra suave y materialidad** (papel, cartón, madera clara, concreto) dentro de la paleta del estudio (tinta `#111110`, salvia `#82866F`, marfil `#F1EDE4`). Es táctil y cálido, sin texturas fotográficas recargadas ni brillos.

### 21.2 Metáforas del mundo de la arquitectura
| Metáfora | Dónde |
|---|---|
| **Carpeta de obra** | Cada obra es una carpeta con pestañas (Presupuesto, Diseño, Cronograma, Fotos, Pagos, Documentos); la lista de obras se ve como carpetas en un estante |
| **Plano y calco** | Planos y renders sobre una mesa de dibujo; los marcadores de comentarios son chinches o post-its sobre la imagen |
| **Muestrario de materiales** | La selección de terminaciones como muestrario físico (placas, fichas de griferías) que el cliente toca para elegir |
| **Sello y firma** | Aprobar es estampar un sello animado ("Aprobado", "Corregir"); aceptar el presupuesto es firmar con el dedo; los recibos parecen talonario |

### 21.3 Interacciones
1. **Deslizar para confirmar** en acciones importantes: aprobar tarea, aceptar presupuesto, validar pago, registrar pago.
2. **Navegación espacial:** las pantallas entran desde la derecha y vuelven a la izquierda; los detalles se abren como hojas que suben.
3. **Respuesta física:** rebote al final de las listas, tirar para actualizar, vibración leve y sonido opcional al aprobar o pagar.
4. **Barra inferior simple:** de 4 a 5 íconos con texto, distinta por perfil (por ejemplo, contratista: Hoy · Tareas · Materiales · Cobros · Perfil).

### 21.4 Reglas de simplicidad
1. **Una acción principal** por pantalla.
2. **Lenguaje sin jerga** para cliente y contratista ("Tu obra va al 62%"); los términos técnicos solo para la arquitecta.
3. **Sin manual:** pistas cortas en contexto la primera vez; los estados vacíos explican qué hacer.
4. **Inicio = qué tengo que hacer hoy:** cada perfil abre en su árbol de pendientes por obra (sección 12.2), no en un tablero de números.

### 21.5 Cuidados
- Accesibilidad: contraste suficiente sobre las superficies materiales, áreas táctiles de 44 px o más, y animaciones que se desactivan si el usuario pidió menos movimiento.
- El realismo nunca reemplaza la claridad: si una metáfora confunde en las pruebas con usuarios, gana la versión simple.
