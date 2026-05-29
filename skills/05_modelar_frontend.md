# Skill 05: Modelar Frontend

El objetivo de esta habilidad es trasladar el contrato del API del backend al Frontend mediante tipos/interfaces estructurados (en TypeScript) o modelos documentados (en JavaScript), garantizando la seguridad e integridad de los datos.

---

## 📋 Instrucciones para la IA

1. **Revisa las respuestas del Backend:**
   - Toma los JSONs de respuesta y de payload validados en el Paso 04.
2. **Crea los Modelos / Interfaces en el Frontend:**
   - Si el proyecto usa **TypeScript**: Define las interfaces o tipos correspondientes en los directorios de tipos (`src/types/`, `src/interfaces/`) sin usar `any`.
   - Si el proyecto usa **JavaScript**: Crea esquemas de validación (como Zod si se usa en el front) o documenta las estructuras con comentarios JSDoc detallando el tipo de cada propiedad.
   - Nombra las propiedades de manera idéntica a cómo las envía/recibe el backend (ej: camelCase vs snake_case).
3. **Verificación:**
   - Asegúrate de definir cuáles campos son opcionales (`?`), nulos o de solo lectura.

---

## 🎯 Criterio de Aceptación del Paso

- Las estructuras y tipos en el frontend están definidos conforme a la tecnología del proyecto.
- No hay inconsistencias de nombres de propiedades con respecto al backend.
- El tipado o la documentación de datos compila y es interpretable sin errores por el editor de código.

