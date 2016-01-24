Para poner en funcionamiento un nuevo modulo Jarvis lo primero que debemos hacer es cargar el firmware en el. 

Para ello descargaremos la ultima versión del firmware del repositorio de Makespace Madrid y abrimos el **ficheroJarvisFirmware.ino** con el IDE de Arduino. Conectamos el nuevo modulo por USB al ordenador y hacemos clic sobre el botón "subir" (que tiene el icono de una flecha). 

Tras unos instantes veremos el mensaje de que ha sido subido correctamente al ESP2866. 

## Configurando el modulo a la wifi
Ahora es el momento de configurar el modulo para que sea capaz de conectarse a nuestra red wifi, para ello abrimos la consola de Arduino y tecleamos lo siguiente: 

**[N|scl|AP|PASS]**

AP es el nombre de nuestra red y pass la contraseña necesaria para conectarse. Por ejemplo, si nuestra red se llama "miWifi" y la contraseña es "12345", teclearemos: 

[N|scl|miWifi|12345]

![Configurando el modulo Jarvis](http://www.trastejant.es/proyectos/img/jarvis/conectandoModulo.png)

## Conectándonos al modulo

Si ahora reiniciamos el modulos este nos mostrara por consola la IP que se le ha asignado tras conectarse. 
![Modulo Jarvis devolviendo su IP](http://www.trastejant.es/proyectos/img/jarvis/moduloConectado.png)
Con esta IP podemos conectarnos al modulo. 

