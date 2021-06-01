# Documentación Técnica
Esta práctica consiste en convertir el servidor de chat de la práctica 3 en una aplicación nativa. El objetivo será que personas sin muchos conocimientos puedan descargarse esta app para sus plataformas, ejecutarla y ya tendrán el chat disponible para conectarse desde los dispositivos de su red privada: móviles, portátiles, tablets... y chatear entre ellos en su casa.
El servidor tiene una interfaz gráfica donde mostramos la siguiente información:
* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* Mostrar los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados

Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat.
Tambien comentar que como mejoras hemos implementado la capacidad de ver cuando un usuario está escribiendo, la cuál es muy útil y otra mejora como que suene un tono cuando llega un mensaje.

## Back End
Estará compuesto por un único archivo de JavaScript llamado **chat-server.js** , que lo ejecutaremos con node.js.

## Front End
Estará compuesto por:
* Una página principal, llamada chat_index.html y tiene su propia hoja de estilo llamada chat.css.
* Y el programa chat-client.js, el cual se encarga del funcionamiento del cliente en el navegador

### Mejoras
Se han implementado las dos siguientes mejoras:
* Incluir sonidos cuando se reciben mensajes
* Añadir la funcionalidad de "El usuario x está escribiendo..."

# Manual de Usuario
Antes de todo, el primer paso es abrir el terminal e instalar los paquetes de node.js para que funcione nuestro chat, que son:
* npm i websocket
* npm i colors
* npm i express
* npm i socket.io

Una vez instalado todo esto, el segundom paso es seguir esta serie de instrucciones:
1. Ir a mi usuario paulpq15 de github y descargar la carpeta P3 con todos los ficheros.
2. Ir a Visual Studio Code y ubicarnos en la ruta donde estan estos ficheros.
3. Al chat-server.js abrirle un terminal y ejecutar el comando **"node chat-server,js"**.
4. Irnos a un navegador y escribir la dirección **"localhost:9000"**

Ahora podemos disfrutar del chat, espero que os guste!!!!.