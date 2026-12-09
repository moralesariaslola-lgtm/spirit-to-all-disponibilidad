# Spirit to All — regla de publicación y documentación

## Obligatorio en cada actualización
La propietaria ha solicitado que el manual se actualice siempre que se realice una actualización de la aplicación.

Antes de finalizar cualquier cambio o publicar una nueva versión:
1. Revisar qué funciones, rutas, botones, permisos, mensajes, comportamiento y soluciones de incidencias cambian.
2. Actualizar el manual protegido en Supabase (tabla public.sta_manual_privado, registro manual_spirit). Mantener las dos representaciones: contenido.html (secciones y buscador) y contenido.temas (respuestas del asistente del manual). No publicar su contenido privado en este repositorio.
3. Revisar las ilustraciones afectadas; si siguen siendo orientativas, indicarlo. No inventar capacidades ni afirmar entrega push o seguridad no comprobadas.
4. Actualizar contenido.version_app a la misma versión que version.json y el meta sta-build, contenido.revisado_en a la fecha de revisión, la etiqueta visible y actualizado_en. Si no cambia ninguna instrucción, revisar y registrar igualmente que la versión fue comprobada.
5. Validar que el manual se obtiene mediante obtener_manual_spirit para una cuenta aprobada, que las secciones de temas existen, que el buscador encuentra las nuevas funciones y que se mantiene la protección de acceso. Comprobar publicación y documentar las limitaciones de las pruebas.
6. No marcar el manual como revisado si no se ha contrastado con el cambio real. Si no se puede actualizar, comunicarlo como pendiente; la interfaz advertirá de un manual anterior.

Esta regla se aplica a cambios de interfaz, backend y permisos. Es parte del criterio de finalización, no una tarea opcional. No sustituir el manual protegido por un archivo público.
