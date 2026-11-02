El sistema dispone de tres sensores digitales que representan diferentes niveles del tanque y cinco indicadores luminosos asociados a sus condiciones operativas

<img width="729" height="251" alt="image" src="https://github.com/user-attachments/assets/ec0849d9-9812-4d20-9ddb-bb9931de4843" />

Los indicadores de nivel se activan cuando el sistema se encuentra en operación. El pulsador START habilita el funcionamiento y RESET lo desactiva.


## Implementación del protocolo Modbus RTU

La comunicación serial fue configurada utilizando un identificador de esclavo igual a 1, ocho bits de datos, sin paridad y un bit de parada.

Se utilizaron los siguientes grupos de datos:

Entradas discretas: direcciones 0 a 4, correspondientes a B1, B2, B3, START físico y RESET físico.

Bobinas: direcciones 0 y 1, destinadas a órdenes remotas de START y RESET.

Registros de entrada: direcciones 0 a 2, correspondientes al estado del tanque, activación del sistema y representación de indicadores LED.

Durante las pruebas, QModMaster permitió consultar las entradas digitales y enviar comandos mediante las bobinas, verificando el funcionamiento del protocolo con el Arduino.