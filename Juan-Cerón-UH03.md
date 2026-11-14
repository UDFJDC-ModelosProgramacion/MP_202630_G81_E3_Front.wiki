# HU03 - Registrar la devolución de una mascota

## Historia de usuario

> Como administrador del refugio quiero registrar la devolución de una mascota adoptada, indicando la fecha y el motivo, para dejar constancia de por qué la mascota volvió al refugio y tener en cuenta ese historial en futuras adopciones.

**Página:** `devolution.html?adoption=<id>`

## Criterios de aceptación

| # | Criterio | Comportamiento en el front |
|---|---|---|
| 1 | Registrar devolución | Si la adopción no tiene devolución, se muestra un formulario con fecha y motivo. Al guardar, aparece el mensaje "Devolución registrada correctamente." y la devolución queda visible |
| 2 | Datos obligatorios | Si el motivo está vacío o falta la fecha, se marca cada campo con su mensaje y no se llama al back |
| 3 | Fecha inválida | Si la fecha es anterior a la de la adopción, se muestra "La fecha de la devolución no puede ser anterior a la fecha de la adopción". La misma fecha de la adopción sí se permite |
| 4 | Devolución duplicada | Si la adopción ya tiene devolución, la página la muestra en lugar del formulario. Si el back responde 412, se muestra "La adopción ya tiene una devolución registrada" |
| 5 | Consultar devolución | Al abrir la adopción se muestran la fecha y el motivo de la devolución junto a los datos de la adopción |

Además se contemplan los estados de carga y error (con opción de reintentar), "Adopción no encontrada" y la falta del parámetro `adoption` en la URL.

## Flujo de la página

1. Se lee `?adoption=<id>`. Si no es un número válido, se muestra "Falta la adopción" y no se consulta al back.
2. Se consultan en paralelo la adopción y su devolución.
   - Adopción inexistente (404): "Adopción no encontrada".
   - Devolución inexistente (404): se interpreta como "aún no tiene devolución".
3. Con devolución, se muestra fecha y motivo. Sin devolución, se muestra el formulario.
4. Al enviar el formulario se valida en cliente (obligatorios y fecha respecto a la adopción) y, si es válido, se hace el `POST`.
5. Si el back responde con error (por ejemplo 412), se muestra su mensaje en una alerta y el formulario se conserva.

## Pruebas automatizadas

Se ejecutan con Vitest y jsdom, y corren en el pipeline de Jenkins:

| Archivo | Qué cubre |
|---|---|
| `devolutionApi.test.js` | URLs, métodos, cuerpo del POST, codificación de ids y errores |
| `devolution.test.js` | Reglas de validación y casos límite |
| `devolutionComponents.test.js` | Formulario, vista de la devolución y resumen de la adopción |
| `devolutionPage.test.js` | Los cinco criterios, estados de error y reintento |
| `devolutionMain.test.js` | Arranque del módulo |


# Pull request to develop
<img width="603" height="91" alt="imagen" src="https://github.com/user-attachments/assets/5cc66242-da66-4997-be48-62dc50adaef2" />

# Pull request to main
<img width="606" height="97" alt="imagen" src="https://github.com/user-attachments/assets/7d448a98-4ed9-4f69-b677-705760dae7f4" />

