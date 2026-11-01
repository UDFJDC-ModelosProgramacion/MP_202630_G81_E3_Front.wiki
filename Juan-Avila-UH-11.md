# HU-11: Filtrar las mascotas disponibles

Como usuario quiero filtrar las mascotas disponibles por nivel de actividad, espacio requerido, tamaño, sexo y compatibilidad con niños y con otras mascotas, para encontrar la que mejor se ajuste a mi situación.

* Solo se listan mascotas con estado `AVAILABLE`.
* El usuario puede filtrar por nivel de actividad, por espacio requerido, o por ambos a la vez.
* Cuando se combinan los dos filtros, el resultado cumple ambos.
* Los filtros activos se ven como chips, y un botón "Limpiar filtros" restaura el listado de disponibles.
* Si no hay filtros seleccionados, se muestran todas las mascotas disponibles.
* Si ninguna mascota cumple los filtros, se muestra el mensaje "No hay mascotas con estos filtros".
* El listado se actualiza sin recargar la página.

## Pruebas

Pruebas con Vitest en `tests/`: `petsApi.test.js`, `petFilter.test.js` y `petsPage.test.js`. Cubren la llamada a la API filtrando por estado, la aplicación y combinación de los distintos filtros, la visualización de los chips, el funcionamiento del botón para limpiar filtros y el renderizado correcto de los mensajes cuando no hay coincidencias.

<img width="1253" height="121" alt="image" src="https://github.com/user-attachments/assets/3a19742f-9e5b-4819-b418-f8e2c3f25bfb" />

<img width="1263" height="101" alt="image" src="https://github.com/user-attachments/assets/68208b9d-3e4e-44c8-a3a5-879fa4094558" />

