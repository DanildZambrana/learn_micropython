# Led de Hola Mundo - Con LED Externo

Bueno, una vez realizado el proyecto de led de hola mundo, ahora vamos a ver como hacerlo con un led externo.

## Componentes necesarios

| Nombre del componente | Cantidad |
|-----------------------|----------|
| Raspberry Pi Pico     | 1        |
| Protoboard            | 1        |
| LED                   | 1        |
| Resistencia 220 Ohm   | 1        |
| Cable "Jumper"        | 2        |

## Conexiones

Esta vez usaremos un esquematico estandar para presentar las conexiones.

![schematic.svg](assets/schematic.svg)

Como vemos, este esquema presenta la conexion del puerto GP15 a un led externo, teniendo una resistencia de 220 Ohm.

nuestra protoboard tendra la siguiente estructura:

![board.png](assets/board.png)

## Codigo
```py                                                                                        
from machine import Pin
from utime import sleep

led = Pin(15, Pin.OUT)
while True:
  led.toggle()
  sleep(0.5)
```

### Explicación del Código

Este codigo utiliza el modulo machine para acceder a los pines del microcontrolador y el modulo utime para pausar el programa durante un tiempo determinado.

La variable led es un objeto de la clase Pin que representa el pin GP15 del microcontrolador. Se configura como salida con el argumento Pin.OUT.

El bucle infinito while True ejecuta el codigo dentro de el indefinidamente. En cada iteracion, se invoca el metodo toggle() del objeto led, que cambia el estado del pin entre alto y bajo. Luego, se pausa el programa durante 0.5 segundos utilizando la funcion sleep() del modulo utime.

## Resultado


Este codigo permite encender y apagar el led externo conectado al pin GP15 del microcontrolador, con una frecuencia de 1 Hz.


## Referencias
- [LED](../../01-conceptos-fundamentales/led.md)
- [01_hello_integrated_led](../01_hello_integrated_led/README.md)
- [Class Pin - Constructor](https://docs.micropython.org/en/latest/library/machine.Pin.html#machine.Pin)
- [Class Pin - Toggle](https://docs.micropython.org/en/latest/library/machine.Pin.html#machine.Pin.toggle)
- [Method sleep](https://docs.micropython.org/en/latest/library/time.html#time.sleep)
- [Pin GP15](https://docs.micropython.org/en/latest/_images/pico_pinout.png)