# Skill 08: Levantar Local e Integración

El objetivo de esta habilidad es arrancar de manera simultánea el backend y frontend en el entorno de desarrollo local para verificar que todo el flujo de trabajo (de extremo a extremo) funciona de manera coordinada.

---

## 📋 Instrucciones para la IA

1. **Inicia el Backend:**
   - Ejecuta el comando de inicio en la carpeta del backend (ej: `npm run dev`, `docker-compose up` o comandos específicos del proyecto).
   - Asegúrate de que las variables de entorno locales (`.env`) estén correctamente configuradas.
2. **Inicia el Frontend:**
   - Ejecuta el comando de inicio en la carpeta del frontend (ej: `npm run dev`, `yarn start`).
   - Verifica que el frontend apunte al puerto correcto del backend local (ej: `http://localhost:5000` o proxy configurado).
3. **Prueba Completa del Flujo:**
   - Abre el navegador o usa las herramientas correspondientes.
   - Realiza la acción del requerimiento (ej: completa el formulario de registro y presiona enviar).
   - Verifica en la terminal de backend que los logs de entrada se registren correctamente.
   - Revisa la consola del navegador (F12) para descartar errores de CORS, errores de red (`500`) o advertencias de React.

---

## 🎯 Criterio de Aceptación del Paso

- Tanto el frontend como el backend corren localmente sin bloqueos.
- La comunicación API entre ambos es exitosa.
- Se ha validado el flujo de usuario sin fallos en consola.
