# Plantilla de Análisis Técnico

La IA debe rellenar este documento antes de realizar cambios estructurales o escribir código. El análisis debe ser guardado en la carpeta de la sesión (ej. `sesiones/YYYY-MM-DD-<slug>/analisis.md`).

---

# Análisis Técnico: [Nombre del Requerimiento]

## 1. Entendimiento del Problema
- **Descripción del requerimiento:** (Qué solicitó el usuario en lenguaje coloquial).
- **Objetivo final:** (Qué valor aporta o cómo debe verse la solución terminada).
- **Restricciones:** (Limitaciones técnicas, plazos, tecnologías permitidas).

## 2. Impacto en la Arquitectura

### 📁 Backend (Servicios, Base de Datos, Controladores)
- [ ] ¿Requiere nuevos endpoints? (Especificar rutas, métodos HTTP, y estructura JSON de entrada/salida).
- [ ] ¿Requiere cambios en la base de datos? (Nuevos campos, tablas, relaciones o migraciones).
- [ ] ¿Afecta la seguridad o autenticación? (Roles de usuario, JWT, middlewares).

### 🎨 Frontend (UI, Componentes, Estado)
- [ ] ¿Qué nuevos componentes o pantallas se deben crear?
- [ ] ¿Qué dependencias de estado global (Zustand/Redux slices) se van a modificar o crear?
- [ ] ¿Qué endpoints del backend se van a consumir y cómo (hooks, queries)?

## 3. Plan de Desarrollo Paso a Paso
1. **Paso 1:** [Acción en backend / base de datos]
2. **Paso 2:** [Prueba unitaria / de Swagger para el paso 1]
3. **Paso 3:** [Definición de modelos de typescript en front]
4. **Paso 4:** [Creación del store/slices y hooks de llamadas API]
5. **Paso 5:** [Creación del componente visual / formulario]
6. **Paso 6:** [Prueba local extrema y levantamiento de entorno]

## 4. Casos de Prueba (QA)
- **Caso Exitoso 1:** (Ej. Al enviar datos válidos de login, se recibe el token JWT y se redirige a la dashboard).
- **Caso de Error 1:** (Ej. Al enviar contraseña incorrecta, el backend responde con 401 y el formulario muestra el mensaje "Credenciales inválidas").
- **Caso de Borde 1:** (Ej. Enviar el formulario vacío no realiza llamadas API y muestra validaciones de cliente).
