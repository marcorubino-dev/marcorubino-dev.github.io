# Marco Rubino — WordPress Developer

Repositorio de la versión estática publicada de [marcodeveloper.online](https://marcodeveloper.online/).

El sitio funciona como punto de entrada comercial de **Marco WordPress Solutions (MWS)**: desarrollo, soporte técnico y resolución de problemas en WordPress y WooCommerce. La propuesta prioriza intervenciones verificables, criterio técnico y cambios acotados.

## Propuesta profesional

- **Soporte y diagnóstico:** análisis de errores, conflictos y comportamientos inesperados.
- **WooCommerce:** catálogo, productos, carrito, checkout y personalizaciones.
- **Desarrollo técnico:** funcionalidades, integraciones y mejoras específicas.
- **Colaboración con agencias:** apoyo técnico externo y trabajo white-label.

Método de trabajo: **Observar → Aislar → Diagnosticar → Corregir → Verificar**.

## Demos y soluciones

La estrategia de presentación evoluciona desde una galería de sitios realizados hacia **demos funcionales que muestran soluciones concretas**. Cada demo debe permitir explorar una experiencia realista y, cuando corresponda, enlazar a su repositorio de código.

Los proyectos independientes se mantienen separados del contenido exportado de WordPress. El micrositio de Traslasierra Tango es un ejemplo de este tipo de recurso.

## Estructura del repositorio

- Sección independiente `/desarrollo/` para presentar herramientas, plugins y proyectos técnicos con enlaces a ambos perfiles GitHub.
- Página `/soluciones/` para demos, experiencias web y casos aplicados.
- Casos de desarrollo independientes bajo `/casos/`, con alcance, contexto técnico y enlaces de contacto.
- Sitio principal y páginas comerciales en español e inglés.
- Páginas de colaboración para agencias en Argentina, España y Estados Unidos.
- Formularios y recursos de contacto.
- Micrositios y demos independientes.
- Recursos estáticos exportados desde WordPress.

## Publicación

El sitio se publica mediante **GitHub Pages** desde la rama `main`, utilizando el dominio personalizado configurado en `CNAME`.

La mayor parte del HTML del sitio principal proviene de una exportación estática de WordPress. El sitio WordPress de origen es la fuente de verdad para el contenido y el diseño de esas páginas.

### Criterio para realizar cambios

1. Identificar si el archivo pertenece a la exportación de WordPress o a un recurso independiente.
2. Para cambios de contenido o diseño del sitio principal, modificar la fuente correspondiente en WordPress y volver a exportar.
3. Evitar editar directamente HTML generado cuando el cambio deba persistir en futuras exportaciones.
4. Mantener los micrositios, demos y documentación independiente bajo control del repositorio.
5. Comprobar rutas, navegación, formularios y visualización responsive antes de publicar.

## Verificaciones antes de integrar cambios

- Rutas relativas, enlaces internos y enlaces externos.
- Carga de CSS, JavaScript e imágenes.
- Navegación entre idiomas.
- Comportamiento real de formularios y servicios externos.
- Visualización en escritorio y dispositivos móviles.
- Coherencia entre la propuesta comercial, los servicios y las demos publicadas.

## Contacto

- **Sitio:** [marcodeveloper.online](https://marcodeveloper.online/)
- **LinkedIn:** [Marco Rubino](https://www.linkedin.com/in/marco-rubino19/)
- **GitHub:** [marcorubino-dev](https://github.com/marcorubino-dev)
- **Laboratorio de demos:** [MR-Web Lab](https://github.com/mrubino17/MR-Web-Lab)

---

*WordPress que funciona. Problemas que se resuelven.*
