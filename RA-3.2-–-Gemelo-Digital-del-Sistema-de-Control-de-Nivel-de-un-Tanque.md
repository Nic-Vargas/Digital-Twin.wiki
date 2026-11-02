## Introducción

El presente proyecto tiene como finalidad desarrollar un gemelo digital de un sistema automatizado de control de nivel de un tanque, integrando un prototipo físico basado en Arduino Uno, una interfaz de supervisión HMI desarrollada en CODESYS y una plataforma de Internet de las Cosas (IoT).

La propuesta busca representar digitalmente las condiciones de operación del tanque, supervisar las señales de sus sensores y explorar mecanismos de comunicación y control remoto mediante el protocolo Modbus.

El proyecto da continuidad al sistema desarrollado en la actividad RA 2.3, incorporando nuevas herramientas de comunicación, supervisión y adquisición de datos.

## Objetivos

Objetivo general

Desarrollar y evaluar una solución de gemelo digital para un sistema automatizado de control de nivel de un tanque, utilizando Arduino Uno, CODESYS, Modbus RTU y herramientas de integración IoT.

Objetivos específicos

Implementar la lectura de señales físicas y el control de indicadores del tanque mediante Arduino Uno.

Desarrollar una interfaz HMI que represente los estados operativos del sistema.

Configurar y evaluar la comunicación Modbus RTU entre el controlador físico y el entorno virtual.

Implementar un mecanismo de publicación de variables hacia una plataforma IoT.

Evaluar el funcionamiento de la solución mediante pruebas y evidencias documentadas.

## Arquitectura del sistema

El prototipo utiliza un Arduino Uno como controlador físico, encargado de leer tres entradas de nivel (B1, B2 y B3), gestionar las órdenes START y RESET y activar los indicadores LED según el estado del tanque.

El sistema incorpora comunicación Modbus RTU mediante el puerto USB-serial del Arduino. Se configuraron entradas discretas, bobinas y registros de entrada para exponer las variables del proceso.

La solución virtual se desarrolló en CODESYS mediante una HMI orientada a representar visualmente los niveles y condiciones de operación del tanque.

Como mecanismo adicional de integración IoT, se plantea utilizar un programa intermediario en Python que consulte los datos del Arduino por Modbus RTU y los transmita a Ubidots mediante Internet.

Nota de implementación: La comunicación directa entre Arduino y CODESYS presentó errores de tiempo de espera durante las pruebas. La comunicación Modbus sí fue validada mediante QModMaster. La integración con Ubidots se documentará una vez implementada y verificada.