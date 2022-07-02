La realizacion del proyecto como se ha mencionado incluye diferentes partes funcionales; inicialmente y como se ha mencionado, se creó la PCB, que incluye todo el hardware necesario para el funcionamiento del proyecto y a partir del cual no solo se lee información del exterior, sino que se escribe también a partir de los motores y la pantalla por ejemplo. Al tener la placa y luego de la tarea de soldado que se requiere para tener conectados propiamente todos los componentes, se comenzo con la creacion del codigo basados en el diagrama de flujo del proyecto, el cual permitió ver las distintas partes en que debería realizarse el código, para de este modo tener un software robusto y que permitiera un funcionamiento correcto del sistema.

Dentro del software que compete a nuestro sistema, se tienen algunas partes bien diferenciadas, las cuales se mencionan a continuación.

# Interrupciones

Las interrupciones dentro del codigo creado son variadas, sin embargo en general son de dos tipos, internas que se manejan a partir de timers, y externas que son basadas en flancos de subida o bajada del pin en el cual se quiere detectar la señal.

## Interrupciones Externas

`Danos_Bike_1 = machine.Pin(25, machine.Pin.IN, machine.Pin.PULL_DOWN)`  
`Danos_Bike_1.irq(trigger=machine.Pin.IRQ_FALLING, handler=Reporte_bike_1)`

## Interrupciones Internas

`timer_1 = machine.Timer(0)`  
`timer_1.init(period=10000, mode=machine.Timer.PERIODIC, callback=Interrupt_T1)`  
`timer_1.deinit()`  

