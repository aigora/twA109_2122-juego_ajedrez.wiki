# JUEGO DE AJEDREZ
Para el informe del trabajo, pinche [aquí](https://github.com/aigora/twA109_2122-juego_ajedrez/wiki/INFORME).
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

Hay distintos tipos de LEDs en Arduino, pero utilizaremos 3 de distinto color para su perfecta diferenciación.


## MONTAJE ARDUINO
Tras haber realizado las conexiones del ordenador al Arduino, procedemos a realizar el montaje en nuestra placa. Esta consistirá en un pulsador, 3 Leds y cables. Además, utilizaremos 4 resistencias de 300 Ohmios, una para cada Led y otra para el pulsador. Es muy importante el uso de resistencias para el pulsador y el LED puesto que, si no se utilizasen, el LED acabaría fundiéndose. Por otra parte, cada indicador o actuador va conectado a uno de los pins digitales del Arduino, para que se pueda declarar en el código.

![IMGmontaje_1puls_2Leds](https://github.com/aigora/twA109_2122-juego_ajedrez/blob/master/Imagenes/1puls_2leds_v1.png)

Al estar conectado con el programa en Visual, deberá recibir una señal para comprobar el turno del jugador. En este caso, el jugador debe pulsar el botón al finalizar su turno. Cuando comienza el programa, se pulsará el botón y se encenderá la luz del jugador 1, indicando que es su turno. Cuando finalice su movimiento, el jugador 1 presionará de nuevo el botón, se apagará el led del jugador 1 y se iluminará el led del jugador 2, y cuando acabe su jugada volverá a presionar el botón, se apagará el led 2 y se encenderá el led 1, y así hasta que se acaba el juego, en donde se iluminará el 3º led.    

El código que necesitaremos será el siguiente (Esta NO es la versión final)


int PULSADOR = 3;

int LED1=2;

int LED2=4;

int estado1=LOW;

int estado2=LOW;


void setup()  {

  pinMode(PULSADOR,INPUT);

  pinMode(LED1, OUTPUT);

  pinMode(LED2,OUTPUT);

  digitalWrite(LED1, LOW);

  digitalWrite(LED2, LOW);

}


void loop()  {

 
  while(digitalRead(PULSADOR)==LOW);

  estado1 = digitalRead(LED1);

  digitalWrite(LED1, !estado1);

  estado2 = digitalRead(LED2);

  digitalWrite(LED2, !estado2);

  while(digitalRead(PULSADOR)==HIGH);

}



  