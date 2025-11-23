Sistema de Gestión de Almacén

Descripción del Proyecto

El Sistema de Gestión de Almacén** es una aplicación web full-stack diseñada para facilitar la administración integral de inventarios y ventas en pequeñas y medianas empresas. El sistema permite el control eficiente de artículos, el registro detallado de transacciones de venta y la visualización de estadísticas clave del negocio en tiempo real.

Objetivo General

Desarrollar una aplicación web robusta y escalable que permita la gestión completa de un almacén, incluyendo el control de inventario, registro de ventas y generación de reportes estadísticos, utilizando tecnologías modernas de desarrollo web.

Objetivos Específicos

1. Gestión de Usuarios: Implementar un sistema de autenticación seguro que permita el acceso controlado al sistema.

2. Administración de Inventario: Desarrollar un módulo completo para el registro, actualización y eliminación de artículos, con control de stock en tiempo real.

3. Procesamiento de Ventas: Crear un sistema de ventas que permita la selección de múltiples artículos, cálculo automático de totales y actualización inmediata del inventario.

4. Visualización de Datos: Implementar un dashboard interactivo que muestre métricas clave del negocio como ventas totales, ingresos y alertas de stock.

5. Documentación de API: Generar documentación automática de la API REST utilizando Swagger/OpenAPI para facilitar la integración y mantenimiento.

Tecnologías Utilizadas

Backend
- Node.js: Entorno de ejecución para JavaScript del lado del servidor
- Express.js: Framework web minimalista y flexible para Node.js
- TypeScript: Superset de JavaScript que añade tipado estático
- Swagger/OpenAPI: Herramienta para documentación de APIs RESTful
- CORS: Middleware para habilitar peticiones entre diferentes dominios

Frontend
- Vue 3: Framework progresivo de JavaScript para construir interfaces de usuario
- TypeScript: Para tipado fuerte en el frontend
- Vite: Herramienta de construcción rápida para aplicaciones web modernas
- Composition API: API moderna de Vue para mejor organización del código
- CSS3: Para estilos modernos con gradientes, animaciones y diseño responsive

Funcionalidades Principales

1. Módulo de Autenticación
- Login de usuarios: Sistema de autenticación con validación de credenciales
- Gestión de sesión: Almacenamiento seguro de datos de sesión en localStorage
- Protección de rutas: Acceso controlado a las diferentes secciones del sistema

2. Módulo de Artículos
- Registro de artículos: Formulario para agregar nuevos productos con nombre, descripción, precio y stock
- Edición de artículos: Actualización de información de productos existentes
- Eliminación de artículos: Borrado lógico de productos del inventario
- Visualización de inventario: Lista completa de artículos con indicadores visuales de stock
- Alertas de stock: Badges de color que indican el estado del inventario:
  - 🟢 Verde: Stock normal (≥10 unidades)
  - 🟡 Amarillo: Stock bajo (<10 unidades)
  - 🔴 Rojo: Agotado (0 unidades)

3. Módulo de Ventas
- Creación de ventas: Interfaz para registrar nuevas transacciones
- Selección múltiple de artículos: Agregar varios productos a una misma venta
- Validación de stock: El sistema solo muestra artículos disponibles y valida cantidades
- Cálculo automático: El total se calcula en tiempo real según los artículos seleccionados
- Métodos de pago: Soporte para:
  - 💵 Efectivo
  - 💳 Tarjeta
  - 🏦 Transferencia
  - 📱 Otros métodos
- Actualización de inventario: El stock se reduce automáticamente al completar la venta
- Historial de ventas: Visualización completa de todas las transacciones realizadas
- Detalle de ventas: Información completa de cada venta incluyendo fecha, artículos, cantidades y total

4. Dashboard de Estadísticas
- Total de artículos: Contador de productos registrados en el sistema
- Total de ventas: Número de transacciones realizadas
- Artículos agotados: Alerta de productos sin stock
- Ventas del día: Contador de transacciones realizadas en la fecha actual
- Ingresos totales: Suma acumulada de todas las ventas registradas
- Visualización atractiva: Tarjetas con gradientes de colores y animaciones

Arquitectura del Sistema

Arquitectura General
El sistema sigue una arquitectura Cliente-Servidor con separación clara entre frontend y backend:

- Frontend (Cliente): Aplicación SPA (Single Page Application) desarrollada en Vue 3
- Backend (Servidor): API RESTful desarrollada con Node.js y Express
- Comunicación: Intercambio de datos mediante JSON a través de peticiones HTTP

Patrón de Diseño
- MVC (Model-View-Controller) en el backend
- Composition API en el frontend de Vue 3
- RESTful API para la comunicación entre capas

Modelo de Datos
Entidades Principales

Usuario
```typescript
{
  id: number
  nombre: string
  email: string
  password: string
}
```

Artículo
```typescript
{
  id: number
  nombre: string
  descripcion: string
  precio: number
  stock: number
}
```

Venta
```typescript
{
  id: number
  fecha: string (ISO 8601)
  articulos: DetalleVenta[]
  total: number
  metodoPago: 'efectivo' | 'tarjeta' | 'transferencia' | 'otro'
}
```

DetalleVenta
```typescript
{
  articuloId: number
  nombre: string
  cantidad: number
  precioUnitario: number
  subtotal: number
}
```

API REST Endpoints

Usuarios
- `POST /api/usuarios/login` - Autenticar usuario
- `GET /api/usuarios` - Listar todos los usuarios
- `POST /api/usuarios` - Crear nuevo usuario

Artículos
- `GET /api/articulos` - Obtener todos los artículos
- `GET /api/articulos/disponibles` - Obtener artículos con stock disponible
- `GET /api/articulos/:id` - Obtener un artículo específico
- `POST /api/articulos` - Crear nuevo artículo
- `PUT /api/articulos/:id` - Actualizar artículo existente
- `DELETE /api/articulos/:id` - Eliminar artículo

Ventas
- `GET /api/ventas` - Obtener todas las ventas
- `GET /api/ventas/:id` - Obtener una venta específica
- `POST /api/ventas` - Crear nueva venta
- `DELETE /api/ventas/:id` - Eliminar venta















