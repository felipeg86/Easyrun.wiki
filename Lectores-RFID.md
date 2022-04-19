## Protocolo SPI

Debido a su bajo costo y alta capacidad de integración, se seleccionaron como sensores RFID los MFRC522. Dado que el protocolo de comunicación que utilizan es SPI, requieren tres hilos de comunicación y uno de selección para funcionar adecuadamente. En este sentido, se decidió utilizar dos de los hilos de comunicación como comunes a todos los lectores, y utilizar medios separados para la señal de respuesta de los sensores y la señal de selección de dispositivo, como se muestra en la imagen siguiente.

![SPI](https://user-images.githubusercontent.com/92798303/163936313-6865b16c-78b3-42d9-bd1c-86fc1a95729b.png)

De esta manera, la interfaz SPI de los lectores RFID hace uso de 8 pines digitales en el sistema enbebido.

Se utilizarán lectores RC522 con el estándar ISO 14443. Su consumo de potencia es:
* Alimentación de 3.3 V
* Corriente máxima de 40 mA