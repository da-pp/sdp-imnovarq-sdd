# Plan técnico — Modelo de datos (vista general)

**Estado:** borrador. El detalle de campos de cada entidad está en la sección "Datos" de su spec; acá se ven las relaciones centrales y las convenciones.

## Convenciones
- Tablas en `snake_case` plural; PK `id uuid` (v7), `created_at`, `updated_at`, `created_by`.
- Montos: `numeric(14,2)` + `moneda` (`ARS`/`USD`).
- Estados como `enum` de Postgres alineados con `.sdd/base/estados.md`; cada entidad con estado tiene su tabla `*_historial` (de, a, motivo, usuario, fecha).
- Borrado lógico (`deleted_at`) solo donde la spec lo permite; nunca en mensajes, versiones, recibos ni auditoría.

## Núcleo comercial y de obra
```mermaid
erDiagram
  USUARIO ||--o| CLIENTE : "cuenta de"
  CLIENTE ||--o{ CONTACTO_ADICIONAL : tiene
  CLIENTE ||--o{ CITA : agenda
  CLIENTE ||--o{ RELEVAMIENTO : tiene
  CLIENTE ||--o{ PRESUPUESTO : recibe
  PRESUPUESTO ||--o{ PRESUPUESTO : "versión anterior"
  PRESUPUESTO ||--o{ AMBIENTE_PRESUPUESTO : contiene
  AMBIENTE_PRESUPUESTO ||--o{ ITEM_PRESUPUESTO : contiene
  ITEM_CATALOGO ||--o{ ITEM_PRESUPUESTO : origina
  RUBRO ||--o{ ITEM_CATALOGO : agrupa
  PRESUPUESTO ||--o{ PARTIDA : "contiene (encargo)"
  PRESUPUESTO ||--o{ CUOTA : planifica
  PRESUPUESTO ||--o| ACEPTACION : registra
  CUOTA ||--o{ COMPROBANTE : recibe
  CUOTA ||--o{ PAGO : salda
  PAGO ||--|| RECIBO : emite
  PRESUPUESTO ||--o| OBRA : "seña validada crea"
  OBRA ||--o{ PRESUPUESTO : "adicionales y encargos"
  OBRA ||--|| FICHA_TECNICA : tiene
  OBRA ||--o{ ITEM_CHECKLIST : tiene
  OBRA ||--o{ TAREA : tiene
  OBRA ||--o{ ETAPA : agrupa
  OBRA ||--o{ LINEA_BASE : congela
  TAREA ||--o{ ITEM_PRESUPUESTO : "alcance"
  TAREA ||--o{ DEPENDENCIA : precede
  TAREA }o--|| USUARIO : "contratista"
  TAREA ||--o{ EVIDENCIA : entrega
  TAREA ||--o{ PEDIDO_MATERIAL : requiere
  PEDIDO_MATERIAL }o--o| COMPRA : agrupa
  COMPRA ||--o| ENTREGA : genera
  TAREA ||--o{ PAGO_CONTRATISTA : "se paga en"
```

## Personas y legajos
```mermaid
erDiagram
  USUARIO ||--o| LEGAJO : tiene
  LEGAJO ||--o{ DOCUMENTO_LEGAJO : documenta
  LEGAJO ||--o{ AYUDANTE : emplea
  AYUDANTE ||--o{ DOCUMENTO_LEGAJO : documenta
  LEGAJO ||--o{ CREDENCIAL : emite
  AYUDANTE ||--o| CREDENCIAL : emite
  LEGAJO ||--o{ CAMBIO_CBU : solicita
  LEGAJO ||--o{ ANTICIPO : recibe
```

## Colaboración y soporte
```mermaid
erDiagram
  OBRA ||--o{ VERSION_DISENO : tiene
  VERSION_DISENO ||--o{ MARCADOR : recibe
  MARCADOR ||--o{ MENSAJE_MARCADOR : hilo
  OBRA ||--o{ INCIDENCIA : registra
  INCIDENCIA ||--o{ EVENTO_INCIDENCIA : historial
  OBRA ||--o{ CONVERSACION : tiene
  CONVERSACION ||--o{ MENSAJE : contiene
  OBRA ||--o{ CARPETA : organiza
  CARPETA ||--o{ DOCUMENTO : contiene
  DOCUMENTO ||--o{ VERSION_DOCUMENTO : versiona
  OBRA ||--o| CUENTA_CLIENTE : "gastos del cliente"
  CUENTA_CLIENTE ||--o{ GASTO_CLIENTE : registra
  OBRA ||--o{ FONDO_CAJA_CHICA : asigna
  OBRA ||--o{ SELECCION : ofrece
  SELECCION ||--o{ OPCION_SELECCION : contiene
  OBRA ||--o| ACTA_ENTREGA : cierra
```

## Transversales
`permiso`, `registro_auditoria` (append-only), `notificacion`, `pendiente`, `preferencia_notificacion`, `suscripcion_push`, `parametro`, `plantilla_documento`, `secuencia_numeracion`, `feriado`, `solicitud_soporte`.

## Pendiente
Generar el `schema.prisma` inicial a partir de las specs 001 a 005 cuando arranquemos las tareas.
