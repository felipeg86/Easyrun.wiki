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

En el caso de este proyecto se debe verificar que la soldadura utilizada cumpla con el estándar ROHS en cuando a su contenido de plomo. La pantalla a utilizar se debe ajustar a la norma que limita la utilización de mercurio. La selección de la batería se debe realizar bajo la directiva que permite solo un bajo porcentaje de cadmio en el dispositivo.  


##  Normas de emisión de uso del espacio electomagnético

Los lectores MFRC522 se comunican con las tarjetas en la banda de frecuencia de los _13.56 MHz_, la cual está contemplada en el [Cuadro Nacional de Antribución de Bandas de Frecuencia](https://portalespectro.ane.gov.co:10253/JsonConfigAne/CNABF.pdf) como banda ICM (_pag. 103 - Notas Internacionales_). Por esta razón, no existen restricciones legales para la utilización de estos dispositivos y no se necesita hacer consideraciones adicionales.

Dado que la comunicación inalámbrica con el sistema de información se lleva a cabo utilizando la antena wifi del microcontrolador, y que esta utiliza el estándar 802.11 de IEEE, la banda de frecuencia a la que se emite es de _2.45 GHz_. Esta banda está contemplada como ICM en el [Cuadro Nacional de Antribución de Bandas de Frecuencia](https://portalespectro.ane.gov.co:10253/JsonConfigAne/CNABF.pdf) como banda ICM (_pag. 103 - Notas Internacionales_), por lo cuál tampoco existen restricciones para utilizarla en la comunicación inalámbrica del sistema.


##  Normas para el diseño de PCB