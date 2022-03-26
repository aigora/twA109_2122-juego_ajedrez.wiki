# JUEGO DE AJEDREZ
## Identificación de sensores, actuadores e indicadores
Es importante conocer que elementos utilizaremos para cumplir los objetivos del trabajo y sus funcionalidades. Para nuestro trabajo, utilizaremos:

* Placa Base de Arduino
* Pulsador
* 3 Leds

#### 1. ARDUINO
Arduino es un dispositivo programable de hardware basada en un microcontrolador que sirve para grabar instrucciones. En este trabajo conectaremos nuestro periférico principal que será un pulsador.

![IMGarduino](https://github.com/aigora/twA109_2122-juego_ajedrez/blob/master/Imagenes/arduino.jpg)

#### 2. PULSADOR
Un pulsador o botón es un periférico que se conecta en la entrada de la placa base. Su principal función es que permite el paso de la intensidad cuando es pulsado. Una vez que se deja de presionar, vuelve a su posición inicial. 

![IMGpulsador](https://github.com/aigora/twA109_2122-juego_ajedrez/blob/master/Imagenes/pulsador.jpg)

Al trabajar con pulsadores trabajamos con señales digitales, no analógicas. Eso significa que la información que va a recibir la placa solo podrá tener dos estados, esto es “sí/no”, “HIGH/LOW”, “1/0”, “5V/0V”, “encendido o apagado”.

#### 3. LEDS
Un LED es un diodo que emite luz al ser atravesado por la corriente eléctrica. Lo principal para hacer funcionar un LED es calcular el valor de la resistencia necesaria. Para calcular el valor de tensión necesaria para alimentar un LED necesitamos conectar 3 parámetros: la tensión de alimentación (Vcc), la tensión de polarización directa del LED (Vd) y la corriente nominal del LED (In)

![IMGled](https://github.com/aigora/twA109_2122-juego_ajedrez/blob/master/Imagenes/leds.jpg)

La patilla mas larga es la positiva, mientras que la mas corta, la negativa.

Hay distintos tipos de LEDs en Arduino, pero utilizaremos 3 de disitinto color para su perfecta diferenciación.
