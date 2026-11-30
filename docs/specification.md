# Especificación funcional y alcance

> **Estado:** diseño aprobado, pendiente de implementación.  
> **Versión:** 1.2 · 30/11/2026  
> **Fecha prevista de entrega:** 16/01/2027

## 1. Descripción

Simulador espacial con **física tridimensional y presentación instrumentada en 2D**, implementado como aplicación de escritorio en Java y JavaFX. El usuario no ve una escena exterior ni un modelo gráfico del cohete; observa su estado mediante una Navball, telemetría y paneles de navegación.

La misión principal consiste en lanzar un cohete fijo de dos etapas, alcanzar una órbita terrestre baja aproximadamente circular, ejecutar el retorno y aterrizar de forma segura en cualquier punto válido de una superficie terrestre idealizada.

**Nota de alcance:** la misión orbital completa es el objetivo del producto, aunque la entrega académica del 16/01/2027 contendrá únicamente las funciones implementadas y verificadas hasta esa fecha. Las restantes seguirán previstas para versiones posteriores; se validarán fases por separado antes de integrarlas.

## 2. Alcance acordado

| Área | Decisión |
| --- | --- |
| Espacio | Posición, velocidad, aceleración y orientación 3D |
| Gravedad | Central, dependiente de la distancia al centro terrestre |
| Órbitas | Calculadas físicamente bajo hipótesis simplificadas |
| Tierra | Esférica, estática, sin relieve |
| Atmósfera | Densidad variable y fuerzas aerodinámicas básicas |
| Cohete | Configuración fija, dos etapas separables |
| Propulsión | Combustible y oxidante propios; empuje regulable; masa variable |
| Actitud | Pitch, yaw, roll, dinámica rotacional y RCS |
| Daños | Condiciones críticas de fallo; sin averías progresivas de subsistemas |
| Control | Manual; estabilización; ascenso automático; asistencia de frenado vertical al aterrizar |
| Interfaz | Instrumentos fijos y pestañas; Navball; telemetría y gráfica orbital 2D |
| Misión | Lanzamiento, separación, inserción orbital, desorbitado manual, descenso y aterrizaje |
| Objetivo orbital | Una órbita terrestre baja aproximadamente circular |
| Aterrizaje | Cualquier zona segura en superficie esférica uniforme; sin patas desplegables |
| Tiempo | Pausa, 1× y 5× |
| Persistencia | Ninguna inicialmente |
| Pruebas | JUnit: física, navegación y lógica de misión |

## 3. Requisitos funcionales candidatos

Los códigos siguientes identifican los requisitos aprobados de la versión documental 1.2. Su implementación y evidencias se registran en la [matriz de trazabilidad](requirements.md); cualquier cambio de alcance requiere aprobación y entrada en [decisions.md](decisions.md).

### Física y entorno
- **RF-01:** Actualizar posición, velocidad y aceleración tridimensionales de la nave con un paso físico controlado.
- **RF-02:** Calcular la aceleración de gravedad radial terrestre.
- **RF-03:** Calcular densidad atmosférica variable con altitud y efectos aerodinámicos básicos.
- **RF-04:** Actualizar orientación y velocidad angular ante torques del sistema de control.
- **RF-05:** Detectar el contacto con una superficie terrestre esférica, sin relieve.

### Vehículo
- **RF-06:** Modelar una configuración fija de dos etapas con masa seca y depósitos predefinidos.
- **RF-07:** Consumir combustible y oxidante y modificar la masa durante el funcionamiento del motor.
- **RF-08:** Regular el empuje y permitir encendido y apagado de motores según sus restricciones.
- **RF-09:** Separar las etapas; no continuar la simulación de la etapa descartada.
- **RF-10:** Aplicar los torques de actitud producidos por el sistema RCS.
- **RF-11:** Detectar fallos por condiciones críticas, incluido un impacto destructivo, sin modelo detallado de daños progresivos.

### Navegación
- **RF-12:** Calcular altitud y velocidades relevantes para el vuelo.
- **RF-13:** Obtener elementos orbitales básicos, incluidas apoapsis y periapsis, cuando matemáticamente estén definidos.
- **RF-14:** Identificar cumplimiento de criterios configurados para la órbita circular objetivo.
- **RF-15:** Calcular referencias de navegación, incluido horizonte local, prograde y retrograde.
- **RF-16:** Representar la trayectoria calculada mediante un gráfico orbital 2D, con limitaciones explícitas de proyección.

### Control
- **RF-17:** Permitir control manual de potencia, orientación y separación de etapas.
- **RF-18:** Proporcionar estabilización automática de actitud.
- **RF-19:** Ejecutar una secuencia predefinida de ascenso automático.
- **RF-20:** Proporcionar asistencia de frenado vertical para el aterrizaje; no equivale a aterrizaje autónomo integral.
- **RF-21:** Permitir transferir el control entre usuario y asistencias y conocer en todo momento el modo activo.

### Interfaz
- **RF-22:** Mostrar Navball funcional con orientación y marcadores de navegación esenciales.
- **RF-23:** Mostrar en tiempo real altitud, velocidades, aceleración, orientación, tiempo, etapa, potencia y propelentes.
- **RF-24:** Ofrecer una pantalla con instrumentos críticos fijos y paneles secundarios por pestañas.
- **RF-25:** Mostrar datos y gráfica orbital 2D.
- **RF-26:** Mostrar estado de sistemas, alertas y registro de eventos significativos.

### Misión y ejecución
- **RF-27:** Gestionar una sola misión principal con objetivos y fases diferenciadas.
- **RF-28:** Detectar éxito o fracaso y mostrar puntuación y causa del resultado.
- **RF-29:** Evaluar el aterrizaje según velocidad de contacto y orientación dentro de umbrales aún por definir.
- **RF-30:** Permitir iniciar, pausar, reanudar y reiniciar la simulación.
- **RF-31:** Admitir velocidad temporal normal y 5× con integración físicamente estable.
- **RF-32:** Funcionar localmente sin cuentas, servidores ni conexión obligatoria.

## 4. Requisitos no funcionales propuestos

- **RNF-01 — Separación de responsabilidades:** física, vehículo, navegación, control, misión e interfaz desacoplados.
- **RNF-02 — Testabilidad:** cálculos físicos y orbitales ejecutables sin iniciar JavaFX.
- **RNF-03 — Reproducibilidad:** mismas condiciones iniciales y entradas deben generar resultados numéricamente equivalentes.
- **RNF-04 — Estabilidad:** impedir propagación silenciosa de NaN, infinitos y estados físicos inválidos.
- **RNF-05 — Rendimiento:** objetivo inicial de 60 pasos físicos por segundo a 1×, sujeto a verificación.
- **RNF-06 — Interfaz:** telemetría legible, indicadores críticos persistentes y modo de control visible.
- **RNF-07 — Portabilidad:** entrega ejecutable en Windows; compatibilidad adicional según tiempo disponible.
- **RNF-08 — Mantenibilidad:** unidades, sistemas de referencia y ecuaciones documentados.
- **RNF-09 — Verificación:** pruebas unitarias para gravedad, integración, órbitas, consumo y reglas de misión.

## 5. Restricciones y exclusiones

- No habrá vista exterior 3D ni escena de vuelo 2D con el cohete representado.
- No habrá editor de cohetes, configuración libre de etapas ni otras misiones.
- No se simularán relieve, obstáculos, patas de aterrizaje ni trayectorias de etapas descartadas.
- No habrá rotación terrestre, perturbaciones de otros cuerpos ni meteorología detallada.
- No se exigirán cambios de plano, encuentros orbitales o transferencias complejas.
- No habrá piloto automático orbital integral, ni base de datos ni guardado de partidas.

## 6. Validación y puntos técnicos pendientes

Antes de programar la misión integrada deberán concretarse: constantes y sistemas de referencia, masas y relación empuje/peso, presupuesto delta-v, parámetros de la órbita objetivo, reserva para desorbitado y aterrizaje, umbrales de contacto seguro, modelo de RCS y estrategia de integración temporal.

El hecho de limitar los objetivos de misión **no elimina** la necesidad de dimensionar un cohete físicamente capaz de alcanzarlos. La asistencia vertical de aterrizaje **no asegura por sí sola** una velocidad horizontal segura.

## 7. Prioridades

- **P0 — Núcleo:** física 3D, gravedad, cohete de dos etapas, empuje/consumo, control manual, navegación y telemetría básica.
- **P1 — Integración de misión:** objetivo orbital, retorno, aterrizaje, asistencias, alertas, puntuación, Navball y representación orbital completa.
- **P2 — Ampliaciones no comprometidas:** gráficos históricos, informes extendidos, personalización, sonidos y más escenarios.

La prioridad P0/P1 guía la implementación; no afirma que esas funciones estén terminadas ni garantiza su inclusión en el corte académico. Si quedan pendientes, figurarán como trabajo futuro en la memoria y continuarán en el producto.

## 8. Referencias de documentación

- [Arquitectura](architecture.md)
- [Registro de decisiones](decisions.md)
- [Matriz de trazabilidad](requirements.md)
- [Roadmap](roadmap.md)
- Enunciado oficial del TFC proporcionado por el centro (archivo externo al repositorio).
