# Progreso del desarrollo

> **Última revisión:** 30/11/2026. Registrar aquí solo avances comprobados.

## Estado actual

**Fase:** diseño y preparación. En la última revisión del repositorio no había código de simulación, interfaz JavaFX ni pruebas automatizadas.

- **Alcance:** especificación v1.2 documentada.
- **Arquitectura:** propuesta inicial documentada.
- **Seguimiento:** 32 requisitos funcionales y 9 no funcionales relacionados con nueve [Issues](https://github.com/Pato-al-aparato/flight-simulator-3D/issues).
- **Implementación y pruebas:** pendientes; no hay resultados de ejecución.

## Próxima tarea

[Issue #1 — Preparar proyecto Java, JUnit y convenciones físicas](https://github.com/Pato-al-aparato/flight-simulator-3D/issues/1). Después, continuar con [Issue #2 — Matemáticas 3D y gravedad radial](https://github.com/Pato-al-aparato/flight-simulator-3D/issues/2).

El orden general de desarrollo se consulta en el [roadmap](roadmap.md); los criterios de aceptación están en cada Issue.

## Definiciones técnicas pendientes

- Versiones de herramientas, sistema de construcción y unidades/marcos de referencia.
- Integrador numérico y tolerancias de las pruebas orbitales.
- Parámetros del cohete y presupuesto de combustible para órbita, retorno y aterrizaje.
- Límites de RCS y condiciones de aterrizaje seguro.

Los riesgos y sus motivos están en [decisiones](decisions.md).

## Historial

| Fecha | Avance verificado |
| --- | --- |
| 30/11/2026 | Preparada la documentación del alcance, arquitectura y decisiones; creada la matriz de trazabilidad y las nueve Issues iniciales; revisada la organización documental. |

### Cómo registrar avances

Al completar una tarea, anotar brevemente **Issue**, archivos principales, pruebas ejecutadas con resultado y siguiente paso. No registrar como «verificado» algo que solo se ha redactado o generado sin pruebas.
