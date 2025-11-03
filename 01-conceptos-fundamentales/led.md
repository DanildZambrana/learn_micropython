# Concepto: El LED (Diodo Emisor de Luz)

Un LED (del inglés Light-Emitting Diode o Diodo Emisor de Luz) es un componente electrónico básico que convierte la
electricidad en luz. Es un tipo especial de diodo, lo que significa que solo permite que la electricidad fluya en una
dirección.

## Símbolo Esquemático

En los diagramas de circuitos, el LED tiene un símbolo muy parecido al de un diodo estándar, pero con dos flechas que
indican que emite luz.

<img src="../assets/led_symbol.png" width="200" alt="Símbolo de un LED"/>

La flecha dentro del símbolo apunta en la dirección en que fluye la corriente (del Ánodo al Cátodo).

## Polaridad: Ánodo (+) y Cátodo (-)

Dado que es un diodo, un LED tiene polaridad. Esto significa que debe conectarse de la manera correcta para funcionar.

- Ánodo (+): Es el terminal positivo. Debe conectarse al lado de mayor voltaje (ej. un pin GPIO de 3.3V).
- Cátodo (-): Es el terminal negativo. Debe conectarse al lado de menor voltaje (ej. tierra o GND).

Si lo conectas al revés, no se quemará, simplemente no
encenderá.

<img src="../assets/led_direction.png" width="298" alt="Dirección de la corriente del LED"/>

## Cómo Identificar la Polaridad

En un LED físico, puedes identificar el Ánodo (+) y el Cátodo (-) de dos maneras:

- Por las patas: La pata más larga es el Ánodo (+). La pata más corta es el Cátodo (-).
- Por la carcasa: El lado de la carcasa de plástico que es plano (o tiene una muesca) indica el Cátodo (-).
- Por dentro: Mirando dentro del LED, la pieza de metal más pequeña (poste) es el Ánodo (+), y la pieza más grande
  (yunque) es el Cátodo (-).

    <img src="../assets/led_schem.png" width="298" alt="Identificación de Ánodo y Cátodo"/>

## ¿Por qué usar una Resistencia? (Ley de Ohm)

Esta es la parte más importante de trabajar con LEDs.
Un LED no es una bombilla. Una bombilla tiene una resistencia interna alta que limita la corriente que consume. Un LED,
en cambio, tiene una resistencia interna
casi nula.

Si conectas un LED directamente a una fuente de voltaje (como los 3.3V de tu Raspberry Pi Pico), este
intentará consumir una cantidad "infinita" de corriente, quemándose instantáneamente.

Para evitar esto, siempre debemos usar una resistencia limitadora de corriente en serie con el LED.

#### La Fórmula (Ley de Ohm)

Para calcular la resistencia mínima que necesitamos, usamos la Ley de Ohm. La fórmula es:

$$R = \frac{V_{\text{fuente}} - V_D}{I}$$

Explicación de las Variables

- $R$ (Resistencia): El valor de la resistencia que necesitamos, medido en
  Ohmios ($\Omega$).
- $V_{\text{fuente}}$ (Voltaje de la Fuente): El voltaje que entrega nuestro pin. En la Raspberry Pi
  Pico, este valor es 3.3V.
- $V_D$ (Voltaje Directo o Caída de Voltaje): Es el voltaje que el LED "consume" para encender.
  Este valor depende del color del LED.
- $I$ (Corriente Directa): Es la corriente (amperaje) que queremos que fluya por el LED para que brille de forma segura.
  Se mide en Amperios (A).

### Obteniendo los Valores

- $V_{\text{fuente}}$: Fácil. Para la Pico W es 3.3V.
- $V_D$ (Caída de Voltaje): La única forma 100% precisa es ver el datasheet (hoja de datos) del LED o medirlo con un
  multímetro en modo diodo. Sin embargo, puedes usar estos valores estándar aproximados:
    - Rojo: ~1.8VVerde /
    - Amarillo: ~2.1V
    - Azul / Blanco: ~3.0V

$I$ (Corriente): Un valor estándar, brillante y seguro para la mayoría de los LEDs de 5mm es 20 miliamperios (mA), que
es igual a 0.020 Amperios (A)

###Ejemplo de Cálculo

Calculemos la resistencia para un LED Rojo conectado a nuestra Pico W.
- $V_{\text{fuente}} = 3.3V
- $$V_D = \sim 1.8V$ (valor típico para un LED rojo)
- $I = 0.020A$ (20mA)

$$R = \frac{3.3V - 1.8V}{0.020A}$$

$$R = \frac{1.5V}{0.020A}$$

$$R = 75 \Omega$$

El cálculo nos da 75 $\Omega$. Como 75 $\Omega$ no es un valor comercial muy común, elegimos el valor estándar más cercano por encima, como 82 $\Omega$ o
100 $\Omega$.

### ¿Por qué se usan tanto las resistencias de 220Ω o 330Ω?

En los kits de inicio es muy común ver resistencias de 220 $\Omega$ o 330 $\Omega$. ¿Por qué?

Hagamos el cálculo al revés con una resistencia de 220 $\Omega$:

$$I = \frac{3.3V - 1.8V}{220 \Omega} = \frac{1.5V}{220 \Omega} \approx 0.0068A$$

Esto es 6.8mA. Esta corriente es mucho menor que el máximo de 20mA, lo que significa que el LED brillará (un poco menos, pero perfectamente
visible) y funcionará de forma extremadamente segura, dándonos un gran margen de error.

## Conclusión: 
Para empezar, una resistencia de 220 $\Omega$ o 330 $\Omega$ es una apuesta segura para casi cualquier LED estándar con una Pico.


# Referencias
- https://es.wikipedia.org/wiki/Led
- https://www.farnell.com/datasheets/1498852.pdf
- 