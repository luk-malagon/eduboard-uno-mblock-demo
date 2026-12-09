# EduBoard UNO · Demo EduWit

**Demo de portafolio con información limitada.**

Práctica de robótica educativa basada en la extensión de EduBoard UNO para mBlock. Ilustra cómo se arma un programa por bloques y cómo un evento activa las acciones de una placa virtual.

## Cómo probarlo

Descarga o clona el repositorio y abre [index.html](./index.html) en un navegador. El visor usa HTML, CSS y JavaScript y se ejecuta con una placa virtual.

1. En modo **En vivo**, pulsa **Ejecutar**. El LED1 se enciende, espera y se apaga siguiendo la secuencia inicial.
2. Agrega un bloque de zumbador y usa las flechas para cambiar su posición. Ejecuta el programa y observa el estado del zumbador en pantalla.
3. Cambia a **Cargar**, selecciona **Al presionar el botón** y pulsa **Cargar en la placa**. Luego elige **Pulsar botón** en la placa virtual para ejecutar la secuencia que guardaste.

## Implementación y alcance

El editor permite agregar, quitar y reordenar instrucciones. En el modo En vivo, el visor recorre la secuencia del editor y resalta la instrucción activa. En el modo Cargar, guarda una copia del programa en la placa virtual y la ejecuta cuando se activa el evento elegido.

## Ampliación propuesta para la maestría

Evaluar un tutor que detecte errores en secuencias de bloques y sugiera pistas. Comparar sus diagnósticos con reglas de validación en ejercicios reservados para la evaluación.
