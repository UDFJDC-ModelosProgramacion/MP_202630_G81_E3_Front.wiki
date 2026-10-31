# HU-04: Consultar el perfil e historial del adoptante

Como usuario quiero ver la información de un adoptante junto con todas sus adopciones, para evaluar su trayectoria antes de aprobar una nueva solicitud.

- El listado muestra a los adoptantes en tarjetas con su nombre y teléfono. Cada tarjeta enlaza a su perfil.
- El perfil muestra nombre, teléfono y la lista de sus adopciones, cada una con fecha (formato `dd/mm/aaaa`) y estado.
- Si el adoptante no tiene adopciones, muestra el mensaje "Este adoptante aún no tiene adopciones".
- Si el adoptante no existe (el back responde 404) o el `id` de la URL no es numérico, muestra "Adoptante no encontrado". Con un `id` no numérico no se hace ninguna petición al back.
- Un adoptante con adopciones registradas no se puede eliminar: el botón "Eliminar adoptante" informa el motivo y no llama al back.
- Un adoptante sin adopciones se elimina (`DELETE /adopters/{id}`) tras confirmar, y la página vuelve al listado. Si el back rechaza el borrado con 400 o 412, se muestra el mismo motivo.
- Si la carga del listado o del perfil falla, se muestra el error con un botón para reintentar.
- Los datos del back se insertan como texto, no como HTML.


## Pruebas

Pruebas con Vitest en `tests/`: `adoptersApi.test.js`, `adopterList.test.js`, `adopterProfile.test.js` y `adoptersPage.test.js`. Cubren la API, las tarjetas, el perfil con y sin adopciones, el 404, la eliminación permitida y la bloqueada, y el flujo completo de la página.