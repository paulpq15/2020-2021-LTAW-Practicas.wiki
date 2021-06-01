# Documentación Técnica
La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo. 
Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node.
Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán).
Estos comandos son:
* **/help**: Mostrará una lista con todos los comandos soportados.
* **/list**: Devolverá el número de usuarios conectados.
* **/hello**: El servidor nos devolverá el saludo.
* **/date**: Nos devolverá la fechaNos devolverá la fecha.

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

Una vez instalado todo esto, el segundo paso es seguir esta serie de instrucciones:
1. Ir a mi usuario paulpq15 de github y descargar la carpeta P3 con todos los ficheros.
2. Ir a Visual Studio Code y ubicarnos en la ruta donde estan estos ficheros.
3. Al chat-server.js abrirle un terminal y ejecutar el comando **"node chat-server.js"**.
4. Irnos a un navegador y escribir la dirección **"localhost:9000"**.

Ahora podemos disfrutar del chat, espero que os guste!!!!.