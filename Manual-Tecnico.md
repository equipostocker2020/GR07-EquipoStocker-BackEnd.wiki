## Manual técnico Api-Rest Stocker.
El objetivo de este documento es documentar el funcionamiento de esta api-rest expuesta como backend de nuestro proyecto Stocker App.

Comenzando...
***
**Punto de inicio de la aplicación Node.**

_app.js_

Toda la configuración, requires , rutas, middlewares, encoding , conexion a la base de datos pasa por esta clase. Así como la configuración del puerto donde se expone la api.


![](https://i.ibb.co/pPGG8Bf/appjs1.png)

![](https://i.ibb.co/DYyP7px/appjs2.png)

![](https://i.ibb.co/zS54LQw/appjs3.png)

El objetivo de esta clase es la configuración general de la aplicación. Donde se importan los módulos de express (servidor) , mongoose (para lograr comunicación la base de datos) y body-parser.

Ademas, todas las rutas que luego se implementaran están declaradas para poder tener acceso por scope a la clase.
Se configuran los headers por defecto de la api para que estos viajen en cada request enviada, ademas los verbos que se soportan hasta el momento.

Se genera una conexión local a mongo para realizar las pruebas de desarrollo necesarias y ver el funcionamiento general, luego se implementan las rutas y se levanta el servicio exponiéndolo en el puerto 3000.

## Construyendo un modelo con moongose.

La tecnologia elegida para la persistencia de datos fue una base de datos no relacional en MongoDb. Para ello, ofrece una libreria conocida como mongoose para lograr una integracion limpia, rapida y eficaz. 
Existe mucha documentacion disponible, incluso la oficial, con la cual se podran generar modelos y consumirlos sin mayores dificultades.

**Ejemplo de un modelo tradicional para Mongo.**

![](https://i.ibb.co/vQrMXPz/model1.png)


En este caso se puede observar la estructura que se requiere para generar un esquema valido en MongoDB. Este tipo de documentos respeta un formato json a la hora de interactuar con los datos.
En la imagen se puede observar como se genera un Schema y se envían atributos (en este ejemplo: nombre, apellido, email, dirección, cuit, teléfono, dni e img). Cada uno de estos campos se pueden indicar como required (true / false). Para todos los campos required se puede enviar un mensaje de error personalizado en caso de que un usuario no lo envié, ademas luego, se puede generar un error general al modelo con el uniqueValidator donde {path} corresponde a cualquiera de los campos del modelo.
Ademas, mongo genera un _id en cada colección , en este caso no es necesario indicar este campo único para los registros como estábamos acostumbrados en las base de datos relacionales.

**Ejemplo de un modelo que incluye otro modelo como atributo para Mongo.**

Este ejemplo demuestra el caso donde se requiere de un modelo como atributo. En este caso son productos que tienen un proveedor. La manera de vincularlo es como se gráfica en la linea 18 de la imagen. Donde se le dice al schema que tendrá un atributo del tipo "proveedor" 

![](https://i.ibb.co/t3kGzKQ/model2.png)


