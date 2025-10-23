Modelo Cliente-Servidor
Arquitectura General

Cliente:
Aplicación móvil (iOS/Android) desarrollada en React Native.

Servidor:
Backend en Node.js o Java/Spring, con API REST.

Base de Datos:
MongoDB o PostgreSQL.

Autenticación:
JWT / OAuth2 (Firebase Authentication).

Servicios externos:
Google Cloud / AWS para almacenamiento, correo y notificaciones push.

Comunicación:
HTTPS cifrado para seguridad.

Ejemplo de Flujo Cliente-Servidor

El usuario inicia sesión → el cliente envía credenciales al servidor.

El servidor valida → genera token JWT.

El cliente usa el token para acceder a datos protegidos (perfiles, mensajes, postulaciones).

El servidor responde desde la base de datos con la información solicitada.