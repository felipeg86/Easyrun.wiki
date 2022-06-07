En esta sección se explica detallada las pruebas que se ejecutaran para medir el desempeño de nuestro dispositivo. Se contemplan pruebas de todos los subsistemas que conforma el producto; etapa de alimentación, comunicación, periféricos, software, seguridad y protección. 

# Etapa de alimentación

# Comunicación 

Como se ha descrito en la funcionalidades y requerimientos del dispositivo, es necesaria la integración de un sistema de comunicación con el Sistema de Información para la gestión de los datos. Una vez fue aclarado, se inclinó por comunicación Wifi por medio del módulo del microcontrolador escogido (ESP32), además de uso de protocolo MQTT (ideal para aplicaciones de IoT). De está manera se divide las pruebas que se consideran necesarias para la aplicación; por un lado, la aplicadas al protocolo y por otro al módulo Wifi utilizado. 

## Protocolo de comunicación 
Al entender las limitaciones del protocolo MQTT, cuyo objetivo es la transmisión y recepción de mensajes con bajo consumo de potencia, es necesaria la modificación de la codificación y decodificación de estos. Específicamente se plantea el uso de diccionarios para la organización de la información, por lo que es necesario el uso de un protocolo de cifrado de la información. Como opción viable se contempla el uso de codificación json, por lo que es necesaria la construcción de pruebas de comunicación bilateral con archivos de este estilo. Para esto, se utiliza un computador como host (representando el Sistema de Información) y el cliente (ESP32) en donde se envíen y reciban archivos tipo json que representen la información estructurada en un diccionario en Python.

## Modulo Wifi
Para definir las pruebas, es necesario la contextualización de las especificaciones del módulo Wifi del microcontrolador. La ESP32 implementa un protocolo TCP/IP 802.11 b/g/n Wifi. Además de una reducción en el consumo de energía con una mínima interacción con el host.  De manera general, en su modo de mayor transmisión de datos (802.11n hasta 150 Mbps) ocupa hasta 40 MHz de ancho de banda, con una potencia de transmisión hasta de 20.5 dBm.
Sin embargo, lo indispensable en nuestra aplicación, más que verificar las especificaciones del fabricante, es determinar el alcance de la comunicación, ya que al ser una aplicación de campo abierto y que indudablemente se encontrará retirado de los puntos de conexión. Por este motivo se plantean pruebas de medición de ganancia del módulo a distancias específicas y de interés. Con el fin de poder definir los puntos máximos en los que se puede establecer la placa para lograr la transmisión correcta de información. Para esto, se plantea una prueba de medición de ganancia en el laboratorio de compatibilidad electromagnética para definir el punto máximo en el que un router es capaz de recibir la señal.
Por último, que las normas establecidas por la ANE para la transmisión en la banda de 2.4 GHz midiendo la magnitud del campo eléctrico incidente que no debe superar 50 mV/m, medida a 3m.

# Software
Dentro de las pruebas al Software encontramos diferentes tipos de las mismas, que sirven para comprobar la correcta funcionalidad del mismo, es decír que el software haga lo que se supone debe hacer, a continuación mencionamos las que se harán a nuestro diseño.

### Pruebas unitarias
Son pruebas sencillas en las cuales se comprueba la funcionalidad de métodos y funciones individuales de las clases, componentes o módulos que se usan en nuestro software. Especificamente aplicando estas pruebas a nuestro proyecto, tendremos que realizar pruebas a cada una de las clases creadas para Personas, Bicicletas y Candados, junto con los métodos de los periféricos, para verificar que cada uno de los insumos del código central cumpla con su función.

### Pruebas de integración
Estas son pruebas más complejas que involucran distintos módulos para ver como se da la interacción de los mismos y sí los resultados de las interacciones son los esperados. En términos de lo que se está realizando actualmente para este tipo de pruebas, un ejemplo son las pruebas de comunicación del sistema de bicicletas a traves de Wifi con dispositivos externos, que en la integración final serán el sistema de información. Estas pruebas se llevan a cabo enviando archivos Json, objetos de la comunicación entre sistemas que puedan ser codificados en el origen y decodificados en el destino. 

Por otro lado, la integración que se realiza en el código esqueleto de software actualmente tiene pruebas continuas de funcionamiento en la integración de las clases y métodos con el esqueleto.


Es de mencionar que las pruebas anteriores son pruebas que se realizan al mismo ritmo de la creación de código para verificar la funcionalidad del mismo paso a paso, sin embargo ahora mencionaremos las pruebas que se pueden realizar a un software que ya esta implementado completamente.

### Pruebas funcionales
Son pruebas que involucran todo el sistema y pretenden observar el resultado de una acción de cualquier tipo en el software, sin ver lo que sucede internamente en el código. Este tipo de pruebas son necesarias en nuestro software, pues a partir de ellas se podrá ver la funcionalidad acción por acción del software, es decír que podremos ver como el software reacciona ante procesos pequeños que se pueden dar en su funcionamiento normal, para ello se plantean cuatro tipos de pruebas, las cuales se mencionan a continuación.

* Prestamo con retiro de la bicicleta en menos del tiempo estipulado
* Prestamo sin retiro de la bicicleta en menos del tiempo estipulado
* Entrega de bicicleta
* Presión del botón de daño de una bicicleta

### Pruebas integrales
Son pruebas de todo el sistema que replican la funcionalidad del sistema en todo su esplendor para verificar su funcionamiento. Este tipo de pruebas son de mayor complejidad pues implican poner a prueba todo el sistema, haciendo operaciones que en funcionamiento debería hacer con normalidad, para ello en nuestro sistema se proponen realizar pruebas de prestamos y entregas de bicicletas constantes, identificando los posibles puntos de error que se pueden llegar a presentar, para probar estos y que no queden dudas sobre la robustez y funcionalidad del sistema; algunas de estas son:

* Prestamo de bicicleta seguido de entrega luego del tiempo del retiro de la bicicleta prestada
* Prestamo de bicicleta seguido de entrega antes del tiempo del retiro de la bicicleta prestada
* Prestamo de una bicicleta seguido de otro prestamo antes del tiempo de retiro de la primera bicicleta prestada
* Presión de un botón de reporte de daños mientras se realiza el prestamo de otra bicicleta
* Presión de un botón de reporte de daños mientras se realiza la entrega de otra bicicletaidas de protección previas que se tendrán para evitar problemas en el funcionamiento del mismo.

### Pruebas de rendimiento
Son pruebas que comprueban la funcionalidad del sistema cuando esta sometido a cargas importantes, es decír cuando tiene un flujo de trabajo alto y constante. Estas pruebas permiten ver la robustes del sistema ante un funcionamiento continuo y para ello se planea mantener el sistema activo por algunas horas, con prestamos y entregas de bicicletas constantes para observar lo que sucede con este, sí es capaz de funcionar dinámicamente de manera continua y sí se llega a trabar nuestro programa, como logra volver a ponerse un funcionamiento.

# Seguridad

# Protección 
En términos de protección del sistema, se plantean algunas prevenciones ante hechos que puedan darse en el funcionamiento del mismo, a continuación se exponen algunas de estas.
### Protección ante caidas de tensión en la red eléctrica
En el diseño del sistema se incluyó el uso de una batería que puede proveer energía al sistema durante un tiempo prudente para cerrar todas las operaciones de prestamo y entrega que se tenían, dicho sistema es un respaldo a la etapa de alimentación que se prevee venga desde la red eléctrica.
### Protección ante radiación electromagnética
Debido a que existen cables que irán desde la placa hasta los parqueaderos de las bicicletas, estos pueden tener problemas por inducción de corrientes que den falsos indicativos al sistema central de algun tipo de instrucción desde los lectores ó los botones de reporte, para ello se prevee el uso de cables con blindaje metalico, que evite cualquier tipo de inducción de corriente en los cables.