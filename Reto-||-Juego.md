Welcome to the RETO_logica_programable wiki!

A01275226 Frida Lizett Zavala Pérez
A01735696 Azul Nahomi Machorro Arreola

Diseño con lógica programable | Reto



***

El objetivo de este reto es generar un sistema embebido inteligente que forme parte de un sistema ciber-físico, esto lo implementaremos en un videojuego, el cual consiste en usar una tarjeta de desarrollo de FPGAs Arty para demostrar la funcionalidad de PicoBlaze, el cual leerá el valor de un sensor, en este caso acelerómetro y simular el movimiento de un objeto en nuestro videojuego, para lo cual la tarjeta necesita entablar una comunicación serial con la laptop.

La tarjeta Arty en este caso fue programada a través de lenguaje ensamblador, y por medio de vivado simulamos los componentes necesarios para la comunicación y almacenamiento de datos. Por medio de Processing creamos el diseño del juego y se crearon las variables para la comunicación serial que se tiene con el sistema embebido para así crear el sistema ciber-físico.

El sensor que usamos es el acelerómetro, este es un transductor de aceleración que mide su propio movimiento en el espacio, en nuestro caso usamos las posiciones del acelerometro en binario y hacemos que PicoBlaze lea estas y usando el componente UART se mandan al periférico de salida, en este punto es donde la comunicación serial empieza a llevarse a cabo ya que estas posiciones que obtenemos se usan el el processing para que de acuerdo a lo ya establecido nuestro objeto se mueva.

Video explicativo del reto
https://youtu.be/wAh51y8RTNc