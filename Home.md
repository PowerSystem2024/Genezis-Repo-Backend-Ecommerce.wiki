# ☁️ Genezis E-commerce: Backend (API RESTful)

¡Bienvenido al repositorio Backend de Genezis E-commerce!

Este proyecto es el **servidor API RESTful** construido con **Express.js** que aloja toda la lógica de negocio, autenticación, acceso a la base de datos (PostgreSQL), gestión de productos, órdenes, y el procesamiento de pagos.

## 🛠️ Tecnologías y Servicios Clave

| Componente | Tecnologías | Rol en el Proyecto |
| :--- | :--- | :--- |
| **Framework** | **Express.js** | Servidor API RESTful. |
| **Base de Datos** | **PostgreSQL** | Almacenamiento de todos los datos transaccionales (Usuarios, Productos, Órdenes). |
| **Autenticación** | **JSON Web Tokens (JWT)** | Manejo de sesiones y protección de rutas (Auth, Admin). |
| **Imágenes** | **Cloudinary** | Servicio para subir y almacenar imágenes de productos. |
| **Pagos** | **Mercado Pago** | Plataforma para el procesamiento de pagos y gestión de Webhooks. |
| **IA** | **Google AI (Gemini)** | Generación automática de especificaciones técnicas de productos. |

## 🔗 Endpoints y Documentación
La documentación completa de todos los servicios (productos, usuarios, órdenes) se genera automáticamente con Swagger.

* **URL de Swagger (Local):** `http://localhost:3000/api/docs`

## ⚙️ Variables de Entorno Clave
La aplicación requiere las siguientes variables en el archivo `.env` para su correcto funcionamiento:

| Tipo | Variable | Uso |
| :--- | :--- | :--- |
| **DB** | `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME` | Credenciales para la conexión a PostgreSQL. |
| **Seguridad** | `JWT_SECRET` | Clave secreta para firmar los tokens de sesión. |
| **Servicios** | `CLOUDINARY_URL` | Credenciales para subir y almacenar imágenes. |
| **Pagos** | `MERCADOPAGO_ACCESS_TOKEN` | Token para crear la preferencia de pago. |
