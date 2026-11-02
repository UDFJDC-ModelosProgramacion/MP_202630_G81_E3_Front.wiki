## Consultar los refugios por ciudad (HU01)

Implementa en el front la HU01: el usuario puede ver el listado de refugios registrados, filtrarlo por ciudad y consultar la información de cada refugio para encontrar uno cercano donde conocer y adoptar una mascota.

## Descripción

* `shelters.html`: estructura de la página de refugios, integrada con el encabezado del proyecto.
* `sheltersPage.js`: lógica de la página. Consulta los refugios en la API, gestiona el filtro por ciudad y la selección de un refugio.
* `shelterList.js`: tarjetas de refugios con nombre, ciudad y número de mascotas.
* `shelterDetail.js`: detalle de un refugio con su nombre, ciudad, mascotas, veterinarios y eventos.
* `cityFilter.js`: selector de ciudad construido con las ciudades de los refugios registrados, y opción para volver a ver todos.
* `sheltersApi.js`: llamadas a `/shelters`, `/shelters?city={ciudad}` y `/shelters/{id}` sobre el cliente HTTP existente.
* `shelters-main.js`: punto de entrada que inicializa la página.
* `shelters.css`: estilos de las tarjetas, el filtro y el detalle, basados en los tokens de diseño del proyecto.
* `config.js` y `main.js`: se agrega el enlace a Refugios en `NAV_LINKS`.
* Pruebas (`tests/`): `sheltersPage`, `shelterList`, `shelterDetail`, `cityFilter`, `sheltersApi` y `sheltersMain`, para el pipeline de Jenkins.

## Criterios de aceptación implementados

1. **Listar todos los refugios:** al entrar a la sección sin seleccionar ciudad, se muestran todos los refugios con su nombre, ciudad y número de mascotas.
2. **Filtrar por ciudad:** al elegir una ciudad, se muestran únicamente los refugios ubicados en ella.
3. **Ciudad sin refugios:** se muestra un mensaje indicando que no hay refugios registrados en esa ciudad, con la opción de ver todos los refugios.
4. **Consultar un refugio:** al seleccionar un refugio, se muestra su información: nombre, ciudad, mascotas, veterinarios y eventos.
5. **Refugio inexistente:** se muestra el mensaje "Refugio no encontrado".

Además se contemplan los estados de carga, vacío y error al consultar la API, con opción de reintentar.

## Pruebas

Se agregan pruebas Vitest para cada capa, ejecutadas por el pipeline de Jenkins:

`sheltersPage`, `shelterList`, `shelterDetail`, `cityFilter`, `sheltersApi` y `sheltersMain`.

# Pull request to Develop
<img width="670" height="102" alt="imagen" src="https://github.com/user-attachments/assets/330d4d82-e6c8-4fb3-ae89-a72ae36ce7e0" />

# Pull request to Main
<img width="687" height="102" alt="imagen" src="https://github.com/user-attachments/assets/02ede29f-5130-4ad2-b760-eafd51c0b3f8" />

