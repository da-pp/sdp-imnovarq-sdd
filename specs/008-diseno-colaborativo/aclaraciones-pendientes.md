# Spec 008: preguntas para `/sdd-clarify` (preparadas el 16/12, sin responder)

La spec está **En revisión** y sin marcas abiertas, pero al leerla con lo que ya existe (005, 007) quedan estas dudas. Cada una trae la opción que recomiendo; nada de esto se aplicó a la spec.

1. **¿De dónde salen los ambientes del diseño?** (CA-1.1, CA-1.2, CA-2.2)
   - **Recomendado:** los del checklist de la obra (005, que ya vienen del relevamiento). El Diseñador no crea ambientes; si falta uno, lo agrega la Arquitecta en el checklist.
   - Alternativa: el Diseñador escribe el nombre del ambiente libremente (rompe el control de CA-2.2).

2. **Tamaños y formatos de archivo.** (CA-1.1, CA-1.4)
   - **Recomendado:** por tus, como las fotos de la 007. Imágenes (JPEG, PNG, WebP) y PDF hasta 25 MB; modelos (DWG, DXF, SKP) hasta 200 MB, solo descarga. Hasta 30 archivos por versión.
   - Alternativa: un único límite de 50 MB para todo.

3. **Recordatorio de 3 días sin respuesta.** (CA-6.5)
   - **Recomendado:** 3 días corridos desde que la versión queda publicada o lista para aprobar; un solo recordatorio por versión al cliente, con aviso a la Arquitecta. Parámetro de entorno hasta la 020.
   - Alternativa: días hábiles, repitiendo cada 3 días.

4. **Comentarios internos de la Arquitecta y observaciones del cliente.** (CA-2.1, CA-4.1 a 4.3)
   - **Recomendado:** los comentarios de la v1 sin liberar los ven solo Arquitecta y Diseñador. El cliente puede devolver una observación `Corregido` a `Pendiente` con un comentario (no solo aprobarla).
   - Alternativa: el cliente solo aprueba; si no le gusta, abre un marcador nuevo.

5. **Chat y Documentos todavía no existen (016, 017).** (RF-7, CA-6.4)
   - **Recomendado:** la 008 emite `diseno.ambiente-aprobado` y `diseno.cerrado` por el outbox, con puertos nulos para el chat y el archivado (como hizo la 005 con Documentos). La 016 y la 017 los consumen cuando lleguen.
   - Alternativa: posponer RF-7 y CA-6.4 a esas specs y sacarlos de la 008.

Respuestas tentativas que no pregunto (se toman por defecto salvo que digas otra cosa): el sello y el deslizar reutilizan los de la 004/007; la comparación con deslizador es solo para imágenes y PDF de una página por vez; las fotos de RF-9 son las de la galería de la 007 (ya las ve el Diseñador desde la pestaña Fotos).
