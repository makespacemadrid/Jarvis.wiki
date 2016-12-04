Comparativa de hardware:

**(Rellenar y completar)**


**Placa** : Intel Edison:
 Tenemos varias por el espacio, si en algún sitio sirven bien se podrían poner en uso.

 **Requisitos**: Tarjeta SD, alimentar a 5V

 **I/O**: 30 pines de i/o (creo, mirar datasheet)

 **Ventajas**:

  -Corre linux

 **Desventajas**:

  -Mala gestión de los timing estrictos

**datasheet : (buscar!)**
***
**Placa** : ESP-01:
 Placa mini basada en el esp8266

 **Requisitos**: alimentar a 3.3

 **I/O**:(mirar datasheet)

 **Ventajas**: 

  -precio(3-5€€)

 **Desventajas**:

  -pocos i/o

**datasheet : (buscar!)**
***

**Placa** : nodemcu:
 Placa de desarrollo basada en el esp8266

 **Requisitos**: alimentar a 5

 **I/O**: 10, 1 analogico(0-1V)(creo, mirar datasheet)

 **Ventajas**: 

  -modulo esp con cabeceras y regulador a 5V.

 **Desventajas**:

  -

**datasheet : (buscar!)**
***

**Placa** : ESP-01 + arduino nano:
 esp01 como puente wifi<-->serial y arduino nano para gestionar los i/o

 **Requisitos**: alimentar a 3.3

 **I/O**: 13 digitales, 7 analogico)(creo, mirar datasheet)

 **Ventajas**: 

  -Compatibilidad con arduino

  -OTA volcando el firmware en el nano a traves del esp

  -El conjunto es mas barato que un nodemcu

 **Desventajas**:

  - El regulador de 3.3V de Arduino no sirve, hay que montar un regulador independiente para alimentarlo.

**datasheet : (buscar!)**
***

**Placa** : raspberry pi 2

 **Requisitos**: alimentar a 5

 **I/O**: (mirar datasheet)

 **Ventajas**: 

  -corre linux.

 **Desventajas**:

  -programación especifica.

**datasheet : (buscar!)**
***

**Placa** : Teensy 3.1/3.2

 **Requisitos**: voltaje de funcionamiento 3.3v

 **I/O**: (mirar datasheet)
	- 34 pines digitales de E/S.
	- 21 pines de entrada analógica
	- 1 pin de salida analógica real.
	- 1 puerto usb
	- 3 puertos serie (2 con FIFO),
	- 1 puerto SPI
	- 1 puerto CAN BUS
	- 2 puertos I2C
	- 1 puerto I2S audio. 

 **Ventajas**: 

	- Compatible con Arduino IDE tras instalar Teeensyduino
	- Tamaño reducido
	- Tolera 5v de entrada en los pines digitales.
	- Incorpora RTC, solo necesita cristal de cuarzo externo y bateria de 3v
	- Incorpora procesador de 32bits ARM Cortex M4 el cual puede funcionar hasta 120Mhz (haciendo overclock).
	- 64 kb de SRAM y 256kb de FLASH.
	- Tiene un DAC de 12bit para salida analógica real.
	- Incorpora controlador DMA con 16 canales
	- Disponibles bibliotecas software para realizar calculos aprovechando las capacidades DSP del procesador (p.e. procesado digital de audio).
	- Compatibilidad con un gran número de bibliotecas de Arduino.

 **Desventajas**:
	- Voltaje de funcionamiento de 3.3v
	- Necesita programación a bajo nivel para aprovechar todo su potencial, aunque en la actualidad van apareciendo librerias que aprovechan sus capacidades
	( OctoWS2811, Arduino SD library, Optimized ILI9341 TFT Library, Teensy Audio Library, ...).
	-

**datasheet : **
https://www.pjrc.com/teensy/K20P64M72SF1RM.pdf
***