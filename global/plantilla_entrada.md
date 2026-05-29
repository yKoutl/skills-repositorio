# Plantilla de Registro de Entrada de Sesión (Bitácora)

Usa esta plantilla exacta al final de cada sesión de trabajo (`09_validar_y_resumir.md`) o cuando guardes tus cambios para documentar lo realizado.

```markdown
### YYYY-MM-DD · <Título corto>
- **Tipo**: feat | fix | refactor | docs | chore
- **Alcance**: frontend | backend | ambos | docs
- **Responsable**: Gastón / IA
- **Resumen**: 1-2 oraciones sobre qué se hizo y por qué.
- **Archivos / módulos tocados**:
  - `eb-front/src/store/<x>/<x>-slice.ts`
  - `eb-back/src/modules/<x>/...`
- **Decisiones clave**: <ej. "se eligió Mongo embebido en vez de relación porque…">
- **Pendiente / follow-up**: <…>
- **Carpeta de soporte**: `sesiones/YYYY-MM-DD-<tipo>-<slug>/`
```

---

## 📖 Instrucciones de Llenado para la IA:

1. **Fecha (`YYYY-MM-DD`):** Debe ser la fecha actual del sistema.
2. **Título corto:** Un resumen muy breve de la sesión (ej. `Creación de endpoint de Login`).
3. **Tipo:** Elige una de las siguientes opciones:
   - `feat`: Nueva característica.
   - `fix`: Corrección de un bug.
   - `refactor`: Mejora del código sin cambiar comportamiento.
   - `docs`: Solo cambios en documentación.
   - `chore`: Tareas de mantenimiento, dependencias, compilación.
4. **Alcance:** Indica a qué componentes afectó (`frontend`, `backend`, `ambos` o `docs`).
5. **Responsable:** Pon `Gastón / IA` si trabajaron en conjunto, o `IA` si fue una tarea autónoma aprobada.
6. **Resumen:** Sé breve y conciso, explicando el qué y el por qué.
7. **Archivos / módulos tocados:** Lista los archivos modificados o creados con sus rutas relativas.
8. **Decisiones clave:** Describe cualquier decisión técnica que tomaste y la justificación técnica de la misma.
9. **Pendiente / follow-up:** Deja notas claras de qué quedó pendiente o qué paso debe seguir el usuario o la IA en la próxima sesión.
10. **Carpeta de soporte:** Crea (si aplica) o indica la ruta de la carpeta de soporte donde se guardan capturas, scripts o planes relacionados con esta sesión. El formato es `sesiones/YYYY-MM-DD-<tipo>-<slug>/` (ej: `sesiones/2026-05-29-feat-login-endpoint/`).
