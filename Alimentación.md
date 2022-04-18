Aclaradas las descripciones funcionales del proyecto, es necesario construir una etapa de potencia para la alimentación de los subsistemas del proyecto, ya que se cuenta con servomotores para el aseguramiento de las bicicletas, lectores RFID y la pantalla como componentes indispensables en los requerimientos funcionales planteados y no son capaces de operar con la salida de alimentación del microcontrolador. 

Consideramos pertinente, por las condiciones dentro de las cuales se desarrolla el proyecto, que el sistema sea capaz de conectarse a la red eléctrica de la universidad. Además que, es necesaria la alimentación de algunos componentes con una tensión de referencia de 5V o 3.3V. Aclarada estas condiciones se presentan algunos pasos importantes para tener en cuenta a la hora del diseño de la red de alimentación; conversión AC-AC, rectificación y conversión DC-DC, componentes que se diseñaran para cumplir los requerimientos de potencia.

## Conversión AC-AC
Partiendo de la alimentación de la red eléctrica Colombiana (120/110 V<sub>rms</sub> ~ 60Hz) es necesaria la implementación de un conversor AC-AC con el fin de reducir el nivel pico de la tensión para el acople con la siguientes etapas propuestas. De esta manera, y buscando referencias comerciales se inclina como conversor AC-AC un transformador de 120 V<sub>rms</sub> a 15 V<sub>rms</sub> 1 A con Tap Central (15-0-15) distribuido por Ferretrónica con las siguientes especificaciones técnicas y físicas: 
> * Entrada de Voltaje: 120 VAC
> * Salidas con Tap Central: -15 VAC / 15 VAC
> * Salida de Voltaje sin tomar el Tap central: 30 VAC
> * Salida de Corriente: 1A
> * Material base: Aluminio reforzado
> * Cuenta con 2 orificios para atornillar a superficie
> * Numero de Cables: 5
> * Medidas Aproximadas:
> > Largo: 75 mm </p>
> > Alto: 40 mm </p>
> > Ancho: 40 mm 
> * Peso Aproximado: 350 gr

## Rectificación

Como el objetivo es una tensión DC de 5 V y 3.3 V es necesario primero rectificar la señal AC de salida del transformador, por esta razón es necesaria la implementación previa de una etapa de rectificación. Para este objetivo, se inclina por una arquitectura de rectificación de onda completa con tap central con carga RC para lograr un rizado bajo en la tensión de salida, ya que con las otras cargas no se lograr de manera correcta o sencilla. Sin embargo, es necesario considerar los efectos de la corriente de inrush peak causada por la implementación de un condensador en la arquitectura. 

Partiendo de la arquitectura de un rectificador de onda completa con tap central es necesaria la implementación de 2 diodos, en este caso, nos inclinamos por la compra de diodos de propósito general 1N4004, ya que soporta la tensión inversa y corriente directa al que será expuesto (~15 V<sub>rms</sub> ~ 2 A).

<br>$\omega$</br>

## Conversión DC-DC

Como partimos de una tensión aproximada de 18 V es necesaria la reducción de este nivel para lograr 5 V y 3.3 V, por este motivo se plantea el diseño e implementación de dos conversores DC-DC con una arquitectura tipo Buck como se observa en al figura 

![Figura 1. Diagrama Buck](https://github.com/felipeg86/Easyrun/blob/main/Images/Buck%20Diagram.png)

### Buck 1 (5 V - 700 mA)

 
### Buck 2 (3.3 V - )
