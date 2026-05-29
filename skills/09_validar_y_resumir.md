# Skill 09: Validar, Commit y Resumir Sesión

Este es el último paso obligatorio de cualquier sesión de desarrollo. Su objetivo es asegurar el control de calidad, guardar los cambios con commits limpios bajo la norma establecida, y generar la bitácora para que el usuario e IAs futuras estén perfectamente informados.

---

## 📋 Instrucciones para la IA

### 1. Control de Calidad Final
- Verifica que todo el código modificado compile y no tenga errores de formateo o linter.
- Asegúrate de no haber dejado comentarios "TODO", console.logs de depuración (a menos que sean de log de sistema), o código muerto innecesario.

### 2. Creación de Commits en Git (Regla Estricta)
Antes de guardar tus cambios en Git, lee detalladamente el archivo [reglas_commit.md](file:///d:/Skills/global/reglas_commit.md). 
- El commit debe ser en **español**.
- Máximo **40 caracteres**.
- Debe comenzar por un verbo de acción conjugado de la lista (`agregara`, `modificara`, `eliminara`, `implementara`, `corregira`, `refactorizara`, `limpiara`).
- **Ejemplo:** `git commit -m "agregara validaciones de formulario"` (38 caracteres).

### 3. Registro de Sesión (Bitácora Obligatoria)
Completa y añade una entrada al archivo de bitácora del proyecto (ej. `README.md` de logs o un archivo específico de la sesión en la carpeta de soporte) usando **exactamente** el formato de la [plantilla_entrada.md](file:///d:/Skills/global/plantilla_entrada.md):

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

## 🎯 Criterio de Aceptación del Paso

- Todos los archivos modificados están guardados y commiteados con mensajes válidos de <40 caracteres.
- Se ha generado y rellenado la plantilla de entrada de sesión correspondiente.
- El usuario recibe un reporte final limpio y conciso con los pendientes detallados.
