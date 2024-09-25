
| Campo| Información|
| -----| ---- |
| Autor | Juan Suarez Y Juan Linares - 12/09/2024 |
| Nombre | Enviar mensaje de texto por compra de vehículo |
| Descripción | El sistema enviará automáticamente una notificación al vendedor y al comprador cuando se realice una compra, confirmando en este caso la compra del vehículo, junto con la placa y modelo del vehículo |
|Datos entrada| Confirmación de la venta |
| Datos salida| Mensaje de texto con la confirmación y datos del vehículo |
| Actor | Sistema |
| Requerimiento  base  | RQ-05 |
| Precondiciones  | El vendedor y comprador debe estar registrado en el sistema con un número de teléfono válido para recibir mensajes de texto |
| Postcondiciones | N/A |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| El vendedor confirma la venta del vehículo |  |
| | El sistema genera la notificación automática para el vendedor y comprador|
| Se recibe la notificación por parte del vendedor y comprador | |
|  | Si el número de teléfono del vendedor o comprador no está disponible, el sistema marca un error de envío y registra la falla en los logs| 



## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |
