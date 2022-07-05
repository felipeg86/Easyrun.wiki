### # Contexto

La Universidad Nacional de Colombia sede Bogotá cuenta con  una superficie de 1'213.500 metros cuadrados (121,4 ha) y aproximadamente 308.541 m² de área construida; cuenta con zonas peatonales, áreas verdes y espacios abiertos, por lo que la movilidad dentro de la sede se convierte un tema de interés para los estudiantes. Como solución a esto se inició el programa Bicirrun, que se implementó por primera vez en el año 2006 y se prolongó hasta 2009 con una acogida positiva por parte de la comunidad universitaria. En 2014 Bicirrun retoma sus actividades con el uso gratuito de 110 bicicletas fabricadas nuevamente del proyecto anterior, resultado del convenio realizado entre la Universidad Nacional y el Instituto Distrital de Recreación y Deporte. Este programa es liderado por la Vicerrectoría de la sede Bogotá en conjunto con la Dirección Financiera y Administrativa, la Dirección de Ordenamiento y Desarrollo Físico, la Dirección de Bienestar, la Dirección de Personal y la Dirección Nacional de Estrategia Digital - DNED.

## Problemática

A pesar de sus beneficios, se han encontrado distintas problemáticas en el servicio: tiempos largos de préstamo y entrega; falta de conocimiento acerca del estado de funcionamiento de las bicicletas del sistema; baja cobertura espacial y temporal del sistema; e información insuficiente acerca de la disponibilidad en las estaciones de préstamo.

Dado que para realizar un viaje en el sistema es necesario dictar el número de documento del estudiante, hacer fila mientras es anotado, decir el número de bicicleta que se pide prestada, y repetir este proceso en la entrega; el sistema es susceptible a errores humanos que generan demoras y reportes equivocados acerca del estado de las bicicletas. Adicionalmente, por necesitar personal en cada estación para el préstamo, existen limitados puntos alrededor del campus y no tienen operación continua a lo largo del día, lo cual impide que se satisfagan las necesidades de transporte de los miembros de la institución.

Las fallas en información se dan debido a que los datos recolectados en cada estación no son procesados y analizados para mejorar el servicio del sistema y prepararse para los horarios de mayor demanda.

## Posibles soluciones

Por este motivo, se plantean tres posibles soluciones para afrontar estos errores que se cometen hoy en día en el sistema: 

> * Ejecutar campañas con la comunidad universitaria con la finalidad de disminuir el número de bicicletas averiadas, optimizar el servicio de préstamo y entrega, incluso en el proceso de redistribución de las bicicletas en las estaciones para disminuir los daños en el transporte. <br>
> * Integrar otros mecanismos para la identificación de estudiantes en un menor tiempo. <br>
> * Mejorar la comunicación entre estaciones, así como recopilar datos para analizar los servicios solicitados de préstamo con el fin de definir ubicaciones y horarios más convenientes para los beneficiarios. <br>
> * Automatizar el servicio de préstamo y entrega, desde la identificación hasta el bloqueo y la trazabilidad, permitiendo ampliar la cobertura del sistema sin requerir personal adicional. <br>

# Easyrun :bike:

Sistema de automatización de préstamo de bicicletas dentro del campus de la Universidad Nacional de Colombia, incorporando la conexión entre estaciones y facilitando el proceso que a la fecha se implementa. El sistema tiene como objetivo principal reducir los tiempos en el uso del servicio, especialmente en los puntos de préstamo y entrega, además de permitir un control sobre la trazabilidad de cada bicicleta.

Integrantes: 

* Ana Milena Espinosa Jiménez
* Laura Valentina Moreno Castro
* Johan Stevens Higuera Espinel
* Omar Andrés Cely Villate
* Juan Felipe González Pardo
* Kishvari Osorio Delgado
* Johan Sebastian Molina Martinez

## Requerimientos Funcionales ##

El sistema debe ser capaz como mínimo de satisfacer los siguientes requisitos:

* Llevar registro de las bicicletas activas en el sistema, así como su disponibilidad y condición general.
* Presentar una interfaz de usuario para la selección, entrega y reporte del estado de la bicicleta.
* Reconocer a través de RFID el carnet estudiantil como único requisito para utilizar el servicio. 
* Asegurar y liberar automáticamente las bicicletas que se solicitan y entregan en el sistema. 
* Comunicar bidireccionalmente el estado de las bicicletas y los usuarios con la base de datos.
* Utilizar la información de la base de datos para coordinar los préstamos entre estaciones.
* Notificar a los operarios cuando se llene o vacíe el cupo de las estaciones de modo que puedan redistribuir las bicicletas.

## Requerimientos no Funcionales ##

* Permitir el uso de perfiles diferenciados para usuarios y administradores.
* Tener un apropiado manejo de la información y datos personales de los usuarios.
* Utilizar únicamente bandas ISM del espectro.
* Alimentarse de la red eléctrica de la universidad.
* Presentar una eficiencia de potencia (Entrada salida) superior al 80%.
* Tener un factor de potencia superior a 0.9 en concordancia con la regulación colombiana.

## Descripción general y viaje del cliente ##

Con el fin de determinar un camino viable para el proyecto, se plantea un diagrama de bloques general con el fin de aclarara las variables y periféricos que intervienen en la solución. Dentro de este diagrama, se busca aclara que partes componen el sistema de manera poco específica y con esto fijar los componentes que se deben tener en cuenta en el diseño del sistema embebido.

![Imagen](https://github.com/felipeg86/Easyrun/blob/7021e59d89bb2bfd1115d05f9bedde976ee1c1a8/Images/Diagrama%20General.jpg)

También resulta pertinente la construcción de un viaje de usuario para definir primordialmente las funcionalidades y posibles soluciones que se pueden plantear al problema. La siguiente figura representa de manera superficial los pasos que un estudiante debe realizar al utilizar el servicio. Clasificando cada proceso dentro de la estación que se hace.

![Imagen](https://github.com/felipeg86/Easyrun/blob/main/Images/Embebidos%20-%20Frame%201.jpg) 

A partir de los anteriores diagramas se comenzó la realización de un diagrama de bloques que expresara toda la funcionalidad del proyecto, las conexiones entre los diversos módulos propuestos anteriormente y las conexiones de este sistema con el sistema de información, para ello inicialmente se tomó la propuesta de tener puestos de préstamo de bicicleta modulares, es decír, que cada estacionamiento de bicicleta tuviera su propio sistema embebido, sin embargo esto se vio ineficiente por los costos que generaría tener para cada bicicleta un lector para el carnét propio y la potencia que gastarían todos estos lectores encendidos todo el tiempo.

Así pues se resolvió utilizar sólo un lector para el carnet en cada puesto de 2 a 10 bicicletas, sin embargo esta solución creó otro problema, ya que no se podría hacer entrega y préstamo de bicicletas al mismo tiempo, lo cual generaría ineficiencias. La solución a esto vino de parte del software, ya que inicialmente se pensaba en un paradigma de programación secuencial, pero posteriormente se resolvió utilizar programación orientada a objetos, para que de este modo al iniciar un proceso de préstamo se creara un hilo para tal fin y el sistema pudiera esperar nuevos requerimientos de entrega de bicicletas mientras se realizaba el préstamo; del mismo modo también el sistema se creo para generar hilos cuando se tenga una entrega de bicicleta.

A partir de lo anterior no se volvieron a realizar modificaciones a la idea inicial de funcionamiento que se tuvo por un tiempo considerable, sin embargo para algunas funcionalidades se debió cambiar el hardware que se había pensado, este es el caso del censado de presencia o nó de bicicleta en el puesto, ya que esto se había pensado utilizando sensores capacitivos que detectaran la presencia de la bicicleta, sin embargo al hacer esto se perdía la trazabilidad de que bicicleta estaba en que puesto, en que momento; debido a lo anterior se cambió la idea y se planteó el uso de lectores RFID en cada puesto de bicicletas junto con tags ó tarjetas RFID pegadas a cada bicicletas para que de este modo se pudiera identificar de manera sencilla y fiable cuando estuvieran ubicadas en los parqueaderos.

Mas adelante se considero que el utilizar el carnet tanto para el proceso de préstamo como para el proceso de devolución podría llegar a ser algo ineficiente, por lo cual se decidió que seria requerido solo para el proceso de préstamo y al momento de la devolución el estudiante solo tendría que ubicar la bicicleta en algún punto de parqueo vacío y si lo desea oprimir un botón rojo(uno ubicado en cada puesto de parqueo) para reportar algún tipo de daño. Posterior a esto el lector RFID detectara la bicicleta y el sistema cerrara el candado automáticamente. Para poder efectuar este cambio el diagrama de funcionamiento tuvo algunos cambios, pues ahora es necesario hacer lecturas repetidas en todos los lectores (tanto de carnets como de bicicletas) y así poder identificar si alguna bicicleta ha sido entregada, además de agregar un botón por cada bicicleta que pueda alijar el parqueadero.

Otro cambio importante tiene que ver con el tiempo que se le da al estudiante para retirar la bicicleta después de que se le fue asignada y el uso de hilos para este propósito. Se opto por utilizar interrupciones para llevar a cabo este tipo de acciones, ejecutándolas un tiempo especifico después de asignar la bicicleta y verificar que fue o no retirada del puesto de parqueo.

Las anteriores fueron las iteraciones que afectaron en gran medida al diseño del proyecto, su particionamiento y funcionamiento, asi que ahora veamos cómo funciona este finalmente, teniendo en cuenta que se presentarán más iteraciones en cada uno de los subsistemas ó módulos que tiene este sistema.

## Diagrama de Bloques ##

El siguiente diagrama de bloques describe el funcionamiento de Easyrun hasta el punto donde se había planteado utilizar la lectura del carnet tanto para el proceso de préstamo como para el proceso de devolución, definiendo las relaciones y organización de todo el proceso interno, sus entradas y sus salidas.

![Imagen](https://github.com/felipeg86/Easyrun/blob/ca067636eb22f11a325dc4f5554fbd1dd7c24521/Images/Diagrama%20de%20bloques_1.jpg) 
![Imagen](https://github.com/felipeg86/Easyrun/blob/ca067636eb22f11a325dc4f5554fbd1dd7c24521/Images/Diagrama%20de%20bloques_2.jpg) 

El anterior diagrama cuenta con algunas interacciones con el sistema de información, estas se observan en el anterior diagrama y pueden ser de 3 tipos:

![interact](https://github.com/felipeg86/Easyrun/blob/main/Images/Interacciones_SI.jpg)

Posterior al cambio en la lógica de funcionamiento, al decidir utilizar la lectura del carnet únicamente al momento del prestamos y al uso de interrupciones, se planteo el siguiente diagrama de bloques que cambia algunas cosas con respecto al primero.

![Imagen](https://github.com/felipeg86/Easyrun/blob/main/Images/Diagrama%20de%20bloques_3.jpg) 


Asimismo, se se actualizaron las interacciones con el sistema de información y se adiciona un diagrama adicional correspondiente a la interacción mostrado a continuación.

![Imagen](https://github.com/felipeg86/Easyrun/blob/main/Images/Interacciones_SI_1.jpg)
![Imagen](https://github.com/felipeg86/Easyrun/blob/main/Images/Interrupcion.jpg)

## Diagrama de Despliegue del proyecto ##

Los nodos de hardware, sus comunicaciones y los componentes que se ejecutan en cada uno de ellos se presentan en el diagrama siguiente.

![Imagen](https://github.com/felipeg86/Easyrun/blob/main/Images/Diagrama%20sistema.png)
![Buses](https://github.com/felipeg86/Easyrun/blob/main/Images/Diagrama%20Buses.png)



