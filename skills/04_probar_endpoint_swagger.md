# Skill 04: Probar Endpoint Backend (Swagger)

El objetivo de esta habilidad es validar el comportamiento del endpoint del backend creado en el Paso 03 antes de integrarlo en el frontend, garantizando que cumple con el contrato de API esperado.

---

## 📋 Instrucciones para la IA

1. **Usa Swagger / OpenAPI:**
   - Si el backend cuenta con Swagger UI local (ej: `http://localhost:5000/api-docs`), levanta el servidor backend y realiza peticiones de prueba directamente desde la UI.
2. **Usa curl o scripts locales:**
   - Si no hay Swagger UI, escribe comandos `curl` o scripts de Node.js en la carpeta `sesiones/YYYY-MM-DD-<slug>/scratch/` para simular las peticiones y verificar la respuesta JSON.
3. **Casos de prueba a verificar:**
   - Envía datos válidos (espera `200 OK` o `201 Created`).
   - Envía datos inválidos (espera `400 Bad Request` con mensajes detallados de error).
   - Intenta acceder sin autorización (espera `401 Unauthorized` si aplica).
4. **Documenta los resultados:**
   - Guarda una copia de las respuestas exitosas y fallidas en el análisis o en un archivo de bitácora para que sirva de modelo de datos para el frontend.

---

## 🎯 Criterio de Aceptación del Paso

- El endpoint backend ha respondido correctamente a todas las pruebas de integración local.
- Las respuestas JSON validadas coinciden exactamente con los requerimientos de la interfaz.
