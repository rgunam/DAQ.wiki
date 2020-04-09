# Puerto Serie y módulo UART

Hasta el momento, hemos aprendido como manejar entradas/salidas del PSoC empleando tanto descripción de hardware (esquemáticos) y software (códigos en lenguaje C) para controlar y adquirir señales digitales. Sin embargo, cuando diseñamos sistemas de instrumentación, o trabajos con diversos instrumentos comerciales, es necesario implementar comunicaciones digitales. El **puerto serie** es uno de los elementos físicos que permiten la comunicación entre dispositivos. Desde el punto de vista lógico, es decir, cómo se transmiten los datos, el puerto serie es capaz de manejar diversos protocolos RS-232, RS-485, I2C, SPI, por mencionar algunos. Particularmente, el RS-232 es el protocolo que con mayor frecuencia encontraremos en dispositivos digitales. En este sentido, el PSoC es capaz de manejar al puerto serie y al RS-232 a tavés del módulo UART (_Universal Asynchronous Receiver-Transmiter_), el cual nos permitirá en primera instancia comunicar a la tarjeta de desarrollo con una computadora personal.


***
## PARTE 1 - Hola mundo UART
El objetivo es construir una aplicación usando el PSoC 5LP para implementar un módulo UART que sea capaz de establecer comunicación bidireccional con nuestra computadora.

## 1) Creación del esquemático

**a) Módulo UART**

Colocar en el esquemático de nuestro proyecto el bloque UART[v2.50], ubicado en `Component Catalog -> Communications -> UART[V2.50]`.

![](https://github.com/rgunam/DAQ/blob/master/img/uart_block.PNG)

Para configurar el módulo UART, hacemos doble click sobre el seleccionando. La configuración debe realizar en la pesaña `Configure` como se muestra a continuación

![](https://github.com/rgunam/DAQ/blob/master/img/config_UART.png)

En donde:

**FULL UART (Tx+Rx)**: Indica que deseamos que el módulo UART funcione en modo _full duplex_, para que la comunicación sea bidireccional (Tx: transmisión y Rx: Recepción).

**Bits per second**: Es la velocidad de transmisión dada en bits por segundo, en nuestro caso deseamos una velocidad de 115200 aunque esta depende de nuestra aplicación.

**Data bits**: Es el número de bits que representan a cada dato que se envía, dado que SIEMPRE trabajamos en código ASCII, lo natural es trabajar con 8 bits.

**Parity type**: La paridad (_parity_) es un método de detección de errores y nuestro caso no deseamos utilizarla.

**Stop bits**: El bit de paro indica cuando la transmisión de un dato ha finalizado, y es propio del protocolo RS-232 por lo que debemos indicar que solo un bit indica el fin de la transmisión.

** Flow control **: El flujo de control es una señal que permite controlar de forma robusta la comunicación. En este caso no deseamos tener a dicha señal.

**b) LED de la tarjeta**

Colocar en el esquemático de nuestro proyecto un LED como en el caso del Tutorial 3 (verifica muy bien la configuración, la resistencia y las conexiones con tierra).



## 2) Asignación de Términales
**a) Módulo UART**

Como podemos apreciar en el esquemático, el bloque UART_01 tiene dos terminales conectadas por default Rx_1 y Tx_1. Ésto nos indica que física estas terminales están conectadas al circuito integrado del PSoC. Para ello debemos de asignarlas y según podemos observar en la parte inferior de la tarjeta PSoC 5LP,

Rx_1 = 12[6] Pin 6 del puerto 12

Tx_1 = 12[7] Pin 7 del puerto 12

**IMPORTANTE**: Estos dos pines además, está conectados al circuito integrado cerca del conector USB que empleamos para conectar nuestra tarjeta a la computadora. Dicho circuito es el encargado de realizar un "puente" entre nuestro PSoC y la PC para adaptar los niveles físicos y lógicos al estándar RS-232.


**b) LED de la tarjeta**

LED: 2[1] Pin 2 del puerto 2


## 3) Generar la aplicación
Es momento de construir el proyecto para generar el código fuente API para el componente.

*Sí no hubo errores, deberá aparecer la leyenda Build succeed en la ventana inferior de salida (Output).

## 4) Escritura del código
Abrir el archivo main.c haciendo doble click sobre el archivo, ubicado en la carpeta Source Files.

Lo que deseamos enviar un dato de la PC  al PSOC y que éste responda. Al presionar la tecla 'E' el LED deberá encender y el PSoC enviará la frase **"Hola PC soy PSoC: LED ENCENDIDO"**, mientras que al presionar la letra 'A' el LED de deberá apagarse y la frase a enviar será **"Hola PC soy PSoC: LED APAGADO"**.

Inlcuímos bibliotecas y algunas MACROS para definir estados
```C
#include <project.h>
#include "stdio.h"

// Definiciones
#define FALSE  0
#define TRUE   1
#define OFF    0
#define ON     1
#define TRANSMIT_BUFFER_SIZE  256
```

Deifinimos variables globales 
```C
// Variables globales

uint8 ch; /* Variable para almacenar el caracter recibido.*/
char transmitBuffer[TRANSMIT_BUFFER_SIZE]; /*Buffer para almacenar la cadena a transmitir*/
```

Programa principal
```C
int main(void)
{
    UART_1_Start(); /*Iniciamos comunicación UART*/
    
    CyGlobalIntEnable; /* Enable global interrupts. */

    
    for(;;)
    {
        ch = UART_1_GetChar(); /*Guardamos el dato que se ha recibido desde la PC en la variable ch*/
        
            switch(ch){
                 case 0:
                // No hay dato recibido, no hace nada
                break;
                
                case 'E':
                // Caso cuando llego desde la PC la letra 'E'
                Pin_2_LED_Write(ON); /*ENCENDEMOS EL LED*/
                sprintf(transmitBuffer, "Hola PC soy PSoC: LED ENCENDIDO.\r\n"); //Crea la cadena de caracteres con la 
                                                                                 //frase que se enviará, guardándola en 
                                                                                 //la variable transmitBuffer
                UART_1_PutString(transmitBuffer); /*Envía la variable transmitBuffer*/
                break;
                
                case 'A':
                // Caso cuando llego desde la PC la letra 'A'
                Pin_2_LED_Write(OFF); /*APAGAMOS EL LED*/
                sprintf(transmitBuffer, "Hola PC soy PSoC: LED APAGADO\r\n");//Crea la cadena de caracteres con la 
                                                                             //frase que se enviará, guardándola en 
                                                                             //la variable transmitBuffer
                UART_1_PutString(transmitBuffer);/*Envía la variable transmitBuffer*/
                break;
            }
    }
}
```
Es importante observar que las funciones asociadas al envío y recepción `UART_1_PutString` y `UART_1_GetChar()` se encuentras en los códigos de encabezado creados al generar la aplicación.
## 5) Programación de la tarjeta
Ver tutorial 1.


## 6) Software para comunicación
Para poder enviar los datos de la PC al PSoC y visualizar los datos enviados por éste en nuestro monitor, debemos hacer uso de un software conocido como Terminal o Monitor Serial. Existen diversos programas de código abierto como PuTTy, Termite, Terminal, y el mismo IDE de Arduino. 
En cualquier caso es importante seleccionar el puerto COM que el sistema operativo asigno a nuestra tarjeta y establecer la velocidad de transmisión en 115200.


***
# ACTIVIDAD PARA ENTREGAR
Modifique la aplicación anterior para que mediante el puerto serie y el módulo UART el usuario controle con las teclas de la PC la intensidad lumínica del LED en una escala de 0 a 9, en donde 0 representa al LED apagado (0% PWM) y 9 al máximo brillo (100% PWM) Además, el PSoC debe responder cada que una tecla es presionada con la frase: "PWM al x%", en donde x corresponde al porcentaje del ciclo de trabajo de la señal PWM que controla la intensidad de LED.

### Formato de Entrega: 
Grabar un video-tutorial de la programación y del funcionamiento de la aplicación. Subirlo el video a la nube y enviar el link a rramirezc@iingen.unam y naser.qureshi@icat.unam.mx

Fecha: Jueves 16 de abril de 2020.
