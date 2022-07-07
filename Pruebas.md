# Pruebas

# Prueba 1. Obtención de datos a partir de los sensores MPU6050

## Montaje
Para el mosntaje de estas dos pruebas, se hizo uso de 4 sensores MPU6050, conectados de tal manera que haya 1 bus I2C por cada par de sensores, y cambiando la direccion de unos sensores energizando el pin A0. 




![image](https://github.com/edcorreamo/Mocap/blob/main/imagenes/Montaje.jpg)
## Resultados obtenidos
El objetivo de esta primera prueba fue verificar el correcto funcionamiento de cada bus I2C, asi como de la correcta optencion de datos de parte de los sensores MPU6050, obteniendo asi los resultados mostrados a continuación.

![image](https://github.com/edcorreamo/Mocap/blob/main/imagenes/P1_resultados.JPG)

# Prueba 2. Obtención de datos a partir de los sensores MPU6050 y comunicación por medio de BLE con dispositivo externo.

Para esta prueba, el montaje es exactamente igual al de la prueba 1.

## Datos obtenidos y enviados desde el computador
A diferencia de la prueba anterior, en esta solo nos intereso obtener los datos correspondientes a la posición de X,Y,Z proporcionada por los sensores.



![image](https://github.com/edcorreamo/Mocap/blob/main/imagenes/PC.JPG)

## Datos recibidos por BLE en dispositivo externo (Celular)
Como se puede observar, los datos mostrados en la imagen anterior correnpodiente a la ventana de escritorio han sido enviados por medio de BLE al dispositivo externo, el cual es un celular para esta prueba. 



![image](https://github.com/edcorreamo/Mocap/blob/main/imagenes/bl_prueba.jpg)

![image](https://github.com/edcorreamo/Mocap/blob/main/imagenes/placa.PNG)

*Video Link* 

https://www.youtube.com/watch?v=ZdM53dajeTk