# Instrucciones para agentes de desarrollo

Este repositorio contiene **Flight Simulator 3D**, un simulador espacial en Java/JavaFX. Leer [el contexto](docs/project-context.md) y [el progreso](docs/progress.md) al empezar una sesión; consultar la [especificación](docs/specification.md) y la Issue relacionada antes de implementar.

## Reglas

1. **No cambiar el alcance aprobado** sin autorización. Registrar las decisiones aprobadas en [decisions.md](docs/decisions.md).
2. Inspeccionar el código real antes de editar. Trabajar en tareas acotadas y respetar los [requisitos](docs/requirements.md).
3. Mantener el núcleo físico independiente de JavaFX. Especificar unidades, ejes y supuestos físicos.
4. Añadir pruebas JUnit a los cálculos y comportamientos verificables; no introducir movimientos artificiales para simular una misión correcta.
5. Ejecutar las pruebas disponibles, indicar los resultados y no afirmar que algo funciona sin evidencia.
6. Al finalizar, actualizar la Issue, la [trazabilidad](docs/requirements.md) si cambia el estado y el [progreso](docs/progress.md) con lo probado y lo pendiente.
7. No hacer commits ni pushes automáticamente sin una instrucción específica de la persona responsable.

La fecha del TFC no elimina funcionalidades: separar la versión académica realmente entregada del desarrollo posterior. El [roadmap](docs/roadmap.md) contiene el orden de trabajo.
