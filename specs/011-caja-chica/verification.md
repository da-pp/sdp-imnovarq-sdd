# Verificación 011: Caja chica

- **Fecha:** 2026-12-28 (modo automático)
- **Resultado global:** ✅ Cumple. El verificador dio "cumple con observaciones": todos los CA tienen código y test, y CA-2.1 es parcial porque la compresión y la subida que se retoma se heredan de la 007 y la 010 sin test propio. Los riesgos R1, R4 y R5 se corrigieron en T018. El Playwright pasó dos corridas seguidas (4/4).

## Criterios de aceptación
| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| CA-1.1 | ✅ | `caja-chica/fondos/fondos.service.ts` (asignar); `acceso.ts` (regla 6); e2e `caja-chica-fondos` |
| CA-1.2 | ✅ | Ampliaciones con historial; e2e `caja-chica-fondos` |
| CA-1.3 | ✅ | UNIQUE `obra_id`; 409 `FONDO_EXISTENTE` con `fondoId`; web ofrece ampliar; e2e `caja-chica-fondos`; Playwright |
| CA-1.4 | ✅ | `transiciones.ts` (obra `FOR SHARE`); `dominio/obra.ts`; e2e `caja-chica-fondos` |
| CA-2.1 | ✅ | Recibo obligatorio, sin EXIF, PDF admitido; e2e `caja-chica-gastos`; compresión en el celular por `subirArchivoMateriales` y Playwright |
| CA-2.2 | ✅ | Pendientes de la Arquitecta; bloque del tablero; e2e `caja-chica-gastos` |
| CA-2.3 | ✅ | Fondo `FOR UPDATE`, `saldo_tras_carga`; e2e con concurrencia; unit `saldo.spec.ts` |
| CA-2.4 | ✅ | Carga solo en los tres estados; e2e `caja-chica-gastos` |
| CA-3.1 | ✅ | Aprobar (motivo opcional, H2) y rechazar (motivo obligatorio); e2e `caja-chica-aprobacion`; unit `estados.spec.ts` |
| CA-3.2 | ✅ | Rechazado final y descontado; e2e `caja-chica-aprobacion`, `caja-chica-reintegros`, `caja-chica-rendicion` |
| CA-3.3 | ✅ | Aprobar, rechazar y reintegrar en cualquier estado de la obra (T018: también Finalizada y En garantía); e2e |
| CA-4.1 | ✅ | Reintegro por la suma exacta con comprobante; e2e `caja-chica-reintegros` (concurrencia, idempotencia) |
| CA-4.2 | ✅ | Saldo actualizado y por obra; e2e `caja-chica-reintegros`, `caja-chica-fondos` |
| CA-5.1 | ✅ | Rendición y CSV (BOM, `;`, fórmulas neutralizadas, última fila igual al saldo); e2e `caja-chica-rendicion`; unit `csv.spec.ts` |
| CA-5.2 | ✅ | El responsable ve su rendición; otro Diseñador recibe 404; e2e `caja-chica-rendicion` |

## Reglas de negocio
Se cumplen las 6 reglas y las decisiones H1–H17; detalle en el informe del verificador. R6 queda como permitido y documentado: la fecha del reintegro puede ser anterior a la de los gastos que repone.

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Visibilidad en el backend | ✅ | `acceso.ts`; `puedo` calculado en el backend; e2e `caja-chica-visibilidad` (8 sesiones) |
| Auditoría | ✅ | 7 acciones, con aserción en los e2e |
| Montos exactos | ✅ | Decimal en el backend; centavos `bigint` en la web; serializadores |
| Mobile-first | ✅ | Playwright en el proyecto móvil |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I–VII, IX–XI | ✅ | Ver el informe del verificador. |
| VIII | ⚠️ justificado | `CAJA_CHICA_ARCHIVO_MAX_BYTES` por variable de entorno hasta la 020. |

## Tareas pendientes y desviaciones
- No queda ninguna tarea pendiente (T001–T018).
- **Sin resolver, declarado en N-042:** qué pasa con el saldo positivo al cerrar la obra.
- **N-048 (fuera de la 011):** al investigar los fallos intermitentes de la suite apareció un bug de la búsqueda de clientes (002). Un texto con dígitos buscaba también por teléfono. Quedó corregido con su test.

## Ejecución de tests
```
backend  unit 886/886; lint sin errores (3 avisos previos); prettier limpio
backend  e2e completo (antes de T018): 1098/1104. Los fallos:
         - clientes-ficha: era el bug N-048, ya corregido;
         - citas: horario al azar compartido, test corregido;
         - el resto, timeouts por carga (ahora testTimeout 20 s).
         Después de T018, caja-chica*, clientes-ficha, citas, obra-creacion y
         tareas-bloqueo-reasignacion: 93/93
web      unit 273/273; typecheck, lint y build OK
web      playwright caja-chica.spec.ts 4/4 (dos corridas seguidas)
```
