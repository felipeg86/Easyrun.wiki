# Creación del esquemático

El esquemático que reune las características del sistema en términos de hardware, se basó en el uso de una tarjeta ESP32 a partir de las cuales se realizarán todas las operaciones del sistema. La tarjeta fué escogida debido a la cantidad de pines con los que cuenta, que fueron utilizados casi en su totalidad (se contemplo el uso de una ESP8266, pero se descartó por que se necesitaron más pines GPIO de los que esta tiene), además de sus puertos GPIO adaptados a SPI, protocolo con el cual funcionan la mayoría de periféricos del sistema, de igual modo es una tarjeta de bajo costo, con interfaz de comunicación WiFi que será utilizada para la interacción con el sistema de información.

El esquemático se puede observar en este [link](https://github.com/felipeg86/Easyrun/blob/main/Circuit%20Design/Final%20Schematic/Schematic_print.pdf) y se  dividió en los siguientes items, que se mostrarán a continuación:

## Programación e interfaces adicionales:

Para el uso de la ESP32, se tuvo que incluir una interfaz de programación, está convierte y permite programar la ESP32 por puerto serial, teniendo en cuenta que los datos de programación vienen del computador por puerto USB, para tal fin se utiliza una regleta de 6 pines que irá conectada a esta interfaz de programación. Por otro lado, para saber que la programación se hace de manera correcta y verificar la funcionalidad de la misma se incluye un LED, que servirá como indicador. Finalmente, como una solución ante posibles problemas futuros se incluyó una interfaz I2c, en la cual se pueden colocar posibles periféricos que no hayan sido tenidos en cuenta en la placa generada.



![Programacion y otros periféricos](https://github.com/felipeg86/Easyrun/blob/main/Images/Programacion_interf_aux.JPG)

## Botones integrados en la PCB

De otro lado, para habilitar el modo programación se colocó un botón que al presionarlo permite a la tarjeta entrar en sú modod de programación para recibir el código desde el computador a través de la interfaz serial de la que se habpo anteriormente; de igual modo como Botón de reset, se ubicó un botón en el pin enable de la ESP32 que puede presionarse para que la tarjeta se reinicie.



![Botones_rst](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Botones.JPG)

## Periféricos del sistema
El sistema debe hacer uso de periféricos que hagan eficiente sú funcionamiento, para ello se invcluyó un pantalla sobre la cual ya se han realizado pruebas de funcionamiento a parit del puerto SPI de la ESP32; del mismo modo se incluyeron lectores RFID (3) que también han sido probados y que de igual modo funcionan mediante protocolo SPI, para lo cual todos estos perifericos se ubicaron sobre el mismo puerto de la ESP32 y se tomaron pines diferentes para cada uno de los perifericos en sus pines de Rst y CS (SDA).



![Perifericos](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Perifericos_lector_pantalla.JPG)

## Actuadores
Debido a que es necesario asegurar las bicicletas, el sistema también preveé el uso de actuadores, los cuales se alimentarán a 5V y tendrán como señal de control una señal de control por parte de la ESP32; dichos actuadores son los servomotores con los cuales se han realizado pruebas hasta el momento, con un consumo de corriente máximo de 700mA.


![servo](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Servomotores.JPG)

## Botones 
Los últimos perifericos que se incluyen en el sistema son los botones de reporte que se han incluido para que el usuario identifique los posibles daños que se hayan generado en el uso de la bicicleta, estos se colocan en el esquema mediante conectores tipo Faston que permiten la conexión de cables de grueso calibre como los que llevarán dichos botones; además como los botones de Rst y Programación cuenta con un condensador de antirebote, para mejorar el comportamiento de las señales que provengan de estos botones.


![botones_rep](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Botones_reporte.JPG)
## ESP32
Por parte de la ESP32, se utilizará esta como ya se mencionó debido a la cantidad de pines con los que cuenta; esta tarjeta funciona a 3.3V y para su funcionamiento es útil que cuente con un condensador de bypass muy cerca de esta en la PCB, lo cual debe ser tenido en cuenta en el ruteo; por otro lado se tuvo que colocar una resistencia de pull down para el correcto funcionamiento del pin MISO de la interfaz SPI.


![esp32](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/ESP32_esquema.JPG)
![rst](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Aux%20Pines%20ESP.JPG)



Lo anterior tiene relación con el funcionamiento del sistema, sin embargo ahora veremos como se realiza la alimentación de este sistema, lo cual es de vital importancia para el mismo.

## Sistema de alimentación
El sistema de alimentación en general toma la tensión que proviene de la red y se indica mediante conectores faston en la imagen abajo, para convertirlo a dos señales diferentes, una de 5 V que permite el funcionamiento de los actuadores que son quienes más potencia consumirán cuando se activen y otra de 3.3 V que alimenta a los perifericos digitales y a la ESP32.


![sis alimentacion](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Potencia.JPG)

Este sistema de alimentación por dentro se compone de diferentes circuitos que permiten la transformación de la energía para nuestros fines, en la siguiente imágen se pueden ver en general los componentes de dicho sistema de alimentación.


![aliment](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Potencia_Interno.JPG)
En la parte superior izquierda se puede ver el circuito rectificador creado para nuestro sistema que como se mencionó tiene pequeños subsistemas que ayudan a la transformación de la energía; primero comenzaremos con los circuitos en la parte inferior, que permiten el uso de la batería.

### Cargador de la batería
Es un circuito construido especificamente para generar la carga de la batería, el cual permite que se alimente continuamente esta a partir de la energía de la red, impidiendo de igual modo una mayor carga de la misma cuando se llegue al 100% de su capacidad.


![cargador_bat](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Cargador_bateria.JPG)

### Conversor de tensión de la batería
Teniendo la batería cargada, esta tiene una tensión nominal menor a los 5 voltios y ya que esta es la tensión máxima que se necesita para el funcionamiento de nuestro circuito, se tuvo que crear un conversor que elevara la tensión de la batería a 5V, este circuito es

![conv bat](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Convertidor_bateria.JPG)

De otro lado y como ya se mencionó anteriormente en funcionamiento normal del sistema, este se alimenta de la red, pero debido a que la tensión proveniente del transformador no cumple con las caracteristicas de alimentación del sistema se tuvieron que realizar conversores DC-DC para generar las tensiones de alimentación del sistema, ambos circuitos se muestran a continuación.

### Conversor de 3.3V
![30.3](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Convertidor%203.3.JPG)

### Conversor de 5V
![conv5](https://github.com/felipeg86/Easyrun/blob/fa56690518c7ec025c2ce8b4ed32134038a56ead/Images/Convertidor%205.JPG)

Finalmente en el esquematico es imortante indicar que la decisión de si se alimenta o no nuestro sistema con la batería se da mediante dos diodos, los cuales harán que la tensión más grande, normalmente la proveniente de los conversores DC-DC de la red domine, pero cuando no exista tensión en la red, la batería entre como respaldo.


# Ruteo

Para realizar el ruteo se asignaron las huellas correspondientes a todos los componentes, teniendo en cuenta los componentes y tamaños disponibles. Se escogieron en su mayoría componentes SMD que permitieran soldarse a mano (0805) y para los perifericos se hizo uso de conectores JST que permiten un ajuste seguro de los cables.

Al comenzar a realizar el ruteo se tuvieron algunas reglas de diseño en cuenta, se dejaron espacios para los tornillos que asegurarán la placa a la carcasa y se dieron dos tamaños diferentes de pistas, el primero de 0.42 mm para pistas digitales y de baja potencia y el segundo de 1 mm para vías de alimentación y potencia, con estas últimas en el trazado se buscó hacer un circulo cerrado para evitar generacion de ruido electromagnético. Las vías creadas en la placa tenían el mismo diametro que la pista correspondiente, para evitar cuellos de botella para la corriente y fueron utilizadas de igual modo en diversos puntos de la placa para generar menor resistividad entre la tierra en las caras de la misma. Relacionado con lo último, se crearon planos de tierra en toda la placa para evitar generaciones de ruido electromagnético innecesarias.

A continuación podemos observar el resultado del ruteo manual realizado.
![caraba](https://github.com/felipeg86/Easyrun/blob/10b7c09bb00c02dfdc4dc84201ca690bb029382b/Images/PCB_down.JPG)
![car arr](https://github.com/felipeg86/Easyrun/blob/10b7c09bb00c02dfdc4dc84201ca690bb029382b/Images/PCB_up.JPG)

# Resultado final
Luego del ruteo se realizó la generación de los archivos de fabricación de las placas, con los cuales se mandó fabricar la misma en JLCPCB, con un costo de USD 4 por 5 placas, el envío costó alredor de USD 43 y debido a que el costo de los productos, por haber sido enviados en conjunto con otras placas era mayor a USD 10 se debió pagar un total de COP 143.000 en aduana; Despues de este largo viaje el resultado de la placa se muestra a continuación.

![placa](https://github.com/felipeg86/Easyrun/blob/d00c1d54a7400846ce5fb3b9f3bb978710d442f3/Images/Fabricación%20placa%202_0.jpeg)
![placa20](https://github.com/felipeg86/Easyrun/blob/d00c1d54a7400846ce5fb3b9f3bb978710d442f3/Images/Fabricación%20placa.jpeg)

# Proceso de soldadura

Para iniciar con el proceso de soldadura se partio desde el esquema de potencia para asegurarse que el funcionamiento fuese el esperado y no tener problemas de alimentacion al instalar los demas componentes. Para este proceso, ademas de la soldadura de la mayoria de los componentes, se poncharon los cables del transformador y la bobida que se conectaron a la placa por medio de terminales tipo faston.

Despues de verificar las etapas de potencia se procedio a realizar el proceso de soldadura superficial, en el cual se presentaron algunos problemas debido al tamaño de los componentes, el espacio reducido y la frajilidad de los leds. Ademas se presentaron problemas con la soldadura del programador de la placa, debido a que por un error quedo al revez, fue necesario desoldar y estropear el dispositivo para poner uno nuevo mas adelante. 

Por ultimo se soldaron los sockets tipo jst para poder conectar los diferentes perifericos. Los nconvenientes en esta etapa final de soldadura es que el material de los conectores es muy delicado y con el calor del cautin uno de ellos se alcanzo a dañar. 