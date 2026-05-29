# Skill 07: Componente y Formulario (UI y Lógica)

El objetivo de esta habilidad es maquetar y dar estilo a los componentes visuales del frontend, conectándolos con los hooks/slices creados en el Paso 06, validando las entradas de los formularios y asegurando la consistencia visual mediante el uso de la carpeta de átomos.

---

## 📋 Instrucciones para la IA

1. **Revisa y Reutiliza los Componentes de la Carpeta de Átomos:**
   - Antes de crear un botón, input, dropdown o spinner, inspecciona la carpeta de componentes comunes o de átomos (`src/components/atoms/` o la ruta de átomos especificada en `.ai_project_rules.md`).
   - Si no existe un átomo básico que necesitas, créalo en esa carpeta de forma genérica y parametrizada (con props claras) para que pueda reutilizarse en el resto del proyecto.
2. **Revisa las reglas globales de Frontend:**
   - Asegúrate de tener presentes las directrices de [frontend_rules.md](file:///d:/Skills/global/frontend_rules.md) (diseño responsivo, uso de variables de color/tema, accesibilidad).
3. **Crea el Componente o Vista Principal:**
   - Maqueta el HTML/JSX semántico utilizando los átomos ya existentes.
   - Aplica estilos usando el framework CSS configurado en el proyecto.
4. **Implementa el Formulario y Validaciones:**
   - Muestra mensajes de error claros y estilizados para cada campo inválido.
5. **Conecta los Hooks de API:**
   - Vincula el envío del formulario con la mutación o endpoint de backend.
   - Deshabilita el botón de submit mientras la petición esté cargando (`isLoading`).
   - Proporciona retroalimentación visual (toast notifications o loaders).

---

## 🎯 Criterio de Aceptación del Paso

- El componente es 100% responsivo, compila sin errores y sigue la arquitectura de diseño atómico.
- Los nuevos componentes básicos de UI se han guardado ordenadamente en la carpeta de átomos.
- Se proporciona retroalimentación visual clara (loaders, mensajes de éxito, manejo de errores).

