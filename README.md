# Bienes Raíces

Aplicación web en PHP para consultar propiedades y administrar propiedades y vendedores. Está organizada con el patrón MVC y utiliza MySQL para almacenar los datos.

## Funcionalidades

- Páginas públicas de inicio, propiedades, detalle, nosotros y contacto.
- Inicio y cierre de sesión para proteger el panel administrativo.
- Operaciones CRUD para propiedades y vendedores.
- Carga y redimensionamiento de imágenes de propiedades.
- Envío de consultas del formulario de contacto mediante SMTP.
- Compilación de Sass, JavaScript e imágenes con Gulp.

## Tecnologías

- PHP, MySQL y arquitectura MVC.
- JavaScript y Sass.
- Composer: PHPMailer, Intervention Image y PHP dotenv.
- Node.js y Gulp para compilar recursos.

## Estructura

- `public/`: punto de entrada, recursos compilados e imágenes cargadas.
- `controllers/`, `models/` y `views/`: lógica de aplicación, datos e interfaces.
- `includes/`: inicialización, utilidades y configuración de base de datos.
- `src/`: fuentes Sass, JavaScript e imágenes.

## Puesta en marcha

Requisitos: PHP con las extensiones `mysqli` y `gd`, MySQL, Composer y Node.js con npm.

1. Instala las dependencias:

   ```sh
   composer install
   npm install
   ```

2. Crea la base de datos y las tablas que utiliza la aplicación. La conexión está configurada en `includes/config/database.php` y actualmente apunta a `localhost`, usuario `root`, contraseña `root` y base de datos `bienesraices_crud`; ajusta esos valores a tu entorno.
3. Para habilitar el formulario de contacto, crea `includes/.env` con las credenciales SMTP:

   ```dotenv
   EMAIL_HOST=host-smtp
   EMAIL_USER=usuario
   EMAIL_PASS=contraseña
   EMAIL_PORT=587
   ```

4. Compila los recursos:

   ```sh
   npm run build
   ```

   Durante el desarrollo, `npm run dev` compila y observa cambios en Sass, JavaScript e imágenes.

5. Configura el servidor web para usar `public/` como raíz y enviar las rutas de la aplicación a `public/index.php`.

El repositorio no incluye un archivo de esquema SQL ni una configuración de servidor web.
