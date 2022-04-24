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


## Montaje Arduino
Tras haber realizado las conexiones del ordenador al Arduino, procedemos a realizar el montaje en nuestra placa. Esta consistirá en un pulsador, que al haber sido accionado, encenderá una de las Leds. Esto supone el turno del primer jugador. 

![IMGmontaje1LED](https://github.com/aigora/twA109_2122-juego_ajedrez/blob/master/Imagenes/Montaje1Led.jpeg)

Como vemos, el pulsador se alimenta de la corriente cuando se activa y encenderá el LED cuando el botón se haya apretado. Posteriormente, cuando se vuelva a dar al botón, se apagará. Es muy importante el uso de resistencias para el pulsador y el LED puesto que si no se utilizasen, el LED acabaría fundiéndose. 

Cuando el jugador apague su botón, el otro jugador accionará el suyo y dará comienzo el turno del jugador 2.  

![IMG2LEDs](https://github.com/aigora/twA109_2122-juego_ajedrez/blob/master/Imagenes/montaje2Leds2Pulsadores_nueva_version.jpeg)

El código que necesitaremos será el siguiente: 

int PULSADOR1 = 3;

int PULSADOR2 = 5;

int LED1 = 2;

int LED2 = 4;

int estado1 = LOW;

int estado2 = LOW;

void setup()

{

  pinMode(PULSADOR1, INPUT);

  pinMode(PULSADOR2, INPUT);

  pinMode(LED1, OUTPUT);

  pinMode(LED2, OUTPUT);


  digitalWrite (LED1, LOW);

  digitalWrite (LED2, LOW);


}

void loop()

{

  do {

  estado1 = digitalRead(PULSADOR1); 

  estado2 = digitalRead(PULSADOR2);
 

  }while(estado1 == LOW && estado2 == LOW);
  

  if ( estado1 == HIGH )
  {

    digitalWrite(LED1, !digitalRead(LED1));  
    
  }
         

  if ( estado2 == HIGH )
  {

    digitalWrite(LED2, !digitalRead(LED2)); 
     
  }    

  //comprobar pulsaciones largas   
   
   do 
  {

  estado1 = digitalRead(PULSADOR1); 

  estado2 = digitalRead(PULSADOR2); 


  }while(estado1 == HIGH || estado2 == HIGH);       
        
}


Como podemos observar, cada indicador o actuador va conectado a uno de los pins digitales del Arduino, para que se pueda declarar en el código.  