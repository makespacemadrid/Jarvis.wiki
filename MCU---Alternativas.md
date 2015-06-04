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