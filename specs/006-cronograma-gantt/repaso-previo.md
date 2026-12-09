# Repaso de la spec 006 contra lo que dejaron la 003, la 004 y la 005 (09/12/2026)

La spec está «En revisión», con 35 criterios y sin preguntas abiertas. No la modifiqué. Estos son los puntos a resolver antes del plan, en orden de importancia.

## A. Decisiones que cambian el alcance
1. **Quién crea las tareas: 006 o 007.**
   - **Problema:** CA-1.1 pide que al crearse la obra se proponga una tarea por rubro y ambiente. Pero la entidad `Tarea` (título, rubro, ambiente, ítems, monto, contratista, estado) es de la 007, y la 006 la necesita para planificar. La 005 dejó `GeneradorTareasPort.solicitar(obraId)` sin implementar.
   - **Propuesta:** la 006 crea `Tarea` con lo que hace falta para planificar (título, rubro, ambiente, ítems, duración, modalidad, contratista previsto) e implementa el generador. La 007 le agrega la ejecución: estados, evidencias, aprobación y fechas reales. Así la 006 no depende de la 007.
2. **Ruido y reglamento del edificio (CA-2.3).**
   - **Problema:** la ficha de la 005 guarda los horarios permitidos como franjas por día, que sí se pueden usar para recortar turnos. En cambio, el reglamento (`ruido`, `cargaDescarga`…) es texto libre, así que «si no se permite ruido a la mañana, una demolición solo puede ir a la tarde» no se puede automatizar.
   - **Propuesta:** recortar solo por las franjas permitidas. Marcar las tareas ruidosas con un indicador y tomar del reglamento una franja de ruido estructurada, como cambio chico en la ficha. Alternativa: mostrar el reglamento como advertencia y que la Arquitecta decida.
3. **Sábados frente a modalidades (CA-1.3, CA-2.4).** El sábado tiene un único turno de 5 h, pero las modalidades son «turno mañana o tarde (4 h)» y «día completo (8 h)». Hay que definir:
   - si una tarea de turno mañana que cae en sábado computa 4 h o 5 h;
   - si una de día completo trabaja el sábado (¿5 h?);
   - qué pasa con una de turno tarde ese día (¿lo saltea?).
4. **Feriados (CA-2.1).** La lista es «configurable por Sis (spec 020)». Propuesta: la 006 crea la tabla de feriados con los nacionales cargados y un ABM mínimo para Sis. La 020 lo integra en su pantalla de configuración.

## B. Cómo se engancha con lo que ya existe
5. **Línea base (RF-7).**
   - La 005 emite `obra.iniciada` con clave propia y tiene el puerto `CRONOGRAMA_ARMADO`, que hoy responde que no. La 006 debe consumir `obra.iniciada` para congelar la línea base, e implementar el puerto.
   - Falta definir qué significa «armado»: por ejemplo, todas las tareas con fecha, duración y contratista previsto.
   - Por la regla de N-022, el consumidor nuevo debe ser idempotente.
6. **Suspensión (CA-7.2 y CA-6.3 de la 005).** Propuesta: al reanudar, las tareas pendientes se corren tantos días hábiles como duró la suspensión, y se genera una línea base nueva con el motivo de la reanudación. La spec dice «ante una suspensión» y no precisa el momento.
7. **Hitos y cuotas (RF-9).**
   - La 004 dejó `HitosPort.aprobado(presupuestoId, hito)`, que busca por el **texto** del hito. El plan de cuotas guarda `HITO_CRONOGRAMA` con `{ hito: texto }`. Vincular por texto es frágil.
   - **Propuesta:** al marcar una tarea o etapa como hito, la Arquitecta elige la cuota (`cuotaId`). Al aprobarse el hito se emite `cronograma.hito-aprobado` con el `cuotaId`, y cobros habilita esa cuota. `HitosPort` queda para compatibilidad.
8. **Fecha estimada de fin.** La obra de la 005 ya tiene la fecha de fin estimada que usan el estante, el tablero y el cliente. La 006 debe ser la que la actualice: al armar el cronograma y con cada línea base.
9. **Dependencias con specs posteriores:**
   - materiales y entregas (009, RF-4);
   - disponibilidad y legajo de contratistas (010, RF-5);
   - aprobación de tareas (007, RF-9.2).

   Van por puertos con implementación nula, como en la 005: sin entregas no se restringe, y cualquier contratista de la obra está disponible.

## C. Correcciones de texto
10. CA-6.2 dice «RF-2 a 006.5»; debería decir «RF-2 a RF-5».
11. En RF-2, CA-2.4 aparece antes que CA-2.3.
12. En la tabla de actores, el diseñador figura como «(propuesta)». Hay que confirmarlo o sacarlo.
13. La regla de negocio 3 dice «turnos fijos 08–12 y 14–18» y no menciona el sábado de 08 a 13 de la clarificación (D-009).

## Siguiente paso propuesto
Resolver los puntos 1 a 4 y 12 con el usuario, ajustar la spec y aprobarla. Después, `/sdd-plan`.

**Resultado (09/12/2026):** el usuario decidió todos los puntos (A, B y C). Están volcados en `spec.md`, en las clarificaciones del 2026-12-09.
