# Spec 010: preguntas para `/sdd-clarify` (preparadas el 16/12; respondidas el 27/12/2026, ver «Clarificaciones (2026-12-27)» en spec.md)

La spec está **En revisión** y sin marcas abiertas. Al leerla junto con lo que ya existe (001, 007), quedan estas dudas. Cada una trae la opción que recomiendo. Nada de esto se aplicó a la spec.

1. **Arranque: hoy ningún contratista tiene legajo.** (CA-1.3, regla 1; 007 CA-2.2)
   - Al activar la 010, todos los contratistas existentes quedarían **no habilitados**, porque hoy la 007 los da por habilitados con un puerto nulo.
   - **Recomendado:** la habilitación se exige para **nuevas** asignaciones y reasignaciones. Las tareas ya aceptadas siguen, y la Arquitecta ve un aviso "Legajo incompleto" en el panel de asignación y en el Gantt. Administración tiene un listado de legajos pendientes para completarlos.
   - Alternativa: bloquear todo desde el día uno, incluido iniciar tareas ya aceptadas.

2. **"Habilitado hoy en esa obra" en la página pública del QR.** (CA-6.1, CA-7.1)
   - El QR no lleva la obra, así que hay que definir qué significa "esa obra".
   - **Recomendado:** "habilitado hoy" quiere decir legajo completo, documentación vigente y al menos una tarea suya con turno hoy en el cronograma (006). La página muestra solo sí/no, sin nombre de obra: el nombre por defecto de una obra lleva el barrio ("Casa Belgrano"), que es parte de la dirección. Quien escanea en la puerta ya sabe en qué obra está.
   - **Ayudantes:** su propia ART vigente, y su contratista habilitado hoy en esa obra.
   - **Token:** uno por persona, aleatorio y guardado hasheado. Administración lo puede revocar, y se revoca solo con la baja.
   - Alternativa: mostrar también el nombre de la obra, aceptando que deja ver el barrio.

3. **Pagos: ¿parciales o por tarea completa?** (CA-8.1 a 8.3, CA-9.2)
   - Hoy la 007 ya lista las tareas "A pagar" para Administración, pero no registra el pago.
   - **Recomendado:**
     - **Qué cubre un pago:** tareas completas. El pago vale la suma de sus montos menos los anticipos descontados, que se proponen solos y se pueden ajustar.
     - **Monedas:** solo pesos.
     - **Estado:** las tareas pasan a `Pagada` (transición que ya existe en la 007).
     - **Contratista dado de baja:** si tiene tareas a pagar, se le puede pagar igual.
   - Alternativa: permitir pagos parciales por tarea, que necesitan un estado "Pagada parcialmente" nuevo en `estados.md`.

4. **Datos sensibles del legajo (DNI, CUIT, CBU, fecha de nacimiento).** (CA-1.1, CA-4.2; Constitución II)
   - **Recomendado:**
     - **Quién los ve:** solo Administración y el propio contratista. La Arquitecta ve el legajo "en lectura" sin DNI, CUIT ni CBU.
     - **Auditoría:** guarda el CBU enmascarado, con los últimos 4 dígitos.
     - **Validación:** CBU de 22 dígitos con dígitos verificadores, o alias de 6 a 20 caracteres.
     - **Logs:** ninguno de estos datos va a los logs (mismo criterio que la ubicación de las fotos en la 007).
   - Alternativa: que la Arquitecta vea el legajo completo.

5. **Diseñadores.** (CA-1.4)
   - La spec les da legajo (identidad, fiscal y bancario), pero los pagos (RF-8) son por tareas aprobadas, y los diseñadores no tienen tareas.
   - **Recomendado:**
     - **Legajo:** la 010 hace el de los diseñadores, sin habilitación ni credencial.
     - **Pagos:** quedan fuera de la 010 y se anotan como pregunta para la 008 o la 020.
   - Alternativa: pagos a diseñadores por obra en la 010, con un monto y un comprobante libres.

**Respuestas que tomo por defecto si no decís otra cosa:**
- Los avisos de vencimiento (CA-3.1) van por email hasta la 018, una vez a los 15 días y otra el día del vencimiento.
- Al vencer la documentación, las tareas futuras se avisan a la Arquitecta, sin reasignarse solas.
- La foto de perfil reemplaza las iniciales en la galería de la 007 (CA-10.2), y la habilitación reemplaza el puerto nulo de la 007 (gremio y ART/seguro).
- El historial y las métricas de RF-5 reutilizan las de la 007 (correcciones y días de atraso).
- Los comprobantes se suben como las fotos de la 007, por tus.
