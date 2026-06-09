# 🛠 Guía de Configuración Técnica

Para que el equipo de desarrollo pueda simular el entorno de trabajo, se ha definido el siguiente proceso de despliegue local.

## 1. Requisitos Previos
*   Docker y Docker Compose instalados.
*   Node.js v20 o superior.
*   PostgreSQL 16 (si no se usa Docker).

## 2. Instalación del Entorno
1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/ChipanaGerman/medusa-epis-dtc
    cd medusa-epis-dtc
    ```
2.  **Configurar Variables de Entorno:**
    Crear un archivo `.env` basado en el `.env.template`:
    ```env
    DATABASE_URL=postgres://postgres:password@localhost:5432/medusa-db
    REDIS_URL=redis://localhost:6379
    STORE_CORS=http://localhost:8000
    ADMIN_CORS=http://localhost:9000
    AUTH_CORS=http://localhost:7001
    ```
3.  **Desplegar con Docker (Recomendado):**
    ```bash
    docker-compose up -d
    ```

## 3. Flujo de Usuario (Admin)
1.  Acceder a `http://localhost:9000/app` (Dashboard).
2.  Credenciales por defecto para pruebas: `admin@medusa-test.com` / `password`.
3.  Desde el dashboard, se pueden gestionar los 5 módulos principales analizados en el Hito 2.