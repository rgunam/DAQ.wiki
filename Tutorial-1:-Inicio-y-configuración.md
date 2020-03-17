## Instalación y configuración de la tarjeta PSoC 5LP

1. Descargar e instalar el ambiente de desarrollo integrado (IDE) [PSoC Creator](https://www.cypress.com/products/psoc-creator-integrated-design-environment-ide)

 _Nota: Es necesario registrarse en la página de Cypress para poder descargar e instalar el software_.

2. Conectar la tarjeta PSoC 5LP al puerto USB de la computadora empleando el conector J10 de la siguiente figura
![](https://github.com/rgunam/DAQ/blob/master/img/psoc5lp.png)

3. Iniciar PSoC Creator
Encuentre el ícono de PSoC Creator 4.x para lanzar la herramienta.

4. Crear un nuevo proyecto navegando a `File -> New -> Project...`

5. Posteriormente, deberá seleccionarse el dispositivo con el que se trabajará. Asegurarse de seleccionar **PSoC 5LP** y **CY8C5888LTI-LP097**.

![](https://github.com/rgunam/DAQ/blob/master/img/fig1.png)

Sí el dispositivo correcto no aparecé por default en la lista, seleccionalo haciendo click en `Launch Device Selector...` y aparacerá una ventana como la siguiente y dar click en OK

![](https://github.com/rgunam/DAQ/blob/master/img/fig2.png)

6. En la siguiente ventana, seleccione la opción `Empty schematic`. Nombre al Workspace `blink-led`, con el nombre del proyecto `blink-led`. Defina la ruta del directorio (`Location`), se recomienda crear una carpeta por cada proyecto.

![](https://github.com/rgunam/DAQ/blob/master/img/create.png)

***
## Primer proyecto: Hola Mundo!
Este proyecto tiene como objetivo familiarizarse con el ambiente de desarrollo.
### a) Colocar componentes
Primero, abrir el archivo `TopDesign.cysch`, ubicado en la parte superior de la barra del lado izquierdo.
Este archivo contiene el **esquemático** para colocar los componentes analógicos y digitales del proyecto.

En la barra del lado derecho, localiza `Digital Output Pin` en el grupo `Ports and Pins` del catalógo `Cypress Component Catalog`. 

Jala el componente `Digital Output Pin` hacia la hoja en blanco del esquemático. 

![](https://github.com/rgunam/DAQ/blob/master/img/schem.png)
_Nota: PSoC Creator tiene muchos componentes útiles. Para encontrar proyectos de ejemplo y la documentación de cada uno, solo basta con hacer click derecho sobre el componente._

### b) Configuración del componente
Hacer doble click en el símbolo `Digital Output Pin` colocado en el esquemático y selecciona `Configure`. Aparecerá una nueva ventana que permitirá editar las propiedades del componente.

Cambie el nombre del componente a **LED**

_Nota: El nombre del componente debe coincidir en futuros pasos, por lo que es necesario asegurarse del uso de mayúsculas y minúsculas._

Dado que en este ejemplo, el pin no estará conectado con otros componentes del PSoC, deshabilite la opción `HW Connection`, y de que clik en OK.

![](https://github.com/rgunam/DAQ/blob/master/img/config.png)

### c) Asignación de pines
Antes de construir el proyecto, es necesario indicar cual pin será usado para la señal digital. En la tarjeta **CY8CKIT-059** existe un LED disponible para el usuario, y está conecto en el **pin** 1 del puerto 2**, (P2[1]). Entonces, es necesario hacer dicha asignación:

* Doble clic en el ícono `Pins` en la barra del lado izquierdo, justo debajo de `Design Wide Resources`. 

* Aparecerá una ventana con el gráfico del chip PSoC y la distribución de terminales

* Del lado derecho del gráfico, frente a la palabra `LED`, seleccione P2[1] de la lista en el menú `Port`.

![](https://github.com/rgunam/DAQ/blob/master/img/pin.png)

### d) Generar el código fuente del componente
Es momento de construir el proyecto para generar el código fuente API para el componente. 

*Del menú `Build`, seleccionar `Build blink-led`.

*Sí no hubo errores, deberá aparecer la leyenda `Build succeed` en la ventana inferior de salida (Output).+
![](https://github.com/rgunam/DAQ/blob/master/img/out.png)

Ahora es necesario escribir el código que hará funcionar al LED. 

### e) Escritura del código

PSoC Creator genera prácticamente todo el código necesario para este proyecto. En particular, el más importante es el código principal. Abrir `main.c` haciendo doble click sobre el archiv, ubicado en la carpeta `Source Files`.

En este ejemplo, el funcionamiento del programa es correr indefinidamente (_loop_ infinito) un programa que enciende y apague un LED durante un tiempo específico. El código es el siguiente
```c
#include <project.h>
int main(void)
{
    CyGlobalIntEnable; /* Enable global interrupts. */

    for(;;) //loop infinito
    {
        // Blink LED
        LED_Write(1u); // Nivel lógico alto en el pin LED (encendido)
        CyDelay(200u); // Espera 200 milisegundos en nivel alto
        LED_Write(0u); // Nivel lógico bajo en el pin LED (apagado)
        
        CyDelay(1000u); // Espera 1000 milisegundos en nivel alto
    }
}
/* [] END OF FILE */
```
_Nota: La letra `u` al final de los números `1`,`200`,`0` y `1000` indica que el tipo de datos es sin signo: `unsigned`.

* Para construir nuevamente el código, es necesario ir a `Build` y seleccionar `Build blink-led`.

### f) Descarga del programa en el microcontrolador 
* Verifica que la tarjeta PSoC 5LP esté conectada a la PC.
* Confirma que el programador esté conecto a PSoC Creator a través del puerto USB
* Selecciona en el menú, `Debug-Select Debug Target...` y aparecerá un cuadro con el dispositivo encontrado `KitProg/xxxxxxxxx`, dar click en `Close`.
* Selecciona en el menú, `Debug-Program...`, nuevamente aparacerá una ventana similar, selecciona el dispositivo `KitProg/xxxxxxxxx`, y da click en `Port-acquire`.
* Aparecerá el nombre de nuestra tarjeta de desarrollo y microcontrolador `PSoC 5LP CY8C5888LT*-LP097`, selecciona el dispositivo.

![](https://github.com/rgunam/DAQ/blob/master/img/target.png)

* Finalmente, da click en `Ok-Connect` y verifica que la salida muestre la layenda `Device ... was successfully programmed`.