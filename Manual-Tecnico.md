## Manual técnico Api-Rest Stocker.
El objetivo de este documento es documentar el funcionamiento de esta **api-rest** expuesta como **backend** de nuestro proyecto **Stocker App.**


***
**Punto de inicio de la aplicación Node.**

_app.js_

Toda la configuración, **requires , rutas, middlewares, encoding , conexión** a la base de datos pasa por esta clase. Así como la configuración del puerto donde se expone la api.


![](https://i.ibb.co/pPGG8Bf/appjs1.png)

![](https://i.ibb.co/DYyP7px/appjs2.png)

![](https://i.ibb.co/zS54LQw/appjs3.png)

El objetivo de esta clase es la configuración general de la aplicación. Donde se importan los módulos de **express** (servidor) , **mongoose** (para lograr comunicación la base de datos) y **body-parser**.

Ademas, todas las rutas que luego se implementaran están declaradas para poder tener acceso por scope a la clase.
Se configuran los **headers** por defecto de la api para que estos viajen en cada **request** enviada, ademas los verbos que se soportan hasta el momento.

Se genera una conexión local a mongo para realizar las pruebas de desarrollo necesarias y ver el funcionamiento general, luego se implementan las rutas y se levanta el servicio exponiéndolo en el **puerto 3000**.

***

## Construyendo un modelo con mongoose.

La tecnología elegida para la persistencia de datos fue una base de datos no relacional en **MongoDb**. Para ello, ofrece una librería conocida como **mongoose** para lograr una integración limpia, rápida y eficaz. 
Existe mucha documentación disponible, incluso la oficial, con la cual se podrán generar modelos y consumirlos sin mayores dificultades.

**Ejemplo de un modelo tradicional para Mongo.**

![](https://i.ibb.co/vQrMXPz/model1.png)


En este caso se puede observar la estructura que se requiere para generar un esquema valido en MongoDB. Este tipo de documentos respeta un formato **json** a la hora de interactuar con los datos.
En la imagen se puede observar como se genera un **Schema** y se envían atributos (en este ejemplo: nombre, apellido, email, dirección, cuit, teléfono, dni e img). Cada uno de estos campos se pueden indicar como **required** (true / false). Para todos los campos required se puede enviar un mensaje de error personalizado en caso de que un usuario no lo envié, ademas luego, se puede generar un error general al modelo con el **uniqueValidator** donde {path} corresponde a cualquiera de los campos del modelo.
Ademas, mongo genera un _id en cada colección , en este caso no es necesario indicar este campo único para los registros como estábamos acostumbrados en las base de datos relacionales.

**Ejemplo de un modelo que incluye otro modelo como atributo para Mongo.**

Este ejemplo demuestra el caso donde se requiere de un modelo como atributo. En este caso son productos que tienen un proveedor. La manera de vincularlo es como se gráfica en la linea 18 de la imagen. Donde se le dice al schema que tendrá un **atributo** del tipo** "proveedor"** 

![](https://i.ibb.co/t3kGzKQ/model2.png)

En esta **api-rest** se construyeron **4** modelos los cuales son :
* **Usuario**: Brinda el acceso a la app.
* **Proveedor**: Brinda la posibilidad de agendar un proveedor.
* **Producto**: Brinda la posibilidad de agendar un producto el cual proviene de un Proveedor
* **Cliente**: Brinda la posibilidad de agendar un cliente.


***
**Implementando JWT.**
Implementamos un paso de seguridad en nuestra api-rest integrando JWT. En este punto ciertas consultas que exponen datos es necesario enviar el parámetro de un token para poder realizarlas.

Como se implemento?
En principio se genero un **SEED** que se envía como parámetro en una función para darle seguridad al token.

![](https://i.ibb.co/XF8HrQn/jwt2.png)

Una vez exportado se genera una función que se utilizara como middleware en cada una de las peticiones que se requiera.

![](https://i.ibb.co/4YH3ty7/jwt.png)

Esta es una función de tipo callback, la cual dará una respuesta y en base a esa respuesta sabrá que responder. Existen dos posibles escenarios, el token invalido o el token valido.

**Como se genera un token en la api**

Denominamos una ruta como la de login donde se le solicita al cliente enviar dos datos del modelo de usuario. email y contraseña. De esta manera si los campos son validos genera un token el cual puede ser utilizado para realizar las siguientes consultas.
El token tiene un tiempo de vida de 4 hs el cual fue configurado de esa manera.
Ademas, en la siguiente imagen. Se puede observar que estamos usando la librería **bcrypt**. Esta librería proporciona la posibilidad de hashear las contraseñas, de esta manera en la persistencia de los datos no se ven reflejadas las contraseñas de los posibles usuarios.


![](https://i.ibb.co/8gP8hsB/consiguetoken.png)

Esta es una función callback que envia un request a través de una petición del tipo **post** y recibe un response. Están capturados todos los escenarios posibles (error en el email, password o error en el request). En tal caso la api retroalimenta al usuario si existe un error, caso contrario procede a generar el token y mostrarlo en pantalla para su uso.


***
**Construyendo rutas e implementando diferentes verbos**

Cada modelo para ser accedido requiere implementar una ruta que lo consuma y realice las consultas necesarias. En este caso cada modelo tiene generado un CRUD (create - read - update- delete). 
Apoyándonos en funciones callback donde podemos mapear errores personalizados y caso exitoso de la consulta realizada.



