# Puerto Serie y módulo UART

Hasta el momento, hemos aprendido como manejar entradas/salidas del PSoC empleando tanto descripción de hardware (esquemáticos) y software (códigos en lenguaje C) para controlar y adquirir señales digitales. Sin embargo, cuando diseñamos sistemas de instrumentación, o trabajos con diversos instrumentos comerciales, es necesario implementar comunicaciones digitales. El **puerto serie** es uno de los elementos físicos que permiten la comunicación entre dispositivos. Desde el punto de vista lógico, es decir, cómo se transmiten los datos, el puerto serie es capaz de manejar diversos protocolos RS-232, RS-485, I2C, SPI, por mencionar algunos. Particularmente, el RS-232 es el protocolo que con mayor frecuencia encontraremos en dispositivos digitales. En este sentido, el PSoC es capaz de manejar al puerto serie y al RS-232 a tavés del módulo UART (_Universal Asynchronous Receiver-Transmiter_), el cual nos permitirá en primera instancia comunicar a la tarjeta de desarrollo con una computadora personal.


***
## PARTE 1 - Hola mundo UART
El objetivo es construir una aplicación usando el PSoC 5LP para implementar un módulo UART que sea capaz de establecer comunicación bidireccional con nuestra computadora.

# 1) Creación del esquemático

**Módulo UART**

Colocar en el esquemático de nuestro proyecto el bloque UART[v2.50], ubicado en `Component Catalog -> Communications -> UART[V2.50]`.

![](https://github.com/rgunam/DAQ/blob/master/img/uart_block.PNG)

Para configurar el módulo UART, hacemos doble click sobre el seleccionando. La configuración debe realizar en la pesaña `Configure` como se muestra a continuación

![](https://github.com/rgunam/DAQ/blob/master/img/config_uart.png)