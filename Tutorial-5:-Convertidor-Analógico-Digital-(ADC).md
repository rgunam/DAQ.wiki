# Convertidores analógica a dgital (ADC)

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
El ADC Sigma-Delta se basa en un circuito modulador -un sistema de control retroalimentado que produce una señal de salida a partir de una señal de entrada- . La trayectoria de retroalimentación contiene un bloque integrador que integra (físicamente) la señal de salida para crea una señal de retroalimentación, también llamada señal estimada _x̂(t)_. Dicha señal es restada de la señal de original de entrada _x(t)_ para generar una señal de error _e(t)= x(t) - x̂(t)_. Esta última entra a un comparador de voltaje, el cual compara la señal de error con tierra (OV) y produce una señal de salida _y(t)_, la cual tiene un valor _V_ref_ o _-V_ref_



***
## PARTE 1 - Hola mundo UART