## HU‐12: Consultar el historial de eventos de una mascota

Como usuario quiero ver el historial de eventos de una mascota, ordenado cronológicamente y filtrable por tipo, para conocer los hechos relevantes de su vida.

### Pull request branch

<img width="940" height="93" alt="image" src="https://github.com/user-attachments/assets/3c127392-56ec-4d16-b219-74da10897683" />

### Pull request develop to main

<img width="712" height="90" alt="image" src="https://github.com/user-attachments/assets/49e1a6e6-c043-437d-a164-f7e20dbfd063" />

- Historial de una mascota: `eventos.html?petId=<id>`
- Se abre desde el detalle de la mascota en `pets.html` (y en `disponibles.html`) con el botón «Ver historial de eventos».

Si la URL no trae un `petId` numérico, la página muestra "Falta la mascota" y no hace ninguna petición al back.

- Muestra los eventos de la mascota del más antiguo al más reciente, cada uno con su tipo, su fecha (formato "1 de septiembre de 2026") y su descripción. Los que no tienen una fecha válida van al final.
- El título muestra el nombre de la mascota («Historial de Luna»), obtenido con `GET /pets/{id}`. Si esa consulta falla, se usa el título genérico y los eventos se muestran igual.
- Los eventos se piden una sola vez con `GET /pets/{petId}/events` y el filtro se aplica en pantalla.
- Debajo del título hay un botón por cada tipo de evento presente (por ejemplo Llegada, Vacunación, Cirugía) y un botón «Todos». El botón activo se marca con `aria-pressed` y el contador indica cuántos eventos se ven.
- Los tipos conocidos (`ARRIVAL`, `VACCINATION`, `SURGERY`) se muestran traducidos; cualquier otro tipo se muestra tal cual llega.
- Si la mascota no tiene eventos, muestra el mensaje "Aún no hay eventos registrados".
- Si la mascota no existe (el back responde 404), muestra "Mascota no encontrada".
- Si la carga falla, muestra el error con un botón para reintentar.
- El contenido de los eventos se inserta como texto, no como HTML.

### Pruebas

Pruebas con Vitest en `tests/`: `petEvents.test.js`, `petEventsApi.test.js` y `petEventsPage.test.js`. Cubren el orden y las fechas inválidas, el filtro por tipo, la API, los estados de carga, vacío, 404 y error con reintento, la validación del `petId` y el flujo completo de la página. Las pruebas manuales están en `docs/pruebas-manuales.md`.