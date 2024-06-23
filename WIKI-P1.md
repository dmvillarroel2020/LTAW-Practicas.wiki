### Funcionalidad
* Realización de la tienda básica con node.js llamado tienda.js.
* HTML necesarios, de index, productos, error, etc.
* Funciones básicas conseguidas.

### Mejoras:
* Intento de funcionamiento de Inicio de sesión fallido. 
* Estilo inicial con micss.css.

Índice

    [Especificaciones](https://github.com/dmvillarroel2020/LTAW-Practicas/wiki/WIKI-P1/_edit#especificaciones)
    [Manual de usuario](https://github.com/dmvillarroel2020/LTAW-Practicas/wiki/WIKI-P1/_edit#manual-de-usuario)
    [Documentación técnica](https://github.com/dmvillarroel2020/LTAW-Practicas/wiki/WIKI-P1/_edit#documentaci%C3%B3n-t%C3%A9cnica)
        [Servidor web](https://github.com/dmvillarroel2020/LTAW-Practicas/wiki/WIKI-P1/_edit#servidor-web)
        [Front-end](https://github.com/dmvillarroel2020/LTAW-Practicas/wiki/WIKI-P1/_edit#front-end)
        [Mejoras realizadas](https://github.com/dmvillarroel2020/LTAW-Practicas/wiki/WIKI-P1/_edit#mejoras-realizadas)
    [Autor](https://github.com/dmvillarroel2020/LTAW-Practicas/wiki/WIKI-P1/_edit#autor)
    [Licencia](https://github.com/dmvillarroel2020/LTAW-Practicas/wiki/WIKI-P1/_edit#licencia)
    [Enlaces](https://github.com/dmvillarroel2020/LTAW-Practicas/wiki/WIKI-P1/_edit#enlaces)

Especificaciones

Crear una aplicación web que funcione como una tienda online. Deberás implementar tanto el servidor web (back-end) como la presentación al usuario (front-end). La documentación técnica y el manual de usuario se presentarán en formato markdown. La documentación debe permitir que otro ingeniero entienda la parte técnica del proyecto para poder modificarlo, así como su puesta en marcha y la realización de pruebas.
Especificaciones del Servidor web

El servidor web se debe implementar utilizando Node.js. Se deben utilizar explícitamente los módulos http y fs, además de otros módulos que sean de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la carpeta P1 con el nombre tienda.js. Las imágenes, CSS, JavaScript y otros ficheros se pueden organizar como se desee. El servidor debe escuchar en el puerto 7070. Debe ser capaz de servir correctamente archivos HTML, CSS, JavaScript e imágenes. En caso de solicitarse algún recurso no disponible, debe generar una página HTML de error.
Especificaciones del Front-end

La tienda debe estar compuesta por páginas estáticas en HTML y CSS (y JavaScript como mejora). Debe haber al menos una página principal donde se muestren al menos tres productos diferentes, cada uno con su imagen y un enlace a una página propia. Desde la página de cada artículo se debe poder volver a la principal.
Manual de usuario

Para ejecutar la aplicación se necesita tener instalado Node.js. Puedes descargar Node.js desde [nodejs.org](https://nodejs.org/).
Pasos para ejecutar la aplicación

    Clonar el repositorio o descargar los archivos del proyecto.

    Instalar Node.js. Puedes descargar Node.js desde [nodejs.org](https://nodejs.org/).

    Navegar a la carpeta del proyecto. Abre un terminal y navega a la carpeta del proyecto:

    bash

cd P1

Iniciar el servidor de la tienda. Ejecuta el siguiente comando en el terminal:

bash

node tienda.js

Abrir la tienda en el navegador. Abre un navegador y escribe la siguiente URL:

text

    http://localhost:7070/

Con estos pasos deberías poder ver y utilizar la tienda online.
Documentación técnica
Servidor web

El servidor web se implementa utilizando los módulos http y fs de Node.js. Aquí se incluye el archivo tienda.js.

tienda.js

javascript

const http = require('http');
const fs = require('fs').promises;
const path = require('path');

const PUERTO = 7070;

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

Front-end

El front-end de la tienda consiste en páginas HTML estáticas y archivos CSS. Aquí se incluyen los archivos index.html, prod1.html, prod2.html, prod3.html, carrito.html, y micss.css.

index.html

html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="micss.css">
    <title>Tienda</title>
</head>
<body class="index">

    <div class="content">
        <h1>FUTCODE</h1>
        <h3>Bienvenido a mi tienda</h3>
        <button><a href="login.html">Iniciar Sesión</a></button>
        <p><a href="carrito.html">Ver Carrito</a></p>

        <div class="buttoncami">
            <button><a href="prod1.html"><img id="imagen" src="RM_tee.jpeg" alt="rm_tee_logo" width="200" height="200"></a></button>
            <button><a href="prod2.html"><img id="imagen" src="ATM_tee.jpeg" alt="atm_tee" width="200" height="200"></a></button>
            <button><a href="prod3.html"><img id="imagen" src="BCN_tee.jpeg" alt="bcn_tee" width="200" height="200"></a></button>
        </div>
    </div>

</body>
</html>

prod1.html

html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="micss.css">
    <title>FUTCODE: CAMISETA REAL MADRID</title>
</head>
<body class="prod1">
    <h1>Real Madrid Tee</h1>
    <img id="imagen" src="RM_tee.jpeg" alt="rm_tee" width="200" height="200">
    <div class="add-to-cart">
        <button onclick="addToCart()">Añadir al carrito</button>
        <input type="number" id="quantity" value="1">
        <span id="cart-count">0</span> en el carrito
    </div>

    <p><a href="carrito.html">Ver Carrito</a></p>
    <a href="/">Volver a la página principal</a>

    <script>
        let cartCount = 0;

        function addToCart() {
            const quantity = parseInt(document.getElementById("quantity").value);
            cartCount += quantity;
            document.getElementById("cart-count").textContent = cartCount;
        }
    </script>
</body>
</html>

prod2.html

html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="micss.css">
    <title>FUT