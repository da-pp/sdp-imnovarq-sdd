# Matriz de permisos y visibilidad

Perfiles: **Arq** Arquitecta · **Dis** Diseñador · **Cli** Cliente · **Adm** Administración · **Cont** Contratista · **Sis** Administrador del sistema.

Leyenda: **E** crea/edita · **A** aprueba/decide · **L** solo lectura · **P** parcial (ver nota) · — no ve.

Alcance: el Diseñador y el Contratista solo ven obras asignadas; el Cliente solo las suyas (y las de sus contactos adicionales según permiso). Todos los filtros se aplican en el backend (Constitución II).

## 1. Recursos

| Recurso | Arq | Dis | Cli | Adm | Cont | Sis | Notas |
|---|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Cuentas de usuario | L | — | — | L | — | E | Sis da altas, bajas, bloqueos, reseteo de 2FA y pide el modo soporte. Editar es exclusivo de Sis: restricción no editable. El cliente crea su propia cuenta |
| Contactos adicionales del cliente | E | — | L | L | — | — | Los agrega solo Arq |
| Legajos (contratistas, diseñadores) | P | P | — | E | P | — | Cont edita teléfono, nombre de fantasía y CBU (CBU queda pendiente de Adm). Arq lee sin DNI, CUIT, CBU ni fecha de nacimiento; esos datos y los archivos de los documentos solo los ven Adm y el titular (spec 010). Dis lee el suyo |
| Calificación interna de contratistas | E | — | — | — | — | — | |
| Credencial QR | L | — | — | E | P | — | Cont ve la suya y las de sus ayudantes. Arq lee estado y habilitación, sin DNI (spec 010) |
| Clientes, citas, relevamiento | E | — | P | P | — | — | Cli ve sus propios datos. Adm solo lee la ficha (datos de contacto y fiscales), no citas ni relevamientos |
| Catálogo de trabajos y plantillas | E | — | — | — | — | — | |
| Presupuesto (con costos y margen) | E | — | — | — | — | — | |
| Presupuesto (versión cliente) | E | — | A | L | — | P | Cli acepta o pide cambios. Sis ve solo el **total** de obras iniciadas |
| Presupuesto (sin precios) | L | — | — | — | P | — | Cont: solo los ítems de su rubro o tareas |
| Plan de cuotas | E | — | L | L | — | — | Editable con obra en curso, notificando |
| Comprobantes y recibos del cliente | L | — | E | A | — | — | Cli sube; Adm valida o rechaza y emite recibo |
| Obra y ficha técnica | E | L | P | L | P | — | Cli ve avance y fechas; Cont ve dirección y horarios de su tarea |
| Checklist de datos del cliente | E | L | E | — | — | — | |
| Cronograma (Gantt completo) | E | — | — | — | — | — | |
| Cronograma (etapas e hitos) | E | L | L | P | P | — | Adm ve hitos de cobro; Cont ve agenda de sus tareas; Dis ve etapas y fecha estimada de sus obras, sin hitos (spec 006) |
| Tareas | E | — | — | L | P | — | Cont: solo las suyas enviadas, sin precios del presupuesto; EDITAR parcial para aceptar, rechazar e iniciar (spec 007); el bloqueo es por incidencia (spec 015). Adm: solo aprobadas o pagadas, sin fotos ni calificación. Cli nunca ve tareas internas |
| Evidencias (fotos de tareas) | A | P | P | — | P | — | Cont sube y entrega las de sus tareas (EDITAR parcial). Galería de la obra: Cli, sus contactos y Dis ven lo mismo, solo las publicadas, sin tarea, montos ni ubicación; del contratista, nombre, apellido y foto. Ubicación y calificación interna: solo Arq. Adm no ve fotos (spec 007) |
| Diseño (versiones, marcadores) | A | E | A | — | — | — | Arq libera o devuelve la v1, deja marcadores internos (el cliente no los ve), excluye y reabre ambientes. Dis crea, sube y publica. Cli (y contacto Completo) marca, aprueba o devuelve correcciones y aprueba el ambiente; el contacto Solo lectura solo mira. Cli nunca ve borradores, la v1 sin liberar ni marcadores internos (spec 008) |
| Pedidos de material | A | — | — | L | E | — | Arq aprueba y compra |
| Entregas | E | — | P | L | P | — | Cli registra sus compras directas y recibe; Cont recibe las de sus tareas (009) |
| Pagos a contratistas y anticipos | L | — | — | E | P | — | Cont ve los suyos. "A pagar" (tareas aprobadas sin pagar): Adm y Arq (spec 007) |
| Caja chica | A | P | — | E | — | — | Sin recibo no se reintegra. El responsable del fondo (Arq, Adm o Dis) carga gastos; Dis solo ve el fondo del que es responsable (spec 011). El responsable carga con lectura del recurso y el sistema verifica que sea el responsable (N-043). Adm ve los recibos para reintegrar; no son fotos de obra (N-046) |
| Gastos del cliente (cuenta corriente / fondo) | E | — | A | E | — | — | Cli acepta gastos sin ticket y aprueba los que superan el umbral. Arq configura, solicita y carga. Pagar y validar usan el recurso Comprobantes y recibos del cliente (circuito de la 004, N-050). Adm valida, registra efectivo y devuelve saldos a favor (N-055); ve los tickets, que no son fotos de obra |
| Catálogo del estudio y ventas | E | P | P | L | — | — | Cli ve precio de venta, nunca costo ni margen, y solo los productos que se le ofrecen. Cli (y contacto Completo) elige y comenta (APROBAR, N-060); pagar usa Comprobantes y recibos del cliente (N-059). Dis ve las selecciones de sus obras y la opción elegida, sin precios, comentarios ni visitas (spec 013). Adm ve ventas con costo y margen y valida sus pagos; no ve selecciones ni productos (H15) |
| Encargos a terceros | E | P | A | P | P | — | Dis: planos y especificaciones sin montos. Cont: planos del encargo que instala. Adm registra pagos al proveedor y opera la entrega (EDITAR parcial, N-070); marca hitos de evento con Comprobantes y recibos del cliente (004); ve proveedor, precio, cobrado y pagado, sin costo presupuestado ni margen. Cli no ve proveedor ni pagos al proveedor ni sus comprobantes (spec 014) |
| Proveedores (encargos) | E | — | — | E | — | — | Lista reutilizable del estudio (spec 014) |
| Adicionales | E | — | A | L | — | — | Cli puede solicitarlos |
| Incidencias internas | E | — | P | P | P | — | Arq abre de cualquier tipo, asigna, cierra, reabre, ajusta la criticidad, decide la visibilidad y genera el adicional. Cont abre sobre su tarea (bloqueo, problema técnico, seguridad) y ve y resuelve las que abrió o tiene asignadas. Adm no abre: ve y resuelve las asignadas, con sus fotos (N-079). Cli no accede a este recurso (restricción dura): su P es solo por Reclamos del cliente, con la vista reducida (spec 015) |
| Reclamos del cliente | A | — | E | P | P | — | Cli (y el contacto Completo) abre reclamos durante la obra (criticidad Media) y ve los de su lado y las incidencias visibles, solo con tipo, descripción, fotos, estado, fechas y los comentarios que la Arq marcó visibles. El contacto Solo lectura solo mira. Adm y Cont gestionan los reclamos asignados por Incidencias internas, no por este recurso (spec 015) |
| Acta de entrega y garantía | E | — | A | L | P | — | Cli da conformidad y califica. Cont ve reclamos asignados |
| Reportes (contador, ingresos/egresos) | L | — | — | E | — | — | |
| Dashboard global | L | — | — | — | — | — | |
| Auditoría | L | — | — | — | — | E | Arq ve el detalle de cambios de permisos |
| Configuración (parámetros, roles, plantillas, marca, integraciones) | L | — | — | — | — | E | Cambios de roles notifican a Arq de inmediato |

**Feriados del cronograma (spec 006):** no son un recurso propio. Los edita quien tiene `configuracion` en E (Sis, en Sistema → Feriados) y los lee todo el personal; cada cambio recalcula las obras activas.

## 2. Documentos por carpeta (MVP §11.2, validada 04/12/2026)

| Carpeta | Arq | Dis | Cli | Adm | Cont |
|---|:-:|:-:|:-:|:-:|:-:|
| Presupuestos | ✔ | — | versión cliente | ✔ | sin precios, su rubro |
| Términos y aceptaciones | ✔ | — | ✔ | ✔ | — |
| Ficha técnica | ✔ | ✔ | — | ✔ | ✔ |
| Planos | ✔ | todos | aprobados | — | adjuntos a su tarea |
| Renders / Diseño | ✔ | ✔ | publicadas | — | — |
| Fotos de obra | todas | aprobadas | aprobadas | solo las de incidencias asignadas (spec 015) | las propias |
| Comprobantes y recibos | ✔ | — | los suyos | ✔ | — |
| Pagos a contratistas | ✔ | — | — | ✔ | los suyos |
| Permisos | ✔ | — | ✔ | ✔ | — |
| Gastos del cliente | ✔ | — | ✔ | ✔ | — |
| Encargos a terceros | ✔ | planos y specs, sin montos | ✔ | ✔ | planos del encargo que instala |
| Entrega y garantía | ✔ | — | ✔ | ✔ | reclamos asignados |
| Chat | según el grupo | | | | |

Sis no ve ninguna carpeta (solo modo soporte auditado). Arq puede compartir un archivo puntual con otro perfil, con trazabilidad.

## 3. Chat (MVP §10)

| Desde ↓ / Hacia → | Arq | Dis | Cli | Adm | Cont |
|---|:-:|:-:|:-:|:-:|:-:|
| Arq | — | ✔ | ✔ | ✔ | ✔ |
| Dis | ✔ | — | mientras el diseño esté abierto | — | — |
| Cli | ✔ | mientras el diseño esté abierto | — | ✔ | **nunca** |
| Adm | ✔ | — | ✔ | — | ✔ |
| Cont | ✔ | — | **nunca** | ✔ | de su obra |

- Grupos: solo Arq los crea, por obra. Un grupo con cliente no puede tener contratistas, y viceversa.
- Al cerrarse el diseño, el diseñador pasa a solo lectura con el cliente y sale de los grupos con cliente.
- Sis no ve chats.

## 4. Seguridad
- 2FA obligatorio: Arq, Adm, Sis. Opcional: el resto.
- Las notificaciones obligatorias (pagos, incidencias críticas, tareas asignadas, cambios de permisos) no se pueden desactivar.

## Dudas resueltas (2026-12-07)
1. El Diseñador ve la ficha técnica **completa** de sus obras.
2. Administración **no** ve el diseño, tampoco al cierre.
3. Los contactos adicionales del cliente **no** usan el chat.
