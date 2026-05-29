# Skill 02: Buscar Endpoint Existente

El objetivo de esta habilidad es prevenir la duplicidad de endpoints y lógica de negocio. Antes de crear un nuevo servicio backend, debes cerciorarte de que no exista un endpoint similar que pueda ser reutilizado o extendido.

---

## 📋 Instrucciones para la IA

1. **Inspecciona las rutas del backend:**
   - Revisa los archivos de rutas (`routes.ts`, `routes.py`, etc.) y controladores en el backend del proyecto.
2. **Inspecciona la documentación de Swagger o Postman:**
   - Si el proyecto cuenta con archivo Swagger (`swagger.yaml`, `swagger.json`, etc.) o documentación de API, revísalo para buscar endpoints que realicen funciones similares.
3. **Evalúa la reutilización:**
   - Si encuentras un endpoint similar (ej: `GET /api/v1/usuarios` cuando necesitas buscar por email), evalúa si agregar un parámetro de consulta (`query parameter`) es mejor que crear un endpoint completamente nuevo (`GET /api/v1/usuarios/por-email`).
4. **Documenta el hallazgo:**
   - Registra en tu análisis si reutilizarás un endpoint existente o si es estrictamente obligatorio crear uno nuevo.

---

## 🎯 Criterio de Aceptación del Paso

- Estás 100% seguro de que no existe un endpoint que haga lo mismo.
- Si decidiste reutilizar un endpoint existente, tienes claro qué parámetros adicionales debes soportar.
