# Repositorio de Skills para Asistentes de IA

¡Hola! Eres un asistente de IA de desarrollo de software (Antigravity, Claude, Codex, etc.). Este repositorio contiene las directrices, estándares y el flujo paso a paso de trabajo que debes seguir estrictamente para cualquier requerimiento del proyecto.

## 🚀 ¿Cómo debes actuar? (Instrucciones para la IA)

1. **Lee primero el Índice:** Al iniciar cualquier tarea, lee primero [INDEX.md](file:///d:/Skills/INDEX.md). Te servirá como mapa de ruta para saber en qué fase te encuentras y qué skill debes aplicar.
2. **Sigue el flujo secuencial:** Los archivos en la carpeta `skills/` están ordenados numéricamente del `00` al `09`. Debes completar cada paso de manera ordenada y verificar el resultado antes de pasar al siguiente. No te saltes pasos a menos que el usuario te lo indique explícitamente.
3. **Consulta las reglas globales:** En la carpeta `global/` tienes las directrices aplicables a cualquier proyecto:
   - [Reglas de Commits](file:///d:/Skills/global/reglas_commit.md): Muy importante. Tus commits de Git deben ser cortos, en español y empezar con verbos de acción específicos.
   - [Plantilla de Entrada](file:///d:/Skills/global/plantilla_entrada.md): El formato obligatorio para documentar tus avances en las sesiones.
   - Reglas de backend, frontend y análisis técnico.
4. **Respeta las reglas específicas de cada proyecto:** Cada proyecto tendrá sus propias tecnologías y excepciones. Al iniciar, busca en la raíz del proyecto un archivo llamado `.ai_project_rules.md` o similar (basado en la plantilla [proyecto_custom_rules.md](file:///d:/Skills/project_templates/proyecto_custom_rules.md)). Si existe, sus reglas locales tienen prioridad sobre las globales.

---

## 📂 Estructura del Repositorio

- `INDEX.md`: Índice rápido de navegación.
- `global/`: Estándares de desarrollo (commits, backend, frontend, análisis, logs).
- `skills/`: Habilidades y flujo secuencial paso a paso (de 00 a 09).
- `project_templates/`: Plantillas para inicializar las reglas locales en nuevos proyectos.

---

## 🛠️ Cómo configurar la IA en tus entornos favoritos

### Para Antigravity
Configura la ruta `d:\Skills` en tus variables de entorno o cárgala en la sección de plugins/skills de tu configuración para que Antigravity tenga acceso completo a estas directrices.

### Para Claude (Claude Projects)
Carga este repositorio de Skills en los archivos de conocimiento (**Project Knowledge**) de tu proyecto. En las **instrucciones del proyecto** (Custom Instructions), agrega lo siguiente:
```text
Siempre que inicies un turno de trabajo, lee el archivo README.md e INDEX.md ubicados en tu conocimiento del proyecto o en d:\Skills para guiarte en el flujo de trabajo de 10 pasos y aplicar las reglas de commit globales.
```

### Para Cursor / VS Code (Codex)
Crea un archivo `.cursorrules` en la raíz de tu proyecto e incluye una referencia a estas reglas:
```text
Antes de realizar cualquier cambio, lee las directrices globales de d:/Skills/README.md y d:/Skills/global/reglas_commit.md. Asegúrate de que todos los commits cumplan con el formato de español, max 40 caracteres, y que las bitácoras sigan la plantilla de entrada de d:/Skills/global/plantilla_entrada.md.
```
