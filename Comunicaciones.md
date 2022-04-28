Como se ha evidenciado en los requerimientos funcionales del proyecto, es necesaria la conexión del sistema de información encargada del procesamiento de los datos, por esta razón es necesario que el microcontrolador cuente con un módulo de comunicaciones para ejecutar esta tarea. Se contemplan distintas soluciones; comunicación guiada e inalámbrica. Sin embargo, debido al contexto dentro el cuál se desarrolla el proyecto resulta pertinente la comunicación wireless para evitar la ejecución de obras civiles para lograr la comunicación guiada en todos los puntos de prestamos. Como se ha comentado anteriormente, se plantea el uso de un ESP32 que cuenta con conexión inalámbrica vía Bluetooth y WiFi que resultan útiles para establecer el intercambio de información con la base de datos.

Dentro del contexto, se considera viable la ejecución de la comunicación WiFi ya que permite un largo alcance de tal forma de interconectar la estaciones de prestamos. Por está razón, es necesaria la investigación de la banda de frecuencia que se ocupara en el espectro y que se rige bajo las normativas de la ANE.

# Bandas de frecuencias

Dado que la comunicación inalámbrica con el sistema de información se lleva a cabo utilizando la antena wifi del microcontrolador, y que esta utiliza el estándar 802.11 de IEEE, la banda de frecuencia a la que se emite es de _2.45 GHz_. Esta banda está contemplada como ICM en el [Cuadro Nacional de Antribución de Bandas de Frecuencia](https://portalespectro.ane.gov.co:10253/JsonConfigAne/CNABF.pdf) como banda ICM (_pag. 103 - Notas Internacionales_), por lo cuál no hay restricción alguna para utilizarla en la comunicación inalámbrica del sistema.

# Protocolo MQTT
MQTT es un protocolo estándar de mensajería para IoT. Está diseñado como un sistema de bajo peso publicar/suscribir mensajes, ideal para conexiones remotas de dispositivos con mínima conexión. Hoy en día MQTT es ampliamente usado en la industria como automovilista, producción, telecomunicaciones, etc. Por lo que resulta de gran impacto dentro de nuestra aplicación. 

A grandes rasgos, MQTT cuenta con una distribución sencilla de comunicación que a grandes rasgos se puede simplificar a la participación de tres actores (dos clientes, un broker) que se pueden intercambiar protagonistas dependiendo la aplicación. Por ejemplo, para aplicaciones amplias de IoT existe la posibilidad de contar con distintos dispositivos administrados por una unidad de procesamiento mayor (broker) que conecta a los clientes. Esta implementación a grandes rasgos se describe en el siguiente esquemático: 

![Mqtt](https://user-images.githubusercontent.com/38539346/165676923-7855ed57-49b5-428a-abd8-8c2e422f7283.png)


