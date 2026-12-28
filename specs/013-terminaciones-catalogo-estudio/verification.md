# Verificación 013: Selección de terminaciones y catálogo del estudio

- **Fecha:** 2026-12-28 (modo automático)
- **Resultado global:** ✅ Cumple. El verificador dio "aprobado con observaciones": 17 de 17 CA, las 6 reglas y H1–H19 con test. Las observaciones M1–M3, L1, L2, L5, L7 y L8 se corrigieron en T019. El Playwright del flujo completo pasó dos corridas seguidas y una más después de T019.

## Criterios de aceptación
| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| CA-1.1 | ✅ | `terminaciones/selecciones/selecciones.service.ts`; `dominio/opciones.ts`; índice parcial de la recomendada; e2e `terminaciones-selecciones` |
| CA-1.2 | ✅ | Email al titular; e2e `terminaciones-selecciones` |
| CA-2.1 | ✅ | Elegir y comentar (T019: comentar exige APROBAR); e2e `terminaciones-eleccion` |
| CA-2.2 | ✅ | `avisos/barrido.ts` con marcas condicionales (una sola vez); e2e `terminaciones-recordatorios` |
| CA-2.3 | ✅ | Por comprar al elegir; e2e `terminaciones-lista-compras` |
| CA-2.4 | ✅ | Opción libre sin venta ni cambios en la 004 o la 012; e2e |
| CA-2.5 | ✅ | El Diseñador no ve precios, comentarios, venta ni visitas; e2e `terminaciones-visibilidad` |
| CA-3.1 | ✅ | Productos con hasta 8 fotos; e2e `catalogo-estudio-productos` |
| CA-3.2 | ✅ | Margen solo para la Arquitecta; unit `margen`; e2e |
| CA-4.1 | ✅ | Se ofrece desde la selección y el cliente ve solo lo ofrecido; e2e |
| CA-4.2 | ✅ | Venta en la transacción de elegir; pago único con REC; e2e `catalogo-estudio-ventas`, `catalogo-estudio-puerto` (T019: reabrir y pagar a la vez) |
| CA-4.3 | ✅ | Costo y precio por línea; lista con resumen; e2e |
| CA-5.1 | ✅ | Visitas con Google Calendar por outbox (T019: sin obras canceladas al conectar); agenda web; e2e `terminaciones-visitas` |
| CA-5.1b | ✅ | Aviso y recordatorio 24 h antes; e2e |
| CA-5.2 | ✅ | Enlaces a la 012 y a la 009 |
| CA-6.1 | ✅ | `GET /obras/{id}/lista-compras`; en la web, en Terminaciones y en Materiales (T019) |

## Reglas y decisiones
- **Regla 1:** el cliente nunca ve costo ni margen; el e2e recorre las claves de todas las respuestas.
- **Regla 2:** terminaciones solo usa el puerto y el dominio del catálogo, sin tocar sus tablas. Lo fija un test de arquitectura (T019).
- **Reglas 3 a 6 y H1–H19:** se cumplen.
- **H1 parcial:** la web no sugiere los ambientes del diseño (texto libre).
- **H18:** hueco declarado.

## Requisitos no funcionales y constitución
| Requisito | Estado | Nota |
|-----------|--------|------|
| Visibilidad en el backend | ✅ | Seis perfiles más dos contactos y el Diseñador no asignado |
| Auditoría | ✅ | Una fila por acción con IP; transiciones en `cambios_seleccion` |
| Montos exactos | ✅ | Decimal; serializadores de los dos módulos |
| Mobile-first | ✅ | Playwright en celular |
| Constitución VIII | ⚠️ justificado | N-063: variables de entorno hasta la 020 |

## Desviaciones y pendientes
- **Sin resolver, declarado en N-057:**
  - una venta en una obra cancelada no entra en la liquidación;
  - los recibos de venta no se anulan;
  - la Arquitecta no elige en nombre del cliente;
  - no hay vista global de pendientes.
- **Riesgos bajos documentados:**
  - el barrido avisa "a lo sumo una vez" (si el envío falla, no se reintenta; igual que la 008);
  - no hay recordatorios con la obra suspendida;
  - el evento de Google Calendar no lleva lugar ni lista;
  - un reintento del alta con otras opciones devuelve la selección original;
  - la lista de ventas filtra por fecha de alta.
- **Para revisar:** el apoyo e2e `obraConCliente()` espera a que el presupuesto quede quieto. Hay un efecto asíncrono de la 004 o la 005 que no se identificó.

## Ejecución de tests
```
backend  unit 1210/1210; lint sin errores (3 avisos previos); prettier limpio
backend  e2e completo antes de T019: 1232/1232 en 140 archivos; después de T019, los e2e
         de terminaciones, catalogo-estudio, google, materiales, openapi, contrato y permisos: 163/163
backend  e2e completo después de T019: 1234/1235. El único fallo es un test que daba
         por existente la fila de permiso, que semilla.e2e-spec borra. Se corrigió y
         terminaciones-eleccion, semilla y terminaciones-migracion dan 24/24
web      unit 365/365; typecheck, lint y build OK
web      playwright terminaciones.spec.ts: 2/2 seguidas antes de T019, 1/1 después;
         agenda y gastos-cliente 5/5; materiales OK
```
