Para poner en funcionamiento un nuevo modulo Jarvis lo primero que debemos hacer es cargar el firmware en el. 

Para ello descargaremos la ultima versión del firmware del repositorio de Makespace Madrid y abrimos el **fichero JarvisFirmware.ino** con el IDE de Arduino. Conectamos el nuevo modulo por USB al ordenador y hacemos clic sobre el botón "subir" (que tiene el icono de una flecha). 

Tras unos instantes veremos el mensaje de que ha sido subido correctamente al ESP2866. 

##Primera configuración del modulo:
Los módulos cargan su configuración desde la EEPROM interna, la primera vez que los flasheamos se cargara la configuración por defecto. En ella el modulo entrara en modo 'Ap de configuración' y abrirá una wifi llamada Configureme para que nos conectemos a ella.
Cuando esté configurado en modo cliente intentara conectar automáticamente con la red que tenga guardada.

Nos conectamos a la red de configuración (contraseña configureme) y abrimos la aplicación de test o el server de Jarvis en el pc. 
En modo AP el modulo esta en la IP 192.168.4.1, nos conectamos a el manualmente y con la ventana de configuración del Nodo configuramos el ID, el tipo de nodo, la configuración wifi, la dirección del server de Jarvis, y los pines que utiliza el nodo.
Para que la configuración sea efectiva hay que salvar la configuración y reiniciar el nodo.

## Comandos serie
Los módulos también responden al protocolo a través del terminal serie, ademas escupen por el información de debug.

###-Configurar Wifi:

 **[N|scl|AP|PASS]**

 **[N|sap|AP|PASS]**

El comando scl es para modo cliente(el nodo se conecta a un AP), y con el comando sap el nodo creara su propio AP de wifi, lo siguiente que va en el comando son los parámetros de configuración; AP es el nombre de nuestra red y pass la contraseña necesaria para conectarse. Por ejemplo, si queremos conectar el nodo a nuestro wifi de casa que se llama "miWifi" y la contraseña es "12345", teclearemos: 

[N|scl|miWifi|12345]

![Configurando el modulo Jarvis](http://www.trastejant.es/proyectos/img/jarvis/conectandoModulo.png)


El modulo escupirá por el terminal serie la configuración IP entre otros valores
(Foto desactualizada)
![Modulo Jarvis devolviendo su IP](http://www.trastejant.es/proyectos/img/jarvis/moduloConectado.png)
Con esta IP podemos conectarnos al modulo. 

###-Manejo de la eeprom:

 **[N|save]** Salva los datos en memoria a la EEPROM.

 **[N|clear]** Borra los datos en EEPROM.

 **[N|reload]** Carga los datos de la EEPROM en la memoria.


Para hacer un 'factory reset' hay que borrar la configuración de la EEPROM y reiniciar el modulo, el el siguiente arranque cargara la configuración por defecto al no encontrar la configuración en la EEPROM.