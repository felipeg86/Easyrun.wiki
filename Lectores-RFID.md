## Protocolo SPI

Debido a su bajo costo y alta capacidad de integración, se seleccionaron como sensores RFID los MFRC522. Dado que el protocolo de comunicación que utilizan es SPI, requieren tres hilos de comunicación, un reset y uno de selección para funcionar adecuadamente. En este sentido, se decidió utilizar los tres hilos de comunicación como comunes a todos los lectores, y utilizar medios separados para la señal de selección que envía el maestro, y la señal de reset como se muestra en la imagen siguiente.

![SPI](https://github.com/felipeg86/Easyrun/blob/main/Images/RFID_topo%20(2).jpeg)
De esta manera, la interfaz SPI hace uso de 5 pines digitales en el sistema embebido para el primer lector y posterior a ello, por cada lector que se quiera agregar se debe utilizar un nuevo pin SDA_n y RST_n, para el selector y reset de dicho lector.

Se utilizarán [lectores RC522](https://www.sigmaelectronica.net/producto/rfid-rc522/) con el estándar ISO 14443. Su consumo de potencia es:
* Alimentación de 3.3 V
* Corriente máxima de 30 mA

Durante las semanas de trabajo que se han tenido, se han realizado pruebas diferentes de funcionamiento del bus SPI para dos lectores RFID, obteniendo resultados positivos respecto a su uso; de otro lado, junto con el lector se adquirieron tarjetas plásticas RFID compatibles con el estándar ISO 14443 y [Tags RFID](https://www.sigmaelectronica.net/producto/slb01/) con carácteristicas similares a la tarjeta (SLB01).

