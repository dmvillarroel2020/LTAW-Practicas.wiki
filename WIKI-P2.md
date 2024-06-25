### Funcionalidad
* Datos de contacto en Contacto realizados
* JSON para acceso de inicio de sesión y stock.
* Login, carrito, pedidos, con sus HTML correspondientes, cookies y acceso a JSON.

### Mejoras:
* Estilo mejorado, varios css para varios HTML de la práctica.
* Nombre de inicio de sesion aparece al iniciar sesión.
* Cierre de sesión.
* Información adicional sobre productos.
* HTML adicionales, post compra, revisión de productos, gestión de pago.


# Práctica 2: Tienda Online

## Índice
- [Especificaciones](#especificaciones)
- [Documentación Técnica](#documentación-técnica)
  - [Servidor Web](#servidor-web)
  - [Scripts de Registro y Login](#scripts-de-registro-y-login)
  - [Gestión de Carrito](#gestión-de-carrito)
  - [Estilos CSS](#estilos-css)
  - [Archivos JSON](#archivos-json)
- [Manual de Usuario](#manual-de-usuario)
- [Autor](#autor)
- [Licencia](#licencia)

## Especificaciones
Este proyecto consiste en una tienda online básica que permite a los usuarios registrarse, iniciar sesión, añadir productos a un carrito de compras, y procesar la compra. El servidor se ejecuta en Node.js y los datos de los usuarios y productos se almacenan en archivos JSON.

## Documentación Técnica

### Servidor Web
El servidor web se implementa en Node.js utilizando el módulo `http`. Sirve archivos estáticos y gestiona las rutas principales de la tienda.

**Archivo: `tienda.js`**
```javascript
const http = require('http');
const fs = require('fs').promises;
const path = require('path');

const PUERTO = 5050;

// Rutas de los archivos HTML, CSS y JS
const pagina_main_path = 'index.html';
const pagina_error_path = 'error.html';
const prod1_path = 'prod1.html';
const prod2_path = 'prod2.html';
const prod3_path = 'prod3.html';
const estilo_css_path = 'estilo.css';

// Tipos de contenido
const tiposContenido = {
    '.html': 'text/html',
    '.css': 'text/css',
    '.jpg': 'image/jpeg',
    '.jpeg': 'image/jpeg',
    '.png': 'image/png',
};

// Función para leer archivos
async function leerArchivo(path) {
    try {
        const contenido = await fs.readFile(path, 'utf-8');
        return contenido;
    } catch (error) {
        console.error(`Error al leer el archivo ${path}:`, error);
        return null;
    }
}

// Función para servir archivos estáticos (HTML, CSS, imágenes)
async function servirArchivo(req, res, filePath, contentType) {
    try {
        const contenido = await fs.readFile(filePath);
        res.writeHead(200, { 'Content-Type': contentType });
        res.end(contenido);
    } catch (error) {
        console.error(`Error al servir el archivo ${filePath}:`, error);
        res.writeHead(404, { 'Content-Type': 'text/html' });
        const contenidoError = await leerArchivo(pagina_error_path);
        res.end(contenidoError);
    }
}

const server = http.createServer(async (req, res) => {
    console.log("Petición recibida:", req.url);

    let filePath;
    switch (req.url) {
        case '/':
            filePath = pagina_main_path;
            break;
        case '/prod1.html':
            filePath = prod1_path;
            break;
        case '/prod2.html':
            filePath = prod2_path;
            break;
        case '/prod3.html':
            filePath = prod3_path;
            break;
        case '/estilo.css':
            filePath = estilo_css_path;
            break;
        default:
            // Verificar si se solicita un archivo de imagen
            filePath = path.join(__dirname, req.url);
    }

    const extname = path.extname(filePath);
    const contentType = tiposContenido[extname] || 'application/octet-stream';

    // Servir el archivo correspondiente
    servirArchivo(req, res, filePath, contentType);
});

server.listen(PUERTO, () => {
    console.log(`Servidor en ejecución en el puerto ${PUERTO}`);
});
```

### Scripts de Registro y Login

**Archivo: `register.js`**
```javascript
document.getElementById('registerForm').addEventListener('submit', function(event) {
    event.preventDefault();
    const username = document.getElementById('username').value;

    fetch('users.json')
        .then(response => response.json())
        .then(data => {
            data.users.push({ username: username });

            fetch('save_user.php', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify(data)
            })
            .then(response => {
                if (response.ok) {
                    window.location.href = 'login.html';
                } else {
                    alert('Error al registrar usuario');
                }
            })
            .catch(error => {
                console.error('Error:', error);
                alert('Error al registrar usuario');
            });
        })
        .catch(error => console.error('Error:', error));
});
```

**Archivo: `login.js`**
```javascript
document.addEventListener('DOMContentLoaded', function() {
    const loginForm = document.getElementById('loginForm');

    loginForm.addEventListener('submit', function(event) {
        event.preventDefault();
        const username = document.getElementById('username').value;

        fetch('users.json')
            .then(response => response.json())
            .then(data => {
                const users = data.users;
                const user = users.find(u => u.username === username);

                if (user) {
                    document.cookie = `username=${username}; path=/`;
                    window.location.href = 'index.html';
                } else {
                    alert('Invalid username. Try again.');
                }
            })
            .catch(error => {
                console.error('Error fetching users:', error);
                alert('An error occurred. Please try again later.');
            });
    });
});
```

**Archivo: `auth.js`**
```javascript
document.addEventListener('DOMContentLoaded', function() {
    const loginForm = document.getElementById('loginForm');
    const welcomeMessage = document.getElementById('welcomeMessage');
    const loginButton = document.getElementById('loginButton');
    const logoutButton = document.getElementById('logoutButton');

    // Check if user is already logged in
    const username = getCookie('username');
    if (username) {
        welcomeMessage.textContent = `Bienvenido, ${username}`;
        loginButton.style.display = 'none';
        logoutButton.style.display = 'inline-block';
    }

    if (loginForm) {
        loginForm.addEventListener('submit', function(event) {
            event.preventDefault();
            const username = document.getElementById('username').value;

            fetch('users.json')
                .then(response => response.json())
                .then(data => {
                    const users = data.users;
                    const user = users.find(u => u.username === username);

                    if (user) {
                        setCookie('username', username, 1);
                        window.location.href = 'index.html';
                    } else {
                        alert('Invalid username. Try again.');
                    }
                })
                .catch(error => {
                    console.error('Error fetching users:', error);
                    alert('An error occurred. Please try again later.');
                });
        });
    }
});

function logout() {
    setCookie('username', '', -1);
    window.location.href = 'index.html';
}

function setCookie(name, value, days) {
    const d = new Date();
    d.setTime(d.getTime() + (days * 24 * 60 * 60 * 1000));
    const expires = "expires=" + d.toUTCString();
    document.cookie = name + "=" + value + ";" + expires + ";path=/";
}

function getCookie(name) {
    const cname = name + "=";
    const decodedCookie = decodeURIComponent(document.cookie);
    const ca = decodedCookie.split(';');
    for (let i = 0; i < ca.length; i++) {
        let c = ca[i];
        while (c.charAt(0) === ' ') {
            c = c.substring(1);
        }
        if (c.indexOf(cname) === 0) {
            return c.substring(cname.length, c.length);
        }
    }
    return "";
}
```

### Gestión de Carrito

**Archivo: `procesa_compra.js`**
```javascript
document.addEventListener('DOMContentLoaded', function() {
    const form = document.querySelector('form');
    const carrito = getCookie('productos'); // Asumiendo que el contenido del carrito está almacenado en una cookie llamada 'productos'
    
    if (carrito) {
        document.getElementById('contenido_carrito').value = carrito;
    }
    
    form.addEventListener('submit', function(event) {
        // Aquí podrías agregar validaciones adicionales si es necesario
    });
});

function getCookie(name) {
    const cname = name + "=";
    const decodedCookie = decodeURIComponent(document.cookie);
    const ca = decodedCookie.split(';');
    for (let i = 0; i < ca.length; i++) {
        let c = ca[i];
        while (c.charAt(0) === ' ') {
            c = c.substring(1);
        }
        if (c.indexOf(cname) === 0) {
            return c.substring(cname.length, c.length);
        }
    }
    return "";
}
```

**Archivo: `carrito.html`**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Carrito de Compra</title>
    <link rel="stylesheet" href="micss

.css">
</head>
<body>
    <div class="container">
        <h1>Carrito de Compra</h1>
        <form action="procesa_compra.php" method="post">
            <textarea id="contenido_carrito" name="contenido_carrito" readonly></textarea>
            <br>
            <input type="submit" value="Procesar Compra">
        </form>
    </div>
    <script src="procesa_compra.js"></script>
</body>
</html>
```

### Estilos CSS

**Archivo: `micss.css`**
```css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f8f9fa;
}

.container {
    width: 80%;
    margin: auto;
    overflow: hidden;
}

header {
    background: #333;
    color: #fff;
    padding-top: 30px;
    min-height: 70px;
    border-bottom: #0779e4 3px solid;
}

header a {
    color: #fff;
    text-decoration: none;
    text-transform: uppercase;
    font-size: 16px;
}

nav {
    float: right;
    margin-top: 10px;
}

nav ul {
    margin: 0;
    padding: 0;
    list-style: none;
}

nav ul li {
    display: inline;
    margin-left: 5px;
}

nav ul li a {
    color: #fff;
    text-decoration: none;
}

#showcase {
    min-height: 400px;
    background: url('showcase.jpg') no-repeat 0 -400px;
    text-align: center;
    color: #fff;
}

#showcase h1 {
    margin-top: 100px;
    font-size: 55px;
    margin-bottom: 10px;
}

#showcase p {
    font-size: 20px;
}
```

### Archivos JSON

**Archivo: `users.json`**
```json
{
    "users": []
}
```

**Archivo: `productos.json`**
```json
{
    "productos": []
}
```

## Manual de Usuario

### Requisitos Previos
- Node.js instalado en tu máquina.

### Instalación y Ejecución
1. **Clonar el repositorio**:
    ```bash
    git clone <URL_DEL_REPOSITORIO>
    cd <NOMBRE_DEL_REPOSITORIO>
    ```

2. **Instalar las dependencias**:
    No se requieren dependencias adicionales para este proyecto.

3. **Iniciar el servidor**:
    ```bash
    node tienda.js
    ```

4. **Acceder a la aplicación**:
    Abre un navegador web y navega a `http://localhost:5050`.

### Registro de Usuarios
1. Navega a la página de registro (`register.html`).
2. Ingresa un nombre de usuario y envía el formulario.
3. Si el registro es exitoso, serás redirigido a la página de login.

### Inicio de Sesión
1. Navega a la página de login (`login.html`).
2. Ingresa tu nombre de usuario y envía el formulario.
3. Si el inicio de sesión es exitoso, serás redirigido a la página principal (`index.html`).

**Puedes iniciar sesion con 'moderador'. O bien con 'diegomv'.**

### Gestión del Carrito
1. Navega a las páginas de productos (`prod1.html`, `prod2.html`, `prod3.html`) y añade productos al carrito.
2. Navega a la página del carrito (`carrito.html`) para ver los productos añadidos.
3. Procesa la compra enviando el formulario en la página del carrito.

## Autor
Desarrollado por Diego Villarroel.

## Licencia
Este proyecto está licenciado bajo la [MIT License](LICENSE).
```

Este es el manual completo con las especificaciones, la documentación técnica y las instrucciones para ejecutar el proyecto. Asegúrate de ajustar los detalles específicos según tu configuración y necesidades.
