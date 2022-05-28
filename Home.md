# Mocap Suit (traje de captura de movimiento)


Los trajes de captura de movimiento son ampliamente usados en la industria de los videojuegos y de animaciones en 3D en el cine y en televisión.

La captura de movimiento es el proceso por el que los movimientos físicos de los actores se capturan con el fin de recrearlos después en modelos de personajes digitales. Esto permite a los actores proporcionar un movimiento realista a criaturas fantásticas generadas por ordenador, insuflándoles vida.[1]

### Algunos ejemplos:

![image](https://github.com/edcorreamo/Mocap/blob/main/imagenes/mocap%201%20Ejemplo.jpg)
[2]

![image](https://github.com/edcorreamo/Mocap/blob/main/imagenes/mocap%202%20Ejemplo.png) 
[3]

Nuestro proyecto de traje de captura de movimiento pretende ser usado para la industria de los videojuegos, sobre todo par a desarrolladoras independiente que desee incrementar sus capacidades en creación de animaciones en 3D.

## Objetivos
-	Fabricar un modelo de traje para animación de videojuegos ya que los productos encontrados actualmente en la industria son muy costosos
-	Integrar software y hardware con el traje.
-	Ayudar a diseñadores de videojuegos independientes en la implementación de sus proyectos.

## Alcance:
-	Articulación de diferentes giroscopios, para obtener una aproximación espacio temporal de las extremidades a capturar (Mínimo 1 extremidad).
-	Envío de información de forma inalámbrica para el respectivo análisis de información.
-	Uso de datos para obtener una captura más realista en software de diseño de videojuegos cómo Blender, Unity, Unreal engine o processing.


## Esquemático

## Esquema temporal

![](https://github.com/edcorreamo/Mocap/blob/main/imagenes/EsquematicoTempo.JPG "width=100")

## Regulador
En esta seccion se encuentra el regulador de tensión buscando obtener una salida de 3.3V, para este proposito se hizo uso del regulador AMS1117. Por otro lado se implemento un diodo LED que ayuda a verificar el momento en el que el circuito se energice, el diodo schottky 1N5819 nos ayuda a asegurar que la tensión que pase por el regulador en la entrada V1 no se devuelva a la tension de entrada USB, finalmente los condensadores... . 

![](https://github.com/edcorreamo/Mocap/blob/main/imagenes/Regulador.JPG "width=70")
A la salida del regulador se conecto un led que nos indica cuando el circuito se encuentre energizado, ya que la tensión de un led es de 1,6V y su corriente de peración es de 5mA la resistencia necesaria para su funcionamiento es de 330.

### LTspice
Con ayuda del IDE de LTspice diseñamos un pequeño cicuito y de este modo analizar la salida que se espera tener en este sistema, para este se usa un regulador LM317 con el cual se espera obtener un comportamiento similar con el AMS1117.

![](https://github.com/edcorreamo/Mocap/blob/main/imagenes/SimRegulador.JPG "width=40")

![](https://github.com/edcorreamo/Mocap/blob/main/imagenes/SimResultRegulador.JPG "width=70")

### ENABLE/BOOT
La tensión en el enable y el boot en un caso ideal se considera con valores de 0 y 1, sin embargo esta se encuentra en un umbral de funcionamiento, en donde el valor de cero puede tomar hasta un valor de 0.124 mientras que para el funcionamiento del enable se tomo desde un valor de 0.7 el cual se va representar con ayuda de un diodo led.
### Ltspice
La tensión de caida de un diodo esta dado por 0.7V y la corriente en el led es de 5mA, por otro lado la corriente en el enable del ESP32 es de 264uA.
![](https://github.com/edcorreamo/Mocap/blob/main/imagenes/ResistenciaEn.JPG "width=40")
![](https://github.com/edcorreamo/Mocap/blob/main/imagenes/CircEnable.JPG "width=40")



### ESP32-WROOM
![](https://github.com/edcorreamo/Mocap/blob/main/imagenes/esp32-wroom-pinout.png)



Para el desarrollo de este proyecto se hizo uso de un Soc ESP32-WROOM, debido a que representa una solucion ideal para suplir las necesidades de este proyecto. El Soc ESP32-WROOM entre otras cosas, posee un chip capaz de controlar multiplez sensores a la vez por medio de software y ademas cuenta tanto con modulo bluetooth como WIFI integrados, perimitiendo de esta manera la conxion inalambrica con otros dispositivos sin necesidad de un modulo complementario. 

Ahora, el proyecto se realizo teniendo en cuenta las condiciones de operacion y las limitaciones del ESP32-WROOM, este dispositivo debe ser alimentado idealmente con un voltaje de 3,3V o como maximo con un voltaje de 3,6V y puede entregar por sus pines de salida una corriente maxima de 1200mA. Ahora con respecto a sus diferesntes pines, la imagen anterior ilustra cada uno d ellos y sus particularidades.    

### MPU6050
![](https://github.com/edcorreamo/Mocap/blob/main/imagenes/Ejes%20MPU6050.jpg)

El MPU6050 es un sensor de movimiento, el cual cuenta tanto con un giroscopio como acelerómetro que le permite realizar mediciones muy precisas en 3 ejes (x,y,z).  Además,   este sensor cuenta con un conversor ADC de 16 bits, el cual convierte los datos censados por el módulo a un dominio digital, y realiza una comunicación I2C con el dispositivo de control.  También es necesario mencionar que este dispositivo cuenta con solo 2 diferentes direcciones I2C, 0x68 y 0x69, las cuales cambiarán dependiendo si el pin A0 del módulo está conectado a tierra o Vcc.  Por último, para un correcto uso de este módulo se tienen en cuenta las condiciones de operación proporcionadas por el datasheet del módulo, el cual indica que necesita un voltaje de entrada en el rango de  2,37 y 3,46 V de entrada y una corriente de entrada de al menos 3,9 mA. 




## Referencias:



[1] Autodesk.es. 2022. Mocap Software | Motion Capture | Tecnología Mocap | Autodesk. [online] Available at: <https://www.autodesk.es/solutions/motion-capture> [Accessed 28 May 2022].

[2]https://www.vfxvoice.com/wp-content/uploads/2019/05/PIX-1-mocapsuits_feature.jpg 

[3] https://www.researchgate.net/profile/Jacek-Hordyj/publication/283152771/figure/fig1/AS:669997391159296@1536751234023/Actor-wearing-suit-adjusted-for-optical-motion-capture-on-the-left-Virtual-model.png
