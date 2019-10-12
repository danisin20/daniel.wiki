# Resumen
En este primer wiki, veremos como hacer parpadear un led, con lo cual pudimos aprender lo básico de la robotica, mediante la placa arduino.

***

# 1. Elementos y Preguntas formuladas en el laboratorio.
* Led.
"Light Emitting Diode" o diodo emisor de luz. es un diodo hecho de un material semiconductor, el cual tiene dos terminales (union p-n) que emite luz cuando esta activado. el color de la luz dependera netamente de que material este hecho el semiconductor.​

* Funcionamiento del led.
Primero debemos entender que un diodo permite el paso de corriente solo en una dirección. el led consta de dos materiales semiconductores, uno con carga positiva y otro con carga negativa (ejemplo: fosforo + y nitrogeno -), ambos materiales se unen para formar el diodo, cuando entre estos dos se hace pasar una corriente, se combinan sus cargas, pero para ser combinadas, el electrón (carga negativa) debe perder energía. la energía perdida por el electrón se libera en forma de foton (la luz). la cantidad de energía liberada (dependiente de los materiales utilizados) determinará el color de la luz emitida. 

* Potencia de funcionamiento del led
la potencia de funcionamiento esta relacionada con cuanta energía se requiere para mover a los electrones desde el ánodo a cátodo. esta potencia varia con respecto a los materiales semiconductores utilizados y por ende, del color que generan; lo común de los rangos es 1,7 [Volts] (led rojo) a 4,6-4,8 [Volts] (led azul)

* Calculo de la potencia de funcionamiento
El calculo de esta potencia es básico y viene de la ecuación planteada en la Ley de Ohm.
V = I x R
con la que determinamos la intensidad de corriente. luego la evaluamos en la siguiente ecuación

 Potencia=Voltaje(V)*Corriente(I)
donde:
Potencia: Es la potencia que consume el LED.
Voltaje: Depende del color del LED.
Corriente: Es la corriente que pasa por el dispositivo, en este caso Arduino UNO, está definida de fábrica a 1 [Ampere].

* Potenciometro
es una resistencia variable, la cual puede ser aumentada o disminuida mediante un apéndice, consta de un cursor y tres terminales y se comporta como un divisor de tensión, pasando directamente la corriente sobrante a la "tierra". 

* Velocidad de reloj
Al estar trabajando con dispositivos basados en microprocesadores, se observa que poseen en ellas un "oscilador" nombrado por el profesor, el cual permita llevar el tiempo de ejecución de un proyecto o tarea. En este caso, especifico utilizamos las placas de la compañía Arduino, la cual presenta osciladores o temporizadores de cuarzo, estos varian entre los 8[MHz] hasta los 84[MHz]. 

***
# 2. Programas
* Blink 
A continuacion serán presentados los distintos programas utilizados para generar los parpadeos o "blink" del led, estos programas se encuentran codificados en los ejemplos del programa Arduino. en este caso especifico trabajamos con el parpadeo de el pin 13. 


CASO 1. PARPADEO DEL LED VARIANDO LOS TIEMPOS DE APAGADO Y ENCENDIDO
para este caso, solo variamos el tiempo de apagado y encendido, el cual se aplica directamente en el comando "delay".
https://github.com/danisin20/daniel/blob/master/caso1

 void setup() 

{

 pinMode(13, OUTPUT); > Pin 13 como una salida

}

void loop() 

{

 digitalWrite(13, HIGH); > Enciende el led a un voltaje HIGH, valor=255

 delay(1000); > Tiempo en milisegundos = 1 seg

 digitalWrite(13, LOW); > Apaga el led a un voltaje LOW, valor=0

 delay(5000); > Tiempo en milisegundos = 5 segundos

}



CASO 2. PARPADEO DEL LED VARIANDO LA INTENSIDAD
en este caso se requiere manejar el uso de ciclos, entendiendo que se requiere aumentar la intensidad del led después de finalizado un ciclo (encendido y apagado).
https://github.com/danisin20/daniel/blob/master/caso2

int i; > Declarar variable entera i

void setup() 

{ 
 
pinMode(13, OUTPUT); > Configura el pin 13 como una salida

}

void loop() 

{

 for(i=1;i<255;i++)

 {

  digitalWrite(13, i); > Enciende el led a un voltaje i=1 y aumenta hasta 255

  delay(5); > Tiempo en milisegundos entre cada iteracion

 }

 delay(1000); > Tiempo en milisegundos = 1 segundo

 digitalWrite(13, LOW); > Apaga el led a un voltaje LOW, valor=0

 for(i=255;i>0;i--)

 {

  digitalWrite(13, LOW); > Disminuye intensidad desde i=255 hasta i=0

  delay(5); > Tiempo en milisegundos entre cada iteracion

 }

 delay(5000); > Tiempo en milisegundos = 5 segundos

}



CASO 3. VARIACION EN EL TIEMPO DE ENCENDIDO Y APAGADO, VARIANDO A SU VEZ LA INTENSIDAD DEL LED
Para este caso se requiere un potenciometro y aplicar ciclos, de manera que podamos variar la intencidad de corriente que circula por el led, a la vez de ir acelerando el parpadeo.
https://github.com/danisin20/daniel/blob/master/caso3

int i; > Declarar variable entera i

int pushButton = 2; > Declarar variable entera pushButton

void setup() 

{

 pinMode(13, OUTPUT); > Configura el pin 13 como una salida

 Serial.begin(9600); > Inicia comunicacion a 9600 bits por segundo

 pinMode(pushButton, INPUT); > Configura el pin pushButton como una entrada

}

 void loop() 

{

 for(i=1;i<255;i++)

 {

  digitalWrite(13, i); > Enciende el led a un voltaje i=1 y aumenta hasta 255

  int buttonState = digitalRead(pushButton); > Lee el pin de entrada

  Serial.println(buttonState); > Muestra la lectura en el monitor serie

  delay(5); > Tiempo en milisegundos entre cada iteracion

 }

 delay(1000); > Tiempo en milisegundos = 1 segundo

 digitalWrite(13, LOW); > Apaga el led a un voltaje LOW, valor=0

 for(i=255;i>0;i--)

 {

  digitalWrite(13, LOW); > Disminuye intensidad desde i=255 hasta i=0

  int buttonState = digitalRead(pushButton); > Lee el pin de entrada

  Serial.println(buttonState); > Muestra la lectura en el monitor serie

  delay(5); > Tiempo en milisegundos entre cada iteracion

 }

 delay(5000); > Tiempo en milisegundos = 5 segundos

}


# 3. Circuito eléctrico.
https://drive.google.com/file/d/1zuWXjjdBedr4-y2Wm7y7D-5k2CMJ4kDY/view?usp=sharing


