                                      Anteproyecto. Primera Parte. Osciloscopio Digital.


        La primera parte del proyecto consiste en la creación de un osciloscopio digital. 
Dicho osciloscopio tendrá 4 canales: 2 analógicos y 2 digitales, y mediante la utilización
del Lenguaje de Programación de Processing se elaborara la interfaz grafica para la visualización
de las señales en tiempo real. 

![demoqe128](https://user-images.githubusercontent.com/55710626/66013029-9c00bf00-e497-11e9-8d8e-32e57fdd5e3d.jpg)
Figura N°1. Microcontrolador DEMOQE128.

        Para la parte del Firmware en la Adquisión de señales, se utilizará el microcontrolador
 DEMOQE128 y la programación a implementar será en lenguaje C, en entorno CodeWarrior con Processor
 Expert de Metrowerk. Versión 10.x. En la parte de Hardware de la Adquisión de datos se implementará
 una configuración circuital utilizando el integrado LM324N para los canales analógicos y el 74F04 
para los canales Digitales. Para la alimentación del circuito se implementará una fuente regulada 
de 5Vols utilizando el transistor LM29OCT.

![Entorno de visualización CodeWarrior](https://user-images.githubusercontent.com/55710626/66013581-c0f63180-e499-11e9-8538-847d4017574a.jpg)

Figura N°2. Entorno de visualización CodeWarrior.

![Diagrama del Sistema de Adquisión de señales a implementar](https://user-images.githubusercontent.com/55710626/66013722-42e65a80-e49a-11e9-870e-04e74df95e55.jpg)

Figura N°3. Diagrama del Sistema de Adquisión de señales a implementar.

        Por otro lado, una vez obtenidas las señales y procesadas por DEMOQE128, las mismas deberán ser visualizadas en tiempo real a través de una interfaz grafica, la misma será elaborada haciendo uso del programa Processing el cual se encuentra basado en el lenguaje de Programación de Java.

![Entorno de visualización de Processing](https://user-images.githubusercontent.com/55710626/66013796-84770580-e49a-11e9-8d71-0c765d677b45.jpg)

Figura N°4. Entorno de visualización de Processing.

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

        Para estudiar y aprender acerca del Firmware de la programación del DEMOQE128 en CodeWarrior se elaboro un código de prueba básico y sencillo. En este caso encender y apagar los leds que se encuentran en los pines PTCs.

/* ###################################################################
**     Filename    : main.c
**     Project     : test01
**     Processor   : MC9S08QE128CLK
**     Version     : Driver 01.12
**     Compiler    : CodeWarrior HCS08 C Compiler
**     Date/Time   : 2019-09-30, 13:31, # CodeGen: 0
**     Abstract    :
**         Main module.
**         This module contains user's application code.
**     Settings    :
**     Contents    :
**         No public methods
**
** ###################################################################*/
/*!
** @file main.c
** @version 01.12
** @brief
**         Main module.
**         This module contains user's application code.
*/         
/*!
**  @addtogroup main_module main module documentation
**  @{
*/         
/* MODULE main */


/* Including needed modules to compile this module/procedure */
#include "Cpu.h"
#include "Events.h"
#include "Led1.h"
#include "Led2.h"
/* Include shared modules, which are used for whole project */
#include "PE_Types.h"
#include "PE_Error.h"
#include "PE_Const.h"
#include "IO_Map.h"

/* User includes (#include below this line is not maintained by Processor Expert) */

void main(void)
{
  /* Write your local variable definition here */

  /*** Processor Expert internal initialization. DON'T REMOVE THIS CODE!!! ***/
  PE_low_level_init();
  /*** End of Processor Expert internal initialization.                    ***/

  /* Write your code here */
  /* For example: for(;;) { } */
  
  while (1)
    {
	  Led1_NegVal();
	  Cpu_Delay100US(500);
	  Led2_NegVal();
	  Cpu_Delay100US(1000);
  } 
  int a;
  for (int a=0; a=10; a++)
  {
	  Led3_NegVal();
	  Cpu_Delay100US(5*a);
	  Led4_NegVal();
	  Cpu_Delay100US(10*a);
  }*/
  /*** Don't write any code pass this line, or it will be deleted during code generation. ***/
  /*** RTOS startup code. Macro PEX_RTOS_START is defined by the RTOS component. DON'T MODIFY THIS CODE!!! ***/
  #ifdef PEX_RTOS_START
    PEX_RTOS_START();                  /* Startup of the selected RTOS. Macro is defined by the RTOS component. */
  #endif
  /*** End of RTOS startup code.  ***/
  /*** Processor Expert end of main routine. DON'T MODIFY THIS CODE!!! ***/
  for(;;){}
  /*** Processor Expert end of main routine. DON'T WRITE CODE BELOW!!! ***/
} /*** End of main routine. DO NOT MODIFY THIS TEXT!!! ***/

/* END main */
/*!
** @}
*/
/*
** ###################################################################
**
**     This file was created by Processor Expert 10.3 [05.09]
**     for the Freescale HCS08 series of microcontrollers.
**
** ###################################################################
*/

