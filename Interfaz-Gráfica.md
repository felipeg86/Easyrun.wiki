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

# Fase 2
La pantalla escogida corresponde al primer ítem de la sección anterior, es decir, la TFT ILI9341.

* Interfaz de comunicación: SPI
* Formato de imagen: RAW (565) de 16 bit

La librería a usar se encuentra en este [link](https://github.com/rdagger/micropython-ili9341). Deben borrarse las carpetas sketchup y utils, y los archivos .gitattributes, .gitignore, LICENSE, README.md, pwn_search.py, touch_keyboard.py y urequests2.py. De la carpeta de imágenes se pueden borrar las que se deseen, con el fin de liberar espacio en el microcontrolador.

El IDE usado es Thonny. Deben cargarse todos los archivos de la carpeta descargada anteriormente en la ESP. Para eso, desde Thonny abrir la carpeta, seleccionar todos archivos, click derecho y darle "Upload to :/". En el IDE debe haberse seleccionado la opción Micropython ESP32.

## Pines seleccionados para la prueba con el DevKit de la ESP32:

  Display a ESP32
* VCC a 3.3 V
* GND a GND
* CS a GPIO5
* RESET a GPIO19
* D/C a GPIO4
* SDI a GPIO23
* SCK a GPIO18
* LED a VCC

Pueden probarse todos los demos incluídos en los archivos de la carpeta (archivos .py). En todos, deben cambiarse los números de los pines según los escogidos en las líneas.

```python
spi = SPI(1, baudrate=10000000, sck=Pin(18), mosi=Pin(23))
display = Display(spi, dc=Pin(4), cs=Pin(5), rst=Pin(19))
```

El resto puede ejecutarse normalmente. 

Se probaron varios demos. En todos se evidenció que no se iluminaba toda la pantalla, pues una porción quedaba sin escribirse, y las imágenes se cortaban. Se probó, entonces, un demo simple de escritura de texto:

```python
from time import sleep
from ili9341 import Display, color565
from machine import Pin, SPI
from xglcd_font import XglcdFont


spi = SPI(1, baudrate=10000000, sck=Pin(18), mosi=Pin(23))
display = Display(spi, dc=Pin(4), cs=Pin(5), rst=Pin(19))
broadway = XglcdFont('fonts/Broadway17x15.c', 17, 15)
    
display.clear(color565(204, 53, 94)) # color de fondo en RGB de 24 bits
display.draw_text(55, 90, 'Hola', broadway, color565(255, 255, 255), color565(204, 53, 94))# x, y, texto, fuente, color de letra, color de fondo de letra
display.draw_text(110, 120, 'que', broadway, color565(255, 255, 255), color565(204, 53, 94))
display.draw_text(75, 150, 'mas', broadway, color565(255, 255, 255), color565(204, 53, 94))
    
sleep(20)
display.cleanup()
```

Se comprobó que la información se escribía horizontalmente y no vertical, por lo que aparecía cortado. Se arregló accediendo a la librería, que corresponde al archivo ili4391.py, y cambiando el parámetro de rotación de 0 a 90, en las líneas 91-92:

```python
def __init__(self, spi, cs, dc, rst,
                 width=240, height=320, rotation=90):
```

Esto solucionó el problema. La siguiente imagen evidencia el resultado.


<img src="https://user-images.githubusercontent.com/42346349/164872622-c5fa36a0-f8b5-4465-9cf4-8531b538376d.jpeg" width="300">

# Fase 3
Una vez se conoce el funcionamiento del display, se construyen, a continuación, la clase que contiene cada una de las funciones a ejecutar con el display. Este desarrollo se muestra de manera detallada en [esta sección](https://github.com/felipeg86/Easyrun/wiki/Software#display).