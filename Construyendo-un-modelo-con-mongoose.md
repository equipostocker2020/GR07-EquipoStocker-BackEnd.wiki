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
