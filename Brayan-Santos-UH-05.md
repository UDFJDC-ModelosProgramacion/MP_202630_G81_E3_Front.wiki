# HU-05: Recibir notificaciones del refugio
Como usuario quiero recibir notificaciones sobre el avance de mi proceso de adopción (aprobación, seguimiento, eventos), para estar informado de todas las novedades sin tener que consultar al refugio.

## Pull request branch
<img width="677" height="107" alt="image" src="https://github.com/user-attachments/assets/c70852f8-faae-4f8b-a553-91acc6abb106" />

## Pull request develop to main
<img width="705" height="106" alt="image" src="https://github.com/user-attachments/assets/0867f47a-cebd-4925-b283-1a0b9696fce8" />


- Listado de notificaciones de un refugio: `notifications.html?shelter=<id>`
- Detalle de una notificación: `notifications.html?shelter=<id>&notification=<id>`

Si la URL no trae un `shelter` numérico, la página muestra "Falta el refugio" y no hace ninguna petición al back.

- Muestra las notificaciones del refugio de la más reciente a la más antigua, cada una con su contenido y su fecha (formato `dd/mm/aaaa`). Las que no tienen una fecha válida van al final.
- Cada notificación del listado enlaza a su detalle.
- El detalle muestra el contenido y la fecha de la notificación (`GET /shelters/{shelterId}/notifications/{notificationId}`) y un enlace para volver al listado.
- Las notificaciones son un registro histórico: la página no ofrece ninguna acción para editarlas, y el detalle lo indica con una nota.
- Si no hay notificaciones, muestra el mensaje "No tienes notificaciones".
- Si la notificación no existe (el back responde 404) o el id de la URL no es numérico, muestra "Notificación no encontrada". Con un id no numérico no se hace ninguna petición al back.
- Si la carga del listado o del detalle falla, muestra el error con un botón para reintentar.
- El contenido de las notificaciones se inserta como texto, no como HTML.

## Pruebas

Pruebas con Vitest en `tests/`: `notificationsApi.test.js`, `notificationList.test.js`, `notificationDetail.test.js` y `notificationsPage.test.js`. Cubren la API, el orden y el formato de fecha, el estado vacío, el detalle, el 404 y el flujo completo de la página.