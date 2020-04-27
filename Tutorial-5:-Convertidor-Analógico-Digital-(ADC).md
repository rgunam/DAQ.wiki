# Convertidores analógico a digital (ADC)

Un convertidor analógico a digital es un circuito electrónico que transforma una señal eléctrica continua (analógica) en una señal eléctrica digital (discretizada en tiempo (muestreo) y amplitud (cuantización)).

## Tipos de ADCS
Existen diversas tecnologías electrónicas para implementar circuitos ADCs. Particularmente, el PSoC provee dos tipos de convertidores:

* ADC de aproximaciones sucesivas (SAR: _Succesive Aproximation_).
* ADC Sigma-Delta.

### ADC de aproximaciones sucesivas (SAR)
El convertidor SAR emplea un circuito convertidor digital a analógico (DAC) para aproximar la señal analógica de entrada que se desea digitalizar. La figura siguiente muestra la configuración de un ADC de aproximaciones sucesivas

![](https://github.com/rgunam/DAQ/blob/master/img/SAR.PNG)

El convertidor SAR funciona de la siguiente manera

* El _Controller_ le indica al _DAC_ que genere un voltaje de salida.
* La salida del _DAC_ es comparada con el voltaje de entrada _Vin_ usando un circuito comparador de voltaje. Éste nos indica sí la primera aproximación es muy cercana o muy lejana del valor deseado.
* El _Controller_ entonces ajusta la salida del DAC para tratar de acercarse al valor deseado.
* El flujo se repite (sucesivamente) hasta alcanzar el valor deseado de _Vin_.

**Pros:**
Bajo costo y fácil implementación.
Buena resolución y relativamente alta velocidad de muestreo.

**Contras:**
Para alcanzar muy altas resoluciones la velocidad de muestreo disminuye.

### Convertidor Sigma-Delta
El ADC Sigma-Delta se basa en un circuito modulador -un sistema de control retroalimentado que produce una señal de salida a partir de una señal de entrada- . La trayectoria de retroalimentación contiene un bloque integrador que integra (físicamente) la señal de salida para crea una señal de retroalimentación, también llamada señal estimada _x̂(t)_. Dicha señal es restada de la señal de original de entrada _x(t)_ para generar una señal de error _e(t)= x(t) - x̂(t)_. Esta última entra a un comparador de voltaje, el cual compara la señal de error con tierra (OV) y produce una señal de salida _y(t)_, la cual tiene un valor _V_ref_ o _-V_ref_. La figura siguiente muestra el diagrama de un modulador SD

![](https://github.com/rgunam/DAQ/blob/master/img/SD.PNG)

El convertidor funciona de la siguiente manera:

* A partir de la señal analógica una estimación de ésta _x̂(t)_ es restada para calcular la señal de error _e(t)= x(t) - x̂(t)_.

* El error entra a un comparador de voltaje de 1-bit (circuito cuantizador) cuya salida es
_y(t) =  V_ref, e(t) ≥ 0_
_y(t) = -V_ref, e(t) < 0_

* Lo anterior permite "seguir" a la señal de entrada

* La precisión depende del voltaje de referencia _V_ref_ y el periodo de muestreo _dt_ (cada cuando se realiza el proceso de comparación).

**Pros:**
Muy alta resolución.
Es quasi-completamente un circuito digital
**Contras:**
La velocidad de muestreo es relativamente baja.

***
## PARTE 1 - Indicador de nivel con ADC
El objetivo es crear una aplicación en el PSoC 5LP para encender un LED usando un potenciometro. El LED debe encender cuando el potenciometro esté en la posición máxima y apagarse en caso contrario. La señal del potenciometro es una señal analógica (voltaje) que debe ser digitalizada empleando el ADC del PSoC.

### 1) Crear un nuevo proyecto

Como en los tutoriales anteriores crear en el PSoC creator un proyecto llamado `ADC_LED`.

### 2) Agregar los siguientes componentes al esquemático:

`SAR ADC ` ubicado en el grupo `Analog -> ADC` de la sección de componentes.

`Analog Pin` y `Digital Output Pin` del grupo `Ports and Pins`.

### 3) Configuración de los componentes
**3.1) Analog Pin**: Doble click, renombrar como `POT` y en `Drive mode` seleccionar `High impedance analog`. Con ello establecemos que la entrada por donde leeremos el voltaje del potenciometro es de alta impedancia.

**3.2) Digital Output Pin**: Doble click, renombrar como `LED` y configurar como en los tutoriales anteriores para usar el LED de la tarjeta.

**3.3) SAR ADC**: Doble click, renombrar como `ADC`, en `Resolution (bits)` seleccionar 8, en `Conversion rate` poner 100000 muestras por segundo (SPS: _Samples Per Second_), el rango de entrada `Input range` será `Vssa to Vdda (Single Ended)` lo que indica que podemos leer voltaje entre 0 V y el voltaje de polarización del PSoC de tipo sencillo, y como `Voltage reference` establecer `Internal Vref`.

### 4) Unir componentes

El esquemático deberá quedar como se muestra a continuación
![](https://github.com/rgunam/DAQ/blob/master/img/ADC_sch.PNG)

### 5) Crear aplicación

Construir el proyecto.


### 6) Escritura del código
Editamos el archivo `main.c` con el siguiente código:

```C

#include "project.h"

int main(void)
{
    CyGlobalIntEnable; /* Enable global interrupts. */
    ADC_Start(); //Inicia el convertidor SAR
    
    int16 Pot_val; //variable en donde almacenamos el
                   // dato del ADC

   
    for(;;) // ciclo infinito
    {
       ADC_StartConvert(); // Inicia la conversión A/D
       ADC_IsEndConversion(ADC_WAIT_FOR_RESULT); // Espera a que la conversión haya finalizado
       Pot_val = ADC_GetResult16(); //Guarda el resultado de la conversión
       
       if(Pot_val> 254){   // Si el valor leído es 255 
            LED_Write(1);  // enciende el LED
        }
        else{              // En caso contrario
            LED_Write(0);  // apaga el LED
        }    
    }
}

```
### 7) Circuito de lectura

En este ejercicio es importante notar que debemos armar un circuito adicional a la tarjeta de desarrollo. Para ello, debemos emplear un potenciometro, en donde una de sus terminales de los extremos deberá estar conectada al pin `VDD` de la tarjeta, el otro extremo a `GND` de la tarjeta, y la terminal central del potenciometero conectada al pin `P3[2]` de la tarjeta.

### 8) Programación de la tarjeta

### 9) Prueba de la apliación

Cuando el potenciométro este hasta el extremo donde  `VDD`  está conectado, el LED deberá encender y en caso contrario deberá estar apagado.

## OBSERVACIONES RELEVANTES

1. El convertidor SAR que empleamos está configurado con una resolución de 8 bits, lo que es equivalente al número decimal 255. Por tal motivo en el código, el caso verdadero se hace si el valor de `Pot_val` es mayor a 254. ¿Qué pasa si cambiamos la resolución del convertidor a 10 o 12 bits?

2. El rango del ADC está configurado `Vssa to Vdda (Single Ended)`. ¿Qué pasa si lo cambiamos a `Vssa to 2.048 (Single Ended) 0 to Vref*2`? 

Realiza los modificaciones anterior y anota tus observaciones.

***
## PARTE 2 - Envio de lecturas ADC por puerto Serie
El objetivo es crear una aplicación en el PSoC 5LP para leer la señal analógica del potenciometro  (voltaje) y enviar el resultado de la conversión por el puerto serie. La aplicación usará un bloque ADC SAR y un bloque UART (como en el Tutorial 4). 

### 1) Esquemático

![](https://github.com/rgunam/DAQ/blob/master/img/ADC_UART.PNG)

### 2) Configuración del ADC

En este caso pongamos la resolución en 12 bits y el rango `Vssa to Vdda (Single Ended)`, lo cual corresponde a:

"0" decimal = 0 volts

(2^12)-1 = "4095" decimal = voltaje máximo.

### 3) Asignación de pines

### 4) Código

```C
#include <project.h>
#include "stdio.h"

// Project Defines.
#define FALSE  0
#define TRUE   1
#define OFF    0
#define ON     1
#define TRANSMIT_BUFFER_SIZE  256


// Variables globales

uint8 ch; /* Variable para almacenar el caracter recibido.*/
char transmitBuffer[TRANSMIT_BUFFER_SIZE]; /*Buffer para almacenar la cadena a transmitir*/


int main(void)
{
    CyGlobalIntEnable; /* Enable global interrupts. */
    UART_1_Start(); /*Iniciamos comunicación UART*/
    ADC_Start();
    int16 Pot_val; //variable en donde almacenamos el
                   // dato del ADC
    
    for(;;)
    {
       ADC_StartConvert(); // Inicia la conversión A/D
       ADC_IsEndConversion(ADC_WAIT_FOR_RESULT); // Espera a que la conversión haya finalizado
       Pot_val = ADC_GetResult16(); //Guarda el resultado de la conversión
       sprintf(transmitBuffer,"%d\r\n",Pot_val);  // Convierte de entero a cadena para poder enviar por UART
       UART_1_PutString(transmitBuffer); // Envia el buffer 
       CyDelay(1000u); // Delay de 1 segundo para apreciar el resultado
    }
}
```

### 5) Programación de la tarjeta

### 6) Resultado

El resultado del programa deberá ser similar mostrar una estructura similar a la siguiente figura

![](https://github.com/rgunam/DAQ/blob/master/img/terminal.PNG)

En donde cada línea corresponde a un dato leído por el ADC y desplegado cada segundo en la terminal de la computadora.


***
# ACTIVIDAD
Modifica la aplicación ADC + UART para que el PSoC envíe cada segundo, tanto el dato del ADC (en decimal) como el voltaje asociado (en milivolts), separados por una coma. 
_Nota: El voltaje debe calcularse a partir de la resolución y el voltaje de referencia. Dicha operación debe realizarse en el programa principal del PSoC_.

**FECHA DE ENTREGA: Viernes 1 de mayo de 2020** en el mismo formato que las entregas pasadas.


