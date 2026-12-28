# Spec 009: preguntas para `/sdd-clarify` (preparadas el 16/12)

> **Respondidas el 27/12/2026.** El usuario eligió todas las opciones recomendadas y confirmó los cinco supuestos por defecto. Las respuestas ya están en `spec.md`, en «Clarificaciones (2026-12-27)», y la spec quedó aprobada.

La spec está **En revisión** y sin marcas abiertas. Al leerla junto con lo que ya existe (005, 006, 007), quedan estas dudas. Cada una trae la opción que recomiendo. Nada de esto se aplicó a la spec.

1. **¿Qué pasa con los pedidos que ya cargó la 007?** (CA-1.1, CA-3.2 de la 007)
   - Hoy, al aceptar, el contratista carga pedidos de texto libre (`PedidoMaterialTarea`) o marca "No necesito materiales"; no hay flujo de compra.
   - **Recomendado:** la 009 toma esa misma tabla y le agrega estado, unidad, nota y motivo de rechazo. Los pedidos existentes quedan `Pedido` y le llegan a la Arquitecta como pendientes. Una tarea aceptada con "No necesito materiales" no exige entrega para iniciar.
   - Alternativa: una tabla nueva y migrar los pedidos de la 007. Es más trabajo y deja dos modelos.

2. **¿Cuándo queda habilitada una tarea para iniciar?** (regla 2, CA-4.2, CA-4.3; 007 CA-4.1)
   - **Recomendado:** cuando todos sus pedidos aprobados están `Entregado`. Los rechazados no cuentan. Una entrega `Con faltantes` bloquea hasta que llegue la reposición, salvo que la Arquitecta marque "Puede iniciar igual" con un motivo, que queda auditado.
   - Alternativa: alcanza con la primera entrega recibida. Es más simple, pero deja iniciar sin todo el material.

3. **Atraso de una entrega: ¿cuánto se mueve la tarea?** (CA-5.1)
   - **Recomendado:**
     - Si la nueva fecha de entrega es posterior a la fecha de necesidad, la tarea pasa a "no antes de" el día de obra siguiente a la entrega. Así, el mismo día descargan y al otro trabajan.
     - El cronograma (006) recalcula y arrastra a las dependientes.
     - Los contratistas afectados reciben el aviso de reprogramación que ya existe (007 CA-2.5), y la tarea no cambia de estado.
   - Alternativa: el mismo día de la entrega, si llega antes del inicio del turno.

4. **Franjas de entrega y el reglamento del edificio.** (CA-3.1, CA-6.1; 005 CA-2.3)
   - **Recomendado:** la franja se elige entre los horarios de carga y descarga de la ficha (005). Fuera de ellos se puede guardar solo con una advertencia visible y un motivo, porque a veces el encargado lo autoriza. La agenda semanal muestra las entregas junto a las citas de la 002.
   - Alternativa: bloquear siempre lo que quede fuera del reglamento.

5. **Plata de la compra y specs que todavía no existen.** (CA-3.1, RF-7; specs 011, 012, 018)
   - **Recomendado:**
     - **La compra:** guarda monto, moneda (ARS/USD) y quién paga. El comprobante se sube como las fotos de la 007, por tus.
     - **"Paga el cliente":** se emite un evento `materiales.compra-registrada` por el outbox, con un puerto nulo hasta la 012. Administración ve las compras en solo lectura.
     - **RF-7:** la 009 hace solo la entrega en la agenda y deja el gasto para la 012.
     - **Avisos:** solo por email, hasta la 018, como en la 007.
   - Alternativa: posponer RF-7 entero a la 012.

**Respuestas que tomo por defecto si no decís otra cosa:**
- Las sugerencias de material salen de los ítems de la tarea y de las partidas de los encargos.
- La foto de la recepción usa la misma subida que las evidencias y sin ubicación en logs.
- Las compras agrupan pedidos de una sola obra.
- La Arquitecta puede recibir en nombre de cualquiera.
- Los contactos externos de CA-6.2 son los `ContactoExterno` de la 002 vinculados a la obra o al cliente, más un campo libre para el proveedor.
