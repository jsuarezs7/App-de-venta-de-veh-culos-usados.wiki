
| Campo| Información|
| -----| ---- |
| Autor | Juan Suarez Y Juan Linares - 12/09/2024 |
| Nombre | Cargar Información de Vehículo |
| Descripción | El concesionario o vendedor puede cargar la información indispensable de un vehículo en el inventario, en este caso datos como el precio del vehículo, la placa, fotos del vehículo, descripciones mecánicas del vehículo, y otros datos que consideren importantes para la información del vehículo  |
|Datos entrada| Datos del vehículo |
| Datos salida| Mensaje (Vehículo correctamente registrado), se visualiza una previa de la información del vehículo |
| Actor | vendedor/concesionario |
| Requerimiento  base  | RQ-03 |
| Precondiciones  | El concesionario o vendedor debe estar autenticado |
| Postcondiciones | El vehículo ha sido registrado en el inventario de la plataforma |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| El concesionario o vendedor accede al módulo de inventario |  |
| Selecciona la opción para agregar un nuevo vehículo | |
| Ingresa los datos obligatorios del vehículo (marca, modelo, año, número de serie, tipo de combustible, color, precio, fotos etc.) | |
| | Confirma la carga del vehículo |
| | El sistema guarda la información del vehículo en el inventario |
| | El sistema muestra un mensaje de confirmación |



## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |
