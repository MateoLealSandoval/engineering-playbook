# ADR-0001: Pipelines con workflows reutilizables

> Ejemplo ilustrativo de cómo se documenta una decisión.

- **Estado:** aceptada
- **Fecha:** 2026-11-11
- **Decisores:** equipo técnico

## Contexto
Cada servicio mantenía su propio pipeline de CI/CD. Los cambios (nueva versión de Node, nuevo paso de seguridad) había que repetirlos en todos y los pipelines se desviaban entre sí.

## Opciones consideradas
1. **Pipeline propio por servicio:** máxima libertad, pero mucha duplicación y deriva.
2. **Workflows reutilizables en un repositorio central:** un cambio se propaga a todos; menos libertad por servicio.
3. **Acción compuesta por paso:** granular, pero más difícil de leer y de versionar el flujo completo.

## Decisión
Se adopta la opción 2: un repositorio de workflows reutilizables versionado por etiquetas. Cada servicio solo declara parámetros.

## Consecuencias
- Un cambio de proceso se hace una vez.
- Hay que versionar con cuidado: un error en el repositorio central afecta a todos.
- Los servicios con necesidades especiales pueden sobrescribir pasos con un job propio.
