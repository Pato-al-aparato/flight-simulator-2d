<p align="center">
  <img src="assets/mayor-i-banner.webp" alt="MAYOR I" width="100%">
</p>

# Flight Simulator 3D

**Simulador espacial con física tridimensional y cabina de instrumentos**, desarrollado en Java y JavaFX como proyecto final del ciclo de Desarrollo de Aplicaciones Multiplataforma (DAM).

El proyecto propone una experiencia de pilotaje basada en la instrumentación: controlar un cohete de dos etapas, interpretar sus datos de vuelo, alcanzar una órbita terrestre baja y regresar para aterrizar de forma segura.

> **Estado:** diseño y preparación del desarrollo. Las características descritas son objetivos del proyecto, no funcionalidades implementadas.

## La experiencia de vuelo

| Fase | Qué hará el piloto |
| --- | --- |
| **Lanzamiento** | Controlar el empuje, gestionar los propelentes y separar las dos etapas. |
| **Ascenso y órbita** | Utilizar la telemetría y los parámetros orbitales para alcanzar una órbita baja aproximadamente circular. |
| **Navegación** | Orientar la nave con una **Navball**, consultar los sistemas y visualizar la trayectoria en un gráfico orbital 2D. |
| **Asistencias** | Alternar el control manual con ayudas de estabilización, ascenso programado y frenado vertical durante el aterrizaje. |
| **Retorno** | Realizar la maniobra de desorbitado, controlar el descenso y evaluar el resultado del aterrizaje. |

La simulación combina **gravedad radial, propulsión, masa variable, atmósfera simplificada y control de orientación 3D**. En lugar de una cámara exterior, el vuelo se interpreta mediante instrumentos, como en una cabina digital.

## Tecnologías previstas

| Tecnología | Aplicación |
| --- | --- |
| **Java** | Modelo físico, vehículo, navegación y control |
| **JavaFX** | Interfaz e instrumentos de vuelo |
| **JUnit** | Pruebas automatizadas |
| **Git y GitHub** | Versionado, documentación y seguimiento |

## Documentación

| Si quieres conocer… | Consulta |
| --- | --- |
| Las funcionalidades y requisitos | [Especificación v1.2](docs/specification.md) |
| Cómo se organiza el software | [Arquitectura](docs/architecture.md) |
| Las etapas del desarrollo | [Plan de desarrollo](docs/roadmap.md) |
| Qué está terminado y qué sigue | [Progreso actual](docs/progress.md) |

Para profundizar: [decisiones de diseño](docs/decisions.md), [trazabilidad de requisitos](docs/requirements.md) y [tareas en GitHub Issues](https://github.com/Pato-al-aparato/flight-simulator-3D/issues). El [contexto del proyecto](docs/project-context.md) facilita retomar el trabajo con asistentes de IA.

**Entrega académica prevista:** 16 de enero de 2027. El desarrollo podrá continuar después de esa fecha.
