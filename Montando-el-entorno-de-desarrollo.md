*Linux

NOTA: Estas instrucciones son de una primera prueba de instalación del entorno de desarrollo Jarvis en un Linux Ubuntu 64bit y se irán actualizando hasta conseguir un entorno de desarrollo que permita compilar y ejecutar todos los componentes (servidor y firmware)

**-Instalar S.O.**
* Partimos de una versión 14.04 de Ubuntu x64 recién instalada.

**-Instalar git**


    $ sudo apt-get install git


Clonar repositorio Jarvis a un repositorio en nuestra propia cuenta GitHub para obtener:
          
  
    https://github.com/usuario/Jarvis.git


Clonar repositorio a la máquina de desarrollo:


    $ git clone https://github.com/usuario/Jarvis.git


**-Instalar QtCreator desde**


            http://www.mirrorservice.org/sites/download.qt-project.org/archive/online_installers/2.0/qt-unified-linux-x64-2.0.2-2-online.run


**-Instalar compilador c++**


        $ sudo apt-get update
        $ sudo apt-get upgrade
        $ sudo apt-get install build-essential


* Instalar la librería necesaria para OpenGL ( es posible que ya esté instalada en el S.O. y solo haya que hacer un link a /usr/lib pero instalando todo el paquete nos evitamos tener que hacer más links a mano).


        $ sudo apt-get install libgl1-mesa-dev


**-Instalar y configurar Arduino**
* Instalar Arduino 1.6.7 desde https://www.arduino.cc/download_handler.php?f=/arduino-1.6.7-linux64.tar.xz

* Añadir las siguientes en la lista de url del gestor de placas de Arduino IDE
    
    * File->Preferences->Additional Borads Manager URLs:


             https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
             http://arduino.esp8266.com/stable/package_esp8266com_index.json



* Desde el gestor de librerías de Arduino IDE instalar las siguientes librerías:
          
    * Adafruit NeoPixel 1.0.4

    * Adafruit unified sensor

    * DHT sensor library 1.2.3

    * RTCLib


* Desde el gestor de placas de Arduino IDE instalar soporte para ESP8266 2.0.0.

* Dentro de Arduino añadir librería StandarCplusplus.zip incluida en el git de Jarvis



*Windows
*Mac