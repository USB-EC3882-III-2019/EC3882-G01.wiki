# Anteproyecto. Primera Parte. Osciloscopio Digital. #

## Descripción ## 
La primera parte del proyecto consiste en la creación de un osciloscopio digital empleando un sistema de Adquisición de señales analógicas la cual sera procesada por el microcontrolador DEMOQE128 y mediante la utilización del Lenguaje de Programación de Processing se elaborará la interfaz grafica para la visualización de las señales en tiempo real. 
![demoqe128](https://user-images.githubusercontent.com/55710626/66013029-9c00bf00-e497-11e9-8d8e-32e57fdd5e3d.jpg)
Figura N°1. Microcontrolador DEMOQE128.

## Objetivos ##
* Diseñar, simular y montar un sistema de adquisión y procesamiento de señales señales analogicas. 
* Implementar el microcontrolador DEMOQE128 y el entorno de programación de CodeWarrior para la adquision de la señal digital
* Acondicionamiento de un protocolo de comunicación que vincule el microcontrolador y la computadora.
* Elaborar y diseñar una interfaz gráfica que permita visualizar las señales en tiempo real que provienen del microcontrolador.

## Diagrama de Bloques ##

![diagrama de flujos](https://user-images.githubusercontent.com/55710626/66068227-3524e980-e51b-11e9-84ed-bf33626a4c22.jpg)
Esquema N°1. Diagrama de Flujo.
![Diagrama del Sistema de Adquisión de señales a implementar](https://user-images.githubusercontent.com/55710626/66013722-42e65a80-e49a-11e9-870e-04e74df95e55.jpg)

Figura N°2. Diagrama del Sistema de Adquisión de señales a implementar.


Para la parte de firmware en la Adquision de señales, se utilizara el microcontrolador DEMOQE128 y
la programación a implementar será en lenguaje C, en entorno CodeWarrior con Processor Expert de Metrowerk. 
Versión 10.x. En la parte de Hardware de la Adquisión de datos se implementará una configuración circuital
utilizando el integrado LM324N para los canales analógicos y el 74F04 para los canales Digitales. Para la 
alimentación del circuito se implementará una fuente regulada de 5Vols utilizando el transistor LM29OCT.

![Entorno de visualización CodeWarrior](https://user-images.githubusercontent.com/55710626/66013581-c0f63180-e499-11e9-8538-847d4017574a.jpg)

Figura N°3. Entorno de visualización CodeWarrior.


Por otro lado, una vez obtenidas las señales y procesadas por DEMOQE128, las mismas deberán ser visualizadas en tiempo real a través de una interfaz grafica, la misma será elaborada haciendo uso del programa Processing el cual se encuentra basado en el lenguaje de Programación de Java.

![Entorno de visualización de Processing](https://user-images.githubusercontent.com/55710626/66013796-84770580-e49a-11e9-8d71-0c765d677b45.jpg)

Figura N°4. Entorno de visualización de Processing.

## Materiales ##
La Parte del Hardware para el canal de Adquisión (dos digitales y dos analógicos), se utilizarán los siguientes componentes.
![Componentes de los canales de Adquisión](https://user-images.githubusercontent.com/55710626/66013867-dae44400-e49a-11e9-90ae-ed285499a99b.jpg)

Tabla N°1. Componentes de los canales de Adquisión.

![Componentes de la fuente regulada de 5vols](https://user-images.githubusercontent.com/55710626/66013972-17b03b00-e49b-11e9-9673-ae108a4f4b74.jpg)

Tabla N°2. Componentes de la fuente regulada de 5vols.

![Componentes suministrados en el laboratorio y DEMOQE128](https://user-images.githubusercontent.com/55710626/66014032-580fb900-e49b-11e9-89bc-ff508fca7e04.jpg)

Figura N°5. Componentes suministrados en el laboratorio y DEMOQE128.

![Esquemático de la Adquisión de Canales Analógicos](https://user-images.githubusercontent.com/55710626/66014132-ad4bca80-e49b-11e9-8ab1-305427f46fb7.jpg)

Figura N°6. Esquemático de la Adquisión de Canales Analógicos.

![Esquemático de la Adquisión de Canales Digitales](https://user-images.githubusercontent.com/55710626/66014207-f26ffc80-e49b-11e9-837c-0cab8dd0f54a.jpg)

Figura N°7. Esquemático de la Adquisión de Canales Digitales.

![Datasheets integrados LM324N y 74F04](https://user-images.githubusercontent.com/55710626/66014301-55fa2a00-e49c-11e9-817f-cc8f6c8649fa.jpg)

Figura N°8. Datasheets integrados LM324N y 74F04.

![Esquemático circuital de la fuente regulada de 5vols](https://user-images.githubusercontent.com/55710626/66014359-a5d8f100-e49c-11e9-8ccd-2239a864cf9f.jpg)

Figura N°9. Esquemático circuital de la fuente regulada de 5vols.

## Avance Firmware ##
Para estudiar y aprender acerca del Firmware de la programación del DEMOQE128 en CodeWarrior se elaboró un código de prueba básico y sencillo. En este caso encender y apagar los leds que se encuentran en los pines PTCs. En el Link mostrado a continuación se observan os códigos utilizados.

https://github.com/USB-EC3882-III-2019/EC3882-G01/blob/master/firmware/main.c
https://github.com/USB-EC3882-III-2019/EC3882-G01/blob/master/firmware/Events.h
https://github.com/USB-EC3882-III-2019/EC3882-G01/blob/master/firmware/Events.c

