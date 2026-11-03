13. ANÁLISIS DE RESULTADOS

El proyecto permitió evolucionar un prototipo de control local hacia una arquitectura con supervisión remota y capacidad de intercambio bidireccional de información. La validación de Modbus RTU demostró que los registros del Arduino podían ser consultados desde aplicaciones externas.
La incorporación de Python facilitó la integración de la comunicación serial con servicios HTTP y permitió centralizar el procesamiento de variables físicas, comandos remotos y sensores virtuales. La implementación de Ubidots proporcionó una interfaz desde la cual fue posible visualizar el estado del sistema y ejecutar órdenes de control. La simulación de sensores virtuales añadió una funcionalidad de experimentación que permite comparar diferentes condiciones de nivel sin modificar directamente el circuito.

Por otra parte, las dificultades de integración con CODESYS evidenciaron que el funcionamiento individual de dos componentes no garantiza su interoperabilidad directa. Esta situación resaltó la importancia de validar protocolos, configuraciones y respuestas de comunicación mediante herramientas de diagnóstico. En conjunto, el resultado constituye una implementación funcional de supervisión IoT y simulación lógica asociada a un prototipo físico, con una limitación identificada en la integración directa de la HMI CODESYS.

14. CONCLUSIONES

Primera conclusión. Se implementó satisfactoriamente un sistema de control de nivel de tanque basado en Arduino Uno, capaz de interpretar combinaciones de sensores digitales y representar sus estados mediante indicadores luminosos.

Segunda conclusión. La utilización del protocolo Modbus RTU permitió establecer una comunicación funcional entre Arduino y Python, facilitando tanto la lectura de variables como el envío de comandos.

Tercera conclusión. La integración con Ubidots permitió ampliar el alcance del sistema mediante supervisión remota y control bidireccional de START y RESET.

Cuarta conclusión. La implementación de sensores virtuales permitió incorporar una simulación lógica independiente de las entradas físicas, favoreciendo la comparación de estados y el análisis del comportamiento del sistema.

Quinta conclusión. La optimización de solicitudes HTTP y la detección automática de puertos seriales demostraron la importancia de diseñar soluciones que consideren aspectos prácticos de comunicación, disponibilidad y facilidad de operación.

Sexta conclusión. Aunque no se logró completar la integración directa CODESYS–Arduino, el desarrollo de la HMI y las pruebas realizadas permitieron identificar una limitación de interoperabilidad y adoptar una alternativa funcional para cumplir parte de los objetivos de integración digital.

Finalmente, el proyecto fortaleció competencias relacionadas con automatización, programación, comunicación industrial, integración IoT, diagnóstico técnico y documentación de sistemas.
