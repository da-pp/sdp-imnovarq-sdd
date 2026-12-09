# Spec 003: Catálogo y presupuestos

- **Estado:** Aprobado
- **Fecha:** 2026-12-07
- **Rama sugerida:** `003-catalogo-presupuestos`

## 1. Resumen
Que la arquitecta arme presupuestos rápido, reutilizando catálogo, plantillas y cláusulas, controlando su margen, y que el cliente los reciba por link, los acepte (todo o por partida) o pida cambios, con trazabilidad de cada versión.

## 2. Contexto y motivación
- **Fuentes:** MVP §2 (etapa 1), §3.1 Presupuesto, §4 (reglas 5, 9, 10), §14, §16, §18.4, §19.1; decisiones D-004 (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

- **Presupuesto de obra:** Ambiente → Rubro → Ítem, con cantidades y precios unitarios internos.
- **Presupuesto de encargo:** partidas numeradas con precio global (muebles, mesada, mampara, ventanas).
- **Adicional:** un presupuesto (de obra o de encargo) vinculado a una obra existente. Mismo ciclo de vida; al aceptarse no crea una obra nueva sino que suma a la existente.

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Todo: catálogo, plantillas, cláusulas, presupuestos con costos y margen, envío, seguimiento |
| Cliente | Su versión (sin precios unitarios en obra, sin costos ni márgenes); acepta, pide cambios, descarga PDF |
| Contacto adicional | Igual que el cliente; acepta solo con permiso `Completo` |
| Administración | Versión cliente en lectura, plan de cuotas |
| Contratista | Ítems de su rubro o tareas, sin precios (vía Documentos) |
| Diseñador | — (nunca ve el presupuesto) |
| Sis | Solo el total de obras iniciadas |

## 4. Historias de usuario
- **HU-1:** Como Arquitecta, quiero mantener un catálogo de trabajos, para no presupuestar desde cero. (→ RF-1)
- **HU-2:** Como Arquitecta, quiero aplicar un aumento porcentual a uno o varios rubros, para acompañar la inflación. (→ RF-2)
- **HU-3:** Como Arquitecta, quiero guardar plantillas (baño, cocina, oficina…) con ambientes, rubros, ítems, cantidades de referencia, cláusulas y plan de cuotas tipo. (→ RF-3)
- **HU-4:** Biblioteca de cláusulas (→ RF-4)
- **HU-5:** Como Arquitecta, quiero crear un presupuesto, para un cliente. (→ RF-5)
- **HU-6:** Ítems del presupuesto de obra (→ RF-6)
- **HU-7:** Partidas del presupuesto de encargo (→ RF-7)
- **HU-8:** Renglones de cierre (→ RF-8)
- **HU-9:** Margen (solo Arquitecta) (→ RF-9)
- **HU-10:** Plan de cuotas (→ RF-10)
- **HU-11:** Duplicar y comparar versiones (→ RF-11)
- **HU-12:** Como Arquitecta, quiero enviar el presupuesto por link, para que el cliente lo vea y responda sin cuenta. (→ RF-12)
- **HU-13:** Seguimiento del envío (→ RF-13)
- **HU-14:** Como Cliente, quiero abrir el link y entender qué incluye y cuánto pago. (→ RF-14)
- **HU-15:** Aceptar el presupuesto (→ RF-15)
- **HU-16:** Pedir cambios (→ RF-16)
- **HU-17:** Vencimiento y regeneración (→ RF-17)
- **HU-18:** Anular (→ RF-18)
- **HU-19:** Aceptar partidas pendientes después (→ RF-19)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. "Pedir cambios" genera nueva versión y reinicia la vigencia; las anteriores quedan en el historial (regla 5).
2. El cliente nunca ve costos, márgenes ni precios unitarios en presupuestos de obra (regla 9, §14.5).
3. La aceptación registra fecha, hora, IP y User-Agent (regla 10).
4. Aumentos del catálogo no tocan presupuestos enviados o aceptados (§14.4).
5. Presupuesto de obra en ARS a precio fijo; encargos en ARS o USD (§15.7).
6. Sin IVA discriminado mientras el parámetro esté apagado (D-004).
7. La suma del plan de cuotas debe igualar el total.
8. Aceptar no crea la obra: la crea la validación de la seña (Constitución I, spec 004).

<!-- Grupo A: Catálogo de trabajos -->

### RF-1: Gestionar el catálogo

Como Arquitecta, quiero mantener un catálogo de trabajos, para no presupuestar desde cero.

**Criterios de aceptación**
- **CA-1.1** Cada ítem del catálogo tiene: rubro (obligatorio), descripción (obligatoria, máx. 300), unidad (m², ml, un, h, gl, kg, m³…), costo y precio de mano de obra, costo y precio de materiales, rendimiento (cantidad por jornada de 8 h, opcional pero necesario para el cronograma) y estado (`Activo` / `Inactivo`).
- **CA-1.2** Los rubros se administran desde el catálogo (Electricidad, Pintura, Albañilería, Plomería, Demolición…) y cada rubro tiene una **etapa por defecto** para el cliente (spec 006).
- **CA-1.3** Veo el margen de cada ítem (en $ y %) calculado en vivo.
- **CA-1.4** Un ítem usado en presupuestos no se borra: se inactiva y deja de ofrecerse.

### RF-2: Aumento masivo por rubro

Como Arquitecta, quiero aplicar un aumento porcentual a uno o varios rubros, para acompañar la inflación.

**Criterios de aceptación**
- **CA-2.1** Elijo rubros, porcentaje y a qué aplica (costo y/o precio, mano de obra y/o materiales).
- **CA-2.2** Antes de confirmar veo una vista previa con la cantidad de ítems afectados y ejemplos antes → después.
- **CA-2.3** Al confirmar se actualizan los ítems y queda un registro del aumento (fecha, rubros, %).
- **CA-2.4** El aumento **no** modifica presupuestos enviados ni aceptados; solo afecta borradores nuevos y presupuestos regenerados (MVP §14.4). Al aplicarlo, se me muestran los borradores afectados y elijo cuáles actualizar a los precios nuevos.

### RF-3: Plantillas por tipo

Como Arquitecta, quiero guardar plantillas (baño, cocina, oficina…) con ambientes, rubros, ítems, cantidades de referencia, cláusulas y plan de cuotas tipo.

**Criterios de aceptación**
- **CA-3.1** Puedo crear una plantilla desde cero o "guardar como plantilla" un presupuesto existente.
- **CA-3.2** Al usar una plantilla, los precios se toman del catálogo vigente, no de cuando se guardó.

### RF-4: Biblioteca de cláusulas

**Criterios de aceptación**
- **CA-4.1** Cada cláusula tiene título, texto con variables (`{N}`, `{plan}`, `{dias_entrega}`, `{meses_garantia}`) y orden por defecto.
- **CA-4.2** Se cargan las 9 cláusulas iniciales del MVP §16.4.
- **CA-4.3** Cada plantilla trae sus cláusulas; en cada presupuesto puedo agregar, quitar, reordenar y editar el texto sin modificar la biblioteca.

<!-- Grupo B: Armado del presupuesto -->

### RF-5: Crear un presupuesto

Como Arquitecta, quiero crear un presupuesto, para un cliente.

**Criterios de aceptación**
- **CA-5.1** Elijo cliente (o lo creo, spec 002), tipo (`Obra` o `Encargo`), objeto ("Reforma integral baño y cocina"), dirección de la obra y punto de partida: en blanco, plantilla, duplicar un presupuesto anterior o desde un relevamiento.
- **CA-5.2** Si es un **adicional**, lo creo desde la obra (o desde una incidencia de tipo problema técnico, spec 015, o un pedido de adicional del cliente) y queda vinculado. (La creación desde incidencia o pedido y la validación de la obra llegan con las specs 004 y 005, D-026.)
- **CA-5.3** El presupuesto nace en `Borrador`, versión 1, con la vigencia por defecto (parámetro, 7 días; fijo en el código hasta la spec 020, D-026).
- **CA-5.4** Cada presupuesto recibe un número correlativo por año con la versión al final (por ejemplo, `PRE-2026-0001 v2`); las nuevas versiones conservan el número y suben la versión. Formato configurable (spec 020).

### RF-6: Ítems del presupuesto de obra

**Criterios de aceptación**
- **CA-6.1** Agrego ambientes y, en cada uno, ítems desde el catálogo (buscador por descripción o rubro); el ítem se copia con sus valores actuales y puedo ajustar cantidad, costos, precios, descripción y rendimiento solo para este presupuesto.
- **CA-6.2** Puedo agregar un ítem libre (no catalogado) con los mismos campos y la opción de guardarlo en el catálogo.
- **CA-6.3** Por ítem marco "materiales a cargo del cliente": su costo y precio de materiales quedan en cero y el ítem muestra la leyenda.
- **CA-6.4** Veo subtotales por ambiente y por rubro, y puedo reordenar con arrastrar y soltar.
- **CA-6.5** El total se recalcula en vivo.

### RF-7: Partidas del presupuesto de encargo

**Criterios de aceptación**
- **CA-7.1** Cada partida tiene número, título, viñetas de especificación, bloque Incluye / No incluye, plano de referencia adjunto (llega con la spec 014, D-026), costo, precio global y moneda del presupuesto (ARS o USD).
- **CA-7.2** La instalación puede cargarse como partida separada.
- **CA-7.3** Si el encargo es de un tercero, cargo el proveedor (spec 014; diferido, D-026).

### RF-8: Renglones de cierre

**Criterios de aceptación**
- **CA-8.1** Subtotal = suma de ítems o partidas aceptables.
- **CA-8.2** Imprevistos: % configurable por presupuesto (opcional en encargos), visible para el cliente.
- **CA-8.3** IVA: **no se discrimina** en el MVP (D-004). Se guarda la condición de IVA del cliente; el renglón IVA aparece solo si el parámetro "discriminar IVA" está activo.
- **CA-8.4** No hay renglón de honorarios.
- **CA-8.5** Total = subtotal + imprevistos (+ IVA si el parámetro está activo).

### RF-9: Margen (solo Arquitecta)

**Criterios de aceptación**
- **CA-9.1** Veo costo total, precio total, margen en $ y % del presupuesto, por ambiente y por rubro.
- **CA-9.2** El margen no aparece en ninguna vista, PDF, exportación ni respuesta de la API para otro perfil (Constitución II).

### RF-10: Plan de cuotas

**Criterios de aceptación**
- **CA-10.1** Defino cuotas con monto (o % del total) y disparador: fecha fija, hito del cronograma, hito de evento ("fin de fabricación", "contra entrega") o plazo relativo ("25 días desde el anticipo").
- **CA-10.2** La cuota 1 es siempre la **seña**, con disparador "al aceptar".
- **CA-10.3** La suma de las cuotas debe ser igual al total; si no, no puedo enviar el presupuesto.
- **CA-10.4** Si el cliente acepta solo algunas partidas, el plan se recalcula proporcionalmente y me lo muestra para confirmar o ajustar; el cobro de la seña se habilita recién cuando lo confirmo.

### RF-11: Duplicar y comparar versiones

**Criterios de aceptación**
- **CA-11.1** Puedo duplicar cualquier presupuesto (para otro cliente o como base).
- **CA-11.2** Puedo comparar dos versiones del mismo presupuesto: ítems agregados, quitados y modificados, y diferencia de total.

<!-- Grupo C: Envío y respuesta del cliente -->

### RF-12: Generar PDF y enviar el link

Como Arquitecta, quiero enviar el presupuesto por link, para que el cliente lo vea y responda sin cuenta.

**Criterios de aceptación**
- **CA-12.1** Al enviar, se genera el PDF con la plantilla de documento elegida (spec 020, por defecto la *Oscura* del MVP §16.5) con la firma digitalizada de la arquitecta.
- **CA-12.2** Se envía al cliente un email con un link único (token no adivinable) y el estado pasa a `Enviado`. También puedo copiar el link para mandarlo por WhatsApp.
- **CA-12.3** Un presupuesto enviado no se edita: para cambiarlo genero una nueva versión.
- **CA-12.4** El PDF queda archivado en la carpeta del cliente (la subcarpeta Presupuestos llega con la spec 017, D-026).

### RF-13: Seguimiento del envío

**Criterios de aceptación**
- **CA-13.1** Veo si el cliente lo abrió (`Visto`, con fecha y hora de la primera y última apertura) y cuántos días de vigencia le quedan.
- **CA-13.2** Recibo un aviso si a 2 días de vencer el cliente no lo abrió; al cliente le llega un recordatorio 2 días antes (spec 018).

### RF-14: El cliente ve el presupuesto

Como Cliente, quiero abrir el link y entender qué incluye y cuánto pago.

**Criterios de aceptación**
- **CA-14.1** Veo ítems con cantidad y unidad **sin precio unitario**, subtotales por ambiente o rubro, imprevistos, total, plan de cuotas completo, vigencia, cláusulas y términos (MVP §14.5).
- **CA-14.2** En encargos veo cada partida con su precio global.
- **CA-14.3** Nunca veo costos ni márgenes.
- **CA-14.4** La vista es mobile-first y puedo descargar el PDF.

### RF-15: Aceptar el presupuesto

**Criterios de aceptación**
- **CA-15.1** Toco Aceptar, leo los términos y confirmo (con "deslizar para confirmar" o firma con el dedo, spec de UX). Se registran fecha, hora, IP y User-Agent (regla 10).
- **CA-15.2** En encargos, antes de aceptar tildo las partidas que acepto; total y plan se recalculan en pantalla. Las no tildadas quedan `Pendiente` con vigencia propia.
- **CA-15.3** El estado pasa a `Aceptado`, se genera la constancia de aceptación (PDF) en la carpeta del cliente (la subcarpeta Términos y aceptaciones llega con la spec 017, D-026), y se notifica a la arquitecta.
- **CA-15.4** A continuación creo mi cuenta o inicio sesión (001/RF-2) y paso a subir el comprobante de la seña (spec 004).
- **CA-15.5** Si el presupuesto es un adicional de una obra existente, no se crea cuenta (ya la tengo) y al validarse el pago correspondiente las tareas se suman a la obra (sumar las tareas llega con las specs 004 y 005, D-026).

### RF-16: Pedir cambios

**Criterios de aceptación**
- **CA-16.1** Toco Pedir cambios y escribo un comentario (obligatorio).
- **CA-16.2** El estado pasa a `Cambios solicitados` y se notifica a la arquitecta con el comentario.
- **CA-16.3** La arquitecta genera una nueva versión (copia editable en `Borrador`); al enviarla, la vigencia se reinicia y el link anterior muestra "hay una versión más nueva" con acceso a ella.
- **CA-16.4** No hay límite de versiones; todas quedan en el historial.

### RF-17: Vencimiento y regeneración

**Criterios de aceptación**
- **CA-17.1** Al pasar la vigencia sin respuesta, el estado pasa a `Vencido` y el link muestra que venció, con un botón para pedir que lo actualicen.
- **CA-17.2** La arquitecta puede regenerarlo: se crea una nueva versión con precios actuales del catálogo, que puede revisar antes de enviar.

### RF-18: Anular

**Criterios de aceptación**
- **CA-18.1** La arquitecta puede anular un presupuesto `Borrador`, `Enviado` o `Visto` indicando motivo; el link deja de permitir aceptar.

### RF-19: Aceptar partidas pendientes después

**Criterios de aceptación**
- **CA-19.1** El cliente puede aceptar desde su portal partidas que quedaron `Pendiente` mientras estén vigentes; aplica el mismo registro de aceptación.
- **CA-19.2** Si vencieron, la arquitecta las regenera a precios actuales como nueva versión.

## 6. Requisitos no funcionales
- El link del presupuesto usa un token aleatorio de al menos 128 bits y no expone ids internos.
- Generar el PDF en menos de 5 s en p95.
- Todos los montos se guardan como decimales exactos (nunca punto flotante), con su moneda.

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
Simulador o cotizador público (eliminado). Pago de la seña y validación (spec 004). Catálogo del estudio para reventa de terminaciones (spec 013). Facturación (fuera del MVP).

## 9. Dependencias y supuestos
- **Depende de:** 001, 002
- **La usan:** 004 (cuotas), 005 (obra), 006 (cronograma), 007 (tareas), 014 (encargos), adicionales

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Rubro | id, nombre, etapa por defecto, orden |
| ItemCatalogo | id, rubro, descripción, unidad, costo MO, precio MO, costo mat., precio mat., rendimiento, estado |
| AumentoMasivo | id, fecha, rubros, %, campos afectados, usuario |
| Plantilla | id, nombre, tipo, estructura (ambientes, ítems, cantidades), cláusulas, plan tipo |
| Clausula | id, título, texto con variables, orden |
| Presupuesto | id, cliente, obra (si es adicional), tipo, objeto, dirección, moneda, número y versión, versión anterior, estado, vigencia (días y fecha de vencimiento), % imprevistos, discrimina IVA, token del link, PDF, motivo de anulación |
| AmbientePresupuesto | presupuesto, nombre, orden |
| ItemPresupuesto | ambiente, ítem catálogo (opcional), rubro, descripción, unidad, cantidad, costos y precios MO y mat., rendimiento, materiales a cargo del cliente |
| Partida | presupuesto, número, título, viñetas, incluye, no incluye, plano, costo, precio, estado (`Pendiente`/`Aceptada`), vencimiento propio |
| CuotaPlan | presupuesto, número, monto o %, disparador (tipo y valor) |
| Apertura | presupuesto, fecha y hora, IP |
| Aceptacion | presupuesto, versión, partidas aceptadas, usuario o contacto, fecha y hora, IP, User-Agent, términos aceptados (texto), PDF de constancia |
| SolicitudCambios | presupuesto, versión, comentario, fecha |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Numeración? → `PRE-2026-0001 v2` (CA-5.4).
- ¿Plan de cuotas con aceptación parcial? → Se recalcula en proporción y la arquitecta lo confirma antes de habilitar el cobro (CA-10.4).
- ¿Aumento masivo y borradores? → Se ofrecen para actualizar, con la lista de afectados (CA-2.4).

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): numeración, plan con aceptación parcial, aumentos y borradores |
| 2026-12-07 | Aprobada por Dani |
| 2026-12-08 | Verificación: proveedor y plano de la partida, parámetros (vigencia, IVA, plantilla) y subcarpetas diferidos (D-026) |
| 2026-12-08 | Re-verificación: adicionales (crear desde incidencia o pedido, validar la obra, sumar tareas) diferidos a las specs 004 y 005 (D-026; CA-5.2, CA-15.5) |
