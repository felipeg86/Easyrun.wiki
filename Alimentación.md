# Requerimientos
Aclaradas las descripciones funcionales del proyecto, es necesario construir una etapa de potencia para la alimentación de los subsistemas del mismo, ya que se cuenta con servomotores para el aseguramiento de las bicicletas, lectores RFID y la pantalla como componentes indispensables en los requerimientos funcionales planteados y no son capaces de operar con la salida de alimentación del microcontrolador. 

Consideramos pertinente, por las condiciones dentro de las cuales se desarrolla el proyecto, que el sistema sea capaz de conectarse a la red eléctrica monofásica de la universidad y proveer tensiones de _3.3 V_ y _5 V_ con las siguientes características:

* _5 V_ con capacidad hasta _1.4 A_
* _3.3 V_ con capacidad hasta _617 mA_
* Potencia total de hasta _9 W_
* Factor de potencia mínimo de _0.8_
* Eficiencia entrada salida mínima de _0.7_

Aclarada estas condiciones se presentan algunos pasos importantes para tener en cuenta a la hora del diseño de la red de alimentación; conversión AC-AC, rectificación y conversión DC-DC, componentes que se diseñaran para cumplir los requerimientos de potencia.

**[Ir al diseño final](https://github.com/felipeg86/Easyrun/wiki/Alimentaci%C3%B3n#dise%C3%B1o-final)**

# Diseño Inicial
## Conversión AC-AC
Partiendo de la alimentación de la red eléctrica Colombiana (120/110 V<sub>rms</sub> ~ 60Hz) es necesaria la implementación de un conversor AC-AC con el fin de reducir el nivel pico de la tensión para el acople con la siguientes etapas propuestas. De esta manera, y buscando referencias comerciales se inclina como conversor AC-AC un transformador de 120 V<sub>rms</sub> a 15 V<sub>rms</sub> 1 A con Tap Central (12-0-12) distribuido por Ferretrónica con las siguientes especificaciones técnicas y físicas: 
> * Entrada de Voltaje: 120 VAC
> * Salidas con Tap Central: -12 VAC / 12 VAC
> * Salida de Voltaje sin tomar el Tap central: 24 VAC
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

Como el objetivo es una tensión DC de 5 V y 3.3 V es necesario primero rectificar la señal AC de salida del transformador, por esta razón es necesaria la implementación previa de una etapa de rectificación. Para este objetivo, se inclina por una arquitectura de rectificación de onda completa con tap central con carga RC para lograr un rizado bajo en la tensión de salida, ya que con las otras cargas no se lograr de manera correcta o sencilla. Sin embargo, es necesario considerar los efectos de la corriente de inrush peak causada por la implementación de un condensador en la arquitectura al encenderse el circuito, y que pueden causar deterioro permanente en los componentes del sistema, especialmente en el transformador, los diodos y el mismo condensador.

Distintas alternativas se han planteado para la reducción de esta corriente pico al inicio del sistema como la implementación de cargas resistivas para la limitación de la corriente. Sin embargo, se destacan entre estas el uso de termistores de coeficiente de temperatura negativo (NTC) ya que su resistencia varia con la temperatura, reduciendo su valor al aumentarla. De esta manera, al encender el sistema, se empieza con una resistencia alta que limita la corriente de inrush peak y luego disminuye para lograr el comportamiento deseado para los rectificadores con carga RC. Dentro de este tipo de arquitecturas, es posible la implementación de los limitadores de corriente NTC en la siguientes posiciones: 

>![Figura 2. Ubicaciones posibles para la implementación de limitares de corriente inrush en un rectificador de onda completa con carga RC](https://github.com/felipeg86/Easyrun/blob/main/Images/NTC%20positions.png)<br>
>Ubicaciones posibles para la implementación de limitares de corriente inrush en un rectificador de onda completa con carga RC. 

Para escoger el termistor correcto, la literatura recomienda revisar el comportamiento del dispositivo en función de la temperatura y la corriente, teniendo en cuenta la resistencia R<sub>25</sub> que es el valor nominal a temperatura ambiente y la corriente máxima soportada I<sub>max</sub> ya que describen el comportamiento de manera general en el rango de funcionamiento. 

Partiendo de las simulaciones construidas, se determina que a temperatura ambiente (25°C) se inicia el funcionamiento del sistema. Además se toma el caso extremo en el que se consume más potencia, es decir, cuando un servo es accionado, dos lectores RFID y la pantalla son encendidos. De esta manera se determina que para limitar la corriente AC en el transformador a 1 A<sub>rms</sub> es necesaria una resistencia de más de 5 Ohms en el momento de encendido. Por está razón, se plantea la implementación de la referencia que tiene una tolerancia máxima de 4.4 A y una resistencia R<sub>25</sub> de 7 Ohms. 

Limitada la corriente de inrush, se pueden centrar los esfuerzos en la construcción de los conversores DC-DC. Su construcción dependen directamente de la tensión promedio de la salida del rectificador por lo que determina un parámetro importe de cálculo. Partiendo de las aproximaciones hechas en el libro _Power electronics devices, circuits and applications_, la tensión promedio de salida se calcula como: 

V<sub>o(avg)</sub> = V<sub>m</sub>/2 * (2 - 1/(R<sub>L</sub>2fC<sub>e</sub>))

Sin embargo, no es posible determinar directamente la resistencia de carga por lo que está representada como los dos conversores DC-DC, por lo que es necesaria  ejecutar la simulación para determinar la tensión promedio sobre un condensador de referencia escogido y del comportamiento obtenido se obtiene la resistencia equivalente de los dos circuitos. Con estas consideraciones se determina que para el caso planteado de máximo consumo de potencia R<sub>L</sub> = 40 Ohms. De esta manera, y tomando una capacitancia lo suficientemente alta para lograr un rizado bajo en la tensión (2000 uF) se determina que la tensión promedio de salida del rectificador es de 17V, valor que será fundamental para la síntesis del Buck.

Cabe aclarar que de la arquitectura de un rectificador de onda completa con tap central es necesaria la implementación de 2 diodos, en este caso, nos inclinamos por la compra de diodos de propósito general 1N4004, ya que soporta la tensión inversa y corriente directa al que será expuesto (~15 V<sub>rms</sub> ~ 2 A).


## Conversión DC-DC

Como partimos de una tensión aproximada de 18 V es necesaria la reducción de este nivel para lograr 5 V y 3.3 V, por este motivo se plantea el diseño e implementación de dos conversores DC-DC con una arquitectura tipo Buck como se observa en la siguiente figura

>![Diagrama Buck](https://github.com/felipeg86/Easyrun/blob/main/Images/Buck%20Diagram.png)<br>
>Esquema para la implementación de un conversor DC-DC tipo Buck

Cuyos valores representativos se describen como: 

D = Vo/Vs

## Simulación 

![Figura Simulación](https://github.com/felipeg86/Easyrun/blob/main/Images/Simulation%20Power%20Suply.png)


![Buck I 5V](https://github.com/felipeg86/Easyrun/blob/main/Images/Vo-Io%20Buck%20I%205v.png)

![Buck I 5V](https://github.com/felipeg86/Easyrun/blob/main/Images/Vo-Io%20Buck%20II%203v%20.png)

## Links 

[NTC 7 Ohms](https://media.digikey.com/pdf/Data%20Sheets/Epcos%20PDFs/B57234S0xxxM000.pdf)
[Digikey](https://www.digikey.com/en/products/detail/epcos-tdk-electronics/B57234S0709M000/3500305)


## Alimentación continua

Para garantizar el funcionamiento del sistema aún cuando se pierda la energía de la red eléctrica se contempla la inclusión de dos baterías de litio de 8800mAh a 3.7 V, las cuales al estar completamente cargadas almacenan energía suficiente para mantener en funcionamiento una estación con dos espacios de parqueo por alrededor de 4,6 horas (Asumiendo una eficiencia de potencia del 80% y una operación ininterrumpida de todos los periféricos). Si la falla eléctrica llegase a generar pérdida de conectividad con el sistema de información, la estación aceptará únicamente entregas de bicicletas y almacenará localmente la información de estas transacciones para enviarlas enviarlas una vez se recupere la conexión.

# Primer rediseño del sistema

Con el fin de eliminar la necesidad de un circuito de protección contra corriente de irrupción generada por el uso de un condensador de valor elevado, así como mejorar el factor de potencia, se plantea la admisión de un rizado mucho mayor con una capacitancia menor a la salida del rectificador. Para que en presencia de este gran rizado sea posible proporcionar la tensión de salida deseada para los componentes, se hace necesario el diseño de un controlador para los convertidores DC-DC. Dado que se quiere mantener la menor complejidad posible y garantizar una operación adecuada del sistema de alimentación independientemente de los demás sistemas, se decide hacer este controlador de manera analógica siguiendo un esquema como el de la figura siguiente.

![Esquema de control planteado](https://github.com/felipeg86/Easyrun/blob/main/Images/Controlador.png)

## Generador de señal triangular
 
Inicialmente se llevó a cabo el diseño del generador de señal triangular que servirá para generar el PWM de control. Para esto se hizo una comparación entre una ponderación de las señales de los dos extremos del transformador referidas a la tierra del circuito, de modo que se generara una señal cuadrada simétrica con la misma frecuencia de la red eléctrica. Posteriormente, se utilizó un integrador para transformar esta señal en la triangular deseada. Las resistencias de ponderación se calcularon de modo que el valor absoluto de las señales a comparar no superaran el 50% de la tensión de alimentación del amplificador operacional. Por otra parte, las resistencias y capacitor del integrador se calcularon buscando que la señal triangular de salida tuviera una amplitud de igual al máximo de la señal cuadrada, de modo que no se saturara el amplificador. Con el circuito planteado, esta amplitud máxima resultó de aproximadamente _7.5 V_, aunque es susceptible a cambiar según la tensión de dropout del amplificador operacional que se utilice:

![Generador de señal triangular para una amplitud de 7.5 V](https://github.com/felipeg86/Easyrun/blob/main/Images/Triang__.png)
![Señal de salida del generador de señal triangular](https://github.com/felipeg86/Easyrun/blob/main/Images/senialTriang.png)

![f4](http://chart.apis.google.com/chart?cht=tx&chl=R_{inTriang}\cdot{}C_{fbTriang}=\frac{V_{max}}{2\cdot120\cdot{}V_{sat}})

Donde _R_inTriang_ es la resistencia de entrada al integrador, y _C_fbTriang_ es el condensador de realimentación, _V_max_ es la amplitud deseada para la señal triangular, y _V_sat_ es la tensión máxima de la señal cuadrada del comparador. _R_fbTriang_ se dejó lo suficientemente grande para que el tiempo de asentamiento resulte 5 veces mayor que medio periodo de la señal cuadrada de modo que el slewrate sea aproximadamente constante.

## Rediseño del Rectificador

A partir del consumo de potencia planteado inicialmente y, considerando un rizado de gran tamaño, se contempla la salida mínima admisible del rectificador como _5 V_. Adicionalmente, quiere resumirse la resistencia de carga del circuito como _(Vodc_rms^2)/P_ para que represente adecuadamente el consumo de potencia en un ciclo y permita simplificar las simulaciones y diseños. Con esto en consideración, con un _Vodc_rms_ mínimo de _10 V_ puede modelarse el rectificador con una resistencia de carga de _11.066 Ohm_, pudiendo conseguir el rizado deseado con un condensador comercial de _330 uF_. Con este diseño, la corriente de irrupción en el secundario no supera los _4 A_ y en el primario no alcanza los _500 mA_, por lo cual se considera innecesario darle tratamiento alguno.

Por otra parte, se opta por utilizar diodos schottky 1N5822, ya que tienen una menor caída de tensión de encendido y soporta hasta _3 A_ en dc.

## Convertidores DC-DC

Siguiendo la misma topología descrita previamente, se vuelven a calcular los parámetros de diseño de los convertidores DC-DC teniendo en cuenta el control que se hará y la carga equivalente para cada uno.

### Buck 5V ~1.4 A

Considerando que la tensión promedio del rectificador es de _10.94 V_ y se quiere una tensión DC de _5 V_ puede calcularse el ciclo útil para la linealización como:

![f4](http://chart.apis.google.com/chart?cht=tx&chl=D_{5v}=\frac{5}{10.94}\cdot\frac{R_{L5}-(-R_{s})}{R_{L5}})

donde _R_L5_ es la resistencia equivalente de carga del convertidor de _5 V_ y _R_s_ es la resistencia equivalente en serie del inductor utilizado, la cual se asume como _56 mOhm_. Así, _D_5v = 0.464205_.

Por otra parte, se utiliza la ecuación para la inductancia mínima para corriente de modo continua descrita por _Hart_ considerando una frecuencia de PWM de _90 kHz_.

![f4](http://chart.apis.google.com/chart?cht=tx&chl=L_{min5v}=\frac{R_{L5}(1-D_{5v})}{2\cdot{90000}})

Encontrando que _L_min = 10.6308 uH_ para conseguir una corriente en modo continuo. Sin embargo, dado que el ciclo útil es susceptible a variar debido a la ley de control que se implemente, se toma como inductancia mínima el valor necesario para tener corriente continua con un ciclo útil que tiende a 0, la cual resulta ser de _19.84 uH_. De manera preliminar se adopta el valor comercial de _100 uH_ debido a que puede conseguirse en el mercado local a la frecuencia y resistencia en serie deseadas.

Finalmente, se utiliza la ecuación para el rizado máximo de tensión de salida permitido para hallar el valor de capacitancia mínimo. Considerando que la incertidumbre de la tensión de referencia suele ser de alrededor del _5%_ y la variación máxima que puede permitirse es del _9%_, se fija el rizado de tensión como el _4%_ del valor de tensión nominal de salida. De esta manera:

![f4](http://chart.apis.google.com/chart?cht=tx&chl=C_{min}=\frac{V_o(1-D)}{8\cdot{}f_{PWM}^2\cdot{}L\cdot{}\Delta\cdot{}v_{C}})

Así, _C_min = 2.067 uF_. Sin embargo, considerando las variaciones en el ciclo útil se necesitaría que C fuera mayor o igual que _3.8580 uF_. Por lo tanto, se selecciona el valor comercial más cercano de _4.7 uF_.

### Buck 3.3V ~561 mA

Se encontró el ciclo útil para el convertidor de _3.3V_ de manera similar a la del convertidor anterior, considerando igualmente una resistencia en serie del inductor de _56 mOhm_, resultando de _0.304804_. Se calculó también el valor de inductancia mínima como _29.7084 uH_ y de nuevo se redondea al valor comercial de _100 uH_. De manera similar, el rizado máximo permitido se estima igualmente como _3.8580 uF_, aproximándose al valor comercial de _4.7 uF_.

# Diseño Final

Partiendo de varias ideas de diseño enunciadas previamente, se plantea el sistema de alimentación de la figura siguiente. Como puede apreciarse allí, no sólo se contempla la alimentación permanente a partir de la red eléctrica, sino que se incluye una batería capaz de mantener en operación al sistema durante varios minutos en caso de cortes.

![Diagrama general del sistema de alimentación](https://github.com/felipeg86/Easyrun/blob/main/Images/Diagrama%20Alimentacion.png)
 
A continuación se detalla cada uno de los subsistemas del diagrama, su topología, diseño, elementos y consideraciones.

## Transformador

Considerando que el consumo máximo de potencia en la carga es de _9 W_ y la eficiencia mínima admisible es de _0.7_, el factor de sobredimensionamiento del transformador es de _1.429_ y su potencia máxima de _12.9 W_. A partir de los transformadores comerciales disponibles y sus precios se concluye que un transformador de _12 V_ con tap central con límite de un amperio en la corriente del secundario es suficiente para la aplicación, pues soporta una potencia aparente de hasta _24 W_. Si bien es necesario sobredimensionar en tal medida el transformador, se encontró que no hace diferencia en el precio y resulta más fácil de conseguir comercialmente por lo cual se conserva.

## Rectificador

Para el diseño del rectificador se parte de las salidas del transformador mencionado previamente, considerando que la tensión de la red fluctúa bajando hasta _110 Vrms_ ya que este sería el peor de los casos para el diseño del rectificador y se encuentra más allá de la variación del 5% permitida. Con el fin de conseguir un buen factor de potencia, bajo rizado y evitar la aparición de corrientes de irrupción, se opta por una topología de rectificador RLC con tap central y diodo volante como la que puede verse en la figura siguiente.

![Rectificador Final](https://github.com/felipeg86/Easyrun/blob/main/Images/Rectificador_Final.png)

La resistencia _R_min_11.6V_ se seleccionó como la resistencia equivalente que consumiría una potencia igual a la máxima que pueda consumir el sistema a una tensión de alimentación de _11.6V_. El cálculo de esta resistencia y otros parámetros del sistema de alimentación se encuentra en el siguiente enlace: https://www.desmos.com/calculator/vcxvbfgsll

Adicionalmente, la simulación se encuentra en [LTSpice Simulations](https://github.com/felipeg86/Easyrun/tree/main/Circuit%20Design/LTspice%20Simulations)

## Selector de fuente

Dado que solamente se quiere obtener alimentación de la batería cuando se pierda la energía de la red eléctrica, se utilizaron como selectores de red dos diodos conectados entre sí por el cátodo, con la entrada de las señales por cada uno de sus cátodos. De este modo, se permite el paso de la corriente solamente desde la fuente con mayor tensión, que sería la red eléctrica hasta el momento en que exista una falla.

## Convertidores reductores

Los convertidores Buck conservaron la arquitectura y valores de inductancia y capacitancia enunciados previamente. Sin embargo, se decidió que para llevar a cabo su control se utilizarían los integrados LM2596s de salida fija a _5 V_ y _3.3 V_, ya que reducen significativamente la complejidad del diseño permitiendo aún controlar los rizados de tensión y corriente. La validación se encuentra en [LTSpice Simulations](https://github.com/felipeg86/Easyrun/tree/main/Circuit%20Design/LTspice%20Simulations)

## Cargador de la batería

Como se enunció previamente, se utiliza una batería con valor nominal de _3.7 V_ y capacidad de _8800 mAh_. Para cargarla se utilizó el TP4056 con corriente de _1.6 mA_ siguiendo el circuito siguiente propuesto por el fabricante.

![Circuito de carga de la batería](https://github.com/felipeg86/Easyrun/blob/main/Images/Carga.png) 

## Convertidor elevador

Para el convertidor elevador se utilizó un boost converter tradicional, con los mismos inductores y capacitores de los convertidores reductores, ya que se buscaba el mismo rizado de tensión y la misma condición del rizado de corriente. Para generar su señal de control, se utilizó un un TLC555 en configuración astable con un PWM fijo de _0.26_, de modo que transformara una tensión de _3.7 V_ hasta _5 V_. El diagrama utilizado junto con la carga equivalente se presentan en la figura siguiente:

![Convertidor Boost](https://github.com/felipeg86/Easyrun/blob/main/Images/Boost.png)

Para este convertidor es fundamental que el 555 pueda funcionar con alimentaciones entre _3.7 V_ y _4.2 V_ por lo cual debe seleccionarse el fabricante y el modelo cuidadosamente.


El esquemático final del sistema de alimentación puede encontrarse en el [Diseño de la placa](https://github.com/felipeg86/Easyrun/tree/main/Circuit%20Design/Final%20Schematic)