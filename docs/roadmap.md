# Roadmap y versiones

> Plan de desarrollo propuesto al 30/11/2026. Los hitos no indican implementaciones terminadas.  
> Plazo de entrega académica: **16/01/2027**.

## Estrategia
**Una especificación estable (v1.2) y varias entregas incrementales.** Se busca llegar a la fecha académica con la versión más completa que esté realmente probada. Las características pendientes seguirán vigentes como trabajo posterior. Las etiquetas de versiones de software son **hitos previstos**, no versiones publicadas.

| Versión de software | Objetivo | Regla de aceptación |
| --- | --- | --- |
| **v0.1 — Núcleo** | Estado 3D, gravedad radial, integración, pruebas, motor básico y telemetría de diagnóstico | Pruebas físicas pasan y la evolución del estado es reproducible |
| **v0.2 — Vehículo/navegación** | Dos etapas, consumo y separación, navegación orbital, actitud y controles | Casos aislados reproducibles y comprobaciones numéricas |
| **v0.3 — Instrumentación** | Interfaz JavaFX, Navball y panel de órbita | Lecturas concordantes con el motor, sin lógica de física en la interfaz |
| **v0.4 — Integración de misión** | Ascenso, inserción, retorno, aterrizaje y asistencias simplificadas | Escenarios individuales verificables y misión integral cuando sea viable |
| **v1.0 — Corte académico** | Entrega estable de lo implementado y documentado para 16/01/2027 | Ejecutable, evidencia de pruebas y memoria fiel al estado real |
| **v1.x / v2.0 — Continuidad** | Completar RF pendientes y mejoras opcionales tras el TFC | No confundir avances posteriores con lo evaluado en enero |

**Advertencia:** las etiquetas de software no son versiones de la especificación; **v1.2** identifica el alcance documental vigente.

## Orden por dependencias
1. Proyecto Java, JUnit y paquete matemático (vectores, cuaterniones).
2. Estado físico, gravedad radial, integración, conservación orbital ideal.
3. Modelo de vehículo, masa variable, propulsión y dos etapas.
4. Orientación dinámica, RCS y mando manual.
5. Atmósfera, contacto con suelo y eventos de fallo.
6. Navegación orbital, referencias de actitud y telemetría.
7. Interfaz instrumentada y Navball.
8. Estabilización, ascenso automático y ayuda de frenado.
9. Misión completa, puntuación, validación y empaquetado.
10. Memoria académica y defensa, desarrolladas de forma paralela.

## Hitos para la entrega académica
- **H1: física validada.** Gravedad e integración probadas; valores finitos y consistencia orbital en escenarios controlados.
- **H2: cohete controlable.** Dos etapas, motores, masa, actitud y comandos verificados.
- **H3: vuelo instrumentado.** Navegación e instrumentos muestran el estado calculado.
- **H4: misión evaluable.** Fases integradas y resultados con criterios comprobables.
- **H5: corte académico.** Congelar versión y documentar exactamente lo logrado.

### Criterio para recortar trabajo, no el alcance
Si H4 no está listo a tiempo, entregar la versión estable alcanzada, reflejar los RF pendientes y continuar después. No introducir automatismos ficticios para hacer pasar la misión por física correcta.

## Referencias de ejecución

- Los **riesgos técnicos vigentes** se registran en [decisions.md](decisions.md); evitar mantener un segundo listado divergente aquí.
- Los avances comprobados y la siguiente acción se registran en [progress.md](progress.md).
- Las tareas concretas se consultan en [GitHub Issues](https://github.com/Pato-al-aparato/flight-simulator-2d/issues).
