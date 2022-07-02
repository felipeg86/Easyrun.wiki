La realizacion del proyecto como se ha mencionado incluye diferentes partes funcionales; inicialmente y como se ha mencionado, se creó la PCB, que incluye todo el hardware necesario para el funcionamiento del proyecto y a partir del cual no solo se lee información del exterior, sino que se escribe también a partir de los motores y la pantalla por ejemplo. Al tener la placa y luego de la tarea de soldado que se requiere para tener conectados propiamente todos los componentes, se comenzo con la creacion del codigo basados en el diagrama de flujo del proyecto, el cual permitió ver las distintas partes en que debería realizarse el código, para de este modo tener un software robusto y que permitiera un funcionamiento correcto del sistema.

Dentro del software que compete a nuestro sistema, se tienen algunas partes bien diferenciadas, las cuales se mencionan a continuación.
# Clases

El software se creó orientado a objetos que permitieran una ejecución dinámica del código, basados en los atributos que se debían tener en términos de información que proviniera de los carnets de los usuarios, de los tags de las bicicletas y del sistema de información. Así pues, los objetos creados en base a los cuales se creó el código fueron:

## Persona
```python
class Persona:
    def __init__ (self):
        self.cedula = 0 
        self.bicicleta_asignada = '0x00000000' 
```
## Candado
```python
class Candado:
    def __init__ (self):
        self.estado = 'indefinido' 
        self.ubicacion = 'Indefinido' 
        self.n_candado = 0  
```
## Bicicleta
```python
class Bicicleta:
    def __init__ (self):
        self.iD = 0 
        self.estado = True 
        self.danos = False 
        self.candado = 'Indefinido'
        self.persona = 'Indefinido'
```
## Inicialización y tratamiento de clases en el código

```python
Bike_avail = [Bicicleta_1, Bicicleta_2]

for i in range(0, len(Bike_avail)):
    Bike_avail[i].candado.ubicacion = 'CyT'
    Bike_avail[i].candado.n_candado = i+1

Bike_avail[0].estado=True
Bike_avail[1].estado=True

Bike_avail[0].danos=False
Bike_avail[1].danos=False

Bike_avail[0].candado.estado = 'vacio'
Bike_avail[1].candado.estado = 'vacio'

```

# Funciones de Perifericos
Como fue descrito en la construcción de la PCB y se observa en los diagramas generales y especificamente en el [Diagrama de despliegue del proyecto](https://github.com/felipeg86/Easyrun/wiki#diagrama-de-despliegue-del-proyecto), se incluyeron diversos periféricos, como la [pantalla](https://github.com/felipeg86/Easyrun/wiki/Interfaz-Gráfica), los [lectores RFID](https://github.com/felipeg86/Easyrun/wiki/Lectores-RFID) y los [motores](https://github.com/felipeg86/Easyrun/wiki/Seguro-de-bicicletas), los cuales son utilizados a partir de distintas interfaces de hardware, las cuales se gestionan a partir de funciones creadas para tal fin; a continuación se mencionan dichas funciones y se explica de manera general su funcionamiento.

## Motores



### Inicialización de interfaz PWM
```python
servo = PWM(Pin(16))
```
***Poner porque se declaran asi


***Poner como funcionan y porque el for (Para erreglar lo de que los motores pedian mucha corriente)
```python
for j in range (120,20,-5):
            servo.duty(j)
            time.sleep_ms(50)
servo.duty(0)
```

## Lectores RFID


### Inicialización de interfaz SPI
```python
spi=SoftSPI(baudrate=1000000, polarity=0, phase=0, sck=Pin(sck, Pin.OUT), mosi=Pin(mosi, Pin.OUT), miso=Pin(miso, Pin.OUT))
spi.init()
```
***Poner porque se declaran asi

***Poner como funcionan y decir que lo que se recibe en raw_uid es un vector loco y en card_id ya se organiza bien y se obtiene el tag del carnet correspondiente
```python
rdr1 = MFRC522(spi=spi, gpioRst=4, gpioCs=5)

(stat, tag_type) = rdr1.request(rdr1.REQIDL)
if stat == rdr1.OK:    
    (stat, raw_uid) = rdr1.anticoll()
    if stat == rdr1.OK:
        card_id = "0x%02x%02x%02x%02x" % (raw_uid[0], raw_uid[1], raw_uid[2], raw_uid[3])
        return card_id
```



## Display

***Decir que se usa la misma interfaz SPI de los lectores


Es de aclarar finalmente, que los botones no se incluyen en este apartado debido a que ellos se gestionan de manera diferente, a partir de interrupciones, como se ve a continuación.



# Interrupciones

Las interrupciones dentro del codigo creado son variadas, sin embargo en general son de dos tipos, internas que se manejan a partir de timers, y externas que son basadas en flancos de subida o bajada del pin en el cual se quiere detectar la señal.

## Interrupciones Externas

*** Poner nombre de las interrupciones en el código y de manera general que se hace en ellas (Para qué se crearon estas?)
```python
Danos_Bike_1 = machine.Pin(25, machine.Pin.IN, machine.Pin.PULL_DOWN) 
Danos_Bike_1.irq(trigger=machine.Pin.IRQ_FALLING, handler=Reporte_bike_1)
```
## Interrupciones Internas

*** Poner nombre de las interrupciones en el código y de manera general que se hace en ellas

```python
timer_1 = machine.Timer(0)  
timer_1.init(period=10000, mode=machine.Timer.PERIODIC, callback=Interrupt_T1)
timer_1.deinit() 
```

# Esqueleto de código 
Finalmente con ánimo de realizar una unión entre todo lo anterior se creó el esqueleto del código, sobre el cual se realizaron todas las tareas que implicaban solamente Software, basados en el [diagrama de bloques](https://github.com/felipeg86/Easyrun/wiki#diagrama-de-bloques) del sistema, sin embargo es de mencionar que este código integra también las interacciones con el sistema de información y cuyo modo de funcionamiento se encuentra a cargo de la parte de [comunicaciones](https://github.com/felipeg86/Easyrun/wiki/Comunicaciones), por lo cual no se incluirá en este apartado, sin embargo se incluirán los archivos y métodos que se utilizaron para simular el correcto envío y recepción de la información hacia y desde el sistema de información.

1 er for
otros for
