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

```C
```