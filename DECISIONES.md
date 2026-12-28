# Decisiones de la sesión nocturna

> Decisiones de la sesión autónoma del 08-09/12/2026, revisadas por el usuario el 09/12/2026.
> Las decisiones ya aprobadas del proyecto están en `.sdd/base/decisiones.md` (D-001…D-026);
> aquí la numeración es propia (N-001…) para no confundirlas.

## Resumen final (09/12/2026, después de la revisión)
Todo está en la rama `night/2026-12-08` de los tres repos, sin push ni merge. El detalle de commits está en `PROGRESO.md`.

**Estado**
- **Specs 004 y 005:** completas y verificadas (`specs/00X/verification.md`), con las fases 6 de correcciones hechas.
- **Pruebas:**
  - backend: unit 374/374 y e2e 796/796 (73 archivos);
  - web: Vitest 144/144, lint, typecheck y build;
  - Playwright: 55/55, archivo por archivo.
- **Base de desarrollo:** migrada con las 3 migraciones nuevas, con la aprobación del usuario (N-013).
- **Bug de la 003 corregido:** abrir el link antes de aceptar trababa la creación de las cuotas (N-022).

**Decisiones revisadas por el usuario:** todas, de N-001 a N-022 (cada una lleva su «Revisión del usuario»).

Cambios pedidos, convertidos en tareas:
- **004 T037 y T038 (N-021):** Mis pagos para un contacto de varios clientes; morosos y pagos por cliente para la Arquitecta.
- **005, fase 7 (N-017):** anular las cuotas pendientes al cancelar una obra; registrar la devolución o el cobro final con recibo.
- **N-009:** alerta a Sistema y comando de reproceso cuando un `cobros.sena-validada` agota los reintentos.

**Sigue pendiente:** revisar y mergear las ramas `night/2026-12-08`.

---

### [N-001] Tests de la Fase 2 junto con su implementación
- **Contexto:** spec 004. En las specs anteriores los tests de la Fase 2 se commiteaban fallando («primero fallan») y la implementación venía después. La consigna de la noche pide correr tests y linter antes de cada commit y no marcar como hecho lo que no pasa.
- **Opciones:** A) commitear los tests fallando, como antes / B) escribir el test, comprobar que falla, implementar y commitear juntos el test y su implementación (p. ej. «T005+T017»).
- **Elegí:** B. Mantiene el test primero (se comprueba que falla antes de implementar) y cada commit queda en verde.
- **Impacto si cambio de opinión:** bajo. Solo cambia cómo se agrupan los commits; el código es el mismo.
- **Urgencia:** no.
- **Revisión del usuario (09/12/2026):** aprobada.

### [N-002] Numeración de recibos en una tabla nueva; los presupuestos no se migran
- **Contexto:** 004/T001-T002. El plan pide `secuencias_numeracion(tipo, anio, ultimo)` «compartida con presupuestos», pero la 003 ya numera con `numeracion_presupuestos(anio, ultimo)` y hay datos.
- **Opciones:** A) crear `secuencias_numeracion` solo para los tipos nuevos (REC) / B) crearla y migrar los presupuestos a ella, con migración de datos.
- **Elegí:** A. No toca datos existentes ni código de la 003; unificar después es una migración chica (copiar filas con `tipo = 'PRE'`).
- **Impacto si cambio de opinión:** bajo: una migración de datos y cambiar `siguienteNumero` de la 003.
- **Urgencia:** no.
- **Revisión del usuario (09/12/2026):** aprobada.

### [N-003] Cobros por presupuesto hasta que existan las obras (spec 005)
- **Contexto:** 004. El plan expone `GET /obras/{id}/estado-de-cuenta`, `PUT /obras/{id}/plan-cuotas` y `GET /obras/{id}/ejecutado-vs-pagado`, y suma el plan de la obra con sus adicionales. Las obras llegan con la 005, todavía no implementada.
- **Opciones:** A) esperar a la 005 / B) colgar cuotas, estado de cuenta, plan en curso e indicador del presupuesto aceptado (`/presupuestos/{id}/…`), con `cuotas.obra_id` nulo hasta la 005 / C) crear una tabla de obras mínima ahora.
- **Elegí:** B. Es lo que el modelo del plan ya prevé (`cuotas.presupuesto_id` + `obra_id` nullable) y no adelanta decisiones de la 005. Con la 005 se agregan las rutas por obra, que agrupan los presupuestos de la obra (presupuesto + adicionales), y la suma del plan en curso pasa a ser la de la obra.
- **Impacto si cambio de opinión:** medio: rutas nuevas por obra en la 005 (las de presupuesto pueden quedar) y ajustar la validación de suma del plan en curso.
- **Urgencia:** no bloquea la 004; la 005 debe retomarlo.
- **Revisión del usuario (09/12/2026):** aprobada.

### [N-005] Plan confirmado otra vez con cuotas ya creadas
- **Contexto:** 004/T016. Si el cliente acepta después partidas pendientes (003, CA-19.1), la Arquitecta vuelve a confirmar el plan y llega otro `presupuesto.plan-confirmado` con cuotas ya materializadas (quizá con la seña pagada).
- **Opciones:** A) ignorarlo y dejar que la Arquitecta edite el plan en curso a mano / B) alinear con el plan nuevo las cuotas que todavía se pueden editar (programadas, habilitadas, vencidas), crear las que falten y borrar las que sobren sin pagar; las pagadas y en validación no se tocan.
- **Elegí:** B. Mantiene las cuotas iguales al plan que el cliente ve, sin tocar dinero ya cobrado.
- **Impacto si cambio de opinión:** bajo: un método (`CuotasService.materializar`).
- **Urgencia:** no. Pendiente: si el plan nuevo cambia el monto de una cuota ya pagada, hoy no se avisa (caso raro; lo cubriría el plan en curso de RF-7).
- **Revisión del usuario (09/12/2026):** aprobada.

### [N-006] Aviso "en la app" a Administración por comprobante subido
- **Contexto:** 004/CA-1.3 pide aviso "app y email". Todavía no existe el centro de notificaciones en la app (spec 018); hoy solo hay email (notificación mínima).
- **Opciones:** A) crear ya una tabla de notificaciones en la app / B) solo email a cada usuario activo de Administración; la app llega con la 018.
- **Elegí:** B. Mismo criterio que las specs 001–003.
- **Impacto si cambio de opinión:** bajo: el aviso sale del consumidor `cobros.comprobante-subido`; la 018 agrega el canal.
- **Urgencia:** no.
- **Revisión del usuario (09/12/2026):** aprobada.

### [N-004] Cuándo se habilitan y vencen las cuotas con fecha
- **Contexto:** 004/RF-6, RF-8, CA-3.4. La spec no fija con cuánta anticipación se habilita una cuota con fecha ni qué fecha tiene una cuota "a N días del anticipo".
- **Opciones:** A) habilitar el mismo día del vencimiento / B) habilitar 3 días antes (lo mismo que el recordatorio previo de RF-8) y vencer al día siguiente sin pago.
- **Elegí:** B. FECHA: fecha prevista = la del plan. RELATIVO: fecha prevista = acreditación de la seña + días (sea cual sea el texto de "desde"; hoy solo se usa ANTICIPO). Las de hito no tienen fecha y nunca vencen solas.
- **Impacto si cambio de opinión:** bajo: una constante del barrido diario (T023) y `Sena.fijarRelativas`.
- **Urgencia:** media: confirmar los 3 días con el estudio antes de producción.
- **Revisión del usuario (09/12/2026):** aprobada: 3 días antes.

### [N-007] Ninguna cuota se habilita antes de pagar la seña
- **Contexto:** 004/RF-6. La spec no dice qué pasa si llega la fecha o el hito de una cuota cuando la seña todavía no se pagó (la obra no existe).
- **Opciones:** A) habilitarla igual / B) esperar a que la seña esté pagada; el barrido la habilita al día siguiente de pagarse si ya corresponde, y marcar un hito de evento antes responde CUOTA_NO_HABILITADA.
- **Elegí:** B. No se le pide plata al cliente por una obra que aún no arrancó.
- **Impacto si cambio de opinión:** bajo: el filtro `conSenaPagada` de `Disparadores`.
- **Urgencia:** baja.
- **Revisión del usuario (09/12/2026):** aprobada.

### [N-008] Plan en curso: total fijo por presupuesto; estado de las cuotas editadas
- **Contexto:** 004/RF-7 pide que la suma iguale "presupuesto + adicionales aceptados". Con N-003 las cuotas cuelgan del presupuesto y la obra recién existe con la 005.
- **Opciones:** A) sumar por obra ya / B) por presupuesto: la suma nueva = la suma actual de sus cuotas; cada adicional tiene su propio plan.
- **Elegí:** B, con `PUT /presupuestos/{id}/plan-en-curso` (no se toca el `PUT .../cuotas` de la 003). Editar una cuota no cambia su estado: una Habilitada con fecha nueva sigue habilitada y una Vencida con fecha futura sigue vencida hasta que la paguen. Una cuota con comprobantes (rechazados) no se puede quitar, solo cambiar.
- **Impacto si cambio de opinión:** medio: al llegar la 005 hace falta la vista por obra (sumar sus presupuestos); el estado tras editar es un `if` en `PlanEnCursoService.guardar`.
- **Urgencia:** media (revisar con la 005).
- **Revisión del usuario (09/12/2026):** aprobada: el total del plan en curso sigue siendo por presupuesto.

### [N-009] Keys del outbox por evento de cobros
- **Contexto:** el outbox retiene los mensajes de una key mientras uno anterior de esa key reintenta. `cobros.sena-validada` no tiene consumidor hasta la 005 y reintentaba con key = presupuestoId, bloqueando `cobros.plan-modificado`.
- **Opciones:** A) consumidor provisorio que descarte SenaValidada / B) keys propias por evento (`sena-…`, `adicional-…`, `plan-…`).
- **Elegí:** B: no se pierde ningún SenaValidada; la 005 los consume al llegar (los más viejos pueden haber ido a dead letters: revisar al desplegar la 005).
- **Impacto si cambio de opinión:** bajo.
- **Urgencia:** media: **antes de desplegar la 004 sin la 005**, decidir qué hacer con los SenaValidada que caigan en dead letters.
- **Revisión del usuario (09/12/2026):** aprobada con un agregado: si un `cobros.sena-validada` agota los reintentos, se avisa a Sistema y hay un comando para reprocesarlo (tarea nueva, ver PROGRESO).

### [N-010] Dónde vive el umbral de ejecutado contra pagado
- **Contexto:** 004/CA-9.3 pide un umbral configurable; el plan lo pone en `parametros` (base de la spec 020), que todavía no existe.
- **Opciones:** A) crear ya la tabla de parámetros (modelo de datos de la 020) / B) variable de entorno `COBROS_UMBRAL_ALERTA_PCT` (15 puntos por defecto) detrás de `ParametrosCobros`.
- **Elegí:** B: no adelanto el modelo de la 020; cambiar de fuente es tocar una clase.
- **Impacto si cambio de opinión:** bajo.
- **Urgencia:** baja; **confirmar el 15 %** con el estudio. Además: la alerta se evalúa al registrarse cada pago (avisa una vez por pago que deje la diferencia sobre el umbral); con la 007 habrá que evaluarla también al certificar avance.
- **Revisión del usuario (09/12/2026):** aprobada: umbral de 15 puntos.

### [N-011] Quién administra las cuentas bancarias del estudio
- **Contexto:** 004/CA-1.1. Las cuentas son parámetros del estudio; en la matriz, `configuracion` es L para la Arquitecta y E solo para Sistema; Administración no tiene acceso.
- **Opciones:** A) dárselas a Administración (cambia la matriz: es de seguridad) / B) respetar la matriz: Sistema edita, la Arquitecta lee.
- **Elegí:** B. El estado de cuenta es por cliente (`GET /estado-de-cuenta`), no por obra, hasta la 005 (N-003).
- **Impacto si cambio de opinión:** bajo: el recurso del `@Requiere` de 3 rutas, o una fila de la matriz.
- **Urgencia:** media: **confirmar si Administración debería cargar las cuentas** (es lo más natural en el día a día).
- **Revisión del usuario (09/12/2026):** aprobada: solo Sistema carga las cuentas bancarias (cada cambio queda auditado, T032 de la 004).

### [N-012] Dónde vive la pantalla de pagos de la Arquitecta
- **Contexto:** 004/T028 pide `web/app/obras/[id]/pagos/`. Las obras llegan con la 005 y el plan en curso y el ejecutado vs pagado son por presupuesto (N-003, N-008).
- **Opciones:** A) crear ya `/obras/[id]` con el id del presupuesto (una URL que después cambia de significado) / B) `/presupuestos/[id]/pagos`, enlazada desde el seguimiento del presupuesto aceptado.
- **Elegí:** B. Al llegar la 005, la ficha de la obra enlaza a esta pantalla o la absorbe.
- **Impacto si cambio de opinión:** bajo: mover una carpeta de la web y un enlace.
- **Urgencia:** baja.
- **Revisión del usuario (09/12/2026):** aprobada.

### [N-013] T029 (Playwright de cobros) bloqueada: falta la migración en la base de desarrollo
- **Contexto:** el e2e de la web corre contra la base de desarrollo (`localhost:5432/innovarq`), que no tiene aplicada `20261209010000_cobros` (`prisma migrate status`). Sin esas tablas, `/estado-de-cuenta` da 500 (P2021). La regla de la noche prohíbe migraciones contra bases reales.
- **Opciones:** A) aplicar la migración igual / B) armar un entorno aislado (Postgres, Redis, backend y web en otros puertos) / C) dejar el spec escrito y pedir la migración.
- **Elegí:** C. El spec está en W `5e2bd06` (`tests/cobros.spec.ts`); sus dos primeros pasos (enviar y aceptar) pasaron. B duplicaba servidores y el `.next` de la web en uso. T029 queda sin marcar.
- **Para destrabar:** en el backend, `npx prisma migrate deploy`; después `npx playwright test tests/cobros.spec.ts` en la web; al terminar, restaurar las credenciales de la Arquitecta de prueba y limpiar `limite:*` en Redis.
- **Impacto si cambio de opinión:** ninguno sobre el código.
- **Urgencia:** alta: sin la migración, la 004 no se puede probar a mano en desarrollo.
- **Resuelta (2026-12-09):** con la aprobación del usuario se aplicaron `20261209010000_cobros`, `20261209060000_obras` y `20261209120000_checklist_recordatorios` a la base de desarrollo (`prisma migrate deploy`). La suite Playwright pasa entera (55 tests). Hay que correr archivo por archivo, limpiando `limite:*` entre uno y otro: en una sola corrida salta el límite de login.
- **Revisión del usuario (09/12/2026):** resuelta con la migración aprobada.

### [N-014] Carpetas fijas de documentos de la obra (CA-1.2) hasta la 017
- **Contexto:** 005/CA-1.2 pide crear las carpetas fijas y archivar presupuesto, constancia y comprobante de la seña; el plan dice "módulo mínimo de documentos" pero no hay modelo de carpetas (llega con la 017) y el PDF del presupuesto no es un `Archivo`.
- **Opciones:** A) inventar ya una tabla de carpetas que la 017 tendría que adoptar / B) `DocumentosPort` con implementación nula: la obra guarda el presupuesto y la cuota de la seña (de donde salen PDF, aceptación y comprobantes), y la 017 los archiva.
- **Elegí:** B. Nada se pierde: todo sigue enlazado desde la obra.
- **Impacto si cambio de opinión:** medio: una tabla y la implementación del puerto.
- **Urgencia:** baja.
- **Revisión del usuario (09/12/2026):** aprobada.

### [N-015] Valores por defecto al crear la obra
- **Contexto:** 005/CA-1.1, CA-2.1 y CA-4.1 dejan abiertos el armado del nombre, el parámetro de garantía, qué artefactos lleva cada ambiente y la fecha límite del checklist. Tampoco distinguen obra de encargo.
- **Opciones / Elegí:**
  - Nombre: «Casa Belgrano» = tipo de inmueble del relevamiento (o «Obra») + lo que sigue a la última coma de la dirección (barrio), o la calle sin altura. Editable.
  - Garantía: `meses_garantia` del presupuesto si está; si no, `OBRAS_GARANTIA_MESES` (12).
  - Checklist: cocina → heladera, horno, microondas, extractor; lavadero → lavarropas y calefón (sin lavadero, van a la cocina). Otros ambientes, nada: la Arquitecta agrega. Fecha límite: hoy + `OBRAS_CHECKLIST_DIAS` (14).
  - Encargos: también crean obra (la spec no distingue; es lo reversible: se puede filtrar después).
  - `Cuota.obraId` no se completa para las cuotas propias del presupuesto: la seña lo usa para reconocer adicionales; la obra llega a sus cuotas por el presupuesto.
- **Impacto si cambio de opinión:** bajo: funciones puras (`creacion/reglas.ts`) y dos variables de entorno.
- **Urgencia:** media: **confirmar la lista de artefactos por ambiente y si los encargos generan obra.**
- **Revisión del usuario (09/12/2026):** aprobada: la lista de artefactos queda como está y los encargos también generan obra.

### [N-016] Los contactos adicionales no completan el checklist
- **Contexto:** 005/CA-4.2 dice que «el cliente» completa el checklist. La matriz tiene `checklist-cliente` en E para el cliente, pero la regla de la 001/RF-8 (`permisoEfectivoDeContacto`) solo deja editar a un contacto «Completo» en `comprobantes-recibos`.
- **Opciones:** A) ampliar la regla del contacto a `checklist-cliente` (cambia una regla de seguridad) / B) respetarla: los contactos leen el checklist, lo completa el titular.
- **Elegí:** B.
- **Impacto si cambio de opinión:** bajo: una línea en `permisos/alcance/contacto.ts` y un test.
- **Urgencia:** media: **confirmar si un contacto con permiso Completo debería poder cargar estos datos** (es probable que sí: suele ser la pareja del titular).
- **Revisión del usuario (09/12/2026):** aprobada: los contactos no completan el checklist; solo el titular.

### [N-017] Liquidación de cancelación: fórmula y movimiento final
- **Contexto:** 005/CA-7.2 pide calcular el saldo por moneda y que Administración «registre la devolución o el cobro final, con recibo». La 004 no tiene un modelo de devolución, y un cobro final necesitaría una cuota nueva en un plan que la obra cancelada ya no sigue.
- **Opciones:** A) inventar ahora un modelo de devolución y cuotas extra en la 004 / B) calcular, proponer y confirmar el saldo (PROPUESTA → CONFIRMADA, quién y cuándo), y dejar el registro del movimiento para una tarea nueva.
- **Elegí:** B. Fórmula: saldo = cobrado (pagos validados de las cuotas del presupuesto, en esa moneda) − ejecutado − comprometido − gastos. Positivo: el estudio devuelve; negativo: cobro final. Las monedas salen del presupuesto y de su plan. Las cuotas pendientes de la obra cancelada no se tocan.
- **Impacto si cambio de opinión:** medio: el movimiento final es un endpoint más sobre la liquidación confirmada; la fórmula vive en `cancelacion/saldo.ts`.
- **Urgencia:** media: **confirmar la fórmula (sobre todo el signo de «gastos del cliente») y cómo registrar la devolución o el cobro final con recibo**; también si las cuotas pendientes deberían anularse al cancelar.
- **Revisión del usuario (09/12/2026):** fórmula aprobada. **Cambios:** al cancelar, las cuotas pendientes se anulan; y se agrega una tarea para registrar la devolución o el cobro final, con recibo, sobre la liquidación confirmada (005, fase 7).

### [N-018] Pestañas de la carpeta por perfil y datos del resumen
- **Contexto:** 005/CA-8.1 enumera las pestañas «según el perfil» sin decir cuáles ve cada uno. CA-8.2 y CA-8.4 piden avance e incidencias, que dependen de la 007 y la 012.
- **Opciones:** A) derivarlas a mano de la matriz / B) mostrar todas y que cada pestaña responda 403.
- **Elegí:** A (`obras/consultas/pestanas.ts`):
  - **Arquitecta:** todas.
  - **Administración:** Resumen, Presupuesto, Tareas, Pagos, Materiales, Incidencias y Documentos.
  - **Diseñador:** Resumen, Diseño, Fotos, Documentos y Chat.
  - **Cliente:** Resumen, Presupuesto, Diseño, Cronograma, Fotos, Pagos, Documentos y Chat.
  - **Contacto:** lo mismo que el cliente, sin Chat.
  - **Contratista:** Resumen, Cronograma, Tareas, Fotos, Materiales, Incidencias, Documentos y Chat.
  - **Para todos:** Diseño aparece solo si la obra tiene diseño. Avance e incidencias vuelven en `null` hasta sus specs. Los «próximos hitos» son, por ahora, las próximas tres cuotas impagas.
- **Impacto si cambio de opinión:** bajo: una tabla y su test de visibilidad.
- **Urgencia:** baja.
- **Revisión del usuario (09/12/2026):** aprobada.

### [N-019] Vista de Sis: qué es «el total del presupuesto de obras iniciadas»
- **Contexto:** 005 §3 y `permisos.md` (fila 21) dan a Sis «solo el total del presupuesto de obras iniciadas», sin precisar el cálculo.
- **Opciones:** A) recalcular el total desde las partidas aceptadas / B) sumar el plan de cuotas del presupuesto aceptado (en la 004 suma el total aceptado), por moneda.
- **Elegí:** B, en `GET /totales-obras-iniciadas`:
  - «Iniciada» = tiene fecha de inicio, aunque después se haya cancelado.
  - Lo ven Sis y la Arquitecta. Administración no, aunque la matriz le da L a la versión cliente.
  - Sis sigue sin acceso a las obras.
- **Impacto si cambio de opinión:** bajo: una consulta en `obras/consultas/consultas.service.ts`.
- **Urgencia:** baja: **confirmar si las canceladas después de iniciar cuentan y si Administración también debería verlo.**
- **Revisión del usuario (09/12/2026):** aprobada: las obras canceladas después de iniciar siguen contando; Administración no lo ve.

### [N-020] Desvíos menores del plan 005 que quedan como están
- **Contexto:** la verificación de la 005 (B3, B6, B7) encontró diferencias con el plan que no estaban documentadas.
- **Elegí:**
  - **Error de transición:** se usa `TRANSICION_INVALIDA`, el estándar del proyecto, en lugar de `TRANSICION_NO_PERMITIDA`.
  - **Reintento de la seña:** no hay `OBRA_YA_CREADA`; el reintento del evento se ignora (es idempotente y no hay a quién responderle).
  - **Orden de la lista:** `GET /obras` ordena siempre por fin estimado, que es lo que pide CA-8.3; no tiene `?orden`.
  - **Carpeta del módulo:** se llama `estado/` en lugar de `suspension/`.
  - **Puertos de documentos y tareas:** se llaman después de crear la obra, sin reintento propio. Cuando la 017 y la 007 los implementen, conviene que escuchen `obra.creada` (outbox, con reintentos) en vez de esta llamada directa.
  - **Cobrado de la liquidación y del resumen:** suma solo las cuotas del presupuesto. Las de adicionales (`Cuota.obraId`) se sumarán con la spec de adicionales.
- **Impacto si cambio de opinión:** bajo en cada punto.
- **Urgencia:** baja, salvo los puertos: **revisarlo al planificar la 007 y la 017.**
- **Revisión del usuario (09/12/2026):** aprobada; los puertos se revisan al planificar la 007 y la 017.

### [N-021] Pendientes menores de la verificación de la 004
- **Contexto:** la verificación de la 004 dejó hallazgos bajos que no se corrigieron en la fase 6.
- **Elegí** dejarlos así, documentados:
  - **H5:** `cobros.adicional-validado` se emite sin consumidor; lo consume la spec de adicionales (suma tareas e ítems a la obra).
  - **H6:** el formato del número de recibo (`REC-AAAA-NNNN`) y la plantilla «oscura» son fijos; se configuran con la 020.
  - **H10:** si la transición falla en carrera, el archivo ya subido queda sin referencia. Lo limpiará un barrido de huérfanos del módulo de archivos.
  - **H11:** un contacto de varios clientes recibe VALIDACION en Mis pagos porque la web no manda `clienteId`. Falta un selector de cliente; hoy no hay contactos así.
  - **H13:** idempotencia por `id` en el cuerpo y no por el header `Idempotency-Key` del plan §9. Las rutas de los tests difieren de `tasks.md`. La plantilla es `.ts` y no `.hbs`. Las transiciones `VENCIDA→EN_VALIDACION/PAGADA` faltan en `estados.md`.
  - **H14:** la Arquitecta no tiene en la web la vista de morosos ni de pagos por cliente (el backend se lo permite).
  - El cliente recibe ids internos de quien revisó o registró un pago (no son datos personales; se pueden quitar de la vista del cliente).
- **Impacto si cambio de opinión:** bajo en cada punto.
- **Urgencia:** baja; **H11 y H14 conviene resolverlos antes de dar acceso a contactos o a la Arquitecta en producción.**
- **Revisión del usuario (09/12/2026):** aprobada, con un cambio: H11 (Mis pagos de un contacto con varios clientes) y H14 (vista de morosos y pagos de la Arquitecta) se hacen ahora como tareas de la 004 (T037, T038).

### [N-022] Eventos del outbox sin consumidor que traban a otros de la misma clave
- **Contexto:** el Playwright de la 004 (T029) encontró que las cuotas no se creaban si el cliente abría el link antes de aceptar. El relay de `@nestjs/outbox` entrega en orden por clave. `presupuesto.visto` (003) no tenía consumidor y comparte la clave del presupuesto con `presupuesto.aceptado`, así que se reintentaba hasta 20 veces y retenía la aceptación. Los e2e no lo veían porque aceptaban sin abrir el link.
- **Opciones:** A) cambiar la clave de `visto` / B) un consumidor que dé por recibidos los tópicos de la 003 que todavía nadie usa.
- **Elegí:** B, en `presupuestos/eventos-sin-consumidor.ts` (B `fc233e4`), para `visto`, `cambios-solicitados` y `vencido`. La clave sigue siendo la del presupuesto: el orden importará cuando la 018 los consuma. Agregué un e2e que abre el link y después acepta.
- **Regla para las specs siguientes:** todo tópico nuevo tiene consumidor o usa una clave propia (como hacen cobros y obras, N-009). Los de obras (`obra.*`) y `cobros.adicional-validado` tienen clave propia y no traban a nadie, pero terminan en `dead_letters` hasta que alguien los consuma.
- **Impacto si cambio de opinión:** bajo.
- **Urgencia:** **alta para revisar**: el bug existía desde la 003; en producción, las cuotas de un cliente que abrió el link habrían tardado horas en aparecer.
- **Revisión del usuario (09/12/2026):** aprobada, con la regla para las specs siguientes.


### [N-023] Spec 006, T001: feriados precargados y permiso del diseñador
- **Contexto:** la spec pide los feriados nacionales cargados (CA-2.1). Los trasladables dependen del decreto de cada año. Además, la matriz de base daba «—» al diseñador en etapas e hitos, y la spec le da lectura.
- **Elegí:**
  - La migración `20261210010000_cronograma` precarga 2026 y 2027: inamovibles, Carnaval y Viernes Santo calculados desde la Pascua, y trasladables según la ley 27.399 (Güemes 2026 al 15/6 y 2027 al 21/6; San Martín 2027 al 16/8; Diversidad 2027 al 11/10; Soberanía 2026 al 23/11). Sin días no laborables con fines turísticos. **Sistema tiene que revisarlos contra el decreto anual** desde la pantalla de feriados (T037).
  - La misma migración pone `permitido = true` en la fila DISENADOR / `cronograma-etapas-hitos` / LEER. No distingue si Sistema la había editado: todavía no hay producción.
- **Corrección de N-022:** los cinco tópicos `obra.*` **comparten** la clave `obra-<id>`, así que uno sin consumidor retiene a los siguientes de la misma obra. La 006 los consume a todos (plan §6).
- **Impacto si cambio de opinión:** bajo (datos editables).
- **Urgencia:** baja; revisar las fechas antes de producción.

### [N-024] Spec 006, backend (T009-T029): criterios tomados al implementar
- **Contexto:** al hacer el núcleo del backend aparecieron detalles que el plan no fijaba.
- **Elegí:**
  - **Corrección de T001:** `franjas_ruido` había quedado en `relevamientos`; va en `fichas_tecnicas` (B `352fb94`). La migración, sin aplicar en ninguna base, se corrigió en el mismo archivo.
  - **Reanudación (CA-7.2):** son «pendientes» las tareas con inicio en el día de la suspensión o después. Se corren N días de obra (N = días de obra entre la suspensión y la reanudación) con una restricción «no antes de»; las que estaban en curso solo saltan el tramo bloqueado. Cuando la 007 dé estados reales, se puede afinar.
  - **Alertas (CA-11.2):** se avisa al contratista previsto solo en obras **En curso**, en la mañana del día de obra anterior (o del primero que corra el job, sin repetir). En Pendiente de inicio no se avisa, porque la fecha de inicio todavía no es firme. CA-11.1 (atrasadas y por vencer) usa la misma marca de aviso y queda sin efecto hasta que la 007 dé estados.
  - **Recálculos externos con conflictos** (feriados, ficha): se guardan igual y avisan a la Arquitecta (`CONFLICTO_CRONOGRAMA`). Si una tarea ya no entra (sin turnos), la obra queda como estaba y se registra un warning.
  - **Permisos sin fila propia en la matriz:** `GET /feriados` (todo el personal, no el cliente), `GET /mi-agenda` (solo contratistas) y `GET …/hitos-cobro` (Arquitecta y Administración) validan el perfil en el servicio.
  - **`GENERADOR_TAREAS`** queda definido con su implementación nula para la 007, pero la creación de la obra ya no lo llama: la 006 genera con `obra.creada`.
  - **Commits:** T019, T020 y T021 comparten servicio y módulo y van en un commit (B `9912c83`); T024 y T025 comparten su e2e (T012) y van juntos (B `d6653eb`). Cada e2e va con la tarea que lo pone en verde.
- **Impacto si cambio de opinión:** bajo.
- **Urgencia:** media para la regla de reanudación y la de alertas, que son de negocio.

### [N-025] Spec 006, web (T030-T039): criterios tomados al implementar
- **Contexto:** la web del cronograma y su e2e pidieron detalles que el plan no fijaba.
- **Elegí:**
  - **Versión del cronograma:** si una simulación vuelve con CRONOGRAMA_MODIFICADO (otro cambio o un recálculo externo en el medio), la pantalla trae el cronograma nuevo y vuelve a simular la propuesta una vez; si vuelve a fallar, muestra el aviso. El aviso «Cambios guardados» sale recién después de recargar (W `23c3def`).
  - **Pestaña Cronograma de la carpeta:** Arquitecta, Diseñador y Administración ven la línea de tiempo; la Arquitecta tiene además el enlace al Gantt, y Arquitecta y Administración las cuotas por hito. Al Contratista su inicio lo lleva a `/mi-agenda`.
  - **Contratista de prueba:** `tests/e2e/crear-personal.mts` crea en cada corrida un contratista con 2FA por app y nombre único, para elegirlo en el Gantt. Las cuentas de prueba llevan teléfono para no caer en «completar datos».
  - **API para Playwright:** con `start:dev` (watch), la preparación del e2e hace reiniciar la API y el primer login falla. Para correr Playwright conviene la API sin watch (`npm run start`), que es lo que levanta `playwright.config.ts` si no encuentra una.
  - **Commits:** T031 y T032 separados aunque se escribieron juntos; T033 incluye los componentes compartidos de línea de tiempo y cuotas por hito, que usa T034.
- **Impacto si cambio de opinión:** bajo.
- **Urgencia:** baja.

### [N-026] Spec 006, verificación: qué se corrige ahora y qué espera a otras specs
- **Contexto:** `/sdd-verify` de la 006 (`specs/006-cronograma-gantt/verification.md`) dejó 19 hallazgos, sin criterios incumplidos. El usuario aprobó el 09/12 corregir los importantes antes del merge.
- **Elegí:**
  - **Ahora (T041–T044):** H1, H2, H4, H5, H7, H8, H11 y H17.
  - **CA-6.4 (H3):** el desvío se mide entre el plan vigente y la línea base. El desvío contra lo **real** llega con la 007, que da las fechas reales (`EJECUCION_TAREAS.fechasReales`); igual que el % de avance (S8).
  - **CA-4.2 (H6):** el recálculo cuando una entrega se atrasa lo dispara la 009 (entregas), llamando a `CambiosCronograma.recalcular`. Hoy el motor ya respeta la fecha de entrega.
  - **Para su spec:** H10 (puerto de disponibilidad, 010), H12 (aviso de feriados del año siguiente, 020), H13 y H15 (avisos al contratista, con la 007), H16 (estados del hito, con la 007). H9, H14, H18 y H19 quedan como mejoras menores.
- **Impacto si cambio de opinión:** bajo.
- **Urgencia:** baja.

### [N-027] Spec 007, sesión nocturna del 15/12: decisiones tomadas sin consultar
- **Contexto:** implementé la 007 de noche, sin poder preguntar. Estas reglas no estaban fijadas en la spec ni en el plan; todas se pueden revisar.
- **Elegí:**
  - **Armado (T018):** al unir, la duración es la suma (null si alguna es null), queda `ajustada` si alguna lo estaba y el contratista previsto se conserva solo si todas coinciden. No se dividen tareas de encargo ni se unen tareas de partidas distintas (422). Mover un ítem entero se rechaza si parte del ítem está en una tarea aprobada.
  - **Obra y tarea:** entregar exige la obra en curso, igual que iniciar y bloquear (con la obra suspendida no se entrega).
  - **Bloqueo (CA-8.4):** un día cuenta cuando termina bloqueado: abierto, hasta ayer; cerrado, hasta el día anterior al desbloqueo. Bloquear y desbloquear el mismo día no suma horas. Solo cuentan las horas que la tarea tenía planificadas ese día (ocupaciones); el texto al cliente del recálculo es genérico («Reprogramación por un imprevisto en la obra»).
  - **Permisos por recurso de la matriz:** subir fotos y entregar, `evidencias/EDITAR` (el contratista, por su parcial); ver fotos, `evidencias/LEER` (Administración queda afuera); aprobar y pedir correcciones, `evidencias/APROBAR`; candidatos (con calificación), `calificacion-contratistas/LEER`; "a pagar", `pagos-contratistas/LEER`; galería, `evidencias/LEER` (cliente, contacto, Diseñador y Arquitecta; al contratista se le niega en el servicio). La subida tus deja de exigir `clientes-citas-relevamiento` en la ruta: cada entidad del `RegistroEntidadesArchivo` declara su permiso, y el relevamiento mantiene el suyo.
  - **Foto de perfil del contratista (CA-10.2):** no existe todavía (llega con los legajos de la 010). La galería devuelve `tieneFoto: false` y la ruta de la foto responde 404.
  - **Fotos:** el cliente genera el `fotoId` y lo manda en los metadatos tus (Constitución VI), así la entrega puede listar las fotos. Los metadatos que no se entienden se descartan sin rechazar la foto (fecha futura u origen desconocido: cuenta la del servidor; sin las dos coordenadas, no hay ubicación). Hasta 20 fotos pendientes por contratista y tarea.
  - **Galería:** las más recientes primero (fecha de la foto o, si no tiene, de recepción).
  - **Hito (S12):** la aprobación manual de la 006 de un hito de tarea da 409 mientras la tarea no esté aprobada; el e2e de la 006 se ajustó. Eliminar una tarea aprobada da TRANSICION_INVALIDA antes que HITO_YA_APROBADO.
  - **Errores de forma:** en este proyecto VALIDACION es 400 (no 422 como dice el plan en algunos casos); FOTO_REQUERIDA sí es 422 y la entrega sin fotos lo devuelve.
  - **Integración (T027–T029):** las alertas de la 006 usan los estados reales: sin iniciar = Planificada, Asignada, Aceptada o Rechazada (atrasada si su inicio pasó); por vencer = además En curso, Bloqueada o Con correcciones (En revisión ya entregó). El aviso "por iniciar" y los de reprogramación al contratista solo van a tareas ya enviadas (el previsto es un borrador, CA-2.0). El `ejecutado` de la liquidación y de la carpeta usa la base del total de cuotas de esa moneda. `todasAsignadasYAceptadas` es falso sin tareas.
  - **`/mis-tareas` con otro perfil:** quien tenga `tareas/LEER` (la Arquitecta) recibe una lista vacía; no es un 403.
  - **Después de la verificación (16/12, T040–T045):** el monto y los ítems de una tarea solo cambian en Planificada o en Rechazada (nadie los aceptó); desde Asignada dan TRANSICION_INVALIDA, porque el contratista aceptó ese monto. Los planos se pueden agregar hasta Aprobada. La base del ejecutado sigue siendo la suma de las cuotas de la moneda, sin filtrar estado: por construcción de la 004 es el total aceptado con imprevistos e IVA (también con aceptación parcial de encargos), y un e2e lo comprueba sin dobles. La galería se pagina por cursor (`antesDe` = id de la última foto); un cursor que ya no existe vuelve a la primera página y la web descarta repetidas.
  - **Después de la segunda verificación (15/12, T046–T049):** corrige lo anterior sobre la base del ejecutado: después de confirmar una liquidación con saldo a cobrar existe la cuota «Saldo por cancelación», que no es parte del total aceptado, y se excluye de la base (por `liquidaciones_cancelacion.cuota_id`). Las tareas canceladas (solo al cancelar la obra) cuentan en el denominador del avance, como dice CA-11.1: así una obra cancelada no salta a 100 % y el avance y el ejecutado quedan como estaban al cancelar. La foto de perfil del contratista (CA-10.2) llega con la 010; hasta entonces, iniciales. La galería filtra por etapa en el backend (`GET /obras/{id}/galeria/etapas`). Sigue abierta la decisión de si entregar debe exigir la obra en curso (hoy una tarea Con correcciones queda trabada mientras la obra está suspendida).
- **Impacto si cambio de opinión:** bajo; cada punto es local a un servicio.
- **Urgencia:** baja; revisar en la verificación de la 007.

### [N-028] Spec 008, sesión nocturna del 16/12: decisiones tomadas sin consultar
- **Contexto:** implementé la 008 de noche con las respuestas recomendadas de la aclaración y los huecos H1–H7 del plan por defecto. La spec y el plan siguen en Borrador hasta que los apruebes.
- **Elegí:**
  - **Permisos:** el nivel A de la matriz es LEER + APROBAR. Las acciones de la Arquitecta y la aprobación del cliente piden `diseno/APROBAR`; lo compartido (hilo, observaciones, foto de referencia) pide LEER y el servicio controla quién escribe. Así el contacto Solo lectura mira pero no escribe.
  - **Foto de referencia:** el id lo genera el cliente (Constitución VI), igual que las fotos de la 007.
  - **Archivos:** imágenes hasta 25 MB, modelos hasta 200 MB, hasta 30 archivos por versión, recordatorio a los 3 días. Todo por variable de entorno hasta la spec 020.
  - **Quitar el Diseñador** de una obra con versiones da 409 (H6). Cambiarlo sí se puede.
  - **Reabrir** solo con un adicional aceptado de la misma obra (H5). La web los busca entre los presupuestos aceptados del cliente.
  - **Equipo en la web:** no hay pantalla para asignar el Diseñador. El Playwright lo hace con un script sobre la base.
- **Impacto si cambio de opinión:** bajo; cada punto es local al módulo `diseno`.
- **Urgencia:** media. Antes del merge conviene aprobar la spec y el plan de la 008.

### [N-029] Spec 009, modo automático del 27/12: plan aprobado por delegación
- **Contexto:** el usuario pidió desarrollar sin preguntar (ver `AUTONOMIA.md`). El plan de la 009 encontró 16 huecos; los resolví con la opción más simple y coherente.
- **Elegí:** las decisiones H1–H16 del `specs/009-materiales-entregas/plan.md` §8. Las que tocan la spec quedaron en su sección "Decisiones del plan" y en `estados.md` (entrega `Cancelada`) y `permisos.md` (el contratista recibe).
  - La más discutible: **H11**, el "comprometido" de la liquidación de la 005 sigue en 0 (restar compras duplicaría lo ya valuado en el ejecutado).
  - **H9:** las entregas se publican en Google Calendar (D-007), aunque la spec 009 no lo pide.
- **Impacto si cambio de opinión:** bajo a medio; H2 (pedido sin revisar bloquea) y H4 (faltantes por pedido) cambian la guarda del inicio.
- **Urgencia:** baja; revisar cuando el usuario vuelva.

### [N-030] Spec 009: el contacto Completo registra compras directas
- **Contexto:** el plan de la 009 (§6.3) dice que el contacto Completo puede registrar y recibir compras directas. La regla de la 002 (RF-8) solo dejaba que el contacto Completo editara `comprobantes-recibos`.
- **Elegí:** sumar `entregas` a lo que el contacto Completo puede editar. El de Solo lectura sigue sin poder, y nunca obtiene más que el cliente. Está en `permisos/alcance/contacto.ts`, con casos nuevos en `test/visibilidad/contactos.spec.ts`.
- **Impacto si cambio de opinión:** bajo; es una sola línea y su test.
- **Urgencia:** baja.

### [N-031] Spec 009: avisos de recepción adelantados a T015 y fixture con duración
- **Contexto:** la recepción con faltantes emite `entrega-recibida`. Sin un consumidor de avisos, el e2e que espera el email a la Arquitecta no terminaba. Además, la tarea generada por la seña no tiene duración, así que no tiene fecha de inicio.
- **Elegí:** implementar en T015 los avisos de faltantes, cancelación y compra directa, que eran de T017. En los e2e de atrasos, darle a la tarea 8 h y un inicio previsto el 01/03/2027.
- **Impacto si cambio de opinión:** ninguno.
- **Urgencia:** ninguna.

### [N-032] Spec 009: verificación parcial y correcciones T026–T030
- **Contexto:** `/sdd-verify` de la 009 dio 25 de 29 CA cumplidos. Tiene un riesgo alto: una entrega de compra cancelada deja los pedidos en Comprado y la tarea sin salida. Ver `specs/009-materiales-entregas/verification.md`.
- **Elegí:** sumar T026–T030 a `tasks.md` e implementarlas antes del merge, con la opción más simple para cada hueco:
  - Cancelar pasa los pedidos a una reposición sin fecha.
  - Reciben también el contratista de la tarea y el contacto Completo.
  - La directa con faltantes se recibe con detalle libre, sin reposición.
- **Nota:** la migración `permisos_base_27_12` aplicada en la 009 también alinea permisos de las specs 010, 011, 013 y 015 con `permisos.md` del 27/12. Se hizo en la 009 porque el test de la matriz compara la tabla completa.
- **Impacto si cambio de opinión:** bajo.
- **Urgencia:** baja.

### [N-033] Spec 010: plan aprobado por delegación (H1–H24)
- **Elegí:** el plan de `specs/010-legajos-credencial-pagos-contratistas/plan.md` §8. Las decisiones más discutibles:
  - H4: los contratistas sin gremios cargados aparecen como candidatos, marcados como no habilitados.
  - H18: el descuento de anticipos se reparte por tarea.
  - H20: pagos y anticipos no se anulan; un error se corrige con un anticipo.
- **Impacto si cambio de opinión:** bajo a medio. **Urgencia:** baja.

### [N-034] Habilitación calculada
- **Elegí:** la habilitación no se guarda, se calcula. El vencimiento cuenta como vigente hasta ese día inclusive. "Turno hoy" quiere decir una ocupación de hoy en una tarea abierta. Se suman motivos al puerto `HABILITACION_CONTRATISTA` y `habilitacionVerificada` pasa a `true`.
- **Impacto:** medio (asignación de la 007 y Gantt de la 006).

### [N-035] Pagar tareas aprobadas de una obra cancelada
- **Elegí:** se pueden pagar, porque el trabajo está aprobado. Cambia `obraPermite('PAGAR')` de la 007. **Impacto:** bajo.

### [N-036] Carpeta de archivos según la entidad
- **Elegí:** cada entidad tus puede declarar su carpeta: `legajo-<id>` y `pagos-contratistas`. Las de 002 a 009 no cambian. **Impacto:** bajo.

### [N-037] `LegajosPort.alDarDeBaja`
- **Elegí:** el puerto suma `alDarDeBaja`, que revoca las credenciales dentro de la transacción de la baja (001). El legajo vacío se crea también para los diseñadores. **Impacto:** bajo.

### [N-038] Fixtures con legajo completo
- **Elegí:** los contratistas de los tests e2e y Playwright nacen con el legajo completo y vigente, salvo que el test pida `legajo: 'ninguno'`. **Impacto en producción:** ninguno.

### [N-039] Datos de la cuenta en el legajo
- **Elegí:** nombre, apellido y email son los de la cuenta, de solo lectura en el legajo. El teléfono es un solo dato, guardado en `usuarios`. **Impacto:** bajo.

### [N-040] `DISPONIBILIDAD_CONTRATISTA` sigue nulo
- **Elegí:** dejarlo nulo, porque la 010 no define disponibilidad (vacaciones, licencias). **Impacto:** bajo.

### [N-041] Spec 010: lista de gremios para Administración y foto pública
- **Contexto:** Administración edita los gremios del legajo, pero `GET /rubros` le da 403, porque el catálogo es solo de la Arquitecta. Además, la foto pública de la credencial daba 500 si el archivo no estaba en el almacenamiento.
- **Elegí:**
  - un endpoint de solo lectura `GET /legajos/gremios` (id y nombre de los rubros activos) para Administración y la Arquitecta, sin abrir el permiso del catálogo;
  - un archivo ausente en el almacenamiento responde 404.
- **Impacto si cambio de opinión:** bajo.

### [N-042] Spec 011: plan aprobado por delegación (H1–H17)
- **Elegí:** el plan de `specs/011-caja-chica/plan.md` §8. Las decisiones más discutibles:
  - H3: Administración cambia al responsable.
  - H6: el reintegro devuelve la suma exacta de los gastos, sin parciales.
  - H10: la Arquitecta aprueba sus propios gastos cuando es la responsable.
  - H13: Finalizada y En garantía no admiten cargas nuevas.
- **Sin resolver:** qué pasa con el saldo positivo al cerrar la obra. Queda visible en la rendición.
- **Impacto si cambio de opinión:** bajo a medio. **Urgencia:** baja.

### [N-043] Carga de gastos con lectura más control de responsable
- **Elegí:** cargar gastos pide `caja-chica/LEER` y el servicio exige que quien carga sea el responsable del fondo. No hace falta migración de permisos, porque la matriz no da EDITAR a la Arquitecta ni al Diseñador. Es el mismo patrón que `diseno` (008). **Impacto:** bajo.

### [N-044] Saldo calculado
- **Elegí:** el saldo no se guarda, se calcula. La advertencia de saldo negativo queda en el gasto (`saldo_tras_carga`). **Impacto:** bajo.

### [N-045] Avisos de caja chica
- **Elegí:** email al responsable por gasto rechazado y por reintegro registrado. Cargar y aprobar no mandan email: se ven en los pendientes. **Impacto:** bajo.

### [N-046] Archivos de caja chica
- **Elegí:** carpeta `caja-chica-<obraId>`, fuera de la del cliente. Administración ve los recibos. **Impacto:** bajo.

### [N-047] CSV de la rendición
- **Elegí:** formato argentino (`;`, coma decimal, BOM), con fórmulas neutralizadas y una fila por movimiento con el saldo acumulado. **Impacto:** bajo.

### [N-048] Búsqueda de clientes: teléfono solo si lo escrito parece un teléfono
- **Contexto:** la búsqueda de la 002 extraía los dígitos de cualquier texto y los buscaba en el teléfono, así que "Calle 1234" traía clientes con 1234 en el teléfono. Era también la causa de los fallos intermitentes de `clientes-ficha`.
- **Elegí:** buscar por teléfono solo cuando el texto tiene únicamente dígitos, espacios, `+`, `-` y paréntesis. Lleva su test de regresión.
- **Impacto:** bajo.

### [N-049] Spec 012: plan aprobado por delegación (H1–H16)
- **Elegí:** el plan de `specs/012-gastos-del-cliente/plan.md` §8. Las decisiones más discutibles:
  - H1: la cuenta se configura antes de cualquier gasto o compra que paga el cliente.
  - H4 y H5: pagos de cualquier monto, imputados del gasto más viejo al más nuevo; en fondo anticipado, el gasto cubierto queda Pagado al instante.
  - H8: Administración devuelve el saldo a favor.
  - H16: un pago validado después de la cancelación no rehace la liquidación.
- **Sin resolver:** la corrección de un gasto mal cargado y la anulación de recibos de la cuenta.
- **Impacto si cambio de opinión:** medio. **Urgencia:** baja.

### [N-050] Pago y depósito como cobro propio de la cuenta
- **Elegí:** tabla de movimientos propia de la 012. Usa el circuito y los permisos de comprobantes y recibos de la 004, con recibo de la serie `REC` compartida. No crea cuotas ni toca los pagos de la 004. Incluye el pago manual en efectivo.
- **Impacto:** medio. Los reportes de la 020 encontrarán los cobros al cliente en dos tablas.

### [N-051] Saldo de la cuenta calculado
- **Elegí:** el saldo no se guarda, se calcula; positivo es a favor del cliente. La imputación es monótona: un gasto Pagado no vuelve atrás. **Impacto:** bajo.

### [N-052] Aprobación de compras del cliente dentro de la transacción
- **Elegí:** `APROBACION_COMPRA_CLIENTE` pasa a ser transaccional (`cargarCompra(tx, …)`, dentro de la compra de la 009), y la compra suma `solicitudId`. El evento de compra del cliente queda como constancia.
- **Impacto:** bajo. Obliga a reescribir el e2e de materiales que espiaba el puerto nulo.

### [N-053] Puerto `CUENTA_CLIENTE` en obras
- **Elegí:** el saldo de la cuenta entra en la liquidación de la cancelación, por moneda. `liquidada` queda listo para la 019. **Impacto:** bajo.

### [N-054] Parámetros de la 012
- **Elegí:** variables de entorno hasta la 020 ($ 100.000, USD 100, 20 %). El ajuste por obra es un umbral y un mínimo absolutos. El aviso de reposición sale una vez por cruce. **Impacto:** bajo.

### [N-055] Quién hace qué en gastos del cliente
- **Elegí:** solo la Arquitecta configura, solicita y carga. Administración valida, registra pagos manuales y devoluciones, aunque la matriz le dé EDITAR. No hace falta migración de permisos. **Impacto:** bajo.

### [N-056] Lección: `openapi:exportar` tira abajo el servidor de desarrollo en modo watch
- **Contexto:** `npm run openapi:exportar` corre `nest build` sobre `dist/`, la misma carpeta que usa `npm run start:dev`. El watch se cae con "Cannot find module dist/main" y queda esperando cambios.
- **Hago:** después de exportar, ejecuto `touch src/main.ts` y espero a que `/api/v1/salud` responda 200. No reinicio el proceso del usuario.
- **También:** dos controladores con el mismo nombre de clase repiten el `operationId`, y la web fusiona sus tipos. Ahora lo impide `test/arquitectura/openapi-ids.spec.ts`.

### [N-057] Spec 013: plan aprobado por delegación (H1–H19)
- **Elegí:** el plan de `specs/013-terminaciones-catalogo-estudio/plan.md` §8. Las decisiones más discutibles:
  - H3: las opciones no se editan; se cancela la selección y se crea otra.
  - H4: se puede elegir después de la fecha límite.
  - H5: solo la Arquitecta reabre una elección, y solo si no hay compra ni cobro.
  - H9: el estado de compra lo marca a mano la Arquitecta, indicando la vía.
  - H18: una venta en una obra cancelada queda fuera de la liquidación.
- **Sin resolver:** H18, la anulación de recibos de venta, que la Arquitecta elija en nombre del cliente y una vista global de pendientes.
- **Impacto si cambio de opinión:** medio. **Urgencia:** baja.

### [N-058] Terminaciones y catálogo del estudio en dos módulos
- **Elegí:** `catalogo-estudio` (productos, ventas y pagos; independiente, regla 2) y `terminaciones` (selecciones, visitas y lista de compras). La dependencia va en un solo sentido, por el puerto transaccional `VENTAS_CATALOGO`.
- **Por qué otro nombre:** `src/modules/catalogo` ya es el catálogo de trabajos de la 003. **Impacto:** bajo.

### [N-059] Cobro propio de la venta del catálogo
- **Elegí:** `pagos_venta` con pago único por el total. Usa el circuito y los permisos de comprobantes y recibos, con recibo `REC` de la serie compartida, e incluye el efectivo. No toca la 004 ni la 012.
- **Impacto:** medio. Los reportes de la 020 suman una tercera tabla de cobros.

### [N-060] El cliente elige con `catalogo-estudio-ventas/APROBAR`
- **Elegí:** `parcial: { CLIENTE: ['APROBAR'] }` en la matriz, más un `UPDATE` en la migración sobre las filas editables. El contacto Solo lectura recibe 403 por el guard. **Impacto:** bajo.

### [N-061] Lista de compras de la obra como vista calculada
- **Elegí:** `GET /obras/{id}/lista-compras`, solo para la Arquitecta. Junta los pedidos de la 009, las elecciones con su estado de compra, las ventas y las compras directas. La lista de la 009 no cambia. **Impacto:** bajo.

### [N-062] La visita de compras es una entidad propia
- **Elegí:** una entidad nueva, no una cita. Va a Google Calendar por outbox, como las entregas de la 009, con recordatorio por barrido 24 h antes. La agenda web combina las dos fuentes. **Impacto:** bajo.

### [N-063] Parámetros de la 013
- **Elegí:** variables de entorno hasta la 020: `TERMINACIONES_DIAS_RECORDATORIO` (2) y `TERMINACIONES_ARCHIVO_MAX_BYTES` (10 MB). **Impacto:** bajo.

### [N-064] Precios hacia adelante en el catálogo
- **Elegí:** la opción congela el precio unitario al ofrecerla, y la venta toma el costo al momento de elegir. Editar el producto no cambia ofertas ni ventas existentes. **Impacto:** bajo.

### [N-065] Spec 014: plan aprobado por delegación (H1–H18)
- **Elegí:** el plan de `specs/014-encargos-a-terceros/plan.md` §8. Las decisiones más discutibles:
  - H1: el encargo nace al validarse el anticipo.
  - H2: el proveedor es opcional en el presupuesto y editable en el encargo.
  - H5: en un adicional, la instalación se vincula a mano.
  - H7: no hay estado cancelado.
  - H8: recibir la entrega no habilita sola la cuota "contra entrega".
- **Sin resolver:**
  - los adicionales de tipo OBRA siguen sin sumar tareas;
  - la liquidación de la 005 no cuenta las cuotas de adicionales;
  - partidas regeneradas como versión nueva después de la activación;
  - no hay vista global de pendientes;
  - el proveedor no recibe avisos.
- **Impacto si cambio de opinión:** medio. **Urgencia:** baja.

### [N-066] El encargo se materializa al validarse el anticipo
- **Elegí:** consumidores de `obra.creada` (principal) y de `cobros.adicional-validado` (adicional). Este último tópico recibe así su primer consumidor; solo actúa en presupuestos ENCARGO. N-021 H5 queda resuelto en parte: los adicionales de obra siguen sin sumar tareas.
- **Proveedor y plazo:** el proveedor va en `presupuestos.proveedor_id` (nullable, con FK). El plazo es `variables.dias_entrega` (relativo) o la nueva `variables.fecha_entrega` (fijo).
- **Impacto:** medio.

### [N-067] Proveedores y encargos en dos módulos
- **Elegí:** `proveedores` es independiente y expone el puerto `PROVEEDORES`, que usan presupuestos y encargos. Las cuotas se leen por el puerto `CUOTAS_PRESUPUESTO` de cobros. Lo fija un test de arquitectura. **Impacto:** bajo.

### [N-068] El hito de entrega sale de un puerto del cronograma
- **Elegí:** el hito de entrega y la restricción de la instalación salen del puerto `ENTREGAS_ENCARGO`. El lector toma el máximo con la 009. Los eventos recalculan y avisan como un atraso de la 009. No se usa la tabla `hitos`. **Impacto:** bajo.

### [N-069] Hitos de evento con el endpoint de la 004
- **Elegí:** se marcan con `POST /cuotas/{id}/hito-cumplido`, sin endpoint nuevo. Recibir la entrega no habilita cuotas sola. **Impacto:** bajo.

### [N-070] Administración opera la entrega y los pagos
- **Elegí:** `encargos-terceros/EDITAR` para Administración, con `parcial: { ADMINISTRACION: ['EDITAR'] }` en la matriz y un `UPDATE` sobre las filas editables. **Impacto:** bajo.

### [N-071] Pagos al proveedor y margen
- **Elegí:** los pagos son inmutables, se anulan con motivo, llevan comprobante obligatorio y moneda libre. Solo Administración los registra.
- **Margen:** el real, por moneda, es lo cobrado menos lo pagado vigente; el presupuestado es Σ (precio − costo) de las partidas aceptadas. Solo lo ve la Arquitecta y no se guarda.
- **Impacto:** bajo.

### [N-072] Plano de referencia de la partida por tus
- **Elegí:** el plano se sube por tus y guarda el `storage_key` en `partidas.plano_key`. Se comparte entre versiones. **Impacto:** bajo.

### [N-073] Parámetro de la 014
- **Elegí:** `ENCARGOS_ARCHIVO_MAX_BYTES` (25 MB) por variable de entorno hasta la 020. **Impacto:** bajo.

### [N-074] El servidor de desarrollo quedaba con código viejo después de exportar openapi
- **Qué pasó:** después de `openapi:exportar` y `touch src/main.ts`, el proceso que atendía en 3001 seguía con el `dist` anterior. La salud daba 200, pero faltaban rutas nuevas. Además, al parar la tarea en segundo plano quedaba huérfano el watcher de Nest.
- **Elegí:** además de la salud, comprobar que una ruta nueva responda 401 y no 404. Si responde 404, parar la tarea y matar su árbol de procesos (solo el propio) antes de volver a levantar `npm run start:dev`.
- **Impacto:** bajo.

### [N-076] Spec 015: plan aprobado por delegación (H1–H19)
- **Elegí:** el plan de `specs/015-incidencias/plan.md` §8. Las decisiones más discutibles:
  - H2: Administración no abre incidencias.
  - H5: el bloqueo de la tarea es inmediato al abrir.
  - H7: reabrir un bloqueo exige la tarea en curso.
  - H9: la gestión sigue con la obra cancelada.
  - H13: suspender en un paso es un enlace autenticado.
  - H18: Administración ve las fotos de sus incidencias.
- **Sin resolver:**
  - no hay estado "Descartada";
  - no hay comentarios sueltos;
  - la franja de silencio llega con la 018;
  - los reclamos en garantía son de la 019.
- **Impacto si cambio de opinión:** medio. **Urgencia:** baja.

### [N-077] Fin del bloqueo manual de tareas (regla 4)
- **Elegí:**
  - Se borran `POST /tareas/{id}/bloquear` y `/desbloquear`.
  - La incidencia bloquea y desbloquea por el puerto `BLOQUEO_TAREAS` de tareas, en su misma transacción. Reutiliza `bloqueos_tarea` (con FK a incidencias), los eventos `tareas.bloqueada` y `tareas.desbloqueada` y el barrido de horas perdidas.
  - Se borra el puerto nulo `INCIDENCIAS_TAREA`.
  - Los bloqueos manuales abiertos se convierten en incidencias En gestión por SQL en la migración (CA-4.4).
- **Impacto:** medio.

### [N-078] Permisos de la 015 sin migración
- **Elegí:** el estudio y el contratista usan `incidencias-internas`, y el cliente `reclamos-cliente`, cada uno con sus rutas y controladores. El contacto Completo suma `reclamos-cliente/EDITAR`. Administración no abre incidencias. **Impacto:** bajo.

### [N-079] Fotos de incidencias
- **Elegí:** tus `incidencia-foto` y `reclamo-foto`, con `entidadId` = obra, el id que genera el cliente y sin EXIF; se referencian en el alta o en la resolución (de 1 a 10).
- **Excepción acotada a la Constitución II:** Administración ve solo las fotos de las incidencias que tiene asignadas.
- **Impacto:** bajo.

### [N-080] Resolver y reabrir un bloqueo
- **Elegí:** resolver desbloquea solo si el bloqueo de esa incidencia sigue abierto. Reabrir un bloqueo exige la tarea En curso y la obra En curso; si no, da 409. **Impacto:** bajo.

### [N-081] Avisos de la 015, por email hasta la 018
- **Elegí:**
  - Crítica y Alta: a la Arquitecta; la Crítica lleva un enlace autenticado para suspender en un paso.
  - Asignar y reabrir: al responsable.
  - Resolver: a la Arquitecta.
  - Cerrar un reclamo del cliente: al titular.
  - Media y Baja: solo en la bandeja y en el contador.
  - Sin el aviso de "tarea bloqueada" de la 007 cuando el bloqueo viene de una incidencia.
- **Impacto:** bajo.

### [N-082] Adicional desde una incidencia
- **Elegí:** un presupuesto OBRA en BORRADOR por incidencia, idempotente, creado por el puerto `ADICIONAL_INCIDENCIA` de presupuestos. Resuelve la parte de D-026 "crear adicionales desde una incidencia". **Impacto:** bajo.

### [N-083] Parámetros de la 015
- **Elegí:** `INCIDENCIAS_FOTO_MAX_BYTES` por variable de entorno hasta la 020, y 10 fotos por evento en el código. **Impacto:** bajo.
