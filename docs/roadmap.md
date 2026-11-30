# Plan de desarrollo

> **Versión de requisitos:** v1.2. **Entrega académica:** 16/01/2027.

Desarrollaremos el simulador por módulos verificables. La especificación del producto se mantiene aunque alguna funcionalidad se termine después de la entrega.

## Versiones previstas

| Hito | Resultado esperado |
| --- | --- |
| **v0.1 · Núcleo físico** | Matemáticas 3D, gravedad, integración y pruebas básicas |
| **v0.2 · Vehículo y navegación** | Motor, combustible, dos etapas, control y parámetros orbitales |
| **v0.3 · Instrumentación** | Interfaz JavaFX, Navball y telemetría conectada con la física |
| **v0.4 · Misión** | Lanzamiento, inserción, retorno, aterrizaje y ayudas integradas |
| **Entrega académica** | Versión estable y documentada de lo que esté probado el 16/01/2027 |
| **Continuación posterior** | Completar las funciones aprobadas que queden pendientes |

Son hitos de planificación; **no** son versiones ya publicadas. El número v1.2 corresponde a la especificación, no al software.

## Orden de trabajo

1. Configuración de Java y JUnit; modelos matemáticos y gravedad.
2. Integración física, cohete de dos etapas y propulsión.
3. Actitud, RCS, control manual, atmósfera y contacto.
4. Navegación orbital e instrumentos JavaFX.
5. Asistencias, fases de misión y resultados.
6. Pruebas de integración, empaquetado y preparación de la entrega.

La memoria académica se redactará de forma paralela. Las [Issues](https://github.com/Pato-al-aparato/flight-simulator-3D/issues) detallan las tareas y sus criterios de aceptación.

## Criterio de entrega

Se presentará lo que funcione y esté verificado. Las funcionalidades pendientes quedarán documentadas como trabajo futuro, sin alterar la especificación aprobada. El estado real se mantiene en [progreso](progress.md) y los riesgos en [decisiones](decisions.md).
