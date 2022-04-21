Para asegurar mecánicamente las bicicletas en los espacios dispuestos para el parqueo, decidió hacerse uso de un sistema piñón-cremallera como el que puede verse en la figura siguiente:

![imagen](https://user-images.githubusercontent.com/92798303/163924826-2ce77289-c269-481e-9b1f-2ebc41e4afb0.png)
Obtenida de: https://www.axis-automation.com/sites/default/files/styles/imghero/public/pinioncremallera-hero3_0.png?itok=7vYnwEYu

El sistema piñón cremallera será accionado por medio del servomotor SG90, con el que se realizaron algunas pruebas para comprobar su consumo de corriente, agregando peso al soporte que se conecta al eje del motor finalizando con una prueba de parada la cual permitió medir una corriente máxima de 580mA con lo cual se plantea las siguientes condiciones de alimentación del dispositivo para asegurar su apropiado funcionamiento:
* Alimentación 5V
* Corriente máxima 700mA

De manera adicional el servomotor requiere una señal PWM para el control de la posición, de esta manera se controlara si el seguro de la bicicleta esta activado o no. 

Teniendo en cuenta que la finalidad del motor el mover la pieza cilíndrica por medio del sistema piñon-cremallera se verifica con ayuda del datasheet del servo que es capaz de mover 1.8kg de fuerza aplicada a una distancia de 1cm del eje del motor. 

https://content.instructables.com/ORIG/FA2/O1SS/J7ARLNBW/FA2O1SSJ7ARLNBW.pdf

Para garantizar su funcionamiento es necesario añadir a cada bicicleta una pieza en la parte frontal la cual debe tener una abertura circular por la cual pasara el seguro cilíndrico. La ilustración siguiente presenta la conceptualización del mecanismo.

https://drive.google.com/file/d/11VW89d20YfkFOGU_Ri3-_nPyXPwnMuvU/view?usp=sharing