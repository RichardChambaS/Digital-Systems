# Cuaderno de Síntesis — Sistemas Digitales

| Datos | Registro |
| --- | --- |
| Estudiante | Richard Ariel Chamba Santin |
| Unidad | Unidad 2 |
| Semana del curso | Semana 9 |
| Periodo de referencia | 21/12/2026 al 27/12/2026 |
| Actividad | Lectura autónoma |

## Semana 9 — Procesos, hilos y conceptos de planificación

### Síntesis de la lectura

Un **proceso** es una instancia de un programa en ejecución. Tiene un espacio de direcciones y recursos asociados. Un **hilo** (*thread*) es un flujo de ejecución dentro del proceso. Los hilos de un mismo proceso comparten el código y los datos, y cada uno conserva su pila y su propio estado de ejecución.

| Concepto | Aplicación |
| --- | --- |
| Proceso | Agrupa recursos y memoria de un programa en ejecución. |
| Hilo | Permite que distintas actividades de un programa avancen de forma concurrente. |
| Tarea en un RTOS embebido | Representa una actividad que el planificador puede ejecutar, como leer un sensor o actualizar una pantalla. |

### Conceptos de planificación

El **planificador** elige qué actividad de entre las que están listas recibe tiempo de CPU. Si una tarea queda bloqueada esperando un evento, otra tarea lista puede ejecutarse. En un microcontrolador con un solo núcleo, el cambio de contexto permite intercalar su ejecución.

| Política o modalidad | Cómo funciona |
| --- | --- |
| Por turnos (*round robin*) | Las tareas listas se alternan y cada una recibe un intervalo de CPU llamado *quantum*. |
| Por prioridades | El planificador da preferencia a la tarea lista de mayor prioridad. |
| Apropiativa (*preemptive*) | El planificador puede interrumpir una tarea en ejecución y asignar la CPU a otra. |

### Actividad de aplicación — monitor de temperatura

**Se detecta una temperatura alta → la tarea de alarma pasa a lista → el planificador le asigna la CPU.** Si la pantalla se estaba actualizando y el sistema usa planificación apropiativa por prioridades, la alarma puede ejecutarse primero. La actualización de la pantalla continúa después. Este ejemplo muestra cómo la planificación ayuda a atender un evento con un plazo de respuesta corto.

### Lectura y palabras clave

- **Concurrencia** — varias actividades avanzan durante un mismo periodo.
- **Quantum** — intervalo de CPU asignado a una tarea en una política por turnos.
- **Cambio de contexto** — guardado y restauración del estado de ejecución al cambiar de tarea.

## Complemento y referencias de lectura

Relacioné la lectura con los estados y los plazos de la Semana 8. En el monitor de temperatura, la lectura del sensor, la pantalla y la alarma pueden organizarse como tareas del mismo firmware. La prioridad indica cuál debe atenderse primero cuando varias están listas.

- Arpaci-Dusseau, R. H. y Arpaci-Dusseau, A. C. (s. f.). *Operating Systems: Three Easy Pieces*. Capítulos sobre hilos y planificación de CPU. [Libro de referencia](https://pages.cs.wisc.edu/~remzi/OSTEP/).

### Declaración de uso de IA

Utilicé ChatGPT como apoyo para organizar la síntesis con la lectura y relacionar los conceptos de planificación con el ejemplo del cuaderno.
