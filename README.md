# Flight Simulator — Simulador espacial instrumentado

Proyecto final de **Desarrollo de Aplicaciones Multiplataforma (DAM)**. Simulador de vuelo espacial con **física tridimensional** y una interfaz de navegación e instrumentación **bidimensional**, desarrollada con Java y JavaFX.

> **Estado:** fase de análisis y diseño. Las funcionalidades descritas son objetivos, no características implementadas.

## Concepto

Pilotar un cohete sin una vista exterior: el usuario interpreta una **Navball**, la telemetría y los paneles orbitales para controlar una misión desde el lanzamiento hasta el aterrizaje.

El modelo previsto incluye gravedad radial, atmósfera simplificada, dinámica de vuelo 3D, un cohete de **dos etapas**, masa variable, propulsión y navegación orbital calculada.

## Misión prevista

1. Preparación y lanzamiento.
2. Ascenso atmosférico y separación de la primera etapa.
3. Inserción en una órbita terrestre baja aproximadamente circular.
4. Maniobra manual de retorno y descenso.
5. Aterrizaje seguro en una superficie terrestre idealizada, con asistencia de frenado vertical.
6. Evaluación del resultado.

**Control:** manual, estabilización automática de actitud, secuencia de ascenso automática y asistencia de frenado al aterrizar. No se contempla un piloto automático orbital integral.

## Alcance simplificado

- Tierra esférica y sin rotación; superficie uniforme sin relieve.
- Cohete de configuración fija y dos etapas.
- Una órbita objetivo circular; sin cambios de plano ni encuentros orbitales.
- Daños por condiciones críticas, sin fallos progresivos de componentes.
- Velocidades temporales: pausa, 1× y 5×.
- Sin escena gráfica exterior, editor de vehículos ni persistencia inicial.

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

## Próximos hitos

- [ ] Validar gravedad e integración de movimiento 3D.
- [ ] Dimensionar el vehículo de dos etapas y verificar el presupuesto de combustible.
- [ ] Construir navegación orbital y control manual.
- [ ] Implementar la Navball y telemetría.
- [ ] Integrar lanzamiento, órbita, retorno y aterrizaje.
- [ ] Preparar pruebas y memoria académica.
