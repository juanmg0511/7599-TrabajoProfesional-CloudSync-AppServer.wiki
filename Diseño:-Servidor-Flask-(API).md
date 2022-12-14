El AppServer disponibiliza sus servicios a través de una API RESTful. Para diseñarla, se tomó como premisa hacerla lo más simple posible. De esta forma, por ejemplo, no existe un endpoint /logout para realizar un cierre de sesión, sino que debe hacerse un DELETE de /session/<token>.

De esta forma, se logra condensar prácticamente todas las operaciones vinculadas a una entidad en un endpoint del mismo nombre.

Por otro lado, se diseñó una respuesta JSON unificada y consistente para errores y mensajes entre todos los endpoints, a fin de facilitar su interpretación. Respuestas que devuelven el mismo código HTTP (como por ejemplo 401) diferencian su origen utilizando códigos de error distintos, a fin de poder identificarlo fácilmente. Una operación exitosa tendrá código 0, mientras que los códigos menores a 0 indicarán una situación anómala o un error.

Los endpoints disponibles que proveen los servicios básicos son:

| Path | Verbo | Seguridad | Implementación | Servicio |
| --- | --- | --- | --- | --- |
| /status | GET | Abierto. | AppServer. | Estado del front-end y bases de datos. |
| /api/v1/users | GET | Admin. | AuthServer. | Listado de todos los usuarios. |
| /api/v1/users | POST | Abierto. | AuthServer. | Registro. |
| /api/v1/users/\<username> | GET | Token válido. | AuthServer. | Consulta de perfil. |
| /api/v1/users/\<username> | PUT | Mismo usuario. | AuthServer. | Actualización de perfil. |
| /api/v1/users/\<username> | PATCH | Mismo usuario. | AuthServer. | Actualización de avatar y de contraseña. |
| /api/v1/users/\<username> | DELETE | Mismo usuario. | AuthServer. | Cierre de cuenta. |
| /api/v1/users/\<username>/avatar | GET | Token válido. | AppServer. | Consulta del avatar del usuario. |
| /api/v1/users/\<username>/exists | GET | Abierto. | AuthServer. | Validación de existencia de usuario o email. |
| /api/v1/users/\<username>/sessions | GET | Admin. | AuthServer. | Estado de conexión. |
| /api/v1/users/\<username>/gameprogress | GET | Mismo usuario. | AppServer. | Recuperar partida del usuario. |
| /api/v1/users/\<username>/gameprogress | PUT | Mismo usuario. | AppServer. | Guardar partida del usuario. |
| /api/v1/users/\<username>/gameprogress | DELETE | Mismo usuario. | AppServer. | Eliminar partida del usuario. |
| /api/v1/users/\<username>/highscores | GET | Mismo usuario. | AppServer. | Consultar highscore del usuario. |
| /api/v1/users/\<username>/highscores | POST | Mismo usuario. | AppServer. | Nuevo highscore del usuario. |
| /api/v1/users/\<username>/highscores | DELETE | Mismo usuario. | AppServer. | Eliminar todos los highscores del usuario. |
| /api/v1/adminusers | GET | Admin. | AuthServer. | Listado de todos los usuarios administradores. |
| /api/v1/adminusers | POST | Admin. | AuthServer. | Registro. |
| /api/v1/adminusers/\<username> | GET | Admin. | AuthServer. | Consulta de perfil. |
| /api/v1/adminusers/\<username> | PUT | Admin. | AuthServer. | Actualización de perfil. |
| /api/v1/adminusers/\<username> | PATCH | Admin. | AuthServer. | Actualización de contraseña. |
| /api/v1/adminusers/\<username> | DELETE | Admin. | AuthServer. | Cierre de cuenta. |
| /api/v1/adminusers/\<username>/sessions | GET | Admin. | AuthServer. | Estado de conexión. |
| /api/v1/sessions | GET | Admin. | AppServer. | Listado de sesiones. |
| /api/v1/sessions | POST | Abierto. | AuthServer. | Inicio de sesión. |
| /api/v1/sessions | DELETE | Admin. | AuthServer. | Cierre de todas las sesiones, menos la pasada por parámetro. |
| /api/v1/sessions/\<session-token> | GET | Misma sesión. | AuthServer. | Chequeo de sesión. |
| /api/v1/sessions/\<session-token> | DELETE | Misma sesión. | AuthServer. | Cierre de sesión. |
| /api/v1/recovery | GET | Admin. | AuthServer. | Listado de todos los pedidos de recuperación de contraseña. |
| /api/v1/recovery | POST | Abierto. | AuthServer. | Pedido de recuperación de contraseña. |
| /api/v1/recovery/\<username> | GET | Admin. | AuthServer. | Consulta de pedido de recuperación de contraseña. |
| /api/v1/recovery/\<username> | POST | Abierto. | AuthServer. | Reseteo de contraseña. |
| /api/v1/gameprogress | GET | admin. | AppServer. | Listado de todos los registros de game progress. |
| /api/v1/gameprogress | POST | Admin. | AppServer. | Creación de registro de game progress. |
| /api/v1/gameprogress/\<id> | GET | Admin. | AppServer. | Consulta de registro de game progress. |
| /api/v1/gameprogress/\<id> | PUT | Admin. | AppServer. | Actualización de registro de game progress. |
| /api/v1/gameprogress/\<id> | DELETE | Admin. | AppServer. | Eliminación de registro de game progress. |
| /api/v1/highscores | GET | Token válido. | AppServer. | Listado de todos los highscores. |
| /api/v1/highscores | POST | Admin. | AppServer. | Creación de highscore. |
| /api/v1/highscores/\<id> | GET | Admin. | AppServer. | Consulta de highscore. |
| /api/v1/highscores/\<id> | POST | Admin. | AppServer. | Actualización de highscore. |
| /api/v1/highscores/\<id> | DELETE | Admin. | AppServer. | Eliminación de highscore. |

Finalmente, en la columna **seguridad** pueden verse las restricciones sobre cada endpoint. Se listan aquí debajo, junto con una breve descripción (en orden de restricción creciente), a modo de referencia. El detalle se podrá consultar en la sección [[Roles y Permisos|Diseño:-Servidor-Flask-(Roles-y-Permisos)]] de esta wiki:

- **Abierto**: El endpoint no tiene seguridad.
- **Token válido**: Se requiere un token válido (no importa el peril) para poder utilizar este endpoint.
- **Mismo usuario**: Sólo el usuario del path de consulta (o un admin) puede utilizar este endpoint.  
- **Misma sesión**: Sólo el usuario dueño de la sesión de la consulta (o un admin) puede utilizar este endpoint.
- **Admin**: Sólo los usuarios administradores podrán utilizar los servicios de estos endpoints.
