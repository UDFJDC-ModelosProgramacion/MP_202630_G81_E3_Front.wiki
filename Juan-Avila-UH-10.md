# Presentar el listado de las mascotas del refugio

Implementa en el front la HU10: el usuario puede visualizar todas las mascotas registradas en el refugio, consultar sus características principales y acceder al detalle de cada mascota.

## Descripción

- **petsPage.js:** lógica de la página para consultar las mascotas de la API, generar el listado de tarjetas y gestionar el filtro de mascotas disponibles.
- **index.html:** estructura principal de la página del listado de mascotas, integrada con el encabezado del proyecto.
- **pets.css:** estilos visuales de la página basados en el mockup, incluyendo tarjetas, etiquetas de estado, colores, distribución adaptable y ventana de detalle.
- **pet-placeholder.svg:** imagen predeterminada para las mascotas que no tienen fotografía o cuya imagen no se puede cargar.
- **main.js:** inicialización de la página y reutilización de los componentes existentes del proyecto.
- **main.css:** ajustes de estilos globales necesarios para integrar la vista con el diseño existente.
- **header.js:** reutilización del encabezado y la navegación del proyecto.
- **config.js:** configuración compartida utilizada por la aplicación.

### Criterios de aceptación implementados

- Al entrar a la página se consultan y muestran las mascotas registradas.
- Cada tarjeta presenta el nombre, la edad, el sexo, el tamaño y el estado de la mascota, junto con su fotografía o imagen predeterminada.
- Se puede filtrar el listado para mostrar únicamente las mascotas disponibles.
- Si no existen mascotas registradas, se presenta un estado vacío.
- Se contemplan los estados de carga y error al consultar la API, con opción de reintentar.
- Al hacer clic en una tarjeta, se abre una ventana modal con el detalle de la mascota.

## Pull request to develop

<img width="1249" height="54" alt="image" src="https://github.com/user-attachments/assets/a22b6a65-ca80-460e-85fa-71d45a52446b" />

## Pull request to main

<img width="1255" height="63" alt="image" src="https://github.com/user-attachments/assets/95d48bbe-77b3-4a09-8321-0c3ddd631f85" />
