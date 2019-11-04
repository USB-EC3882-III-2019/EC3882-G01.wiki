# Osciloscopio Digital #
***

## Descripción ##
*** 
La primera parte del proyecto consiste en la creación de un osciloscopio digital empleando un sistema de Adquisición de señales analógicas la cual será procesada por el microcontrolador DEMOQE128 y mediante la utilización del Lenguaje de Programación de Processing se elaborará la interfaz gráfica para la visualización de las señales en tiempo real. 
![demoqe128](https://user-images.githubusercontent.com/55710626/66013029-9c00bf00-e497-11e9-8d8e-32e57fdd5e3d.jpg)
Figura N°1. Microcontrolador DEMOQE128.

## Objetivos ##
* Diseñar, simular y montar un sistema de adquisión y procesamiento de señales señales analogicas. 
* Implementar el microcontrolador DEMOQE128 y el entorno de programación de CodeWarrior para la adquision de la señal digital
* Acondicionamiento de un protocolo de comunicación que vincule el microcontrolador y la computadora.
* Elaborar y diseñar una interfaz gráfica que permita visualizar las señales en tiempo real que provienen del microcontrolador.

## Marco Teórico ##
***
### Osciloscopio
Es un dispositivo de medición electrónico para la representación gráfica de señales eléctricas que pueden variar en el tiempo. El cual presenta los valores de las señales eléctricas en forma de coordenadas en una pantalla, en la que normalmente el eje X (horizontal) representa tiempos y el eje Y (vertical) representa los niveles tensiones. La imagen así obtenida se denomina oscilograma. Los osciloscopios, clasificados según su funcionamiento interno, pueden ser tanto analógicos como digitales, siendo el resultado mostrado idéntico en cualquiera de los dos casos. Los osciloscopios comprueban y muestran las señales de tensión como formas de onda y como representaciones visuales de la variación de tensión en función del tiempo.

### Tarjeta de desarrollo DEMOQE
El DEMOQE128 es un sistema de desarrollo diseñado para la demostración, evaluación y depuración de Microcontroladores Freescale. Los circuitos integrados Multilink de P&E en los DEMOQE128 le permiten a su procesador ser depurado y programado vía USB desde la PC. Además puede ser alimentada con corriente mediante el cable USB. Además, la tarjeta contiene un analizador lógico y un puerto serial virtual mediante USB para ayudar a un desarrollo rápido. El DEMOQE128 incluye circuitería integrada Multilink, por lo tanto no se necesita ninguna herramienta BDM externa para depurar y programar el DEMO. Sólo se necesita conectar el DEMO a la PC para comenzar a desarrollar código para él. El DEMOQE128 viene con una edición especial de CodeWarrior Studio de "Freescale" para poder programar efectivamente en la tarjeta. Este programa será el usado en la Universidad Simón Bolívar para implementar códigos en la tarjeta de desarrollo. "CodeWarrior" ofrece capacidades de depuramiento y tecnología de programación basada en las mismas de "P&E", para los lenguajes "C", "C++" y "Ensamblador". Puede iniciarse un proyecto existente (con formato de archivo ".mpc") o crearse desde cero.

### Freescale Codewarrior
CodeWarrior es una herramienta basada en un entorno IDE (Integrated Development Environment). CodeWarrior integra edición de archivos, compilación optimizada, simulación de código, depuración y programación de diferentes dispositivos tales como el MPU, MCU, DSP, entre otros. Este programa trae la versatilidad de programar en lenguaje ensamblador, C, C++, e incluso permite combinaciones de código en los tres tipos mencionados. Una vez que la codificación este elaborada, se procederá a la depuración o debugear el proyecto, dicho proceso determinará si el código presenta algún error y además procederá al quemado en el microcontrolador.

### Processing
Es un lenguaje de programación y entorno de desarrollo integrado de código abierto basado en Java, de fácil utilización, y que sirve como medio para la enseñanza y producción de proyectos multimedia e interactivos de diseño digital. Al estar basado en Java hereda toda su funcionalidad, convirtiéndose en una herramienta fabulosa a la hora de encarar proyectos complejos y proyectos semi completos. Processing también permite a los usuarios crear sus propias clases de PApplet en la ventana. Esto permite que los tipos de datos complejos puedan incluir cualquier número de argumentos y evita las limitaciones al uso de tipos de datos estándar como int (entero), char (caracteres), float (número real) o color (RGB, hexadecimal ARGB). Al programar en Processing, todas las clases adicionales definidas serán tratadas como clases internas cuando el código se traduce en puro Java antes de compilar. Esto significa que el uso de variables estáticas y métodos de las clases está prohibido a menos que se indique específicamente a Processing qué quiere el código en modo puro Java.


## Funcionamiento ##
***
### Etapa de Adquisión

El Osciloscopio a ser implementado debe contar de un circuito de Adquisión para la lectura de las señales a ser estudiadas. Dicha etapa consta de cuatro canales (dos analógicos y dos digitales) los cuales cada uno tiene las protecciones adecuadas de manera de asegurar de que la señal que va a ser recibida por el DEMOQE128 para ser procesada, esté entre 0 V y 3 V y con ello garantizar la protección del equipo y que no vaya a modificar ningún valor de voltaje.

### Circuito regulador de 5Vols.

El circuito de acondicionamiento consta de un regulador de 5vols (integrado LM294OCT), el cual puede ser alimentado hasta un voltaje máximo es de 26Vols según el Datasheet de su fabricante. Su complementación es necesaria para la alimentación de los integrados LM324N y 74F04 que se encargan de tomar las señales de los canales analógicos y digitales, respectivamente, los cuales se alimentan con un VCC de 5V. A continuacion se muestra el esquematico del regulador LM294OCT.
![Esquematico LM294OCT](https://user-images.githubusercontent.com/55710626/66724955-3d720400-edfa-11e9-859a-4c38be6777a7.jpg)


A continuacion se anexa el diagrama circuital del regulador de 5Vols.
![](https://user-images.githubusercontent.com/55710626/66724992-a6597c00-edfa-11e9-80e2-d7209bbf3f9d.jpg)


Se utilizó como voltaje de entrada una fuente de 7 VDC tanto para la simulación como para el montaje real. El archivo para la simulación en Multisim 14 del circuito regulador puede obtenerse aquí. 
![prueba alimentacion regulada](https://user-images.githubusercontent.com/55710626/68093712-e8f8fc00-fe6e-11e9-9907-c56246858786.jpg)

### Canales Analógicos.
Para la adquisición de las señales analógicas se utilizó el circuito integrado el LM324N, del cual se obtienen dos de sus entradas y dos de sus salidas para obtener ambos canales analógicos. La configuración de este circuito consta de una doble protección dado por el divisor de voltaje entre las resistencias de 200Ω, 22kΩ y 200Ω, y un diodo BZX55C en cada una de las dos salidas del LM324N empleadas. Con esto se busca garantizar que las señales que se obtengan estén entre 0 y 3V, siendo 3V el mayor voltaje que pueden recibir las entradas del DEMOQE128 de manera de no dañarlo debido a alguna carga mayor a la que pueda soportar. A continuacion se muestra el esquematico del integrado LM324N:

![Esquematico LM324N](https://user-images.githubusercontent.com/55710626/66724970-6eeacf80-edfa-11e9-8204-b0c2cfbe2ba8.jpg)

A continuacion se anexa el diagrama circuital de los canales de adquision analogicos:

![canal analogico (diagrama circuital)](https://user-images.githubusercontent.com/55710626/66724912-90978700-edf9-11e9-927d-8ae25f9de4c6.jpg)

![circuito de protecciones (analogica)](https://user-images.githubusercontent.com/55710626/68094025-8efa3580-fe72-11e9-9507-31a6ccb8fd01.jpg)

### Canales digitales.
El integrado empleado para este segmento de adquisición consta del 74F04, el cual es una compuerta lógica. De dicho integrado se tomaron dos entradas y dos salidas. Al igual que el canal anterior se le colocó una doble protección a cada canal, dadas por el divisor de voltaje entre las resistencias 15kΩ, 22kΩ y la resistencia de 200Ω,y el diodo BZX55C para cada salida. El diodo se utiliza para garantizar que las señales que se obtenidas se encuentren entre los valores 0 y 3V, siendo 3V el mayor voltaje que pueden recibir las entradas del DEMOQE128 de manera de que sufra ningún daño debido a alguna carga mayor a la que pueda soportar. A continuacion se muestra el esquematico del integrado 74F04:

![Esquematico 74F04](https://user-images.githubusercontent.com/55710626/66724943-026fd080-edfa-11e9-98b7-f33fcaa7d133.jpg)

A continuacion se anexa el diagrama circuital de los canales de adquisión analógicos:

![canal digital (diagrama circuital)](https://user-images.githubusercontent.com/55710626/66724927-d3595f00-edf9-11e9-8ad8-8c525848ae01.jpg)

![circuito de protecciones (digital)](https://user-images.githubusercontent.com/55710626/68094002-4478b900-fe72-11e9-965a-399577b2392b.jpg)

## Protocolo de Comunicación (Empaquetado) ##
***
El Osciloscopio Digital a ser diseñado, debera recibir señales analógicas y digitales proveniente de un generación de funciones. Dichas señales deberan ser pasadas a traves del circuito de protecciones (etapa de acondicionamiento, conversion de nivel y proteccion de voltaje). Una vez pasadas por la etapa anterior serán procesadas por el DEMOQE, especificamente por la ADC del mismo, y serán enviadas por el puerto serial hacia la PC. Dicho protocolo de comunicación o empaquetado se emplea debido a que el microcontrolador envía paquetes de datos de un tamaño de 1 bytes u 8 bits, pero los datos de las señales obtenidas deben tener un tamaño por canal de 12 bits. Como requesito del proyecto, se utilizó un empaquetado o entramado de 5 bytes los cuales contendrálas data provenientes de los dos canales analogicos y dos digitales respectivamente. 

![empaquetado](https://user-images.githubusercontent.com/55710626/68095141-4bf18f80-fe7d-11e9-99d5-4a6c457cbd95.jpg)

Donde, D es la data digital 1, E es la data digital 2, X es el canal 1 e Y es el canal 2.
Se visualiza que en el byte B[1] se encontraran los bits (11-8) y en el B[2] estaran los 8 bits restantes (menos significativos), ambos del primer canal. De igual forma ocurre para los bytes B[3] y B[4] que contendrán la data del segundo canal.

Para empaquetar se ejecutarán las siguientes instrucciones:

Byte B[0]

Como sólo se desea mostrar únicamente los '1', 0xff ó 255(0b11111111). Se deberá realizar una operación OR entre el byte B[0] y el bit 0b11111111. Tenemos:

B[0]|=0b11111111, siendo equivalente a B[0]= B[0]|0b11111111

Byte B[1]

En este caso observamos que la forma es la siguiente 000DXXXX, siendo D la data digital y los equis X los últimos 4 bits de la medición del canal 1. Además, el carácter Valor[1], contiene los datos del canal 1, por lo que se debe realizar una operación OR para poder agregarlos a B[1]. Luego, tenemos:

B[1]=Valor[1]

Ahora se debe agregarle el digital D, ya que dicho valor como es digital, se encontrará entre '0' y '1', en este caso se utilizará un condicional. Si el digital D posee un valor igual a la unidad, entonces se realizará un OR con el B[1] y con un byte que tenga un 1 en el bit 5 (es decir, 0b00010000), de dicha manera se agregará el valor '1' al valor del B[1] ubicada en la 5ta posición. En caso que haya sido un '0' no se realiza ninguna operación. De dicha manera se obtendrá el B[1].

Byte B[2]

En este caso, el valor[0] contiene la información que se desea colocar así que se realizará directamente un OR con B[2].

B[2]|=Valor[0].

Para los bytes B[3] y B[4] se realizarán las mismas operaciones, utilizando el Valor2.

A continuación se muestra la codificación utilizada para el empaquetado en codewarrior. 
https://github.com/USB-EC3882-III-2019/EC3882-G01/blob/master/firmware/main.c
https://github.com/USB-EC3882-III-2019/EC3882-G01/blob/master/firmware/proyecto1/Events.c

## Interfaz Grafica (Processing) ##
***
Para el diseño y la elaboración de la interfaz gráfica, se utilizó la herramienta de processing. La interfaz elaborada cuenta con 4 botones redondeados (2 canales analógicos y 2 digitales) y 4 botones en forma de elipse (voltios por división de los 2 canales analógicos y los 2 digitales). Además cuenta con un botón circular (time/divisón) el cual cambia la escala de tiempo. Así mismo se elaboró un pantalla cuadriculada para la graficación de las señales a ser observadas. Además dicha codificación cuenta con  desentramado o desempaquetado, el cual decodificará la data obtenida por el puerto srial. Una de las ventajas que contiene este osciloscopio, es que permite que los cuatro canales (2 analógicos y 2 digitales) puedan visualizarse simultáneamente. Cabe destacar que en a parte inferior de la pantalla se muestran los canalesque se encuentran activados y la escala de cada uno de ellos. A continuación se muestra el código en processing que se elaboró.

https://github.com/USB-EC3882-III-2019/EC3882-G01/blob/master/firmware/proyecto1/osciloscopioDigital_Proyectos2VR.pde


## Resultados Experimentales ##
***
### Digitales

![salida entrada analogica](https://user-images.githubusercontent.com/55710626/68094332-b7376380-fe75-11e9-9aa5-4c24d7834a97.jpg)

* Para 10Hz

![prueba osciloscopio real 10Hz](https://user-images.githubusercontent.com/55710626/68076218-33537d80-fd88-11e9-9d40-2e1cb9beeb87.jpg)
![prueba osciloscopio processing 10Hz](https://user-images.githubusercontent.com/55710626/68075945-179aa800-fd85-11e9-96b6-712521e9f0e3.jpg)

* Para 50Hz

![prueba osciloscopio real 50Hz](https://user-images.githubusercontent.com/55710626/68076342-b88b6200-fd89-11e9-8ea4-5c3381790e7e.jpg)
![prueba osciloscopio processing 50Hz](https://user-images.githubusercontent.com/55710626/68075989-968fe080-fd85-11e9-992b-86a6595984e8.jpg)

* Para 100Hz

![prueba osciloscopio real 100Hz](https://user-images.githubusercontent.com/55710626/68076354-e96b9700-fd89-11e9-8641-82f638129345.jpg)
![prueba osciloscopio processing 100Hz](https://user-images.githubusercontent.com/55710626/68076000-c6d77f00-fd85-11e9-8d32-d13dc6650322.jpg)

*Para 200Hz

![prueba osciloscopio real 200Hz](https://user-images.githubusercontent.com/55710626/68076366-115afa80-fd8a-11e9-8645-cc085ef86360.jpg)
![prueba osciloscopio processing 200Hz](https://user-images.githubusercontent.com/55710626/68076016-f25a6980-fd85-11e9-9932-067cf44de47d.jpg)

* Para 500Hz

![prueba osciloscopio real 500Hz](https://user-images.githubusercontent.com/55710626/68076384-3c454e80-fd8a-11e9-8060-823e9b0db7c1.jpg)
![prueba osciloscopio processing 500Hz](https://user-images.githubusercontent.com/55710626/68076057-7c0a3700-fd86-11e9-925b-e61f0fcd0307.jpg)
![prueba osciloscopio processing 500Hz (1)](https://user-images.githubusercontent.com/55710626/68076043-567d2d80-fd86-11e9-8101-5740eb4a9451.jpg)

*Para 1000Hz

![prueba osciloscopio real 1000Hz](https://user-images.githubusercontent.com/55710626/68076408-6e56b080-fd8a-11e9-8ea0-6aaecfe69f10.jpg)
![prueba osciloscopio processing 1000Hz (1)](https://user-images.githubusercontent.com/55710626/68076071-9cd28c80-fd86-11e9-8932-e3367e846195.jpg)
![prueba osciloscopio processing 1000Hz (2)](https://user-images.githubusercontent.com/55710626/68076079-ba075b00-fd86-11e9-8782-8c8e31451d51.jpg)
![prueba osciloscopio processing 1000Hz (3)](https://user-images.githubusercontent.com/55710626/68076090-e4591880-fd86-11e9-8364-63f97a6db8b6.jpg)
![prueba osciloscopio processing 1000Hz (4)](https://user-images.githubusercontent.com/55710626/68076103-05216e00-fd87-11e9-8a03-2a1c03e6af9c.jpg)

*Para 10kHz

![prueba osciloscopio real 10kHz](https://user-images.githubusercontent.com/55710626/68076283-1a979780-fd89-11e9-9290-26a850f0c566.jpg)
![prueba osciloscopio processing 10kHz](https://user-images.githubusercontent.com/55710626/68075962-487add00-fd85-11e9-8e30-3876da45d488.jpg)

*Para 30kHz

![prueba osciloscopio real 30kHz](https://user-images.githubusercontent.com/55710626/68076327-867a0000-fd89-11e9-8fa8-f1ef9cef65de.jpg)
![Prueba osciloscopio processing 30kHz](https://user-images.githubusercontent.com/55710626/68075982-6f391380-fd85-11e9-9653-619cb53a6aa9.jpg)


### Digitales

*Para 35Hz

![prueba osciloscopio real digital 35Hz](https://user-images.githubusercontent.com/55710626/68076422-91816000-fd8a-11e9-8ee4-eaa238b52ffc.jpg)
![prueba osciloscopio processing digital 35Hz (1)](https://user-images.githubusercontent.com/55710626/68076125-2f732b80-fd87-11e9-919b-a62189b9775b.jpg)
![prueba osciloscopio processing digital 35Hz (2)](https://user-images.githubusercontent.com/55710626/68076142-53cf0800-fd87-11e9-899c-ea87bd550947.jpg)

* Para 60Hz

![prueba osciloscopio real digital 60Hz](https://user-images.githubusercontent.com/55710626/68076452-fc329b80-fd8a-11e9-957a-fe3dcd9ef467.jpg)
![prueba osciloscopio real digital 60 Hz (1)](https://user-images.githubusercontent.com/55710626/68076446-cee5ed80-fd8a-11e9-8118-4fa5e64b868a.jpg)
![prueba osciloscopio processing digital 60Hz](https://user-images.githubusercontent.com/55710626/68076162-8416a680-fd87-11e9-9c3e-ea621f7c9bc7.jpg)


*Para 400Hz

![prueba osciloscopio processing digital 400Hz](https://user-images.githubusercontent.com/55710626/68076176-b32d1800-fd87-11e9-8639-6fc3b2425aa7.jpg)

*Para 500Hz

![prueba osciloscopio processing digital 500Hz](https://user-images.githubusercontent.com/55710626/68076198-e2438980-fd87-11e9-93ff-c38f33f50805.jpg)
 
## Conclusiones
***

Se observa que para señales de baja frecuencia, se muestra en el osciloscopio elaborado en processing una gran similaridad de la señal practicamente la misma, pero ahora al incrementar la frecuencia se visualiza que a partir de 500Hz comienza a ocurrir distoción de la misma. Esto ocurre debido a que para menor frecuencia se pueden tomar mayores valores de muestras para la graficación de la señal, entonces al incrementar la frecuencia se toman menos muestras y por ende no existe una gran precisión para la graficación de la señaL. En el caso del canal analógico (onda sinusoidal) a 1000Hz se visualiza una envolvente, la cual ocurre por el mismo efecto descrito anteriormente. Cabe destacar que para altas frecuencia (a partir de 1000Hz) se pueden observar envolventes, pero también para ciertas frecuencia se puede visualizar señales sinusoidales sin envolventes, un ejemplo de ello es para la frecuencia de 10kHz la cual se muestra una sinusoidal sin envolvente de baja frecuencia. Lo anterior se traduce en que un señal de alta frecuencia se puede visualizar como una señal de baja frecuencia. Seguidamente para 30kHz se visualiza nuevamente la envolvente, la cual ocurre por todos los efectos mostrados anteriormente.

En el caso de los canales digitales, al aumentar la frecuencias, las señales cuadradas se visualizan como especies de rombos, esto ocurre porque el número de muestras obtenidas no es suficiente haciendo que la señal no sea lo suficientemente precisa ocasionando que se visualicen como un rombo.

Una forma de solucionar este inconveniente es mediante a utilización de un filtro Antialiasing el cual se implementará para la segunda fase del proyecto.