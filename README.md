# TRÍADA · Plantilla de barbería

Demostración web con cinco vistas. Inicio permite alternar entre el sitio, las reservas, los cursos y el CRM. Los controles de presentación cambian dispositivo, paleta, tema e iconos.

## Ejecutar en local

Desde la raíz ejecuta `python -m http.server 8000 --bind 127.0.0.1` y abre [la plantilla](http://127.0.0.1:8000/). Se sirve directamente con HTML, CSS y JavaScript clásico.

**Antes de probar formularios**, verifica el entorno. La aplicación carga el cliente de Supabase desde un CDN y lee [config.js](assets/js/config.js). Cuando el cliente está disponible, solicita iniciar sesión y puede enviar reservas e inscripciones al servicio configurado. Para explorar la presentación usa una copia local aislada con datos ficticios. Las imágenes que se incorporan en la interfaz se guardan en el navegador.

## Mapa de archivos

| Objetivo | Archivos |
|---|---|
| Ajustar marca, colores y componentes | [Marca](assets/css/brand.css), [tema](assets/css/theme.css) y [componentes](assets/css/components.css) |
| Editar servicios, precios y datos de demostración | [Datos](assets/js/data.js) |
| Revisar navegación y estado | [Lógica de la aplicación](assets/js/app.js) |
| Editar inicio, sitio y reservas | [Vistas principales](assets/js/app.render.js) |
| Editar cursos, CRM y eventos | [Vistas y acciones](assets/js/app.render2.js) |
| Revisar acceso y persistencia | [Cliente de Supabase](assets/js/supabase.js) y [esquemas SQL](supabase) |

## Publicación

El [flujo de GitHub Pages](.github/workflows/pages.yml) valida los scripts de `main` y publica únicamente `index.html`, los estilos y el JavaScript. [Abrir la demostración](https://triadachile.github.io/BARBER-TEMPLATE/). El repositorio es público. Revisa las [pautas de seguridad](SECURITY.md) y las [convenciones de desarrollo](AGENTS.md) antes de integrar. El SQL de ejemplo y las semillas se revisan por separado de la publicación del sitio.
