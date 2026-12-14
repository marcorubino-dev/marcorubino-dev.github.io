# SEO técnico — Auditoría de recursos publicados

**Alcance:** revisión estática del repositorio en la rama `main`. Esta auditoría identifica inconsistencias en los archivos disponibles; no sustituye una validación en Google Search Console, rastreo HTTP completo ni inspección de la configuración del WordPress de origen.

## Hallazgos

### 1. `llms.txt` contiene contenido ajeno a la propuesta actual

El archivo incluye referencias a entradas genéricas de blogging, `Hello world!`, categorías sin valor comercial y páginas en inglés con textos de plantilla como About, Services y Pricing.

Esto contradice la propuesta vigente de MWS: soporte técnico WordPress/WooCommerce, diagnóstico, correcciones, desarrollo e integración con agencias. También omite la distinción entre MWS y MR-Web Lab.

**Acción recomendada:** revisar la configuración y el contenido que genera All in One SEO en WordPress. Regenerar y exportar `llms.txt` desde la fuente. No mantener una edición manual en el archivo exportado si el plugin lo sobrescribe.

### 2. El sitemap no refleja todos los recursos públicos

`page-sitemap.xml` enumera la home, contacto y páginas comerciales, pero no incluye el micrositio `/traslasierra-tango/`.

Antes de incorporarlo, confirmar que el micrositio debe indexarse bajo el dominio principal y que su canonical apunta a la URL esperada. Si se confirma, añadir sus versiones idiomáticas al sitemap correspondiente y comprobar que no se dupliquen URLs.

### 3. Alternativas de idioma inconsistentes

La home en inglés declara alternates `hreflang` para inglés y español. Las páginas de agencias tienen canonical y metadatos propios, pero no se observan declaraciones equivalentes en el HTML revisado. Sus selectores de idioma enlazan a páginas de otro mercado (por ejemplo, agencias Argentina/España hacia agencies US).

**Acción recomendada:** definir primero el mapa real de equivalencias lingüísticas. Solo declarar `hreflang` entre páginas que sean verdaderas alternativas de idioma, no entre páginas con mercados, precios o propuestas comerciales distintos. Mantener canonicals autorreferentes para páginas independientes.

### 4. Robots y sitemap index

`robots.txt` permite el rastreo general, bloquea el área administrativa y declara el sitemap index. `sitemap.xml` apunta correctamente a `page-sitemap.xml`.

No se detectó una inconsistencia sintáctica evidente en estos dos archivos durante la lectura estática.

## Orden de corrección

1. Revisar en WordPress las páginas publicadas, borradores, entradas y contenido de plantilla que alimentan `llms.txt`.
2. Regenerar `llms.txt` y exportar el sitio.
3. Confirmar canonical e indexabilidad del micrositio Traslasierra Tango.
4. Definir equivalencias reales de idioma para home y páginas de agencias.
5. Regenerar sitemap y validar que incluya únicamente URLs canónicas e indexables.
6. Comprobar las URLs publicadas y su estado de indexación en Search Console.

## Criterios de aceptación

- No aparecen entradas de demostración, contenido de plantilla ni páginas inexistentes en `llms.txt`.
- La descripción de MWS coincide con los servicios realmente ofrecidos.
- Cada URL del sitemap responde correctamente y es indexable.
- Las páginas con versiones lingüísticas equivalentes declaran alternates recíprocos y coherentes.
- Las páginas independientes conservan canonical autorreferente.
- Los cambios sobreviven a una nueva exportación desde WordPress.

## Límite de esta auditoría

No se modificaron `llms.txt`, `sitemap.xml` ni `page-sitemap.xml`: son artefactos generados/exportados y deben corregirse desde su fuente para evitar que el siguiente proceso de publicación revierta los cambios.
