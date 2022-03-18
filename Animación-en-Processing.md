Para crear la animación se siguieron diversos pasos previos para llegar al producto final, el siguiente es un enlace a una práctica previa para llegar a la animación final.

https://github.com/Fridalizett/Actividad_Reto/wiki

El programa para la animación se ha desarrollado a partir de una clase para crear diversos objetos, en este caso nuestro personaje, el cuál tendrá movimiento que será controlado a través de los datos que reciba del sensor acelerómetro y la tarjeta FPGA ARTY, por medio de comunicación serial.
El objeto cambiará de estado de acuerdo a la orden de movimiento que reciba cambiando entre los diferentes estados (forma y posición) del personaje generando así la animación del personaje además del movimiento por la ventana.

Librerías empleadas en el programa
```C
//Libreria para musica
import processing.sound.*;
//Libreria para puerto serial
import processing.serial.*; 
```
Lineas de código que permiten la comunicación serial
```C
Serial port;  // Create object from Serial class
int val;      // Data received from the serial port 
```
```C
if (0 < port.available()) {  // If data is available to read,
    val = port.read();            // read it and store it in val
  } 
```
A continuación se muestra la asignación de casos que determinan los diferentes estados de movimiento, ya sea a través del teclado o los valores de la comunicación serial. Información que es tomada por el método de la clase encargado de generar el movimiento de acuerdo a la posición seleccionada.
```C
void keyPressed() {
  switch(key) {
    case 'd': right = true; left=false; up=false; break;
    case 'a': left = true; right=false; up=false; break;
    case 'w': up = true; left=false; right=false; break;
  }
}

void serVal() {
  switch(val) {
    
    case 255: right = true; left=false; up=false; break;
    case 254: left = true; right=false; up=false; break;
    case 0: up = true; left=false; right=false; break;
  }
}
void keyReleased() {
  switch(key) {
    case 'd': right = false; break;
    case 'a': left = false; break;
    case 'w': up = false; break;
  }
}
```

Vídeo demo de la animación

https://youtu.be/4npJDqZz870
