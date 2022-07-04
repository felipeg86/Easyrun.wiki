Para asegurar mecánicamente las bicicletas en los espacios dispuestos para el parqueo, decidió hacerse uso de un sistema piñón-cremallera como el que puede verse en la figura siguiente:

![imagen](https://user-images.githubusercontent.com/92798303/163924826-2ce77289-c269-481e-9b1f-2ebc41e4afb0.png)
Obtenida de: https://www.axis-automation.com/sites/default/files/styles/imghero/public/pinioncremallera-hero3_0.png?itok=7vYnwEYu

El sistema piñón cremallera será accionado por medio del servomotor SG90, con el que se realizaron algunas pruebas para comprobar su consumo de corriente, agregando peso al soporte que se conecta al eje del motor finalizando con una prueba de parada la cual permitió medir una corriente máxima de 580mA con lo cual se plantea las siguientes condiciones de alimentación del dispositivo para asegurar su apropiado funcionamiento:
* Alimentación 5V
* Corriente máxima 700mA

De manera adicional el servomotor requiere una señal PWM para el control de la posición, de esta manera se controlara si el seguro de la bicicleta esta activado o no. 

Teniendo en cuenta que la finalidad del motor el mover la pieza cilíndrica por medio del sistema piñon-cremallera se verifica con ayuda del datasheet del servo que es capaz de mover 1.8kg de fuerza aplicada a una distancia de 1cm del eje del motor. 

[Datasheet servo motor SG90](https://content.instructables.com/ORIG/FA2/O1SS/J7ARLNBW/FA2O1SSJ7ARLNBW.pdf)

Para garantizar su funcionamiento es necesario añadir a cada bicicleta una pieza en la parte frontal la cual debe tener una abertura circular por la cual pasara el seguro cilíndrico. La ilustración siguiente presenta la conceptualización del mecanismo.

[Visualización 3D del funcionamiento del mecanismo](https://drive.google.com/file/d/11VW89d20YfkFOGU_Ri3-_nPyXPwnMuvU/view?usp=sharing)

Se realizo el montaje del sistema piñón cremallera junto con el servo motor para comprobar su funcionamiento. De manera adicional se agrego la varilla metálica que funcionara como pasador del seguro mecánico para verificar que el motor tiene la fuerza suficiente para ejecutar los movimientos de cierre y apertura. Las pruebas realizadas se pueden ver a continuación.

[Montaje sistema piñon-cremallera y servo motor](https://drive.google.com/file/d/1DcIszYK4SzBz9QQ01K4Zymwa2Xp6ec6v/view?usp=sharing)

[Movimiento del cilindro metalico](https://drive.google.com/file/d/13d0_j3fa2ChOIa3OrP8NdxPpNkdJf88H/view?usp=sharing)
