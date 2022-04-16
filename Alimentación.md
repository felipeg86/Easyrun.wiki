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
> > Alto: 40 mm
> > Ancho: 40 mm
> * Peso Aproximado: 350 gr

## Rectificación



## Conversión DC-DC

