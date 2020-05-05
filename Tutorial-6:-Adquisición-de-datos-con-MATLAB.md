# Puerto serie con MATLAB

Para fines de automatizar sistemas de instrumentación es necesario que nuestro PsOC interactúe con la computadora de forma versátil y personalizada. A diferencia de los programas para puerto serial, con MATLAB podemo crear programas capaces de escribir al, y recibir del PSoC información para adquirir datos, controlar funciones y realizar tareas propias de un instrumento científico. 

En este tutorial encontrarás para su descarga las siguientes aplicaciones de MALTAB y PSoC 5LP:

1. Un programa de MATLAB que controla el encendido y apagado del LED de la tarjeta PSoC desde MATLAB. Es totalmente similar al del Tutorial 4: UART, pero esta vez diseñamos nuestra terminal serial en MATLAB. 

**Descarga [AQUÍ](https://github.com/rgunam/DAQ/blob/master/UART.zip) la carpeta comprimida con los programas de la aplicación UART - MATLAB.**

2. Un programa en el que el PSoC lee el convertidor analógico digital del PSoC, el cual tiene un potenciómetro conectado a la terminal analógica de la tarjeta. El dato leído es procesador para ser transmitido por UART a la computadora, en donde, un programa de MATLAB realiza la lectura del puerto serie y grafica en "tiempo real" los datos del potenciómetro.

**Descarga [AQUÍ](https://github.com/rgunam/DAQ/blob/master/ADC%20-%20UART.zip) la carpeta comprimida con los programas de la aplicación ADC- UART - MATLAB.**

_Nota: Para la conexión del potenciométro, un extremo va a GND, el otro extremo a VDD, y el pin central a la terminal P3[2] del PSoC_. 

3. Un programa en el que el PSoC genera una señal senoidal a través de su convertidor Digital-Analógico (DAC) en modo WAVEDAC (waveform generator DAC), la señal es leída por el convertidor ADC del propio y microcontrolador, y los datos asociados a las lecturas son enviadas a través del puerto UART. Finalmente, los datos son recibidos por un programa de MATLAB en la computadora, quien los grafíca en tiempo real. 

**Descarga [AQUÍ](https://github.com/rgunam/DAQ/blob/master/DAC-ADC-UART.zip) la carpeta comprimida con los programas de la aplicación DAC - ADC - UART - MATLAB.**

_Nota: La señal senoidal se genera por la termina P3[6] del PSoC y debe conectarse directamente mediante un cable a la terminal P3[2] del PSoC_. 

4. Un programa en el que el PSoC genera una señal analógica a través de su convertidor Digital-Analógico (DAC) en VDAC (voltage-DAC), la señal es leída por el convertidor ADC del propio y microcontrolador, y los datos asociados a las lecturas son enviadas a través del puerto UART. Finalmente, los datos son recibidos por un programa de MATLAB en la computadora, quien los grafíca en tiempo real. 

**Descarga [AQUÍ](https://github.com/rgunam/DAQ/blob/master/VDAC-ADC-UART.zip) la carpeta comprimida con los programas de la aplicación VDAC - ADC - UART - MATLAB.**

_Nota 1: La señal senoidal se genera por la termina P3[6] del PSoC y debe conectarse directamente mediante un cable a la terminal P3[2] del PSoC_. 

_Nota 2: El programa genera una señal rampa creada a partir de un simple ciclo `for`. Prueba quitando el ciclo y escribiendo el valor del DAC para diferentes valores._
