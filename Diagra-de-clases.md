classDiagram
    class Usuario {
        -id: number
        -nombre: string
        -email: string
        -password: string
        +login(email: string, password: string): boolean
        +getNombre(): string
        +getEmail(): string
    }

    class Articulo {
        -id: number
        -nombre: string
        -descripcion: string
        -precio: number
        -stock: number
        +crear(): void
        +actualizar(): void
        +eliminar(): void
        +reducirStock(cantidad: number): void
        +estaDisponible(): boolean
        +getId(): number
        +getNombre(): string
        +getPrecio(): number
        +getStock(): number
    }

    class Venta {
        -id: number
        -fecha: Date
        -articulos: DetalleVenta[]
        -total: number
        -metodoPago: string
        +crear(): void
        +calcularTotal(): number
        +agregarArticulo(detalle: DetalleVenta): void
        +eliminar(): void
        +getFecha(): Date
        +getTotal(): number
        +getMetodoPago(): string
    }

    class DetalleVenta {
        -articuloId: number
        -nombre: string
        -cantidad: number
        -precioUnitario: number
        -subtotal: number
        +calcularSubtotal(): number
        +getCantidad(): number
        +getArticuloId(): number
        +getSubtotal(): number
    }

    class ArticuloRouter {
        +get(): Articulo[]
        +getById(id: number): Articulo
        +getDisponibles(): Articulo[]
        +post(articulo: Articulo): Articulo
        +put(id: number, articulo: Articulo): Articulo
        +delete(id: number): void
    }

    class VentaRouter {
        +get(): Venta[]
        +getById(id: number): Venta
        +post(venta: Venta): Venta
        +delete(id: number): void
        -validarStock(articulos: DetalleVenta[]): boolean
        -actualizarInventario(articulos: DetalleVenta[]): void
    }

    class UsuarioRouter {
        +get(): Usuario[]
        +post(usuario: Usuario): Usuario
        +login(credentials: Object): Object
        -validarCredenciales(email: string, password: string): boolean
    }

    class Dashboard {
        -estadisticas: Estadisticas
        +cargarEstadisticas(): void
        +getTotalArticulos(): number
        +getTotalVentas(): number
        +getArticulosAgotados(): number
        +getVentasHoy(): number
        +getIngresoTotal(): number
    }

    class Estadisticas {
        +totalArticulos: number
        +totalVentas: number
        +articulosAgotados: number
        +ventasHoy: number
        +ingresoTotal: number
        +calcular(): void
    }

    class ArticulosComponent {
        -articulos: Articulo[]
        -formulario: Object
        -modoEdicion: boolean
        +cargarArticulos(): void
        +abrirFormulario(): void
        +guardarArticulo(): void
        +editarArticulo(articulo: Articulo): void
        +eliminarArticulo(id: number): void
    }

    class VentasComponent {
        -ventas: Venta[]
        -articulosDisponibles: Articulo[]
        -articulosSeleccionados: DetalleVenta[]
        -metodoPago: string
        +cargarVentas(): void
        +cargarArticulosDisponibles(): void
        +agregarArticulo(): void
        +guardarVenta(): void
        +calcularTotal(): number
    }

    class LoginComponent {
        -email: string
        -password: string
        -error: string
        +handleLogin(): void
        +validarCredenciales(): boolean
    }

    %% Relaciones
    Venta "1" *-- "1..*" DetalleVenta : contiene
    DetalleVenta --> Articulo : referencia
    VentaRouter --> Venta : gestiona
    ArticuloRouter --> Articulo : gestiona
    UsuarioRouter --> Usuario : gestiona
    Dashboard --> Estadisticas : usa
    ArticulosComponent --> ArticuloRouter : consume API
    VentasComponent --> VentaRouter : consume API
    VentasComponent --> ArticuloRouter : consume API
    LoginComponent --> UsuarioRouter : consume API
    Dashboard --> ArticuloRouter : consume API
    Dashboard --> VentaRouter : consume API