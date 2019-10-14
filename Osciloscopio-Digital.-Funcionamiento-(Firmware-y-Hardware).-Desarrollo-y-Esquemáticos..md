# Funcionamiento
## Canal de Adquision

El Osciloscopio a ser implementado debe contar de un circuito de Adquisión para la lectura de las señales a ser estudiadas. Dicha etapa consta de cuatro canales (dos analógicos y dos digitales) los cuales cada uno tiene las protecciones adecuadas de manera de asegurar de que la señal que va a ser recibida por el DEMOQE128 para ser procesada, esté entre 0 V y 3 V y con ello garantizar la protección del equipo y que no vaya a modificar ningún valor de voltaje.

### Circuito regulador de 5Vols.

El circuito de acondicionamiento consta de un regulador de 5vols (integrado LM294OCT), el cual puede ser alimentado hasta un voltaje máximo es de 26Vols según el Datasheet de su fabricante. Su complementación es necesaria para la alimentación de los integrados LM324N y 74F04 que se encargan de tomar las señales de los canales analógicos y digitales, respectivamente, los cuales se alimentan con un VCC de 5V. 

A continuacion se muestra el esquematico del regulador LM294OCT.
A continuacion se anexa el diagrama circuital del regulador de 5Vols.

Se utilizó como voltaje de entrada una fuente de 7 VDC tanto para la simulación como para el montaje real. El archivo para la simulación en Multisim 14 del circuito regulador puede obtenerse aquí. 

### Canales Analogicos.
Para la adquisición de las señales analógicas se utilizó el circuito integrado el LM324N, del cual se obtienen dos de sus entradas y dos de sus salidas para obtener ambos canales analógicos. La configuración de este circuito consta de una resistencia de 200Ω, una de 15kΩ, una de 22kΩ y un diodo BZX55C en cada una de las dos salidas del LM324N empleadas. Con esto se busca garantizar que las señales que se obtengan estén entre 0 y 3V, siendo 3V el mayor voltaje que pueden recibir las entradas del DEMOQE128 de manera de no dañarlo debido a alguna carga mayor a la que pueda soportar. A continuacion se muestra el esquematico del integrado LM324N:
A continuacion se anexa el diagrama circuital de los canalesde adquision analogicos:

### Canales digitales.








 