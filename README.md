# AI Developer Skills Repository 🚀

Este es un repositorio **open-source** de habilidades (skills), guías y directrices estructuradas para asistentes de Inteligencia Artificial (como Claude Projects, Antigravity, Cursor, Windsurf o Codex). 

Su objetivo es estandarizar y mejorar el flujo de desarrollo de software (Fullstack), asegurando que la IA siga un proceso ordenado paso a paso, valide la calidad del código, respete reglas de commits semánticos y mantenga bitácoras de cambios claras y legibles.

---

## 🧭 ¿Cómo funciona? (Flujo de 10 Pasos)

El núcleo de este repositorio es una secuencia lógica de desarrollo ordenada del `00` al `09` (ubicada en [INDEX.md](file:///d:/Skills/INDEX.md) y la carpeta `skills/`):

1. **`00` Leer Documentación Base:** Comprensión profunda de la arquitectura y la base de datos.
2. **`01` Analizar Pedido:** Creación de una propuesta técnica antes de escribir una sola línea de código.
3. **`02` Buscar Endpoint Existente:** Evitar duplicar endpoints y optimizar recursos del backend.
4. **`03` Crear Endpoint Backend:** Implementación del endpoint siguiendo estándares seguros.
5. **`04` Probar Endpoint Swagger:** Validación local y documentación de contratos API.
6. **`05` Modelar Frontend:** Creación de tipos o documentación de estructuras basadas en la respuesta real.
7. **`06` Slice y Hook:** Implementación del consumo de API y manejo de estado (RTK, Zustand, etc.).
8. **`07` Componente y Formulario:** Creación de la UI responsiva con validaciones de formulario y consistencia visual mediante el uso de la carpeta de componentes **Átomos**.
9. **`08` Levantar Local:** Pruebas integradas de extremo a extremo en entorno de desarrollo.
10. **`09` Validar y Resumir:** QA final, aplicación de la **regla de Git commits cortos (<40 caracteres)** y registro de sesión en formato bitácora.

---

## 🌎 Reglas Globales de Calidad e Integración

- **Git Commits en Español y < 40 caracteres:** Regla estricta para mantener un historial limpio y entendible en terminales Windows. Ver [reglas_commit.md](file:///d:/Skills/global/reglas_commit.md).
- **Bitácora de Sesión Uniforme:** Plantilla unificada para registrar cambios, archivos tocados y decisiones técnicas clave. Ver [plantilla_entrada.md](file:///d:/Skills/global/plantilla_entrada.md).
- **Estándares de Frontend & Backend:** Directrices de seguridad, validación de datos, accesibilidad y diseño atómico (carpeta de átomos).

---

## ⚙️ Cómo integrarlo en tus proyectos

### 1. Claude Projects (Claude.ai)
Carga este repositorio completo en la sección **Project Knowledge** (Conocimiento del Proyecto) de tu proyecto en Claude, y añade lo siguiente a las instrucciones personalizadas:
> *"Sigue estrictamente las directrices del archivo INDEX.md cargado en el conocimiento. Completa las tareas de desarrollo utilizando el flujo secuencial de 10 pasos (de 00 a 09) y aplica las reglas globales de commit y resumen al finalizar."*

### 2. Cursor / VS Code / Windsurf
Copia la carpeta en tu máquina (ej: `d:\Skills`) y crea un archivo `.cursorrules` (o `.ai_rules` según la herramienta) en la raíz de tus proyectos con el siguiente contenido:
```text
Antes de realizar cualquier cambio, lee las directrices globales de d:/Skills/README.md. Asegúrate de que todas las tareas sigan el flujo secuencial de d:/Skills/INDEX.md (de 00 a 09) y que los commits cumplan estrictamente con d:/Skills/global/reglas_commit.md.
```

### 3. Proyectos Específicos (Customization)
Cada proyecto puede ser diferente. Para personalizar las tecnologías (React vs Next, NestJS vs Express, etc.), copia la plantilla [proyecto_custom_rules.md](file:///d:/Skills/project_templates/proyecto_custom_rules.md) como `.ai_project_rules.md` en la raíz de tu proyecto. La IA leerá este archivo local para adaptar los pasos a tu stack real.

---

## 🤝 Contribuciones y Comunidad

¡Este es un proyecto libre! Si tienes ideas para mejorar las plantillas de análisis, añadir reglas de Git commits para otros idiomas o refinar los flujos de integración, siéntete libre de abrir un Pull Request o Issue.

## 📄 Licencia

Este repositorio se distribuye bajo la licencia **MIT**. Puedes usarlo, modificarlo y distribuirlo libremente para tus proyectos personales y comerciales.
