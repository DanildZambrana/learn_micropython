# Led de Hola Mundo

Como programadores lo habitual al aprender un nuevo lenguaje es iniciar por imprimir un mensaje en pantalla con el
texto "Hola Mundo".

El equivalente en el mundo de la electronica es encender un led, ya que nos familiariza con el proceso de conectar el
mundo real con el microcontrolador.

## Componentes Necesarios

| Nombre del componente | Cantidad |
|-----------------------|----------|
| Raspberry Pi Pico     | 1        |

## Usando el led de la placa

Nuestra placa Raspberry Pi Pico tiene un led conectado a la placa, el cual podemos controlar con el microcontrolador.
![pico_led.png](assets/pico_led.png)

Para realizar este ejercicio necesitamos asegurarnos de tener instalado el micropython en nuestra placa, puedes
encontrar [aquí](../../00-configuracion/01-configuracion-de-la-placa.md).

Este es el codigo que utilizaremos para encender el led:

### Codigo

```py
import machine
import time

led = machine.Pin("LED", machine.Pin.OUT)

while True:
    led.toggle()
    time.sleep(1)
```

### Explicación del Código

Este es nuestro primer proyecto en micropython, el cual nos permite encender y apagar el led.

Para lograrlo estamos haciendo una serie de pasos:

1. `import machine`: Importa la librería `machine`, que nos da acceso a los componentes de hardware de la placa, como
   los pines (`Pin`).
2. `time`: Importa la librería `time`, que nos permite usar funciones relacionadas con el tiempo, como las pausas.
3. `led = machine.Pin("LED", machine.Pin.OUT)`
    * Creamos una variable llamada `led`.
    * Le asignamos un objeto de la clase `Pin`.
    * El primer parámetro, `LED`, es el nombre especial que MicroPython usa para referirse al LED integrado.
    * El segundo parámetro, `machine.Pin.OUT`, le dice a la placa que usaremos ese pin como salida (para enviar
      señal/voltaje).
4. `while True:`: Inicia un bucle infinito. El código dentro de este bloque se repetirá para siempre (mientras la placa
   tenga energía).
5. `led.toggle()`: Este método invierte el estado del pin. Si el LED estaba encendido, lo apaga. Si estaba apagado, lo
   enciende.
6. `time.sleep(1)`: Le dice al programa que se "duerma" o pause por 1 segundo. Esto es lo que nos permite ver el
   parpadeo. Sin esta línea, el LED cambiaría de estado millones de veces por segundo y lo veríamos como si estuviera
   encendido a media intensidad.

## Resultado

Al ejecutar el código, verás el LED verde de tu placa encendiéndose y apagándose una vez por segundo.

![hello_integrated_led.gif](assets/hello_integrated_led.gif)

## Referencias

- [Class Pin - Constructor](https://docs.micropython.org/en/latest/library/machine.Pin.html#machine.Pin)
- [Class Pin - Toggle](https://docs.micropython.org/en/latest/library/machine.Pin.html#machine.Pin.toggle)
- [Method sleep](https://docs.micropython.org/en/latest/library/time.html#time.sleep)
