# Glosario

| Término | Definición |
|---|---|
| **Estudio** | Studio Innovarq, dueño del sistema. |
| **Arquitecta** | Usuaria única que dirige el estudio. Ve todo y aprueba las decisiones clave. |
| **Diseñador** | Publica renders, planos y modelos versionados de las obras que tiene asignadas. |
| **Cliente** | Persona o empresa que contrata una obra. Crea su cuenta al aceptar un presupuesto. |
| **Contacto adicional** | Otra persona con acceso a la obra del cliente (pareja, socio, administrador del edificio). Permiso solo lectura o completo (completo = puede aprobar y pagar). Lo agrega solo la arquitecta. |
| **Administración** | Perfil operativo: cobros, pagos, legajos, caja chica. |
| **Contratista** | Trabajador o empresa de un gremio que ejecuta tareas. |
| **Ayudante** | Persona del equipo de un contratista. Tiene legajo y credencial QR, pero **no es usuario** (sin login). |
| **Administrador del sistema** | Perfil técnico: cuentas, configuración, plantillas, auditoría. No ve datos del negocio. |
| **Cita** | Reunión agendada con un cliente potencial. |
| **Relevamiento** | Visita con fotos y medidas previa al presupuesto. |
| **Catálogo de trabajos** | Ítems con unidad, costo y precio de mano de obra y materiales, y rendimiento. Admite aumentos masivos por rubro. |
| **Catálogo del estudio** | Productos que el estudio compra y revende con margen (terminaciones). Distinto del catálogo de trabajos. |
| **Plantilla de presupuesto** | Presupuesto modelo por tipo (baño, cocina, oficina…), con sus cláusulas. |
| **Presupuesto de obra** | Estructura Ambiente → Rubro → Ítem, con cantidades. |
| **Presupuesto de encargo** | Partidas numeradas con precio global, viñetas, Incluye / No incluye y plano de referencia. |
| **Partida** | Unidad aceptable por separado en un presupuesto de encargo. |
| **Versión de presupuesto** | Cada cambio pedido por el cliente genera una nueva versión; las anteriores quedan en el historial. |
| **Vigencia** | Días que un presupuesto enviado puede aceptarse (7 por defecto). Vencido, se regenera con precios actuales. |
| **Imprevistos** | Porcentaje configurable, visible para el cliente. Lo no usado se descuenta del saldo final. |
| **Margen** | Precio menos costo. Solo lo ve la arquitecta. |
| **Cláusula** | Texto reutilizable con variables (`{N}`, `{plan}`) que se agrega a un presupuesto. |
| **Plan de cuotas** | Cuotas con fecha y monto, o atadas a un hito. La cuota 1 es la seña. |
| **Seña** | Cuota 1. Su validación por Administración dispara la creación de la obra. |
| **Hito** | Evento (del cronograma o manual, como "fin de fabricación") que habilita el cobro de una cuota. |
| **Comprobante (de transferencia)** | Archivo que sube el cliente para probar un pago. |
| **Recibo** | PDF interno, no fiscal, numerado, que emite el estudio por cada cobro. |
| **Obra** | Proyecto contratado. Nace en `Pendiente de inicio` al validarse la seña. |
| **Ficha técnica** | Datos de la obra: dirección, horarios permitidos, reglamento del edificio, fotos del relevamiento. |
| **Reglamento del edificio** | Horarios de ruido, de carga y descarga y uso del ascensor. Recorta turnos y franjas de entrega. |
| **Checklist de datos del cliente** | Electrodomésticos y datos con medidas y fecha límite. Sin ellos no se libera la v1 del diseño del ambiente. |
| **Tarea** | Unidad de trabajo asignada a un contratista, generada desde el presupuesto. |
| **Rendimiento** | Cantidad que se ejecuta por jornada (por ejemplo, 12 m²/jornada). Duración = cantidad / rendimiento. |
| **Jornada** | 8 horas. |
| **Turno** | Lunes a viernes: mañana 08:00–12:00 o tarde 14:00–18:00; una tarea ocupa un turno o el día completo. Sábados: un único turno de 08:00 a 13:00. |
| **Línea base** | Cronograma congelado al iniciar la obra. Se rehace ante adicional o suspensión, con motivo. |
| **Ruta crítica** | Tareas que, si se atrasan, atrasan la fecha de fin. |
| **Etapa** | Agrupación de rubros que ve el cliente (Demolición, Instalaciones, Terminaciones…). |
| **Evidencia** | Fotos y comentario que sube el contratista al terminar una tarea. |
| **Versión de diseño** | v1, v2, v3… de renders, planos o modelos. La v1 la libera la arquitecta. |
| **Marcador** | Comentario anclado a un punto de una imagen de diseño. |
| **Diseño cerrado** | Estado tras la aprobación del cliente. Cambios posteriores solo vía adicional. |
| **Adicional** | Presupuesto vinculado a una obra en curso (cambios, problemas técnicos, encargos). |
| **Encargo a terceros** | Muebles, mesada, mampara, ventanas: adicional con proveedor, moneda (ARS/USD) y plan propio. |
| **Pedido de material** | Solicitud de un contratista para su tarea; la arquitecta lo aprueba y compra. |
| **Entrega** | Llegada de una compra a la obra, con fecha, franja, quién recibe y foto. |
| **Caja chica** | Fondo asignado a la obra para gastos menores. Sin recibo no se reintegra. |
| **Gastos del cliente** | Compras fuera del presupuesto que paga el cliente: cuenta corriente o fondo anticipado. |
| **Anticipo (a contratista)** | Pago adelantado que se descuenta de pagos futuros. |
| **Incidencia** | Problema registrado con foto, tipo y criticidad. |
| **Reclamo** | Incidencia abierta por el cliente, durante la obra o en garantía. |
| **Acta de entrega** | PDF de cierre que firma la arquitecta y conforma el cliente. |
| **Resumen final de cuenta** | PDF con presupuesto, adicionales, encargos, cuenta corriente, cobrado y saldo. |
| **Garantía** | Período en meses (configurable por obra) tras la finalización, para reclamos. |
| **Credencial QR** | Credencial digital de contratista o ayudante; al escanearla indica si está habilitado hoy en esa obra. |
| **Legajo** | Datos y documentación de contratistas y diseñadores, con vencimientos. |
| **Panel de pendientes** | Árbol por obra con lo que espera una acción del usuario. Es el inicio de cada perfil. |
| **Grupo de chat** | Conversación por obra creada por la arquitecta. Nunca mezcla cliente y contratistas. |
| **Horario de atención** | Lunes a viernes hasta las 19 h. Fuera de él no se envían emails (salvo críticos). |
| **Modo soporte** | Acceso puntual del Administrador del sistema a datos de un usuario, con consentimiento y auditado. |
