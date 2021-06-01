# Documentación Técnica
Esta práctica consiste en convertir el servidor de chat de la práctica 3 en una aplicación nativa. El objetivo será que personas sin muchos conocimientos puedan descargarse esta app para sus plataformas, ejecutarla y ya tendrán el chat disponible para conectarse desde los dispositivos de su red privada: móviles, portátiles, tablets... y chatear entre ellos en su casa.

El servidor tiene una interfaz gráfica donde mostramos la siguiente información:
* **Versión de node**
* **Versión de Electron**
* **Versión de Chrome**
* **URL a la que se deben conectar los clientes para chatear**
* **Mostrar los mensajes que llegan al servidor, del resto de usuarios**
* **Botón de pruebas para enviar un mensaje a todos los clientes conectados**
* **Número de usuarios conectados**

Y como mejora mostramos más información en la interfaz gráfica, las cuales son:
* **Arquitectura**
* **Plataforma**
* **Directorio**

# Manual de Usuario
Antes de todo, el primer paso es abrir el terminal e instalar los paquetes de node.js para que funcione nuestro chat, que son:
* npm i websocket
* npm i colors
* npm i express
* npm i socket.io

Más los siguientes que utilizaremos también en esta práctica:
* npm i electron
* npm i ip
* npm i process

Una vez instalado todo esto, el segundo paso es seguir esta serie de instrucciones:
1. Ir a mi usuario paulpq15 de github y descargar la carpeta P4 con todos los ficheros.
2. Ir a Visual Studio Code y ubicarnos en la ruta donde estan estos ficheros.
3. Abrir un terminal y ejecutar el comando **"npm start"**. Y luego se nos abrirá la aplicación.
4. En esta aplicacion veremos una URL para acceder al *"Chat Room"*. Copiamos dicha url en un navegador y estaremos dentro del *Chat Room*.
5. Todos los mensajes que enviemos desde el *Chat Room* los podremos ver en la ventana de la aplicación de electron.
6. Si pulsamos el botón de prueba que encontramos en la ventana de la aplicación de electron podremos ver que el mensaje que imprime aparece tanto en la ventana de la aplicación como en el navegador del *Chat Room*.

Esto ya estaria, asi que en conclusión, todo esto nos ha venido bien para practicar Electron por lo que ahora a disfrutar y espero que os guste!!!!.