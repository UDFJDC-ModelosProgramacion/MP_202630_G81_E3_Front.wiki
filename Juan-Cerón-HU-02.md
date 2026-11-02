## Asignar administradores a un refugio (HU02)

Implementa en el front la HU02: el administrador puede registrarse con su nombre, correo y rol, asociarse a uno o varios refugios, y no puede eliminarse mientras tenga refugios asociados. La interfaz usa Bootstrap y consume el API REST del back.

## Descripción

* `administradores.html`: estructura de la página, integrada con el encabezado del proyecto y con Bootstrap cargado desde CDN.
* `administratorsPage.js`: lógica de la página. Consulta administradores y refugios en la API, registra, asocia y elimina administradores, y muestra los mensajes de resultado.
* `administratorForm.js`: formulario de registro (nombre, correo y rol) con validación en línea y estado de envío.
* `administratorList.js`: listado en tarjetas con los refugios asociados, formulario para asociar más refugios y botón de eliminar.
* `alert.js`: alertas Bootstrap (éxito, advertencia y error) con detalle opcional.
* `administratorService.js`: asociación a varios refugios; si una falla, las demás continúan y se resume el resultado.
* `administratorsApi.js` y `sheltersApi.js`: llamadas a `/administrators`, `/administrators/{id}/shelters/{shelterId}` y `/shelters` sobre el cliente HTTP existente.
* `validation.js` y `administratorRoles.js`: reglas de validación y roles disponibles.
* `administrators-main.js`: punto de entrada de la página.
* `bootstrap-theme.css`: adapta Bootstrap a los colores del proyecto y corrige el conflicto con la clase `.btn` existente.
* `config.js` y `main.js`: se agrega `NAV_LINKS` con el enlace a Administradores.

* Pruebas (`tests/`): administratorsPage, administratorComponents, administratorService, administratorsApi, administratorsMain, validation y main, para el pipeline de Jenkins.

## Criterios de aceptación implementados
- Registrar administrador: al enviar el formulario con nombre, correo y rol, se crea el administrador y aparece en el listado.
- Datos obligatorios: si el nombre, el correo o el rol están vacíos, se rechaza el registro y se indica qué campo no es válido.
- Correo duplicado: si el correo ya existe, se muestra el mensaje “El email ya está registrado para otro administrador”.
- Asociar refugios: el administrador selecciona uno o varios refugios y guarda la asociación; los refugios aparecen en su lista.
- Asociación repetida: si ya está asociado al refugio, se muestra el mensaje “El administrador ya está asociado con este refugio”.
- Eliminar administrador: el sistema no permite eliminarlo mientras tenga refugios asociados e informa el motivo.

# Pull request to Develop
<img width="1845" height="97" alt="imagen" src="https://github.com/user-attachments/assets/c6743598-a35d-4d01-88e6-33f205e2d486" />

# Pull request to Main
<img width="955" height="112" alt="imagen" src="https://github.com/user-attachments/assets/fd6cc6fc-ebc4-4d08-9e72-30f6f1806a6b" />
