# Instrucciones para agentes de desarrollo

Este repositorio contiene **Flight Simulator 3D**, un simulador espacial en **Java y JavaFX** con física tridimensional e interfaz de instrumentos 2D. El objetivo es implementar el proyecto por módulos verificables, sin alterar las características aprobadas.

## 1. Contexto y fuentes de información

Antes de trabajar:
1. Leer [contexto](docs/project-context.md) y [progreso](docs/progress.md).
2. Consultar la Issue asignada y las secciones pertinentes de [especificación](docs/specification.md), [arquitectura](docs/architecture.md) y [trazabilidad](docs/requirements.md).
3. Inspeccionar los archivos reales, las pruebas existentes y el estado de Git; no asumir que algo está implementado.

**Orden de autoridad:** instrucciones explícitas actuales del responsable → [especificación](docs/specification.md) y cambios aprobados en [decisiones](docs/decisions.md) → [arquitectura](docs/architecture.md) → criterios de la Issue. El [roadmap](docs/roadmap.md) establece prioridades y el [progreso](docs/progress.md) registra hechos, pero ninguno modifica por sí solo el alcance.

Si dos fuentes se contradicen o falta una decisión relevante, **señalarlo y pedir aclaración antes de adoptar una solución que cambie el comportamiento previsto**. No copiar requisitos completos en otros documentos.

## 2. Principios técnicos

- Mantener separados los módulos de matemáticas, física, vehículo, navegación, control, misión, telemetría e interfaz, según la arquitectura vigente.
- El motor físico **no debe depender de JavaFX**. La interfaz envía comandos y muestra estados; no altera directamente posiciones, velocidades ni fuerzas.
- Documentar unidades del SI, ejes, sistemas de referencia y supuestos de los cálculos. Mantener convenciones consistentes.
- Usar pasos temporales controlados y comprobar estabilidad numérica. El modo 5× no justifica quintuplicar el tamaño del paso físico.
- Preferir código Java claro y modular: nombres expresivos, responsabilidades delimitadas, validación de entradas y tratamiento explícito de estados inválidos.
- Evitar complejidad, abstracciones y dependencias externas innecesarias. Respetar las tecnologías y versiones realmente configuradas en el proyecto.
- No sustituir la física acordada por movimientos artificiales, valores arbitrarios o automatizaciones que aparenten cumplir la misión.

## 3. Autonomía y límites

**Se permite sin consulta adicional**, dentro de la tarea encomendada:
- Crear o modificar clases, métodos y pruebas relacionados con sus requisitos.
- Corregir errores, mejorar nombres y realizar refactorizaciones locales sin cambiar el comportamiento aprobado.
- Ejecutar compilación, análisis y pruebas disponibles; revisar archivos relacionados cuando sea necesario.

**Requiere autorización previa**:
- Cambiar, eliminar o aplazar requisitos, asistencias o fases de misión.
- Introducir dependencias relevantes, modificar la arquitectura entre módulos o cambiar modelos físicos y sus hipótesis.
- Reemplazar o borrar grandes conjuntos de archivos, modificar configuraciones ajenas a la tarea o realizar operaciones destructivas.
- Crear commits, hacer push, fusionar ramas o publicar versiones. **No realizar estas acciones automáticamente.**

Si una tarea es ambigua, proponer la opción de menor impacto e indicar sus límites; solicitar decisión cuando afecte al alcance.

## 4. Implementación y validación

1. Definir qué requisito(s) RF/RNF y criterios de aceptación cubre la tarea.
2. Trabajar en cambios pequeños y coherentes, sin modificar funcionalidades no relacionadas.
3. Añadir o adaptar pruebas **JUnit** para cálculos, reglas y casos límite. En física, utilizar casos de referencia y tolerancias numéricas justificadas.
4. Ejecutar las pruebas pertinentes y, cuando proceda, la compilación. No afirmar que algo funciona únicamente porque se haya generado código.
5. Ante errores, informar de la causa identificada; corregir el problema concreto y volver a probar. No ocultar fallos ni introducir soluciones ficticias.
6. Si no se pueden ejecutar pruebas, explicar **qué quedó sin verificar y por qué**.

## 5. Cierre y seguimiento

Al finalizar, entregar un resumen breve de:
- **Qué se cambió:** archivos y requisitos afectados.
- **Qué se comprobó:** comandos o pruebas, resultados superados/fallidos/no ejecutados.
- **Qué falta:** limitaciones, decisiones pendientes y siguiente paso.

Actualizar la Issue y [progreso](docs/progress.md) cuando corresponda. Ajustar la [matriz de trazabilidad](docs/requirements.md) solo si cambia el estado de algún requisito; marcar **«Verificado» únicamente con evidencia**. Modificar la especificación o [decisiones](docs/decisions.md) solo tras aprobación expresa.

**Entrega académica:** 16/01/2027. Separar lo implementado y probado para esa fecha de las funciones que continuarán después; el plazo no elimina requisitos de la especificación.
