# Verificación 008: Diseño colaborativo

- **Fecha:** 16/12/2026
- **Resultado global:** ⚠️ Cumple parcialmente. El backend cumple todos los RF con e2e. Faltan partes de la web (CA-1.1 notas, CA-5.1 comparar), tests que el plan promete (puertos de Documentos y chat, concurrencia) y la aprobación de la spec y el plan.

Abreviaturas: `B/` backend, `W/` web, `dis/` = `B/src/modules/diseno/`, `e2e/` = `B/test/e2e/`.

## Criterios de aceptación
| Criterio | Estado | Evidencia (test / archivo:línea / comando) |
|----------|--------|---------------------------------------------|
| CA-1.1 ambientes del checklist, título y notas | ⚠️ | Backend `dis/versiones/versiones.service.ts:203-213`; e2e `diseno-publicacion` «abre un borrador por ambiente…». La web (`W/components/diseno/diseno.tsx:207-254`) pide solo el título: no carga notas ni edita (no usa el PATCH) |
| CA-1.1b límites, 30 archivos, reanudar | ✅ | `dis/archivos/registro.ts:61-134`, `B/src/modules/archivos/subidas.ts`; e2e `diseno-publicacion` «límites por tipo…» (413, 415, 400 el archivo 31). La reanudación solo se prueba en general (`relevamientos.e2e-spec.ts:372`) |
| CA-1.2 numeración por ambiente | ✅ | `versiones.service.ts:338-346`; implícito en `apoyo/diseno.ts:211-224` (falta una aserción explícita) |
| CA-1.3 v1 por liberar; v≥2 directo | ✅ | `versiones.service.ts:346-395`, `dominio/estados.ts:16-18`; e2e «la v1 espera a la Arquitecta…» |
| CA-1.4 modelos solo descarga | ✅ | `dis/archivos/descargas.ts:50-53`, `W/components/diseno/visor.tsx:97-110`; e2e «sube imágenes, PDF y modelos…» |
| CA-2.1 internos, liberar o devolver | ✅ | `observaciones.service.ts:118,127`, `acceso.ts:95`, `versiones.service.ts:174-184`; `diseno-liberacion` y `diseno-observaciones` |
| CA-2.2 checklist incompleto, con faltantes | ✅ | `versiones.service.ts:410-415`, web `acciones.tsx:244-264`; e2e «no se libera con el checklist…» |
| CA-2.3 publica y avisa | ✅ | `versiones.service.ts:425-446`; e2e DISENO_PUBLICADO y auditoría |
| CA-3.1 marcador en imagen o página de PDF | ✅ | `dominio/archivos.ts:189-201`, `visor.tsx:156-194`; e2e página 2 de un PDF; Playwright sobre imagen |
| CA-3.2 foto de referencia | ✅ | `registro.ts:75-84` (sin EXIF), `diseno.tsx:473-483`; e2e «el hilo…» |
| CA-3.3 aviso al Diseñador | ✅ | `avisos.service.ts:149-155`; e2e DISENO_OBSERVACION |
| CA-4.1 estados | ✅ | `dominio/estados.ts:30-41`; `estados.spec.ts`, e2e «ciclo…» |
| CA-4.2 hilo y «resuelve» | ✅ | `versiones.service.ts:351-377`, `acciones.tsx:157-171`; e2e «ciclo…» y «publicar resolviendo algo ajeno…» |
| CA-4.3 aprobar o devolver la corrección | ✅ | `observaciones.service.ts:242-267`; e2e y Playwright |
| CA-5.1 comparar lado a lado o con deslizador | ⚠️ | `W/components/diseno/comparar.tsx` compara solo la primera imagen (no PDF de una página) y solo contra la versión anterior (`diseno.tsx:336-343`). Sin Playwright |
| CA-6.1 lista para aprobar | ✅ | `versiones.service.ts:495-523`; e2e y Playwright |
| CA-6.2 aprobación por ambiente, sello, IP y UA | ✅ | `aprobacion.service.ts:116-152`, `acciones.tsx:299-312`; e2e caso 1; Playwright con movimiento reducido |
| CA-6.3 cierre y condición de inicio | ✅ | `aprobacion.service.ts:73-95`, `dominio/cierre.ts`, `puertos/implementaciones.ts`; e2e casos 2 y 3. Falta el e2e de aprobaciones concurrentes (R5) |
| CA-6.4 avisos y archivado en Documentos | ⚠️ | Avisos probados. El archivado solo se infiere del evento publicado: no hay spy de `DOCUMENTOS.alAprobarDiseno` |
| CA-6.5 recordatorio a 3 días, una vez | ✅ | `avisos/barrido.ts:43-105`; `diseno-recordatorios` (3 casos) y `recordatorio.spec.ts` |
| CA-7.1–7.3 eventos para la 016 | ⚠️ | `aprobacion.service.ts:89-93`, `avisos.service.ts:238-251`; un solo `diseno.cerrado` probado. Sin doble de `CHAT_DISENO` (`alCerrar`, `alReabrir`, caso negativo) |
| CA-8.1 reabrir por adicional | ✅ | `aprobacion.service.ts:306-387`, `acciones.tsx:343-364`; e2e caso 4 |
| CA-8.2 nueva versión, historial conservado | ✅ | e2e caso 4 (dos aprobaciones) |
| CA-9.1 fotos para el Diseñador | ✅ | Galería 007; e2e `diseno-visibilidad` |

## Requisitos no funcionales
| Requisito | Estado | Evidencia |
|-----------|--------|-----------|
| Visibilidad en el backend | ✅ | `acceso.ts:77-97`, `vistas.ts:30`; `diseno-visibilidad` (6). Aserciones puntuales, sin el recorrido profundo del JSON del plan §7 |
| Auditoría | ✅ | V1_LIBERADA, V1_DEVUELTA, AMBIENTE_APROBADO y AMBIENTE_REABIERTO probadas; EXCLUIDO e INCLUIDO sin test |
| Privacidad: EXIF | ✅ | Render y adjunto sin EXIF (`sharp.metadata` en e2e). PDF y modelos conservan sus metadatos (la spec no lo pide) |
| Privacidad: logs | ✅ (revisión) | El módulo no tiene logger; `subidas.ts` y `miniaturas.processor.ts` sin datos personales |
| Mobile-first y movimiento reducido | ✅ | Playwright del cliente a 390×844 con toque y `reducedMotion` |

## Constitución
| Principio | Estado | Nota |
|-----------|--------|------|
| I. Flujo desde el pago | ✅ | El Playwright pasa por la seña |
| II. Visibilidad | ✅ | 403 Adm y Cont; 404 otro Diseñador u otro cliente |
| III. La Arquitecta aprueba | ✅ | `estados.ts:20-22,47-50` |
| IV. Trazabilidad | ✅ | Con una salvedad: descartar un borrador que nunca se publicó borra su historial (`versiones.service.ts:296`) |
| V. API primero | ✅ | OpenAPI (T018) y su e2e |
| VI. Ids del cliente | ✅ | Versión, marcador, mensaje y adjunto |
| VII. Contexto argentino | ✅ | Cron en hora de Buenos Aires |
| VIII. Configurable | ⚠️ | `DISENO_*` por entorno hasta la 020 (plan §10); la web repite los límites (`W/lib/diseno.ts:96-98`) |
| IX. Almacenamiento intercambiable | ✅ | `guardarDesdeRuta` y `abrir` en local y Drive; sin unit nuevo |
| X. Simple e identidad | ✅ | Chinches de 44 px, sello, lenguaje llano |
| XI. Calidad | ⚠️ | Faltan tests del plan: concurrencia, dobles de chat y Documentos, comparar en Playwright, unit del almacenamiento |
| Gobierno | ❌ | Spec «En revisión» y plan «Borrador», con S1–S9 y H1–H7 por confirmar (N-028) |

## Tareas pendientes / desviaciones
- T022 vive en `W/components/diseno/*` y no en `app/(estudio)/obras/[id]/diseno/`; la subida, en `components/diseno/archivos.ts`.
- Los PDF no se guardan por streaming (solo los modelos); el plan §12 dice lo contrario.
- El Playwright no publica la v2 con «resuelve» ni compara.
- Fuera de la spec: «Sin diseño» (excluir e incluir, H1), 409 al quitar el Diseñador (H6), el barrido no recuerda en obras suspendidas.
- Posible bug: la huella de reanudación de la foto de referencia no incluye `archivoId` (`W/components/diseno/archivos.ts:83`), y al retomar una subida vieja el marcador daría 400.
- La web ofrece marcar y responder al contacto Solo lectura; el backend responde 403.
- tus acepta hasta 200 MB con largo diferido en cualquier entidad antes de rechazar al terminar.
- `respondioElCliente` cuenta respuestas de versiones viejas del ambiente (H3 dice «de esa versión»). El checklist se revisa fuera de la transacción al liberar.
- Rótulos: el Playwright cita RF corridos, `comparar.tsx` cita un CA-5.2 inexistente y el e2e del equipo dice H7 en lugar de H6.

## Ejecución de tests
```
Backend:  npm run lint · prettier --check · typecheck            OK
          vitest run (unit)                                      592/592
          vitest e2e completa                                    938/939 → fallo 403/400 corregido (d3842c0); e2e de diseño 20/20 después
          vitest run src/modules/diseno … (verificador)          78/78
Web:      lint · prettier · build                                OK
          vitest run                                             185/185
          playwright (14 specs, en lotes por el limitador)       76/76 (diseno.spec 6/6)
```

## Después de las correcciones (T028–T034, 16/12)
| Hallazgo | Estado | Evidencia |
|----------|--------|-----------|
| CA-1.1 notas y edición en la web | ✅ | `W/components/diseno/diseno.tsx` (`NuevaVersion` con notas), `acciones.tsx` (`Borrador`, PATCH con `version`); Playwright carga notas en la v2 |
| CA-5.1 comparar | ✅ | `comparar.tsx` (imagen o página 1 del PDF), selector «Comparar con»; Playwright compara v1 y v2 con el deslizador |
| CA-6.4 y RF-7, dobles de los puertos | ✅ | `diseno-aprobacion`: spies de `DOCUMENTOS.alAprobarDiseno` (con `archivoIds`) y `CHAT_DISENO.alCerrar` y `alReabrir`, con el caso negativo |
| Concurrencia (R5) | ✅ | `diseno-aprobacion` «dos aprobaciones a la vez…»: un solo `diseno.cerrado` |
| Contacto Solo lectura en la web | ✅ | `puedeEscribir` en el resumen (`diseno-visibilidad`); la web oculta las acciones |
| Huella de reanudación del adjunto | ✅ | `W/components/diseno/archivos.ts` incluye `archivoId` |
| Checklist al liberar | ✅ | Revisado dentro de la transacción, después de los bloqueos |
| **Bug nuevo encontrado:** un borrador de v2 se trataba como primera propuesta | ✅ | `primera` sale de las versiones publicadas del ambiente; el Playwright publica la v2 directo al cliente con «Esta versión corrige» |
| H3, recordatorio | Documentado | Cualquier respuesta del cliente en el ambiente cuenta (plan §12) |
| Gobierno: spec y plan sin aprobar | ✅ | Aprobados por el usuario el 17/12, tras la clarificación |
| Pendientes menores | Abiertos | Unit de `guardarDesdeRuta`, recorrido profundo del JSON del cliente, tus con largo diferido hasta 200 MB, auditoría de excluir e incluir sin test |

```
Backend:  lint (1 aviso previo) · prettier · typecheck OK · unit 592/592 · e2e 940/940
Web:      lint · prettier · build OK · unit 185/185 · Playwright 77/77 (en lotes de dos por el limitador)
```
