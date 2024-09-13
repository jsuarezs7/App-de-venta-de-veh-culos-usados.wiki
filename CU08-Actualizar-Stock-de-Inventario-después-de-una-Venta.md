
| Campo| Información|
| -----| ---- |
| Autor | Juan Suarez Y Juan Linares - 12/09/2024 |
| Nombre | Actualizar Stock de Inventario después de una Venta |
| Descripción | El sistema actualiza automáticamente el inventario de vehículos tras una venta  |
|Datos entrada| Confirmar disponibilidad del vehículo para la venta |
| Datos salida| Mensaje (Venta confirmada), citación para entrega del vehículo |
| Actor | Concesionario/Vendedor |
| Requerimiento  base  | RQ-04 |
| Precondiciones  | El Concesionario o Vendedor debe haber finalizado el proceso de venta, el vehículo debe estar previamente registrado en el inventario |
| Postcondiciones | El stock del vehículo ha sido actualizado en el inventario de la plataforma, se ha reflejado la venta de vehículos en el sistema |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| El comprador selecciona un vehículo del inventario |  |
| El comprador realiza la compra a través del sistema | |
| El concesionario o vendedor confirma la venta | |
|  | El sistema automáticamente actualiza el inventario, reduciendo el stock de vehículos disponibles | 
|  | El sistema muestra un mensaje confirmando la venta y la actualización del inventario | 



## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |
