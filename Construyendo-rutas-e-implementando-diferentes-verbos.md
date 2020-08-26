**Construyendo rutas e implementando diferentes verbos**

Cada modelo para ser accedido requiere implementar una ruta que lo consuma y realice las consultas necesarias. En este caso cada modelo tiene generado un CRUD (create - read - update- delete). 
Apoyándonos en funciones callback donde podemos mapear errores personalizados y caso exitoso de la consulta realizada. Ademas, se implementan el error code respetando errores http. 

* **2XX**: Peticiones ok (ejemplo 201 - created)
* **4XX**: errores Request (ejemplo 404 - bad request)
* **5XX**: errores funcionales.

**Ejemplo **GET** modelo usuarios.**

![](https://i.ibb.co/FVV5XQK/get.png)

Ademas de proporcionar la función tradicional se aplica un paginador para implementar la funcionalidad de mapear cierta cantidad de datos deseados. Se le debe proporcionar la ruta donde se realizara la petición en este caso indicada con **"/"** esto hace referencia a que la dirección sera : (GET) localhost:3000/usuarios. Este endpoint esta definido dentro de nuestro core de la aplicación (clase app.js).

En este caso mongoose nos ofrece muchas funcionalidades, una es el **find** al cual le indicamos vía parámetros los campos del modelo que se desean mapear. 
Los escenarios posibles son el **error** o la petición **ok** donde se realiza un **count** al modelo y se obtienen los datos. En esta ultima respuesta también se puede ver la cantidad de registros a través del campo **conteo**

**Ejemplo **POST** modelo usuarios.**

![](https://i.ibb.co/SrFkcRQ/post.png)

Se genera una función **callback** donde se envía el mapeo del endpoint definido, requiere el token generado y ademas de un request y una respuesta de la misma.
En este caso, sabemos que dentro del objeto del request se envía un body con los datos que ingresemos en la consulta y lo que se realiza es la asignación de cada campo del modelo a lo que viaja en el requerimiento que enviemos. En este caso se puede observar que el campo al viajar lo hace **hasheado** con **bcrypt** para que en la persistencia de datos no se pueda observar la contraseña ingresada.

Lo que se implementa es una función **save**, la cual permite persistir los datos. Puede existir un error, en el caso de que así sea se mapea como retroalimentacion.

Ejemplo url post: (POST) localhost:3000/usuario


**Ejemplo **PUT** modelo usuarios.**

![](https://i.ibb.co/HHwv34w/put.png)

Esta función callback requiere que que se le envíe por parámetro un id del usuario a actualizar y se define de esta manera **"/:id"**, requiere que se le envié token generado por el usuario y se envía una request para recibir una response.
En este caso indicamos que el valor que tendrá el id sera lo que se envié en la **req.params.id**, simplemente lo que el usuario envié por url sera tomado como el atributo id.
En este caso mongoose ofrece la función **findById** la cual es utilizada para buscar en primer lugar si existe un usuario con el id proporcionado. Luego de realizar las comprobaciones necesarias, simplemente se le indica que los nuevos valores del usuario seleccionado van a ser los que se le envían en la request y se procede a guardarlos mediante la función **save** la cual también se valida que los datos proporcionados sean correctos.

**Ejemplo url put**: (PUT) localhost:3000/usuario/**idDelUsuario**?token=**tokenObtenido**

**Ejemplo **DELETE** modelo usuarios.**

![](https://i.ibb.co/GJN5gbQ/delete.png)

Esta funcion funciona de manera muy similar al PUT antes mencionado. Se requiere enviar el id del usuario a eliminar como parametro del endpoint de esta manera "/:id".  De similar forma esto se valida con req.params.id. Ademas, tambien para este tipo de peticiones es requerido enviar el token obtenido. Luego a traves de la funcion findByIdAndRemove de mongoose se busca que el id proporcionado sea el de un usuario existente y una vez que se encuentra lo elimina.

**Ejemplo url delete**: (DELETE) localhost:3000/usuario/**idDelUsuario**?token=**tokenObtenido**
