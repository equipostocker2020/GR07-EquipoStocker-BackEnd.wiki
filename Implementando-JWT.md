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

