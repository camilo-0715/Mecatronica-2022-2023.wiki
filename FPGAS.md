***
# Trabajo de clase
***

En estas sesiones estuvimos aprendiendo sobre las FPGAs y sobre como programarlas utilizando la aplicación de código libre IceStudio. A lo largo de todas las clases hemos ido viendo muchas por ejemplo como ahorrar tiempo y trabajo al trabajar con buses en vez de conectar todas las entradas y salidas a mano, a utilizar constantes, multiplexores, contadores, a como generar señales continuas de distinta frecuencia y a utilizar estas señales en distintos actuadores como LEDs o zumbadores, también hemos visto como utilizar motores con nuestras FPGAs y muchas más cosas en la que ha sido la parte amplia y divertida de todo el curso.

Estas son algunas de las fotos que he sacado unos pocos de los ejercicios que iba realizando mientras seguía las clases

Aquí podemos ver la utilización de etiquetas y buses

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/43432ab4eefd7638db876966ce733628bf7c0b2c/FPGAs/ejemplo_de_buses.png)

Y aquí un pequeño "juego" utilizando solo el hardware de la FPGA en el que encendiamos y apagabamos leds

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/bd8bf82e56eca76791da5a9a207fbfdd0857a7cb/FPGAs/ejemplo_juego.png)

Y aquí vemos un contador básico

![image](https://user-images.githubusercontent.com/78978326/201615666-65ab61c3-e59b-4dc7-8ed7-7af8da6a0941.png)

Estos solo son unos cuantos ejemplos a los que me acordé de sacarles una foto a medida que los iba realizando en clase pero la realidad es que hicimos muchas otras cosas con conceptos diferentes e incluso sensores y actuadores externos, esto se verá mas a fondo en la parte de los retos realizados en casa como trabajo individual

***
# Trabajo individual
***

## Diseño digital. FPGAs Libres. Icestudio

Los retos de esta parte consistían basicamente en instalarse icestudio en tu ordenador personal, comprobar que todo funcionara e instalar algunas colecciones para la realización de las siguientes prácticas. A continuación dejo una foto de iceStudio instalado en mi ordenador y de las colleciones que he añadido

![image](https://user-images.githubusercontent.com/78978326/209365550-f6f91e64-f33d-405f-b55d-44349799ca19.png)

## Domadores de bits

### Reto 1: Encender un LED
Este reto fue muy sencillo de realizar, simplemente tuve que poner un bit a 1 en uno de los leds de la Fpga, el cósdigo seria el siguiente.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_1_code.jpeg)

A continuación se muestra como el LED de la fpga se enciende

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_1_demo.jpeg)

### Reto 2: Encender dos LEDs

Este reto consta de tres partes, en la primera tenemos que seguir los siguientes puntos: 

    1.  Copy & paste del reto 1

    2.  NO PUEDE HABER DOS SALIDAS IGUALES!!

    3.  Tampoco puede tirar dos cables a la misma salida

    4.  IDEA: Dos circuitos en paralelo

    5.  Colocar un bit 0 sobre un bit a 1

    6.  Mostrar que se colocan unos bloques sobre otros para sustituir

    7.  Borrar bloque 0

    8.  Tirar un segundo cable

    9.  Mover el cable
Estas especificaciones las cumplimos con las siguiente secuencia de bloques de icestudio

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_2_code_1.jpeg)

En la siguiente imagén vemos como los dos led se encienden.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_2_demo_1.jpeg)

En el punto número dos de este reto se nos pide encender 4 LEDs en vez de 2, Para esto simplemente añadimos otros led más como salida y los conectamos al circuito que teniamos antes de esta manera.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_2_code_2.jpeg)

En la siguiente imagén podemos ver los cuatro LEDs encendidos con una ejecución de esto código

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_2_demo_2.jpeg)

Por último en la tercer parte de este se nos pide encender todos los 8 LEDs presentes en la FPGA, para esto simplemente duplicamos los dos circuitos que antes nos proporcionaban la activación de 4 LEDs, añadiendo a estos nuevos circuitos los LEDs restantes como salidas, como se ve en el código de a continuación.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_2_code_3.jpeg)

Como vemos en la siguiente imagén al cargar este código en la FPGA se encienden todos los LEDs

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/reto_2_demo_3.jpeg)

### Reto 3: Encendiendo un LED con etiquetas

Este ejercicio es igual que el primer ejericio, con el cambio de que ahora incorporaremos las etiquetas. Para incorporar estas herramientas simplemente sustituimos las conexiones directas con conexiones mediante etiquetas obteniendo un resultado parecido al siguiente.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_3_code.jpeg)

Y como vemos a continuación al cargar este código se enciende el LED número 7.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_3_demo.jpeg)

### Reto 4: Pulsador controlando un LED
En este reto, crearemos un mecanismo muy simple, controlaremos un LED conun pulsador, en nuestro caso elegiremos controlar el LED 7 con el pulsador SW1

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_4_code.jpeg)

En el siguiente GIF se puede comprobar como al cargar este código en la alahambra II tenemos el resultado pedido.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/ccb40ef305f4deadec16eb1284285854830b9e33/FPGAs/domador_de_bits/Reto_4_demo_AdobeExpress.gif)

### Reto 5: Dos pulsadores controlando un LED cada uno

Para este reto simplemente duplicamos el circuito anterior creando otro circuito en paralelo en el cual seleccionamos el otro pulsador (SW2) como entrada y cualquier otro led como salida para que cada pulsador controle un LED.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_5_code.jpeg)

En el Gif de a continuación se puede comprobar como este código cargado en la alhambra funciona perfectamente.


![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_5_demo_AdobeExpress.gif)

### Reto 6: Pulsador invertido
Para este reto copiaremos el código del reto 4 pero ahora incluiremos una puerta NOT para que el comportamiento sea completamente el contrario (cuando apretamos el pulsador el LED se apaga y cuando lo soltamos se enciende).

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_6_code.jpeg)

A continuación se puede ver el funcionamiento del código en un nuevo GIF

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_6_demo_AdobeExpress.gif)

En la segunda parte de este apartado se nos pide que conectemos otro LED sin la puerta NOT para comparar, así añadimos un circuito en paralelo con estas características.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_6_code_2.jpeg)

Cargamos este código en nuestra FPGA y comprobamos el funcionamiento de ambos circuitos

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_6_demo_2_AdobeExpress.gif)

### Reto 7: Dos LEDs en oposición de fase

En este ejercicio partiremos del código del ejercicio anterior. Pero antes de pasar la puerta NOT sacaremos una conexión del pulsador la cuál llevaremos a otro LED de esta manera en todo momento uno de los dos LEDs tendrá una señal a 1 independientemente que estemos apretando el pulsador o no de y por lo tanto siempre habrá uno de los LEDs encendidos apretemos o no el pulsador

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/3793f88fa669a2d5c0999dc97ef5953058f7b7d3/FPGAs/domador_de_bits/Reto_7_code.jpeg)

Como vemos a continuación, tenemos un comportamiento sin fisuras

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_7_demo_AdobeExpress.gif)

En la segunda parte de este reto nos proponen que con un único pulsador hacer que se enciendan los LEDs pares al apretarlo, y los impares al soltarlo. Este código simplemente es ampliar el código del primer apartado conectando todos los LEDS al pulsador y conectando con la puerta NOT los LEDs impares.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_7_code_2.jpeg)

y Nuevamente podemos comprobar que el código funciona con una ejecución que adjunto en modo de gif.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_7_demo_2_AdobeExpress.gif)

### Reto 8: Dos leds y dos pulsadores en buses
En este reto experimentaremos un poco más con los buses, para ello se nos piden conectar 2 LEDs a los dos pulsadores, mediante buses. esto lo conseguí con el siguiente código.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_8_code.jpeg)

y como llevamos haciendo varios retos veremos el funcionamiento del código en el gif de a continuación

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/e70f4bee5dd25b665d69b1c033f06b681a7d3cfa/FPGAs/domador_de_bits/Reto_8_demo_AdobeExpress.gif)

### Reto 9: Etiquetas y buses

Este reto consistía en crear exactamente el mismo circuito del reto anterior pero realizando las conexiones en vez de con cables, con eqtiquetas.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/66e8a2e7a344ed37ce5ce356d54b94dacf2ad196/FPGAs/domador_de_bits/Reto_9_code.jpeg)

Como vemos en el gif de a continuación el código funciona igual al anterior

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/e70f4bee5dd25b665d69b1c033f06b681a7d3cfa/FPGAs/domador_de_bits/Reto_9_demo_AdobeExpress.gif)

### Reto 10: Mostrando un número en los 8 LEDs
Este ejericicio consistia en representar un número en binario mediante los LEDs de la FPGA representando un LED ecendedido un bit a 1 y un LED apagado un LED a 0. El número que elegí representar fue el 100

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/e70f4bee5dd25b665d69b1c033f06b681a7d3cfa/FPGAs/domador_de_bits/Reto_10_code.jpeg)

Ahora vemos una foto del número representado

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/e70f4bee5dd25b665d69b1c033f06b681a7d3cfa/FPGAs/domador_de_bits/Reto_10_demo.jpeg)

### Reto 11: Separando y juntando buses
En este reto nos pedían tres requisitos con respecto al circuito anterior, Separar la constante de 8 bits en 2 de 4, Volver a juntarla con Join, Mostrar resultado en 8 leds.

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/e70f4bee5dd25b665d69b1c033f06b681a7d3cfa/FPGAs/domador_de_bits/Reto_11_code.jpeg)

En la siguiente imagén podemos ver una representación del número 100 en la placa

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/965662d29442eee6df1a246a049534b02b3c7786/FPGAs/domador_de_bits/Reto_11_demo.jpeg)


## Domadores de bits. Continuación

## Señales y tiempo

### Reto 1: Generar notas musicales
En esto reto se nos propone hacer los calculos pertinentes y el código necesario para generar una señal que en un zumbador nos genere las notas do, re, mi y fa ,sin embargo, de forma personal y con el fin de enontrar terminar la escala musical, también añadí a mi solución las notas sol, la y si.

Lo primero de todo era realizar los calculos para hallar la manera de emitir cada nota, para ello primero necesitaba la frecuencia de cada nota. En una breve búsqueda de internet encontre que las notas do, re, mi, fa, sol, la y si se correpsondían a las frecuencias 261.6 hz, 294 hz, 330 hz, 349 hz, 392 hz, 440 hz y 494 hz respectivamente con esto en mente calculamos cada nota y los bits necesarios para tocarla:

Nota do: en la imagén de a continuación vemos el cálculo que se realizó para encontrar el módulo necesario para emitir una señal capaz de reproducir esta nota y el número de bits necesarios para crear esta señal, ademas del código para generar la nota

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/965662d29442eee6df1a246a049534b02b3c7786/FPGAs/notas_musicales/multimedia/do_code.jpeg)

En este enlace podremos encontrar un video en mi canal de youtube, emitiendo la señal generada a traves de un zumbador tocando así la nota do

[ENLACE AL VIDEO EN EL QUE SE TOCA LA NOTA DO](https://youtube.com/shorts/ntEl6mznHgU?feature=share)

Nota Re: en la imagén de a continuación vemos el cálculo que se realizó para encontrar el módulo necesario para emitir una señal capaz de reproducir esta nota y el número de bits necesarios para crear esta señal, ademas del código para generar la nota

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/965662d29442eee6df1a246a049534b02b3c7786/FPGAs/notas_musicales/multimedia/re_code.jpeg)

En este enlace podremos encontrar un video en mi canal de youtube, emitiendo la señal generada a traves de un zumbador tocando así la nota re

[ENLACE AL VIDEO EN EL QUE SE TOCA LA NOTA RE](https://youtube.com/shorts/wJrXMXKODe8?feature=share)

Nota Mi: en la imagén de a continuación vemos el cálculo que se realizó para encontrar el módulo necesario para emitir una señal capaz de reproducir esta nota y el número de bits necesarios para crear esta señal, ademas del código para generar la nota

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/a8b746bae5fb5c6bdddd654bf5e80573b2cc76bd/FPGAs/notas_musicales/multimedia/nota_mi_code.jpeg)

En este enlace podremos encontrar un video en mi canal de youtube, emitiendo la señal generada a traves de un zumbador tocando así la nota mi

[ENLACE AL VIDEO EN EL QUE SE TOCA LA NOTA MI](https://youtube.com/shorts/ly866blFucY?feature=share)

Nota Fa: en la imagén de a continuación vemos el cálculo que se realizó para encontrar el módulo necesario para emitir una señal capaz de reproducir esta nota y el número de bits necesarios para crear esta señal, ademas del código para generar la nota

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/a8b746bae5fb5c6bdddd654bf5e80573b2cc76bd/FPGAs/notas_musicales/multimedia/nota_fa_code.jpeg)

En este enlace podremos encontrar un video en mi canal de youtube, emitiendo la señal generada a traves de un zumbador tocando así la nota fa

[ENLACE AL VIDEO EN EL QUE SE TOCA LA NOTA FA](https://youtube.com/shorts/PwOZRVvzU3o?feature=share)

Nota sol: en la imagén de a continuación vemos el cálculo que se realizó para encontrar el módulo necesario para emitir una señal capaz de reproducir esta nota y el número de bits necesarios para crear esta señal, ademas del código para generar la nota

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/a8b746bae5fb5c6bdddd654bf5e80573b2cc76bd/FPGAs/notas_musicales/multimedia/nota_sol_code.jpeg)

En este enlace podremos encontrar un video en mi canal de youtube, emitiendo la señal generada a traves de un zumbador tocando así la nota sol

[ENLACE AL VIDEO EN EL QUE SE TOCA LA NOTA SOL](https://youtube.com/shorts/oS6IJvhA524?feature=share)

Nota la: en la imagén de a continuación vemos el cálculo que se realizó para encontrar el módulo necesario para emitir una señal capaz de reproducir esta nota y el número de bits necesarios para crear esta señal, ademas del código para generar la nota

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/965662d29442eee6df1a246a049534b02b3c7786/FPGAs/notas_musicales/multimedia/la_code.jpeg)

En este enlace podremos encontrar un video en mi canal de youtube, emitiendo la señal generada a traves de un zumbador tocando así la nota la

[ENLACE AL VIDEO EN EL QUE SE TOCA LA NOTA LA](https://youtube.com/shorts/TS9Rydk9lBs?feature=share)

Nota si: en la imagén de a continuación vemos el cálculo que se realizó para encontrar el módulo necesario para emitir una señal capaz de reproducir esta nota y el número de bits necesarios para crear esta señal, ademas del código para generar la nota

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/965662d29442eee6df1a246a049534b02b3c7786/FPGAs/notas_musicales/multimedia/si_code.jpeg)

En este enlace podremos encontrar un video en mi canal de youtube, emitiendo la señal generada a traves de un zumbador tocando así la nota si

[ENLACE AL VIDEO EN EL QUE SE TOCA LA NOTA SI](https://youtube.com/shorts/4RbSqQ1w-5g?feature=share)

### Reto 2: Tocar la escala musical

En este reto nos proponen crear un circuito que toque las 4 notas musicales propuestas en el reto anterior una a continuación de la otra con una separación de 1 segundo entre si, sin embargo como yo en vez de 4 notas hice 7 (do, re, mi, fa, sol, la , si) en vez de 4 notas tocaré 5 seguidas.

El código que programé para conseguir esto consiste en los 7 generadores de cada nota, conectados todos a un multiplexor de 8 a 1 el cuál tiene conctada la salida a un pin en el cuál pondremos un zumbador. Además en el último hueco sobrante del multiplexor conectamos un bit a 0. Luego conectamos una constante con valor 1 a un corazón de bombeo de tics (así obtenemos tics cada segundo ) y esto lo conectamos a un contador de 2 bits el cual irá a la entrada set del multiplexor. Así el corazón bombeara tics cada segundo que harán incrementar el contador y este hará que vaya cambiando que entrada deja pasar el multiplexor de 0 a 7. Como tenemos conectada una señal a cada entrada del multiplexor esté irá dejando pasar hacía el zumbador una señal distinta cada segundo menos al llegar a la entrada 7 dondo como hay un bit a 0 no se emitira ningún ruido (habrá un parón al final de cada escala). A continuación podemos ver este código en icestudio

![](https://github.com/camilo-0715/Mecatronica-2022-2023/blob/a8b746bae5fb5c6bdddd654bf5e80573b2cc76bd/FPGAs/escala_notas_musicales/multimedia/escala_musical_code.jpeg)

finalmente en el enlace siguiente podremos ver un video en mi canal de youtube ejecutando este último y viendo como se reproduce la escala musical con intervalos de 1 segundo.

[ENLACE AL VIDEO DE LA ESCALA MUSICAL](https://youtube.com/shorts/VHhDlRYOpRg?feature=share)


## Control digital de motores