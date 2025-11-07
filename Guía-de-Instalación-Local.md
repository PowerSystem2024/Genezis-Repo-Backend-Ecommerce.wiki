# ⚙️ Guía de Instalación Local (Backend)

Esta guía te permite configurar y ejecutar el servidor API en tu entorno de desarrollo.

### 1. Requisitos Previos

* **Node.js:** Versión 20.x o superior.
* **PostgreSQL:** Un servidor de base de datos PostgreSQL instalado y en ejecución.

### 2. Puesta en Marcha

1.  Clona el repositorio e ingresa al directorio:
    ```bash
    git clone https://github.com/PowerSystem2024/Genezis-Repo-Backend-Ecommerce
    cd Genezis-Repo-Backend-Ecommerce
    ```
2.  Instala todas las dependencias (Express, pg, bcrypt, jsonwebtoken, etc.):
    ```bash
    npm install
    ```

### 3. Configuración de Base de Datos y Esquema

1.  **Crea la Base de Datos:** Conéctate a tu servidor PostgreSQL y crea una base de datos vacía (ej. `genezis_ecommerce`).
2.  **Crea el Esquema (Tablas):** El esquema está definido en `sql/create_tables.sql`. Ejecuta el script para crear las tablas (`Users`, `Products`, `Orders`, etc.).
    ```bash
    # (Comando asumido basado en el plan: ejecuta la migración)
    npm run migrate:up 
    ```

### 4. Variables de Entorno (`.env`)

Crea un archivo llamado **`.env`** en la raíz del proyecto y reemplaza los valores de ejemplo con tus credenciales reales.

**Contenido del archivo `.env` (ejemplo):**
```env
# --- Configuración del Servidor ---
PORT=3000
HOST=http://localhost:3000

# --- Conexión a PostgreSQL (Local) ---
DB_HOST=localhost
DB_PORT=5432
DB_USER=miusuario_pg
DB_PASSWORD=miclave_secreta
DB_NAME=genezis_ecommerce

# --- Claves Secretas y Servicios ---
JWT_SECRET=UNA_CLAVE_SECRETA_DE_MAS_DE_32_CARACTERES
JWT_EXPIRES_IN=1h
CLOUDINARY_URL=cloudinary://<tu_api_key>:<tu_api_secret>@<tu_cloud_name>
MERCADOPAGO_ACCESS_TOKEN=APP_USR-<tu_token_de_acceso>
GEMINI_API_KEY=AIzaSy...
```


### 5. Ejecutar el Servidor

Inicia la API en modo de desarrollo:
```bash
npm run dev
```
El servidor se iniciará en http://localhost:3000/.
