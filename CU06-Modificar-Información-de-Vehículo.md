
| Campo| Información|
| -----| ---- |
| Autor | Juan Suarez Y Juan Linares - 12/09/2024 |
| Nombre | Modificar Información de Vehículo |
| Descripción | El vendedor podrá modificar un vehículo del inventario, esto yendo al inventario de vehículos cargados y seleccionándolo para luego presionar el botón de modificar información, permitiendo así modificar información como el precio, kilometraje, etc.  |
|Datos entrada| Modificación de vehículo, datos a modificar |
| Datos salida| Mensaje (Información del vehículo actualizada correctamente), se visualiza la nueva información |
| Actor | Concesionario/Vendedor |
| Requerimiento  base  | RQ-03 |
| Precondiciones  | El vendedor debe estar autenticado, el vehículo debe estar previamente registrado en el inventario |
| Postcondiciones | La información del vehículo ha sido actualizada en el inventario |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| El vendedor accede al módulo de inventario |  |
| Selecciona el vehículo cuya información desea modificar | |
| | El sistema muestra los detalles actuales del vehículo |
| | El vendedor modifica la información requerida (precio, color, etc.) |
| Confirma la modificación | |
| El sistema muestra los detalles actuales del vehículo | |
| El sistema muestra un mensaje de confirmación | |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |
