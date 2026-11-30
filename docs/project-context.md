# Contexto maestro — Flight Simulator

> **Leer primero al reanudar el proyecto.** Última revisión: 30/11/2026.  
> **Estado comprobado del repositorio:** documentación inicial; todavía no hay código de simulación.  
> **Especificación del producto:** v1.2. **Fecha académica:** 16/01/2027.

## Identidad
Simulador espacial de escritorio en Java/JavaFX con **estado físico y orientación 3D**, representado **únicamente mediante instrumentos 2D**. No habrá escena exterior con cohete o planeta en movimiento. Proyecto final de DAM y posterior evolución como proyecto de portfolio.

## Decisiones de alcance imprescindibles
- **3D físico, 2D visual:** sin escena exterior; Navball, telemetría, pestañas y gráfica orbital.
- **Vehículo:** dos etapas separables con configuración fija, combustible y oxidante; control manual con dinámica angular y RCS.
- **Misión:** órbita baja aproximadamente circular, retorno manual y aterrizaje seguro en cualquier punto de la superficie esférica.
- **Asistencias:** estabilización, ascenso predefinido y frenado vertical; **no** piloto automático orbital integral.
- **Simplificaciones:** Tierra sin rotación ni relieve, fallos críticos sin daño progresivo, pausa/1×/5× y sin persistencia.

Para detalles, excepciones y límites físicos, consultar la [especificación](specification.md) y el [registro de decisiones](decisions.md); no mantener aquí una segunda lista exhaustiva.

## No confundir
- El antiguo nombre del repositorio termina en `-2d`, **pero el modelo físico aprobado es 3D**.
- **Especificación ≠ implementación.** No declarar funcionalidad terminada sin evidencia de prueba.
- El plazo de entrega **no elimina** requisitos de la visión del producto: las funciones no terminadas se marcarán como pendientes y se continuarán después de la entrega.
- El asistente debe consultar el repositorio actual antes de modificarlo y no reemplazar decisiones aprobadas sin permiso.

## Fuentes de verdad (una por finalidad)
1. [Especificación](specification.md): alcance, definiciones de RF/RNF y exclusiones.
2. [Decisiones](decisions.md): motivos, versiones y cambios de alcance.
3. [Arquitectura](architecture.md): diseño técnico previsto.
4. [Matriz de trazabilidad](requirements.md): estado, prioridad, tarea y evidencia por requisito; **no** redefine su significado.
5. [Roadmap](roadmap.md): orden de trabajo, entregas y dependencia entre hitos.
6. [Progreso](progress.md): hechos comprobados, bloqueos y próxima acción.
7. [Issues](https://github.com/Pato-al-aparato/flight-simulator-2d/issues): trabajo ejecutable, ligado a RF/RNF.

## Situación actual

El estado de implementación, bloqueos y siguiente paso se consulta **únicamente** en [progress.md](progress.md). Los riesgos se consultan en [decisions.md](decisions.md). No copiar aquí estados cambiantes que puedan quedarse desactualizados.

## Protocolo para cada sesión
1. Leer este archivo y [progreso](progress.md); abrir la especificación y el Issue del módulo afectado.
2. Revisar la rama/archivos reales antes de escribir.
3. Elegir **una tarea acotada**, con RF/RNF y prueba de aceptación.
4. Implementar y comprobar; documentar resultados y limitaciones.
5. Actualizar Issue y matriz de trazabilidad **solo si cambia su estado**.
6. Si surge una decisión de alcance, solicitar aprobación y anotarla en [decisiones](decisions.md).
7. Al cerrar sesión, actualizar [progreso](progress.md) con evidencias y siguiente paso.

La memoria académica y el PDF oficial del centro se gestionan por separado; no reemplazar documentación académica con estos archivos.
