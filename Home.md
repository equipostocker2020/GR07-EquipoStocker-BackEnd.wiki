### Bienvenidos a nuestra Wiki !!
El objetivo es **documentar** y **mostrar** el uso de la aplicación así como la validación de cada **caso de uso** planteado al comienzo del proyecto.

### Breve introducción.
Stocker App es una aplicación que permite el manejo de usuarios, proveedores, productos y clientes para cualquier organización. La idea principal hasta el momento es dejar centralizada toda la información en un mismo lugar donde el cliente pueda tener rápido acceso a la misma. También podrá editar información existente o agregar nueva de ser necesario.

La aplicación esta construida en **MVC** separada en servicios, en este caso nos vamos a basar en la **documentación** de la parte del **controlador** construido en **NodeJS** orquestando una Base de datos no relacional con **Mongodb**.

Diseñamos una **api-rest** que se encarga de ser el controlador. Este servicio se integra directamente con **Mongodb** a traves de la libreria **mongoose** y su objetivo principal es realizar todas las operaciones **CRUD** a las diferentes colecciones (usuarios, proveedores, productos y clientes). Ademas, brinda la posibilidad de manejar archivos para que el usuario pueda asignar "avatares" a las diferentes colecciones.

La api-rest se deja disponible y lista para que una vista la consuma, en este caso para la vista utilizamos **Angular** donde consumimos la aplicacion cerrando el ciclo **MVC** (link al repositorio del front)