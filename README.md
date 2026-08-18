# 🛒 Tienda Online (Flask + PostgreSQL)

Proyecto integral de desarrollo web desarrollado para la Pontificia Universidad Católica del Ecuador (PUCE), abarcando desde la gestión de modelos con herencia POO, bases de datos relacionales, control de acceso por roles, hasta un carrito de compras interactivo y gestión de archivos multimedia[cite: 1].

---

## 🚀 Características principales

* **Arquitectura MVC con Flask y SQLAlchemy:** Modelos polimórficos para productos Físicos, Digitales y Perecibles[cite: 1].
* **Gestión de Roles y Permisos:** Rutas protegidas mediante decoradores personalizados (`login_requerido`, `rol_requerido`) para diferenciar entre administradores y clientes[cite: 1].
* **Subida de Imágenes:** Soporte para cargar y almacenar imágenes personalizadas de productos con validación segura de archivos (`secure_filename`)[cite: 1].
* **Carrito de Compras:** Gestión completa de ítems y cálculo de subtotales utilizando la sesión del navegador[cite: 1].
* **Diseño Responsivo:** Interfaz moderna y adaptada a dispositivos móviles utilizando Bootstrap 5[cite: 1].

---

## 📋 Instrucciones de instalación y ejecución

Sigue estos pasos para clonar y ejecutar el proyecto en tu entorno local:

1. **Clonar el repositorio:**
   ```bash
   git clone <https://github.com/Bjtello/tienda-online-flask.git>
   cd tienda_online


2. Crear y activar el entorno virtual:

   python -m venv venv

   # En Windows (PowerShell):
   venv\Scripts\Activate

   # En Mac/Linux:
   source venv/bin/activate

3. Instalar dependencias:

   Instalar manualmente Flask, Flask-SQLAlchemy, Psycopg2 y Werkzeug si no tienes el archivo requirements

4. Configurar la base de datos:
Asegúrate de tener PostgreSQL corriendo y configura tus credenciales en el archivo .env o en tu archivo config.py. Luego, inicializa la base de datos:

   python init_db.py

5. Ejecutar la aplicación:

   python app.py

Abre tu navegador y entra a: http://127.0.0.1:5000

Credenciales de prueba

Puedes utilizar las siguientes cuentas predefinidas para probar los diferentes permisos del sistema:

   Rol                       Correo                      Contraseña
Administrador        
(Gestión de inventario        admin@tienda.com           admin123
y productos)
Cliente (Navegación 
y carrito de                 cliente@tienda.com          cliente123
compras)


## 📸 Capturas de pantalla

### Catálogo de Productos
![Catálogo](capturas/carrito.png)

### Detalle de Producto
![Detalle](capturas/detalles.png)

### Carrito de Compras
![Carrito](capturas/carrito.png)