Como se ha evidenciado en los requerimientos funcionales del proyecto, es necesaria la conexión del sistema de información encargada del procesamiento de los datos, por esta razón es necesario que el microcontrolador cuente con un módulo de comunicaciones para ejecutar esta tarea. Se contemplan distintas soluciones; comunicación guiada e inalámbrica. Sin embargo, debido al contexto dentro el cuál se desarrolla el proyecto resulta pertinente la comunicación wireless para evitar la ejecución de obras civiles para lograr la comunicación guiada en todos los puntos de prestamos. Como se ha comentado anteriormente, se plantea el uso de un ESP32 que cuenta con conexión inalámbrica vía Bluetooth y WiFi que resultan útiles para establecer el intercambio de información con la base de datos.

Dentro del contexto, se considera viable la ejecución de la comunicación WiFi ya que permite un largo alcance de tal forma de interconectar la estaciones de prestamos. Por está razón, es necesaria la investigación de la banda de frecuencia que se ocupara en el espectro y que se rige bajo las normativas de la ANE.

# Bandas de frecuencias

Dado que la comunicación inalámbrica con el sistema de información se lleva a cabo utilizando la antena wifi del microcontrolador, y que esta utiliza el estándar 802.11 de IEEE, la banda de frecuencia a la que se emite es de _2.45 GHz_. Esta banda está contemplada como ICM en el [Cuadro Nacional de Antribución de Bandas de Frecuencia](https://portalespectro.ane.gov.co:10253/JsonConfigAne/CNABF.pdf) como banda ICM (_pag. 103 - Notas Internacionales_), por lo cuál no hay restricción alguna para utilizarla en la comunicación inalámbrica del sistema.

# Protocolo MQTT
MQTT es un protocolo estándar de mensajería para IoT. Está diseñado como un sistema de bajo peso publicar/suscribir mensajes, ideal para conexiones remotas de dispositivos con mínima conexión. Hoy en día MQTT es ampliamente usado en la industria como automovilista, producción, telecomunicaciones, etc. Por lo que resulta de gran impacto dentro de nuestra aplicación. 

A grandes rasgos, MQTT cuenta con una distribución sencilla de comunicación que a grandes rasgos se puede simplificar a la participación de dos actores (Clientes, un broker) que se pueden intercambiar protagonistas dependiendo la aplicación. Por ejemplo, para aplicaciones amplias de IoT existe la posibilidad de contar con distintos dispositivos administrados por una unidad de procesamiento mayor (broker) que conecta a los clientes. Esta implementación a grandes rasgos se describe en el siguiente esquemático: 

![Mqtt](https://user-images.githubusercontent.com/38539346/165676923-7855ed57-49b5-428a-abd8-8c2e422f7283.png)

El broker es el responsable de despachar los mensajes entre el que lo envía y el que lo necesita recibir. Un cliente en MQTT publica un mensaje a un broker y otros clientes se pueden suscribir al broker para recibir los mensaje. Cada mensaje enviado por MQTT incluye un tema, por lo que un cliente puede publicar un mensaje a un tema específico y los demás clientes que se encuentren suscritos al tema lo podrán recibir. El broker utiliza el tema y el suscriptor para despachar el mensaje correctamente a los clientes.

Este broker puede ser una unidad de procesamiento local o un servidor online y que depende de la capacidad y propósito de los ejecutores del proyecto. En el marco del proyecto, es necesaria la implementación de una conexión entre cada puesto de préstamo modelo (de los dos propuestos) y el sistema de información, por lo que se inclina por una conexión mediante un broker online ya que la capacidad de procesamiento no es alta y no se considera necesaria la adquisición de un dispositivo adicional que cumpla esta tarea, aumentando el costo presupuestal.

De la gran variedad de broker online gratuitos en internet se destaca Mosquito, Eclipse y HiveMQ que prestan el servicio de servidores gratuitos para proyectos de bajas dimensiones. A pesar de esto, cabe aclarar que la adquisición de un broker privado se ve necesaria cuando el número de dispositivos IoT aumenta considerablemente y la seguridad del sistema en conjunto juega un papel de mayor importancia. Por el momento se considera más que suficiente para el prototipado el uso de estos servidores, específicamente el de HiveMQ ya que cuenta con una documentación amplia para su implementación.

# Temas/Suscripciones
Bajo el sistema manejado en MQTT es necesaria la declaración de temas para la comunicación entre dos clientes, en nuestro caso, tanto la ESP32 como la Onion utilizada en el sistema de información estarán tanto suscritos, como publicando mensajes. Por este motivo, es necesaria la declaración de los temas para la comunicación y también declarar las funciones de cada uno.

Los temas se crean con la siguiente sintaxis _"Topic/subtopic/subsubtopic/..."_ por lo que permite la organización jerárquica de la comunicación, logrando clasificar los mensaje y aislarlos. Teniendo en cuenta esta sintaxis, es necesario recurrir a las tareas que cumpliría nuestro sistema para la declaración de los temas, de manera general se ejecuta un proceso de _validación, prestamo, devolución y distribución_ por lo que una alternativa sería:

> _"SI/Validar"_ <br>
> _"SI/Easyrun/Prestar"_ <br>
> _"SI/Easyrun/Devolver"_ <br>
> _"SI/Easyrun/Distribuir"_ <br>

Resaltamos la diferencia que existe en validar, ya que no se considera una canal propio sino un canal que se utilizará tanto por las bibliotecas, como los comedores. Por otro lado, clasificamos las tareas propias destacando el tema de _Distribuir_ que será utilizado por los encargados de trasladar las bicicletas a los distintos puestos y es necesario un transporte masivo de bicicletas

## Actualización
Se realizó una reevaluación de la lógica de comunicaciones en conjunto con el grupo de encargados del servidor. Se hacen los siguientes cambios:
* El canal anteriormente llamado SI no valida el ID, solo avisa al sistema de información que se va a realizar una petición. El tema será _"Petition"_ <br>.
* _"Easyrun/Validate"_ <br> Es el canal/tema usado para validar la lectura del carnet de un usuario.
* _"Easyrun/Borrow"_<br> Es el canal/tema de préstamo de bicicletas.
*_"Easyrun/Give back"_<br> Es el canal/tema de devolución.

La información se encuentra consignada en [este diagrama](https://miro.com/welcomeonboard/QkFrVEhFYXAyMzN6Y2tDT0t1ckJzbVh5a1h2V2o2SGZSMkFENFRJNU4zRGQyUkFkNDNDRmZVUDVOS2ZpQThxc3wzNDU4NzY0NTE4NTIxMDA1NTA2?share_link_id=448786933083).

## Descripción de las publicaciones

Como se ha establecido en la sección anterior, el sistema cuenta con 4 temas para la suscripción de los dispositivos, y se diferencias por los mensajes que se envían y el proceso que se ejecuta en el desarrollo del sistema. El siguiente diagrama describe de manera sencilla la interacción de los dispositivos por cada tema suscrito.

A continuación se muestra un diagrama simplificado de los mensajes que se intercambian en el proceso, se declaran cuatro canales y se especifica los casos en los que la comunicación es bilateral.

![Diagrama](https://github.com/felipeg86/Easyrun/blob/main/Images/Diagrama%20coms%20-%20sencillo.jpg)

Ahora, con el diagrama general del proceso se describe detalladamente la estructura de los mensajes que se publican en cada canal/tema. Antes de esto, cabe aclarar que por la naturaleza del sistema MQTT los clientes están escuchando constantemente las publicaciones hecha en cada tema, por lo que no existe una discriminación de que actividad se está ejecutando recibiendo/enviado un mensaje. Por esta razón, se considera necesario incluir un atributo adicional para identificar que proceso se esta haciendo, como solución se plantea el uso de un identificador del dispositivo que publica el mensaje y de esta manera es posible procesar y clasificar el mensaje por cada tema/canal. 

La estructura de los mensajes se construye mediante diccionarios, ya que permite el fácil acceso e identificación de los elementos que contiene mediante claves (_Keys_). Estructura característica de python y por lo tanto, también se encuentra disponible en micropython. 

A continuación se presenta la estructura para cada tipo de mensaje que será enviado en el funcionamiento del sistema.

> ## Easyrun/Validate <br>

Este canal/tema es construido para el proceso de validación de la información del usuario, enviando la identificación del usuario al sistema de información y recibiendo la información del usuario. De esta manera, se verifica que se encuentre en la base de datos y tenga los permisos correspondientes de usuario común (préstamo corriente) o un trabajador/técnico (para distribuir las bicicletas en los distintos puntos de préstamo). 

De esta manera, es posible concluir que es necesario tanto recibir como publicar mensajes por lo que es necesaria la creación de un sistema de comunicación sencilla basada en información relevante para el proceso. Bajo los requerimientos necesarios, se construye dos tipos de mensaje estructurados en un diccionario, el primero se utiliza para enviar la información de la identificación del usuario (publicado por el microcontrolador de la estación) y el segundo para enviar la información correspondiente a ese usuario (publicado por el Sistema de Información). 

El primer mensaje cuenta con una estructura sencilla donde se envía el identificador del microcontrolador y la identificación del usuario obtenida de los lectores RFID. De la siguiente manera: 

> msg = { <br>
> "Local_ID": ID del microcontrolador (str), <br>
> "ID": Lectura del carnet (str) <br>
> }

El segundo mensaje, enviado por el sistema de información, envía el número obtenido de los lectores RFID, la identificación del usuario correspondiente a es ID leído, si el usuario tiene un préstamo vigente, si puede usar el sistema (restricciones de paz y salvo) y finalmente, el rol del usuario si es estudiante o funcionario. De la siguiente manera se construye el diccionario:

> msg ={ <br>
>  "Local_ID": ID del SI (str), <br>
>  "ID_Carnet": Lectura carnet (str), <br>
>  "ID": ID del usuario (int), <br>
>  "Current_Use": ¿Tiene un préstamo vigente? (bool), <br>
>  "Restriction": ¿Tiene restricciones? (bool), <br>
>  "User_Type": Estudiante, funcionario (str) <br>
> }


> ## Easyrun/Borrow <br>

Este canal/tema es creado para el proceso de préstamo corriente de una bicicleta, en este canal se contempla una comunicación unilateral donde no se espera respuesta del sistema de información, sino que con la información enviada actualice los atributos en la base de datos. La estructura del mensaje se construye con un diccionario incluyendo aparte del identificador del microcontrolador de la estación, la identificación del usuario y la identificación de la bicicleta tomada. 

> msg = { <br>
> "Local_ID": ID del microcontrolador (str), <br>
> "ID": ID del usuario (str), <br>
> "Bike": ID de la bicicleta tomada (int) <br>
> }

> ## Easyrun/Give back <br>

Este canal/tema es creado para el proceso de devolución de una bicicleta, en este canal se contempla una comunicación unilateral donde no se espera respuesta del sistema de información, sino que con la información enviada actualice los atributos en la base de datos. La estructura del mensaje se construye con un diccionario incluyendo aparte del identificador del microcontrolador de la estación, la identificación de la bicicleta tomada, el estado en el que se encuentra la cicla (variable booleana a contemplar dos casos; en buen estado, en mal estado) y por último el lugar donde se deja la bicicleta.

> msg = { <br>
> "Local_ID": ID del microcontrolador (str), <br>
> "Bike": ID de la bicicleta devuelta (str), <br>
> "Status": Daño (bool), <br>
> "Station": ID de la estación (int)
> }

> ## Easyrun/Distribute <br>

Este canal/tema es creado por necesidad actual de distribuir bicicletas a los puntos de préstamo donde sean necesarias, en este proceso, es necesario que el encargado técnico tenga la posibilidad de sacar varias bicicletas para llevarlas a otras estaciones, proceso que no se tiene en cuenta en un préstamo común y corriente. Esta labor se ejecuta únicamente por los funcionarios del sistema y encargados, ya que en el sistema de información, se carga el rol del usuario y se le otorga los permisos necesarios para sacar varias bicicletas del punto. 

Para esto, se determina que es necesario solo el envió de información por parte del microcontrolador al sistema de información y no se espera respuesta de este, solo que actualice los datos enviados en la base de datos. El mensaje publicado es un diccionario que cuenta con la siguiente estructura: 

> msg = { <br>
> "Local_ID": ID del microcontrolador (str), <br>
> "ID_Number": ID de las bicicletas tomadas (int array), <br>
> "#Bikes": # de bicicletas tomadas (int), <br>
> "Station": ID de la estación (int), <br>
> }


