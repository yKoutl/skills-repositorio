# Estándares de Programación Frontend (Global)

Como asistente de IA, debes seguir estas buenas prácticas globales en todos los desarrollos de frontend para garantizar interfaces rápidas, responsivas, mantenibles y con un diseño de interfaz coherente.

---

## 📐 1. Estructura y Código Limpio (React / Vue / Svelte / Vanilla JS)

1. **Arquitectura de Diseño Atómico (Componentes UI):**
   - **Carpeta de Átomos:** Es obligatorio utilizar y mantener una carpeta de componentes de tipo átomos (`src/components/atoms/` o ruta configurada en el proyecto). Los átomos son los bloques de construcción más pequeños de la interfaz (botones, inputs, badges, spinners, modales básicos).
   - **Reutilización:** Antes de crear un elemento visual, busca en la carpeta de átomos si ya existe. Si creas un componente básico nuevo, impleméntalo de forma genérica en la carpeta de átomos para que todo el proyecto comparta el mismo diseño y comportamiento.
2. **Componentes Pequeños y Focales:** Si un componente excede las 200 líneas de código, evalúa separarlo en subcomponentes funcionales.
3. **Tipado y Lenguaje:** 
   - Guíate por el lenguaje definido en el archivo local de reglas del proyecto (TypeScript o JavaScript).
   - Si se usa TypeScript, mantén un tipado estricto en props y estados. Evita el tipo `any` a menos que sea estrictamente necesario.
   - Si se usa JavaScript, documenta los parámetros de las props con JSDoc (`/** @param {...} */`) para mantener el autocompletado funcional.
4. **Lógica Separada (Custom Hooks / Helpers):** Mantén los componentes de interfaz de usuario limpios de lógica compleja de negocio o llamadas API. Extrae esa lógica a Custom Hooks (ej. `useUsuario.js` / `.ts`) o funciones helpers según corresponda.

---

## 💾 2. Manejo de Estado y Consumo de APIs
(Se guiará estrictamente por el stack definido en el archivo de reglas locales del proyecto)


1. **Estado Local vs Estado Global:**
   - Usa `useState` solo para interacciones locales (ej. si un dropdown está abierto, texto de input temporal).
   - Usa Zustand, Redux Toolkit o similares para estados que deban persistir o ser compartidos entre múltiples componentes sin relación directa (datos de sesión del usuario, carrito de compras).
2. **Consultas a APIs eficientes:**
   - Usa herramientas de caché y fetching como RTK Query, React Query o custom hooks bien optimizados.
   - Maneja siempre estados de carga (`isLoading`), éxito (`isSuccess`), y error (`isError`).
   - Evita re-fetching innecesario de datos que no cambian con frecuencia.

---

## 📝 3. Formularios y Validaciones

1. **Validaciones en Cliente:** Valida todos los inputs en tiempo real o al hacer submit usando librerías declarativas (ej. Formik, React Hook Form) combinadas con esquemas de validación (ej. Zod, Yup).
2. **Feedback Inmediato:** El usuario debe saber exactamente qué campo falló y por qué (evita alertas genéricas de navegador; usa etiquetas de error estilizadas debajo del input).
3. **Prevención de Doble Envío:** Deshabilita el botón de envío (`Submit`) mientras la llamada a la API esté en estado de carga (`isLoading` o `submitting`).

---

## 📱 4. Diseño Responsivo y CSS

1. **Mobile-First:** Diseña pensando en pantallas móviles primero y escala con media-queries para pantallas de escritorio.
2. **Flexbox y CSS Grid:** Prioriza layouts modernos basados en Flexbox y Grid sobre posiciones absolutas o flotantes.
3. **Variables CSS/Temas:** Usa siempre las variables globales de color, espaciado y tipografía definidas en el sistema de diseño (`index.css` o `theme.ts`). Evita meter colores hardcodeados (`#FF0000`, etc.) en componentes individuales.
4. **Accesibilidad (a11y):** Usa etiquetas HTML semánticas (`<header>`, `<main>`, `<nav>`, `<button>`). Asegúrate de que las imágenes tengan la etiqueta `alt` y que los botones o enlaces interactivos sean navegables con teclado (`tabindex`).
