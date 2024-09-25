
| Campo| Información|
| -----| ---- |
| Autor | Juan Suarez Y Juan Linares - 12/09/2024 |
| Nombre | Enviar notificación de programación de cita |
| Descripción | El sistema enviará automáticamente una notificación al vendedor cuando el comprador quiera agendar una cita, este mensaje traerá la información de la fecha diligenciada por el comprador, nombre y el numero telefónico del comprador |
|Datos entrada| Fecha de la cita escogida por el comprador |
| Datos salida| Mensaje de texto con la fecha de la cita, nombre y numero telefónico del comprador |
| Actor | Sistema |
| Requerimiento  base  | RQ-05 |
| Precondiciones  | El vendedor debe estar registrado en el sistema con un número de teléfono válido para recibir mensajes de texto |
| Postcondiciones | N/A |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| El comprador programa una cita (para revisión de vehículo, prueba de manejo, etc.). |  |
| | El sistema envía un mensaje de texto al concesionario con los detalles de la cita (fecha, hora, y datos del cliente). |
| |El concesionario recibe la notificación |
|  | Si el número de teléfono del vendedor o comprador no está disponible, el sistema marca un error de envío y registra la falla en los logs| 



## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |
