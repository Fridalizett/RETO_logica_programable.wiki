Picoblaze requiere de un código ensamblador .psm, en este caso ahí es donde se definieron las instrucciones exactas que se esperaban ejecutar para el sensor acelerómetro empleado y definir que señales serían las que se enviarían al puerto serial para ser recibidas por processing.
Haciendo uso del módulo UART es como se generó ésta transmisión de datos, gracias al puerto de salida Tx. 

Para esta solución se enviaron todos los datos recibidos por el acelerómetro para después generar instrucciones específicas en processing para manejarlos y emplearlos para generar el movimiento deseado.

Registros de los datos de las posiciones del sensor acelerómetro

```C
      NAMEREG     s0,         RegistroEntradaXLSB
      NAMEREG     s1,         RegistroEntradaXMSB
      NAMEREG     s2,         RegistroEntradaYLSB
      NAMEREG     s3,         RegistroEntradaYMSB
      NAMEREG     s4,         RegistroEntradaZLSB
      NAMEREG     s5,         RegistroEntradaZMSB
```

Registros de los puertos del módulo UART
```C
        NAMEREG     s6,         DatoSerial
	NAMEREG     s7,         EstadoTX
	NAMEREG     s8,         EstadoRX
	NAMEREG     s9,         LeidoRX
```
Declaración de puertos
```C
      CONSTANT    PuertoEntradaXLSB,         41
      CONSTANT    PuertoEntradaXMSB,         42
      CONSTANT    PuertoEntradaYLSB,         43
      CONSTANT    PuertoEntradaYMSB,         44
      CONSTANT    PuertoEntradaZLSB,         45
      CONSTANT    PuertoEntradaZMSB,         46

      CONSTANT    PuertoLeeListoTX,          11
      CONSTANT    PuertoEscribeDatoTX,       12
      CONSTANT    PuertoLeeDatoRX,           13
      CONSTANT    PuertoDatoListoRX,         14
      CONSTANT    PuertoDatoRXLeido,         15
      CONSTANT    PuertoSalida,              80
```
Escribiendo y cargando los datos de las posiciones para pasarlos al puero Tx UART para la transmisión de datos seriales
```C
      INPUT  RegistroEntradaXMSB,   PuertoEntradaXMSB
      LOAD   DatoSerial,            RegistroEntradaXMSB
      CALL   tx_uart
      INPUT  RegistroEntradaXLSB,   PuertoEntradaXLSB
      LOAD   DatoSerial,            RegistroEntradaXLSB
      CALL   tx_uart
```
Transmisión UART para comunicación serial
```psm
    INPUT               EstadoTX,         PuertoLeeListoTX
    COMPARE		EstadoTX,         02
    JUMP		Z,                tx_uart
    OUTPUT		DatoSerial,       PuertoEscribeDatoTX
    RETURN
```