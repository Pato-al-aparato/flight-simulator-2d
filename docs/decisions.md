# Registro de decisiones de diseño

> **Versión de alcance:** 1.2 · 30/11/2026  
> Las decisiones aquí registradas son acuerdos de diseño, no evidencias de implementación.

| ID | Decisión | Justificación |
| --- | --- | --- |
| DEC-01 | Física de posición y orientación **3D**, interfaz **2D instrumentada** | Distinguir el proyecto por su instrumentación sin desarrollar gráficos 3D externos |
| DEC-02 | Java y JavaFX | Aplicación de escritorio compatible con el aprendizaje de DAM |
| DEC-03 | Tierra esférica con gravedad radial y **sin rotación** | Mantener trayectorias físicas simplificando referencias y velocidades relativas |
| DEC-04 | Cohete fijo de **dos etapas separables** | Conservar el carácter del lanzamiento y eliminar el editor de vehículos |
| DEC-05 | Motor cohete con combustible y oxidante propios | Permitir funcionamiento fuera de la atmósfera con masa variable |
| DEC-06 | Órbitas físicas y **una sola órbita baja circular objetivo** | Conservar mecánica orbital sin multiplicar objetivos ni maniobras |
| DEC-07 | Retorno con intervención manual y asistencia de frenado vertical | Evitar un piloto automático integral para toda la misión |
| DEC-08 | Piloto asistido limitado a estabilización, ascenso predefinido y frenado de aterrizaje | Reducir la complejidad de guiado sin eliminar automatización |
| DEC-09 | Daños por condiciones críticas en lugar de fallos progresivos por componente | Reducir estados y dependencias de subsistemas |
| DEC-10 | Superficie de aterrizaje esférica y uniforme, sin patas desplegables | Simplificar colisiones y geometría |
| DEC-11 | Pausa, 1× y 5× | Reducir opciones de aceleración temporal |
| DEC-12 | Una misión principal; sin persistencia inicial | Acotar experiencia y evitar infraestructura innecesaria |
| DEC-13 | Instrumentos fijos y pestañas secundarias | Mantener acceso a la telemetría esencial |
| DEC-14 | Motor físico independiente de JavaFX y pruebas JUnit | Facilitar validación y mantenimiento |
| DEC-15 | Mantener RCS y dinámica rotacional, aerodinámica básica y Navball | Características que **no** se han simplificado o eliminado |
| DEC-16 | Aterrizaje seguro en cualquier punto válido, sin regreso obligatorio a la plataforma | Reducir exigencias de navegación y guiado territorial |

## Cambios de alcance y antecedentes

1. **Concepto inicial:** simulador de vuelo visible en 2D.
2. **Reorientación:** física tridimensional sin escena exterior; interfaz de instrumentos.
3. **Versión 1.0:** misión orbital completa, dos etapas, control manual y automático integral.
4. **Versión 1.1:** piloto automático reducido, daños por condiciones críticas, Tierra estática y velocidades pausa/1×/5×.
5. **Versión 1.2:** superficie de contacto simplificada, órbita objetivo circular única y vehículo de configuración fija.

## Riesgos abiertos

- **R-01 (crítico):** dimensionar propulsión y reservas para alcanzar la órbita y regresar.
- **R-02 (crítico):** integración de fases orbitales y aterrizaje en la fecha disponible.
- **R-03 (alto):** estabilidad del integrador con 5× y fuerzas atmosféricas.
- **R-04 (alto):** marcos de referencia y rotaciones 3D de la Navball y los controles.
- **R-05 (alto):** seguridad en el aterrizaje con componentes verticales y horizontales de velocidad.

## Regla de modificación

Cualquier ampliación debe incluir motivo, impacto en requisitos, riesgos y fecha. No presentar cambios propuestos como si ya estuvieran implementados.
