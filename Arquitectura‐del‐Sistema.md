# 🏗 Arquitectura de Medusa v2

Medusa v2 utiliza una **Arquitectura Modular Composible**. A diferencia de los monolitos tradicionales, cada funcionalidad es un módulo independiente.

## 1. Capas del Sistema
*   **Capa de API (Express.js):** Gestiona las peticiones HTTP. Se divide en `/admin` para la gestión y `/store` para los clientes.
*   **Capa de Workflows:** Es la orquestación de la lógica de negocio. Medusa utiliza flujos de trabajo compensables (si un paso falla, se revierte el anterior).
*   **Capa de Módulos (Services):** Aquí reside la lógica pura (Productos, Pedidos, Inventario). Cada módulo tiene su propia responsabilidad.
*   **Capa de Persistencia:** Uso de PostgreSQL con inyección de dependencias por módulo.

## 2. Diagrama Conceptual de Componentes
```text
[ Cliente / Admin ] 
       │
       ▼
[ API Routes (Auth, Validation) ]
       │
       ▼
[ Workflows SDK (Orquestación) ]
       │
       ▼
[ Módulos del Core ] ◄───► [ Módulos de Terceros (Stripe, SendGrid) ]
       │
       ▼
[ Base de Datos (PostgreSQL) ] + [ Bus de Eventos (Redis) ]