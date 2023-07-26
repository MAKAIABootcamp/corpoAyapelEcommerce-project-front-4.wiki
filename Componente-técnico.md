
# Estructura general 

El aplicativo web e-commerce de Artesanías CorpoAyapel, presenta una página para la comercialización de productos realizados por artesanos, dándole más visibilidad a su trabajo. 

## Home 
La página principal de market place contiene:
* Barra de navegación
* Banner principal
* Secciones principales
* Barra de filtrado
* Productos 
* Pie de página

La información del banner principal, la barra de filtrado y los productos se genera con un proceso Redux vinculado a Sanity. 

## Barra de navegación

En la parte superior de la página se encuentra la barra de navegación que cuenta con el logo de Artesanías CorpoAyapel (con dirección al home), y las siguientes secciones:

### ¿Quiénes Somos?
Contiene un banner con fotografías de los artesanos y un poco de su historia/trayectoria como artesanos de los productos que hoy se dan conocer en la página.

### Contacto
Contiene un formulario para diligenciar la siguiente información: nombre de usuario, correo, número de celular y una casilla para que el cliente escriba un cometario o sugerencia si lo ve necesario. Al completar el formulario será enviado de forma inmediata por correo a CorpoAyapel, para que se comuniquen directamente con el cliente.

### Buscar
Como su nombre lo indica contiene una barra en la que se puede realizar la búsqueda de productos por su nombre o categoría.

### Iniciar Sesión
Contiene un formulario para que el cliente inicie sesión con: nombre de usuario (que se mostrará en la parte superior de la barra de navegación), correo y contraseña, también si lo desea tiene la opción de ingresar con cuenta de Google; si el usuario aún no está logueado deberá proceder al botón de "registrarse" y completar los datos requeridos.

### Mi cuenta
A esta opción solo es posible acceder si se esta logueado, contiene un botón de "ver órdenes" para que el usuario visualice las ordenes de sus productos que tiene hasta el momento o si las desea eliminar, también dos formularios de "dirección de envío" y "dirección de facturación", ésta información es requerida para poder realizar el envío del producto.

### Mi carrito
Contiene un icono el cual indica la cantidad de productos que se agregan al carrito. Al dar 'clic' en "mi carrito" llevará al usuario a visualizar sus productos con su respectiva imagen, precio, cantidad y valor a pagar, permite modificar las unidades por producto y eliminarlos . Y en la parte inferior encontrará el botón de "finalizar pedido" que lo redireccionará a realizar el pago a través de la plataforma epayco, o el botón "seguir comprando" por si desea adquirir más productos.

### La pagina de detalles del producto:
Contiene la descripción completa del producto incluyendo las indicaciones de cuidado y diferentes imágenes del mismo. 
Desde allí se pueden agregar los productos al carrito a través de un botón que se encuentra en la parte inferior de la descripción. 

## Pie de página

En la parte inferior de la página se encuentra el pie de página con las siguientes secciones:

### Barra de navegación inferior
Contiene el formulario de "Contacto", los "Terminos y condiciones", "Política de privacidad" y "Política de reembolso" de la empresa.

### Síguenos
Se encuentran los iconos de las diferentes redes sociales en las que pueden seguir a CorpoAyapel Artesanias, también para que los usuarios se comuniquen directamente por chat de WhatsApp.

### Nosotros
* Cerrar sesión: Si el usuario ya se encuentra logueado cuenta con la opción para cerrar sesión para acceder a una nueva cuenta.
* Quiénes somos y Testimonios: Teniendo en cuenta que la página de CorpoAyapel tiene ahora un enfoque orientado a dar protagonismo a quienes están detrás de cada una de las artesanías que allí se comercializan. Éstas dos secciones están dedicadas a evidenciar un poco el impacto que ha generado en la vida de los artesanos ser parte de CorpoAyapel.

### Contáctanos
Contiene un párrafo corto con el teléfono, dirección y correo de la empresa.

# Herramientas empleadas 

* Para la creación y funcionalidad del proyecto: **Vite + React js y redux**.
* Para la autenticación de usuarios y almacenamiento de información: **Firebase**.
* Para la validación de los formularios: **Formik y Yup**.
* Para los estilos: **React Bootstrap, Sass y MaterialUI** para los iconos.
* Para el envío de la información del formulario de contacto: **EmailJS**.

# Funcionalidad de gestión de contenido

La página cuenta con la opción de inicio de sesión para el administrador con correo y contraseña o cuenta de Google.
Procesos de compra con integración de **epayco**.
Este usuario puede gestionar completamente los productos que se muestran en la página, permitiendo crear, editar y eliminar productos.
Adicionalmente, es posible que pueda modificar las imágenes que se presentan en el banner principal.
Esta funcionalidad es posible gracias a la integración con **Sanity**, un espacio de trabajo para la edición de contenido.
Ofreciendo al administrador facilidades en la edición de contenido.
## Sanity 
Al loguearse en la página de Sanity el usuario administrador será direccionado a un banner en el cual encontrará:
* Un botón de Productos: Al dar clic podrá ver el nombre y la imagen de todos los productos, si se da clic en un producto podrá 
editar cualquiera de los campos y automáticamente esa información se verá reflejada en la página. También en la parte inferior,
después de todos los campos al dar clic en el botón se podrá eliminar el producto. 
* Un botón de Banner: Aquí el administrador tiene la posibilidad de cambiar las imágenes que se verán en el banner principal de la pagina
Para más información acerca de Sanity [Acceder a la documentación de Sanity](https://www.sanity.io/docs)


