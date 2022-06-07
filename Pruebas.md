En esta sección se explica detallada las pruebas que se ejecutaran para medir el desempeño de nuestro dispositivo. Se contemplan pruebas de todos los subsistemas que conforma el producto; etapa de alimentación, comunicación, periféricos, software, seguridad y protección. 

# Etapa de alimentación

# Comunicación 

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

# Pruebas

## Pruebas al Software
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
* Presión de un botón de reporte de daños mientras se realiza la entrega de otra bicicleta


# Seguridad

# Protección 

# Software
