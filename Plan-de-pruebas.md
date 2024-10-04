**Plan de pruebas**


A continuación, te propongo tres pruebas distintas para cada caso de uso mencionado. Luego puedes llenarlas en el formato del plan de pruebas.

CU01 - Registrar usuario
Prueba 1: Registro exitoso con todos los campos obligatorios.

Precondición: Formulario de registro accesible.
Pasos:
Ingresar datos válidos en todos los campos.
Presionar el botón de registro.
Resultado esperado: Usuario registrado exitosamente, se redirige a la página de bienvenida.
Resultado obtenido: (Vacío para llenarse después de la prueba).
Prueba 2: Registro fallido por contraseña débil.

Precondición: Formulario accesible, contraseña no cumple políticas.
Pasos:
Ingresar datos válidos excepto la contraseña débil.
Presionar el botón de registro.
Resultado esperado: Aparece un mensaje de error indicando que la contraseña es débil.
Prueba 3: Registro fallido por correo duplicado.

Precondición: Usuario ya registrado con el mismo correo.
Pasos:
Ingresar datos válidos con un correo ya registrado.
Presionar el botón de registro.
Resultado esperado: Aparece un mensaje de error indicando que el correo ya está en uso.
CU02 - Ingreso a la plataforma
Prueba 1: Inicio de sesión exitoso.

Precondición: Usuario registrado en la base de datos.
Pasos:
Ingresar credenciales correctas.
Presionar el botón de "Ingresar".
Resultado esperado: Usuario ingresa a su panel de control.
Prueba 2: Intento fallido con contraseña incorrecta.

Precondición: Usuario registrado.
Pasos:
Ingresar correo correcto y contraseña incorrecta.
Presionar el botón de "Ingresar".
Resultado esperado: Aparece un mensaje de error de contraseña incorrecta.
Prueba 3: Intento de inicio de sesión con usuario no registrado.

Precondición: Correo no registrado en el sistema.
Pasos:
Ingresar un correo no registrado.
Presionar el botón de "Ingresar".
Resultado esperado: Aparece un mensaje indicando que el usuario no existe.
CU03 - Cargar información de vehículo
Prueba 1: Cargar vehículo con información válida.

Precondición: Usuario tiene permisos para agregar vehículos.
Pasos:
Completar el formulario de carga con datos correctos.
Presionar el botón de "Cargar".
Resultado esperado: El vehículo se carga exitosamente en el inventario.
Prueba 2: Cargar vehículo sin información obligatoria.

Precondición: Formulario accesible.
Pasos:
Dejar un campo obligatorio vacío.
Intentar cargar el vehículo.
Resultado esperado: Aparece un mensaje de error por campo faltante.
Prueba 3: Cargar vehículo con datos incorrectos.

Precondición: Formulario accesible.
Pasos:
Ingresar datos no válidos (ej., precio en letras).
Intentar cargar el vehículo.
Resultado esperado: Aparece un mensaje de error por datos incorrectos.
CU04 - Eliminar vehículo del inventario
Prueba 1: Eliminar vehículo existente.

Precondición: Vehículo presente en el inventario.
Pasos:
Seleccionar vehículo a eliminar.
Presionar el botón de "Eliminar".
Resultado esperado: El vehículo se elimina del inventario.
Prueba 2: Intentar eliminar un vehículo inexistente.

Precondición: Vehículo no presente.
Pasos:
Seleccionar un vehículo no existente.
Presionar el botón de "Eliminar".
Resultado esperado: Aparece un mensaje de error indicando que el vehículo no existe.
Prueba 3: Intento de eliminar vehículo sin permisos.

Precondición: Usuario sin permisos.
Pasos:
Intentar eliminar un vehículo.
Presionar el botón de "Eliminar".
Resultado esperado: Aparece un mensaje de acceso denegado.
CU05 - Modificar información de vehículo
Prueba 1: Modificar vehículo exitosamente.

Precondición: Vehículo existente.
Pasos:
Seleccionar vehículo.
Editar los datos.
Guardar cambios.
Resultado esperado: Vehículo modificado exitosamente.
Prueba 2: Intentar modificar con campos vacíos.

Precondición: Vehículo existente.
Pasos:
Borrar la información de un campo obligatorio.
Guardar los cambios.
Resultado esperado: Aparece un mensaje de error.
Prueba 3: Modificar con datos incorrectos.

Precondición: Vehículo existente.
Pasos:
Editar con valores no válidos (ej., precio negativo).
Guardar cambios.
Resultado esperado: Aparece un mensaje de error por datos incorrectos.
CU06 - Actualizar stock de inventario después de una venta
Prueba 1: Actualización de stock automática tras una venta.

Precondición: Venta registrada.
Pasos:
Registrar una venta.
Verificar que el stock se actualice.
Resultado esperado: El stock del inventario se actualiza automáticamente.
Prueba 2: Intento de venta con stock insuficiente.

Precondición: Stock en 0.
Pasos:
Intentar registrar una venta sin stock.
Verificar el mensaje de error.
Resultado esperado: Aparece un mensaje de error por falta de stock.
Prueba 3: Verificación de stock después de una venta parcial.

Precondición: Vehículo con más de una unidad en stock.
Pasos:
Registrar una venta parcial.
Verificar que el stock se reduzca adecuadamente.
Resultado esperado: El stock disminuye según la cantidad vendida.
CU07 - Programar cita para una compra
Prueba 1: Programación de cita exitosa.

Precondición: Usuario autenticado.
Pasos:
Seleccionar vehículo.
Ingresar fecha y hora.
Guardar cita.
Resultado esperado: Cita programada exitosamente.
Prueba 2: Intento de programar cita sin autenticación.

Precondición: Usuario no autenticado.
Pasos:
Intentar programar cita.
Resultado esperado: Aparece un mensaje de acceso denegado.
Prueba 3: Programar cita en una fecha pasada.

Precondición: Formulario accesible.
Pasos:
Seleccionar una fecha anterior.
Resultado esperado: Aparece un mensaje de error indicando que la fecha no es válida.
CU08 - Enviar notificación de programación de cita
Prueba 1: Notificación enviada exitosamente.

Precondición: Cita programada.
Pasos:
Confirmar cita.
Verificar que se envíe la notificación.
Resultado esperado: Notificación enviada.
Prueba 2: Error al enviar notificación sin programación previa.

Precondición: Sin cita programada.
Pasos:
Intentar enviar una notificación.
Resultado esperado: Aparece un mensaje de error por falta de cita.
Prueba 3: Notificación no enviada por error de red.

Precondición: Problema de conexión.
Pasos:
Programar cita.
Verificar error de red.
Resultado esperado: Aparece un mensaje de error indicando que la notificación no pudo enviarse.
CU09 - Enviar mensaje de texto por compra de vehículo
Prueba 1: Mensaje de texto enviado tras la compra.

Precondición: Compra registrada.
Pasos:
Finalizar compra.
Verificar el envío del mensaje.
Resultado esperado: Mensaje enviado con éxito.
Prueba 2: Error de envío por datos de contacto incorrectos.

Precondición: Datos de contacto no válidos.
Pasos:
Intentar enviar el mensaje.
Resultado esperado: Aparece un mensaje de error.
Prueba 3: Envío fallido por falta de saldo en la cuenta de SMS.

Precondición: Falta de saldo en la cuenta de SMS.
Pasos:
Registrar compra.
Verificar error de saldo.
Resultado esperado: Aparece un mensaje de error por falta de saldo.
CU10 - Enviar notificación de programación de cita (duplicado de CU08)
(Usar las pruebas del CU08)

CU11 - Buscar vehículo por filtro
Prueba 1: Búsqueda exitosa por categoría.

Precondición: Vehículos en el inventario.
Pasos:
Ingresar un filtro por categoría.
Ejecutar búsqueda.
Resultado esperado: Se muestran los vehículos filtrados.
Prueba 2: Búsqueda con filtro inexistente.

Precondición: Inventario vacío para el filtro.
Pasos:
Ingresar un filtro sin coincidencias.
Ejecutar búsqueda.
Resultado esperado: Aparece un mensaje de "Sin resultados".
Prueba 3: Búsqueda con múltiples filtros.

Precondición: Vehículos en el inventario.
Pasos:
Ingresar varios filtros (categoría y precio).
Ejecutar búsqueda.
Resultado esperado: Se muestran los vehículos que cumplen con todos los filtros.
Estas pruebas pueden ser rellenadas en cada escenario de tu plan de pruebas.






Tú dijiste:
Dame los diferentes tipos de prueba que hiciste
ChatGPT Plus
ChatGPT
Los diferentes tipos de pruebas que generé para cada caso de uso son los siguientes:

1. Pruebas funcionales:
Verifican que el sistema funcione según los requisitos.
Ejemplos:
CU01 Prueba 1: Registro exitoso con todos los campos obligatorios.
CU03 Prueba 1: Cargar vehículo con información válida.
CU06 Prueba 1: Actualización de stock automática tras una venta.
2. Pruebas de validación de datos:
Verifican que los datos ingresados cumplan con los requisitos establecidos (campos obligatorios, formatos válidos).
Ejemplos:
CU01 Prueba 2: Registro fallido por contraseña débil.
CU03 Prueba 3: Cargar vehículo con datos incorrectos.
CU05 Prueba 3: Modificar con datos incorrectos.
3. Pruebas de seguridad:
Verifican la correcta gestión de accesos y permisos del usuario.
Ejemplos:
CU07 Prueba 2: Intento de programar cita sin autenticación.
CU04 Prueba 3: Intento de eliminar vehículo sin permisos.
4. Pruebas de error o manejo de excepciones:
Evalúan el comportamiento del sistema ante situaciones no esperadas o errores.
Ejemplos:
CU02 Prueba 2: Intento fallido con contraseña incorrecta.
CU09 Prueba 3: Envío fallido por falta de saldo en la cuenta de SMS.
5. Pruebas de integración:
Verifican que los componentes del sistema funcionen correctamente juntos (ej. actualización de stock tras una venta).
Ejemplos:
CU06 Prueba 1: Actualización de stock automática tras una venta.
CU09 Prueba 1: Mensaje de texto enviado tras la compra.
6. Pruebas de validación de restricciones del negocio:
Verifican que las reglas de negocio sean respetadas (ej. no permitir acciones sin stock).
Ejemplos:
CU06 Prueba 2: Intento de venta con stock insuficiente.
CU07 Prueba 3: Programar cita en una fecha pasada.
Estos tipos de pruebas ayudan a cubrir diversos aspectos del comportamiento del sistema, asegurando que funcione correctamente y maneje errores adecuadamente.






