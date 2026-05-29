# Estándares de Programación Backend (Global)

Como asistente de IA, debes seguir estas buenas prácticas globales en todos los desarrollos de backend para asegurar la robustez, seguridad y rendimiento del código.

---

## ⚡ 1. Diseño y Estructura de APIs REST

1. **Nombres de Endpoints Claros y en Plural:**
   - **Correcto:** `GET /api/v1/usuarios`
   - **Incorrecto:** `GET /api/v1/obtenerUsuario` o `POST /api/v1/crear_usuario`
2. **Métodos HTTP Correctos:**
   - `GET`: Para recuperar información (sin efectos secundarios).
   - `POST`: Para crear recursos nuevos.
   - `PUT`/`PATCH`: Para actualizar recursos existentes.
   - `DELETE`: Para eliminar o desactivar recursos.
3. **Códigos de Estado HTTP Semánticos:**
   - `200 OK`: Éxito general.
   - `201 Created`: Recurso creado exitosamente.
   - `400 Bad Request`: Error de validación de entrada por parte del cliente.
   - `401 Unauthorized`: No autenticado.
   - `403 Forbidden`: Autenticado pero sin permisos para ese recurso.
   - `404 Not Found`: Recurso inexistente.
   - `500 Internal Server Error`: Fallo inesperado en el servidor.

---

## 🔒 2. Seguridad y Validaciones

1. **Nunca Confíes en el Cliente:** Todo dato que venga en el cuerpo (`body`), parámetros (`params`) o consulta (`query`) de la petición debe validarse estrictamente con esquemas (ej. Zod, Joi, Class-Validator, Pydantic) antes de procesarse.
2. **Manejo de Contraseñas:** Las contraseñas deben ser hasheadas con algoritmos seguros como `bcrypt` o `argon2` antes de almacenarse en la base de datos. Jamás guardes texto plano.
3. **Prevención de Inyecciones SQL / NoSQL:** Usa siempre ORMs/ODMs (ej. Prisma, TypeORM, Mongoose, SQLAlchemy) o consultas parametrizadas. Nunca concatenes variables directamente en consultas CRUD.

---

## 🛠️ 3. Manejo de Errores y Excepciones

1. **Bloques Try-Catch Controlados:** No dejes excepciones sueltas que puedan tumbar el servidor.
2. **Respuestas de Error Homogéneas:** Todos los errores devueltos al cliente deben seguir una estructura consistente. Ejemplo:
   ```json
   {
     "exito": false,
     "mensaje": "La contraseña proporcionada es incorrecta.",
     "codigo_error": "AUTH_INVALID_PASSWORD",
     "detalles": null
   }
   ```
3. **Logs Inteligentes:** Registra los errores en consola o sistemas de logging con suficiente contexto (ruta del endpoint, stack trace, ID del usuario si aplica) pero sin exponer datos sensibles (como contraseñas o tarjetas de crédito).

---

## 💾 4. Base de Datos y Rendimiento

1. **Indexación:** Asegúrate de crear índices en campos muy consultados o usados en búsquedas de claves foráneas.
2. **Consultas Eficientes (N+1 Problem):** Evita hacer queries de base de datos dentro de bucles `for` o `map`. Usa `joins` o precarga de relaciones (`eager loading`).
3. **Cierre de Conexiones:** Maneja adecuadamente el ciclo de vida y los pools de conexión de base de datos para evitar agotamiento de puertos.
