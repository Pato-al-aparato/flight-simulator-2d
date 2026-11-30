# Flight Simulator — Simulador espacial instrumentado

Proyecto final de **Desarrollo de Aplicaciones Multiplataforma (DAM)**. Simulador de vuelo espacial con **física tridimensional** y una interfaz de navegación e instrumentación **bidimensional**, desarrollada con Java y JavaFX.

> **Estado:** fase de análisis y diseño. Las funcionalidades descritas son objetivos, no características implementadas.

## Concepto

Pilotar un cohete sin vista exterior: el usuario interpreta una **Navball**, la telemetría y los indicadores orbitales para realizar un lanzamiento, alcanzar una órbita terrestre baja aproximadamente circular, efectuar el retorno y aterrizar. El modelo previsto incluye gravedad radial, atmósfera simplificada, dinámica 3D y un vehículo fijo de **dos etapas separables**.

El control será manual, con estabilización automática, ascenso asistido y ayuda al frenado vertical en el aterrizaje. El desorbitado requiere intervención manual; no se contempla un piloto automático orbital integral.

**Alcance:** Tierra esférica sin rotación ni relieve; daños por condiciones críticas; pausa, 1× y 5×; sin editor de vehículos, representación exterior ni persistencia. Para conocer las reglas y exclusiones completas, consulta la [especificación](docs/specification.md).

## Tecnologías previstas

- **Java** — lógica, física y navegación.
- **JavaFX** — interfaz gráfica e instrumentos.
- **JUnit** — pruebas de cálculos y reglas de misión.
- **Git / GitHub** — control de versiones y documentación.

Las versiones concretas y el sistema de construcción se fijarán al iniciar la implementación.

## Documentación

| Documento | Contenido |
| --- | --- |
| [Especificación](docs/specification.md) | Alcance, requisitos funcionales y no funcionales, exclusiones y prioridades |
| [Arquitectura](docs/architecture.md) | Módulos, responsabilidades, flujo de datos y plan técnico |
| [Decisiones de diseño](docs/decisions.md) | Cambios aprobados, simplificaciones y riesgos pendientes |
| [Contexto maestro](docs/project-context.md) | Guía para reanudar el proyecto sin perder decisiones |
| [Matriz de requisitos](docs/requirements.md) | Trazabilidad de RF/RNF, tareas y evidencias |
| [Roadmap](docs/roadmap.md) | Versiones, hitos y continuidad después del TFC |
| [Registro de progreso](docs/progress.md) | Estado comprobado y siguiente paso |
| [Issues](https://github.com/Pato-al-aparato/flight-simulator-2d/issues) | Tareas y criterios de aceptación |

## Estado y siguiente tarea

Consulta [el estado verificado](docs/progress.md) y el [roadmap](docs/roadmap.md) en lugar de mantener aquí un segundo listado de tareas. Para empezar, abre la [Issue #1](https://github.com/Pato-al-aparato/flight-simulator-2d/issues/1) (configuración Java y pruebas).

**Fecha límite académica:** 16/01/2027. La especificación aprobada continuará vigente para versiones posteriores; la entrega reflejará únicamente las funciones implementadas y verificadas.
