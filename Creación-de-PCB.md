Para la creación de la PCB se comenzó por el esquemático que reune las características del sistema en términos de hardware, dicho esquemático se basó en el uso de una tarjeta ESP32 a partir de las cuales se realizarán todas las operaciones del sistema. La tarjeta fué escogida debido a la cantidad de pines con los que cuenta, que fueron utilizados casi en su totalidad (se contemplo el uso de una ESP8266, pero se descartó por que se necesitaron más pines GPIO de los que esta tiene), además de sus puertos GPIO adaptados a SPI, protocolo con el cual funcionan la mayoría de periféricos del sistema, de igual modo es una tarjeta de bajo costo, con interfaz de comunicación WiFi que será utilizada para la interacción con el sistema de información.

El esquemático se dividió en los siguientes items, que se mostrarán a continuación:

* Programación e interfaces adicionales:

Para el uso de la ESP32, se tuvo que incluir una interfaz de programación, está convierte y permite programar la ESP32 por puerto serial, teniendo en cuenta que los datos de programación vienen del computador por puerto USB, para tal fin se utiliza una regleta de 6 pines que irá conectada a esta interfaz de programación. Por otro lado, para saber que la programación se hace de manera correcta y verificar la funcionalidad de la misma se incluye un LED, que servirá como indicador. Finalmente, como una solución ante posibles problemas futuros se incluyó una interfaz I2c, en la cual se pueden colocar posibles periféricos que no hayan sido tenidos en cuenta en la placa generada.

![Programacion y otros periféricos](https://github.com/felipeg86/Easyrun/blob/main/Images/Programacion_interf_aux.JPG)

* Botones integrados en la PCB

De otro lado, para habilitar el modo programación se colocó un botón que al