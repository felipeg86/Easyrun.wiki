En esta sección se explica detallada las pruebas que se ejecutaran para medir el desempeño de nuestro dispositivo. Se contemplan pruebas de todos los subsistemas que conforma el producto; etapa de alimentación, comunicación, periféricos, software, seguridad y protección. 

# Etapa de alimentación

## Planteamiento
Dado que la etapa de alimentación es vital para el correcto funcionamiento del sistema y un mal funcionamiento podría llevar a la destrucción de elementos, se plantea que esta bebe ensamblarse de manera modular realizando pruebas en cada paso del proceso. En este sentido, se planean 4 fases de prueba que involucran a los módulos indicados en la imagen siguiente. Finalmente, se llevará a prueba el sistema completo con cargas equivalentes a las finales.

![Pruebas Alimentación](https://github.com/felipeg86/Easyrun/blob/main/Images/Pruebas%20Alimentaci%C3%B3n.png) 

Dentro de estas pruebas se medirán las formas de onda de la tensión de entrada y salida de cada módulo, verificando que se encuentren dentro de los límites establecidos por los fabricantes de los integrados o por los [requisitos del sistema](https://github.com/felipeg86/Easyrun/wiki/Alimentaci%C3%B3n), según sea el caso. Adicionalmente, para las pruebas del sistema completo debe medirse de forma indirecta la forma de onda de la corriente de entrada con el fin de calcular el factor de potencia y eficiencias entrada salida de la conversión AC-DC. Estos valores serán comparados con los de simulación y con los esperados en los requerimientos con el fin de evaluar el desempeño obtenido.</br>

Finalmente, se plantea llevar a cabo una prueba en la que se suspenda la alimentación de la red eléctrica y se verifique que continúe la alimentación a las cargas de prueba haciendo uso de la batería incorporada. 

## Desarrollo de las pruebas
### Fase 1
Se montaron el transformador de _12 Vrms_ y el rectificador diseñado, con una carga de prueba de _10 Ohm_ con el fin de medir el factor de potencia, tensión de salida y rizado, encontrando lo siguiente:

* _FP_ = _0.91_
* _V_rect_ = _18.7 Vdc_
* _V_ripple_ = _200 mVrms_

Se concluye que el factor de potencia resultó ligéramente mayor al de simulación dado que el transformador tuvo una inductancia mayor que la supuesta. Por otra parte, la tensión del rectificador resultó también mayor por causa de variaciones en el transformador. Sin embargo, esto no se considera un inconveniente. Finalmente, el rizado se asimila al deseado, indicando que el diseño del filtro RLC fue correcto para la carga equivalente.

### Fase 2

Se removió la carga de prueba del rectificador, se continuó con la soldadura de los convertidores buck y se pusieron cargas de prueba a las salidas de estos. Pudo verificarse que las tensiones de salida eran _5 V_ y _3.3 V_ de acuerdo con lo esperado, con un rizado inferior al _4%_. De esta manera, se concluyó que el funcionamiento hasta este punto era como el esperado. Sin embargo, debido a que la tensión del rectificador resultó superior a la esperada, el condensador de Bypass del convertidor de _5 V_ se quemó, ya que no estaba sobredimensionado. De cualquier manera, el hecho de no utilizar este condensador no influye en el funcionamiento por lo que se decidió seguir adelante, ya que su remplazo resultaba costoso a nivel de tiempo. 

### Fase 3 

Dado que el circuito para carga de la batería fue extraído de la hoja de datos del fabricante, funcionó de manera adecuada y no fue necesario contemplar modificación alguna.

### Fase 4 

Al intentar probar el convertidor boost de la batería se encontró que no había señal de activación en el transistor de conmutación. Al investigar el problema se encontró que el 555 no se encontraba conectado a la alimentación de la batería por un error en el diseño de la placa. Adicionalmente, el integrado que se compró no podía operar con la tensión de la batería y debido a la falta de disponibilidad de semiconductores, se concluyó que en el tiempo restante era imposible realizar la corrección.

De esta manera, el sistema no puede operar con baterías y depende de la conexión a la red eléctrica.

# Comunicación  

Como se ha descrito en la funcionalidades y requerimientos del dispositivo, es necesaria la integración de un sistema de comunicación con el Sistema de Información para la gestión de los datos. Una vez fue aclarado, se inclinó por comunicación Wifi por medio del módulo del microcontrolador escogido (ESP32), además de uso de protocolo MQTT (ideal para aplicaciones de IoT). De está manera se divide las pruebas que se consideran necesarias para la aplicación; por un lado, la aplicadas al protocolo y por otro al módulo Wifi utilizado. 

## Protocolo de comunicación 
Al entender las limitaciones del protocolo MQTT, cuyo objetivo es la transmisión y recepción de mensajes con bajo consumo de potencia, es necesaria la modificación de la codificación y decodificación de estos. Específicamente se plantea el uso de diccionarios para la organización de la información, por lo que es necesario el uso de un protocolo de cifrado de la información. Como opción viable se contempla el uso de codificación json, por lo que es necesaria la construcción de pruebas de comunicación bilateral con archivos de este estilo. Para esto, se utiliza un computador como host (representando el Sistema de Información) y el cliente (ESP32) en donde se envíen y reciban archivos tipo json que representen la información estructurada en un diccionario en Python.

## Modulo Wifi
Para definir las pruebas, es necesario la contextualización de las especificaciones del módulo Wifi del microcontrolador. La ESP32 implementa un protocolo TCP/IP 802.11 b/g/n Wifi. Además de una reducción en el consumo de energía con una mínima interacción con el host.  De manera general, en su modo de mayor transmisión de datos (802.11n hasta 150 Mbps) ocupa hasta 40 MHz de ancho de banda, con una potencia de transmisión hasta de 20.5 dBm.
Sin embargo, lo indispensable en nuestra aplicación, más que verificar las especificaciones del fabricante, es determinar el alcance de la comunicación, ya que al ser una aplicación de campo abierto y que indudablemente se encontrará retirado de los puntos de conexión. Por este motivo se plantean pruebas de medición de ganancia del módulo a distancias específicas y de interés. Con el fin de poder definir los puntos máximos en los que se puede establecer la placa para lograr la transmisión correcta de información. Para esto, se plantea una prueba de medición de ganancia en el laboratorio de compatibilidad electromagnética para definir el punto máximo en el que un router es capaz de recibir la señal.
Por último, que las normas establecidas por la ANE para la transmisión en la banda de 2.4 GHz midiendo la magnitud del campo eléctrico incidente que no debe superar 50 mV/m, medida a 3m.

# Software
Dentro de las pruebas al Software encontramos distintos criterios que sirven para comprobar la correcta funcionalidad del mismo. En las siguientes secciones se mencionan las que se ejecutaran en la implementación.

### Pruebas unitarias
Son pruebas sencillas en las cuales se comprueba la funcionalidad de métodos y funciones individuales de las clases, componentes o módulos que se usan en nuestro software. Específicamente aplicando estas pruebas a nuestro proyecto, tendremos que realizar verificaciones a cada una de las clases creadas para Personas, Bicicletas y Candados, junto con los métodos de los periféricos, para verificar que cada uno de los insumos del código central cumpla con su función.

* [Pruebas de los lectores RFID](https://github.com/felipeg86/Easyrun/blob/main/Videos/Prueba_lectores.mp4)
* [Pruebas del Display](https://github.com/felipeg86/Easyrun/blob/main/Videos/Prueba_Display.mp4)
* [Pruebas de los motores](https://github.com/felipeg86/Easyrun/blob/main/Videos/Prueba_motores.mp4)
[Pruebas de los botones de reporte](https://github.com/felipeg86/Easyrun/blob/main/Videos/Pruebas_botones.mp4)

### Pruebas de integración
Estas son pruebas de mayor complejidad que involucran distintos módulos para ver como se da la interacción de los mismos, además de verificar que los resultados sean los esperados. En términos de lo que se está realizando actualmente para este tipo de pruebas, un ejemplo son las pruebas de comunicación del sistema de bicicletas a través de Wifi con dispositivos externos, que en la integración final serán el sistema de información. Estas pruebas se llevan a cabo enviando archivos Json, objetos de la comunicación entre sistemas que puedan ser codificados en el origen y decodificados en el destino. Por otro lado, la integración que se realiza en el código esqueleto de software actualmente tiene pruebas continuas de funcionamiento en la integración de las clases y métodos con el esqueleto.

Cabe aclarar que las pruebas anteriores son programas que se ejecutan al mismo ritmo de la creación de código para verificar la funcionalidad del mismo paso a paso. Sin embargo, en las siguientes secciones se aclaran las pruebas que se pueden realizar a un software que ya esta implementado completamente.

* [Pruebas de integración de Lectores y Display](https://github.com/felipeg86/Easyrun/blob/main/Videos/Prueba_integracion_Display_Lectores.mp4)

### Pruebas funcionales
Son pruebas que involucran todo el sistema y pretenden observar el resultado de una acción de cualquier tipo en el software sin ver lo que sucede internamente en el código. Este tipo de pruebas son necesarias en nuestro software, pues a partir de ellas se podrá ver la funcionalidad acción por acción dentro de la ejecución. Para ello se plantean cuatro tipos de pruebas:
* [Introducción](https://github.com/felipeg86/Easyrun/blob/main/Videos/Introduccion_pruebas_funcionales.mp4)
* [Entrega y préstamo con retiro de la bicicleta en menos del tiempo estipulado; presión del botón de daño](https://github.com/felipeg86/Easyrun/blob/main/Videos/Prueba_prestamo_exitoso%2Binterrupcion.mp4)
* [Préstamo sin retiro de la bicicleta en menos del tiempo estipulado](https://github.com/felipeg86/Easyrun/blob/main/Videos/Prueba_prestamo_fallido.mp4)


### Pruebas integrales
Son pruebas de todo el sistema que replican la funcionalidad completa para verificar su funcionamiento. Este tipo de pruebas son de mayor complejidad pues implican poner a prueba todo el sistema, verificando que las tareas se ejecuten con normalidad. Para esto se proponen realizar pruebas de prestamos y entregas de bicicletas constantes, identificando los posibles puntos de vulnerabilidad que se pueden llegar a presentar. Se plantean las siguientes tareas para la verificación:

* [Préstamo de bicicleta seguido de entrega luego del tiempo del retiro de la bicicleta prestada](https://github.com/felipeg86/Easyrun/blob/main/Videos/Pruebas_Integrales_1.mp4)
* [Préstamo de bicicleta seguido de entrega antes del tiempo del retiro de la bicicleta prestada](https://github.com/felipeg86/Easyrun/blob/main/Videos/Pruebas_integrales_2.mp4)
* [Préstamo de una bicicleta seguido de otro préstamo](https://github.com/felipeg86/Easyrun/blob/main/Videos/Pruebas_integrales_3.mp4)
* [Presión de un botón de reporte de daños mientras se realiza el préstamo de otra bicicleta](https://github.com/felipeg86/Easyrun/blob/main/Videos/Pruebas_integrales_4.mp4)
* [Presión de un botón de reporte de daños mientras se realiza la entrega de otra bicicleta](https://github.com/felipeg86/Easyrun/blob/main/Videos/Pruebas_integrales_5.mp4)

### Pruebas de rendimiento
Son pruebas que comprueban la funcionalidad del sistema cuando esta sometido a un flujo de trabajo alto y constante, donde sea necesaria la ejecución de diversas tareas, permitiendo verificar la robustez del sistema ante un funcionamiento continuo. Para ello se planea mantener el sistema activo por algunas horas, con prestamos y entregas de bicicletas constantes para observar lo que sucede con este, para verificar sí es capaz de funcionar de manera continua o si se presenta alguna interrupción, como logra volver a ponerse un funcionamiento.

# Seguridad

En cuanto a lo relacionado con seguridad, el producto debe ser sometido a ciertas pruebas complejas que se enfocan en someter al mismo a situaciones que podrían afectar su funcionamiento o estructura y con esto verificar hasta que punto puede  resistir. A continuación se presentan algunas pruebas comunes en candados y sistemas de seguridad mecánicos que pueden ser aplicadas al seguro de las bicicletas.

### Prueba de funcionamiento continuo. 
El motor que acciona el pasador del seguro mecánico debe ser accionado un gran numero de veces, esto con el objetivo de verificar que el mecanismo sea capaz de soportar un funcionamiento continuo por largos periodos de tiempo de forma repetitiva.

### Prueba de serrado.
Utilizando sierras accionadas de manera mecánica, se trata de cortar el producto durante un periodo de tiempo determinado verificando que este sea capaz de soportar el ataque. En este caso el ataque seria efectuado en la carcaza que contiene el sistema encargado de accionar el seguro mecánico y esta debería ser capaz de resistir y evitar el acceso a su interior. De manera adicional esta prueba se podría llevar a cabo sobre la pieza que se acopla a la bicicleta.  

### Prueba de impactos.
Para esta prueba el producto se ataca con colpes contundentes en diferentes zonas y con diferentes ángulos con ayuda de una herramienta como un martillo, además de esto se le dejan caer encima objetos de diferentes alturas con diferentes pesos.  

### Prueba climática.
Debido a que el producto será dejado en exteriores, el clima y los diferentes cambios de temperatura podían afectar su funcionamiento, por lo cual la prueba consiste en exponer al mecanismo a diferentes temperaturas y condiciones climáticas para verificar su correcto funcionamiento a pesar de las mismas. 

### Prueba de manipulación.
Un experto con herramientas especiales es el encargado de realizar este tipo de pruebas. Consisten en tratar de afectar el sistema de seguridad por medio de métodos mas inteligentes(a diferencia de la fuerza bruta), manipulando el sistema con diferentes herramientas que podrían ser usadas por un atacante.

### Prueba de tracción.
Para determinar la resistencia del mecanismo de seguridad ante las fuerzas de tracción, este se tensa con la ayuda de una maquina que lo lleva hasta su limite(fallo o ruptura). Con esta prueba se pueden tomar datos de cuales son las fuerzas soportadas por el candado.  

# Protección 
En términos de protección del sistema, se plantean algunas prevenciones frente a sucesos que puedan ocurrir en el funcionamiento del dispositivo, a continuación se exponen algunas de estas.

### Protección ante caídas de tensión en la red eléctrica
En el diseño del sistema se incluyó el uso de una batería que puede proveer energía al sistema durante un tiempo prudente para cerrar todas las operaciones de préstamo y entrega que se tengan, dicho sistema es un respaldo de la etapa de alimentación principal, proveniente de la red eléctrica.

### Protección ante radiación electromagnética

Debido a que existen cables que irán desde la placa hasta los parqueaderos de las bicicletas, estos pueden tener problemas por inducción de corrientes que den falsos indicativos al sistema central de algún tipo de instrucción desde los lectores ó los botones de reporte, para ello se planea el uso de cables con blindaje, que evite cualquier tipo de interferencia EM en los cables.