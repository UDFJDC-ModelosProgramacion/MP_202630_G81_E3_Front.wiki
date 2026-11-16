# HU07 - Consultar los refugios que administro

## Historia de usuario 07

> Como administrador del refugio quiero ver el listado de los refugios que tengo a mi cargo, con su nombre y ciudad, y poder desvincularme de alguno, para organizar mi trabajo y mantener actualizado qué refugios gestiono.

## Criterios de aceptación

| # | Criterio | Comportamiento en el front |
|---|---|---|
| 1 | Ver mis refugios | La sección "Mis refugios" muestra tarjetas con el nombre, la ciudad y el número de mascotas de cada refugio asociado |
| 2 | Sin refugios asignados | Se muestra el mensaje "Aún no tienes refugios asignados" |
| 3 | Acceso no autorizado | Al abrir un refugio que no está asociado al administrador, se muestra "Acceso denegado" con el mensaje del back "El refugio no está asociado con el administrador dado" |
| 4 | Desvincularse de un refugio | El botón "Desvincular" pide confirmación, elimina la asociación y el refugio deja de aparecer en el listado |
| 5 | Desvinculación inválida | Si el administrador no estaba asociado, se muestra el mensaje del back "El administrador no está asociado con este refugio" y se actualiza el listado |

Además se contemplan los estados de carga y error (con opción de reintentar), "No encontrado" (404) y la falta del parámetro `administrator` en la URL.

# Pull request to develop
<img width="646" height="103" alt="imagen" src="https://github.com/user-attachments/assets/264d7ef8-97bb-461a-aed4-2f058ac592eb" />

# Pull request to main 
<img width="645" height="94" alt="imagen" src="https://github.com/user-attachments/assets/ece77998-c95c-440a-9dec-1fae0acb3f49" />
