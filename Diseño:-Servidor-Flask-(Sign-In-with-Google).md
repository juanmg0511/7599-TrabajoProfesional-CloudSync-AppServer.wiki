Para el login de usuarios sin contraseña, el AuthServer permite el inicio de sesión utilizando una cuenta de Google. Para ello, debe pasarse un ​*payload* especial al registrar un usuario, especificando que utiliza este servicio.

A la hora de iniciar una sesión, el AuthServer debe recibir para este tipo de usuarios el ​**id_token** proporcionado por Google luego de un login exitoso en la aplicación cliente. Recibido, el AuthServer lo decodifica utilizando la API de Google y compara que se trate del mismo usuario, y que el usuario sea válido y no tenga la cuenta cerrada. Si todo es validado correctamente, se crea una sesión en el AuthServer y se entrega un session-token, caso contrario el cliente recibe un código 401.

Puede encontrarse mayor información sobre este flujo en:
https://developers.google.com/identity/sign-in/android/backend-auth

Esta funcionalidad solo es soportada para usuarios registrados de la aplicación, no para los administradores.
