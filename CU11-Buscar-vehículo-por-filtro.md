
| Campo| Información|
| -----| ---- |
| Autor | Juan Suarez Y Juan Linares - 12/09/2024 |
| Nombre | Enviar notificación de programación de cita |
| Descripción | El usuario puede hacer búsqueda de los vehículos por medio de un filtro para dividirlo por las distintas características del vehículo como Marca, Modelo, Año, Estado, Rango de precios, y así el sistema traerá el inventario que cumplan las condiciones de filtro escogidas por el comprador |
|Datos entrada| Filtros escogidos por el comprador |
| Datos salida| Inventario de vehículos que cumplen esas condiciones |
| Actor | Comprador/Sistema |
| Requerimiento  base  | RQ-06 |
| Precondiciones  | Deben existir vehículos registrados en el sistema |
| Postcondiciones | N/A |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| El comprador accede al inventario de vehículos. |  |
| El usuario selecciona uno o varios filtros para realizar la búsqueda | |
| | El sistema recupera los vehículos que coinciden con los filtros aplicados desde la base de datos| 
| El sistema muestra la lista de vehículos que cumplen con los criterios de búsqueda al usuario | |
| En caso de no haber vehículos con esas condiciones mostrara un mensaje de "búsqueda no encontrada" | |



## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |
