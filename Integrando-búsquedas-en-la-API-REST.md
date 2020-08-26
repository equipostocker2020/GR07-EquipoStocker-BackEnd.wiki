En esta sección explicaremos gráficamente como se integra una clase que se encarga de realizar búsquedas dentro de la api. 
Para esto se definen dos métodos. El primero es una búsqueda general en toda la api y el segundo es filtrando por colección. De esta manera le brindamos diferentes posibilidades al usuario de filtrar resultados esperados en caso de que sus documentos sean varios y requiera esta funcionalidad.

![](https://i.ibb.co/VBsdnf3/busqueda1.png)

En esta imagen podemos observar las búsquedas **filtradas** por colección. En este caso se realiza una petición del tipo **get** y se envía un nuevo **endpoint** para exponer resultados **"/coleccion/:coleccion/:busqueda"**
En este claro, se aclara que todas las búsquedas se realizaran a partir de localhost:3000/coleccion. Lo que  se le solicita al usuario es que ingrese un valor para la **colección** (usuarios,productos,proveedor, cliente). y el parámetro de búsqueda que puede ser un dato (ejemplo "a" ) o puede llegar a ser una cadena o bien lo que se desee (ejemplo "stocker") en base a ese dato es lo que la api expondrá. 

Se realiza una estructura de control **switch** donde se toma como parámetro de filtro la "**tabla**" y según el resultado ejecuta alguna de las funciones o bien mapea el error donde la colección no es encontrada. En caso del flujo correcto se ejecuta la petición y devuelve resultados.
Internamente cada funcion del switch es exactamente igual, simplemente modifica el valor que se ingreso como colección por eso se abstrajo a un método para no repetir código

![](https://i.ibb.co/dcykJvb/busqueda2.png)

Podemos observar el ejemplo en el caso de que la colección sea usuarios (**function buscarUsuarios(busqueda, regex)** ) en este caso se implementa una función con promesa donde se le indica que haga un **find** dentro del modelo usuario. En caso de que sea un **rejected** nos retroalimenta con un error, en caso de que sea un **resolve** mapea resultados. Esta misma función es replicada para cada colección donde **regex** representa el valor ingresado por el usuario.

**Ejemplo de consumo: localhost:3000/coleccion/usuarios/stocker**. Si este dato hace match en la colección nos mostrara la información en la respuesta de la api.

Por otro lado, en esta misma imagen se puede observar como se realiza una búsqueda general, sin filtrar por colección. Básicamente se reutilizan todos los métodos y todas las respuestas son almacenadas en un **array** el cual ira mostrando definiendo por **posición** del **array** el tipo al que pertenecen.