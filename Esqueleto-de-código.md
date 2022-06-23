La realizacion del proyecto como se ha mencionado incñuye diferentes partes funcionales; inicialmente y como se ha mencionado, se creò la PCB, que incluye todo el hardware necesario para el funcionamiento del proyecto y a partir del cual no solo se lee informaciòn del exterior, sino que se escribe tambièn a partir de los motores y la pantalla por ejemplo. Al tener la placa y luego de la tarea de soldado que se requiere para tener conectado propiamente todo, se comenzo con la creacion del codigo basados en el diagrama de flujo del proyecto, el cual permitiò ver las distintas partes en que deberìa realizarse el còdigo, para de este modo tener un software robusto y que permitiera un funcionamiento correcto del sistema.

Dentro del software que compete a nuestro sistema, se tienen algunas partes bien diferenciadas, las cuales se mencionan a continuaciòn.

# Interrupciones

Las interrupciones dentro del codigo creado son variadas, sin embargo en general son de dos tipos, internas que se manejan a partir de timers, y externas que son basadas en flancos de subida o bajada del pin en el cual se quiere detectar la señal.

## Interrupciones Externas

`Danos_Bike_1 = machine.Pin(25, machine.Pin.IN, machine.Pin.PULL_DOWN)`  
`Danos_Bike_1.irq(trigger=machine.Pin.IRQ_FALLING, handler=Reporte_bike_1)`

## Interrupciones Internas

`timer_1 = machine.Timer(0)`  
`timer_1.init(period=10000, mode=machine.Timer.PERIODIC, callback=Interrupt_T1)`  
`timer_1.deinit()`  

