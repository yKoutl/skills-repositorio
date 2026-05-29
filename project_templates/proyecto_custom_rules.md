# Reglas Específicas de Proyecto

Este archivo define la configuración tecnológica, comandos e instrucciones particulares para **este proyecto**. La IA debe leer este archivo en combinación con las directrices de `d:\Skills` al iniciar su trabajo.

---

## 🛠️ 1. Stack Tecnológico de este Proyecto

### 🎨 Frontend
- **Framework/Librería:** (ej: React v18 / Next.js v14)
- **Manejo de Estado:** (ej: Redux Toolkit / Zustand)
- **Estilos:** (ej: Vanilla CSS / TailwindCSS / CSS Modules)
- **Librería de Componentes:** (ej: Shadcn UI / MUI / Ninguno)
- **Rutas:** (ej: React Router Dom v6 / Next App Router)

### 📁 Backend
- **Framework/Librería:** (ej: NestJS / Express / FastAPI / Django)
- **Base de Datos:** (ej: PostgreSQL / MongoDB / MySQL)
- **ORM / ODM:** (ej: Prisma ORM / Mongoose / Sequelize)
- **Autenticación:** (ej: JWT / NextAuth.js / Cookies)

---

## 📁 2. Estructura de Directorios Clave

Detalla dónde se ubican los archivos principales del proyecto para que la IA los localice rápidamente:

- **Rutas del Frontend:** `eb-front/src/...`
- **Carpeta de Átomos (UI común):** `eb-front/src/components/atoms/...`
- **Slices de Estado (Front):** `eb-front/src/store/...`
- **Componentes del Frontend:** `eb-front/src/components/...`
- **Controladores y Módulos (Back):** `eb-back/src/modules/...`
- **Modelos / Entidades (Back):** `eb-back/src/models/...`


---

## 🚀 3. Comandos de Ejecución Local

Especifica los comandos para levantar el entorno:

- **Backend:** `cd eb-back && npm run dev`
- **Frontend:** `cd eb-front && npm run dev`
- **Base de Datos:** `docker-compose up`

---

## ⚠️ 4. Reglas Locales y Excepciones

Coloca aquí cualquier regla que aplique **únicamente a este repositorio** (ej. "En este proyecto no usamos interfaces para los modelos de datos, usamos clases directas" o "No se permite usar Axios en el frontend, se debe usar fetch nativo", etc.).
- [Regla 1]
- [Regla 2]
