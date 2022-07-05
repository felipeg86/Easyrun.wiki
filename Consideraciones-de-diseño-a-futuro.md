En la construcción y diseño de este prototipo se tuvieron varias iteraciones para obtener el mejor producto posible, sin embargo existen partes del diseño que pueden mejorarse ó que se mejoraron pero no estaban incluidas en el diseño inicial, estas se mencionan a continuación:

## Alimentación

En el diseño de la alimentación se realizaron dos iteraciones que se mencionan a continuación.

* Al realizar la prueba de funcionamiento de todos los perifericos se notó un [fallo](https://drive.google.com/file/d/1PviSgJTByxrXpen7snWMknobeJVsi5uK/view?usp=sharing) en la alimentación de la ESP cuando se enciendía uno de los motores, debido a que estos en el arranque consumen bastante potencia al considerarse como "cortos", esto generaba la existencia de bajos de tensión en el rectificador que alimentaba a toda la placa, lo cual repercutía en bajos de tensión en la alimentación de 5V y 3.3V, esta última alimentaba a la ESP32, por lo cual esta se reseteaba y paraba el programa completamente.
Para esto se generaron tres soluciones, la primera fue, mediante un ciclo realizar un movimiento suave del motor, la segunda fue, utilizar el serie a la alimentación del motor una bobina que no permitiera cambios fuertes en la corriente; utilizando estas dos anteriores, se redujo el número de veces que la ESP se reseteaba, sin embargo, aún esto sucedía de manera esporadica, es por esto que se realizó el cambio del condensador del rectificador de 100uF a 1000uF, para que el tiempo de descarga de este fuera 10 veces más lento de lo que se tenía. Esto último herradico completamente los problemas de alimentación de la ESP32, incluso cuando los dos motores se activan al mismo tiempo.

* Se encontró un problema en el circuito de respaldo con baterías, debido a que se tomó un integrado 555 para generar el circuito de alimentación de respaldo, sin embargo, el fabricante en su datasheet muestra que este integrado funciona con una tensión menor a 5V, lo cual al realizar el circuito práctico se desmintió, haciendo todo el circuito boost de la batería inutilizable. Como solución a esto se propuso en otra etapa de diseño, utilizar un integrado diferente para generar el PWM, ó utilizar dos baterías en serie, para asegurar el funcionamiento del integrado 555.

## Interfaces SPI

Los lectores RFID y la pantalla LCD utilizan el mismo puerto SPI para comunicarse con la ESP32, sin embargo, existe un problema con esto, debido a que dos de los lectores deben estar lejos de la caja de control, la velocidad de transmisión de datos de SPI debe bajarse para que no se pierda información, esto afecta directamente al otro lector y a la pantalla que se refrescan a una tasa menor.

Como solución a lo anterior se propone, realizar una conversión a corriente en los datos que envían los lectores que se encuentran en los parqueaderos, para que la longitud del cable no los afecte y posteriormente realizar un cambio de corriente a tensión en la placa, para que a la ESP32 llegue un nivel de tensión digital fiable y la velocidad de transmisión SPI pueda mantenerse.
Otra solución podría ser utilizar dos puertos SPI diferentes para los perifericos que están dentro de la caja de control y para los perifericos de los lectores, lo cual generaría independencia de la pantalla y el lector RFID del carnet, de los lectores de los parqueaderos, por lo cual se podrían manejar diferentes velocidades para cada uno de los puertos SPI.

## Implementación Final

El objetivo a futuro es obtener un prototipo completamente funcional. Aunque en este proyecto se presenta una maqueta para dar a conocer el funcionamiento general del sistema en la siguiente animación se presenta una visión aproximada de la estructura y comportamiento final del producto. 

[Animacion del funcionamiento del sistema. ](https://drive.google.com/file/d/1jPKbfaWWnXuR3X5rsXcouq9qshCia_17/view?usp=sharing)