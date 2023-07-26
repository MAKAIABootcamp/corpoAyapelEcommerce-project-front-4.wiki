
# Estructura general 

El aplicativo web e-commerce de Artesanías CorpoAyapel, presenta una página para la comercialización de productos realizados por artesanos, dándoles más visibilidad a su trabajo. 

## Home 
La página principal de market place contiene:
* Barra de navegación
* Banner principal
* Secciones principales
* Barra de filtrado
* Productos 
* Pie de página

La información del banner principal, la barra de filtrado y los productos se genera con un proceso Redux vinculado a Sanity. 

## La pagina de detalles del producto:

Contiene la descripción completa del producto incluyendo las indicaciones de cuidado y diferentes imágenes del mismo. 

Desde allí se pueden agregar los productos al carrito. 

## El carrito de compras: 

Se muestran los productos que se han agregado al carrito, permite modificar las unidades por producto y eliminarlos. 
Adicionalmente, redirecciona al usuario para que diligencie la información relacionada con la dirección de envio y facturación y así proceda a realizar el pago a través de la plataforma epayco, que esta integrada al página. 

## Otras secciones 

Teniendo en cuenta que la página de CorpoAyapel tiene ahora un enfoque orientado a dar protagonismo a quienes están detrás de 
de cada una de las artesanías que allí se comercializan. La sección de "Testimonios de los artesanos" y la sección de "Quienes somos"
están dedicadas a evidenciar un poco el impacto que ha generado en la vida de los artesanos ser parte de CorpoAyapel.

# Herramientas empleadas 

* Para la creación y funcionalidad del proyecto: Vite + React js y redux.
* Para la autenticación de usuarios y alamacenamiento de información: Firebase.
* Para la validación de los formularios: Formik y Yup.
* Para los estilos: React Bootstrap, Sass y MaterialUI para los iconos.
* Para el envio de la información del formulario de contacto: EmailJS.

# Funcionalidad de gestión de contenido

La página cuenta con la opción de inicio de sesión para el administrador con correo y contraseña.
Este usuario puede gestionar completamente los productos que se muestran en la página, permitiendo crear, editar y eliminar productos.
Adicionalmente, es posible que pueda modificar las imágenes que se presentan en el banner principal.

Esta funcionalidad es posible gracias a la integración con Sanity, un espacio de trabajo para la edición de contenido.
Ofreciendo al administrador facilidades en la edición de contenido.
[Acceder a la documentación de Sanity](https://www.sanity.io/docs)


