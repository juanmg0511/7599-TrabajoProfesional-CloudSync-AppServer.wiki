El AppServer disponibiliza sus servicios a través de una API RESTful. Para diseñarla, se tomó como premisa hacerla lo más simple posible. De esta forma, por ejemplo, no existe un endpoint /logout para realizar un cierre de sesión, sino que debe hacerse un DELETE de /session/<token>.

De esta forma, se logra condensar prácticamente todas las operaciones vinculadas a una entidad en un endpoint del mismo nombre.

Por otro lado, se diseñó una respuesta JSON unificada y consistente para errores y mensajes entre todos los endpoints, a fin de facilitar su interpretación. Respuestas que devuelven el mismo código HTTP (como por ejemplo 401) diferencian su origen utilizando códigos de error distintos, a fin de poder identificarlo fácilmente. Una operación exitosa tendrá código 0, mientras que los códigos menores a 0 indicarán una situación anómala o un error.

Los endpoints disponibles que proveen los servicios básicos son:

| Path | Verbo | Seguridad | Servicio |
| --- | --- | --- | --- |
| /status | GET | | Estado del front-end y bases de datos. |
| /api/v1/users | POST | | Registro. |
| /api/v1/users/\<username> | GET | | Consulta de perfil. |
| /api/v1/users/\<username> | PUT | | Actualización de perfil. |
| /api/v1/users/\<username> | PATCH | | Actualización de avatar y de contraseña. |
| /api/v1/users/\<username> | DELETE | | Cierre de cuenta. |
| /api/v1/users/\<username>/sessions | GET | | Estado de conexión. |
| /api/v1/adminusers | POST | | Registro. |
| /api/v1/adminusers/\<username> | GET | | Consulta de perfil. |
| /api/v1/adminusers/\<username> | PUT | | Actualización de perfil. |
| /api/v1/adminusers/\<username> | PATCH | | Actualización de contraseña. |
| /api/v1/adminusers/\<username> | DELETE | | Cierre de cuenta. |
| /api/v1/adminusers/\<username>/sessions | GET | | Estado de conexión. |
| /api/v1/sessions | POST | | Inicio de sesión. |
| /api/v1/sessions/\<session-token> | GET | | Chequeo de sesión. |
| /api/v1/sessions/\<session-token> | DELETE | | Cierre de sesión. |
| /api/v1/recovery | POST | | Pedido de recuperación de contraseña. |
| /api/v1/recovery/\<username> | POST | | Reseteo de contraseña. |

Finalmente, los path que incluyen ‘api’ se encuentran protegidos por una API key, es decir que para operar con ellos debe proporcionarse dicha clave en un header especial, X-ClientID. Si la clave es erronea o no está presente, el servidor devuelve un error HTTP 401, es decir NOT_AUTHORIZED.