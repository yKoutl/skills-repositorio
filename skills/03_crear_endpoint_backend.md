# Skill 03: Crear Endpoint Backend

El objetivo de esta habilidad es codificar la lógica del endpoint en el Backend de manera limpia, segura y siguiendo las convenciones del stack tecnológico del proyecto.

---

## 📋 Instrucciones para la IA

1. **Revisa las reglas globales de Backend:**
   - Asegúrate de tener presentes las directrices de [backend_rules.md](file:///d:/Skills/global/backend_rules.md) (seguridad, validaciones de entrada, manejo de errores, códigos HTTP correctos).
2. **Crea / Modifica el Controlador y Servicio:**
   - Implementa la lógica de negocio en la capa de servicios o controladores según la arquitectura del proyecto.
   - Utiliza esquemas de validación de datos (Zod, Joi, etc.) en el punto de entrada del request.
3. **Crea / Modifica los Modelos/Entidades de Base de Datos:**
   - Si requieres interactuar con tablas de base de datos, implementa los modelos correspondientes de forma limpia.
4. **Agrega las Rutas:**
   - Registra el endpoint en el enrutador del backend.

---

## 🎯 Criterio de Aceptación del Paso

- El endpoint backend compila sin errores de TypeScript/linter.
- Se manejan los casos de error comunes (400 Bad Request, 404 Not Found, 500 Internal Error) y se devuelven respuestas JSON homogéneas.
