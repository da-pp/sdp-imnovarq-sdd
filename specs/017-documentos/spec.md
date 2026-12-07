# Spec 017: Documentos

- **Estado:** En revisión
- **Fecha:** 2026-12-07
- **Rama sugerida:** `017-documentos`

## 1. Resumen
Que cada obra tenga sus documentos organizados en carpetas fijas, con permisos por perfil, versiones y vencimientos, sobre un almacenamiento intercambiable.

## 2. Contexto y motivación
- **Fuentes:** MVP §11 completo (matriz validada 04/12/2026) (documento `INNOVARQ_MVP_DEFINICION.md` salvo que diga "maestro").

## 3. Usuarios / actores
Qué ve y qué hace cada perfil en este módulo (detalle global en `.sdd/base/permisos.md`):

—

## 4. Historias de usuario
- **HU-1:** Carpetas fijas por obra (→ RF-1)
- **HU-2:** Permisos (→ RF-2)
- **HU-3:** Versiones (→ RF-3)
- **HU-4:** Visor (→ RF-4)
- **HU-5:** Vencimientos (→ RF-5)
- **HU-6:** Solo lectura al cerrar (→ RF-6)

## 5. Requisitos funcionales
### RF-1: Carpetas fijas por obra

**Criterios de aceptación**
- **CA-1.1** Al crearse la obra se crean las carpetas de `.sdd/base/permisos.md` §2.
- **CA-1.2** La arquitecta puede crear subcarpetas.
- **CA-1.3** Los documentos que genera el sistema (presupuestos, constancias, recibos, fotos aprobadas, actas…) se archivan solos en su carpeta.

### RF-2: Permisos

**Criterios de aceptación**
- **CA-2.1** Cada perfil ve solo las carpetas y archivos que le permite la matriz; el filtro se aplica en la API.
- **CA-2.2** La arquitecta puede compartir un archivo puntual con otro perfil; queda registrado quién, con quién y cuándo.
- **CA-2.3** El Administrador del sistema no ve ninguna carpeta (salvo modo soporte auditado).

### RF-3: Versiones

**Criterios de aceptación**
- **CA-3.1** Subir un archivo con el mismo nombre en la misma carpeta crea una nueva versión; las anteriores se consultan desde el historial.

### RF-4: Visor

**Criterios de aceptación**
- **CA-4.1** Visor integrado para PDF e imágenes; AutoCAD y SketchUp solo se descargan.

### RF-5: Vencimientos

**Criterios de aceptación**
- **CA-5.1** Permisos, pólizas y ART pueden tener fecha de vencimiento con alerta previa (15 días, a Administración y arquitecta).

### RF-6: Solo lectura al cerrar

**Criterios de aceptación**
- **CA-6.1** Los documentos de una obra `Cerrada` quedan en solo lectura.

## 6. Requisitos no funcionales
- Capa de almacenamiento abstracta (Constitución IX): Google Drive del estudio en el MVP, NAS después, sin cambiar funcionalidad.
- URLs de descarga firmadas y de corta duración; nunca enlaces públicos permanentes.
- Subida reanudable para archivos grandes.

## 7. Casos límite y errores
- Ver los criterios de aceptación de error de cada RF y las transiciones no permitidas en `.sdd/base/estados.md` (se rechazan).

## 8. Fuera de alcance
- Lo listado en la sección 6 del documento MVP.

## 9. Dependencias y supuestos
- **Depende de:** 001, 005
- **La usan:** casi todas (archivado automático)

**Entidades clave (conceptuales; el modelo físico va en el plan)**

| Entidad | Campos clave |
|---|---|
| Carpeta | obra, nombre, tipo (fija/subcarpeta), padre |
| Documento | carpeta, nombre, tipo, generado por sistema, vencimiento |
| VersionDocumento | documento, número, clave de almacenamiento, tamaño, subido por, fecha |
| Compartido | documento, perfil o usuario, por, fecha |

## 10. Preguntas abiertas
- Ninguna.

### Clarificaciones (2026-12-07)
- ¿Dónde se guardan los archivos en el MVP? → **Google Drive** del estudio, detrás de la capa de almacenamiento. Decisión D-011.

## Historial de cambios
| Fecha | Cambio |
|-------|--------|
| 2026-12-07 | Creación (a partir de los documentos MVP y maestro) |
| 2026-12-07 | Clarificación ronda 2 (asistente): Google Drive |
