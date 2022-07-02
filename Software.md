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


# Interrupciones

Las interrupciones dentro del codigo creado son variadas, sin embargo en general son de dos tipos, internas que se manejan a partir de timers, y externas que son basadas en flancos de subida o bajada del pin en el cual se quiere detectar la señal.

## Interrupciones Externas

*** Poner nombre de las interrupciones en el código y de manera general que se hace en ellas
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
