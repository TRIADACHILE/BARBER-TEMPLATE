# Desarrollo de la plantilla de barbería

Consulta el [mapa del proyecto](README.md) y el [alcance de seguridad](SECURITY.md). El sitio se publica desde la raíz en GitHub Pages. Los scripts clásicos se cargan en el orden definido en [index.html](index.html), incluido el cliente externo de Supabase.

## Convenciones

- Usa el estado de la aplicación y sus funciones de renderizado. Conserva el foco y la posición de desplazamiento al actualizar la vista.
- Escapa el contenido dinámico con `esc()`. Mantén los eventos delegados mediante `data-act` y `data-arg`.
- Usa las variables de tema y de marca. Los colores de las paletas se declaran en `data.js` y las variables de marca en `brand.css`.
- Mantén los datos de prueba en `data.js` y las operaciones remotas en `supabase.js`. Evita datos de clientes en capturas o archivos de ejemplo.

## Comprobación local

Sirve la carpeta en la dirección de desarrollo del README. Revisa inicio, sitio, reservas, cursos y CRM en escritorio y móvil. Comprueba la consola y prueba los envíos únicamente con un entorno autorizado.
