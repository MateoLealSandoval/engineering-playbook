# Checklist de code review

Se revisa en este orden. Lo que una herramienta puede validar, no se discute en el review.

1. **Contexto:** el PR explica el porqué y referencia su issue.
2. **Diseño:** el cambio encaja con la arquitectura y no duplica algo existente.
3. **Corrección:** maneja errores, casos límite y concurrencia donde aplica.
4. **Pruebas:** cubren el cambio y fallarían si el comportamiento se rompiera.
5. **Seguridad:** entradas validadas, sin secretos, permisos mínimos.
6. **Operación:** logs útiles, métricas y forma de revertir.
7. **Legibilidad:** nombres claros, funciones pequeñas, comentarios solo para el "por qué".

## Cómo dar feedback

- Distingue **bloqueante** de **sugerencia** (`nit:` para detalles menores).
- Pregunta antes de asumir: "¿qué pasa si X?".
- Reconoce lo que está bien hecho.
- Un review debe resolverse en menos de un día hábil.
