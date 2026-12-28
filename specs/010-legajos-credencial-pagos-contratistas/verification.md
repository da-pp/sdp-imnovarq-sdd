# Verificación 010: Legajos, credencial QR y pagos a contratistas

- **Fecha:** 2026-12-28 (modo automático)
- **Resultado global:** ✅ Cumple. El verificador dio "cumple con observaciones": 29 de 30 CA, con CA-1.2 parcial porque la compresión en el celular solo la cubre Playwright, que pasó (ver abajo). Los riesgos 1–5 que señaló se corrigieron en T033.

## Criterios de aceptación
| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| CA-1.1 | ✅ | `legajos/legajos/legajos.service.ts` (edición; teléfono en la cuenta); e2e `legajos`; unit `completitud.spec.ts` |
| CA-1.1b | ✅ | `common/validacion/cbu.ts` (dígitos verificadores, mensaje sin el valor); espejo en `web/lib/legajos.ts`; unit `cbu.spec.ts` y `legajos.test.ts`; e2e `legajos` |
| CA-1.2 | ✅ | tus `legajo-documento` (PDF o imagen sin EXIF) y documento actual versionado; e2e `legajos-documentos`; la compresión en el celular la cubre Playwright `legajos.spec.ts` |
| CA-1.3 | ✅ | `HabilitacionContratistaReal`; guardas de enviar, reasignar y candidatos por gremio; e2e `legajos-habilitacion` |
| CA-1.4 | ✅ | Completitud del diseñador; e2e `legajos`, `legajos-documentos` |
| CA-1.5 | ✅ | Iniciar no consulta la habilitación; Gantt con motivo; e2e `legajos-habilitacion`; Playwright (aviso "Legajo incompleto") |
| CA-1.6 | ✅ | `GET /legajos?pendientes`; e2e `legajos` |
| CA-1.7 | ✅ | `vistas.ts` (las claves sensibles no se mandan); e2e `legajos-visibilidad` (recorrido profundo) |
| CA-2.1, 2.2 | ✅ | Ayudantes sin cuenta, solo ART; e2e `legajos-documentos` |
| CA-3.1 | ✅ | Barrido diario a las 8 h con marcas condicionales; e2e `legajos-vencimientos`; unit `vencimientos.spec.ts` |
| CA-3.2 | ✅ | Aviso a las Arquitectas sin reasignar nada (T033: todas las activas; también tareas sin turnos); e2e `legajos-vencimientos` |
| CA-4.1, 4.2 | ✅ | `mi-legajo` (solo nombre de fantasía); cambios de CBU pendientes hasta que Administración resuelve; e2e `legajos-cbu` |
| CA-5.1–5.3 | ✅ | `metricas.ts` compartida con candidatos; calificación solo para la Arquitecta; foto en la galería; e2e `legajos-historial`, `legajos-visibilidad` |
| CA-6.1, 6.2 | ✅ | `/mi-credencial`; e2e `credenciales`; Playwright en celular |
| CA-7.1, 7.1b, 7.2 | ✅ | Página pública con 4 claves, `no-store` y `noindex`; habilitado hoy; token con hash y cifrado; revocar, reemitir, bajas; e2e `credenciales` (T033: límite propio para el QR público) |
| CA-8.1–8.5 | ✅ | `pagos-contratistas/pagos`; `marcarPagadas`; `FOR UPDATE`; idempotencia; e2e `pagos-contratistas` (T033: tarea sin monto da 400) |
| CA-9.1, 9.2 | ✅ | Anticipos y descuentos; unit `descuentos.spec.ts`; e2e `pagos-contratistas` |
| CA-10.1 | ✅ | `/mis-cobros` con reparto por tarea; e2e `mis-cobros`; Playwright |

## Reglas de negocio
Las 7 se cumplen: habilitación al asignar, solo se paga lo aprobado, CBU confirmado por Administración, alta por Sis, datos sensibles solo para Administración y el titular (auditoría enmascarada), pesos y tareas completas, avisos solo por email. Evidencia en el informe del verificador y en el e2e `legajos-visibilidad`.

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Visibilidad en el backend | ✅ | Proyecciones más la matriz; `test/arquitectura/serializadores.spec.ts` |
| Auditoría | ✅ | 13 acciones nuevas, con aserciones en los e2e |
| Montos exactos | ✅ | Decimal en el backend; centavos en la web |
| Datos sensibles fuera de logs, outbox y emails | ✅ | e2e `legajos-visibilidad` (espía del Logger, outbox, notificador) |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I–VII, IX–XI | ✅ | Ver el informe del verificador. |
| VIII | ⚠️ justificado | Días de aviso y tamaño de archivo por variable de entorno hasta la 020 (plan §11). |

## Tareas pendientes y desviaciones
- No queda ninguna tarea pendiente (T001–T033).
- T033 corrigió los riesgos 1–5 del verificador.
- Queda sin cambiar el riesgo 6: el diseñador puede editar nombre y apellido con `PATCH /yo`. Viene de la 001 y no afecta ningún CA.
- Desviaciones del plan: ver plan §12 y DECISIONES N-033 a N-041.

## Ejecución de tests
```
backend  unit 826/826; lint sin errores (3 avisos previos de otros archivos); prettier limpio
backend  e2e completo: 1058/1061; los 3 fallos pasan corridos solos
         (2 de clientes-ficha por choque de datos en paralelo, ya visto en la 009;
          1 timeout de 5 s en materiales-pedidos por carga)
backend  e2e de la 010 después de T033: legajos*, credenciales, pagos-contratistas, mis-cobros: 74/74
web      unit 247/247; lint y build OK
web      playwright legajos.spec.ts 9/9 (dos corridas seguidas); materiales 7/7 y tareas 7/7 por separado
         (juntos chocan con el límite de 300 pedidos por minuto del backend de desarrollo)
```
