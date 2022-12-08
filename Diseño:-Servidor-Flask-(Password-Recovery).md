La funcionalidad de recupero de contraseña funciona de manera análoga a las sesiones. Se entrega un token (en este caso llamado recovery_key) que tiene un vencimiento parametrizable (3 días por default) y se le envía un mail a un usuario. A diferencia de las sesiones, si se hace esto dos veces seguidas sin resetear la contraseña, el primer pedido queda invalidado.

El mail que recibe el usuario contiene un link que apunta a una página especial de la WebAdmin, donde el usuario puede resetear su contraseña. El link proporciona la clave y el nombre de usuario en forma ​querystring.​ Al resetear la contraseña exitosamente, registro del pedido es dado de baja.

El envío de los correos se resolvió con la biblioteca Flask-Mail, y utilizando el servicio de SMTP de **Mailjet** (​https://www.mailjet.com​), en su tier gratuito. Si bien se trata de una compañía focalizada en la generación y envío de campañas publicitarias por correo electrónico, al registrarse proporciona en forma gratuita acceso al su servidor de correo saliente sin necesidad de crear o lanzar una campaña. El uso de este SMTP puede cambiarse fácilmente como se explica en la sección de [[configuración|Administración:-Configuración]] de la sección de [[administración|Administración]] de esta wiki.

Esta funcionalidad solo es soportada para usuarios registrados de la aplicación, no para los administradores.
