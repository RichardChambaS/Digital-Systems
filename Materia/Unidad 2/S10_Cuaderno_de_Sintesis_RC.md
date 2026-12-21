# Cuaderno de Síntesis — Sistemas Digitales

| Datos | Registro |
| --- | --- |
| Estudiante | Richard Ariel Chamba Santin |
| Unidad | Unidad 2 |
| Semana del curso | Semana 10 |
| Periodo de referencia | 28/12/2026 al 03/01/2027 |
| Actividad | Lectura autónoma |

## Semana 10 — Introducción a FreeRTOS

### Síntesis de la lectura

**FreeRTOS** es un núcleo de sistema operativo en tiempo real que permite organizar el firmware de un microcontrolador en tareas planificadas. En un ESP32 con ESP-IDF, cada tarea tiene una función, una prioridad y una pila propia. La pila guarda datos temporales, como las variables locales y el estado de sus llamadas a funciones.

En una configuración apropiativa, el planificador da preferencia a las tareas listas de mayor prioridad. Una tarea de prioridad alta que se bloquea al esperar un evento deja tiempo de CPU para las demás. En un solo núcleo, tareas listas de la misma prioridad pueden alternarse si está habilitado el reparto de tiempo.

| Elemento de FreeRTOS | Para qué sirve |
| --- | --- |
| `xTaskCreate()` | Crea una tarea e indica, entre otros datos, su función, el tamaño de su pila y su prioridad. |
| `vTaskDelay()` | Bloquea la tarea durante un número de *ticks* contado desde la llamada. |
| `xTaskDelayUntil()` | Usa el instante de activación previsto como referencia para mantener el periodo de una tarea. |
| `pdMS_TO_TICKS()` | Convierte un intervalo expresado en milisegundos a *ticks* del sistema. |

### Actividad de aplicación — prioridades en el ESP32

| Tarea del monitor de temperatura | Cuándo se activa | Prioridad propuesta |
| --- | --- | --- |
| Alarma | Cuando se detecta una temperatura alta. Mientras tanto, espera el aviso. | Alta |
| Medición | Cada 100 ms, con una espera periódica entre lecturas. | Media |
| Pantalla LCD | Cada segundo, para mostrar la última lectura disponible. | Baja |

**Medición detecta el umbral → alarma queda lista → FreeRTOS la atiende según su prioridad.** En este diseño, el plazo propuesto para la alarma es de 50 ms desde la detección. Para comprobarlo, se mide el tiempo desde que se detecta el umbral hasta que se activa la salida.

### Lectura y palabras clave

- **Pila de tarea** — memoria propia que utiliza una tarea durante su ejecución.
- **Tick** — unidad de tiempo que usa el núcleo para contabilizar esperas.
- **Tarea periódica** — actividad que se programa para repetirse a un intervalo definido.

## Complemento y referencias de lectura

Apliqué al ejemplo del ESP32 lo revisado sobre tareas y prioridades en las semanas 8 y 9. FreeRTOS permite expresar esa planificación con funciones concretas. La medición y la pantalla siguen intervalos periódicos, y la alarma se activa en respuesta a un evento.

- Espressif Systems. (s. f.). *FreeRTOS (IDF)*. [Guía de programación de ESP-IDF para ESP32](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html).
- FreeRTOS. (s. f.). *xTaskDelayUntil()*. [Referencia de la API](https://www.freertos.org/Documentation/02-Kernel/04-API-references/02-Task-control/03-xTaskDelayUntil).

### Declaración de uso de IA

Utilicé ChatGPT como apoyo para organizar la síntesis de la lectura, verificar las funciones de FreeRTOS y adaptar el ejemplo del monitor de temperatura.
