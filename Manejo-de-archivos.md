Se pensó en agregar la funcionalidad de manejo de archivos, en este caso para poder asignar una imagen cada documento de cada colección. Para esto nos apoyamos en la librería **fileUpLoad** de **Express** la cual facilita este intercambio. Ademas debimos apoyarnos en la libreria **fs** para poder manipular el file system.
Por otro lado se integro el modulo de **uuid** para poder generar nombres aleatorios para los archivos subidos.

![](https://i.ibb.co/hF4fdFp/upload1.png)

Cada petición de cambio de fotos deberá de hacer un **put**, en este caso queremos actualizar un documento. Para ello manejamos una función callback donde se envían parámetros para el endpoint("/:tipo/:id", una request y esperamos su response).
El endpoint necesita dos valores ingresados por el usuario **"tipo"** y **"id"**. El tipo hace referencia a alguna de las colecciones ("productos", "usuarios", "clientes", "proveedores") y el id hace referencia al id del documento que deseamos actualizar con una imagen.
Lo primero a revisar es si el tipo enviado pertenece a los tipos definidos en la aplicación, seguido de esto, se revisa si se envía en el request algún file con **!req.files**. Si alguna de estas validaciones no se cumplen se mapea error personalizado hacia el usuario , si no, se procede a separar el nombre de la extensión del archivo.
El sentido de esto es solo permitir ciertas extensiones posibles (**"png", "jpg", "gif", "jpeg"**) a subir al servidor donde se utilice la api y restringe al usuario a subir archivos con extensiones diferentes a las mencionadas.

![](https://i.ibb.co/q939Ptp/upload2.png) 

Una vez validado esto se empieza con el re nombramiento del archivo elegido. Para esto es que se integra **uuid** con la idea de generar un nombre aleatorio para cada archivo subido y que no exista problema con el nombre de los mismos.

![](https://i.ibb.co/1nFJ4hz/uploadmove.png)

Se comienza a mover el archivo con su nuevo nombre en el endpoint indicado en la variable **path**. En caso de existir un error la retroalimentacion al usuario lo informara en caso de que no exista error se procede a ejecutar el método **actualizarImagen**

![](https://i.ibb.co/99g9FqP/upload3.png)

Este método es controlada con un flujo tipo **switch** para cada colección generada en la api. Se ejecuta un **await** con la funcion **findById** para cada colección recordando que el id viaja como parámetro en la consulta.
En caso de que no exista tal usuario, retorna un error , y si no se procede a almacenar la foto. Antes de almacenarla se indica como variable **path** el documento el cual se requiere actualizar y se ejecuta un método para validar si ese id ya posee una imagen dentro del servidor para eliminarla y cargar la nueva.

![](https://i.ibb.co/dQLjgRL/uploadborraimagen.png)

Si el **path** existe, lo borra.

**obtener una imagen**

![](https://i.ibb.co/VVV7Zm9/Captura-de-pantalla-de-2020-08-26-14-32-33.png)

Para obtener una imagen de alguna colección se realiza una petición **get** se construye el endpoint enviando por parámetros /:tipo/:foto. El atributo **tipo** hace referencia a la coleccione y el parámetro **foto** hace referencia al nombre generado para el archivo. De esta manera podemos ver la imagen que el usuario subió. En caso de que la foto no exista o se ingrese mal un valor por defecto se deja una imagen predefinida por la api.
Para esto fue necesario crear una estructura de directorios donde todos los archivos se van a almacenar. Con la idea de que sean visibles al servidor local o bien cuando se deploye.

![](https://i.ibb.co/PWYFn0g/uploadfolder.png)

La idea es que todas las imágenes queden almacenadas en este directorio para tener una separación del código con los archivos estáticos de la api-rest
