# Puerto Serie y módulo UART

Hasta el momento, hemos aprendido como manejar entradas/salidas del PSoC empleando tanto descripción de hardware (esquemáticos) y software (códigos en lenguaje C) para controlar y adquirir señales digitales. Sin embargo, cuando nos enfrentamos a la solución de problemas reales, es necesario incrementar el procesamiento (software) y por ende nuestro microcontrolador debe ser capaz de atender y realizar tareas de forma eficiente y con un tiempo mínimo de respuesta. Para ello, las **INTERRUPCIONES** son elementos que permiten priorizar la ejecución de procesos. Cuando el procesador detecta un evento, éste dispara una rutina de interrupción, la cual es atendida sin importar que otro procesos esté en curso.


***
## PARTE 1 - Controlando un LED con interrupción
El objetivo es contruir una aplicación usando el PSoC 5LP para controlar el LED de la tarjeta mediante el manejo de interrupciones. Al presionar el PUSH-BUTTON, el LED deberá parpadear durante un cierto periodo de tiempo, y después, al presionar otro PUSH-BUTTON, el LED deberá dejar de parpadear.
