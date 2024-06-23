### Funcionalidad
* Intercambio de mensaje entre clientes conseguido.
### Mejoras:
* Aparece el Escribiendo...
* Nicknames.
* Comandos.
* Estilo.

# P3: Chat Web

## Índice
- [Especificaciones](#especificaciones)
- [Documentación Técnica](#documentación-técnica)
  - [Servidor Node.js](#servidor-nodejs)
  - [Scripts del Cliente](#scripts-del-cliente)
  - [Estilos CSS](#estilos-css)
  - [Archivos HTML](#archivos-html)
- [Manual de Usuario](#manual-de-usuario)
- [Autor](#autor)
- [Licencia](#licencia)

## Especificaciones
Este proyecto consiste en un chat web en tiempo real. Los usuarios pueden ingresar un nombre de usuario, enviar mensajes de chat, ver a otros usuarios conectados, y recibir notificaciones cuando alguien está escribiendo. También soporta comandos específicos y mensajes privados.

## Documentación Técnica

### Servidor Node.js
El servidor se implementa en Node.js utilizando `express` y `socket.io` para manejar las conexiones y la comunicación en tiempo real entre los clientes.

**Archivo: `server.js`**
```javascript
const express = require('express');
const http = require('http');
const socketIo = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = socketIo(server);

app.use(express.static('public'));

const users = {};

io.on('connection', (socket) => {
    console.log('Nuevo usuario conectado');
    socket.emit('chat message', 'Bienvenido al chat');

    socket.broadcast.emit('chat message', 'Un nuevo usuario se ha conectado');

    socket.on('new user', (username) => {
        users[socket.id] = username;
        io.emit('user list', Object.values(users));
    });

    socket.on('typing', (isTyping) => {
        socket.broadcast.emit('typing', { user: users[socket.id], isTyping });
    });

    socket.on('chat message', (msg) => {
        if (msg.startsWith('/')) {
            handleCommand(socket, msg);
        } else {
            io.emit('chat message', `${users[socket.id] || 'Anónimo'}: ${msg}`);
        }
    });

    socket.on('private message', ({ to, message }) => {
        const recipientSocketId = Object.keys(users).find(key => users[key] === to);
        if (recipientSocketId) {
            io.to(recipientSocketId).emit('chat message', `Mensaje privado de ${users[socket.id]}: ${message}`);
        }
    });

    socket.on('disconnect', () => {
        io.emit('chat message', `${users[socket.id] || 'Un usuario'} se ha desconectado`);
        delete users[socket.id];
        io.emit('user list', Object.values(users));
    });
});

const handleCommand = (socket, msg) => {
    const command = msg.slice(1).split(' ')[0];

    switch (command) {
        case 'help':
            socket.emit('chat message', 'Comandos soportados: /help, /list, /hello, /date, /msg <username> <message>');
            break;
        case 'list':
            socket.emit('chat message', `Usuarios conectados: ${Object.keys(users).length}`);
            break;
        case 'hello':
            socket.emit('chat message', 'Hola! ¿Cómo estás?');
            break;
        case 'date':
            socket.emit('chat message', `Fecha actual: ${new Date().toLocaleString()}`);
            break;
        case 'msg':
            const [_, to, ...messageParts] = msg.split(' ');
            const message = messageParts.join(' ');
            socket.emit('private message', { to, message });
            break;
        default:
            socket.emit('chat message', 'Comando no reconocido. Usa /help para ver los comandos disponibles.');
    }
};

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
    console.log(`Servidor escuchando en el puerto ${PORT}`);
});
```

### Scripts del Cliente

**Archivo: `public/chat.js`**
```javascript
document.addEventListener('DOMContentLoaded', () => {
    const socket = io();

    const form = document.getElementById('chat-form');
    const usernameInput = document.getElementById('username');
    const messageInput = document.getElementById('message-input');
    const messages = document.getElementById('messages');
    const typingIndicator = document.getElementById('typing');
    const userList = document.getElementById('user-list');
    const messageSound = document.getElementById('message-sound');

    let typingTimeout;

    form.addEventListener('submit', (event) => {
        event.preventDefault();
        const username = usernameInput.value;
        const message = messageInput.value;

        if (username && message) {
            socket.emit('new user', username);
            socket.emit('chat message', message);
            messageInput.value = '';
        }
    });

    messageInput.addEventListener('input', () => {
        socket.emit('typing', true);
        clearTimeout(typingTimeout);
        typingTimeout = setTimeout(() => socket.emit('typing', false), 500);
    });

    socket.on('chat message', (msg) => {
        const item = document.createElement('div');
        item.textContent = msg;
        messages.appendChild(item);
        window.scrollTo(0, document.body.scrollHeight);
        messageSound.play();
    });

    socket.on('typing', ({ user, isTyping }) => {
        typingIndicator.textContent = isTyping ? `${user} está escribiendo...` : '';
    });

    socket.on('user list', (users) => {
        userList.innerHTML = '';
        users.forEach(user => {
            const userItem = document.createElement('div');
            userItem.textContent = user;
            userList.appendChild(userItem);
        });
    });
});
```

### Estilos CSS

**Archivo: `public/styles.css`**
```css
/* Reset de estilos para asegurar consistencia */
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

/* Estilos básicos para el cuerpo y el contenedor principal */
body {
    font-family: Arial, sans-serif;
    background-color: #f2f2f2;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

#chat-container {
    width: 80%;
    max-width: 800px;
    background-color: #fff;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    padding: 20px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    height: 80vh;
}

/* Estilos para la lista de usuarios conectados */
#user-list {
    overflow-y: auto;
    padding: 10px;
    border-radius: 8px;
    background-color: #f2f2f2;
    margin-bottom: 10px;
}

#user-list div {
    padding: 5px;
    margin-bottom: 5px;
    background-color: #e0e0e0;
    border-radius: 4px;
}

/* Estilos para los mensajes */
#messages {
    flex-grow: 1;
    overflow-y: auto;
    padding: 10px;
    border-radius: 8px;
    background-color: #f9f9f9;
    margin-bottom: 10px;
}

#messages div {
    padding: 8px;
    margin-bottom: 8px;
    border-radius: 4px;
}

/* Estilos para el indicador de escritura */
#typing {
    padding: 10px;
    border-radius: 8px;
    background-color: #e0e0e0;
    margin-bottom: 10px;
}

/* Estilos para el formulario de chat */
#chat-form {
    display: flex;
}

#chat-form input[type="text"],
#chat-form button {
    padding: 10px;
    font-size: 16px;
    border: none;
    outline: none;
}

#chat-form input[type="text"] {
    flex-grow: 1;
    border-top-left-radius: 8px;
    border-bottom-left-radius: 8px;
    border: 1px solid #ccc;
}

#chat-form button {
    border-top-right-radius: 8px;
    border-bottom-right-radius: 8px;
    background-color: #4CAF50;
    color: white;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

#chat-form button:hover {
    background-color: #45a049;
}
```

### Archivos HTML

**Archivo: `public/index.html`**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chat App</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div id="chat-container">
        <div id="user-list"></div>
        <div id="messages"></div>
        <div id="typing"></div>
        <form id="chat-form">
            <input id="username" autocomplete="off" placeholder="Ingresa tu nombre..." required/>
            <input id="message-input" autocomplete="off" placeholder="Escribe un mensaje..." required/>
            <button>Enviar</button>
        </form>
    </div>
    <audio id="message-sound" src="message.mp3" preload="auto

```html
"></audio>
    <script src="/socket.io/socket.io.js"></script>
    <script src="chat.js"></script>
</body>
</html>
```

## Manual de Usuario

### Requisitos previos
- **Navegador web**: Se recomienda utilizar la última versión de Chrome, Firefox, Safari o Edge.
- **Conexión a Internet**: Para la comunicación en tiempo real con el servidor.

### Instrucciones de Uso

1. **Acceso al Chat**
   - Abre el archivo `index.html` en tu navegador web.
   - Ingresa un nombre de usuario en el campo proporcionado y presiona Enter.
   - Escribe tu mensaje en el campo "Escribe un mensaje..." y presiona Enter o haz clic en "Enviar".

2. **Enviar Mensajes**
   - Escribe tu mensaje en el campo de texto y presiona Enter o haz clic en el botón "Enviar".
   - El mensaje será enviado y aparecerá en el área de mensajes.

3. **Mensajes Privados**
   - Para enviar un mensaje privado, utiliza el comando `/msg <nombre_de_usuario> <mensaje>`.
   - Solo el usuario destinatario podrá ver el mensaje privado.

4. **Comandos Disponibles**
   - `/help`: Muestra la lista de comandos disponibles.
   - `/list`: Muestra el número de usuarios conectados.
   - `/hello`: Envía un saludo amistoso.
   - `/date`: Muestra la fecha y hora actuales.
   - `/msg <nombre_de_usuario> <mensaje>`: Envía un mensaje privado al usuario especificado.

5. **Usuarios Conectados**
   - En la parte izquierda, se muestra la lista de usuarios conectados en tiempo real.

6. **Indicador de Escritura**
   - Cuando un usuario está escribiendo un mensaje, aparecerá un indicador justo encima del área de mensajes.

7. **Sonido de Mensaje**
   - Cada vez que recibes un nuevo mensaje, se reproduce un sonido de notificación.

## Autor
Este proyecto fue desarrollado por [Nombre del Autor].

## Licencia
Este proyecto está bajo la licencia [Tipo de Licencia]. Consulta el archivo LICENSE para más detalles.
```

Este documento incluye la documentación técnica completa del proyecto de chat web, así como un manual de usuario detallado para guiar a los usuarios en el uso de la aplicación.