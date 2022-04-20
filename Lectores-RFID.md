## Protocolo SPI

Debido a su bajo costo y alta capacidad de integración, se seleccionaron como sensores RFID los MFRC522. Dado que el protocolo de comunicación que utilizan es SPI, requieren tres hilos de comunicación y uno de selección para funcionar adecuadamente. En este sentido, se decidió utilizar dos de los hilos de comunicación como comunes a todos los lectores, y utilizar medios separados para la señal de respuesta de los sensores y la señal de selección de dispositivo, como se muestra en la imagen siguiente.

![SPI](https://github.com/felipeg86/Easyrun/blob/main/Images/RFID_topo.jpeg)
De esta manera, la interfaz SPI hace uso de 5 pines digitales en el sistema embebido para el primer lector y posterior a ello, por cada lector que se quiera agregar se debe utilizar un nuevo pin SDA_n, para el selector de dicho lector.

Se utilizarán lectores RC522 con el estándar ISO 14443. Su consumo de potencia es:
* Alimentación de 3.3 V
* Corriente máxima de 40 mA