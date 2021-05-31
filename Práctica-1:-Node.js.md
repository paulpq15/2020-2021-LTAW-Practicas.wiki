# Documentación Técnica
Antes de empezar tienes que asegurarte de tener disponible lo siguiente:
* **Sistema Operativo**: Tales como Windows 10, Ubuntu o Mac OS
* **Programas**: Como Visual Studio Code, Navegador (Firefox, Google Chrome por ej.) y Node.js (Versión 14.15.5)

Una vez revisado lo anterior, nuestro proyecto consiste en una tienda de gorras, la cual tiene una parte Back End o Servidor Web (lo que ve el servidor) y una parte Front End (lo que ve el cliente).
## Back End o Servidor Web
Se ha realizado la implementación de un Servidor Web utilizando Node.js, de forma que dicho servidor sea capaz de servir correctamente archivos HTML, CSS, JavaScript e Imágenes. Y en el caso de solicitarse algún recurso no disponible, generar una página HTML de error. Este código se encuentra en el archivo **tienda.js**, el cuál se ha estructurado de la siguiente manera:
* Se han importado los módulos http, fs y url.
* El manejo de las peticiones y respuestas, se realiza mediante un servidor (funcionando en local en el puerto 9000) que a partir de la url de la petición, identifica el recurso solicitado y lo busca en el path adecuado para cada recurso y lo devuelve con una respuesta 200 OK.
* Y en el caso en el que el recurso solicitado no existiese o se encontrase en otro path, el servidor devuelve una respuesta 404 Not Found.
## Front End
El front-end de la tienda, en este caso una tienda de gorras, está formado por una página principal que es **index.html** con su correspondiente archivo css para definir el estilo (**style.css**). Dentro de esta página principal encontramos 4 productos de distintos estilos de gorras. Cada uno de estos productos tiene su propio fichero html y un css común para todos (**producto.css**).

# Manual de Usuario
Para iniciar el servidor, descargamos el fichero Tienda de P1 y luego tenemos que hacer lo siguiente: 
1. Abrir Visual Studio Code y ejecutar el comando "**node tienda.js**" desde el terminal y en el directorio en el cual se encuentre el fichero.
2. A continuación, desde un navegador web, como por ejemplo Google Chrome o Mozilla Firefox accedemos a la dirección localhost:9000.
3. Ahi veríamos la pagina de la tienda, en la cual al pinchar las imágenes de los productos nos lleva a otra página y la opción de volver a atrás a la página principal.
4. Si pinchamos la imagen de "ver mas" nos saldria ERROR.

Esto seria la pagina de la tienda, espero que os guste!!!!.




