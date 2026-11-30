# Arquitectura técnica inicial

> Diseño propuesto, todavía no implementado. Versión 1.2 · 30/11/2026.

## Principio rector

El núcleo físico es independiente de JavaFX. La interfaz solo muestra telemetría y envía comandos; **no** calcula fuerzas ni modifica directamente el estado físico.

## Módulos previstos

| Módulo | Responsabilidad |
| --- | --- |
| **math** | Vectores 3D, cuaterniones y operaciones auxiliares |
| **physics** | Integración temporal, gravedad radial, atmósfera, aerodinámica y contacto con el suelo |
| **vehicle** | Cohete de dos etapas, motores, depósitos, masas, consumo, separación y RCS |
| **navigation** | Altitud, velocidades, elementos orbitales, referencias locales y estados de navegación |
| **control** | Comandos manuales, estabilización de actitud, secuencia de ascenso y asistencia de frenado |
| **mission** | Fases de misión, condiciones de éxito y fallo, eventos y puntuación |
| **telemetry** | Instantáneas de estado para los instrumentos y registros |
| **ui** | Ventana JavaFX, Navball, telemetría fija, pestañas y controles |

## Flujo de datos

```mermaid
flowchart TD
  UI["Interfaz JavaFX"] --> CMD["Comandos del usuario"]
  CMD --> CTRL["Control manual / asistencias"]
  CTRL --> ACT["Actuadores: motor y RCS"]
  ACT --> PHY["Motor físico 3D"]
  PHY --> STATE["Estado de la nave"]
  STATE --> NAV["Navegación"]
  STATE --> MISSION["Gestor de misión"]
  NAV --> TEL["Telemetría"]
  MISSION --> TEL
  TEL --> UI
```

## Sistemas de referencia

Se definirá un marco cartesiano inercial simplificado centrado en la Tierra (estática en esta versión) y un marco local del vehículo. La orientación se mantendrá con cuaterniones para evitar singularidades de Euler; pitch, yaw y roll serán principalmente magnitudes de control y visualización.

## Simulación temporal

Actualización del estado mediante un paso numérico controlado. A 5× se ejecutarán más pasos físicos por tiempo real cuando sea posible; **no** se quintuplicará sin más el tamaño del paso. El integrador concreto se elegirá tras pruebas de estabilidad orbital.

## Orden de desarrollo

1. Matemáticas, estado 3D y gravedad con JUnit.
2. Integración y casos de prueba orbital.
3. Motor, masa variable y separación de etapas.
4. Dinámica de actitud, RCS y controles manuales.
5. Atmósfera y contacto con superficie.
6. Navegación, telemetría y primera interfaz JavaFX.
7. Automatización limitada y secuencia de misión.
8. Retorno, aterrizaje, resultados y pruebas de integración.

## Aspectos aún por diseñar

- Parámetros numéricos de ambos motores y etapas.
- Presupuesto delta-v y trayectoria viable de retorno.
- Momentos de inercia y límites de torques de RCS.
- Umbrales de daño crítico y aterrizaje seguro.
- Diseño visual y disposición exacta de los instrumentos.

Véase [Especificación](specification.md) y [Decisiones](decisions.md).
