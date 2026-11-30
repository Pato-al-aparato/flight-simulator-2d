# Instrucciones para colaboradores y asistentes

El repositorio documenta un simulador espacial con **física 3D e interfaz instrumentada 2D**. La visión aprobada está en [docs/specification.md](docs/specification.md).

## Antes de cambiar cualquier cosa
1. Leer [docs/project-context.md](docs/project-context.md), [docs/progress.md](docs/progress.md) y documentos del módulo.
2. Inspeccionar el estado actual del repositorio; no asumir que ya existe código ejecutable.
3. Asegurar la trazabilidad con [docs/requirements.md](docs/requirements.md) y una tarea en GitHub Issues.
4. No modificar decisiones de alcance aprobadas sin autorización del propietario; registrar la aprobación en [docs/decisions.md](docs/decisions.md).

## Al implementar
- Mantener la física independiente de JavaFX.
- Documentar unidades, ejes, marcos de referencia e hipótesis físicas.
- Añadir pruebas JUnit a cálculos y reglas verificables.
- No introducir automatismos de movimiento no físicos para completar una misión.
- Trabajar de forma incremental y conservar la última versión estable.

## Al terminar
- Indicar qué se ha implementado, qué se ha probado y qué falta.
- Actualizar el requisito a «Verificado» **solo si existen pruebas o evidencias**; los estados «En desarrollo» y «En pruebas» pueden reflejar trabajo aún no validado.
- Actualizar [docs/progress.md](docs/progress.md), el Issue correspondiente y los documentos técnicos realmente afectados.
- Distinguir la versión académica del 16/01/2027 de mejoras posteriores.

**Fuentes:** especificación = comportamiento aprobado; decisiones = cambios; arquitectura = diseño; matriz = trazabilidad; progreso = hechos recientes; roadmap = plan.
