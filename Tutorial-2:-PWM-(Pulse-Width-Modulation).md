## Manejo de puertos digitales y generación de señal PWM

Este proyecto tiene como objetivo generar una señal cuadrada modulada en ancho de pulso.
### 1) Crear un nuevo proyecto siguiendo las instrucciones del Tutorial 1. 
En este caso se recomienda nombrar al Workspace como PWM.

### 2) Colocar componentes
Abrir el archivo `TopDesign.cysch` y colocar el componente `PWM`, ubicada en `Digital` y en el submenú `Functions`.
![](https://github.com/rgunam/DAQ/blob/master/img/PWM.png)

### 3) Configurar componente
Doble click sobre el componente PWM para abrir la ventana de configuración. Cambie la opción `Implementation` a `Fixed Function`, y haga clikc en `OK`.

![](https://github.com/rgunam/DAQ/blob/master/img/PWM_config.png)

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
Finalmente, agregue y conecte un `Digital Output Pin` on la terminal `pwm` del bloque PWM.

![](https://github.com/rgunam/DAQ/blob/master/img/PWM_terminal.png)