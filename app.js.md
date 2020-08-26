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