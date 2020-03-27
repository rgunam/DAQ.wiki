# Manejo de entrada digitales

Este proyecto tiene como objetivo conocer el funcionamiento de las entradas digitales. En el ámbito de la instrumentación existen diversos sensores y transductores, cuya salida es digital y por ende ésta puede ser leída y procesada por un dispositivo programable. Ejemplo de ello son los encoders (sensores de velocidad ángular), los comparadores de ventana, los choppers ópticos y los osciladores, por mencionar solo algunos. En este sentido, como diseñadores, debemos de desarrollar instrumentos capaces de leer señales de tipo digital.


***
## PARTE 1 

Se muestra una aplicación en la cual se lee el estado del BOTÓN de la tarjeta PSOC 5LP y su estado se refleja en el LED de la misma tarjeta.


### 1) Crear un nuevo proyecto siguiendo las instrucciones del Tutorial 1. 
En este caso se recomienda nombrar al Workspace y al Project como Entrada_Digital.

### 2) Colocar componentes

a) Entrada Digital (`Ports and Pins -> Digital Input`)

Configurar el componente `Digital Input` como se muestra

![](https://github.com/rgunam/DAQ/blob/master/img/pin_switch.png)

_Nota: Verifica muy bien que casillas y opciones están seleccionadas_

b) Salida Digital (`Ports and Pins -> Digital Output`)

Configurar el componente `Digital Input` como se muestra

![](https://github.com/rgunam/DAQ/blob/master/img/out_led.png)

### 3) Añadir componentes fuera del chip (_Off-chip_)
Este paso es algo diferente a lo que previamente hemos estudiado. La versatilidad del PSoC nos permite no solo diseñar y  configurar al chip, además podemos agregar componentes que se encuentran físicamente en la tarjeta de desarrollo, fuera del circuito integrado (Target). 

En esta aplicación requeriremos utilizar:
 - Como entrada => PUSH BUTTON (User Switch SW1) de la tarjeta.
 - Como salida  => LED azul de (User Led) la tarjeta.

![](https://github.com/rgunam/DAQ/blob/master/img/psoc5lp.png)

Para agregar dichos componentes, es necesario seleccionar la pestaña `Off-Chip` en el menú de `Component catalog` ubicado en la extremo derecho de la pantalla del PSoC creator.
 
![](https://github.com/rgunam/DAQ/blob/master/img/off-chip.PNG)

### 4) Agregar terminales al componente
Dado que el bloque PWM posee ciertas terminales que permiten su correcto funcionamiento, es necesario conectar algunos otros componentes.
En el catálogo de componentes, expandir `Digital - Logic`, coloque un componente `Logic Low '0'` en el esquemático, y conéctelo  en la terminal `kill` del bloque PWM. Conecte otro `Logic Low '0'` en la terminal de `reset`.

![](https://github.com/rgunam/DAQ/blob/master/img/term_PWM.png)

_Para interconectar bloques en el esquemático use la herramienta `Wire Tool`_. Sí el cable de unión es de color verde, significa que la señal es digital.

![](https://github.com/rgunam/DAQ/blob/master/img/wire.png)

### 5) Señal de reloj
Todo procesador y sus periféricos asociados deben estar sincronizados con una señal de reloj. Para el bloque PWM es necesario agregar un reloj que determine la frecuencia de la señal que será generada. 

Para ello, en Component Catalog, expanda la carpeta `System folder`, coloque el componente `Clock` en su diseño, y conectelo a la terminal `Clock` en el bloque PWM.

![](https://github.com/rgunam/DAQ/blob/master/img/clk_pwm.png)

Haga doble click sobre el componente `Clock` que acaba de agregar para abrir la ventana de configuración. Cambie el valor de frecuencia a Hz y de click en `Ok`

![](https://github.com/rgunam/DAQ/blob/master/img/pwm_freq.png)

### 6) Agregar terminal de salida
Finalmente, agregue y conecte un `Digital Output Pin` on la terminal `pwm` del bloque PWM. No es necesario abrir la ventana de configuración para este componente.

![](https://github.com/rgunam/DAQ/blob/master/img/PWM_terminal.png)


### 7) Asignación de pines

Antes de construir el proyecto, es necesario indicar cual pin será usado para la señal PWM. Nuevamente usaremos el **pin** 1 del puerto 2**, (P2[1]). Entonces, es necesario hacer dicha asignación:

* Doble clic en el ícono `Pins` en la barra del lado izquierdo, justo debajo de `Design Wide Resources`. 

* Aparecerá una ventana con el gráfico del chip PSoC y la distribución de terminales

* Del lado derecho del gráfico, frente a la palabra `Pin_1`, seleccione P2[1] de la lista en el menú `Port`.

### 8) Generar el código fuente del componente
Es momento de construir el proyecto para generar el código fuente API para el componente. 

*Del menú `Build`, seleccionar `Build PWM`.

*Sí no hubo errores, deberá aparecer la leyenda `Build succeed` en la ventana inferior de salida (Output).


### 9) Escritura del código

Abrir `main.c` haciendo doble click sobre el archivo, ubicado en la carpeta `Source Files`.

Añada la siguiente función `PWM_1_Start();` dentro de la función `main()`. El código debe ser el siguiente

```c
#include "project.h"
#include "stdio.h"

#define OFF    0
#define ON     1


int main(void)
{
    CyGlobalIntEnable; /* Enable global interrupts. */

    
    for(;;)
    {
        // Por default el switch se acriva con un nivel lógico bajo (0)
                if (!Pin_1_SWITCH_Read())
                    Pin_2_LED_Write(ON);
                    else 
                    Pin_2_LED_Write(OFF);
  
    }
}

/* [] END OF FILE */

```

### 10) Programación de la tarjeta
Finalmente, construye nuevamente el proyecto para que los cambios surtan efecto y descarga el programa a la tarjeta de acuerdo con el Tutorial 1.

## OBSERVACIONES
Similar al ejemplo Hola Mundo! del Tutorial 1, la señal PWM que acabamos de generar mantiene encendido el LED por un determinado tiempo y apagado en otro instante. Particularmente, en este caso la señal PWM tiene un 50% del ciclo de trabajo, es decir, del periodo T de la señal, 0.5*T está encendido y 0.5*T está apagado.


***
# ACTIVIDAD PARA ENTREGAR
1) Modifique la aplicación anterior para que la señal PWM tenga una frecuencia de 50 kHz.
2) Modifique el ciclo de trabajo de señal al 25 y al 75%.

¿Que efectos se observan ?


3) Realice una aplicación en el PSoC 5 que, mediante señales PWM, controle la intensidad luminosa del LED de la tarjeta de desarrollo. El control de intensidad debe ser **gradual** (comenzando desde estar totalmente apagado hasta llegar a su brillo máximo), y repetirse infinitamente.
Físicamente, hay dos señales PWM involucradas en el problema, y una operación lógica entre ambas 

![](https://github.com/rgunam/DAQ/blob/master/img/app_pwm_led.PNG)

Hint: Es necesario emplear 2 bloques PWM, operando a la misma frecuencia pero con ciclos de trabajo ligeramente distintos.

### Formato de Entrega: 
Grabar un video-tutorial de la programación y del funcionamiento de la aplicación. Subirlo el video a la nube y enviar el link a rramirezc@iingen.unam y naser.qureshi@icat.unam.mx

Fecha: Jueves 26 de marzo de 2020.
