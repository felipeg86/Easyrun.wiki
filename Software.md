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

De acuerdo con el datasheet del servo motor SG90, el motor requiere una señal PWM especifica para fijar el eje del mismo en una posición angular deseada. Dicha señal se puede generar importando dos métodos de la librería *machine* los cuales son *Pin* y *PWM*.

### Inicialización de interfaz PWM

Después de importar los métodos a utilizar se debe inicializar una variable tipo PWM a la cual se le asignara un pin especifico de la esp32. Por ejemplo en este caso, a la variable "servo" se le asigna el pin 16 y será una salida tipo PWM. Posterior a esto se le debe asignar una frecuencia a la señal utilizando el metodo *.freq*. Según la hoja de datos del motor, este requiere un PWM con una frecuencia de 50Hz. 

```python
servo = PWM(Pin(16))
servo.freq(50)
```
El ciclo útil de la señal se puede establecer con el método *.duty* dándole un valor entre 0 y 1023. Se requiere que el motor varié su posición entre 0 y 180 grados para lo cual se encontró apropiado un rango entre 20 y 120 para los valores a dar al método *.duty*, siendo 20 la posición de 0 grados y 120 la posición de 180 grados. 

Al momento de realizar las respectivas pruebas de movimiento se presentaron problemas al tratar de cambiar la posición del motor desde 0 grados hasta 180 grados y viceversa de manera directa, puesto que debido al peso del seguro y a la velocidad el motor consumía una cantidad de corriente considerable en el momento del arranque que finalmente afectaba el resto del sistema. Por lo anterior se decidió hacer el cambio de posición de manera mas gradual, utilizando un ciclo "for" que modificara la señal PWM de forma escalonada con lapsos de tiempo de 50 milisegundos para llevar el motor de una posición inicial a una final. Además de lo anterior, al finalizar el movimiento y llegar a la posición deseada se enviara un valor de 0 al PWM y así el motor dejara de consumir potencia. 

Código para cerrar el seguro (cambiar la posición de 0 a 180 grados)
```python
for j in range (20,120,5):
            servo.duty(j)
            time.sleep_ms(50)
servo.duty(0)
```

Código para abrir el seguro (cambiar la posición de 180 a 0 grados)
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
Los lectores RFID usados manejan el protocolo de comunicación SPI, es por esta razón qque declaramos el puerto mosi, miso y sck como puertos de salidad y finalmente la frecuencia de envió de datos como  un millón de bits por segundo.

Un ejemplo del código se muestra a continuación con el lector uno en el cual el puerto cuatro se utilizará como reset y el puerto cinco como el selector del periferico de comunicación. La librería MFRC522 es la que usamos para leer los tags. Iniciamos revisando si existe un tag rfid que se pueda leer, en caso de que si este el tag y se pueda leer se genera un String con el código leido (raw_uid), y luego lo organiza en la caden de caracteres card_id.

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

### Módulo displayLib.py
Como se describió en la sección dedicada a la interfaz gráfica, para el uso del display, con el cuál se establece comunicación a partir de un puerto SPI, se está usando la librería ili9341. El módulo que contiene definidas todas las funciones del display empieza, entonces, importando las librería necesarias para su uso:

```python
from ili9341 import Display, color565
from xglcd_font import XglcdFont
```

Estas funciones usan, además, las siguientes librerías adicionales para su uso:

```python
from machine import SoftSPI, Pin
import math
import time
```

A continuación, se define dentro del módulo la clase y el constructor, que se ejecuta cuando esta esta es instanciada. Esta debe recibir como parámetro el objeto SPI, que corresponde al bus de comunicación que usa el protocolo SPI que comunicará al display con el microcontrolador. Se inicializan, además, los pines de reset, chip selector (cs) y el D/C; a partir de los cuales se crea el objeto de la clase Display extraída de la librería ili9341. Finalmente, se selecciona la fuente de texto que se imprimirá en pantalla.

```python
class MyDisplay:
    def __init__(self, spi):
        self.dc=18
        self.cs=15
        self.rst=4
        self.spi=spi
        self.display=Display(self.spi, dc=Pin(self.dc), cs=Pin(self.cs), rst=Pin(self.rst))
        self.font = XglcdFont('fonts/EspressoDolce18x24.c', 18, 24)
```

A continuación, se declara una función usada para imprimir texto simple, en un solo renglón. Esto se realizó con el fin de verificar de manera simplificada la comunicación SPI con el display.

```python
    def printShortText(self, text):
        self.display.draw_text(0, 0, text, self.font, color565(255, 255, 255), color565(204, 53, 94))
```

Una vez se ha probado la función anterior, se declaró otra encargada, también, de la impresión de texto. Esta, sin embargo, es capaz de dividir el texto de entrada en varias líneas, de modo que se imprima todo el texto sin sobreponerse en varios renglones, según su longitud.

```python
    def printText(self, text, vspace=0, hspace=0):
        print('Debe imprimir texto')
        
        # Font depending parameters
        lineCharacters=20-hspace;      # Total de caracteres en un renglón
        ypoints=20 # 14 for Broadway   # Total de pixeles entre un renglón y otro
        xpoints=11 # 9 for Broadway    # Total de pixeles entre un carater y otro
        #
        
        ceiling=math.ceil(len(text)/lineCharacters) # Divide el texto en secciones de -lineCharacteres- caracteres.
        counter=0                                                 # Lleva la cuenta de los renglones
        if ceiling>1:                                             # Debe imprimir más de un renglón
            aux_matrix=['']*ceiling
            while len(text)>lineCharacters:
                aux_matrix[counter]=text[0:lineCharacters]        # Extrae las secciones de texto y las coloca en la lista "aux_matrix"
                text=text[lineCharacters:len(text)]
                counter+=1
            if len(text)>0:
                aux_matrix[counter]=text[0:len(text)]
                counter+=1
                
            for x in range(counter):
                spaces=lineCharacters-len(aux_matrix[x])
                spaces=math.floor(spaces/2)                       # Define espacios horizontales para centrar última línea de texto
                char=' '
                if x>0:
                    if x<counter-1:
                        if(aux_matrix[x+1][0]!=' ')&(aux_matrix[x][len(aux_matrix[x])-1]!=' '):
                            char='-'                              # Define, desde que termina la primera fila, si el texto queda cortado, en dado caso asigna '-' a la variable char.
                else:
                    if aux_matrix[x+1][1]!=' ':
                        char='-'                                  # De ser el primer renglón a imprimir, toma la decisión de colocar un guión si el texto del siguiente renglón no empieza con un espacio.
                self.display.draw_text((hspace+spaces)*xpoints, (vspace+x)*ypoints, aux_matrix[x]+char, self.font, color565(0, 0, 0), color565(255, 255, 255))

        else:
            self.display.draw_text((hspace)*xpoints, (vspace)*ypoints, text, self.font, color565(0, 0, 0), color565(255, 255, 255))

```

Por último, se declara un pequeño método encargado de imprimir el logo de la universidad.

```python
    def printLogo(self):
        self.display.clear(color565(255, 255, 255)) # color de fondo en RGB de 24 bits
        self.display.draw_image('images/unlogo64x64.raw', 4, 4, 64, 64)                 # Imagen en formato rgb565 guardada en el microcontrolador.
```

### Uso del módulo en código principal

Para usar el módulo construído en la sección anterior, debe importarse la clase e instanciarse, como se muestra a continuación:

```python
from displayLib import MyDisplay
disp=MyDisplay(spi)
```

El objeto spi debe haberse inicializado como un puerto SPI, que en este caso es el mismo usado para los lectores RFID:

```python
spi=SoftSPI(baudrate=1000000, polarity=0, phase=0, sck=Pin(sck, Pin.OUT), mosi=Pin(mosi, Pin.OUT), miso=Pin(miso, Pin.OUT))
spi.init()
```



# Interrupciones

Es de aclarar finalmente, que los botones no se incluyen en este apartado debido a que ellos se gestionan de manera diferente, a partir de interrupciones, como se ve a continuación.

Las interrupciones dentro del codigo creado son variadas, sin embargo en general son de dos tipos, internas que se manejan a partir de timers, y externas que son basadas en flancos de subida o bajada del pin en el cual se quiere detectar la señal.

## Interrupciones Externas

Las interrupciones externas (Reporte_bike_n) fueron creadas para reportar los daños en la bicicletas, estas se activan cuando se preciona el boton de daños en el puesto de la bicicleta. Esta función abre el archivo json y reescribe los valores relacionados con los daños y el punto de prestamo.

```python
Danos_Bike_1 = machine.Pin(25, machine.Pin.IN, machine.Pin.PULL_DOWN) 
Danos_Bike_1.irq(trigger=machine.Pin.IRQ_FALLING, handler=Reporte_bike_1)
```
## Interrupciones Internas
La interrupciión Interrupt_T1 se activa cada vez que alguien quiere pedir prestada una bicicleta, en estos casos se abre el candado, inicicia la interrupción y se espera cierta cantidada de tiempo para volver a leer el tag de la bicicleta, si la bicicleta ya no es detectada, se envian los datos de la cédula y número de bicicleta al sistema de información. En caso de que no se retire la bicicleta, el candado se volvera a cerra y se hará una autodevolución y finalmente se enviaran los dataos al sistema de información.
```python
def Interrupt_T1(timer_1):
    print("interrupcion")
    global interruptCounter_1
    interruptCounter_1 = interruptCounter_1 + 1
    card_id_Bike_interr_1 = Perifericos.lectura(Bicicleta_entrega+2)
    print("Detectada aun Bicicleta para prestamo",card_id_Bike_interr_1)
    if(card_id_Bike_interr_1 == None):
        timer_1.deinit()
        Bike_avail[Bicicleta_entrega].candado.estado = 'vacio'
        interruptCounter_1 = 0
        print("Se llevaron la cicla sumercé")
        with open('Prestamo_normal.json') as Prestamo_normal:
            data_send_prestamo_normal = json.load(Prestamo_normal)
            data_send_prestamo_normal['id_bike'] = Bike_avail[Bicicleta_entrega].iD
            data_send_prestamo_normal['cedula'] = Bike_avail[Bicicleta_entrega].persona.cedula
        Bike_avail[Bicicleta_entrega].persona.reset()
    if(interruptCounter_1>=3):
        Perifericos.servo_close(Bicicleta_entrega+1)
        interruptCounter_1 = 0
        with open('Devolucion_auto.json') as Devolucion:
            data_send_devolucion = json.load(Devolucion)
            data_send_devolucion['id_bike'] = Bike_avail[Bicicleta_entrega].iD
            data_send_devolucion['danos'] = Bike_avail[Bicicleta_entrega].danos
            data_send_devolucion['punto_de_prestamo'] = Bike_avail[Bicicleta_entrega].candado.ubicacion
            #### Enviar data_send_devolucion de carnet al SI, hacer un while para esperar confirmacion de receprcion
        Bike_avail[Bicicleta_entrega].persona.reset()
        timer_1.deinit()
        
```

La interrupción Interrupt_T2 se desarrollo para los casos en los cuales un operario necesita sacar o poner varias bicicletas de un mismo lugar, en este caso se leen lostagas de todos los puestos y se envian los datos de las bicicletas al sistema de información.


```python
def Interrupt_T2(timer_2):
    timer_2.deinit()
    vect_aux = ["Buenos", "dias"]
    for k in range(0, len(Bike_avail)):
        vect_aux[k] = Perifericos.lectura(k+2)
        if (vect_aux[k]!=None):
            Perifericos.servo_close(k+1)    
    with open('Prestamo_operario.json') as Prestamo_operario:
        data_send_devolucion = json.load(Prestamo_operario)
        data_send_prestamo_normal['cedula'] = Bike_avail[0].persona.cedula
        data_send_devolucion['id_bikes'] = vect_aux
        data_send_devolucion['punto_de_prestamo'] = Bike_avail[i].candado.ubicacion
    Bike_avail[i].persona.reset()    


```

```python
timer_1 = machine.Timer(0)  
timer_1.init(period=10000, mode=machine.Timer.PERIODIC, callback=Interrupt_T1)
timer_1.deinit() 
```

# Comunicaciones
Como se mencionó en la sección de comunicaciones, el protocolo de comunicación usado entre el microcontrolador y el servidor externo es MQTT. Para esto, se usó la librería MQTT Simple, cuyo código se extrajo de un repositorio externo y se encuentra en [esta sección](https://github.com/felipeg86/Easyrun/blob/main/Micropython/MQTT%20probes/ESP32/umqttsimple.py).

## Módulo MQTTConnection.py

A partir de esta, se contruyó el módulo [MQTTConnection.py](https://github.com/felipeg86/Easyrun/blob/main/Micropython/MQTT%20probes/ESP32/MQTTconnection.py), en el cual, luego de importar las librerías a usar, se declara inicialmente el servidor mediante el cual se publican y reciben mensajes, y se define la función encargada de este proceso, que retorna el cliente MQTT creado. Esta función subscribe el cliente a los temas del servidor en los que recibe y envía mensajes.

```python
import time
from umqttsimple import MQTTClient
from machine import *
import network as nt
import json

client_id = "ESP32"
mqtt_server = "broker.mqttdashboard.com"

def connect_and_subscribe():
    global client_id, mqtt_server
    client = MQTTClient(client_id,"broker.mqttdashboard.com")
    client.connect()
    client.set_callback(sub_cb)
    client.subscribe(b'SI/Validate',1)
    client.subscribe(b'SI/Easyrun/#',1)
    print('Connected to %s MQTT broker' % (mqtt_server))
    return client
```

A continuación, se define la red encargada de conectar el módulo wi-fi de la esp a la red LAN en la que se encuentra el servidor.

```python
def conect_to(SSID, PASSWORD):
    try:
        print("Try")
        sta_if = nt.WLAN(nt.STA_IF)
        sta_if.active(True)
        led = Pin(2,Pin.OUT)
        if not sta_if.isconnected():
            sta_if.active(True)
            sta_if.connect(SSID,PASSWORD)
            print("Trying to connect to the network: ",SSID)
            while not sta_if.isconnected():
                pass
        print("Connected")
        led.value(1)
    except OSError as e:
        restart_and_reconnect()
```

La función restart_and_reconnect() envía un reset al microcontrolador para reiniciar el código y probar nuevamente la conexión a la red.

```python
def restart_and_reconnect():
    print('Failed to connect. Reconnecting...')
    time.sleep(5)
    machine.reset()
```

A continuación, se define el callback de las funciónes "publish" y "check_msg", que se llaman cuando el cliente MQTT publica y recibe un mensaje de los temas a los que se ha suscrito, respectivamente. Cuando los mensajes llegan desde el sistema de información (SI), se actualiza la variable global msg_dec, que es retornada en la función msgFromSI.

```python
global msg_received
msg_received = "Probe"

def sub_cb(topic, msg):
    global msg_received
    msg_dec = json.loads(msg)
    if msg_dec["Source"] == "SI":
        if topic == b'SI/Validate':
            msg_received = msg_dec

def msgFromSI():
    return msg_received
```

## Uso en el código principal

En el main, se conecta a la red wi-fi de la siguiente manera:

```python
conect_to("Juan F","qwertyuiop")
```

Y al servidor así:

```python
try:
  client = connect_and_subscribe()
except OSError as e:
  restart_and_reconnect()
```

En cada una de las etapas en las cuales se envían mensajes en la esp, se hace de la siguiente manera:

```python
client.publish(b'SI/Validate',id(client_id, "0"),True,1)
```

en donde id() está declarada en el módulo [Messages.py](https://github.com/felipeg86/Easyrun/blob/main/Micropython/MQTT%20probes/ESP32/Messages.py), y descrita en la página de comunicaciones de esta wiki. Las demás funciones de mensajes pueden usarse en su etapa correspondiente. 

Por último, se verifica constantemente la llegada de un mensaje, cuyo contenido se obtiene a partir de la función msgFromSI()
```python
client.check_msg()
msg_received= msgFromSI()
```

# Esqueleto de código 
Finalmente con ánimo de realizar una unión entre todo lo anterior se creó el esqueleto del código, sobre el cual se realizaron todas las tareas que implicaban solamente Software, basados en el [diagrama de bloques](https://github.com/felipeg86/Easyrun/wiki#diagrama-de-bloques) del sistema, sin embargo es de mencionar que este código integra también las interacciones con el sistema de información y cuyo modo de funcionamiento se encuentra a cargo de la parte de [comunicaciones](https://github.com/felipeg86/Easyrun/wiki/Comunicaciones), por lo cual no se incluirá en este apartado, sin embargo se incluirán los archivos y métodos que se utilizaron para simular el correcto envío y recepción de la información hacia y desde el sistema de información.

El [main](https://github.com/felipeg86/Easyrun/blob/main/Micropython/Skeleton/Easyrun.py) esta construido básicamnte en dos etapas, la primera consta de una verificación de la lectura del carnet, a partir de la cual se realiza la comunicación con el sistema de información para obtener los datos de esta persona y verificar las condiciones para que se pueda realizar el préstamo. Si las condiciones se cumplen, se activa un ciclo que recorre los parqueaderos para verificar sí existe alguna bicicleta disponible y si es así, entrega dicha bicicleta a la persona, abriendo el candado y activando la interrupción, permitiendo que el resto de los procesos de la ESP32 continuen. La interrupción se activa de manera normal 3 veces para y sí la bicicleta no ha sido retirada en este plazo, el sistema retoma la bicicleta y toma el préstamo como fallido.

Por otro lado, si no se lee ninguno de los carnets, el sistema pasa automaticamente a un ciclo en el que revisa si una bicicleta nueva fue entregada al sistema, si esto es asi, cierra el candado y realiza el reporte al sistema de información. De igual modo se tienen interrupciones que verifican el estado de los botones de reporte de cada bicicleta y, cuando se da uno de los reportes, de inmediato se comunica esto al sistema de información.


Es de mencionar que para las pruebas del sistema, con el fin de hacer independientes estas del sistema de información, se contruyeron mensajes Json, que se enviarán al sistema de información y de igual modo, se buscó la manera de simular la recepción de mensajes.

```python
{
"iDcarnet" : "0x99dc293c",
"cedula" : "123456789",
"current_use" : "False",
"restricciones" : "False",
"user_type" : "Estudiante"
}
```
Utilizando el anterior código se logro simular la recepción de la información que provee el sistema de información, con lo cual se realizaron las respectivas pruebas; es de mencionar que en cambio de una de las condiciones, según el cambio, generaba un mensaje de alerta en el Display para el usuario, según el tipo de problema del mismo.

* Si la cédula es 0, se entendía que el usuario no estaba registrado y se generaba un aviso sobre esto.
* Si current_use es True, se entiende que el usuario pretendía pedir prestadas dos bicicletas, por lo que se le alertaba sobre esto.
* Si restricciones es True, se entiende que el usuario fue penalizado y no puede utilzar el sistema

