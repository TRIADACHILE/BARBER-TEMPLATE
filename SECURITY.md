# Seguridad de la plantilla de barbería

## Acceso y datos

El [cliente de Supabase](assets/js/supabase.js) admite autenticación, lectura del catálogo y registro de citas e inscripciones. La interfaz presenta un inicio de sesión cuando ese cliente se inicializa. Si el servicio no se configura, existe una presentación local con los datos de [data.js](assets/js/data.js). Mantén únicamente ejemplos ficticios en esa carpeta y en las semillas.

El control de acceso a datos debe aplicarse en el servidor. Los [esquemas](supabase/02_barberia.sql) describen políticas para catálogo, reservas, inscripciones y CRM. Para conocer el estado de una instalación hay que revisar sus políticas activas y verificar los permisos con cuentas de prueba.

## Antes de compartir una adaptación

- Conserva en el navegador únicamente la configuración publicable. Guarda claves privadas, contraseñas y credenciales de servicio fuera del repositorio.
- Prueba formularios y permisos en un entorno de ensayo. Revisa la validación de campos, la protección contra envíos automatizados y el aislamiento entre organizaciones.
- Escapa el texto dinámico y revisa las imágenes almacenadas en el navegador antes de compartir un equipo.
- Reporta los incidentes en un canal privado del equipo, sin adjuntar datos de clientes a incidencias públicas.
