## Objetivo

La función principal de este modulo es la de mantener en todo momento controlados algunos parámetros importantes del aire y el entorno de trabajo, concretamente en una primera fase deberán estar supervisados: 

* Temperatura |DHT22| ([Datasheets](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf))   ([Tutorial](http://www.trastejant.es/tutoriales/electronica/DHT11.html))
* Humedad relativa |DHT22| ([Datasheets](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf)) ([Tutorial](http://www.trastejant.es/tutoriales/electronica/DHT11.html))
* Gases combustibles |MQ-02|([Datasheet](http://www.seeedstudio.com/depot/datasheet/MQ-2.pdf)) ([Tutorial](http://www.trastejant.es/tutoriales/electronica/sensoresGas.html))
* Humo 
* Llamas |YG1006|([Datasheet](https://www.google.es/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0CC0QFjAA&url=https%3A%2F%2Fgithub.com%2FArduinolibrary%2FSource%2Fblob%2Fmaster%2FYG1006ataSheet.pdf%3Fraw%3Dtrue&ei=5vZpVfPPFcblUdvOgegN&usg=AFQjCNHEl1l3wDdNcfNrFchWdYTmDqVFqQ&sig2=jH6zuof1uhPpvwDufN4iUw)) (Tutorial)
* CO |MQ-07| ([Datasheet](https://www.sparkfun.com/datasheets/Sensors/Biometric/MQ-7.pdf)) ([Tutorial](http://www.trastejant.es/tutoriales/electronica/sensoresGas.html))
* CO2 |MG811| ([Datasheet](http://pdf1.alldatasheet.com/datasheet-pdf/view/172004/ETC2/MG811.html)) ([Tutorial](http://www.trastejant.es/tutoriales/electronica/sensoresGas.html))
* Partículas en suspensión 10 |GP2Y1010AU0F| ([Datasheet](http://www.robotshop.com/media/files/pdf/datasheet-com-09689.pdf)) (Tutorial)
* Partículas en suspension 2.5 |PPD42NS| ([Datasheet](http://www.sca-shinyei.com/pdf/PPD42NS.pdf)) (Tutorial)
* Alcohol, Benzeno, NOx, NH3 |MQ-135|([Datasheet](https://www.futurlec.com/Datasheet/Sensor/MQ-135.pdf)) ([Tutorial](http://www.trastejant.es/tutoriales/electronica/sensoresGas.html))

## Desarrollo

Para lograr un control óptimo en distintos puntos del espacio se creará una red de sensores, cada uno de los cuales podrán funcionar tanto de forma autónoma (tomando lecturas cada X segundos, comprobando los valores y avisando en caso de que alguno de ellos este fuera de los umbrales prefijados) como actuando como slave de un control central que podrá consultar los distintos valores de cada zona de forma inalámbrica. 

### Materiales del módulo básico
![Materiales Shield de calidad del aire](http://www.trastejant.es/proyectos/img/jarvis/materiales_calidadAire.JPG)

##Bibliografia
[Sensores MQ](http://www.china-total.com/Product/meter/gas-sensor/Gas-sensor.htm)
