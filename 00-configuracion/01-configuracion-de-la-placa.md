# Configuracion de la placa

En esta seccion se encuentran las configuraciones necesarias para empezar a trabajar con MicroPython en la placa Raspberry Pi Pico.

## Paso a paso
El proceso de instalacion de micropython es bastante sencillo.

Lo primero que debes hacer es conectar tu placa a tu computadora mientras presionas el boton de 'BOOTSEL'.

![pico_bootsel.png](assets/pico_bootsel.png)

Al hacer esto, la placa se mostrará como un dispositivo USB, que contiene 2 archivos:
1. `index.htm`: Contiene un archivo html que te redireccionara a la página de raspberry
2. `INFO_UF2.TXT`: Contiene información sobre la placa

Luego debes descargar el archivo correspondiente a la placa que estes usando.
Esto lo puedes hacer desde la página de Micropython

- [Pico](https://micropython.org/download/RPI_PICO/)
- [Pico W](https://micropython.org/download/RPI_PICO_W/)
- [Pico 2](https://micropython.org/download/RPI_PICO2/)
- [Pico 2 W](https://micropython.org/download/RPI_PICO2_W/)

El archivo descargado lo debes copiar al dispositivo USB que acabas de conectar (la placa)

Esto provocará que automaticamente se reinicie la placa, ya lista para ser usada.

## Referencias
- https://www.raspberrypi.com/documentation/microcontrollers/micropython.html#drag-and-drop-micropython
- https://micropython.org/download/?vendor=Raspberry%20Pi