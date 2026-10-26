## Calificar mi experiencia de adopción
Implementa en el front la HU-06: el adoptante puede crear una reseña con comentario y calificación sobre su adopción, y ver las reseñas existentes de esa adopción.
### Descripción
- reviewsApi.js: cliente para GET y POST /adoptions/{adoptionId}/reviews. La calificación se envía como String, como espera ReviewDTO.
- reviewForm.js: formulario con validación en el cliente. El comentario es obligatorio y admite hasta 255 caracteres (límite de la columna por defecto de JPA). La calificación es obligatoria, de 1 a 5. Incluye estados de envío, éxito y error.
- reviewList.js: lista de reseñas con estrellas y estado vacío. Los comentarios se insertan como texto, no como HTML.
- reviews.js, reviews.html, reviews.css: nueva página reviews.html?adoption=ID, que carga las reseñas, publica una nueva y actualiza la lista sin recargar. - Con una URL sin adopción válida muestra un aviso y no llama al back.
- Pruebas con Vitest para la API, el formulario, la lista y la página.
## Pull request to develop
<img width="906" height="60" alt="image" src="https://github.com/user-attachments/assets/a7dc9882-c375-4bce-ba15-4a69b8b5f2cc" />

## Pul request to main
<img width="929" height="114" alt="image" src="https://github.com/user-attachments/assets/2c0eacfd-2a9c-44f3-b804-fff202645b1c" />
