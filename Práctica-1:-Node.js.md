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



