# HU-06: Calificar mi experiencia de adopción

Como adoptante quiero crear una reseña con comentario y calificación sobre mi adopción, para compartir mi experiencia y ayudar a otras personas a decidir con confianza.

## Uso

Abrir la página con el id de la adopción:

```
reviews.html?adoption=<id>
```

Si la URL no trae un `adoption` numérico, la página muestra el aviso "Falta la adopción" y no hace ninguna petición al back.

- Carga y lista las reseñas de la adopción (`GET /adoptions/{adoptionId}/reviews`).
- Permite publicar una reseña (`POST /adoptions/{adoptionId}/reviews`) y actualiza la lista sin recargar la página.
- Valida en el cliente antes de enviar:
  - El comentario es obligatorio y admite hasta 255 caracteres.
  - La calificación es obligatoria, un entero de 1 a 5.
- Durante el envío deshabilita el botón. Al terminar muestra un mensaje de éxito y limpia el formulario; si falla, muestra el error y conserva lo escrito.
- Cada reseña muestra su comentario y su calificación en estrellas. Si no hay reseñas, muestra el estado vacío.
- Los comentarios se insertan como texto, no como HTML.
- Si la carga de reseñas falla, muestra el error con un botón para reintentar.


## Pruebas

Pruebas con Vitest en `tests/`: `reviewsApi.test.js`, `reviewForm.test.js`, `reviewList.test.js` y `reviewsPage.test.js`, con `helpers.js` como utilidades compartidas. Cubren la API, la validación, el formulario, la lista y el flujo completo de la página.