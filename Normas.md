# Normas 

En las normas que debe cumplir nuestro proyecto se pueden encontrar algunas restricciones para el diseño ó que pueden ayudar en la compra de los elementos a utilizar, dentro de estas encontramos:

## Normas sobre protección del sistema: 

A nivel internacional se han construido estándares sobre la protección que deben tener los diversos sistemas cuando estos se sitúan en condiciones ambientales adversas; a grán escala se han popularizado dos estándares de los cuales se hablará a continuación:

Primero se encuentra el estándar IP (Ingress Protection), el cual sitúa el nivel de protección de un sistema contra el ingreso de sólidos y líquidos, ya que estos pueden afectar el funcionamiento del sistema, como se presenta con el ingreso de polvo que puede disminuír la capacidad de refrigeración de los componentes del sistema o el ingreso de agua, que puede dañar componentes y generar corto-circuitos en los sistemas.

![Estándar IP](https://github.com/felipeg86/Easyrun/blob/main/Images/Estandar_IP.jpg)

En la anterior imágen pueden verse los distintos tipos de protección que tiene el estándar IP; es de mencionarse que este estándar se define en su nomeclatura con dos números luego de las letras IP, por ejemplo IP45, en este caso se entiende que el primer número, es decir el 4 corresponde con la protección a ingreso de objetos y el segúndo número (5) corresponde a la protección de ingreso de líquidos, cuyas correspondencias pueden verse en la imágen de descripción de la protección IP. Además para la comprensión de este estándar se tiene que entre mayores sean los números en la nomeclatura, mayor será la protección contra sólidos y líquidos.

Para el caso específico de nuestro proyecto, debido a que el sistema debe encontrarse a la intemperie y es importante reducír la posibilidad de fallos al máximo, se plantéa un estándar IP56 como mínimo.

Por otro lado se encuentra el estándar NEMA, que nos dice en que ubicaciones ambientales se puede ubicar el sistema, es decír el entorno en que puede ubicarse para trabajo normal. 
![NEMA](https://github.com/felipeg86/Easyrun/blob/main/Images/NEMA.jpg)

En la anterior imágen se puede ver la nomeclatura de protección que tiene el estándar NEMA, esta funciona de manera distinta a la IP, donde cada número corresponde a una protección contra un tipo de condiciones ambientales diferentes. Basados en este estándar también se observó que el sistema a diseñar debe tener una protección NEMA 3, 4 o 5 de cualquier tipo, ya que estas permiten el uso en ambientes externos, con protección a la entrada de polvo y de agua.

En base a las anteriores carácteristicas se buscaron algunas carcasas que logran cumplir con los requerimientos del sistema, cómo lo son las que se pueden observar en este [link](https://acdistribucioneselectricas.com/productos/caja-plastica-462x384x180mm-ip56-steck/) que cumplen las especificaciones de protección para una implementación real, sin embargo es de mencionar que para una implementación real, de igual manera los componentes del sistema como lectores RFID, Pantallas TFT, Botones y actuadores deberían cumplir con estándares IP56 cómo mínimo para una mayor protección y seguridad del sistema, como se mencionó en las especificaciones funcionales del proyecto.


##  Normas sobre el reciclaje de componentes electrónicos

La norma ROHS es una directiva que restringe la utilización de sustancias peligrosas para la vida humana en aparatos eléctricos y electrónicos. Esta normativa establece un limite en la utilización de diez sustancias peligrosas encontradas comúnmente en aparatos electrónicos. Los principales objetivos de la ROHS es la de reducir la contaminación y prevenir daños medioambientales, y al mismo tiempo reducir los riesgos en la salud relacionados con la exposición a los mismos. 

A continuación se presentan las sustancias sujetas a las restricciones y sus proporciones máximas de utilización:

Plomo (0,1%)

Mercurio (0,1%)

Cromo hexavalente (0,1%)

Polibromobifenilos (PBB) (0,1%)

Polibromodifeniléteres (PBDE incluidosDecaBDE, OctaBDE, PentaBDE, etc.) (0,1%)

Cadmio (0,01%) (con algunas excepciones, entre ellas los materiales de los contactos eléctricos – excepción 8b)

Ftalato de bis(2-etilexilo) (DEHP) (0,1%)

Ftalato de bencilo y butilo (BBP) (0,1%)

Ftalato de dibutilo (DBP) (0,1%)

Ftalato de diisobutilo (DIBP) (0,1%)


##  Normas de emisión de uso del espacio electomagnético

Los lectores MFRC522 se comunican con las tarjetas en la banda de frecuencia de los _13.56 MHz_, la cual está contemplada en el [Cuadro Nacional de Antribución de Bandas de Frecuencia](https://portalespectro.ane.gov.co:10253/JsonConfigAne/CNABF.pdf) como banda ICM (_pag. 103 - Notas Internacionales_). Por esta razón, no existen restricciones legales para la utilización de estos dispositivos y no se necesita hacer consideraciones adicionales.

Dado que la comunicación inalámbrica con el sistema de información se lleva a cabo utilizando la antena wifi del microcontrolador, y que esta utiliza el estándar 802.11 de IEEE, la banda de frecuencia a la que se emite es de _2.45 GHz_. Esta banda está contemplada como ICM en el [Cuadro Nacional de Antribución de Bandas de Frecuencia](https://portalespectro.ane.gov.co:10253/JsonConfigAne/CNABF.pdf) como banda ICM (_pag. 103 - Notas Internacionales_), por lo cuál tampoco existen restricciones para utilizarla en la comunicación inalámbrica del sistema.


##  Normas para el diseño de PCB
Funciones eléctricas a tener en consideración:
* Resistencias de pull-up o pull-down para pines lógicos en desuso (para reducción de ruido).
* Añadir condensadores de desacople en ubicaciones en las que sea necesario.
* Separación de áreas por voltage, capacitancia, inductancia, entre otros.

Respecto a la última, es una buena práctica separar la tarjeta en áreas de alta, media y baja frecuencia, como se muestra en la siguiente imagen:

<img src="https://user-images.githubusercontent.com/42346349/165010593-6b71edb5-b15d-46cc-8ae8-05ce7c647e70.png" width="400">

* Todos los caminos que llevan señales digitales o análogas deben estar separados entre ellos, incluyendo conductores y planos de tierra.

* Los conductores de señal deben estar emparejados con sus buses respectivos de vuelta, o colocarse encima o debajo de estos. Por ejemplo, el camino de una fuente de 3.3 V debe estar cerca o encima/debajo del camino/plano de tierra de esta fuente. Si se usan diferentes caminos de retorno, deben estar lo más alejado posible uno del otro.

* La parte de alta frecuencia debe estar cerca del conector para minimizar la longitud del conductor. 

* Los condensadores de filtrado se ubican usualmente cerca de la fuente de potencia (pines vcc y gnd). Sin embargo, ningún elemento debe colocarse sobre las rutas de los conectores puestad en los bordes de la placa. 

### PCBs Multicapa
Para su diseño es esencial mantener espesores de montaje extremandamente bajos para evitar aumentos capacitivos no deseados. Si bien no hay pautas obligatorias para construir este tipo de PCBs, si tienen grandes ventajes, como:
* Tienen mayor áre disponible para el montaje de los componentes electrónicos y para el cableado, sin ocupar mucho espacio.
* Cada capa está dedicada a una función específica (mejora el desempeño del circuito).
* El cableado externo se reduce al mínimo.
* Reducción de impedancias parásitas
* Blindaje EMI eficiente gracias al posicionamiento preciso de las capas de alimentación y tierra

### Aspectos importantes de las PCBs multicapa
* A altas frecuencias es conveniente colocar una capa de tierra en correspondencia con cada señal. Para reducir costos, es posible colocar un plano de tierra cada dos capas de señal, como en la siguiente imagen, que muestra la composición estandar de una PCB multicapa (sacado de [proto-electronics.com](https://www.proto-electronics.com/blog/when-and-how-multi-layer-pcbs-shall-be-used)).

<img src="https://user-images.githubusercontent.com/42346349/165224409-723b050d-b696-472b-9937-6fa915d8933a.png" width="400">

* Los pisos de alimentación deben estar lo más cerca posible a los de tierra.
* Si el diseño será multicapa, conviene generar la separación circuital mostrada anteriormente, no por islas sino por capas. Una posible división puede ser la siguiente:

  - copper layer: normal signal;
  - copper layer: power layer;
  - ground layer;
  - copper layer: high speed signal layer;
  - copper layer: high speed signal layer;
  - ground layer;
  - copper layer: power layer;
  - copper layer: normal signal.

La conexión entre los niveles se hace con hollos metalizados (ver figura siguiente). Estas vías pueden ser "through vias" (1), que se extienden a través del grosor total de la placa; "vías ciegas"(4), que se extienden hasta una de las capas de circuito impreso; "vías enterradas", que no están expuestas en las capas superficiales (2); y "microvías". Ver fig 1.5.1.

<img src="https://user-images.githubusercontent.com/42346349/165226239-fb61fe04-dddc-4eec-bf78-8406b6c97ddf.png" width="400">

<img src="https://user-images.githubusercontent.com/42346349/165227331-5830e50d-1b95-41c2-b81b-fd0b2e4feb0c.png" width="400">

El espesor de cada una de las capas es de vital importancia, en especial para circuitos de alta frecuencia. La norma IPC-2222A tiene las relaciones a seguir. 

### **Espesor estándar de PCB’s de 2 capas**

La siguiente tabla muestra el espesor estándar de PCB’s de dos capas, que será usada para este proyecto.

<img src="https://user-images.githubusercontent.com/42346349/166400988-364b0025-5041-41f0-b135-352156fbb903.png" width="600">

Como referencia, para una capa de cobre de 0.035 mm de espesor, una pista que conduzca 500 mA debe tener un ancho de 4.55 mm, según la norma [IPC-2221](https://www.4pcb.com/trace-width-calculator.html) (antes IPC-D-275), considerando una variación de temperatura de 10° al rededor de la temperatura ambiente. Esto no varía con la longitud de la pista, pero sí con la variación de temperatura.