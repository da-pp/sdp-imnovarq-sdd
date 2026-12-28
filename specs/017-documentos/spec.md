# Spec 017: Documentos

- **Estado:** Aprobado (28/12/2026, tras la clarificación con el usuario)
- **Fecha:** 2026-12-07
- **Rama sugerida:** `017-documentos`

## 1. Resumen
Que cada obra tenga sus documentos organizados en carpetas fijas, con permisos por perfil, versiones y vencimientos, sobre un almacenamiento intercambiable.

## 2. Contexto y motivación
- **Fuentes:** MVP §11 completo (matriz validada 04/12/2026) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md` §2):

| Perfil | En este módulo |
|---|---|
| Arquitecta | Ve todas las carpetas; sube en todas (salvo Chat); crea subcarpetas; comparte un archivo puntual con una persona y lo retira; oculta archivos con motivo; carga vencimientos |
| Administración | Ve las carpetas que le da la matriz §2; sube en Comprobantes y recibos y en Pagos a contratistas |
| Cliente | Ve las carpetas que le da la matriz §2, con su filtro (versión cliente, aprobados, publicadas, los suyos); sube en Permisos |
| Diseñador | Ve Ficha técnica, Planos, Renders / Diseño, Fotos aprobadas y Encargos sin montos; no sube por acá (sus archivos llegan por la 008) |
| Contratista | Ve lo suyo según la matriz §2 (presupuesto sin precios de su rubro, planos de su tarea, sus fotos, sus pagos, reclamos asignados); no sube por acá |
| Sis | No ve ninguna carpeta (solo modo soporte auditado) |

## 4. Historias de usuario
- **HU-1:** Carpetas fijas por obra (→ RF-1)
- **HU-2:** Subir archivos (→ RF-2)
- **HU-3:** Permisos y compartir (→ RF-3)
- **HU-4:** Versiones (→ RF-4)
- **HU-5:** Borrar y ocultar (→ RF-5)
- **HU-6:** Visor (→ RF-6)
- **HU-7:** Vencimientos (→ RF-7)
- **HU-8:** Solo lectura (→ RF-8)

## 5. Requisitos funcionales

**Reglas de negocio del módulo**
1. Las carpetas fijas son la lista cerrada del MVP §11.2: Presupuestos, Términos y aceptaciones, Ficha técnica, Planos, Renders / Diseño, Fotos de obra, Comprobantes y recibos, Pagos a contratistas, Permisos, Gastos del cliente, Encargos a terceros, Entrega y garantía, Chat. No se renombran, no se borran y no se agregan otras en la raíz.
2. Documentos muestra **los mismos** archivos de cada módulo (no copias): lo que un módulo genera o recibe aparece en su carpeta fija. Los documentos generados por el sistema no se mueven, no se renombran, no se borran ni se ocultan.
3. La visibilidad de cada carpeta y archivo es la de la matriz §2, aplicada en el backend.
4. Las subcarpetas solo existen dentro de una carpeta fija (no en Chat) y tienen la visibilidad de su carpeta madre.

### RF-1: Carpetas fijas por obra

**Criterios de aceptación**
- **CA-1.1** Al crearse la obra se crean las 13 carpetas fijas de la regla 1.
- **CA-1.2** La Arquitecta puede crear subcarpetas dentro de una carpeta fija (regla 4); quien ve la carpeta madre ve sus subcarpetas, con el mismo filtro.
- **CA-1.3** Los documentos que genera el sistema (presupuestos, constancias, recibos, fotos aprobadas, actas…) se archivan solos en su carpeta.
- **CA-1.4** Dado un documento generado por el sistema, cuando alguien intenta moverlo, renombrarlo, borrarlo u ocultarlo, entonces se rechaza.
- **CA-1.5** Dado un archivo de un módulo (por ejemplo, una foto aprobada de la 007), entonces en Documentos se ve el mismo archivo, con la misma versión vigente que en el módulo.

### RF-2: Subir archivos

**Criterios de aceptación**
- **CA-2.1** Suben por Documentos: la Arquitecta en todas las carpetas salvo Chat; Administración en Comprobantes y recibos y en Pagos a contratistas; el cliente (titular) en Permisos. Nadie más.
- **CA-2.2** Dado un perfil que intenta subir a una carpeta que no le corresponde, entonces se rechaza.
- **CA-2.3** La carpeta Chat solo recibe los archivos enviados por el chat (016).

### RF-3: Permisos y compartir

**Criterios de aceptación**
- **CA-3.1** Cada perfil ve solo las carpetas y archivos que le permite la matriz; el filtro se aplica en la API.
- **CA-3.2** La Arquitecta puede compartir un archivo puntual con **una persona** concreta de la obra; queda registrado quién, con quién y cuándo.
- **CA-3.3** Dado que compartir rompería una restricción dura de la matriz (por ejemplo, un presupuesto con costos y margen con el cliente, o cualquier archivo con Sis), entonces se rechaza.
- **CA-3.4** La Arquitecta retira lo compartido: desde ese momento la persona deja de verlo, y queda registrado.
- **CA-3.5** El Administrador del sistema no ve ninguna carpeta (salvo modo soporte auditado).

### RF-4: Versiones

**Criterios de aceptación**
- **CA-4.1** Dado que se sube un archivo con el mismo nombre en la misma carpeta, entonces se crea una nueva versión (v2, v3…) y pasa a ser la vigente; las anteriores se consultan desde el historial, con la misma visibilidad.

### RF-5: Borrar y ocultar

**Criterios de aceptación**
- **CA-5.1** Quien subió un archivo puede borrarlo dentro de los 5 minutos de subirlo. Si era una versión nueva, la anterior vuelve a ser la vigente.
- **CA-5.2** Pasados los 5 minutos nadie borra: la Arquitecta puede ocultar el archivo con motivo obligatorio. Queda en la auditoría (quién, cuándo, motivo) y deja de verse para los demás perfiles.
- **CA-5.3** Los documentos generados por el sistema no se borran ni se ocultan (regla 2).

### RF-6: Visor

**Criterios de aceptación**
- **CA-6.1** Visor integrado para PDF e imágenes; AutoCAD y SketchUp solo se descargan.

### RF-7: Vencimientos

**Criterios de aceptación**
- **CA-7.1** Solo los documentos de obra de la carpeta Permisos (permisos municipales o del consorcio, pólizas de la obra) pueden tener fecha de vencimiento, que carga la Arquitecta.
- **CA-7.2** Se avisa a Administración y a la Arquitecta 30 días antes, 15 días antes y el día del vencimiento (por email hasta la 018). Los plazos pasan a Parámetros con la 020.
- **CA-7.3** Dada una versión nueva del documento con otra fecha de vencimiento, entonces los avisos siguen la fecha nueva.
- **CA-7.4** La ART y los seguros de contratistas y ayudantes siguen en sus legajos (010): no se cargan acá.

### RF-8: Solo lectura

**Criterios de aceptación**
- **CA-8.1** Los documentos de una obra `Cerrada` quedan en solo lectura.
- **CA-8.2** Dada una obra `Cancelada`, entonces sus documentos quedan en solo lectura al cancelar, salvo que se siguen archivando los de la liquidación (saldo, cuota «Saldo por cancelación», sus comprobantes y recibos, constancia de devolución; 005 CA-7.2).

## 6. Requisitos no funcionales
- Los archivos se descargan con enlaces que exigen permiso y vencen pronto; nunca con enlaces públicos permanentes.
- La subida de archivos grandes se retoma si se corta la conexión.
- Los generales de `.sdd/constitution.md` (visibilidad en backend, auditoría).

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.
- Vencimientos de documentos de legajos (010).

## 9. Dependencias y supuestos
- **Depende de:** 001, 005 (obra y sus estados)
- **La usan:** casi todas (archivado automático); 016 (archivos del chat), 018 (documentos por vencer), 019 (acta y resumen)

**Supuestos (los detalla el plan)**
- Los archivos se guardan detrás de una capa de almacenamiento intercambiable (Constitución IX). En el MVP, el Google Drive del estudio (D-011); el NAS, después. Cambiar de almacenamiento sigue la regla de la 020 (los viejos se leen de donde estaban).
- Los enlaces de descarga son URLs firmadas de corta duración; el mecanismo lo define el plan.
- La profundidad de las subcarpetas y los tamaños máximos de archivo los fija el plan (parámetros técnicos, 020).

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Carpeta | obra, nombre, tipo (fija/subcarpeta), padre |
| Documento | carpeta, nombre, tipo, generado por sistema, módulo de origen, vencimiento, oculto (motivo, por, fecha) |
| VersionDocumento | documento, número, clave de almacenamiento, tamaño, subido por, fecha |
| Compartido | documento, usuario, por, fecha, retirado en |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Dónde se guardan los archivos en el MVP? → **Google Drive** del estudio, detrás de la capa de almacenamiento. Decisión D-011.

### Clarificaciones (2026-12-28)
- ¿Documentos copia o muestra lo de los módulos? → Muestra los mismos archivos en las carpetas fijas; los generados no se mueven, renombran ni borran (regla 2, CA-1.4, CA-1.5).
- ¿Quién sube? → Arquitecta en todas; Administración en Comprobantes y Pagos a contratistas; cliente en Permisos (RF-2).
- ¿Borrar? → Quien subió, dentro de 5 min; después la Arquitecta oculta con motivo, auditado (RF-5).
- ¿Qué vence acá? → Solo documentos de obra (permisos, pólizas de obra), avisos a 30, 15 y el día; la ART sigue en legajos (RF-7).
- ¿Compartir con quién? → Con una persona concreta de la obra, sin romper reglas duras; la Arquitecta lo retira (CA-3.2 a CA-3.4).
- ¿Obra cancelada? (compartida con la 016) → Solo lectura al cancelar; se siguen archivando los documentos de la liquidación (CA-8.2).
- Resueltos sin preguntar (supuestos): lista cerrada de carpetas del MVP §11.2, subcarpetas solo dentro de las fijas con la visibilidad de la madre, versión al subir con el mismo nombre.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): Google Drive |
| 2026-12-28 | Clarificación con el usuario (6 preguntas) y aprobación | Claude |
