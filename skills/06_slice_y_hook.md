# Skill 06: Crear Slice y Hook (Estado y API)

El objetivo de esta habilidad es integrar la llamada del API y el manejo de estado en el Frontend de forma reactiva y limpia, utilizando las herramientas definidas en el proyecto (Zustand, Redux Toolkit, RTK Query, etc.).

---

## 📋 Instrucciones para la IA

1. **Revisa el Manejo de Estado del Proyecto:**
   - Consulta el stack específico del proyecto (ej: Redux Toolkit o Zustand).
2. **Crea / Modifica el Slice/Store:**
   - Define el estado inicial.
   - Crea los reducers o acciones para manipular el estado (ej: setear datos de sesión, actualizar listas).
3. **Crea el Hook de Consumo de API:**
   - Si se usa RTK Query, agrega el nuevo endpoint al API Slice existente (ej: `src/store/api/api-slice.ts` o creándolo en su carpeta correspondiente).
   - Si se usan hooks customizados con Axios, impleméntalos con soporte para estados de carga y error (ej: `useGetUsuarios.ts`).
4. **Exporta Selectores y Acciones:**
   - Asegúrate de exportar las acciones del slice y los selectores para que los componentes puedan consumirlos de forma limpia.

---

## 🎯 Criterio de Aceptación del Paso

- El slice y/o hooks de API están implementados sin errores de sintaxis o tipos.
- Las llamadas de red son controladas (con caché integrada si se usa RTK Query o React Query).
- El estado global cambia de manera predecible en respuesta a las llamadas API.
