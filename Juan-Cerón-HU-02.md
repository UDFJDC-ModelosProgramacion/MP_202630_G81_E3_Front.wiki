# Asignar administradores a un refugio

Implementa en el front la HU02: el administrador puede registrarse con su nombre, correo y rol, asociarse a uno o varios refugios, y no puede eliminarse mientras tenga refugios asociados. La interfaz está construida con Bootstrap y consume el API REST del back.

## Descripción
- `administradores.html`: estructura de la página, integrada con el encabezado del proyecto y con Bootstrap cargado desde CDN.
-`administratorsPage.js`: lógica de la página. Consulta administradores y refugios en la API, registra, asocia y elimina administradores, y muestra los mensajes de resultado.
-`administratorForm.js`: formulario de registro (nombre, correo y rol) con validación en línea y estado de envío.`
-`administratorList.js`: listado de administradores en tarjetas, con sus refugios asociados, un formulario para asociar más refugios y el botón de eliminar.
-`alert.js`: componente de alertas Bootstrap (éxito, advertencia y error) con detalle opcional.
-`administratorService.js`: lógica de asociación a varios refugios. Si una falla, las demás continúan y el resultado se resume en un mensaje.
-`administratorsApi.js` y `sheltersApi.js`: llamadas al API (`/administrators, /administrators/{id}/shelters/{shelterId}` y `/shelters`) sobre el cliente HTTP existente.
-`validation.js`: reglas de validación de los datos del administrador.
-`administratorRoles.js`: roles disponibles (Director y Coordinador).
-`administrators-main.js`: punto de entrada que inicializa la página.
-`bootstrap-theme.css`: adapta Bootstrap a los colores del proyecto y corrige el conflicto con la clase .btn existente.
-`config.js `y `main.js`: se agrega NAV_LINKS con el enlace a Administradores en la navegación compartida.
-Pruebas (`tests/`): administratorsPage, administratorComponents, administratorService, administratorsApi, administratorsMain, validation y main, para el pipeline de Jenkins.

## Criterios de aceptación implementados
Registrar administrador: al enviar el formulario con nombre, correo y rol, se crea el administrador y aparece en el listado.
Datos obligatorios: si el nombre, el correo o el rol están vacíos, se rechaza el registro y se indica qué campo no es válido.
Correo duplicado: si el correo ya existe, se muestra el mensaje “El email ya está registrado para otro administrador”.
Asociar refugios: el administrador selecciona uno o varios refugios y guarda la asociación; los refugios aparecen en su lista.
Asociación repetida: si ya está asociado al refugio, se muestra el mensaje “El administrador ya está asociado con este refugio”.
Eliminar administrador: el sistema no permite eliminarlo mientras tenga refugios asociados e informa el motivo.

# Pull request to Main
<img width="955" height="112" alt="imagen" src="https://github.com/user-attachments/assets/fd6cc6fc-ebc4-4d08-9e72-30f6f1806a6b" />
