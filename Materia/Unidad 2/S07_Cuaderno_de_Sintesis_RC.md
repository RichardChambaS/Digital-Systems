# Cuaderno de Síntesis — Sistemas Digitales

| Datos | Registro |
| --- | --- |
| Estudiante | Richard Ariel Chamba Santin |
| Unidad | Unidad 2 |
| Semana del curso | Semana 7 |

| Fecha de clase | Tema |
| --- | --- |
| 01/12/2026 | Fundamentos de comunicación serial y UART |
| 02/12/2026 | Buses síncronos I²C y SPI |

## 01/12/2026 — Fundamentos de comunicación serial y UART

### Síntesis de clase

**Byte → trama → bits enviados en serie → receptor.** En una interfaz serial los bits viajan uno tras otro por cada línea de datos. La trama combina los datos con las señales de control necesarias para interpretarlos.

**UART** : Es una interfaz asíncrona. Cada equipo usa su propio reloj y ambos configuran la misma velocidad y el mismo formato de trama. Para sincronizarse, el receptor detecta la bajada del bit de inicio y toma una muestra cerca del centro de cada bit. (Cuidado) Algo a tener en cuenta dentro del ESP32 este transmite a 115 200 baudios y el Monitor Serie está en 9600 y puede pasar que aparecezcan caracteres incorrectos.

- **Trama 8N1** — reposo en `1` → inicio en `0` → 8 bits de datos (LSB primero) → parada en `1`. La `N` indica que la trama va sin paridad.
- **Conexión cruzada** — `TX A → RX B` y `TX B → RX A`, con `GND` común. Las líneas separadas permiten enviar y recibir al mismo tiempo.
- **Monitor Serie** — `PC ↔ USB ↔ CP2102 o CH340 ↔ UART0 del ESP32`. El chip de la placa convierte entre los dos protocolos.

| UART del ESP32 estudiado | Pines y uso |
| --- | --- |
| `Serial` (UART0) | TX en GPIO1 y RX en GPIO3. Se usa para el Monitor Serie y la carga del programa. |
| `Serial1` (UART1) | Los pines se especifican al iniciar. |
| `Serial2` (UART2) | RX en GPIO16 y TX en GPIO17 en el ejemplo de clase. Se puede usar para conectar otro dispositivo. |

### Actividades y ejercicios

| Ejercicio | Desarrollo |
| --- | --- |
| Duración de un bit a 9600 baudios | `1 ÷ 9600 s ≈ 104,2 µs`. En esta señal binaria se transmite un bit por símbolo. |
| Enviar `Hola` a 9600 baudios en 8N1 | 4 caracteres × 10 bits por trama = 40 bits → `40 ÷ 9600 s ≈ 4,17 ms`, al enviar solo las cuatro letras. |
| Escribir la trama de `B` | `B = 0x42` → `0` de inicio → `0 1 0 0 0 0 1 0` de datos desde `b0` hasta `b7` → `1` de parada. |

### Lectura y palabras clave

La lectura relaciona el bit de inicio con el muestreo al centro y explica por qué la velocidad debe coincidir en los dos equipos.

- **Baudio** — símbolo transmitido por segundo.
- **LSB** — bit menos significativo. En UART sale primero.
- **Búfer** — memoria temporal donde esperan los bytes hasta que el programa los lee.

## 02/12/2026 — Buses síncronos I²C y SPI 
(Este día tambien se acabó un poco del UART pero la info la coloqué en el día anterior.)

### I²C — un bus compartido

**ESP32 → dirección del periférico → confirmación → intercambio de datos.** El controlador inicia la comunicación y marca el ritmo con `SCL`. Los dispositivos comparten `SDA` para los datos y se identifican por una dirección. En el ESP32 DevKit de la clase se usan GPIO21 para `SDA` y GPIO22 para `SCL`. Las líneas se conectan por su nombre y comparten `GND`.

**Escritura → `START → dirección de 7 bits + R/W (0) → ACK → dato (MSB primero) → ACK → STOP`.** Con `R/W = 1` el controlador solicita una lectura. Durante los bits de datos, `SDA` cambia con `SCL` en bajo y se lee con `SCL` en alto. Las condiciones `START` y `STOP` se distinguen porque `SDA` cambia con `SCL` en alto.

| Concepto | Qué sucede en el bus |
| --- | --- |
| Drenaje abierto | Un dispositivo puede llevar la línea a `0` o soltarla. La resistencia `pull-up` devuelve la línea a `1` cuando todos la sueltan. |
| `ACK` | En el noveno pulso, quien recibe lleva `SDA` a `0` para confirmar. |
| `NACK` | En el noveno pulso, `SDA` queda en `1`. Puede indicar que la dirección quedó sin respuesta o que terminó una lectura. |

### SPI — selección por cable e intercambio simultáneo

**`CS = 0` → el controlador genera pulsos en `SCK` → salen bits por `MOSI` y entran por `MISO` → `CS = 1`.** Cada periférico tiene su propia línea `CS`. En cada pulso pueden circular bits en ambos sentidos. Si el controlador solo quiere leer, envía un byte de relleno para generar los pulsos. Normalmente el intercambio comienza por el MSB.

| Señal | Función | GPIO en el ESP32 DevKit estudiado |
| --- | --- | --- |
| `SCK` | Reloj generado por el controlador | GPIO18 |
| `MOSI` | Datos del controlador al periférico | GPIO23 |
| `MISO` | Datos del periférico al controlador | GPIO19 |
| `CS` | Selección del periférico, activa en bajo | GPIO5 |

**`CPOL`** fija el nivel del reloj en reposo. **`CPHA`** indica si se lee el dato en el primer flanco o en el segundo. Un flanco es el cambio de nivel del reloj.

| Modo | `CPOL` | `CPHA` | Reposo | Flanco de lectura |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | Bajo | Subida |
| 1 | 0 | 1 | Bajo | Bajada |
| 2 | 1 | 0 | Alto | Bajada |
| 3 | 1 | 1 | Alto | Subida |

### Actividades y ejercicios

| Caso | Interfaz y motivo |
| --- | --- |
| Conectar dos equipos para intercambiar datos | **UART** → conexión punto a punto con `TX` y `RX` cruzados. |
| Conectar cinco sensores con dos pines libres | **I²C** → comparten `SDA` y `SCL` si tienen direcciones distintas. |
| Actualizar una pantalla a color muchas veces por segundo | **SPI** → permite transferir muchos datos a mayor velocidad. La selección y el encuadre dependen de `CS`. |

### Lectura y Palabras clave

Tambien algo ha saber es que se muestra cómo cambia la selección del periférico entre ambos buses. I²C lo identifica por su dirección y confirma la recepción con `ACK`. SPI lo selecciona con `CS` y su intercambio básico va sin acuse de recibo.

- **MSB** — bit más significativo. Se envía primero en I²C y habitualmente en SPI.
- **Síncrono** — usa una línea de reloj para marcar cuándo se leen los bits.
- **Full-duplex** — permite transmitir y recibir a la vez, como en UART y SPI.
- **Bus** — conjunto de líneas compartidas por varios dispositivos.

## Declaración de uso de IA

Utilicé ChatGPT como apoyo para organizar los apuntes manuscritos de clase, contrastarlos con la presentación y complementar los ejercicios. El resumen se elaboró a partir de los apuntes y del material revisado en la semana y no se agregó nada sin revisión.
