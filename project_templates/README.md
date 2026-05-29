# Plantillas de Proyecto (Project Templates)

Esta carpeta contiene la plantilla necesaria para inicializar las **reglas de proyecto locales**. 

Debido a que cada proyecto puede usar diferentes frameworks, bases de datos o convenciones, la IA necesita conocer los detalles específicos de cada entorno.

---

## 🛠️ Cómo configurar un nuevo proyecto

1. **Copia la plantilla:**
   Copia el archivo [proyecto_custom_rules.md](file:///d:/Skills/project_templates/proyecto_custom_rules.md) a la raíz del repositorio de tu nuevo proyecto.
2. **Renombra el archivo:**
   Renómbralo a `.ai_project_rules.md` (o `.cursorrules` / `.windsurfrules` según la herramienta que uses).
3. **Personaliza los detalles:**
   Abre el archivo y rellena las secciones de:
   - Tecnologías y versiones (Frontend y Backend).
   - Estructura de carpetas local.
   - Puertos locales y variables de entorno clave.
   - Cualquier excepción o regla local que difiera de las globales.

---

## 💡 ¿Por qué es importante?

Cuando la IA empiece a trabajar en un proyecto, combinará:
1. **Reglas Globales (`d:\Skills`):** Las pautas generales de commits, análisis, estándares de programación y bitácoras.
2. **Reglas del Proyecto (archivo local `.ai_project_rules.md`):** Las tecnologías concretas de ese repositorio.

Esto evita que la IA asuma tecnologías incorrectas (como intentar instalar Tailwind cuando el proyecto usa CSS puro o usar Redux en un proyecto de Zustand).
