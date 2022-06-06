# CREACIÓN DE LA PCB Y ESQUEMÁTICO


Para la creación de la PCB se comenzó por el esquemático que reune las características del sistema en términos de hardware, dicho esquemático se basó en el uso de una tarjeta ESP32 a partir de las cuales se realizarán todas las operaciones del sistema. La tarjeta fué escogida debido a la cantidad de pines con los que cuenta, que fueron utilizados casi en su totalidad (se contemplo el uso de una ESP8266, pero se descartó por que se necesitaron más pines GPIO de los que esta tiene), además de sus puertos GPIO adaptados a SPI, protocolo con el cual funcionan la mayoría de periféricos del sistema, de igual modo es una tarjeta de bajo costo, con interfaz de comunicación WiFi que será utilizada para la interacción con el sistema de información.

El esquemático se dividió en los siguientes items, que se mostrarán a continuación:

* Programación e interfaces adicionales:

Para el uso de la ESP32, se tuvo que incluir una interfaz de programación, está convierte y permite programar la ESP32 por puerto serial, teniendo en cuenta que los datos de programación vienen del computador por puerto USB, para tal fin se utiliza una regleta de 6 pines que irá conectada a esta interfaz de programación. Por otro lado, para saber que la programación se hace de manera correcta y verificar la funcionalidad de la misma se incluye un LED, que servirá como indicador. Finalmente, como una solución ante posibles problemas futuros se incluyó una interfaz I2c, en la cual se pueden colocar posibles periféricos que no hayan sido tenidos en cuenta en la placa generada.



![Programacion y otros periféricos](https://github.com/felipeg86/Easyrun/blob/main/Images/Programacion_interf_aux.JPG)

* Botones integrados en la PCB

De otro lado, para habilitar el modo programación se colocó un botón que al presionarlo permite a la tarjeta entrar en sú modod de programación para recibir el código desde el computador a través de la interfaz serial de la que se habpo anteriormente; de igual modo como Botón de reset, se ubicó un botón en el pin enable de la ESP32 que puede presionarse para que la tarjeta se reinicie.



![Botones_rst](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Botones.JPG)

* Periféricos del sistema
El sistema debe hacer uso de periféricos que hagan eficiente sú funcionamiento, para ello se invcluyó un pantalla sobre la cual ya se han realizado pruebas de funcionamiento a parit del puerto SPI de la ESP32; del mismo modo se incluyeron lectores RFID (3) que también han sido probados y que de igual modo funcionan mediante protocolo SPI, para lo cual todos estos perifericos se ubicaron sobre el mismo puerto de la ESP32 y se tomaron pines diferentes para cada uno de los perifericos en sus pines de Rst y CS (SDA).



![Perifericos](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Perifericos_lector_pantalla.JPG)

* Actuadores
Debido a que es necesario asegurar las bicicletas, el sistema también preveé el uso de actuadores, los cuales se alimentarán a 5V y tendrán como señal de control una señal de control por parte de la ESP32; dichos actuadores son los servomotores con los cuales se han realizado pruebas hasta el momento, con un consumo de corriente máximo de 700mA.


![servo](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Servomotores.JPG)

* Botones 
Los últimos perifericos que se incluyen en el sistema son los botones de reporte que se han incluido para que el usuario identifique los posibles daños que se hayan generado en el uso de la bicicleta, estos se colocan en el esquema mediante conectores tipo Faston que permiten la conexión de cables de grueso calibre como los que llevarán dichos botones; además como los botones de Rst y Programación cuenta con un condensador de antirebote, para mejorar el comportamiento de las señales que provengan de estos botones.


![botones_rep](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Botones_reporte.JPG)
* ESP32
Por parte de la ESP32, se utilizará esta como ya se mencionó debido a la cantidad de pines con los que cuenta; esta tarjeta funciona a 3.3V y para su funcionamiento es útil que cuente con un condensador de bypass muy cerca de esta en la PCB, lo cual debe ser tenido en cuenta en el ruteo; por otro lado se tuvo que colocar una resistencia de pull down para el correcto funcionamiento del pin MISO de la interfaz SPI.


![esp32](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/ESP32_esquema.JPG)
![rst](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Aux%20Pines%20ESP.JPG)

