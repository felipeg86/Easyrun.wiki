#  Opciones de interfaz gráfica:
Las siguientes opciones se escogieron en base a los siguientes criterios:
* Se han desarrollado proyectos con esta interfaz en la tarjeta ESP32.
* Estos proyectos se han realizado usando micropython, que será usado en todo el proyecto en general.

## 1. TFT ILI9341

![image](https://user-images.githubusercontent.com/42346349/161653333-d7d6d1bf-c0b2-4399-8fa9-5a93f523f59b.png)


### Videos encontrados:
* [Pantalla TFT ILI9341 con Raspberry Pi Pico y ESP32 código en MicroPython](https://www.youtube.com/watch?v=vo3RY-H3mpU) (español)
* [Micropython mit ESP32 - 20: Ein grösseres Display](https://www.youtube.com/watch?v=lLWAaMdOQFY) (alemán)

### Disponibilidad de mercado:
* La venden en Colombia: Sí
* Link de compra: [mercadolibre.com](https://articulo.mercadolibre.com.co/MCO-654454497-pantalla-tactil-lcd-tft-24-pulgadas-240x320-spi-ili9341-_JM?matt_tool=15557168&matt_word=&matt_source=google&matt_campaign_id=14634237758&matt_ad_group_id=122266241930&matt_match_type=&matt_network=g&matt_device=c&matt_creative=545507349257&matt_keyword=&matt_ad_position=&matt_ad_type=pla&matt_merchant_id=219049012&matt_product_id=MCO654454497&matt_product_partition_id=1635222317249&matt_target_id=pla-1635222317249&gclid=CjwKCAjwrqqSBhBbEiwAlQeqGhTULAS4ihhL7sSZ6c99Htf4llmEmeDI3UD-zyyDmlumUQZWhYJKXxoC0aYQAvD_BwE)
* Tiempo de llegada: 1 día.
* Precio: 52.000 COP

### Detalles Técnicos:
* Resolución: 320X240
* Color: RGB 65K de 16 bits
* Voltaje: 1.65V  ~  3.3V  I/O  interface
* Corriente: aprox. 60 mA, basado en [este foro](https://forum.arduino.cc/t/current-consumption-ili9341-2-2-tft-display/613404/2) .
* Potencia: ~ 198 mW (en base a los datos anteriores).
* Ranura para SD: Sí
* Tamaño: 2.4 pulg.
* Interfaz de comunicación: SPI (serial peripheral interface)
 
## 2. OLED SSD1306

![image](https://user-images.githubusercontent.com/42346349/161654700-7b18155a-445e-46ac-9dc7-92fafa57c90d.png)


### Videos encontrados:
* [#8 MicroPython - Controlar Display OLED SSD1306 | ESP8266 y ESP32](https://www.youtube.com/watch?v=bQuZuR3yuOY&ab_channel=MikroTutoriales) (español)
* [010 - ESP32 MicroPython: 0.96 OLED in MicroPython](https://www.youtube.com/watch?v=rIo_x_DtzcA&ab_channel=TechToTinker) (inglés)
* [ESP32 Simulator | OLED SSD1306 display | ESP32 Micropython Embedded systems simulator for Linux ✨](https://www.youtube.com/watch?v=S4HSyXmOJug&ab_channel=OnlineSimulators-ArduinoUNO%2CESP32%2CPiPico) (simulador, sirve para windows también)

### Disponibilidad de mercado:
* La venden en Colombia: Sí
* Link de compra: [mercadolibre.com](https://articulo.mercadolibre.com.co/MCO-559812247-pantalla-oled-128x64-i2c-arduino-_JM?matt_tool=42035816&matt_word=&matt_source=google&matt_campaign_id=14634237770&matt_ad_group_id=122266243170&matt_match_type=&matt_network=g&matt_device=c&matt_creative=545507349305&matt_keyword=&matt_ad_position=&matt_ad_type=pla&matt_merchant_id=372596160&matt_product_id=MCO559812247&matt_product_partition_id=1638503335417&matt_target_id=pla-1638503335417&gclid=CjwKCAjwrqqSBhBbEiwAlQeqGvae9F92X4G4kelQ-bBxWrdNXeH99V2bkBn4Zfz1-C3Am5fRIQV33RoCFdoQAvD_BwE)
* Tiempo de llegada: 2 días.
* Precio: 18.000 COP

### Detalles Técnicos:
* Resolución: 128x64
* Color: Monocromo - Píxeles Blancos
* Voltaje: 3.3V  ~  5V  DC
* Corriente: 20 mA en base a [este foro](https://learn.adafruit.com/monochrome-oled-breakouts/power-requirements#:~:text=OLED%20Power%20Requirements,from%20the%203.3V%20supply.).
* Potencia: ~ 66 mW (en base a los datos anteriores).
* Ranura para SD: No
* Tamaño: 0.96 pulg.
* Interfaz de comunicación: I2C

## 3. TFT ST7735

![image](https://github.com/kissh/Easyrun/blob/50082ad7d9b0cfc054c5087a59c58090042c415b/Images/LCD-ST7735B.jpg)


### Videos encontrados:
* [Connecting Colour LCD to ESP32 (SPI ST7735 driver), TFT, Display, NodeMCU 32](https://www.youtube.com/watch?v=AHHKsM9vH5o&ab_channel=XTronical) (inglés)
* [ESP32-C3/arduino-esp32 to display on ST7735 and ST7789 SPI LCDs](https://www.youtube.com/watch?v=3OB2oBN8eYI&ab_channel=anErik)(inglés)
* [ESP32 (Arduino framework) display with 0.96" 80x160 SPI ST7735 IPS Display, using TFT_eSPI lib](https://www.youtube.com/watch?v=AADmsRuzRRA&ab_channel=anErik)(inglés)

### Disponibilidad de mercado:
* La venden en Colombia: Sí
* Link de compra: [electronilab.co](https://electronilab.co/tienda/display-lcd-1-8-128x160-touch-tft-spi-controlador-st7735b/)
* Precio: 36.500 COP

### Detalles Técnicos:
* Resolución: 128x160
* Color: full 18-bit color
* Voltaje: 3.3V  ~  5V  DC
* Corriente: [Overview](https://learn.adafruit.com/1-8-tft-display?view=all) (50 mA).
* Ranura para SD: Sí
* Tamaño: 1.8 pulg.
* Interfaz de comunicación: SPI

## 4. OLED SH1106

![image](https://github.com/kissh/Easyrun/blob/50082ad7d9b0cfc054c5087a59c58090042c415b/Images/OLED-1.3.jpg)


### Videos encontrados:
* [Display OLED SH1106 con ESP32 - Menú cíclico almacenando en EEPROM](https://www.youtube.com/watch?v=T6zAkkWYRAY&ab_channel=Le%C3%B3nDavid)
* [OLED 1.3" 128x64 SH1106](https://www.youtube.com/watch?v=UlYrnUYpkl4&ab_channel=SaravananAL)(inglés)
* [Pantalla OLED SH1106 I2C y ESP32 o ESP8266](http://electroniqueamateur.blogspot.com/2019/09/ecran-oled-sh1106-i2c-et-esp32-ou.html)(francés)

### Disponibilidad de mercado:
* La venden en Colombia: Sí
* Link de compra: [mactronica.com.co](https://www.mactronica.com.co/pantalla-lcd-oled-13-sh1106-128x64-arduino)
* Precio: 25.000 COP

### Detalles Técnicos:
* Resolución: 128x64
* Color: monocromática
* Voltaje: 3V  ~  5V  DC
* Corriente: Aprox. 80 mA
* Ranura para SD: No
* Tamaño: 1.3 pulg.
* Interfaz de comunicación: I2C / SPI