# Contexto maestro — Flight Simulator

> **Leer primero al reanudar el proyecto.** Última revisión: 30/11/2026.  
> **Estado comprobado del repositorio:** documentación inicial; todavía no hay código de simulación.  
> **Especificación del producto:** v1.2. **Fecha académica:** 16/01/2027.

## Identidad
Simulador espacial de escritorio en Java/JavaFX con **estado físico y orientación 3D**, representado **únicamente mediante instrumentos 2D**. No habrá escena exterior con cohete o planeta en movimiento. Proyecto final de DAM y posterior evolución como proyecto de portfolio.

## Contrato de producto aprobado (resumen)
- Tierra esférica, estática, gravedad radial y atmósfera de densidad variable.
- Mecánica orbital calculada, con una **única órbita terrestre baja aproximadamente circular** como objetivo.
- Cohete **fijo de dos etapas separables**, con combustible y oxidante propios y masa variable.
- Orientación 3D, dinámica rotacional, RCS, control manual.
- Asistencias: estabilización de actitud, secuencia automática de ascenso y frenado vertical durante el aterrizaje. **No** hay piloto automático orbital integral.
- Retorno por maniobras manuales; aterrizaje seguro en cualquier punto de la superficie simplificada.
- Contacto sin relieve ni tren de aterrizaje desplegable; fallos por condiciones críticas, no daño progresivo por subsistema.
- Pantalla principal con instrumentos fijos y pestañas; Navball, telemetría y gráfica orbital 2D.
- Un modo de misión principal; pausa, 1× y 5×; sin persistencia inicial.
- Pruebas automáticas JUnit; motor físico independiente de JavaFX.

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
- Documentados: concepto, arquitectura inicial, 32 RF, 9 RNF, registro de decisiones.
- No verificado: código Java, física, interfaz, pruebas y misión (no afirmar implementación).
- Riesgo principal: viabilidad física y energética del ciclo órbita-retorno-aterrizaje.
- Próximo trabajo: configurar el proyecto y las pruebas; validar movimiento 3D y gravedad radial; dimensionar el vehículo antes de desarrollar automatizaciones complejas.

## Protocolo para cada sesión
1. Leer este archivo y [progreso](progress.md); abrir la especificación y el Issue del módulo afectado.
2. Revisar la rama/archivos reales antes de escribir.
3. Elegir **una tarea acotada**, con RF/RNF y prueba de aceptación.
4. Implementar y comprobar; documentar resultados y limitaciones.
5. Actualizar Issue y matriz de trazabilidad **solo si cambia su estado**.
6. Si surge una decisión de alcance, solicitar aprobación y anotarla en [decisiones](decisions.md).
7. Al cerrar sesión, actualizar [progreso](progress.md) con evidencias y siguiente paso.

La memoria académica y el PDF oficial del centro se gestionan por separado; no reemplazar documentación académica con estos archivos.
