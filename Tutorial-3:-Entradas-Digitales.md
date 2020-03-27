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

**Investiga a que se refiere el termino PULL-UP RESISTOR**

b) Salida Digital (`Ports and Pins -> Digital Output`)

Configurar el componente `Digital Output` como se muestra

![](https://github.com/rgunam/DAQ/blob/master/img/out_led.png)

_Nota: Verifica muy bien que casillas y opciones están seleccionadas_

### 3) Añadir componentes fuera del chip (_Off-chip_)
Este paso es algo diferente a lo que previamente hemos estudiado. La versatilidad del PSoC nos permite no solo diseñar y  configurar al chip, además podemos agregar componentes que se encuentran físicamente en la tarjeta de desarrollo, fuera del circuito integrado (Target). 

En esta aplicación requeriremos utilizar:
 - Como entrada => PUSH BUTTON (User Switch SW1) de la tarjeta.
 - Como salida  => LED azul de (User Led) la tarjeta.

![](https://github.com/rgunam/DAQ/blob/master/img/psoc5lp.png)

Para agregar dichos componentes, es necesario seleccionar la pestaña `Off-Chip` en el menú de `Component catalog` ubicado en la extremo derecho de la pantalla del PSoC creator.
 
![](https://github.com/rgunam/DAQ/blob/master/img/off-chip.PNG)

Como verás, en este catálogo puedes encontrar una gran variedad de dispositivos electromecánicos para desarrollar aplicaciones en el PSoC.

* **Agregando el PUSH BUTTON**
Incluye en el esquemático un botón (SPST - _Single Pole Single Throw_: Un polo un tiro) del menú `Off-Chip -> Electro-Mechanical -> Switch (SPST)`.

* **Agregando el LED**
Incluye en el esquemático un LED del menú `Off-Chip -> Diodes -> LED`.

Además, dado que estamos creando un circuito eléctrico físico, debemos agrega una señal de tierra eléctrica (GND) y un resistor al LED.
 
* **Agregando la señal de tierra**
Incluye en el esquemático tierra eléctrica del menú `Off-Chip -> Power -> Ground`.

* **Agregando un resistor**
Incluye en el esquemático un resistor del menú `Off-Chip -> Passive -> Resistor`.


### 4) Conexión de los componentes.
Una vez que todos los componentes están en el esquemático, es necesario interconectarlos. Al final debes tener una configuración similar a la siguiente.

![](https://github.com/rgunam/DAQ/blob/master/img/button_led_sch.PNG)

_Para interconectar bloques en el esquemático use la herramienta `Wire Tool`_. Sí el cable de unión es de color verde, significa que la señal es digital. Sí la línea es punteada, significa señal física.


### 5) Asignación de pines
LED: **pin** 1 del puerto 2**, (P2[1]).

BUTTON: **pin** 2 del puerto 2**, (P2[2]).


### 6) Generar la aplicación
Es momento de construir el proyecto para generar el código fuente API para el componente. 

*Sí no hubo errores, deberá aparecer la leyenda `Build succeed` en la ventana inferior de salida (Output).


### 9) Escritura del código

Abrir el archivo `main.c` haciendo doble click sobre el archivo, ubicado en la carpeta `Source Files`.

El código debe ser el siguiente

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
                if (!Pin_1_SWITCH_Read()) // ! indica una negación lógica
                    Pin_2_LED_Write(ON);
                    else 
                    Pin_2_LED_Write(OFF);
  
    }
}

/* [] END OF FILE */

```

Observaciones:

a) Hemos añadido dos MACROS (`# define`) antes de la función `main`, con ellas podemos definir constantes que usaremos en nuestro programa.

b) Tanto el LED como el botón tienen funciones creadas durante la construcción de la API. En este ejemplo usamos `Read` y `Write`. Para saber cuales otras funciones están disponibles puedes ir a la carpeta de cada componente, en el submenú `Generated Source` en la barra del lado izquierdo.


### 10) Programación de la tarjeta
Finalmente, construye nuevamente el proyecto para que los cambios surtan efecto y descarga el programa a la tarjeta de acuerdo con el Tutorial 1.

## OBSERVACIONES
En este ejemplo hemos desarrollado una aplicación capaz de leer el estado del botón de la tarjeta y mostrar su estado en el LED. Botón presionado -> LED encendio y viceversa.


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
