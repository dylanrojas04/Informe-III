# Práctica RS232 con Raspberry Pi Pico

Este proyecto implementa y analiza la comunicación serial RS232 utilizando una Raspberry Pi Pico programada en MicroPython.
Se realizaron mediciones de tiempo de bit, análisis de tramas con distintas configuraciones de baudios y paridad, y comparaciones entre valores teóricos y experimentales usando un osciloscopio digital.

# Contenido

Configuración y uso de machine.UART en MicroPython.
Envío y recepción de caracteres ASCII.
Pruebas con paridad par, impar y sin paridad.
Cálculo de tiempo de trama y porcentaje de error.
Implementación de comunicación Half-Duplex y Full-Duplex entre dos Raspberry Pi Pico.

# Resultados

Errores porcentuales < 4 % en todas las pruebas.
Alta correspondencia entre valores teóricos y mediciones reales.
