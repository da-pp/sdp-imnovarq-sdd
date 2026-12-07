# INNOVARQ — Consolidado del proyecto

**Fecha de consolidación:** 3 de diciembre de 2026  
**Estado:** documento de trabajo basado en información histórica recuperada.  
**Propósito:** centralizar el conocimiento disponible para retomar el análisis funcional, diseño y desarrollo del sistema integral de gestión de obras.

> Este documento reúne requerimientos históricos, propuestas y ejemplos ilustrativos. No certifica que las funcionalidades estén implementadas ni que todas las decisiones hayan sido aprobadas. Las definiciones pendientes se identifican expresamente.

## Índice

1. [Información de la empresa](#1-información-de-la-empresa)
2. [Alcance general](#2-alcance-general)
3. [Roles y responsabilidades](#3-roles-y-responsabilidades)
4. [Módulos funcionales](#4-módulos-funcionales)
5. [Portal del arquitecto](#5-portal-del-arquitecto)
6. [Gestión de presupuestos](#6-gestión-de-presupuestos)
7. [Portal del cliente](#7-portal-del-cliente)
8. [Interacción entre diseñador y cliente](#8-interacción-entre-diseñador-y-cliente)
9. [Cronograma y planificación](#9-cronograma-y-planificación)
10. [Gestión de contratistas](#10-gestión-de-contratistas)
11. [Materiales y compras](#11-materiales-y-compras)
12. [Administración y finanzas](#12-administración-y-finanzas)
13. [Gestión documental](#13-gestión-documental)
14. [Catálogo de casos de uso](#14-catálogo-de-casos-de-uso)
15. [Identidad visual](#15-identidad-visual)
16. [Información técnica](#16-información-técnica)
17. [Innovarq Corporate](#17-innovarq-corporate)
18. [Estado del proyecto](#18-estado-del-proyecto)
19. [Documentación recuperada](#19-documentación-recuperada)
20. [Próximos pasos](#20-próximos-pasos)

## 1. Información de la empresa

| Concepto | Detalle |
|---|---|
| Empresa | Studio Innovarq |
| Sitio web | https://studioinnovarq.com |
| Actividad | Arquitectura, diseño, interiorismo y reformas |
| Nueva línea comercial planteada | Reformas de oficinas y espacios corporativos |
| Proyecto tecnológico | Sistema integral de gestión de obras |
| Frontend planteado | Next.js |
| Objetivo empresarial | Escalar operaciones, automatizar procesos y centralizar información |

Para la línea corporativa se evaluaron los nombres **Innovarq Workspaces**, **Innovarq Company** e **Innovarq Corporate**. La propuesta recomendada fue Innovarq Corporate; no consta aprobación definitiva.

## 2. Alcance general

Digitalizar, centralizar y automatizar la operación de la empresa, desde la captación comercial hasta la finalización y entrega de una obra.

```mermaid
flowchart TD
    A[Captación de potenciales clientes] --> B[Cotización y presupuesto]
    B --> C[Aceptación del presupuesto]
    C --> D[Contrato y primer pago]
    D --> E[Diseño y planificación]
    E --> F[Alta de obra]
    F --> G[Ejecución y seguimiento]
    G --> H[Control de calidad y pagos]
    H --> I[Finalización y entrega]
```

### 2.1. Portales principales

| Portal | Finalidad |
|---|---|
| Público | Captación, simulación y cotización |
| Cliente | Seguimiento, documentación y aprobaciones |
| Arquitecto | Planificación, dirección, ejecución y supervisión |
| Proveedores y contratistas | Trabajos, materiales, entregas y pagos |

Se complementan con módulos internos de administración, compras, ventas, diseño, legales, supervisión y contabilidad.

## 3. Roles y responsabilidades

**Regla principal:** el Arquitecto es el único rol autorizado para dar de alta una obra. El Administrador gestiona la configuración global, usuarios y permisos; esto no implica autorización para iniciar obras.

| Rol | Responsabilidades |
|---|---|
| Arquitecto | Alta de obras, planificación, cronogramas, contratistas y supervisión |
| Diseñador | Diseño, renders, planos, versiones e interacción con el cliente |
| Cliente | Consultar su obra, aprobar diseños y realizar observaciones |
| Ventas | Captación, seguimiento comercial y presupuestos |
| Administración | Validación de pagos, señas, cobros y comprobantes |
| Compras | Órdenes de compra, materiales y coordinación con proveedores |
| Proveedor | Suministro y entrega de materiales |
| Contratista | Ejecución de tareas y presentación de evidencias |
| Director / Supervisor | Control de calidad y aprobación de compras |
| Legales | Contratos, documentación y términos legales |
| Contador | Gestión contable y financiera |
| Marketing | Captación y promoción comercial |
| Administrador | Configuración global, usuarios, roles y permisos |

**Roles adicionales propuestos, pendientes de aprobación:** Higiene y Seguridad y Jefe de Obra / Capataz.

## 4. Módulos funcionales

| Nº | Módulo | Funcionalidades |
|---|---|---|
| 1 | Presupuestos | Cotizador, catálogo de precios, materiales, mano de obra, plantillas, presupuestos activos y PDF |
| 2 | Gestión de obras | Alta, ficha técnica, seguimiento, documentación, avance y finalización |
| 3 | Gestión de clientes | Registro, datos comerciales, presupuestos, contratos y obras |
| 4 | Planificación | Cronograma Gantt, fechas, dependencias, hitos y contratistas |
| 5 | Gestión de tareas | Kanban, responsables, prioridades, evidencias y correcciones |
| 6 | Diseño e interiorismo | Renders, imágenes, comentarios, versiones y aprobaciones |
| 7 | Compras | Órdenes, aprobaciones, materiales y entregas |
| 8 | Contratistas | Gremios, contratos, trabajos, avances y pagos |
| 9 | Proveedores | Materiales, servicios especiales y logística |
| 10 | Administración financiera | Cobros, pagos, anticipos, caja chica y comprobantes |
| 11 | Legales | Contratos, términos, aceptación y documentación |
| 12 | Gestión documental | Planos, archivos técnicos, fotografías y NAS |
| 13 | Incidencias | Problemas, criticidad, evidencias y seguimiento |
| 14 | Comunicaciones | Chat interno, notificaciones y recordatorios |
| 15 | Seguridad y auditoría | Usuarios, roles, permisos y trazabilidad |

## 5. Portal del arquitecto

Se trabajó una propuesta de frontend Next.js dedicada a este perfil.

### 5.1. Dashboard principal

- Obras activas y pendientes de iniciar.
- Porcentaje de avance.
- Tareas del día y vencidas.
- Materiales pendientes y contratistas asignados.
- Incidencias, próximos hitos y alertas.

### 5.2. Precondiciones para dar de alta una obra

- [ ] Cliente registrado.
- [ ] Presupuesto aceptado.
- [ ] Primer pago recibido y validado por Administración.
- [ ] Contrato y términos legales aceptados.
- [ ] Diseño y renders aprobados, cuando correspondan.
- [ ] Planificación completada.
- [ ] Contratistas seleccionados.
- [ ] Ficha técnica completada.
- [ ] Permisos verificados, cuando correspondan.
- [ ] Materiales pendientes identificados con sus fechas límite, cuando corresponda.

El sistema debe bloquear el alta si falta un requisito aplicable. El arquitecto debe poder identificar el requisito pendiente y solicitar su resolución al área responsable, incluida la opción de enviar un correo.

### 5.3. Flujo de alta de obra

1. Seleccionar un cliente.
2. Consultar sus presupuestos activos.
3. Seleccionar el presupuesto correspondiente.
4. Validar las precondiciones de inicio.
5. Completar o adjuntar la ficha técnica.
6. Generar el cronograma a partir del presupuesto.
7. Asignar obligatoriamente los contratistas.
8. Realizar el cómputo de materiales.
9. Revisar y ajustar la planificación.
10. Generar la documentación en PDF.
11. Confirmar el alta de la obra.
12. Notificar al cliente, diseñador y demás responsables involucrados.

**Postcondición:** la obra queda registrada en estado `En curso` tras el alta exitosa.

### 5.4. Ficha técnica (campos propuestos)

- Dirección del inmueble y superficie total/a intervenir.
- Tipo de estructura y estado previo.
- Horarios de trabajo permitidos y reglamento del edificio o barrio.
- Servicios disponibles: agua y electricidad.
- Zonas de acopio, descarga y logística.
- Gremios requeridos y permisos municipales o barriales aplicables.

## 6. Gestión de presupuestos

El motor de presupuestos planteado busca reutilizar información y evitar cotizaciones construidas desde cero.

| Funcionalidad | Descripción |
|---|---|
| Catálogo maestro | Registro centralizado de trabajos, materiales y precios |
| Ambientes | Cocina, baño, dormitorio, oficina, living, etc. |
| Rubros | Electricidad, pintura, albañilería, plomería, etc. |
| Unidades | m², metro lineal, unidad, horas y otras |
| Mano de obra | Costos asociados a trabajos |
| Materiales | Cantidades, costos y consumos |
| Plantillas | Presupuestos reutilizables por tipo de reforma |
| Duplicación | Crear presupuestos a partir de otros existentes |
| Versionado | Historial de modificaciones |
| Actualización masiva | Modificación de precios del catálogo |
| Exportación | PDF |
| Seguimiento | Consulta por cliente y estado |

### 6.1. Ciclo de vida propuesto

```mermaid
flowchart TD
    A[Borrador] --> B[Generado]
    B --> C[Enviado]
    C --> D[En revisión]
    D --> E[Aceptado]
    D --> F[Rechazado]
    D --> G[Vencido]
    E --> H[Pago inicial]
```

**Regla comercial:** los presupuestos del cotizador público tienen una vigencia de siete días corridos. Una vez vencidos deben recalcularse. Se prevé el envío por correo electrónico o WhatsApp en PDF.

## 7. Portal del cliente

| Etapa | Acceso |
|---|---|
| 1. Captación | Cotización, datos de contacto y presupuesto |
| 2. Portal limitado | Registro, contrato y validación del pago inicial |
| 3. Portal completo | Seguimiento del proyecto y funcionalidades habilitadas |

El portal completo permite consultar avance general, cronograma, fotografías, planos, renders, presupuesto, pagos, contratos, documentos, novedades y fecha estimada de finalización.

**Restricciones:** el cliente no puede modificar directamente el cronograma ni consultar información financiera privada de proveedores o contratistas. Puede interactuar con diseños y aprobarlos según los permisos correspondientes.

## 8. Interacción entre diseñador y cliente

Se requiere un visor de imágenes y renders con comentarios sobre puntos específicos, similar al sistema de anotaciones de Figma.

### 8.1. Funcionalidades

- Publicar imágenes y renders asociados a una obra.
- Colocar marcadores sobre una zona específica de la imagen.
- Crear un hilo de discusión independiente por marcador.
- Intercambiar mensajes entre cliente y diseñador, con supervisión del arquitecto.
- Registrar estados de observaciones y notificar novedades.
- Mantener historial de cambios y versiones (v1, v2, v3...).
- Comparar versiones anteriores y corregidas.
- Aprobar formalmente el diseño.

| Estado de observación | Significado |
|---|---|
| Pendiente | Observación registrada |
| En revisión | El diseñador está evaluando el cambio |
| Corregido | Se presentó una solución |
| Aprobado | Se aceptó la corrección |

La aprobación del diseño es una precondición del inicio de obra cuando aplica.

### 8.2. Ejemplo ilustrativo: diseño de cocina, versión 02

| Marcador | Comentario del cliente | Respuesta del diseñador |
|---|---|---|
| 1 | Me gustaría que la isla tenga un revestimiento más claro. | Voy a preparar una alternativa en tonos marfil. |
| 2 | ¿Podemos cambiar el color de estos muebles? | Podemos probar una terminación en madera natural. |
| 3 | Prefiero una cocina de inducción. | Lo revisaremos con el arquitecto para validar la instalación. |

## 9. Cronograma y planificación

El cronograma debe considerar jornadas de ocho horas por contratista o gremio, cómputos métricos, dependencias de tareas, disponibilidad de trabajadores y fechas de entrega de materiales. El arquitecto puede realizar ajustes manuales.

### 9.1. Ejemplo ilustrativo de cronograma Gantt

| Tarea | S1 | S2 | S3 | S4 | S5 | S6 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Demolición | X | | | | | |
| Albañilería | | X | X | | | |
| Electricidad | | X | X | | | |
| Plomería | | X | X | | | |
| Revestimientos | | | | X | X | |
| Pintura | | | | | X | X |
| Terminaciones | | | | | | X |

> Ejemplo conceptual, no planificación de una obra real. Las duraciones deben calcularse a partir de los datos de cada proyecto.

## 10. Gestión de contratistas

Gremios identificados: electricistas, plomeros, albañiles, carpinteros, especialistas en aluminio, marmoleros, pintores, impermeabilización, volqueteros y personal de limpieza.

Cada contratista puede consultar únicamente sus trabajos asignados, incluyendo ubicación, planos, renders, especificaciones, contratos y fechas límite.

### 10.1. Tablero operativo (ejemplo ilustrativo)

| Pendiente | En curso | Bloqueado | Finalizado |
|---|---|---|---|
| Contrato por aceptar | Colocación de cerámicos | Faltan materiales | Demolición de cocina |
| Instalación de luminarias | Instalación eléctrica | | Retiro de escombros |

Cuando una tarea finaliza, el contratista debe cargar obligatoriamente una fotografía de evidencia. El arquitecto o supervisor puede aprobar el trabajo o solicitar correcciones sobre la evidencia presentada. La finalización declarada por el contratista no sustituye la validación de Dirección.

### 10.2. Seguimiento financiero

- Anticipos recibidos por obra.
- Montos pendientes de cobro.
- Trabajos aprobados.
- Pagos e historial de comprobantes.

La edición directa de datos por el contratista se restringe a teléfono, nombre de fantasía y CBU/alias bancario.

## 11. Materiales y compras

```mermaid
flowchart TD
    A[Cómputo métrico del Arquitecto] --> B[Generar orden de compra]
    B --> C[Aprobación del Director o Supervisor]
    C --> D[Gestión de compra al proveedor]
    D --> E[Confirmar fecha de entrega]
    E --> F[Actualizar cronograma]
    F --> G[Recepción de materiales en obra]
```

**Regla de negocio:** si se necesitan materiales adicionales, no se modifica la orden de compra original. Se genera una nueva orden vinculada para preservar la trazabilidad.

### 11.1. Solicitud de volquetes

| Campo | Condición |
|---|---|
| Obra | Requerimiento original |
| Fecha requerida | Requerimiento original |
| Hora requerida | Requerimiento original |
| Proveedor | Ampliación propuesta |
| Observaciones | Ampliación propuesta |

## 12. Administración y finanzas

Se contempla la gestión de cobros, validación de señas, cuotas, anticipos, pagos a contratistas y proveedores, gastos por obra, comprobantes, presupuesto del negocio y caja chica.

### 12.1. Caja chica

Cada obra puede disponer de un monto inicial destinado a gastos operativos.

**Regla: sin recibo no se paga.** Todo gasto que requiera reembolso debe contar con su comprobante digitalizado.

### 12.2. Comprobantes y legajos (campos planteados)

Los comprobantes contemplan datos fiscales, numeración, fecha, datos del cliente o proveedor, detalle del concepto, importes e impuestos aplicables. La emisión fiscal debe validarse según la normativa vigente antes de su implementación.

Los legajos contemplan datos personales, de contacto, identificación, fecha de ingreso, profesión, foto, datos de ART y datos bancarios. Los datos sensibles deben limitarse a los estrictamente necesarios, con permisos específicos.

## 13. Gestión documental

Se planteó un servidor NAS como repositorio documental privado de archivos técnicos, planos AutoCAD, modelos SketchUp, renders Lumion, imágenes, PDF y otros documentos.

Estructura de carpetas propuesta:

```text
INNOVARQ/
├── Clientes/
├── Proveedores/
├── Contratistas/
├── Obras/
│   └── OBRA-0001/
│       ├── Presupuestos/
│       ├── Contratos/
│       ├── Ficha técnica/
│       ├── Planos AutoCAD/
│       ├── Modelos SketchUp/
│       ├── Renders Lumion/
│       ├── Fotografías/
│       ├── Cronogramas/
│       ├── Órdenes de compra/
│       ├── Comprobantes/
│       ├── Permisos/
│       └── Documentación de entrega/
├── Administración/
└── Legales/
```

Los permisos de acceso deben respetar el rol y la relación del usuario con la obra.

## 14. Catálogo de casos de uso

Se recuperaron **39 casos de uso agrupados en ocho módulos**. El catálogo no implica que todas las fichas detalladas estén terminadas.

### Módulo 1 — Simulador y cotizador público

| Código | Caso de uso |
|---|---|
| CU01 | Simular cotización de obra o refacción |
| CU02 | Generar pre-resumen del presupuesto |
| CU03 | Enviar presupuesto en PDF por correo o WhatsApp |
| CU04 | Aceptar o solicitar modificación de presupuesto |
| CU05 | Completar registro y pago de seña |

### Módulo 2 — Portal del cliente

| Código | Caso de uso |
|---|---|
| CU06 | Visualizar avance de obra |
| CU07 | Consultar renders y planos aprobados |
| CU08 | Recibir alertas y recordatorios |

### Módulo 3 — Portal del arquitecto

| Código | Caso de uso |
|---|---|
| CU09 | Dar de alta e iniciar una obra |
| CU10 | Notificar inicio de obra |
| CU11 | Cargar cómputos métricos e ítems |
| CU12 | Generar y reajustar cronograma Gantt |
| CU13 | Solicitar servicios especiales y volquetes |
| CU14 | Cargar y enlazar archivos técnicos en NAS |

### Módulo 4 — Proveedores y contratistas

| Código | Caso de uso |
|---|---|
| CU15 | Evaluar y aceptar o rechazar contratos |
| CU16 | Consultar dashboard operativo |
| CU17 | Validar tareas mediante fotografía |
| CU18 | Atender reclamos y correcciones |
| CU19 | Consultar módulo financiero del proveedor |
| CU20 | Actualizar datos operativos y de pago |

### Módulo 5 — Compras, materiales y caja chica

| Código | Caso de uso |
|---|---|
| CU21 | Generar orden de compra |
| CU22 | Aprobar orden de compra |
| CU23 | Coordinar compra y actualizar cronograma |
| CU24 | Generar nueva orden de compra por adicionales |
| CU25 | Administrar caja chica por obra |

### Módulo 6 — Legales, personal y pendientes

| Código | Caso de uso |
|---|---|
| CU26 | Cargar datos personales y legajo |
| CU27 | Gestionar roles y permisos |
| CU28 | Registrar datos comerciales de clientes y proveedores |
| CU29 | Generar contratos legales automáticos |
| CU30 | Auditar aceptación de términos y condiciones |
| CU31 | Cargar e informar pendientes e incidencias |
| CU32 | Mantener comunicación por chat interno |

### Módulo 7 — Administración y NAS

| Código | Caso de uso |
|---|---|
| CU33 | Gestionar cobros, señas y comprobantes |
| CU34 | Administrar archivos en servidor NAS |

### Módulo 8 — Diseño e interacción con renders

| Código | Caso de uso |
|---|---|
| CU35 | Publicar propuestas de renders y modelos 3D |
| CU36 | Marcar observaciones puntuales sobre imagen |
| CU37 | Responder y debatir cambios de diseño |
| CU38 | Gestionar versiones de renders |
| CU39 | Aprobar diseño final de render |

### 14.1. Metodología de especificación

Cada ficha debe respetar los criterios metodológicos solicitados:

1. **Disparador:** acción física o necesidad del actor que inicia el proceso.
2. **Precondiciones:** incluir solo las que aporten valor.
3. **Postcondiciones:** obligatorias, describiendo el resultado de la operación.
4. **Frontera usuario-sistema:** interacciones visibles separadas; el sistema debe presentar el formulario antes de que el usuario ingrese datos. Evitar procesos internos no visibles y eventos de sistemas externos.
5. **Especificación de datos:** tipo, formato, longitud, obligatoriedad y restricciones.
6. **Curso normal:** al menos 15 pasos o líneas, sin rellenar artificialmente con operaciones irrelevantes.
7. **Caminos alternativos:** al menos dos; uno puede ser un error de validación y otro debe exigir una decisión o interacción del usuario.
8. **Complejidad:** extraer alternativas complejas a casos de uso relacionados cuando corresponda (`include` / `extend`).
9. **Balanceo:** los campos descritos deben coincidir con las interfaces gráficas asociadas.

No se ha confirmado la finalización y validación de las 39 fichas.

## 15. Identidad visual

La guía visual recuperada fue elaborada el 13 de octubre de 2026. El sistema debe mantener la estética de Studio Innovarq: sobria, editorial, arquitectónica y minimalista, sin parecer un panel administrativo genérico.

### 15.1. Paleta de colores

| Uso | Color | HEX | RGB |
|---|---|---|---|
| Fondo principal | Verde salvia / oliva | `#838770` | 131, 135, 112 |
| Fondo header | Marfil | `#ECE8DF` | 236, 232, 223 |
| Fondo oscuro | Negro cálido | `#151514` | 21, 21, 20 |
| Título oscuro | Negro carbón | `#161615` | 22, 22, 21 |
| Texto claro | Marfil claro | `#EEEAE2` | 238, 234, 226 |
| Texto descriptivo | Gris oliva oscuro | `#3B3D34` | 59, 61, 52 |
| Logo | Oliva grisáceo | `#6B6E5B` | 107, 110, 91 |
| Bordes | Oliva oscuro | `#646753` | 100, 103, 83 |
| Navegación | Gris oscuro | `#201F1E` | 32, 31, 30 |

### 15.2. Variables CSS

```css
:root {
  --bg-primary: #838770;
  --bg-header: #ECE8DF;
  --bg-dark: #151514;
  --text-primary: #161615;
  --text-secondary: #3B3D34;
  --text-light: #EEEAE2;
  --brand-olive: #6B6E5B;
  --border-olive: #646753;
}
```

### 15.3. Tipografías

| Tipografía | Uso |
|---|---|
| Cormorant Garamond | Títulos, encabezados, frases editoriales y números destacados |
| Montserrat | Formularios, navegación, botones, tablas, etiquetas y texto funcional |

Alternativas planteadas: EB Garamond o Bodoni Moda para títulos; Inter para interfaz.

```css
body {
  font-family: "Montserrat", sans-serif;
  color: #3B3D34;
}
.hero-title {
  font-family: "Cormorant Garamond", serif;
  font-size: 58px;
  font-weight: 400;
  line-height: 1.15;
  color: #161615;
}
.nav-item {
  font-family: "Montserrat", sans-serif;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: #201F1E;
}
.tag {
  font-family: "Montserrat", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  background: transparent;
  color: #3B3D34;
  border: 1px solid #646753;
}
```

### 15.4. Lineamientos de interfaz

- Fondos claros para áreas de trabajo intensivo.
- Verde Innovarq para elementos destacados.
- Negro cálido para indicadores y bloques importantes.
- Mucho espacio en blanco, bordes finos y sombras sutiles o inexistentes.
- Jerarquía visual clara y diseño responsive.
- Aplicación coherente a Arquitecto, Administración, Cliente, Diseñador y Contratistas.

## 16. Información técnica

| Componente | Información recuperada |
|---|---|
| Frontend | Next.js |
| Backend | Sin definición definitiva confirmada |
| Base de datos | Sin definición definitiva confirmada |
| Almacenamiento documental | NAS privado |
| Diseño responsive | Contemplado |
| Control de acceso | Roles y permisos |
| Notificaciones | Correo electrónico y aplicación |
| Comunicación comercial | WhatsApp y correo electrónico |
| Documentación | PDF |
| Auditoría | Fecha, hora, IP y User-Agent para aceptación de términos |

Ruta local histórica mencionada en el consolidado anterior (no verificada en este entorno):

```text
C:\dev_zapotech\innovarq-frontend-main
```

Comandos de ejecución planteados:

```bash
npm install
npm run dev
```

Acceso local: `http://localhost:3000`.

Se trabajó una propuesta de prototipo de 81 pantallas navegables en Next.js. No se ha verificado el código actual ni confirmado la implementación funcional de todas ellas.

## 17. Innovarq Corporate

Propuesta de unidad comercial B2B para reformas de oficinas y espacios empresariales. Incluye relevamiento, diseño, presupuesto, ejecución y entrega de espacios de trabajo.

### 17.1. Landing page propuesta

- Presentación de servicios y propuesta de valor.
- Proyectos realizados y comparativas antes/después.
- Proceso de trabajo y testimonios.
- Formulario comercial e integración con WhatsApp.

Campos comerciales planteados: nombre, empresa, correo electrónico, teléfono, superficie, tipo de proyecto y mensaje.

## 18. Estado del proyecto

| Entregable | Estado según información recuperada |
|---|---|
| Objetivo del sistema | Definido |
| Alcance funcional | Definido a nivel general |
| Roles principales | Identificados |
| Reglas de negocio principales | Identificadas |
| Flujo del arquitecto | Definido |
| Alta de obra | Definida |
| Catálogo de 39 casos de uso | Recuperado |
| Identidad visual | Documentada |
| Motor de presupuestos | Propuesta elaborada |
| Prototipo UX/UI de 81 pantallas | Implementación no verificada |
| Especificación completa de casos de uso | Pendiente de verificar |
| Diagrama entidad-relación (DER) | No recuperado |
| Diagrama de clases | No recuperado |
| Diagramas de secuencia | No recuperados |
| Arquitectura definitiva de backend | Sin confirmar |
| Base de datos definitiva | Sin confirmar |
| Contrato de API REST | No recuperado |
| Repositorio actualizado | No verificado |
| Despliegue productivo | No verificado |

## 19. Documentación recuperada

Fuentes históricas identificadas en la biblioteca durante el consolidado previo:

| Archivo | Contenido |
|---|---|
| `Texto pegado.txt` (28/09/2026) | Arquitectura funcional, requerimientos, reglas, módulos, catálogo de 39 CU y ejemplos de especificación |
| `guia_visual_innovarq.md` (13/10/2026) | Paleta, tipografías, variables CSS y lineamientos del Design System |

También se incorporan definiciones recuperadas del contexto de conversaciones previas. Este archivo no reproduce íntegramente los documentos fuente ni contiene las 39 fichas detalladas. Los ejemplos de interfaz, flujos y diagramas son representaciones estáticas o propuestas conceptuales.

## 20. Próximos pasos

Se recomienda retomar el análisis funcional y el modelo de datos antes de avanzar con la implementación, consolidando las reglas y eliminando inconsistencias entre casos de uso, pantallas, datos y código.

### 20.1. Estructura documental propuesta

```text
INNOVARQ/
├── 01-Alcance/
├── 02-Requerimientos-Funcionales/
├── 03-Requerimientos-No-Funcionales/
├── 04-Reglas-de-Negocio/
├── 05-Roles-y-Permisos/
├── 06-Casos-de-Uso/
├── 07-Diagramas-de-Secuencia/
├── 08-Diagrama-de-Clases/
├── 09-DER/
├── 10-Arquitectura/
├── 11-Contrato-API/
├── 12-Prototipos-UX-UI/
├── 13-Design-System/
├── 14-Backend/
├── 15-Frontend/
├── 16-Testing/
└── 17-Despliegue/
```

### 20.2. Prioridades sugeridas

1. Validar este consolidado con los responsables del negocio.
2. Revisar y completar el catálogo de casos de uso, incluyendo posibles faltantes del cierre y entrega de obra.
3. Consolidar la matriz de roles y permisos y las reglas de negocio.
4. Elaborar el DER, diagrama de clases y diagramas de secuencia balanceados con las interfaces.
5. Definir backend, base de datos, arquitectura, seguridad y contrato de API.
6. Revisar el frontend existente y determinar el alcance real del prototipo.
7. Planificar el desarrollo, pruebas y despliegue por entregas incrementales.

---

**Fin del consolidado.**
