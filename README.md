Mi Negocio App para android

https://stitch.google.com/projects/3269079985479701937

Requerimientos del sistema

Requerimientos de Dominio 

La aplicación móvil desarrollada para dispositivos Android debe utilizar la cámara del teléfono como escáner óptico para la lectura de códigos de barras durante el registro de ventas y la gestión de productos. 

El sistema debe operar en base a múltiples sucursales, permitiendo asociar cada producto a una o más sucursales con su propio control independiente de stock y stock mínimo. 

El acceso a las funciones de la aplicación estará regulado según el rol asignado a cada usuario (Administrador o Empleado). 

Cuando el stock de un producto en una sucursal sea igual o inferior al stock mínimo definido, el sistema debe generar una alerta visual que facilite la solicitud de reabastecimiento desde otra sucursal. 

El módulo de estadísticas debe procesar exclusivamente los montos de ventas y gastos registrados para calcular la ganancia bruta discriminada por día, semana o mes. 


1. Módulo de Gestión de Usuarios y Roles 

Requerimiento de Usuario: El Administrador debe poder gestionar el ciclo de vida de empleados y administradores, así como asignar y modificar los roles de acceso de cada usuario en la aplicación móvil. 

 

Requerimiento de sistema: Alta de Empleado 

Entrada: Datos del empleado (nombre, apellido, email, teléfono, domicilio y contraseña) y sucursal asignada. 

Proceso: El sistema valida el formato del email, verifica que no exista otro usuario registrado con el mismo correo, cifra la contraseña, asigna por defecto el rol de "Empleado" y almacena el perfil. 

Salida: Confirmación de alta del empleado en una pantalla emergente. 

Requerimiento de sistema: Modificación de Empleado 

Entrada: ID o email del empleado y los campos a editar (nombre, apellido, email, teléfono, domicilio, contraseña). 

Proceso: El sistema verifica los permisos del Administrador, valida que los nuevos datos cumplan con las reglas de formato y actualiza el registro en la base de datos. 

Salida: Confirmación de modificación del empleado en una pantalla emergente. 

Requerimiento de sistema: Baja de Empleado 

Entrada: ID o email del empleado a dar de baja. 

Proceso: El sistema localiza el perfil del empleado y cambia su estado a "inactivo" (baja lógica) para revocar su inicio de sesión sin eliminar su historial de ventas. 

Salida: Confirmación de baja del empleado en una pantalla emergente. 

Requerimiento de sistema: Listado de Empleados 

Entrada: Solicitud de consulta o parámetros de filtrado opcionales (nombre, apellido, email, sucursal o estado: activo/inactivo). 

Proceso: El sistema consulta los usuarios con rol de empleado y aplica los filtros ingresados. 

Salida: Despliegue en pantalla del listado de empleados con sus datos personales, sucursal asignada y estado actual. 

Requerimiento de sistema: Alta de Administrador 

Entrada: Datos personales del administrador (nombre, apellido, email, teléfono, domicilio y contraseña). 

Proceso: El sistema valida los datos ingresados, verifica que el email sea único, cifra la contraseña, asigna el rol de "Administrador" y almacena el registro. 

Salida: Confirmación de alta del administrador en una pantalla emergente. 

Requerimiento de sistema: Modificación de Administrador 

Entrada: ID o email del administrador y los nuevos datos (nombre, apellido, email, teléfono, domicilio, contraseña). 

Proceso: El sistema verifica la existencia del registro, valida los campos modificados y guarda los cambios. 

Salida: Notificación en pantalla emergente confirmando la actualización de los datos. 

Requerimiento de sistema: Baja de Administrador 

Entrada: ID o email del administrador a dar de baja. 

Proceso: El sistema verifica que permanezca al menos otro administrador activo en la plataforma y cambia el estado del usuario seleccionado a "inactivo". 

Salida: Confirmación de baja del administrador en una pantalla emergente. 

Requerimiento de sistema: Listado de Administradores 

Entrada: Consulta general o filtrado por nombre, email o estado (activo/inactivo). 

Proceso: El sistema filtra y recupera los perfiles que poseen rol de Administrador. 

Salida: Visualización en pantalla del listado de administradores registrados. 

Requerimiento de sistema: Asignación de Roles a Usuarios 

Entrada: Selección del usuario (ID o email) y selección del rol a asignar (Administrador o Empleado). 

Proceso: El sistema valida que la operación sea ejecutada por un Administrador, actualiza el rol asociado al usuario y habilita o restringe los módulos correspondientes en la app. 

Salida: Confirmación en pantalla emergente indicando el nuevo rol asignado al usuario. 

 

2. Módulo de Gestión de Sucursales 

Requerimiento de Usuario: El Administrador debe poder crear, modificar, consultar y dar de baja las sucursales para organizar el inventario y las operaciones comerciales de cada sede. 

 

Requerimiento de sistema: Alta de Sucursal 

Entrada: Datos de la sucursal (nombre, descripción y ubicación). 

Proceso: El sistema valida que los campos obligatorios estén completos, comprueba que no exista una sucursal activa con el mismo nombre y guarda el registro generando un identificador único. 

Salida: Confirmación de alta de la sucursal en una pantalla emergente. 

Requerimiento de sistema: Modificación de Sucursal 

Entrada: ID de la sucursal y los nuevos valores (nombre, descripción, ubicación). 

Proceso: El sistema verifica la existencia de la sucursal, valida los datos ingresados y actualiza la información. 

Salida: Confirmación de modificación de la sucursal en una pantalla emergente. 

Requerimiento de sistema: Baja de Sucursal 

Entrada: ID de la sucursal a dar de baja. 

Proceso: El sistema comprueba que la sucursal no tenga solicitudes de transferencia de stock pendientes y cambia su estado a "inactivo". 

Salida: Confirmación de baja de la sucursal en una pantalla emergente. 

Requerimiento de sistema: Listado de Sucursales 

Entrada: Consulta general o filtrado por nombre o ubicación. 

Proceso: El sistema recupera las sucursales almacenadas y aplica los filtros correspondientes. 

Salida: Visualización en pantalla del listado de sucursales indicando nombre, descripción, ubicación y estado. 

 

3. Módulo de Gestión de Productos y Stock por Sucursal 

Requerimiento de Usuario: El Administrador debe poder administrar los productos y asociarlos a cada sucursal con su inventario respectivo, mientras que el personal de cada sede debe poder solicitar y confirmar traslados de mercadería entre sucursales para reabastecer el stock. 

 

Requerimiento de sistema: Alta de Producto 

Entrada: Datos del producto (nombre, descripción, marca, tipo de unidad, cantidad de unidad, precio, código de barra escaneado con la cámara o ingresado manualmente, stock mínimo y stock) y sucursal inicial. 

Proceso: El sistema valida que los valores numéricos sean positivos, verifica que el código de barra no esté duplicado en el catálogo general, crea el producto y registra su stock y stock mínimo en la sucursal seleccionada. 

Salida: Confirmación de alta del producto en una pantalla emergente con el resumen de los datos registrados. 

Requerimiento de sistema: Modificación de Producto 

Entrada: Código de barra (escaneado o manual) o ID del producto y los campos a modificar (nombre, descripción, marca, tipo de unidad, cantidad de unidad, precio, stock mínimo, stock). 

Proceso: El sistema localiza el producto, valida los nuevos valores ingresados y actualiza tanto los atributos generales como el inventario en la sucursal correspondiente. 

Salida: Confirmación de modificación del producto en una pantalla emergente. 

Requerimiento de sistema: Baja de Producto 

Entrada: Código de barra o ID del producto. 

Proceso: El sistema verifica la existencia del producto y cambia su estado a "inactivo" (baja lógica) para evitar nuevas ventas sin alterar registros históricos. 

Salida: Confirmación de baja del producto en una pantalla emergente. 

Requerimiento de sistema: Listado y Consulta de Productos 

Entrada: Escaneo de código de barra mediante la cámara del dispositivo móvil o filtrado manual (por nombre, marca, sucursal o alerta de stock mínimo). 

Proceso: El sistema decodifica el código de barra o aplica los parámetros de búsqueda y consulta el inventario de la sucursal. 

Salida: Despliegue en pantalla del detalle de los productos (nombre, descripción, marca, tipo y cantidad de unidad, precio, código de barra, stock actual y alerta visual si alcanzó el stock mínimo). 

Requerimiento de sistema: Asociación de Producto a Sucursal 

Entrada: Selección de producto existente, selección de sucursal destino, stock inicial y stock mínimo para esa sede. 

Proceso: El sistema verifica que el producto no esté previamente asociado a la sucursal elegida y crea el vínculo de inventario independiente para dicha sede. 

Salida: Confirmación en pantalla emergente de la asociación del producto a la sucursal. 

Requerimiento de sistema: Solicitud de Reabastecimiento entre Sucursales 

Entrada: Selección de sucursal solicitante (destino), sucursal proveedora (origen), producto (escaneado o seleccionado) y cantidad solicitada. 

Proceso: El sistema verifica que la sucursal origen cuente con stock disponible suficiente para cubrir el pedido y registra la solicitud en estado "Pendiente". 

Salida: Notificación en pantalla emergente con el comprobante de solicitud de traslado enviado. 

Requerimiento de sistema: Confirmación de Transferencia de Stock 

Entrada: ID de la solicitud de reabastecimiento y confirmación de recepción en la sucursal destino. 

Proceso: El sistema valida la solicitud pendiente, descuenta la cantidad transferida del stock de la sucursal origen, incrementa el stock en la sucursal destino y actualiza el estado de la solicitud a "Completada". 

Salida: Confirmación en pantalla de la actualización de stock en ambas sucursales. 

 

4. Módulo de Registro de Ventas 

Requerimiento de Usuario: El Empleado y el Administrador deben poder registrar ventas de productos de manera ágil escaneando los códigos de barra con la cámara del celular, descontando automáticamente las unidades vendidas del stock de la sucursal. 

 

Requerimiento de sistema: Registro de Venta de Productos 

Entrada: Lectura de código de barra mediante la cámara del celular (con opción de ingreso manual) por cada producto, cantidad de unidades vendidas y sucursal donde se efectúa la venta. 

Proceso: El sistema identifica cada producto en el inventario de la sucursal activa, verifica que exista stock suficiente, calcula los subtotales y el total general de la venta, descuenta automáticamente las cantidades vendidas del stock de la sucursal y registra la transacción con fecha, hora y usuario vendedor. 

Salida: Pantalla emergente con el detalle de los productos vendidos, el monto total cobrado y la confirmación del descuento de stock. 

Requerimiento de sistema: Listado de Ventas 

Entrada: Selección de sucursal y parámetros opcionales de filtrado (fecha exacta, rango de fechas o usuario que realizó la venta). 

Proceso: El sistema consulta las ventas registradas que coinciden con los filtros aplicados. 

Salida: Visualización en pantalla del historial de ventas con fecha, detalle de productos, cantidades y monto total. 

 

5. Módulo de Control de Gastos 

Requerimiento de Usuario: El Administrador debe poder registrar y administrar los gastos operativos de cada sucursal para alimentar el cálculo de ganancia bruta en el módulo de estadísticas. 

 

Requerimiento de sistema: Alta de Gasto 

Entrada: Datos del gasto (monto, fecha, descripción y sucursal asociada). 

Proceso: El sistema valida que el monto sea un valor numérico positivo, vincula el registro a la sucursal y al administrador que lo carga, y almacena la transacción. 

Salida: Confirmación del registro del gasto en una pantalla emergente. 

Requerimiento de sistema: Modificación y Baja de Gasto 

Entrada: ID del gasto a editar o dar de baja y los nuevos valores (en caso de modificación). 

Proceso: El sistema valida los permisos de Administrador, actualiza el registro o aplica una baja lógica y recalcula los totales del período. 

Salida: Notificación en pantalla confirmando la actualización o eliminación del gasto. 

 

6. Módulo de Estadísticas y Ganancia Bruta 

Requerimiento de Usuario: El Administrador desea consultar estadísticas financieras basadas exclusivamente en las ventas y los gastos registrados, visualizando el cálculo de la ganancia bruta separada por día, semana o mes. 

Requerimiento de sistema: Generación de Estadísticas de Ventas, Gastos y Ganancia Bruta 

Entrada: Selección de la agrupación temporal (por día, por semana o por mes), rango de fechas a consultar y filtro opcional por sucursal (individual o global). 

Proceso: El sistema obtiene la sumatoria de los ingresos por ventas y la sumatoria de los egresos por gastos activos dentro del rango elegido, agrupa los datos según la periodicidad seleccionada (diaria, semanal o mensual) y calcula la ganancia bruta mediante la diferencia: 

Salida: Visualización en pantalla de gráficos comparativos y un desglose numérico que indica el total de ventas, el total de gastos y la ganancia bruta obtenida por cada día, semana o mes consultado. 

 
