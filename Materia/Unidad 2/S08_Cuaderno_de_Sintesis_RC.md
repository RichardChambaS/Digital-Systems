# Cuaderno de Síntesis — Sistemas Digitales

| Datos | Registro |
| --- | --- |
| Estudiante | Richard Ariel Chamba Santin |
| Unidad | Unidad 2 |
| Semana del curso | Semana 8 |
| Actividad | Lectura autónoma |

## 18/12/2026 — RTOS y desarrollo de proyectos embebidos

|no hubo una clase como tal definida, aquí fue lectura nuestra, así que hice pequeños apuntes con lo entendido en lo que fui leyendo, así que esta fecha no pertenece a una clase en sí|

### Síntesis de la lectura


Un **RTOS** (*Real-Time Operating System*): Sistema operativo que permite organizar las tareas para responder dentro de plazos definidos. Su objetivo es la **previsibilidad temporal** o determinismo. El *deadline* es el tiempo límite para completar una respuesta, y su cumplimiento depende del diseño de las tareas y del sistema.

| Tipo de tiempo real | Qué ocurre si se incumple el plazo | Ejemplo |
| --- | --- | --- |
| Estricto (*hard real-time*) | El incumplimiento puede provocar un fallo crítico. | Control de frenado ABS o funciones críticas de un avión. |
| Flexible (*soft real-time*) | El retraso reduce la calidad del servicio. | Cortes breves de audio o saltos en un video. |

### Superloop y ejecución por tareas

| Enfoque | Cómo se ejecuta el programa |
| --- | --- |
| Superloop (*bare-metal*) | El código recorre un bucle principal. Si una lectura UART se queda esperando de forma bloqueante, las siguientes operaciones del bucle se retrasan. |
| RTOS | El programa se divide en tareas que comparten la CPU. Si una tarea espera un dato mediante el RTOS, el planificador puede ejecutar otra que esté lista. |

### Planificación y coordinación

El **planificador** decide qué tarea lista recibe tiempo de CPU. En una planificación por prioridades, una tarea de mayor prioridad puede tomar la CPU cuando pasa a estar lista. En el **cambio de contexto**, el sistema guarda el estado de la tarea saliente y restaura el de la tarea entrante para que pueda continuar desde donde quedó.

| Estado básico | Significado |
| --- | --- |
| *Ready* | La tarea puede ejecutarse y espera un turno de CPU. |
| *Running* | La tarea se está ejecutando. |
| *Blocked* o *Waiting* | La tarea espera un dato, un evento o que transcurra un tiempo. |

**Espera de un evento → el evento ocurre → la tarea pasa a lista → el planificador decide cuándo ejecutarla.**

- **Cola (*queue*)** — permite pasar datos entre tareas, como lecturas de temperatura.
- **Semáforo** — permite avisar que ocurrió un evento y despertar una tarea que lo esperaba.
- **Mutex** — da acceso exclusivo a un recurso compartido. Por ejemplo, una tarea adquiere el mutex antes de usar el bus I²C y lo libera al terminar la transacción.

### Actividad de aplicación — monitor de temperatura con ESP32

**Sensor → tarea de medición → evaluación del umbral → alarma.** La tarea de medición toma una lectura cada 100 ms. La pantalla se actualiza cada segundo con la última lectura disponible. Si se detecta una temperatura alta, la tarea de alarma tiene prioridad para responder en un plazo de 50 ms desde la detección, como requisito del ejemplo.

### Lectura y palabras clave

- **Determinismo** — posibilidad de acotar el tiempo de respuesta bajo condiciones definidas.
- **Deadline** — instante límite para completar una respuesta.
- **Prioridad** — criterio que usa el planificador para elegir entre las tareas listas.
- **Exclusión mutua** — acceso de una sola tarea a la vez a un recurso compartido.

Lectura de apoyo para la planificación y los estados de tarea. [Fundamentos de RTOS](https://www.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals) y [Estados de las tareas en FreeRTOS](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/01-Tasks-and-co-routines/02-Task-states/) Esto más acompañamiento con la IA, fueron lo que aportó a la lectura.

## Declaración de uso de IA

Utilicé ChatGPT como apoyo para organizar mis pocos apuntes, ayudar a entender la temática, precisar la diferencia entre colas, semáforos y mutex, y elaborar el ejemplo del monitor de temperatura.
