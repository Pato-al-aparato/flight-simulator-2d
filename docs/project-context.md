# Contexto del proyecto

**Flight Simulator 3D** es el proyecto final de DAM: un simulador espacial con física tridimensional y una cabina digital instrumentada en Java/JavaFX.

**Especificación vigente:** v1.2 · **Entrega académica:** 16/01/2027. El desarrollo puede continuar después de esa fecha.

## Acuerdos esenciales

- Cohete de configuración fija con **dos etapas**, motores, combustible y oxidante; masa variable.
- Gravedad radial, atmósfera simplificada, navegación orbital y dinámica de orientación 3D con RCS.
- Misión de lanzamiento, inserción en **una órbita baja aproximadamente circular**, retorno manual y aterrizaje seguro.
- Controles manuales y tres asistencias: estabilización, ascenso predefinido y frenado vertical en aterrizaje.
- Interfaz de instrumentos: **Navball**, telemetría y gráfica orbital 2D; sin vista exterior del vehículo.
- Tierra esférica sin rotación ni relieve; fallos por condiciones críticas; pausa, 1× y 5×.

Estas son referencias rápidas, **no un segundo catálogo de requisitos**. Las reglas completas y exclusiones están en la [especificación](specification.md). Las justificaciones se mantienen en [decisiones](decisions.md).

## Dónde consultar cada cosa

| Necesidad | Documento |
| --- | --- |
| Qué debe hacer el simulador | [Especificación](specification.md) |
| Cómo está organizado | [Arquitectura](architecture.md) |
| Por qué se tomó una decisión | [Decisiones](decisions.md) |
| Qué requisito está en marcha | [Trazabilidad](requirements.md) y [Issues](https://github.com/Pato-al-aparato/flight-simulator-3D/issues) |
| Qué haremos después | [Roadmap](roadmap.md) |
| Qué está realmente implementado | [Progreso](progress.md) |

## Para continuar una sesión

Consultar primero [progreso](progress.md) y la Issue correspondiente. Revisar el código actual antes de modificarlo y seguir las instrucciones de [AGENTS.md](../AGENTS.md).

**Importante:** una funcionalidad planificada no se considera implementada. La memoria del TFC recogerá el estado real de la versión entregada; los requisitos pendientes seguirán vigentes para versiones posteriores.
