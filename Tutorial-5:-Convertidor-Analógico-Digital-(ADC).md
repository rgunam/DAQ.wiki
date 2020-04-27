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

# 1) Crear un nuevo proyecto en el PSoC creator llamado `ADC_LED`.

# 2) Agregar los siguientes componentes al esquemático:
`SAR ADC, Analog Pin, Digital Output Pin`