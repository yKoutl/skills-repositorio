# Reglas de Git Commits para la IA

Estas reglas aplican a **todos los commits** que realices en el frontend o en cualquier módulo del proyecto. Debes validar tu mensaje de commit antes de ejecutar el comando `git commit`.

## 📌 Reglas Estrictas

1. **Idioma:** Todos los mensajes deben estar completamente en **español**.
2. **Longitud:** Máximo **40 caracteres**. (Mensajes cortos, directos y entendibles).
3. **Inicio:** Debe comenzar obligatoriamente con un verbo de acción conjugado en tercera persona del futuro sin acentuar (o conjugado según convenga para terminales):
   - `agregara` (para adición de nuevas características o elementos)
   - `modificara` (para cambios en código existente, estilos, refactorizaciones)
   - `eliminara` (para remover archivos, carpetas o lógica obsoleta)
   - `implementara` (para nuevas funcionalidades principales o integraciones)
   - `corregira` (para corrección de bugs o errores)
   - `refactorizara` (para refactorizar código sin cambiar lógica)
   - `limpiara` (para remoción de código muerto o comentarios redundantes)
4. **Formato:** Todo en minúsculas y sin acentos para evitar problemas de codificación de caracteres especiales en la terminal git de Windows.

---

## 💡 Ejemplos de Commits

### ✅ Ejemplos Válidos (Cumplen todas las reglas)
- `agregara boton de login` (24 caracteres)
- `modificara estilos de formulario` (32 caracteres)
- `eliminara slice de usuarios` (27 caracteres)
- `implementara endpoint de registro` (33 caracteres)
- `corregira validacion de email` (29 caracteres)
- `refactorizara hook de busqueda` (30 caracteres)

### ❌ Ejemplos Inválidos (NO CUMPLEN)
- `agregará el botón de Login a la barra de navegación del header` (60 caracteres - excede los 40 caracteres)
- `Add login button` (Idioma inglés - debe ser en español)
- `boton de login agregado` (No empieza con el verbo de acción en el formato correcto)
- `Arreglo de bug de registro` (No empieza con el verbo de acción en el formato correcto y tiene mayúsculas)

## 🤖 Validación Interna de la IA
Antes de hacer `git commit -m "<mensaje>"`, ejecuta mentalmente este chequeo:
- ¿Está en español? (Sí/No)
- ¿Tiene menos de 40 caracteres? (Cuenta los caracteres del string)
- ¿Empieza con un verbo de la lista (`agregara`, `modificara`, etc.)? (Sí/No)
- Si alguna respuesta es **No**, reescribe el mensaje.
