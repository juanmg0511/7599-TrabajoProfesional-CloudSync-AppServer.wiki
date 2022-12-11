El AppServer disponibiliza sus servicios a través de una API RESTful. Para diseñarla, se tomó como premisa hacerla lo más simple posible. De esta forma, por ejemplo, no existe un endpoint /logout para realizar un cierre de sesión, sino que debe hacerse un DELETE de /session/<token>.

De esta forma, se logra condensar prácticamente todas las operaciones vinculadas a una entidad en un endpoint del mismo nombre.

Por otro lado, se diseñó una respuesta JSON unificada y consistente para errores y mensajes entre todos los endpoints, a fin de facilitar su interpretación. Respuestas que devuelven el mismo código HTTP (como por ejemplo 401) diferencian su origen utilizando códigos de error distintos, a fin de poder identificarlo fácilmente. Una operación exitosa tendrá código 0, mientras que los códigos menores a 0 indicarán una situación anómala o un error.

Los endpoints disponibles que proveen los servicios básicos son:

| Path | Verbo | Seguridad | Servicio |
| --- | --- | --- | --- |
| /status | GET | Abierto. | Estado del front-end y bases de datos. |
| /api/v1/users | GET | Admin. | Listado de todos los usuarios. |
| /api/v1/users | POST | Abierto. | Registro. |
| /api/v1/users/\<username> | GET | Token válido. | Consulta de perfil. |
| /api/v1/users/\<username> | PUT | Mismo usuario. | Actualización de perfil. |
| /api/v1/users/\<username> | PATCH | Mismo usuario. | Actualización de avatar y de contraseña. |
| /api/v1/users/\<username> | DELETE | Mismo usuario. | Cierre de cuenta. |
| /api/v1/users/\<username>/avatar | GET | Token válido. | Consulta del avatar del usuario. |
| /api/v1/users/\<username>/exists | GET | Abierto. | Validación de existencia de usuario o email. |
| /api/v1/users/\<username>/sessions | GET | Admin. | Estado de conexión. |
| /api/v1/users/\<username>/gameprogress | GET | Mismo usuario. | Recuperar partida del usuario. |
| /api/v1/users/\<username>/gameprogress | PUT | Mismo usuario. | Guardar partida del usuario. |
| /api/v1/users/\<username>/gameprogress | DELETE | Mismo usuario. | Eliminar partida del usuario. |
| /api/v1/users/\<username>/highscores | GET | Mismo usuario. | Consultar highscore del usuario. |
| /api/v1/users/\<username>/highscores | POST | Mismo usuario. | Nuevo highscore del usuario. |
| /api/v1/users/\<username>/highscores | DELETE | Mismo usuario. | Eliminar todos los highscores del usuario. |
| /api/v1/adminusers | GET | Admin. | Listado de todos los usuarios administradores. |
| /api/v1/adminusers | POST | Admin. | Registro. |
| /api/v1/adminusers/\<username> | GET | Admin. | Consulta de perfil. |
| /api/v1/adminusers/\<username> | PUT | Admin. | Actualización de perfil. |
| /api/v1/adminusers/\<username> | PATCH | Admin. | Actualización de contraseña. |
| /api/v1/adminusers/\<username> | DELETE | Admin. | Cierre de cuenta. |
| /api/v1/adminusers/\<username>/sessions | GET | Admin. | Estado de conexión. |
| /api/v1/sessions | GET | Admin. | Listado de sesiones. |
| /api/v1/sessions | POST | Abierto. | Inicio de sesión. |
| /api/v1/sessions | DELETE | Admin. | Cierre de todas las sesiones, menos la pasada por parámetro. |
| /api/v1/sessions/\<session-token> | GET | Misma sesión. | Chequeo de sesión. |
| /api/v1/sessions/\<session-token> | DELETE | Misma sesión. | Cierre de sesión. |
| /api/v1/recovery | GET | Admin. | Listado de todos los pedidos de recuperación de contraseña. |
| /api/v1/recovery | POST | Abierto. | Pedido de recuperación de contraseña. |
| /api/v1/recovery/\<username> | GET | Admin. | Consulta de pedido de recuperación de contraseña. |
| /api/v1/recovery/\<username> | POST | Abierto. | Reseteo de contraseña. |
| /api/v1/gameprogress | GET | admin. | Listado de todos los registros de game progress. |
| /api/v1/gameprogress | POST | Admin. | Creación de registro de game progress. |
| /api/v1/gameprogress/\<id> | GET | Admin. | Consulta de registro de game progress. |
| /api/v1/gameprogress/\<id> | PUT | Admin. | Actualización de registro de game progress. |
| /api/v1/gameprogress/\<id> | DELETE | Admin. | Eliminación de registro de game progress. |
| /api/v1/highscores | GET | Token válido. | Listado de todos los highscores. |
| /api/v1/highscores | POST | Admin. | Creación de highscore. |
| /api/v1/highscores/\<id> | GET | Admin. | Consulta de highscore. |
| /api/v1/highscores/\<id> | POST | Admin. | Actualización de highscore. |
| /api/v1/highscores/\<id> | DELETE | Admin. | Eliminación de highscore. |

Finalmente, en la columna **seguridad** pueden verse las restricciones sobre cada endpoint. Se listan aquí debajo, junto con una breve descripción (en orden de restricción creciente), a modo de referencia. El detalle se podrá consultar en la sección [[Roles y Permisos|Diseño:-Servidor-Flask-(Roles-y-Permisos)]] de esta wiki:

- **Abierto**: El endpoint no tiene seguridad.
- **Token válido**: Se requiere un token válido (no importa el peril) para poder utilizar este endpoint.
- **Mismo usuario**: Sólo el usuario del path de consulta (o un admin) puede utilizar este endpoint.  
- **Misma sesión**: Sólo el usuario dueño de la sesión de la consulta (o un admin) puede utilizar este endpoint.
- **Admin**: Sólo los usuarios administradores podrán utilizar los servicios de estos endpoints.
