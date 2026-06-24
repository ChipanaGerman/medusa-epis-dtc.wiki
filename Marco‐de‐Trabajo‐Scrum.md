# Proceso de Implementación de Scrum en el Proyecto MedusaJS E-commerce
 
## 1. Introducción
 
Para la gestión del proyecto MedusaJS E-commerce se adoptó el marco de trabajo Scrum, con el objetivo de organizar el desarrollo de manera iterativa e incremental, facilitando la planificación, seguimiento y entrega continua de funcionalidades.
 
La implementación se realizó de forma simulada utilizando herramientas de GitHub, específicamente **GitHub Issues**, **GitHub Projects** y **GitHub Actions**, permitiendo representar los eventos, roles y artefactos definidos por Scrum.
 
## 2. Conformación del Equipo Scrum
 
**Product Owner**
El rol de Product Owner fue asumido por una entidad externa al equipo de desarrollo. Su responsabilidad consistió en definir las necesidades del negocio, priorizar el Product Backlog y validar el valor de los incrementos entregados al finalizar cada Sprint.
 
**Scrum Master**
El rol de Scrum Master fue asumido por una entidad externa al equipo de desarrollo. Su función fue garantizar el cumplimiento de las prácticas Scrum, facilitar los eventos y promover la mejora continua del proceso.
 
**Equipo de Desarrollo**
El equipo de desarrollo estuvo conformado por cinco integrantes:
- Chipana Jeronimo German Arturo
- Sullca Mamani Mauro Snayder
- Mejia Rondan Giovanni
- Palma Apaza Santiago
- Baca Calsin Leonardo
<br>
El equipo fue responsable de transformar las Historias de Usuario priorizadas en incrementos funcionales del sistema durante cada Sprint.
 
## 3. Construcción del Product Backlog
 
La implementación inició con la elaboración del Product Backlog del producto, compuesto por **quince Historias de Usuario (HU)** asociadas a los principales módulos del ecosistema MedusaJS.
 
Cada historia fue documentada con:
- Descripción funcional (formato "Como [rol], quiero [acción], para [beneficio]").
- Criterios de aceptación.
- Notas de implementación.
- Tareas técnicas.
- Prioridad (Alta / Media / Baja).
- Estimación mediante Story Points.
### Detalle del Product Backlog
 
| HU | Título | Módulo | Prioridad | Story Points |
|---|---|---|---|---|
| HU-01 | Autenticación de Cliente | Auth Module | Alta | 5 |
| HU-02 | Creación de Nuevo Producto | Product Module | Alta | 8 |
| HU-03 | Gestión de Carrito | Cart Module | Alta | 5 |
| HU-04 | Registro y Perfil de Cliente | Customer Module | Media | 5 |
| HU-05 | Listado y Detalle de Órdenes | Order Module | Alta | 5 |
| HU-06 | Procesamiento de Pago | Payment Module | Alta | 8 |
| HU-07 | Control de Existencias | Inventory Module | Alta | 8 |
| HU-08 | Cupones y Descuentos | Promotion Module | Media | 5 |
| HU-09 | Gestión de Envíos | Fulfillment Module | Alta | 5 |
| HU-10 | Listas de Precios B2B | Pricing Module | Media | 8 |
| HU-11 | Configuración de Impuestos | Tax Module | Alta | 5 |
| HU-12 | Configuración de Regiones y Monedas | Region Module | Media | 5 |
| HU-13 | Canales de Venta | Sales Channel Module | Baja | 8 |
| HU-14 | Gestión de Empleados | User Module | Alta | 5 |
| HU-15 | Integración por API | API Key Module | Media | 3 |
 
**Total del backlog**: 88 Story Points.
 
La estimación total del backlog permitió identificar dependencias técnicas (por ejemplo, Carrito e Impuestos dependiendo de Regiones) y planificar la secuencia adecuada de implementación a lo largo de los cinco Sprints.
 
A continuación, una breve nota funcional de cada historia, como contexto adicional al Sprint Backlog:
 
- **HU-01 (Auth)**: Como cliente de la tienda, quiero poder iniciar sesión en la plataforma utilizando mi correo y contraseña, para acceder a mi historial de compras y gestionar mis datos de forma segura.
- **HU-02 (Product)**: Como administrador del catálogo, quiero crear un nuevo producto con sus respectivas variantes (talla, color), para que esté disponible para la venta en la tienda en línea.
- **HU-03 (Cart)**: Como cliente, quiero poder agregar, editar la cantidad y eliminar productos de mi carrito, para revisar y ajustar mi pedido antes de proceder al pago.
- **HU-04 (Customer)**: Como cliente recurrente, quiero poder guardar múltiples direcciones de envío en mi perfil, para no tener que escribirlas nuevamente en cada nueva compra.
- **HU-05 (Order)**: Como administrador, quiero visualizar el listado de todas las órdenes recibidas y ver su detalle, para gestionar la preparación de los paquetes y atender consultas de soporte.
- **HU-06 (Payment)**: Como cliente, quiero ingresar los datos de mi tarjeta de forma segura en el checkout, para completar la compra de mis productos.
- **HU-07 (Inventory)**: Como gestor de inventario, quiero poder actualizar el nivel de stock físico de cada variante de producto, para evitar vender artículos que ya no tengo disponibles en almacén.
- **HU-08 (Promotion)**: Como administrador de marketing, quiero crear cupones de descuento (porcentaje o monto fijo), para lanzarlos en campañas promocionales e incentivar ventas.
- **HU-09 (Fulfillment)**: Como encargado de logística, quiero marcar una orden como “Enviada” y agregar un número de rastreo (tracking), para notificar al cliente que su paquete está en camino.
- **HU-10 (Pricing)**: Como administrador comercial, quiero crear una lista de precios preferencial y asignarla a un grupo de clientes VIP, para ofrecerles descuentos permanentes en todo el catálogo.
- **HU-11 (Tax)**: Como administrador del sistema, quiero configurar tasas de impuestos automáticas basadas en la región de envío, para garantizar el cumplimiento de las normativas fiscales y cobrar el monto correcto.
- **HU-12 (Region)**: Como gerente de expansión, quiero configurar nuevas regiones de envío con sus respectivas monedas admitidas, para ofrecer mis productos a clientes internacionales de forma localizada.
- **HU-13 (Sales Channel)**: Como administrador, quiero crear distintos canales de venta (ej. Web B2C, Web B2B, App Móvil), para poder segmentar qué productos se venden en cada plataforma y analizar los ingresos por separado.
- **HU-14 (User)**: Como administrador principal, quiero crear cuentas para nuevos empleados y asignarles roles específicos (ej. Soporte, Logística), para restringir su acceso y proteger la información sensible del negocio.
- **HU-15 (API Key)**: Como desarrollador backend, quiero poder generar y revocar claves de API (API Keys) desde el panel, para conectar la tienda MedusaJS de manera segura con el ERP (sistema contable) de la empresa.
## 4. Planificación de Sprints
 
Una vez priorizado el Product Backlog, se realizó el **Sprint Planning** para distribuir las quince historias de usuario en cinco iteraciones quincenales (10 días hábiles cada una), agrupándolas por dependencia técnica y valor de negocio incremental.
 
### Sprint 0 — Fundación del Catálogo y Administración
**Periodo**: 30 Abr – 13 May
**Objetivo**: Dejar operativo el catálogo de productos y la administración de usuarios internos.
 
**Descripción**: Este sprint de preparación establece la infraestructura funcional mínima sobre la cual se construirán los demás flujos del e-commerce. Comprende la creación de productos con variantes (talla, color, imágenes) en el panel administrativo, así como el sistema de invitación de empleados con control de acceso basado en roles (RBAC), de modo que desde el inicio del proyecto exista tanto contenido vendible como una gestión segura de quién puede administrarlo.
 
**Historias incluidas**: HU-02 (Creación de Nuevo Producto), HU-14 (Gestión de Empleados)
**Story Points**: 13
**Resultado esperado**: Contar con un catálogo administrable y un sistema básico de control de acceso mediante roles.
 
### Sprint 1 — Acceso y Disponibilidad del Producto
**Periodo**: 14 May – 27 May
**Objetivo**: Habilitar el login de clientes y la disponibilidad real de stock por región.
 
**Descripción**: Con el catálogo ya operativo, este sprint incorpora la capa de seguridad y disponibilidad necesaria para que un cliente pueda autenticarse y ver información de stock confiable. Se implementa la autenticación de clientes mediante JWT, el control de existencias (con prevención de sobreventa y alertas de stock bajo) y la configuración de regiones y monedas, requisito previo para que el carrito y los impuestos —desarrollados en el siguiente sprint— puedan operar correctamente según la ubicación del cliente.
 
**Historias incluidas**: HU-01 (Autenticación de Cliente), HU-07 (Control de Existencias), HU-12 (Configuración de Regiones y Monedas)
**Story Points**: 18
**Resultado esperado**: Permitir acceso seguro al sistema y administración adecuada del stock disponible para cada región.
 
### Sprint 2 — Experiencia de Compra y Checkout
**Periodo**: 28 May – 10 Jun
**Objetivo**: Construir el flujo previo al pago: carrito, perfil de cliente e impuestos.
 
**Descripción**: Este sprint conecta el catálogo y las regiones (entregados en sprints anteriores) con la experiencia de compra del cliente. Se desarrolla la gestión de carrito con recálculo dinámico de totales, la administración de direcciones de envío en el perfil del cliente y el cálculo automático de impuestos según la región del checkout. Al finalizar, el cliente puede armar su pedido completo y ver el monto final a pagar, quedando todo listo para integrar el procesamiento de pago en el siguiente sprint.
 
**Historias incluidas**: HU-03 (Gestión de Carrito), HU-04 (Registro y Perfil de Cliente), HU-11 (Configuración de Impuestos)
**Story Points**: 15
**Resultado esperado**: Disponer de un proceso de compra funcional hasta la etapa previa al pago.
 
### Sprint 3 — Procesamiento de Órdenes y Post-Venta
**Periodo**: 11 Jun – 24 Jun
**Objetivo**: Completar el ciclo de venta: pago, órdenes y envíos.
 
**Descripción**: Este sprint cierra el flujo principal del e-commerce. Se integra un proveedor de pagos externo cumpliendo PCI-DSS, se construye el panel de listado y detalle de órdenes para el equipo administrativo, y se implementa la gestión de envíos con notificación automática de tracking al cliente. Al finalizar el sprint, un cliente puede completar una compra de principio a fin: pagar, ver su orden y recibir el aviso de que su pedido fue despachado.
 
**Historias incluidas**: HU-05 (Listado y Detalle de Órdenes), HU-06 (Procesamiento de Pago), HU-09 (Gestión de Envíos)
**Story Points**: 18
**Resultado esperado**: Permitir la ejecución completa de una compra desde el pago hasta la notificación de envío.
 
### Sprint 4 — Crecimiento, B2B e Integraciones
**Periodo**: 25 Jun – 08 Jul
**Objetivo**: Incorporar funcionalidades de crecimiento comercial e integraciones externas.
 
**Descripción**: Con el flujo de compra ya completo, este último sprint añade capacidades orientadas a la expansión del negocio: cupones y descuentos para campañas de marketing, listas de precios preferenciales para clientes B2B/VIP, segmentación por canales de venta (Web, App, B2B) y generación/revocación de API Keys para conectar la plataforma con sistemas externos como un ERP. Estas historias dependen de módulos entregados previamente (Customer, Sales Channel), por lo que se ubican intencionalmente al final del roadmap.
 
**Historias incluidas**: HU-08 (Cupones y Descuentos), HU-10 (Listas de Precios B2B), HU-13 (Canales de Venta), HU-15 (Integración por API)
**Story Points**: 24
**Resultado esperado**: Preparar la plataforma para escenarios empresariales, omnicanalidad e integraciones externas.
 
### Resumen de Sprints
 
| Sprint | Periodo | HU incluidas | Story Points |
|---|---|---|---|
| Sprint 0 | 30 Abr – 13 May | HU-02, HU-14 | 13 |
| Sprint 1 | 14 May – 27 May | HU-01, HU-07, HU-12 | 18 |
| Sprint 2 | 28 May – 10 Jun | HU-03, HU-04, HU-11 | 15 |
| Sprint 3 | 11 Jun – 24 Jun | HU-05, HU-06, HU-09 | 18 |
| Sprint 4 | 25 Jun – 08 Jul | HU-08, HU-10, HU-13, HU-15 | 24 |
 
## 5. Gestión del Sprint Backlog
 
Durante cada Sprint, las Historias de Usuario seleccionadas fueron descompuestas en tareas técnicas específicas dentro de **GitHub Projects**.
 
Cada tarea incluyó:
- Tamaño relativo (XS, S, M, L, XL).
- Estimación en horas.
- Prioridad (P0, P1, P2).
- Fecha de inicio.
- Fecha objetivo.
- Descripción técnica.
<br>
Esta descomposición permitió realizar un seguimiento detallado del trabajo y facilitar la asignación de responsabilidades dentro del equipo, manteniendo cada tarea visible en el tablero del Sprint correspondiente. El detalle completo de tareas por Sprint (tabla con ID, tarea, HU asociada, size, estimate, prioridad, fechas y descripción) se encuentra en a continuación:

---

## Sprint 0 — "Fundación del Catálogo y Administración"
**Periodo**: 30 Abr – 13 May
**Objetivo del Sprint**: Establecer las bases del sistema dejando operativo el módulo de catálogo de productos y el sistema de gestión de usuarios administrativos (empleados), de manera que los siguientes sprints puedan construir el flujo de compra sobre un catálogo poblado y con roles de acceso definidos.
**Historias incluidas**: HU-02 (Creación de Nuevo Producto), HU-14 (Gestión de Empleados)

### Tareas

| ID | Tarea | HU | Size | Estimate (h) | Priority | Start | Target | Descripción |
|---|---|---|---|---|---|---|---|---|
| T0-01 | Diseñar formulario de registro de producto | HU-02 | M | 8 | P0 | 30 Abr | 02 May | Construir el formulario en el panel admin con campos de nombre, descripción, imágenes, precio base y SKU, incluyendo validaciones de campos obligatorios (título y precio). |
| T0-02 | Integrar endpoint de creación de productos | HU-02 | L | 12 | P0 | 02 May | 05 May | Conectar el formulario al endpoint del Product Module de MedusaJS para persistir el producto creado y manejar respuestas de éxito/error. |
| T0-03 | Implementar servicio de carga de imágenes | HU-02 | M | 8 | P1 | 05 May | 07 May | Integrar almacenamiento en la nube (S3/Cloudinary) para subir y asociar imágenes al producto creado. |
| T0-04 | Configurar creación en cascada de variantes | HU-02 | L | 10 | P0 | 07 May | 09 May | Implementar la lógica para crear múltiples variantes (talla, color) asociadas a un mismo producto en una sola operación. |
| T0-05 | Desarrollar gestión de invitaciones de empleados | HU-14 | M | 8 | P0 | 30 Abr | 02 May | Implementar en backend el flujo de invitación por correo electrónico con link cifrado y caducidad de 24 horas. |
| T0-06 | Implementar control de acceso basado en roles (RBAC) | HU-14 | L | 12 | P0 | 05 May | 08 May | Configurar el User Module para asignar niveles de permisos por rol (Soporte, Logística, etc.) que restrinjan el acceso a módulos del admin. |
| T0-07 | Crear guardias de rutas (Route Guards) en frontend | HU-14 | S | 6 | P1 | 08 May | 09 May | Implementar guardias en el panel de administración que oculten/bloqueen secciones del menú según el rol del usuario autenticado. |
| T0-08 | Pruebas de integración y QA del Sprint 0 | HU-02, HU-14 | M | 8 | P1 | 09 May | 13 May | Validar de extremo a extremo la creación de productos con variantes y la invitación/permisos de empleados; documentar bugs encontrados. |

---

## Sprint 1 — "Acceso y Disponibilidad del Producto"
**Periodo**: 14 May – 27 May
**Objetivo del Sprint**: Habilitar el inicio de sesión de clientes, el control de inventario en tiempo real y la configuración multi-región, sentando las bases para que la tienda pueda operar de forma segura y mostrar disponibilidad real de stock en distintos mercados.
**Historias incluidas**: HU-01 (Autenticación de Cliente), HU-07 (Control de Existencias), HU-12 (Configuración de Regiones y Monedas)

### Tareas

| ID | Tarea | HU | Size | Estimate (h) | Priority | Start | Target | Descripción |
|---|---|---|---|---|---|---|---|---|
| T1-01 | Diseñar formulario de inicio de sesión | HU-01 | S | 5 | P0 | 14 May | 15 May | Construir interfaz de login limpia y responsiva con campos de correo y contraseña, validación de formato de email y ocultamiento de contraseña. |
| T1-02 | Implementar conexión con Auth Module | HU-01 | M | 8 | P0 | 15 May | 17 May | Conectar el formulario de login al Auth Module de MedusaJS, manejando mensajes de error genéricos ante credenciales incorrectas. |
| T1-03 | Configurar manejo seguro de token de sesión (JWT) | HU-01 | M | 8 | P0 | 17 May | 19 May | Implementar almacenamiento seguro del JWT y limitar intentos fallidos para prevenir ataques de fuerza bruta. |
| T1-04 | Desarrollar lógica de redirección post-login | HU-01 | XS | 3 | P2 | 19 May | 19 May | Redirigir al usuario a la página principal o panel de cuenta tras autenticación exitosa. |
| T1-05 | Integrar interfaz administrativa de stock | HU-07 | M | 8 | P0 | 14 May | 16 May | Construir la vista admin que permita sumar/restar unidades de inventario por variante de producto. |
| T1-06 | Enlazar reserva de inventario al carrito/orden | HU-07 | L | 12 | P0 | 19 May | 22 May | Implementar la lógica de reserva de stock al añadir productos al carrito, previniendo condiciones de carrera (race conditions) en compras simultáneas. |
| T1-07 | Configurar alertas de stock bajo y "Agotado" | HU-07 | S | 6 | P1 | 22 May | 23 May | Mostrar automáticamente "Agotado" cuando el stock llegue a 0 y generar alerta visual cuando sea menor a 5 unidades. |
| T1-08 | Crear formulario de administración de regiones | HU-12 | M | 8 | P1 | 20 May | 22 May | Construir el panel para crear regiones (ej. Norteamérica, Europa) con países, moneda base y métodos de pago habilitados. |
| T1-09 | Configurar Region Module (proveedores de pago/envío) | HU-12 | M | 8 | P1 | 22 May | 25 May | Vincular cada región a sus proveedores de pago y de envío correspondientes, validando que un país no pertenezca a dos regiones. |
| T1-10 | Desarrollar selector de país/moneda en tienda pública | HU-12 | S | 6 | P2 | 25 May | 26 May | Implementar el selector de región/país en el storefront que actualice precios y carrito a la moneda local. |
| T1-11 | Pruebas de integración y QA del Sprint 1 | HU-01, HU-07, HU-12 | M | 8 | P1 | 26 May | 27 May | Validar login seguro, control de stock con prevención de sobreventa y cambio correcto de región/moneda. |

---

## Sprint 2 — "Experiencia de Compra y Checkout"
**Periodo**: 28 May – 10 Jun
**Objetivo del Sprint**: Construir una experiencia de carrito fluida, permitir a los clientes gestionar su perfil y direcciones, y automatizar el cálculo de impuestos, dejando el flujo de pre-checkout completamente funcional.
**Historias incluidas**: HU-03 (Gestión de Carrito), HU-04 (Registro y Perfil de Cliente), HU-11 (Configuración de Impuestos)

### Tareas

| ID | Tarea | HU | Size | Estimate (h) | Priority | Start | Target | Descripción |
|---|---|---|---|---|---|---|---|---|
| T2-01 | Crear componente de mini-cart flotante | HU-03 | M | 8 | P0 | 28 May | 30 May | Diseñar el componente visual del carrito flotante con retroalimentación inmediata (toast/modal) al agregar productos. |
| T2-02 | Consumir endpoints del Cart Module | HU-03 | M | 8 | P0 | 30 May | 02 Jun | Implementar creación/actualización del carrito sincronizado con backend para no perder el contenido si el cliente cierra la pestaña. |
| T2-03 | Implementar cálculo dinámico de subtotales | HU-03 | S | 6 | P1 | 02 Jun | 03 Jun | Recalcular el precio total del carrito dinámicamente al modificar cantidades o eliminar productos, sin recargar la página. |
| T2-04 | Diseñar sección "Mis Direcciones" en perfil | HU-04 | S | 6 | P1 | 28 May | 29 May | Construir la sección del panel de cliente para listar, agregar y administrar direcciones de envío. |
| T2-05 | Implementar endpoints de direcciones (Customer Module) | HU-04 | M | 8 | P1 | 03 Jun | 05 Jun | Conectar la sección de direcciones a los endpoints de creación/edición/eliminación del Customer Module, asociadas al ID del cliente. |
| T2-06 | Conectar selección de dirección al checkout | HU-04 | S | 6 | P2 | 05 Jun | 06 Jun | Permitir seleccionar una dirección guardada durante el checkout, validando coincidencia con las regiones habilitadas. |
| T2-07 | Habilitar vista de configuración de impuestos | HU-11 | M | 8 | P0 | 28 May | 30 May | Construir el panel para crear tasas de impuesto (ej. IGV 18%) y asignarlas a regiones geográficas específicas. |
| T2-08 | Integrar Tax Module en el cálculo del carrito | HU-11 | L | 10 | P0 | 06 Jun | 09 Jun | Calcular dinámicamente el monto de impuesto según la dirección ingresada en el checkout, manteniendo precisión decimal estricta. |
| T2-09 | Desglosar impuesto en boleta/factura | HU-11 | S | 5 | P1 | 09 Jun | 10 Jun | Modificar el resumen de compra y la factura para mostrar el impuesto como línea separada antes del pago. |
| T2-10 | Pruebas de integración y QA del Sprint 2 | HU-03, HU-04, HU-11 | M | 8 | P1 | 10 Jun | 10 Jun | Validar el flujo completo carrito → direcciones → cálculo de impuestos antes de pasar a la fase de pago. |

---

## Sprint 3 — "Procesamiento de Órdenes y Post-Venta"
**Periodo**: 11 Jun – 24 Jun
**Objetivo del Sprint**: Completar el ciclo de venta permitiendo el procesamiento seguro de pagos, la visualización y gestión de órdenes, y el registro de envíos con notificación al cliente, cerrando el flujo principal de e-commerce.
**Historias incluidas**: HU-05 (Listado y Detalle de Órdenes), HU-06 (Procesamiento de Pago), HU-09 (Gestión de Envíos)

### Tareas

| ID | Tarea | HU | Size | Estimate (h) | Priority | Start | Target | Descripción |
|---|---|---|---|---|---|---|---|---|
| T3-01 | Integrar proveedor de pagos en frontend | HU-06 | L | 10 | P0 | 11 Jun | 13 Jun | Implementar componentes seguros del proveedor de pago (Stripe/PayPal) en el checkout, cumpliendo PCI-DSS sin almacenar datos de tarjeta. |
| T3-02 | Configurar Payment Module (Payment Intents) | HU-06 | L | 12 | P0 | 13 Jun | 16 Jun | Configurar en backend la generación de intenciones de pago y el manejo de rechazos con mensajes claros al cliente. |
| T3-03 | Configurar webhooks de confirmación de pago | HU-06 | M | 8 | P0 | 16 Jun | 18 Jun | Implementar webhooks asíncronos que actualicen el estado de la orden a "Pagado" y redirijan a pantalla de éxito. |
| T3-04 | Diseñar e implementar tabla de órdenes con paginación | HU-05 | M | 8 | P0 | 11 Jun | 13 Jun | Construir la tabla del panel admin con ID, fecha, cliente, estado y total, incluyendo filtros por estado y paginación. |
| T3-05 | Conectar frontend con Order Module (listado) | HU-05 | S | 6 | P1 | 18 Jun | 19 Jun | Integrar el listado de órdenes con el Order Module de MedusaJS, incluyendo etiquetas de color por estado. |
| T3-06 | Crear vista de detalle de orden | HU-05 | S | 6 | P1 | 19 Jun | 20 Jun | Implementar la vista de detalle desplegando productos comprados, dirección de envío y método de pago de una orden seleccionada. |
| T3-07 | Crear interfaz admin para gestión de envíos | HU-09 | M | 8 | P1 | 20 Jun | 21 Jun | Añadir el botón "Crear Envío" en el detalle de orden, con campos de transportista y número de rastreo, validando que no estén vacíos. |
| T3-08 | Integrar Fulfillment Module | HU-09 | M | 8 | P0 | 21 Jun | 23 Jun | Registrar la salida de productos y actualizar el fulfillment status a "Enviado", soportando envíos parciales. |
| T3-09 | Configurar Event Bus para correo de tracking | HU-09 | S | 6 | P1 | 23 Jun | 24 Jun | Disparar un correo electrónico transaccional automático al cliente con la información de rastreo al confirmar el envío. |
| T3-10 | Pruebas de integración y QA del Sprint 3 | HU-05, HU-06, HU-09 | L | 10 | P0 | 24 Jun | 24 Jun | Validar el flujo completo de pago → cambio de estado de orden → envío y notificación, incluyendo casos de pago rechazado. |

---

## Sprint 4 — "Crecimiento, B2B e Integraciones"
**Periodo**: 25 Jun – 08 Jul
**Objetivo del Sprint**: Habilitar funcionalidades de crecimiento comercial (promociones, precios B2B, canales de venta) e integraciones externas vía API, dejando la plataforma lista para campañas de marketing, expansión omnicanal y conexión con sistemas de terceros.
**Historias incluidas**: HU-08 (Cupones y Descuentos), HU-10 (Listas de Precios B2B), HU-13 (Canales de Venta), HU-15 (Integración por API)

### Tareas

| ID | Tarea | HU | Size | Estimate (h) | Priority | Start | Target | Descripción |
|---|---|---|---|---|---|---|---|---|
| T4-01 | Desarrollar vista de creación de promociones | HU-08 | M | 8 | P1 | 25 Jun | 27 Jun | Construir el formulario admin para definir código único, tipo de descuento (% o fijo) y condiciones de aplicación. |
| T4-02 | Implementar endpoints del Promotion Module | HU-08 | M | 8 | P1 | 27 Jun | 29 Jun | Persistir las reglas de promoción (condiciones, fecha de caducidad) mediante el Promotion Module. |
| T4-03 | Integrar caja de cupón en checkout | HU-08 | S | 6 | P2 | 29 Jun | 30 Jun | Modificar el checkout para incluir el campo "Ingresar cupón" con validación de vigencia y condiciones, sin acumulación no autorizada. |
| T4-04 | Integrar interfaz de creación de Price Lists | HU-10 | M | 8 | P1 | 25 Jun | 27 Jun | Construir el panel para crear listas de precios con price overrides para productos específicos. |
| T4-05 | Configurar Pricing Module por grupo de clientes | HU-10 | L | 12 | P1 | 30 Jun | 02 Jul | Resolver precios dinámicamente según el Customer Group del usuario autenticado (precios VIP/B2B). |
| T4-06 | Reflejar precio dinámico en catálogo frontend | HU-10 | M | 8 | P2 | 02 Jul | 03 Jul | Modificar el storefront para mostrar el precio correcto según el contexto del cliente, evitando cachear precios VIP para anónimos. |
| T4-07 | Habilitar panel de Sales Channels | HU-13 | S | 6 | P2 | 25 Jun | 26 Jun | Construir la administración para nombrar y crear múltiples canales de venta (Web B2C, Web B2B, App Móvil). |
| T4-08 | Implementar relación Productos-Canales de Venta | HU-13 | M | 8 | P2 | 03 Jul | 04 Jul | Configurar en el módulo la relación de base de datos para publicar productos solo en canales específicos. |
| T4-09 | Configurar reportes por canal de origen | HU-13 | S | 6 | P2 | 04 Jul | 06 Jul | Etiquetar automáticamente las órdenes con su canal de origen y construir reportes básicos de filtrado. |
| T4-10 | Crear vista administrativa de API Keys | HU-15 | S | 6 | P1 | 25 Jun | 26 Jun | Construir la vista para generar Secret API Keys visibles una sola vez, con nombre/etiqueta y fecha de creación. |
| T4-11 | Integrar API Key Module con middleware de auth | HU-15 | M | 8 | P1 | 06 Jul | 07 Jul | Conectar el módulo al middleware de autenticación del backend, cifrando las llaves en base de datos. |
| T4-12 | Establecer lógica de validación/revocación de llaves | HU-15 | S | 6 | P0 | 07 Jul | 08 Jul | Implementar el botón de revocación y asegurar que solicitudes con llaves revocadas devuelvan `401 Unauthorized`. |
| T4-13 | Pruebas de integración y QA del Sprint 4 | HU-08, HU-10, HU-13, HU-15 | M | 8 | P1 | 08 Jul | 08 Jul | Validar cupones, precios B2B por grupo, segmentación por canal y ciclo de vida completo de las API Keys. |

---
 
## 6. Implementación de los Artefactos Scrum
 
**Product Backlog**
Representó el conjunto completo de requisitos del producto, organizado mediante las quince Historias de Usuario priorizadas.
 
**Sprint Backlog**
Cada Sprint Backlog estuvo conformado por las historias seleccionadas para la iteración y sus respectivas tareas técnicas, gestionadas como ítems dentro de GitHub Projects.
 
**Incremento**
Al finalizar cada Sprint se generó un incremento potencialmente entregable compuesto por funcionalidades operativas de MedusaJS que agregaban valor al producto.
 
## 7. Implementación de los Eventos Scrum y Calendario Detallado

Para estructurar la gestión del tiempo, el equipo ejecutó los cuatro eventos de Scrum de manera rigurosa al inicio, durante y al final de cada ciclo quincenal. A continuación se detallan las fechas, objetivos y dinámica de los eventos para cada Sprint:

### Sprint 0 — Fundación del Catálogo y Administración (30 Abr – 13 May 2026)
*   **Sprint Planning (30 de abril de 2026):**
    *   *Objetivo:* Definir el Sprint Goal, seleccionar y comprometer las primeras historias de usuario de configuración inicial (HU-02: Creación de Nuevo Producto y HU-14: Gestión de Empleados) que suman 13 Story Points, y desglosarlas en tareas técnicas específicas de frontend y backend.
*   **Daily Scrums (Lunes a Viernes a las 09:00 AM, del 30 de abril al 13 de mayo de 2026):**
    *   *Objetivo:* Sincronización del equipo de desarrollo para coordinar la maquetación de formularios de productos en React, la lógica de control de acceso basada en roles (RBAC) y la resolución de dependencias de enrutamiento en el Admin Dashboard.
*   **Sprint Review (13 de mayo de 2026):**
    *   *Objetivo:* Inspeccionar el incremento del Sprint 0. Se realizó la demostración en vivo de la creación exitosa de productos con variantes y la asignación segura de roles en el panel de control.
*   **Sprint Retrospective (13 de mayo de 2026):**
    *   *Objetivo:* Reflexionar sobre el proceso. Se identificó la necesidad de definir mejor las firmas de tipos de TypeScript compartidas para evitar retrabajo al enlazar el backend con el dashboard admin.

### Sprint 1 — Acceso y Disponibilidad del Producto (14 May – 27 May 2026)
*   **Sprint Planning (14 de mayo de 2026):**
    *   *Objetivo:* Planificar el trabajo del Sprint 1 enfocado en seguridad y consistencia de stock (HU-01: Autenticación de Cliente, HU-07: Control de Existencias, y HU-12: Configuración de Regiones y Monedas), sumando 18 Story Points.
*   **Daily Scrums (Lunes a Viernes a las 09:00 AM, del 14 de mayo al 27 de mayo de 2026):**
    *   *Objetivo:* Revisar diariamente el progreso en la lógica de seguridad del token JWT en el cliente, la lógica de reserva de stock para evitar condiciones de carrera (Race Conditions) y el selector de regiones multi-moneda en el storefront.
*   **Sprint Review (27 de mayo de 2026):**
    *   *Objetivo:* Demostración del flujo completo de inicio de sesión de clientes, reserva activa de existencias al interactuar con el carrito de compras, y actualización de precios según la moneda local seleccionada.
*   **Sprint Retrospective (27 de mayo de 2026):**
    *   *Objetivo:* Identificar mejoras operativas. Se acordó robustecer los entornos de pruebas locales con Docker para asegurar que los servicios de Redis y Postgres funcionen exactamente igual al entorno de Actions CI.

### Sprint 2 — Experiencia de Compra y Checkout (28 May – 10 Jun 2026)
*   **Sprint Planning (28 de mayo de 2026):**
    *   *Objetivo:* Establecer el plan del Sprint 2 para conectar la tienda con el pre-checkout (HU-03: Gestión de Carrito, HU-04: Registro y Perfil de Cliente, y HU-11: Configuración de Impuestos) que representan 15 Story Points.
*   **Daily Scrums (Lunes a Viernes a las 09:00 AM, del 28 de mayo al 10 de junio de 2026):**
    *   *Objetivo:* Seguimiento de la sincronización del estado del mini-cart flotante con la API, el manejo de múltiples direcciones de envío guardadas en el perfil y la precisión decimal en el cálculo dinámico de impuestos por región.
*   **Sprint Review (10 de junio de 2026):**
    *   *Objetivo:* Presentar el incremento funcional que permite a un cliente registrarse, llenar su carrito, seleccionar una dirección de su libreta y calcular los impuestos exactos (ej. IGV 18%) antes de pagar.
*   **Sprint Retrospective (10 de junio de 2026):**
    *   *Objetivo:* Evaluar el desempeño. Se observó que el cálculo dinámico del Tax Module (HU-11) tomó más tiempo del estimado; para el siguiente sprint se acordó desglosar tareas complejas en partes más pequeñas.

### Sprint 3 — Procesamiento de Órdenes y Post-Venta (11 Jun – 24 Jun 2026)
*   **Sprint Planning (11 de junio de 2026):**
    *   *Objetivo:* Diseñar el plan para la integración financiera y el ciclo de despacho (HU-05: Listado de Órdenes, HU-06: Procesamiento de Pago y HU-09: Gestión de Envíos), acumulando 18 Story Points.
*   **Daily Scrums (Lunes a Viernes a las 09:00 AM, del 11 de junio al 24 de junio de 2026):**
    *   *Objetivo:* Monitorear la integración de los webhooks de pago de Stripe/PayPal, la consistencia de los datos en la tabla administrativa de órdenes y la comunicación asíncrona mediante el Event Bus para correos transaccionales de envío.
*   **Sprint Review (24 de junio de 2026):**
    *   *Objetivo:* Validar el ciclo completo de venta en un entorno simulado: compra exitosa, generación automática de la orden con estado "Pagado", registro de tracking de envío en el admin y recepción del correo por el usuario.
*   **Sprint Retrospective (24 de junio de 2026):**
    *   *Objetivo:* Evaluar el progreso. Se identificaron dificultades técnicas con la configuración de webhooks locales, decidiéndose documentar un archivo de guía rápida para el túnel de webhooks local en futuros despliegues.

### Sprint 4 — Crecimiento, B2B e Integraciones (25 Jun – 08 Jul 2026)
*   **Sprint Planning (25 de junio de 2026):**
    *   *Objetivo:* Planificar el último Sprint enfocado en escalabilidad comercial e integraciones externas (HU-08: Cupones y Descuentos, HU-10: Listas de Precios B2B, HU-13: Canales de Venta y HU-15: Integración por API) con 24 Story Points.
*   **Daily Scrums (Lunes a Viernes a las 09:00 AM, del 25 de junio al 8 de julio de 2026):**
    *   *Objetivo:* Coordinar la aplicación de cupones porcentuales o fijos, el middleware de autorización para API Keys, y la asignación dinámica de precios preferenciales según el grupo del cliente.
*   **Sprint Review (8 de julio de 2026):**
    *   *Objetivo:* Presentar el incremento final del proyecto e integrar todo el ecosistema (omnicanalidad, promociones aplicadas, B2B pricing y consumo de la API de Medusa autenticado por API Keys).
*   **Sprint Retrospective (8 de julio de 2026):**
    *   *Objetivo:* Evaluación global del proyecto. Consolidación del Burndown Chart del Hito Final, análisis de la velocidad media del equipo y lecciones aprendidas sobre automatizaciones CI/CD y Scrum. 
 
**Sprint Retrospective**
Después de cada Sprint se documentaron observaciones relacionadas con:
- Precisión de las estimaciones.
- Dependencias no previstas.
- Problemas de coordinación.
- Oportunidades de mejora para futuros Sprints.
## 8. Uso de GitHub para la Simulación de Scrum
 
La implementación práctica de Scrum se apoyó en GitHub mediante los siguientes componentes:
 
**GitHub Issues**
Cada **Historia de Usuario** fue registrada como un Issue, etiquetado con su módulo correspondiente (`module:auth`, `module:product`, etc.) y su prioridad (`priority:alta`, `priority:media`, `priority:baja`). Los Issues se reservan para Historias de Usuario.
 
**GitHub Projects**
Se utilizó un tablero (vista Board/Kanban) con las columnas `Product Backlog → Sprint Backlog → In Progress → In Review → Done`. Cada Sprint se representó mediante un **campo personalizado de iteración (Sprint)** dentro del Project lo que permitió filtrar y agrupar el trabajo por Sprint directamente en el tablero.
 
Las **tareas técnicas** de cada Historia de Usuario se gestionaron como **Draft Issues** dentro de GitHub Projects: ítems ligeros, vinculados visualmente a su HU mediante el campo de relación del Project, con sus propios campos personalizados de Size, Estimate, Priority, Start date y Target date. Las tareas mantienen el tablero ágil y conservan toda la trazabilidad necesaria dentro del Project.
 
**GitHub Actions**
Se implementaron automatizaciones para:
- Ejecución de pruebas.
- Procesos de build.
- Validaciones de calidad (lint).
- Etiquetado automático de Issues de Historias de Usuario.
- Generación de resúmenes automáticos al cierre de cada Sprint, basados en el campo de iteración del Project (no en Milestones).
## 9. Gestión de Dependencias
 
Durante la planificación se identificaron dependencias críticas entre historias de usuario:
- Carrito (HU-03) e Impuestos (HU-11) dependían de la configuración de Regiones (HU-12).
- Procesamiento de Pago (HU-06) dependía del funcionamiento correcto del Carrito (HU-03) y del cálculo de Impuestos (HU-11).
- Gestión de Envíos (HU-09) dependía de Órdenes (HU-05) y Pagos (HU-06).
- Precios B2B (HU-10) dependía de la gestión de Clientes (HU-04) y Canales de Venta (HU-13).
La organización de los Sprints fue diseñada para respetar estas dependencias y minimizar bloqueos durante el desarrollo.
 
## 10. Resultados de la Implementación
 
La aplicación del marco Scrum permitió:
- Organizar el trabajo de manera incremental.
- Priorizar funcionalidades según valor de negocio.
- Gestionar dependencias técnicas de forma controlada.
- Dar seguimiento al progreso mediante herramientas colaborativas.
- Mantener una visión clara del estado del proyecto en cada Sprint.
Asimismo, la integración con GitHub Issues (para Historias de Usuario) y GitHub Projects (para Sprints y tareas como draft items) proporcionó trazabilidad completa desde la definición de requisitos hasta la validación final de los incrementos, sin necesidad de recurrir a Milestones.
 
## 11. Conclusiones
 
La implementación de Scrum en el proyecto MedusaJS permitió estructurar el desarrollo mediante iteraciones cortas y objetivos claramente definidos. El uso de Product Backlog, Sprint Backlog, Incrementos, eventos Scrum y herramientas de GitHub (Issues para Historias de Usuario, Projects con campo de iteración para Sprints, y Draft Issues para tareas técnicas) facilitó la organización del trabajo, el seguimiento continuo y la entrega progresiva de valor.
 
La experiencia demostró que Scrum constituye una metodología adecuada para proyectos de desarrollo de software modernos, especialmente cuando se combina con herramientas colaborativas livianas y procesos automatizados de integración continua.