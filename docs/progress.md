# Estado y seguimiento

> **Última actualización:** 30/11/2026.  
> Este registro contiene **hechos verificables**, no una lista de funcionalidades deseadas.

## Estado actual
| Área | Estado | Evidencia |
| --- | --- | --- |
| Definición y alcance | Documentado | [specification.md](specification.md) v1.2 |
| Decisiones técnicas | Documentado | [decisions.md](decisions.md) |
| Arquitectura propuesta | Documentado, no implementado | [architecture.md](architecture.md) |
| Matriz de requisitos | Preparada | [requirements.md](requirements.md) |
| Código del motor físico | Pendiente | Sin código fuente en el repositorio comprobado al 30/11 |
| Interfaz JavaFX | Pendiente | Sin código fuente en el repositorio comprobado al 30/11 |
| Pruebas automatizadas | Pendiente | Sin pruebas en el repositorio comprobado al 30/11 |
| Misión integrada | Pendiente | Sin implementación |

## Log de sesiones
### 30/11/2026 — Organización inicial
- Revisado repositorio y documentación anterior.
- Consolidada fuente de contexto, roadmap y matriz de trazabilidad sin redefinir el alcance.
- Creadas ocho Issues iniciales (#1–#8), con criterios de aceptación y referencias a requisitos; vinculadas en la matriz de trazabilidad.
- **Código ejecutado:** ninguno. **Pruebas realizadas:** ninguna.

## Bloqueos / decisiones técnicas pendientes
1. Definir unidades, sistema de referencia y parámetros del planeta.
2. Elegir integrador numérico tras casos de prueba.
3. Dimensionar vehículo de dos etapas y validar delta-v (órbita + retorno + reserva de aterrizaje).
4. Fijar umbrales de aterrizaje, limitaciones del RCS y condiciones críticas.
5. Configurar versiones efectivas de Java/JavaFX/JUnit y sistema de construcción.

## Próxima acción
**Preparar el entorno Java e implementar los tipos matemáticos y la gravedad radial**, junto con pruebas unitarias, sin construir todavía la interfaz visual final. Consultar [roadmap.md](roadmap.md) y Issues abiertos.

## Plantilla para una nueva sesión
```text
Fecha:
Objetivo/Issue:
Archivos modificados:
RF/RNF afectados:
Pruebas ejecutadas y resultados:
Decisiones nuevas (enlace):
Bloqueos:
Siguiente paso:
```

**Regla de cierre:** no marcar «completado» por haber escrito código; se requiere evidencia verificable (prueba o demostración reproducible).
