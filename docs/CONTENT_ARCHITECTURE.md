# Arquitectura de contenido y mantenimiento

## 1. Dos capas de trabajo

Este repositorio combina dos tipos de activos que deben tratarse de forma distinta.

### Sitio comercial exportado desde WordPress

Incluye la página principal, páginas de servicios, páginas para agencias y contacto. Su fuente editable es la instalación WordPress de origen; los archivos estáticos publicados son una exportación.

**Regla:** los cambios persistentes de contenido o diseño se realizan en WordPress y luego se exportan. No parchear el HTML exportado como solución permanente.

### Recursos independientes

Incluye micrositios, demos y documentación mantenidos directamente en Git. Pueden evolucionar de forma independiente, siempre que sus rutas y recursos estén comprobados.

## 2. Separación de responsabilidades

- **MWS:** propuesta comercial de desarrollo y soporte técnico WordPress/WooCommerce.
- **MR-Web Lab:** demostraciones funcionales de soluciones digitales y capacidades de implementación.
- **Repositorios de producto:** contienen el código y la documentación técnica de cada demo cuando existe un repositorio propio.

Una demo conceptual no debe presentarse como una implementación productiva ni como un proyecto WordPress/WooCommerce si no lo es.

## 3. Criterios de calidad

Antes de publicar una modificación:

- Confirmar que los enlaces y rutas funcionan desde GitHub Pages.
- Verificar navegación con teclado y estados de foco.
- Revisar responsive en móvil y escritorio.
- Comprobar que formularios y CTA ejecutan la acción que anuncian.
- No publicar métricas, testimonios, capacidades o resultados que no estén verificados.
- Evitar interacciones decorativas que aparenten funcionalidades inexistentes.
- Mantener el contenido claro, específico y coherente con el servicio ofrecido.

## 4. Flujo de publicación

1. Identificar la capa y la fuente de verdad del archivo.
2. Realizar el cambio en la fuente correspondiente.
3. Revisar el diff para detectar modificaciones accidentales.
4. Comprobar enlaces, recursos y comportamiento afectado.
5. Publicar y verificar la versión desplegada.

## 5. Principio rector

Cada página, demo o componente debe ayudar a entender una capacidad concreta, resolver una necesidad o facilitar el siguiente paso. No agregar elementos solo para aparentar actividad o sofisticación.
