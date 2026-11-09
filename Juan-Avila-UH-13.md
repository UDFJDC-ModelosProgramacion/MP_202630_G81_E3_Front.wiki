## HU‐13: Consultar la raza de una mascota

Como usuario quiero ver el nombre y la descripción de la raza de una mascota para conocer sus características generales y saber si se ajusta a lo que busco.

### Pull request branch

<img width="848" height="86" alt="image" src="https://github.com/user-attachments/assets/b861644c-7396-4964-b899-50ecacfdbd23" />

### Pull request develop to main

<img width="715" height="99" alt="image" src="https://github.com/user-attachments/assets/bfbc99d3-202e-4dc0-8ddb-890741584f8f" />

- Raza de una mascota: `raza.html?petId=<id>`
- Se abre desde el detalle de la mascota en `pets.html` (y en `disponibles.html`) con el botón «Ver raza».

Si la URL no trae un `petId` numérico, la página muestra "Falta la mascota" y no hace ninguna petición al back.

- Muestra el nombre y la descripción de la raza (`GET /pets/{petId}/breed`) y, en el título, el nombre de la mascota («Raza de Luna»), obtenido con `GET /pets/{id}`.
- Si la raza no tiene nombre o descripción, se muestran los textos "Raza sin nombre" y "Esta raza aún no tiene una descripción registrada.".
- Si la mascota existe pero no tiene raza (el back responde 404 en `/breed`), muestra "Esta mascota aún no tiene raza registrada".
- Si la mascota no existe (el back responde 404 también en `/pets/{id}`), muestra "Mascota no encontrada". La página distingue ambos casos consultando las dos rutas.
- Si la carga falla, muestra el error con un botón para reintentar.
- El contenido de la raza se inserta como texto, no como HTML.

### Pruebas

Pruebas con Vitest en `tests/`: `petBreedApi.test.js` y `petBreedPage.test.js`. Cubren la API, la tarjeta de raza con sus textos por defecto, los casos con raza, sin raza y mascota inexistente, el error con reintento, la validación del `petId` y el flujo completo de la página. Las pruebas manuales están en `docs/pruebas-manuales.md`.