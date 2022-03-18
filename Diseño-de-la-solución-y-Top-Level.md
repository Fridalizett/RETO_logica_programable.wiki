Para generar el diseño de la solución primero se generó un diagrama de los componentes que se usarían para el top level como referencia para su construcción.
Se definieron qué módulos y puertos serían necesarios para establecer la comunicación serial entre los dispositivos. 

Se añadieron los módulos UART, SPI, un registro para el puerto de entrada y por supuesto picoblaze.

Para el código en VHDL se añadieron los archivos necesarios para cada uno de los componentes mencionados para su posterior unión a través del alambrado en el Top Level del diseño jerárquico.

![98bd7269-52bb-4207-9e4d-e3aef4140c85](https://user-images.githubusercontent.com/100945720/158925641-6d575cac-dd55-4d91-9932-ddc0c318c895.jpg)

Las siguientes son las librerías empleadas en el programa top level
```C
library IEEE;
library work;
use IEEE.STD_LOGIC_1164.ALL;
```
Puerto del top level
```C
entity TOP_LEVEL_RETO is
  Port ( CLOCK: in std_logic;
        RESET : in std_logic;
        MISO : in STD_LOGIC;
        MOSI : out STD_LOGIC;
        SCLK : buffer STD_LOGIC;
        SS_N : buffer STD_LOGIC_VECTOR(0 DOWNTO 0);
        Tx : out STD_LOGIC;
        Rx : in STD_LOGIC);
end TOP_LEVEL_RETO;
```

Señales empleadas para la conexión entre componentes
```C
  SIGNAL sel : STD_LOGIC_VECTOR(7 downto 0);
  SIGNAL puerto : STD_LOGIC_VECTOR(7 downto 0);
  SIGNAL registro : STD_LOGIC_VECTOR (7 downto 0); 
  SIGNAL write : STD_LOGIC; 
  SIGNAL port_q : STD_LOGIC_VECTOR(7 downto 0);
  SIGNAL port_d : STD_LOGIC_VECTOR(7 downto 0);
  SIGNAL mux : STD_LOGIC_VECTOR(7 downto 0);
```


