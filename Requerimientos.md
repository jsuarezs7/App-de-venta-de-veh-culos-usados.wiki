# **Requerimientos Funcionales**


## **


## **
## **3. 
## **4. Sistema de Búsqueda Avanzada**

* Los usuarios compradores. deben poder buscar vehículos utilizando filtros avanzados como marca, modelo, año, precio, kilometraje y otros criterios.

## **5. Programación de Citas**

* La plataforma debe incluir puntos físicos para que los usuarios compradores puedan programar citas en línea con Los usuarios Concesionario o vendedores. para ver los vehículos en persona o realizar una prueba de manejo, Esto con el fin de que sea un entorno seguro.
* Los Usuarios Concesionario o vendedores. Deben poder gestionar y confirmar las citas desde la plataforma.


## **6. Notificaciones y Alertas**

* El sistema debe enviar notificaciones automáticas a los concesionarios cuando se realice una compra, se programe una cita o se reciba una nueva valoración de cliente, mediante un mensaje de texto.

## **7. Control de Disponibilidad de Vehículos**

* El sistema debe permitir la gestión del stock de vehículos, mostrando en tiempo real la disponibilidad de cada unidad. Si un vehículo es vendido o reservado, debe desaparecer del inventario visible al público.
* Los concesionarios deben poder marcar vehículos como "vendidos" o "reservados", y la plataforma debe actualizar la información de manera automática.

## **8. Reseñas y Opiniones de Usuarios**

* Los compradores que adquieran vehículos a través de la plataforma deben tener la opción de dejar reseñas y valoraciones sobre el concesionario y el vehículo comprado.
* Las reseñas deben ser visibles en las páginas de los vehículos para ayudar a otros compradores en el proceso de decisión.

|Código|Descripción|rol|Usuario funcional|
|---|----|--|--|
|RQ-01| Autenticación en la plataforma**
* Los usuarios (Concesionario, vendedores, compradores) se registran proporcionando su correo y una contraseña definida por los mismos para evitar cuentas fraudulentas, los usuarios (Concesionario, vendedores, compradores) deben suministrar sus datos personales como lo son: 

* Nombre Completo
* Fecha de nacimiento
* Numero telefónico
* Lugar de residencia
* Fotografía de su documento de identidad por ambos lados (SOLO Concesionario, VENDEDORES)
* Dirección de vivienda.(SOLO Concesionarios, VENDEDORES) productos.|Desarrollador|Giovanny Briceño|
|RQ-02| 2. ¿Cómo deben ser las fotos? Manual de fotografías**
Mediante una guía informativa llamada **Guía para tomar fotos** Se solicitaran los requerimientos de como deben ser las fotografías mismas, esto con el fin de garantizar una correcta visibilidad a los usuarios compradores.
 |Desarrollador|Giovanny Briceño|
|RQ-03| Permitir que se actualice el inventario en el stock automáticamente después de una compra o una venta de un producto |Desarrollador|Giovanny Briceño|
|RQ-04| Gestión de Inventario de Vehículos**

* La plataforma debe permitir que se puedan cargar, eliminar y modificar la información indispensable de cada vehículo como lo es:

* Marca y Modelo (Información indispensable)
* Categoría como lo puede ser: Carro, moto, camión, maquinaria pesada, camioneta (Información indispensable)
* Año (Información indispensable)
* Kilometraje (Información indispensable) 
* Valor (Información indispensable)
* Color (Información indispensable)
* Cantidad Puertas (Información indispensable)
* Tipo de combustible (Información indispensable)
* Departamento Donde se encuentra el vehículo (Información indispensable)
* Ciudad Donde se encuentra el vehículo (Información indispensable)
* Barrio Donde se encuentra el vehículo (Información indispensable)

Adicionalmente se añadirá una caja de comentarios donde el Concesionario o vendedor puede añadir detalles de su vehículo.

* Los usuarios Concesionario o vendedores deben poder actualizar en cualquier momento la información de los vehículos.
 |Desarrollador|Giovanny Briceño|
|RQ-05| Editar y eliminar los datos de los proveedores específicamente los siguientes nombre, Teléfono, dirección, correo y producto a los Proveedores|Desarrollador|Giovanny Briceño| 
|RQ-06| Autocompletar información de los proveedores ya registrados cuando se hace una compra nueva loos datos a recuperar son nombre, Teléfono, dirección, correo |Desarrollador|Giovanny Briceño|
|RQ-07| Gestión de Compras Registrar compras de productos a proveedores, incluyendo la fecha, productos, cantidades, precios y actualización automática de estos mismos |Desarrollador|Giovanny Briceño|
|RQ-08| Gestión de Ventas Registrar ventas de productos a clientes, detallando la fecha, productos, cantidades, precio y actualización automática de estos mismos |Desarrollador|Giovanny Briceño|
|RQ-09| Gestión de Clientes Registrar los datos de los clientes, permitiendo su registro, edición y eliminación |Desarrollador|Giovanny Briceño|
|RQ-10| Autocompletar información de los clientes ya registrados cuando se hace una venta nueva |Desarrollador|Giovanny Briceño|
|RQ-11| Permitir la búsqueda y filtrado de productos, ventas y compras por diferentes criterios |Desarrollador|Giovanny Briceño|




















# **Requerimientos no Funcionales**

## **1. Interfaz Intuitiva y Responsiva**

* La plataforma debe ser accesible desde dispositivos móviles y computadoras de escritorio, asegurando una experiencia fluida y responsiva en cualquier dispositivo.
* La interfaz debe ser intuitiva y fácil de usar, sin necesidad de conocimientos técnicos avanzados para gestionar el inventario o las campañas de marketing.

## **2. Capacidad Multiusuario**

* La plataforma debe permitir que varios usuarios dentro de un concesionario accedan a las funciones del sistema, con diferentes niveles de permisos para roles como administradores, vendedores y compradores.